本页面详细阐述 Claude Code 中工具系统的编排与执行机制，涵盖从工具调用分发到结果处理的全流程设计。

## 架构概览

工具编排系统采用**分层流水线架构**，核心组件包括编排层（Orchestration）、执行层（Execution）、流式处理层（Streaming）和钩子集成层（Hooks）。这种设计实现了关注点分离，使工具执行具备并发控制、权限检查、进度追踪和结果持久化等能力。

```mermaid
flowchart TB
    subgraph Orchestration["编排层"]
        A[runTools] --> B[分区工具调用]
        B --> C{并发安全?}
        C -->|是| D[runToolsConcurrently]
        C -->|否| E[runToolsSerially]
    end
    
    subgraph Execution["执行层"]
        F[runToolUse] --> G[权限检查]
        G --> H[PreToolUse Hooks]
        H --> I[工具调用]
        I --> J[结果处理]
        J --> K[PostToolUse Hooks]
    end
    
    subgraph Streaming["流式处理层"]
        L[StreamingToolExecutor] --> M[工具队列管理]
        M --> N[并发控制]
        N --> O[结果缓冲]
    end
    
    subgraph Infrastructure["基础设施"]
        P[useCanUseTool] --> Q[权限决策]
        Q --> R[权限规则引擎]
        R --> S[分类器检查]
    end
    
    D --> F
    E --> F
    L --> F
    G --> P
```

Sources: [toolOrchestration.ts](services/tools/toolOrchestration.ts#L1-L189), [StreamingToolExecutor.ts](services/tools/StreamingToolExecutor.ts#L1-L100)

## 工具编排策略

### 分区与并发控制

编排层的核心职责是将工具调用序列分区为可并行执行的安全批次。`partitionToolCalls` 函数根据工具的 `isConcurrencySafe` 属性进行分区——只读工具可以并行执行，而写入操作必须串行执行以避免竞态条件。

```mermaid
flowchart LR
    A[工具调用列表] --> B{isConcurrencySafe?}
    B -->|true + 前一批安全| C[合并到当前批次]
    B -->|false| D[开始新批次]
    B -->|true + 前一批不安全| D
    C --> E{下一工具}
    D --> E
    E -->|完成| F[返回批次列表]
```

**并发安全判断逻辑**：
- 调用工具的 `isConcurrencySafe()` 方法判断
- 若解析失败或方法抛出异常，默认视为非并发安全（保守策略）

```typescript
const isConcurrencySafe = parsedInput?.success
  ? (() => {
      try {
        return Boolean(tool?.isConcurrencySafe(parsedInput.data))
      } catch {
        return false  // 保守处理
      }
    })()
  : false
```

Sources: [toolOrchestration.ts](services/tools/toolOrchestration.ts#L60-L89)

### 串行与并行执行

编排层支持两种执行模式，通过环境变量 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 控制最大并发数（默认10）：

| 执行模式 | 适用场景 | 特性 |
|---------|---------|------|
| 串行执行 | 非并发安全工具、写入操作 | 按顺序执行，保持状态一致性 |
| 并行执行 | 只读工具、搜索操作 | 高吞吐量，需处理上下文修改冲突 |

```typescript
// 并行执行时维护上下文修改队列
const queuedContextModifiers: Record<string, 
  ((context: ToolUseContext) => ToolUseContext)[]
> = {}

// 串行执行时实时更新上下文
for await (const update of runToolsSerially(...)) {
  if (update.newContext) {
    currentContext = update.newContext
  }
}
```

Sources: [toolOrchestration.ts](services/tools/toolOrchestration.ts#L33-L95)

## 流式工具执行器

`StreamingToolExecutor` 是针对流式响应场景优化的执行器，支持模型边推理边执行工具调用。

### 工具状态追踪

```typescript
type ToolStatus = 'queued' | 'executing' | 'completed' | 'yielded'

type TrackedTool = {
  id: string
  block: ToolUseBlock
  status: ToolStatus
  isConcurrencySafe: boolean
  results?: Message[]
  pendingProgress: Message[]  // 进度消息单独缓冲
  contextModifiers?: Array<(context: ToolUseContext) => ToolUseContext>
}
```

### 并发控制规则

1. **执行条件检查**：`canExecuteTool()` 判断当前是否可以启动工具
2. **互斥保证**：非并发安全工具独占执行槽位
3. **Bash 错误传播**：Bash 工具错误会中止所有并行工具

```typescript
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```

### 中断行为

工具支持两种中断行为，通过 `interruptBehavior()` 配置：

| 行为 | 触发条件 | 效果 |
|-----|---------|------|
| `cancel` | 用户提交新消息 | 停止工具并丢弃结果 |
| `block` | 用户提交新消息 | 继续执行，新消息等待 |

```typescript
private getToolInterruptBehavior(tool: TrackedTool): 'cancel' | 'block' {
  const definition = findToolByName(this.toolDefinitions, tool.block.name)
  if (!definition?.interruptBehavior) return 'block'
  try {
    return definition.interruptBehavior()
  } catch {
    return 'block'
  }
}
```

Sources: [StreamingToolExecutor.ts](services/tools/StreamingToolExecutor.ts#L35-L120)

## 工具执行流程

### 执行入口

`runToolUse` 是单工具执行的核心异步生成器，处理从权限检查到结果收集的完整流程：

```typescript
export async function* runToolUse(
  toolUse: ToolUseBlock,
  assistantMessage: AssistantMessage,
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdateLazy, void>
```

### 权限检查与执行

执行流程经过以下阶段：

```mermaid
sequenceDiagram
    participant Client
    participant Executor as checkPermissionsAndCallTool
    participant Permission as 权限系统
    participant Hooks as PreToolUse Hooks
    participant Tool as 工具实现
    participant PostHooks as PostToolUse Hooks

    Client->>Executor: 调用工具
    Executor->>Executor: Zod 输入验证
    Executor->>Permission: hasPermissionsToUseTool()
    alt 需要用户交互
        Permission->>Client: 显示权限对话框
        Client-->>Permission: 用户决策
    end
    Permission-->>Executor: 权限决策
    Executor->>Hooks: 执行 PreToolUse Hooks
    Executor->>Tool: tool.call()
    Tool-->>Executor: 工具结果
    Executor->>PostHooks: 执行 PostToolUse Hooks
    Executor-->>Client: 结果消息流
```

### 权限决策来源

权限决策可来自多个来源，系统按优先级处理：

| 来源 | 说明 | 绕过规则检查 |
|-----|------|-------------|
| Hook 批准 | PreToolUse Hook 返回 allow | 否 |
| 规则匹配 | settings.json 规则命中 | 是 |
| 分类器 | Bash 命令分类器 | 否 |
| 用户交互 | 权限对话框 | - |
| 自动模式 | Auto-mode 决策 | 否 |

```typescript
// Hook 批准不能绕过 deny/ask 规则
if (hookPermissionResult?.behavior === 'allow') {
  const ruleCheck = await checkRuleBasedPermissions(tool, input, toolUseContext)
  if (ruleCheck?.behavior === 'deny') {
    return { decision: ruleCheck, input }
  }
}
```

Sources: [toolExecution.ts](services/tools/toolExecution.ts#L330-L420), [toolHooks.ts](services/tools/toolHooks.ts#L310-L380)

## 工具钩子系统

### 钩子类型与执行时机

| 钩子类型 | 执行时机 | 用途 |
|---------|---------|------|
| `PreToolUse` | 工具调用前 | 修改输入、阻止执行、添加上下文 |
| `PostToolUse` | 工具成功返回后 | 记录日志、修改输出、添加上下文 |
| `PostToolUseFailure` | 工具执行失败后 | 错误处理、重试决策 |

### 钩子结果处理

```typescript
export type PostToolUseHooksResult<Output> =
  | MessageUpdateLazy<AttachmentMessage | ProgressMessage<HookProgress>>
  | { 
      updatedMCPToolOutput: Output  // MCP 工具输出修改
    }
```

**可返回的特殊结果**：
- `blockingError`: 阻止继续执行
- `preventContinuation`: 停止整个流程
- `additionalContexts`: 向模型添加额外上下文
- `updatedMCPToolOutput`: 修改 MCP 工具返回值

```typescript
// Hook 可阻止继续执行
if (result.preventContinuation) {
  yield {
    message: createAttachmentMessage({
      type: 'hook_stopped_continuation',
      message: result.stopReason || 'Execution stopped by PostToolUse hook',
    }),
  }
  return
}
```

Sources: [toolHooks.ts](services/tools/toolHooks.ts#L15-L120)

## 工具定义与接口

### Tool 接口核心属性

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // 工具标识
  name: string
  aliases?: string[]  // 向后兼容的别名
  
  // 核心方法
  call(args, context, canUseTool, parentMessage, onProgress): Promise<ToolResult<Output>>
  description(input, options): Promise<string>
  
  // 输入验证
  readonly inputSchema: Input
  validateInput?(input, context): Promise<ValidationResult>
  checkPermissions?(input, context): Promise<PermissionResult>
  
  // 并发与交互控制
  isConcurrencySafe(input): boolean
  isReadOnly(input): boolean
  isDestructive?(input): boolean
  interruptBehavior?(): 'cancel' | 'block'
  requiresUserInteraction?(): boolean
  
  // 搜索与发现
  searchHint?: string  // ToolSearch 关键词匹配
  readonly shouldDefer?: boolean  // 延迟加载
  readonly alwaysLoad?: boolean   // 始终加载
  
  // UI 渲染
  renderToolUseMessage(input, options): React.ReactNode
  renderToolResultMessage?(content, progress, options): React.ReactNode
  renderToolUseProgressMessage?(progress, options): React.ReactNode
  renderGroupedToolUse?(toolUses, options): React.ReactNode | null
}
```

### 工具结果类型

```typescript
export type ToolResult<T> = {
  data: T  // 工具返回数据
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext
  mcpMeta?: {
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

Sources: [Tool.ts](Tool.ts#L350-L500)

## 结果存储与处理

### 大结果持久化

工具结果超过阈值时自动持久化到磁盘，避免 API 截断：

```typescript
// 配置持久化阈值
export const DEFAULT_MAX_RESULT_SIZE_CHARS = 50000

// 结果持久化
export async function persistToolResult(
  content: NonNullable<ToolResultBlockParam['content']>,
  toolUseId: string,
): Promise<PersistedToolResult | PersistToolResultError>
```

**持久化策略**：
- 目录结构：`{projectDir}/{sessionId}/tool-results/{id}.{json|txt}`
- 使用 `flag: 'wx'` 防止重复写入
- 生成预览内容供模型参考

```typescript
// 构建大型结果消息
export function buildLargeToolResultMessage(result: PersistedToolResult): string {
  return `${PERSISTED_OUTPUT_TAG}
  Output too large (${formatFileSize(result.originalSize)}). 
  Full output saved to: ${result.filepath}
  Preview (first ${PREVIEW_SIZE_BYTES}): ${result.preview}
  ${PERSISTED_OUTPUT_CLOSING_TAG}`
}
```

Sources: [toolResultStorage.ts](utils/toolResultStorage.ts#L1-200)

## 上下文管理

### ToolUseContext 结构

工具执行上下文贯穿整个流程，提供必要的状态和回调：

```typescript
export type ToolUseContext = {
  options: {
    tools: Tools                    // 可用工具列表
    mcpClients: MCPServerConnection[] // MCP 连接
    isNonInteractiveSession: boolean
    maxBudgetUsd?: number
    refreshTools?: () => Tools      // 动态刷新工具
  }
  abortController: AbortController  // 中止信号
  
  // 状态更新
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  
  // 进度追踪
  setInProgressToolUseIDs(f: (prev: Set<string>) => Set<string>): void
  setHasInterruptibleToolInProgress?(v: boolean): void
  
  // 消息管理
  messages: Message[]
  
  // 查询追踪
  queryTracking?: QueryChainTracking
  
  // 权限上下文
  toolDecisions?: Map<string, { source: string; decision: 'accept' | 'reject' }>
}
```

Sources: [Tool.ts](Tool.ts#L150-L280)

## 工具池管理

### 工具合并与过滤

```typescript
export function mergeAndFilterTools(
  initialTools: Tools,      // 初始工具
  assembled: Tools,          // 组装工具池
  mode: ToolPermissionContext['mode'],
): Tools {
  // 去重合并
  const [mcp, builtIn] = partition(uniqBy([...initialTools, ...assembled], 'name'), isMcpTool)
  
  // 协调器模式过滤
  if (feature('COORDINATOR_MODE') && isCoordinatorMode()) {
    return applyCoordinatorToolFilter(tools)
  }
  return tools
}
```

### 协调器模式工具过滤

协调器模式下只允许特定工具执行，确保安全隔离：

```typescript
const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  'TaskCreate', 'TaskList', 'TaskGet', 'TaskUpdate', 'TaskStop',
  'SendMessage', 'TeamCreate', 'TeamDelete',
  // ...
])
```

Sources: [toolPool.ts](utils/toolPool.ts#L1-L80)

## 错误处理与遥测

### 错误分类

```typescript
export function classifyToolError(error: unknown): string {
  if (error instanceof TelemetrySafeError) {
    return error.telemetryMessage.slice(0, 200)
  }
  if (error instanceof Error) {
    const errnoCode = getErrnoCode(error)
    if (typeof errnoCode === 'string') {
      return `Error:${errnoCode}`  // ENOENT, EACCES, etc.
    }
    if (error.name && error.name.length > 3) {
      return error.name.slice(0, 60)
    }
  }
  return 'UnknownError'
}
```

### 遥测事件

| 事件 | 触发时机 | 关键数据 |
|-----|---------|---------|
| `tengu_tool_use_error` | 工具执行失败 | 错误类型、工具名 |
| `tengu_tool_use_progress` | 工具输出进度 | 工具名、进度数据 |
| `tengu_tool_use_can_use_tool_allowed` | 权限通过 | 工具名、决策来源 |
| `tengu_tool_use_can_use_tool_rejected` | 权限拒绝 | 工具名、拒绝原因 |
| `tengu_post_tool_hook_error` | PostToolUse Hook 错误 | Hook 名、错误信息 |

Sources: [toolExecution.ts](services/tools/toolExecution.ts#L40-L120)

## 性能考量

### 并发配置

```typescript
function getMaxToolUseConcurrency(): number {
  return parseInt(
    process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '10', 
    10
  )
}
```

### 延迟工具加载

对于不常用工具，系统采用延迟加载策略减少初始 prompt 体积：

```typescript
export type Tool = {
  readonly shouldDefer?: boolean  // 延迟加载
  readonly alwaysLoad?: boolean    // 强制加载
  
  searchHint?: string  // ToolSearch 关键词
}
```

**Schema 未发送提示**：当延迟工具被调用但 schema 未发送时，提供修复指导：

```typescript
export function buildSchemaNotSentHint(
  tool: Tool, messages: Message[], tools: readonly { name: string }[]
): string | null {
  // 检查工具是否在已发现列表中
  if (!isDeferredTool(tool)) return null
  if (discovered.has(tool.name)) return null
  
  return `\n\nThis tool's schema was not sent to the API... 
    Load the tool first: call ${TOOL_SEARCH_TOOL_NAME} with query "select:${tool.name}"...`
}
```

Sources: [toolExecution.ts](services/tools/toolExecution.ts#L550-L600)

## 相关文档

- [文件操作工具](9-wen-jian-cao-zuo-gong-ju)：了解 Read/Write/Edit 工具实现
- [Shell执行工具](10-shellzhi-xing-gong-ju)：Bash 工具的并发安全与权限处理
- [工具系统](8-gong-ju-xi-tong)：工具注册与管理的完整视图
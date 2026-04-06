Claude Code 的工具系统是整个智能体架构的核心执行引擎，负责将 AI 模型的决策转化为可验证的系统操作。本文档深入解析工具系统的类型定义、核心架构、执行流程和编排机制，为高级开发者提供完整的系统认知图谱。

## 系统架构概览

```mermaid
flowchart TB
    subgraph "工具注册层"
        TB[tools.ts<br/>工具注册表]
        TD[Tool.ts<br/>类型定义]
    end
    
    subgraph "工具执行层"
        TE[toolExecution.ts<br/>核心执行器]
        TO[toolOrchestration.ts<br/>工具编排]
        ST[StreamingToolExecutor.ts<br/>流式执行器]
    end
    
    subgraph "工具服务层"
        TH[toolHooks.ts<br/>工具钩子]
        PS[权限系统集成]
    end
    
    subgraph "工具实现层"
        BT[BashTool<br/>Shell执行]
        FT[FileReadTool<br/>文件读取]
        FET[FileEditTool<br/>文件编辑]
        MT[MCPTool<br/>MCP集成]
        AT[AgentTool<br/>智能体]
    end
    
    TB --> TD
    TB --> TE
    TE --> TO
    TE --> ST
    TO --> TH
    TE --> PS
    ST --> BT
    ST --> FT
    ST --> FET
    ST --> MT
    ST --> AT
```

工具系统采用分层架构设计，从底层的类型定义到上层的工具实现形成清晰的职责边界。核心层位于 `services/tools/` 目录，负责工具的统一执行、编排和生命周期管理。

Sources: [tools.ts](tools.ts#L1-L50)
Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L1-L50)

## 核心类型系统

### Tool 接口定义

工具系统的类型核心定义在 `Tool.ts` 中，采用泛型约束的接口设计：

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // 工具名称与别名
  readonly name: string
  aliases?: string[]
  
  // 核心方法
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>
  
  description(
    input: z.infer<Input>,
    options: {...}
  ): Promise<string>
  
  // Schema定义
  readonly inputSchema: Input
  readonly inputJSONSchema?: ToolInputJSONSchema
  readonly outputSchema?: z.ZodType<unknown>
  
  // 能力标记
  isConcurrencySafe(input: z.infer<Input>): boolean
  isReadOnly(input: z.infer<Input>): boolean
  isDestructive?(input: z.infer<Input>): boolean
  isOpenWorld?(input: z.infer<Input>): boolean
  requiresUserInteraction?(): boolean
  
  // 渲染接口
  renderToolResultMessage(
    content: Output,
    progressMessagesForMessage: ProgressMessage<P>[],
    options: {...}
  ): React.ReactNode
  
  renderToolUseMessage(...): React.ReactNode
  renderToolUseProgressMessage?(...): React.ReactNode
}
```

这个泛型设计允许每种工具定义自己的输入输出类型，同时保持统一的接口契约。`Input` 类型通过 Zod schema 约束参数结构，`Output` 类型定义执行结果，`P` 类型描述进度数据类型。

Sources: [Tool.ts](Tool.ts#L350-L500)
Sources: [Tool.ts](Tool.ts#L500-L650)

### 工具上下文 (ToolUseContext)

`ToolUseContext` 是工具执行时的完整运行时环境，包含所有工具需要的状态和服务访问：

```typescript
export type ToolUseContext = {
  // 配置选项
  options: {
    commands: Command[]
    debug: boolean
    mainLoopModel: string
    tools: Tools
    verbose: boolean
    thinkingConfig: ThinkingConfig
    mcpClients: MCPServerConnection[]
    mcpResources: Record<string, ServerResource[]>
    agentDefinitions: AgentDefinitionsResult
    maxBudgetUsd?: number
    customSystemPrompt?: string
  }
  
  // 生命周期控制
  abortController: AbortController
  setInProgressToolUseIDs: (f: (prev: Set<string>) => Set<string>) => void
  setResponseLength: (f: (prev: number) => number) => void
  
  // 状态管理
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  
  // 用户交互
  setToolJSX?: SetToolJSXFn
  requestPrompt?: (sourceName: string, toolInputSummary?: string | null) => ...
  
  // 消息管理
  messages: Message[]
  userModified?: boolean
  
  // 安全上下文
  toolPermissionContext: ToolPermissionContext
}
```

上下文在工具编排过程中会被逐步更新，每次工具执行后可能产生 `contextModifier` 来累积状态变化。

Sources: [Tool.ts](Tool.ts#L60-L180)

### 进度数据类型体系

工具通过统一的进度数据类型体系报告执行状态，定义在集中化的类型位置：

```typescript
// 集中化的进度类型联合
export type ToolProgressData =
  | AgentToolProgress
  | BashProgress
  | MCPProgress
  | REPLToolProgress
  | SkillToolProgress
  | TaskOutputProgress
  | WebSearchProgress

// 进度消息包装
export type ToolProgress<P extends ToolProgressData> = {
  toolUseID: string
  data: P
}
```

每种工具定义自己的进度类型，例如 `BashProgress` 包含 stdout/stderr 流式输出，`AgentToolProgress` 包含子智能体的进度事件。

Sources: [Tool.ts](Tool.ts#L280-L300)

## 工具注册与管理

### 工具工厂函数

`buildTool` 函数是所有工具的统一入口点，它将部分工具定义补全为完整实现：

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,
  isReadOnly: (_input?: unknown) => false,
  isDestructive: (_input?: unknown) => false,
  checkPermissions: (input, _ctx) => 
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?: unknown) => '',
  userFacingName: (_input?: unknown) => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

默认策略采用"失败安全"原则：默认不禁用、默认不并发安全、默认可写、默认允许执行。这些默认值确保新工具在未明确配置时不会造成安全风险。

Sources: [Tool.ts](Tool.ts#L720-L790)

### 工具池组装

`assembleToolPool` 函数是工具池组装的单一来源，结合内置工具和 MCP 工具：

```typescript
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tools,
): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)
  
  // 按名称排序确保提示缓存稳定性
  const byName = (a: Tool, b: Tool) => a.name.localeCompare(b.name)
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

排序策略对提示缓存稳定性至关重要。服务器端根据内置工具前缀匹配放置全局缓存断点，乱序插入会导致缓存失效。

Sources: [tools.ts](tools.ts#L330-L370)

## 工具执行流程

### 核心执行器架构

`runToolUse` 函数是工具执行的入口点，实现完整的工具生命周期：

```mermaid
sequenceDiagram
    participant Model as AI模型
    participant TE as toolExecution
    participant Perm as 权限系统
    participant Hooks as 工具钩子
    participant Tool as 具体工具
    participant UI as UI层

    Model->>TE: tool_use调用请求
    TE->>TE: Zod输入验证
    TE->>TE: validateInput验证
    TE->>Perm: canUseTool权限检查
    Perm-->>TE: PermissionDecision
    TE->>Hooks: runPreToolUseHooks
    Hooks-->>TE: 钩子结果
    TE->>Tool: tool.call()
    Tool-->>UI: 进度更新
    TE->>Hooks: runPostToolUseHooks
    TE-->>Model: ToolResult
```

执行流程分为验证阶段、权限阶段、前置钩子阶段、核心执行阶段和后置钩子阶段。每个阶段都可能产生错误或阻止继续执行。

Sources: [services/tools/toolExecution.ts](services/tools/toolExecution.ts#L1-L100)
Sources: [services/tools/toolExecution.ts](services/tools/toolExecution.ts#L550-L700)

### 输入验证体系

工具执行前的验证采用两层机制：

**第一层：Zod Schema 验证**

```typescript
const parsedInput = tool.inputSchema.safeParse(input)
if (!parsedInput.success) {
  let errorContent = formatZodValidationError(tool.name, parsedInput.error)
  // 添加schema未发送提示
  const schemaHint = buildSchemaNotSentHint(tool, messages, tools)
  if (schemaHint) errorContent += schemaHint
  return createValidationErrorMessage(errorContent)
}
```

**第二层：自定义验证**

```typescript
const isValidCall = await tool.validateInput?.(parsedInput.data, context)
if (isValidCall?.result === false) {
  return createValidationErrorMessage(isValidCall.message)
}
```

两层验证确保参数类型和业务逻辑双重合规。Zod 验证失败通常表示模型生成了错误类型的参数，而 `validateInput` 失败表示参数值不符合业务规则（如文件不存在、权限不足）。

Sources: [services/tools/toolExecution.ts](services/tools/toolExecution.ts#L600-L680)

## 工具编排机制

### 编排器核心逻辑

`runTools` 函数实现工具的智能编排，根据并发安全性将工具分组执行：

```typescript
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  let currentContext = toolUseContext
  
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(
    toolUseMessages,
    currentContext,
  )) {
    if (isConcurrencySafe) {
      // 并发执行只读工具
      for await (const update of runToolsConcurrently(...)) {
        yield update
      }
    } else {
      // 串行执行写操作工具
      for await (const update of runToolsSerially(...)) {
        yield update
      }
    }
  }
}
```

编排策略确保写操作工具独占执行上下文，避免竞态条件导致的文件系统状态不一致。

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L30-L100)

### 并发安全分区

`partitionToolCalls` 函数将工具调用分为"可并发"和"不可并发"批次：

```typescript
function partitionToolCalls(
  toolUseMessages: ToolUseBlock[],
  toolUseContext: ToolUseContext,
): Batch[] {
  return toolUseMessages.reduce((acc: Batch[], toolUse) => {
    const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
    const parsedInput = tool?.inputSchema.safeParse(toolUse.input)
    const isConcurrencySafe = parsedInput?.success
      ? Boolean(tool?.isConcurrencySafe(parsedInput.data))
      : false
    
    if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
      acc[acc.length - 1]!.blocks.push(toolUse)
    } else {
      acc.push({ isConcurrencySafe, blocks: [toolUse] })
    }
    return acc
  }, [])
}
```

分区策略遵循"连续可并发工具合并"原则：读操作工具（如 Read、Grep、Glob）可以连续并行执行，但写操作工具（如 Edit、Write）必须独占批次。

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L100-L150)

### 流式执行器

`StreamingToolExecutor` 类支持工具的流式到达和执行，适用于模型逐步生成工具调用的场景：

```typescript
export class StreamingToolExecutor {
  private tools: TrackedTool[] = []
  
  addTool(block: ToolUseBlock, assistantMessage: AssistantMessage): void {
    const toolDefinition = findToolByName(this.toolDefinitions, block.name)
    const isConcurrencySafe = this.checkConcurrencySafety(toolDefinition, block)
    
    this.tools.push({
      id: block.id,
      block,
      status: 'queued',
      isConcurrencySafe,
      pendingProgress: [],
    })
    
    void this.processQueue()
  }
  
  private canExecuteTool(isConcurrencySafe: boolean): boolean {
    const executingTools = this.tools.filter(t => t.status === 'executing')
    return executingTools.length === 0 ||
      (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  }
}
```

流式执行器支持工具的乱序完成和有序输出，确保用户体验的一致性。

Sources: [services/tools/StreamingToolExecutor.ts](services/tools/StreamingToolExecutor.ts#L30-L120)

## 工具钩子系统

### 钩子执行框架

工具钩子通过异步生成器模式实现，支持前置和后置执行点：

```typescript
export async function* runPreToolUseHooks(...) {
  for await (const result of executePreToolHooks(...)) {
    switch (result.type) {
      case 'message':
        yield { message: result.message }
        break
      case 'hookPermissionResult':
        hookPermissionResult = result.hookPermissionResult
        break
      case 'hookUpdatedInput':
        processedInput = result.updatedInput
        break
      case 'preventContinuation':
        shouldPreventContinuation = result.shouldPreventContinuation
        break
    }
  }
}
```

钩子可以返回多种结果类型：消息输出、权限决定、输入更新、继续阻止等。这允许钩子在工具执行前进行广泛的拦截和修改。

Sources: [services/tools/toolHooks.ts](services/tools/toolHooks.ts#L1-L150)

### 钩子类型分类

| 钩子类型 | 执行时机 | 典型用途 |
|---------|---------|---------|
| `PreToolUse` | 工具执行前 | 输入验证、权限检查、日志记录 |
| `PostToolUse` | 工具成功执行后 | 输出修改、日志记录、上下文补充 |
| `PostToolUseFailure` | 工具执行失败后 | 错误处理、重试决策 |

每种钩子类型都支持异步执行和阻塞决策，阻塞决策可以阻止工具继续执行。

Sources: [services/tools/toolHooks.ts](services/tools/toolHooks.ts#L150-L350)

## 权限系统集成

### 权限检查流程

权限检查集成在工具执行流程中，通过 `canUseTool` 回调触发：

```typescript
const decisionPromise = hasPermissionsToUseTool(
  tool,
  input,
  toolUseContext,
  assistantMessage,
  toolUseID,
)

const result = await decisionPromise
if (result.behavior === 'allow') {
  // 执行工具
} else if (result.behavior === 'deny') {
  // 返回拒绝消息
} else if (result.behavior === 'ask') {
  // 显示交互式权限对话框
}
```

权限决策类型定义在集中化位置，支持允许、拒绝和询问三种行为。

Sources: [types/permissions.ts](types/permissions.ts#L200-L280)
Sources: [hooks/useCanUseTool.tsx](hooks/useCanUseTool.tsx#L1-L100)

### 权限决策类型

```typescript
export type PermissionDecision<Input> =
  | PermissionAllowDecision<Input>   // 允许执行
  | PermissionAskDecision<Input>      // 请求用户确认
  | PermissionDenyDecision           // 拒绝执行

// 允许决策可包含更新后的输入
type PermissionAllowDecision<Input> = {
  behavior: 'allow'
  updatedInput?: Input
  decisionReason?: PermissionDecisionReason
}

// 询问决策包含提示信息和可选的分类器检查
type PermissionAskDecision<Input> = {
  behavior: 'ask'
  message: string
  pendingClassifierCheck?: PendingClassifierCheck
}
```

这种设计支持权限系统的双向通信：权限钩子可以修改工具输入（如添加超时参数），也可以启动异步安全分类器检查。

Sources: [types/permissions.ts](types/permissions.ts#L220-L300)

## 内置工具生态

Claude Code 内置了丰富的工具集，覆盖文件操作、Shell 执行、网络访问、智能体管理等多个领域：

| 工具类别 | 代表工具 | 核心功能 |
|---------|---------|---------|
| 文件操作 | FileReadTool, FileEditTool, FileWriteTool | 读写编辑文件 |
| Shell执行 | BashTool, PowerShellTool | 命令行操作 |
| 代码搜索 | GrepTool, GlobTool, LSPTool | 代码索引和导航 |
| 网络访问 | WebFetchTool, WebSearchTool | HTTP请求和网络搜索 |
| 智能体管理 | AgentTool, TaskCreateTool | 子智能体创建和控制 |
| MCP集成 | MCPTool, ListMcpResourcesTool | MCP协议工具桥接 |
| 配置管理 | ConfigTool, TodoWriteTool | 设置和待办事项 |

每种工具都实现了完整的渲染接口，包括工具调用消息、进度消息、结果消息和拒绝消息的自定义渲染。

Sources: [tools.ts](tools.ts#L150-L250)
Sources: [tools/BashTool/BashTool.tsx](tools/BashTool/BashTool.tsx#L1-L100)
Sources: [tools/AgentTool/AgentTool.tsx](tools/AgentTool/AgentTool.tsx#L1-L100)

## 工具的并发安全策略

### 读写分离原则

工具系统严格区分只读操作和写操作：

```typescript
// FileReadTool - 只读
isReadOnly() { return true }
isConcurrencySafe() { return true }

// FileEditTool - 写操作
isReadOnly() { return false }
isConcurrencySafe() { return false }

// BashTool - 根据命令语义判断
isConcurrencySafe(input) { 
  return isReadOnlyBashCommand(input.command) 
}
```

`BashTool` 实现最复杂的并发安全判断，通过解析命令语义来确定是否可以并发执行：

```typescript
// 搜索/读取命令可以并发
const BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', 'ag', 'ack', ...])
// 写操作命令必须串行
const BASH_SILENT_COMMANDS = new Set(['mv', 'cp', 'rm', 'mkdir', ...])
```

Sources: [tools/BashTool/BashTool.tsx](tools/BashTool/BashTool.tsx#L50-L120)
Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L130-L180)

### 并发执行边界

`getMaxToolUseConcurrency` 控制最大并发数：

```typescript
function getMaxToolUseConcurrency(): number {
  return parseInt(
    process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10
  ) || 10
}
```

默认 10 个并发工具调用，可通过环境变量调整。在资源受限环境中可能需要降低此值。

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L10-L20)

## UI渲染架构

### 渲染方法体系

每个工具实现完整的渲染接口来提供一致的 UI 体验：

```typescript
// 工具调用消息渲染
renderToolUseMessage(
  input: Partial<z.infer<Input>>,
  options: { theme: ThemeName; verbose: boolean }
): React.ReactNode

// 进度消息渲染
renderToolUseProgressMessage(
  progressMessagesForMessage: ProgressMessage<P>[],
  options: { verbose: boolean; terminalSize?: {...} }
): React.ReactNode

// 结果消息渲染
renderToolResultMessage(
  content: Output,
  progressMessagesForMessage: ProgressMessage<P>[],
  options: { theme: ThemeName; verbose: boolean }
): React.ReactNode

// 错误消息渲染
renderToolUseErrorMessage(
  result: ToolResultBlockParam['content'],
  options: {...}
): React.ReactNode
```

这种分层渲染允许工具在不同场景下提供最优的视觉呈现，从紧凑的折叠视图到详细的展开视图。

Sources: [Tool.ts](Tool.ts#L650-L750)
Sources: [tools/BashTool/UI.tsx](tools/BashTool/UI.tsx#L1-L50)

### 折叠式显示策略

工具系统支持对特定类型操作使用折叠式显示来减少视觉噪音：

```typescript
// BashTool 实现
isSearchOrReadCommand(command: string): {
  isSearch: boolean
  isRead: boolean
  isList: boolean
} {
  // 解析命令并检查是否为搜索/读取操作
  const baseCommand = part.trim().split(/\s+/)[0]
  return {
    isSearch: BASH_SEARCH_COMMANDS.has(baseCommand),
    isRead: BASH_READ_COMMANDS.has(baseCommand),
    isList: BASH_LIST_COMMANDS.has(baseCommand)
  }
}
```

搜索结果、文件内容读取等操作可以在非 verbose 模式下折叠显示，只保留关键摘要信息。

Sources: [tools/BashTool/BashTool.tsx](tools/BashTool/BashTool.tsx#L60-L140)

## MCP协议集成

### 动态工具创建

MCP 工具通过 `MCPTool` 模板动态创建，每个 MCP 服务器的工具都被包装为统一的工具接口：

```typescript
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',
  maxResultSizeChars: 100_000,
  async description() {
    return DESCRIPTION  // 动态生成描述
  },
  get inputSchema(): InputSchema {
    return inputSchema()  // 动态 schema
  },
  async call(input, context, canUseTool) {
    // 转发到 MCP 服务器
    return mcpClient.callTool(...)
  },
  renderToolResultMessage,
})
```

MCP 工具的实际名称、描述和 schema 在运行时从 MCP 服务器动态获取，`MCPTool` 作为统一的包装器。

Sources: [tools/MCPTool/MCPTool.ts](tools/MCPTool/MCPTool.ts#L1-L80)

### MCP 工具注册

MCP 工具通过 `assembleToolPool` 与内置工具合并，并按名称去重：

```typescript
export function assembleToolPool(permissionContext, mcpTools) {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)
  
  // 内置工具优先
  return uniqBy(
    [...builtInTools, ...allowedMcpTools],
    'name'
  )
}
```

如果 MCP 服务器提供的工具名称与内置工具冲突，内置工具优先，确保核心功能不被意外覆盖。

Sources: [tools.ts](tools.ts#L340-L380)

## 总结与演进方向

工具系统作为 Claude Code 的核心执行引擎，通过精心设计的类型系统、灵活的编排机制和完善的钩子框架，为 AI 智能体提供了可靠、可扩展的操作能力。系统架构强调以下原则：

**类型安全优先**：通过 Zod schema 和 TypeScript 泛型确保工具输入输出的类型合规性。

**失败安全默认**：工具默认不禁用、不并发安全、不允许执行，确保新工具不会引入安全风险。

**渐进式复杂性**：简单工具可使用默认实现，复杂工具可按需override各层接口。

**清晰的边界**：工具执行、编排、权限、渲染各司其职，通过 `ToolUseContext` 传递共享状态。

未来的演进方向包括更细粒度的资源管理、更强大的安全分类器集成，以及对更多协议（如 MCP）的原生支持。
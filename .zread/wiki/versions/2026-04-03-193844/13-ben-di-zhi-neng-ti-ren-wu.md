本地智能体任务是 Claude Code 中支持子智能体（Subagent）执行的核心机制。与远程智能体通过 API 在独立环境中运行不同，本地智能体在当前会话进程中执行，共享文件系统和工作目录上下文。本文档深入解析其架构设计、状态管理、执行模式和资源生命周期。

## 核心架构概述

本地智能体系统由四个核心模块构成，它们协同完成从任务创建到完成通知的完整生命周期。

```mermaid
flowchart TB
    subgraph "AgentTool.tsx"
        A["Tool Interface"] --> B["Type Resolution"]
        B --> C{"Async or Sync?"}
    end
    
    subgraph "LocalAgentTask.tsx"
        D["State Management"] --> E["Progress Tracking"]
        D --> F["Task Registry"]
    end
    
    subgraph "runAgent.ts"
        G["Execution Engine"] --> H["MCP Integration"]
        G --> I["Tool Orchestration"]
    end
    
    subgraph "agentToolUtils.ts"
        J["Tool Resolution"] --> K["Lifecycle Driver"]
        J --> L["Result Finalization"]
    end
    
    C -->|"Async"| D
    C -->|"Sync"| G
    A --> D
    G --> D
    G --> J
```

**状态模型设计**：`LocalAgentTaskState` 是本地智能体任务的核心数据结构，包含了任务执行所需的全部上下文信息，包括中止控制器、进度追踪器、待处理消息队列以及与 UI 层的交互状态（retain/diskLoaded）。

Sources: [LocalAgentTask.tsx#L116-L148](tasks/LocalAgentTask/LocalAgentTask.tsx#L116-L148)

## 状态管理系统

### LocalAgentTaskState 结构

```typescript
export type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent';
  agentId: string;
  prompt: string;
  selectedAgent?: AgentDefinition;
  agentType: string;
  model?: string;
  abortController?: AbortController;
  unregisterCleanup?: () => void;
  error?: string;
  result?: AgentToolResult;
  progress?: AgentProgress;
  retrieved: boolean;
  messages?: Message[];
  lastReportedToolCount: number;
  lastReportedTokenCount: number;
  isBackgrounded: boolean;
  pendingMessages: string[];
  retain: boolean;
  diskLoaded: boolean;
  evictAfter?: number;
};
```

**关键状态字段解析**：

| 字段 | 类型 | 用途 |
|------|------|------|
| `abortController` | `AbortController` | 控制任务中止，与父任务关联以实现级联中止 |
| `isBackgrounded` | `boolean` | 区分前台运行与后台挂起状态 |
| `retain` | `boolean` | UI 层持有标志，阻止驱逐并启用流式追加 |
| `diskLoaded` | `boolean` | Sidechain JSONL 已引导并 UUID 合并的标记 |
| `pendingMessages` | `string[]` | SendMessage 机制中轮次边界处排队的消息 |
| `evictAfter` | `number` | 面板可见性截止时间戳，控制垃圾回收时机 |

Sources: [LocalAgentTask.tsx#L116-L148](tasks/LocalAgentTask/LocalAgentTask.tsx#L116-L148)

### 进度追踪机制

`ProgressTracker` 负责实时追踪智能体的资源消耗和活动状态，为 UI 显示和 SDK 消费者提供数据。

```typescript
export type ProgressTracker = {
  toolUseCount: number;
  latestInputTokens: number;      // API 累计值，直接覆盖
  cumulativeOutputTokens: number; // 每轮求和
  recentActivities: ToolActivity[];
};
```

进度更新时，输入令牌保留最新值（API 返回的累计值），输出令牌则进行累加。`recentActivities` 数组最多保留 5 个最近活动，使用 **滑动窗口** 策略管理内存。

Sources: [LocalAgentTask.tsx#L41-L57](tasks/LocalAgentTask/LocalAgentTask.tsx#L41-L57)

## 执行模式与生命周期

### 三种执行模式

本地智能体支持三种执行模式，适用于不同的使用场景：

```mermaid
stateDiagram-v2
    [*] --> Foreground: registerAgentForeground()
    [*] --> Background: registerAsyncAgent()
    [*] --> Fork: Fork Subagent Experiment
    
    Foreground --> Background: backgroundAgentTask()
    Foreground --> Completed: Sync Finish
    Background --> Completed: Async Finish
    Fork --> Completed: Fork Finish
    
    Completed --> [*]
```

| 模式 | 入口函数 | 特征 | 适用场景 |
|------|----------|------|----------|
| **前台同步** | `registerAgentForeground` | 可被后台化，支持进度提示 | 长时间运行的用户可见任务 |
| **后台异步** | `registerAsyncAgent` | 独立运行，不阻塞主循环 | 后台处理、长时间任务 |
| **Fork 子智能体** | `FORK_AGENT` | 继承完整上下文，隐式后台 | 并行研究任务 |

Sources: [LocalAgentTask.tsx#L466-L514](tasks/LocalAgentTask/LocalAgentTask.tsx#L466-L514)
Sources: [LocalAgentTask.tsx#L526-L613](tasks/LocalAgentTask/LocalAgentTask.tsx#L526-L613)

### 前台到后台的转换

前台任务可通过 `backgroundAgentTask()` 函数转换为后台任务，该函数：

1. 更新 `isBackgrounded` 标志为 `true`
2. 解析 `backgroundSignalResolvers` Map 中的 Promise
3. 中断当前等待循环，使控制流返回调用方

```typescript
export function backgroundAgentTask(
  taskId: string, 
  getAppState: () => AppState, 
  setAppState: SetAppState
): boolean {
  const task = state.tasks[taskId];
  if (!isLocalAgentTask(task) || task.isBackgrounded) {
    return false; // 已经是后台任务
  }
  
  // 更新状态并解析 Promise
  setAppState(prev => ({
    ...prev,
    tasks: { ...prev.tasks, [taskId]: { ...task, isBackgrounded: true } }
  }));
  
  const resolver = backgroundSignalResolvers.get(taskId);
  resolver?.();
  return true;
}
```

Sources: [LocalAgentTask.tsx#L620-L651](tasks/LocalAgentTask/LocalAgentTask.tsx#L620-L651)

### 异步生命周期驱动

`runAsyncAgentLifecycle` 是驱动后台智能体从生成到终端通知的核心函数。它负责：

1. **进度追踪**：实时更新 `ProgressTracker`，追踪令牌使用和工具调用
2. **消息累积**：将每条消息追加到 `agentMessages` 数组
3. **UI 保持**：当任务处于 `retain` 状态时立即更新 AppState
4. **摘要生成**：可选地启动后台摘要服务
5. **结果定稿**：调用 `finalizeAgentTool` 计算最终结果

```typescript
export async function runAsyncAgentLifecycle({
  taskId,
  abortController,
  makeStream,
  metadata,
  description,
  toolUseContext,
  rootSetAppState,
  enableSummarization,
}: {...}): Promise<void> {
  const tracker = createProgressTracker();
  const agentMessages: MessageType[] = [];
  
  for await (const message of makeStream()) {
    agentMessages.push(message);
    
    // retain 状态下立即更新 UI
    if (t.retain) {
      rootSetAppState(prev => ({
        ...prev,
        tasks: { ...prev.tasks, [taskId]: { ...t, messages: [...base, message] } }
      }));
    }
    
    updateProgressFromMessage(tracker, message, resolveActivity, tools);
    updateAsyncAgentProgress(taskId, getProgressUpdate(tracker), rootSetAppState);
  }
  
  const agentResult = finalizeAgentTool(agentMessages, taskId, metadata);
  completeAsyncAgent(agentResult, rootSetAppState);
  enqueueAgentNotification({ taskId, status: 'completed', ... });
}
```

Sources: [agentToolUtils.ts#L508-L599](tools/AgentTool/agentToolUtils.ts#L508-L599)

## 任务中止机制

### 层级中止控制器

本地智能体使用 **层级中止控制器** 模式：子智能体的中止控制器是父任务的子控制器，当父任务中止时，所有子任务自动级联中止。

```typescript
// 创建中止控制器 - 如果提供了父控制器，则创建自动随父中止的子控制器
const abortController = parentAbortController 
  ? createChildAbortController(parentAbortController) 
  : createAbortController();
```

**中止传播链**：

```mermaid
sequenceDiagram
    participant Parent as Parent Agent
    participant Child as Child Agent
    participant System as Abort System
    
    Parent->>System: parentAbortController.abort()
    System->>Child: childAbortController.signal.aborted = true
    Child->>Child: throw AbortError()
    Child->>System: 清理资源
```

### 任务终结处理

`killAsyncAgent` 函数处理任务的强制终结：

```typescript
export function killAsyncAgent(taskId: string, setAppState: SetAppState): void {
  updateTaskState<LocalAgentTaskState>(taskId, setAppState, task => {
    if (task.status !== 'running') return task;
    
    task.abortController?.abort();      // 触发中止信号
    task.unregisterCleanup?.();          // 注销清理函数
    return {
      ...task,
      status: 'killed',
      endTime: Date.now(),
      evictAfter: task.retain ? undefined : Date.now() + PANEL_GRACE_MS,
    };
  });
  void evictTaskOutput(taskId);  // 异步驱逐任务输出
}
```

Sources: [LocalAgentTask.tsx#L281-L303](tasks/LocalAgentTask/LocalAgentTask.tsx#L281-L303)

## MCP 服务器集成

### Agent 专用 MCP 服务器

智能体可以在其 frontmatter 定义中声明专属的 MCP 服务器，这些服务器在智能体启动时连接，在结束时清理。

```typescript
async function initializeAgentMcpServers(
  agentDefinition: AgentDefinition,
  parentClients: MCPServerConnection[],
): Promise<{
  clients: MCPServerConnection[];
  tools: Tools;
  cleanup: () => Promise<void>;
}> {
  // 引用已有配置（共享连接）
  if (typeof spec === 'string') {
    config = getMcpConfigByName(spec);
  }
  
  // 内联定义（独立连接，需清理）
  else {
    config = { ...serverConfig, scope: 'dynamic' };
    isNewlyCreated = true;
  }
  
  // 返回清理函数，仅清理新创建的客户端
  const cleanup = async () => {
    for (const client of newlyCreatedClients) {
      await client.cleanup();
    }
  };
}
```

Sources: [runAgent.ts#L95-L218](tools/AgentTool/runAgent.ts#L95-L218)

## Fork 子智能体机制

Fork 子智能体是 Claude Code 的实验性功能，允许在父智能体上下文中隐式派生并行工作进程。

### 启用条件与路由

```typescript
const isForkPath = effectiveType === undefined && isForkSubagentEnabled();

if (isForkPath) {
  // 递归 Fork 防护
  if (isInForkChild(toolUseContext.messages)) {
    throw new Error('Fork is not available inside a forked worker');
  }
  selectedAgent = FORK_AGENT;
}
```

### 上下文继承策略

Fork 子智能体继承父智能体的完整对话上下文，但使用 **占位符结果** 策略以最大化提示缓存命中率：

```mermaid
sequenceDiagram
    participant Parent as Parent Agent
    participant API as Claude API
    
    Parent->>API: 完整历史（包含所有 tool_use 块）
    Note over API: 提示缓存命中 ✅
    
    Parent->>API: user 消息：<br/>[tool_result: 占位符]<br/>[tool_result: 占位符]<br/>[text: 指令]
    Note over API: 仅最终 text 块不同
```

`FORK_PLACEHOLDER_RESULT = 'Fork started — processing in background'` 是所有工具结果的统一占位符，确保 API 请求前缀完全相同。

Sources: [forkSubagent.ts#L41-L198](tools/AgentTool/forkSubagent.ts#L41-L198)

## 工具解析与权限

### 工具过滤层级

智能体获得的工具需要经过多层过滤：

```mermaid
flowchart LR
    A["Available Tools"] --> B["filterToolsForAgent"]
    B --> C["Agent Definition\nDisallowed Tools"]
    C --> D["Agent Definition\nAllowed Tools"]
    D --> E["Resolved Tools"]
```

```typescript
export function filterToolsForAgent({
  tools,
  isBuiltIn,
  isAsync,
  permissionMode,
}: {...}): Tools {
  return tools.filter(tool => {
    // MCP 工具始终允许
    if (tool.name.startsWith('mcp__')) return true;
    
    // 计划模式下允许 ExitPlanMode
    if (tool === EXIT_PLAN_MODE_V2_TOOL_NAME && permissionMode === 'plan') return true;
    
    // 禁止列表检查
    if (ALL_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false;
    if (!isBuiltIn && CUSTOM_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false;
    
    // 异步模式白名单检查
    if (isAsync && !ASYNC_AGENT_ALLOWED_TOOLS.has(tool.name)) return false;
    
    return true;
  });
}
```

Sources: [agentToolUtils.ts#L70-L116](tools/AgentTool/agentToolUtils.ts#L70-L116)

### 权限模式传播

智能体的权限模式（`auto`、`bypass`、`plan`）决定了其工具执行的行为方式：

| 权限模式 | 描述 | 适用场景 |
|----------|------|----------|
| `auto` | 标准权限提示 | 普通子智能体 |
| `bypass` | 绕过权限确认 | 信任的辅助智能体 |
| `plan` | 需要计划批准 | 关键操作确认 |

Sources: [runAgent.ts#L340-L345](tools/AgentTool/runAgent.ts#L340-L345)

## 资源清理与生命周期终止

### 清理钩子注册

每个智能体在注册时都会注册清理函数，确保资源被正确释放：

```typescript
const unregisterCleanup = registerCleanup(async () => {
  killAsyncAgent(agentId, setAppState);
});
```

### runAgent 终止清理

`runAgent` 的 `finally` 块执行完整的资源清理：

```typescript
finally {
  // 1. 清理 Agent 专用 MCP 服务器
  await mcpCleanup();
  
  // 2. 清理会话钩子
  if (agentDefinition.hooks) {
    clearSessionHooks(rootSetAppState, agentId);
  }
  
  // 3. 清理提示缓存追踪
  if (feature('PROMPT_CACHE_BREAK_DETECTION')) {
    cleanupAgentTracking(agentId);
  }
  
  // 4. 释放文件状态缓存内存
  agentToolUseContext.readFileState.clear();
  
  // 5. 注销 Perfetto 追踪条目
  unregisterPerfettoAgent(agentId);
  
  // 6. 清理 Bash 任务（防止僵尸进程）
  killShellTasksForAgent(agentId, toolUseContext.getAppState, rootSetAppState);
  
  // 7. 清理 Monitor MCP 任务
  if (feature('MONITOR_TOOL')) {
    mcpMod.killMonitorMcpTasksForAgent(...);
  }
}
```

Sources: [runAgent.ts#L816-L858](tools/AgentTool/runAgent.ts#L816-L858)

## 工作树隔离

### 工作树创建与清理

当智能体使用 `isolation: "worktree"` 参数时，系统为其创建临时的 Git 工作树：

```typescript
const worktreeInfo = await createAgentWorktree(
  agentId,
  cwd ?? getCwd(),
  selectedAgent.agentType
);

// 清理逻辑
const cleanupWorktreeIfNeeded = async () => {
  if (hookBased) return { worktreePath }; // Hook 模式保留工作树
  
  if (headCommit) {
    const changed = await hasWorktreeChanges(worktreePath, headCommit);
    if (!changed) {
      await removeAgentWorktree(worktreePath, worktreeBranch, gitRoot);
      return {};
    }
  }
  return { worktreePath, worktreeBranch }; // 有变更时保留
};
```

Sources: [AgentTool.tsx#L560-L685](tools/AgentTool/AgentTool.tsx#L560-L685)

## SDK 集成

### 进度事件推送

SDK 消费者通过 `emitTaskProgress` 接收智能体进度更新：

```typescript
emitTaskProgress({
  taskId,
  toolUseId,
  description: progress.lastActivity?.activityDescription ?? description,
  startTime,
  totalTokens: progress.tokenCount,
  toolUses: progress.toolUseCount,
  lastToolName,
});
```

此功能由 GrowthBook 特性标志 `sdk_agent_progress_summaries` 控制，仅在 SDK 消费者明确启用时推送。

Sources: [LocalAgentTask.tsx#L387-L411](tasks/LocalAgentTask/LocalAgentTask.tsx#L387-L411)

## 任务与下一个主题

本地智能体任务系统通过统一的任务框架（`Task` 接口）与远程智能体共享抽象层，但其执行发生在当前进程中。与之相对的 [远程智能体任务](14-yuan-cheng-zhi-neng-ti-ren-wu) 在独立的远程环境中运行，适用于资源密集型或需要强隔离的场景。

在理解完本地和远程智能体后，推荐继续阅读 [智能体通信与权限](15-zhi-neng-ti-tong-xin-yu-quan-xian)，了解智能体间消息传递（SendMessage）和权限管理机制。
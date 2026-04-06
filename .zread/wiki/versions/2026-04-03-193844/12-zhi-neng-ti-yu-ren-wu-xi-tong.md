智能体（Agent）与任务（Task）系统是 Claude Code 多智能体协作能力的核心基础设施。本系统支持本地后台智能体、远程执行智能体、进程内队友（In-Process Teammate）等多种执行模式，通过统一的任务框架实现状态管理、进度追踪和生命周期控制。

## 系统架构概览

```mermaid
graph TB
    subgraph "任务入口层"
        AT[AgentTool 工具]
        TT[TeammateTool 工具]
    end
    
    subgraph "任务类型层"
        LAT[LocalAgentTask<br/>本地后台智能体]
        RAT[RemoteAgentTask<br/>远程智能体]
        IPT[InProcessTeammateTask<br/>进程内队友]
        DT[DreamTask<br/>自动记忆整合]
    end
    
    subgraph "任务框架层"
        TF[Task Framework<br/>任务注册/状态更新]
        TP[Task Progress<br/>进度追踪]
        TK[Task Kill<br/>生命周期终止]
    end
    
    subgraph "智能体执行层"
        RA[runAgent<br/>异步执行核心]
        IP[inProcessRunner<br/>进程内执行器]
    end
    
    AT --> LAT
    AT --> RAT
    TT --> IPT
    LAT --> TF
    RAT --> TF
    IPT --> TF
    LAT --> RA
    IPT --> IP
    IP --> RA
    TF --> TP
    TK --> TF
```

## 核心类型定义

任务系统以类型安全的方式定义所有任务状态，通过 `Task.ts` 中的核心类型构建统一的任务抽象：

| 类型 | 用途 | 任务前缀 |
|------|------|----------|
| `local_bash` | 本地 Shell 任务 | `b` |
| `local_agent` | 本地后台智能体 | `a` |
| `remote_agent` | 远程执行智能体 | `r` |
| `in_process_teammate` | 进程内队友 | `t` |
| `local_workflow` | 本地工作流 | `w` |
| `monitor_mcp` | MCP 监控任务 | `m` |
| `dream` | 自动记忆整合 | `d` |

```typescript
// Task.ts - 任务状态基类
export type TaskStateBase = {
  id: string
  type: TaskType
  status: TaskStatus  // 'pending' | 'running' | 'completed' | 'failed' | 'killed'
  description: string
  toolUseId?: string
  startTime: number
  endTime?: number
  outputFile: string
  outputOffset: number
  notified: boolean
}

// 任务ID生成：36进制编码，前缀+8随机字符
export function generateTaskId(type: TaskType): string {
  const prefix = getTaskIdPrefix(type)  // e.g., 'a' for local_agent
  const bytes = randomBytes(8)
  let id = prefix
  for (let i = 0; i < 8; i++) {
    id += TASK_ID_ALPHABET[bytes[i]! % TASK_ID_ALPHABET.length]
  }
  return id  // e.g., "a3f2c1d0e5b7"
}
```

Sources: [Task.ts](Task.ts#L1-L126)

## 本地后台智能体（LocalAgentTask）

本地后台智能体是最常用的任务类型，运行在独立的工作目录或 Git worktree 中：

```mermaid
sequenceDiagram
    participant Parent as 父智能体
    participant AT as AgentTool
    participant LAT as LocalAgentTask
    participant RA as runAgent
    participant Tools as 工具池
    
    Parent->>AT: AgentTool({prompt, run_in_background: true})
    AT->>LAT: registerAsyncAgent()
    LAT->>LAT: registerTask() → AppState
    AT-->>Parent: {status: 'async_launched', agentId}
    
    LAT->>RA: runAgent() in background
    RA->>Tools: 过滤工具池
    loop 异步执行循环
        RA->>RA: API 调用 + 工具执行
        RA->>LAT: updateProgressFromMessage()
        LAT->>LAT: updateTaskState() → AppState
    end
    
    alt 任务完成
        RA->>LAT: completeAgentTask()
        LAT->>LAT: enqueueAgentNotification()
        LAT-->>Parent: 任务完成消息通知
    else 任务失败
        RA->>LAT: failAgentTask()
    end
```

### 进度追踪机制

LocalAgentTask 实现了精细的进度追踪，用于在 UI 中显示智能体活动：

```typescript
// LocalAgentTask.tsx - 进度追踪器
export type ProgressTracker = {
  toolUseCount: number
  latestInputTokens: number      // API 累计值
  cumulativeOutputTokens: number // 每轮求和
  recentActivities: ToolActivity[]
}

export type ToolActivity = {
  toolName: string
  input: Record<string, unknown>
  activityDescription?: string
  isSearch?: boolean   // Grep, Glob 等
  isRead?: boolean     // Read, cat 等
}

// 从消息更新进度
export function updateProgressFromMessage(
  tracker: ProgressTracker,
  message: Message,
  resolveActivityDescription?: ActivityDescriptionResolver,
  tools?: Tools
): void {
  if (message.type !== 'assistant') return
  
  const usage = message.message.usage
  tracker.latestInputTokens = usage.input_tokens + 
    (usage.cache_creation_input_tokens ?? 0) + 
    (usage.cache_read_input_tokens ?? 0)
  tracker.cumulativeOutputTokens += usage.output_tokens
  
  for (const content of message.message.content) {
    if (content.type === 'tool_use') {
      tracker.toolUseCount++
      // 分类搜索/读取操作
      const classification = tools 
        ? getToolSearchOrReadInfo(content.name, content.input, tools) 
        : undefined
      tracker.recentActivities.push({
        toolName: content.name,
        input: content.input as Record<string, unknown>,
        isSearch: classification?.isSearch,
        isRead: classification?.isRead
      })
    }
  }
}
```

Sources: [LocalAgentTask/LocalAgentTask.tsx](tasks/LocalAgentTask/LocalAgentTask.tsx#L44-L130)

### 隔离模式支持

智能体支持在隔离的工作目录执行，防止对主工作区的意外修改：

```typescript
// worktree 隔离执行
if (config.isolation === 'worktree') {
  worktreePath = await createAgentWorktree(agentId)
}

// runAgent 中使用隔离目录
const runAgentParams = {
  worktreePath,  // 控制工作目录
  // ...
}
```

Sources: [AgentTool.tsx](tools/AgentTool/AgentTool.tsx#L800-L850)

## 远程智能体（RemoteAgentTask）

远程智能体在云端 CCR（Cloud Code Runtime）环境中执行，适用于长时间运行任务：

```typescript
// RemoteAgentTask.tsx - 远程任务状态
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent'
  remoteTaskType: RemoteTaskType  // 'remote-agent' | 'ultraplan' | 'ultrareview'
  sessionId: string
  command: string
  title: string
  todoList: TodoList
  log: SDKMessage[]
  pollStartedAt: number  // 用于超时计算
  isLongRunning?: boolean
  reviewProgress?: { stage: 'finding' | 'verifying' | 'synthesizing' }
  ultraplanPhase?: UltraplanPhase
}
```

### 任务完成检查器

远程任务通过注册完成检查器来判断任务是否已完成：

```typescript
export type RemoteTaskCompletionChecker = (
  remoteTaskMetadata: RemoteTaskMetadata | undefined
) => Promise<string | null>  // 返回完成消息或 null

// 注册检查器
export function registerCompletionChecker(
  remoteTaskType: RemoteTaskType,
  checker: RemoteTaskCompletionChecker
): void {
  completionCheckers.set(remoteTaskType, checker)
}

// 轮询循环中调用
async function checkRemoteTaskCompletion(taskId: string): Promise<void> {
  const task = getAppState().tasks[taskId]
  const checker = completionCheckers.get(task.remoteTaskType)
  if (!checker) return
  
  const result = await checker(task.remoteTaskMetadata)
  if (result) {
    completeRemoteTask(taskId, result)
  }
}
```

Sources: [RemoteAgentTask/RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L40-L100)

## 进程内队友（InProcessTeammateTask）

进程内队友运行在主进程的 AsyncLocalStorage 隔离上下文中，支持团队协作和实时通信：

```mermaid
sequenceDiagram
    participant Leader as 主导器
    participant ST as spawnInProcessTeammate
    participant IPC as InProcessTeammateContext
    participant IPR as inProcessRunner
    participant Mailbox as 邮箱系统
    
    Leader->>ST: spawnInProcessTeammate(config)
    ST->>IPC: createTeammateContext(identity)
    ST->>ST: registerTask() → AppState
    ST-->>Leader: {agentId, taskId, abortController}
    
    Leader->>IPR: startInProcessTeammate()
    IPR->>IPR: runWithTeammateContext()
    
    loop 执行循环
        IPR->>IPR: runAgent()
        IPR->>Mailbox: writeToMailbox(pendingMessage)
        IPR->>Leader: 通知 idle
        Leader->>Mailbox: readMailbox()
        Leader->>IPR: 注入响应
    end
    
    alt Plan Mode
        IPR->>Leader: createPermissionRequest()
        Leader->>IPR: plan approval
    end
```

### 任务状态结构

```typescript
// InProcessTeammateTask/types.ts
export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  
  // 身份信息
  identity: TeammateIdentity  // agentId, agentName, teamName
  
  // 执行配置
  prompt: string
  model?: string
  selectedAgent?: AgentDefinition
  
  // 权限模式
  permissionMode: PermissionMode
  awaitingPlanApproval: boolean
  
  // 状态
  isIdle: boolean
  shutdownRequested: boolean
  pendingUserMessages: string[]  // 待处理消息队列
  
  // 对话历史（UI 展示用，限制 50 条）
  messages?: Message[]
  
  // 进度追踪
  lastReportedToolCount: number
  lastReportedTokenCount: number
}

// 消息数组上限，防止内存膨胀
export const TEAMMATE_MESSAGES_UI_CAP = 50
```

Sources: [InProcessTeammateTask/types.ts](tasks/InProcessTeammateTask/types.ts#L1-L122)

### 进程内执行器

inProcessRunner 实现了完整的智能体执行循环，集成权限管理和邮箱通信：

```typescript
// inProcessRunner.ts - 核心执行循环
async function runInProcessTeammate(
  taskId: string,
  taskState: InProcessTeammateTaskState,
  identity: TeammateIdentity,
  abortController: AbortController
): Promise<void> {
  // 创建权限检查函数（询问主导器）
  const canUseTool = createInProcessCanUseTool(identity, abortController)
  
  // 运行智能体
  const result = await runAgent({
    agentDefinition: taskState.selectedAgent ?? GENERAL_PURPOSE_AGENT,
    promptMessages: [createUserMessage({ content: taskState.prompt })],
    toolUseContext,
    canUseTool,
    // ...
  })
  
  // 更新任务状态
  if (result.status === 'completed') {
    updateTaskState(taskId, setAppState, t => ({
      ...t,
      status: 'completed',
      result
    }))
  }
}
```

Sources: [utils/swarm/inProcessRunner.ts](utils/swarm/inProcessRunner.ts#L100-L250)

## 任务框架（Task Framework）

任务框架提供了统一的注册、状态更新和生命周期管理接口：

```typescript
// utils/task/framework.ts

// 标准轮询间隔
export const POLL_INTERVAL_MS = 1000

// 终止任务显示延迟（3秒后清除）
export const STOPPED_DISPLAY_MS = 3_000

// Panel 宽限期（30秒后清除已终止的本地智能体）
export const PANEL_GRACE_MS = 30_000

// 注册任务到 AppState
export function registerTask(
  task: TaskState,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const existing = prev.tasks[task.id]
    // 保留 UI 状态（retain, messages 等）
    const merged = existing && 'retain' in existing
      ? { ...task, retain: existing.retain, ... }
      : task
    return { ...prev, tasks: { ...prev.tasks, [task.id]: merged } }
  })
}

// 类型安全的任务状态更新
export function updateTaskState<T extends TaskState>(
  taskId: string,
  setAppState: SetAppState,
  updater: (task: T) => T
): void {
  setAppState(prev => {
    const task = prev.tasks?.[taskId] as T | undefined
    if (!task) return prev
    const updated = updater(task)
    if (updated === task) return prev  // 无变化，跳过
    return {
      ...prev,
      tasks: { ...prev.tasks, [taskId]: updated }
    }
  })
}
```

Sources: [utils/task/framework.ts](utils/task/framework.ts#L1-L100)

## 内置智能体定义

系统通过 frontmatter 驱动的配置支持可扩展的智能体定义：

```typescript
// tools/AgentTool/loadAgentsDir.ts
export type AgentDefinition = {
  agentType: string
  whenToUse: string
  tools?: string[]           // 允许的工具列表
  disallowedTools?: string[] // 禁止的工具列表
  skills?: string[]           // 预加载的技能
  mcpServers?: AgentMcpServerSpec[]  // MCP 服务器
  hooks?: HooksSettings       // 钩子配置
  model?: string              // 模型选择
  permissionMode?: PermissionMode  // 权限模式
  maxTurns?: number           // 最大轮数
  isolation?: 'worktree' | 'remote'  // 隔离模式
  memory?: AgentMemoryScope    // 持久化记忆
  // ...
}

// 内置智能体
export function getBuiltInAgents(): AgentDefinition[] {
  const agents = [GENERAL_PURPOSE_AGENT, STATUSLINE_SETUP_AGENT]
  
  if (areExplorePlanAgentsEnabled()) {
    agents.push(EXPLORE_AGENT, PLAN_AGENT)
  }
  
  // 非 SDK 入口点包含代码指南智能体
  if (isNonSdkEntrypoint) {
    agents.push(CLAUDE_CODE_GUIDE_AGENT)
  }
  
  return agents
}
```

Sources: [tools/AgentTool/builtInAgents.ts](tools/AgentTool/builtInAgents.ts#L1-L73)

## Fork 子智能体机制

Fork 机制允许智能体创建继承完整上下文的子进程：

```typescript
// forkSubagent.ts
export const FORK_AGENT = {
  agentType: FORK_SUBAGENT_TYPE,
  tools: ['*'],
  useExactTools: true,        // 使用父进程精确工具池
  permissionMode: 'bubble',  // 权限气泡到父终端
  model: 'inherit',           // 继承父模型
  getSystemPrompt: () => ''
}

// 构建分叉消息（保持缓存共享）
export function buildForkedMessages(
  directive: string,
  assistantMessage: AssistantMessage
): MessageType[] {
  const toolUseBlocks = assistantMessage.message.content.filter(
    (block): block is BetaToolUseBlock => block.type === 'tool_use'
  )
  
  // 所有工具结果使用相同占位符，保证缓存命中
  const toolResultBlocks = toolUseBlocks.map(block => ({
    type: 'tool_result' as const,
    tool_use_id: block.id,
    content: [{ type: 'text', text: FORK_PLACEHOLDER_RESULT }]
  }))
  
  return [
    fullAssistantMessage,
    createUserMessage({ content: [...toolResultBlocks, directiveText] })
  ]
}
```

Sources: [tools/AgentTool/forkSubagent.ts](tools/AgentTool/forkSubagent.ts#L60-L150)

## 任务 UI 组件

UI 层通过 React 组件渲染任务状态和进度：

```typescript
// components/tasks/BackgroundTask.tsx
export function BackgroundTask({ task }: Props) {
  switch (task.type) {
    case 'local_bash':
      return <ShellProgress shell={task} />
    case 'local_agent':
      return (
        <Text>
          {truncate(task.description, 40)}
          <TaskStatusText status={task.status} />
        </Text>
      )
    case 'in_process_teammate':
      return (
        <TeammateSpinnerTree teammates={[task]} />
      )
    case 'dream':
      return <DreamSpinner task={task} />
  }
}
```

Sources: [components/tasks/BackgroundTask.tsx](components/tasks/BackgroundTask.tsx#L1-L150)

## 工具过滤与权限控制

智能体工具池通过多层过滤确保安全隔离：

```typescript
// agentToolUtils.ts
export function filterToolsForAgent({
  tools,
  isBuiltIn,
  isAsync,
  permissionMode
}: FilterParams): Tools {
  return tools.filter(tool => {
    // MCP 工具始终允许
    if (tool.name.startsWith('mcp__')) return true
    
    // 禁止的工具列表
    if (ALL_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false
    
    // 自定义智能体额外禁止
    if (!isBuiltIn && CUSTOM_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false
    
    // 异步智能体限制工具集
    if (isAsync && !ASYNC_AGENT_ALLOWED_TOOLS.has(tool.name)) return false
    
    return true
  })
}
```

Sources: [tools/AgentTool/agentToolUtils.ts](tools/AgentTool/agentToolUtils.ts#L30-L80)

## 下一步

深入了解特定智能体执行模式：

- **[本地智能体任务](13-ben-di-zhi-neng-ti-ren-wu)** - 详解本地后台智能体的创建、恢复和进度管理
- **[远程智能体任务](14-yuan-cheng-zhi-neng-ti-ren-wu)** - 了解远程 CCR 执行和 ultrareview 集成
- **[智能体通信与权限](15-zhi-neng-ti-tong-xin-yu-quan-xian)** - 深入邮箱通信机制和权限桥接
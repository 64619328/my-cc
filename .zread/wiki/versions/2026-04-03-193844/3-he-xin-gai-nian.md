Claude Code 是一个功能强大的 AI 编程助手 CLI 工具，其核心架构围绕**工具系统**、**任务系统**、**命令系统**、**查询引擎**和**权限系统**等关键模块构建。理解这些核心概念是掌握 Claude Code 工作原理的基础。本文将详细介绍每个核心模块的设计理念、数据结构和它们之间的协作方式。

## 系统架构概览

Claude Code 采用分层架构设计，从上到下依次为：**命令层**（用户输入入口）→ **查询层**（核心推理引擎）→ **工具层**（执行具体操作）→ **系统层**（权限、安全、通信）。整个系统基于 React 和 TypeScript 构建，使用事件驱动的消息传递机制实现各模块间的解耦通信。

```mermaid
flowchart TB
    subgraph CommandLayer["命令层"]
        CLI[CLI 入口]
        Commands[命令系统]
        SlashCommands[斜杠命令]
    end
    
    subgraph QueryLayer["查询层"]
        QueryEngine["查询引擎<br/>query.ts"]
        MessageHandler["消息处理器"]
        ToolOrchestration["工具编排"]
    end
    
    subgraph ToolLayer["工具层"]
        BashTool["BashTool"]
        FileTools["文件工具"]
        AgentTool["AgentTool"]
        MCPTool["MCPTool"]
        TaskTools["任务工具"]
    end
    
    subgraph SystemLayer["系统层"]
        Permissions["权限系统"]
        MCP["MCP 客户端"]
        Bridge["桥接系统"]
        State["状态管理"]
    end
    
    CLI --> Commands
    Commands --> SlashCommands
    SlashCommands --> QueryEngine
    QueryEngine --> MessageHandler
    MessageHandler --> ToolOrchestration
    ToolOrchestration --> BashTool
    ToolOrchestration --> FileTools
    ToolOrchestration --> AgentTool
    ToolOrchestration --> MCPTool
    ToolOrchestration --> TaskTools
    ToolOrchestration --> Permissions
    ToolOrchestration --> MCP
    ToolOrchestration --> Bridge
    QueryEngine --> State
```

Sources: [entrypoints/cli.tsx](entrypoints/cli.tsx#L1-L50), [query.ts](query.ts#L1-L100), [tools.ts](tools.ts#L1-L100)

## 工具系统 (Tool System)

工具系统是 Claude Code 与外部世界交互的核心接口。每个工具都是一个独立的模块，实现了 `Tool` 接口定义的行为和输出规范。工具系统支持多种工具类型，从基础的 **Bash 工具** 到复杂的 **Agent 工具**，形成了层次化的工具生态。

### 工具类型分类

| 类别 | 工具名称 | 功能描述 | 源码位置 |
|------|----------|----------|----------|
| **文件操作** | FileReadTool | 读取文件内容 | [FileReadTool](tools/FileReadTool/FileReadTool.ts) |
| | FileEditTool | 编辑文件 | [FileEditTool](tools/FileEditTool/FileEditTool.ts) |
| | FileWriteTool | 写入文件 | [FileWriteTool](tools/FileWriteTool/FileWriteTool.ts) |
| | GlobTool | 文件模式匹配 | [GlobTool](tools/GlobTool/GlobTool.ts) |
| | GrepTool | 文本搜索 | [GrepTool](tools/GrepTool/GrepTool.ts) |
| **Shell 执行** | BashTool | 执行 Bash 命令 | [BashTool](tools/BashTool/BashTool.tsx#L1-L150) |
| | PowerShellTool | 执行 PowerShell | [PowerShellTool](tools/PowerShellTool/PowerShellTool.tsx) |
| **智能体** | AgentTool | 启动子智能体 | [AgentTool](tools/AgentTool/AgentTool.tsx#L1-L150) |
| | TaskCreateTool | 创建任务 | [TaskCreateTool](tools/TaskCreateTool/TaskCreateTool.ts) |
| | TaskStopTool | 停止任务 | [TaskStopTool](tools/TaskStopTool/TaskStopTool.ts) |
| **外部集成** | MCPTool | MCP 协议工具 | [MCPTool](tools/MCPTool/MCPTool.ts) |
| | WebFetchTool | HTTP 请求 | [WebFetchTool](tools/WebFetchTool/WebFetchTool.ts) |
| | WebSearchTool | 网络搜索 | [WebSearchTool](tools/WebSearchTool/WebSearchTool.ts) |

### 工具接口定义

所有工具必须实现 `Tool` 接口，该接口定义了工具的名称、输入模式、输出模式、执行逻辑等核心属性。工具的输入输出使用 **Zod** 进行类型验证，确保与 AI 模型交互时的类型安全。

```typescript
// Tool.ts 中的核心类型定义
export type Tool = {
  name: string
  description: string
  inputSchema: z.ZodType
  outputSchema: z.ZodType
  isEnabled: () => boolean
  isConcurrencySafe?: (input: unknown) => boolean
  renderToolUse?: (input: unknown) => React.ReactNode
  renderToolResult?: (result: unknown) => React.ReactNode
  execute: (
    input: unknown,
    context: ToolUseContext
  ) => Promise<ToolResultBlockParam[]>
}
```

Sources: [Tool.ts](Tool.ts#L1-L100)

### 工具编排机制

工具编排器负责协调多个工具的执行顺序和并发策略。系统将工具分为**读安全**和**非读安全**两类，读安全工具可以并行执行以提高效率，而非读安全工具必须串行执行以避免副作用冲突。

```mermaid
flowchart LR
    subgraph Partitioning["工具分区"]
        ReadSafe["读安全工具"]
        WriteUnsafe["写操作工具"]
    end
    
    subgraph Execution["执行策略"]
        Parallel["并行执行<br/>最多10个"]
        Serial["串行执行"]
    end
    
    ToolCalls --> Partitioning
    Partitioning --> ReadSafe --> Parallel
    Partitioning --> WriteUnsafe --> Serial
```

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L1-L100)

## 任务系统 (Task System)

任务系统管理 Claude Code 中的所有后台和前台任务。任务可以是本地 Shell 命令、本地智能体、远程智能体或进程内队友等多种类型。系统通过统一的任务接口实现不同类型任务的生命周期管理。

### 任务类型

```typescript
// Task.ts 中的任务类型定义
export type TaskType =
  | 'local_bash'        // 本地 Bash 命令
  | 'local_agent'       // 本地智能体
  | 'remote_agent'      // 远程智能体
  | 'in_process_teammate' // 进程内队友
  | 'local_workflow'    // 本地工作流
  | 'monitor_mcp'       // MCP 监控
  | 'dream'             // 梦幻任务
```

Sources: [Task.ts](Task.ts#L1-L50)

### 任务状态机

每个任务都遵循统一的状态转换规则。任务从 `pending` 状态开始，经过 `running` 状态，最终到达 `completed`、`failed` 或 `killed` 终态。终态任务不会被进一步处理，系统会自动清理相关资源。

```mermaid
stateDiagram-v2
    [*] --> pending: 创建任务
    pending --> running: 开始执行
    running --> completed: 正常完成
    running --> failed: 执行错误
    running --> killed: 被强制终止
    completed --> [*]
    failed --> [*]
    killed --> [*]
```

Sources: [Task.ts](Task.ts#L10-L25)

### 任务状态结构

```typescript
// Task.ts 中的任务状态基类
export type TaskStateBase = {
  id: string              // 任务唯一标识
  type: TaskType          // 任务类型
  status: TaskStatus     // 当前状态
  description: string    // 任务描述
  toolUseId?: string     // 关联的工具调用ID
  startTime: number       // 开始时间戳
  endTime?: number        // 结束时间戳
  totalPausedMs?: number  // 暂停总时长
  outputFile: string      // 输出文件路径
  outputOffset: number   // 输出偏移量
  notified: boolean      // 是否已通知用户
}
```

Sources: [Task.ts](Task.ts#L50-L70)

## 查询引擎 (Query Engine)

查询引擎是 Claude Code 的核心推理引擎，负责处理用户输入、调用工具、生成响应。引擎采用流式处理模式，支持实时显示 AI 的思考过程和工具执行进度。

### 查询流程

```mermaid
sequenceDiagram
    participant User as 用户输入
    participant Query as 查询引擎
    participant Tools as 工具编排器
    participant API as Claude API
    
    User->>Query: 用户消息
    Query->>API: 发送消息列表
    API-->>Query: 流式响应
    Query->>Tools: 执行工具调用
    Tools-->>Query: 工具结果
    Query->>API: 继续对话
    API-->>Query: 最终响应
    Query-->>User: 返回结果
```

Sources: [query.ts](query.ts#L1-L150)

### 查询参数

```typescript
export type QueryParams = {
  messages: Message[]                    // 对话历史
  systemPrompt: SystemPrompt             // 系统提示词
  userContext: { [k: string]: string }   // 用户上下文
  systemContext: { [k: string]: string } // 系统上下文
  canUseTool: CanUseToolFn               // 工具使用权限检查
  toolUseContext: ToolUseContext         // 工具执行上下文
  querySource: QuerySource               // 查询来源追踪
  maxOutputTokensOverride?: number       // 最大输出令牌
  taskBudget?: { total: number }         // 任务预算
}
```

Sources: [query.ts](query.ts#L140-L180)

## 命令系统 (Command System)

命令系统处理用户通过命令行界面输入的各种指令。命令分为内置命令、插件命令和技能命令三类，支持通过斜杠 (`/`) 快捷触发。

### 命令类型

| 命令类型 | 前缀 | 示例 | 描述 |
|----------|------|------|------|
| 内置命令 | `/` | `/help`, `/config` | Claude Code 内置功能 |
| 插件命令 | `/` | `/plugin install` | 第三方插件提供 |
| 技能命令 | `/` | `/skill` | 技能系统提供 |
| 斜杠命令 | `/` | `/commit`, `/diff` | 常用操作快捷方式 |

Sources: [commands.ts](commands.ts#L1-L100)

### 命令注册机制

命令通过统一的 `Command` 接口注册，系统支持懒加载以优化启动性能。命令可以声明为 `prompt` 类型（需要 AI 处理）或 `immediate` 类型（直接执行）。

```typescript
export type Command = {
  type: 'prompt' | 'immediate'
  name: string
  description: string
  contentLength: number
  progressMessage?: string
  source: 'builtin' | 'plugin' | 'skill'
  getPromptForCommand?: (
    args: string[],
    context: CommandContext
  ) => Promise<string>
  run?: (args: string[]) => Promise<void>
}
```

Sources: [commands.ts](commands.ts#L150-L200)

## 权限系统 (Permission System)

权限系统确保 Claude Code 的操作安全可控。用户可以配置不同的权限模式，定义白名单和黑名单规则，系统根据规则自动决策是否允许特定操作。

### 权限模式

```typescript
// types/permissions.ts 中的权限模式定义
export type PermissionMode = 
  | 'default'           // 默认模式，需用户确认
  | 'plan'             // 计划模式，编辑需确认
  | 'acceptEdits'      // 自动接受编辑
  | 'bypassPermissions' // 绕过权限检查
  | 'dontAsk'          // 不询问，自动决策
  | 'auto'             // 自动模式（分类器决策）
```

Sources: [types/permissions.ts](types/permissions.ts#L1-L50)

### 权限规则

权限规则定义了谁（哪个来源）可以允许或拒绝特定工具的使用。规则按优先级从高到低依次为：CLI 参数 > 命令 > 会话 > 用户设置 > 项目设置 > 本地设置。

```typescript
export type PermissionRule = {
  source: PermissionRuleSource  // 规则来源
  ruleBehavior: PermissionBehavior  // 'allow' | 'deny' | 'ask'
  ruleValue: PermissionRuleValue  // { toolName, ruleContent? }
}
```

Sources: [types/permissions.ts](types/permissions.ts#L60-L80)

## MCP 协议集成 (MCP Integration)

Model Context Protocol (MCP) 是 Claude Code 连接外部工具和服务的重要协议。系统实现了完整的 MCP 客户端，支持stdio、SSE、HTTP、WebSocket等多种传输方式。

### MCP 架构

```mermaid
flowchart TB
    subgraph ClaudeCode["Claude Code"]
        MCPClient["MCP 客户端<br/>services/mcp/client.ts"]
        MCPTool["MCPTool"]
    end
    
    subgraph MCPServers["MCP 服务器"]
        StdioServer["Stdio 服务器"]
        SSEServer["SSE 服务器"]
        HTTPServer["HTTP 服务器"]
        WebSocketServer["WebSocket 服务器"]
    end
    
    MCPClient --> MCPTool
    MCPClient <--> StdioServer
    MCPClient <--> SSEServer
    MCPClient <--> HTTPServer
    MCPClient <--> WebSocketServer
```

Sources: [services/mcp/client.ts](services/mcp/client.ts#L1-L150), [services/mcp/types.ts](services/mcp/types.ts#L1-L100)

### MCP 配置类型

```typescript
// services/mcp/types.ts 中的传输类型定义
export type Transport = 'stdio' | 'sse' | 'sse-ide' | 'http' | 'ws' | 'sdk'

export type McpServerConnection = {
  name: string
  transport: Transport
  status: 'connecting' | 'connected' | 'disconnected' | 'error'
  tools: MCPTool[]
  resources: ServerResource[]
}
```

Sources: [services/mcp/types.ts](services/mcp/types.ts#L1-L50)

## 桥接系统 (Bridge System)

桥接系统实现 Claude Code 与远程服务（如 claude.ai）的通信。通过 WebSocket 传输，支持远程控制、会话同步、权限委托等功能。

### 桥接模式

| 模式 | 描述 | 使用场景 |
|------|------|----------|
| 单会话 | 每次连接创建新会话 | 临时远程操作 |
| 工作树 | 持久服务器，每个会话隔离 | 团队协作 |
| 同目录 | 持久服务器，共享目录 | 共享工作环境 |

Sources: [bridge/types.ts](bridge/types.ts#L1-L80)

### 桥接状态

```typescript
export type BridgeConfig = {
  dir: string                    // 工作目录
  machineName: string           // 机器名称
  branch: string               // Git 分支
  maxSessions: number          // 最大会话数
  spawnMode: SpawnMode         // 启动模式
  sandbox: boolean             // 是否沙箱模式
  bridgeId: string             // 桥接实例ID
  workerType: BridgeWorkerType // 工作器类型
}
```

Sources: [bridge/types.ts](bridge/types.ts#L50-L100)

## 状态管理 (State Management)

Claude Code 使用 React 的状态管理模式，通过统一的 `AppState` 管理全局状态。状态通过 Context Provider 分发到各个组件，支持响应式更新。

### AppState 结构

```typescript
// state/AppStateStore.ts 中的状态定义
export type AppState = DeepImmutable<{
  settings: SettingsJson              // 用户设置
  verbose: boolean                    // 详细模式
  mainLoopModel: ModelSetting         // 主循环模型
  toolPermissionContext: ToolPermissionContext  // 权限上下文
  tasks: TaskState[]                 // 任务列表
  messages: Message[]                 // 消息历史
  mcpClients: MCPServerConnection[]   // MCP 客户端连接
}>
```

Sources: [state/AppStateStore.ts](state/AppStateStore.ts#L1-L100)

### 状态提供器

```mermaid
flowchart TB
    subgraph Providers["React Context Providers"]
        AppStateProvider["AppStateProvider"]
        MailboxProvider["MailboxProvider"]
        VoiceProvider["VoiceProvider"]
    end
    
    AppStateProvider --> MailboxProvider
    MailboxProvider --> VoiceProvider
    VoiceProvider --> App["应用组件"]
```

Sources: [state/AppState.tsx](state/AppState.tsx#L1-L80)

## 上下文系统 (Context System)

上下文系统为 AI 模型提供必要的环境信息，包括 Git 状态、内存文件、系统配置等。上下文在会话开始时收集并缓存在内存中。

### 上下文收集

```typescript
// context.ts 中的上下文获取函数
export const getSystemContext = memoize(async (): Promise<{
  [k: string]: string
}> => {
  // 获取 Git 状态
  const gitStatus = await getGitStatus()
  return {
    ...(gitStatus && { gitStatus }),
    cacheBreaker: `[CACHE_BREAKER: ${injection}]`
  }
})

export const getUserContext = memoize(async (): Promise<{
  [k: string]: string
}> => {
  // 获取 Claude.md 内存文件
  const claudeMd = getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))
  return {
    ...(claudeMd && { claudeMd }),
    currentDate: `Today's date is ${getLocalISODate()}.`
  }
})
```

Sources: [context.ts](context.ts#L1-L100)

## 压缩系统 (Compact System)

压缩系统管理对话历史的 token 消耗。当对话长度接近模型上下文窗口限制时，系统会自动压缩历史消息，保留关键信息同时减少 token 使用量。

### 压缩策略

| 策略 | 触发条件 | 压缩方式 |
|------|----------|----------|
| 微压缩 | 特定工具调用 | 单个工具结果摘要 |
| 自动压缩 | Token 超预算 | 消息重组 |
| 历史截断 | 上下文满 | 保留最近消息 |
| 摘要压缩 | 长时间会话 | AI 生成摘要 |

Sources: [services/compact/compact.ts](services/compact/compact.ts#L1-L100)

## 核心概念关系图

```mermaid
flowchart TB
    subgraph Core["核心模块"]
        Query["查询引擎"]
        Tools["工具系统"]
        Tasks["任务系统"]
        Permissions["权限系统"]
    end
    
    subgraph Integration["集成模块"]
        MCP["MCP 客户端"]
        Bridge["桥接系统"]
        Compact["压缩系统"]
    end
    
    subgraph Foundation["基础设施"]
        State["状态管理"]
        Context["上下文系统"]
        Commands["命令系统"]
    end
    
    Commands --> Query
    Context --> Query
    Query --> Tools
    Query --> Permissions
    Tasks --> State
    State --> Tools
    State --> Bridge
    MCP --> Tools
    Bridge --> State
    Compact --> Context
    Permissions --> Tools
```

## 延伸阅读

Claude Code 的核心概念涵盖了从用户输入处理到工具执行的完整链路。深入理解这些概念后，你可以继续探索：

- **[项目概述](1-xiang-mu-gai-shu)** - 了解项目的整体结构和目标
- **[快速开始](2-kuai-su-kai-shi)** - 开始你的第一个 Claude Code 任务
- **[工具系统](8-gong-ju-xi-tong)** - 深入了解工具的注册和执行机制
- **[智能体与任务系统](12-zhi-neng-ti-yu-ren-wu-xi-tong)** - 探索多智能体协作模式
- **[权限与安全系统](19-quan-xian-yu-an-quan-xi-tong)** - 理解权限管理的实现细节
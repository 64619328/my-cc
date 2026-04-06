my-cc 是一个基于 Claude API 的智能编程助手框架，采用分层模块化架构设计。本文档深入剖析其核心技术架构，包括入口机制、状态管理、命令系统、工具系统、任务编排和通信层的设计理念与实现细节。

## 整体架构概览

my-cc 遵循**分层职责分离**原则，整体架构分为五个核心层次：

```mermaid
flowchart TB
    subgraph Entry["入口层 Entrypoints"]
        CLI["CLI CLI.tsx"]
        Init["init.ts 初始化"]
        Main["main.tsx 主入口"]
    end
    
    subgraph Core["核心层 Core"]
        QE["QueryEngine 查询引擎"]
        QM["query.ts 消息处理"]
        TM["Task.ts 任务基类"]
    end
    
    subgraph Services["服务层 Services"]
        MCP["MCP 客户端"]
        API["API 服务"]
        Analytics["分析服务"]
    end
    
    subgraph State["状态层 State"]
        Store["store.ts 响应式存储"]
        AppState["AppState 应用状态"]
    end
    
    subgraph UI["表现层 UI"]
        Components["React 组件"]
        REPL["REPL 交互界面"]
        Ink["Ink 终端渲染"]
    end
    
    Entry --> Core
    Core --> Services
    Services --> State
    State --> UI
    UI --> Core
```

**架构特征总结**：

| 层次 | 核心职责 | 关键技术 |
|------|----------|----------|
| 入口层 | CLI解析、快速路径、初始化 | Commander.js、模块懒加载 |
| 核心层 | 查询编排、工具调度、任务管理 | AsyncGenerator、事件驱动 |
| 服务层 | 外部集成、协议实现 | MCP SDK、OpenTelemetry |
| 状态层 | 响应式状态、订阅分发 | Zustand风格Store |
| 表现层 | 终端UI、交互反馈 | React + Ink |

Sources: [main.tsx](main.tsx#L1-L50), [entrypoints/cli.tsx](entrypoints/cli.tsx#L1-L80), [QueryEngine.ts](QueryEngine.ts#L1-L150)

---

## 入口与初始化机制

### CLI 快速路径优化

my-cc 在 `entrypoints/cli.tsx` 中实现了**多级快速路径**策略，针对高频命令（如 `--version`）实现零依赖加载：

```typescript
// 快速路径：--version 完全不加载任何模块
if (args.length === 1 && (args[0] === '--version' || args[0] === '-v')) {
  console.log(`${MACRO.VERSION} (Claude Code)`);
  return;
}
```

这种设计将版本查询的启动时间降至毫秒级，同时通过 `feature('FEATURE_NAME')` 编译时常量实现**条件编译死代码消除(DEAD CODE ELIMINATION)**，确保外部构建不包含内部特性。

Sources: [entrypoints/cli.tsx](entrypoints/cli.tsx#L30-L45)

### 初始化链路

初始化流程 `entrypoints/init.ts` 采用**阶段式并行加载**策略：

1. **安全环境变量预加载**：在信任对话框显示前加载 `applySafeConfigEnvironmentVariables()`
2. **MDM/Keychain 异步预取**：与主流程并行执行设备管理设置读取
3. **网络连接预热**：TCP+TLS 握手与初始化逻辑并行（`preconnectAnthropicApi()`）
4. **功能特性延迟初始化**：遥测、分析、远程托管设置等按需加载

```typescript
// 初始化承诺模式：允许其他系统提前等待关键加载
if (isEligibleForRemoteManagedSettings()) {
  initializeRemoteManagedSettingsLoadingPromise()
}
```

Sources: [entrypoints/init.ts](entrypoints/init.ts#L40-L100)

---

## 状态管理系统

### 响应式 Store 设计

状态层采用极简的 **Zustand 风格响应式 Store** 实现（`state/store.ts`），核心仅 35 行代码：

```typescript
export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()

  return {
    getState: () => state,
    setState: (updater: (prev: T) => T) => {
      const prev = state
      const next = updater(prev)
      if (Object.is(next, prev)) return  // 浅比较优化
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },
    subscribe: (listener: Listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}
```

Sources: [state/store.ts](state/store.ts#L1-L35)

### 应用状态树

`AppState` 是全局单一状态源，包含会话、模型、权限、任务等核心状态：

```typescript
// 状态提供者层级
<AppStateProvider>
  <MailboxProvider>
    <VoiceProvider>    // VOICE_MODE 下启用
      {children}
    </VoiceProvider>
  </MailboxProvider>
</AppStateProvider>
```

通过 `useAppState(selector)` hook 实现**细粒度订阅**，避免不必要渲染：

```typescript
// 推荐模式：选择具体属性
const model = useAppState(s => s.mainLoopModel)

// 避免模式：返回新对象导致每次都触发渲染
const { model, status } = useAppState(s => ({ model: s.mainLoopModel, status: s.status }))
```

Sources: [state/AppState.tsx](state/AppState.tsx#L1-L200), [components/App.tsx](components/App.tsx#L1-L56)

---

## 命令系统架构

### 命令注册与分发

命令系统（`commands.ts`）采用**静态导入 + 条件编译**的混合模式：

```typescript
// 静态导入：所有构建都包含的基础命令
import addDir from './commands/add-dir/index.js'
import help from './commands/help/index.js'

// 条件编译：ANT 特性的命令
const agentsPlatform = process.env.USER_TYPE === 'ant'
  ? require('./commands/agents-platform/index.js').default
  : null

// 功能开关：GrowthBook 控制的特性
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null
```

命令分发通过 `getCommands()` 聚合，支持远程模式过滤：

```typescript
// 远程模式下过滤不适用的命令
export function filterCommandsForRemoteMode(commands: Command[]): Command[] {
  return commands.filter(cmd => !cmd.localOnly)
}
```

Sources: [commands.ts](commands.ts#L1-L150)

### 命令处理器模式

每个命令遵循统一结构：

```typescript
// 典型命令结构
commands/
  └── commandName/
      ├── index.ts       // 命令入口点
      ├── commandName.tsx // 主要实现（React组件或TS逻辑）
      └── validation.ts   // 参数验证
```

---

## 工具系统

### 工具注册与发现

工具系统（`tools.ts`）采用**工厂模式 + 延迟加载**：

```typescript
export function getTools(): Tools {
  return [
    AgentTool,
    BashTool,
    FileEditTool,
    // ... 其他核心工具
  ].filter(Boolean)
}

// 条件工具：按特性或环境按需加载
const cronTools = feature('AGENT_TRIGGERS')
  ? [CronCreateTool, CronDeleteTool, CronListTool]
  : []
```

**工具分类**：

| 类别 | 工具示例 | 特点 |
|------|----------|------|
| 文件操作 | FileReadTool, FileEditTool, FileWriteTool | 权限控制 |
| Shell执行 | BashTool, PowerShellTool | 安全性分类 |
| 智能体 | AgentTool | 子任务调度 |
| 协议集成 | MCPTool, LSPTool | 外部通信 |
| 计划控制 | EnterPlanModeTool, ExitPlanModeV2Tool | 状态转换 |

Sources: [tools.ts](tools.ts#L1-L100)

### 工具编排执行

工具执行层（`services/tools/toolOrchestration.ts`）实现**智能并发调度**：

```typescript
// 核心执行生成器
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(...)) {
    if (isConcurrencySafe) {
      // 读操作并发执行
      yield* runToolsConcurrently(blocks, ...)
    } else {
      // 写操作串行执行
      yield* runToolsSerially(blocks, ...)
    }
  }
}
```

**调度策略**：
- **读操作并发**：文件系统读取、Web搜索等可并行
- **写操作串行**：文件编辑、Shell命令等保序
- **最大并发数**：通过 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 配置，默认 10

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L1-L100)

---

## 任务系统

### 任务类型体系

任务系统（`tasks.ts`）定义统一的抽象接口：

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}

export type TaskType =
  | 'local_bash'      // 本地Shell任务
  | 'local_agent'     // 本地子智能体
  | 'remote_agent'    // 远程智能体
  | 'in_process_teammate' // 进程内队友
  | 'local_workflow'  // 本地工作流
  | 'monitor_mcp'     // MCP监控
  | 'dream'           // 梦境任务
```

### 任务状态追踪

每个任务维持独立状态，存储在 `AppState.tasks` 中：

```typescript
export type TaskStateBase = {
  id: string
  type: TaskType
  status: TaskStatus  // 'pending' | 'running' | 'completed' | 'failed' | 'killed'
  description: string
  startTime: number
  outputFile: string  // 磁盘输出路径
  notified: boolean   // UI通知状态
}
```

**后台任务判定**：

```typescript
export function isBackgroundTask(task: TaskState): boolean {
  if (task.status !== 'running' && task.status !== 'pending') return false
  if ('isBackgrounded' in task && task.isBackgrounded === false) return false
  return true
}
```

Sources: [tasks/types.ts](tasks/types.ts#L1-L47), [Task.ts](Task.ts#L1-L126)

---

## MCP 协议集成

### MCP 客户端架构

MCP 客户端（`services/mcp/client.ts`）支持多种传输协议：

```typescript
// 支持的传输类型
import { StdioClientTransport }    // 标准输入输出
import { SSEClientTransport }      // Server-Sent Events
import { StreamableHTTPClientTransport }  // HTTP流
import { WebSocketTransport }      // WebSocket
```

**连接管理**采用统一的 `MCPConnectionManager`，处理：
- 认证与令牌刷新（OAuth）
- 连接池与会话恢复
- 请求超时与重试

Sources: [services/mcp/client.ts](services/mcp/client.ts#L1-L100)

---

## 查询引擎

### QueryEngine 职责

`QueryEngine.ts` 是**用户交互与API调用的核心调度器**：

```typescript
export type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  // ... 其他配置
}
```

### 消息处理流程

消息处理核心逻辑（`query.ts`）实现**生成器模式**的流式处理：

```typescript
export async function* query(
  messages: Message[],
  config: QueryConfig,
): AsyncGenerator<StreamEvent, QueryResult> {
  // 1. 消息预处理（上下文构建）
  const systemPrompt = await buildSystemPrompt(messages)
  
  // 2. API调用与流式处理
  for await (const event of streamClaudeMessages(...)) {
    yield event  // 流式产出中间结果
    
    // 3. 工具执行调度
    if (event.type === 'tool_use') {
      yield* runTools(event.toolUses, ...)
    }
  }
}
```

**关键设计模式**：
- **AsyncGenerator**：支持流式输出与中间状态
- **上下文累积**：工具执行结果累积到下一轮对话
- **自动压缩**：上下文超限时自动触发压缩

Sources: [QueryEngine.ts](QueryEngine.ts#L1-L150), [query.ts](query.ts#L1-L100)

---

## 桥接与远程通信

### Bridge 架构

桥接层（`bridge/`）实现远程控制功能：

```typescript
// 核心功能
- bridgeMain.ts：主入口与生命周期管理
- bridgeApi.ts：API客户端与认证
- workSecret.ts：工作密钥与会话注册
- sessionRunner.ts：远程会话生成器
```

**会话管理**采用：
- WebSocket 长连接
- JWT 令牌自动刷新
- 指数退避重连策略

Sources: [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L1-L100)

---

## 组件渲染系统

### Ink 终端渲染

UI层基于 **Ink**（React 的终端实现）：

```mermaid
graph LR
    React["React 组件树"]
    Ink["Ink Reconciler"]
    Yoga["Yoga Layout 引擎"]
    Terminal["终端输出"]
    
    React --> Ink
    Ink --> Yoga
    Yoga --> Terminal
```

### REPL 主界面

`screens/REPL.tsx` 是交互式会话的主界面，负责：
- 消息列表渲染（`VirtualMessageList`）
- 输入处理与历史
- 快捷键绑定
- 任务状态指示器

Sources: [screens/REPL.tsx](screens/REPL.tsx#L1-L100)

---

## 总结

my-cc 架构设计的核心原则：

1. **分层解耦**：清晰的层次边界，每层职责单一
2. **特性开关**：编译时 + 运行时双重特性控制
3. **懒加载**：按需导入减少启动开销
4. **响应式**：统一的响应式状态管理模式
5. **流式处理**：AsyncGenerator 驱动的流式架构

这种架构使得框架既保持核心功能的稳定性，又能通过特性开关灵活支持 A/B 测试和灰度发布。

---

## 下一步

深入了解具体系统，建议继续阅读：

- [命令行入口与命令系统](5-ming-ling-xing-ru-kou-yu-ming-ling-xi-tong) — 命令注册与分发机制
- [工具系统](8-gong-ju-xi-tong) — 工具生态与编排策略
- [智能体与任务系统](12-zhi-neng-ti-yu-ren-wu-xi-tong) — 任务生命周期管理
- [MCP协议集成](16-mcpxie-yi-ji-cheng) — 外部协议扩展
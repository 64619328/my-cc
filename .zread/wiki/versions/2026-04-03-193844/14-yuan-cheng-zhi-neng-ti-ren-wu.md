远程智能体任务是 Claude Code 中用于在云端（Claude.ai）执行长时运行任务的机制。相比本地执行，远程任务能够利用云端资源处理计算密集型或耗时较长的操作，同时保持本地终端的响应性。

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L1-L856), [RemoteSessionManager.ts](remote/RemoteSessionManager.ts#L1-L344), [SessionsWebSocket.ts](remote/SessionsWebSocket.ts#L1-L405)

## 系统架构概览

远程智能体任务采用**事件驱动+轮询混合**的架构模式，核心组件包括任务注册器、状态轮询器、WebSocket 会话管理器以及 SDK 消息适配器。

```mermaid
flowchart TB
    subgraph 任务层["任务管理层"]
        RemoteAgentTask["RemoteAgentTask<br/>(任务定义)"]
        registerRemoteAgentTask["registerRemoteAgentTask<br/>(注册器)"]
        restoreRemoteAgentTasks["restoreRemoteAgentTasks<br/>(恢复器)"]
    end
    
    subgraph 通信层["通信层"]
        RemoteSessionManager["RemoteSessionManager<br/>(会话管理器)"]
        SessionsWebSocket["SessionsWebSocket<br/>(WebSocket客户端)"]
    end
    
    subgraph API层["API层"]
        pollRemoteSessionEvents["pollRemoteSessionEvents<br/>(事件轮询)"]
        sendEventToRemoteSession["sendEventToRemoteSession<br/>(消息发送)"]
        fetchSession["fetchSession<br/>(会话查询)"]
    end
    
    subgraph 适配层["适配层"]
        sdkMessageAdapter["sdkMessageAdapter<br/>(SDK消息适配器)"]
        convertSDKMessage["convertSDKMessage<br/>(消息转换)"]
    end
    
    subgraph 持久化层["持久化层"]
        RemoteAgentMetadata["RemoteAgentMetadata<br/>(元数据存储)"]
        TaskOutput["TaskOutput<br/>(输出持久化)"]
    end
    
    RemoteAgentTask --> registerRemoteAgentTask
    registerRemoteAgentTask --> RemoteSessionManager
    RemoteSessionManager --> SessionsWebSocket
    SessionsWebSocket --> pollRemoteSessionEvents
    RemoteSessionManager --> sendEventToRemoteSession
    RemoteSessionManager --> fetchSession
    pollRemoteSessionEvents --> sdkMessageAdapter
    sdkMessageAdapter --> convertSDKMessage
    registerRemoteAgentTask --> RemoteAgentMetadata
    registerRemoteAgentTask --> TaskOutput
    restoreRemoteAgentTasks --> RemoteAgentMetadata
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L399-L456), [RemoteSessionManager.ts](remote/RemoteSessionManager.ts#L1-L100)

## 任务状态定义

远程智能体任务的状态定义继承自 `TaskStateBase`，并扩展了远程场景特有的字段。

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;           // 任务类型
  remoteTaskMetadata?: RemoteTaskMetadata;  // 任务特定元数据
  sessionId: string;                        // CCR 会话 ID
  command: string;                          // 执行的命令
  title: string;                            // 任务标题
  todoList: TodoList;                       // 待办列表
  log: SDKMessage[];                        // 消息历史
  isLongRunning?: boolean;                  // 长运行标识
  pollStartedAt: number;                    // 轮询起始时间
  isRemoteReview?: boolean;                 // 评审任务标识
  isUltraplan?: boolean;                    // 计划任务标识
  reviewProgress?: {                        // 评审进度
    stage?: 'finding' | 'verifying' | 'synthesizing';
    bugsFound: number;
    bugsVerified: number;
    bugsRefuted: number;
  };
  ultraplanPhase?: Exclude<UltraplanPhase, 'running'>;
};
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L28-L78)

## 任务类型体系

系统支持多种远程任务类型，通过 `RemoteTaskType` 联合类型定义：

```typescript
const REMOTE_TASK_TYPES = [
  'remote-agent',     // 通用远程智能体
  'ultraplan',        // Ultraplan 计划任务
  'ultrareview',      // 代码评审任务
  'autofix-pr',       // 自动修复 PR 任务
  'background-pr'     // 后台 PR 任务
] as const;
export type RemoteTaskType = (typeof REMOTE_TASK_TYPES)[number];
```

每种任务类型都有其特有的生命周期和完成判定逻辑：

| 任务类型 | 完成信号 | 超时设置 | 特殊处理 |
|---------|---------|---------|---------|
| `remote-agent` | `result` 消息或稳定空闲 | 无 | 支持长运行模式 |
| `ultraplan` | ExitPlanMode 扫描 | 无 | 需配合 startDetachedPoll |
| `ultrareview` | `<remote-review>` 标签或 30 分钟 | 30 分钟 | 支持进度报告 |
| `autofix-pr` | PR 合并/关闭检测 | 无 | 需注册完成检查器 |
| `background-pr` | PR 状态变更 | 无 | 需注册完成检查器 |

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L80-L85), [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L580-L620)

## 会话生命周期管理

### RemoteSessionManager 核心职责

`RemoteSessionManager` 是远程会话管理的核心类，负责协调 WebSocket 订阅（接收消息）和 HTTP POST（发送用户消息）。

```typescript
export class RemoteSessionManager {
  private websocket: SessionsWebSocket | null = null;
  private pendingPermissionRequests: Map<string, SDKControlPermissionRequest> = new Map();

  constructor(
    private readonly config: RemoteSessionConfig,
    private readonly callbacks: RemoteSessionCallbacks,
  ) {}

  // 连接 WebSocket
  connect(): void;
  
  // 处理消息路由
  private handleMessage(message: SDKMessage | SDKControlRequest): void;
  
  // 响应权限请求
  respondToPermissionRequest(requestId: string, response: RemotePermissionResponse): void;
}
```

Sources: [RemoteSessionManager.ts](remote/RemoteSessionManager.ts#L65-L200)

### WebSocket 连接协议

SessionsWebSocket 实现与 CCR 后端的实时通信协议：

```mermaid
sequenceDiagram
    participant Client as SessionsWebSocket
    participant Server as CCR Backend
    
    Note over Client: 连接建立
    Client->>Server: WSS Connect<br/>/v1/sessions/ws/{id}/subscribe
    Server-->>Client: Connection Established
    
    Note over Client: 身份验证
    Client->>Server: Auth via Bearer Token
    Server-->>Client: Auth Success
    
    Note over Client: 消息接收循环
    loop 实时消息
        Server-->>Client: SDKMessage / ControlRequest
        Client->>Client: handleMessage()
    end
    
    Note over Client: 心跳保活
    Client->>Server: Ping (30s interval)
    Server-->>Client: Pong
    
    Note over Client: 重连机制
    alt 连接断开
        Client->>Client: 重连尝试 (最多5次)
        Client->>Server: 重新连接
    end
```

Sources: [SessionsWebSocket.ts](remote/SessionsWebSocket.ts#L50-L200)

### 连接重试策略

```typescript
const RECONNECT_DELAY_MS = 2000;      // 基础重连延迟 2 秒
const MAX_RECONNECT_ATTEMPTS = 5;      // 最多重试 5 次
const PING_INTERVAL_MS = 30000;         // 心跳间隔 30 秒
const MAX_SESSION_NOT_FOUND_RETRIES = 3; // 4001 错误重试次数
const PERMANENT_CLOSE_CODES = new Set([4003]); // 永久关闭码 (未授权)
```

Sources: [SessionsWebSocket.ts](remote/SessionsWebSocket.ts#L25-L50)

## 事件轮询机制

### pollRemoteSessionEvents 实现

轮询机制负责获取远程会话的增量事件：

```typescript
export async function pollRemoteSessionEvents(
  sessionId: string,
  afterId: string | null = null,
  opts?: { skipMetadata?: boolean }
): Promise<PollRemoteSessionResponse> {
  // 1. 获取认证令牌
  const accessToken = getClaudeAIOAuthTokens()?.accessToken;
  
  // 2. 分页获取事件 (最多 50 页)
  const MAX_EVENT_PAGES = 50;
  const sdkMessages: SDKMessage[] = [];
  let cursor = afterId;
  
  for (let page = 0; page < MAX_EVENT_PAGES; page++) {
    const response = await axios.get(eventsUrl, {
      params: cursor ? { after_id: cursor } : undefined
    });
    // 累积 SDK 消息
    for (const event of response.data.data) {
      if (event.type !== 'env_manager_log' && event.type !== 'control_response') {
        sdkMessages.push(event as SDKMessage);
      }
    }
    if (!response.data.has_more) break;
    cursor = response.data.last_id;
  }
  
  // 3. 获取会话元数据 (可选)
  if (!opts?.skipMetadata) {
    const sessionData = await fetchSession(sessionId);
    return { newEvents, lastEventId: cursor, branch, sessionStatus };
  }
  
  return { newEvents: sdkMessages, lastEventId: cursor };
}
```

Sources: [utils/teleport.tsx](utils/teleport.tsx#L633-L720)

### 轮询状态机

`startRemoteSessionPolling` 实现了完整的状态转换逻辑：

```mermaid
stateDiagram-v2
    [*] --> Starting: registerRemoteAgentTask()
    Starting --> Running: 首次 poll 完成
    Running --> Running: 新事件到达
    Running --> Completed: 检测到完成信号
    Running --> Failed: result.subtype !== 'success'
    Running --> Failed: 超时 (ultrareview: 30min)
    Running --> Running: idle 但不稳定
    Running --> Completed: 稳定空闲 + 条件满足
    
    note right of Running: 稳定空闲定义:<br/>连续 5 次 idle + 无日志增长
```

关键判定逻辑：

```typescript
// 稳定空闲检测
const STABLE_IDLE_POLLS = 5;
let consecutiveIdlePolls = 0;

if (response.sessionStatus === 'idle' && !logGrew && hasAnyOutput) {
  consecutiveIdlePolls++;
} else {
  consecutiveIdlePolls = 0;
}
const stableIdle = consecutiveIdlePolls >= STABLE_IDLE_POLLS;

// ultrareview 特殊完成条件
const hasSessionStartHook = accumulatedLog.some(
  m => m.type === 'system' && 
       m.hook_event === 'SessionStart'
);
const hasAssistantEvents = accumulatedLog.some(m => m.type === 'assistant');
const sessionDone = task.isRemoteReview && 
  (cachedReviewContent !== null || 
   !hasSessionStartHook && stableIdle && hasAssistantEvents);
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L486-L580)

## SDK 消息适配

### 消息类型转换

`sdkMessageAdapter` 负责将 CCR 后端发送的 SDK 格式消息转换为 REPL 内部消息格式：

```typescript
export function convertSDKMessage(
  msg: SDKMessage,
  opts?: ConvertOptions
): ConvertedMessage {
  switch (msg.type) {
    case 'assistant':
      return { type: 'message', message: convertAssistantMessage(msg) };
    
    case 'user':
      // 工具结果需要转换以便本地渲染
      if (opts?.convertToolResults && isToolResult) {
        return { type: 'message', message: createUserMessage(...) };
      }
      break;
    
    case 'system':
      switch (msg.subtype) {
        case 'result':
          return { type: 'message', message: convertResultMessage(msg) };
        case 'init':
          return { type: 'message', message: convertInitMessage(msg) };
        case 'status':
          return { type: 'message', message: convertStatusMessage(msg) };
        case 'tool_progress':
          return { type: 'message', message: convertToolProgressMessage(msg) };
        case 'compact_boundary':
          return { type: 'message', message: convertCompactBoundaryMessage(msg) };
      }
      break;
    
    case 'partial':
      return { type: 'stream_event', event: convertStreamEvent(msg) };
  }
  
  return { type: 'ignored' };
}
```

Sources: [sdkMessageAdapter.ts](remote/sdkMessageAdapter.ts#L100-L180)

### 消息类型映射表

| SDK 消息类型 | 转换为 | 说明 |
|-------------|--------|------|
| `assistant` | `Message.type: 'assistant'` | 助手响应消息 |
| `user` (tool_result) | `Message.type: 'user'` | 工具执行结果 |
| `system.result.success` | `Message.type: 'system'` | 成功结果 |
| `system.result.error` | `Message.type: 'system'` (warning) | 错误结果 |
| `system.init` | `Message.type: 'system'` | 会话初始化 |
| `system.status` | `Message.type: 'system'` | 状态更新 |
| `system.tool_progress` | `Message.type: 'system'` | 工具进度 |
| `system.compact_boundary` | `Message.type: 'system'` | 压缩边界 |
| `partial` | `StreamEvent` | 流式事件 |

Sources: [sdkMessageAdapter.ts](remote/sdkMessageAdapter.ts#L30-L130)

## 权限请求处理

远程会话的权限请求通过控制消息机制转发至本地处理：

```mermaid
sequenceDiagram
    participant CCR as CCR Backend
    participant RSM as RemoteSessionManager
    participant URS as useRemoteSession
    participant Perm as Permission UI
    
    CCR->>RSM: control_request (can_use_tool)
    RSM->>RSM: 缓存到 pendingPermissionRequests
    RSM->>URS: onPermissionRequest(request)
    URS->>Perm: 渲染权限对话框
    Perm-->>URS: 用户决策
    alt 允许
        URS->>RSM: respondToPermissionRequest(id, {behavior: 'allow', updatedInput})
    else 拒绝
        URS->>RSM: respondToPermissionRequest(id, {behavior: 'deny', message})
    end
    RSM->>CCR: control_response
```

Sources: [RemoteSessionManager.ts](remote/RemoteSessionManager.ts#L160-L200), [useRemoteSession.ts](hooks/useRemoteSession.ts#L330-L420)

## 任务注册与持久化

### 注册流程

`registerRemoteAgentTask` 是任务注册的入口函数：

```typescript
export function registerRemoteAgentTask(options: {
  remoteTaskType: RemoteTaskType;
  session: { id: string; title: string };
  command: string;
  context: TaskContext;
  toolUseId?: string;
  isRemoteReview?: boolean;
  isUltraplan?: boolean;
  isLongRunning?: boolean;
  remoteTaskMetadata?: RemoteTaskMetadata;
}): { taskId: string; sessionId: string; cleanup: () => void } {
  
  // 1. 生成任务 ID
  const taskId = generateTaskId('remote_agent');
  
  // 2. 初始化任务输出文件
  void initTaskOutput(taskId);
  
  // 3. 创建任务状态
  const taskState: RemoteAgentTaskState = {
    ...createTaskStateBase(taskId, 'remote_agent', session.title, toolUseId),
    type: 'remote_agent',
    remoteTaskType,
    sessionId: session.id,
    command,
    title: session.title,
    todoList: [],
    log: [],
    pollStartedAt: Date.now(),
    // ... 其他字段
  };
  
  // 4. 注册到任务框架
  registerTask(taskState, context.setAppState);
  
  // 5. 持久化元数据用于 --resume 恢复
  void persistRemoteAgentMetadata({ taskId, sessionId, ... });
  
  // 6. 启动轮询
  const stopPolling = startRemoteSessionPolling(taskId, context);
  
  return { taskId, sessionId, cleanup: stopPolling };
}
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L399-L460)

### 元数据持久化

远程任务元数据存储在会话侧载文件中，支持 `--resume` 恢复：

```typescript
export type RemoteAgentMetadata = {
  taskId: string;
  remoteTaskType: RemoteTaskType;
  sessionId: string;
  title: string;
  command: string;
  spawnedAt: number;
  toolUseId?: string;
  isUltraplan?: boolean;
  isRemoteReview?: boolean;
  isLongRunning?: boolean;
  remoteTaskMetadata?: RemoteTaskMetadata;
};

// 持久化路径: session_sidecar/remote-agents/{taskId}.json
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L95-L140)

### 恢复机制

`restoreRemoteAgentTasks` 在 `--resume` 时重建远程任务：

```typescript
export async function restoreRemoteAgentTasks(context: TaskContext): Promise<void> {
  // 1. 读取所有已持久化的远程任务元数据
  const persisted = await listRemoteAgentMetadata();
  
  for (const meta of persisted) {
    // 2. 尝试获取远程会话状态
    try {
      const session = await fetchSession(meta.sessionId);
      
      // 3. 会话已归档则清理元数据
      if (session.session_status === 'archived') {
        void removeRemoteAgentMetadata(meta.taskId);
        continue;
      }
      
      // 4. 重建任务状态
      const taskState: RemoteAgentTaskState = {
        ...createTaskStateBase(meta.taskId, 'remote_agent', meta.title),
        type: 'remote_agent',
        remoteTaskType: meta.remoteTaskType,
        sessionId: meta.sessionId,
        status: 'running',
        pollStartedAt: Date.now(),
        // ...
      };
      
      // 5. 重新注册并启动轮询
      registerTask(taskState, context.setAppState);
      startRemoteSessionPolling(meta.taskId, context);
      
    } catch (e) {
      // 404: 会话真正消失，清理元数据
      if (e.message.startsWith('Session not found:')) {
        void removeRemoteAgentMetadata(meta.taskId);
      }
      // 401 等可恢复错误: 跳过，等待用户重新登录
    }
  }
}
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L470-L530)

## 前提条件检查

创建远程任务前需验证一系列前提条件：

```typescript
export async function checkBackgroundRemoteSessionEligibility({
  skipBundle = false
}: { skipBundle?: boolean }): Promise<BackgroundRemoteSessionPrecondition[]> {
  const errors: BackgroundRemoteSessionPrecondition[] = [];
  
  // 1. 策略检查
  if (!isPolicyAllowed('allow_remote_sessions')) {
    errors.push({ type: 'policy_blocked' });
    return errors;
  }
  
  // 2. 认证检查
  if (needsLogin) errors.push({ type: 'not_logged_in' });
  
  // 3. 云环境检查
  if (!hasRemoteEnv) errors.push({ type: 'no_remote_environment' });
  
  // 4. Git 仓库检查
  if (!checkIsInGitRepo()) errors.push({ type: 'not_in_git_repo' });
  
  // 5. GitHub 远程检查 (bundle 模式可跳过)
  if (bundleSeedGateOn) {
    // bundle 模式不需要 GitHub 远程
  } else if (repository === null) {
    errors.push({ type: 'no_git_remote' });
  } else if (repository.host === 'github.com') {
    // 6. GitHub App 安装检查
    const hasGithubApp = await checkGithubAppInstalled(owner, repo);
    if (!hasGithubApp) {
      errors.push({ type: 'github_app_not_installed' });
    }
  }
  
  return errors;
}
```

Sources: [utils/background/remote/remoteSession.ts](utils/background/remote/remoteSession.ts#L30-L99)

| 错误类型 | 用户提示 | 解决方案 |
|---------|---------|---------|
| `not_logged_in` | 运行 `/login` 登录 | 执行登录流程 |
| `no_remote_environment` | 无云环境 | 在 claude.ai/code 配置 |
| `not_in_git_repo` | 需要 Git 仓库 | 初始化或进入 Git 仓库 |
| `no_git_remote` | 需要 GitHub 远程 | 添加 origin 远程 |
| `github_app_not_installed` | 需要安装 GitHub App | 安装 Claude GitHub App |
| `policy_blocked` | 组织策略禁用 | 联系管理员 |

## 任务终止与清理

### kill 操作实现

```typescript
const RemoteAgentTask: Task = {
  name: 'RemoteAgentTask',
  type: 'remote_agent',
  
  async kill(taskId: string, setAppState: SetAppState) {
    let sessionId: string | undefined;
    
    // 1. 更新任务状态为 killed
    updateTaskState<RemoteAgentTaskState>(taskId, setAppState, task => {
      if (task.status !== 'running') return task;
      sessionId = task.sessionId;
      return { ...task, status: 'killed', notified: true };
    });
    
    // 2. 发送 SDK 终止事件
    emitTaskTerminatedSdk(taskId, 'stopped', { toolUseId, summary });
    
    // 3. 归档远程会话释放资源
    if (sessionId) {
      void archiveRemoteSession(sessionId);
    }
    
    // 4. 清理本地元数据
    void evictTaskOutput(taskId);
    void removeRemoteAgentMetadata(taskId);
  }
};
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L800-L856)

## 输出处理

### 磁盘输出管理

远程任务使用追加写入模式管理输出：

```typescript
// 初始化输出文件
void initTaskOutput(taskId);

// 追加新内容
if (deltaText) {
  appendTaskOutput(taskId, deltaText + '\n');
}

// 任务完成时驱逐缓存
void evictTaskOutput(taskId);
```

Sources: [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L515-L530), [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L680-L700)

## 与本地智能体任务对比

| 特性 | 本地任务 | 远程任务 |
|------|---------|---------|
| 执行位置 | 本地终端 | Claude.ai 云端 |
| 会话持久化 | 依赖本地会话 | 可跨设备恢复 |
| 资源消耗 | 本地 CPU/内存 | 云端资源 |
| 实时交互 | 直接 | 通过 WebSocket |
| 权限处理 | 本地分类器 | 容器内分类器 + 控制消息 |
| 输出持久化 | 实时流式 | 轮询 + 追加写入 |
| 断线恢复 | 需手动 | 通过元数据自动 |

Sources: [tasks/LocalAgentTask/LocalAgentTask.tsx](tasks/LocalAgentTask/LocalAgentTask.tsx#L1-L100) (对比参考), [RemoteAgentTask.tsx](tasks/RemoteAgentTask/RemoteAgentTask.tsx#L1-L856)

## 相关文档

- [本地智能体任务](13-ben-di-zhi-neng-ti-ren-wu) - 了解本地执行的智能体任务
- [智能体通信与权限](15-zhi-neng-ti-tong-xin-yu-quan-xian) - 智能体间通信机制
- [桥接与远程通信](23-qiao-jie-yu-yuan-cheng-tong-xin) - 远程控制桥接架构
- [MCP协议集成](16-mcpxie-yi-ji-cheng) - MCP 协议与远程任务的关系
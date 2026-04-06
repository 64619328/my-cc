本章节深入剖析 Claude Code 的桥接（Bridge）与远程通信系统，这是实现 Remote Control 功能和 CCR（Claude Code Runtime）集成的核心基础设施。桥接系统负责在本地 Claude Code 进程与 claude.ai 云端服务之间建立双向通信通道，使用户能够通过网页界面远程控制本地运行的 Claude Code 实例。

## 系统架构概览

桥接系统采用分层架构设计，核心分为两个独立的实现路径：基于环境（Environments API）的 v1 路径和免环境（env-less）的 v2 路径。

```mermaid
flowchart TB
    subgraph "CLI 入口层"
        CLI[CLI 进程]
        REPL[REPL 交互]
    end
    
    subgraph "桥接抽象层"
        initReplBridge[initReplBridge]
        initEnvLessBridgeCore[initEnvLessBridgeCore]
        initBridgeCore[initBridgeCore]
    end
    
    subgraph "v1 环境路径"
        bridgeMain[bridgeMain<br/>standalone 模式]
        EnvironmentsAPI[Environments API]
        WorkPoll[工作轮询循环]
        SessionRunner[SessionRunner<br/>子进程管理]
    end
    
    subgraph "v2 免环境路径"
        remoteBridgeCore[remoteBridgeCore]
        CCRClient[CCRClient]
        SSETransport[SSETransport]
        SessionIngress[Session Ingress API]
    end
    
    subgraph "传输层"
        HybridTransport[HybridTransport<br/>WS读取 + POST写入]
        WebSocketTransport[WebSocketTransport]
    end
    
    subgraph "服务端"
        claudeai[claude.ai]
        CCR[CCR 服务]
    end
    
    CLI --> |"remote-control 命令"| bridgeMain
    REPL --> initReplBridge
    
    initReplBridge --> |"v1 路径"| initBridgeCore
    initReplBridge --> |"v2 路径"| initEnvLessBridgeCore
    
    initBridgeCore --> EnvironmentsAPI
    bridgeMain --> WorkPoll
    WorkPoll --> SessionRunner
    
    remoteBridgeCore --> |"/bridge 端点"| SessionIngress
    remoteBridgeCore --> CCRClient
    CCRClient --> SSETransport
    
    initBridgeCore --> HybridTransport
    HybridTransport --> WebSocketTransport
    
    WebSocketTransport --> claudeai
    SSETransport --> CCR
    SessionRunner --> claudeai
```

Sources: [bridge/initReplBridge.ts](bridge/initReplBridge.ts#L1-L100), [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L1-L100), [bridge/remoteBridgeCore.ts](bridge/remoteBridgeCore.ts#L1-L100)

## 核心类型定义

桥接系统的类型定义集中在 `bridge/types.ts` 中，定义了环境配置、会话句柄和工作响应等核心数据结构。

`WorkSecret` 类型封装了服务端下发的会话凭证，包含会话入口令牌、API 基础 URL 以及认证数组。这个数据结构通过 base64url 编码后传输，客户端负责解码并提取所需信息用于建立 WebSocket 连接。

Sources: [bridge/types.ts](bridge/types.ts#L20-L63)

`SessionHandle` 接口定义了活动会话的状态管理能力，包括会话 ID、完成状态 Promise、活动历史记录环缓冲区和会话访问令牌。每个会话句柄还提供了 `kill()` 和 `forceKill()` 方法用于终止会话，以及 `updateAccessToken()` 方法用于令牌刷新后的更新。

Sources: [bridge/types.ts](bridge/types.ts#L150-L263)

## v1 环境路径：bridgeMain

`bridgeMain.ts` 是独立桥接进程的核心模块，实现了完整的环境注册、工作轮询和子进程管理逻辑。该模块作为独立守护进程运行，通过 `runBridgeLoop()` 函数驱动整个生命周期。

### 环境注册与工作轮询

环境注册通过 `registerBridgeEnvironment()` API 完成，返回服务端分配的 `environment_id` 和对应的密钥。注册时需要提供机器名称、工作目录、Git 分支信息以及工作进程类型（`worker_type`）等元数据。

工作轮询循环采用指数退避策略处理错误，当连接失败时从 2 秒开始增长，最长可退避至 120 秒。对于常规错误（如 5xx 响应），退避上限为 30 秒。整个连接尝试的放弃阈值为 10 分钟。

Sources: [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L48-L100), [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L200-L400)

### 多会话管理

bridgeMain 支持多会话并发运行，通过 `maxSessions` 配置控制容量上限。系统实现了容量唤醒（Capacity Wake）机制，当会话完成时提前唤醒睡眠状态的工作轮询循环，立即接受新任务而非等待心跳间隔到期。

会话超时默认设置为 24 小时（`DEFAULT_SESSION_TIMEOUT_MS`），可通过配置覆盖。超时后系统会强制终止会话并清理相关资源。

Sources: [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L370-L450)

## v2 免环境路径：remoteBridgeCore

`remoteBridgeCore.ts` 实现了简化的 v2 桥接核心，移除了 Environments API 的工作分发层，直接与 Session Ingress 层交互。该路径通过 GrowthBook 特性开关 `tengu_bridge_repl_v2` 控制启用。

### 简化的认证流程

v2 路径的认证流程简化为三个步骤：首先创建会话（`POST /v1/code/sessions`），然后获取桥接凭证（`POST /v1/code/sessions/{id}/bridge`）获取 worker JWT，最后使用该 JWT 建立 SSE 传输连接。

```typescript
// v2 路径的核心流程
const sessionId = await createCodeSession(baseUrl, accessToken, title)
const credentials = await fetchRemoteCredentials(sessionId, baseUrl, accessToken)
const transport = await createV2ReplTransport(credentials, sessionId)
```

Sources: [bridge/remoteBridgeCore.ts](bridge/remoteBridgeCore.ts#L100-L250)

### 主动令牌刷新

v2 路径实现了主动令牌刷新调度器，在 JWT 过期前 5 分钟触发刷新。刷新时调用 `POST /bridge` 获取新的 worker JWT 并重建传输层，避免连接因令牌过期而中断。

Sources: [bridge/remoteBridgeCore.ts](bridge/remoteBridgeCore.ts#L400-L600)

## REPL 桥接：replBridge

`replBridge.ts` 是 REPL 交互模式下的桥接实现，核心函数 `initBridgeCore()` 负责建立与管理 REPL 会话与 claude.ai 之间的双向通信。

### 核心初始化流程

初始化流程包含以下关键步骤：注册环境、创建会话、建立传输连接、处理入站消息和出站写入。环境注册采用幂等设计，当配置了 `reuseEnvironmentId` 时服务端会将其识别为重连而非新建环境。

```mermaid
sequenceDiagram
    participant REPL as initBridgeCore
    participant API as BridgeApiClient
    participant Transport as ReplBridgeTransport
    participant Server as claude.ai
    
    REPL->>API: registerBridgeEnvironment()
    API->>Server: POST /v1/environments/bridge
    Server-->>API: environment_id, environment_secret
    API-->>REPL: Registration Result
    
    REPL->>REPL: createSession()
    REPL->>API: createSession() via injected callback
    API->>Server: POST /v1/sessions
    Server-->>REPL: session_id
    
    REPL->>Transport: createV1ReplTransport or createV2ReplTransport
    Transport->>Server: WebSocket/SSE Connection
    
    loop Poll Loop
        REPL->>API: pollForWork()
        API->>Server: Poll for work items
        Server-->>REPL: WorkResponse or null
        REPL->>Transport: Forward work to session
    end
```

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L250-L450)

### 消息回显过滤

桥接实现了 UUID 追踪机制以防止消息回显污染本地状态。系统维护两个有界集合：`recentPostedUUIDs` 记录已发送的消息 UUID（用于过滤服务端回显），`recentInboundUUIDs` 记录已接收的入站消息 UUID（用于去重处理）。

序列号携带机制确保在传输层切换时（SSE 重连）不会重放完整会话历史。每次传输记录其消费的最高 SSE 序列号，新传输连接时携带该值以实现断点续传。

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L500-L580), [bridge/bridgeMessaging.ts](bridge/bridgeMessaging.ts#L160-L210)

### 环境丢失恢复

当轮询返回 404（环境已被回收）时，系统尝试两种恢复策略。策略一为原地重连：重新注册相同环境 ID，服务端若接受则调用 `reconnectSession()` 重新排队现有会话。策略二为新建会话：若服务端返回不同环境 ID（原有环境已过期），则归档旧会话并在新环境中创建会话。

环境重创建次数限制为 3 次，防止无限重试循环。

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L600-L750)

## 消息处理：bridgeMessaging

`bridgeMessaging.ts` 提取了消息处理的共享逻辑，使 v1 环境路径和 v2 免环境路径能够复用相同的消息解析、控制请求处理和去重机制。

### 入口消息路由

`handleIngressMessage()` 函数解析 WebSocket 收到的数据，根据消息类型分发到不同处理器。控制响应（`control_response`）消息直接转发到权限响应处理器；控制请求（`control_request`）消息调用 `handleServerControlRequest()` 处理初始化、模型设置和权限检查等操作。

```typescript
// 消息路由核心逻辑
if (isSDKControlResponse(parsed)) {
    onPermissionResponse?.(parsed)
} else if (isSDKControlRequest(parsed)) {
    onControlRequest?.(parsed)
} else if (isSDKMessage(parsed)) {
    // 检测回显和重放
    if (uuid && !recentPostedUUIDs.has(uuid) && !recentInboundUUIDs.has(uuid)) {
        onInboundMessage?.(parsed)
    }
}
```

Sources: [bridge/bridgeMessaging.ts](bridge/bridgeMessaging.ts#L100-L210)

### 服务端控制请求处理

`handleServerControlRequest()` 函数处理来自服务端的控制请求，支持以下操作类型：

| 操作类型 | 描述 | 响应方式 |
|---------|------|---------|
| `initialize` | 初始化会话能力 | 返回空命令列表、输出样式和账户信息 |
| `set_model` | 切换模型 | 调用 `onSetModel` 回调 |
| `interrupt` | 中断当前操作 | 调用 `onInterrupt` 回调 |
| `set_permission_mode` | 修改权限模式 | 调用 `onSetPermissionMode` 回调 |
| `can_use_tool` | 工具使用权限 | 通过 `onPermissionResponse` 返回决策 |

Sources: [bridge/bridgeMessaging.ts](bridge/bridgeMessaging.ts#L210-L350)

## 传输层抽象

传输层通过 `ReplBridgeTransport` 接口抽象 v1 和 v2 传输实现的差异，提供统一的读写和控制接口。

### HybridTransport（v1）

`HybridTransport` 采用混合架构：WebSocket 用于接收服务端消息，HTTP POST 用于发送事件到 Session Ingress。消息写入经过 100ms 批处理窗口合并 `stream_event` 类型消息，减少 HTTP 请求数量。

```typescript
// HybridTransport 写入流程
write(message) {
    if (message.type === 'stream_event') {
        // 延迟缓冲：累积 100ms 后批量发送
        this.streamEventBuffer.push(message)
        this.scheduleFlush(BATCH_FLUSH_INTERVAL_MS)
    } else {
        // 立即刷新缓冲 + 当前消息
        this.uploader.enqueue([...this.takeStreamEvents(), message])
    }
}
```

Sources: [cli/transports/HybridTransport.ts](cli/transports/HybridTransport.ts#L1-L150)

### v2 传输：SSE + CCRClient

v2 路径使用 Server-Sent Events（SSE）接收消息，通过 `CCRClient` 发送事件和心跳。SSE 传输实现序列号追踪，确保断线重连时从断点继续而非重放完整历史。

Sources: [cli/transports/SSETransport.ts](cli/transports/SSETransport.ts#L1-L150), [cli/transports/ccrClient.ts](cli/transports/ccrClient.ts#L1-L150)

### ReplBridgeTransport 接口

```typescript
export type ReplBridgeTransport = {
    write(message: StdoutMessage): Promise<void>
    writeBatch(messages: StdoutMessage[]): Promise<void>
    close(): void
    isConnectedStatus(): boolean
    getStateLabel(): string
    setOnData(callback: (data: string) => void): void
    setOnClose(callback: (closeCode?: number) => void): void
    setOnConnect(callback: () => void): void
    connect(): void
    getLastSequenceNum(): number
    readonly droppedBatchCount: number
    reportState(state: SessionState): void
    reportMetadata(metadata: Record<string, unknown>): void
    reportDelivery(eventId: string, status: 'processing' | 'processed'): void
    flush(): Promise<void>
}
```

Sources: [bridge/replBridgeTransport.ts](bridge/replBridgeTransport.ts#L1-L100)

## API 客户端：bridgeApi

`bridgeApi.ts` 实现了与 Environments API 交互的客户端，封装了 OAuth 认证、重试逻辑和错误处理。

### OAuth 重试机制

API 客户端实现了带刷新功能的 OAuth 重试机制。当收到 401 响应时，尝试通过 `handleOAuth401Error` 刷新令牌，成功后重试一次请求；若刷新失败或重试仍返回 401，则抛出 `BridgeFatalError` 终止流程。

```typescript
async function withOAuthRetry<T>(
    fn: (accessToken: string) => Promise<{ status: number; data: T }>
): Promise<{ status: number; data: T }> {
    const accessToken = resolveAuth()
    const response = await fn(accessToken)
    
    if (response.status !== 401) return response
    
    // 尝试刷新令牌
    const refreshed = await deps.onAuth401?.(accessToken)
    if (refreshed) {
        return await fn(resolveAuth())
    }
    return response
}
```

Sources: [bridge/bridgeApi.ts](bridge/bridgeApi.ts#L80-L130)

### 安全验证

所有服务端返回的 ID（`environment_id`、`work_id`、`session_id`）在用于 URL 路径前都经过正则验证，确保只包含字母数字、下划线和连字符，防止路径遍历攻击。

Sources: [bridge/bridgeApi.ts](bridge/bridgeApi.ts#L40-L60)

## 令牌管理：jwtUtils

`jwtUtils.ts` 提供了 JWT 解码和主动刷新调度功能。

### 令牌刷新调度器

刷新调度器在令牌过期前 5 分钟（可配置缓冲区）触发刷新操作。对于无法解码 JWT 的情况（如 opaque OAuth 令牌），调度器会保留现有定时器直到获取到可解码的令牌。

```typescript
function createTokenRefreshScheduler({
    getAccessToken,
    onRefresh,
    label,
    refreshBufferMs = 5 * 60 * 1000
}) {
    // 调度流程
    schedule(sessionId, token) {
        const expiry = decodeJwtExpiry(token)
        const delayMs = expiry * 1000 - Date.now() - refreshBufferMs
        
        if (delayMs <= 0) {
            doRefresh(sessionId) // 立即刷新
        } else {
            setTimeout(doRefresh, delayMs, sessionId)
        }
    }
}
```

Sources: [bridge/jwtUtils.ts](bridge/jwtUtils.ts#L1-L200)

## 配置管理

### PollConfig

`pollConfig.ts` 通过 GrowthBook 动态配置轮询间隔，允许运维团队无需发布新版本即可调整轮询频率。配置包含非容量状态和容量状态下的不同轮询间隔、心跳间隔和回收策略。

Sources: [bridge/pollConfig.ts](bridge/pollConfig.ts#L1-L111)

### EnvLessBridgeConfig

v2 路径的独立配置文件 `envLessBridgeConfig.ts` 定义了初始化重试参数、超时设置和序列号去重缓冲区大小等配置。

Sources: [bridge/envLessBridgeConfig.ts](bridge/envLessBridgeConfig.ts#L1-L100)

### BridgeEnabled

`bridgeEnabled.ts` 实现了运行时特性开关检查，包括 `isBridgeEnabled()`（运行时检查）、`isBridgeEnabledBlocking()`（阻塞式检查，用于入口拦截）和 `getBridgeDisabledReason()`（返回用户友好的禁用原因）。

Sources: [bridge/bridgeEnabled.ts](bridge/bridgeEnabled.ts#L1-L100)

## 状态机与恢复

### BridgeState 状态定义

```typescript
export type BridgeState = 
    | 'ready'    // 已初始化但未连接
    | 'connected' // 传输层已连接
    | 'reconnecting' // 尝试重连中
    | 'failed' // 不可恢复的错误
```

状态转换由 `onStateChange` 回调驱动，UI 层据此显示连接状态指示器。

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L60-L80)

### 心跳保活机制

心跳机制定期向服务端发送信号延长工作租约。对于 v1 路径，使用 `heartbeatWork()` API；对于 v2 路径，心跳集成在 `CCRClient` 中以固定间隔发送。

心跳失败的 401/403 响应会触发会话重新排队，确保令牌过期后能够获取新工作。

Sources: [bridge/bridgeMain.ts](bridge/bridgeMain.ts#L200-L270)

## 会话运行器：sessionRunner

`sessionRunner.ts` 负责在独立桥接模式（`bridgeMain`）下管理子进程 Claude Code 实例的生命周期。

### 活动追踪

系统追踪每个会话的最新活动（工具调用、文本输出、结果状态），以环形缓冲区形式维护最近 10 条活动记录。活动摘要用于 UI 状态栏显示和日志记录。

```typescript
const MAX_ACTIVITIES = 10
const MAX_STDERR_LINES = 10

// 活动类型映射
const TOOL_VERBS: Record<string, string> = {
    Read: 'Reading',
    Write: 'Writing',
    Edit: 'Editing',
    Bash: 'Running',
    // ...
}
```

Sources: [bridge/sessionRunner.ts](bridge/sessionRunner.ts#L1-L100)

## 调试与故障注入

### BridgeDebug

`bridgeDebug.ts` 提供了 Ant 环境下的故障注入能力，允许测试各种失败场景：轮询 404、WebSocket 关闭异常（1002/1006）、注册和心跳失败等。

Sources: [bridge/bridgeDebug.ts](bridge/bridgeDebug.ts#L1-L136)

### 调试日志

系统通过 `logForDebugging()` 输出详细调试信息，涵盖消息类型、序列号、UUID 和错误详情。Ant 用户可配置 `--debug-file` 参数将调试日志写入指定文件。

Sources: [bridge/bridgeStatusUtil.ts](bridge/bridgeStatusUtil.ts#L1-L100)

## 与 UI 层集成

### useReplBridge Hook

React 应用通过 `useReplBridge` Hook 与桥接层集成，监听 `AppState.replBridgeEnabled` 状态变化，自动初始化或销毁桥接连接。入站消息通过 `queuedCommands` 注入到 REPL。

Sources: [hooks/useReplBridge.tsx](hooks/useReplBridge.tsx#L1-L200)

### 权限回调

`bridgePermissionCallbacks.ts` 处理桥接会话的权限决策回调，包括 `can_use_tool` 请求的响应和权限模式切换。

Sources: [bridge/bridgePermissionCallbacks.ts](bridge/bridgePermissionCallbacks.ts#L1-L100)

## 核心设计模式

### 依赖注入

为了保持模块可测试性和避免循环依赖，桥接系统广泛使用依赖注入模式。`BridgeCoreParams` 接口将所有外部依赖（OAuth 获取、消息转换、回调函数等）作为参数传入，使核心逻辑与具体实现解耦。

```typescript
export type BridgeCoreParams = {
    dir: string
    machineName: string
    getAccessToken: () => string | undefined
    createSession: (opts: {...}) => Promise<string | null>
    toSDKMessages?: (messages: Message[]) => SDKMessage[]
    onAuth401?: (staleAccessToken: string) => Promise<boolean>
    getPollIntervalConfig?: () => PollIntervalConfig
    // ...
}
```

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L90-L220)

### 幂等操作

环境注册支持幂等语义：当提供 `reuseEnvironmentId` 时，服务端将操作识别为重连而非新建。`POST /v1/environments/bridge` 的响应始终包含 `environment_id`，客户端据此判断是新创建还是复用。

Sources: [bridge/bridgeApi.ts](bridge/bridgeApi.ts#L60-L100)

### 序列号续传

SSE 传输维护消费过的最高序列号，重连时携带该值确保服务端从断点继续而非重放完整历史。这一机制对于长会话尤为重要，避免了消息重放导致的重复处理。

Sources: [bridge/replBridgeTransport.ts](bridge/replBridgeTransport.ts#L180-L200)

## 相关文档

- [MCP协议集成](16-mcpxie-yi-ji-cheng) — MCP 客户端实现
- [API与引导服务](22-apiyu-yin-dao-fu-wu) — API 客户端和认证服务
- [权限与安全系统](19-quan-xian-yu-an-quan-xi-tong) — 权限分类器和规则验证
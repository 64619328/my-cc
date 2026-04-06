命令传输层是 Claude Code 架构中连接本地 REPL 与远程会话服务的核心基础设施，负责处理 SDK 控制协议消息的双向传输、事件路由、权限请求与响应等关键功能。该层通过多种传输协议适配器支持不同的通信场景，包括 WebSocket、SSE（Server-Sent Events）和 HTTP POST 的组合方案。

## 架构概述

命令传输层采用分层架构设计，从底层到上层依次为传输协议层、消息编解码层、桥接控制层和应用集成层。

```mermaid
flowchart TB
    subgraph TransportLayer["传输协议层"]
        WS["WebSocketTransport"]
        Hybrid["HybridTransport"]
        SSE["SSETransport"]
        SB["SerialBatchEventUploader"]
    end
    
    subgraph MessageLayer["消息编解码层"]
        StructuredIO["StructuredIO"]
        CCRClient["CCRClient"]
    end
    
    subgraph BridgeLayer["桥接控制层"]
        ReplBridge["replBridge.ts"]
        RemoteBridgeCore["remoteBridgeCore.ts"]
        BridgeMessaging["bridgeMessaging.ts"]
    end
    
    subgraph AppLayer["应用集成层"]
        RemoteIO["RemoteIO"]
        ReplBridgeHandle["ReplBridgeHandle"]
    end
    
    WS --> SB
    Hybrid --> SB
    SSE --> CCRClient
    CCRClient --> SB
    StructuredIO --> BridgeLayer
    BridgeLayer --> AppLayer
```

Sources: [cli/transports/HybridTransport.ts](cli/transports/HybridTransport.ts#L1-L50)
Sources: [bridge/replBridgeTransport.ts](bridge/replBridgeTransport.ts#L1-L50)

## 传输协议层

传输协议层负责底层网络通信，支持多种传输模式以适应不同场景需求。

### WebSocketTransport

`WebSocketTransport` 是基础的 WebSocket 传输实现，支持双向实时通信和自动重连机制。该传输器实现了 `Transport` 接口，提供连接管理、消息发送、接收回调等功能。

```typescript
export class WebSocketTransport implements Transport {
  private ws: WebSocketLike | null = null
  private state: WebSocketTransportState = 'idle'
  private messageBuffer: CircularBuffer<StdoutMessage>
  
  async connect(): Promise<void> {
    if (this.state !== 'idle' && this.state !== 'reconnecting') {
      return
    }
    this.state = 'reconnecting'
    // 初始化 WebSocket 连接...
  }
}
```

**关键特性**：
- **自动重连**：使用指数退避算法进行重连，最长等待时间 30 秒，总重连时间预算 10 分钟
- **心跳保活**：定期发送 ping/pong 帧和 keep_alive 数据帧，防止代理连接超时
- **消息缓冲**：使用环形缓冲区存储未确认的消息，在重连后进行回放
- **睡眠检测**：检测系统休眠/唤醒事件，自动重置重连预算

Sources: [cli/transports/WebSocketTransport.ts](cli/transports/WebSocketTransport.ts#L1-L100)

### HybridTransport

`HybridTransport` 采用混合模式：使用 WebSocket 读取数据，使用 HTTP POST 写入数据。这种设计解决了 WebSocket 单点写入在高并发场景下的序列化问题。

**写入流程**：

```mermaid
sequenceDiagram
    participant Write as 写入调用
    participant Buffer as 延迟缓冲区
    participant Uploader as SerialBatchEventUploader
    participant HTTP as HTTP POST
    
    Write->>Buffer: stream_event 消息
    Note over Buffer: 100ms 延迟聚合
    Buffer->>Uploader: 定时触发
    Write->>Uploader: 非 stream_event
    Uploader->>Uploader: 合并队列
    Uploader->>HTTP: 批量 POST
```

**设计优势**：
- 减少 HTTP 请求数量：stream_event 消息延迟 100ms 聚合后再发送
- 串行化写入：避免并发 POST 导致 Firestore 写入冲突和重试风暴
- 背压控制：当队列满时阻塞写入调用，防止内存溢出

Sources: [cli/transports/HybridTransport.ts](cli/transports/HybridTransport.ts#L1-L150)

### SSETransport

`SSETransport` 使用 Server-Sent Events 进行读取，HTTP POST 进行写入，是 CCR v2 协议的标准传输方式。

```typescript
export class SSETransport implements Transport {
  private state: SSETransportState = 'idle'
  private lastSequenceNum = 0
  private seenSequenceNums = new Set<number>()
  
  // SSE 帧解析
  parseSSEFrames(buffer: string): { frames: SSEFrame[]; remaining: string }
}
```

**SSE 帧解析**：
- 支持 `event`、`id`、`data` 字段
- 多行 `data:` 字段使用 `\n` 连接
- 支持注释行（以 `:` 开头）
- 使用 Last-Event-ID 支持断点续传

**重连机制**：
- 基础延迟 1 秒，最大延迟 30 秒
- 总重连时间预算 10 分钟
- 无响应超时时间 45 秒（服务器每 15 秒发送 keepalive）

Sources: [cli/transports/SSETransport.ts](cli/transports/SSETransport.ts#L1-L200)

### SerialBatchEventUploader

`SerialBatchEventUploader` 是核心的事件上传器，提供批量发送、重试、背压控制功能。

```typescript
export class SerialBatchEventUploader<T> {
  private pending: T[] = []
  private draining = false
  private closed = false
  
  async enqueue(events: T | T[]): Promise<void> {
    // 背压：当队列满时阻塞
    while (this.pending.length + items.length > this.config.maxQueueSize) {
      await new Promise<void>(resolve => {
        this.backpressureResolvers.push(resolve)
      })
    }
    this.pending.push(...items)
    void this.drain()
  }
}
```

**核心特性**：

| 特性 | 说明 |
|------|------|
| 批量发送 | 每次 POST 最多发送 `maxBatchSize` 个事件 |
| 串行化 | 同时只有 1 个 POST 请求在飞行中 |
| 背压控制 | 队列满时阻塞写入调用 |
| 无限重试 | 默认行为，可配置最大连续失败次数 |
| 指数退避 | 重试延迟：基础 500ms，最大 8 秒 |
| 抖动 | 添加随机抖动避免惊群效应 |

**失败处理**：
- 可恢复错误（429、5xx、网络错误）：重新入队等待重试
- 永久错误（401、403、404）：立即终止
- 达到最大连续失败次数：丢弃批次并继续处理下一个

Sources: [cli/transports/SerialBatchEventUploader.ts](cli/transports/SerialBatchEventUploader.ts#L1-L100)

## 消息编解码层

### StructuredIO

`StructuredIO` 类是 SDK 协议消息的结构化输入输出管理器，处理 NDJSON 格式的标准输入/输出流。

```typescript
export class StructuredIO {
  readonly structuredInput: AsyncGenerator<StdinMessage | SDKMessage>
  private readonly pendingRequests = new Map<string, PendingRequest<unknown>>()
  private readonly resolvedToolUseIds = new Set<string>()
  
  constructor(
    private readonly input: AsyncIterable<string>,
    private readonly replayUserMessages?: boolean,
  ) {
    this.structuredInput = this.read()
  }
}
```

**消息类型**：
- `user`：用户消息
- `assistant`：助手消息
- `control_request`：控制请求（权限请求、模型设置等）
- `control_response`：控制响应
- `control_cancel_request`：控制取消请求
- `stream_event`：流式事件（内容块增量等）
- `keep_alive`：心跳消息（静默忽略）

**权限请求流程**：

```mermaid
sequenceDiagram
    participant Tool as 工具执行
    participant SDK as SDK Control
    participant Bridge as 桥接传输
    participant Remote as 远程服务端
    
    Tool->>SDK: can_use_tool 请求
    SDK->>Bridge: control_request (type: can_use_tool)
    Bridge->>Remote: 转发权限请求
    Remote-->>Bridge: control_response
    Bridge->>SDK: injectControlResponse
    SDK->>Tool: PermissionDecision
```

**工具使用 ID 去重**：
- 跟踪已解决的 `tool_use_id`，防止重复处理
- 最大跟踪 1000 个 ID，超出后清除最旧的条目
- 处理 WebSocket 重连后的重复响应

Sources: [cli/structuredIO.ts](cli/structuredIO.ts#L1-L200)
Sources: [cli/structuredIO.ts](cli/structuredIO.ts#L250-L350)

### CCRClient

`CCRClient` 是 CCR v2 协议的核心客户端，管理 Worker 生命周期、事件写入、状态报告和心跳。

```typescript
export class CCRClient {
  private workerEpoch = 0
  private heartbeatTimer: NodeJS.Timeout | null = null
  private readonly eventUploader: SerialBatchEventUploader<ClientEvent>
  
  async initialize(epoch?: number): Promise<void> {
    // 注册 Worker 并初始化...
  }
  
  writeEvent(message: StdoutMessage): Promise<void> {
    // 写入事件到 CCR v2...
  }
}
```

**流式事件聚合**：
- 延迟 100ms 聚合 `text_delta` 事件
- 将多个增量合并为完整文本快照
- 支持断点续传后看到完整的文本内容

**生命周期管理**：
- `PUT /sessions/{id}/worker`：报告 Worker 状态
- `POST /sessions/{id}/worker/heartbeat`：心跳保活（默认 20 秒）
- `POST /sessions/{id}/worker/events`：写入事件
- `POST /sessions/{id}/worker/internal-events`：写入内部事件（会话记录等）

Sources: [cli/transports/ccrClient.ts](cli/transports/ccrClient.ts#L1-L200)
Sources: [cli/transports/ccrClient.ts](cli/transports/ccrClient.ts#L250-L350)

## 桥接控制层

### BridgeMessaging

`BridgeMessaging` 模块提供桥接消息处理的共享工具函数，支持消息类型判断、入口路由和回显过滤。

```typescript
export function isSDKMessage(value: unknown): value is SDKMessage {
  return (
    value !== null &&
    typeof value === 'object' &&
    'type' in value &&
    typeof value.type === 'string'
  )
}

export function handleIngressMessage(
  data: string,
  recentPostedUUIDs: BoundedUUIDSet,
  recentInboundUUIDs: BoundedUUIDSet,
  onInboundMessage: ((msg: SDKMessage) => void | Promise<void>) | undefined,
  onPermissionResponse?: ((response: SDKControlResponse) => void) | undefined,
  onControlRequest?: ((request: SDKControlRequest) => void) | undefined,
): void {
  const parsed = normalizeControlMessageKeys(jsonParse(data))
  
  if (isSDKControlResponse(parsed)) {
    onPermissionResponse?.(parsed)
    return
  }
  
  if (isSDKControlRequest(parsed)) {
    onControlRequest?.(parsed)
    return
  }
  // ...
}
```

**UUID 边界集合**：
- `recentPostedUUIDs`：跟踪已发送的消息 UUID，用于回显过滤
- `recentInboundUUIDs`：跟踪已转发的入站消息 UUID，用于防御性去重
- 容量 2000，覆盖正常回显窗口和会话压缩后的场景

**消息路由决策**：

| 消息类型 | 路由行为 |
|----------|----------|
| `control_response` | 传递给权限响应处理器 |
| `control_request` | 传递给控制请求处理器（权限检查、模型设置等）|
| `user` 消息 | 转发到入站消息处理器 |
| 其他消息 | 静默忽略（工具结果、进度消息等）|

Sources: [bridge/bridgeMessaging.ts](bridge/bridgeMessaging.ts#L1-L100)
Sources: [bridge/bridgeMessaging.ts](bridge/bridgeMessaging.ts#L100-L200)

### ReplBridge

`ReplBridge` 是远程控制桥接的核心模块，管理环境注册、会话创建、轮询循环和传输控制。

**环境注册流程**：

```mermaid
flowchart LR
    A["registerBridgeEnvironment"] --> B{成功?}
    B -->|是| C["获取 environmentId"]
    B -->|否| D["记录错误状态"]
    C --> E["创建或恢复会话"]
    E --> F["启动轮询循环"]
```

**轮询循环设计**：
- 快速轮询：收到工作项时加速轮询
- 心跳轮询：空闲时降低频率
- 容量唤醒：传输丢失时立即唤醒轮询

**重连策略**：
1. **同位重连**：使用 `reuseEnvironmentId` 重新注册相同环境
2. **新鲜会话回退**：环境不可用时创建新会话并归档旧会话

```typescript
async function reconnectEnvironmentWithSession(): Promise<boolean> {
  if (reconnectPromise) return reconnectPromise
  reconnectPromise = doReconnect()
  try {
    return await reconnectPromise
  } finally {
    reconnectPromise = null
  }
}
```

**SSE 序列号传递**：
- 跨传输交换携带高水位标记
- 防止服务器重放完整会话历史
- 新传输使用 `from_sequence_num` 从断点继续

Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L1-L200)
Sources: [bridge/replBridge.ts](bridge/replBridge.ts#L500-L700)

### RemoteBridgeCore

`RemoteBridgeCore` 是无环境远程控制桥接的核心实现，直接与 Session Ingress 层交互，跳过 Environments API 的工作调度层。

**认证流程**：
1. `POST /v1/code/sessions`（OAuth）→ 创建会话获取 session.id
2. `POST /v1/code/sessions/{id}/bridge`（OAuth）→ 获取 worker_jwt、expires_in、api_base_url
3. 使用 worker_jwt 连接 CCR v2 传输

```typescript
export async function initEnvLessBridgeCore(
  params: EnvLessBridgeParams,
): Promise<ReplBridgeHandle | null> {
  // 1. 创建会话
  const createdSessionId = await createCodeSession(...)
  
  // 2. 获取桥接凭证
  const credentials = await fetchRemoteCredentials(...)
  
  // 3. 创建 v2 传输
  const transport = await createV2ReplTransport(...)
  
  // ...
}
```

**优势**：
- 简化认证流程，减少网络往返
- 移除 poll/dispatch 层延迟
- 支持直接 OAuth 到 worker_jwt 交换

Sources: [bridge/remoteBridgeCore.ts](bridge/remoteBridgeCore.ts#L1-L200)

## 传输选择策略

`transportUtils.ts` 提供传输工厂函数，根据环境变量和 URL 协议选择合适的传输实现。

```typescript
export function getTransportForUrl(
  url: URL,
  headers: Record<string, string> = {},
  sessionId?: string,
  refreshHeaders?: () => Record<string, string>,
): Transport {
  // CCR v2：SSE 读取 + POST 写入
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
    const sseUrl = new URL(url.href)
    sseUrl.protocol = sseUrl.protocol.replace('wss', 'https').replace('ws', 'http')
    sseUrl.pathname += '/worker/events/stream'
    return new SSETransport(sseUrl, headers, sessionId, refreshHeaders)
  }
  
  // Hybrid 模式：WS 读取 + POST 写入
  if (url.protocol === 'ws:' || url.protocol === 'wss:') {
    if (isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
      return new HybridTransport(url, headers, sessionId, refreshHeaders)
    }
    return new WebSocketTransport(url, headers, sessionId, refreshHeaders)
  }
  
  throw new Error(`Unsupported protocol: ${url.protocol}`)
}
```

**选择优先级**：

| 条件 | 传输模式 | 读取方式 | 写入方式 |
|------|----------|----------|----------|
| `CLAUDE_CODE_USE_CCR_V2` | CCR v2 | SSE | HTTP POST |
| `ws:// + CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | Hybrid | WebSocket | HTTP POST |
| 其他 WebSocket | WebSocket | WebSocket | WebSocket |

Sources: [cli/transports/transportUtils.ts](cli/transports/transportUtils.ts#L1-L46)

## 传输适配器

`replBridgeTransport.ts` 提供 v1/v2 传输适配器，统一 Bridge 层的传输接口。

### V1 适配器

```typescript
export function createV1ReplTransport(
  hybrid: HybridTransport,
): ReplBridgeTransport {
  return {
    write: msg => hybrid.write(msg),
    writeBatch: msgs => hybrid.writeBatch(msgs),
    getLastSequenceNum: () => 0, // v1 不使用 SSE 序列号
    reportState: () => {}, // v1 不支持
    reportMetadata: () => {},
    reportDelivery: () => {},
    flush: () => Promise.resolve(),
  }
}
```

### V2 适配器

```typescript
export async function createV2ReplTransport(opts: {
  sessionUrl: string
  ingressToken: string
  sessionId: string
  initialSequenceNum?: number
  epoch?: number
  outboundOnly?: boolean
}): Promise<ReplBridgeTransport> {
  const sse = new SSETransport(sseUrl, {}, sessionId, getAuthHeaders, initialSequenceNum)
  const ccr = new CCRClient(sse, new URL(sessionUrl), { getAuthHeaders })
  
  return {
    write(msg) { return ccr.writeEvent(msg) },
    getLastSequenceNum() { return sse.getLastSequenceNum() },
    reportState(state) { ccr.reportState(state) },
    reportMetadata(metadata) { ccr.reportMetadata(metadata) },
    reportDelivery(eventId, status) { ccr.reportDelivery(eventId, status) },
    flush() { return ccr.flush() },
  }
}
```

**关键差异**：

| 特性 | v1 适配器 | v2 适配器 |
|------|----------|-----------|
| 序列号 | 始终返回 0 | 返回 SSE 高水位 |
| 状态报告 | 空操作 | 调用 CCRClient |
| 事件报告 | 空操作 | 调用 CCRClient |
| 刷新等待 | 立即解决 | 等待队列排空 |

Sources: [bridge/replBridgeTransport.ts](bridge/replBridgeTransport.ts#L50-L150)
Sources: [bridge/replBridgeTransport.ts](bridge/replBridgeTransport.ts#L200-L300)

## RemoteIO

`RemoteIO` 是远程 I/O 的高层封装，继承自 `StructuredIO`，集成传输层并提供会话管理功能。

```typescript
export class RemoteIO extends StructuredIO {
  private url: URL
  private transport: Transport
  private ccrClient: CCRClient | null = null
  
  constructor(
    streamUrl: string,
    initialPrompt?: AsyncIterable<string>,
    replayUserMessages?: boolean,
  ) {
    const inputStream = new PassThrough({ encoding: 'utf8' })
    super(inputStream, replayUserMessages)
    
    // 选择传输
    this.transport = getTransportForUrl(this.url, headers, getSessionId(), refreshHeaders)
    
    // 初始化 CCR v2（如果启用）
    if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
      this.ccrClient = new CCRClient(this.transport, this.url)
    }
  }
}
```

**CCR v2 集成**：
- 内部事件写入器：会话记录写入为 CCR v2 内部事件
- 内部事件读取器：支持会话恢复时获取历史事件
- 命令生命周期监听：报告事件的 `processing`/`processed` 状态
- 会话状态监听：报告 `running`/`requires_action` 等状态

Sources: [cli/remoteIO.ts](cli/remoteIO.ts#L1-L200)

## 核心设计模式

### 串行化与背压

串行事件上传器确保写入顺序，同时通过背压控制防止内存溢出：

```mermaid
flowchart TB
    subgraph WriteQueue["写入队列"]
        A["请求 1"] --> B["请求 2"]
        B --> C["请求 3"]
        C --> D["..."]
    end
    
    subgraph Uploaders["上传器"]
        E["SerialBatchEventUploader"]
        E --> F["POST 1"]
        F --> G["POST 2"]
        G --> H["POST 3"]
    end
    
    D -->|enqueue| E
    E -->|串行上传| F
```

### 防御性去重

多层次去重机制防止重复消息：

1. **传输层回显过滤**：`recentPostedUUIDs` 跟踪已发送消息
2. **应用层入站去重**：`recentInboundUUIDs` 跟踪已转发消息
3. **工具使用 ID 跟踪**：防止重复的权限响应处理

### 优雅降级

多种降级策略确保服务连续性：

| 故障场景 | 降级策略 |
|----------|----------|
| 网络断开 | 自动重连 + 指数退避 |
| 认证失效 | 刷新 token 后重连 |
| 传输失败 | 切换到备用传输 |
| 环境丢失 | 重新创建环境 |

## 总结

命令传输层是 Claude Code 实现远程会话控制的核心基础设施，通过精心设计的传输协议、消息编解码和桥接控制组件，支持多种通信场景。关键设计包括：

- **传输多样性**：WebSocket、SSE、HTTP POST 的灵活组合
- **可靠性保证**：串行化写入、背压控制、自动重连
- **性能优化**：批量发送、事件聚合、增量刷新
- **安全隔离**：JWT 认证、环境隔离、会话跟踪

这些组件共同构成了 Claude Code 稳定、高效的远程控制能力。

---

**相关文档**：
- [命令处理器](6-ming-ling-chu-li-qi) - 了解命令如何被处理
- [桥接与远程通信](23-qiao-jie-yu-yuan-cheng-tong-xin) - 深入了解桥接架构
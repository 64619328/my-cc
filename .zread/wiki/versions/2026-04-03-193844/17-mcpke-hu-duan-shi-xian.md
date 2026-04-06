本文档详细阐述 Claude Code 中 MCP (Model Context Protocol) 客户端的实现架构。MCP 客户端负责管理与外部 MCP 服务器的连接，将服务器的 tools、prompts 和 resources 暴露给 AI 智能体使用。

## 整体架构概览

MCP 客户端采用分层架构设计，核心组件包括连接管理器、传输层抽象、认证模块和资源获取层。整个系统支持多种连接类型，包括标准输入输出（StdIO）、服务器发送事件（SSE）、WebSocket、HTTP Streamable 和进程内 SDK 传输。

```mermaid
flowchart TB
    subgraph "Client Layer"
        useManageMCPConnections["useManageMCPConnections.ts"]
        MCPConnectionManager["MCPConnectionManager.tsx"]
    end
    
    subgraph "Core Client"
        client["client.ts<br/>(3348 lines)"]
    end
    
    subgraph "Transport Layer"
        StdioClientTransport["@anthropic/sdk<br/>StdioClientTransport"]
        SSEClientTransport["@anthropic/sdk<br/>SSEClientTransport"]
        StreamableHTTPTransport["@anthropic/sdk<br/>StreamableHTTP"]
        WebSocketTransport["WebSocketTransport"]
        InProcessTransport["InProcessTransport.ts"]
        SdkControlTransport["SdkControlTransport.ts"]
    end
    
    subgraph "Support Modules"
        auth["auth.ts"]
        config["config.ts"]
        types["types.ts"]
        headersHelper["headersHelper.ts"]
        elicitationHandler["elicitationHandler.ts"]
        channelNotification["channelNotification.ts"]
    end
    
    subgraph "MCP Servers"
        StdioServer["Stdio Server"]
        SSEServer["SSE Server"]
        HTTPServer["HTTP Server"]
        WebSocketServer["WebSocket Server"]
        SDKServer["SDK Server"]
    end
    
    useManageMCPConnections --> client
    MCPConnectionManager --> useManageMCPConnections
    client --> StdioClientTransport
    client --> SSEClientTransport
    client --> StreamableHTTPTransport
    client --> WebSocketTransport
    client --> InProcessTransport
    client --> SdkControlTransport
    
    StdioClientTransport --> StdioServer
    SSEClientTransport --> SSEServer
    StreamableHTTPTransport --> HTTPServer
    WebSocketTransport --> WebSocketServer
    InProcessTransport --> SDKServer
    
    client --> auth
    client --> config
    client --> types
    client --> headersHelper
    client --> elicitationHandler
    client --> channelNotification
```

Sources: [client.ts](services/mcp/client.ts#L1-L100), [MCPConnectionManager.tsx](services/mcp/MCPConnectionManager.tsx#L1-L73), [types.ts](services/mcp/types.ts#L1-L100)

## 类型系统

类型系统定义了 MCP 服务器配置、连接状态和传输类型的完整类型体系。

### 配置作用域

配置作用域 (`ConfigScope`) 定义了 MCP 服务器配置的来源和优先级，支持七种不同的作用域级别。`local` 作用域用于本地 .mcp.json 文件，`user` 作用域对应全局用户配置，`project` 作用域针对项目级配置，`dynamic` 作用域用于插件提供的动态配置，`enterprise` 作用域用于企业管理配置，`claudeai` 作用域专门处理 Claude.ai 代理服务器，`managed` 作用域用于托管设置。

```typescript
export const ConfigScopeSchema = lazySchema(() =>
  z.enum([
    'local', 'user', 'project', 'dynamic', 
    'enterprise', 'claudeai', 'managed',
  ]),
)
```

Sources: [types.ts](services/mcp/types.ts#L10-L20)

### 服务器配置类型

服务器配置使用联合类型支持六种不同的传输协议。`McpStdioServerConfig` 用于启动子进程并通过标准输入输出通信。`McpSSEServerConfig` 和 `McpHTTPServerConfig` 分别支持 SSE 和 HTTP Streamable 传输方式。`McpWebSocketServerConfig` 提供 WebSocket 双向通信。`McpSdkServerConfig` 是特殊的进程内传输，用于 SDK 集成场景。`McpClaudeAIProxyServerConfig` 则专门处理 Claude.ai 平台的代理连接。

Sources: [types.ts](services/mcp/types.ts#L22-L100)

### 连接状态类型

连接状态采用可辨识联合类型表示服务器的不同状态。`ConnectedMCPServer` 包含成功连接的 MCP 客户端实例、服务器能力、版本信息和清理函数。`FailedMCPServer` 表示连接失败状态，包含错误信息。`needs-auth` 状态表示服务器需要 OAuth 认证但尚未完成。`disabled` 状态表示服务器被用户禁用。

```typescript
export type ConnectedMCPServer = {
  client: Client
  name: string
  type: 'connected'
  capabilities: ServerCapabilities
  serverInfo?: { name: string; version: string }
  instructions?: string
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}

export type MCPServerConnection = 
  | ConnectedMCPServer 
  | FailedMCPServer 
  | { name: string; type: 'needs-auth'; config: ScopedMcpServerConfig }
  | { name: string; type: 'disabled'; config: ScopedMcpServerConfig }
```

Sources: [types.ts](services/mcp/types.ts#L175-L259)

## 核心客户端实现

`client.ts` 是 MCP 客户端的核心实现文件，包含连接管理、资源获取、工具调用和会话管理等核心功能。

### 连接管理器

`connectToServer` 函数是建立 MCP 服务器连接的核心入口。该函数接收服务器名称和作用域配置，返回连接结果或抛出错误。连接过程采用 memoization 缓存机制，确保相同配置的服务器不会被重复连接。

```typescript
export const connectToServer = memoize(
  async (
    name: string,
    serverRef: ScopedMcpServerConfig,
    serverStats?: ServerStats,
  ): Promise<MCPServerConnection> => {
    const connectStartTime = Date.now()
    let transport: Transport
    
    // 根据传输类型创建对应的 transport
    if (serverRef.type === 'sse') {
      transport = await createSSETransport(name, serverRef)
    } else if (serverRef.type === 'ws') {
      transport = await createWebSocketTransport(name, serverRef)
    } else if (serverRef.type === 'http') {
      transport = await createHTTPTransport(name, serverRef)
    } else {
      // stdio 默认传输类型
      transport = await createStdioTransport(name, serverRef)
    }
    
    const client = new Client({ name: 'claude-code', ... }, { capabilities: {} })
    await client.connect(transport)
    
    return {
      name,
      client,
      type: 'connected',
      capabilities: client.getServerCapabilities(),
      ...
    }
  }
)
```

Sources: [client.ts](services/mcp/client.ts#L540-L1200)

### 资源获取机制

MCP 客户端提供三个核心资源获取函数：`fetchToolsForClient` 获取服务器暴露的工具列表，`fetchCommandsForClient` 获取提示模板和命令，`fetchResourcesForClient` 获取可用的资源列表。这些函数使用 LRU 缓存避免重复请求。

```typescript
export const fetchToolsForClient = memoizeWithLRU(
  async (client: MCPServerConnection): Promise<Tool[]> => {
    if (client.type !== 'connected') return []
    
    const result = await client.client.request(
      { method: 'tools/list' },
      ListToolsResultSchema,
    )
    
    return result.tools.map(tool => ({
      name: buildMcpToolName(client.name, tool.name),
      description: tool.description,
      inputSchema: tool.inputSchema,
      annotations: tool.annotations,
      call: async (args, context) => {
        const result = await callTool(client.name, tool.name, args)
        return transformResultContent(result)
      }
    }))
  },
  (client) => client.name,
  MCP_FETCH_CACHE_SIZE,
)
```

Sources: [client.ts](services/mcp/client.ts#L1920-L2100)

### 工具调用执行

`callTool` 函数负责执行 MCP 服务器上的工具。该函数处理会话过期重试、OAuth 认证错误和超时控制。执行流程包括参数转换、请求发送、结果处理和错误分类。

```typescript
export async function callTool(
  client: ConnectedMCPServer,
  tool: string,
  args: Record<string, unknown>,
  options: {
    signal?: AbortSignal
    timeout?: number
    onProgress?: (progress: MCPToolProgress) => void
  } = {}
): Promise<MCPToolResult> {
  const toolStartTime = Date.now()
  
  // 创建超时控制器
  const timeoutId = setTimeout(() => {
    throw new Error(`Tool '${tool}' timed out`)
  }, options.timeout || MCP_TOOL_TIMEOUT_MS)
  
  try {
    // 发送调用请求
    const result = await Promise.race([
      client.client.callTool({ name: tool, arguments: args }),
      createProgressPolling(options.onProgress),
    ])
    
    // 检查错误响应
    if ('isError' in result && result.isError) {
      throw new McpToolCallError(result)
    }
    
    return processMCPResult(result, tool, client.name)
  } finally {
    clearTimeout(timeoutId)
  }
}
```

Sources: [client.ts](services/mcp/client.ts#L3100-L3299)

## 传输层抽象

传输层抽象是 MCP 客户端支持多种连接方式的关键设计。每种传输类型都实现统一的 `Transport` 接口，包含 `start()`、`send()` 和 `close()` 方法。

### 标准输入输出传输

StdioClientTransport 用于本地进程通信。MCP 服务器作为子进程启动，客户端通过其标准输入输出流发送 JSON-RPC 消息。这种传输方式适合本地开发环境和需要完全控制服务器生命周期的场景。

```typescript
// 创建子进程传输
const transport = new StdioClientTransport({
  command: serverConfig.command,
  args: serverConfig.args,
  env: { ...process.env, ...serverConfig.env },
})

// 连接并获取客户端实例
const client = new Client({ name: 'claude-code' }, { capabilities: {} })
await client.connect(transport)

// 清理时正确终止子进程
await transport.close()
process.kill(transport.pid, 'SIGTERM')
```

Sources: [client.ts](services/mcp/client.ts#L700-L900)

### SSE 和 HTTP 传输

SSE 传输和 HTTP Streamable 传输用于远程 MCP 服务器连接。SSE 传输建立持久的服务器发送事件连接用于接收服务器消息，同时通过 POST 请求发送客户端消息。HTTP Streamable 传输则使用单一的 HTTP 连接处理双向通信，支持流式响应。

```typescript
// SSE 传输配置
const sseTransport = new SSEClientTransport(
  new URL(serverRef.url),
  {
    authProvider,
    fetch: wrapFetchWithTimeout(
      wrapFetchWithStepUpDetection(createFetchWithInit(), authProvider)
    ),
    requestInit: {
      headers: { 'User-Agent': getMCPUserAgent(), ...headers }
    }
  }
)

// HTTP Streamable 传输配置
const httpTransport = new StreamableHTTPClientTransport(
  new URL(serverRef.url),
  {
    authProvider,
    requestInit: {
      headers: { 'Accept': 'application/json, text/event-stream' }
    }
  }
)
```

Sources: [client.ts](services/mcp/client.ts#L600-L799)

### WebSocket 传输

WebSocket 传输提供低延迟的双向通信能力。客户端支持 Bun 原生 WebSocket 和 Node.js ws 库两种实现，自动检测运行环境选择合适的实现。

```typescript
const wsClient = typeof Bun !== 'undefined'
  ? new globalThis.WebSocket(serverRef.url, {
      protocols: ['mcp'],
      headers: wsHeaders,
      proxy: getWebSocketProxyUrl(serverRef.url),
      tls: tlsOptions,
    })
  : await createNodeWsClient(serverRef.url, {
      headers: wsHeaders,
      agent: getWebSocketProxyAgent(serverRef.url),
      ...tlsOptions,
    })

transport = new WebSocketTransport(wsClient)
```

Sources: [client.ts](services/mcp/client.ts#L660-L740)

### 进程内传输

进程内传输 (`InProcessTransport`) 用于 SDK MCP 服务器集成。它通过内存队列在进程内直接传递消息，避免了序列化/反序列化和进程间通信的开销。

```typescript
class InProcessTransport implements Transport {
  private peer: InProcessTransport | undefined
  private closed = false
  
  async send(message: JSONRPCMessage): Promise<void> {
    if (this.closed) throw new Error('Transport is closed')
    // 异步传递到对端，避免同步调用栈问题
    queueMicrotask(() => {
      this.peer?.onmessage?.(message)
    })
  }
  
  async close(): Promise<void> {
    if (this.closed) return
    this.closed = true
    this.onclose?.()
    if (this.peer && !this.peer.closed) {
      this.peer.closed = true
      this.peer.onclose?.()
    }
  }
}

export function createLinkedTransportPair(): [Transport, Transport] {
  const a = new InProcessTransport()
  const b = new InProcessTransport()
  a._setPeer(b)
  b._setPeer(a)
  return [a, b]
}
```

Sources: [InProcessTransport.ts](services/mcp/InProcessTransport.ts#L1-L64)

### SDK 控制传输

SdkControlTransport 是 SDK MCP 服务器与 Claude Code CLI 之间的桥梁。CLI 端的客户端通过 stdout/stdin 与 SDK 进程通信，传输层将 MCP 消息封装为控制请求进行路由。

```typescript
export class SdkControlClientTransport implements Transport {
  constructor(
    private serverName: string,
    private sendMcpMessage: SendMcpMessageCallback,
  ) {}
  
  async send(message: JSONRPCMessage): Promise<void> {
    if (this.isClosed) throw new Error('Transport is closed')
    
    // 发送消息并等待响应
    const response = await this.sendMcpMessage(this.serverName, message)
    this.onmessage?.(response)
  }
}
```

Sources: [SdkControlTransport.ts](services/mcp/SdkControlTransport.ts#L1-L137)

## 认证系统

认证系统处理 OAuth 2.0 流程，包括动态 header 生成、令牌刷新和认证失败处理。

### OAuth 认证提供者

`ClaudeAuthProvider` 实现 MCP SDK 的 `OAuthClientProvider` 接口，提供标准化的 OAuth 认证流程。认证流程包括元数据发现、授权码交换和令牌刷新。

```typescript
export class ClaudeAuthProvider implements OAuthClientProvider {
  private clientId?: string
  private authServerMetadataUrl?: string
  private redirectUri: string
  
  async tokens(): Promise<OAuthTokens | null> {
    const tokens = await this.getStoredTokens()
    if (!tokens) return null
    
    // 检查是否需要刷新
    if (this.isTokenExpired(tokens)) {
      return this.refreshTokens(tokens)
    }
    return tokens
  }
  
  async getAuthorizationUrl(state: string): Promise<string> {
    const metadata = await this.discoverMetadata()
    const authParams = new URLSearchParams({
      client_id: this.clientId!,
      redirect_uri: this.redirectUri,
      response_type: 'code',
      scope: 'mcp',
      state,
    })
    return `${metadata.authorization_endpoint}?${authParams}`
  }
}
```

Sources: [auth.ts](services/mcp/auth.ts#L100-L400)

### 动态 Header 生成

`headersHelper` 机制允许 MCP 服务器配置动态生成认证 header。这对于需要实时获取临时凭证（如短期 JWT）的场景特别有用。

```typescript
export async function getMcpServerHeaders(
  serverName: string,
  config: McpSSEServerConfig | McpHTTPServerConfig,
): Promise<Record<string, string>> {
  const staticHeaders = config.headers || {}
  const dynamicHeaders = await getMcpHeadersFromHelper(serverName, config)
  
  return { ...staticHeaders, ...dynamicHeaders }
}

async function getMcpHeadersFromHelper(
  serverName: string,
  config: McpServerConfig,
): Promise<Record<string, string> | null> {
  if (!config.headersHelper) return null
  
  // 安全检查：项目级配置需要用户确认信任
  if (isMcpServerFromProjectOrLocalSettings(config) && !hasTrustAccepted()) {
    return null
  }
  
  const result = await execFileNoThrowWithCwd(config.headersHelper, [], {
    env: {
      ...process.env,
      CLAUDE_CODE_MCP_SERVER_NAME: serverName,
      CLAUDE_CODE_MCP_SERVER_URL: config.url,
    },
  })
  
  return jsonParse(result.stdout.trim())
}
```

Sources: [headersHelper.ts](services/mcp/headersHelper.ts#L1-L139)

## 连接管理钩子

`useManageMCPConnections` 是 React 组件用于管理 MCP 连接的钩子。它处理连接初始化、状态更新、通知订阅和自动重连。

### 批量状态更新

连接管理器使用批量更新机制合并短时间内到达的多个连接更新，减少 React 渲染次数。

```typescript
const MCP_BATCH_FLUSH_MS = 16

const flushPendingUpdates = useCallback(() => {
  flushTimerRef.current = null
  const updates = pendingUpdatesRef.current
  if (updates.length === 0) return
  pendingUpdatesRef.current = []
  
  setAppState(prevState => {
    let mcp = prevState.mcp
    
    for (const update of updates) {
      // 合并工具、命令和资源更新
      mcp = {
        ...mcp,
        clients: updateClients(mcp.clients, update),
        tools: updateTools(mcp.tools, update),
        commands: updateCommands(mcp.commands, update),
        resources: updateResources(mcp.resources, update),
      }
    }
    
    return { ...prevState, mcp }
  })
}, [setAppState])
```

Sources: [useManageMCPConnections.ts](services/mcp/useManageMCPConnections.ts#L200-L300)

### 指数退避重连

对于 SSE 和 WebSocket 连接，管理器实现指数退避重连机制。当连接失败时，重连间隔从初始值开始指数增长，最大延迟为 30 秒。

```typescript
const MAX_RECONNECT_ATTEMPTS = 5
const INITIAL_BACKOFF_MS = 1000
const MAX_BACKOFF_MS = 30000

function scheduleReconnect(serverName: string): void {
  const attempts = reconnectAttemptsRef.current.get(serverName) || 0
  if (attempts >= MAX_RECONNECT_ATTEMPTS) return
  
  const delay = Math.min(
    INITIAL_BACKOFF_MS * Math.pow(2, attempts),
    MAX_BACKOFF_MS
  )
  
  const timer = setTimeout(async () => {
    try {
      await reconnectMcpServer(serverName)
      reconnectAttemptsRef.current.delete(serverName)
    } catch {
      scheduleReconnect(serverName)
    }
  }, delay)
  
  reconnectTimersRef.current.set(serverName, timer)
}
```

Sources: [useManageMCPConnections.ts](services/mcp/useManageMCPConnections.ts#L400-L600)

## 服务器能力处理

MCP 服务器通过能力声明告知客户端支持的功能。客户端根据能力类型注册相应的请求处理器和通知监听器。

### 工具能力

当服务器声明 `tools` 能力时，客户端通过 `fetchToolsForClient` 获取工具列表，并将每个工具转换为 Claude Code 内部格式的工具实例。工具注册包括名称构建、描述处理和调用逻辑。

```typescript
// 工具名称格式: mcp__<normalized_server>__<tool_name>
export function buildMcpToolName(serverName: string, toolName: string): string {
  const normalized = normalizeNameForMCP(serverName)
  return `mcp__${normalized}__${toolName}`
}

// 注册工具
tools.map(tool => ({
  name: buildMcpToolName(client.name, tool.name),
  description: tool.description?.slice(0, MAX_MCP_DESCRIPTION_LENGTH),
  inputSchema: tool.inputSchema,
  annotations: tool.annotations,
  call: async (args, context) => {
    return await callTool(client, tool.name, args)
  }
}))
```

Sources: [client.ts](services/mcp/client.ts#L1960-L2000)

### 提示能力

服务器可以通过 `prompts` 能力暴露可复用的提示模板。这些提示在 Claude Code 中作为斜杠命令使用。

```typescript
const commands = prompts.map(prompt => ({
  type: 'prompt' as const,
  name: `mcp__${normalizeNameForMCP(client.name)}__${prompt.name}`,
  description: prompt.description ?? '',
  isMcp: true,
  async getPromptForCommand(args: string) {
    const result = await connectedClient.client.getPrompt({
      name: prompt.name,
      arguments: parseArgs(args),
    })
    return transformResultContent(result.messages)
  }
}))
```

Sources: [client.ts](services/mcp/client.ts#L2020-L2100)

### 资源能力

资源能力允许服务器提供可读的内容项，如文件、配置或动态数据。客户端注册资源订阅以接收变更通知。

```typescript
if (client.capabilities?.resources?.subscribe) {
  client.client.setNotificationHandler(
    ResourceUpdatedNotificationSchema,
    (notification) => {
      // 触发资源重新获取
      clearResourceCache(client.name)
    }
  )
}

// 资源获取
const result = await client.client.request(
  { method: 'resources/list' },
  ListResourcesResultSchema,
)

return result.resources.map(resource => ({
  ...resource,
  server: client.name,
}))
```

Sources: [client.ts](services/mcp/client.ts#L2110-L2150)

## 会话生命周期管理

会话生命周期管理处理连接建立、状态追踪和清理注销。

### 连接预热

`prefetchAllMcpResources` 在应用启动时并行初始化所有配置的 MCP 服务器。它使用分批处理机制控制并发连接数，本地服务器（stdio/sdk）和远程服务器分别使用不同的批次大小。

```typescript
export async function prefetchAllMcpResources(
  mcpConfigs: Record<string, ScopedMcpServerConfig>,
): Promise<{ clients: MCPServerConnection[]; tools: Tool[]; commands: Command[] }> {
  const localServers = []
  const remoteServers = []
  
  // 分离本地和远程服务器
  for (const [name, config] of Object.entries(mcpConfigs)) {
    if (isLocalMcpServer(config)) {
      localServers.push([name, config])
    } else {
      remoteServers.push([name, config])
    }
  }
  
  // 并行处理两组服务器
  await Promise.all([
    processBatched(localServers, getMcpServerConnectionBatchSize(), processServer),
    processBatched(remoteServers, getRemoteMcpServerConnectionBatchSize(), processServer),
  ])
}
```

Sources: [client.ts](services/mcp/client.ts#L2300-L2450)

### 清理注销

清理函数确保服务器进程和资源被正确释放。对于 stdio 传输，清理包括优雅关闭子进程（SIGINT → SIGTERM → SIGKILL 信号升级）。

```typescript
const cleanup = async () => {
  if (inProcessServer) {
    await inProcessServer.close()
    await client.close()
    return
  }
  
  if (serverRef.type === 'stdio') {
    process.kill(stdioTransport.pid, 'SIGINT')
    await waitForProcessExit(stdioTransport.pid, 100)
    
    if (isProcessRunning(stdioTransport.pid)) {
      process.kill(stdioTransport.pid, 'SIGTERM')
      await waitForProcessExit(stdioTransport.pid, 400)
    }
    
    if (isProcessRunning(stdioTransport.pid)) {
      process.kill(stdioTransport.pid, 'SIGKILL')
    }
  }
  
  await client.close()
}

registerCleanup(cleanup)
```

Sources: [client.ts](services/mcp/client.ts#L1400-L1550)

## 错误处理与恢复

MCP 客户端实现了多层次的错误处理和恢复机制，确保连接的健壮性。

### 认证错误处理

`McpAuthError` 是专门的认证错误类型。当工具调用返回 401 状态码时，该错误被抛出并触发认证状态更新，使客户端进入 `needs-auth` 状态。

```typescript
if (errorCode === 401 || e instanceof UnauthorizedError) {
  logEvent('tengu_mcp_tool_call_auth_error', {})
  throw new McpAuthError(
    name,
    `MCP server "${name}" requires re-authorization (token expired)`
  )
}
```

Sources: [client.ts](services/mcp/client.ts#L3270-L3290)

### 会话过期处理

会话过期错误（HTTP 404 + JSON-RPC -32001）触发连接缓存清除和自动重连。

```typescript
if (isMcpSessionExpiredError(e)) {
  logEvent('tengu_mcp_session_expired', {})
  await clearServerCache(name, config)
  throw new McpSessionExpiredError(name)
}

// 检测函数
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus = 'code' in error ? error.code : undefined
  if (httpStatus !== 404) return false
  return error.message.includes('"code":-32001')
}
```

Sources: [client.ts](services/mcp/client.ts#L3290-L3310)

## 扩展机制

MCP 客户端支持多种扩展机制，允许插件和外部系统集成。

### 通道通知

通道通知 (`channelNotification.ts`) 支持 MCP 服务器向用户发送消息的能力。服务器声明 `experimental['claude/channel']` 能力后，可以发送 `notifications/claude/channel` 通知。

```typescript
export function gateChannelServer(
  serverName: string,
  capabilities: ServerCapabilities,
): ChannelGateResult {
  if (!capabilities?.experimental?.['claude/channel']) {
    return { action: 'skip', kind: 'capability', reason: '...' }
  }
  
  if (!isChannelsEnabled()) {
    return { action: 'skip', kind: 'disabled', reason: '...' }
  }
  
  return { action: 'register' }
}
```

Sources: [channelNotification.ts](services/mcp/channelNotification.ts#L1-L200)

### 用户交互请求

Elicitation 机制允许 MCP 服务器向用户请求额外信息或确认。

```typescript
client.setRequestHandler(ElicitRequestSchema, async (request) => {
  const queue: ElicitationRequestEvent[] = []
  
  return new Promise<ElicitResult>((resolve) => {
    setAppState(prev => ({
      ...prev,
      elicitation: {
        queue: [...prev.elicitation.queue, {
          serverName,
          requestId: extra.requestId,
          params: request.params,
          respond: resolve,
        }]
      }
    }))
  })
})
```

Sources: [elicitationHandler.ts](services/mcp/elicitationHandler.ts#L1-L200)

## 总结

MCP 客户端实现采用模块化架构设计，核心组件各司其职又紧密协作。`client.ts` 提供连接和资源管理的基础能力，传输层抽象支持多种连接方式，认证系统处理安全通信，连接管理器协调 React 组件与核心逻辑。这种分层设计使得系统易于扩展新传输类型和认证机制，同时保持了代码的可维护性和可测试性。

Sources: [client.ts](services/mcp/client.ts#L1-L100), [types.ts](services/mcp/types.ts#L1-L100), [config.ts](services/mcp/config.ts#L1-L100)

---

**相关文档**:
- [MCP服务管理与认证](18-mcpfu-wu-guan-li-yu-ren-zheng) - 深入了解 MCP 服务器配置管理和 OAuth 认证流程
- [工具系统](8-gong-ju-xi-tong) - 了解 MCP 工具如何集成到整体工具系统中
- [智能体与任务系统](12-zhi-neng-ti-yu-ren-wu-xi-tong) - 了解智能体如何利用 MCP 资源执行复杂任务
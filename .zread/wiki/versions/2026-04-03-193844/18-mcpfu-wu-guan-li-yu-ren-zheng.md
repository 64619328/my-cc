MCP服务管理与认证系统是Claude Code与MCP服务器之间建立安全连接的核心模块，负责连接生命周期管理、OAuth 2.0认证流程、令牌存储与刷新、以及企业级跨应用访问（XAA）能力。本文档深入解析服务管理架构、认证流程实现和安全机制。

## 架构概览

MCP服务管理采用分层架构设计，将配置管理、连接生命周期、认证处理和数据持久化分离为独立模块，通过React Context和Hook模式实现组件间的状态共享。

```mermaid
graph TB
    subgraph "配置层"
        Config[Config Manager] --> Types[Types Definitions]
        Config --> ConfigScope[Scope: local/user/project/dynamic/enterprise]
    end
    
    subgraph "连接管理层"
        ConnManager[MCPConnectionManager] --> useManage[useManageMCPConnections]
        useManage --> Client[MCP Client]
    end
    
    subgraph "认证层"
        Client --> Auth[ClaudeAuthProvider]
        Auth --> XAA[XAA Orchestrator]
        Auth --> OAuthFlow[OAuth Flow Handler]
        XAA --> IdP[IdP Login]
    end
    
    subgraph "传输层"
        Client --> SSETransport[SSE Transport]
        Client --> HTTPTransport[StreamableHTTP Transport]
        Client --> StdioTransport[Stdio Transport]
        Client --> WSTransport[WebSocket Transport]
    end
    
    subgraph "持久化层"
        Auth --> SecureStorage[Secure Storage<br/>Keychain/macOS]
        SecureStorage --> TokenCache[Token Cache]
        SecureStorage --> XaaIdpCache[XAA IdP Cache]
    end
```

## 服务配置体系

### 配置作用域（ConfigScope）

MCP服务器配置支持多层次作用域，通过`ConfigScope`类型定义区分不同来源的配置，以实现灵活的权限管理和安全控制。

| 作用域 | 说明 | 信任级别 | 典型来源 |
|--------|------|----------|----------|
| `local` | 本地项目配置 | 高 | `.mcp.json` |
| `user` | 用户级配置 | 高 | `~/.claude/settings.json` |
| `project` | 项目级配置 | 中 | 工作区配置 |
| `dynamic` | 插件动态注入 | 依赖插件 | MCP插件服务器 |
| `enterprise` | 企业托管配置 | 依赖策略 | MDM/managed配置 |
| `claudeai` | Claude.ai代理 | 依赖会话 | 远程会话 |
| `managed` | 托管配置 | 依赖策略 | 托管策略 |

配置定义在`services/mcp/types.ts`中，通过Zod schema实现运行时验证，确保配置对象的类型安全和完整性。

```typescript
// services/mcp/types.ts#L10-L15
export const ConfigScopeSchema = lazySchema(() =>
  z.enum([
    'local',
    'user',
    'project',
    'dynamic',
    'enterprise',
    'claudeai',
    'managed',
  ]),
)
```

### 服务器配置类型

MCP服务器配置支持多种传输协议，每种协议有其特定的配置结构：

```typescript
// services/mcp/types.ts#L17-L60
export const TransportSchema = lazySchema(() =>
  z.enum(['stdio', 'sse', 'sse-ide', 'http', 'ws', 'sdk']),
)

export const McpStdioServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('stdio').optional(),
    command: z.string().min(1, 'Command cannot be empty'),
    args: z.array(z.string()).default([]),
    env: z.record(z.string(), z.string()).optional(),
  }),
)

export const McpSSEServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('sse'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    headersHelper: z.string().optional(),
    oauth: McpOAuthConfigSchema().optional(),
  }),
)
```

配置管理器`services/mcp/config.ts`负责从多个来源聚合配置，包括本地文件、用户设置、企业托管配置和插件注入。

```typescript
// services/mcp/config.ts#L50-L70
function addScopeToServers(
  servers: Record<string, McpServerConfig> | undefined,
  scope: ConfigScope,
): Record<string, ScopedMcpServerConfig> {
  if (!servers) {
    return {}
  }
  const scopedServers: Record<string, ScopedMcpServerConfig> = {}
  for (const [name, config] of Object.entries(servers)) {
    scopedServers[name] = { ...config, scope }
  }
  return scopedServers
}
```

## 连接生命周期管理

### 连接状态机

MCP服务器连接采用状态机模式管理，`MCPServerConnection`类型定义了五种连接状态：

```typescript
// services/mcp/types.ts#L130-L180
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

export type FailedMCPServer = {
  name: string
  type: 'failed'
  config: ScopedMcpServerConfig
  error?: string
}

export type NeedsAuthMCPServer = {
  name: string
  type: 'needs-auth'
  config: ScopedMcpServerConfig
}

export type PendingMCPServer = {
  name: string
  type: 'pending'
  config: ScopedMcpServerConfig
  reconnectAttempt?: number
  maxReconnectAttempts?: number
}

export type DisabledMCPServer = {
  name: string
  type: 'disabled'
  config: ScopedMcpServerConfig
}
```

### 连接管理器组件

`MCPConnectionManager`是React Context提供者，通过`useManageMCPConnections` Hook管理所有MCP服务器连接的生命周期：

```typescript
// services/mcp/MCPConnectionManager.tsx
export function MCPConnectionManager(t0) {
  const $ = _c(6)
  const { children, dynamicMcpConfig, isStrictMcpConfig } = t0
  const { reconnectMcpServer, toggleMcpServer } = 
    useManageMCPConnections(dynamicMcpConfig, isStrictMcpConfig)
  // ...
}
```

连接管理器提供两个核心功能：`reconnectMcpServer`用于重新连接指定服务器，`toggleMcpServer`用于启用/禁用服务器。

### 重连策略

连接管理器实现指数退避重连机制，应对网络波动和临时故障：

```typescript
// services/mcp/useManageMCPConnections.ts#L40-L45
const MAX_RECONNECT_ATTEMPTS = 5
const INITIAL_BACKOFF_MS = 1000
const MAX_BACKOFF_MS = 30000
```

当连接失败时，系统按照指数退避策略进行重连：
1. 首次重连：1秒后
2. 第二次重连：2秒后
3. 第三次重连：4秒后
4. 第四次重连：8秒后
5. 第五次重连：16秒后

最大重连延迟限制在30秒，防止过长的等待时间。

## OAuth 2.0认证体系

### 认证流程架构

OAuth认证是MCP服务器与外部服务安全集成的核心机制。系统实现了完整的OAuth 2.0授权代码流程，包括PKCE扩展支持：

```mermaid
sequenceDiagram
    participant User as 用户
    participant CC as Claude Code
    participant Browser as 浏览器
    participant AS as 授权服务器
    participant MCP as MCP服务器
    
    CC->>CC: 1. 创建ClaudeAuthProvider
    CC->>AS: 2. 发现OAuth元数据<br/>(RFC 8414/9728)
    AS-->>CC: 3. 返回授权服务器元数据
    CC->>CC: 4. 生成code_verifier和code_challenge
    CC->>CC: 5. 启动本地回调服务器
    CC->>Browser: 6. 打开授权URL
    Browser->>AS: 7. 重定向到授权端点
    User->>AS: 8. 用户登录并授权
    AS->>Browser: 9. 重定向到localhost回调
    Browser->>CC: 10. 携带code和state
    CC->>AS: 11. 交换授权码<br/>(code + code_verifier)
    AS-->>CC: 12. 返回access_token和refresh_token
    CC->>CC: 13. 令牌存储到Keychain
    CC->>MCP: 14. 使用access_token连接
```

### ClaudeAuthProvider实现

`ClaudeAuthProvider`是OAuth客户端提供者接口的实现，负责管理OAuth令牌的生命周期：

```typescript
// services/mcp/auth.ts#L1300-L1350
export class ClaudeAuthProvider implements OAuthClientProvider {
  private serverName: string
  private serverConfig: McpSSEServerConfig | McpHTTPServerConfig
  private redirectUri: string
  private handleRedirection: boolean
  private _codeVerifier?: string
  private _authorizationUrl?: string
  private _state?: string
  private _scopes?: string
  private _metadata?: AuthorizationServerMetadata
  private _refreshInProgress?: Promise<OAuthTokens | undefined>
  private _pendingStepUpScope?: string
  // ...
}
```

### 令牌刷新机制

系统实现带锁机制的令牌刷新，防止多进程并发刷新导致的状态不一致：

```typescript
// services/mcp/auth.ts#L1580-L1640
async refreshAuthorization(
  refreshToken: string,
): Promise<OAuthTokens | undefined> {
  const serverKey = getServerKey(this.serverName, this.serverConfig)
  const claudeDir = getClaudeConfigHomeDir()
  await mkdir(claudeDir, { recursive: true })
  const sanitizedKey = serverKey.replace(/[^a-zA-Z0-9]/g, '_')
  const lockfilePath = join(claudeDir, `mcp-refresh-${sanitizedKey}.lock`)

  let release: (() => Promise<void>) | undefined
  for (let retry = 0; retry < MAX_LOCK_RETRIES; retry++) {
    try {
      release = await lockfile.lock(lockfilePath, {
        realpath: false,
        onCompromised: () => {},
      })
      break
    } catch (e: unknown) {
      if (code === 'ELOCKED') {
        await sleep(1000 + Math.random() * 1000)
        continue
      }
      break
    }
  }
  // ...执行刷新逻辑
}
```

### 敏感参数保护

OAuth流程中的敏感参数（state、nonce、code_verifier等）在日志中被脱敏：

```typescript
// services/mcp/auth.ts#L60-L90
const SENSITIVE_OAUTH_PARAMS = [
  'state',
  'nonce',
  'code_challenge',
  'code_verifier',
  'code',
]

function redactSensitiveUrlParams(url: string): string {
  try {
    const parsedUrl = new URL(url)
    for (const param of SENSITIVE_OAUTH_PARAMS) {
      if (parsedUrl.searchParams.has(param)) {
        parsedUrl.searchParams.set(param, '[REDACTED]')
      }
    }
    return parsedUrl.toString()
  } catch {
    return url
  }
}
```

### 非标准错误规范化

针对Slack等使用非标准错误码的服务器，实现错误规范化处理：

```typescript
// services/mcp/auth.ts#L120-L150
const NONSTANDARD_INVALID_GRANT_ALIASES = new Set([
  'invalid_refresh_token',
  'expired_refresh_token',
  'token_expired',
])

export async function normalizeOAuthErrorBody(
  response: Response,
): Promise<Response> {
  // 将非标准错误码映射到RFC 6749标准码
  if (OAuthTokensSchema.safeParse(parsed).success) {
    return new Response(text, response)
  }
  const result = OAuthErrorResponseSchema.safeParse(parsed)
  if (!result.success) {
    return new Response(text, response)
  }
  const normalized = NONSTANDARD_INVALID_GRANT_ALIASES.has(result.data.error)
    ? { error: 'invalid_grant', error_description: result.data.error_description }
    : result.data
  return new Response(jsonStringify(normalized), { status: 400, ... })
}
```

## 跨应用访问认证（XAA/SEP-990）

### XAA架构概述

XAA（Cross-App Access）是企业级MCP服务器认证方案，通过一次IdP登录实现多个MCP服务器的免交互认证，避免每个服务器都需要用户授权：

```mermaid
graph LR
    subgraph "身份提供者 IdP"
        IdPLogin[OIDC登录]
        IdPTokenExchange[Token Exchange<br/>RFC 8693]
    end
    
    subgraph "授权服务器 AS"
        ASDiscovery[AS元数据发现<br/>RFC 8414/9728]
        JwtBearerGrant[JWT Bearer Grant<br/>RFC 7523]
    end
    
    subgraph "MCP服务器"
        MCPServer1[Server 1]
        MCPServer2[Server 2]
        MCPServerN[Server N]
    end
    
    IdPLogin -->|id_token| IdPTokenExchange
    IdPTokenExchange -->|ID-JAG| JwtBearerGrant
    JwtBearerGrant -->|access_token| MCPServer1
    JwtBearerGrant -->|access_token| MCPServer2
    JwtBearerGrant -->|access_token| MCPServerN
```

### XAA认证流程

XAA认证分为两个阶段：IdP登录和令牌交换：

```typescript
// services/mcp/xaa.ts#L20-L50
/**
 * XAA实现两个RFC的链式调用：
 * 1. RFC 8693 Token Exchange: id_token → ID-JAG
 * 2. RFC 7523 JWT Bearer Grant: ID-JAG → access_token
 */
const TOKEN_EXCHANGE_GRANT = 'urn:ietf:params:oauth:grant-type:token-exchange'
const JWT_BEARER_GRANT = 'urn:ietf:params:oauth:grant-type:jwt-bearer'
const ID_JAG_TOKEN_TYPE = 'urn:ietf:params:oauth:token-type:id-jag'
const ID_TOKEN_TYPE = 'urn:ietf:params:oauth:token-type:id_token'
```

### IdP登录管理

IdP登录实现OIDC授权码+PKCE流程，支持令牌缓存：

```typescript
// services/mcp/xaaIdpLogin.ts#L40-L80
export function getCachedIdpIdToken(idpIssuer: string): string | undefined {
  const storage = getSecureStorage()
  const data = storage.read()
  const entry = data?.mcpXaaIdp?.[issuerKey(idpIssuer)]
  if (!entry) return undefined
  const remainingMs = entry.expiresAt - Date.now()
  // 60秒缓冲期，防止边缘情况下的过期
  if (remainingMs <= ID_TOKEN_EXPIRY_BUFFER_S * 1000) return undefined
  return entry.idToken
}
```

### 令牌交换实现

```typescript
// services/mcp/xaa.ts#L230-L300
export async function requestJwtAuthorizationGrant(opts: {
  tokenEndpoint: string
  audience: string
  resource: string
  idToken: string
  clientId: string
  clientSecret?: string
  scope?: string
  fetchFn?: FetchLike
}): Promise<JwtAuthGrantResult> {
  const params = new URLSearchParams({
    grant_type: TOKEN_EXCHANGE_GRANT,
    requested_token_type: ID_JAG_TOKEN_TYPE,
    audience: opts.audience,
    resource: opts.resource,
    subject_token: opts.idToken,
    subject_token_type: ID_TOKEN_TYPE,
    client_id: opts.clientId,
  })
  // ...
}
```

### XAA错误处理

```typescript
// services/mcp/xaa.ts#L75-L90
export class XaaTokenExchangeError extends Error {
  readonly shouldClearIdToken: boolean
  constructor(message: string, shouldClearIdToken: boolean) {
    super(message)
    this.name = 'XaaTokenExchangeError'
    this.shouldClearIdToken = shouldClearIdToken
  }
}
```

错误分类决定是否清除缓存的id_token：
- **4xx错误/invalid_grant**：清除缓存（令牌被撤销或失效）
- **5xx错误**：保留缓存（可能是IdP临时故障，令牌可能仍然有效）

## 令牌存储与安全

### 安全存储架构

令牌存储使用平台原生的安全存储机制：
- **macOS**：Keychain
- **其他平台**：加密文件存储

```typescript
// services/mcp/auth.ts#L380-L420
export function getServerKey(
  serverName: string,
  serverConfig: McpSSEServerConfig | McpHTTPServerConfig,
): string {
  const configJson = jsonStringify({
    type: serverConfig.type,
    url: serverConfig.url,
    headers: config.headers || {},
  })
  const hash = createHash('sha256')
    .update(configJson)
    .digest('hex')
    .substring(0, 16)
  return `${serverName}|${hash}`
}
```

服务器密钥由名称和配置哈希生成，确保不同配置的同名服务器使用独立的令牌存储。

### 发现状态缓存

```typescript
// services/mcp/auth.ts#L1500-L1540
async saveDiscoveryState(state: OAuthDiscoveryState): Promise<void> {
  // 仅缓存URL，不缓存完整元数据
  // 完整元数据约1.5-2KB/服务器，可能超过macOS Keychain的4KB stdin限制
  const updatedData: SecureStorageData = {
    ...existingData,
    mcpOAuth: {
      ...existingData.mcpOAuth,
      [serverKey]: {
        ...existingData.mcpOAuth?.[serverKey],
        discoveryState: {
          authorizationServerUrl: state.authorizationServerUrl,
          resourceMetadataUrl: state.resourceMetadataUrl,
        },
      },
    },
  }
  storage.update(updatedData)
}
```

### 令牌撤销

```typescript
// services/mcp/auth.ts#L400-L500
async function revokeToken({
  serverName,
  endpoint,
  token,
  tokenTypeHint,
  clientId,
  clientSecret,
  accessToken,
  authMethod = 'client_secret_basic',
}: {
  // RFC 7009：公开客户端使用client_id in body
  // 不使用Authorization header携带Bearer token
}): Promise<void> {
  // 先尝试RFC 7009兼容方式
  // 若返回401，回退到Bearer auth
}
```

## OAuth回调端口管理

### 端口分配策略

OAuth回调使用localhost动态端口分配，优先使用用户配置的端口：

```typescript
// services/mcp/oauthPort.ts#L20-L60
const REDIRECT_PORT_RANGE =
  getPlatform() === 'windows'
    ? { min: 39152, max: 49151 }
    : { min: 49152, max: 65535 }

export async function findAvailablePort(): Promise<number> {
  const configuredPort = getMcpOAuthCallbackPort()
  if (configuredPort) {
    return configuredPort
  }
  // 随机选择端口，避免可预测性
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    const port = min + Math.floor(Math.random() * range)
    // 检测端口可用性...
  }
}
```

## 动态请求头管理

### headersHelper机制

支持通过外部脚本动态生成认证头，适用于需要实时令牌或签名的场景：

```typescript
// services/mcp/headersHelper.ts#L30-L80
export async function getMcpHeadersFromHelper(
  serverName: string,
  config: McpSSEServerConfig | McpHTTPServerConfig | McpWebSocketServerConfig,
): Promise<Record<string, string> | null> {
  if (!config.headersHelper) {
    return null
  }
  // 安全检查：项目/本地配置的headersHelper需要workspace trust
  if (isMcpServerFromProjectOrLocalSettings(config) && 
      !getIsNonInteractiveSession() && 
      !checkHasTrustDialogAccepted()) {
    return null
  }
  const execResult = await execFileNoThrowWithCwd(
    config.headersHelper, [], {
    env: {
      ...process.env,
      CLAUDE_CODE_MCP_SERVER_NAME: serverName,
      CLAUDE_CODE_MCP_SERVER_URL: config.url,
    },
  })
  // 解析返回的JSON headers
}
```

## 认证工具集成

### McpAuthTool

为需要认证但尚未认证的服务器创建伪工具，引导用户完成认证流程：

```typescript
// tools/McpAuthTool/McpAuthTool.ts#L40-L80
export function createMcpAuthTool(
  serverName: string,
  config: ScopedMcpServerConfig,
): Tool<InputSchema, McpAuthOutput> {
  return {
    name: buildMcpToolName(serverName, 'authenticate'),
    isMcp: true,
    mcpInfo: { serverName, toolName: 'authenticate' },
    async call(_input, context) {
      // 启动OAuth流程，捕获授权URL
      let resolveAuthUrl: ((url: string) => void) | undefined
      const authUrlPromise = new Promise<string>(resolve => {
        resolveAuthUrl = resolve
      })
      
      const oauthPromise = performMCPOAuthFlow(
        serverName, sseOrHttpConfig,
        u => resolveAuthUrl?.(u),
        controller.signal,
        { skipBrowserOpen: true }
      )
      
      // OAuth完成后自动重连
      void oauthPromise.then(async () => {
        clearMcpAuthCache()
        const result = await reconnectMcpServerImpl(serverName, config)
        // 更新AppState中的工具列表
      })
      
      return { data: { status: 'auth_url', authUrl, message } }
    }
  }
}
```

## 会话过期处理

### 错误检测

检测MCP服务器的会话过期错误（HTTP 404 + JSON-RPC code -32001）：

```typescript
// services/mcp/client.ts#L120-L145
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus = 'code' in error 
    ? (error as Error & { code?: number }).code 
    : undefined
  if (httpStatus !== 404) {
    return false
  }
  // 检查JSON-RPC错误码
  return (
    error.message.includes('"code":-32001') ||
    error.message.includes('"code": -32001')
  )
}
```

### 自动重连

当检测到会话过期时，自动清除连接缓存并重新建立连接：

```typescript
// services/mcp/client.ts#handleRemoteAuthFailure
function handleRemoteAuthFailure(
  name: string,
  serverRef: ScopedMcpServerConfig,
  transportType: 'sse' | 'http' | 'claudeai-proxy',
): MCPServerConnection {
  logEvent('tengu_mcp_server_needs_auth', { transportType, ... })
  setMcpAuthCacheEntry(name)
  return { name, type: 'needs-auth', config: serverRef }
}
```

## 总结

MCP服务管理与认证系统通过分层架构实现了灵活的服务器连接管理和企业级安全认证。核心设计要点包括：

1. **多层次配置作用域**：支持从本地项目到企业托管的差异化信任级别
2. **状态机连接管理**：五种连接状态配合指数退避重连，确保连接的可靠性
3. **完整OAuth 2.0支持**：包括授权码流程、PKCE扩展、非标准错误规范化
4. **XAA企业认证**：一次IdP登录，多个服务器免交互认证
5. **安全令牌存储**：平台原生Keychain配合智能缓存策略
6. **动态认证头**：headersHelper机制支持复杂的认证需求

---

**相关文档**：
- [MCP客户端实现](17-mcpke-hu-duan-shi-xian) - 深入了解MCP SDK客户端的集成方式
- [权限与安全系统](19-quan-xian-yu-an-quan-xi-tong) - 了解权限管理如何与MCP认证协同工作
- [API与引导服务](22-apiyu-yin-dao-fu-wu) - 了解认证服务如何与后端API集成

**Sources**: 
- [services/mcp/auth.ts](services/mcp/auth.ts#L1-L2466)
- [services/mcp/types.ts](services/mcp/types.ts#L1-L259)
- [services/mcp/client.ts](services/mcp/client.ts#L1-L400)
- [services/mcp/config.ts](services/mcp/config.ts#L1-L200)
- [services/mcp/xaa.ts](services/mcp/xaa.ts#L1-L512)
- [services/mcp/xaaIdpLogin.ts](services/mcp/xaaIdpLogin.ts#L1-L200)
- [services/mcp/oauthPort.ts](services/mcp/oauthPort.ts#L1-L79)
- [services/mcp/headersHelper.ts](services/mcp/headersHelper.ts#L1-L139)
- [services/mcp/MCPConnectionManager.tsx](services/mcp/MCPConnectionManager.tsx#L1-L73)
- [services/mcp/useManageMCPConnections.ts](services/mcp/useManageMCPConnections.ts#L1-L200)
- [tools/McpAuthTool/McpAuthTool.ts](tools/McpAuthTool/McpAuthTool.ts#L1-L216)
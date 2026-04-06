MCP（Model Context Protocol，模型上下文协议）集成是 Claude Code 与外部工具和服务进行交互的核心机制。本文档详细阐述 MCP 协议集成的架构设计、传输层实现、客户端管理、认证机制以及工具暴露模型。

## 架构总览

MCP 集成采用分层架构设计，核心组件包括传输层抽象、客户端管理器、工具封装和认证处理。以下 Mermaid 图展示了整体架构：

```mermaid
flowchart TB
    subgraph "CLI进程"
        MC[MCPTool 封装]
        TE[工具执行层]
        CM[MCPConnectionManager]
        CC[MCP Client]
    end
    
    subgraph "传输层"
        STDIO[StdioClientTransport]
        SSE[SSEClientTransport]
        HTTP[StreamableHTTPClientTransport]
        WS[WebSocketTransport]
        SDKT[SdkControlClientTransport]
    end
    
    subgraph "MCP Servers"
        SS[StdIO Server]
        RS[Remote Server]
        SDK[SDK Server]
    end
    
    MC --> TE
    TE --> CC
    CC --> CM
    CM -->|选择传输| STDIO
    CM -->|选择传输| SSE
    CM -->|选择传输| HTTP
    CM -->|选择传输| WS
    CM -->|选择传输| SDKT
    
    STDIO --> SS
    SSE --> RS
    HTTP --> RS
    WS --> RS
    SDKT --> SDK
```

## 核心类型系统

MCP 配置系统基于 Zod schema 构建，支持多种服务器配置类型和作用域管理。

### 服务器配置类型

配置系统定义了 8 种服务器配置类型，通过 `McpServerConfigSchema` 联合类型统一管理：

| 配置类型 | 传输协议 | 用途 |
|---------|---------|------|
| `stdio` | 标准输入/输出 | 本地进程通信 |
| `sse` | Server-Sent Events | 远程服务器推送 |
| `sse-ide` | SSE (IDE扩展专用) | IDE集成 |
| `http` | Streamable HTTP | RESTful API |
| `ws` | WebSocket | 双向实时通信 |
| `ws-ide` | WebSocket (IDE专用) | IDE集成 |
| `sdk` | SDK控制传输 | 进程内通信 |
| `claudeai-proxy` | CCR代理 | Claude.ai连接器 |

Sources: [types.ts](services/mcp/types.ts#L1-L200)

### 配置作用域

服务器配置支持多层级作用域管理，通过 `ConfigScopeSchema` 定义：

```typescript
type ConfigScope = 'local' | 'user' | 'project' | 'dynamic' | 'enterprise' | 'claudeai' | 'managed'
```

作用域决定了配置的生效范围和优先级：
- **local**: 仅当前会话有效
- **user**: 用户全局配置
- **project**: 项目级 `.mcp.json` 配置
- **dynamic**: 动态注入的配置
- **enterprise**: 企业托管配置
- **claudeai**: Claude.ai MCP 服务
- **managed**: MDM 托管配置

Sources: [types.ts](services/mcp/types.ts#L10-L20)

## 传输层实现

传输层是 MCP 协议通信的基础，提供了多种传输机制以适应不同场景。

### StdioClientTransport

标准输入/输出传输用于与本地子进程通信，适用于启动本地 MCP 服务器的场景。CLI 启动子进程并通过 stdin/stdout 进行 JSON-RPC 消息交换。

```mermaid
sequenceDiagram
    participant CLI as Claude Code CLI
    participant ST as StdioClientTransport
    participant Server as MCP Server (子进程)
    
    CLI->>ST: 创建传输实例
    ST->>Server: 启动子进程
    Server-->>ST: 连接就绪
    CLI->>ST: send(JSON-RPC Request)
    ST->>Server: stdin.write(message)
    Server->>Server: 处理请求
    Server-->>ST: stdout.write(response)
    ST-->>CLI: onmessage(response)
```

### WebSocketTransport

WebSocket 传输支持双向实时通信，实现位于 `utils/mcpWebSocketTransport.ts`：

- 统一接口适配 Bun 原生 WebSocket 和 Node.js `ws` 包
- 自动处理连接状态管理和错误恢复
- 事件监听器自动清理防止内存泄漏

```typescript
export class WebSocketTransport implements Transport {
  constructor(private ws: WebSocketLike) {
    this.opened = new Promise((resolve, reject) => {
      // 自动处理连接建立
    })
  }
  // 自动检测 Bun vs Node 环境并使用对应的事件处理
}
```

Sources: [mcpWebSocketTransport.ts](utils/mcpWebSocketTransport.ts#L1-L200)

### SDK 控制传输

SDK 控制传输是专为进程内 MCP 服务器通信设计的桥接机制。该传输允许 MCP 服务器在 SDK 进程中运行，同时与 CLI 进程中的 MCP 客户端通信。

```mermaid
flowchart LR
    subgraph "CLI进程"
        MCC[MCP Client]
        SCCT[SdkControlClientTransport]
    end
    
    subgraph "进程间通信"
        CReq[Control Request]
        CRes[Control Response]
    end
    
    subgraph "SDK进程"
        SCST[SdkControlServerTransport]
        Server[MCP Server]
    end
    
    MCC -->|JSON-RPC| SCCT
    SCCT -->|包装请求| CReq
    CReq -->|stdout| SCST
    SCST -->|JSON-RPC| Server
    Server -->|响应| SCST
    SCST -->|回调| CRes
    CRes -->|stdin| SCCT
    SCCT -->|解包响应| MCC
```

Sources: [SdkControlTransport.ts](services/mcp/SdkControlTransport.ts#L1-L137)

## MCP 客户端管理

### MCPConnectionManager

连接管理器通过 React Context 提供全局状态管理，负责：

1. 维护服务器连接状态
2. 处理重连逻辑
3. 与 AppState 同步

```typescript
export function MCPConnectionManager({ 
  children, 
  dynamicMcpConfig, 
  isStrictMcpConfig 
}: MCPConnectionManagerProps) {
  const { reconnectMcpServer, toggleMcpServer } = useManageMCPConnections(
    dynamicMcpConfig, 
    isStrictMcpConfig
  )
  // 提供 Context 给子组件使用
}
```

Sources: [MCPConnectionManager.tsx](services/mcp/MCPConnectionManager.tsx#L1-L73)

### useManageMCPConnections Hook

该 Hook 是连接管理的核心，包含以下功能：

| 功能 | 说明 |
|-----|------|
| 初始化连接 | 基于配置启动 MCP 服务器连接 |
| 状态同步 | 将连接状态更新到 AppState |
| 自动重连 | SSE 连接断开后自动重试（指数退避） |
| 动态配置 | 支持运行时配置变更 |

重连策略采用指数退避算法：
- 最大重连次数: 5 次
- 初始间隔: 1000ms
- 最大间隔: 30000ms

Sources: [useManageMCPConnections.ts](services/mcp/useManageMCPConnections.ts#L1-L200)

### 连接生命周期

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting: reconnectMcpServerImpl()
    Connecting --> Connected: 连接成功
    Connecting --> Failed: 错误/超时
    Failed --> Connecting: 重试
    Connected --> Reconnecting: 连接断开
    Reconnecting --> Connected: 重连成功
    Reconnecting --> Failed: 重试耗尽
    Connected --> Disconnected: 手动断开
```

## 工具封装与执行

### MCPTool 工具定义

MCP 工具通过统一的 `MCPTool` 接口封装，暴露给模型使用：

```typescript
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',
  maxResultSizeChars: 100_000,
  inputSchema: z.object({}).passthrough(),
  outputSchema: z.string().describe('MCP tool execution result'),
  // 动态属性在 client.ts 中覆盖
})
```

Sources: [MCPTool.ts](tools/MCPTool/MCPTool.ts#L1-L78)

### 工具名称规范化

服务器名称和工具名需要规范化以兼容 API 规范：

```typescript
export function normalizeNameForMCP(name: string): string {
  // 替换非法字符为下划线
  let normalized = name.replace(/[^a-zA-Z0-9_-]/g, '_')
  // Claude.ai 服务器特殊处理
  if (name.startsWith('claude.ai ')) {
    normalized = normalized.replace(/_+/g, '_').replace(/^_|_$/g, '')
  }
  return normalized
}
```

工具调用时使用 `serverName__toolName` 格式进行唯一标识。

Sources: [normalization.ts](services/mcp/normalization.ts#L1-L24)

### 工具执行流程

```mermaid
sequenceDiagram
    participant Model as Claude Model
    participant TE as ToolExecution
    participant CC as MCP Client
    participant Server as MCP Server
    
    Model->>TE: 调用 mcp 工具
    TE->>CC: ensureConnectedClient(serverName)
    CC->>CC: 查找/创建连接
    TE->>CC: callTool(toolName, args)
    CC->>Server: JSON-RPC: tools/call
    Server->>Server: 执行工具
    Server-->>CC: 工具结果
    CC-->>TE: MCPToolResult
    TE-->>Model: 工具结果块
```

## 认证与授权

### OAuth 认证流程

MCP 服务器支持 OAuth 2.0 认证，完整流程如下：

```mermaid
sequenceDiagram
    participant CLI as Claude Code
    participant Server as MCP Server
    participant IdP as OAuth Provider
    
    CLI->>Server: 连接请求
    Server-->>CLI: 401 Unauthorized + WWW-Authenticate
    CLI->>CLI: 发现 OAuth 元数据
    CLI->>IdP: 授权请求
    IdP-->>User: 登录页面
    User->>IdP: 完成认证
    IdP-->>CLI: 回调 + 授权码
    CLI->>IdP: 交换令牌
    IdP-->>CLI: access_token + refresh_token
    CLI->>Server: 携带令牌重试请求
    Server-->>CLI: 成功响应
```

Sources: [auth.ts](services/mcp/auth.ts#L1-L2466)

### Token 刷新机制

认证模块实现了自动 Token 刷新功能：

```typescript
async function refreshTokenIfNeeded(
  config: McpSSEServerConfig | McpHTTPServerConfig,
  client: Client
): Promise<void> {
  // 检查 Token 过期时间
  // 必要时调用 OAuth 刷新端点
  // 处理特殊错误码（如 Slack 的 non-standard 错误）
}
```

特殊错误处理包括 Slack 等服务使用的非标准错误码（如 `invalid_refresh_token`、`expired_refresh_token`）规范化为 RFC 6749 标准。

Sources: [auth.ts](services/mcp/auth.ts#L80-L140)

### XAA 跨应用访问

Cross-App Access (XAA/SEP-990) 支持企业级跨服务访问：

```typescript
interface McpXaaConfig {
  enabled: boolean
  // IdP 连接详情从 settings.xaaIdp 读取
}
```

Sources: [types.ts](services/mcp/types.ts#L36-L40)

## Elicitation 机制

Elicitation 允许 MCP 服务器向用户请求额外信息或确认。

### 请求处理流程

```mermaid
flowchart TD
    Start[收到 ElicitRequest] --> CheckHook{运行 Hook}
    CheckHook -->|有 Hook 响应| Return[返回响应]
    CheckHook -->|无 Hook 响应| CheckMode{请求模式}
    CheckMode -->|form| QueueForm[入队等待用户输入]
    CheckMode -->|url| SendUrl[发送 URL 给用户]
    QueueForm --> UserInput[用户输入响应]
    SendUrl --> Waiting[等待用户完成]
    Waiting --> Dismiss{用户操作}
    Dismiss -->|Skip| Return
    Dismiss -->|Retry| Return
    UserInput --> Return
```

Sources: [elicitationHandler.ts](services/mcp/elicitationHandler.ts#L1-L150)

### 错误重试elicitation

服务器可发送 `-32042` 错误码触发基于错误的重试机制：

```typescript
// 在 ElicitRequestSchema 中定义
type ElicitRequestParams = {
  message: string
  requestedSchema: object
  mode?: 'form' | 'auto-submit' | 'url'
  error?: {
    code: number  // -32042 表示错误重试
    message: string
  }
}
```

## MCP 服务器入口

Claude Code 可作为 MCP 服务器运行，暴露内置工具给其他 MCP 客户端：

```mermaid
flowchart LR
    subgraph "外部 MCP Client"
        Ext[外部 Claude Code]
    end
    
    Ext -->|ListTools| S[ListToolsRequestSchema]
    Ext -->|CallTool| C[CallToolRequestSchema]
    
    S -->|所有工具列表| Server1[内置工具]
    C -->|执行| Server2[工具执行器]
    Server2 -->|结果| Ext
```

Sources: [entrypoints/mcp.ts](entrypoints/mcp.ts#L1-L197)

## 频道通知系统

频道通知是 MCP 服务器向 Claude Code 推送消息的机制，支持 Discord、Slack 等平台集成：

```typescript
export const ChannelMessageNotificationSchema = z.object({
  method: 'notifications/claude/channel',
  params: {
    content: z.string(),
    meta: z.record(z.string(), z.string()).optional()
  }
})
```

消息被包装为 XML 格式：
```xml
<channel source="slack" chat_id="C123">
  用户消息内容
</channel>
```

Sources: [channelNotification.ts](services/mcp/channelNotification.ts#L1-L200)

## 配置管理

### .mcp.json 配置文件

项目级配置通过 `.mcp.json` 文件管理：

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    },
    "github": {
      "type": "http",
      "url": "https://api.github.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

Sources: [config.ts](services/mcp/config.ts#L1-L200)

### 配置写入

配置写入采用原子操作确保一致性：

```typescript
async function writeMcpjsonFile(config: McpJsonConfig): Promise<void> {
  const mcpJsonPath = join(getCwd(), '.mcp.json')
  const tempPath = `${mcpJsonPath}.tmp.${process.pid}.${Date.now()}`
  
  // 写入临时文件
  const handle = await open(tempPath, 'w')
  await handle.writeFile(jsonStringify(config, null, 2))
  await handle.datasync()
  await handle.close()
  
  // 原子重命名
  await rename(tempPath, mcpJsonPath)
}
```

Sources: [config.ts](services/mcp/config.ts#L50-L100)

## 下一步

完成 MCP 协议集成的学习后，建议继续深入以下主题：

- [MCP客户端实现](17-mcpke-hu-duan-shi-xian) - 深入了解客户端实现的细节
- [MCP服务管理与认证](18-mcpfu-wu-guan-li-yu-ren-zheng) - 服务生命周期和认证机制
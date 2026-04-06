文件操作工具是 Claude Code 工具系统的核心组成部分，提供对本地文件系统的读写、搜索和编辑能力。这些工具通过统一的工具基类架构实现，结合精细的权限控制和安全验证机制，为 AI 智能体提供安全、可控的文件操作能力。

## 工具类型概览

文件操作工具集包含五个核心工具，每个工具专注于特定的文件操作场景：

```mermaid
graph TB
    subgraph "文件操作工具集"
        FR[FileReadTool<br/>文件读取]
        FW[FileWriteTool<br/>文件写入]
        FE[FileEditTool<br/>文件编辑]
        G[GlobTool<br/>模式匹配]
        GR[GrepTool<br/>内容搜索]
    end
    
    subgraph "权限系统"
        PERM[权限检查]
        FS[文件系统权限]
    end
    
    FR --> PERM
    FW --> PERM
    FE --> PERM
    G --> PERM
    GR --> PERM
    PERM --> FS
```

| 工具名称 | 功能描述 | 权限类型 | 最大结果大小 |
|---------|---------|---------|-------------|
| FileReadTool (Read) | 读取文件内容 | 读 | 256KB / 25000 tokens |
| FileWriteTool (Write) | 创建或覆盖文件 | 写 | 100,000 chars |
| FileEditTool (Edit) | 原地编辑文件 | 写 | 100,000 chars |
| GlobTool (Glob) | 模式匹配查找文件 | 读 | 100 文件 |
| GrepTool (Search) | 正则搜索文件内容 | 读 | 20,000 chars |

Sources: [tools.ts](tools.ts#L1-L50), [tools/FileReadTool/FileReadTool.ts](tools/FileReadTool/FileReadTool.ts#L1-L100)

## FileReadTool 详解

FileReadTool 是文件读取的核心工具，支持多种文件类型的智能解析。

### 输入输出模式

```typescript
// 输入 schema
const inputSchema = z.strictObject({
  file_path: z.string().describe('文件绝对路径'),
  offset: z.number().optional().describe('起始行号'),
  limit: z.number().optional().describe('读取行数限制'),
  pages: z.string().optional().describe('PDF 页码范围'),
})

// 输出类型
type Output = 
  | { type: 'text'; numLines: number }
  | { type: 'image'; file: ImageFile }
  | { type: 'pdf'; file: PDFFile }
  | { type: 'notebook'; cells: NotebookCell[] }
  | { type: 'file_unchanged' }
```

Sources: [tools/FileReadTool/FileReadTool.ts](tools/FileReadTool/FileReadTool.ts#L200-L400)

### 智能文件处理

FileReadTool 内置对多种文件类型的自动识别和处理：

**图像文件处理**：自动检测 PNG、JPG、GIF、WebP 等格式，生成文件元数据描述。macOS 截图文件还支持不同空格字符的路径解析兼容。

```typescript
const IMAGE_EXTENSIONS = new Set(['png', 'jpg', 'jpeg', 'gif', 'webp'])
```

**PDF 文件支持**：大型 PDF（超过 10 页）必须指定页码范围 `pages` 参数，每次请求最多 20 页。

**Jupyter Notebook**：自动解析 `.ipynb` 文件，返回所有单元格及其输出内容。

**设备文件防护**：内置 `/dev/` 路径黑名单，防止读取阻塞设备或无限输出文件。

Sources: [tools/FileReadTool/FileReadTool.ts](tools/FileReadTool/FileReadTool.ts#L100-L200), [tools/FileReadTool/prompt.ts](tools/FileReadTool/prompt.ts#L1-L50)

### 文件读取限制

```typescript
type FileReadingLimits = {
  maxTokens: number        // 默认 25000，可通过环境变量覆盖
  maxSizeBytes: number     // 默认 256KB (MAX_OUTPUT_SIZE)
  includeMaxSizeInPrompt?: boolean
  targetedRangeNudge?: boolean
}
```

限制优先级：环境变量 > GrowthBook 实验配置 > 硬编码默认值

Sources: [tools/FileReadTool/limits.ts](tools/FileReadTool/limits.ts#L1-L93)

## FileWriteTool 与 FileEditTool

这两个工具都负责文件内容修改，但使用场景不同。

### FileWriteTool 创建或覆盖文件

```typescript
const inputSchema = z.strictObject({
  file_path: z.string().describe('文件绝对路径'),
  content: z.string().describe('写入内容'),
})

const outputSchema = z.object({
  type: z.enum(['create', 'update']),  // 区分新建还是更新
  filePath: string,
  structuredPatch: HunkSchema[],
})
```

关键约束：对于已存在的文件，必须先使用 FileReadTool 读取文件内容，否则写入操作会失败。

Sources: [tools/FileWriteTool/FileWriteTool.ts](tools/FileWriteTool/FileWriteTool.ts#L1-L100), [tools/FileWriteTool/prompt.ts](tools/FileWriteTool/prompt.ts#L1-L19)

### FileEditTool 原地编辑

```typescript
const inputSchema = z.strictObject({
  file_path: z.string().describe('文件绝对路径'),
  old_string: z.string().describe('待替换文本'),
  new_string: z.string().describe('替换后文本'),
  replace_all: z.boolean().default(false),  // 全部替换选项
})
```

编辑策略建议：
- 使用最小且唯一的 `old_string` 定位目标（通常 2-4 行即可）
- 对于变量重命名等场景，使用 `replace_all: true`
- 文件最大编辑限制为 1GB

Sources: [tools/FileEditTool/FileEditTool.ts](tools/FileEditTool/FileEditTool.ts#L1-L150), [tools/FileEditTool/types.ts](tools/FileEditTool/types.ts#L1-L86)

### 编辑安全机制

**团队记忆文件保护**：自动检测并阻止向包含敏感信息的团队记忆文件写入新内容。

**文件变更检测**：如果文件在读取后被外部程序修改，编辑操作会失败并返回 `FILE_UNEXPECTEDLY_MODIFIED_ERROR`。

```typescript
export const FILE_UNEXPECTEDLY_MODIFIED_ERROR =
  'File has been unexpectedly modified. Read it again before attempting to write it.'
```

Sources: [tools/FileEditTool/constants.ts](tools/FileEditTool/constants.ts#L1-L12)

## GlobTool 与 GrepTool 搜索工具

### GlobTool 模式匹配

GlobTool 提供基于 glob 模式的文件名搜索：

```typescript
const inputSchema = z.strictObject({
  pattern: z.string().describe('glob 模式，如 "**/*.js"'),
  path: z.string().optional().describe('搜索目录，默认当前目录'),
})

const outputSchema = z.object({
  durationMs: number,        // 执行耗时
  numFiles: number,          // 匹配文件数
  filenames: string[],       // 文件路径数组
  truncated: boolean,        // 是否截断
})
```

关键特性：
- 默认为只读工具（`isReadOnly: true`）
- 支持并发执行（`isConcurrencySafe: true`）
- 结果限制 100 个文件

Sources: [tools/GlobTool/GlobTool.ts](tools/GlobTool/GlobTool.ts#L1-L199)

### GrepTool 正则搜索

GrepTool 基于 ripgrep 提供强大的内容搜索能力：

```typescript
const inputSchema = z.strictObject({
  pattern: z.string().describe('正则表达式模式'),
  path: z.string().optional(),                    // 搜索路径
  glob: z.string().optional(),                    // glob 过滤
  output_mode: z.enum(['content', 'files_with_matches', 'count']),
  '-B' / '-A' / '-C': contextLines,              // 上下文行数
  '-n': boolean,                                 // 显示行号
  '-i': boolean,                                 // 忽略大小写
  type: z.string().optional(),                   // 文件类型
  head_limit: number,                            // 结果限制
  multiline: boolean,                            // 多行模式
})
```

**自动排除目录**：`.git`, `.svn`, `.hg`, `.bzr`, `.jj`, `.sl` 等版本控制系统目录会被自动排除。

**默认限制**：未指定 `head_limit` 时默认限制 250 条结果。

Sources: [tools/GrepTool/GrepTool.ts](tools/GrepTool/GrepTool.ts#L1-L200), [tools/GrepTool/prompt.ts](tools/GrepTool/prompt.ts#L1-L19)

## 权限与安全系统

文件操作工具深度集成 Claude Code 的权限验证系统。

### 权限检查流程

```mermaid
sequenceDiagram
    participant T as Tool (FileReadTool等)
    participant P as PermissionContext
    participant F as Filesystem Permission
    participant R as PermissionResult
    
    T->>P: checkPermissions(input, context)
    P->>F: matchingRuleForInput(path, mode, action)
    F->>F: 检查 alwaysAllow/alwaysDeny 规则
    F->>F: 检查通配符模式匹配
    F->>R: 返回 PermissionDecision
    R-->>T: 允许/拒绝/询问用户
```

Sources: [utils/permissions/filesystem.ts](utils/permissions/filesystem.ts#L1-L200)

### 危险文件和目录保护

系统内置危险文件和目录保护列表：

```typescript
export const DANGEROUS_FILES = [
  '.gitconfig', '.gitmodules', '.bashrc', '.bash_profile',
  '.zshrc', '.zprofile', '.profile', '.ripgreprc',
  '.mcp.json', '.claude.json'
]

export const DANGEROUS_DIRECTORIES = [
  '.git', '.vscode', '.idea', '.claude'
]
```

### 通配符模式匹配

权限规则支持 glob 风格的通配符模式：

```typescript
// 匹配规则示例
'/**/*.ts'        // 所有 TypeScript 文件
'/.claude/**'    // .claude 目录下所有文件
'./src/**'       // src 目录下所有文件
```

Sources: [utils/permissions/filesystem.ts](utils/permissions/filesystem.ts#L50-L150)

### 安全防护措施

**UNC 路径防护**：Windows 系统上跳过以 `\\` 或 `//` 开头的路径，防止 NTLM 凭证泄露。

**路径大小写规范化**：macOS/Windows 等大小写不敏感文件系统上进行路径规范化，防止通过混合大小写绕过安全检查。

## 工具执行架构

### 工具并发调度

工具执行层根据工具的 `isConcurrencySafe` 属性决定并发或串行执行：

```mermaid
graph LR
    subgraph "工具调用批次"
        A[工具调用1] --> B{isConcurrencySafe?}
        C[工具调用2] --> B
        D[工具调用3] --> B
    end
    
    B-->|true| E[并发执行<br/>最多10个]
    B-->|false| F[串行执行]
    
    E-->G[读取类工具<br/>Read/Glob/Grep]
    F-->H[写入类工具<br/>Write/Edit]
```

Sources: [services/tools/toolOrchestration.ts](services/tools/toolOrchestration.ts#L1-L189)

### 工具钩子与生命周期

每个工具执行都经过完整的钩子生命周期：

```typescript
// 执行前钩子
const preResult = await runPreToolUseHooks(tool, input, context)

// 权限检查
const permissionResult = await tool.checkPermissions(input, context)

// 输入验证
const validationResult = await tool.validateInput(input, context)

// 实际执行
const result = await tool.call(input, context)

// 执行后钩子
await runPostToolUseHooks(tool, input, result, context)
```

Sources: [services/tools/toolExecution.ts](services/tools/toolExecution.ts#L1-L200)

## UI 渲染组件

每个工具都配有专门的 UI 组件用于终端渲染：

```typescript
// FileReadTool UI 导出
export {
  renderToolUseMessage,      // 工具调用消息渲染
  renderToolResultMessage,    // 结果消息渲染
  renderToolUseErrorMessage,  // 错误消息渲染
  renderToolUseTag,          // 工具标签渲染
  userFacingName,             // 用户友好的工具名称
  getToolUseSummary,          // 工具摘要
}
```

Sources: [tools/FileReadTool/UI.tsx](tools/FileReadTool/UI.tsx#L1-L185)

## 最佳实践

### 文件读取策略

1. **按需读取**：大文件使用 `offset` 和 `limit` 参数分批读取
2. **PDF 处理**：超过 10 页的 PDF 必须指定页码范围
3. **图像查看**：优先使用 FileReadTool 而非 Bash grep

### 文件编辑策略

1. **最小化 old_string**：使用 2-4 行唯一上下文定位编辑位置
2. **批量重命名**：使用 `replace_all: true` 避免多次调用
3. **先读后写**：编辑前必须读取文件内容

### 搜索效率优化

1. **指定类型**：使用 `type: 'js'` 而非 `glob: '*.js'` 更高效
2. **限制结果**：使用 `head_limit` 避免过多结果
3. **结合 Glob 和 Grep**：先用 Glob 定位文件，再用 Grep 搜索内容

## 下一步

完成文件操作工具的学习后，建议继续深入以下主题：

- **[Shell执行工具](10-shellzhi-xing-gong-ju)** — 了解 Bash/PowerShell 工具的复杂命令执行和权限分类
- **[工具编排与执行](11-gong-ju-bian-pai-yu-zhi-xing)** — 深入理解工具的并发调度、执行钩子和结果处理流程
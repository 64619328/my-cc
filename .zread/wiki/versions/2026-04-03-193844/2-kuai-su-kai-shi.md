欢迎使用 Claude Code！本文档将帮助您快速上手这个强大的 AI 编程助手工具，了解基本的交互方式、核心命令和常见使用场景。

## 环境准备与安装

### 系统要求

Claude Code 需要 Node.js 18 或更高版本运行。项目通过 `entrypoints/cli.tsx` 作为主入口点，支持 macOS、Linux 和 Windows 平台。CLI 采用条件导入策略优化启动性能，对于快速路径（如版本查询）避免加载不必要的模块。

```bash
# 检查 Node.js 版本
node --version

# 确认版本 >= 18
```

### 安装方式

项目支持多种安装模式。在构建层面，通过 `bun:bundle` 的 `feature()` 函数实现特性开关控制，配合 Tree-shaking 完成 Dead Code Elimination，确保不同环境下的构建体积最优。安装后可通过以下方式验证：

```bash
# 查看版本信息
claude --version

# 查看帮助信息
claude --help
```

Sources: [entrypoints/cli.tsx](entrypoints/cli.tsx#L1-L45)

## 基本交互方式

### 启动与退出

Claude Code 提供交互式终端界面。在 REPL（Read-Eval-Print Loop）模式中，用户通过自然语言与 AI 助手进行对话。核心交互入口由 `screens/REPL.tsx` 实现，该组件负责处理用户输入、消息渲染和会话状态管理。

```bash
# 启动交互式会话（进入项目目录后）
claude

# 输入自然语言指令与 AI 交互
# 输入 /exit 或 Ctrl+C 退出
```

Sources: [screens/REPL.tsx](screens/REPL.tsx#L1-L50)

### 权限确认机制

Claude Code 的核心设计原则是**权限安全优先**。所有可能影响系统的操作都经过权限验证层处理。权限系统支持多种模式，包括 `acceptEdits`（自动接受编辑）、`bypassPermissions`（跳过权限检查）、`default`（默认提示）、`dontAsk`（不询问）和 `plan`（计划模式）。

当 AI 需要执行敏感操作（如修改文件、执行 Shell 命令）时，系统会弹出权限确认对话框，用户可选择允许或拒绝。权限规则可配置到用户设置、项目设置或本地设置中。

Sources: [types/permissions.ts](types/permissions.ts#L1-L60)

## 核心命令速查

Claude Code 支持超过 50 种内置命令，通过斜杠 `/` 前缀调用。以下是常用命令分类：

| 命令类别 | 常用命令 | 功能说明 |
|---------|---------|---------|
| 初始化 | `/init` | 为项目创建 CLAUDE.md 配置文件 |
| 配置 | `/config`、`/model`、`/theme` | 调整设置、选择模型、切换主题 |
| 文件操作 | `/files`、`/diff`、`/compact` | 浏览文件、查看变更、管理会话 |
| 开发辅助 | `/doctor`、`/doctor` | 检查环境配置、查看诊断信息 |
| 版本控制 | `/commit`、`/branch`、`/review` | Git 操作、代码审查 |
| 任务管理 | `/tasks`、`/plan`、`/resume` | 任务追踪、计划模式、恢复会话 |

Sources: [commands.ts](commands.ts#L1-L80)

### 初始化命令 `/init`

`/init` 命令是新建项目的首选入口。它会分析代码库结构，询问用户偏好设置，然后生成优化后的 CLAUDE.md 配置文件。系统会通过子代理（subagent）调研代码库，检测构建命令、测试命令、代码风格规则等。

```bash
# 在项目目录中运行
claude
> /init
```

该命令会依次执行：询问配置偏好 → 探索代码库 → 补充缺失信息 → 生成配置文件。可选择设置项目级 CLAUDE.md（团队共享）或个人级 CLAUDE.local.md（本地私有）。

Sources: [commands/init.ts](commands/init.ts#L1-L80)

### 帮助命令 `/help`

使用 `/help` 命令可查看所有可用命令的详细说明。帮助系统通过 `commands/help/help.tsx` 实现，采用 React 组件渲染，帮助内容按功能分类组织。

```bash
# 查看帮助
claude
> /help

# 查看特定命令帮助
> /help <command-name>
```

Sources: [commands/help/help.tsx](commands/help/help.tsx#L1-L11)

## 工具系统入门

### 内置工具概览

Claude Code 的工具系统是其核心能力所在。所有工具通过 `tools.ts` 统一注册和管理，支持按特性开关动态加载。内置工具包括：

- **文件工具**：`Read`、`Edit`、`Write`、`Glob`、`Grep` — 文件读写和搜索
- **Shell 工具**：`Bash`、`PowerShell` — 执行命令行操作
- **Agent 工具**：`Agent` — 启动子代理执行复杂任务
- **Web 工具**：`WebSearch`、`WebFetch` — 网络搜索和内容获取
- **任务工具**：`TaskCreate`、`TaskList`、`TaskStop` — 任务管理

Sources: [tools.ts](tools.ts#L1-L100)

### 文件操作工具

文件操作是最常用的功能。`FileReadTool` 负责文件读取，支持路径展开、编码检测、图像处理和 PDF 解析。`FileEditTool` 负责文件编辑，使用统一的编辑协议处理各种编辑场景。

```bash
# 读取文件内容
> Read src/main.ts

# 编辑文件
> Edit src/main.ts — 修改函数名

# 写入新文件
> Write src/newfile.ts
```

工具执行时会自动检查文件权限和路径安全性。权限系统通过 `checkReadPermissionForTool` 和 `checkWritePermissionForTool` 函数验证操作合法性。

Sources: [tools/FileReadTool/FileReadTool.ts](tools/FileReadTool/FileReadTool.ts#L1-L80)
Sources: [tools/FileEditTool/FileEditTool.ts](tools/FileEditTool/FileEditTool.ts#L1-L80)

### Shell 执行工具

`BashTool` 是 Claude Code 最强大的工具之一，允许 AI 执行任意 Shell 命令。它支持命令解析、安全检查、超时控制、后台任务和沙箱执行。

```bash
# 执行 Shell 命令
> Run npm install
> Run git status

# 执行多行命令
> Run
  mkdir -p src/components
  cd src/components
  ls -la
```

Shell 工具具有语义识别能力，能够区分只读操作（如 `cat`、`grep`）和修改操作（如 `rm`、`mv`），并据此决定是否需要额外权限确认。

Sources: [tools/BashTool/BashTool.tsx](tools/BashTool/BashTool.tsx#L1-L100)

### 子代理工具

`AgentTool` 允许启动子代理处理复杂任务。子代理拥有独立的上下文和工具集，适用于需要并行处理或专门化的场景。

```bash
# 启动子代理
> Use the /agent command to create a specialized agent for testing
```

子代理通过 `spawnMultiAgent` 函数创建，支持在进程内或独立进程中运行。系统会自动管理子代理的生命周期和资源清理。

Sources: [tools/AgentTool/AgentTool.tsx](tools/AgentTool/AgentTool.tsx#L1-L80)

## 配置管理

### 配置文件结构

Claude Code 使用 JSON 格式的配置文件管理设置。配置支持多级作用域：`userSettings`（用户级）、`projectSettings`（项目级）、`localSettings`（本地级）和 `policySettings`（策略级）。配置系统通过 `utils/config.ts` 实现。

```json
// ~/.config/claude/settings.json (用户级)
{
  "model": "claude-opus-4-5",
  "permissionMode": "default",
  "theme": "dark"
}
```

Sources: [utils/config.ts](utils/config.ts#L1-L100)

### 命令行参数

除了配置文件，还可通过命令行参数调整行为：

| 参数 | 说明 |
|-----|------|
| `--model <name>` | 指定使用的模型 |
| `--permission-mode <mode>` | 设置权限模式 |
| `--settings <path>` | 指定配置文件路径 |
| `--resume <session-id>` | 恢复指定会话 |

Sources: [utils/cliArgs.ts](utils/cliArgs.ts#L1-L61)

## 工作流程示例

### 场景一：代码分析与重构

```mermaid
graph LR
    A[启动 Claude] --> B[读取代码]
    B --> C[分析结构]
    C --> D[提出方案]
    D --> E[用户确认]
    E --> F[执行修改]
    F --> G[权限验证]
    G --> H[完成重构]
```

1. 启动 Claude Code 并进入项目目录
2. 使用自然语言描述重构需求
3. AI 分析代码结构并提出方案
4. 用户确认方案后 AI 执行修改
5. 每次敏感操作前需用户授权

### 场景二：自动化测试

1. 使用 `/init` 配置项目后，Claude 会了解测试命令
2. 描述测试需求，AI 自动编写测试用例
3. 执行测试并根据结果调整代码
4. 提交前进行完整的代码审查

### 场景三：Git 工作流

```bash
# 查看当前状态
> /status

# 查看具体变更
> /diff

# 提交更改
> /commit

# 创建分支
> /branch feature/new-feature
```

Sources: [commands/commit.ts](commands/commit.ts#L1-L50)
Sources: [commands/diff/diff.tsx](commands/diff/diff.tsx#L1-L30)

## 常见问题

### 权限被拒绝

如果某个操作被拒绝，可能是权限模式设置过严或规则配置问题。可通过以下方式解决：

```bash
# 调整权限模式
> /permissions

# 或在配置文件中设置
{
  "permissionMode": "acceptEdits"
}
```

### 模型响应慢

模型响应速度受网络和负载影响。可尝试：

1. 检查 API 配额和速率限制
2. 切换到更快的模型
3. 启用 Fast Mode 优化响应

### 文件编辑失败

文件编辑失败通常由于路径问题或权限不足：

1. 确认文件路径正确
2. 检查文件是否被其他程序占用
3. 确认当前用户有写入权限

## 下一步

完成快速入门后，建议继续阅读以下文档深入了解：

- [核心概念](3-he-xin-gai-nian) — 深入理解工具系统、权限机制和任务管理
- [架构设计](4-jia-gou-she-ji) — 了解项目的技术架构和设计决策
- [命令行入口与命令系统](5-ming-ling-xing-ru-kou-yu-ming-ling-xi-tong) — 掌握完整的命令用法
- [工具系统](8-gong-ju-xi-tong) — 深入了解各类工具的实现原理
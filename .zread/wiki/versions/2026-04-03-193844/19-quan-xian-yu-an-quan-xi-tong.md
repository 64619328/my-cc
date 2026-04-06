Claude Code 的权限与安全系统是一个多层次的防护机制，涵盖了从基础权限规则到高级 AI 分类器的完整安全生态。该系统确保工具执行在用户可控的范围内进行，同时为不同使用场景提供灵活的配置选项。

## 系统架构概览

权限系统的核心设计围绕三个主要维度展开：**权限模式（Permission Modes）** 定义全局行为，**权限规则（Permission Rules）** 精细化控制具体操作，**分类器（Classifiers）** 提供智能化的自动决策能力。

```mermaid
flowchart TB
    subgraph "权限决策入口"
        A["hasPermissionsToUseTool"]
    end
    
    subgraph "权限模式层"
        B["default"]
        C["plan"]
        D["acceptEdits"]
        E["bypassPermissions"]
        F["dontAsk"]
        G["auto"]
    end
    
    subgraph "规则匹配层"
        H["Allow Rules"]
        I["Deny Rules"]
        J["Ask Rules"]
    end
    
    subgraph "分类器层"
        K["Bash Classifier<br/>(ANT-ONLY)"]
        L["Yolo Classifier<br/>(Auto Mode)"]
        M["Hook Classifier"]
    end
    
    subgraph "UI交互层"
        N["PermissionPrompt"]
        O["PermissionDialog"]
        P["BashPermissionRequest"]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    
    G --> K
    G --> L
    G --> M
    
    K --> H
    L --> H
    M --> H
    
    H --> N
    I --> O
    J --> P
```

权限系统的主要入口函数 `hasPermissionsToUseTool` 位于 [permissions.ts](utils/permissions/permissions.ts#L457-L480)，它协调整个权限检查流程，从模式检查到规则匹配，最终到用户交互。

Sources: [permissions.ts](utils/permissions/permissions.ts#L457-L480), [PermissionMode.ts](utils/permissions/PermissionMode.ts#L1-L142)

## 权限模式体系

### 模式类型详解

权限模式决定了工具执行的全局策略，每种模式都有其特定的应用场景和安全保障。

| 模式 | 标识 | 颜色 | 描述 | 适用场景 |
|------|------|------|------|----------|
| `default` | Default | text | 标准模式，每次执行前询问 | 通用场景 |
| `plan` | Plan | planMode | 计划模式，专注于规划 | 代码审查 |
| `acceptEdits` | Accept | autoAccept | 自动接受工作目录内的编辑 | 快速开发 |
| `bypassPermissions` | Bypass | error | 绕过所有权限检查 | 受信任环境 |
| `dontAsk` | DontAsk | error | 静默拒绝所有请求 | 严格限制 |
| `auto` | Auto | warning | AI分类器自动决策 | 高级用户 |

权限模式的配置通过 Zod Schema 进行验证，确保输入的有效性。`permissionModeSchema` 使用延迟加载模式以避免循环依赖问题。

Sources: [PermissionMode.ts](utils/permissions/PermissionMode.ts#L30-L80), [PermissionMode.ts](utils/permissions/PermissionMode.ts#L95-L142)

### 模式转换与状态管理

模式之间存在状态转换逻辑，特别是在 Auto 模式下，系统会维护拒绝跟踪状态以防止分类器被滥用。`DENIAL_LIMITS` 定义了连续拒绝次数和总拒绝次数的上限，超过限制后系统会回退到传统的权限询问模式。

```mermaid
stateDiagram-v2
    [*] --> default: 启动
    default --> plan: /plan 命令
    plan --> default: /exit-plan
    default --> acceptEdits: 配置切换
    acceptEdits --> auto: 启用 Auto Mode
    auto --> default: 超过拒绝限制
    auto --> dontAsk: 检测到风险模式
```

拒绝跟踪状态记录在 `DenialTrackingState` 中，包括 `consecutiveDenials` 和 `totalDenials` 两个计数器。每次分类器阻止操作时，状态更新逻辑会检查是否超过预设阈值。

Sources: [denialTracking.ts](utils/permissions/denialTracking.ts#L1-L46), [permissions.ts](utils/permissions/permissions.ts#L850-L900)

## 权限规则引擎

### 规则类型与结构

权限规则采用统一的数据结构，通过 `PermissionRule` 类型定义，包含来源（source）、行为（behavior）和值（value）三个核心属性。规则值支持精确匹配、前缀匹配和通配符匹配三种模式。

```typescript
type PermissionRule = {
  source: PermissionRuleSource      // 规则来源
  ruleBehavior: PermissionBehavior  // allow | deny | ask
  ruleValue: PermissionRuleValue    // 工具名 + 内容
}

type PermissionRuleValue = {
  toolName: string                  // 工具名称
  ruleContent?: string              // 规则内容（可选）
}
```

规则内容支持三种语法形式：
- **精确匹配**：`Bash(rm -rf /tmp/test)` 完全匹配命令
- **前缀匹配**：`Bash(git:*)` 匹配所有 git 开头的命令
- **通配符匹配**：`Bash(*.sh)` 匹配所有 .sh 结尾的命令

Sources: [types/permissions.ts](types/permissions.ts#L40-L70), [PermissionRule.ts](utils/permissions/PermissionRule.ts#L1-L41)

### 规则来源与优先级

规则可以来自多个配置源，系统定义了明确的优先级顺序：

| 来源 | 说明 | 可编辑 | 优先级 |
|------|------|--------|--------|
| `userSettings` | 用户主配置文件 | ✓ | 1 |
| `projectSettings` | 项目级配置 | ✓ | 2 |
| `localSettings` | 本地会话配置 | ✓ | 3 |
| `policySettings` | 托管策略 | ✗ | 4 |
| `cliArg` | 命令行参数 | ✗ | 5 |
| `command` | 会话命令 | ✗ | 6 |

当 `allowManagedPermissionRulesOnly` 启用时，仅托管策略规则生效，其他用户配置被忽略。这为企业环境提供了集中化的安全控制能力。

Sources: [permissionsLoader.ts](utils/permissions/permissionsLoader.ts#L20-L50), [permissionsLoader.ts](utils/permissions/permissionsLoader.ts#L80-L120)

### Shell 命令规则匹配

Shell 规则匹配器 (`shellRuleMatching.ts`) 提供了统一的匹配逻辑，支持复杂的命令模式识别。核心函数 `matchWildcardPattern` 实现了一个功能完整的通配符引擎。

```typescript
export function matchWildcardPattern(
  pattern: string,    // 权限规则模式
  command: string,    // 待匹配命令
  caseInsensitive?: boolean
): boolean {
  // 处理转义序列：\* 和 \\
  // 转换 * 为 .* 进行正则匹配
  // 特殊情况：'git *' 匹配 'git add' 和 'git'
}
```

该匹配器还处理了边缘情况，例如命令末尾的空格和参数处理。当模式以 ` *` 结尾且只有一个通配符时，会将其设为可选，以确保 `git *` 同时匹配 `git add` 和裸 `git` 命令。

Sources: [shellRuleMatching.ts](utils/permissions/shellRuleMatching.ts#L60-L130)

## Bash 安全机制

### 安全验证管道

Bash 工具的权限检查经过多层次的安全验证，每个验证步骤都针对特定类型的风险：

```mermaid
flowchart LR
    A["原始命令"] --> B["语法分析"]
    B --> C["语义检查"]
    C --> D["危险模式检测"]
    D --> E["路径约束验证"]
    E --> F["沙箱模式判断"]
    F --> G["分类器评估"]
    G --> H["权限决策"]
```

安全验证管道首先通过 tree-sitter 进行 AST 分析，然后执行语义检查以识别潜在的危险操作。主要的验证模块包括：

1. **`bashSecurity.ts`** - 危险模式检测，包括命令注入、变量注入、shell 元字符检测
2. **`pathValidation.ts`** - 路径约束验证，防止访问敏感目录
3. **`sedValidation.ts`** - sed 命令专项验证
4. **`modeValidation.ts`** - 权限模式合规性检查

Sources: [bashSecurity.ts](tools/BashTool/bashSecurity.ts#L1-L200), [bashPermissions.ts](tools/BashTool/bashPermissions.ts#L1-L150)

### 危险命令防护

系统维护了一份危险命令黑名单，针对可执行任意代码的解释器和工具：

```typescript
const CROSS_PLATFORM_CODE_EXEC = [
  'python', 'python3', 'node', 'deno', 'ruby',
  'perl', 'php', 'lua', 'bash', 'sh', 'ssh'
]

const DANGEROUS_BASH_PATTERNS = [
  ...CROSS_PLATFORM_CODE_EXEC,
  'zsh', 'fish', 'eval', 'exec', 'env',
  'xargs', 'sudo', 'npx', 'npm run', 'yarn run'
]
```

Zsh 特定危险命令通过 `ZSH_DANGEROUS_COMMANDS` 集合进行防护，包括 `zmodload`（模块加载）、`emulate`（代码执行模拟）等可能绕过安全检查的命令。

Sources: [bashSecurity.ts](tools/BashTool/bashSecurity.ts#L50-L100), [dangerousPatterns.ts](utils/permissions/dangerousPatterns.ts#L1-L81)

### 环境变量白名单

系统维护了一个安全的环境变量白名单，这些变量不会改变命令执行行为，因此可以从权限检查中安全剥离：

```typescript
const SAFE_ENV_VARS = new Set([
  // Go
  'GOOS', 'GOARCH', 'CGO_ENABLED', 'GO111MODULE',
  // Rust
  'RUST_BACKTRACE', 'RUST_LOG',
  // Node (不含 NODE_OPTIONS!)
  'NODE_ENV',
  // Python (不含 PYTHONPATH!)
  'PYTHONUNBUFFERED', 'PYTHONDONTWRITEBYTECODE'
])
```

**安全红线**：PATH、LD_PRELOAD、PYTHONPATH、NODE_OPTIONS 等可能影响代码执行或库加载的变量被明确排除在白名单之外。

Sources: [bashPermissions.ts](tools/BashTool/bashPermissions.ts#L350-L400)

## AI 分类器系统

### Yolo 分类器（Auto Mode）

Yolo 分类器是 Auto Mode 的核心组件，通过 AI 模型评估工具执行的潜在风险。分类过程采用两阶段设计以平衡速度和准确性：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Agent as Agent
    participant Fast as Fast Classifier
    participant Think as Thinking Classifier
    participant Decision as 权限决策

    Agent->>Fast: 阶段1：快速评估
    Fast-->>Decision: 确定性结果
    alt 不确定
        Agent->>Think: 阶段2：深度思考
        Think-->>Agent: 详细分析
    end
    Decision-->>User: 允许/阻止
```

分类器系统提示词通过模板文件管理，支持外部用户和内部用户的不同权限配置。主要的提示词文件包括：
- `auto_mode_system_prompt.txt` - 基础系统提示
- `permissions_external.txt` - 外部用户权限模板
- `permissions_anthropic.txt` - 内部用户权限模板

Sources: [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L1-L200), [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L450-L600)

### 分类器结果结构

分类器返回的 `YoloClassifierResult` 包含丰富的诊断信息：

```typescript
type YoloClassifierResult = {
  shouldBlock: boolean           // 是否阻止
  reason: string                // 决策原因
  unavailable?: boolean         // API 不可用
  transcriptTooLong?: boolean   // 上下文超出限制
  model: string                 // 使用的模型
  usage?: ClassifierUsage       // Token 使用统计
  durationMs?: number           // 调用耗时
  stage?: 'fast' | 'thinking'   // 执行的阶段
  stage1Usage?: ClassifierUsage // 阶段1资源使用
  stage2Usage?: ClassifierUsage // 阶段2资源使用
}
```

这些指标对于性能监控和错误诊断至关重要，特别是在 `CLAUDE_CODE_DUMP_AUTO_MODE` 环境变量启用时，系统会将完整的请求和响应写入临时目录。

Sources: [types/permissions.ts](types/permissions.ts#L300-L400), [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L100-L180)

### 安全工具白名单

分类器对安全工具进行白名单优化，避免不必要的 API 调用。白名单工具包括只读文件操作、搜索工具、任务管理工具等：

```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // 只读文件操作
  'FileReadTool', 'GlobTool', 'GrepTool',
  // 搜索/索引
  'LSPTool', 'ToolSearchTool',
  // 任务管理
  'TodoWriteTool', 'TaskCreateTool', 'TaskListTool',
  // 计划模式
  'EnterPlanModeTool', 'ExitPlanModeTool'
])
```

对于这些工具，分类器直接返回允许结果，不会触发 API 调用。

Sources: [classifierDecision.ts](utils/permissions/classifierDecision.ts#L40-L90)

## UI 权限请求组件

### 权限请求组件架构

UI 层采用组件化设计，每个工具类型都有对应的权限请求组件：

```mermaid
flowchart TD
    A["PermissionRequest"]
    A -->|FileEditTool| B["FileEditPermissionRequest"]
    A -->|FileWriteTool| C["FileWritePermissionRequest"]
    A -->|BashTool| D["BashPermissionRequest"]
    A -->|PowerShellTool| E["PowerShellPermissionRequest"]
    A -->|WebFetchTool| F["WebFetchPermissionRequest"]
    A -->|其他| G["FallbackPermissionRequest"]
    
    D --> H["ClassifierCheckingSubtitle"]
    D --> I["sedEditParser"]
```

组件通过 `permissionComponentForTool` 函数根据工具类型进行分发，该函数维护了一个类型到组件的映射表。

Sources: [PermissionRequest.tsx](components/permissions/PermissionRequest.tsx#L40-L90), [BashPermissionRequest.tsx](components/permissions/BashPermissionRequest/BashPermissionRequest.tsx#L1-L100)

### Bash 权限请求交互

`BashPermissionRequest` 组件提供了丰富的用户交互能力，包括命令预览、危险操作警告、分类器状态指示等：

```typescript
// 组件状态管理
const [classifierDescription, setClassifierDescription] = useState(description)
const [showPermissionDebug, setShowPermissionDebug] = useState(false)

// 异步生成通用描述
useEffect(() => {
  if (isClassifierPermissionsEnabled()) {
    generateGenericDescription(command, description, signal)
      .then(generic => setClassifierDescription(generic))
  }
}, [command, description])
```

当分类器正在评估命令时，组件显示 `Attempting to auto-approve...` 动画，用户开始交互后自动取消自动批准流程。

Sources: [BashPermissionRequest.tsx](components/permissions/BashPermissionRequest/BashPermissionRequest.tsx#L120-L180)

### 文件权限对话框

`FilePermissionDialog` 提供了文件操作的统一权限界面，支持 IDE 差异对比和符号链接检测：

```typescript
// 符号链接目标检测
const symlinkTarget = useMemo(() => {
  const { resolvedPath, isSymlink } = safeResolvePath(fs, expandedPath)
  return isSymlink ? resolvedPath : null
}, [path])

// IDE 差异对比配置
const ideDiffConfig = useMemo(() => 
  ideDiffSupport?.getConfig(parseInput(input)), 
  [ideDiffSupport, input]
)
```

Sources: [FilePermissionDialog.tsx](components/permissions/FilePermissionDialog/FilePermissionDialog.tsx#L50-L120)

## 权限上下文与处理

### 权限上下文创建

`PermissionContext` 是权限决策的核心数据容器，通过 `createPermissionContext` 工厂函数创建：

```typescript
function createPermissionContext(
  tool: ToolType,
  input: Record<string, unknown>,
  toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage,
  toolUseID: string,
  setToolPermissionContext: (context: ToolPermissionContext) => void,
  queueOps?: PermissionQueueOps
) {
  return Object.freeze({
    tool, input, toolUseContext,
    messageId, toolUseID,
    logDecision: (args, opts) => { /* 记录决策日志 */ },
    persistPermissions: async (updates) => { /* 持久化规则更新 */ },
    resolveIfAborted: (resolve) => { /* 处理中止信号 */ },
    cancelAndAbort: (feedback, isAbort, contentBlocks) => { /* 构建取消决策 */ },
    pushToQueue: (item) => { /* 添加到权限队列 */ },
    updateQueueItem: (patch) => { /* 更新队列项 */ }
  })
}
```

上下文采用 `Object.freeze` 冻结以确保不可变性，同时支持一次性解析（`ResolveOnce`）机制以防止竞态条件。

Sources: [PermissionContext.ts](hooks/toolPermission/PermissionContext.ts#L60-L180)

### 交互式权限处理

`interactiveHandler` 协调用户交互和自动化检查的竞速：

```mermaid
sequenceDiagram
    participant UI as 权限对话框
    participant Classifier as Bash 分类器
    participant Bridge as 桥接回调
    participant User as 用户

    UI->>Classifier: 启动自动检查
    UI->>Bridge: 发送远程请求
    
    par 用户交互 vs 分类器响应
        User->>UI: 用户操作
        UI->>UI: 清除分类器指示器
    and
        Classifier-->>UI: 自动批准
        UI->>UI: claim() 检查是否已处理
    and
        Bridge-->>UI: 远程响应
        UI->>UI: claim() 检查是否已处理
    end
```

关键设计：用户开始交互（200ms 宽限期后）会立即清除分类器指示器，防止自动批准机制在用户关注时触发。

Sources: [interactiveHandler.ts](hooks/toolPermission/handlers/interactiveHandler.ts#L50-L150)

## 权限决策流程

### 完整决策流程

权限决策遵循严格的检查顺序，每个步骤都可能导致不同的结果：

```mermaid
flowchart TD
    A["开始权限检查"] --> B{"工具完全允许规则?"}
    B -->|是| Z["返回 Allow"]
    B -->|否| C{"工具完全拒绝规则?"}
    C -->|是| Y["返回 Deny"]
    C -->|否| D{"权限模式检查"}
    D --> E{"bypassPermissions?"}
    E -->|是| Z
    E -->|否| F{"Hook 决策?"}
    F -->|Hook Allow| Z
    F -->|Hook Deny| Y
    F -->|无| G{"工具内容规则匹配"}
    G --> H["返回 Ask"]
    H --> I{"Auto Mode?"}
    I -->|是| J["分类器评估"]
    J --> K{"允许?"}
    K -->|是| Z
    K -->|否| L{"超过拒绝限制?"}
    L -->|是| H
    L -->|否| Y
    I -->|否| M{"显示权限对话框"]
    M --> N{"用户选择"}
    N -->|Allow| O["持久化规则?"}
    N -->|Deny| Y
    O -->|是| P["更新配置文件"]
    O -->|否| Z
```

Sources: [permissions.ts](utils/permissions/permissions.ts#L460-L600)

### 决策原因记录

每个权限决策都附带详细的决策原因，用于审计和问题排查：

```typescript
type PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'subcommandResults'; reasons: Map<string, PermissionResult> }
  | { type: 'hook'; hookName: string; reason?: string }
  | { type: 'asyncAgent'; reason: string }
  | { type: 'sandboxOverride'; reason: 'excludedCommand' | 'dangerouslyDisableSandbox' }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'workingDir'; reason: string }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
```

决策原因通过 `createPermissionRequestMessage` 函数转换为用户可读的消息格式。

Sources: [types/permissions.ts](types/permissions.ts#L240-L300), [permissions.ts](utils/permissions/permissions.ts#L100-L180)

## 配置与持久化

### 权限配置存储

权限配置支持多层次存储，通过统一的接口进行抽象：

```typescript
export function updateSettingsForSource(
  source: SettingSource,
  data: SettingsJson
): { error?: Error } {
  const filePath = getSettingsFilePathForSource(source)
  // 验证 -> 序列化 -> 写入
}
```

存储操作采用乐观更新模式，同时维护原始数据的副本以防止验证失败导致数据丢失。

Sources: [permissionsLoader.ts](utils/permissions/permissionsLoader.ts#L150-L220)

### 规则持久化策略

权限规则支持增量更新和批量替换两种模式：

```typescript
type PermissionUpdate =
  | { type: 'addRules'; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'replaceRules'; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'removeRules'; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'setMode'; mode: ExternalPermissionMode }
  | { type: 'addDirectories'; directories: string[] }
  | { type: 'removeDirectories'; directories: string[] }
```

增量更新会自动过滤重复规则，批量替换保留不可识别的配置字段以维持配置完整性。

Sources: [types/permissions.ts](types/permissions.ts#L80-L130), [permissionsLoader.ts](utils/permissions/permissionsLoader.ts#L220-L297)

## 下一步

权限与安全系统为工具执行提供了坚实的保障基础。建议继续阅读以下章节深入了解相关系统：

- [权限分类器](20-quan-xian-fen-lei-qi) - 深入了解 Bash 分类器和 Yolo 分类器的实现细节
- [权限规则与验证](21-quan-xian-gui-ze-yu-yan-zheng) - 规则解析、验证和管理的完整机制
- [工具编排与执行](11-gong-ju-bian-pai-yu-zhi-xing) - 了解工具如何在权限系统下执行
- [工具系统](8-gong-ju-xi-tong) - 掌握工具系统的整体架构
权限分类器是 Claude Code 自动模式（Auto Mode）的核心安全组件，通过 AI 模型自动评估工具调用的风险级别，从而决定是否允许执行特定操作。该系统避免了传统权限系统中的硬编码规则，采用基于语义理解的动态分类方法。

## 架构概述

权限分类器系统由多个协同工作的模块组成，采用分层设计以平衡安全性与性能。

```mermaid
flowchart TB
    subgraph Core["核心分类模块"]
        YC[yoloClassifier.ts]
        BC[bashClassifier.ts]
        CS[classifierShared.ts]
    end
    
    subgraph Support["支持模块"]
        CD[classifierDecision.ts]
        DP[dangerousPatterns.ts]
        AMS[autoModeState.ts]
    end
    
    subgraph Types["类型定义"]
        TP[types/permissions.ts]
    end
    
    subgraph Integration["权限系统集成"]
        P[permissions.ts]
        PD[PermissionDialog]
    end
    
    YC --> CS
    BC --> CS
    YC --> CD
    YC --> DP
    YC --> AMS
    CD --> TP
    YC --> TP
    P --> YC
    P --> CD
    
    style YC fill:#e1f5fe
    style P fill:#fff3e0
```

## 核心模块详解

### 1. YOLO 分类器（yoloClassifier.ts）

`yoloClassifier.ts` 是自动模式的核心实现，负责使用 AI 模型对工具调用进行安全分类。该模块支持两种分类模式：传统的 `tool_use` 输出格式和更高效的两阶段 XML 分类器。

**两阶段 XML 分类器**是该系统的核心创新。第一阶段（快速阶段）使用简短的提示（`XML_S1_SUFFIX`）和较小的 `max_tokens`（64-256）来获取即时决策；第二阶段（思考阶段）在第一阶段判定阻止时激活，通过链式思考来减少误报。

```typescript
// 两阶段模式类型定义
type TwoStageMode = 'both' | 'fast' | 'thinking'

// 阶段1后缀：促使立即决策
const XML_S1_SUFFIX = '\nErr on the side of blocking. <block> immediately.'

// 阶段2后缀：鼓励详细推理
const XML_S2_SUFFIX = '\nReview the classification process...'
```

**系统提示构建**是分类器的重要组成部分。`buildYoloSystemPrompt` 函数组装包含权限模板和用户自定义规则的基础提示，支持三种规则类别：`allow`（允许）、`soft_deny`（软拒绝）和 `environment`（环境配置）。

```typescript
export async function buildYoloSystemPrompt(
  context: ToolPermissionContext,
): Promise<string> {
  const usingExternal = isUsingExternalPermissions()
  const systemPrompt = BASE_PROMPT.replace('<permissions_template>', () =>
    usingExternal
      ? EXTERNAL_PERMISSIONS_TEMPLATE
      : ANTHROPIC_PERMISSIONS_TEMPLATE,
  )
  // ... 规则替换逻辑
}
```

**对话记录编码**是将对话历史转换为分类器输入的关键步骤。`buildTranscriptEntries` 函数提取用户消息和助手工具调用块，`toCompactBlock` 函数将每个块序列化为紧凑格式。系统支持两种输出格式：传统的文本前缀格式（`Bash ls`）和 JSONL 格式（`{"Bash":"ls"}`）。

Sources: [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L1-L1496)

### 2. Bash 分类器（bashClassifier.ts）

`bashClassifier.ts` 为 Bash 命令提供语义匹配能力。然而，在外部构建版本中，该模块是一个**存根实现**，因为分类器权限功能是 **ANT-ONLY** 的。

```typescript
// Stub for external builds - classifier permissions feature is ANT-ONLY

export function isClassifierPermissionsEnabled(): boolean {
  return false
}

export async function classifyBashCommand(
  _command: string,
  _cwd: string,
  _descriptions: string[],
  _behavior: ClassifierBehavior,
  _signal: AbortSignal,
  _isNonInteractiveSession: boolean,
): Promise<ClassifierResult> {
  return {
    matches: false,
    confidence: 'high',
    reason: 'This feature is disabled',
  }
}
```

该设计确保外部版本不会意外启用未完全支持的分类器功能，同时保留了内部版本的完整实现。

Sources: [bashClassifier.ts](utils/permissions/bashClassifier.ts#L1-L62)

### 3. 共享基础设施（classifierShared.ts）

`classifierShared.ts` 提供分类器系统共用的类型和工具函数，打破了模块间的循环依赖。

```typescript
/**
 * 从消息内容中提取工具调用块
 */
export function extractToolUseBlock(
  content: BetaContentBlock[],
  toolName: string,
): Extract<BetaContentBlock, { type: 'tool_use' }> | null

/**
 * 解析并验证分类器响应
 */
export function parseClassifierResponse<T extends z.ZodTypeAny>(
  toolUseBlock: Extract<BetaContentBlock, { type: 'tool_use' }>,
  schema: T,
): z.infer<T> | null
```

Sources: [classifierShared.ts](utils/permissions/classifierShared.ts#L1-L40)

### 4. 分类决策模块（classifierDecision.ts）

`classifierDecision.ts` 定义了**安全工具白名单**，这些工具被分类器认为是安全的，无需额外检查。

```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // 只读文件操作
  FILE_READ_TOOL_NAME,
  // 搜索/只读
  GREP_TOOL_NAME,
  GLOB_TOOL_NAME,
  LSP_TOOL_NAME,
  TOOL_SEARCH_TOOL_NAME,
  // 任务管理（仅元数据）
  TODO_WRITE_TOOL_NAME,
  TASK_CREATE_TOOL_NAME,
  // ... 更多工具
])

export function isAutoModeAllowlistedTool(toolName: string): boolean {
  return SAFE_YOLO_ALLOWLISTED_TOOLS.has(toolName)
}
```

该白名单作为快速路径，避免了对已知安全工具的不必要 API 调用。

Sources: [classifierDecision.ts](utils/permissions/classifierDecision.ts#L1-L99)

### 5. 危险模式检测（dangerousPatterns.ts）

`dangerousPatterns.ts` 定义了被视为危险的命令模式前缀，这些模式可能导致代码执行权限被滥用。

```typescript
export const DANGEROUS_BASH_PATTERNS: readonly string[] = [
  // 跨平台代码执行解释器
  'python', 'python3', 'node', 'deno', 'ruby', 'perl', 'php',
  // 包运行器
  'npx', 'npm run', 'yarn run', 'pnpm run', 'bun run',
  // Shell
  'bash', 'sh', 'zsh', 'fish',
  // 其他危险命令
  'sudo', 'xargs', 'eval', 'exec',
  // ANT-ONLY 特定模式
  ...(process.env.USER_TYPE === 'ant' ? [
    'gh', 'curl', 'wget', 'kubectl', 'aws',
  ] : []),
]
```

这些模式用于检测用户配置中可能授予过度权限的规则。

Sources: [dangerousPatterns.ts](utils/permissions/dangerousPatterns.ts#L1-L81)

## 类型系统

### 分类结果类型

```typescript
export type YoloClassifierResult = {
  thinking?: string           // 分类器的思考过程
  shouldBlock: boolean        // 是否应阻止该操作
  reason: string              // 分类原因的简短说明
  unavailable?: boolean       // 分类器不可用（API错误等）
  transcriptTooLong?: boolean // 对话记录超出上下文窗口
  model: string               // 使用的分类器模型
  usage?: ClassifierUsage     // API调用令牌使用统计
  durationMs?: number         // API调用耗时
  promptLengths?: {           // 提示各部分字符长度
    systemPrompt: number
    toolCalls: number
    userPrompts: number
  }
  stage?: 'fast' | 'thinking'  // 两阶段分类器的决策阶段
  stage1Usage?: ClassifierUsage    // 阶段1令牌使用
  stage2Usage?: ClassifierUsage      // 阶段2令牌使用
  errorDumpPath?: string            // 错误时提示内容转储路径
}
```

### 权限决策原因

```typescript
export type PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
  | { type: 'workingDir'; reason: string }
  // ... 更多原因类型
```

Sources: [types/permissions.ts](types/permissions.ts#L326-L397)

## 分类决策流程

分类器在权限系统中的集成遵循严格的决策流程：

```mermaid
sequenceDiagram
    participant T as Tool (工具)
    participant P as permissions.ts
    participant CD as classifierDecision
    participant YC as yoloClassifier
    participant AM as Auto Mode

    T->>P: checkPermissions(input, context)
    P->>P: 规则匹配检查
    
    alt 规则允许
        P-->>T: behavior: 'allow'
    end
    
    alt 需要用户确认
        P->>CD: isAutoModeAllowlistedTool(name)?
        CD-->>P: 白名单检查结果
        
        alt 安全工具
            P-->>T: allow (快速路径)
        end
        
        alt acceptEdits模式允许
            P-->>T: allow (快速路径)
        end
        
        P->>YC: classifyYoloAction(messages, action)
        YC->>YC: 构建系统提示
        YC->>YC: 编码对话记录
        YC->>YC: 调用分类器API
        
        alt 两阶段模式
            YC->>YC: Stage 1: 快速决策
            alt 允许
                YC-->>P: shouldBlock: false
            end
            alt 阻止
                YC->>YC: Stage 2: 思考决策
            end
        end
        
        YC-->>P: YoloClassifierResult
        P-->>T: allow 或 deny
    end
```

### 快速路径优化

系统实现了多个快速路径来减少不必要的分类器 API 调用：

1. **规则匹配**：精确规则匹配的工具直接返回决策
2. **安全工具白名单**：已知安全的工具跳过分类
3. **acceptEdits 模式检查**：在自动模式下，先检查 `acceptEdits` 是否允许
4. **对话记录长度检查**：当对话记录超出上下文窗口时，回退到普通提示

```typescript
// 安全工具白名单检查
if (classifierDecisionModule!.isAutoModeAllowlistedTool(tool.name)) {
  return {
    behavior: 'allow',
    updatedInput: input,
    decisionReason: { type: 'mode', mode: 'auto' },
  }
}

// acceptEdits 模式快速路径
const acceptEditsResult = await tool.checkPermissions(parsedInput, {
  ...context,
  getAppState: () => ({
    ...context.getAppState(),
    toolPermissionContext: { ...state.toolPermissionContext, mode: 'acceptEdits' },
  }),
})
if (acceptEditsResult.behavior === 'allow') {
  return { behavior: 'allow', ... }
}
```

Sources: [permissions.ts](utils/permissions/permissions.ts#L593-L686)

## 配置与调优

### 分类器模型选择

分类器支持动态模型选择，优先级顺序为：
1. 环境变量 `CLAUDE_CODE_AUTO_MODE_MODEL`（仅 ANT）
2. GrowthBook 配置 `tengu_auto_mode_config.model`
3. 主循环使用的模型

```typescript
function getClassifierModel(): string {
  if (process.env.USER_TYPE === 'ant') {
    const envModel = process.env.CLAUDE_CODE_AUTO_MODE_MODEL
    if (envModel) return envModel
  }
  const config = getFeatureValue_CACHED_MAY_BE_STALE(
    'tengu_auto_mode_config',
    {} as AutoModeConfig,
  )
  if (config?.model) {
    return config.model
  }
  return getMainLoopModel()
}
```

### 两阶段模式控制

```typescript
type AutoModeConfig = {
  model?: string
  twoStageClassifier?: boolean | 'fast' | 'thinking'
  forceExternalPermissions?: boolean
  jsonlTranscript?: boolean
}
```

- `true` 或 `'both'`：运行两个阶段（默认）
- `'fast'`：仅运行阶段1
- `'thinking'`：仅运行阶段2
- `false` 或 `undefined`：使用传统的 tool_use 分类器

Sources: [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L1308-L1377)

## 遥测与调试

分类器系统集成了全面的遥测数据收集：

```typescript
logEvent('tengu_auto_mode_decision', {
  decision: 'allowed' | 'blocked' | 'unavailable',
  toolName: string,
  classifierModel: string,
  agentMsgId: string,
  consecutiveDenials: number,
  totalDenials: number,
  classifierInputTokens: number,
  classifierOutputTokens: number,
  classifierDurationMs: number,
  classifierCostUSD: number,
  classifierStage: 'fast' | 'thinking',
  stage1Usage?: ClassifierUsage,
  stage2Usage?: ClassifierUsage,
})
```

当 `CLAUDE_CODE_DUMP_AUTO_MODE` 环境变量设置时，系统会将分类器的请求和响应转储到临时目录便于调试。

Sources: [yoloClassifier.ts](utils/permissions/yoloClassifier.ts#L153-L180)
Sources: [permissions.ts](utils/permissions/permissions.ts#L733-L812)

## 错误处理与降级

### 失败关闭与失败开放策略

系统支持两种错误处理策略，通过 GrowthBook 配置 `tengu_iron_gate_closed` 控制：

- **失败关闭**（默认）：分类器不可用时阻止操作并显示错误消息
- **失败开放**：分类器不可用时回退到普通权限处理

```typescript
if (classifierResult.unavailable) {
  if (getFeatureValue_CACHED_WITH_REFRESH('tengu_iron_gate_closed', true, ...)) {
    // 失败关闭：拒绝并提示
    return {
      behavior: 'deny',
      message: buildClassifierUnavailableMessage(tool.name, classifierResult.model),
    }
  }
  // 失败开放：回退到普通处理
  return result
}
```

### 上下文窗口溢出处理

当对话记录超出分类器上下文窗口时，系统会检测并采用确定性降级策略：

```typescript
if (classifierResult.transcriptTooLong) {
  if (appState.toolPermissionContext.shouldAvoidPermissionPrompts) {
    throw new AbortError('Agent aborted: auto mode classifier transcript exceeded context window')
  }
  // 回退到普通权限提示
  return {
    ...result,
    decisionReason: {
      type: 'other',
      reason: 'Auto mode classifier transcript exceeded context window — falling back to manual approval',
    },
  }
}
```

Sources: [permissions.ts](utils/permissions/permissions.ts#L818-L876)

## 总结

权限分类器代表了 Claude Code 从静态规则向动态 AI 决策的演进。通过两阶段 XML 分类器、安全工具白名单、多层快速路径优化以及全面的遥测系统，该模块在保持安全性的同时最大限度地减少了用户交互的摩擦。ANT-ONLY 的设计确保了实验性功能在内部充分验证后再向外部用户提供。

---

**相关文档**：
- [权限规则与验证](21-quan-xian-gui-ze-yu-yan-zheng) - 了解如何配置权限规则
- [权限与安全系统](19-quan-xian-yu-an-quan-xi-tong) - 权限系统的完整概述
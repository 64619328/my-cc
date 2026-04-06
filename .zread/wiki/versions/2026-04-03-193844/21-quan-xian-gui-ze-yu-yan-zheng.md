权限规则与验证系统是 Claude Code 安全架构的核心组成部分，它通过多层次的决策管道控制工具的使用权限。本系统采用规则优先、分类器辅助的架构设计，在保障安全性的同时兼顾用户体验。

## 核心类型定义

权限系统的类型定义集中管理在 `types/permissions.ts` 中，该文件独立于实现逻辑以避免循环依赖。核心类型包括权限行为（`PermissionBehavior`）、权限规则（`PermissionRule`）和权限决策（`PermissionDecision`）。

```mermaid
classDiagram
    class PermissionBehavior {
        <<enumeration>>
        "allow" : 允许执行
        "deny" : 拒绝执行
        "ask" : 需要询问
    }
    
    class PermissionRuleValue {
        toolName: string
        ruleContent?: string
    }
    
    class PermissionRule {
        source: PermissionRuleSource
        ruleBehavior: PermissionBehavior
        ruleValue: PermissionRuleValue
    }
    
    class PermissionDecision {
        behavior: "allow" | "deny" | "ask"
        decisionReason: PermissionDecisionReason
    }
    
    PermissionBehavior <.. PermissionRule
    PermissionRuleValue <.. PermissionRule
    PermissionRule ..> PermissionDecision
```

权限规则源（`PermissionRuleSource`）定义了规则可以从哪些配置位置加载：用户设置（`userSettings`）、项目设置（`projectSettings`）、本地设置（`localSettings`）、策略设置（`policySettings`）、命令行参数（`cliArg`）、命令（`command`）和会话（`session`）。这种多源设计允许权限规则在多个层级进行配置和管理。

Sources: [types/permissions.ts](types/permissions.ts#L1-L79)

## 规则解析机制

规则解析器（`permissionRuleParser.ts`）负责将字符串格式的权限规则转换为结构化对象。规则采用 `ToolName` 或 `ToolName(content)` 的格式，其中内容部分可能包含转义的括号。

```typescript
// 解析规则字符串
permissionRuleValueFromString('Bash(npm install)')
// => { toolName: 'Bash', ruleContent: 'npm install' }

// 序列化规则为字符串
permissionRuleValueToString({ toolName: 'Bash', ruleContent: 'npm install' })
// => 'Bash(npm install)'
```

解析器实现了完整的转义机制：反斜杠需要双重转义（`\` → `\\`），括号需要使用反斜杠转义（`(` → `\(`）。这确保了包含特殊字符的命令内容能够安全存储和还原。

Sources: [utils/permissions/permissionRuleParser.ts](utils/permissions/permissionRuleParser.ts#L1-L199)

## 权限模式系统

权限模式（`PermissionMode`）决定了默认的权限处理策略。系统支持六种主要模式，每种模式对应不同的安全级别和用户体验。

| 模式 | 标题 | 符号 | 颜色 | 说明 |
|------|------|------|------|------|
| `default` | Default | - | text | 标准模式，需要明确授权 |
| `plan` | Plan Mode | ⏸ | planMode | 计划模式，保持谨慎 |
| `acceptEdits` | Accept edits | ⏵⏵ | autoAccept | 接受工作目录内的编辑 |
| `bypassPermissions` | Bypass | ⏵⏵ | error | 完全绕过权限检查 |
| `dontAsk` | DontAsk | ⏵⏵ | error | 静默拒绝所有询问 |
| `auto` | Auto mode | ⏵⏵ | warning | AI分类器自动决策 |

模式配置对象（`PERMISSION_MODE_CONFIG`）为每种模式定义了显示标题、图标符号和UI颜色，这些信息用于在命令行界面和对话框中向用户展示当前权限状态。

Sources: [utils/permissions/PermissionMode.ts](utils/permissions/PermissionMode.ts#L1-L142)

## 规则匹配与验证

规则匹配是权限验证的核心环节。`permissions.ts` 中的 `hasPermissionsToUseToolInner` 函数实现了多步骤的验证管道。

```mermaid
flowchart TD
    A[工具使用请求] --> B{1a. 工具级拒绝规则?}
    B -->|命中| Z[返回 deny]
    B -->|未命中| C{1b. 工具级询问规则?}
    C -->|命中| D{可沙箱化自动放行?}
    D -->|是| E[继续检查]
    D -->|否| Y[返回 ask]
    C -->|未命中| E
    E --> F[1c. 工具特定检查]
    F --> G{工具拒绝?}
    G -->|是| Z
    G -->|否| H{用户交互要求?}
    H -->|是| Y
    H -->|否| I{内容级询问规则?}
    I -->|是| Y
    I -->|否| J{安全检查?}
    J -->|是| Y
    J -->|否| K{2a. 绕过权限模式?}
    K -->|是| X[返回 allow]
    K -->|否| L{2b. 工具级允许规则?}
    L -->|是| X
    L -->|否| M[返回 ask]
```

管道从工具级别的拒绝规则检查开始，如果命中则立即返回拒绝。如果工具被标记为始终询问，系统会检查该操作是否可以沙箱化自动放行。对于可沙箱化的Bash命令，当沙箱模式启用且自动放行功能开启时，系统允许命令继续执行而无需用户确认。

Sources: [utils/permissions/permissions.ts](utils/permissions/permissions.ts#L1158-L1350)

## Shell命令规则匹配

Shell工具（`shellRuleMatching.ts`）实现了专门的规则匹配逻辑，支持三种匹配模式：精确匹配、前缀匹配和通配符匹配。

```typescript
// 精确匹配
permissionRuleValueFromString('Bash(rm -rf /tmp/test)')
// => 精确匹配该命令

// 前缀匹配（遗留语法）
permissionRuleValueFromString('Bash(npm:*)')
// => 匹配所有 npm 开头的命令

// 通配符匹配
matchWildcardPattern('git *', 'git commit -m "fix"')
// => true
```

通配符模式使用正则表达式实现，`*` 匹配任意字符序列。对于以单个通配符结尾的模式（如 `git *`），系统会自动使其可选，以支持裸命令 `git` 也能匹配。

Sources: [utils/permissions/shellRuleMatching.ts](utils/permissions/shellRuleMatching.ts#L1-L229)

## 路径验证

路径验证（`pathValidation.ts`）是文件操作权限控制的关键，它确保对敏感路径的访问被正确限制。验证流程遵循以下优先级：

1. **拒绝规则检查**：首先检查是否存在针对该路径的拒绝规则
2. **内部可编辑路径检查**：验证操作是否针对内部文件（如计划文件、便笺）
3. **安全检查**：检查Windows模式、配置文件和危险文件
4. **工作目录检查**：验证路径是否在允许的工作目录范围内

```typescript
interface PathCheckResult {
  allowed: boolean
  decisionReason?: PermissionDecisionReason
}
```

沙箱写入白名单的路径会被视为额外的允许写入目录，这使得在沙箱配置目录下的操作不会触发额外的权限提示。

Sources: [utils/permissions/pathValidation.ts](utils/permissions/pathValidation.ts#L1-L200)

## 危险模式检测

危险模式列表（`dangerousPatterns.ts`）定义了应该被严格控制的命令前缀。这些命令通常可以执行任意代码，存在明显的安全风险。

```typescript
const CROSS_PLATFORM_CODE_EXEC = [
  'python', 'python3', 'node', 'deno', 'ruby', 'perl', 'php',
  'npx', 'bunx', 'npm run', 'yarn run', 'pnpm run',
  'bash', 'sh', 'ssh'
]

const DANGEROUS_BASH_PATTERNS = [
  ...CROSS_PLATFORM_CODE_EXEC,
  'zsh', 'fish', 'eval', 'exec', 'env', 'xargs', 'sudo'
]
```

这些模式在自动模式（auto mode）下会被自动剥离，防止通过宽泛的前缀规则绕过AI分类器的安全检查。

Sources: [utils/permissions/dangerousPatterns.ts](utils/permissions/dangerousPatterns.ts#L1-L81)

## 拒绝跟踪机制

拒绝跟踪（`denialTracking.ts`）用于监控AI分类器连续拒绝的情况，当拒绝次数超过阈值时，系统会回退到传统提示模式。

```typescript
const DENIAL_LIMITS = {
  maxConsecutive: 3,  // 连续拒绝上限
  maxTotal: 20        // 总拒绝次数上限
}
```

当连续拒绝达到3次或总拒绝次数达到20次时，`shouldFallbackToPrompting` 函数返回 `true`，触发用户交互流程。这防止了分类器在边缘情况下导致无限拒绝的情况。

Sources: [utils/permissions/denialTracking.ts](utils/permissions/denialTracking.ts#L1-L46)

## 权限更新管理

权限更新（`PermissionUpdate.ts`）支持五种操作类型，允许在运行时动态修改权限配置。

| 更新类型 | 说明 |
|----------|------|
| `setMode` | 设置权限模式 |
| `addRules` | 添加权限规则 |
| `replaceRules` | 替换权限规则 |
| `removeRules` | 删除权限规则 |
| `addDirectories` | 添加工作目录 |
| `removeDirectories` | 删除工作目录 |

```typescript
// 添加规则示例
applyPermissionUpdate(context, {
  type: 'addRules',
  destination: 'userSettings',
  rules: [{ toolName: 'Bash', ruleContent: 'npm test' }],
  behavior: 'allow'
})
```

更新可以针对不同的目标位置：用户设置、项目设置、本地设置、会话和命令行参数。持久化更新会同步到对应的配置文件。

Sources: [utils/permissions/PermissionUpdate.ts](utils/permissions/PermissionUpdate.ts#L1-L200)

## 规则加载与存储

规则加载器（`permissionsLoader.ts`）从多个配置源加载权限规则，并根据策略设置决定是否仅使用托管规则。

```typescript
function loadAllPermissionRulesFromDisk(): PermissionRule[] {
  if (shouldAllowManagedPermissionRulesOnly()) {
    return getPermissionRulesForSource('policySettings')
  }
  // 否则从所有启用的源加载
  const rules: PermissionRule[] = []
  for (const source of getEnabledSettingSources()) {
    rules.push(...getPermissionRulesForSource(source))
  }
  return rules
}
```

当启用 `allowManagedPermissionRulesOnly` 策略时，系统只加载来自托管策略设置的规则，忽略用户和项目级别的规则。这为企业环境提供了集中化权限管理的能力。

Sources: [utils/permissions/permissionsLoader.ts](utils/permissions/permissionsLoader.ts#L120-L145)

## 权限UI组件

权限规则的UI管理组件（`PermissionRuleList.tsx`）提供了交互式的规则管理界面，支持查看、添加和删除权限规则。

```mermaid
graph LR
    A[规则列表] --> B[Recent Denials]
    A --> C[Allow Rules]
    A --> D[Ask Rules]
    A --> E[Deny Rules]
    A --> F[Workspace]
```

用户可以按行为类型（允许、询问、拒绝）筛选规则，并查看每条规则的来源（用户设置、项目设置等）。对于来自策略设置的规则，UI会显示不可修改的提示。

Sources: [components/permissions/rules/PermissionRuleList.tsx](components/permissions/rules/PermissionRuleList.tsx#L1-L100)

## 交互式权限处理

交互式处理器（`interactiveHandler.ts`）协调用户交互和自动化检查，负责在后台运行权限钩子和分类器检查，同时允许用户在自动化决策完成前进行干预。

处理器使用 `resolve-once` 模式确保权限决策只被解决一次，防止多个来源（用户交互、分类器、钩子）产生冲突的决策。优雅期机制允许用户在小幅度延迟后才开始计算交互时间，防止意外按键导致分类器检查被过早取消。

Sources: [hooks/toolPermission/handlers/interactiveHandler.ts](hooks/toolPermission/handlers/interactiveHandler.ts#L1-L200)

## 决策流程总结

权限验证的完整决策流程体现了分层防御的安全理念：规则检查优先于模式判断，模式判断优先于分类器决策。这种设计确保了明确的用户意图（通过规则或模式设置）始终被尊重。

```mermaid
sequenceDiagram
    participant T as Tool
    participant P as Permission System
    participant R as Rules
    participant M as Mode
    participant C as Classifier
    participant U as User
    
    T->>P: 请求权限
    P->>R: 检查规则
    alt 规则拒绝
        R-->>P: deny
        P-->>T: 返回拒绝
    else 规则询问
        R-->>P: ask
        P->>M: 检查模式
    else 规则允许
        R-->>P: allow
        P-->>T: 返回允许
    end
    P->>M: 检查权限模式
    alt bypassPermissions
        M-->>P: allow
        P-->>T: 返回允许
    else auto mode
        P->>C: 分类器评估
        C-->>P: allow/deny
    end
    P->>U: 权限提示
    U-->>P: 用户决策
    P-->>T: 返回用户决策
```

下一步建议阅读 [权限分类器](20-quan-xian-fen-lei-qi) 了解AI分类器的工作原理，或继续深入 [MCP协议集成](16-mcpxie-yi-ji-cheng) 了解协议级别的权限控制。
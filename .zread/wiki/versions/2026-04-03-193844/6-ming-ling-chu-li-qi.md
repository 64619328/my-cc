命令处理器是 Claude Code CLI 中处理用户输入的核心模块，负责解析、路由和执行以 `/` 开头的斜杠命令（slash commands）。这套系统支持三种不同类型的命令执行模式：本地文本命令、本地 UI 组件命令和提示型技能命令，形成了一个灵活且可扩展的命令执行框架。

## 架构概览

命令处理系统采用分层架构设计，从输入解析到最终执行经历了多个关键阶段。以下流程图展示了命令从用户输入到完成执行的完整生命周期：

```mermaid
flowchart TD
    A["用户输入 `/command args`"] --> B["processUserInput.ts"]
    B --> C{"输入检测"}
    C -->|以 / 开头| D["parseSlashCommand()"]
    C -->|Bash 模式| E["processBashCommand()"]
    C -->|普通文本| F["processTextPrompt()"]
    D --> G["findCommand() 查找命令"]
    G --> H{"命令类型"}
    H -->|local-jsx| I["懒加载 JSX 模块"]
    H -->|local| J["懒加载 call() 函数"]
    H -->|prompt| K["getPromptForCommand()"]
    I --> L["渲染 UI 组件"]
    J --> M["执行本地逻辑"]
    K --> N["生成模型提示"]
    L --> O["onDone() 回调"]
    M --> P["返回结果"]
    N --> Q["消息注入上下文"]
```

Sources: [commands.ts](commands.ts#L1-L755), [processSlashCommand.tsx](utils/processUserInput/processSlashCommand.tsx#L1-L922)

## 命令类型系统

Claude Code 定义了三种核心命令类型，每种类型都有其独特的执行模式和适用场景。理解这些类型的区别对于正确使用和扩展命令系统至关重要。

| 命令类型 | 说明 | 执行方式 | 典型用途 |
|---------|------|---------|---------|
| `local` | 本地执行命令 | 懒加载后直接调用 `call()` 函数 | 文件操作、上下文压缩 |
| `local-jsx` | 本地 UI 命令 | 懒加载后渲染 React 组件 | 配置面板、设置界面 |
| `prompt` | 技能型命令 | 生成提示内容注入模型上下文 | 代码审查、测试验证 |

### Prompt 类型命令

`prompt` 类型命令是最灵活的命令形式，它们通过 `getPromptForCommand()` 方法生成内容块并注入到模型对话上下文中。这种命令既可以由用户显式调用（通过 `/skillname`），也可以由模型在需要时自动调用。

```typescript
// skills/bundled/verify.ts 中的 prompt 命令示例
export function registerVerifySkill(): void {
  registerBundledSkill({
    name: 'verify',
    description: DESCRIPTION,
    userInvocable: true,
    async getPromptForCommand(args, context) {
      const parts: string[] = [SKILL_BODY.trimStart()]
      if (args) {
        parts.push(`## User Request\n\n${args}`)
      }
      return [{ type: 'text', text: parts.join('\n\n') }]
    },
  })
}
```

Sources: [skills/bundled/verify.ts](skills/bundled/verify.ts#L1-L31), [bundledSkills.ts](skills/bundledSkills.ts#L1-L221)

### Local 类型命令

`local` 类型命令直接执行特定逻辑并返回结构化结果。根据返回类型的不同，系统会自动处理不同的后续行为：

```typescript
// 返回结果类型定义
type LocalCommandResult =
  | { type: 'text'; value: string }      // 显示为文本
  | { type: 'compact'; compactionResult: CompactionResult }  // 执行压缩
  | { type: 'skip' }                      // 静默跳过
```

Sources: [types/command.ts](types/command.ts#L1-L217), [commands/compact/compact.ts](commands/compact/compact.ts#L1-L288)

### Local-JSX 类型命令

`local-jsx` 类型命令渲染完整的 React UI 组件，这些组件拥有自己的状态管理和用户交互流程。命令通过 `onDone` 回调通知执行完成。

```typescript
// commands/help/help.tsx 示例
export const call: LocalJSXCommandCall = async (onDone, { options: { commands } }) => {
  return <HelpV2 commands={commands} onClose={onDone} />;
};
```

Sources: [commands/help/help.tsx](commands/help/help.tsx#L1-L11), [commands/help/index.ts](commands/help/index.ts#L1-L11)

## 命令注册与加载

命令的注册采用分层懒加载策略，确保只有在实际使用时才会加载相关代码。这种设计显著优化了应用的启动性能。

### 命令来源层次

```
┌─────────────────────────────────────────────┐
│           命令来源优先级（从高到低）           │
├─────────────────────────────────────────────┤
│  1. 内置命令 (COMMANDS)                      │
│     - /help, /config, /compact 等             │
├─────────────────────────────────────────────┤
│  2. 插件命令 (getPluginCommands)             │
│     - 第三方插件提供的命令                    │
├─────────────────────────────────────────────┤
│  3. 技能目录命令 (getSkillDirCommands)       │
│     - 用户项目中的 .claude/skills/           │
├─────────────────────────────────────────────┤
│  4. 工作流命令 (getWorkflowCommands)         │
│     - 用户定义的工作流脚本                    │
├─────────────────────────────────────────────┤
│  5. 动态技能 (getDynamicSkills)              │
│     - 文件操作时动态发现的技能                │
└─────────────────────────────────────────────┘
```

Sources: [commands.ts](commands.ts#L236-L450), [skills/loadSkillsDir.ts](skills/loadSkillsDir.ts)

### 命令定义结构

每个命令都是一个符合 `Command` 类型定义的对象，包含以下关键属性：

```typescript
type CommandBase = {
  name: string                    // 命令唯一标识符
  aliases?: string[]              // 命令别名数组
  description: string            // 命令描述（用于帮助文档）
  availability?: CommandAvailability[]  // 可用性要求（claude-ai/console）
  isEnabled?: () => boolean      // 动态启用检查
  isHidden?: boolean              // 是否在帮助中隐藏
  argumentHint?: string           // 参数提示文本
  userInvocable?: boolean         // 是否允许用户直接调用
  disableModelInvocation?: boolean  // 是否禁止模型自动调用
  kind?: 'workflow'              // 工作流命令标记
  immediate?: boolean             // 是否立即执行（绕过队列）
  isSensitive?: boolean          // 参数是否敏感（日志脱敏）
}
```

Sources: [types/command.ts](types/command.ts#L165-L217)

## 命令执行流程

### 输入解析

当用户输入以 `/` 开头的文本时，系统首先通过 `parseSlashCommand()` 解析命令结构：

```typescript
// utils/slashCommandParsing.ts
export function parseSlashCommand(input: string): ParsedSlashCommand | null {
  const trimmedInput = input.trim()
  if (!trimmedInput.startsWith('/')) {
    return null
  }
  
  const withoutSlash = trimmedInput.slice(1)
  const words = withoutSlash.split(' ')
  
  // 解析 MCP 命令格式：/mcp:tool (MCP) arg1 arg2
  // ...
}
```

Sources: [utils/slashCommandParsing.ts](utils/slashCommandParsing.ts#L1-L61)

### 命令查找与验证

解析后，系统通过 `findCommand()` 在命令列表中查找匹配项：

```typescript
export function findCommand(
  commandName: string,
  commands: Command[],
): Command | undefined {
  return commands.find(
    _ =>
      _.name === commandName ||
      getCommandName(_) === commandName ||
      _.aliases?.includes(commandName),
  )
}
```

同时，系统会检查命令的可用性约束：

```typescript
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        if (!isClaudeAISubscriber() && !isUsing3PServices() && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

Sources: [commands.ts](commands.ts#L690-L745)

### 分类型执行

根据命令类型，系统采用不同的执行策略：

```typescript
switch (command.type) {
  case 'local-jsx': {
    // 懒加载 JSX 模块，渲染 UI 组件
    return new Promise(resolve => {
      const onDone = (result?: string, options?: {...}) => {
        // 处理完成回调
        resolve({ messages: [...], shouldQuery: false, command })
      }
      command.load().then(mod => 
        mod.call(onDone, context, args)
      ).then(jsx => {
        // 渲染 JSX 到 UI
        setToolJSX({ jsx, shouldHidePromptInput: true, isLocalJSXCommand: true })
      })
    })
  }
  
  case 'local': {
    // 执行本地逻辑并返回结果
    const mod = await command.load()
    const result = await mod.call(args, context)
    return {
      messages: [createUserMessage({...}), createCommandInputMessage({...})],
      shouldQuery: false,
      command
    }
  }
  
  case 'prompt': {
    // 生成提示内容注入模型上下文
    const result = await command.getPromptForCommand(args, context)
    return {
      messages: [createUserMessage({...}), createUserMessage({ content: result, isMeta: true }), ...],
      shouldQuery: true,
      model: command.model,
      command
    }
  }
}
```

Sources: [utils/processUserInput/processSlashCommand.tsx](utils/processUserInput/processSlashCommand.tsx#L500-L800)

## 远程桥接安全

系统实现了远程桥接（Remote Control Bridge）安全机制，确保只有经过明确授权的命令才能在移动端或 Web 客户端执行。

### 安全命令集

```typescript
// 远程模式（--remote）安全的命令
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session, exit, clear, help, theme, color, vim, 
  cost, usage, copy, btw, feedback, plan, keybindings, 
  statusline, stickers, mobile
])

// 桥接模式（移动端/Web）安全的命令
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact, clear, cost, summary, releaseNotes, files
])

export function isBridgeSafeCommand(cmd: Command): boolean {
  if (cmd.type === 'local-jsx') return false  // JSX 组件无法远程渲染
  if (cmd.type === 'prompt') return true      // 提示命令通过文本传递
  return BRIDGE_SAFE_COMMANDS.has(cmd)
}
```

Sources: [commands.ts](commands.ts#L605-L670)

## 命令缓存与失效

系统使用多级缓存策略优化命令加载性能：

```typescript
// 核心缓存函数
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills] = await Promise.all([
    getSkillDirCommands(cwd),
    getPluginSkills(),
    getBundledSkills(),
    getBuiltinPluginSkillCommands()
  ])
  // 合并所有命令源
  return [...bundledSkills, ...builtinPluginSkills, ...skillDirCommands, ...]
})

// 缓存清除（用于动态技能更新）
export function clearCommandsCache(): void {
  loadAllCommands.cache?.clear?.()
  clearPluginCommandCache()
  clearSkillCaches()
}
```

Sources: [commands.ts](commands.ts#L420-L470)

## 核心文件索引

| 文件路径 | 功能说明 |
|---------|---------|
| `commands.ts` | 命令注册、查找、缓存管理 |
| `types/command.ts` | 命令类型定义 |
| `utils/slashCommandParsing.ts` | 斜杠命令解析器 |
| `utils/processUserInput/processSlashCommand.tsx` | 斜杠命令执行器 |
| `utils/processUserInput/processUserInput.ts` | 用户输入主处理器 |
| `skills/bundledSkills.ts` | 内置技能注册 |
| `commands/*/index.ts` | 各命令入口定义 |

## 下一步

深入了解命令传输层的实现细节，请阅读 [命令传输层](7-ming-ling-chuan-shu-ceng)。

如需了解如何在 CLI 中集成新的命令，请参考 [命令行入口与命令系统](5-ming-ling-xing-ru-kou-yu-ming-ling-xi-tong)。
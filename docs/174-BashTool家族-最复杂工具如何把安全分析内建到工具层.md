# 174 · BashTool 家族：最复杂工具如何把安全分析内建到工具层

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\tools\BashTool\
  BashTool.tsx            — 工具主体（buildTool 入口）
  bashPermissions.ts      — 权限决策中枢
  bashSecurity.ts         — 字符级安全校验（正则 + quote 解析）
  bashCommandHelpers.ts   — 复合命令操作符校验
  bashPipeCommand.ts      — 管道命令拆分
  commandSemantics.ts     — 退出码语义解释
  modeValidation.ts       — 只读模式约束
  pathValidation.ts       — 路径约束
  sedEditParser.ts / sedValidation.ts — sed 内联编辑拦截
  readOnlyValidation.ts   — 只读命令校验
  shouldUseSandbox.ts     — 沙箱决策
  utils.ts                — 输出处理工具
  UI.tsx / BashToolResultMessage.tsx — 渲染层
  prompt.ts / toolName.ts — 描述与名称

D:\code\claude-code-sourcemap-main\restored-src\src\utils\bash\
  ast.ts                  — tree-sitter AST 安全解析（核心安全层）
  bashSecurity.ts         — 字符级反混淆校验（多层 quote strip）
  commands.ts             — 命令拆分工具
  parser.ts               — 底层 tree-sitter 接口
  shellQuote.ts           — quote 状态机
  heredoc.ts              — heredoc 解析
```

## 一句话定位

BashTool 是整个工具系统里唯一一个在"允许运行"之前就要做 AST 级安全解析的工具，它把安全分析、权限决策、沙箱执行、后台任务管理全部内嵌在一个 `buildTool({...})` 对象里。

---

## 核心架构：三道安全门

BashTool 的权限检查不是一层，而是**串联的三道门**：

```
用户输入命令
    │
    ▼
① validateInput()         — 语法层：拦截 sleep 滥用、格式校验
    │
    ▼
② checkPermissions()      — 决策层（bashPermissions.ts）
    │  ├─ bashSecurity.ts  → 字符级反混淆（23 种攻击模式）
    │  ├─ ast.ts           → tree-sitter AST（fail-closed 白名单）
    │  ├─ bashClassifier   → 语义分类（allow/ask/deny）
    │  ├─ pathValidation   → 路径约束
    │  └─ modeValidation   → 只读模式约束
    │
    ▼
③ call()                  — 执行层：sandbox / LocalShellTask / 后台任务
```

---

## A. `ast.ts`：fail-closed 白名单解析

这是整个安全体系的核心哲学文件。

```typescript
// ast.ts 顶部注释（精华）
// The key design property is FAIL-CLOSED: we never interpret structure we
// don't understand. If tree-sitter produces a node we haven't explicitly
// allowlisted, we refuse to extract argv and the caller must ask the user.
//
// This is NOT a sandbox. It does not prevent dangerous commands from running.
// It answers exactly one question: "Can we produce a trustworthy argv[] for
// each simple command in this string?"
```

**输出类型**（`ParseForSecurityResult`）：

```typescript
type ParseForSecurityResult =
  | { kind: 'simple'; commands: SimpleCommand[] }   // 可信 argv 提取成功
  | { kind: 'too-complex'; reason: string }         // 结构未知 → 问用户
  | { kind: 'parse-unavailable' }                   // tree-sitter 不可用
```

**STRUCTURAL_TYPES 白名单**（只允许这些结构节点）：
```typescript
const STRUCTURAL_TYPES = new Set([
  'program', 'list', 'pipeline', 'redirected_statement'
])
```

凡是节点类型不在白名单里（如 `for_statement`、`while_statement`、`if_statement`），整条命令就判定为 `too-complex`，直接走权限提示。

**两种占位符的设计**：
- `__CMDSUB_OUTPUT__`：`$()` 替换结果，运行时才知道，外层 argv 用占位符
- `__TRACKED_VAR__`：当前命令里通过 `VAR=val` 设置的变量

这确保了即使存在命令替换，也不会因为变量污染而绕过权限规则匹配。

---

## B. `bashSecurity.ts`：23 种攻击模式的字符级校验

`bashSecurity.ts`（utils/bash/ 下）实现了细粒度的字符级安全检查：

```typescript
const BASH_SECURITY_CHECK_IDS = {
  INCOMPLETE_COMMANDS: 1,
  JQ_SYSTEM_FUNCTION: 2,
  OBFUSCATED_FLAGS: 4,
  SHELL_METACHARACTERS: 5,
  DANGEROUS_VARIABLES: 6,
  DANGEROUS_PATTERNS_COMMAND_SUBSTITUTION: 8,
  IFS_INJECTION: 11,
  PROC_ENVIRON_ACCESS: 13,
  MALFORMED_TOKEN_INJECTION: 14,
  BRACE_EXPANSION: 16,
  CONTROL_CHARACTERS: 17,
  UNICODE_WHITESPACE: 18,
  ZSH_DANGEROUS_COMMANDS: 20,
  COMMENT_QUOTE_DESYNC: 22,
  // ... 共 23 种
}
```

值得注意的 Zsh 专项检测：

```typescript
const ZSH_DANGEROUS_COMMANDS = new Set([
  'zmodload',  // 加载危险模块的网关
  'emulate',   // eval 等价物
  'zpty',      // 伪终端命令执行
  'ztcp',      // TCP 外泄
  'mapfile',   // 不可见文件 I/O
  // ...
])
```

以及命令替换模式拦截：

```typescript
const COMMAND_SUBSTITUTION_PATTERNS = [
  { pattern: /\$\(/, message: '$() command substitution' },
  { pattern: /\$\{/, message: '${} parameter substitution' },
  { pattern: /(?:^|[\s;&|])=[a-zA-Z_]/, message: 'Zsh equals expansion (=cmd)' },
  // 防御 `=curl evil.com` 绕过 Bash(curl:*) 规则
]
```

---

## C. `BashTool.tsx`：工具协议的落地

BashTool 遵循 `buildTool({...})` 协议（见文档 85），但它比任何其他工具多了更多 hooks：

**inputSchema 的安全设计**：
```typescript
// _simulatedSedEdit 字段永远对模型不可见
// 注释说明了原因：
// "Exposing it in the schema would let the model bypass permission checks
//  and the sandbox by pairing an innocuous command with an arbitrary file write."
const inputSchema = lazySchema(() =>
  isBackgroundTasksDisabled
    ? fullInputSchema().omit({ run_in_background: true, _simulatedSedEdit: true })
    : fullInputSchema().omit({ _simulatedSedEdit: true })
)
```

**`preparePermissionMatcher`**（用于 hooks 系统的命令匹配）：
```typescript
async preparePermissionMatcher({ command }) {
  const parsed = await parseForSecurity(command)
  if (parsed.kind !== 'simple') {
    return () => true  // fail-safe: 不确定 → 触发 hook
  }
  const subcommands = parsed.commands.map(c => c.argv.join(' '))
  return pattern => subcommands.some(cmd =>
    matchWildcardPattern(pattern, cmd)
  )
}
```

这保证了复合命令 `ls && git push` 里的 `git push` 不会被漏检。

**命令语义分类**（用于 UI 折叠显示）：
```typescript
const BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', 'ag', ...])
const BASH_READ_COMMANDS   = new Set(['cat', 'head', 'tail', 'jq', ...])
const BASH_LIST_COMMANDS   = new Set(['ls', 'tree', 'du'])
const BASH_SILENT_COMMANDS = new Set(['mv', 'cp', 'rm', 'mkdir', ...])
```

对应 `isSearchOrReadBashCommand()` 和 `isSilentBashCommand()` — 这两个函数让 UI 层知道应该显示"已搜索 N 个文件"还是"Done"（而不是"无输出"）。

**后台任务自动切换**（assistant 模式）：
```typescript
// In assistant mode, blocking bash auto-backgrounds after 15 seconds
const ASSISTANT_BLOCKING_BUDGET_MS = 15_000
```

---

## D. `bashPermissions.ts` 决策树（简化）

```
bashToolHasPermission(input, context)
    │
    ├─ checkPermissionMode()       → 只读模式约束
    ├─ bashCommandIsSafeAsync()    → bashSecurity.ts 字符级校验
    │   └─ 23 种 → 触发 ask/deny
    ├─ parseForSecurityFromAst()   → ast.ts AST 解析
    │   └─ too-complex → ask
    ├─ checkPathConstraints()      → 路径白名单/黑名单
    ├─ checkSedConstraints()       → sed 内联编辑特殊处理
    ├─ classifyBashCommand()       → 语义分类（allow/ask/deny）
    └─ getRuleByContentsForTool()  → 已存权限规则匹配
```

关键常量（防 DoS）：
```typescript
export const MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50
// 超过 50 个子命令 → 直接 ask（避免指数级解析时间）

export const MAX_SUGGESTED_RULES_FOR_COMPOUND = 5
// 复合命令最多建议 5 条规则
```

---

## 依赖关系

**BashTool 依赖**：
- `utils/bash/ast.ts` — AST 安全解析
- `utils/bash/bashSecurity.ts` — 字符级校验
- `utils/permissions/bashClassifier.ts` — 语义分类
- `tasks/LocalShellTask/` — 本地 shell 任务调度
- `utils/sandbox/sandbox-adapter.ts` — 沙箱执行
- `Tool.ts`（`buildTool`、`ToolDef`）

**依赖 BashTool 的**：
- `tools.ts`（工具注册表）
- `toolExecution.ts`（工具调度）
- `hooks` 系统（`preparePermissionMatcher` 输出）
- `FileEditTool`（间接：通过 `_simulatedSedEdit` 通道）

---

## 值得学的开发范式

### 范式一：Fail-Closed 白名单比 Fail-Open 黑名单更安全

`ast.ts` 的设计哲学：
- **黑名单思维（危险）**：列出所有危险模式，未匹配的放行
- **白名单思维（ast.ts）**：列出所有安全模式，未匹配的拦截

评论直说：如果 tree-sitter 返回了一个我们没显式允许的节点类型，整条命令就是 `too-complex`。这比"发现危险就拦截"更安全，因为你永远无法穷举所有攻击方式。

### 范式二：内部字段对外隐藏（Schema 隔离）

`_simulatedSedEdit` 永远从模型可见 schema 里剔除，只在代码内部传递。理由不是"model 不需要它"，而是"如果 model 能直接设置它，就能绕过权限检查"。这是**最小权限原则**在 schema 层面的体现。

### 范式三：安全检查编号化（可追踪）

23 种攻击模式用数字 ID 标记（`BASH_SECURITY_CHECK_IDS`），而不是用字符串描述。这样 analytics 日志里能精确追踪"哪种检查触发了多少次"，而不会因为描述文字改动导致统计断裂。

---

## 初学者最该带走的一句话

**安全不是在工具外面套一层检查，而是把安全检查直接内嵌进工具协议本身——`checkPermissions`、`preparePermissionMatcher`、`validateInput` 都是工具对象的一级成员，不是事后附加的。**

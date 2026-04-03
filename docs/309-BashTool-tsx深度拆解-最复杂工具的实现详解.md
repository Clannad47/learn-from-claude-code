# BashTool.tsx 深度拆解：最复杂工具的实现详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/BashTool/BashTool.tsx`（1144 行）

## 2. 为什么这个文件值得深度拆解

因为它是整个工具系统里最复杂的工具，负责：

- 安全分析（AST 解析、注入检测、zsh 绕过防护）
- 权限系统（规则匹配、classifier 自动审批、路径约束）
- 沙箱集成（文件系统限制、网络限制、sandbox override）
- 后台执行（自动后台、前台阻塞预算、输出读取）
- UI 渲染（进度显示、结果折叠、错误展示、后台任务管理）
- prompt 装配（git 操作指南、沙箱说明、超时配置、undercover 模式）

## 3. 核心结构拆解

### 3.1 输入输出 schema

```ts
inputSchema = z.strictObject({
  command: z.string(),
  timeout: semanticNumber(z.number().optional()),
  description: z.string().optional(),
  run_in_background: semanticBoolean(z.boolean().optional()),
  dangerouslyDisableSandbox: semanticBoolean(z.boolean().optional()),
  _simulatedSedEdit: z.object({...}).optional()
})
```

### 3.2 内部字段不暴露给模型

`_simulatedSedEdit` 是内部预计算字段，模型-facing schema 里必须 omit 掉。

### 3.3 命令分类

```ts
// 搜索命令
const BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', ...])
// 读取命令
const BASH_READ_COMMANDS = new Set(['cat', 'head', 'tail', ...])
// 列表命令
const BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du'])
// 语义中性命令
const BASH_SEMANTIC_NEUTRAL_COMMANDS = new Set(['echo', 'printf', ...])
// 静默命令
const BASH_SILENT_COMMANDS = new Set(['mv', 'cp', 'rm', ...])
```

### 3.4 搜索/读取命令检测

`isSearchOrReadBashCommand()` 解析复合命令，判断是否可折叠显示。

### 3.5 静默命令检测

`isSilentBashCommand()` 判断命令成功时是否不产生 stdout。

### 3.6 自动后台限制

```ts
const DISALLOWED_AUTO_BACKGROUND_COMMANDS = ['sleep']
```

### 3.7 后台任务禁用检测

```ts
const isBackgroundTasksDisabled = isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_BACKGROUND_TASKS)
```

## 4. 最值得学的几个设计点

### 4.1 安全分析是多层次的

AST 解析 → 注入检测 → zsh 绕过防护 → heredoc 分析。

### 4.2 权限系统是规则驱动的

规则匹配 → classifier 自动审批 → 路径约束。

### 4.3 沙箱集成是条件性的

根据沙箱配置决定是否启用沙箱。

### 4.4 后台执行是预算感知的

有前台阻塞预算，超时自动后台。

## 5. 初学者最该带走的一句话

> BashTool.tsx 的价值在于它展示了"多层次安全 + 规则驱动权限 + 条件沙箱 + 预算感知后台"的复杂工具模式。

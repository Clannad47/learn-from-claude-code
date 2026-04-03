# 175 · FileRead/Write/Edit 三件套：文件操作工具的设计一致性

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\tools\
  FileReadTool/
    FileReadTool.ts   — 文件读取主体
    limits.ts         — 读取大小/token 限制
    imageProcessor.ts — 图片处理
    prompt.ts         — schema 描述文本
    UI.tsx            — 渲染层
  FileWriteTool/
    FileWriteTool.ts  — 文件写入主体
    prompt.ts         — schema 描述文本
    UI.tsx            — 渲染层
  FileEditTool/
    FileEditTool.ts   — 文件编辑主体（精确字符串替换）
    types.ts          — inputSchema / outputSchema 定义
    utils.ts          — findActualString / normalizeQuotes 等
    constants.ts      — 常量
    prompt.ts         — 描述文本
    UI.tsx            — 渲染层
```

## 一句话定位

这三个工具是 Claude Code 中文件系统操作的核心三件套：Read 只读、Write 全量覆写、Edit 精确字符串替换——它们共享同一套 `buildTool` 协议结构，但各自的输入/输出 schema 和权限逻辑精确反映了各自的副作用边界。

---

## 三个工具的核心对比

| 维度 | FileReadTool | FileWriteTool | FileEditTool |
|---|---|---|---|
| 核心动作 | 读取文件内容 | 全量覆盖写入 | 精确字符串替换 |
| inputSchema 关键字段 | `file_path, offset?, limit?, pages?` | `file_path, content` | `file_path, old_string, new_string, replace_all?` |
| outputSchema 关键字段 | 文件内容 + 行号 | `type(create/update), structuredPatch` | `oldString, newString, structuredPatch, userModified` |
| 副作用 | 无（只读） | 创建或覆盖 | 原地修改 |
| 权限检查函数 | `checkReadPermissionForTool` | `checkWritePermissionForTool` | `checkWritePermissionForTool` |
| 触发 LSP | 否 | 是 | 是 |
| 触发 VS Code 通知 | 否 | 是 | 是 |

---

## A. FileReadTool — 读取的复杂性

读取看起来简单，但 FileReadTool 处理了大量边界情况：

**多格式支持**：
```typescript
// 同一个工具处理：普通文本、图片、PDF、Jupyter Notebook
if (isPDFExtension(fullPath)) {
  // extractPDFPages() → 返回页面文本
} else if (isNotebook) {
  // mapNotebookCellsToToolResult() → cells + outputs
} else if (isImage) {
  // compressImageBufferWithTokenLimit() → base64 + 元数据
} else {
  // readFileInRange(offset, limit) → 文本 + 行号
}
```

**设备文件拦截**（防止进程挂起）：
```typescript
const BLOCKED_DEVICE_PATHS = new Set([
  '/dev/zero',    // 无限输出
  '/dev/random',  // 无限输出
  '/dev/stdin',   // 等待输入 → 挂起
  '/dev/tty',
  // ...
])
```

**macOS 截图路径问题**：
```typescript
// macOS 不同版本在 AM/PM 前用不同的空格字符（普通空格 vs 窄空格 U+202F）
const THIN_SPACE = String.fromCharCode(8239)
function getAlternateScreenshotPath(filePath: string): string | undefined {
  const amPmPattern = /^(.+)([ \u202F])(AM|PM)(\.png)$/
  // 如果原路径不存在，尝试另一种空格字符
}
```

**Token 预算守门**：
```typescript
export class MaxFileReadTokenExceededError extends Error {
  constructor(public tokenCount: number, public maxTokens: number) {}
}
```
读取前会估算 token 数量，防止单次读取把上下文窗口塞满。

**文件读取事件系统**：
```typescript
const fileReadListeners: FileReadListener[] = []
export function registerFileReadListener(listener): () => void {
  fileReadListeners.push(listener)
  return () => { /* 注销 */ }
}
```
这让其他服务（如 memory 系统）可以监听文件读取事件，做响应处理。

---

## B. FileWriteTool — 写入的安全约束

**inputSchema（极简）**：
```typescript
z.strictObject({
  file_path: z.string(),  // 必须是绝对路径
  content: z.string(),
})
```

**outputSchema（信息丰富）**：
```typescript
z.object({
  type: z.enum(['create', 'update']),  // 是新建还是覆盖
  filePath: z.string(),
  content: z.string(),
  structuredPatch: z.array(hunkSchema()),  // diff hunk 数组
  originalFile: z.string().nullable(),    // 原内容（新建为 null）
  gitDiff: gitDiffSchema().optional(),    // git diff（如有）
})
```

**安全校验链（validateInput）**：
```typescript
async validateInput({ file_path, content }, toolUseContext) {
  // 1. 团队记忆 secret 检查
  const secretError = checkTeamMemSecrets(fullFilePath, content)
  if (secretError) return { result: false, message: secretError }

  // 2. 权限 deny 规则检查
  const denyRule = matchingRuleForInput(...)
  if (denyRule !== null) return { result: false, ... }

  // 3. SECURITY: Windows UNC 路径拦截（防止 NTLM 凭证泄露）
  // \\server\share 形式的路径可能触发 SMB 认证
}
```

**路径展开的位置很重要**：
```typescript
backfillObservableInput(input) {
  // hooks.mdx 文档说 file_path 是绝对路径；这里展开以防止
  // 通过 ~ 或相对路径绕过 hook 白名单
  if (typeof input.file_path === 'string') {
    input.file_path = expandPath(input.file_path)
  }
}
```
`backfillObservableInput` 在权限检查前执行，确保 hooks 系统看到的总是展开后的绝对路径。

---

## C. FileEditTool — 精确替换的挑战

FileEditTool 的本质是"在文件里找到 `old_string`，替换成 `new_string`"。但这个"找到"比想象中复杂。

**`findActualString`：模糊匹配支持**（utils.ts）：
```typescript
export function findActualString(fileContent: string, searchString: string): string | null {
  // 1. 先精确匹配
  if (fileContent.includes(searchString)) return searchString

  // 2. 尝试 quote 归一化后匹配（curly quotes → straight quotes）
  const normalizedSearch = normalizeQuotes(searchString)
  if (fileContent.includes(normalizedSearch)) return normalizedSearch

  // 3. 尝试去掉行尾空白后匹配
  // ...
}
```

为什么需要这样？因为模型无法输出弯引号（`""`/`''`），但文件里可能有弯引号。如果精确匹配失败，FileEditTool 会尝试 quote 归一化后再匹配。

**`areFileEditsInputsEquivalent`：重复检测**：
当模型连续提交相同的编辑请求时（可能是 retry 或 bug），这个函数检测两次输入是否等价，避免重复操作。

**outputSchema 里的 `userModified`**：
```typescript
userModified: z.boolean()  // 用户是否修改了提议的变更
```
这个字段让 AI 知道：自己提议的修改，用户是否在权限对话框里手动改过。

**并发安全检查**（`FILE_UNEXPECTEDLY_MODIFIED_ERROR`）：
FileEditTool 在执行前会记录文件的修改时间戳（`readFileState`），执行时再检查一次。如果文件被外部程序修改了，就报错而不是覆盖。这是乐观锁（optimistic locking）的思路。

---

## 三件套共享的结构

三个工具都遵循完全一样的 `buildTool` 协议骨架：

```typescript
export const FileXxxTool = buildTool({
  name: FILE_XXX_TOOL_NAME,         // 工具名
  async description() { ... },      // 给模型的 description
  async prompt() { ... },           // 给模型的完整 prompt
  userFacingName,                   // UI 显示名称
  getToolUseSummary,                // 工具调用摘要
  getActivityDescription,           // 活动描述（状态栏）
  inputSchema,                      // Zod schema
  outputSchema,                     // Zod schema
  renderToolUseMessage,             // 工具调用 UI
  renderToolResultMessage,          // 工具结果 UI
  renderToolUseErrorMessage,        // 错误 UI
  async validateInput(input) { ... },   // 前置校验
  async checkPermissions(input, ctx) { ... }, // 权限检查
  async call(input, ctx) { ... },    // 实际执行
  getPath(input) { return input.file_path }, // 路径提取
  preparePermissionMatcher,         // hook 匹配器
  backfillObservableInput,          // 标准化输入（用于 hooks）
  extractSearchText() { ... },      // 全文搜索索引
})
```

Write 和 Edit 都额外有：
- `notifyVscodeFileUpdated()`：通知 VS Code 插件文件已变更
- `getLspServerManager()`：触发 LSP 重新校验
- `fileHistoryTrackEdit()`：可撤销历史记录

---

## 依赖关系

**三个工具都依赖**：
- `buildTool`（Tool.ts）
- `lazySchema`（utils/lazySchema.ts）
- `expandPath`（utils/path.ts）
- `permissions/filesystem.ts`（读写权限检查）
- `matchWildcardPattern`（权限规则匹配）

**Write/Edit 额外依赖**：
- `services/lsp/manager.ts`（LSP 重校验）
- `services/mcp/vscodeSdkMcp.ts`（VS Code 通知）
- `utils/fileHistory.ts`（可撤销历史）
- `services/teamMemorySync/teamMemSecretGuard.ts`（secret 检查）

**被以下依赖**：
- `tools.ts`（工具注册表）
- `BashTool`（`_simulatedSedEdit` 通道：sed 编辑最终落地到 FileWrite 逻辑）
- `memdir` 系统（通过 `registerFileReadListener` 监听读取事件）

---

## 值得学的开发范式

### 范式一：输出 schema 比输入 schema 更重要

FileWriteTool 的 inputSchema 只有两个字段（`file_path` + `content`），但 outputSchema 有 6 个字段，包括：
- `type`（create vs update）— 告诉调用方发生了什么
- `structuredPatch`— diff hunk，让 UI 能精确显示变更
- `originalFile`— 原始内容，让撤销成为可能
- `gitDiff`— 额外的 git 上下文

**输出 schema 是审计日志，不只是返回值。** 每个字段都服务于系统里某个下游消费者（UI、权限系统、历史记录、git）。

### 范式二：`backfillObservableInput` 的安全时机

路径展开（`~` → `/home/user/`）不能在 `call()` 里做，必须在 `backfillObservableInput` 里做。原因是 `backfillObservableInput` 的结果会被 hooks 系统看到。如果你在 `call()` 里展开路径，hooks 里的 `file_path` 就还是 `~/project/...`，用户设置的权限规则就可能被绕过。

### 范式三：用错误类型携带上下文

```typescript
export class MaxFileReadTokenExceededError extends Error {
  constructor(public tokenCount: number, public maxTokens: number) {}
}
```
这不是泛型 `Error('token too large')`，而是带有结构化字段的错误类型。上层可以直接访问 `err.tokenCount` 来生成有意义的提示，而不是去解析错误消息字符串。

---

## 初学者最该带走的一句话

**三个工具的 schema 边界精确对应它们的副作用边界——Read 输出多、输入少；Write 输入少、输出丰富（审计视角）；Edit 输入精确（old_string）、输出包含变更前后快照——这是"接口即合同"的最好示范。**

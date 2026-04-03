# FileEditTool：编辑工具如何做精确替换和防冲突

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileEditTool/FileEditTool.ts`（625 行）
- `restored-src/src/tools/FileEditTool/types.ts`
- `restored-src/src/tools/FileEditTool/utils.ts`
- `restored-src/src/tools/FileEditTool/prompt.ts`
- `restored-src/src/tools/FileEditTool/UI.tsx`
- `restored-src/src/tools/FileEditTool/constants.ts`

## 2. 为什么这个文件值得学

因为它不是"找到字符串替换"那么简单。  
它必须处理：

- **精确匹配**：`old_string` 必须在文件中精确找到
- **多次出现**：`replace_all` 控制是否替换所有出现
- **文件不存在**：`old_string` 为空时创建新文件
- **编码检测**：自动检测 UTF-8 / UTF-16LE
- **大小限制**：1 GiB 上限防止 OOM
- **防冲突**：与 FileWriteTool 相同的"读后修改"检查
- **密钥保护**：阻止写入包含密钥的团队记忆文件
- **UNC 路径安全**：Windows 上防止凭证泄露
- **LSP 通知**：编辑后通知语言服务器
- **文件历史**：跟踪编辑历史
- **Git diff**：自动生成差异

这意味着 FileEditTool 是一个**精确文件编辑子系统**。

## 3. 最值得学的架构分层

### 第 1 层：输入输出 schema

```ts
inputSchema = z.object({
  file_path: z.string(),
  old_string: z.string(),
  new_string: z.string(),
  replace_all: z.boolean().optional(),
})

outputSchema = z.object({
  type: z.literal('success'),
  filePath: z.string(),
  old_string: z.string(),
  new_string: z.string(),
  structuredPatch: z.array(hunkSchema()),
  gitDiff: gitDiffSchema().optional(),
})
```

这说明编辑是基于"旧字符串 → 新字符串"的精确替换。

### 第 2 层：安全校验

- `checkTeamMemSecrets()`：检查是否包含密钥
- UNC 路径跳过文件系统操作
- 权限拒绝目录检查
- 文件大小限制（1 GiB）

### 第 3 层：编辑验证（validateInput）

1. 检查 `old_string` 和 `new_string` 是否相同
2. 检查文件是否存在
3. 如果文件不存在，`old_string` 必须为空（创建新文件）
4. 如果文件存在，`old_string` 必须在文件中找到
5. 检查 `replace_all` 是否匹配多次出现
6. 检查文件是否被读过（readFileState）
7. 检查文件是否被修改过（mtime 比较）

### 第 4 层：编辑执行（call）

1. 发现技能目录（fire-and-forget）
2. 激活条件技能
3. 通知 LSP 诊断追踪器
4. 创建父目录（如果需要）
5. 文件历史备份
6. 执行替换
7. 写入文件
8. 更新文件历史状态
9. 清除 LSP 诊断
10. 通知 VSCode（MCP SDK）
11. 记录文件操作分析
12. 构建结果（patch + git diff）

## 4. 最值得学的几个设计点

### 4.1 编辑是精确字符串替换

不是行号编辑，不是 diff patch，而是精确的 `old_string` → `new_string` 替换。

### 4.2 编码检测是自动的

通过 BOM（0xFF 0xFE）检测 UTF-16LE，否则默认 UTF-8。

### 4.3 文件不存在时的处理很优雅

- `old_string` 为空 → 创建新文件
- `old_string` 不为空 → 报错并建议相似文件名

### 4.4 与 FileWriteTool 共享防冲突逻辑

都检查 readFileState 和 mtime，保证编辑前文件已被读取且未被修改。

### 4.5 LSP 通知是编辑后的

```ts
await clearDeliveredDiagnosticsForFile(fullFilePath)
await getLspServerManager()?.notifyFileChanged(fullFilePath)
```

编辑后清除旧诊断，通知服务器重新分析。

## 5. 初学者最该带走的一句话

> FileEditTool 之所以复杂，不是因为它"替换字符串"，而是因为它必须在"精确匹配、编码检测、防冲突、LSP 通知、安全约束"之间建立一套可靠的编辑管线。

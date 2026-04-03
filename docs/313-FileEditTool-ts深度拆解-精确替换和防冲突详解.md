# FileEditTool.ts 深度拆解：精确替换和防冲突详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileEditTool/FileEditTool.ts`（625 行）

## 2. 为什么这个文件值得深度拆解

因为它是文件编辑的核心，负责：

- 精确字符串替换（old_string → new_string）
- 多次出现处理（replace_all 控制）
- 文件不存在处理（old_string 为空时创建新文件）
- 编码检测（UTF-8 / UTF-16LE）
- 大小限制（1 GiB 上限防止 OOM）
- 防冲突（与 FileWriteTool 相同的"读后修改"检查）
- 密钥保护（阻止写入包含密钥的团队记忆文件）
- UNC 路径安全
- LSP 通知
- 文件历史跟踪
- Git diff 生成

## 3. 核心结构拆解

### 3.1 输入输出 schema

```ts
inputSchema = z.object({
  file_path: z.string(),
  old_string: z.string(),
  new_string: z.string(),
  replace_all: z.boolean().optional()
})

outputSchema = z.object({
  type: z.literal('success'),
  filePath: z.string(),
  old_string: z.string(),
  new_string: z.string(),
  structuredPatch: z.array(hunkSchema()),
  gitDiff: gitDiffSchema().optional()
})
```

### 3.2 文件不存在处理

```ts
// 文件不存在时
if (fileContent === null) {
  // old_string 为空 → 创建新文件
  if (old_string === '') {
    return { result: true }
  }
  // old_string 不为空 → 报错并建议相似路径
}
```

### 3.3 编码检测

```ts
// 通过 BOM 检测 UTF-16LE
const encoding = fileBuffer.length >= 2 && 
  fileBuffer[0] === 0xff && fileBuffer[1] === 0xfe 
  ? 'utf16le' : 'utf8'
```

### 3.4 大小限制

```ts
const MAX_EDIT_FILE_SIZE = 1024 * 1024 * 1024 // 1 GiB
```

## 4. 最值得学的几个设计点

### 4.1 编辑是精确字符串替换

不是行号编辑，不是 diff patch，而是精确的 old_string → new_string 替换。

### 4.2 编码检测是自动的

通过 BOM 自动检测编码。

### 4.3 文件不存在时建议路径

找不到文件时，尝试建议相似路径。

### 4.4 与 FileWriteTool 共享防冲突逻辑

都检查 readFileState 和 mtime。

## 5. 初学者最该带走的一句话

> FileEditTool.ts 的价值在于它展示了"精确替换 + 自动编码检测 + 路径建议 + 共享防冲突"的编辑模式。

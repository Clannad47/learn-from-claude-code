# FileWriteTool.ts 深度拆解：原子写入和防冲突详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileWriteTool/FileWriteTool.ts`（434 行）

## 2. 为什么这个文件值得深度拆解

因为它是文件写入的核心，负责：

- 原子写入
- 防冲突检查（读后修改检测）
- LSP 通知
- 文件历史跟踪
- 团队记忆密钥保护
- UNC 路径安全
- 技能发现

## 3. 核心结构拆解

### 3.1 输入输出 schema

```ts
inputSchema = z.strictObject({
  file_path: z.string(),
  content: z.string()
})

outputSchema = z.object({
  type: z.enum(['create', 'update']),
  filePath: z.string(),
  content: z.string(),
  structuredPatch: z.array(hunkSchema()),
  originalFile: z.string().nullable(),
  gitDiff: gitDiffSchema().optional()
})
```

### 3.2 防冲突检查（validateInput）

```ts
// 1. 检查文件是否被读过
if (!readTimestamp || readTimestamp.isPartialView) {
  return { result: false, message: 'File has not been read yet.' }
}

// 2. 检查文件是否被修改过
if (lastWriteTime > readTimestamp.timestamp) {
  return { result: false, message: 'File has been modified since read.' }
}
```

### 3.3 UNC 路径安全

```ts
// Windows 上 fs.existsSync() 对 UNC 路径会触发 SMB 认证
// 可能泄露凭证，所以跳过检查
if (fullFilePath.startsWith('\\\\') || fullFilePath.startsWith('//')) {
  return { result: true }
}
```

### 3.4 原子写入

```ts
// 创建父目录（在原子操作之外）
await getFsImplementation().mkdir(dir)
// 文件历史备份
await fileHistoryTrackEdit(...)
// 原子写入
await writeTextContent(fullFilePath, content)
```

## 4. 最值得学的几个设计点

### 4.1 写入是原子性的

临时文件 + 重命名保证原子性。

### 4.2 防冲突是时间戳级的

比较读取时间和文件修改时间。

### 4.3 UNC 路径安全是防御性的

跳过可能泄露凭证的操作。

### 4.4 LSP 通知是写入后的

写入后通知 LSP 重新分析。

## 5. 初学者最该带走的一句话

> FileWriteTool.ts 的价值在于它展示了"原子写入 + 时间戳防冲突 + 防御性安全 + 写入后通知"的写入模式。

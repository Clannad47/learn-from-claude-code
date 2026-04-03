# FileWriteTool：写入工具如何做原子写和防冲突

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileWriteTool/FileWriteTool.ts`（434 行）
- `restored-src/src/tools/FileWriteTool/prompt.ts`
- `restored-src/src/tools/FileWriteTool/UI.tsx`

## 2. 为什么这个文件值得学

因为它不是"写个文件就完事"。  
它必须处理：

- **原子写入**：保证写入要么全成功，要么全失败
- **防冲突检查**：写入前检查文件是否被修改
- **LSP 通知**：写入后通知语言服务器
- **文件历史**：跟踪编辑历史用于恢复
- **团队记忆保护**：阻止写入包含密钥的文件
- **UNC 路径安全**：Windows 上防止凭证泄露
- **技能发现**：写入后自动发现相关技能

这意味着 FileWriteTool 是一个**安全的文件写入子系统**。

## 3. 最值得学的架构分层

### 第 1 层：输入输出 schema

```ts
inputSchema = z.strictObject({
  file_path: z.string(),  // 必须是绝对路径
  content: z.string(),
})

outputSchema = z.object({
  type: z.enum(['create', 'update']),
  filePath: z.string(),
  content: z.string(),
  structuredPatch: z.array(hunkSchema()),
  originalFile: z.string().nullable(),
  gitDiff: gitDiffSchema().optional(),
})
```

这说明写入结果不仅确认成功，还返回 diff 和 patch。

### 第 2 层：安全校验

- `checkTeamMemSecrets()`：检查是否包含密钥
- UNC 路径跳过文件系统操作（防止 NTLM 凭证泄露）
- 权限拒绝目录检查

### 第 3 层：防冲突检查（validateInput）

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

这是一种经典的"读-改-写"保护模式。

### 第 4 层：写入执行（call）

1. 发现技能目录（fire-and-forget）
2. 激活条件技能
3. 通知 LSP 诊断追踪器
4. 创建父目录（在原子操作之外）
5. 文件历史备份
6. 原子写入
7. 更新文件历史状态
8. 通知 VSCode（MCP SDK）
9. 记录文件操作分析

### 第 5 层：输出构建

- 计算变更行数
- 生成结构化 patch
- 获取 git diff
- 构建结果对象

## 4. 最值得学的几个设计点

### 4.1 防冲突检查是时间戳级的

不是简单检查文件是否存在，而是比较：
- 读取时的时间戳
- 当前文件的 mtime

如果文件在读取后被修改过，拒绝写入。

### 4.2 原子写入有临界区保护

```ts
// mkdir 在临界区之外
await getFsImplementation().mkdir(dir)

// 文件历史备份在临界区之前（幂等）
await fileHistoryTrackEdit(...)

// 原子写入在临界区内
await writeTextContent(fullFilePath, content)
```

这说明作者清楚哪些操作可以并发，哪些必须串行。

### 4.3 UNC 路径安全是防御性的

Windows 上 `fs.existsSync()` 对 UNC 路径会触发 SMB 认证，可能泄露凭证。所以直接跳过检查，让权限层处理。

### 4.4 技能发现是异步不阻塞的

```ts
addSkillDirectories(newSkillDirs).catch(() => {})
```

技能加载失败不影响写入成功。

### 4.5 LSP 通知是写入前的

```ts
await diagnosticTracker.beforeFileEdited(fullFilePath)
```

在文件被修改前通知 LSP，让它有机会保存旧诊断信息。

## 5. 初学者最该带走的一句话

> FileWriteTool 之所以复杂，不是因为它"写文件"，而是因为它必须在"原子性、一致性、通知链、安全约束"之间建立一套可靠的写入管线。

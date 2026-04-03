# FileReadTool：读取工具如何把多种文件类型统一成一个接口

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileReadTool/FileReadTool.ts`（1183 行）
- `restored-src/src/tools/FileReadTool/prompt.ts`
- `restored-src/src/tools/FileReadTool/UI.tsx`
- `restored-src/src/tools/FileReadTool/imageProcessor.ts`
- `restored-src/src/tools/FileReadTool/limits.ts`

## 2. 为什么这个文件值得学

因为它不是"读个文件返回内容"那么简单。  
它必须同时处理：

- **普通文本文件**：按行读取、offset/limit 分页
- **图片文件**：检测格式、resize、downsample、base64 编码
- **PDF 文件**：页数限制、页面范围解析、内容提取
- **Notebook 文件**：cell 映射、结构化结果
- **二进制文件**：检测并拒绝
- **设备文件**：阻止 `/dev/zero`、`/dev/random` 等危险路径
- **macOS 截图**：处理 thin space (U+202F) 路径差异

这意味着 FileReadTool 已经是一个**多格式文件读取子系统**。

## 3. 最值得学的架构分层

### 第 1 层：输入输出 schema

```ts
inputSchema = z.strictObject({
  file_path: z.string(),
  offset: z.number().int().nonnegative().optional(),
  limit: z.number().int().positive().optional(),
  pages: z.string().optional(), // PDF 专用
})

outputSchema = z.discriminatedUnion('type', [
  z.object({ type: 'text', file: {...} }),
  z.object({ type: 'image', source: Base64ImageSource }),
])
```

这说明读取结果不是单一文本，而是按类型分化的。

### 第 2 层：安全校验

- `BLOCKED_DEVICE_PATHS`：阻止 `/dev/zero`、`/dev/random`、`/dev/stdin` 等
- `/proc/*/fd/0-2`：阻止 Linux fd 别名
- `isBlockedDevicePath()`：路径级检查，不需要 I/O

### 第 3 层：路径解析

- `resolveMacOSScreenshotPath()`：处理 macOS 截图路径的 thin space 差异
- `expandPath()`：展开 `~` 等路径
- `isAutoMemFile()`：检测是否是自动记忆文件

### 第 4 层：权限检查

- `checkReadPermissionForTool()`：文件系统权限
- `matchingRuleForInput()`：规则匹配

### 第 5 层：内容读取

- 普通文本：`readFileInRange()` 按范围读取
- 图片：`maybeResizeAndDownsampleImageBuffer()` + `compressImageBufferWithTokenLimit()`
- PDF：`extractPDFPages()` + `getPDFPageCount()`
- Notebook：`readNotebook()` + `mapNotebookCellsToToolResult()`

### 第 6 层：token 限制

- `MaxFileReadTokenExceededError`：token 超限错误
- `roughTokenCountEstimationForFileType()`：估算 token 数
- `countTokensWithAPI()`：精确计数

### 第 7 层：文件读取监听器

```ts
type FileReadListener = (filePath: string, content: string) => void
const fileReadListeners: FileReadListener[] = []
```

这说明读取操作不是孤立的，其他服务可以订阅读取事件。

## 4. 最值得学的几个设计点

### 4.1 设备文件阻止是路径级的

不需要打开文件就能判断。这避免了打开 `/dev/random` 后永远读不到 EOF 的问题。

### 4.2 macOS 截图路径处理非常务实

macOS 不同版本用不同空格字符（普通空格 vs U+202F thin space）。这个函数先试原路径，不存在时自动替换空格字符再试。

### 4.3 图片处理有 token 限制

不是简单返回原始图片，而是：
1. 检测格式
2. resize 到合理尺寸
3. 压缩到 token 限制内
4. 返回 base64 编码

### 4.4 PDF 有页数限制

- `PDF_MAX_PAGES_PER_READ`：单次最大页数
- `PDF_EXTRACT_SIZE_THRESHOLD`：提取大小阈值
- `PDF_AT_MENTION_INLINE_THRESHOLD`：内联显示阈值

### 4.5 文件读取监听器是可订阅的

```ts
registerFileReadListener(listener) → unsubscribe function
```

这是一种很好的观察者模式实现。

## 5. 初学者最该带走的一句话

> FileReadTool 之所以复杂，不是因为它"读文件"，而是因为它必须在"多种文件格式、安全约束、token 预算、权限系统"之间建立统一的读取接口。

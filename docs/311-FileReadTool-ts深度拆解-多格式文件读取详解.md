# FileReadTool.ts 深度拆解：多格式文件读取详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/FileReadTool/FileReadTool.ts`（1183 行）

## 2. 为什么这个文件值得深度拆解

因为它是文件读取的核心，负责：

- 普通文本文件读取（按行读取、offset/limit 分页）
- 图片文件处理（检测格式、resize、downsample、base64 编码）
- PDF 文件处理（页数限制、页面范围解析、内容提取）
- Notebook 文件读取（cell 映射、结构化结果）
- 二进制文件检测
- 设备文件阻止（/dev/zero、/dev/random 等）
- macOS 截图路径处理（thin space U+202F）
- 文件读取监听器

## 3. 核心结构拆解

### 3.1 输入输出 schema

```ts
inputSchema = z.strictObject({
  file_path: z.string(),
  offset: semanticNumber(z.number().int().nonnegative().optional()),
  limit: semanticNumber(z.number().int().positive().optional()),
  pages: z.string().optional() // PDF 专用
})

outputSchema = z.discriminatedUnion('type', [
  z.object({ type: 'text', file: {...} }),
  z.object({ type: 'image', source: Base64ImageSource })
])
```

### 3.2 设备文件阻止

```ts
const BLOCKED_DEVICE_PATHS = new Set([
  '/dev/zero', '/dev/random', '/dev/urandom', '/dev/full',
  '/dev/stdin', '/dev/tty', '/dev/console',
  '/dev/stdout', '/dev/stderr', '/dev/fd/0', '/dev/fd/1', '/dev/fd/2'
])
```

### 3.3 macOS 截图路径处理

```ts
// macOS 使用不同空格字符（普通空格 vs U+202F thin space）
const THIN_SPACE = String.fromCharCode(8239)
```

### 3.4 文件读取监听器

```ts
type FileReadListener = (filePath: string, content: string) => void
const fileReadListeners: FileReadListener[] = []
```

## 4. 最值得学的几个设计点

### 4.1 读取是多格式统一的

文本、图片、PDF、Notebook 统一接口。

### 4.2 安全是路径级的

设备文件阻止不需要 I/O。

### 4.3 路径处理是平台感知的

macOS 截图路径特殊处理。

### 4.4 监听器是观察者模式

其他服务可以订阅文件读取事件。

## 5. 初学者最该带走的一句话

> FileReadTool.ts 的价值在于它展示了"多格式统一 + 路径级安全 + 平台感知 + 观察者模式"的读取模式。

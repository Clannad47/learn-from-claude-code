# GrepTool.ts 与 GlobTool.ts 深度拆解：搜索工具如何分工

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/GrepTool/GrepTool.ts`
- `restored-src/src/tools/GlobTool/GlobTool.ts`

## 2. 为什么这两个文件值得深度拆解

因为它们展示了搜索系统的两种策略：

- **GlobTool**：按文件名模式搜索（找文件）
- **GrepTool**：按文件内容搜索（找内容）

## 3. GlobTool 核心结构

### 3.1 输入输出 schema

```ts
inputSchema = z.object({
  pattern: z.string(),
  path: z.string().optional()
})

outputSchema = z.object({
  durationMs: z.number(),
  numFiles: z.number(),
  filenames: z.array(z.string()),
  truncated: z.boolean()
})
```

### 3.2 工具元信息

```ts
isConcurrencySafe: true  // 只读，可并发
isReadOnly: true
isSearchOrReadCommand: true
```

### 3.3 执行流程

1. 根据输入决定路径
2. 调底层 glob()
3. 根据限制截断
4. 把路径转成相对路径
5. 返回结构化输出

## 4. GrepTool 核心结构

### 4.1 输入输出 schema

```ts
inputSchema = z.object({
  pattern: z.string(),
  path: z.string().optional(),
  file_pattern: z.string().optional()
})
```

### 4.2 工具元信息

```ts
isConcurrencySafe: true
isReadOnly: true
isSearchOrReadCommand: true
```

### 4.3 执行流程

1. 根据输入决定路径和文件模式
2. 调底层 ripgrep
3. 根据限制截断
4. 返回结构化输出（含匹配行号和内容）

## 5. 最值得学的几个设计点

### 5.1 搜索策略是分离的

Glob 找文件，Grep 找内容，两种策略互补。

### 5.2 工具协议是一致的

两个工具都遵循 buildTool({...}) 协议。

### 5.3 结果格式是不同的

- Glob 返回文件路径列表
- Grep 返回文件路径 + 行号 + 匹配内容

## 6. 初学者最该带走的一句话

> GrepTool 和 GlobTool 的价值在于它们展示了"策略分离 + 协议统一 + 结果差异化"的搜索模式。

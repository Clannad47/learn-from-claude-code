# GrepTool 与 GlobTool：搜索工具如何分工

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/GrepTool/GrepTool.ts`
- `restored-src/src/tools/GrepTool/prompt.ts`
- `restored-src/src/tools/GrepTool/UI.tsx`
- `restored-src/src/tools/GlobTool/GlobTool.ts`（已在 doc 82 中拆解）
- `restored-src/src/tools/GlobTool/prompt.ts`
- `restored-src/src/tools/GlobTool/UI.tsx`

## 2. 为什么这两个工具值得一起看

因为它们展示了搜索系统的两种不同策略：

- **GlobTool**：按文件名模式搜索（找文件）
- **GrepTool**：按文件内容搜索（找内容）

## 3. GlobTool 在做什么（回顾）

### 职责

- 按文件名模式匹配文件
- 支持 glob 语法（`*.ts`、`**/*.tsx`）
- 返回匹配的文件列表

### 特点

- 只读
- 并发安全
- 快速

## 4. GrepTool 在做什么

### 职责

- 按内容模式匹配文件
- 支持正则表达式
- 返回匹配的文件和行号

### 特点

- 只读
- 可能较慢（需要读取文件内容）
- 返回更丰富的结果（内容 + 行号）

## 5. 最值得学的几个设计点

### 5.1 搜索策略分离

Glob 找文件，Grep 找内容。两种策略互补。

### 5.2 工具协议一致

两个工具都遵循 `buildTool({...})` 协议，有相同的元信息结构。

### 5.3 结果格式不同

- Glob 返回文件路径列表
- Grep 返回文件路径 + 行号 + 匹配内容

## 6. 初学者最该带走的一句话

> 搜索系统的最佳实践不是"一个工具做所有事"，而是"按搜索策略分离工具，但遵循统一的工具协议"。

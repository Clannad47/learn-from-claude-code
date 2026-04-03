# `memdir/memoryScan.ts`：为什么记忆系统要先扫描，再召回

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/memoryScan.ts`

一句话：

> 它负责把 memory directory 先扫描成一个轻量级 header 列表，供后续 recall/extract 阶段使用。

## 2. 为什么它要从 `findRelevantMemories.ts` 里拆出来

源码注释直接说了原因：

- 为了避免把 `sideQuery` 和 API client 链拖进来
- 同时打断循环依赖

这点非常值得学，因为它说明：

> 文件拆分不只是为了“代码看起来整洁”，也可能是为了解耦 import graph。

## 3. 这份文件主要做两件事

### 3.1 `scanMemoryFiles(...)`

它会：

- `readdir(memoryDir, { recursive: true })`
- 过滤 `.md`，排除 `MEMORY.md`
- 只读前面少量行拿 frontmatter
- 生成 `MemoryHeader`
- 按 `mtimeMs` 倒序排序
- 截到 `MAX_MEMORY_FILES`

这说明记忆召回并不是先把所有完整文件都读一遍，而是：

> 先做 header 级索引扫描。

### 3.2 `formatMemoryManifest(...)`

它会把这些 headers 格式化成：

- `[type] filename (timestamp): description`

这种 manifest 再交给 recall 选择器去判断。

## 4. 为什么这种设计好

因为它把两件事分开了：

1. **扫描**：便宜、轻量、结构化
2. **召回**：让模型基于 manifest 选少量相关 memory

如果不先做这一步，就很容易：

- 读太多完整文件
- 浪费 token
- 把召回逻辑和文件系统扫描绑死

## 5. 初学者最该带走的一句话

> 做“相关信息召回”时，一个很成熟的模式是：先构建轻量索引，再做选择，而不是一上来就把所有原始内容全塞给模型。

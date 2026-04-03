# `memdir/`：自动记忆不是一个文件，而是一套目录协议

## 1. 为什么 `memdir/` 值得单独开专题

目录：

- `restored-src/src/memdir/`

当前可见文件包括：

- `memdir.ts`
- `findRelevantMemories.ts`
- `memoryScan.ts`
- `memoryTypes.ts`
- `paths.ts`
- `teamMemPaths.ts`
- `teamMemPrompts.ts`

这说明它不是一个零散工具，而是一个小型子系统。

## 2. `memdir.ts` 在做什么

这个文件更像 memory directory 的主规则中心。

它定义了很多关键概念：

- `ENTRYPOINT_NAME = 'MEMORY.md'`
- 入口文件的行数 / 字节上限
- `truncateEntrypointContent(...)`
- `ensureMemoryDirExists(...)`
- `buildMemoryLines(...)`

这说明自动记忆并不是“随便写几个 markdown”，而是有明确协议的：

- 入口文件是什么
- 入口文件能有多大
- 目录何时保证存在
- memory prompt 应该怎么构造

## 3. 为什么 `truncateEntrypointContent(...)` 很值得学

它体现了一个很成熟的现实主义设计：

> MEMORY.md 虽然是入口索引，但不能无限长，否则 prompt 预算会炸。

所以这个函数会：

- 先按行截断
- 再按字节截断
- 最后附加 warning

这说明 prompt 相关设计不是抽象讨论，而是和真正 token / 字节预算绑定的。

## 4. `findRelevantMemories.ts` 在做什么

这个文件更像“召回阶段”。

它会：

- 扫描 memory file headers
- 组织 manifest
- 调 `sideQuery(...)`
- 让模型从候选记忆里选择最相关的少量文件

也就是说，记忆系统不是把所有 memory 都塞进 prompt，而是：

> 先建立 memory 目录协议，再做一次 relevance selection。

## 5. 这说明 `memdir/` 的整体结构是什么

你可以把它理解成 4 层：

1. **目录与入口协议**：`memdir.ts` / `paths.ts`
2. **记忆类型与规范**：`memoryTypes.ts`
3. **扫描与 manifest 生成**：`memoryScan.ts`
4. **相关性召回**：`findRelevantMemories.ts`

这是一套很完整的小系统。

## 6. 为什么它非常值得初学者学习

因为它把一个很抽象的“记忆功能”做成了清晰的工程结构：

- 文件协议
- prompt 协议
- 目录保证
- relevance selection
- telemetry

这说明好的工程不是只会“加一个能力”，而是会把能力拆成可维护的若干层。

## 7. 初学者最该带走的一句话

> 自动记忆真正难的不是“存下来”，而是“存成什么协议、入口怎么控制大小、什么时候召回、召回多少”。

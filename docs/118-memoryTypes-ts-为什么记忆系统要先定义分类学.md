# `memdir/memoryTypes.ts`：为什么记忆系统要先定义分类学

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/memoryTypes.ts`

一句话：

> 它定义了整个 memory system 的类型分类学和写作规则文本。

## 2. 为什么“记忆类型”要单独建文件

因为自动记忆如果没有分类学，很快就会变成杂乱无章的信息堆。

这个文件先把 memory 限定成 4 类：

- `user`
- `feedback`
- `project`
- `reference`

这说明作者不是想“什么都记”，而是先问：

> 到底哪些类型的信息值得长期保存。

## 3. 这份文件最值得学的点

### 3.1 `parseMemoryType(...)`

很小，但很实用。

它允许：

- 老文件没有 `type` 也能继续工作
- 非法类型优雅降级为 `undefined`

这是典型的兼容性思维。

### 3.2 `TYPES_SECTION_COMBINED` / `TYPES_SECTION_INDIVIDUAL`

这不是随便复制的文案，而是在表达：

- combined 模式下 private/team scope 的规则
- individual-only 模式下更简化的规则

也就是说，这个文件不只是类型定义文件，还是“记忆系统 prompt 规则源”。

### 3.3 `WHAT_NOT_TO_SAVE_SECTION`

这个部分非常重要。

它明确说：

- 代码结构、git 历史、项目文件结构这些“可推导信息”不应该写入 memory

这说明 memory 设计不是靠“能存就存”，而是靠：

> 严格区分什么值得长期记忆，什么应该临时从当前项目状态推导。

## 4. 初学者最该带走的一句话

> 做长期记忆系统时，先定义“什么该记、什么不该记”的分类学，比先写存储逻辑更重要。

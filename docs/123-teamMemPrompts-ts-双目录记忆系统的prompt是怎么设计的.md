# `teamMemPrompts.ts`：双目录记忆系统的 prompt 是怎么设计的

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/teamMemPrompts.ts`

一句话：

> 它负责在同时启用 private memory 和 team memory 时，生成“组合型 memory prompt”。

## 2. 为什么这份文件值得学

因为它展示了：

> prompt 不是一段零散文字，而是一个有结构、有范围、有保存规则的系统提示模板。

## 3. `buildCombinedMemoryPrompt(...)` 在做什么

它会把很多规则拼成一段完整 prompt，包括：

- private / team 两个目录位置
- memory scope 说明
- types taxonomy
- what not to save
- how to save
- when to access memories
- trusting recall
- past context 搜索说明

这说明 memory prompt 是一个“行为协议文档”，不是单句提醒。

## 4. 为什么“双目录”会让 prompt 复杂很多

因为此时系统不仅要告诉模型：

- 记忆有哪些类型

还要告诉模型：

- 这条记忆该存 private 还是 team
- 两边各自都有 `MEMORY.md`
- 不要把敏感信息写进 team memory

也就是说，双目录系统不仅增加了路径复杂度，也增加了决策复杂度。

## 5. 初学者最该带走的一句话

> 当一个系统引入多作用域持久化时，prompt 设计也必须同步升级，明确告诉模型“存哪、为什么、哪些绝不能共享”。

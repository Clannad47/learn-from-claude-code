# `schemas / types / constants`：基础层为什么最容易被低估

## 1. 为什么我要专门写这一篇

很多初学者看大型项目时，会优先点：

- 主入口
- 大组件
- 大服务

却会下意识跳过：

- `schemas/`
- `types/`
- `constants/`

但这些目录往往最能暴露一个项目真正的边界设计。

## 2. 当前仓库里这三层分别在做什么

### `schemas/`

当前可见：

- `hooks.ts`

说明 schema 层主要承担“配置/协议校验形状”的职责。

### `types/`

当前可见：

- `command.ts`
- `hooks.ts`
- `ids.ts`
- `logs.ts`
- `permissions.ts`
- `plugin.ts`
- `textInputTypes.ts`

说明这里是“跨模块共享类型词汇表”。

### `constants/`

当前可见：

- prompts
- oauth
- outputStyles
- product
- xml
- toolLimits
- messages
- systemPromptSections
- 等等

说明常量层并不只是放几个 magic string，而是在沉淀系统规则和产品文案。

## 3. 初学者最该带走的一句话

> 大型项目的基础层常常比业务层更稳定，也更能告诉你这个系统真正把哪些概念当成“一等公民”。

# `constants/prompts.ts`：系统提示其实是产品与工程规则的汇编层

## 1. 这是什么文件

文件路径：

- `restored-src/src/constants/prompts.ts`

一句话：

> 这不是普通字符串常量文件，而是 Claude Code 系统提示的装配层。

## 2. 为什么它特别值得学

因为它清楚地展示了：

- 系统提示不是一大段硬编码文本
- 而是一堆按主题分块的规则片段，再动态拼装起来

这意味着 system prompt 在这里已经是：

> 一种“可组合的产品/工程配置结构”。

## 3. 这份文件最值得学的点

### 3.1 分块函数化

例如：

- `getHooksSection()`
- `getSystemRemindersSection()`
- `getLanguageSection()`
- `getOutputStyleSection()`
- `getMcpInstructionsSection()`
- `getSimpleSystemSection()`
- `getSimpleDoingTasksSection()`

这说明作者不是在堆 prompt 字符串，而是在按职责组织 prompt 片段。

### 3.2 prompt 也有边界标记

- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`

这说明 prompt 不只是给模型看的，它还参与缓存策略和系统内部逻辑。

### 3.3 constants 层里也有大量产品策略

比如：

- 输出风格
- hooks 说明
- MCP 指令
- 安全/风险说明
- 模型命名和升级

这说明 constants 并不只是“静态文本仓库”，而是产品规则的汇编层。

## 4. 初学者最该带走的一句话

> 当一个 AI 产品足够复杂时，system prompt 不再是文案，而是产品策略、能力边界和缓存规则的组合结构。

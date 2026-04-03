# buddy/companion.ts 与 buddy/prompt.ts：Buddy 系统如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/buddy/companion.ts`
- `restored-src/src/buddy/prompt.ts`

## 2. 为什么这两个文件值得学

因为它们展示了 Claude Code 的趣味功能——Buddy 系统：

- **Companion**：Buddy 的核心逻辑
- **Prompt**：Buddy 的 prompt 生成

## 3. Companion 在做什么

### 职责

- 管理 Buddy 状态
- 决定 Buddy 何时出现
- 决定 Buddy 的行为

### 实现模式

- 状态机管理
- 事件驱动
- 与 AppState 集成

## 4. Prompt 在做什么

### 职责

- 生成 Buddy 的 prompt
- 根据上下文调整 prompt

### 实现模式

- 模板化
- 上下文感知

## 5. 最值得学的几个设计点

### 5.1 Buddy 是状态机

有明确的状态转换逻辑。

### 5.2 Prompt 是模板化的

使用模板生成，而不是硬编码。

### 5.3 与主系统集成

Buddy 不是独立的，而是与 AppState 和主 UI 集成。

## 6. 初学者最该带走的一句话

> Buddy 系统的价值在于它展示了"状态机 + 模板化 prompt + 主系统集成"的趣味功能实现模式。

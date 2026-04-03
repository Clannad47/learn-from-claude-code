# buddy/companion.ts 深度拆解：Buddy 伴侣核心详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/buddy/companion.ts`

## 2. 为什么这个文件值得深度拆解

因为它是 Buddy 系统的核心逻辑：

- **Buddy 状态管理**：管理 Buddy 的状态
- **Buddy 行为决策**：决定 Buddy 何时出现、做什么
- **Buddy 事件处理**：处理 Buddy 相关事件
- **Buddy 配置**：管理 Buddy 配置

## 3. 核心结构拆解

### 3.1 Buddy 状态

```ts
type BuddyState = {
  isVisible: boolean
  currentAction: BuddyAction
  mood: BuddyMood
  lastInteraction: Date
}
```

### 3.2 行为决策

- 何时显示 Buddy
- 显示什么动作
- 如何响应用户交互

### 3.3 事件处理

- 用户交互事件
- 系统状态事件
- 定时器事件

### 3.4 配置管理

- Buddy 开关
- Buddy 风格
- Buddy 频率

## 4. 最值得学的几个设计点

### 4.1 状态是结构化的

Buddy 状态有明确的结构。

### 4.2 决策是规则驱动的

根据规则决定 Buddy 行为。

### 4.3 事件是分类处理的

不同类型事件有不同处理逻辑。

## 5. 初学者最该带走的一句话

> companion.ts 的价值在于它展示了"结构化状态 + 规则驱动决策 + 分类事件处理"的伴侣模式。

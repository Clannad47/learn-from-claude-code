# buddy/prompt.ts 深度拆解：Buddy Prompt 生成详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/buddy/prompt.ts`

## 2. 为什么这个文件值得深度拆解

因为它负责生成 Buddy 的 prompt：

- **Prompt 模板**：定义 Buddy prompt 模板
- **上下文注入**：注入当前上下文
- **动态生成**：根据状态动态生成
- **缓存优化**：缓存生成的 prompt

## 3. 核心结构拆解

### 3.1 Prompt 模板

```ts
const BUDDY_PROMPT_TEMPLATE = `
You are a helpful buddy...
Current state: {{state}}
User context: {{context}}
`
```

### 3.2 上下文注入

- 当前会话状态
- 用户交互历史
- 系统状态

### 3.3 动态生成

- 根据 Buddy 状态调整
- 根据用户偏好调整
- 根据时间调整

### 3.4 缓存优化

- 缓存模板渲染结果
- 缓存失效策略
- 缓存大小限制

## 4. 最值得学的几个设计点

### 4.1 Prompt 是模板化的

使用模板引擎生成 prompt。

### 4.2 上下文是动态注入的

根据当前状态注入不同上下文。

### 4.3 缓存是必要的

避免重复渲染相同 prompt。

## 5. 初学者最该带走的一句话

> buddy/prompt.ts 的价值在于它展示了"模板化 prompt + 动态上下文注入 + 缓存优化"的 prompt 模式。

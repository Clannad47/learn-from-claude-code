# AskUserQuestionTool.tsx 深度拆解：提问工具如何获取用户反馈

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx`

## 2. 为什么这个文件值得深度拆解

因为它是模型-用户交互的桥接器，负责：

- 问题格式化
- 选项管理
- 用户交互
- 结果返回

## 3. 核心结构拆解

### 3.1 输入 schema

```ts
inputSchema = z.object({
  question: z.string(),
  options: z.array(z.string()).optional()
})
```

### 3.2 输出

- 用户选择
- 自定义输入（如果没有选项）

### 3.3 UI 渲染

- 显示问题
- 显示选项（如果有）
- 等待用户输入

## 4. 最值得学的几个设计点

### 4.1 问题是结构化的

不是纯文本，而是有明确的问题和可选答案。

### 4.2 交互是阻塞式的

模型必须等待用户回答才能继续。

### 4.3 选项是可选的

没有选项时，用户可以自由输入。

## 5. 初学者最该带走的一句话

> AskUserQuestionTool 的价值在于它展示了"结构化问题 + 阻塞式交互 + 可选选项"的提问模式。

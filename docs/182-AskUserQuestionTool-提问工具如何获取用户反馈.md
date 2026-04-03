# AskUserQuestionTool：提问工具如何获取用户反馈

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx`

## 2. 为什么这个文件值得学

因为它不是"弹个对话框"那么简单。  
它必须处理：

- **问题格式化**：把问题展示给用户
- **选项管理**：提供可选答案
- **用户交互**：等待用户选择
- **结果返回**：把用户选择返回给模型

这意味着 AskUserQuestionTool 是一个**模型-用户交互桥接器**。

## 3. 最值得学的架构分层

### 第 1 层：输入 schema

```ts
inputSchema = z.object({
  question: z.string(),
  options: z.array(z.string()).optional(),
})
```

### 第 2 层：UI 渲染

- 显示问题
- 显示选项（如果有）
- 等待用户输入

### 第 3 层：结果返回

- 用户选择
- 自定义输入（如果没有选项）

## 4. 最值得学的几个设计点

### 4.1 问题是结构化的

不是纯文本，而是有明确的问题和可选答案。

### 4.2 交互是阻塞式的

模型必须等待用户回答才能继续。

### 4.3 选项是可选的

没有选项时，用户可以自由输入。

## 5. 初学者最该带走的一句话

> AskUserQuestionTool 的价值在于它把"模型提问"和"用户回答"桥接成一个结构化的交互协议。

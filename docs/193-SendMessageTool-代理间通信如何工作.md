# SendMessageTool：代理间通信如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/SendMessageTool/SendMessageTool.ts`
- `restored-src/src/tools/SendMessageTool/prompt.ts`
- `restored-src/src/tools/SendMessageTool/UI.tsx`
- `restored-src/src/tools/SendMessageTool/constants.ts`

## 2. 为什么这个文件值得学

因为它展示了多代理系统中的通信机制：

- **代理间消息**：一个代理向另一个代理发送消息
- **消息路由**：消息如何被路由到目标代理
- **消息队列**：消息如何被排队和传递

## 3. SendMessageTool 在做什么

### 输入

- 目标代理名称/ID
- 消息内容

### 处理

1. 查找目标代理
2. 验证消息
3. 路由消息
4. 确认传递

### 输出

- 传递状态
- 目标代理响应（如果有）

## 4. 最值得学的几个设计点

### 4.1 消息是结构化的

不是纯文本，而是有明确的目标和内容结构。

### 4.2 路由是基于名称的

通过代理名称/ID 路由消息。

### 4.3 传递是异步的

消息发送后不阻塞发送方。

## 5. 初学者最该带走的一句话

> SendMessageTool 的价值在于它把"代理间通信"抽象成一个结构化的消息路由协议。

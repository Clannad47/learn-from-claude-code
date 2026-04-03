# utils/telemetry/perfettoTracing.ts：Perfetto 追踪如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/telemetry/perfettoTracing.ts`

## 2. 为什么这个文件值得学

因为它展示了 Perfetto 追踪的核心模式：

- **Agent 注册**：注册 Agent 到追踪系统
- **事件记录**：记录追踪事件
- **追踪文件生成**：生成 Perfetto 追踪文件

## 3. 最值得学的几个设计点

### 3.1 Agent 注册是自动的

Agent 启动时自动注册到追踪系统。

### 3.2 事件记录是非阻塞的

追踪事件记录不阻塞主流程。

### 3.3 追踪文件生成是按需的

只在需要时生成追踪文件。

## 4. 初学者最该带走的一句话

> Perfetto 追踪的价值在于它展示了"自动注册 + 非阻塞记录 + 按需生成"的性能追踪模式。

# services/tools/toolOrchestration.ts 深度拆解：工具并发调度详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/tools/toolOrchestration.ts`

## 2. 为什么这个文件值得深度拆解

因为它是工具并发调度的核心，负责：

- 区分哪些工具可以并发，哪些必须串行
- 分区工具调用
- 并发执行安全工具
- 串行执行非安全工具
- 维护 in-progress 工具 ID 集合

## 3. 核心函数拆解

### 3.1 runTools()

总入口：

- 调用 partitionToolCalls() 分批
- 对每一批决定并发或串行
- 维护 in-progress 工具 ID

### 3.2 partitionToolCalls()

分区函数：

- 根据工具名找到 tool
- 用 inputSchema.safeParse() 解析输入
- 调用 tool.isConcurrencySafe()
- 并发安全的归并发批次，不安全的归串行批次
- 判断失败时保守降级为不安全

### 3.3 runToolsConcurrently()

并发执行：

- 标记工具为 in-progress
- 通过 all() 按最大并发数执行
- 收集 contextModifier
- 最后按原顺序应用 modifier

### 3.4 runToolsSerially()

串行执行：

- 一个个执行
- 每个工具执行后立刻更新上下文
- 再执行下一个

## 4. 最值得学的几个设计点

### 4.1 调度是协议驱动的

不是调度层硬编码规则，而是读取工具协议的 isConcurrencySafe。

### 4.2 安全策略是保守的

任何判断失败，都优先降级为不并发。

### 4.3 执行与上下文修改是分离的

并发执行时，没有直接让上下文乱改，而是先收集 modifier，再统一应用。

## 5. 初学者最该带走的一句话

> toolOrchestration.ts 的价值在于它展示了"协议驱动调度 + 保守安全策略 + 执行与上下文分离"的并发调度模式。

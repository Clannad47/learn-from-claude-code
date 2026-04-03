# `toolExecution` 后半段：工具真正执行前还要过多少关

## 1. 我们现在看的是哪里

文件路径：

- `restored-src/src/services/tools/toolExecution.ts`

当前聚焦的是后半段，也就是：

- schema 未发送提示
- zod 输入校验
- validateInput
- speculative classifier
- pre-tool hooks

## 2. 为什么这段很值得学

因为它会打破一个常见误解：

> 模型给出 tool call 以后，工具就马上执行。

实际上不是。

在真正 `call()` 之前，还要依次经过很多关卡。

## 3. 最值得学的几个点

### 3.1 `buildSchemaNotSentHint(...)`

这是一个特别有工程味的设计。

当 deferred tool 的 schema 没被发给模型时，模型很容易把数组/数字/布尔全输成字符串。

这里不是只报一个 parser 错，而是明确告诉模型：

- 先加载 ToolSearch
- 再重试

这说明错误提示本身也在参与 agent 行为引导。

### 3.2 两层输入校验

先：

- `inputSchema.safeParse(...)`

再：

- `tool.validateInput?.(...)`

这说明：

- schema 负责结构级合法性
- validateInput 负责工具特有语义合法性

### 3.3 speculative classifier 提前启动

对 Bash tool 来说，分类器检查会尽早开始，以便和后续流程并行。

这是一种典型的“把慢检查藏在等待窗口里”的优化思路。

### 3.4 pre-tool hooks

在真正执行工具前，还会跑 `runPreToolUseHooks(...)`。  
而且 hook 不只是能发 progress message，还能：

- 返回 permission 结果
- 更新输入
- prevent continuation

这说明 hook 不只是日志钩子，而是执行管线的一部分。

## 4. 初学者最该带走的一句话

> 工具真正执行前的“准备阶段”本身就是一条完整管线：结构校验、语义校验、分类器、hooks、权限和输入修正都会在这里发生。

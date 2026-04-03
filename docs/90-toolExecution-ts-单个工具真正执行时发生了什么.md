# `toolExecution.ts`：单个工具真正执行时发生了什么

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/tools/toolExecution.ts`

如果 `toolOrchestration.ts` 负责“多个工具怎么调度”，那这个文件更像：

> 某一个具体 tool use 被执行时的主线。

## 2. 先说核心结论

这个文件说明一个工具执行并不是“找到函数然后调用”这么简单。

它还涉及：

- tool 查找
- alias 兼容
- MCP 关联信息提取
- abort 处理
- 权限检查
- progress 事件
- telemetry
- 错误分类
- tool_result message 生成

## 3. `runToolUse(...)` 是主要入口

这个函数接收：

- `toolUse`
- `assistantMessage`
- `canUseTool`
- `toolUseContext`

然后开始一条比较完整的执行链。

## 4. 它的执行链大致可以拆成 7 步

## 第 1 步：先找工具

它会先在当前可用工具里找：

- `findToolByName(toolUseContext.options.tools, toolName)`

如果找不到，还会尝试：

- 在 `getAllBaseTools()` 里查 alias

这说明系统不仅考虑当前可见工具，还考虑历史兼容性。

## 第 2 步：提取 MCP 相关附加信息

它会进一步拿到：

- `mcpServerType`
- `mcpServerBaseUrl`

这不是为了执行本身，而更多是为了：

- 日志
- telemetry
- 调试可观测性

## 第 3 步：如果工具不存在，优雅返回错误消息

如果工具找不到，它不会直接 throw 把整个流程炸掉，而是：

- 记录 telemetry
- 生成一个 `tool_result` 风格的错误 user message
- 然后 return

这点很重要，因为系统面对的是“模型产生的工具调用”，而不是总能保证输入完全正确的人类代码。

## 第 4 步：先检查 abort

在真正执行前，它会先看：

- `toolUseContext.abortController.signal.aborted`

如果已经被中断，就：

- 记录取消事件
- 生成 stop/cancel 结果消息
- 返回

这说明 abort 不是执行期间才考虑，而是执行前就要考虑。

## 第 5 步：进入 `streamedCheckPermissionsAndCallTool(...)`

这是一个很值得学习的设计点。

这个函数的目的不是单纯返回最终结果，而是：

- 把进度事件和最终结果统一包装成一个 async iterable

换句话说，它把：

- progress stream
- final result

统一成一条“可流式消费的执行输出”。

## 第 6 步：如果执行中出错，转成 tool_result 风格错误

外层 `try/catch` 并不是简单打印错误，而是把错误转成一条用户消息：

- 内容里包含 `<tool_use_error>...`
- 标记 `is_error: true`
- 带上对应 `tool_use_id`

这说明工具执行层已经在对接“对话消息协议”，而不只是对接普通 JS 异常。

## 第 7 步：大量 telemetry 和分类逻辑贯穿始终

从这个文件前半段就能看出，它非常重视：

- 错误分类
- OTel source 映射
- tool progress 事件
- MCP 相关 metadata
- safe logging

这说明在这种系统里，“可观测性”不是附属品，而是执行链的一部分。

## 5. `streamedCheckPermissionsAndCallTool(...)` 为什么很值得学

它内部用了一个 `Stream<MessageUpdateLazy>()`，把：

- progress callback
- 最终结果数组
- 异常
- 完成信号

都统一进一条异步流。

这是一种很有代表性的工程模式：

> 当一个过程既会产生中间事件，又会产生最终结果时，不要硬塞进一个返回值；直接抽成流。

## 6. 这个文件体现了什么优秀范式

## 6.1 执行链不是“裸调用”，而是多阶段管线

工具执行前后会经过很多环节。

## 6.2 对模型输出要有容错思维

工具不存在、alias、schema 未发、权限拒绝，这些都要考虑。

## 6.3 可观测性内建

日志、事件、telemetry 不是最后补上的。

## 6.4 错误要翻译成系统能消费的消息协议

这点非常像“内部异常 -> 外部协议”的桥接。

## 7. 初学者最该带走的一句话

> 真正成熟的工具执行层，不是“把工具跑起来”，而是把权限、进度、错误、取消、遥测和消息协议一起组织成一条稳定的执行管线。

# `query.ts`：单轮查询循环到底在忙什么

## 1. 这是什么文件

文件路径：

- `restored-src/src/query.ts`

如果 `QueryEngine.submitMessage()` 是“把一次输入正式送上轨道”，那 `query.ts` 更像：

> 这辆列车真正开始跑之后的总调度中心。

## 2. 为什么这个文件会很长

因为单轮查询并不是“调一次模型 API”这么简单。

它还要同时处理：

- memory prefetch
- skill prefetch
- token budget
- microcompact / autocompact / snip
- context collapse
- streaming fallback
- tool use blocks
- stop hooks
- 各种中断与恢复路径

所以你要把它看成：

> 单轮查询状态机

而不是一个普通请求函数。

## 3. 外层 `query(...)` 做了什么

外层 `query(...)` 很短。

它的核心动作是：

1. 建一个 `consumedCommandUuids` 数组
2. `yield* queryLoop(...)`
3. 如果 queryLoop 正常结束，就把对应命令标记为 completed

这说明外层函数更像一个包装器，它把：

- 生命周期收尾
- 命令完成通知

包在 `queryLoop` 外面。

## 4. 真正的主角是 `queryLoop(...)`

从我们当前读取到的片段，可以先把它拆成 8 个阶段来看。

## 阶段 1：建立循环状态

它先把一轮查询需要的可变状态放进 `state`：

- `messages`
- `toolUseContext`
- `autoCompactTracking`
- `maxOutputTokensRecoveryCount`
- `pendingToolUseSummary`
- `turnCount`
- `transition`

这是一种很成熟的写法：

> 不要把跨迭代状态散成很多裸变量，而是集中进一个 state 对象。

## 阶段 2：每轮开始先准备上下文

每次循环迭代开始时，会：

- 从 `state` 解构当前状态
- 触发 skill discovery prefetch
- 发出 `stream_request_start`
- 初始化 queryTracking
- 把 queryTracking 回写进 `toolUseContext`

这说明“每一轮 query”都不是静态的，而是会不断演进上下文。

## 阶段 3：对消息做一系列预处理

这里非常值得学。

在真正发给模型之前，消息会经历很多处理：

- `getMessagesAfterCompactBoundary(...)`
- `applyToolResultBudget(...)`
- snip compact
- microcompact
- context collapse
- autocompact

也就是说，模型看到的消息，不等于 UI 里完整保留的消息。

这点非常关键。

## 阶段 4：构造最终 system prompt 和运行参数

之后会：

- 用 `appendSystemContext(...)` 组装完整 system prompt
- 判断 blocking limit
- 决定是否允许 reactive compact / context collapse 接管

这里体现了一个很重要的事实：

> 查询循环不是只处理消息内容，也要同时处理预算、策略和恢复机制。

## 阶段 5：进入模型 streaming 循环

真正的 API 路径里，会：

- 调 `deps.callModel(...)`
- 把 userContext prepend 进去
- 把 tool 列表传进去
- 带上 model / fastMode / fallbackModel / agents / taskBudget 等运行信息

这说明模型调用是一个很“重”的调用，不是只传 prompt 字符串。

## 阶段 6：处理 streaming fallback

这里有一个非常值得学习的地方：

如果流式过程中发生 fallback，代码会：

- 为之前已经出现的 partial assistant messages 发出 tombstone
- 清空 `assistantMessages`
- 清空 `toolResults`
- 清空 `toolUseBlocks`
- 重建 `StreamingToolExecutor`

这体现了一个非常成熟的恢复设计：

> 出现中途 fallback 时，不要把旧半成品消息和新路径混在一起。

## 阶段 7：工具使用和 follow-up 控制

从片段里已经能看出，它会维护：

- `assistantMessages`
- `toolResults`
- `toolUseBlocks`
- `needsFollowUp`

这说明 query loop 的核心职责之一就是判断：

- 当前轮是不是已经结束
- 还是因为 tool use 还需要继续一轮 follow-up

## 阶段 8：各种恢复与限制机制

这一段尤其体现工程成熟度：

- blocking limit 检查
- max output tokens recovery
- token budget 跟踪
- compaction failure circuit breaker

这说明作者不是只在写“happy path”，而是在写一个可长期运行的系统。

## 5. 这份文件最值得学的范式

## 5.1 单轮状态机思维

不是写一串 if/else，而是围绕“状态怎么推进”来组织逻辑。

## 5.2 查询前预处理层非常丰富

消息在进入模型前，会经过很多策略层改写。

## 5.3 恢复路径和正常路径同等重要

例如：

- streaming fallback
- prompt too long
- compaction failure

## 5.4 UI 视图与 API 输入分离

这是读这个文件时一定要记住的。

## 6. 初学者最该带走的一句话

> `query.ts` 的本质不是“调模型”，而是“在预算、上下文、工具、恢复机制之间持续推进一轮查询状态机”。

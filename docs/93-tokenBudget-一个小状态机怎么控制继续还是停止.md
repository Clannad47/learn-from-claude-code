# `query/tokenBudget.ts`：一个小状态机怎么控制继续还是停止

## 1. 这是什么文件

文件路径：

- `restored-src/src/query/tokenBudget.ts`

这个文件很适合初学者，因为它很小，但很完整。

一句话：

> 它用一个小状态机决定：当前 query 是继续推进，还是该停止了。

## 2. 为什么它值得先于大循环阅读

相比 `query.ts` 那种大体量文件，这里只有一个非常清楚的问题：

- token 已经花到什么程度了？
- 继续还有没有意义？

所以它非常适合用来训练“状态机阅读能力”。

## 3. 这份文件的核心组成很简单

### 3.1 常量

- `COMPLETION_THRESHOLD = 0.9`
- `DIMINISHING_THRESHOLD = 500`

### 3.2 状态对象

- `BudgetTracker`

包含：

- continuationCount
- lastDeltaTokens
- lastGlobalTurnTokens
- startedAt

### 3.3 决策结果

- `ContinueDecision`
- `StopDecision`
- 合成 `TokenBudgetDecision`

### 3.4 核心函数

- `createBudgetTracker()`
- `checkTokenBudget(...)`

## 4. `checkTokenBudget(...)` 是怎么思考的

它不是简单比较“是否超过预算”，而是结合了：

- 当前是不是主线程 agent
- budget 是否有效
- 当前 turn token 占预算比例
- 和上次相比增长了多少 token
- 最近几次 continuation 是否已经收益递减

### 情况 A：不适用预算机制

如果：

- 有 agentId
- budget 为 null
- budget <= 0

那直接返回 stop + null completionEvent。

### 情况 B：还没到 90%，而且不是收益递减

那就：

- continuationCount++
- 更新 tracker
- 返回 `action: 'continue'`
- 给出一个 nudgeMessage

### 情况 C：已经收益递减，或者之前已经继续过几次

那就：

- 返回 `action: 'stop'`
- 带上 completionEvent

这里的 completionEvent 还会记录：

- continuationCount
- pct
- turnTokens
- budget
- 是否收益递减
- durationMs

## 5. 这个文件最值得学的几个点

## 5.1 停止条件不是单一阈值

它不只是“>= 90% 就停”，还会看增量是否已经太小。

这就把“预算控制”变成了“预算 + 收益判断”。

## 5.2 决策结果是显式联合类型

不是返回 `boolean`，而是返回：

- continue with payload
- stop with payload

这让调用方更容易处理。

## 5.3 小状态机特别适合学习

这个文件说明：

> 状态机不一定非要很大。把一个小决策拆清楚，本身就是高级工程能力。

## 6. 初学者最该带走的一句话

> 好的状态机不是“状态很多”，而是“每个状态转换条件都说得清楚”。

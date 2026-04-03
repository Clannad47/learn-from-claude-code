# `collapseHookSummaries.ts`：并行 hook 结果为什么要再汇总一次

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/collapseHookSummaries.ts`

一句话：

> 它把连续、同标签的 stop hook summary 消息再次压缩成一个更高层的汇总消息。

## 2. 为什么需要它

并行工具调用时，每个工具可能都触发同一类 hook summary。  
如果逐条展示，会让 UI 看起来非常碎。

所以这里会把相同 `hookLabel` 的连续 summary 合并成一个。

## 3. 最值得学的点

### 3.1 合并不是简单 count++

它还会合并：

- `hookInfos`
- `hookErrors`
- `preventedContinuation`
- `hasOutput`
- `totalDurationMs`

而且 `totalDurationMs` 用的是 `max(...)`，不是 sum。

这说明作者在想的是：

> 并行 hook 的 wall-clock 体验更接近最大值，而不是总和。

## 4. 初学者最该带走的一句话

> 并行任务的汇总不是简单相加，好的汇总逻辑会考虑“用户真正感受到的总时长和总信息量”是什么。

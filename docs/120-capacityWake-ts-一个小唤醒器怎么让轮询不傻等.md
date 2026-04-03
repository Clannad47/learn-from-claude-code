# `capacityWake.ts`：一个小唤醒器怎么让轮询不傻等

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/capacityWake.ts`

一句话：

> 它是 bridge poll loop 里“到容量上限时睡眠，但有容量立刻唤醒”的小型同步原语。

## 2. 它在解决什么问题

当 poll loop 已经满载时，最简单的做法是：

- sleep 一段时间再检查

但这样会有一个问题：

- 明明某个 session 已经结束、容量释放了
- poll loop 还在傻等 sleep 结束

`createCapacityWake(...)` 解决的就是这个问题。

## 3. 这个设计为什么好

它把两个唤醒来源合并起来了：

1. 外层 abort signal（比如 shutdown）
2. 容量释放 signal（wake）

`signal()` 返回的是一个合并后的 signal，调用方只需要等这一份。

## 4. 为什么它值得学

因为它展示了：

> 不是所有同步/并发问题都要靠重型框架解决，有时一个很小的 AbortController 组合就能把问题讲清楚。

## 5. 初学者最该带走的一句话

> 当等待逻辑有多个提前结束条件时，抽一个小的唤醒原语，比在主循环里反复拼事件监听更清楚。

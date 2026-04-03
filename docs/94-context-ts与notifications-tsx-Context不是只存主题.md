# `context.ts` 与 `context/notifications.tsx`：Context 不是只存主题

## 1. 为什么把这两个文件放一起看

文件路径：

- `restored-src/src/context.ts`
- `restored-src/src/context/notifications.tsx`

它们很适合放在一起，因为它们分别代表了两类“Context 思维”：

1. **非 UI 上下文注入**：`context.ts`
2. **UI 状态协调与通知队列**：`notifications.tsx`

一起看，你会更清楚：

> Context 在大型项目里不是只拿来存 theme 或 locale。

## 2. `context.ts` 在做什么

这个文件主要提供两类上下文：

- `getSystemContext()`
- `getUserContext()`

### `getSystemContext()`

它会收集：

- git status 快照
- cache breaker injection（feature gate 下）

这说明 system context 是“每轮对话之前要注入给模型的系统背景”。

### `getUserContext()`

它会收集：

- CLAUDE.md 相关内容
- 当前日期

这里尤其重要的是：

- 它会根据 bare mode 和环境变量判断是否关闭 CLAUDE.md 自动发现
- 会把内容缓存到 bootstrap/state

这说明 user context 不是一个固定常量，而是“从当前工作区提取出来的上下文材料”。

## 3. `context.ts` 最值得学什么

### 3.1 memoize

`getSystemContext` / `getUserContext` 都是 memoize 过的。

这说明上下文构造是有成本的，不能每次都重新做。

### 3.2 上下文注入和业务逻辑分离

它负责“提供上下文材料”，而不是负责“怎么发给模型”。

## 4. `notifications.tsx` 在做什么

这个文件更偏 UI 协调。

它定义了：

- Notification 类型
- priority
- fold 合并逻辑
- addNotification
- removeNotification
- `getNext(queue)`

### 为什么它比看上去复杂

因为它不是简单 push 一个数组，而是在处理：

- immediate 优先级
- timeout
- 队列调度
- 当前通知和排队通知的关系
- invalidates
- fold（相同 key 的归并）

也就是说，它其实是一个小型通知调度器。

## 5. 这两个文件一起看，能学到什么

### `context.ts` 教你：

- Context 可以是“对话前注入给模型的上下文材料”

### `notifications.tsx` 教你：

- Context / hook 也可以是“对 UI 队列行为的协调器”

这两种都是 Context 思维，但一个偏非 UI 注入，一个偏 UI 调度。

## 6. 最值得学的范式

### 6.1 上下文构造和上下文消费分离

### 6.2 UI 队列不要只用数组思维

通知系统真正难的是：

- 优先级
- 去重
- 合并
- 失效
- 定时清除

### 6.3 hook + state store 可以承载调度逻辑

这不只是“显示一个 toast”那么简单。

## 7. 初学者最该带走的一句话

> Context 真正的价值不是“方便全局拿值”，而是把跨层共享信息和协调逻辑放进一个清晰边界里。

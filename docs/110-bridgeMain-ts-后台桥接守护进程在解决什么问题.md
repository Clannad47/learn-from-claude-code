# `bridge/bridgeMain.ts`：后台桥接守护进程在解决什么问题

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/bridgeMain.ts`

如果说 `replBridge.ts` 更像“桥接核心 runtime”，那 `bridgeMain.ts` 更像：

> 真正负责长期跑 bridge 后台循环的守护层。

## 2. 这份文件一眼能看出的信号

从导入就能看出，它关注的是：

- datadog / analytics shutdown
- session spawn / worktree
- poll interval/backoff
- token refresh scheduler
- session runner
- logger UI

也就是说，它解决的问题不是“某次桥接请求”，而是：

> 多 session、长时间运行、可能出错、需要恢复的 bridge 后台循环。

## 3. `runBridgeLoop(...)` 是最关键的入口

这个函数一开始就建立了很多长期状态：

- `activeSessions`
- `sessionStartTimes`
- `sessionWorkIds`
- `sessionIngressTokens`
- `completedWorkIds`
- `sessionWorktrees`
- `titledSessions`
- `capacityWake`

这说明 bridgeMain 不是在做一次性任务，而是在维护一个长时间运行的多 session 容器。

## 4. 为什么这个文件值得学

因为它展示了大型后台守护逻辑最核心的几件事：

### 4.1 backoff 不是可选项

它专门定义了：

- `DEFAULT_BACKOFF`
- 连接错误与一般错误的不同退避策略

说明作者非常清楚：

> 和远端服务打交道时，失败不是例外，是常态的一部分。

### 4.2 会话集合要显式维护

activeSessions / timers / worktrees / tokens 全都用 Map/Set 维护。

这说明多 session runtime 的核心其实就是“状态容器管理”。

### 4.3 token refresh 也要内建

它显式调度 token refresh，甚至区分 v1 / v2 session 的不同刷新路径。

这说明权限/认证不是外围功能，而是后台 runtime 的一部分。

### 4.4 cleanup 也要被长期跟踪

它有 `pendingCleanups` 这种集合，专门跟踪清理 Promise。

这说明成熟后台系统不是只会 spawn，也会认真对待 shutdown。

## 5. 初学者最该带走的一句话

> 后台守护进程最难的不是“跑起来”，而是长期维持多会话、一致性、重试、令牌刷新和收尾清理这些现实复杂度。

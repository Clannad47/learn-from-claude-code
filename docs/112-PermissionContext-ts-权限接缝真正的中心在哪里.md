# `PermissionContext.ts`：权限接缝真正的中心在哪里

## 1. 这是什么文件

文件路径：

- `restored-src/src/hooks/toolPermission/PermissionContext.ts`

一句话：

> 它是权限 ask 流程里的核心上下文与辅助操作中心。

## 2. 为什么它比 handler 还重要

`interactiveHandler.ts`、`coordinatorHandler.ts` 这些 handler 看起来像主角。  
但真正把共享能力集中起来的，其实是 `PermissionContext.ts`。

因为权限处理器们都要依赖它提供的：

- logDecision
- logCancelled
- persistPermissions
- cancelAndAbort
- runHooks
- buildAllow / buildDeny
- handleUserAllow / handleHookAllow

也就是说，它是权限 ask 链上的“共享操作平台”。

## 3. 这份文件最值得学的点

### 3.1 `createResolveOnce(...)`

这是一个很漂亮的小工具。

权限流里会同时发生很多异步竞争：

- 用户点击允许/拒绝
- hook 自动允许/拒绝
- classifier 自动允许
- remote bridge 返回结果

所以必须保证：

> 这条权限决策只被 resolve 一次。

这就是 `createResolveOnce` 的价值。

### 3.2 `createPermissionContext(...)`

这个工厂把权限 ask 流里所有共享操作集中起来，避免 handler 们各自实现一套。

### 3.3 `runHooks(...)`

这里说明 hook 不是外围附属逻辑，而是权限链里的第一等参与者。

### 3.4 `cancelAndAbort(...)`

这一步不仅决定消息文本，还会根据是否子代理、是否真正 abort，选择不同拒绝语义。

说明权限拒绝不是一个简单字符串，而是和整个代理系统语义耦合的。

## 4. 初学者最该带走的一句话

> 当多个权限处理器共享同一批复杂操作时，最好的办法不是复制逻辑，而是先建立一个权限上下文对象，把公共动作集中收口。

# `useCanUseTool.tsx`：权限系统为什么要有专门接缝层

## 1. 这是什么文件

文件路径：

- `restored-src/src/hooks/useCanUseTool.tsx`

一句话：

> 它是“工具想执行”与“系统是否允许执行”之间的专门接缝层。

## 2. 为什么这层非常关键

如果没有这层，工具执行就会直接面对很多混在一起的复杂问题：

- 配置允许还是拒绝
- 自动分类器是否放行
- 协调器 / swarm worker 该怎么处理
- 是否要弹交互权限对话框
- 用户中断怎么办
- 决策怎么记录 telemetry

而 `useCanUseTool.tsx` 就是把这些复杂度集中起来的地方。

## 3. 这份文件的总体结构

它导出的核心是一个 hook：

- `useCanUseTool(...)`

返回一个函数类型：

- `CanUseToolFn`

也就是说，它本质上是在构造“权限决策函数”。

## 4. 这个 hook 里最值得学的几个分支

## 4.1 先创建权限上下文

它会通过：

- `createPermissionContext(...)`
- `createPermissionQueueOps(...)`

把当前 tool、input、toolUseContext、assistantMessage、toolUseID 等统一打包进权限上下文。

这说明权限系统不是随便传几个参数，而是也有自己的上下文对象。

## 4.2 先跑 `hasPermissionsToUseTool(...)`

如果外部没有强制决策，就会走统一权限判断。

这一步的返回结果可能是：

- `allow`
- `deny`
- `ask`

## 4.3 如果直接 `allow`

那它会：

- 记录分类器 approval（某些 feature 下）
- 记录决策日志
- 返回 buildAllow 结果

这说明“allow”也不是只返回 true，而是还要带上附加信息与日志。

## 4.4 如果 `deny`

那它会：

- 记录 reject 决策
- 某些 auto-mode classifier 分支下，还会记录 autoModeDenial
- 甚至立即发一个通知提示用户

这说明 deny 不是静默失败，而是用户体验和分析链路的一部分。

## 4.5 如果 `ask`

这里最复杂，也最值得学。

它会依次尝试：

- coordinator 权限处理
- swarm worker 权限处理
- bash classifier 的 speculative fast path
- 最后才进入 interactive permission handler

这说明权限系统不是一条固定路径，而是：

> 多种运行模式共享同一入口，但按上下文走不同处理链。

## 5. 为什么它是 hook 而不是普通 util

因为它需要接 React / UI 世界：

- `setToolUseConfirmQueue`
- `setToolPermissionContext`
- 通知系统
- 交互式权限确认组件

所以这不是纯底层判断，而是“权限逻辑接进交互系统”的地方。

## 6. 这个文件最值得学的范式

### 6.1 单一接缝层承接多种权限路径

### 6.2 权限决策不是布尔值，而是结构化结果

### 6.3 不同运行模式共用入口，内部再分派

### 6.4 权限系统与通知、UI、telemetry、分类器联动

## 7. 初学者最该带走的一句话

> 在大型代理系统里，权限检查不是一个 `if`，而是一条横跨配置、分类器、交互对话框和运行模式的专门决策管线。

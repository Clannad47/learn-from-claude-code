# `bridge/initReplBridge.ts`：桥接入口为什么要和纯核心分离

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/initReplBridge.ts`

源码开头的注释已经把它的定位说得很清楚：

> 这是 REPL 专用的 bridge 初始化包装层。

## 2. 为什么它要单独拆出来

注释里给了一个非常好的原因：

- 如果把它和 `replBridge.ts`、`sessionStorage`、`commands.ts` 等都绑在一起
- 会把整个 slash command + React 组件树都拉进来
- 导致 SDK bundle 膨胀

这说明它的拆分不是随意的，而是为了解决：

> bundling / import graph / 依赖膨胀 问题。

## 3. 这份文件在做什么

它主要负责那些“必须依赖 bootstrap state 或 REPL 语境”的部分，例如：

- 读取 `getOriginalCwd()`、`getSessionId()`
- 检查 bridge 是否启用
- 检查 OAuth
- 检查组织 policy
- 生成会话标题
- 处理 initial messages
- 最后调用真正的 `initBridgeCore(...)`

也就是说：

- 纯核心不该知道 REPL 的具体环境
- 这些 REPL-specific 事情就由 `initReplBridge.ts` 来处理

## 4. 这份文件最值得学的地方

## 4.1 “包装层”本身就是一种重要结构

大型项目里不是所有文件都直接做底层实现。

有些文件的价值就在于：

- 读取特定环境状态
- 做前置条件检查
- 把结果喂给更纯的核心层

这就是 wrapper / adapter 层。

## 4.2 依赖图控制也是架构工作

初学者很容易忽视这一点。

但这个文件明确告诉你：

> 代码拆分不只是为了“读起来舒服”，也为了控制 import 体积和 bundle 成本。

## 4.3 桥接初始化前的前置条件很多

它依次检查：

- bridge feature gate
- OAuth 是否存在
- policy 是否允许
- token 是否过期且能否刷新

这说明真正的 bridge 启动不是直接连，而是一条受策略约束的初始化链。

## 5. 初学者最该带走的一句话

> 当一个核心模块需要保持纯净时，最好的办法往往不是让它什么都知道，而是在外面套一层专门读取环境和做前置检查的包装层。

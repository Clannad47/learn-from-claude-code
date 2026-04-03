# `interactiveHandler` 与 `coordinatorHandler`：同一个 ask，为什么要走不同处理链

## 1. 我们看的是哪两个文件

文件路径：

- `restored-src/src/hooks/toolPermission/handlers/interactiveHandler.ts`
- `restored-src/src/hooks/toolPermission/handlers/coordinatorHandler.ts`

这两个文件放一起看，特别能看出 Claude Code 的权限系统不是单一路径，而是按运行模式分流的。

## 2. `coordinatorHandler.ts` 在做什么

这个文件非常短。

它的策略很清楚：

1. 先跑 hook
2. 再跑 classifier
3. 如果都没解决，再返回 `null`，交给后面走交互对话框

也就是说它更像：

> 一个“自动化检查优先”的前置处理器。

## 3. `interactiveHandler.ts` 在做什么

这个文件就复杂得多，因为它真正承接了：

- 本地权限对话框
- bridge permission response
- channel permission relay
- user allow/reject/abort
- recheckPermission
- classifier indicator / queue item / checkmark transition

这说明 interactive handler 处理的是“真正的用户交互态 ask”。

## 4. 为什么同一个 `ask` 要分两条链

因为不同模式下面临的问题不一样：

### coordinator 路径

更偏自动化 worker 场景，优先尝试自动解决，不急着弹人类对话框。

### interactive 路径

更偏主线程 / 用户可见交互，必须处理：

- UI queue
- 用户点击
- bridge/频道回包
- 交互取消

所以两条链分开是合理的。

## 5. 这组文件最值得学的范式

### 5.1 同一语义，不同运行模式走不同 handler

### 5.2 自动化优先与用户交互优先的策略分层

### 5.3 复杂竞争路径必须靠 resolve-once 防抖

## 6. 初学者最该带走的一句话

> 一个成熟系统里，“同一个 ask”并不意味着“同一套处理流程”；不同运行模式应该有不同的权限分发链。

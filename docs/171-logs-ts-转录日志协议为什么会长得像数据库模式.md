# `types/logs.ts`：转录日志协议为什么会长得像数据库模式

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/logs.ts`

一句话：

> 它定义了会话日志/转录系统的共享协议：序列化消息、session 元数据、摘要、标题、tag、worktree、content replacement、attribution、collapse commit 等。

## 2. 为什么这份文件特别值得学

因为它说明 transcript 不只是“把消息写盘”。  
它其实在承载：

- resume
- sidechain / agent session
- PR link
- custom title / ai title
- file history snapshot
- attribution snapshot
- context collapse state
- worktree resume state

这已经很像一套“轻量数据库模式”。

## 3. 最值得学的点

### `SerializedMessage`

说明消息写入 transcript 时会附带很多环境信息：

- cwd
- userType
- sessionId
- version
- gitBranch
- slug

### `LogOption`

这不是“日志文件路径”那么简单，而是一个完整的 session 索引对象。

### 各种 `*Message` / `*Entry`

例如：

- `CustomTitleMessage`
- `AiTitleMessage`
- `PRLinkMessage`
- `WorktreeStateEntry`
- `ContentReplacementEntry`
- `ContextCollapseCommitEntry`

这说明 transcript 是一种 append-only 事件流，不只是普通消息数组。

## 4. 初学者最该带走的一句话

> 一旦一个日志系统开始承担恢复、搜索、恢复工作区、恢复内容替换这些职责，它就已经更像“事件存储协议”而不是普通日志。

# `server/types.ts`：direct connect 服务端的最小协议面

## 1. 这是什么文件

文件路径：

- `restored-src/src/server/types.ts`

一句话：

> 它定义了 direct connect server 这一小层需要共享的最小协议和状态类型。

## 2. 为什么这种小文件很重要

因为它把 server 这层最关键的几个概念集中到一起：

- 连接响应 schema
- server config
- session state
- session info
- session index

这会让 server 相关逻辑不需要重复猜测这些结构长什么样。

## 3. 最值得学的点

### `connectResponseSchema`

即使只是一个很小的 connect 返回结构，也通过 `lazySchema + z.object(...)` 定义。

### `SessionState`

把会话状态限定成：

- starting
- running
- detached
- stopping
- stopped

这说明服务端 session 生命周期被显式建模了。

### `SessionIndexEntry`

它体现了一个很重要的现实问题：

> 服务端 session 需要在重启后恢复索引，因此不能只靠内存。

## 4. 初学者最该带走的一句话

> 小型服务端子系统也应该先把“连接响应、配置、生命周期、持久索引”这些协议面钉清楚。

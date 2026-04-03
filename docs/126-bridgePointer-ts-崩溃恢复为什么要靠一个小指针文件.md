# `bridgePointer.ts`：崩溃恢复为什么要靠一个小指针文件

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/bridgePointer.ts`

一句话：

> 它通过一个小小的 `bridge-pointer.json` 文件，为 remote control 提供崩溃恢复线索。

## 2. 为什么这个文件特别值得学

因为它展示了很典型的 crash recovery 设计：

- 运行时写一份很小的“恢复指针”
- 干净退出时清理它
- 异常退出时保留下来
- 下次启动时尝试恢复

这是一种很常见、很实用的系统设计手法。

## 3. 这份文件最值得学的点

### 3.1 `BridgePointerSchema`

即使只是小恢复文件，也先用 schema 校验。

### 3.2 `writeBridgePointer(...)`

它是 best-effort：失败只记日志，不让恢复文件本身变成新的 crash source。

### 3.3 `readBridgePointer(...)`

这里非常成熟：

- 读文件
- 校验 schema
- 看 mtime 是否过 TTL
- stale/invalid 都会自动清掉

这说明恢复文件不是“只要存在就信”，而是：

> 必须同时满足格式正确 + 足够新鲜。

### 3.4 `readBridgePointerAcrossWorktrees(...)`

这一步更高级：

- 不只看当前目录
- 还会 fanout 到 worktree 兄弟目录
- 选 freshest pointer

这说明恢复设计还考虑了多 worktree 现实场景。

## 4. 初学者最该带走的一句话

> 崩溃恢复不一定需要重型数据库；有时一个小而受控的指针文件，加上 TTL 和 schema 校验，就足够把体验拉高很多。

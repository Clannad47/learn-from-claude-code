# `collapseBackgroundBashNotifications` 与 `collapseTeammateShutdowns`：小折叠器为什么很有价值

## 1. 我们看的是哪两个文件

文件路径：

- `restored-src/src/utils/collapseBackgroundBashNotifications.ts`
- `restored-src/src/utils/collapseTeammateShutdowns.ts`

这两个文件都很小，但特别能体现这个项目的一种工程气质：

> 不把所有 UI 压缩逻辑塞进一个大文件，而是拆成很多小而专注的折叠器。

## 2. 它们各自解决什么问题

### `collapseBackgroundBashNotifications.ts`

把连续成功完成的 background bash 通知压成：

- `N background commands completed`

### `collapseTeammateShutdowns.ts`

把连续的 teammate shutdown attachment 压成：

- `teammate_shutdown_batch`

## 3. 为什么这类小文件很值得学

因为它们都在表达同一个思想：

- 原始事件流对机器有意义
- 但对人太碎

所以作者用多个小折叠器，把不同类型的“重复碎事件”分别压缩。  
这样做比一个超级 `collapseAllTheThings(...)` 更清楚，也更容易维护。

## 4. 初学者最该带走的一句话

> 当界面压缩规则按事件种类天然分裂时，多个小折叠器通常比一个大而全的总折叠器更容易长期维护。

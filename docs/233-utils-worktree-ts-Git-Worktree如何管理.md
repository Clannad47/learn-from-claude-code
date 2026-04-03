# utils/worktree.ts：Git Worktree 如何管理

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/worktree.ts`

## 2. 为什么这个文件值得学

因为它展示了 Git Worktree 的管理：

- **Worktree 创建**：为 agent 创建隔离的 worktree
- **Worktree 检查**：检查 worktree 是否有变更
- **Worktree 清理**：清理不再需要的 worktree

## 3. 最值得学的几个设计点

### 3.1 Worktree 创建是隔离的

每个 agent 有自己独立的 worktree。

### 3.2 变更检查是高效的

通过 git 命令检查变更状态。

### 3.3 清理是安全的

只在确认不需要时才清理。

## 4. 初学者最该带走的一句话

> Git Worktree 管理的价值在于它展示了"隔离创建 + 高效检查 + 安全清理"的 worktree 模式。

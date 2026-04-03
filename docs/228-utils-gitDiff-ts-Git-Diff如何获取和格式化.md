# utils/gitDiff.ts：Git Diff 如何获取和格式化

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/gitDiff.ts`

## 2. 为什么这个文件值得学

因为它展示了 Git Diff 的获取和格式化：

- **单文件 Diff**：获取单个文件的 git diff
- **工具使用 Diff**：获取工具使用的 diff
- **Diff 格式化**：格式化 diff 用于显示

## 3. 最值得学的几个设计点

### 3.1 Diff 获取是封装的

通过 git 命令获取 diff，有统一的封装。

### 3.2 Diff 格式化是结构化的

返回结构化的 diff 信息，包含 hunk 等。

### 3.3 Diff 是按需获取的

不是每次编辑都获取，而是按需获取。

## 4. 初学者最该带走的一句话

> Git Diff 工具的价值在于它展示了"封装获取 + 结构化格式化 + 按需获取"的 diff 处理模式。

# utils/undercover.ts：Undercover 模式如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/undercover.ts`

## 2. 为什么这个文件值得学

因为它展示了 Claude Code 的特殊模式——Undercover 模式：

- **模式检测**：检测是否处于 undercover 模式
- **指令生成**：生成 undercover 模式的指令
- **保护机制**：保护内部代号不被泄露

## 3. 最值得学的几个设计点

### 3.1 模式检测是环境变量的

通过环境变量判断是否处于 undercover 模式。

### 3.2 指令生成是条件性的

只在特定条件下生成 undercover 指令。

### 3.3 保护机制是防御性的

即使其他部分失败，保护机制仍然生效。

## 4. 初学者最该带走的一句话

> Undercover 模式的价值在于它展示了"环境变量检测 + 条件指令 + 防御保护"的特殊模式实现。

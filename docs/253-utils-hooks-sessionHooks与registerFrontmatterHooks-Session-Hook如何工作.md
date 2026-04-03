# utils/hooks/sessionHooks.ts 与 registerFrontmatterHooks.ts：Session Hook 如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/hooks/sessionHooks.ts`
- `restored-src/src/utils/hooks/registerFrontmatterHooks.ts`

## 2. 为什么这两个文件值得学

因为它们展示了 Hook 系统的核心模式：

- **Session Hooks**：会话级 Hook 管理
- **Frontmatter Hooks**：从 frontmatter 注册的 Hook
- **Hook 执行**：执行 Hook 并处理结果

## 3. 最值得学的几个设计点

### 3.1 Session Hooks 是生命周期感知的

在会话的不同阶段执行不同的 Hook。

### 3.2 Frontmatter Hooks 是声明式的

从文件 frontmatter 中声明式地注册 Hook。

### 3.3 Hook 执行是结果感知的

执行后处理结果，可能影响后续流程。

## 4. 初学者最该带走的一句话

> Session Hook 的价值在于它展示了"生命周期感知 + 声明式注册 + 结果感知执行"的 Hook 模式。

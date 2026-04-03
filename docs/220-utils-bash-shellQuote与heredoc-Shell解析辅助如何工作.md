# utils/bash/shellQuote.ts 与 utils/bash/heredoc.ts：Shell 解析辅助如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/bash/shellQuote.ts`
- `restored-src/src/utils/bash/heredoc.ts`

## 2. 为什么这两个文件值得学

因为它们展示了 Shell 命令解析的辅助层：

- **ShellQuote**：解析 shell 引号和转义
- **Heredoc**：解析 heredoc 语法

## 3. 最值得学的几个设计点

### 3.1 ShellQuote 解析是状态机的

跟踪引号状态、转义状态。

### 3.2 Heredoc 解析是上下文感知的

识别 heredoc 标记、内容边界。

### 3.3 解析结果是结构化的

返回结构化的解析结果，供上层使用。

## 4. 初学者最该带走的一句话

> Shell 解析辅助的价值在于它们展示了"状态机解析 + 上下文感知 + 结构化结果"的解析模式。

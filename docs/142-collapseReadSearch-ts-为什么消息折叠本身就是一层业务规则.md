# `collapseReadSearch.ts`：为什么消息折叠本身就是一层业务规则

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/collapseReadSearch.ts`

一句话：

> 它不是简单“把几条消息合并一下”，而是在把搜索/读取/内存写入/REPL 包装等多种工具消息折叠成更贴近用户认知的摘要结构。

## 2. 为什么它值得学

因为它说明 UI 展示层并不是机械渲染原始消息，而是还要做一层：

> 认知压缩

用户并不想看到几十条连续的 Grep/Glob/Read/REPL 包装消息逐条刷屏。  
这个文件就在决定：

- 哪些工具算一类
- 哪些可以折叠
- 哪些 silent absorb
- 哪些 memory write 也算同类摘要

## 3. 最值得学的点

### `SearchOrReadResult`

这里把消息折叠判断建模得很细：

- `isSearch`
- `isRead`
- `isList`
- `isREPL`
- `isMemoryWrite`
- `isAbsorbedSilently`
- `isBash`

这说明折叠逻辑不是简单布尔值，而是一套有语义的分类系统。

### `getToolSearchOrReadInfo(...)`

这是整份文件的核心判断入口。  
它既考虑工具协议里的 `isSearchOrReadCommand`，也考虑：

- REPL primitive fallback
- memory write/edit
- Snip / ToolSearch 这类 silent absorb 元操作
- fullscreen 下的 bash 汇总

这就是非常典型的“UI 规则层”。

## 4. 初学者最该带走的一句话

> 面向用户的消息流几乎从来不是原始事件流；中间往往要经过一层规则化折叠，才能变成可读、可感知的界面摘要。

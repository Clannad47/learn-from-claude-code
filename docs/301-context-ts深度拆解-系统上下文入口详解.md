# context.ts 深度拆解：系统上下文入口详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/context.ts`

## 2. 为什么这个文件值得深度拆解

因为它是系统上下文的入口，负责：

- 获取系统上下文
- 获取用户上下文
- 为系统提示提供背景信息

## 3. 核心函数拆解

### 3.1 getSystemContext()

获取系统上下文：

- git status 快照
- cache breaker injection（feature gate 下）
- memoize 缓存结果

### 3.2 getUserContext()

获取用户上下文：

- CLAUDE.md 相关内容
- 当前日期
- bare mode 和环境变量判断
- 内容缓存到 bootstrap/state

## 4. 最值得学的几个设计点

### 4.1 上下文构造是 memoize 的

避免重复构造，缓存结果。

### 4.2 上下文注入和业务逻辑分离

只负责提供上下文，不负责如何使用。

### 4.3 上下文是有条件的

根据模式和环境变量决定是否包含某些内容。

## 5. 初学者最该带走的一句话

> context.ts 的价值在于它展示了"memoize 缓存 + 分离注入 + 条件包含"的上下文模式。

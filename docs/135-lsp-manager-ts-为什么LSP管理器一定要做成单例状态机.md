# `services/lsp/manager.ts`：为什么 LSP 管理器一定要做成单例状态机

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/lsp/manager.ts`

一句话：

> 它是 LSP server manager 的单例包装层，负责初始化状态、等待、重初始化和关闭。

## 2. 为什么这个文件特别值得学

因为它展示了一个很典型的“管理器外壳”模式：

- 真正的 manager 实现在别处
- 这里负责把它变成全局安全可用的单例生命周期

## 3. 这个文件的核心结构

### 模块级状态

- `lspManagerInstance`
- `initializationState`
- `initializationError`
- `initializationGeneration`
- `initializationPromise`

这已经说明作者在把它当成状态机来看：

- not-started
- pending
- success
- failed

### 为什么 `generation` 很重要

它用来避免旧初始化 Promise 在新一轮重初始化之后反向污染状态。

这是一个很成熟的并发防护技巧。

## 4. 为什么 LSP 要这样设计

因为 LSP 初始化不是 instant 的，而且可能失败、重试、插件刷新后重建。

如果没有这样一层单例状态机，你就很容易遇到：

- 重复初始化
- 初始化尚未完成就被使用
- 旧 Promise 覆盖新状态
- shutdown 之后状态没清干净

## 5. 初学者最该带走的一句话

> 对于“全局唯一、异步初始化、可失败、可重建”的服务，单例状态机外壳几乎是最自然的工程写法。

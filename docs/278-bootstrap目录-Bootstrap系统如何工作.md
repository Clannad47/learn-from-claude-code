# bootstrap/ 目录：Bootstrap 系统如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/bootstrap/state.ts`

## 2. 为什么这个目录值得学

因为它展示了 Bootstrap 系统的核心模式：

- **全局状态**：进程级全局状态管理
- **状态初始化**：统一的状态初始化
- **状态访问**：统一的 getter/setter 接口

## 3. 最值得学的几个设计点

### 3.1 全局状态是谨慎的

源码明确警告"DO NOT ADD MORE STATE HERE"。

### 3.2 状态初始化是唯一的

`getInitialState()` 是唯一的初始化入口。

### 3.3 状态访问是显式的

通过显式的 getter/setter 函数访问状态。

## 4. 初学者最该带走的一句话

> Bootstrap 系统的价值在于它展示了"谨慎全局状态 + 唯一初始化 + 显式访问"的启动模式。

# `replBridgeHandle.ts`：为什么有时全局句柄是合理的

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/replBridgeHandle.ts`

一句话：

> 它维护了当前进程里活动 REPL bridge handle 的全局指针。

## 2. 为什么这不是坏味道

很多初学者一看到“全局 handle”就会本能排斥。  
但这里其实很合理，因为：

- 一个进程本来就只允许一个活动 REPL bridge
- 还有很多调用点在 React 树外
- 它们仍然需要访问当前 bridge handle

所以这里不是随意全局变量，而是：

> one-bridge-per-process 场景下的全局门面。

## 3. 初学者最该带走的一句话

> 全局状态不一定都是坏的；关键要看它是不是在表达一个真实存在的“进程级唯一资源”。

# `bridgePermissionCallbacks.ts`：为什么权限桥接也要先定义最小协议

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/bridgePermissionCallbacks.ts`

一句话：

> 它定义了 bridge 权限交互最小需要的请求、响应和订阅接口。

## 2. 为什么这类小文件值得学

因为它体现了非常清楚的接口设计意识：

- `sendRequest(...)`
- `sendResponse(...)`
- `cancelRequest(...)`
- `onResponse(...)`

也就是说，bridge 权限交互不是随便传几个对象，而是先建立了一套很稳定的最小协议面。

## 3. 初学者最该带走的一句话

> 当一个交互流程跨越本地 UI 和远端系统时，先把“最小回调协议”定义清楚，通常能让后面的复杂逻辑干净很多。

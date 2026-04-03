# `replBridgeTransport.ts`：传输抽象为什么能把 v1 和 v2 隔离开

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/replBridgeTransport.ts`

一句话：

> 它把 bridge 的两套传输实现（v1 / v2）隔离在统一接口后面。

## 2. 这份文件最重要的结构是什么

答案是：

- `ReplBridgeTransport`

这个类型定义了 bridge 主核心真正依赖的最小传输表面，例如：

- `write`
- `writeBatch`
- `close`
- `isConnectedStatus`
- `setOnData`
- `setOnClose`
- `connect`
- `getLastSequenceNum`
- `reportState`
- `flush`

这意味着：

> bridge 核心不需要知道底层到底是 HybridTransport，还是 SSETransport + CCRClient。

## 3. 为什么这特别值得学

因为它展示了“统一抽象面”的真正价值。

### `createV1ReplTransport(...)`

只是把现有的 `HybridTransport` 包成统一形状。

### `createV2ReplTransport(...)`

则要同时组合：

- `SSETransport`
- `CCRClient`

但对上层来说，最终看到的仍然只是 `ReplBridgeTransport`。

## 4. 这份文件体现了什么范式

### 4.1 版本差异收口在 construction site

### 4.2 核心逻辑只依赖抽象，不依赖具体实现

### 4.3 复杂组合实现也能通过统一接口向上隐藏

## 5. 初学者最该带走的一句话

> 当系统需要同时支持两套底层实现时，最稳的做法往往不是在主逻辑里到处 `if (v1) else (v2)`，而是先抽出一层共同接口把差异压下去。

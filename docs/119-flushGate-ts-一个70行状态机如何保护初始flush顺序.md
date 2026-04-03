# `flushGate.ts`：一个 70 行状态机如何保护初始 flush 顺序

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/flushGate.ts`

一句话：

> 它用一个很小的状态机，保证 bridge 初始历史消息 flush 时不会和新消息交错乱序。

## 2. 它在解决什么具体问题

bridge session 刚启动时，会先把历史消息一次性 flush 给服务端。  
但这时新的消息也可能同时进来。

如果不加控制，就会发生：

- 历史消息发到一半
- 新消息插进来
- 服务端看到的顺序被污染

`FlushGate<T>` 就是在保护这个窗口期。

## 3. 它的状态机非常清楚

### `start()`

表示 flush 开始，后续 `enqueue()` 会开始排队。

### `enqueue(...items)`

- 如果 flush 正在进行，就把 items 放进 `_pending`
- 否则返回 false，让调用方直接发送

### `end()`

- 结束 flush
- 返回所有排队 item，让调用方统一 drain

### `drop()`

- 永久关闭当前队列
- 丢弃所有 pending item

### `deactivate()`

- 清掉 active flag
- 但不丢 pending

这个区别特别重要，因为 transport replacement 场景下，新 transport 还要接着 drain 旧队列。

## 4. 为什么这个文件特别适合初学者学习

因为它是一个非常纯、非常小、边界非常明确的状态机例子。

你可以很容易看出：

- 状态是什么
- 转换点是什么
- 每个方法为什么存在

## 5. 初学者最该带走的一句话

> 当你只需要解决一个很窄但很关键的顺序问题时，写一个小状态机往往比在主流程里堆条件分支更稳、更清楚。

# `vim/transitions.ts`：Transition Table 模式长什么样

## 1. 这是什么文件

文件路径：

- `restored-src/src/vim/transitions.ts`

一句话：

> 它把 Vim NORMAL 模式下的输入处理，组织成了一个非常清晰的 transition table 风格状态机。

## 2. 为什么这个文件很值得学

因为它展示了“状态机不是只能写在脑子里”，而是可以落成非常结构化的代码：

- 一个总入口 `transition(...)`
- 若干共享输入处理函数
- 每个状态一个 transition function

## 3. 最值得学的点

### 3.1 `transition(...)`

总入口先按 `state.type` 分发到：

- `fromIdle`
- `fromCount`
- `fromOperator`
- ...

这就是非常标准的“每个状态一个处理器”。

### 3.2 `TransitionResult`

返回结果不是乱来的，而是限定成：

- `next?`
- `execute?`

这说明状态转移和动作执行被放进同一个统一返回结构里。

### 3.3 共享处理函数

像 `handleNormalInput(...)`、`handleOperatorInput(...)` 很有价值。

它们把多个状态共享的输入逻辑先抽出来，避免每个 state handler 都复制一遍。

## 4. 初学者最该带走的一句话

> 好的 transition-table 写法不是把所有输入判断摊平，而是“总分发 + 每状态函数 + 共享子处理器”三层组合。

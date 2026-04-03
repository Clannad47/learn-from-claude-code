# `types/hooks.ts`：hook 返回协议为什么会复杂到像一门小语言

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/hooks.ts`

一句话：

> 它定义了 hook 系统的共享类型语言：prompt request/response、sync/async hook JSON output、callback hook、hook result 聚合等。

## 2. 为什么它看起来这么复杂

因为 hook 早就不是“跑个脚本，拿个退出码”了。  
它现在还能：

- 阻断继续
- 修改 tool 输入
- 返回 permission 决策
- 注入 additionalContext
- 触发 prompt elicitation
- watch paths
- 返回 updated MCP tool output

这说明 hook 系统已经变成一条结构化协议链。

## 3. 最值得学的点

### `syncHookResponseSchema`

这里能表达的内容已经很丰富，不再只是 continue/stop。

### `hookJSONOutputSchema`

通过 union 同时支持：

- async hook
- sync hook

### `HookCallback`

说明运行时 callback hook 也是第一等对象。

### `HookResult / AggregatedHookResult`

说明多个 hook 执行后的结果还要再做统一聚合。

## 4. 初学者最该带走的一句话

> 一旦 hook 可以真正改变系统行为，它就不再是“扩展点”，而是一门需要认真建模的小协议语言。

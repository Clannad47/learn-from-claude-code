# `types/ids.ts`：品牌类型如何防止你把 sessionId 和 agentId 搞混

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/ids.ts`

一句话：

> 它用 branded type 给“本质都是 string”的 ID 加上编译期身份标签。

## 2. 为什么这很值得学

很多大型 TypeScript 项目都需要处理大量 ID。  
问题在于：

- 它们运行时都是字符串
- 但语义上完全不同

如果全都只写 `string`，就很容易把：

- sessionId
- agentId

混着传。

## 3. 最值得学的点

### `type SessionId = string & { __brand: 'SessionId' }`

### `type AgentId = string & { __brand: 'AgentId' }`

这就是经典 branded type 写法。

运行时不增加开销，编译期却能区分身份。

### `asSessionId / asAgentId`

它们是受控 cast 入口。

### `toAgentId(...)`

更进一步，它不是盲 cast，而是先用正则验证格式，再决定是否 brand。

## 4. 初学者最该带走的一句话

> 当多个 ID 运行时都只是字符串，但语义绝不能混时，branded type 是一种非常高性价比的类型安全手法。

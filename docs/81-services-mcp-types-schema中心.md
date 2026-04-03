# `services/mcp/types.ts`：一个 schema 中心是怎么设计的

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/mcp/types.ts`

这是 MCP 子系统里最重要的类型中心之一。

一句话理解：

> 它把 MCP 配置、连接状态、序列化输出这些核心结构，统一定义在一个地方。

## 2. 为什么这种文件很关键

MCP 涉及很多“形状不同但语义相关”的数据：

- 不同传输方式的 server config
- 不同连接状态的 server connection
- CLI 里要展示的序列化结构

如果这些结构散在很多文件里，就会变得非常难维护。

这个文件做的事情，就是把它们集中起来。

## 3. 这份文件的结构很有层次

大致可以分成 4 层：

### 第 1 层：最基础的枚举型 schema

例如：

- `ConfigScopeSchema`
- `TransportSchema`

这类 schema 的作用是先定义“最基本的分类集合”。

### 第 2 层：具体配置 schema

例如：

- `McpStdioServerConfigSchema`
- `McpSSEServerConfigSchema`
- `McpHTTPServerConfigSchema`
- `McpWebSocketServerConfigSchema`
- `McpSdkServerConfigSchema`

这层是在说：

> 每一种 transport 对应的数据结构长什么样。

### 第 3 层：聚合 union schema

最关键的是：

- `McpServerConfigSchema`

它通过 `z.union([...])` 把前面的各种 config 合起来。

这一步非常重要，因为它把“多种配置形式”统一成一个总入口。

### 第 4 层：运行时状态类型

例如：

- `ConnectedMCPServer`
- `FailedMCPServer`
- `NeedsAuthMCPServer`
- `PendingMCPServer`
- `DisabledMCPServer`
- 最后合成 `MCPServerConnection`

这层描述的是“运行时状态”，而不是“配置文件输入”。

## 4. 这份文件最值得学的 3 个模式

## 4.1 schema 和 type 联动

你会反复看到：

```ts
export const TransportSchema = lazySchema(() => ...)
export type Transport = z.infer<ReturnType<typeof TransportSchema>>
```

这代表一种非常成熟的 TS 写法：

- 运行时结构由 schema 负责
- 静态类型由 schema 推导出来

优点是：

- 类型和校验不容易脱节
- 改 schema 的同时，类型也跟着变

## 4.2 “具体类型 + 总 union”

比如先有：

- stdio config
- sse config
- http config
- ws config

最后再统一成：

- `McpServerConfig`

这是一种很值得学习的建模方式。

它的好处是：

- 每种子类型都很清楚
- 总入口也很清楚

## 4.3 配置状态和运行状态分开

这点特别重要。

这个文件没有把“server config”和“connection state”混在一个对象里，而是分成两套概念：

- 配置：你想怎么连
- 状态：你现在连上了吗

这说明作者在建模上很清醒。

## 5. `ScopedMcpServerConfig` 为什么值得注意

这个类型在 `McpServerConfig` 之上又加了一层：

- `scope`
- `pluginSource?`

这说明同一个 server config，不只是“怎么连接”这么简单，还要带上“它从哪里来、作用域是什么”的额外上下文。

这是一种很典型的工程扩展方式：

> 基础配置结构保持纯净，扩展信息通过组合加上去。

## 6. `MCPServerConnection` 为什么是一个好例子

```ts
type MCPServerConnection =
  | ConnectedMCPServer
  | FailedMCPServer
  | NeedsAuthMCPServer
  | PendingMCPServer
  | DisabledMCPServer
```

这是一个非常标准、非常适合初学者学习的联合类型例子。

它的好处是：

- 状态名很清楚
- 每种状态有不同字段
- 业务代码处理时可以用 `type` 做分支判断

这比“一个大对象里放很多可选字段”清晰得多。

## 7. 这份文件教会你的，不只是 MCP

就算你以后不写 MCP，这份文件依然值得学。

因为它教会你：

1. 如何把 schema 作为设计中心
2. 如何组织多种配置类型
3. 如何组织运行时状态联合类型
4. 如何把基础结构和带上下文的结构区分开

## 8. 初学者阅读建议

读这份文件时，不要急着记所有字段。

更好的读法是：

1. 先看有哪些 transport 种类
2. 再看这些 config 如何被 union 起来
3. 再看运行时状态怎么建模
4. 最后才看细字段

## 9. 这一节最该记住的一句话

> 好的类型中心，不是把所有类型堆在一起，而是把“分类、配置、运行状态、扩展上下文”分层组织起来。

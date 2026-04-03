# QueryEngine.ts 深度拆解：会话级查询控制器详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/QueryEngine.ts`

## 2. 为什么这个文件值得深度拆解

因为它是整个查询系统的核心控制器，负责：

- 会话生命周期管理
- 消息状态管理
- 工具权限包装
- 系统提示装配
- 用户输入处理
- 查询循环启动

## 3. 核心类型拆解

### 3.1 QueryEngineConfig

查询引擎配置，包含：

- cwd
- commands
- tools
- mcpClients
- 各种回调函数

### 3.2 QueryEngine 类

会话级查询控制器，包含：

- config
- mutableMessages
- usage
- abortController
- permissionDenials
- discoveredSkillNames

## 4. submitMessage() 方法深度拆解

### 4.1 配置解构和状态清理

```ts
const { cwd, commands, tools, ... } = this.config
this.discoveredSkillNames = []
setCwd(cwd)
```

### 4.2 工具权限包装

```ts
const wrappedCanUseTool = async (toolUse, ...) => {
  const result = await canUseTool(toolUse, ...)
  if (result.behavior !== 'allow') {
    this.permissionDenials.push(...)
  }
  return result
}
```

### 4.3 系统提示装配

```ts
const systemPrompt = await fetchSystemPromptParts(...)
const finalPrompt = combineSystemPromptParts(...)
```

### 4.4 用户输入处理

```ts
const processUserInputContext = { ... }
const { messages, shouldQuery, ... } = await processUserInput(...)
```

### 4.5 查询循环启动

```ts
yield* queryLoop({ ... })
```

## 5. 最值得学的几个设计点

### 5.1 会话状态是集中的

所有会话状态集中在一个对象中。

### 5.2 权限包装是横切的

通过包装函数注入横切逻辑。

### 5.3 系统提示是模块化的

系统提示由多个部分组合而成。

### 5.4 查询循环是生成器的

使用 generator 函数实现查询循环。

## 6. 初学者最该带走的一句话

> QueryEngine 的价值在于它展示了"集中状态 + 横切包装 + 模块化提示 + 生成器循环"的查询控制器模式。

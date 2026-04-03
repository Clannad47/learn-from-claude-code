# commands / tools / services / utils 四层模型

## 1. 为什么这个四层模型值得先学

大型工程最难的地方，不是代码多，而是你不知道“这一层代码应该负责什么”。

这个仓库里，`commands/`、`tools/`、`services/`、`utils/` 构成了一条非常适合学习的主干分层。

你可以先把它们理解成：

- `commands/`：用户入口层
- `tools/`：模型工具层
- `services/`：业务编排层
- `utils/`：底层基础层

这不是绝对教科书式分层，但对理解这个项目非常有用。

## 2. `commands/`：用户入口层

## 2.1 它在解决什么问题

用户在会话里输入命令时，系统需要知道：

- 这个命令是否存在
- 它属于哪种类型
- 具体逻辑应该去哪里执行

`commands/` 就是在解决这个问题。

## 2.2 它的典型模式

扫描结果显示，这里最常见的模式是：

### 模式 A：`index.ts` 负责命令描述与注册

很多命令目录都会有一个 `index.ts` 或 `index.tsx`，主要职责是：

- 定义命令名字
- 定义描述
- 声明类型
- lazy load 真正实现

### 模式 B：实现文件导出 `call(...)`

真正执行逻辑通常在另外一个文件里，由 `call(...)` 之类入口承接。

这是一种很好的职责拆分：

- 注册归注册
- 执行归执行

## 2.3 你可以怎么理解它

把 `commands/` 想成：

> 用户可见功能的第一层入口壳

它经常只负责调度，不负责真正底层实现。

## 3. `tools/`：模型工具层

## 3.1 它在解决什么问题

模型输出 tool call 后，系统需要一个统一工具对象，来描述：

- 工具叫什么
- 输入 schema 是什么
- 权限要求是什么
- 如何执行
- 如何渲染 UI

`tools/` 就是在解决这个问题。

## 3.2 它的典型模式

这里最典型的模式是：

- 一个工具目录一个工具家族
- 通过 `buildTool({...})` 这样的工厂创建工具对象
- 在同一个目录里放 schema / prompt / UI / constants

这意味着工具不是“随手写个函数就完事”，而是统一协议下的能力单元。

## 3.3 你可以怎么理解它

把 `tools/` 想成：

> 给模型暴露能力的适配器层

注意这个词：**适配器**。

很多工具并不自己完成所有业务，而是向下调用 `services/` 或 `utils/`。

## 4. `services/`：业务编排层

## 4.1 它在解决什么问题

如果 `commands/` 是入口壳，`tools/` 是能力适配器，那 `services/` 更像真正的“中枢编排层”。

这里会放：

- MCP 连接与协议处理
- LSP 管理器
- 工具执行编排
- API 重试与错误分类
- session memory
- settings sync
- compact / context collapse

## 4.2 它的典型模式

这里特别常见的模式包括：

- manager 类
- singleton
- schema-heavy 类型中心
- 异步状态机
- 并发 / 串行调度

举例说：

- `services/tools/toolOrchestration.ts` 区分并发安全和串行工具
- `services/lsp/manager.ts` 管理 LSP 生命周期
- `services/mcp/client.ts` 管理 MCP server 连接与工具获取

## 4.3 你可以怎么理解它

把 `services/` 想成：

> 真正的业务编排中台

## 5. `utils/`：基础层 + 胶水层

## 5.1 它在解决什么问题

`utils/` 不是“杂物间”那么简单。

在这个仓库里，它承担了大量真正重要的底层工作，比如：

- schema 延迟加载
- message 构造与转换
- API schema 桥接
- shell / bash 安全分析
- 权限与任务框架
- session / plugin / telemetry / git / model 等公共能力

## 5.2 为什么它特别值得学

很多初学者会低估 `utils/`，但大型工程里，真正体现团队工程素养的地方，往往就在这里。

原因是：

- 抽象写得好不好
- 工具函数边界清不清楚
- 安全逻辑有没有 fail-closed
- 类型桥接是否统一

这些都很容易在 `utils/` 里看出来。

## 5.3 你可以怎么理解它

把 `utils/` 想成：

> 基础设施底座 + 跨层胶水层

注意这里要加一句“胶水层”，因为它并不总是绝对纯底层，有些文件也会做跨层桥接。

## 6. 这四层大致怎么依赖

从扫描结果可以先得到一个比较稳定的理解：

- `commands -> services / utils`
- `tools -> services / utils`
- `services -> utils`

也就是说：

- 用户命令和模型工具都站在上面
- 真正复杂编排多数在 services
- 最基础能力多数在 utils

当然，这不是绝对零反向依赖的纯净架构。`utils/` 里也有少量 glue code 会触到 `services/` 或 `tools/`。

所以更准确的说法是：

> 这是一个以 `utils` 为底座、`services` 为编排中台、`commands/tools` 为双入口层的工程结构。

## 7. 这四层里最值得学的重复范式

## 7.1 工厂模式

例如：

- tools 的 `buildTool({...})`
- utils 的 `lazySchema(...)`

这类模式的核心价值是：

- 降低重复代码
- 强制统一结构
- 把复杂约束放进抽象里，而不是散在每个实现文件里

## 7.2 schema-first

这个项目非常明显地在用“先定义 schema，再做解析和推导类型”的思路。

这意味着：

- 运行时校验和静态类型不是两套完全脱节的东西
- 类型边界更明确

## 7.3 异步编排

典型例子：

- 工具并发/串行执行
- API 重试
- LSP 初始化状态机
- 后台记忆抽取

这是大型系统很核心的一类复杂度来源。

## 7.4 安全优先

例如：

- shell / bash AST 分析
- 工具权限校验
- MCP 认证状态分类
- token/redacted 数据封装

说明这个项目不是“功能先跑通”，而是很在意风险边界。

## 8. 初学者最推荐的阅读顺序

如果你想用最短路径看懂这四层，建议按这个顺序：

1. `utils/lazySchema.ts`
2. `services/mcp/types.ts`
3. `tools/GlobTool/GlobTool.ts`
4. `commands/plan/index.ts`
5. `commands/plan/plan.tsx`
6. `services/tools/toolOrchestration.ts`
7. `services/tools/toolExecution.ts`
8. `services/mcp/client.ts`
9. `services/lsp/manager.ts`
10. `utils/bash/ast.ts`

## 9. 最后一句总结

这四层最值得你学的，不只是“各自做什么”，而是它们之间的边界意识：

- 入口层不要承担所有业务
- 适配层不要假装自己是底层实现
- 编排层要敢于承接复杂性
- 基础层要把重复模式沉淀出来

这就是大型 TypeScript 工程真正的味道。

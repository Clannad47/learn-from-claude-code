# `tools.ts`：工具注册表如何装配整个工具池

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools.ts`

如果你已经看过：

- `Tool.ts`
- `GlobTool.ts`

那这一步就很好理解了。

一句话：

> `tools.ts` 负责把“单个工具”装配成“当前会话真正可用的工具池”。

## 2. 这份文件最关键的 4 个函数

### 2.1 `getAllBaseTools()`

这是“所有内建工具的总表”。

它会返回一个数组，里面放了大量工具定义，例如：

- `AgentTool`
- `BashTool`
- `GlobTool`
- `GrepTool`
- `FileReadTool`
- `TodoWriteTool`
- `LSPTool`
- `Task*Tool`
- `ReadMcpResourceTool`

但要注意：

它不是无条件平铺所有工具，而是会按：

- feature gate
- env
- 平台能力
- 用户类型

做条件 включ入。

这说明它是“候选全集”，不是“最终结果”。

### 2.2 `filterToolsByDenyRules(...)`

这个函数负责：

- 根据权限上下文里的 deny rule
- 把不允许暴露的工具过滤掉

这很重要，因为工具不只是“运行时不能调”，而是：

> 有些工具在给模型看之前就应该被剔除。

### 2.3 `getTools(permissionContext)`

这个函数负责从“候选全集”得到“当前 built-in 工具集”。

它会处理：

- simple mode 特殊分支
- REPL 模式特殊分支
- deny rules 过滤
- isEnabled 过滤
- REPL_ONLY_TOOLS 隐藏

也就是说：

> 工具池不是静态的，而是随模式和权限变化的。

### 2.4 `assembleToolPool(permissionContext, mcpTools)`

这是最终合并内建工具和 MCP 工具的关键函数。

它做的事情包括：

1. 先拿 built-in tools
2. 过滤 MCP tools
3. 分别排序
4. 去重
5. 内建工具优先保留

这说明工具池装配已经不是简单 concat，而是一个真正的组装策略。

## 3. 为什么这个文件特别值得学

因为它很好地展示了：

> 注册表不是“把对象堆一起”，而是“把候选能力按规则变成最终可用能力”。

## 4. 这份文件最值得学的范式

### 4.1 候选全集和最终可用集分离

`getAllBaseTools()` 不等于 `getTools()`。

### 4.2 权限过滤尽量前置

deny 的工具最好在暴露给模型之前就去掉。

### 4.3 模式驱动装配

simple / REPL / worktree / agent swarms 等模式，都会改变工具池。

### 4.4 合并策略显式化

`assembleToolPool()` 把排序、去重、优先级都写清楚了。

## 5. 初学者最该带走的一句话

> 工具系统真正难的，不是定义单个工具，而是把一堆候选工具按模式、权限和来源稳定地装配成当前可用工具池。

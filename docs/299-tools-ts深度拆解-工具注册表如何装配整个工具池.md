# tools.ts 深度拆解：工具注册表如何装配整个工具池

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools.ts`

## 2. 为什么这个文件值得深度拆解

因为它是整个工具系统的注册中心，负责：

- 汇总所有内建工具
- 根据 feature gate 过滤工具
- 装配内建工具和 MCP 工具
- 返回最终工具池

## 3. 核心函数拆解

### 3.1 getAllBaseTools()

返回所有内建工具的候选全集：

- 根据 feature gate 条件包含工具
- 根据平台能力条件包含工具
- 根据用户类型条件包含工具

### 3.2 filterToolsByDenyRules()

根据权限规则过滤工具：

- 检查 deny 规则
- 移除被拒绝的工具

### 3.3 getTools(permissionContext)

返回当前会话的内建工具集：

- 处理 simple mode 特殊分支
- 处理 REPL 模式特殊分支
- 应用 deny rules 过滤
- 应用 isEnabled 过滤
- 隐藏 REPL_ONLY_TOOLS

### 3.4 assembleToolPool(permissionContext, mcpTools)

装配最终工具池：

- 获取内建工具
- 过滤 MCP 工具
- 分别排序
- 去重
- 内建工具优先

## 4. 最值得学的几个设计点

### 4.1 工具池是动态装配的

不是静态列表，而是根据上下文动态装配。

### 4.2 过滤是多层次的

feature gate → 平台能力 → 用户类型 → 权限规则 → isEnabled

### 4.3 装配是有优先级的

内建工具优先于 MCP 工具。

## 5. 初学者最该带走的一句话

> tools.ts 的价值在于它展示了"动态装配 + 多层次过滤 + 优先级排序"的工具注册模式。

# `types/plugin.ts`：插件系统为什么需要一整套共享类型语言

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/plugin.ts`

一句话：

> 它是插件系统的共享类型词汇表，负责定义内建插件、已加载插件、插件仓库、插件错误等公共概念。

## 2. 为什么这很重要

插件系统天然会跨很多边界：

- marketplace / repository
- commands / agents / skills / hooks / MCP / LSP
- UI 展示
- 错误分类

如果没有共享类型层，插件子系统很容易概念漂移。

## 3. 最值得学的点

### `BuiltinPluginDefinition`

把“随 CLI 出货的插件”定义成第一等对象。

### `LoadedPlugin`

把“实际加载后的插件形态”完整建模，包含：

- manifest
- path/source
- commands/skills/agents/hook paths
- MCP/LSP servers
- settings

### `PluginError`

这里尤其值得学。  
它没有再走“字符串匹配错误信息”的老路，而是直接把插件错误做成 discriminated union。

这意味着：

- 错误类型稳定
- UI 更容易分情况展示
- 后续扩展更安全

## 4. 初学者最该带走的一句话

> 只要一个子系统涉及“来源、加载、错误、展示、扩展点”这么多维度，就很值得有一套专门的共享类型语言来把概念钉住。

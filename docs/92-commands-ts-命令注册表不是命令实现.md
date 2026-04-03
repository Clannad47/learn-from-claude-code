# `commands.ts`：命令注册表不是命令实现

## 1. 这是什么文件

文件路径：

- `restored-src/src/commands.ts`

一句话：

> 它是会话内 slash command 的总装配器，而不是具体命令实现集合。

## 2. 为什么它容易让初学者看花眼

因为这个文件 import 非常多，看上去像“命令都写在这里”。

但其实不是。

它主要做的是：

- 聚合内建命令
- 加入技能命令
- 加入插件命令
- 加入工作流命令
- 根据 auth / feature / provider / isEnabled 做过滤
- 最后对外提供 `getCommands()`

## 3. 这份文件最关键的 5 个结构

### 3.1 `COMMANDS = memoize(() => [...])`

这是 built-in command 的基础集合。

它不是顶层常量数组，而是放进函数里再 memoize。

注释也解释了原因：

- 底层函数会读取 config
- 不能在模块初始化阶段就跑

这说明作者很在意“模块加载时机”。

### 3.2 `getSkills(cwd)`

这个函数负责收集多类 skill 来源：

- skillDirCommands
- pluginSkills
- bundledSkills
- builtinPluginSkills

这说明 command 系统并不是只认代码里写死的命令，还会接外部扩展来源。

### 3.3 `meetsAvailabilityRequirement(cmd)`

这个函数体现了命令过滤不是只看 feature flag，还会看：

- claude-ai 用户
- console 用户
- 是否用 3P services

也就是说，命令系统里存在“资格过滤”。

### 3.4 `loadAllCommands(cwd)`

这个函数会并行加载：

- skills
- plugin commands
- workflow commands

最后统一拼成总命令集合。

这是“全来源命令总拼装”。

### 3.5 `getCommands(cwd)`

这是最关键的对外函数。

它会：

- 从总命令集中筛掉不满足 availability 的命令
- 筛掉 isEnabled 为 false 的命令
- 处理 dynamic skills
- 把 dynamic skills 插到 built-in commands 之前

这说明命令列表不是静态数组，而是每次可能根据会话状态刷新。

## 4. 为什么这份文件值得学

因为它体现了一个非常成熟的注册表思想：

> 命令注册表的职责是“整合来源 + 应用策略 + 输出最终列表”，不是自己实现所有命令行为。

## 5. 这份文件最值得学的范式

### 5.1 延迟加载 + memoize

减少启动负担，同时避免重复昂贵装载。

### 5.2 多来源统一整合

内建、技能、插件、workflow 都被纳入同一命令模型。

### 5.3 资格过滤和启用过滤分开

`availability` 和 `isEnabled()` 是两套不同维度。

### 5.4 动态命令插槽

dynamic skills 不是简单 append，而是按注册表结构插入到恰当位置。

## 6. 初学者最该带走的一句话

> 真正成熟的命令系统，不是“命令很多”，而是“命令来源很多，但用户最终看到的列表依然有统一规则”。

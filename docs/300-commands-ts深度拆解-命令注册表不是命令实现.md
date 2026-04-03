# commands.ts 深度拆解：命令注册表不是命令实现

## 1. 这是什么文件

文件路径：

- `restored-src/src/commands.ts`

## 2. 为什么这个文件值得深度拆解

因为它是整个命令系统的注册中心，负责：

- 聚合内建命令
- 加入技能命令
- 加入插件命令
- 加入工作流命令
- 根据各种条件过滤命令
- 返回最终命令列表

## 3. 核心结构拆解

### 3.1 COMMANDS = memoize(() => [...])

内建命令的基础集合：

- 使用 memoize 避免重复装载
- 底层函数会读取 config，不能在模块初始化阶段跑

### 3.2 getSkills(cwd)

收集多类技能来源：

- skillDirCommands
- pluginSkills
- bundledSkills
- builtinPluginSkills

### 3.3 meetsAvailabilityRequirement(cmd)

命令可用性检查：

- claude-ai 用户检查
- console 用户检查
- 3P services 检查

### 3.4 loadAllCommands(cwd)

加载所有命令：

- 并行加载 skills
- 并行加载 plugin commands
- 并行加载 workflow commands
- 统一拼装

### 3.5 getCommands(cwd)

返回最终命令列表：

- 过滤不满足 availability 的命令
- 过滤 isEnabled 为 false 的命令
- 处理 dynamic skills
- 插入 dynamic skills 到 built-in commands 之前

## 4. 最值得学的几个设计点

### 4.1 命令注册是延迟的

使用 memoize 延迟装载。

### 4.2 命令来源是多源的

内建、技能、插件、workflow 多来源统一。

### 4.3 命令过滤是多维度的

availability + isEnabled + dynamic skills

## 5. 初学者最该带走的一句话

> commands.ts 的价值在于它展示了"延迟装载 + 多来源统一 + 多维度过滤"的命令注册模式。

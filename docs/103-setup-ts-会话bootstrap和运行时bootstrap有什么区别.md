# `setup.ts`：会话 bootstrap 和运行时 bootstrap 有什么区别

## 1. 这是什么文件

文件路径：

- `restored-src/src/setup.ts`

如果 `init.ts` 更偏“进程级运行时准备”，那 `setup.ts` 更偏：

> 把这一次 Claude 会话放进当前项目环境里。

## 2. 为什么它和 `init.ts` 一定要分开

这是最值得学的地方。

### `init.ts`

更关心：

- 配置
- env
- proxy / mTLS
- telemetry
- cleanup 注册

### `setup.ts`

更关心：

- 当前 cwd
- 当前 session
- worktree / tmux
- hooks snapshot
- session memory
- 当前工作区下的插件/命令预取

也就是说：

- `init.ts` 让“程序能跑起来”
- `setup.ts` 让“本次会话能在这个项目里正确落地”

## 3. 这份文件的主线可以拆成 7 步

### 第 1 步：检查运行前提

例如：

- Node.js 版本必须 >= 18
- 如果有 customSessionId，就先 `switchSession(...)`

这说明 setup 不是无条件继续，而是先确认最基本的会话前提。

### 第 2 步：准备进程间 / swarm 相关能力

比如：

- 启动 UDS messaging
- 捕获 teammate mode snapshot

这里体现的思路是：

> 某些会话功能需要在第一轮 query 前就把通信基础设施准备好。

### 第 3 步：恢复终端环境

它会检查并尝试恢复：

- iTerm2 backup
- Terminal.app backup

这说明 setup 还承担了“上次被打断后如何恢复用户环境”的责任。

这是很有产品感的一层。

### 第 4 步：设置 cwd 并捕获 hooks 快照

这里有一句非常关键的注释：

- `setCwd()` 必须先于依赖 cwd 的代码

然后会：

- `captureHooksConfigSnapshot()`
- `initializeFileChangedWatcher(cwd)`

这说明 hooks 系统的基线必须尽早固定，否则后面就可能出现“当前会话用的 hooks 跟目录不一致”。

### 第 5 步：如果开启 worktree，就处理 worktree / tmux 链路

这是这份文件最重的一段之一。

它会负责：

- 判断是否在 git repo 或有 hook 支持
- 计算 slug
- 解析 main repo root
- 创建 worktree
- 创建 tmux session
- 切换 cwd / originalCwd / projectRoot
- 更新 hooks snapshot

这说明 `setup.ts` 已经不是简单配置文件，而是一个会话落地编排器。

### 第 6 步：启动关键后台任务

例如：

- `initSessionMemory()`
- `initContextCollapse()`
- `lockCurrentVersion()`

这一步的特点是：

- 只启动那些“第一轮 query 前必须注册”的后台能力

### 第 7 步：预取插件和命令相关资源

例如：

- `getCommands(getProjectRoot())`
- 预加载 plugin hooks

这说明 setup 还在为后续第一轮交互降低延迟。

## 4. 这份文件最值得学的范式

### 4.1 会话环境准备和运行时环境准备分层

### 4.2 会话 setup 不只是变量赋值，而是编排真实环境迁移

worktree / tmux / hooks snapshot 都说明它在“搭场子”。

### 4.3 恢复路径是 setup 的一部分

终端备份恢复这类逻辑说明：

> 一个成熟系统会考虑用户上次被打断后的残局。

### 4.4 预取和后台注册要精挑细选

不是所有东西都塞进 setup，而是只放“第一轮真正需要”的部分。

## 5. 初学者最该带走的一句话

> `setup.ts` 的本质不是“做初始化”，而是“把一次 Claude 会话准确地安放进当前项目、当前终端、当前工作方式里”。

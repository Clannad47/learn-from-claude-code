# setup.ts 深度拆解：会话 bootstrap 详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/setup.ts`

## 2. 为什么这个文件值得深度拆解

因为它是会话初始化的核心，负责：

- Node 版本检查
- session 切换
- messaging / teammate snapshot
- 终端备份恢复
- 设置 cwd
- 捕获 hooks 配置快照
- 初始化文件变更 watcher
- worktree / tmux 创建与切换
- session memory 初始化

## 3. 核心流程拆解

### 3.1 运行前提检查

```ts
// Node.js 版本必须 >= 18
// 如果有 customSessionId，就先 switchSession(...)
```

### 3.2 进程间能力准备

```ts
// 启动 UDS messaging
// 捕获 teammate mode snapshot
```

### 3.3 终端环境恢复

```ts
// iTerm2 backup 恢复
// Terminal.app backup 恢复
```

### 3.4 cwd 设置和 hooks 快照

```ts
// setCwd() 必须先于依赖 cwd 的代码
// captureHooksConfigSnapshot()
// initializeFileChangedWatcher(cwd)
```

### 3.5 worktree / tmux 链路

```ts
// 判断是否在 git repo 或有 hook 支持
// 计算 slug
// 解析 main repo root
// 创建 worktree
// 创建 tmux session
// 切换 cwd / originalCwd / projectRoot
// 更新 hooks snapshot
```

### 3.6 后台任务启动

```ts
// initSessionMemory()
// initContextCollapse()
// lockCurrentVersion()
```

### 3.7 插件和命令预取

```ts
// getCommands(getProjectRoot())
// 预加载 plugin hooks
```

## 4. 最值得学的几个设计点

### 4.1 初始化是编排的

不是简单调用，而是编排多个子系统。

### 4.2 恢复路径是产品化的

终端备份恢复体现了产品思维。

### 4.3 预取是精确的

只预取第一轮真正需要的资源。

## 5. 初学者最该带走的一句话

> setup.ts 的价值在于它展示了"编排初始化 + 产品化恢复 + 精确预取"的会话 bootstrap 模式。

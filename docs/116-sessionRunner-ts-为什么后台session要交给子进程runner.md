# `sessionRunner.ts`：为什么后台 session 要交给子进程 runner

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/sessionRunner.ts`

一句话：

> 它负责把一个 bridge session 真正 spawn 成子进程，并持续观察它的活动、权限请求和输出。

## 2. 为什么需要专门的 runner

因为 bridge 后台系统不是只管远端 work，还要把本地 Claude 子进程真正拉起来。

这会涉及：

- spawn 命令参数
- env 注入
- debug/transcript 文件
- stdout/stderr 解析
- activity 提取
- permission request 提取

这些都不应该塞进 `bridgeMain.ts`。

## 3. 这份文件最值得学的点

### 3.1 `safeFilenameId(...)`

先把 sessionId 清洗成安全文件名。

这是很典型的“用户/远端输入先安全化，再进文件系统”的模式。

### 3.2 `extractActivities(...)`

它会从子进程输出的 NDJSON 里提取：

- tool_start
- text
- result
- error

也就是说，runner 不只是“看子进程活没活”，还在抽取对外可观察的 activity。

### 3.3 `createSessionSpawner(...)`

这是最核心的工厂。

它把：

- execPath
- scriptArgs
- env
- verbose
- sandbox
- permissionMode
- debug file

都收进一个 spawner 里。

然后对外返回统一 `spawn(...)`。

## 4. 这份文件体现了什么范式

### 4.1 子进程启动和桥接主循环分层

### 4.2 输出解析与活动提取独立存在

### 4.3 调试日志与 transcript 也是 runtime 的一部分

## 5. 初学者最该带走的一句话

> 当一个系统需要可靠地管理子进程时，最好单独做一个 runner，把 spawn、日志、活动提取和权限事件都集中起来，而不是散在主循环里。

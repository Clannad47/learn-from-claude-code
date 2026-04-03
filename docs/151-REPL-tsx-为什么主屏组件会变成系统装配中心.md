# `screens/REPL.tsx`：为什么主屏组件会变成系统装配中心

## 1. 这是什么文件

文件路径：

- `restored-src/src/screens/REPL.tsx`

一句话：

> 它不是普通页面组件，而是交互式 Claude 会话在前台运行时的总装配中心。

## 2. 为什么这个文件会这么大

因为 REPL 主屏需要同时接住几乎所有前台交互能力：

- 输入框
- 消息列表
- 工具权限对话框
- remote/direct-connect/ssh session
- bridge
- background tasks
- keybindings
- ide integration
- cost / fps / notifications
- session restore / file history / compact

所以它本质上不是“页面”，而更像：

> 前台交互 runtime 的总装配壳。

## 3. 读这个文件时最该怎么想

不要试图逐行吃掉 5000 行。  
更好的办法是先把它当成“装配图”：

- 它 import 了哪些能力
- 哪些是 hook
- 哪些是子组件
- 哪些是服务/状态入口

这样你会发现，这个文件最核心的价值不是某个局部算法，而是：

> 把众多前台子系统统一接起来。

## 4. 初学者最该带走的一句话

> 大型交互系统的主屏组件，常常不是“展示逻辑文件”，而是把消息、输入、权限、远程、任务和恢复机制装到一起的前台运行时外壳。

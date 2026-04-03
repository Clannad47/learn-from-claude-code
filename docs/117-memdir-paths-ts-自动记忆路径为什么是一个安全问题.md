# `memdir/paths.ts`：自动记忆路径为什么是一个安全问题

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/paths.ts`

一句话：

> 它负责决定 auto memory 到底存在哪里，以及哪些路径是安全、可接受的。

## 2. 为什么路径问题在这里这么重要

初学者可能会觉得：

> 路径不就是 `join(...)` 一下吗？

但这个文件告诉你不是。

因为 auto memory 一旦路径算错或信任错了，后果就是：

- 写到不该写的目录
- 扩大读写权限边界
- 被恶意 repo 借设置文件引导到危险路径

所以这里其实是一个安全边界文件。

## 3. 最值得学的几个点

### 3.1 `isAutoMemoryEnabled()`

这不是简单布尔值，而是一整条优先级链：

- env
- simple mode
- remote persistent storage
- settings
- default

这说明 feature enable/disable 本身也要有明确的优先级规则。

### 3.2 `validateMemoryPath(...)`

这是整份文件最关键的安全函数之一。

它会拒绝：

- 相对路径
- root / near-root
- Windows drive root
- UNC 路径
- 含 null byte 的路径

这说明路径验证绝不是装饰，而是核心安全策略。

### 3.3 `getAutoMemPath()`

它定义了最终 auto memory path 的解析顺序：

1. env override
2. trusted settings override
3. `<memoryBase>/projects/<sanitized-git-root>/memory/`

这说明默认路径和 override 路径都必须有明确优先级。

### 3.4 为什么 projectSettings 被排除

注释解释得非常好：

- repo 自带的 projectSettings 不能随便控制 autoMemoryDirectory
- 否则恶意仓库可以把路径引导到敏感目录

这是一种非常值得初学者学习的“配置也有信任边界”意识。

## 4. 初学者最该带走的一句话

> 路径解析在大型系统里不是纯工具问题，而常常是权限边界和安全模型的一部分。

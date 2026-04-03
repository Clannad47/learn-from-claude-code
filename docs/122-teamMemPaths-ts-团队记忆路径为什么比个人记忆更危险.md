# `teamMemPaths.ts`：团队记忆路径为什么比个人记忆更危险

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/teamMemPaths.ts`

一句话：

> 它负责 team memory 的路径定义与写入安全验证，而且安全要求比普通 auto memory 更严格。

## 2. 为什么 team memory 更危险

因为 team memory 是共享目录。  
一旦路径验证不严，影响的不只是当前用户，还可能影响整个项目共享记忆空间。

所以这个文件对下面这些东西都特别敏感：

- traversal
- encoded traversal
- Unicode normalization 攻击
- symlink escape
- dangling symlink

## 3. 最值得学的几个点

### 3.1 `sanitizePathKey(...)`

它不只是查 `..`，还会处理：

- null byte
- URL 编码 traversal
- Unicode 规范化后的 traversal
- backslash
- absolute path

这说明真正成熟的路径验证远比“禁止 `../`”复杂。

### 3.2 `realpathDeepestExisting(...)`

这个函数很值得细看。

因为普通 `path.resolve()` 不能解决 symlink escape。  
它通过对最深存在祖先做 `realpath()`，把真实文件系统位置解析出来，再做 containment check。

这就是很经典的：

> 字符串级 containment 检查 + 真实文件系统 containment 检查，两层防线。

### 3.3 `validateTeamMemWritePath(...)`

这是最终的写路径验证入口。

它先做：

- `resolve()` 级快速检查

再做：

- `realpathDeepestExisting(...)`
- `isRealPathWithinTeamDir(...)`

这是“先快拒绝，再慢精查”的典型设计。

## 4. 初学者最该带走的一句话

> 路径安全真正难的不是字符串拼接，而是 symlink、编码、规范化和共享目录边界这些现实攻击面。

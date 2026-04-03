# memdir/ 目录剩余文件：记忆系统剩余文件如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/` 目录下剩余文件

## 2. 为什么这些文件值得学

因为它们展示了记忆系统的完整实现：

- **memdir.ts**：记忆目录协议
- **memoryScan.ts**：记忆扫描
- **findRelevantMemories.ts**：相关记忆查找
- **memoryTypes.ts**：记忆类型定义
- **paths.ts**：记忆路径管理
- **teamMemPaths.ts**：团队记忆路径
- **teamMemPrompts.ts**：团队记忆 prompt
- **memoryAge.ts**：记忆年龄计算

## 3. 最值得学的几个设计点

### 3.1 记忆扫描是轻量级的

只扫描 header，不读取完整内容。

### 3.2 相关记忆查找是模型驱动的

使用模型判断哪些记忆相关。

### 3.3 记忆类型是有分类学的

user、feedback、project、reference 四种类型。

### 3.4 团队记忆路径是安全加固的

严格的路径验证和 symlink 防护。

## 4. 初学者最该带走的一句话

> 记忆系统的价值在于它展示了"轻量扫描 + 模型驱动查找 + 分类学 + 安全加固"的记忆管理模式。

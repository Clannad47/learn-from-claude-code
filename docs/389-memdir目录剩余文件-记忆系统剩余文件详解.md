# memdir/ 目录剩余文件：记忆系统剩余文件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/memdir/` 目录下剩余文件

## 2. 为什么这个目录值得深度拆解

因为它展示了记忆系统的完整实现：

- **memdir.ts**：记忆目录协议
- **memoryScan.ts**：记忆扫描
- **findRelevantMemories.ts**：相关记忆查找
- **memoryTypes.ts**：记忆类型定义
- **paths.ts**：记忆路径管理
- **teamMemPaths.ts**：团队记忆路径
- **teamMemPrompts.ts**：团队记忆 prompt
- **memoryAge.ts**：记忆年龄计算

## 3. 核心结构拆解

### 3.1 memdir.ts

- 入口文件定义（MEMORY.md）
- 行数/字节上限
- 内容截断
- 目录保证
- prompt 构造

### 3.2 memoryScan.ts

- 递归扫描 memory 目录
- 过滤 .md 文件
- 只读 frontmatter
- 生成 MemoryHeader
- 按 mtime 倒序排序
- 截断到 MAX_MEMORY_FILES

### 3.3 findRelevantMemories.ts

- 扫描 memory file headers
- 组织 manifest
- 调 sideQuery()
- 让模型选择最相关的少量文件

### 3.4 memoryTypes.ts

- 4 种记忆类型：user、feedback、project、reference
- 类型解析
- 写作规则文本
- 什么不该保存

### 3.5 paths.ts

- auto memory 启用检测
- 路径验证
- 自动记忆路径解析
- isAutoMemPath 判断

### 3.6 teamMemPaths.ts

- 团队记忆路径定义
- 路径安全验证
- symlink 防护
- 目录 containment 检查

### 3.7 teamMemPrompts.ts

- 双目录 memory prompt
- private/team 作用域说明
- 类型分类说明
- 保存规则

### 3.8 memoryAge.ts

- 记忆年龄计算
- today/yesterday/days ago
- 新鲜度提示文本

## 4. 最值得学的几个设计点

### 4.1 记忆扫描是轻量级的

只扫描 header，不读取完整内容。

### 4.2 相关记忆查找是模型驱动的

使用模型判断哪些记忆相关。

### 4.3 记忆类型是有分类学的

user、feedback、project、reference 四种类型。

### 4.4 团队记忆路径是安全加固的

严格的路径验证和 symlink 防护。

## 5. 初学者最该带走的一句话

> memdir/ 目录的价值在于它展示了"轻量扫描 + 模型驱动查找 + 分类学 + 安全加固路径"的记忆系统模式。

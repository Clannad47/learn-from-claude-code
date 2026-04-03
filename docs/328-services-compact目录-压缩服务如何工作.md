# services/compact/ 目录：压缩服务如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/compact/` 目录下的文件

## 2. 为什么这个目录值得深度拆解

因为它展示了上下文压缩的核心模式：

- **Microcompact**：微压缩
- **Autocompact**：自动压缩
- **Context Collapse**：上下文折叠
- **Cached MC Config**：缓存的 MC 配置

## 3. 核心结构拆解

### 3.1 Microcompact

- 小范围的上下文压缩
- 在查询循环中触发
- 压缩最近的消息

### 3.2 Autocompact

- 自动触发的上下文压缩
- 当上下文接近限制时触发
- 压缩旧消息保留新消息

### 3.3 Context Collapse

- 大规模的上下文压缩
- 当上下文超出限制时触发
- 重新构建系统提示

### 3.4 Cached MC Config

- 缓存的压缩配置
- 避免重复计算
- 提高压缩效率

## 4. 最值得学的几个设计点

### 4.1 压缩是分层次的

microcompact → autocompact → context collapse

### 4.2 压缩是条件触发的

根据上下文大小和 token 预算触发。

### 4.3 配置是缓存的

避免重复计算压缩配置。

## 5. 初学者最该带走的一句话

> 压缩服务的价值在于它展示了"分层压缩 + 条件触发 + 配置缓存"的上下文管理模式。

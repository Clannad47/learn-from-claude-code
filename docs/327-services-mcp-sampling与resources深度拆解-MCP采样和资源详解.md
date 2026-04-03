# services/mcp/sampling.ts 与 resources.ts 深度拆解：MCP 采样和资源详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/mcp/sampling.ts`
- `restored-src/src/services/mcp/resources.ts`

## 2. 为什么这两个文件值得深度拆解

因为它们展示了 MCP 的两个重要子系统：

- **Sampling**：MCP 采样请求处理
- **Resources**：MCP 资源管理

## 3. sampling.ts 核心结构

### 3.1 功能

- 接收 MCP 采样请求
- 转发到 Claude Code 主流程
- 返回采样结果

### 3.2 实现模式

- 请求验证
- 权限检查
- 结果转发

## 4. resources.ts 核心结构

### 4.1 功能

- 资源列表管理
- 资源内容缓存
- 资源读取接口

### 4.2 实现模式

- 资源注册
- 内容缓存
- 读取接口

## 5. 最值得学的几个设计点

### 5.1 采样请求是代理的

MCP 采样请求被代理到主流程。

### 5.2 资源管理是缓存感知的

资源内容被缓存以避免重复读取。

### 5.3 两个子系统都遵循 MCP 协议

严格遵循 MCP 协议规范。

## 6. 初学者最该带走的一句话

> MCP sampling 和 resources 的价值在于它们展示了"代理请求 + 缓存感知 + 协议遵循"的 MCP 子系统模式。

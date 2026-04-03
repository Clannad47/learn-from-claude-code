# ReadMcpResourceTool.ts 深度拆解：MCP 资源读取工具如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/ReadMcpResourceTool/ReadMcpResourceTool.ts`

## 2. 为什么这个文件值得深度拆解

因为它展示了 MCP 资源读取的核心模式：

- 资源 URI 解析
- MCP 服务器路由
- 资源内容读取
- 内容格式处理

## 3. 核心结构拆解

### 3.1 输入 schema

```ts
inputSchema = z.object({
  uri: z.string(),
  server: z.string().optional()
})
```

### 3.2 处理

1. 解析资源 URI
2. 路由到正确的 MCP 服务器
3. 读取资源内容
4. 格式化内容
5. 返回结果

### 3.3 输出

- 资源内容
- 内容格式（text/blob）

## 4. 最值得学的几个设计点

### 4.1 资源读取是 URI 驱动的

通过 URI 定位资源。

### 4.2 服务器路由是自动的

自动路由到正确的 MCP 服务器。

### 4.3 内容格式是多样的

支持 text 和 blob 两种格式。

## 5. 初学者最该带走的一句话

> ReadMcpResourceTool 的价值在于它展示了"URI 驱动 + 自动路由 + 多格式支持"的资源读取模式。

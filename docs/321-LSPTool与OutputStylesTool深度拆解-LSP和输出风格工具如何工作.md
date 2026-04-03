# LSPTool.ts 与 OutputStylesTool.ts 深度拆解：LSP 和输出风格工具如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/LSPTool/LSPTool.ts`
- `restored-src/src/tools/OutputStylesTool/OutputStylesTool.ts`

## 2. 为什么这两个文件值得深度拆解

因为它们展示了两种特殊用途的工具：

- **LSPTool**：把语言服务器协议暴露给模型
- **OutputStylesTool**：管理输出风格配置

## 3. LSPTool 核心结构

### 3.1 功能

- 查询 LSP 服务器
- 获取代码补全
- 获取诊断信息
- 获取定义/引用
- 获取符号信息

### 3.2 实现模式

- 遵循 buildTool({...}) 协议
- 调用 services/lsp/manager.ts
- 返回结构化结果

## 4. OutputStylesTool 核心结构

### 4.1 功能

- 查看当前输出风格
- 修改输出风格
- 重置默认风格

### 4.2 实现模式

- 遵循 buildTool({...}) 协议
- 调用输出风格配置
- 返回结果

## 5. 最值得学的几个设计点

### 5.1 LSP 工具把编辑器能力暴露给模型

模型可以通过 LSPTool 获取代码智能信息。

### 5.2 输出风格是用户可配置的

用户可以通过工具修改输出风格。

### 5.3 两个工具都遵循统一的工具协议

都使用 buildTool({...}) 创建。

## 6. 初学者最该带走的一句话

> LSPTool 和 OutputStylesTool 的价值在于它们展示了"编辑器能力暴露 + 用户可配置风格 + 统一工具协议"的特殊工具模式。

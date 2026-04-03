# Tool.ts 深度拆解：工具协议总定义详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/Tool.ts`

## 2. 为什么这个文件值得深度拆解

因为它是整个工具系统的协议基础，定义了：

- ToolPermissionContext：工具权限上下文
- ToolUseContext：工具使用上下文
- ValidationResult：验证结果
- ToolDef：工具定义接口
- buildTool：工具构建函数

## 3. 核心类型拆解

### 3.1 ToolPermissionContext

工具权限上下文，包含：

- mode：当前模式
- additionalWorkingDirectories：额外工作目录
- alwaysAllowRules：总是允许规则
- alwaysDenyRules：总是拒绝规则
- alwaysAskRules：总是询问规则
- isBypassPermissionsModeAvailable：是否可绕过权限
- shouldAvoidPermissionPrompts：是否避免权限弹窗
- prePlanMode：plan 模式前的模式

### 3.2 ToolUseContext

工具使用上下文，包含：

- options：配置选项
- getAppState/setAppState：状态读写
- setToolJSX：设置工具 UI
- abortController：中断控制器
- messages：消息列表
- readFileState：文件读取状态
- 各种回调函数

### 3.3 ToolDef

工具定义接口，包含：

- name：工具名称
- searchHint：搜索提示
- maxResultSizeChars：最大结果大小
- description：工具描述
- inputSchema/outputSchema：输入输出 schema
- call：执行函数
- checkPermissions：权限检查
- validateInput：输入验证
- 各种 UI 渲染函数

## 4. buildTool() 函数拆解

### 4.1 作用

将工具定义对象转换为标准 ToolDef。

### 4.2 特点

- 类型安全
- 默认值填充
- 协议统一

## 5. 最值得学的几个设计点

### 5.1 协议是类型安全的

所有类型都有明确的 TypeScript 定义。

### 5.2 上下文是集中的

工具使用上下文集中在一个对象中。

### 5.3 构建函数是工厂模式的

使用工厂函数创建工具实例。

## 6. 初学者最该带走的一句话

> Tool.ts 的价值在于它展示了"类型安全协议 + 集中上下文 + 工厂模式"的工具定义模式。

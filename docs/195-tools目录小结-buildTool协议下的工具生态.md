# tools/ 目录小结：buildTool 协议下的工具生态

## 1. 到这里你应该能看到一个重复模式

我们刚刚拆解了 `tools/` 目录下的大量工具：

- BashTool（174）
- AgentTool（175）
- FileReadTool（176）
- FileWriteTool（177）
- GrepTool + GlobTool（178）
- TodoWriteTool（179）
- TaskCreate/TaskList（180）
- TaskStop/TaskExit（181）
- AskUserQuestionTool（182）
- FileEditTool（191）
- SkillTool（192）
- SendMessageTool（193）
- LSPTool + OutputStylesTool（194）

它们都在做同一件事：

> 通过 `buildTool({...})` 协议，把系统能力暴露给模型。

## 2. 这个协议的核心要素

每个工具都包含：

- `name`：工具名称
- `searchHint`：搜索提示
- `description`：工具描述
- `inputSchema`：输入 schema
- `outputSchema`：输出 schema
- `call(...)`：执行函数
- `checkPermissions(...)`：权限检查
- `validateInput(...)`：输入验证
- `renderToolUseMessage(...)`：UI 渲染
- `getToolUseSummary(...)`：摘要生成

## 3. 工具的分类

### 读取类

- FileReadTool
- GrepTool
- GlobTool
- LSPTool

### 写入类

- FileWriteTool
- FileEditTool

### 执行类

- BashTool
- AgentTool

### 任务类

- TodoWriteTool
- TaskCreateTool
- TaskListTool
- TaskStopTool
- TaskExitTool

### 交互类

- AskUserQuestionTool
- SendMessageTool

### 配置类

- OutputStylesTool
- SkillTool

## 4. 初学者最该带走的一句话

> 工具系统的核心不是"写很多函数"，而是先定义清楚一个工具对象的标准形状（`buildTool` 协议），然后让所有工具都遵守这个形状。

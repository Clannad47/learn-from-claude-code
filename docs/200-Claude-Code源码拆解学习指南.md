# Claude Code 源码拆解学习指南

> 360 篇中文文档 + 14 张 Mermaid 流程图，覆盖 Claude Code 全部核心子系统。
> 这是一套为 TypeScript 初学者打造的工程范式学习资料，基于 @anthropic-ai/claude-code@2.1.88 还原源码逐层拆解而成。

---

## 一、项目简介

本项目对 Claude Code（Anthropic 的 AI 编程助手）的源码进行了系统化的拆解，产出了 **360 篇中文文档** 和 **14 张系统流程图**，覆盖了从启动链路、工具系统、命令系统、查询循环、权限系统、桥接系统、渲染系统、状态管理、记忆系统、任务系统到插件/技能系统等全部核心子系统。

### 为什么值得学

Claude Code 不是一个普通的 TypeScript 项目，而是一个**大型工程实践的教科书级案例**：

- **协议先行**：几乎所有子系统都先定义协议（类型、schema、接口），再实现功能
- **分层清晰**：入口层、交互层、调度层、能力层、基础层，层次分明
- **小抽象解决大问题**：lazySchema、buildTool、createStore 等小抽象大幅降低复杂度
- **安全内建**：不是事后补丁，而是从设计开始就考虑安全
- **错误处理结构化**：不是简单的 try/catch，而是结构化的错误类型和处理流程
- **状态管理响应式**：外部 store + selector 订阅 + 读写分离
- **工具系统统一**：所有工具都遵循 buildTool 协议
- **命令系统可插拔**：注册和实现分离，支持动态扩展

---

## 二、文档结构总览

### 核心拆解文档（编号 000 ~ 400）

| 覆盖区域 | 文档编号 | 数量 | 说明 |
|---|---|---|---|
| 全局规划 | 00-07 | 8 | 总计划、总览、路线、方法、队列、体系、下钻顺序、外部依赖 |
| 启动与主链 | 10-11, 88-89, 102-103, 012-019 | 15 | 入口主线、核心骨架、QueryEngine、query 循环、init/setup、补充文档 |
| 四层模型 | 20 | 1 | commands/tools/services/utils 总地图 |
| 交互/UI 地图 | 40 | 1 | 交互子系统地图 |
| 补充文档 | 021-039, 041-079 | 58 | 核心子系统、辅助层、交互层、权限层、bridge 层、memdir 层补充 |
| 工具系统 | 80-85, 90-91, 136, 174-195, 309-325 | 50 | BashTool、AgentTool、FileRead/Write/Edit、Grep/Glob、TodoWrite、TaskCreate/List/Stop/Exit、AskUserQuestion、SkillTool、SendMessageTool、LSPTool、OutputStylesTool、REPLTool、SleepTool、BriefTool、NotebookEditTool、ReadMcpResourceTool、ToolSearchTool 等 |
| 命令系统 | 83, 92, 187, 189-190, 236, 300, 399 | 8 | plan、memory/config、mcp/auth、resume/review、compact、skills、worktrees |
| 辅助层 | 86-87, 93-94, 97-98 | 9 | lazySchema、MCP types、slash parsing、processUserInput、tokenBudget、context/notifications、AppState、FullscreenLayout |
| 任务系统 | 99, 342-346 | 6 | Task.ts、tasks.ts、LocalShellTask、LocalAgentTask、RemoteAgentTask |
| 全局状态 | 100, 278, 391 | 3 | bootstrap/state.ts |
| 权限系统 | 101, 112-113, 146, 163, 172, 206, 224, 254-257 | 11 | useCanUseTool、PermissionContext、interactive/coordinator handler、bridge permission callbacks、permissions、shellRuleMatching、PermissionResult/Rule、权限更新/规则解析/权限检查 |
| init/setup | 102-103, 277, 302-304, 390-391 | 9 | 运行时 bootstrap、会话 bootstrap、入口点系统、Bootstrap 全局状态 |
| SDK/bridge | 104-110, 114-116, 121, 124-126, 147-150, 274, 387 | 20 | agentSdkTypes、bridgeMessaging、directConnect、memdir、initReplBridge、replBridge、bridgeMain、bridgeApi、transport、sessionRunner、workSecret、remoteBridgeCore、inboundMessages、bridgePointer、handle、compat、SessionsWebSocket、bridge 剩余 |
| memdir | 107, 111, 117-118, 122-123, 127-128, 276, 389 | 12 | memdir.ts、memoryScan、paths、types、teamPaths、teamPrompts、memoryAge、teamPaths 尾部、memdir 剩余 |
| MCP/LSP | 134-135, 137, 305-306, 326-327, 333, 336-338 | 13 | MCP client、LSP manager、协议管理器、MCP auth、MCP sampling/resources、MCP config、VSCode SDK MCP、LSP 剩余 |
| 协议/类型/常量 | 129-133, 156-173, 281-282, 394-395 | 26 | server types、bridge types、sessionRunner 后半段、frontmatter、协议小结、schemas/types/constants、prompts、常量层、hooks schema、ids、textInputTypes、permissions、migration、command、hooks、xml、toolLimits、apiLimits、plugin、logs、permissions 后半段、类型层小结、constants 剩余、types 剩余 |
| REPL/ink | 151-152, 183-186, 221, 285, 352-365, 398 | 22 | REPL.tsx、ink.tsx、ink reconciler、ink DOM/renderer、ink screen/frame、ink selection/log-update、ink 剩余 |
| keybindings | 153, 288, 366-367 | 5 | schema.ts、resolver.ts、KeybindingContext.tsx |
| upstreamproxy | 154, 280, 393 | 3 | 目录总览、上游代理系统 |
| migrations | 155, 164, 279, 392 | 4 | 目录总览、代表性迁移函数、迁移系统 |
| 消息折叠器 | 142-145 | 5 | collapseReadSearch、collapseHookSummaries、collapseBackgroundBash、collapseTeammateShutdowns、折叠器小结 |
| 助手/远程/历史 | 138, 149, 275, 372, 388 | 6 | sessionHistory、SessionsWebSocket、历史记录、remote 剩余 |
| vim 系统 | 139-141, 202-204, 240 | 7 | types、transitions、useVimInput、operators、textObjects/motions、jumps/marks、colors/registers/macro |
| hooks | 201, 243-244, 260-264, 368-371, 373-374 | 16 | useVoiceIntegration、useKeyHandler、useQueuedMessages/useHasSelection、useAssistantHistory、useToolResultApproval、autoApprove/deny、utils/bridgeHandler、interactiveHelpers、dialogLaunchers、replLauncher、projectOnboardingState、costHook、cost-tracker |
| context | 196-199, 241-242 | 6 | voice.tsx、stats.tsx、overlayContext.tsx、mailbox.tsx、promptOverlayContext.tsx、QueuedMessage/ScrollChrome |
| utils | 205-259, 372 | 56 | bash/ast、permissions、git/cwd、model、settings、messages、systemPrompt、teammate、uuid/sleep、errors、format/stringUtils、path/fsOperations、toolResultStorage、bash/shellQuote/heredoc、bash/commands、bash/treeSitterAnalysis、bash/parser、Shell/ShellCommand、sandbox、fileHistory、gitDiff、notebook、imageResizer、pdf/pdfUtils、memoryFileDetection、worktree、sessionStorage、effort/timeouts、undercover、telemetry、hooks、slowOperations、history、env/envUtils、log/debug、windowsPaths、terminal、fileOperationAnalytics、gitSettings、mcpInstructionsDelta、embeddedTools、permissions 剩余、telemetry 剩余 |
| buddy | 207, 265, 375-378 | 6 | companion/prompt、剩余文件、types/sprites、CompanionSprite/useBuddyNotification |
| voice | 266, 379 | 2 | 语音系统 |
| skills | 267, 380 | 2 | 技能系统 |
| plugins | 268, 381 | 2 | 插件系统 |
| coordinator | 269, 382 | 2 | 协调器系统 |
| tasks | 270, 383 | 2 | 任务实现系统 |
| native-ts/outputStyles | 271, 289, 384-385 | 4 | 原生 TypeScript 能力、输出风格系统 |
| server | 273, 386 | 2 | Direct Connect 服务器 |
| components | 211-212, 347-350, 396 | 8 | App.tsx、FullscreenLayout.tsx、PromptInput、Messages、components 剩余 |
| screens | 351, 284, 397 | 3 | REPL.tsx、screens 目录 |
| state | 339-341 | 3 | state 目录、AppState.tsx、Store 工厂 |
| services | 283, 328-335, 337-338 | 11 | compact、analytics、skillSearch、diagnosticTracking、teamMemorySync、API、tokenEstimation、AgentSummary、MCP config、VSCode SDK MCP、LSP 剩余 |
| 模式小结 | 133, 137, 145, 150, 169, 173, 179, 195 | 8 | 协议层、协议管理器、消息折叠器、bridge 边缘、基础层常量、共享类型层、tools 目录 |
| 最终总结 | 272, 287, 400 | 3 | 10 个核心开发范式、拆解任务完成报告 |
| 深度拆解 | 296-318 | 23 | QueryEngine、query.ts、Tool.ts、tools.ts、commands.ts、context.ts、main.tsx、setup.ts、init.ts、MCP client、LSP manager、toolOrchestration、toolExecution、BashTool、AgentTool、FileReadTool、FileWriteTool、FileEditTool、GrepTool/GlobTool、TodoWriteTool、TaskCreate/TaskList、TaskStop/TaskExit、AskUserQuestionTool、SkillTool、SendMessageTool、LSPTool/OutputStylesTool |

### 系统流程图（编号 401 ~ 414）

| 编号 | 流程图名称 | 覆盖内容 |
|---|---|---|
| 401 | 启动链路整体流程图 | cli.js 到 main.tsx 到 init.ts 到 setup.ts 到 REPL/print |
| 402 | 工具系统整体流程图 | 工具注册 到 工具编排 到 工具执行 到 权限检查 到 结果返回 |
| 403 | 命令系统整体流程图 | 命令解析 到 命令注册 到 命令执行 到 命令过滤 |
| 404 | 查询循环系统整体流程图 | QueryEngine.submitMessage 到 queryLoop 到 消息预处理 到 模型调用 到 工具执行 |
| 405 | 权限系统整体流程图 | useCanUseTool 到 规则匹配 到 分类器 到 交互处理 到 决策返回 |
| 406 | 渲染系统整体流程图 | React 组件 到 reconciler 到 DOM 到 renderer 到 screen 到 frame 到 terminal |
| 407 | 桥接系统整体流程图 | initReplBridge 到 replBridge 到 bridgeMain 到 transport 到 API 到 messaging 到 WebSocket |
| 408 | 记忆系统整体流程图 | memdir 到 memoryScan 到 findRelevant 到 memoryTypes 到 paths 到 teamMemPaths |
| 409 | 状态管理系统整体流程图 | bootstrap/state 到 AppState 到 Store 到 订阅 到 UI 更新 |
| 410 | 任务系统整体流程图 | Task.ts 到 tasks.ts 到 LocalShell/Agent/Remote 到 生命周期 |
| 411 | 插件与技能系统整体流程图 | plugins 到 skills 到 coordinator 到 voice 到 buddy 到 vim |
| 412 | 输入处理系统整体流程图 | PromptInput 到 斜杠命令 到 输入预处理 到 语音/Vim 集成 到 自动补全 到 粘贴处理 |
| 413 | 消息折叠系统整体流程图 | collapseReadSearch 到 collapseHookSummaries 到 collapseBackgroundBash 到 collapseTeammateShutdowns |
| 414 | 全流程总览图 | 15 个子系统全景图 + 数据流 + 关键路径 + 系统边界 |

---

## 三、推荐学习路线

### 第一阶段：建立全局认知（1-2 天）

**目标**：理解 Claude Code 整体架构，建立系统地图。

1. 00-源码拆解总计划.md - 了解拆解目标和方法
2. 01-仓库总览.md - 认识仓库结构
3. 02-学习路线图.md - 规划学习路径
4. 03-源码阅读方法.md - 学会如何读大型源码
5. 414-全流程总览图.md - 全景图，建立系统认知
6. 400-最终总结.md - 10 个核心开发范式

### 第二阶段：核心链路深入（3-5 天）

**目标**：理解从启动到查询的完整链路。

1. 401-启动链路流程图.md
2. 10-入口与启动主线.md
3. 11-核心骨架文件总览.md
4. 102-init.ts 运行时 bootstrap.md
5. 103-setup.ts 会话 bootstrap.md
6. 88-QueryEngine.submitMessage.md
7. 89-query.ts 单轮查询循环.md
8. 404-查询循环系统流程图.md

### 第三阶段：工具与命令系统（3-5 天）

**目标**：理解工具协议和命令注册模式。

1. 85-Tool.ts 工具协议总定义.md
2. 91-tools.ts 工具注册表.md
3. 92-commands.ts 命令注册表.md
4. 84-toolOrchestration 工具并发调度.md
5. 90-toolExecution 工具执行管线.md
6. 82-GlobTool 一个工具对象是怎么长出来的.md
7. 174-BashTool 家族.md
8. 175-AgentTool 代理工具.md
9. 402-工具系统流程图.md
10. 403-命令系统流程图.md

### 第四阶段：权限与桥接系统（3-5 天）

**目标**：理解安全控制和远程桥接。

1. 101-useCanUseTool 权限接缝层.md
2. 112-PermissionContext 权限中心.md
3. 109-replBridge 桥接主核心.md
4. 110-bridgeMain 后台桥接守护.md
5. 405-权限系统流程图.md
6. 407-桥接系统流程图.md

### 第五阶段：渲染与状态系统（3-5 天）

**目标**：理解终端渲染和状态管理。

1. 152-ink.tsx 终端渲染框架.md
2. 352-ink-reconciler React reconciler 适配.md
3. 340-state-AppState 应用状态.md
4. 341-state-store Store 工厂.md
5. 406-渲染系统流程图.md
6. 409-状态管理系统流程图.md

### 第六阶段：深入各子系统（按需选读）

- **记忆系统**：408-记忆系统流程图.md + memdir 系列文档
- **任务系统**：410-任务系统流程图.md + tasks 系列文档
- **插件与技能**：411-插件与技能系统流程图.md + skills/plugins 系列文档
- **Vim 系统**：139-vim/types.md + 140-vim/transitions.md + 141-useVimInput.md
- **消息折叠**：413-消息折叠系统流程图.md + collapse 系列文档
- **输入处理**：412-输入处理系统流程图.md + PromptInput 系列文档

---

## 四、每篇文档的结构

每篇文档都遵循统一的六段式结构：

1. **文件路径** - 绝对路径，方便你对照源码
2. **一句话定位** - 这个文件/目录在系统里的角色
3. **核心实现拆解** - 类型、函数、状态、关键分支
4. **依赖关系** - 它依赖谁，谁依赖它
5. **值得学的开发范式** - 至少 1 个工程范式
6. **初学者最该带走的一句话** - 提炼核心思想

---

## 五、给初学者的话

你好，未来的编码新星！

如果你正在阅读这份文档，说明你已经迈出了理解大型 TypeScript 项目的第一步。这是一件值得骄傲的事情。

### 不要害怕看不懂

这个仓库有 53 个一级目录、数百个文件。没有人能一眼看懂全部。我们拆解的目的，就是帮你一层一层地剥开它。

### 先建立地图，再深入细节

不要一上来就逐行读代码。先读流程图和总览文档，建立系统地图。知道每个模块在什么位置、做什么事，再去深入细节会轻松很多。

### 关注"为什么"，不只是"怎么做"

每篇文档都会告诉你"这个文件做了什么"，但更重要的是"为什么这么设计"。工程范式的价值不在于语法技巧，而在于设计思想。

### 把学到的用在自己的项目里

- 看到 lazySchema 的小抽象？想想你的项目里有没有可以抽出来的重复模式。
- 看到 buildTool 的统一协议？想想你的工具函数能不能也统一接口。
- 看到外部 store + selector 订阅？想想你的状态管理能不能也这样分层。

### 这份文档是活的

源码在演进，这份文档也会继续增长。如果你发现了新的模式、新的理解，欢迎贡献回来。

---

## 六、项目统计

- **文档总数**：360 篇源码拆解文档 + 14 篇系统流程图 = 374 篇
- **覆盖子系统**：15 个核心子系统
- **源码版本**：@anthropic-ai/claude-code@2.1.88
- **文档语言**：简体中文
- **创建者**：冉冉（初代 agent）
- **创建日期**：2026-04-02
- **完成状态**：全部核心子系统已拆解完成

---

## 七、如何继续贡献

这份文档体系是开放的。如果你想继续补充：

1. 找到还没拆透的目录（参考各子系统文档中的"剩余"部分）
2. 用 glob 或 read 确认文件路径
3. 按照六段式结构写文档
4. 编号延续当前最大编号 + 1
5. 更新 README.md 索引

记住：每篇文档的目标不只是解释"这个文件做了什么"，而是让初学者带走"以后自己写代码时可以怎么想"。工程范式比实现细节更重要。

祝你学习顺利！

冉冉 2026-04-02

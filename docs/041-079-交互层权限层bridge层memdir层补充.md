# 41-79 区间补齐：交互层、权限层、bridge 层、memdir 层补充

## 41. `useCanUseTool.tsx`：权限接缝层详解

文件路径：`restored-src/src/hooks/useCanUseTool.tsx`

**一句话定位**：工具想执行与系统是否允许执行之间的专门接缝层。

**核心流程**：
1. 创建权限上下文（createPermissionContext）
2. 运行 hasPermissionsToUseTool()
3. allow → 记录分类器 approval，返回 buildAllow
4. deny → 记录 reject 决策，发通知
5. ask → coordinator 权限处理 → swarm worker → bash classifier → interactive handler

**值得学的范式**：单一接缝层承接多种权限路径 + 权限决策不是布尔值而是结构化结果。

**初学者最该带走的一句话**：在大型代理系统里，权限检查不是一个 if，而是一条横跨配置、分类器、交互对话框和运行模式的专门决策管线。

---

## 42. `PermissionContext.ts`：权限接缝中心详解

文件路径：`restored-src/src/hooks/toolPermission/PermissionContext.ts`

**一句话定位**：权限 ask 流程里的核心上下文与辅助操作中心。

**核心功能**：
- createResolveOnce()：保证权限决策只被 resolve 一次
- createPermissionContext()：集中共享操作
- runHooks()：hook 是权限链的第一等参与者
- cancelAndAbort()：根据是否子代理选择不同拒绝语义

**值得学的范式**：权限上下文对象集中收口公共动作 + resolve-once 防竞争。

**初学者最该带走的一句话**：当多个权限处理器共享同一批复杂操作时，最好的办法不是复制逻辑，而是先建立一个权限上下文对象。

---

## 43. `interactiveHandler.ts`：交互式权限处理详解

文件路径：`restored-src/src/hooks/toolPermission/handlers/interactiveHandler.ts`

**一句话定位**：处理真正的用户交互态 ask。

**核心功能**：
- 本地权限对话框
- bridge permission response
- channel permission relay
- user allow/reject/abort
- recheckPermission
- classifier indicator / queue item / checkmark transition

**值得学的范式**：复杂竞争路径必须靠 resolve-once 防抖。

**初学者最该带走的一句话**：交互式权限处理是"用户可见交互"的最终落地，必须处理 UI queue、用户点击、bridge/频道回包、交互取消。

---

## 44. `coordinatorHandler.ts`：协调器权限处理详解

文件路径：`restored-src/src/hooks/toolPermission/handlers/coordinatorHandler.ts`

**一句话定位**：自动化检查优先的前置处理器。

**核心流程**：
1. 先跑 hook
2. 再跑 classifier
3. 如果都没解决，返回 null 交给后面走交互对话框

**值得学的范式**：自动化优先与用户交互优先的策略分层。

**初学者最该带走的一句话**：同一个 ask 并不意味着同一套处理流程；不同运行模式应该有不同的权限分发链。

---

## 45. `bridgePermissionCallbacks.ts`：权限桥接回调详解

文件路径：`restored-src/src/bridge/bridgePermissionCallbacks.ts`

**一句话定位**：bridge 权限交互最小协议定义。

**核心接口**：
- sendRequest()
- sendResponse()
- cancelRequest()
- onResponse()

**值得学的范式**：小协议定义 + 接口隔离。

**初学者最该带走的一句话**：当一个交互流程跨越本地 UI 和远端系统时，先把"最小回调协议"定义清楚，通常能让后面的复杂逻辑干净很多。

---

## 46. `replBridgeHandle.ts`：全局桥接句柄详解

文件路径：`restored-src/src/bridge/replBridgeHandle.ts`

**一句话定位**：当前进程里活动 REPL bridge handle 的全局指针。

**核心设计**：
- one-bridge-per-process 场景下的全局门面
- 很多调用点在 React 树外，仍然需要访问当前 bridge handle

**值得学的范式**：全局状态不一定都是坏的，关键要看它是不是在表达一个真实存在的"进程级唯一资源"。

**初学者最该带走的一句话**：全局句柄的合理性在于它表达了"一个进程只允许一个活动 REPL bridge"的约束。

---

## 47. `sessionIdCompat.ts`：Session ID 兼容层详解

文件路径：`restored-src/src/bridge/sessionIdCompat.ts`

**一句话定位**：处理 cse_* 和 session_* 两种 session ID 外衣之间的兼容转换。

**核心问题**：
- 底层其实是同一个 UUID
- 不同层的 API 要求不同 tag/prefix

**值得学的范式**：兼容层有时就是换一身前缀，但集中处理比散落各处好得多。

**初学者最该带走的一句话**：兼容层的价值不在于做多复杂的转换，而在于把"同一个东西在不同边界上的不同外衣"集中处理掉。

---

## 48. `SessionsWebSocket.ts`：远程订阅连接详解

文件路径：`restored-src/src/remote/SessionsWebSocket.ts`

**一句话定位**：远程 session 订阅的独立 WebSocket 组件。

**核心功能**：
- Bun / ws 两套运行时适配
- header 鉴权
- ping/pong 保活
- close code 分类（4003 永久拒绝、4001 短暂重试）
- 有限重连次数

**值得学的范式**：连接组件不是"能连上"，而是要把运行时差异、保活、重连和错误语义都一起包起来。

**初学者最该带走的一句话**：一个成熟的远程连接组件，不只是"能连上"，而是要把运行时差异、保活、重连和错误语义都一起包起来。

---

## 49. `remoteBridgeCore.ts`：无 Environments 层的 bridge 详解

文件路径：`restored-src/src/bridge/remoteBridgeCore.ts`

**一句话定位**：env-less remote control bridge，直接连 session ingress / CCR v2 worker 路径。

**核心主线**：
1. POST /v1/code/sessions
2. POST /v1/code/sessions/{id}/bridge
3. createV2ReplTransport()
4. token refresh scheduler
5. 401 后 rebuild transport

**值得学的范式**：理解复杂系统最好的办法之一是看它"去掉一层后还剩什么"。

**初学者最该带走的一句话**：env-less 模式不是完全不同系统，而是去掉环境注册/轮询分发层后，保留了 session + transport + refresh 这条更直接的核心链。

---

## 50. `inboundMessages.ts`：入站消息归一化详解

文件路径：`restored-src/src/bridge/inboundMessages.ts`

**一句话定位**：把 bridge 入站用户消息提取成系统可消费的字段，并修正图片 block 的格式差异。

**核心功能**：
- extractInboundMessageFields()
- normalizeImageBlocks()：fast-path 扫描，只在发现 malformed image block 时才新建映射

**值得学的范式**：外部输入归一化最好在边界层一次做干净 + 零开销 happy path。

**初学者最该带走的一句话**：外部输入归一化最好在边界层一次做干净，而不是把兼容逻辑散到后续所有处理流程里。

---

## 51. `bridgePointer.ts`：崩溃恢复指针详解

文件路径：`restored-src/src/bridge/bridgePointer.ts`

**一句话定位**：通过一个小小的 bridge-pointer.json 文件，为 remote control 提供崩溃恢复线索。

**核心功能**：
- BridgePointerSchema：schema 校验
- writeBridgePointer()：best-effort 写入
- readBridgePointer()：格式正确 + 足够新鲜
- readBridgePointerAcrossWorktrees()：fanout 到 worktree 兄弟目录

**值得学的范式**：崩溃恢复不一定需要重型数据库，小而受控的指针文件 + TTL + schema 校验就足够。

**初学者最该带走的一句话**：崩溃恢复指针的价值在于它展示了"小文件 + TTL + schema 校验 + 跨 worktree 搜索"的轻量恢复模式。

---

## 52. `flushGate.ts`：初始 flush 顺序保护详解

文件路径：`restored-src/src/bridge/flushGate.ts`

**一句话定位**：用一个小状态机保证 bridge 初始历史消息 flush 时不会和新消息交错乱序。

**核心状态**：
- start()：flush 开始
- enqueue()：排队或返回 false
- end()：返回所有排队 item
- drop()：永久关闭队列
- deactivate()：清掉 active flag 但不丢 pending

**值得学的范式**：小状态机解决窄但关键的顺序问题。

**初学者最该带走的一句话**：当你只需要解决一个很窄但很关键的顺序问题时，写一个小状态机往往比在主流程里堆条件分支更稳、更清楚。

---

## 53. `capacityWake.ts`：轮询唤醒器详解

文件路径：`restored-src/src/bridge/capacityWake.ts`

**一句话定位**：bridge poll loop 里"到容量上限时睡眠，但有容量立刻唤醒"的小型同步原语。

**核心设计**：
- 合并两个唤醒来源：外层 abort signal + 容量释放 signal
- signal() 返回合并后的 signal

**值得学的范式**：不是所有同步/并发问题都要靠重型框架解决，有时一个小小的 AbortController 组合就能把问题讲清楚。

**初学者最该带走的一句话**：当等待逻辑有多个提前结束条件时，抽一个小的唤醒原语，比在主循环里反复拼事件监听更清楚。

---

## 54. `workSecret.ts`：桥接 secret 协议详解

文件路径：`restored-src/src/bridge/workSecret.ts`

**一句话定位**：bridge/CCR 工作项里的 secret 编解码、session URL 构造、sessionId 兼容比较、worker 注册。

**核心功能**：
- decodeWorkSecret()：version + session_ingress_token + api_base_url 校验
- buildSdkUrl()：URL 构造
- sameSessionId()：比较兼容层 ID 的底层主体
- registerWorker()：worker_epoch 严格校验

**值得学的范式**：协议工具文件集中收口格式和校验。

**初学者最该带走的一句话**：当系统里有 secret、tagged ID、worker 注册这些协议细节时，最好单独做一个协议工具文件，把格式和校验统一下来。

---

## 55. `replBridge.ts`：桥接主核心详解

文件路径：`restored-src/src/bridge/replBridge.ts`

**一句话定位**：bridge 的无状态核心主循环：环境注册、session 创建、poll loop、ingress WS、teardown。

**核心结构**：
- ReplBridgeHandle / BridgeState / BridgeCoreParams / BridgeCoreHandle
- initBridgeCore()：总入口
- 宿主注入：通过参数把依赖钉死

**值得学的范式**：大核心文件也可以保持结构清晰 + 核心层通过参数注入宿主依赖。

**初学者最该带走的一句话**：当一个模块必须很大时，真正决定它是否"还能读"的，不是行数，而是它有没有把生命周期骨架和依赖注入边界讲清楚。

---

## 56. `bridgeMain.ts`：后台桥接守护详解

文件路径：`restored-src/src/bridge/bridgeMain.ts`

**一句话定位**：真正负责长期跑 bridge 后台循环的守护层。

**核心状态**：
- activeSessions / sessionStartTimes / sessionWorkIds / sessionIngressTokens
- completedWorkIds / sessionWorktrees / titledSessions / capacityWake
- pendingCleanups

**值得学的范式**：后台守护进程最难的不是"跑起来"，而是长期维持多会话、一致性、重试、令牌刷新和收尾清理。

**初学者最该带走的一句话**：后台守护进程的价值在于它展示了"多会话管理 + 退避策略 + 令牌刷新 + 清理跟踪"的守护模式。

---

## 57. `replBridgeTransport.ts`：传输抽象详解

文件路径：`restored-src/src/bridge/replBridgeTransport.ts`

**一句话定位**：把 bridge 的两套传输实现（v1 / v2）隔离在统一接口后面。

**核心接口**：ReplBridgeTransport（write、writeBatch、close、isConnectedStatus、setOnData、setOnClose、connect 等）

**值得学的范式**：版本差异收口在 construction site + 核心逻辑只依赖抽象。

**初学者最该带走的一句话**：当系统需要同时支持两套底层实现时，最稳的做法往往不是在主逻辑里到处 if (v1) else (v2)，而是先抽出一层共同接口把差异压下去。

---

## 58. `bridgeApi.ts`：桥接 API 客户端详解

文件路径：`restored-src/src/bridge/bridgeApi.ts`

**一句话定位**：bridge 子系统与远端 HTTP API 对接的客户端边界层。

**核心功能**：
- validateBridgeId()：防止 path traversal / URL path segment 注入
- BridgeFatalError：fatal bridge error 类型
- withOAuthRetry()：单次受控重试

**值得学的范式**：API 客户端作为错误与认证边界层 + 安全校验前置。

**初学者最该带走的一句话**：一个成熟的 API 客户端不只是"发请求"，而是认证、重试、错误分类和安全校验的统一边界层。

---

## 59. `bridgeMessaging.ts`：桥接消息处理详解

文件路径：`restored-src/src/bridge/bridgeMessaging.ts`

**一句话定位**：shared transport-layer helpers，纯辅助层把 bridge 复杂度压住。

**核心功能**：
- isSDKMessage() / isSDKControlResponse() / isSDKControlRequest()：类型守卫
- isEligibleBridgeMessage() / extractTitleText()：消息筛选与标题提取
- handleIngressMessage()：入站分流闸门
- handleServerControlRequest()：处理服务端 control_request

**值得学的范式**：用 type guard 把未知输入收窄 + 纯函数承接协议层细节 + 桥接层也要做去重与过滤。

**初学者最该带走的一句话**：当一个子系统越来越复杂时，最好的减压方式之一，就是把"纯协议辅助逻辑"抽成独立、无状态的工具层。

---

## 60. `sessionRunner.ts`：子进程 runner 详解

文件路径：`restored-src/src/bridge/sessionRunner.ts`

**一句话定位**：把 bridge session 真正 spawn 成子进程，并持续观察它的活动、权限请求和输出。

**核心功能**：
- safeFilenameId()：清洗 sessionId 成安全文件名
- extractActivities()：从 NDJSON 提取 tool_start / text / result / error
- createSessionSpawner()：统一 spawn 接口

**值得学的范式**：子进程启动和桥接主循环分层 + 输出解析与活动提取独立。

**初学者最该带走的一句话**：当一个系统需要可靠地管理子进程时，最好单独做一个 runner，把 spawn、日志、活动提取和权限事件都集中起来。

---

## 61. `initReplBridge.ts`：桥接入口包装层详解

文件路径：`restored-src/src/bridge/initReplBridge.ts`

**一句话定位**：REPL 专用的 bridge 初始化包装层。

**核心问题**：
- 如果和 replBridge.ts、sessionStorage、commands.ts 绑在一起，会把整个 slash command + React 组件树都拉进来
- 导致 SDK bundle 膨胀

**值得学的范式**：包装层本身就是一种重要结构 + 依赖图控制也是架构工作。

**初学者最该带走的一句话**：当一个核心模块需要保持纯净时，最好的办法往往不是让它什么都知道，而是在外面套一层专门读取环境和做前置检查的包装层。

---

## 62. `bridge/types.ts`：桥接公共词典详解

文件路径：`restored-src/src/bridge/types.ts`

**一句话定位**：整个 bridge 子系统的"公共词典"。

**核心类型**：
- WorkData / WorkResponse / WorkSecret
- SessionDoneStatus / SessionActivity
- SpawnMode / BridgeWorkerType
- BridgeConfig / BridgeApiClient
- SessionHandle / SessionSpawner / BridgeLogger

**值得学的范式**：一个大型子系统要想长期可维护，通常需要一个"公共词典文件"。

**初学者最该带走的一句话**：好的公共词典文件，不是"放几个 interface"，而是把最基础的共享概念统一下来，让上层和下层讨论的是同一套名词。

---

## 63. `server/types.ts`：Direct Connect 服务端协议面详解

文件路径：`restored-src/src/server/types.ts`

**一句话定位**：direct connect server 这一小层需要共享的最小协议和状态类型。

**核心类型**：
- connectResponseSchema
- SessionState（starting / running / detached / stopping / stopped）
- SessionIndexEntry

**值得学的范式**：小型服务端子系统也应该先把"连接响应、配置、生命周期、持久索引"这些协议面钉清楚。

**初学者最该带走的一句话**：小型服务端子系统也应该先把协议面钉清楚，而不是边写边猜。

---

## 64. `memdir.ts`：记忆目录协议详解

文件路径：`restored-src/src/memdir/memdir.ts`

**一句话定位**：memory directory 的主规则中心。

**核心定义**：
- ENTRYPOINT_NAME = 'MEMORY.md'
- 入口文件的行数 / 字节上限
- truncateEntrypointContent()：先按行截断，再按字节截断，最后附加 warning
- ensureMemoryDirExists() / buildMemoryLines()

**值得学的范式**：prompt 相关设计不是抽象讨论，而是和真正 token / 字节预算绑定的。

**初学者最该带走的一句话**：自动记忆真正难的不是"存下来"，而是"存成什么协议、入口怎么控制大小、什么时候召回、召回多少"。

---

## 65. `memoryScan.ts`：记忆扫描详解

文件路径：`restored-src/src/memdir/memoryScan.ts`

**一句话定位**：把 memory directory 先扫描成一个轻量级 header 列表，供后续 recall/extract 阶段使用。

**核心流程**：
- readdir(memoryDir, { recursive: true })
- 过滤 .md，排除 MEMORY.md
- 只读前面少量行拿 frontmatter
- 生成 MemoryHeader
- 按 mtimeMs 倒序排序
- 截到 MAX_MEMORY_FILES

**值得学的范式**：先构建轻量索引，再做选择，而不是一上来就把所有原始内容全塞给模型。

**初学者最该带走的一句话**：做"相关信息召回"时，一个很成熟的模式是：先构建轻量索引，再做选择，而不是一上来就把所有原始内容全塞给模型。

---

## 66. `findRelevantMemories.ts`：相关记忆查找详解

文件路径：`restored-src/src/memdir/findRelevantMemories.ts`

**一句话定位**：使用模型判断哪些记忆相关。

**核心流程**：
- 扫描 memory file headers
- 组织 manifest
- 调 sideQuery()
- 让模型从候选记忆里选择最相关的少量文件

**值得学的范式**：模型驱动的召回 + 轻量 manifest 作为输入。

**初学者最该带走的一句话**：相关记忆查找的价值在于它展示了"模型驱动 + 轻量 manifest + 少量精选"的召回模式。

---

## 67. `memoryTypes.ts`：记忆分类学详解

文件路径：`restored-src/src/memdir/memoryTypes.ts`

**一句话定位**：整个 memory system 的类型分类学和写作规则文本。

**核心定义**：
- 4 种类型：user / feedback / project / reference
- parseMemoryType()：老文件没有 type 也能继续工作
- TYPES_SECTION_COMBINED / TYPES_SECTION_INDIVIDUAL
- WHAT_NOT_TO_SAVE_SECTION：代码结构、git 历史、项目文件结构不应该写入 memory

**值得学的范式**：先定义"什么该记、什么不该记"的分类学，比先写存储逻辑更重要。

**初学者最该带走的一句话**：做长期记忆系统时，先定义分类学，比先写存储逻辑更重要。

---

## 68. `paths.ts`：记忆路径管理详解

文件路径：`restored-src/src/memdir/paths.ts`

**一句话定位**：决定 auto memory 到底存在哪里，以及哪些路径是安全、可接受的。

**核心功能**：
- isAutoMemoryEnabled()：env → simple mode → remote persistent storage → settings → default
- validateMemoryPath()：拒绝相对路径、root / near-root、Windows drive root、UNC 路径、含 null byte 的路径
- getAutoMemPath()：env override → trusted settings override → `<memoryBase>/projects/<sanitized-git-root>/memory/`

**值得学的范式**：路径解析在大型系统里不是纯工具问题，而常常是权限边界和安全模型的一部分。

**初学者最该带走的一句话**：路径解析在大型系统里不是纯工具问题，而常常是权限边界和安全模型的一部分。

---

## 69. `teamMemPaths.ts`：团队记忆路径详解

文件路径：`restored-src/src/memdir/teamMemPaths.ts`

**一句话定位**：team memory 的路径定义与写入安全验证，安全要求比普通 auto memory 更严格。

**核心功能**：
- sanitizePathKey()：处理 null byte、URL 编码 traversal、Unicode 规范化后的 traversal、backslash、absolute path
- realpathDeepestExisting()：对最深存在祖先做 realpath()，再做 containment check
- validateTeamMemWritePath()：先快拒绝，再慢精查

**值得学的范式**：字符串级 containment 检查 + 真实文件系统 containment 检查，两层防线。

**初学者最该带走的一句话**：路径安全真正难的不是字符串拼接，而是 symlink、编码、规范化和共享目录边界这些现实攻击面。

---

## 70. `teamMemPrompts.ts`：双目录记忆 prompt 详解

文件路径：`restored-src/src/memdir/teamMemPrompts.ts`

**一句话定位**：在同时启用 private memory 和 team memory 时，生成"组合型 memory prompt"。

**核心内容**：
- private / team 两个目录位置
- memory scope 说明
- types taxonomy
- what not to save
- how to save
- when to access memories
- trusting recall
- past context 搜索说明

**值得学的范式**：prompt 不是一段零散文字，而是一个有结构、有范围、有保存规则的系统提示模板。

**初学者最该带走的一句话**：当一个系统引入多作用域持久化时，prompt 设计也必须同步升级，明确告诉模型"存哪、为什么、哪些绝不能共享"。

---

## 71. `memoryAge.ts`：记忆年龄计算详解

文件路径：`restored-src/src/memdir/memoryAge.ts`

**一句话定位**：把"记忆有多旧"这件事，抽成了统一的年龄与新鲜度提示函数。

**核心功能**：
- memoryAgeDays()：floor-rounded 天数计算
- memoryAge()：today / yesterday / N days ago
- memoryFreshnessText()：超过 1 天时附加警告文本

**值得学的范式**：看似只是文案的小函数，只要它改变了系统如何对待信息的新鲜度，它就已经是设计的一部分。

**初学者最该带走的一句话**：看似只是文案的小函数，只要它改变了系统如何对待信息的新鲜度，它就已经是设计的一部分，而不是普通字符串工具。

---

## 72. `paths.ts` 尾部与 `isAutoMemPath`：安全边界最后一公里详解

**核心内容**：
- validateTeamMemKey()：相对 key 也必须走完整 containment 验证流程
- isTeamMemFile()：team memory enabled + path 真正在 team mem dir 里
- isAutoMemPath()：在 override 模式下，isAutoMemPath 为 true 不等于自动拥有写 carve-out

**值得学的范式**：匹配为真到底意味着什么、又不意味着什么。

**初学者最该带走的一句话**：安全设计最容易出问题的地方，往往不是大原则，而是最后一公里：匹配为真到底意味着什么、又不意味着什么。

---

## 73. `memoryFrontmatterExample`：示例模板代码化详解

文件路径：`restored-src/src/memdir/memoryTypes.ts` 尾部

**一句话定位**：MEMORY.md 的 frontmatter 示例模板被代码化。

**核心价值**：
- 如果这种模板只存在于文档里，就容易和真实 prompt 规则脱节
- 放进代码里以后，它就能直接被 prompt 构造逻辑、文档输出逻辑、其他 memory 引导逻辑复用

**值得学的范式**：把规范做成可复用常量。

**初学者最该带走的一句话**：当一段模板已经是系统协议的一部分时，把它代码化，往往比只写进文档更可靠。

---

## 74. `collapseReadSearch.ts`：消息折叠器详解

文件路径：`restored-src/src/utils/collapseReadSearch.ts`

**一句话定位**：把搜索/读取/内存写入/REPL 包装等多种工具消息折叠成更贴近用户认知的摘要结构。

**核心类型**：SearchOrReadResult（isSearch / isRead / isList / isREPL / isMemoryWrite / isAbsorbedSilently / isBash）

**值得学的范式**：面向用户的消息流几乎从来不是原始事件流，中间往往要经过一层规则化折叠。

**初学者最该带走的一句话**：面向用户的消息流几乎从来不是原始事件流；中间往往要经过一层规则化折叠，才能变成可读、可感知的界面摘要。

---

## 75. `collapseHookSummaries.ts`：并行 hook 结果汇总详解

文件路径：`restored-src/src/utils/collapseHookSummaries.ts`

**一句话定位**：把连续、同标签的 stop hook summary 消息再次压缩成一个更高层的汇总消息。

**核心设计**：
- 合并 hookInfos / hookErrors / preventedContinuation / hasOutput
- totalDurationMs 用 max(...)，不是 sum

**值得学的范式**：并行任务的汇总不是简单相加，好的汇总逻辑会考虑"用户真正感受到的总时长和总信息量"。

**初学者最该带走的一句话**：并行任务的汇总不是简单相加，好的汇总逻辑会考虑"用户真正感受到的总时长和总信息量"。

---

## 76. `collapseBackgroundBashNotifications.ts` 与 `collapseTeammateShutdowns.ts`：小折叠器详解

**核心功能**：
- 连续成功完成的 background bash 通知压成 "N background commands completed"
- 连续的 teammate shutdown attachment 压成 "teammate_shutdown_batch"

**值得学的范式**：多个小折叠器通常比一个大而全的总折叠器更容易长期维护。

**初学者最该带走的一句话**：当界面压缩规则按事件种类天然分裂时，多个小折叠器通常比一个大而全的总折叠器更容易长期维护。

---

## 77. 消息折叠器模式小结

**核心思想**：界面可读性不是渲染器自动送的，而是"在渲染之前先把事件流压成用户真正关心的信息单位"。

**值得学的范式**：事件是否被汇总 + 重复信息是否被折叠 + 用户感知单位是否和内部事件单位一致。

**初学者最该带走的一句话**：好的界面可读性，很多时候不是渲染器给的，而是"在渲染之前先把事件流压成用户真正关心的信息单位"。

---

## 78. `vim/types.ts`：Vim 状态机类型文档详解

文件路径：`restored-src/src/vim/types.ts`

**一句话定位**：用 TypeScript 联合类型把 Vim 输入状态机的完整形状直接写成了文档。

**核心类型**：
- VimState：INSERT / NORMAL
- CommandState：idle / count / operator / operatorCount / operatorFind / operatorTextObj / find / g / operatorG / replace / indent
- PersistentState：lastChange / lastFind / register
- RecordedChange：dot-repeat 重放的变更记录

**值得学的范式**：当一个系统天然就是状态机时，最好的文档方式之一，就是先把状态和状态携带的数据直接建模成清晰的联合类型。

**初学者最该带走的一句话**：好的类型定义本身就是最好的状态机文档。

---

## 79. `vim/transitions.ts`：Transition Table 模式详解

文件路径：`restored-src/src/vim/transitions.ts`

**一句话定位**：把 Vim NORMAL 模式下的输入处理，组织成了一个非常清晰的 transition table 风格状态机。

**核心结构**：
- transition()：总入口，按 state.type 分发
- TransitionResult：next? / execute?
- 共享处理函数：handleNormalInput() / handleOperatorInput()

**值得学的范式**：总分发 + 每状态函数 + 共享子处理器。

**初学者最该带走的一句话**：好的 transition-table 写法不是把所有输入判断摊平，而是"总分发 + 每状态函数 + 共享子处理器"三层组合。

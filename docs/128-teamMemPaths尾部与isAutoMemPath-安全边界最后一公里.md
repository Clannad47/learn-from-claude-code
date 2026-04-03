# `teamMemPaths` 尾部与 `isAutoMemPath`：安全边界的最后一公里

## 1. 为什么专门看这一小段

我们已经看过：

- `validateTeamMemWritePath(...)`
- `validateMemoryPath(...)`

但真正成熟的安全边界，经常还差最后一公里：

- key 级校验
- 最终 file 判断
- override 下的特殊 carve-out 语义

这正是这段尾部代码在做的事。

## 2. `validateTeamMemKey(...)` 在补什么洞

这个函数不是校验“完整绝对路径”，而是校验：

- 相对 key

这很重要，因为很多服务端/远端协议只会传一个 key，而不是完整路径。

它先：

- `sanitizePathKey(relativeKey)`

再：

- `join(teamDir, relativeKey)`
- `resolve(...)`
- `realpathDeepestExisting(...)`
- `isRealPathWithinTeamDir(...)`

这说明：

> 即使只是相对 key，也必须走完整 containment 验证流程。

## 3. `isTeamMemFile(...)` 为什么也重要

它把两个条件绑在一起：

- team memory enabled
- path 真正在 team mem dir 里

这能避免调用方自己重复拼判断。

## 4. `isAutoMemPath(...)` 为什么值得单看

在 `paths.ts` 尾部，它明确提醒：

- “在 override 模式下，isAutoMemPath 为 true 不等于自动拥有写 carve-out”

这说明：

> 路径匹配为真，和权限豁免为真，不是一回事。

这是很成熟的安全边界意识。

## 5. 初学者最该带走的一句话

> 安全设计最容易出问题的地方，往往不是大原则，而是最后一公里：匹配为真到底意味着什么、又不意味着什么。

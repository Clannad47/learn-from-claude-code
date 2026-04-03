# `migrations/`：迁移脚本目录在大型项目里承担什么角色

## 1. 这个目录里有什么

目录：

- `restored-src/src/migrations/`

当前可见文件包括：

- `migrateAutoUpdatesToSettings.ts`
- `migrateBypassPermissionsAcceptedToSettings.ts`
- `migrateEnableAllProjectMcpServersToSettings.ts`
- `migrateFennecToOpus.ts`
- `migrateLegacyOpusToCurrent.ts`
- `migrateOpusToOpus1m.ts`
- `migrateReplBridgeEnabledToRemoteControlAtStartup.ts`
- `migrateSonnet1mToSonnet45.ts`
- `migrateSonnet45ToSonnet46.ts`
- `resetAutoModeOptInForDefaultOffer.ts`
- `resetProToOpusDefault.ts`

## 2. 为什么这个目录特别值得学

因为它反映了一个成熟产品的现实：

> 配置、模型名、功能开关、用户默认值都会演进。

而大型项目不能指望所有老状态自动兼容，所以需要 migration 层。

## 3. 这个目录告诉你什么

它告诉你 Claude Code 不是静态产品，而是一个持续演进的系统。  
演进带来的问题包括：

- 模型别名变化
- 老设置字段迁移到新字段
- bridge 相关设置名调整
- 默认值策略重置

所以 migration 目录其实在承担：

> 版本演进时的用户状态兼容层。

## 4. 初学者最该带走的一句话

> 只要一个产品有真实用户和长期版本演进，迁移层就不是可选项，而是保护旧配置和旧习惯不被新版本直接打碎的缓冲层。

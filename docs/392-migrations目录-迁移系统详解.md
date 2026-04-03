# migrations/ 目录：迁移系统详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/migrations/` 目录下的迁移文件

## 2. 为什么这个目录值得深度拆解

因为它展示了版本演进时的迁移模式：

- **配置迁移**：旧配置迁移到新配置
- **模型迁移**：模型别名迁移
- **功能迁移**：功能开关迁移

## 3. 迁移文件列表

- migrateAutoUpdatesToSettings.ts
- migrateBypassPermissionsAcceptedToSettings.ts
- migrateEnableAllProjectMcpServersToSettings.ts
- migrateFennecToOpus.ts
- migrateLegacyOpusToCurrent.ts
- migrateOpusToOpus1m.ts
- migrateReplBridgeEnabledToRemoteControlAtStartup.ts
- migrateSonnet1mToSonnet45.ts
- migrateSonnet45ToSonnet46.ts
- resetAutoModeOptInForDefaultOffer.ts
- resetProToOpusDefault.ts

## 4. 核心迁移模式

### 4.1 幂等性

多次运行不会产生副作用。

### 4.2 单向性

只迁移一次，不会回退。

### 4.3 语义化

迁移不仅是改名字，更是修复产品语义。

### 4.4 条件性

只在需要时执行迁移。

## 5. 最值得学的几个设计点

### 5.1 迁移是独立的

每个迁移文件独立存在，互不影响。

### 5.2 迁移是自动的

系统启动时自动执行所有迁移。

### 5.3 迁移是安全的

迁移失败不会影响系统启动。

## 6. 初学者最该带走的一句话

> migrations/ 目录的价值在于它展示了"幂等 + 单向 + 语义化 + 条件性"的版本迁移模式。

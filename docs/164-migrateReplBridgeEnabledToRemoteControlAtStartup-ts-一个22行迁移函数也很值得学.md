# `migrateReplBridgeEnabledToRemoteControlAtStartup.ts`：一个 22 行迁移函数也很值得学

## 1. 这是什么文件

文件路径：

- `restored-src/src/migrations/migrateReplBridgeEnabledToRemoteControlAtStartup.ts`

一句话：

> 它把旧配置键 `replBridgeEnabled` 迁移到新配置键 `remoteControlAtStartup`。

## 2. 为什么这种小迁移函数值得学

因为它非常精炼地展示了“好迁移”的几个关键标准：

- 只做一件事
- 幂等
- 老键存在时才动
- 新键已存在时不覆盖
- 搬完后删除老键

## 3. 最值得学的点

### 幂等性

如果：

- old key 不存在 → 不动
- new key 已存在 → 不动

这就是迁移函数最重要的稳定性之一。

### 语义升级

注释也解释了：

- `replBridgeEnabled` 是泄露到用户配置里的实现细节
- 新名字 `remoteControlAtStartup` 更贴近用户理解

这说明迁移不只是改名字，更是在修复产品语义。

## 4. 初学者最该带走的一句话

> 一个好的迁移函数往往很短，因为它专注、幂等、只修正一个明确的历史遗留问题。

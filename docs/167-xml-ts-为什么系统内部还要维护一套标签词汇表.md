# `constants/xml.ts`：为什么系统内部还要维护一套标签词汇表

## 1. 这是什么文件

文件路径：

- `restored-src/src/constants/xml.ts`

一句话：

> 它是系统内部消息标签的公共词汇表。

## 2. 为什么这很重要

Claude Code 里很多消息不是纯自然语言，而是带标记的结构化文本。  
这些标记用于：

- command metadata
- bash 输入输出
- task notification
- remote review progress
- teammate / channel / cross-session message
- fork boilerplate

如果没有统一标签常量，很快就会出现：

- 拼写漂移
- 解析和生成不一致
- renderer / parser / extractor 对不上

## 3. 初学者最该带走的一句话

> 当系统内部用“带标签文本”作为半结构化协议时，这些标签名本身就应该被当成正式常量来管理。

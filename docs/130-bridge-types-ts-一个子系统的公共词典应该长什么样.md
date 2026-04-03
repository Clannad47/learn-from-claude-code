# `bridge/types.ts`：一个子系统的公共词典应该长什么样

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/types.ts`

一句话：

> 它是整个 bridge 子系统的“公共词典”。

## 2. 为什么我把它叫“公共词典”

因为这里集中定义了 bridge 子系统最常用、最基础的名词：

- `WorkData`
- `WorkResponse`
- `WorkSecret`
- `SessionDoneStatus`
- `SessionActivity`
- `SpawnMode`
- `BridgeWorkerType`
- `BridgeConfig`
- `BridgeApiClient`
- `SessionHandle`
- `SessionSpawner`
- `BridgeLogger`

这类文件的价值，不在于逻辑复杂，而在于：

> 它给整个子系统建立了一套稳定共享词汇表。

## 3. 为什么这种文件非常值得初学者学习

因为你会看到，一个成熟子系统不会把这些基础概念散到十几个文件里。

它会先统一：

- 远端 work 长什么样
- secret 长什么样
- session handle 至少要提供什么操作
- logger 要支持哪些能力

这样上层和下层讨论的就是同一套名词。

## 4. 初学者最该带走的一句话

> 一个大型子系统要想长期可维护，通常需要一个“公共词典文件”，把最基础的共享概念统一下来。

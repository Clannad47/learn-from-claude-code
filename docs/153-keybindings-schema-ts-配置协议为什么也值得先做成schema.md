# `keybindings/schema.ts`：配置协议为什么也值得先做成 schema

## 1. 这是什么文件

文件路径：

- `restored-src/src/keybindings/schema.ts`

一句话：

> 它定义了 `keybindings.json` 的完整配置协议：上下文、动作集合、单块结构、整文件结构。

## 2. 为什么这类文件很值得学

因为它说明“配置文件”不是随便写 JSON 就完了。  
只要某个配置会长期暴露给用户，它就值得有：

- 明确的枚举值
- schema 校验
- 描述文本
- 可生成 JSON schema

## 3. 最值得学的点

### 3.1 `KEYBINDING_CONTEXTS`

先把上下文全集显式列出来。

### 3.2 `KEYBINDING_ACTIONS`

再把动作全集列出来。

### 3.3 `KeybindingBlockSchema`

把一个 block 的形状固定成：

- `context`
- `bindings`

而 `bindings` 的 value 还能是：

- 内建 action
- `command:*`
- `null`（解绑默认快捷键）

这说明 schema 不只是限制，还在表达产品能力。

## 4. 初学者最该带走的一句话

> 用户可编辑配置一旦变复杂，就应该像 API 一样被当成正式协议来设计，而不是只靠运行时报错兜底。

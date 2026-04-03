# ink/reconciler.ts 深度拆解：React reconciler 终端适配详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/ink/reconciler.ts`

## 2. 为什么这个文件值得深度拆解

因为它展示了 React reconciler 适配到终端的核心模式：

- **Host Config 定义**：定义终端宿主配置
- **节点创建**：创建终端 DOM 节点
- **节点更新**：更新终端 DOM 节点
- **节点删除**：删除终端 DOM 节点
- **提交阶段**：提交变更到终端

## 3. 核心结构拆解

### 3.1 Host Config

```ts
const hostConfig = {
  createInstance(type, props) { ... },
  createTextInstance(text) { ... },
  appendInitialChild(parent, child) { ... },
  finalizeInitialChildren(instance, type, props) { ... },
  prepareUpdate(instance, type, oldProps, newProps) { ... },
  shouldSetTextContent(type, props) { ... },
  getRootHostContext(rootContainerInstance) { ... },
  getChildHostContext(parentHostContext, type) { ... },
  prepareForCommit(containerInfo) { ... },
  resetAfterCommit(containerInfo) { ... },
  // ... 更多配置
}
```

### 3.2 Reconciler 创建

```ts
const reconciler = Reconciler(hostConfig)
```

### 3.3 节点操作

- createInstance：创建终端节点
- appendChild：添加子节点
- removeChild：删除子节点
- insertBefore：插入子节点

## 4. 最值得学的几个设计点

### 4.1 Host Config 是适配层

把 React reconciler 适配到终端环境。

### 4.2 节点是终端特有的

不是 DOM 节点，而是终端特有的节点。

### 4.3 提交是批量的

变更批量提交到终端，避免频繁刷新。

## 5. 初学者最该带走的一句话

> reconciler.ts 的价值在于它展示了"Host Config 适配 + 终端特有节点 + 批量提交"的 reconciler 模式。

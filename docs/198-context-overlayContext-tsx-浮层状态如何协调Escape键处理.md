# context/overlayContext.tsx：浮层状态如何协调 Escape 键处理

## 1. 这是什么文件

文件路径：

- `restored-src/src/context/overlayContext.tsx`

## 2. 为什么这个文件值得学

因为它解决了一个具体的交互问题：

> 当浮层（如 Select 对话框）打开时，Escape 键应该关闭浮层，而不是取消正在运行的请求。

## 3. 最值得学的几个设计点

### 3.1 浮层注册是自动的

```ts
export function useRegisterOverlay(id, enabled = true) {
  // mount 时注册
  useEffect(() => {
    if (!enabled || !setAppState) return
    setAppState(prev => {
      const next = new Set(prev.activeOverlays)
      next.add(id)
      return { ...prev, activeOverlays: next }
    })
    // unmount 时注销
    return () => {
      setAppState(prev => {
        const next = new Set(prev.activeOverlays)
        next.delete(id)
        return { ...prev, activeOverlays: next }
      })
    }
  }, [id, enabled, setAppState])
}
```

### 3.2 浮层状态是集中管理的

所有浮层 ID 存储在 `AppState.activeOverlays` Set 中。

### 3.3 模态和非模态浮层区分

```ts
const NON_MODAL_OVERLAYS = new Set(['autocomplete'])

function _temp3(s) {
  for (const id of s.activeOverlays) {
    if (!NON_MODAL_OVERLAYS.has(id)) return true
  }
  return false
}
```

非模态浮层（如 autocomplete）不应该禁用 TextInput 焦点。

### 3.4 浮层激活时刷新帧

```ts
function _temp() {
  return instances.get(process.stdout)?.invalidatePrevFrame()
}
```

## 4. 初学者最该带走的一句话

> Overlay Context 的价值在于它展示了"自动注册/注销 + 模态区分 + Escape 键协调"的浮层状态管理模式。

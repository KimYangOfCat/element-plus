# `packages/utils/throttleByRaf.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/throttleByRaf.ts` 提供 **基于 `requestAnimationFrame` 的节流函数 `throttleByRaf`**，用于在高频事件（resize、scroll、input）中将回调合并到下一帧执行，避免一帧内多次重绘/重算。

- **核心导出**：`throttleByRaf(cb)` → 带 `.cancel()` 的节流函数
- **上下游关系**：
  - 依赖：`rAF`/`cAF`（来自 `./raf`，即 `requestAnimationFrame`/`cancelAnimationFrame` 封装）。
  - 被 `Table`、`ResizeObserver` 封装、表单组件等需要「每帧至多执行一次」的场景调用。

## 二、技术架构与实现设计

### 实现逻辑
```ts
export function throttleByRaf(cb) {
  let timer = 0
  const throttle = (...args) => {
    if (timer) cAF(timer)          // 已有待执行帧 → 取消，保证仅最后一帧生效
    timer = rAF(() => { cb(...args); timer = 0 })  // 下一帧执行，并清空标记
  }
  throttle.cancel = () => { cAF(timer); timer = 0 }  // 主动取消
  return throttle
}
```

### 关键设计点
1. **尾沿节流（trailing）**：每次调用都 `cAF` 掉旧帧并重新排帧，因此在一帧内的多次调用只有「最后一次参数」会在下一帧执行——即「合并到帧末」语义，而非「首帧立即执行」。
2. **timer 标记自清理**：执行后 `timer = 0`，下次调用可重新排帧；`timer` 为 0 时不会误 `cAF(0)` 出错（`cAF(0)` 为无效句柄，安全）。
3. **`.cancel()`**：暴露取消能力，便于组件 `unmounted` 时清理，防止内存泄漏与卸载后回调。

## 三、逻辑严密性评估

- **正确性**：尾沿合并语义清晰，`timer` 生命周期管理正确。
- **边界处理**：`cAF(timer)` 在 `timer=0` 时调用安全（无效 id 被忽略）；`.cancel` 同时清空 `timer` 防止重复执行。
- **与 `lodash.throttle` 区别**：本实现无 `leading`、无 `maxWait`、无首帧立即执行，是面向渲染帧的最小化节流，契合 UI 重绘场景。
- **结论**：实现正确、轻量、健壮，是 rAF 节流的标准实现，无需修改。

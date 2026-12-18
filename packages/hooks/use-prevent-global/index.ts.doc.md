# `packages/hooks/use-prevent-global/index.ts` 源码分析报告

## 一、功能逻辑
`usePreventGlobal` 提供 **条件性阻止全局事件冒泡** 的能力：当 `indicator`（Ref<boolean>）为真时，在 `document` 上以捕获阶段监听指定事件，若回调 `cb(e)` 返回真则 `stopImmediatePropagation()`，从而阻止事件穿透到全局处理器（如点击外部关闭）。

- **上下游**：依赖 `vue`（watch）、`@vueuse/core` 的 `useEventListener`；被 Popper、Dropdown 等需要「打开时屏蔽外部全局监听」的组件使用。
- **设计模式**：受控的全局事件拦截器（capture + 条件 stop）。

## 二、技术架构与实现
- `watch(indicator, ...)` + `immediate:true`：随 `indicator` 变化动态注册/注销监听。
- `useEventListener(document, evt, prevent, true)`：捕获阶段（`true`）监听，确保早于多数冒泡型全局处理器执行。
- `cb(e)` 返回真 → `e.stopImmediatePropagation()`。

## 三、逻辑评估
- **正确性**：注册/注销配对正确；`immediate` 保证初始态即生效。
- **边界**：`indicator` 反复切换不会重复注册（先 `stop` 再注册）。
- **结论**：实现正确、用于「模态/弹层打开期间阻止外部事件」场景合理，无需修改。

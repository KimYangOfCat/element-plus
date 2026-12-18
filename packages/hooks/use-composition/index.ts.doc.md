# `packages/hooks/use-composition/index.ts` 源码分析报告

## 一、功能逻辑
`useComposition` 处理 **输入法组合（IME composition）事件**：维护 `isComposing` 标志，在 `compositionstart/update` 置真、`compositionend` 时置假并在 `nextTick` 后调用 `afterComposition`，同时把 `compositionstart/update/end` 透传给可选 `emit`。用于「输入法组字过程中不触发输入校验/筛选」的场景（如 Select 远程搜索、Input 格式化）。

- **上下游**：依赖 `vue`（nextTick/ref）；被 Input、Select 等需「组字期间不误触发逻辑」的组件使用。
- **设计模式**：组合状态机 + 事件代理。

## 二、技术架构与实现
- `isComposing = ref(false)`。
- `handleCompositionStart/Update`：emit 对应事件 + 置 `isComposing=true`。
- `handleCompositionEnd`：emit + 若仍在 composing 则置 false，并 `nextTick(() => afterComposition(event))`——nextTick 确保 DOM/值已更新后再回调。
- `handleComposition`：单事件分发器（end→End，否则→Update），供模板 `v-on` 直接绑定。

## 三、逻辑评估
- **正确性**：`isComposing` 标志与 nextTick 时序正确；emit 可选链安全。
- **边界**：`compositionend` 时若已非 composing（异常）不会误回调，守卫到位。
- **结论**：实现正确、是 IME 处理的可靠工具，无需修改。

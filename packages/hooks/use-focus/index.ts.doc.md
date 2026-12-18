# `packages/hooks/use-focus/index.ts` 源码分析报告

## 一、功能逻辑
`useFocus` 提供一个 **聚焦包装器**：接收一个「带 `focus()` 的元素 ref」，返回 `{ focus }` 方法，调用时安全触发其 `focus()`。

- **上下游**：依赖 `vue` 的 `Ref` 类型；被需要「外部触发聚焦」的组件（如 Input、Select）使用。
- **设计意图**：将「聚焦行为」与「元素获取」解耦，调用方无需关心 ref 是否为空。

## 二、技术架构与实现
```ts
export const useFocus = (el) => ({
  focus: () => { el.value?.focus?.() }
})
```
- 用可选链 `el.value?.focus?.()` 防御 `el` 为空或元素无 `focus` 方法，避免运行时报错。

## 三、逻辑评估
- **边界处理**：ref 为空 / 元素无 focus 方法均安全跳过。
- **潜在局限**：返回对象每次调用 `useFocus` 都新建，无缓存需求场景无碍；`focus` 不带 `FocusOptions`，无法传 `{ preventScroll }`，功能最小化。
- **结论**：实现正确、轻量，无需修改。

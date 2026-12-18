# `packages/hooks/use-transition-fallthrough/index.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **`<transition>` 事件透传代理**：
- `useTransitionFallthroughEmits`：过渡相关事件名常量数组（appear/enter/leave 及其 before/after/cancelled 变体），供组件 `emits` 声明。
- `useTransitionFallthrough()`：返回一个对象，把 `<transition>` 的 `onXxx` 回调统一 `emit` 出去，实现「过渡事件从内部 transition 透传到组件外层」。

- **上下游**：依赖 `vue`（`getCurrentInstance`）；被带内部 `<transition>` 的组件（如 Dialog、Popper、Collapse）使用，把过渡事件冒泡给使用者。
- **设计模式**：事件转发代理（fallthrough）。

## 二、技术架构与实现
- 11 个事件名常量以 `as const` 数组导出，确保类型字面量。内部 `<transition>` 的事件字符串与 Vue 约定一致（如 `after-enter`）。
- `useTransitionFallthrough`：`const { emit } = getCurrentInstance()!`，返回 11 个 `onXxx` 方法，每个仅 `emit(对应事件名)`。`getCurrentInstance()!` 强制非空（必须在 setup 内调用）。

## 三、逻辑评估
- **正确性**：事件映射与 Vue transition 事件一一对应；透传语义清晰。
- **边界**：`/* istanbul ignore file */` 标注不计入覆盖（因纯转发逻辑简单）；`getCurrentInstance()!` 若在非 setup 调用会抛错，属约定约束。
- **结论**：实现正确、轻量，是过渡事件透传的便捷封装，无需修改。

# `packages/hooks/use-delayed-toggle/index.ts` 源码分析报告

## 一、功能逻辑
`useDelayedToggle` 实现 **带延迟的开/关切换（controlled 模式友好）**：基于 `showAfter`/`hideAfter`/`autoClose` 三个参数，返回 `onOpen`/`onClose`，在延迟后调用传入的 `open`/`close`，并支持 `autoClose`（打开后自动在 `autoClose` 毫秒后关闭，如 Tooltip/Popper 自动消失）。

- **上下游**：依赖 `vue`（`unref`）、`@element-plus/utils`（`buildProps`/`isNumber`）、`useTimeout`(use-timeout)；被 Tooltip、Popper、Dropdown 等需「悬停延迟显示/隐藏」的组件使用。
- **设计模式**：参数化延迟调度 + 双计时器（显示/自动关闭）。

## 二、技术架构与实现
- `UseDelayedToggleProps`（接口）与已 deprecated 的 `useDelayedToggleProps`（`buildProps` 运行时版）+ `useDelayedTogglePropsDefaults`：提供 props 声明与默认值（showAfter=0, hideAfter=200, autoClose=0）。
- `useDelayedToggle({ showAfter, hideAfter, autoClose, open, close })`：
  - 两个独立 `useTimeout` 实例：一个用于显示/关闭调度，一个专用于 autoClose。
  - `onOpen(event, delay=showAfter)`：`registerTimeout(() => { open(event); if autoClose>0 registerTimeoutForAutoClose(close, autoClose) }, delay)`。
  - `onClose(event, delay=hideAfter)`：先 `cancelTimeoutForAutoClose`（取消自动关闭），再 `registerTimeout(close, delay)`。

## 三、逻辑评估
- **正确性**：开/关延迟与自动关闭计时器分离、互相清理正确；`unref` 兼容 ref/值。
- **边界**：`autoClose>0` 才注册；`onClose` 取消 autoClose 防止关闭后又被自动关闭。
- **潜在局限**：`DelayedToggle` 类型用 `ToRefs<Required<UseDelayedToggleProps>>` 要求 `showAfter/hideAfter/autoClose` 为 ref，调用方需以 ref 传入（如 `toRefs(props)`），约定明确。
- **结论**：实现正确、是延迟切换的可靠封装，无需修改。

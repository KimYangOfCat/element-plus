# `packages/hooks/use-focus-controller/index.ts` 源码分析报告

## 一、功能逻辑
`useFocusController` 提供 **组件级焦点状态机**：管理 `wrapperRef`（包裹层）与内部 `target`（聚焦目标，如 input），处理 focus/blur/click 事件，维护 `isFocused` 状态，并在 focus/blur 时 `emit('focus'/'blur')`，支持 `beforeFocus/afterFocus/beforeBlur/afterBlur` 钩子与 `disabled` 控制。用于「点击包裹层即聚焦内部控件」且「维护焦点态」的组件（如 Input、Select）。

- **上下游**：依赖 `vue`、`@vueuse/core`（`useEventListener`）、`@element-plus/utils`（`isElement`/`isFocusable`/`isFunction`）；被 Input、Select 等带焦点交互的组件使用。
- **设计模式**：焦点事件代理 + 状态机 + 钩子扩展。

## 二、技术架构与实现
- 入参：`target`(ShallowRef<{focus}>>) 与 `options`（disabled/beforeFocus/afterFocus/beforeBlur/afterBlur）。
- `handleFocus(e)`：`beforeFocus` 返回 true 或 `disabled` 或已聚焦 → 跳过；否则置 `isFocused=true`、`emit('focus')`、`afterFocus?.()`。
- `handleBlur(e)`：`disabled` 或 `relatedTarget` 落在 wrapper 内（焦点仍在内部）→ 跳过；否则 `isFocused=false`、`emit('blur')`、`afterBlur?.()`。
- `handleClick(e)`：`disabled` 或 target 本身可聚焦（`isFocusable`）或 wrapper 已含激活元素 → 跳过；否则 `target.value.focus()`。
- watch `[wrapperRef, disabled]`：disabled 动态增删 `tabindex=-1`。
- `useEventListener` 在 capture 阶段监听 wrapper 的 focus/blur/click。
- 测试环境额外把 focus/blur 监听挂到实际 input/textarea（便于测试）。

## 三、逻辑评估
- **正确性**：focus/blur 守卫与 relatedTarget 判定正确处理「焦点在内部子元素间移动不触发 blur」；click→focus 逻辑合理。
- **边界**：`disabled` 动态控制 tabindex；测试分支兼容 jsdom。
- **潜在局限**：注释明确「避免同时使用 wrapperRef 与 handleFocus/handleBlur」——因 wrapper 的 capture 监听已覆盖，混用会双触发；属使用约定。
- **结论**：实现正确、是焦点交互的健壮抽象，无需修改。

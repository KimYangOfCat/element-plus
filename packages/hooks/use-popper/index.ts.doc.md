# `packages/hooks/use-popper/index.ts` 源码分析报告

## 一、功能逻辑
`usePopper` 是对 **`@popperjs/core` 的响应式封装**：管理 `referenceElementRef`（触发元素）与 `popperElementRef`（浮层），创建 Popper 实例并按 `options`（placement/strategy/modifiers）自动定位，把定位结果（`styles`/`attributes`/内部 `state`）以响应式 ref/computed 暴露给组件模板。最终被 Popper/Tooltip/Select 等浮层组件使用（注：新代码倾向 `useFloating`，但本 hook 仍是现有组件主力）。

- **上下游**：依赖 `vue`、`@popperjs/core`（`createPopper`）、`lodash-unified`（`fromPairs`）；被 `packages/components` 中大量浮层组件使用。
- **设计模式**：第三方定位库封装 + 自定义 modifier 同步状态。

## 二、技术架构与实现
- `stateUpdater`（自定义 modifier）：`phase:'write'`，`requires:['computeStyles']`，在 Popper 写入样式阶段调用 `deriveState(state)` 把 `state.styles`/`state.attributes` 合并进 `states.value`。
- `options`（computed）：`unref(opts)` 取 placement（默认 `bottom`）、strategy（默认 `absolute`）、modifiers，并追加 `stateUpdater`、禁用内置 `applyStyles`（改由组件自行消费 `styles`）。
- `instanceRef = shallowRef`：Popper 实例（DOM 相关，用 shallowRef）。
- `states = ref({ styles, attributes })`：初始含 `popper`/`arrow` 默认样式。
- watch `options`（deep）：实例存在则 `setOptions` 热更新。
- watch `[referenceElementRef, popperElementRef]`：任一变化先 `destroy()` 再 `createPopper`（重新绑定）；任一为空则销毁。
- `onBeforeUnmount(destroy)`：生命周期清理。
- 返回 `state/styles/attributes`（computed 只读）、`update/forceUpdate`、`instanceRef`。
- `deriveState(state)`：`Object.keys(state.elements)` 遍历，用 `fromPairs` 构造 `styles`/`attributes` 映射。

## 三、逻辑评估
- **正确性**：重新绑定时机（ref 变化即重建）正确；`applyStyles` 禁用 + 自定义 `updateState` 让组件掌控样式注入，设计合理。
- **边界**：`destroy` 幂等（`if !instanceRef return`）；`isClient` 由 Popper 自身处理（SSR 下不调用，但 watch 仍会跑，需注意 `referenceElementRef` 在 SSR 为 undefined 时跳过 createPopper）。
- **潜在局限**：`deriveState` 用 `fromPairs` 重建对象，每次 write 阶段触发 `states.value` 整体替换，有一定开销但 Popper 调用频率可控；`options` deep watch 对大 modifiers 数组有遍历成本。
- **结论**：实现正确、是浮层定位的成熟封装，无需修改。

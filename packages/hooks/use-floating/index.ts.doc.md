# `packages/hooks/use-floating/index.ts` 源码分析报告

## 一、功能逻辑
`useFloating` 是对 **`@floating-ui/dom` 的封装**：管理 `referenceRef`（触发元素）与 `contentRef`（浮层内容），通过 `computePosition` 计算浮层坐标 `(x, y)`、最终 `placement`、`strategy`、`middlewareData`，并随相关 ref/参数变化（watchEffect）自动重算。另提供 `arrowMiddleware`（箭头定位）与 `getPositionDataWithUnit`（数值转 px）。

- **上下游**：依赖 `vue`、`@vueuse/core`（`unrefElement`）、`lodash-unified`（`isNil`）、`@floating-ui/dom`（`computePosition`/`arrow`）、`@element-plus/utils`（`buildProps`/`isClient`/`keysOf`）；被 Popper、Tooltip、Select 等浮层组件使用。
- **设计模式**：第三方定位库封装 + 响应式状态同步。

## 二、技术架构与实现
- `unrefReference(elRef)`：兼容 `HTMLElement ref`、`VirtualElement`、`unrefElement` 解析，非客户端返回 undefined；若非 ref 且 `unrefElement` 失败则按 `VirtualElement` 透传。
- `useFloating({ middleware, placement, strategy })`：
  - `states = { x, y, placement, strategy, middlewareData }`（均为 ref，placement/strategy 来自 `ToRefs`）。
  - `update()`（async）：`unref` 各参数调用 `computePosition`，用 `keysOf(states)` 把返回结果写回各 ref。
  - `onMounted` 后 `watchEffect(update)` 自动响应依赖变化。
- `arrowMiddleware({ arrowRef, padding })`：包装 floating-ui 的 `arrow`，箭头元素为空时返回 `{}`（不阻塞）。
- `getPositionDataWithUnit(record, key)`：`nil` 返回 `''`，否则 `${value}px`。

## 三、逻辑评估
- **正确性**：`computePosition` 调用与状态回写（keysOf 遍历）正确；`unref` 解包保证响应式参数生效。
- **边界**：`isClient` 守卫 SSR；`arrowRef` 空时安全降级。
- **潜在局限**：`useFloatingProps = buildProps({} as const)` 为空 props（占位），`UseFloatingProps` 类型用 `ToRefs` 要求传入 ref 形式，调用方需 `toRefs` 解构——约定明确。
- **结论**：实现正确、是浮层定位的干净封装，无需修改。

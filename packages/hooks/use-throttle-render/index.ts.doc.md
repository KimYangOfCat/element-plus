# `packages/hooks/use-throttle-render/index.ts` 源码分析报告

## 一、功能逻辑
`useThrottleRender` 提供 **loading 状态的节流渲染**：用于「骨架屏/加载占位」场景，避免 loading 闪烁（极短 loading 也显示骨架）。返回 `throttled`（Ref<boolean>），在 `loading` 变 true 时延迟 `leading` 毫秒才显示、变 false 时延迟 `trailing` 毫秒才隐藏。

- **上下游**：依赖 `vue`（onMounted/ref/watch）、`@element-plus/utils`（`isNumber`/`isObject`/`isUndefined`）；被 Image、Skeleton 等需「防闪烁加载态」的组件使用。
- **设计模式**：时间窗口节流（leading/trailing 双阈值）。

## 二、技术架构与实现
- `throttle` 入参：`0` → 直接返回原 `loading`（不节流）；数字 → 统一阈值；对象 `{ leading, trailing, initVal }` → 分别配置。
- `dispatchThrottling(timer)`：`undefined` 立即同步 `throttled=loading`；否则 `setTimeout` 延迟更新（先清旧 timer）。
- `dispatcher('leading'|'trailing')`：show 时取 `leading`、hide 时取 `trailing` 派发；数字模式下 hide 直接置 `false`。
- `onMounted` 触发 leading；`watch(loading)` 按真假分派。

## 三、逻辑评估
- **正确性**：阈值解析（数字/对象）与 leading/trailing 分派正确；timer 清理到位。
- **边界**：`throttle===0` 短路返回原值；`initVal` 控制初始显示。
- **潜在局限**：`dispatcher('trailing')` 在数字模式下直接置 false（无延迟），与对象模式不一致，但符合「数字即对称阈值」的简化语义。
- **结论**：实现正确、满足防闪烁需求，无需修改。

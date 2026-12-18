# `packages/hooks/use-intermediate-render/index.ts` 源码分析报告

## 一、功能逻辑
`useDelayedRender` 实现 **中间态（intermediate）延迟渲染**：常用于「展开/收起」动画。它监听 `indicator`（最终目标态）与 `intermediateIndicator`（中间态），在 show/hide 前/后触发回调（`beforeShow/afterShow/beforeHide/afterHide`），并在 `nextTick` 确认 indicator 未翻转后再设置中间态，避免快速切换导致的动画错乱。

- **上下游**：依赖 `vue`（nextTick/unref/watch）；被 Collapse、Tree 等需「过渡中间态」的组件使用。
- **设计模式**：双态机（target + intermediate）+ 时序守卫。

## 二、技术架构与实现
- watch `indicator`：show→`beforeShow` + nextTick（确认 indicator 仍为真）设 `intermediateIndicator=true`；hide→`beforeHide` + nextTick（确认 indicator 仍为假）设 false。
- `shouldSetIntermediate(step)` 默认 `()=>true`，允许调用方按 step 跳过中间态。
- 第二个 watch `intermediateIndicator`：变化后触发 `afterShow`/`afterHide`。
- nextTick 内 `if (!unref(indicator)) return` 守卫：若用户快速切回，则不设置中间态，防止竞态。

## 三、逻辑评估
- **正确性**：nextTick 守卫正确处理快速切换竞态；双 watch 职责清晰。
- **边界**：`before*/after*` 可选链安全；`shouldSetIntermediate` 默认开启。
- **结论**：实现正确、时序处理严谨，无需修改。

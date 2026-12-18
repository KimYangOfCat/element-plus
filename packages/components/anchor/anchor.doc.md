# `anchor` 组件源码分析报告

## 一、功能逻辑
`anchor`（锚点导航）监听滚动容器，高亮当前视口对应的 `anchor-link`，点击链接平滑滚动到目标元素，并提供 `marker` 指示条与 `underline` 风格、水平/垂直方向。

- **对外 API**：props（`container`、`offset`、`bound`、`duration`、`marker`、`type`、`direction`、`selectScrollTop`）；emits（`change`、`click`）；实例方法 `scrollTo(href?)`。
- **关键交互**：滚动时 `throttleByRaf` 节流计算当前锚点 → `setCurrentAnchor` + emit `change`；点击链接 → `emit('click')` + `scrollToAnchor`（经 `animateScrollTo` 平滑滚动）；`onMounted` 若 URL 含 hash 自动定位。
- **上下游依赖**：
  - 上游：`@vueuse/core`（`useEventListener`）、`@element-plus/utils`（`animateScrollTo`、`getElement`、`getOffsetTopDistance`、`getScrollElement`、`getScrollTop`、`isWindow`、`throttleByRaf`、`isUndefined`）、`@element-plus/hooks`、`@element-plus/constants`（`CHANGE_EVENT`）；子组件 `anchor-link`（源码在本目录 `src/anchor-link.*`）。
  - 下游：与 `anchor-link` 配套使用；`anchor-link` 通过 `provide/inject` 的 `anchorKey` 反向注册到 `anchor`。

## 二、技术架构与实现设计
- `index.ts`：`withInstall(Anchor, { AnchorLink })` 将 `ElAnchorLink` 作为子组件一并安装；`withNoopInstall(AnchorLink)` 允许单独使用。
- `src/constants.ts`：定义 `AnchorLinkState`、`AnchorContext`（含 `ns`/`direction`/`currentAnchor`/`addLink`/`removeLink`/`handleClick`）与 `InjectionKey<AnchorContext>`。
- `src/anchor.ts`：`AnchorProps` 接口 + 废弃 `anchorProps`；`anchorEmits`（`change`/`click` 含类型守卫）。
- `src/anchor.vue`（核心）：
  - 结构：根 `div`（`cls` 含 `type`/`direction` 修饰）→ 可选 `marker` 指示条（`markerStyle`）→ `list` 插槽（放 `anchor-link`）。
  - 状态：`currentAnchor`、`markerStyle`、`containerEl`；`links: Record<href, HTMLElement>` 注册表；`isScrolling`、`currentScrollTop`、`currentTargetHref` 用于滚动动画期间抑制高亮跳动。
  - `addLink/removeLink`：供子组件注册/注销目标元素。
  - `scrollToAnchor(href)`：`getElement` 取目标 → `getScrollElement`/`getOffsetTopDistance` 计算距离并 `Math.min(distance - offset, max)` 限制到容器底部 → `animateScrollTo` 平滑滚动，回调中 `setTimeout(20)` 解除 `isScrolling`；已存在同一 `currentTargetHref` 则跳过，避免重复动画。
  - `getCurrentHref()`：遍历 `links` 计算各锚点 `top = distance - offset - bound`，排序后取 `scrollTop` 落在 `[item.top, next.top]` 区间者；`scrollTop===0` 时按 `selectScrollTop` 决定返回首个或空。
  - `handleScroll`（throttleByRaf）：更新 `currentScrollTop`，`isScrolling` 或 `undefined` 时跳过，否则 `setCurrentAnchor`。
  - `updateMarkerStyle`：`nextTick` 后据 `currentAnchor` 对应 link 与目标/标记 rect 计算 `markerStyle`（水平取 left+width，垂直取 top），无锚点时清空。
  - `provide(anchorKey, {...})` 把 API 下发给 `anchor-link`；`watch(currentAnchor/slots.default, updateMarkerStyle)`。
- `src/anchor-link.ts`/`src/anchor-link.vue`：见 `anchor-link` 报告（同仓 `packages/components/anchor/src` 下）。

## 三、逻辑严密性评估
- **正确性**：`getCurrentHref` 的区间判定与 `bound` 阈值、排序逻辑一致；`Math.min(distance - offset, max)` 防止滚动越界；`isScrolling` 标志在动画期间冻结高亮，避免"点击后滚动被重新高亮"抖动。
- **边界处理**：`getContainer` 对 `isWindow` 或空 target 退化为 `window`；`scrollToAnchor` 在 `!containerEl`/`!target` 时安全返回；`updateMarkerStyle` 对缺 ref/缺锚点返回空样式。
- **潜在问题**：
  1. `links` 使用普通对象且以 `href` 为键，若两个 link 同 `href` 会互相覆盖；属预期（锚点应唯一）。
  2. `setTimeout(20)` 硬编码解除 `isScrolling`，依赖 `throttleByRaf` 节流节奏，若滚动极慢可能与动画未完全结束交错，但影响仅是高亮略有提前，非错误。
  3. `onMounted` 读取 `window.location.hash` 自动滚动，SSR 下 `window` 不存在会报错；本项目以 `vite` 客户端渲染为主，但若作 SSR 组件需注意守卫（潜在改进点）。
  4. `useEventListener(containerEl, 'scroll', ...)` 在 `containerEl` 初始为 `undefined`、mount 后变为 `window/Element`，vueuse 会自动重绑，符合预期。
- **结论**：实现完整、交互稳健，仅 SSR 场景需补 `window` 守卫，整体无需修改。

## 附：分析文件清单
- packages/components/anchor/index.ts
- packages/components/anchor/src/anchor.ts
- packages/components/anchor/src/anchor.vue
- packages/components/anchor/src/anchor-link.ts
- packages/components/anchor/src/anchor-link.vue
- packages/components/anchor/src/constants.ts
- packages/components/anchor/style/css.ts
- packages/components/anchor/style/index.ts

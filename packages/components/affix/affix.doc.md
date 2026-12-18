# `affix` 组件源码分析报告

## 一、功能逻辑
`affix`（固钉）用于在页面滚动时将内容"钉"在容器视口的指定位置（顶部或底部），超过阈值时切换为 `position: fixed` 形态，并通过 `transform` 修正与滚动容器的重叠偏移。

- **对外 API**：props（`zIndex` 默认 100、`target` 滚动容器选择器、`offset` 偏移距离、`position` `top`/`bottom`、`teleported`、`appendTo`）；emits（`scroll`、`change`）；实例方法 `update()`、`updateRoot()`。
- **关键交互**：监听滚动容器 `scroll` → `update()` 计算 `fixed` 与 `transform` → 渲染时 `fixed` 为真才把内层 `teleport` 到 `appendTo` 并套用定位样式；非固定时根节点以 `display:flow-root` + 占位宽高保留布局空间，避免页面抖动。
- **上下游依赖**：
  - 上游：`@vueuse/core`（`useElementBounding`、`useWindowSize`、`useEventListener`）、`@element-plus/utils`（`addUnit`、`getScrollContainer`、`throwError`）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/constants`（`CHANGE_EVENT`）。
  - 下游：独立组件，不被其他组件直接依赖。

## 二、技术架构与实现设计
- `index.ts`：以 `withInstall` 注册 `ElAffix`，并重导出 `src/affix` 的类型/工具。
- `src/affix.ts`：定义 `AffixProps` 接口（新方法签名）与已废弃的 `affixProps`（`buildProps`）、`affixEmits`（`scroll`/`change`，含参数类型守卫校验）。
- `src/affix.vue`（核心）：
  - 结构：外层 `root`（`ns.b()`，固定时保留宽高占位）→ `teleport`（`teleportDisabled = !teleported || !fixed`）→ 内层固定 `div`（`ns.m('fixed')` + `affixStyle`）。
  - 状态：`target`/`root`/`scrollContainer` 用 `shallowRef`（DOM 引用）；`fixed`、`scrollTop`、`transform` 普通 `ref`；`useElementBounding(root, { windowScroll:false })` 仅跟踪根相对视口，`targetRect = useElementBounding(target)` 跟踪目标。
  - `update()`：按 `position` × 是否 `target` 分四种情况计算 `fixed` 与 `transform`；`top` 无 target 判断 `offset > rootTop`，`top` 有 target 额外用 `targetRect.bottom - (offset+rootHeight)` 修正 `transform`；`bottom` 分支对称处理，并借助 `windowHeight`。
  - `updateRootRect()`：固定态下先临时解除固定、重测 `updateRoot` 再恢复，确保 `rootHeight/Width/Left` 来自真实布局。
  - `handleScroll`：先 `updateRoot()` 再 `emit('scroll')`；`watch(fixed)` → `emit(CHANGE_EVENT)`；`watchEffect(update)` 响应式重算；`useEventListener(scrollContainer,'scroll',handleScroll)` 绑定。
  - `onMounted`：`target` 存在则 `querySelector` 查找，找不到 `throwError`；否则 `target = document.documentElement`；`scrollContainer = getScrollContainer(root)`。`onActivated/onDeactivated` 处理 `<keep-alive>` 场景。
  - `defineExpose` 暴露 `update`、`updateRoot`。

## 三、逻辑严密性评估
- **正确性**：`fixed` 四象限判定与 `transform` 纠正逻辑自洽；`teleport` 仅在真正固定时启用，避免内容长期被移出文档流；占位根节点消除固定切换时的回流跳动。
- **边界处理**：`onMounted` 对不存在的 `target` 主动抛错；`onDeactivated` 重置 `fixed`，`onActivated` 重新测量；`useElementBounding` 在 SSR/无值下安全（值默认 0）。
- **潜在问题**：
  1. `update()` 依赖 `watchEffect` 与 `scroll` 事件双重触发，正常互补；但若 `scrollContainer` 在 `onMounted` 后才赋值，`useEventListener` 传入的 `shallowRef` 能否自动切换监听目标需确认（vueuse `useEventListener` 支持 ref 目标，会在 ref 变化时重新绑定，符合预期）。
  2. `target` 为 `document.documentElement` 时 `targetRect` 仅跟踪视口顶，与预设 `position:top` 语义一致；但若用户同时误配 `target`+`bottom` 仍按现有分支计算，行为可接受。
  3. `transform` 仅在 `fixed` 且存在偏差时生效，否则为空字符串，不会污染布局。
- **结论**：实现正确、设计合理，边界与 keep-alive 场景均有覆盖，无需修改。

## 附：分析文件清单
- packages/components/affix/index.ts
- packages/components/affix/src/affix.ts
- packages/components/affix/src/affix.vue
- packages/components/affix/style/css.ts
- packages/components/affix/style/index.ts

# `<Tour>` 组件源码分析报告

## 一、功能逻辑
`ElTour` 是新手引导/分步游览组件：按 `current` 步骤依次高亮页面上的目标元素（`target`），在其旁展示引导卡片，并用遮罩（mask）挖空目标区域以聚焦注意力。它是 Element Plus 较新的复合组件，内部整合了浮层定位、遮罩挖空、焦点陷阱与步骤导航。

- **对外 API**：
  - Props（`TourProps`）：`modelValue`(开关)、`current`(受控步骤)、`showArrow`、`showClose`、`closeIcon`、`placement`、`contentStyle`、`mask`(boolean|{style,color})、`gap`(offset/radius)、`zIndex`、`scrollIntoViewOptions`、`type`('default'|'primary')、`appendTo`、`closeOnPressEscape`、`targetAreaClickable`。
  - 事件：`update:modelValue`、`update:current`、`change`、`close`、`finish`。
  - 子组件：`ElTourStep`（同包静态属性 + `withNoopInstall` 导出）。
- **上下游调用关系**：
  - 依赖：`@floating-ui/dom`（浮层定位 `computePosition`/`autoUpdate`/`flip`/`shift`/`offset`/`arrow`/`detectOverflow`）、`@element-plus/hooks`（`useNamespace`/`useZIndex`/`useLocale`/`useLockscreen`）、`@element-plus/components/button`/`icon`/`focus-trap`、`@vueuse/core`（`useWindowSize`）、`@element-plus/utils`（`isBoolean`/`isUndefined`/`flattedChildren`/`omit`/`keysOf` 等）、`CloseComponents`。`lodash-unified`（`omit`）。
  - 被使用：仅 `packages/components/index.ts` 与 `element-plus/component.ts` 导出，为终端用户级组件，库内无其他组件复用。
- **关键交互**：`ElTourSteps` 从默认插槽中筛选出 `ElTourStep` 节点并只渲染 `current` 那一项；`useTarget` 计算目标元素 `getBoundingClientRect` 并叠加 `gap` 得到挖空区域 `pos`，目标不在视口内时自动 `scrollIntoView`；`useFloating` 用 floating-ui 把引导卡片定位到 target 旁；ESC 关闭由 `content.vue` 的 `focus-trap` release 触发 `onEscClose`。

## 二、技术架构与实现设计
- `index.ts`：注册 `ElTour` 并挂载 `TourStep` 子组件，导出 `types` 中 `TourMask`/`TourGap`/`TourBtnProps`。
- `src/tour.ts`：定义 `TourProps` 类型与运行时 `tourProps`（deprecate），`tourEmits` 带校验函数（如 `update:modelValue` 校验布尔）。
- `src/tour.vue`：编排根组件。
  - `current` 为受控/非受控双向计算属性：未传 `current` 时维护 `innerCurrent`；切换时 emit `update:current` 与 `change`。
  - 大量 `mergedXxx` computed 实现「step 级属性覆盖 tour 级属性」的合并策略（placement/contentStyle/mask/showArrow/scrollIntoViewOptions/type），并 `provide(tourKey, …)` 向下共享 `currentStep`/`current`/`total`/`showClose`/`closeIcon`/`mergedType`/`ns`/`slots` 及 `updateModelValue`/`onClose`/`onFinish`。
  - watch `modelValue`：关闭时把 `current` 复位为 0；`useTarget` 返回 `pos` 与 `triggerTarget`（挖空后的虚拟 `reference`）。
- `src/steps.ts`：渲染函数用 `flattedChildren` 递归收集 `ElTourStep` 命名节点，统计 `total` 并 emit `update-total`，再渲染 `result[current]`。用 `cacheTotal` 避免重复 emit。
- `src/step.ts` / `step.vue`：单个步骤。`watch(props, immediate)` 把自身 props 写入注入的 `currentStep`，从而驱动 tour 层 `mergedXxx` 合并；`onPrev/onNext` 修改 `current`（受控时通过 emit 间接修改），`onNext` 到末步触发 `onFinish`；键盘左右键切换（`handleKeydown` 注册在 `window`，`onBeforeUnmount` 解绑）；指示器（indicators）默认圆点，支持 `#indicators` 插槽。
- `src/content.ts` / `content.vue`：引导卡片浮层，内部用 `el-focus-trap` 限制焦点，通过 `useFloating` 定位；渲染 `slot`（即 Steps 输出的当前 Step）与可选箭头。
- `src/mask.ts` / `mask.vue`：遮罩层。`path` 用 SVG 路径「外框矩形 - 挖空圆角矩形」实现镂空（even-odd 式双面 path）；`maskStyle.pointerEvents` 在「有 pos 且 targetAreaClickable」时为 `none`（让点击穿透到目标），否则 `auto`；`pathStyle.pointerEvents:'auto'` 使遮罩其余区域可交互；`useLockscreen` 锁定背景滚动。
- `src/helper.ts`：核心逻辑库。
  - `useTarget`：解析 target（字符串选择器/函数/元素）→ 取 rect → 叠加 gap 得 `mergedPosInfo`；构造 `triggerTarget`（带 `getBoundingClientRect` 的虚拟元素）供 floating 使用；监听 `open`/`target`/`resize`。
  - `tourKey`：`Symbol('ElTour')` 类型化注入键。
  - `isInViewPort` + `scrollIntoView`：目标不在视口内时滚动进入。
  - `useFloating`：封装 floating-ui，生成 `contentStyle`/`arrowStyle`，`autoUpdate` 实时跟踪，`overflowMiddleware` 自定义 middleware 计算 `maxWidth`。
- `src/types.ts`：`TourMask`/`TourGap`/`TourBtnProps`/`PosInfo` 类型定义。

## 三、逻辑严密性评估
- **正确性**：受控 `current`/非受控 `innerCurrent` 的双向计算属性切换逻辑正确；`Steps` 筛选 `ElTourStep` 并索引渲染正确；floating-ui 定位 + 自定义 overflow middleware 合理；SVG 镂空路径算法（`M...Z M...z` 双面闭合）正确实现遮罩挖空。
- **边界处理**：
  - `mergedShowMask = !!mergedMask && modelValue`：关闭或禁遮罩时不渲染 mask。
  - `triggerTarget` 在 `!mergedMask || !targetEl || !window.DOMRect` 时回退为真实元素，保证无遮罩场景仍可定位。
  - `contentStyle` 在无 reference 时居中显示（`fixed` + translate），对应 `target` 为空的「屏幕居中」模式。
  - `getGapOffset` 支持 `offset` 为 `[x,y]` 数组或单值，默认 6。
- **潜在问题**：
  - `Steps.ts` 中 `filterSteps(flattedChildren(children![0]?.children))` 仅展开默认插槽的**第一个子节点**的 children，而非整个默认插槽；若用户把 `<el-tour-step>` 包在额外 wrapper 中（如 `v-for` 在嵌套层或条件 `<template v-if>`），可能出现筛选遗漏。当前依赖 `flattedChildren` 会展开嵌套，但 `children![0]?.children` 仅取首子，存在边界脆弱性。
  - `tour.vue` 的 `<slot v-if="false" name="indicators">` 仅为 IDE 类型提示，不实际渲染；但 `step.vue` 中 `tourSlots.indicators` 来自注入的 `slots`，即 tour 层的 `$slots`，用户需在 `<el-tour>` 上声明 `#indicators` 才能生效——两处 slots 来源一致，但 `v-if="false"` 的占位写法易令人误解。
  - `step.vue` 的 `handleKeydown` 直接挂在 `window` 上，多个 Tour 并存或全局 keydown 监听未做 `modelValue` 守卫，可能在 Tour 关闭后仍残留监听一帧（已用 `onBeforeUnmount` 解绑，风险低）。
  - `mask.vue` 的 `pointerEvents` 逻辑：`targetAreaClickable=true` 时整层 mask 为 `none`，而 `pathStyle` 用 `auto` 恢复镂空区域为可点——但若 `pos` 为 null（无目标），mask 全屏 `auto`，符合预期；镂空区域点击行为依赖 SVG path 的 `pointerEvents`，与外层 `none` 协作正确。
  - `helper.ts` 的 `useFloating` 在 `onMounted` 注册 `autoUpdate`，但 `referenceRef`/`contentRef` 在 `onMounted` 时若已就绪才注册；若 content 为 `v-if="modelValue"` 延迟挂载，首次 `watchEffect(update)` 会在挂载后触发，时序正确。
- **结论**：Tour 组件架构清晰、模块化良好（定位/遮罩/步骤/内容四层解耦），合并策略与受控模式实现正确；主要需注意 `Steps` 对默认插槽结构的假设（首子展开）在多 wrapper 嵌套场景的脆弱性，以及 window 级 keydown 监听的守卫。整体稳健，建议性优化为主。

## 附：分析文件清单
- packages/components/tour/index.ts
- packages/components/tour/src/tour.ts
- packages/components/tour/src/tour.vue
- packages/components/tour/src/steps.ts
- packages/components/tour/src/step.ts
- packages/components/tour/src/step.vue
- packages/components/tour/src/content.ts
- packages/components/tour/src/content.vue
- packages/components/tour/src/mask.ts
- packages/components/tour/src/mask.vue
- packages/components/tour/src/helper.ts
- packages/components/tour/src/types.ts
- packages/components/tour/style/css.ts
- packages/components/tour/style/index.ts

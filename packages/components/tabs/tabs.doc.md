# `<tabs>` 组件源码分析报告

## 一、功能逻辑
`Tabs`（`ElTabs`）是标签页容器，内置 `TabNav`（标签导航条+滚动+键盘导航）、`TabBar`（滑动激活条）与 `TabPane`（面板）。支持 `card`/`border-card` 类型、四向 `tabPosition`、可编辑（add/remove）、`stretch` 等宽、`beforeLeave` 切换拦截，并完整实现 ARIA（`role=tab/tablist/tabpanel`、`aria-selected`、`aria-controls` 等）。

- **对外 API**：`type`、`closable`、`addable`、`editable`、`modelValue`（当前页 name）、`defaultValue`、`tabPosition`、`beforeLeave`、`stretch`、`tabindex`。事件：`update:modelValue`/`tab-click`/`tab-change`/`edit`/`tab-remove`/`tab-add`。实例暴露 `currentName`、`tabNavRef`。子组件 `TabPane`：`label`、`name`、`closable`、`disabled`、`lazy`。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`、`useOrderedChildren` 收集 `ElTabPane`）；`@vueuse/core`（`useElementSize`/`useResizeObserver`/`useDocumentVisibility`/`useWindowFocus`）；`virtual-list` 的 `useWheel`；`lodash-unified`（`clamp`/`omit`）；`@element-plus/components/icon` + `Plus`/`ArrowLeft`/`ArrowRight`/`Close` 图标；`@element-plus/constants`（`EVENT_CODE`/`UPDATE_MODEL_EVENT`）；`@element-plus/utils`（诸多工具）。
  - `index.ts` 经 `withInstall(Tabs, { TabPane })` 与 `withNoopInstall(TabPane)` 同时导出 `ElTabs`/`ElTabPane`；真正的 `TabPane` 实现位于本目录 `src/tab-pane.vue`，而 `packages/components/tab-pane/` 仅为样式别名目录（见 `tab-pane.doc.md`）。
  - 作为通用导航组件被大量业务页面复用；本身无强下游依赖。

## 二、技术架构与实现设计
- **根组件（tabs.tsx / `Tabs`）**：
  - `useOrderedChildren(getCurrentInstance(), 'ElTabPane')` 收集面板 `panes`，并渲染 `<PanesSorter />` 重排 DOM 维持顺序。
  - `currentName` 初始化为 `modelValue ?? defaultValue ?? '0'`；`setCurrentName(value, trigger)` 先执行 `beforeLeave`（支持同步 boolean / 异步 Promise，拒绝时 `try/catch` 吞掉取消切换），通过后再写 `currentName`、按 `trigger` 发 `update:modelValue`+`tabChange`，并在焦点处于面板内时自动把焦点移到新激活标签。
  - `provide(tabsRootContextKey, { props, currentName, registerPane, unregisterPane, nav$ })`；`expose` 暴露 `currentName` 与 `tabNavRef`（`omit(nav$, ['scheduleRender'])`）。
  - **渲染顺序调整（`swapChildren`）**：对 `bottom`/`right` 方位，在 `onVnodeMounted`/`onVnodeUpdated` 时把 DOM 中面板与 header 交换位置（视觉上标题在下/在右），而逻辑结构不变。
  - 渲染产出 `header`（`TabNav` + 可新增按钮，按钮支持 `add-icon` 插槽与 Enter 键新增）与 `content`（`default` 插槽）。
- **标签导航（tab-nav.tsx / `TabNav`）**：
  - `inject(tabsRootContextKey)`，无则 `throwError`。
  - **标签项渲染**：遍历 `panes` 生成 `role=tab` 的 `div`，`id=tab-{name}`、`aria-controls=pane-{name}`、`aria-selected`、动态 `tabindex`（仅激活项可聚焦）；`closable` 由 `pane.isClosable || (pane.props.closable!==false && editable)` 推导并显示关闭图标；点击 `emit('tabClick')`、Delete/Backspace 键触发 `tabRemove`。
  - **滑动激活条（`TabBar`）**：非卡片类型时在 `nav` 内渲染 `<TabBar :tabs :tabRefs>`，通过 `tabRefsMap`（以 `tabName` 为键收集 DOM）定位激活标签并计算位移。
  - **滚动体系**：`navOffset` 驱动 `translate` 位移；`update()` 依据 `navSize` 与容器尺寸决定 `scrollable`（含 `prev`/`next` 是否可点）；`scrollPrev`/`scrollNext` 按钮、`useWheel` 滚轮滚动、`useTabNavTouch` 触摸滚动（`clamp` 约束 0~maxOffset）；`scrollToActiveTab` 在激活项变化时把其滚动进可视区。
  - **键盘导航（`changeTab`）**：`onKeydown` 在 `tablist` 上捕获方向键，于「非 disabled 的 `[role=tab]`」列表中循环移动焦点并触发点击；`useDocumentVisibility`/`useWindowFocus` 监听窗口可见/焦点以临时禁用自动聚焦（`focusable`），避免后台标签页抢占焦点。
  - **按需重渲染**：用 `shallowRef tracker` + `triggerRef` 的 `scheduleRender`（由 `TabPane` 的 label 插槽变化时调用），在渲染中读取 `tracker.value` 触发一次队列化重渲染。
- **滑动条（tab-bar.vue / `TabBar`）**：`getBarStyle()` 遍历 `tabs` 找到 `active` 的项，以其 DOM 的 `offsetLeft/offsetTop` 与 `clientWidth/clientHeight`（扣除 padding）计算 `width/height` 与 `transform: translate`；`watch(tabs, immediate)` + 对每个 tab 的 `useResizeObserver` 在尺寸/激活变化时 `update()`；`barVisible` 处理 `defaultValue` 场景避免首屏错位；`barReady` 双 `rAF` 后再启用过渡动画。
- **面板（tab-pane.vue / `TabPane`，详见 `tab-pane.doc.md`）**：注册 `pane` 上下文（含 `active`/`paneName`/`isClosable`/`isFocusInsidePane` 等）；`v-show=active` + `shouldBeRender`（懒加载 `!lazy || loaded || active`）；`onBeforeUpdate` 检测 label 插槽变化触发 `scheduleRender()`。
- **触摸 composable（use-tab-nav-touch.ts）**：以 `TOUCH_SCROLL_THRESHOLD=5` 区分主轴/交叉轴手势，仅在主轴方向且 `event.cancelable` 时 `preventDefault` 并 `clamp` 更新 `navOffset`，实现原生顺滑的触摸滚动。
- **类型中枢（constants.ts）**：定义 `TabPaneName`、`TabsPaneContext`、`TabsRootContext` 与 `tabsRootContextKey: InjectionKey`（Symbol，类型安全注入）。

## 三、逻辑严密性评估
- **正确性**：受控 `modelValue` 与内部 `currentName` 双向同步；`beforeLeave` 同步/异步双路径均正确处理（拒绝/返回 false 即取消）；滚动 `clamp(0, navSize-containerSize)` 不会越界；键盘导航在 disabled 项间正确跳过并循环；ARIA 属性齐备，无障碍达标。
- **边界**：`defaultValue`/`modelValue` 均缺省时回退 `'0'`，若面板未命名则可能无激活项（属调用方约定问题）；`swapChildren` 仅处理「面板+header」两子节点，结构稳定时正确；`scrollable` 在内容不足时置 `false` 并重置 `navOffset=0`。
- **潜在问题**：
  1. **render 副作用**：`TabNav` 渲染中为 `pane.index = `${index}`` 直接赋值（在 render 函数内产生副作用），虽幂等但不符 Vue 纯渲染理念，极端并发更新下存在隐患；建议用 `provide`/显式 watch 下发序号。
  2. **`tabRefsMap` 键依赖 `tabName`**：若两个面板 `name` 相同会互相覆盖导致 `TabBar` 计算错误，但 `name` 本应唯一，属使用约束。
  3. `TabBar.getBarStyle` 依赖 `window.getComputedStyle` 与 DOM 尺寸，SSR/首帧可能取不到，已用 `barReady`/`barVisible` 兜底，基本安全。
  4. `expose` 的 `tabNavRef` 用 `omit` 剔除 `scheduleRender`，但 `TabNavInstance` 类型仍声明含该方法，类型与运行时不严丝合缝。
- **结论**：架构完整、交互与无障碍实现成熟；主要可优化点为「render 内赋值 index」的副作用，整体无需紧急修改。

## 附：分析文件清单
- `packages/components/tabs/index.ts`
- `packages/components/tabs/src/tabs.tsx`
- `packages/components/tabs/src/tab-nav.tsx`
- `packages/components/tabs/src/tab-bar.ts`
- `packages/components/tabs/src/tab-bar.vue`
- `packages/components/tabs/src/tab-pane.ts`
- `packages/components/tabs/src/tab-pane.vue`
- `packages/components/tabs/src/constants.ts`
- `packages/components/tabs/src/composables/use-tab-nav-touch.ts`
- `packages/components/tabs/style/css.ts`
- `packages/components/tabs/style/index.ts`

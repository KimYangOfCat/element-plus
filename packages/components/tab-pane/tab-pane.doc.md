# `<tab-pane>` 组件源码分析报告

## 一、功能逻辑
`TabPane`（`ElTabPane`）是 `Tabs` 内的单个面板内容容器，本身不独立使用，必须作为 `<el-tabs>` 子节点。它向父级 `Tabs` 注册自身上下文（名称、是否激活、是否可关闭、焦点检测等），并负责面板内容的渲染与懒加载（`lazy`）。

- **对外 API**：`label`（标签文本，也可用 `label` 插槽）、`name`（标识，默认按序号）、`closable`、`disabled`、`lazy`（懒渲染）。插槽：默认内容插槽、`label` 插槽。激活态、命名等由父级 `Tabs`/`TabNav` 调度。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`）；`@element-plus/utils`（`throwError`）；通过 `inject(tabsRootContextKey)` 接入 `Tabs` 根上下文（注册/注销面板、读取 `currentName`/`props`）。
  - **重要结构说明**：`packages/components/tab-pane/` 目录**仅含样式入口**（`style/css.ts`、`style/index.ts`），真正的 `TabPane` 实现位于 **`packages/components/tabs/src/tab-pane.vue`**（由 `tabs/index.ts` 以 `withNoopInstall(TabPane)` 导出为 `ElTabPane`）。本目录为分包/样式树-shaking 用的「薄别名目录」，逻辑分析以 `tabs/src/tab-pane.vue` 为准。
  - 由 `Tabs` 在 `<slot />` 中收集，无独立下游依赖。

## 二、技术架构与实现设计
（逻辑实现见 `tabs/src/tab-pane.vue`，详见 `tabs.doc.md`「二、技术架构」；此处聚焦本目录职责）
- `tab-pane/style/index.ts`：引入 base 样式与 `theme-chalk/src/tab-pane.scss`，作为 `ElTabPane` 的样式入口。
- `tab-pane/style/css.ts`：引入已编译 `el-tab-pane.css` 与 base css，供全量 css 引入。
- 组件本体 `tab-pane.vue` 关键设计（摘要）：
  - `inject(tabsRootContextKey)`，缺失则 `throwError` 强约束包裹关系。
  - `active = computed(() => tabsRoot.currentName.value === (props.name ?? index.value))`；`paneName = props.name ?? index.value`；`isClosable = props.closable ?? tabsRoot.props.closable`。
  - `loaded` 在首次 `active` 时置 true；`shouldBeRender = !lazy || loaded || active`，配合 `v-if` 控制懒加载，`v-show=active` 控制显示/隐藏。
  - 注册 `pane`（含 `uid`/`getVnode`/`slots`/`props`/`paneName`/`active`/`index`/`isClosable`/`isFocusInsidePane`），`onBeforeUnmount` 注销；`onBeforeUpdate` 若 `slots.label` 变化则调用 `tabsRoot.nav$.value?.scheduleRender()` 触发 TabNav 重渲染。
  - 暴露 `isFocusInsidePane()` 供 `Tabs.setCurrentName` 在切换后把焦点移回新激活标签。

## 三、逻辑严密性评估
- 因 `tab-pane/` 仅含样式文件，逻辑评估对象为 `tabs/src/tab-pane.vue`（已并入 `tabs.doc.md` 第三部分）。核心结论：懒加载 `v-if`+`v-show` 组合正确，激活态与 `currentName` 联动准确；需注意 `TabNav` 在 render 内为 `pane.index` 赋值的副作用（见 `tabs.doc.md`）。其余无功能性缺陷。

## 附：分析文件清单
- `packages/components/tab-pane/style/css.ts`
- `packages/components/tab-pane/style/index.ts`
- （实际组件实现，跨目录引用）`packages/components/tabs/src/tab-pane.vue`
- （实际组件实现，跨目录引用）`packages/components/tabs/src/tab-pane.ts`

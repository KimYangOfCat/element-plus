# `<collapse-item>` 组件源码分析报告

## 一、功能逻辑

`ElCollapseItem` 是**折叠面板的单个面板项**，负责渲染标题头（含图标）与可折叠的内容区，并把用户的点击/键盘交互上报给父容器 `ElCollapse` 来切换自身的展开状态。其真实实现并不在 `packages/components/collapse-item/`（该目录仅含样式入口），而是定义在 `packages/components/collapse/src/` 下的 `collapse-item.vue`、`collapse-item.ts` 与 `use-collapse-item.ts`，依赖父容器 `ElCollapse` 通过 `provide` 注入的上下文。

- **对外 API**（`CollapseItemProps`）：`title`(默认空)、`name`(唯一标识，`CollapseActiveName`)、`icon`(默认 `ArrowRight`)、`disabled`。提供默认插槽（内容）与具名插槽 `title`/`icon`（均带 `is-active` 作用域）。
- **上下游调用关系**：
  - 依赖 `collapseContextKey`（来自 `collapse/src/constants.ts`）：通过 `inject` 获取父容器 `ElCollapse` 的 `activeNames` 与 `handleItemClick`。若脱离 `ElCollapse` 使用，`collapse` 为 `undefined`，点击不会生效（设计上必须置于 `ElCollapse` 内）。
  - 依赖 `useNamespace`、`useIdInjection`（`@element-plus/hooks`）：生成类名与稳定/自增 id。
  - 依赖 `ElCollapseTransition`（`@element-plus/components/collapse-transition`）：用于内容区的展开/收起过渡。
  - 依赖 `ElIcon`（`@element-plus/components/icon`）与 `ArrowRight`（`@element-plus/icons-vue`）：渲染折叠箭头。
  - 被 `ElCollapse` 通过 `withInstall(Collapse, { CollapseItem })` 作为子组件挂载，用户在 `<el-collapse>` 内书写 `<el-collapse-item>`。

## 二、技术架构与实现设计

### 1. `collapse-item.ts`（props 定义）
- `CollapseItemProps` 接口（3.0 首选）+ `collapseItemProps`（`buildProps`，`@deprecated`）。
- `icon` 默认 `ArrowRight`；`name` 默认 `undefined`，运行时由 `useCollapseItem` 生成回退 id。

### 2. `collapse-item.vue`（核心组件）
- 模板：
  - 头部 `<div role="button" :class="headKls" :aria-expanded="isActive" :aria-controls="scopedContentId" ...>`：含标题插槽、图标插槽（默认 `<el-icon><component :is="icon"/></el-icon>`），绑定 `@click`/`@keydown.space.enter.stop`/`@focus`/`@blur`。
  - 内容区 `<el-collapse-transition><div v-show="isActive" role="region" ...>`：仅当 `isActive` 时显示，`aria-hidden`/`aria-labelledby` 保证无障碍。
- 逻辑：`useCollapseItem(props)` 返回 `focusing/id/isActive/handleFocus/handleHeaderClick/handleEnterClick`；`useCollapseItemDOM(props, {focusing,isActive,id})` 返回各区域类名与 scoped id；`defineExpose({ isActive })`。

### 3. `use-collapse-item.ts`
- `useCollapseItem`：
  - `inject(collapseContextKey)` 取得父容器上下文。
  - `id = computed(() => idInjection.current++)`：每次计算自增（用于生成 scoped id）。
  - `name = computed(() => props.name ?? `${namespace}-id-${prefix}-${id}`)：未传 `name` 时以 id 作为唯一标识。
  - `isActive = computed(() => collapse?.activeNames.value.includes(unref(name)))`：判断是否激活。
  - `handleFocus()`：延时 50ms，若非点击则 `focusing=true`，用于键盘聚焦样式；点击后置 `isClick=true` 抑制聚焦高亮。
  - `handleHeaderClick(e)`：`props.disabled` 直接 return；若点击落在 `input/textarea/select` 内则忽略（避免与表单控件冲突）；否则 `collapse?.handleItemClick(unref(name))` 并清除聚焦、标记点击。
  - `handleEnterClick(e)`：键盘 space/enter 触发，同样拦截表单控件，调用 `handleItemClick`，并 `e.preventDefault()`。
- `useCollapseItemDOM(props, {focusing,isActive,id})`：集中计算 `rootKls`(`el-collapse-item` + `is-active`/`is-disabled`)、`headKls`(`is-active`/`focusing`)、`arrowKls`、`itemTitleKls`、`itemWrapperKls`、`itemContentKls`，以及 `scopedContentId`/`scopedHeadId`（基于 `id` 的 `el-collapse-content-{id}`/`head-{id}`），用于 `aria-controls`/`aria-labelledby` 关联。

## 三、逻辑严密性评估

- **正确性**：`isActive` 依赖父容器 `activeNames` 的 `includes(name)`，与父状态机完全同步；`v-show` 配合 `ElCollapseTransition` 实现平滑展开/收起；点击与键盘事件均正确上报至父容器集中处理，符合"状态上提"设计。
- **边界处理**：
  - `disabled` 在 `handleHeaderClick` 首行即 return，且 `headKls` 含 `is-disabled`、`tabindex` 在 disabled 时为 `undefined`，交互与可访问性一致。
  - 点击落在表单控件内被 `closest('input, textarea, select')` 拦截，避免误触收起（如面板内含输入框时点击输入框不会切换）。
  - 缺少 `name` 时自动生成唯一 id 回退，保证可作为 `activeNames` 的 key。
  - `handleFocus` 的 50ms 延时 + `isClick` 标志避免鼠标点击也产生聚焦样式，体验细腻。
- **潜在问题**：
  - **脱离父容器使用**：`collapse` 为 `undefined` 时所有交互静默失效且无告警，用户若误把 `el-collapse-item` 单独使用会"毫无反应"。可考虑在开发环境 `inject` 失败时 `debugWarn`。
  - `id` 使用 `idInjection.current++` 自增生成，每次 `name` computed 重算都会递增，导致 `scopedContentId`/`scopedHeadId` 在重渲染时变化（见 `collapse` 报告同一条）。虽不影响功能，但不利于稳定 id 与单测。
  - `handleEnterClick` 仅拦截 `input/textarea/select`，对 `contenteditable` 等未覆盖，属极小概率场景。
- **结论**：面板项实现完备、无障碍与交互细节到位；主要可改进点为"脱离父容器时的开发期告警"与 id 稳定性，整体无需强制修改。

## 附：分析文件清单

- `packages/components/collapse-item/style/index.ts`
- `packages/components/collapse-item/style/css.ts`
- `packages/components/collapse/src/collapse-item.vue`（实际组件实现）
- `packages/components/collapse/src/collapse-item.ts`（props 定义）
- `packages/components/collapse/src/use-collapse-item.ts`（核心交互逻辑）
- `packages/components/collapse/src/constants.ts`（`collapseContextKey`，被 inject）
- `packages/components/collapse/src/use-collapse.ts`（`provide` 上下文，被依赖）
- （依赖组件：`collapse-transition`、`icon`）

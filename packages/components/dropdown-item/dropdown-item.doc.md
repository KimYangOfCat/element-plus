# `<dropdown-item>` 组件源码分析报告

## 一、功能逻辑
`ElDropdownItem` 下拉菜单项：作为 `ElDropdown` 的子项，渲染一条可点击/可禁用的菜单项，支持 `command`（点击后派发给 Dropdown 的 `command` 回调）、`disabled`、`divided`（上分割线）、`icon`（图标）与 `textValue`。它自身不直接渲染最终 DOM，而是「`<el-roving-focus-item>` 包裹 `<el-dropdown-item-impl>`」的两层结构，由父包 `dropdown` 内的实现文件承载逻辑，本目录 `dropdown-item/` 仅保留样式入口。

- **上下游调用关系**：
  - 依赖（功能实现位于 `packages/components/dropdown/src/`）：`dropdown-item.vue`（包装层：`roving-focus-item` + `dropdown-item-impl`，事件编排）、`dropdown-item-impl.vue`（`<li>` 实现 + 键盘/焦点）、`dropdown.ts` 的 `dropdownItemProps`（command/disabled/divided/textValue/icon）、`useDropdown.ts`（注入实例取 `hideOnClick`/`handleClick`/`commandHandler`）、`tokens.ts`（`DROPDOWN_INJECTION_KEY`/`DROPDOWN_INSTANCE_INJECTION_KEY`）；并依赖 `roving-focus-group`（`ElRovingFocusItem`、`ROVING_FOCUS_GROUP_ITEM_INJECTION_KEY`、`ROVING_FOCUS_ITEM_COLLECTION_INJECTION_KEY`）、`collection`（`COLLECTION_ITEM_SIGN`）、`icon`、`utils`（`composeEventHandlers`/`whenMouse`）。
  - 被使用：仅作为 `ElDropdown` 的子组件；通过 `dropdown/index.ts` 的 `withNoopInstall(DropdownItem)` 与 `withInstall(Dropdown, { DropdownItem })` 完成安装，`ElDropdown.DropdownItem` 可直接在模板书写 `<el-dropdown-item>`。
  - 对外 API：props（command/disabled/divided/textValue/icon）、默认插槽（文本）、`#icon` 插槽；原生派发 `click`/`pointermove`/`pointerleave` 经内部转译为父菜单的 `command` 与关闭行为。

## 二、技术架构与实现设计
- **`src/dropdown-item.vue`（位于 dropdown 包，包装层）**：`defineComponent({ name:'ElDropdownItem', components:{ ElRovingFocusItem, ElDropdownItemImpl }, inheritAttrs:false, props: dropdownItemProps, emits:['pointermove','pointerleave','click'] })`。
  - 模板：`<el-roving-focus-item :focusable="!disabled">` 内嵌 `<el-dropdown-item-impl v-bind="propsAndAttrs">`（透传 props+attrs 给实现层），并转发 `#icon` 与默认插槽。
  - `setup`：`useDropdown()` 取 `elDropdown`；`inject(DROPDOWN_INJECTION_KEY)` 取 `onItemEnter`/`onItemLeave`（悬停聚焦/失焦）。三套组合事件：
    - `handlePointerMove`：`composeEventHandlers(emit pointermove, whenMouse(...))`——鼠标悬停且非禁用时调用 `onItemEnter` 聚焦当前项；若项是含 `document.activeElement`（如 input）的复杂节点则跳过，避免干扰输入。
    - `handlePointerLeave`：`composeEventHandlers(emit pointerleave, whenMouse(onItemLeave))`。
    - `handleClick`：`composeEventHandlers(emit click, handler)`——禁用时 `stopImmediatePropagation` 阻断；否则若 `elDropdown.hideOnClick.value` 为真则 `handleClick()` 关闭菜单，并 `elDropdown.commandHandler(props.command, instance, e)` 派发 `command`。
  - `propsAndAttrs = computed(() => ({...props, ...attrs}))`（注释说明直接 `v-bind={...$props,...$attrs}` 会触发类型错误，故用 computed 规避）。
- **`src/dropdown-item-impl.vue`（位于 dropdown 包，实现层）**：`defineComponent({ name:'DropdownItemImpl', components:{ ElIcon }, props: dropdownItemProps, emits:['pointermove','pointerleave','click','clickimpl'] })`。
  - 模板：`v-if="divided"` 先渲染 `<li role="separator" :class="bem('menu','item','divided')">` 分割线；主体 `<li :ref="itemRef" :role :tabindex :aria-disabled :class>` 含 `icon`/插槽，监听 `click→emit('clickimpl')`、`focus`/`keydown.self`/`mousedown`/`pointermove`/`pointerleave`。
  - `setup`：`inject(DROPDOWN_INJECTION_KEY)` 取 `role`（菜单 `menu`→`menuitem`，`navigation`→`link`，其余→`button`）；`inject(ROVING_FOCUS_ITEM_COLLECTION_INJECTION_KEY)` 与 `ROVING_FOCUS_GROUP_ITEM_INJECTION_KEY` 合并出 `itemRef = composeRefs(collectionItemRef, rovingFocusGroupItemRef)`（同时登记到焦点收集与漫游组）；`role`/`tabIndex`/`handleFocus`/`handleMousedown` 由漫游组提供；`handleKeydown` 在 `Enter`/`Space`/`NumpadEnter` 时 `preventDefault`+`stopImmediatePropagation` 并 `emit('clickimpl')`，把键盘激活转为与鼠标一致的「点击」，再叠加漫游组自身的 `handleItemKeydown`。
- **`style/css.ts`**：引入 base 与 `@element-plus/theme-chalk/el-dropdown-item.css`（菜单项样式由该主题文件提供，因 DOM 由 `dropdown-item-impl.vue` 渲染，样式归属 `dropdown-item` 命名空间）。
- **`style/index.ts`**：引入 base 与 theme-chalk 的 `dropdown-item.scss` 源文件（完整样式）。
- **`index.ts`（位于 dropdown 包）**：见 `dropdown/index.ts`——负责把 `DropdownItem` 与 `Dropdown` 打包安装。

> 说明：本目录 `dropdown-item/` 在仓库中为「轻量子包」，仅含样式入口；逻辑源码由 `dropdown/src/dropdown-item.vue` 与 `dropdown/src/dropdown-item-impl.vue` 提供，二者通过 `withInstall`/`withNoopInstall` 联动。

## 三、逻辑严密性评估
- **正确性**：包装层与实现层职责分离——包装层负责「业务语义（command/hideOnClick/悬停聚焦）」，实现层负责「DOM/键盘/焦点」，通过 `propsAndAttrs` 透传与 `clickimpl` 事件桥接，链路清晰；键盘 `Enter`/`Space` 与鼠标点击汇于同一 `handleClick`，保证 command 派发一致；`role` 随父菜单 `role` 自适应，无障碍正确。
- **边界处理**：`disabled` 时 `focusable=false`、点击 `stopImmediatePropagation` 阻断、悬停 `onItemLeave` 退出，三处一致拦截；`divided` 渲染独立分隔 `<li>`，不影响主项；复杂节点（含 input）的悬停聚焦跳过判断避免干扰输入；脱离 `ElDropdown` 时 `useDropdown` 默认 `{}` 不崩。
- **潜在问题**：
  1. 与 `el-dropdown` 同理，`DROPDOWN_INSTANCE_INJECTION_KEY` 为字符串键，错误作用域下会静默拿到空对象（仅影响 command/关闭，不会报错），可能掩盖组件误用。
  2. 两层组件（`dropdown-item` 包装 + `dropdown-item-impl`）分别 `props: dropdownItemProps` 且用 `v-bind="propsAndAttrs"` 透传，若 attrs 中含与事件同名的 prop 可能引发重复绑定，但实际场景罕见。
  3. `textValue` prop 被声明但当前实现中未被消费（仅占位用于未来无障碍/类型搜索），属预留字段。
- **结论**：菜单项「包装 + 实现」双层拆分合理、键盘与无障碍处理到位，无功能性缺陷；本目录仅样式，逻辑正确性由 `dropdown/src` 保证，无需修改。

## 附：分析文件清单
- `packages/components/dropdown-item/style/css.ts`
- `packages/components/dropdown-item/style/index.ts`
- （功能实现见 `packages/components/dropdown/src/dropdown-item.vue` 与 `packages/components/dropdown/src/dropdown-item-impl.vue`，已在 `dropdown` 报告中分析）

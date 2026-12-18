# `<dropdown>` 组件源码分析报告

## 一、功能逻辑
`ElDropdown` 下拉菜单组件：在触发元素（默认插槽内容，或 `split-button` 模式的主按钮 + 箭头按钮）下方弹出菜单（`el-dropdown-menu`），支持 `click`/`hover`/`contextmenu`/`focus` 触发、键盘导航（方向键/`Enter`/`Space`/`Esc`/`Tab`）、`command` 回调派发、分组分割线、禁用、尺寸/方向/动画/延迟等完备能力。其浮层定位、显隐、焦点、无障碍语义**完全构建在 `el-tooltip`（popper）之上**，菜单内部交互由 `roving-focus-group` 实现。

- **上下游调用关系**：
  - 被依赖（核心）：`@element-plus/components/tooltip`（`ElTooltip`，承载 popper/显隐/trigger/`pure`/`focus-on-target`）、`@element-plus/components/roving-focus-group`（键盘焦点漫游）、`@element-plus/components/scrollbar`（菜单滚动）、`@element-plus/components/slot`（`ElOnlyChild` 保证触发槽单根）、`@element-plus/components/button`（`ElButton`/`ElButtonGroup`，split-button）、`@element-plus/components/icon`、`@element-plus/components/form`（`useFormSize`）、`@element-plus/components/popper`（`roleTypes`/`Placement`）、`@element-plus/components/collection`（`COLLECTION_ITEM_SIGN`）。
  - 依赖 hooks/utils：`useId`/`useLocale`/`useNamespace`；`addUnit`/`ensureArray`/`composeEventHandlers`/`whenMouse`；`@element-plus/constants`（`EVENT_CODE`）；`@element-plus/icons-vue`（`ArrowDown`）。
  - 被使用：作为基础菜单浮层，被 `popover` 等组件在类型/引用层面关联，更主要被用户直接用于操作菜单；子组件 `ElDropdownItem`/`ElDropdownMenu` 同包提供。
  - 对外 API：`dropdownProps`（trigger/virtualTriggering/effect/type/placement/popperOptions/size/splitButton/hideOnClick/loop/showArrow/showTimeout/hideTimeout/tabindex/maxHeight/popperClass/popperStyle/disabled/role/buttonProps/teleported/appendTo/persistent…）；`emits`：`visible-change`/`click`/`command`；`expose` 经 `tooltip` 实例。

## 二、技术架构与实现设计
架构为「**Tooltip 外壳 + 注入上下文 + 子组件协作**」，由 4 类单元组成：

- **`src/dropdown.vue`（容器/编排）**：
  - 模板：根 `<div>`（`ns.b()` + `is-disabled`）内嵌 `<el-tooltip>`：把 `trigger`/`placement`/`effect`/`popperClass`/`popperStyle`/`showArrow`/`teleported`/`appendTo`/`persistent`/`virtualRef` 等透传给 tooltip，并以 `:show-after="trigger==='hover'?showTimeout:0"`、`hide-after` 实现悬停延迟；`transition` 固定 `${ns}-zoom-in-top`；`@before-show/show/before-hide` 转发 `visible-change` 与键盘态处理。
  - content 插槽（`#content`）：`<el-scrollbar>`（按 `maxHeight` 限制 + `ns.e('list')` 视图类）包裹 `<el-roving-focus-group :current-tab-id="currentTabId">`，内部渲染 `<slot name="dropdown" />`（即 `el-dropdown-menu`）。
  - default 插槽：非 split 时用 `<el-only-child>` 包裹（保证触发元素单根 + 赋予 `role=button`/`tabindex`/`id=triggerId`）；split 时渲染 `<el-button-group>`（主按钮 `@click` 派发 `click`；箭头按钮 `role=button` + `aria-label`）。
  - setup：`provide(DROPDOWN_INJECTION_KEY, { contentRef, role, triggerId, isUsingKeyboard, onItemEnter, onItemLeave, handleClose })` 供子项/菜单消费；`provide(DROPDOWN_INSTANCE_INJECTION_KEY, { instance, dropdownSize, handleClick, commandHandler, trigger, hideOnClick })` 供 `el-dropdown-item` 调用命令/关闭。`contentRef` 由 `el-dropdown-menu` 的 `dropdownListWrapperRef` 反向绑定（即菜单 `<ul>` 成为 tooltip 的 `trigger-target-el`）。`onItemLeave` 在 hover 离开项时把焦点移回 `contentRef`（保持键盘焦点留在菜单）；`handleShowTooltip` 据 `event.type==='keydown'` 标记 `isUsingKeyboard`（决定是否显示键盘焦点环）。
- **`src/dropdown-item.vue`（菜单项包装）**：`<el-roving-focus-item>` 包裹 `<el-dropdown-item-impl>`，用 `composeEventHandlers`/`whenMouse` 组合指针与点击逻辑：`handlePointerMove` 在鼠标悬停且非禁用时聚焦该项（`onItemEnter`），若项是含 input 的复杂节点则跳过；`handleClick` 在点击（非键盘且未被阻止）后，按 `elDropdown.hideOnClick` 调 `handleClick()` 关闭，并 `commandHandler(props.command, instance, e)` 派发 `command`。`propsAndAttrs` 透传 props+attrs 给 impl。
- **`src/dropdown-item-impl.vue`（菜单项实现）**：纯 `<li>`（`divided` 时先渲染分隔 `<li role=separator>`）。`inject(DROPDOWN_INJECTION_KEY)` 取 `role`（菜单 `menu`→`menuitem`，`navigation`→`link`，其余→`button`，自适应无障碍角色）；`inject` roving-focus 的 collection/group item 上下文合并 `itemRef`（`composeRefs`）；`handleKeydown` 在 `Enter`/`Space`/`NumpadEnter` 时 `preventDefault`+`stopImmediatePropagation` 并 `emit('clickimpl')`（把键盘激活等同点击）；`role`/`tabIndex` 由 roving-focus 提供。
- **`src/dropdown-menu.vue`（菜单容器）**：`<ul>`（`role`/`aria-labelledby=triggerId`），`inject(DROPDOWN_INJECTION_KEY)` 取 `contentRef`/`role`/`triggerId`/`isUsingKeyboard`/`handleClose`，并 `inject(ROVING_FOCUS_GROUP_INJECTION_KEY)` 取得 `onBlur/onFocus/onKeydown/onMousedown`；`dropdownListWrapperRef = composeRefs(contentRef, rovingFocusGroupRef, rovingFocusGroupCollectionRef)` 把 `<ul>` 既作为 tooltip 内容聚焦目标又作为漫游焦点组根。`handleKeydown` 中 `Tab` 键 → `handleClose()`；`isUsingKeyboard` 为真时 `handleFocus` 才触发 roving 的 `onFocus`。
- **`src/useDropdown.ts`**：`useDropdown()` 注入 `DROPDOWN_INSTANCE_INJECTION_KEY`（默认 `{}`），导出 `elDropdown` 与 `_elDropdownSize`（`dropdownSize` computed）。`ElDropdownItem`/`ElDropdownMenu` 借此访问实例方法与尺寸。
- **`src/tokens.ts`**：`DROPDOWN_INJECTION_KEY`（Symbol，语义上下文）与 `DROPDOWN_INSTANCE_INJECTION_KEY`（**字符串 `'elDropdown'`**，实例上下文——刻意用字符串键以支持跨组件树的注入可达性）；两者类型分别为 `ElDropdownInjectionContext`/`IElDropdownInstance`。
- **`src/dropdown.ts`**：`dropdownProps`（`buildProps`，大量复用 `useTooltipTriggerProps`/`useTooltipContentProps`/`popper` 的 `roleTypes`/`Placement`）、`dropdownItemProps`、`dropdownMenuProps`（`onKeydown`）、`FIRST_KEYS`/`LAST_KEYS`/`FIRST_LAST_KEYS` 键盘常量、`IElDropdownInstance` 类型。
- **`src/instance.ts`**：`DropdownInstance` 类型。
- **`index.ts`**：`withInstall(Dropdown, { DropdownItem, DropdownMenu })` 把两个子组件挂到 `ElDropdown` 上，`withNoopInstall` 支持单独安装；重导出 `dropdown`/`instance`/`tokens`。
- **`style/`**：引入 base、`button`/`button-group`/`popper`/`scrollbar` 样式与 theme-chalk `dropdown`。

## 三、逻辑严密性评估
- **正确性**：把浮层位置/显隐/触发完全委托 tooltip，避免重复实现 popper；`contentRef` 经菜单 `<ul>` 反向绑定并作 `trigger-target-el`，使 tooltip 的焦点/虚拟触发指向正确节点；键盘激活（`Enter`/`Space`）经 impl 的 `handleKeydown` 转 `clickimpl`，与鼠标点击走同一 `handleClick` → `command`/`hideOnClick` 链路，单一出口；`role` 随 `dropdown` 的 `role` prop 自适应，无障碍语义正确。
- **边界处理**：`hideOnClick`/`command` 经 `useDropdown` 注入且有可选链，`ElDropdownItem` 脱离 `ElDropdown` 使用也不崩；`whenMouse` 保证悬停聚焦仅鼠标触发；`maxHeight` 经 `addUnit` 注入 scrollbar；split-button 下虚拟触发 + 双按钮结构处理完备。
- **潜在问题**：
  1. **`DROPDOWN_INSTANCE_INJECTION_KEY` 使用字符串 `'elDropdown'` 而非 Symbol**：虽为有意设计（保证注入可达），但普通字符串键存在与其他库/组件同名键冲突的理论风险；同时 `useDropdown` 默认返回 `{}`，若子项在错误作用域注入会得到「静默空对象」而非报错，可能掩盖误用。
  2. `onItemLeave` 在 hover 离开时 `contentEl?.focus()` 会把焦点强制移回菜单 `<ul>`，对含可编辑控件（input/textarea）的菜单项可能干扰输入焦点（已有 `target.contains(activeElement)` 的跳过判断，但仅在 `onItemEnter` 路径，离开路径无此保护）。
  3. `dropdown-item.vue` 的 `handleClick` 组合中，`if (elDropdown?.hideOnClick?.value)` 关闭逻辑与 `commandHandler` 始终派发——`hideOnClick=false` 时不关闭但依然派发 command，符合预期；但 `defaultPrevented` 的中断逻辑依赖上游 `emit('click')` 返回值，链路较长，需保证各层 `composeEventHandlers` 返回语义一致。
  4. `dropdown.ts` 中 `trigger` prop 复用了 `useTooltipTriggerProps.trigger` 但重写了 `type` 为 `Arrayable<Exclude<TooltipTriggerType,'focus'>>`——即 Dropdown 不支持 `focus` 触发（用字符串键 `'elDropdown'` 的实例注入与 tooltip 不同步），属合理裁剪但文档需对应。
- **结论**：Dropdown 是「在 Tooltip 之上做语义增强」的典范，浮层/焦点/键盘/无障碍分层清晰、协作严密；仅字符串注入键与 hover-离开焦点强制回拉两点值得关注，整体无需功能性修改。

## 附：分析文件清单
- `packages/components/dropdown/index.ts`
- `packages/components/dropdown/src/dropdown.ts`
- `packages/components/dropdown/src/dropdown.vue`
- `packages/components/dropdown/src/dropdown-item.vue`
- `packages/components/dropdown/src/dropdown-item-impl.vue`
- `packages/components/dropdown/src/dropdown-menu.vue`
- `packages/components/dropdown/src/instance.ts`
- `packages/components/dropdown/src/tokens.ts`
- `packages/components/dropdown/src/useDropdown.ts`
- `packages/components/dropdown/style/css.ts`
- `packages/components/dropdown/style/index.ts`

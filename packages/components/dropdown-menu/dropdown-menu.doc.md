# `<dropdown-menu>` 组件源码分析报告

## 一、功能逻辑
`ElDropdownMenu` 下拉菜单容器：作为 `ElDropdown` 的直接子节点，包裹一组 `el-dropdown-item`，渲染为语义化的 `<ul>` 列表，是键盘焦点漫游组（`roving-focus-group`）的根节点，统一承接 `focusin`/`focusout`/`keydown`/`mousedown` 并转交漫游组逻辑，同时把自身 `<ul>` 反向注册为 Tooltip 的内容聚焦目标（`contentRef`）。它**自身不实现菜单项逻辑**，而是「容器 + 焦点组根」，逻辑由 `dropdown` 包内的实现文件承载，本目录 `dropdown-menu/` 仅保留样式入口。

- **上下游调用关系**：
  - 依赖（功能实现位于 `packages/components/dropdown/src/`）：`dropdown-menu.vue`（`<ul>` 容器 + 漫游组根 + 键盘/失焦处理）、`dropdown.ts` 的 `dropdownMenuProps`（`onKeydown`）、`tokens.ts`（`DROPDOWN_INJECTION_KEY`）、`useDropdown.ts`；并依赖 `roving-focus-group`（`ROVING_FOCUS_COLLECTION_INJECTION_KEY`/`ROVING_FOCUS_GROUP_INJECTION_KEY`）、`useNamespace`、`utils`（`composeEventHandlers`/`composeRefs`/`getEventCode`）、`constants`（`EVENT_CODE`）。
  - 被使用：仅作为 `ElDropdown` 的子组件（出现在 `el-dropdown` 的 `#dropdown` 插槽内）；通过 `dropdown/index.ts` 的 `withNoopInstall(DropdownMenu)` 与 `withInstall(Dropdown, { DropdownMenu })` 安装，`ElDropdown.DropdownMenu` 可直接书写 `<el-dropdown-menu>`。
  - 对外 API：props（`onKeydown` 回调）、默认插槽（菜单项）、`aria-labelledby` 自动关联到触发元素 `triggerId`。

## 二、技术架构与实现设计
- **`src/dropdown-menu.vue`（位于 dropdown 包）**：`defineComponent({ name:'ElDropdownMenu', props: dropdownMenuProps })`。
  - 模板：`<ul :ref="dropdownListWrapperRef" :class="dropdownKls" :style="rovingFocusGroupRootStyle" :tabindex="-1" :role="role" :aria-labelledby="triggerId" @focusin/@focusout/@keydown.self/@mousedown.self>` 内 `<slot />`（菜单项）。
  - `setup`：
    - `useDropdown()` 取 `_elDropdownSize`（父下拉尺寸，用于 `ns.bm('menu', size)` 类）。
    - `inject(DROPDOWN_INJECTION_KEY)` 取 `contentRef`（Tooltip 内容聚焦目标）、`role`、`triggerId`、`isUsingKeyboard`、`handleClose`。
    - `inject(ROVING_FOCUS_GROUP_INJECTION_KEY)` 取 `rovingFocusGroupRef`/`rovingFocusGroupRootStyle`/`onBlur`/`onFocus`/`onKeydown`/`onMousedown`；`inject(ROVING_FOCUS_COLLECTION_INJECTION_KEY)` 取 `collectionRef`。
    - `dropdownListWrapperRef = composeRefs(contentRef, rovingFocusGroupRef, rovingFocusGroupCollectionRef)`：把 `<ul>` 同时作为 Tooltip 的 `contentRef`（供 `el-dropdown` 的 `trigger-target-el`/`focus` 使用）与漫游焦点组根/收集根——一处 ref 多方复用，是「反向绑定」设计的关键。
    - `handleKeydown`：`composeEventHandlers(props.onKeydown, (e)=>{ if (EVENT_CODE.tab===code) return handleClose(); onKeydown(e) })`——`Tab` 键关闭菜单并把事件交给漫游组 `onKeydown` 处理其余方向键；注释预留「typeahead search」未实现。
    - `handleFocus`：`isUsingKeyboard.value && onFocus(e)`——仅在键盘驱动时启用漫游组焦点样式（避免鼠标点击产生多余焦点环）。
  - `dropdownKls = [ns.b('menu'), ns.bm('menu', size?.value)]`：`size` 来自 `_elDropdownSize`，影响菜单内项尺寸。
- **`style/css.ts`**：引入 base 与 `@element-plus/theme-chalk/el-dropdown-menu.css`（菜单列表样式由该主题文件提供，DOM 由 `dropdown-menu.vue` 渲染，样式归属 `dropdown-menu` 命名空间）。
- **`style/index.ts`**：引入 base 与 theme-chalk 的 `dropdown-menu.scss` 源文件（完整样式）。
- **`index.ts`（位于 dropdown 包）**：见 `dropdown/index.ts`——负责把 `DropdownMenu` 与 `Dropdown` 打包安装。

> 说明：本目录 `dropdown-menu/` 在仓库中为「轻量子包」，仅含样式入口；逻辑源码由 `dropdown/src/dropdown-menu.vue` 提供，通过 `withInstall`/`withNoopInstall` 联动。

## 三、逻辑严密性评估
- **正确性**：`<ul>` 作为漫游焦点组根 + Tooltip 内容目标双重身份，经 `composeRefs` 把 `contentRef` 正确写回父 `el-dropdown`（供 `trigger-target-el`/`focus` 使用），反向绑定链路闭环；`role`/`aria-labelledby` 由注入提供，无障碍语义正确；`Tab`→`handleClose`、`isUsingKeyboard` 控制焦点环，键盘交互自洽。
- **边界处理**：`@keydown.self`/`@mousedown.self` 加 `.self` 修饰，确保仅容器自身事件被处理、不冒泡干扰子项；`isUsingKeyboard` 守卫焦点样式避免鼠标误触；`onKeydown` 先执行用户 `props.onKeydown` 再委托漫游组，扩展点完整。
- **潜在问题**：
  1. `handleKeydown` 中 `handleClose()` 在 `Tab` 时直接关闭菜单，但若用户希望 Tab 仅在菜单内循环（不关闭），当前行为会失焦关闭——属有意的「Tab 退出」语义，但可能与部分用户的焦点陷阱预期不同。
  2. `// TODO: implement typeahead search` 表明「首字母快速检索」功能尚未实现，属已知待办，非缺陷。
  3. 与兄弟组件一致，`DROPDOWN_INJECTION_KEY` 注入使用 Symbol（安全），但 `DROPDOWN_INSTANCE_INJECTION_KEY` 仍是字符串键（见 dropdown 报告），本组件虽未直接使用实例键，但同包一致性需注意。
- **结论**：菜单容器职责清晰、焦点组与 Tooltip 反向绑定设计精巧、键盘与无障碍处理得当；除 Tab 关闭语义与未实现的 typeahead 外无功能缺陷，本目录仅样式，无需修改。

## 附：分析文件清单
- `packages/components/dropdown-menu/style/css.ts`
- `packages/components/dropdown-menu/style/index.ts`
- （功能实现见 `packages/components/dropdown/src/dropdown-menu.vue`，已在 `dropdown` 报告中分析）

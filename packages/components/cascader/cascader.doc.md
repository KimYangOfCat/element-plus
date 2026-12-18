# `cascader` 组件源码分析报告

## 一、功能逻辑

`cascader`（`<el-cascader>`）是级联选择器，在 `el-cascader-panel`（核心面板）之上封装了「输入框 + 浮层 + 标签/多选 + 搜索建议 + 键盘导航」的完整交互外壳，支持单选/多选、任意层级选中（checkStrictly）、清空、自定义分隔符、标签折叠、可搜索（过滤 + 虚拟列表建议面板）等。

- **对外 API（`CascaderComponentProps`，继承 `CascaderCommonProps`）**：`options`、`props`（面板配置，含 `multiple`/`checkStrictly`/`lazy`/`lazyLoad` 等）、`size`、`placeholder`、`disabled`、`clearable`、`clearIcon`、`filterable`、`filterMethod`、`separator`、`showAllLevels`、`collapseTags`/`maxCollapseTags`/`collapseTagsTooltip`、`debounce`、`beforeFilter`、`placement`/`fallbackPlacements`/`popperClass`/`popperStyle`/`teleported`/`effect`、`tagType`/`tagEffect`、`validateEvent`、`persistent`、`showCheckedStrategy`（`'parent'|'child'`）、`checkOnClickNode`、`showPrefix`、`fitInputWidth`，以及 `useEmptyValuesProps`（`valueOnClear`/`emptyValues`）等。
- **事件（`CascaderEmits`）**：`update:modelValue`、`change`、`focus`、`blur`、`clear`、`visibleChange`、`expandChange`、`removeTag`（均带类型守卫）。
- **关键交互**：
  - 浮层：`el-tooltip` 承载下拉内容；`togglePopperVisible` 控制显隐并 emit `visibleChange`；点击外部（自定义指令 `v-clickoutside`）关闭。
  - 多选标签：`genTag` 由选中节点生成 `Tag{ node,key,text,hitState,closable }`；`deleteTag` 调 `node.doCheck(false)` + `calculateCheckedValue`；支持 `collapseTags` 折叠与 hover tooltip 展开。
  - 搜索：`handleInput` → `useDebounceFn(handleFilter, debounce)` → `beforeFilter`（支持 Promise 异步拦截）→ `calculateSuggestions`：从面板 `getFlattedNodes` 过滤出命中节点，普通模式用 `el-scrollbar`、虚拟模式用 `el-fixed-size-list` 渲染建议列表，`updateStyle` 计算宽度（含 canvas 测量最长文本）。
  - 键盘：输入框 `handleKeyDown`（enter/down/esc/tab）、建议面板 `handleSuggestionKeyDown`（上下移动、enter 选中，虚拟列表用 `scrollToItem` + `focusNode`）。
- **上下游关系**：
  - **依赖（hooks/utils/directives/components）**：`el-cascader-panel`（核心，承载树/状态）、`el-input`、`el-tooltip`、`el-scrollbar`、`el-tag`、`el-icon`、`virtual-list`（`FixedSizeList`）、`@element-plus/directives`（`ClickOutside`）、`@element-plus/hooks`（`useLocale`/`useNamespace`/`useFormSize`/`useFormDisabled`/`useFormItem`/`useFocusController`/`useComposition`/`useEmptyValues`）、`@element-plus/utils`（`clamp`/`isClient`/`isPromise`/`getEventCode`/`focusNode`/`getSibling` 等）、`@element-plus/constants`（`CHANGE_EVENT`/`UPDATE_MODEL_EVENT`/`EVENT_CODE`）、`popperjs/core`、`lodash-unified`、`@vueuse/core`、`tag`/`tooltip`/`icon`/`icons-vue`。
  - **被使用**：被业务层直接使用（表单级联选择、地区选择等）；被 `form` 等引用为表单控件。

## 二、技术架构与实现设计

整体为「**外壳组件**」：所有树形数据、节点勾选、展开逻辑都在 `el-cascader-panel` 中，cascader 负责输入/浮层/标签/搜索/键盘等 UI 编排。

- **`cascader.ts`**：`CascaderComponentProps` 继承 `CascaderCommonProps` 与 `UseEmptyValuesProps`；`cascaderProps`（已废弃，3.0.0 移除）通过 `...CommonProps` 复用面板 props + 补充外壳 props；`cascaderEmits` 各事件带守卫（如 `change`/`update:modelValue` 用 `emitChangeFn` 恒真，`visibleChange` 校验 boolean）。
- **`cascader.vue`（编排核心）**：
  - **状态 ref**：`popperVisible`/`inputHover`/`filtering`/`inputValue`/`searchInputValue`/`tags`/`suggestions`/`suggestionListWidth` 等。
  - **`checkedValue`（可写 computed）**：get 用 `cloneDeep(props.modelValue)`（避免直接改 prop）；set 在 `val ?? valueOnClear`（修复 issue #17647 的清空语义）时 `emit(UPDATE_MODEL_EVENT/CHANGE_EVENT)` 并触发表单校验。
  - **`checkedNodes`**：取自 `cascaderPanelRef.checkedNodes`，是渲染 presentText / tags 的源头。
  - **面板集成**：`<el-cascader-panel v-model="checkedValue" :options :props ... @expand-change @close>`，`render-label` 透传默认插槽，`virtualScroll`/`itemSize`/`height` 透传给面板虚拟滚动。
  - **搜索面板**：`filterable` 时按 `virtualScroll` 走 `el-scrollbar` 或 `el-fixed-size-list` 两种渲染路径；`clampedSuggestionListHeight` 用 `clamp(count*itemSize, itemSize, height)` 限制高度。
  - **样式测量**：`updateStyle`/`updateSuggestionPanelWidth`/`calculateSuggestionMaxWidth`（用 `canvas 2d measureText` 粗体测量最长文本 + 勾选图标宽度 `SUGGESTION_ITEM_EXTRA_WIDTH=34`）确保浮层宽度适配内容。
  - **标签策略**：`getStrategyCheckedNodes` 按 `showCheckedStrategy`（`child` 用全部 `checkedNodes`；`parent` 过滤掉父节点已被选中的子节点）决定展示哪些标签。
  - **hooks 整合**：`useFocusController`（焦点/blur 校验 + `beforeBlur` 判断焦点是否在 tooltip 内容内）、`useComposition`（输入法合成期不触发过滤）、`useEmptyValues`（清空值语义）。
  - `defineExpose` 暴露 `getCheckedNodes`/`cascaderPanelRef`/`togglePopperVisible`/`contentRef`/`presentText`/`focus`/`blur`。
- **`instances.ts`**：`CascaderInstance` 类型。
- **样式**：`style/css.ts`/`index.ts` 引入 base + `el-cascader.css` 及 input/popper/tag/cascader-panel 样式依赖。

## 三、逻辑严密性评估

- **正确性**：`checkedValue` 用 `cloneDeep` 隔离 prop、set 时 `val ?? valueOnClear` 处理清空；`handleFilter` 对 `beforeFilter` 的同步/异步返回值分别处理（`isPromise` 则 `.then(calculateSuggestions).catch`）正确；虚拟/非虚拟两套搜索渲染路径与 `clampedSuggestionListHeight`、`suggestionListWidth` 协同完整；键盘导航对虚拟列表用 `scrollToItem` + 按 `uid` 定位 DOM 聚焦，逻辑自洽。
- **边界处理**：`clearBtnVisible` 综合 `clearable/disabled/filtering/hover/focus/有无选中` 多重守卫；`togglePopperVisible` 在 disabled 时直接 return；`getSuggestionIndexFromTarget` 对非法 index 返回 -1；`updateStyle` 在 `!isClient` 时早退避免 SSR 访问 DOM。
- **潜在问题**：
  1. **`cascader.vue` 大量依赖 `cascaderPanelRef.value?.xxx` 的「可选链 + 非空断言」**：如 `calculateSuggestions` 末尾 `suggestions.value = res!` 在面板未就绪时会把 `undefined` 赋给 ref（随后 `suggestions.value.length` 报错）——虽在 popper 打开后面板已挂载，但理论上存在时序风险（已用 `props.filterable` 前提约束，实际安全）。
  2. **`calculateSuggestionMaxWidth` 使用 `document.createElement('canvas')`**：仅在非 SSR（`!isClient` 已判断）且渲染后执行，浏览器环境安全；但若字体未加载完成，测量结果可能偏小（提示性，不影响功能）。
  3. **`currentPlaceholder` 在多选且已有 tags 时返回 `''`**：输入框/搜索框空占位符切换正确。
  4. `checkedValue` get 每次 `cloneDeep(props.modelValue)`：大数据量/频繁访问时有克隆开销，但仅在 computed 重算时触发，可接受。
  5. 旧 `cascaderProps`/`CascaderPropsPublic` 已废弃，3.0.0 需清理。
- **结论**：作为外壳组件，对面板能力的编排（多选标签、搜索、键盘、虚拟列表、清空语义）完整且健壮；与 `el-cascader-panel` 的边界划分清晰。主要可优化点为 `suggestions.value = res!` 的非空断言与 canvas 测量的字体时序，整体无需紧急修改。

## 附：分析文件清单

- `packages/components/cascader/src/cascader.ts`
- `packages/components/cascader/src/cascader.vue`
- `packages/components/cascader/src/instances.ts`
- `packages/components/cascader/style/css.ts`
- `packages/components/cascader/style/index.ts`

# `cascader-panel` 组件源码分析报告

## 一、功能逻辑

`cascader-panel`（`<el-cascader-panel>`）是级联选择器的**核心面板**，负责把 `options` 数据构建成多列级联菜单树、管理节点的展开/勾选状态（含单选、多选、任意层级选中 `checkStrictly`、懒加载 `lazy`）、向上/向下联动选中态，并对外提供 `v-model`、虚拟滚动、自定义 label 渲染等能力。它是 `el-cascader` 的内核，也可独立使用。

- **对外 API（`CascaderPanelProps` / `CascaderCommonProps`）**：`modelValue`、`options`、`props`（`CascaderProps`：expandTrigger/multiple/checkStrictly/emitPath/lazy/lazyLoad/value/label/children/disabled/leaf/hoverThreshold/checkOnClickNode 等，见 `DefaultProps`）、`border`、`renderLabel`、`virtualScroll`、`itemSize`、`height`。常量 `CASCADER_PANEL_ITEM_SIZE=34`/`CASCADER_PANEL_HEIGHT=204`。
- **事件（`cascaderPanelEmits`）**：`update:modelValue`、`change`、`close`、`expand-change`。
- **关键交互**：
  - 节点点击：单选叶子直接勾选并 `emit('close')`；`checkOnClickNode`/`checkOnClickLeaf` 控制点击即勾选；非 hover 模式点击则展开子菜单。
  - 展开：`expandNode` 按节点 `level` 截断/追加 `menus`（每列一个 `el-cascader-menu`），hover 模式通过 `menu.vue` 的 hover zone 实现滑动即时展开。
  - 勾选联动（多选）：`Node.doCheck` → `broadcast`（自底向上同步子节点）→ `setCheckState`（计算 `checked`/`indeterminate`）→ `emit`（自顶向下回传父级），实现父子联动。
  - 懒加载：`lazyLoad` 创建 root/子节点并 `store.appendNodes`，`syncCheckedValue` 对未加载的 modelValue 自动懒加载后回填。
- **上下游关系**：
  - **依赖**：`vue`、`lodash-unified`（`cloneDeep`/`flattenDeep`/`isEqual`）、`@element-plus/utils`（`castArray`/`unique`/`focusNode`/`getEventCode`/`getSibling`/`isClient`/`isEmpty`/`scrollIntoView`/`isPropAbsent`）、`@element-plus/hooks`（`useNamespace`/`useLocale`/`useId`）、`@element-plus/constants`（`CHANGE_EVENT`/`UPDATE_MODEL_EVENT`/`EVENT_CODE`）、`@element-plus/components/checkbox`、`@element-plus/components/radio`、`@element-plus/components/icon`、`@element-plus/components/scrollbar`、`@element-plus/components/virtual-list`（`FixedSizeList`）、`icons-vue`。
  - **被使用**：被 `el-cascader` 直接包裹使用；作为基础级联内核被表单等引用。

## 二、技术架构与实现设计

整体采用「**数据层（Store/Node）+ 视图层（index/menu/node/node-content）+ 上下文注入（CASCADER_PANEL_INJECTION_KEY）+ 编排逻辑（index.vue）**」的经典分层。

- **`types.ts`**：类型系统（`CascaderOption`/`CascaderProps`/`CascaderConfig`/`CascaderValue`/`Tag`/`RenderLabel`/`ElCascaderPanelContext`）；导出注入键 `CASCADER_PANEL_INJECTION_KEY`。
- **`node.ts`（`Node` 类）**：树节点模型。`constructor` 用 `calculatePathNodes` 自底向上构建 `pathNodes`/`pathValues`/`pathLabels`；`isDisabled`（函数式 `disabled` 或字段，并继承父级禁用且非 `checkStrictly`）、`isLeaf`（函数式/字段，懒加载未加载时视为非叶子以便展开）为 getter；`doCheck(checked)` 在 `checkStrictly||!multiple` 直接置位，否则 `broadcast`+`setCheckState`+`emit` 做级联；`onParentCheck`/`onChildCheck`/`setCheckState` 计算 `checked`/`indeterminate`；`valueByOption` 按 `emitPath` 决定返回路径数组或单值；`calcText` 生成展示文本。
- **`store.ts`（`Store` 类）**：由 `options` + `config` 构建 `nodes` 树，并预扁平化 `allNodes`/`leafNodes`；`getFlattedNodes(leafOnly)`、`getNodeByValue`（用 `isEqual` 匹配 `value` 或 `pathValues`）、`getSameNode`（同 value+level）、`appendNode(s)`（懒加载追加并同步 `allNodes`/`leafNodes`）。
- **`config.ts`**：`CascaderCommonProps`/`CascaderPanelProps`/`DefaultProps`（合并默认值）、`CommonProps`（`buildProps`，被 `el-cascader` 复用）、`cascaderPanelProps`（已废弃，3.0.0 移除）、`cascaderPanelEmits`、`useCascaderConfig(props)`（computed：`{...DefaultProps, ...props.props}`）。
- **`node-content.tsx`**：渲染节点 label，优先 `renderLabelFn({node,data})`，空 `VNode`（`Comment`）时回退 `node.label`。
- **`node.vue`（`ElCascaderNode`）**：单节点 `<li>`。根据 `multiple`/`checkStrictly`/`showPrefix` 渲染 `el-checkbox`/`el-radio`/勾选图标前缀；`handleClick` 区分「叶子单选勾选」「`checkOnClickNode` 勾选」「展开」三态；`handleHoverExpand` 用于 hover 展开并 emit `expand`；`inExpandingPath`/`inCheckedPath` 高亮路径。
- **`menu.vue`（`ElCascaderMenu`）**：单列菜单。`virtualScroll` 时用 `el-fixed-size-list`、否则 `el-scrollbar`；`handleMouseMove` 在 hover 模式绘制 SVG `hover-zone` 多边形实现「滑动即时展开」；`focusNodeAt`/`scrollToItem`/`getActiveNodeIndex`/`getNodeIndexById` 供键盘导航与自动滚动；`defineExpose` 暴露这些方法和 `$el`。
- **`index.vue`（`ElCascaderPanel`，编排核心）**：
  - 状态：`store`、`menus`（列数组）、`expandingNode`、`checkedNodes`、`checkedValue`、`initialLoaded`。
  - `initStore`：构建/重建 Store；懒加载根节点场景下先 `initialLoaded=false` 再 `lazyLoad` 回填。
  - `provide(CASCADER_PANEL_INJECTION_KEY, reactive({...}))`：`config`/`expandingNode`/`checkedNodes`/`isHoverMenu`/`initialLoaded`/`renderLabelFn`/`virtualScroll`/`itemSize`/`height`/`lazyLoad`/`expandNode`/`handleCheckChange` 注入给 menu/node（子组件用 `panel.config.multiple` 等直接访问，因 `reactive` 自动解包 ref/computed）。
  - `handleCheckChange`：单选先取消旧节点 `doCheck(false)`，再 `node.doCheck`，`calculateCheckedValue`，按需 `emit('close')` 或 `expandParentNode`。
  - `calculateCheckedValue`：`sortByOriginalOrder` 保持原顺序，写入 `checkedNodes`/`checkedValue`；`watch(checkedValue)` 反向 `emit(update:modelValue/change)`。
  - `syncCheckedValue`：响应 `modelValue` 变化（lazy 时逐节点懒加载回填）；`syncMenuState` 展开对应路径并同步勾选态。
  - `scrollToExpandingNode`：虚拟/非虚拟两种路径滚动到激活节点。
  - `handleKeyDown`：up/down/left/right/enter 键盘导航（虚拟模式用 `getMenuIndex`+`focusNodeAt`）。
  - `defineExpose`：`getCheckedNodes`/`clearCheckedNodes`/`getFlattedNodes`/`scrollToExpandingNode`/`loadLazyRootNodes` 等。
- **样式**：`style/css.ts`/`index.ts` 引入 base + `el-cascader-panel.css` 及 checkbox/radio/virtual-list 样式依赖。

## 三、逻辑严密性评估

- **正确性**：父子级联勾选通过 `broadcast`（子→父）与 `emit`（父→子）双向传播，`setCheckState` 用 `checked=1/indeterminate=0.5` 的加权求和精确计算半选态；`sortByOriginalOrder` 保证多选标签顺序稳定；`syncCheckedValue` 的 lazy 回填与 `manualChecked` 标志位避免「外部 modelValue ↔ 内部 checkedValue」互相触发的死循环。
- **边界处理**：`isLeaf` 在懒加载未加载时返回 `false` 允许展开/加载；`setCheckState` 对叶子节点（无 children）保持原 `checked` 不被误改；键盘导航在虚拟模式下跳过 disabled 节点；`scrollToExpandingNode`/`updateStyle` 在 `!isClient` 早退，SSR 安全；`getMenuIndex` 解析 id 取得列索引虽依赖 `useId` 格式，但实现稳健。
- **潜在问题**：
  1. **`expandParentNode` 的变量复用易读性差**：`node = node.parent` 后再递归，丢失了原始节点引用，仅展开祖先链（不展开自身）。功能正确但命名/逻辑不够直观，重构时需注意。
  2. **`config` watch 的 `immediate:true` 会触发 `initStore`**，而 `props.options` 另有 `deep` watch 也触发 `initStore`：二者在初始化时会各跑一次（immediate + 首次 options watch），存在重复建 Store 的小开销；选项变更时 `initStore` 重建并丢失展开/部分勾选中间态（属预期重置行为）。
  3. **`getNodeByValue` 用 `isEqual` 比较 `value`/`pathValues`**：对 `Record` 类型 value 可正确比较，但对同一 value 对应多个不同节点的场景会返回第一个匹配，符合单选定位语义。
  4. **`isHoverMenu` 下 `hover-zone` 用 `innerHTML` 写入 SVG path**：属命令式 DOM 操作，依赖 `activeNode.offsetTop` 等布局值，在节点高度动态变化时可能出现轻微错位，但受 `hoverThreshold` 与 `clearHoverZone` 兜底。
  5. 旧 `cascaderPanelProps`/`CommonProps` 的 `*PropsPublic` 已废弃，3.0.0 需清理。
- **结论**：实现成熟、级联联动与懒加载/虚拟滚动/键盘可达性都处理完备，边界降级稳健。主要可优化点为 `expandParentNode` 的可读性与初始化期 Store 的双重建构开销，整体质量高，无需紧急修改。

## 附：分析文件清单

- `packages/components/cascader-panel/src/config.ts`
- `packages/components/cascader-panel/src/types.ts`
- `packages/components/cascader-panel/src/utils.ts`
- `packages/components/cascader-panel/src/node.ts`
- `packages/components/cascader-panel/src/store.ts`
- `packages/components/cascader-panel/src/node-content.tsx`
- `packages/components/cascader-panel/src/node.vue`
- `packages/components/cascader-panel/src/menu.vue`
- `packages/components/cascader-panel/src/index.vue`
- `packages/components/cascader-panel/src/instance.ts`
- `packages/components/cascader-panel/style/css.ts`
- `packages/components/cascader-panel/style/index.ts`

# `mention` 组件源码分析报告

## 一、功能逻辑

`mention`（ElMention）是基于 `ElInput` 的「@提及」输入组件：用户在输入过程中输入前缀符（默认 `@`，可配 `prefix` 数组），组件在光标处检测提及上下文，弹出下拉选项面板（`ElMentionDropdown`），选中后把 `@xxx ` 片段替换进输入框。支持自定义 `options`、`filterOption` 过滤、`split` 分隔符、`whole`（整段删除）、键盘上下/回车/ESC 导航、`loading` 异步态、嵌套 `header/footer/loading/label` 插槽，并完整提供 ARIA 无障碍属性。

- **上下游依赖**
  - 依赖：`ElInput`（复用 `inputProps`/`inputPropsDefaults`，透传绝大多数 input 属性）、`ElTooltip`（承载下拉浮层）、`ElMentionDropdown`（下拉列表，内部用 `ElScrollbar`）、`@element-plus/hooks`（`useFocusController`/`useId`/`useNamespace`）、`@element-plus/utils`（`getEventCode`/`isArray`/`isFunction`）、`@element-plus/components/form`（`useFormDisabled`）、`@element-plus/constants`、`@popperjs/core`（`Placement` 类型）、`lodash-unified`（`pick`）。
  - 辅助：`helper.ts`（`filterOption`/`getMentionCtx`/`getCursorPosition`）、`types.ts`（`MentionOption`/`MentionCtx`）、`mention-dropdown.ts`/`mention-dropdown.vue`。
  - 被使用：独立导出组件，面向评论、聊天等提及场景。
- **设计模式**：组合式封装（包裹 Input + Tooltip + Dropdown）、泛型 `T extends MentionOption`、命令式光标/提及上下文解析。

## 二、技术架构与实现设计

- **`index.ts`**：`withInstall` 包装 `Mention`，导出相关类型。
- **`src/mention.ts`**：`MentionProps`（继承 `InputProps`）+ 已废弃 `mentionProps`（`buildProps`，含 `prefix`/`split` 的长度校验 `validator`——必须恰好 1 字符）。`mentionEmits`：`update:modelValue`/`input`/`search`/`select`/`whole-remove`/`focus`/`blur`。`MentionOptionProps` 与 `mentionDefaultProps` 定义 `value/label/disabled` 字段映射，支持自定义选项取值键。
- **`src/mention.vue`**：核心组件。
  - 模板：`wrapper > el-input + el-tooltip(内容=el-mention-dropdown)`。Tooltip 的 `visible` 由内部 `dropdownVisible`（= `visible && (有过滤结果 || loading)`）控制。Input 事件经 `mergeProps(passInputProps, $attrs)` 透传，并接管 `@input/@keydown/@mousedown`。
  - `passInputProps`：从 `ElInput.props` 提取键名后 `pick(props)`，实现 props 透传。
  - `filteredOptions`：有 `mentionCtx` 且 `filterOption` 存在时按 `filterOption(pattern, option)` 过滤，否则原样返回。
  - `handleInputKeyDown`：方向键导航下拉（`dropdownRef.navigateOptions`）；Enter 选中 `hoverOption`；ESC 关闭；Backspace 在 `whole` 模式下计算是否整段删除（依赖 `mentionCtx` 的 `splitIndex/selectionEnd/prefixIndex/pattern`，并尊重 `checkIsWhole` 自定义判断）。
  - `handleSelect`：用 `mentionCtx` 的 `start/end` 把 `@pattern` 替换为 `@value(+split)`，并通过 `nextTick` 还原光标位置后重新同步下拉。
  - `syncDropdownVisible`：`document.activeElement` 校验后调用 `getMentionCtx(inputEl, prefix, split)`，若 `splitIndex===-1`（处于一个未结束的提及上下文）则显示并 `emit('search')`。
  - `syncAfterCursorMove`：`setTimeout(0)`（注释说明不能用 `nextTick`，否则光标位置读取错误）内 `syncCursor` + `syncDropdownVisible` + `tooltipRef.updatePopper`。
  - `syncCursor`：用 `getCursorPosition` 镜像法计算光标几何位置，通过绝对定位的 `cursorStyle` div 作为 Tooltip 锚点。
  - `useFocusController(elInputRef, ...)`：`afterFocus`/`afterBlur` 同步下拉显隐，`beforeBlur` 判断 tooltip 内容内焦点。
  - 暴露 `input/tooltip/dropdownVisible`。
- **`src/helper.ts`**：
  - `filterOption`：忽略大小写包含匹配（`label||value`）。
  - `getMentionCtx`：从 `selectionEnd` 向左扫描，遇 `split`/换行重置 `splitIndex`，遇 `prefix` 之一则截取 `pattern` 并构造 `MentionCtx`（含 `start/end/prefix/prefixIndex/splitIndex/selectionEnd`）。
  - `getCursorPosition`：fork 自 `textarea-caret-position`，通过隐藏镜像 div 精确计算文本光标在页面中的坐标（兼容 Firefox 滚动条与 input 行高特例）。
- **`src/mention-dropdown.ts`**：`MentionDropdownProps`（options/loading/disabled/contentId/ariaLabel）与 `mentionDropdownEmits`（`select(option)`）。
- **`src/mention-dropdown.vue`**：渲染 header/scrollbar(listbox)/loading/footer。维护 `hoveringIndex`，提供 `navigateOptions`（循环并跳过禁用项）、`selectHoverOption`、`scrollToOption`（`scrollIntoView`）、`resetHoveringIndex`（默认指向首个非禁用项）。含 `header/loading/footer/label` 插槽。
- **`src/types.ts`**：`MentionOption`（含任意扩展字段）、`MentionCtx` 接口。
- **`style/`**：引入 base、config-provider 及 `theme-chalk` 的 `mention` 样式。

## 三、逻辑严密性评估

- **正确性**：提及上下文解析 `getMentionCtx` 从光标向左扫描、以首个前缀符为边界，正确处理多前缀、split 终止、跨行终止；`handleSelect` 的光标还原与 `whole` 删除均基于 `MentionCtx` 精确索引计算，逻辑严密。键盘导航在 `isComposing`（输入法合成）时整体跳过，避免中文输入期间误触发。
- **边界处理**：
  - Tooltip 仅在 `dropdownVisible`（有结果或 loading）时显示，空结果不弹窗。
  - `getOriginalOption` 通过 `value === option[aliasProps.value]` 找回原始选项对象返回 `select` 事件，保证用户拿到的是原始数据。
  - `syncCursor`/`syncAfterCursorMove` 使用 `setTimeout(0)` 规避 `nextTick` 时序，解决光标位置读取偏差。
- **潜在问题**：
  1. `getMentionCtx` 中 `prefix` 为数组时逐个 `includes`，但当 `prefix` 含多个且输入中存在连续前缀时，仅取最靠右一个，符合「当前光标所处提及」语义，正确。
  2. `mention-dropdown.vue` 的 `watch(() => props.options, resetHoveringIndex, {immediate:true})` 在选项变化时重置高亮；若用户已用方向键选中某项目后再筛选，索引会跳回首项，属可接受默认行为。
  3. 镜像法 `getCursorPosition` 会向 `document.body` 临时插入 div 再移除（非 debug 模式），在频繁输入时有一定 DOM 开销，但已通过 `setTimeout` 节流触发，性能可接受。
- **结论**：实现复杂且严谨，光标/提及上下文解析、键盘导航、无障碍属性均考虑周全；无功能性缺陷，仅需关注光标同步的 `setTimeout` 时序属有意设计。

## 附：分析文件清单

- `packages/components/mention/index.ts`
- `packages/components/mention/src/mention.ts`
- `packages/components/mention/src/mention.vue`
- `packages/components/mention/src/types.ts`
- `packages/components/mention/src/helper.ts`
- `packages/components/mention/src/mention-dropdown.ts`
- `packages/components/mention/src/mention-dropdown.vue`
- `packages/components/mention/style/css.ts`
- `packages/components/mention/style/index.ts`

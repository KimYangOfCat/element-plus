# `input-tag` 组件源码分析报告

## 一、功能逻辑

`input-tag`（ElInputTag）是一个「标签输入」组件：用户在一个输入框中逐条输入文本，按 `Enter`/`Space`（或遇到 `delimiter` 分隔符 / 粘贴分隔符）即生成一个 `ElTag`；已生成的标签可单独删除、可整体清空、可在 `draggable` 开启时拖拽排序。整体以 `modelValue: string[]` 受控，对外暴露 `focus/blur`。

- **上下游依赖**
  - 依赖：`@element-plus/components/tag`（`tagProps`）、`ElTag`、`ElTooltip`、`ElIcon`、`@element-plus/components/form`（`useFormItem`/`useFormItemInputId`/`useFormDisabled`/`useFormSize`）、`@element-plus/hooks`（`useFocusController`、`useComposition`、`useCalcInputWidth`、`useNamespace`）、`@element-plus/constants`（事件码与 `MINIMUM_INPUT_WIDTH`）、`@element-plus/utils`（`ensureArray`/`getEventCode`/`NOOP` 等）。
  - 内部组合：`useInputTag`（核心状态与事件）、`useInputTagDom`（DOM/样式计算）、`useDragTag`（拖拽指示）、`useHovering`（悬浮态）。
  - 被使用：作为独立导出组件使用，目前未见其他 Element Plus 组件直接复用。

## 二、技术架构与实现设计

- **`index.ts`**：`withInstall` 包装 `InputTag`（来自 `input-tag.vue`），导出 props 类型与 `InputTagInstance`。
- **`src/input-tag.ts`**：定义 `InputTagProps`（新版 TS interface）与已废弃的 `inputTagProps`（`buildProps`），以及 `inputTagEmits`。事件含 `update:modelValue`、`change`、`input`、`add-tag`、`remove-tag`、`drag-tag`、`focus`、`blur`、`clear`。`draggable`/`disabled` 等默认值在 `.vue` 的 `withDefaults` 中补齐。
- **`src/input-tag.vue`**：模板结构为 `wrapper > (prefix) > inner > [tags / collapse-tooltip / input / drop-indicator] > (suffix)`。核心逻辑通过四个 composable 组装：
  - `useInputTag` 返回 refs/computeds 与处理函数；
  - `useHovering` 返回 `hovering` 与鼠标事件；
  - `useCalcInputWidth`（来自 hooks）计算输入宽度并注入 `inputStyle`；
  - `useDragTag` 返回拖拽指示 ref/状态与 `handleDragStart/Over/End`；
  - `useInputTagDom` 返回各类 class/style 计算（`containerKls`、`innerKls`、`showClear`、`showSuffix`、`tagStyle` 等）。
- **`src/composables/use-input-tag.ts`**：状态中枢。
  - `inputValue` 为输入缓冲；`tagSize` 仅区分 `small`/`default`；`closable` 由 `readonly||disabled` 反推。
  - `addTagsEmit` 合并新值并触发 `update:modelValue`/`change`/`add-tag`，清空输入。
  - `getDelimitedTags` 按 `delimiter` 切分、去空白并遵守 `max` 上限（注意：通过 `tags.splice(maxInsert)` 截断）。
  - `handlePaste`：将粘贴内容拼接进当前输入后按分隔符拆分（仅在 `delimiter` 存在且未超 `max`、非只读时）。
  - `handleKeydown`/`handleKeyup`：处理 trigger（`Enter`/`Space`）、小键盘回车、`Backspace` 删最后一项；`handleKeyup` 中 Space 触发仅限非安卓的兼容分支。
  - `handleDragged`：拖拽落点计算，通过 `value.splice(draggingIndex,1)` 再按 `dropIndex+step` 插回，`step` 用于修正「之前/之后」插入偏移。
  - `useFocusController` 处理聚焦态，`beforeBlur` 中判断 tooltip 内容内聚焦点；`afterBlur` 中 `saveOnBlur` 决定是否落值，并触发表单校验。
  - `useComposition` 处理中文输入法合成态，合成中忽略输入/回车。
  - 监听 `modelValue` 变化触发 `change` 表单校验。
- **`src/composables/use-input-tag-dom.ts`**：用 `reactive` 记录 `innerWidth`/`collapseItemWidth`，通过 `useResizeObserver` 监听 `innerRef`/`collapseItemRef` 重算；`tagStyle` 在 `collapseTags` 时计算剩余可显示宽度（maxWidth），并处理 `maxCollapseTags===1` 的特殊扣减。
- **`src/composables/use-drag-tag.ts`**：基于原生 HTML5 drag 事件。
  - `getTagClassName` 用 `nth-child(index+1)` 定位标签 DOM。
  - `handleDragOver` 中依据 `event.clientX` 相对标签矩形左缘的距离，结合前/后相邻判断（避免相邻项互换抖动：当 `draggingIndex+1===index` 不允许「before」，`draggingIndex-1===index` 不允许「after」），计算 `dropType` 并绝对定位 `dropIndicatorRef`。
  - `handleDragEnd` 校验 `draggingIndex !== dropIndex` 后调用 `handleDragged`，并复位状态、调用 `afterDragged`（`focus`）。
- **`src/composables/use-hovering.ts`**：极简 `hovering` 开关。
- **`instance.ts`**：仅导出 `InputTagInstance` 类型。
- **`style/`**：`css.ts` 引入 `base/tag/tooltip` 样式与 `theme-chalk` 的 `el-input-tag` 样式。

## 三、逻辑严密性评估

- **正确性**：受控值始终通过 `addTagsEmit`/`handleRemoveTag`/`handleClear` 以不可变方式（`[...]`, `.slice()`）生成新数组并 emit，避免直接修改 prop；`max` 在添加、粘贴、分隔符三种入口都被约束；IME 合成态（`isComposing`）在 keydown/input 均被拦截，避免输入法过程中误触发。
- **边界处理**：
  - `delimiter` 可为 `string|RegExp`，`getDelimitedTags` 用 `input.split(props.delimiter!)`——当 `delimiter` 为空字符串时 `split('')` 会按字符拆分（但默认 `delimiter:''` 且 `handleInput` 中仅在 `props.delimiter && inputValue.value` 才调用，空串不会进入，安全）；`RegExp` 分隔符亦可工作。
  - `handleKeydown` 的 Backspace 删除逻辑在 `inputValue` 为空且 `modelValue` 有值时删除末项；`handleDragged` 处理相邻与跨位插入的 `step` 修正较周全。
- **潜在问题**：
  1. `handleInput` 在 `inputLimit` 为真时只是把 `inputValue.value = undefined`，但未阻止继续输入（输入被清空但 `modelValue` 未变），用户感知可能是「输不进去」，符合预期但体验上未给出反馈。
  2. `useInputTagDom` 的 `getGapWidth`/`resetInnerWidth` 直接读取 `window.getComputedStyle`，在 SSR 环境下 `innerRef` 为空会 `return 0`，存在 SSR 安全处理（函数内有 `if (!innerRef.value) return 0`）。
  3. 拖拽定位使用 `nth-child` 选择标签，若用户在 slot 中插入非 tag 元素会导致序号错位，但组件默认渲染均为 `el-tag`，风险可控。
- **结论**：实现严谨、状态管理清晰、受控更新规范，无需修改核心逻辑；仅拖拽对非标准 slot 内容存在序号假设这一轻微假设。

## 附：分析文件清单

- `packages/components/input-tag/index.ts`
- `packages/components/input-tag/src/input-tag.ts`
- `packages/components/input-tag/src/input-tag.vue`
- `packages/components/input-tag/src/instance.ts`
- `packages/components/input-tag/src/composables/index.ts`
- `packages/components/input-tag/src/composables/use-input-tag.ts`
- `packages/components/input-tag/src/composables/use-input-tag-dom.ts`
- `packages/components/input-tag/src/composables/use-drag-tag.ts`
- `packages/components/input-tag/src/composables/use-hovering.ts`
- `packages/components/input-tag/style/css.ts`
- `packages/components/input-tag/style/index.ts`

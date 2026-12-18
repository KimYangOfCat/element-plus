# `<color-picker-panel>` 组件源码分析报告

## 一、功能逻辑

`ElColorPickerPanel` 是**颜色选择面板**（不含触发按钮/浮层），提供 SV（饱和度-明度）调色板、色相滑块、透明度滑块、预定义色块以及手动输入颜色值的能力。它是 `ElColorPicker`（带触发器的完整组件）的内核，也可独立使用。颜色状态由一个 `Color` 模型对象统一管理，并以 `v-model`（字符串）对外暴露。

- **对外 API**（`ColorPickerPanelProps`）：`modelValue`(string|null)、`border`(默认 true)、`showAlpha`、`colorFormat`、`disabled`、`predefine`(string[])、`validateEvent`(默认 true)、`hueSliderClass`/`hueSliderStyle`（透传给色相滑块）。事件 `update:modelValue`。暴露 `color`/`inputRef`/`update`。
- **上下游调用关系**：
  - 依赖 `@ctrl/tinycolor`（`TinyColor`）：核心颜色解析/转换引擎，所有字符串↔HSV/RGB 转换都委托给 `TinyColor`。
  - 依赖 `useCommonColor`（本包 `composables`）：创建响应式 `Color` 实例。
  - 依赖 `draggable`（`utils/draggable.ts`）：滑块/面板的拖拽交互基础设施。
  - 依赖 `ElInput`（`@element-plus/components/input`）：手动输入颜色；`useFormDisabled`/`useFormItem`（form）；`useNamespace`（hooks）。
  - 通过 `ROOT_COMMON_COLOR_INJECTION_KEY` 接收父级（`ElColorPicker`）注入的 `commonColor`，若无则用 `useCommonColor` 自建（第三参数为 `true` 的"可选注入"——实际传入工厂函数回退）。
  - 通过 `colorPickerPanelContextKey` 向子项（如 `predefine`）提供 `currentColor`。
  - 被 `ElColorPicker`（`color-picker/src/color-picker.vue`）作为 `#content` 插槽内容使用，并接收 `v-bind="panelProps"`。

## 二、技术架构与实现设计

### 1. `color-picker-panel.ts`（props/类型/注入 key）
- 定义 `ColorPickerPanelProps`、`colorPickerPanelProps`（`@deprecated`）、`colorPickerPanelEmits`（`update:modelValue` 校验 `string|null`）。
- 定义注入 key：`ROOT_COMMON_COLOR_INJECTION_KEY`（`CommonColorContext = { color }`）、`colorPickerPanelContextKey`（`ColorPickerPanelContext = { currentColor }`）。
- 类型 `ColorPickerPanelContext`/`CommonColorContext` 用于跨组件共享。

### 2. `utils/color.ts`（核心 Color 模型）
- 以私有字段 `_hue/_saturation/_value/_alpha` 表示 HSV+Alpha 颜色空间，`_tiny` 为 `TinyColor` 实例，`_isValid` 标识当前是否为有效颜色，`value` 为对外字符串。
- `set(prop, value)` / `set({...})`：更新内部值并 `doOnChange()`；以对象调用时递归逐字段设置。
- `get(prop)`：对 `hue/saturation/value/alpha` 取 `Math.round`（滑块用整数）；其余原样返回。
- `fromString(value)`：用 `TinyColor` 解析，转为 HSV 并乘以系数（s/v/a ×100），`doOnChange()`；无效颜色则重置为默认。
- `doOnChange()`：由 HSV+alpha 重建 `TinyColor`，按 `format`/`enableAlpha` 选择输出格式（`hex`+alpha→`hex8`，否则 `rgb`/`hex`），写入 `value`（无效则为 `''`）。这是颜色空间的**唯一真值收敛点**。
- `toRgb()`/`compare()`/`clear()`：分别输出 RGB（无效给白透明）、比较两颜色是否相等、清空状态。
- 注意：在 `useCommonColor` 中该 `Color` 被 `reactive()` 包裹，因此 `_hue` 等字段与 `value` 皆为响应式。

### 3. `utils/draggable.ts`（通用拖拽）
- `draggable(el, {start, drag, end})`：监听 `mousedown`/`touchstart`，在 `downFn` 中设置 `document.onselectstart/ondragstart = false` 并注册全局 `mousemove/mouseup/touchmove/touchend`；`moveFn` 调 `drag`，`upFn` 清理监听并调 `end`。
- 模块级 `isDragging` 标志防止同一时刻多滑块重复进入 `downFn`（避免重复绑定），提升鲁棒性。
- `if (!isClient) return` 规避 SSR。

### 4. `composables/use-common-color.ts`
- 创建 `reactive(new Color({ enableAlpha, format, value }))`；`watch([colorFormat, showAlpha])` 时更新 `color.enableAlpha/format` 并 `doOnChange()` 后 `emit(update:modelValue)`，使格式切换即时反映到 v-model。

### 5. `composables/use-slider.ts`（色相/透明度滑块共用）
- `useSlider`：管理 `thumb`/`bar` ref、`currentValue = props.color.get(key)`；`handleDrag` 根据 `vertical` 计算鼠标在轨道上的比例并 `props.color.set(key, value)`（水平左右、垂直上下，含边界 clamp）；`handleKeydown` 支持方向键/Home/End/PageUp/Down，`step` 受 `shiftKey` 影响（×10），且**对 `hue` 做方向反转**（`reverse = key==='hue' ? -1 : 1`，注释说明色相滑块方向相反，自认"非最佳做法"）。
- `useSliderDOM`：计算 `thumbLeft/thumbTop`（`getThumbLeft/Top`），注册 `draggable(bar/thumb)`，`watch(currentValue)` 与 `watch(props.color.value)` 时 `update()`；产出 `rootKls/barKls/thumbKls/barStyle/thumbStyle`。

### 6. `composables/use-sv-panel.ts`
- `useSvPanel`：`handleDrag` 将面板内点击/拖拽的 `left/top` 比例映射为 `saturation`(0-100) 与 `value = 100 - top%`；键盘方向键增减 `saturation/brightness`（clamp 0-100）。
- `useSvPanelDOM`：`update()` 由 `saturation/brightness/hue` 计算光标位置并设定背景 `hsl(hue,100%,50%)`；`watch` 多个 color getter 触发 `update`。

### 7. `components/*.vue`
- `hue-slider.vue`（`ElColorHueSlider`）：`useSlider(props, {key:'hue', min:0, max:360})` + `useSliderDOM(namespace:'color-hue-slider')`，垂直布局。
- `alpha-slider.vue`（`ElColorAlphaSlider`）：`key:'alpha', min:0, max:100`，水平；`getBackground` 生成从左到右的透明度渐变背景。
- `sv-panel.vue`（`ElSvPanel`）：组合 `useSvPanel/useSvPanelDOM`，光标 `role="slider"`，`aria-valuenow="{saturation},{brightness}"`。
- `predefine.vue`（`ElColorPredefine`）：`usePredefine` 把 `colors` 解析为 `Color[]`，`watch(currentColor)` 标记 `selected`（与当前色 `compare`），`handleSelect` 调 `props.color.fromString(colors[index])`；`usePredefineDOM` 生成类名与 `is-alpha`/`selected` 状态。

### 8. `color-picker-panel.vue`（总装）
- 模板：wrapper 内含 `hue-slider`(垂直)、`sv-panel`、`alpha-slider`(若 `showAlpha`)、`predefine`(若 `predefine`)、底部 `el-input`(手动输入) + 具名插槽 `footer`。
- `inject(ROOT_COMMON_COLOR_INJECTION_KEY, () => useCommonColor(props, emit), true)`：优先用父级颜色，否则自建。
- `handleConfirm`：输入后 `color.fromString(customInput)`，并回写 `customInput = color.value`（规范化）。
- `handleFocusout`：失焦触发表单 blur 校验。
- `watch(modelValue)`：外部变化时同步 `color`（非空 `fromString`，空 `clear`）。
- `watch(color.value)`：`emit(update:modelValue)` + 写 `customInput` + 表单 change 校验——**这是面板向外的单一出口**。
- `provide(colorPickerPanelContextKey, { currentColor: computed(() => color.value) })` 供子项（`predefine`）读取。
- `onMounted`：初始化 `customInput` 并 `nextTick(update)` 同步滑块位置。

### 9. 样式层（`color-picker-panel/style`）
引入 `base/style`、`color-picker-panel.scss`、`input/style`（SCSS 与 CSS 两个入口）。

## 三、逻辑严密性评估

- **正确性**：颜色真值统一收敛于 `Color` 模型 + `doOnChange`，SV 面板与两个滑块共享同一 `color` 对象，任何一处修改都会经 `watch(color.value)` 回流到 `v-model`，数据流向单一、闭环正确。`set` 的对象形式与单值形式均正确，`get` 对 HSV 取整符合滑块语义。
- **边界处理**：
  - 无效颜色（如输入非法字符串）`isValid=false` → `value=''`，UI 不致崩溃；`toRgb` 对无效返回白透明兜底。
  - 滑块 `handleDrag` 对 `left/top` 做了 `Math.max/min` clamp，避免越界。
  - `draggable` 用 `isDragging` 防重入、`isClient` 防 SSR；`upFn` 完整清理监听。
  - `inject` 第三参数 `true` + 工厂回退，使面板既能复用父级 `Color` 又能独立工作。
- **潜在问题**：
  - `useSlider` 中色相滑块方向反转（`reverse`）依靠 `key==='hue' ? -1` 的硬编码分支，作者在注释中已指出"并非最佳方式"；若未来新增非 hue 但需反转的滑块需扩展逻辑。
  - `watch(() => [props.colorFormat, props.showAlpha], ...)` 在格式/alpha 切换时 `emit(update:modelValue)`，可能触发父级 `ElColorPicker` 的 `watch(modelValue)`，因值相等（`newColor.compare`）会被 `confirmValue` 的 `resetColor` 抵消，但存在一次冗余回流。
  - `Color` 被 `reactive()` 包裹后，私有字段 `_hue` 等也被响应式代理；频繁 `set`→`doOnChange`→`new TinyColor` 在拖拽时高频创建对象，对超大场景有轻微性能开销（属可接受范围）。
  - `predefine` 的 `parseColors` 每次 `watchEffect` 重建 `Color[]`，若 `colors` 引用频繁变化会有小开销。
  - SV 面板 `aria-valuenow` 用 `"saturation,brightness"` 字符串，虽表达二维，但非标准数字，屏幕阅读器语义有限（已知折中）。
- **结论**：面板架构清晰、状态收敛正确、交互与无障碍覆盖良好；主要可优化点为色相滑块方向反转的处理方式与拖拽高频重建 `TinyColor` 的开销提示，整体无需强制修改。

## 附：分析文件清单

- `packages/components/color-picker-panel/index.ts`
- `packages/components/color-picker-panel/src/color-picker-panel.ts`
- `packages/components/color-picker-panel/src/color-picker-panel.vue`
- `packages/components/color-picker-panel/src/composables/use-common-color.ts`
- `packages/components/color-picker-panel/src/composables/use-predefine.ts`
- `packages/components/color-picker-panel/src/composables/use-slider.ts`
- `packages/components/color-picker-panel/src/composables/use-sv-panel.ts`
- `packages/components/color-picker-panel/src/props/predefine.ts`
- `packages/components/color-picker-panel/src/props/slider.ts`
- `packages/components/color-picker-panel/src/props/sv-panel.ts`
- `packages/components/color-picker-panel/src/utils/color.ts`
- `packages/components/color-picker-panel/src/utils/draggable.ts`
- `packages/components/color-picker-panel/src/components/alpha-slider.vue`
- `packages/components/color-picker-panel/src/components/hue-slider.vue`
- `packages/components/color-picker-panel/src/components/predefine.vue`
- `packages/components/color-picker-panel/src/components/sv-panel.vue`
- `packages/components/color-picker-panel/style/index.ts`
- `packages/components/color-picker-panel/style/css.ts`

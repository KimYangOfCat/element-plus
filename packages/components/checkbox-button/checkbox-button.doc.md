# `<checkbox-button>` 组件源码分析报告

## 一、功能逻辑

`ElCheckboxButton` 是 Checkbox 组件的**按钮形态变体**，外观为可点击的按钮而非传统勾选框，常用于一组互斥/多选操作中以按钮样式呈现单个可选项。其真实实现并不位于 `packages/components/checkbox-button/`（该目录仅含样式入口），而是定义在 `packages/components/checkbox/src/checkbox-button.vue`。

- **对外 API**：与基础 `ElCheckbox` 完全一致，复用 `CheckboxProps`（`modelValue`、`label`、`value`、`trueValue`/`falseValue`、`trueLabel`/`falseLabel`(已废弃)、`disabled`、`name`、`border`、`size`、`tabindex`、`validateEvent` 等）与 `checkboxEmits`（`update:modelValue`、`change`）。
- **上下游调用关系**：
  - 依赖 `useCheckbox`（组合式封装，位于 `checkbox/src/composables`），后者内部进一步依赖：
    - `checkboxGroupContextKey`（`checkbox/src/constants`）：在组模式下注入上下文。
    - `useCheckboxModel` / `useCheckboxStatus` / `useCheckboxDisabled` / `useCheckboxEvent`：分别处理 v-model、选中态、禁用态、交互事件。
    - `useFormItem` / `useFormItemInputId`（来自 `@element-plus/components/form`）：接入 Form 表单校验与无障碍 id 管理。
    - `useNamespace`（`@element-plus/hooks`）：生成 `el-checkbox` 类名。
    - `useDeprecated`（`@element-plus/hooks`）：对 `label` 充当 value、`true-label`/`false-label` 等即将废弃用法做告警。
  - 被 `ElCheckboxGroup` 使用：当 `checkbox-group` 的 `type === 'button'` 时，通过 `optionComponent` 选择渲染 `ElCheckboxButton`（`checkbox-group.vue`）。
  - 用户在组外也可独立使用 `ElCheckboxButton`（需自行提供 v-model 与 value）。

## 二、技术架构与实现设计

### 1. `checkbox-button.vue`（核心组件）
- 模板：`<label>` 包裹原生 `<input type="checkbox">` 与展示文本 `<span>`。
  - `v-model="model"`：`model` 来自 `useCheckbox`，在组模式下指向组的 `modelValue`，否则指向自身 `selfModel`。
  - `@click.stop`：阻止冒泡，避免触发外层 `label`/组的点击逻辑。
  - `@focus`/`@blur`：维护 `isFocused`，驱动 `is-focus` 样式。
  - `inputBindings`（computed）：当传入 `trueValue`/`falseValue`/`trueLabel`/`falseLabel` 时，绑定 `true-value`/`false-value` 供原生 checkbox 使用；否则绑定 `value: actualValue`。
- 逻辑层：
  - `useCheckbox(props, slots)` 返回 `isChecked / isDisabled / checkboxButtonSize / model / actualValue / handleChange / isFocused` 等。
  - `inject(checkboxGroupContextKey)`：仅用于读取组的 `fill`、`textColor`，计算 `activeStyle`（选中态的背景色、边框色、文字色及左侧阴影）。
  - `labelKls`：组合 `el-checkbox-button` 基础类、尺寸修饰类、以及 `is-disabled / is-checked / is-focus` 状态类。

### 2. 复用层（`checkbox/src/composables`）
- `useCheckbox`：编排上述四个子 composable，并在挂载期调用 `setStoreValue()`（当 `props.checked` 为真时把 `actualValue` 写入组/自身 model），同时通过 `useDeprecated` 对 3.0 将废弃的 API 做运行时告警。
- `useCheckboxModel`：核心状态机。
  - `isGroup`：通过能否 `inject` 到 `checkboxGroupContextKey` 判断是否在组内。
  - `isControlled`：检测是否有 `modelValue` 受控属性。
  - `model` 的 `set`：组模式且为数组时，先判断是否超过 `max`（置 `isLimitExceeded`），未超限则调用 `checkboxGroup.changeEvent(val)`；非组模式则 `emit(UPDATE_MODEL_EVENT)` 并写入 `selfModel`。
- `useCheckboxStatus`：计算 `actualValue`（优先 `value`，回退 `label`，为 3.0 迁移兼容）、`isChecked`（按 boolean / 数组(含对象用 `isEqual`) / 自定义 true/false 值等多形态判断）、`checkboxButtonSize`/`checkboxSize`（经 `useFormSize` 合并组/表单尺寸）。
- `useCheckboxDisabled`：综合表单 `disabled`、`checkboxGroup.disabled` 以及 `isLimitDisabled`（`min/max` 限制的禁用态）得出最终 `isDisabled`。
- `useCheckboxEvent`：
  - `handleChange`：原生 change 事件，超限时直接 return，否则 `emit(CHANGE_EVENT)`，并通过 `getLabeledValue` 把原生 `checked` 转换为用户设定的 `trueValue/falseValue`。
  - `onClickRoot`：修复 issue #9981——当无自有 label 且由 FormItem 提供 label 时，通过 `e.composedPath()` 判断点击是否落到原生 `LABEL` 上，避免重复切换。
  - 监听 `props.modelValue` 触发 `formItem.validate('change')`（受 `validateEvent` 控制）。

### 3. 样式层（`checkbox-button/style`）
- `index.ts`：引入 `@element-plus/components/base/style` 与主题 `checkbox-button.scss`（含 JS 入口的编译版本）。
- `css.ts`：引入 `base/style/css` 与 `el-checkbox-button.css`（纯 CSS 版本，供按需引入）。

## 三、逻辑严密性评估

- **正确性**：`useCheckboxModel` 通过 `isGroup` 与 `isControlled` 正确区分"组内受控数组""组内非受控""独立受控""独立非受控"四种情形；`getLabeledValue` 正确处理自定义真/假值映射；`useCheckboxStatus.isChecked` 对对象值用 `isEqual`、基本值用 `includes`，覆盖完整。
- **边界处理**：
  - `min/max` 限制：通过 `isLimitDisabled` 禁用越界项、并在 `set`/`handleChange` 中 `isLimitExceeded` 拦截，避免非法写入。
  - `#9981` 修复：用 `composedPath` 识别原生 label，避免点击双重触发；`@click.stop` 防止事件冒泡到组。
  - `setStoreValue` 仅在 `props.checked` 时执行一次，提供"默认勾选"能力。
- **潜在问题**：
  - `checkbox-button` 的 `defineEmits(checkboxEmits)` 仅声明事件但未在模板对 `update:modelValue` 做 emit——实际写入经由 `model` setter 完成，符合要求，但组件未显式抛出 `update:modelValue` emit 声明来约束，依赖 composable 内部 `emit`，可读性稍弱。
  - 当组模式且 `max` 为 0 时，`isLimitDisabled` 逻辑仍成立（`length >= 0` 恒真），属于极端配置（不建议），非缺陷。
  - `actualValue` 在 3.0 后将弃用 `label` 回退，当前为兼容保留，迁移路径清晰。
- **结论**：实现成熟、状态机与边界处理严密，无需修改；仅需随 3.0 推进清理废弃 API 告警项。

## 附：分析文件清单

- `packages/components/checkbox-button/style/index.ts`
- `packages/components/checkbox-button/style/css.ts`
- `packages/components/checkbox/src/checkbox-button.vue`（实际组件实现）
- `packages/components/checkbox/src/checkbox.ts`（props/emits 定义，被复用）
- `packages/components/checkbox/src/constants.ts`（`checkboxGroupContextKey`）
- `packages/components/checkbox/src/composables/use-checkbox.ts`
- `packages/components/checkbox/src/composables/use-checkbox-model.ts`
- `packages/components/checkbox/src/composables/use-checkbox-status.ts`
- `packages/components/checkbox/src/composables/use-checkbox-disabled.ts`
- `packages/components/checkbox/src/composables/use-checkbox-event.ts`
- `packages/components/checkbox/src/composables/index.ts`

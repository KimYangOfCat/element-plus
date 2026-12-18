# `checkbox` 组件源码分析报告

## 一、功能逻辑

`checkbox`（`<el-checkbox>` / `<el-checkbox-button>` / `<el-checkbox-group>`）是复选框组件族，支持单选式布尔绑定、多选组（`checkbox-group`）聚合 `modelValue` 为数组、最小值/最大值限制（`min`/`max`）、`true-value`/`false-value` 自定义真值、半选（`indeterminate`，仅样式）、边框/按钮样式、按钮组 `fill`/`textColor` 高亮、以及基于 `options` 的批量渲染。

- **对外 API**：
  - `CheckboxProps`：`modelValue`、`label`/`value`（组内标识）、`indeterminate`、`disabled`、`checked`（初始勾选）、`name`、`trueValue`/`falseValue`（替代已废弃的 `trueLabel`/`falseLabel`）、`id`、`border`、`size`、`tabindex`、`validateEvent`、aria。
  - `CheckboxGroupProps`：`modelValue`（数组）、`disabled`、`min`/`max`、`size`、`fill`、`textColor`、`tag`、`validateEvent`、`options`、`props`（value/label/disabled 字段映射）、`type`（`'checkbox'|'button'`）。
- **关键交互**：
  - 勾选：原生 `<input type="checkbox" v-model="model">` 驱动；`handleChange` 读取 `target.checked` 经 `getLabeledValue` 转成 `trueValue/falseValue` 后 emit `change`。
  - 组联动：子项 `model` 写入即调用组的 `changeEvent` 更新 `modelValue`；`isLimitDisabled`（达 `min`/`max`）自动禁用边界项。
  - 根节点点击（无真实 `<label>` 时，修复 issue #9981）：`onClickRoot` 经 `composedPath` 判断是否已有 `LABEL`，否则手动 toggle `model` 并 emit `change`。
- **上下游关系**：
  - **依赖**：`vue`、`@element-plus/components/form`（`useFormDisabled`/`useFormItem`/`useFormSize`/`useFormItemInputId`）、`@element-plus/hooks`（`useNamespace`/`useAriaProps`/`useSizeProp`/`useDeprecated`）、`@element-plus/utils`（`isArray`/`isBoolean`/`isObject`/`isUndefined`/`isPropAbsent`/`NOOP`）、`@element-plus/constants`（`UPDATE_MODEL_EVENT`/`CHANGE_EVENT`）、`lodash-unified`（`isEqual`/`omit`/`pick`）。
  - **被使用**：被大量业务与组件引用（`transfer`、`table` 列筛选、`cascader` 节点前缀、`upload`、`form` 等）；`checkbox-button` 由 `checkbox-group` 的 `options`/`type='button'` 自动渲染。

## 二、技术架构与实现设计

整体采用「**组容器（checkbox-group.vue）+ 两个视图（checkbox.vue / checkbox-button.vue）+ 组合式逻辑层（composables/）**」架构，逻辑高度细分。

- **`constants.ts`**：`checkboxGroupContextKey`（`InjectionKey<CheckboxGroupContext>`），含 `modelValue`/`changeEvent`/`disabled` + `size`/`min`/`max`/`validateEvent`/`fill`/`textColor` 的 `ToRefs`。
- **`checkbox-group.vue`（组容器）**：
  - `modelValue` 为可写 computed：`get` 返回 `props.modelValue`，`set` 调 `changeEvent`（先 emit `update:modelValue` 再 `nextTick` 后 emit `change`）。
  - `provide(checkboxGroupContextKey, { ...pick(toRefs(props), [...]), disabled: checkboxDisabled, modelValue, changeEvent })`，把组状态下发给子项。
  - `options` 模式：`optionComponent` 按 `type` 选 `ElCheckboxButton`/`ElCheckbox`，`getOptionProps` 用 `aliasProps`（默认 `label/value/disabled` 可经 `props` 重映射）抽取并 `omit` 掉字段键后透传其余属性。
  - 表单联动：watch `props.modelValue` 变化时（非相等）`formItem.validate('change')`。
- **`composables/use-checkbox-model.ts`**：`model` 可写 computed 是核心。
  - `isGroup`：是否处于组内（`inject` 非空）。
  - `isControlled`：是否受控（vnode.props 含 `modelValue`）。
  - get：组内→`checkboxGroup.modelValue`；非组受控→`props.modelValue`；否则 `selfModel`。
  - set：组内且为数组→先算 `isLimitExceeded`（`max` 超限且变长时拦截），未超限则 `checkboxGroup.changeEvent(val)`；非组→`emit(UPDATE_MODEL_EVENT, val)` + 写 `selfModel`。
- **`composables/use-checkbox-status.ts`**：
  - `actualValue`：`props.value ?? props.label`（2.x 兼容，`value` 缺失时以 `label` 当值，已 `useDeprecated` 提示）。
  - `isChecked`：按 `model.value` 类型分支——boolean 直接返回；array 用 `includes`/`isEqual`（对象）判断 `actualValue` 是否在其中；其它值比较 `trueValue/trueLabel`；兜底 `!!value`。
  - `checkboxSize`/`checkboxButtonSize`：`useFormSize(checkboxGroup?.size)`（button 用 `{prop:true}` 变体）。
  - `hasOwnLabel`：有默认插槽或 `actualValue` 存在。
- **`composables/use-checkbox-disabled.ts`**：`isLimitDisabled`（达 `max` 且未选中 / 达 `min` 且已选中）→ 经 `useFormDisabled`（组 disabled 或表单 disabled 或 limit）计算 `isDisabled`。
- **`composables/use-checkbox-event.ts`**：`getLabeledValue`（`true`/`trueValue`/`trueLabel` → `trueValue??trueLabel??true`，反之 `falseValue??falseLabel??false`）；`handleChange`（读原生 `checked` 转值 emit）、`onClickRoot`（#9981 修复，手动 toggle 并 emit `change`）；watch `props.modelValue` 受控变化时触发表单校验。
- **`composables/use-checkbox.ts`**：编排上述 composables，`setStoreValue`（对 `props.checked` 初始值写入 `model`）、3 个 `useDeprecated`（`label 当 value`、`true-label`、`false-label` 迁移提示）。
- **`checkbox.vue`**：渲染 `<input v-model="model">` + 视觉 `<span>`；`inputBindings` 有 `trueValue/falseValue`(或 label) 时传 `true-value/false-value`，否则传 `value: actualValue`；`compKls`/`spanKls` 组合状态类；根容器按 `hasOwnLabel`/`isLabeledByFormItem` 决定用 `label`/`span` 与 `for`。
- **`checkbox-button.vue`**：类似，但渲染为按钮样式，`activeStyle` 用组的 `fill`/`textColor` 着色。
- **样式**：`style/css.ts`/`index.ts` 引入 base + `el-checkbox.css`。

## 三、逻辑严密性评估

- **正确性**：`model` 的「组/受控/非受控」三态解析清晰；`isChecked` 对 boolean/array/自定义值/对象（isEqual）各类判断完备；`getLabeledValue` 对 `trueValue/falseValue` 与旧 `trueLabel/falseLabel` 的回退逻辑一致；组 `changeEvent` 先 emit model 再 nextTick emit change 符合 Element 约定。
- **边界处理**：`isLimitDisabled`/`isLimitExceeded` 在组内限制勾选数量，超出时 `handleChange`/`onClickRoot` 直接 return 拦截；`useFormDisabled` 叠加表单禁用、组禁用、limit 禁用三重来源；`onClickRoot` 用 `composedPath` 避免与真实 `<label>` 点击重复触发。
- **潜在问题**：
  1. **`setStoreValue` 仅在 setup 时执行一次**：对 `props.checked` 做初始填充，但未对 `props.checked` 后续变化做 watch。若动态改变 `checked` prop，子项不会同步（属「初始值」语义，一般可接受，但与受控心智略有出入）。
  2. **`actualValue` 的 2.x 兼容分支**：当 `value` 缺省时回退 `label` 当值，并在组内且缺 `value` 时 `useDeprecated` 告警。3.0.0 移除该兼容后将简化 `isChecked` 逻辑。
  3. **`onClickRoot` 手动 toggle 使用 `getLabeledValue([false,falseValue,falseLabel].includes(model.value))`**：语义是「当前为未选中态则切到选中值，否则反之」，逻辑正确但对 `actualValue` 受控场景（如 value 为对象）仍能正确 toggle 布尔态；边界上若 `model.value` 既非 false 也非 falseValue 也非 falseLabel（例如 `trueValue`），会 toggle 到 false，符合预期。
  4. `checkbox-button` 的 `activeStyle` 仅在 `isChecked` 时应用，非选中时不着色，符合设计。
  5. 旧 `checkboxProps`/`checkboxGroupProps` 及 `*PropsPublic`、`trueLabel`/`falseLabel` 已废弃，3.0.0 需清理。
- **结论**：架构清晰、组合式拆分合理，组/受控/非受控、数量限制、自定义真值、按钮样式等逻辑严密且边界完备。主要可优化点为 `checked` prop 的动态响应性与 3.0.0 旧 API 清理，整体质量高，无需紧急修改。

## 附：分析文件清单

- `packages/components/checkbox/src/constants.ts`
- `packages/components/checkbox/src/checkbox.ts`
- `packages/components/checkbox/src/checkbox.vue`
- `packages/components/checkbox/src/checkbox-button.vue`
- `packages/components/checkbox/src/checkbox-group.ts`
- `packages/components/checkbox/src/checkbox-group.vue`
- `packages/components/checkbox/src/composables/index.ts`
- `packages/components/checkbox/src/composables/use-checkbox.ts`
- `packages/components/checkbox/src/composables/use-checkbox-disabled.ts`
- `packages/components/checkbox/src/composables/use-checkbox-event.ts`
- `packages/components/checkbox/src/composables/use-checkbox-model.ts`
- `packages/components/checkbox/src/composables/use-checkbox-status.ts`
- `packages/components/checkbox/style/css.ts`
- `packages/components/checkbox/style/index.ts`

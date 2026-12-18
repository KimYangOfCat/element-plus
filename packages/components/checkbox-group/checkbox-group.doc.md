# `<checkbox-group>` 组件源码分析报告

## 一、功能逻辑

`ElCheckboxGroup` 是**多选框分组容器**，统一管理一组 `ElCheckbox` / `ElCheckboxButton` 的选中值（`modelValue` 为数组），并提供统一的 `min/max` 数量限制、`size`、`disabled`、`fill`、`textColor`、校验触发等能力。其真实实现位于 `packages/components/checkbox/src/checkbox-group.vue` 与 `checkbox-group.ts`（本目录 `packages/components/checkbox-group/` 仅含样式入口）。

- **对外 API**（`CheckboxGroupProps`）：`modelValue`(数组)、`disabled`、`min`、`max`、`size`、`fill`、`textColor`、`tag`、`validateEvent`、`options`(数据驱动渲染)、`props`(自定义 `options` 的 key)、`type`(`'checkbox' | 'button'`)、`ariaLabel`；事件 `update:modelValue`、`change`。
- **上下游调用关系**：
  - 依赖 `useFormDisabled` / `useFormItem` / `useFormItemInputId`（`@element-plus/components/form`）：接入表单禁用态与校验。
  - 依赖 `checkboxGroupContextKey`（`checkbox/src/constants`）：通过 `provide` 向下游 `ElCheckbox`/`ElCheckboxButton` 注入上下文。
  - 依赖 `lodash-unified`（`isEqual`/`omit`/`pick`）做数组相等判断与 options 字段裁剪。
  - 被 `ElCheckbox`、`ElCheckboxButton` 消费：两者通过 `inject(checkboxGroupContextKey)` 读取组状态并将自身选中态写入组的 `changeEvent`。
  - `checkbox-group.vue` 内部渲染 `ElCheckbox` 与 `ElCheckboxButton`（`optionComponent` 按 `type` 切换）。

## 二、技术架构与实现设计

### 1. `checkbox-group.ts`（类型与 props/emits）
- 定义 `CheckboxGroupProps`、`CheckboxGroupValueType`（`Exclude<CheckboxValueType, boolean>[]`，即值数组）。
- `buildProps` 定义运行时 `checkboxGroupProps`（标注 `@deprecated`，3.0 移除）；新增 `CheckboxGroupProps` 接口作为 TS 首选。
- `checkboxGroupEmits`：`update:modelValue`(数组) 与 `change`(数组) 的类型校验（`isArray`）。
- `CheckboxOptionProps` 与 `checkboxDefaultProps`：定义 `options` 数据中 `label/value/disabled` 对应的字段名，默认即 `label/value/disabled`，支持自定义。

### 2. `checkbox-group.vue`（核心组件）
- 模板：`<component :is="tag">` 动态标签（默认 `div`），`role="group"`，并依据是否由 FormItem 提供 label 选择设置 `aria-label` 或 `aria-labelledby`（无障碍）。
  - 默认插槽：用户手写子项。
  - 当传入 `options` 时，自动 `v-for` 渲染 `optionComponent`，并通过 `getOptionProps` 把数据项映射为组件 props。
- 逻辑层：
  - `changeEvent(value)`：`emit(UPDATE_MODEL_EVENT, value)` → `await nextTick()` → `emit(CHANGE_EVENT, value)`，保证 `change` 在 v-model 更新后触发。
  - `modelValue`（computed get/set）：get 读 `props.modelValue`；set 调 `changeEvent`，使 `v-model` 双向绑定生效。
  - `aliasProps`：合并 `checkboxDefaultProps` 与 `props.props`，供 `getOptionProps` 解析 `options` 的 key。
  - `getOptionProps(option)`：用 `omit(option, [label,value,disabled])` 剔除已知 key，再补充 `label/value/disabled`，避免冗余字段透传。
  - `optionComponent`：按 `props.type` 在 `ElCheckbox` 与 `ElCheckboxButton` 间切换。
  - `provide(checkboxGroupContextKey, {...})`：向下游注入 `size/min/max/validateEvent/fill/textColor`（经 `pick(toRefs(props))` 保持响应式）、`disabled`(来自 `useFormDisabled`)、`modelValue`(computed)、`changeEvent`。
  - `watch(props.modelValue)`：当值变化且 `validateEvent` 且 `!isEqual(newVal, oldValue)` 时触发 `formItem.validate('change')`（去抖/去重）。

### 3. 样式层（`checkbox-group/style`）
- `index.ts` / `css.ts`：分别引入 `base/style`(+`checkbox/style`) 与主题 `checkbox-group.scss` / `el-checkbox-group.css`。

### 4. 协同设计
组的 `provide` 与子项的 `inject` 构成典型的**"容器—子项"依赖注入模式**：组负责状态汇总与约束，子项负责单点展示与交互，通过 `checkboxGroupContextKey` 解耦，子项无需感知兄弟节点。

## 三、逻辑严密性评估

- **正确性**：`changeEvent` 通过 `nextTick` 分隔 `update:modelValue` 与 `change`，符合 Element 事件规范；`getOptionProps` 用 `omit` 避免把 `label/value/disabled` 作为未知属性误传入子组件，同时保留其余字段（如 `disabled` 之外的自定义属性）透传，处理得当。
- **边界处理**：
  - `min/max` 的实际拦截发生在子项 `useCheckboxModel`/`useCheckboxDisabled` 中（基于组的 `max/min` ref），组本身只负责"提供"这些约束，职责清晰。
  - `validateEvent` 在组 watch 与子项 `useCheckboxEvent` 中均有判断，避免重复校验。
  - 无障碍：根据是否有 FormItem label 选择 `aria-label`/`aria-labelledby`，避免冲突。
- **潜在问题**：
  - 当 `options` 与默认插槽同时存在时，两者会**叠加渲染**（插槽优先渲染、options 再追加），可能造成重复内容；用户通常二选一，但缺少互斥校验/告警。
  - `getOptionProps` 中 `omit(option, [label, value, disabled])` 的 key 来自 `aliasProps`，若 `props.props` 配置错误（如字段不存在）会静默渲染空值，属配置错误，非代码缺陷。
  - `optionComponent` 为 `ElCheckbox` 时若 `type` 为 `'button'` 才渲染按钮，类型定义已限制 `type: 'checkbox' | 'button'`，安全。
- **结论**：分组容器实现清晰、依赖注入设计合理，仅在 `options` 与插槽混用场景缺少互斥提示，建议（非必须）补充告警；整体无需修改。

## 附：分析文件清单

- `packages/components/checkbox-group/style/index.ts`
- `packages/components/checkbox-group/style/css.ts`
- `packages/components/checkbox/src/checkbox-group.vue`（实际组件实现）
- `packages/components/checkbox/src/checkbox-group.ts`（props/emits/类型）
- `packages/components/checkbox/src/constants.ts`（`checkboxGroupContextKey`，被 provide/inject）
- （间接依赖，已在 checkbox-button 报告中详述：`composables/*`、`form` 相关 hook）

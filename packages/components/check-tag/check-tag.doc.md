# `check-tag` 组件源码分析报告

## 一、功能逻辑

`check-tag`（`<el-check-tag>`）是可勾选的标签，表现为「点击在选中/未选中之间切换」，常用于多选筛选场景（如筛选条件标签组）。

- **对外 API（`CheckTagProps`）**：`checked`（受控的选中态）、`disabled`（禁用）、`type`（标签类型，默认 `'primary'`，可选 `success`/`info`/`warning`/`danger`）。
- **事件（`CheckTagEmits`）**：`update:checked(boolean)`（支持 `v-model:checked`）与 `change(boolean)`（同值，来自 `@element-plus/constants` 的 `CHANGE_EVENT`）。两个事件始终成对触发、携带切换后的新布尔值。
- **关键交互**：点击标签时（且未禁用），计算 `checked = !props.checked`，随后 `emit(CHANGE_EVENT, checked)` 与 `emit('update:checked', checked)`。组件为**受控组件**——自身不维护内部选中状态，选中态完全由外部 `checked` prop 驱动；`v-model:checked` 由父级响应 `update:checked` 回写 `checked`（典型 `el-check-tag` 用法）。
- **上下游关系**：
  - **依赖**：`vue`（`computed`）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/constants`（`CHANGE_EVENT`）、`@element-plus/utils`（`buildProps`/`isBoolean`）。
  - **被使用**：作为可点击标签被业务层（如筛选器、tag 组）直接使用；本身不被其它组件反向依赖。

## 二、技术架构与实现设计

- **`check-tag.ts`（Props/Emits 定义）**：`CheckTagProps` 接口（新）+ 已废弃 `checkTagProps`（`buildProps`，3.0.0 移除）。`checkTagEmits` 对 `update:checked`/`change` 做了 `isBoolean` 类型守卫。`CheckTagInstance` 类型。
- **`check-tag.vue`（视图与逻辑）**：
  - `defineOptions({ name: 'ElCheckTag' })`。
  - `containerKls` 计算类：`ns.b()` + `is('checked'|'disabled')` + `ns.m(type || 'primary')`，类型缺省回退 `primary`。
  - `handleChange`：禁用直接 return；否则取反 `props.checked` 并成对 emit `change` 与 `update:checked`。
  - 模板为 `<span :class="containerKls" @click="handleChange"><slot /></span>`，极简。
- **样式**：`style/css.ts` 引入 `base/style/css` + `el-check-tag.css`；`index.ts` 引入 scss 全量入口。

## 三、逻辑严密性评估

- **正确性**：受控设计清晰——`checked` 来自 prop、切换结果通过 emit 交还父级，符合 Vue 单向数据流；`update:checked` 与 `change` 同步触发，使用方式灵活。
- **边界处理**：`disabled` 时 `handleChange` 首行 `return`，不触发任何事件；`type` 空值时回退 `'primary'` 避免非法 BEM 修饰类。
- **潜在问题**：
  1. 组件完全受控，**没有内部 `modelValue` 兜底**：若使用者只写 `<el-check-tag>` 不绑定 `checked` 也不监听 `update:checked`，点击不会有任何视觉变化（因为 `props.checked` 始终为默认 `false`，且父级不回写）。这是预期受控行为，但文档需明确提示需配合 `v-model:checked`。
  2. `checkTagProps` 与 `CheckTagPropsPublic` 已废弃，3.0.0 需清理。
  3. 无 SSR 风险：纯同步逻辑，不访问 `window`。
- **结论**：实现精炼、受控模型正确，事件守卫完备；唯一需关注的是「受控语义」对使用者的要求，建议文档强调 `v-model:checked`。无需代码层修改。

## 附：分析文件清单

- `packages/components/check-tag/src/check-tag.ts`
- `packages/components/check-tag/src/check-tag.vue`
- `packages/components/check-tag/style/css.ts`
- `packages/components/check-tag/style/index.ts`

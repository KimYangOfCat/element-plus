# `<collapse>` 组件源码分析报告

## 一、功能逻辑

`ElCollapse` 是**折叠面板容器**，管理一组 `ElCollapseItem` 的展开/收起状态（手风琴模式 `accordion` 单开，普通模式多开）。通过 `modelValue`（手风琴为单值、普通为数组）与 `change` 事件对外暴露当前激活项；支持 `beforeCollapse` 钩子在状态切换前做异步校验拦截。其完整实现位于 `packages/components/collapse/src/`（`collapse.vue` + `collapse.ts` + `use-collapse.ts` 等）。

- **对外 API**（`CollapseProps`）：`modelValue`(`CollapseModelValue = Arrayable<CollapseActiveName>`，即 `string|number` 或数组)、`accordion`、`expandIconPosition`(`'left'|'right'`)、`beforeCollapse`((name)=>`Awaitable<boolean>`)。事件 `update:modelValue`、`change`。
- **上下游调用关系**：
  - 依赖 `useNamespace`（`@element-plus/hooks`）、`@element-plus/utils`（`ensureArray`/`isPromise`/`isBoolean`/`throwError`/`debugWarn`）、`@element-plus/constants`（`CHANGE_EVENT`/`UPDATE_MODEL_EVENT`）。
  - 通过 `provide(collapseContextKey, { activeNames, handleItemClick })` 向子项 `ElCollapseItem` 注入上下文（`collapse/src/constants.ts` 定义 `CollapseContext`）。
  - 被 `ElCollapseItem` 消费：`handleItemClick` 与 `activeNames` 由子项调用/读取。
  - `ElCollapse` 本身注册时通过 `withInstall(Collapse, { CollapseItem })` 将 `ElCollapseItem` 作为子组件挂载到 `ElCollapse` 上，故 `<el-collapse-item>` 可直接写在 `<el-collapse>` 内。

## 二、技术架构与实现设计

### 1. `collapse.ts`（类型/props/emits）
- `CollapseActiveName`(`string|number`)、`CollapseModelValue`(`Arrayable<...>`)、`CollapseIconPositionType`。
- `emitChangeFn`：校验 emit 值为 `number|string|array`。
- `CollapseProps` 接口（3.0 首选）+ `collapseProps`（`buildProps`，`@deprecated`），含 `beforeCollapse` 函数类型定义。
- `collapseEmits`：`update:modelValue`/`change` 均用 `emitChangeFn` 校验。

### 2. `collapse.vue`（容器组件）
- 模板极简：`<div :class="rootKls"><slot /></div>`，仅渲染默认插槽（子项由用户/父级放置）。
- 逻辑：调用 `useCollapse(props, emit)` 得到 `activeNames`/`setActiveNames`；`useCollapseDOM(props)` 得到 `rootKls`（`el-collapse` + `icon-position-{left|right}`）。
- `defineExpose({ activeNames, setActiveNames })`：暴露给父组件/实例调用。

### 3. `use-collapse.ts`（核心状态机）
- `activeNames = ref(ensureArray(props.modelValue))`：统一以数组存储，便于两种模式复用。
- `setActiveNames(_)`：写入 `activeNames`；若是 `accordion` 则只取首项 `activeNames.value[0]`（单值），否则传数组；随后 `emit(UPDATE_MODEL_EVENT)` 与 `emit(CHANGE_EVENT)`。
- `handleChange(name)`：
  - `accordion`：`setActiveNames([activeNames.value[0] === name ? '' : name])`——点击已激活项则收起（置空字符串），否则切换为该项。
  - 普通：`[...activeNames.value]` 副本，存在则 `splice` 移除、否则 `push`，再 `setActiveNames`。
- `handleItemClick(name)`（供子项调用）：
  - 若无 `beforeCollapse` 直接 `handleChange`。
  - 否则校验返回值类型必须是 `Promise` 或 `boolean`（否则 `throwError`）。
  - Promise 分支：`.then` 中 `result !== false` 才 `handleChange`，`.catch` 用 `debugWarn` 记录；boolean 分支：真值才切换。实现了**异步/同步拦截**。
- `watch(props.modelValue, ..., {deep:true})`：外部修改 `modelValue` 时同步回 `activeNames`，保持内部状态与外部受控值一致。
- `provide(collapseContextKey, { activeNames, handleItemClick })`。

### 4. `use-collapse-DOM` 辅助
`useCollapseDOM`：仅计算 `rootKls`。

### 5. 样式层（`collapse/style`）
引入 `base/style` 与 `collapse.scss` / `el-collapse.css`。

## 三、逻辑严密性评估

- **正确性**：`ensureArray` 把单值/数组统一为数组，使手风琴与普通模式共用同一套增删逻辑；`accordion` 在 emit 时取首项还原单值，回环正确。`handleChange` 的副本操作（`[...activeNames.value]`）避免直接修改响应式源，安全。
- **边界处理**：
  - `beforeCollapse` 类型校验（`isPromise`/`isBoolean`）并提供明确报错，防止误用。
  - Promise 失败被 `.catch` 吞掉并 `debugWarn`，不阻断；`result !== false` 语义：仅显式返回 `false`/reject 才阻止，符合"默认放行"预期。
  - `watch` 的深度监听保证外部受控更新（如直接改 `modelValue`）能反映到 UI。
- **潜在问题**：
  - 手风琴模式下点击已激活项会写入空字符串 `''` 作为 `modelValue`（单值），这与"收起全部"语义一致但值为空串，外部监听需注意；空字符串不在 `activeNames` 中，渲染正确。
  - `id` 在 `useCollapseItem` 中采用 `idInjection.current++`（每次渲染自增），若组件频繁重渲染可能导致 id 持续增长（内存上无害，但 `scopedContentId` 不稳定，可能影响依赖稳定 id 的第三方集成/单测）。更稳妥的做法是用稳定的 `idInjection.generate`。
  - `handleItemClick` 中 `isPromiseOrBool` 使用 `[isPromise(...), isBoolean(...)].includes(true)` 的表达略显绕，但功能正确。
- **结论**：状态机与拦截设计合理、实现正确；建议仅对 `useCollapseItem` 中 id 生成方式做小幅改进以提升稳定性，整体无需强制修改。

## 附：分析文件清单

- `packages/components/collapse/index.ts`
- `packages/components/collapse/src/collapse.ts`
- `packages/components/collapse/src/collapse.vue`
- `packages/components/collapse/src/constants.ts`
- `packages/components/collapse/src/instance.ts`
- `packages/components/collapse/src/use-collapse.ts`
- `packages/components/collapse/style/index.ts`
- `packages/components/collapse/style/css.ts`
- （子项实现见 `collapse-item` 报告：`collapse/src/collapse-item.vue`、`collapse-item.ts`、`use-collapse-item.ts`）

# `<switch>` 组件源码分析报告

## 一、功能逻辑
`Switch` 是开关切换组件，支持 boolean/string/number 三种受控值，提供加载态、禁用、自定义开/关图标与文字、前后置图标、宽度、`beforeChange` 异步拦截等能力。是表单常用控件，可与 `el-form-item` 集成触发校验。

- **对外 API**：`modelValue`（boolean|string|number）、`disabled`、`loading`、`size`、`width`、`inlinePrompt`（内容显示在按钮内）、`activeValue`/`inactiveValue`（自定义开关值，默认 true/false）、`activeText`/`inactiveText`、`activeIcon`/`inactiveIcon`/`activeActionIcon`/`inactiveActionIcon`、`name`、`validateEvent`、`beforeChange`（返回 boolean/Promise<boolean>，可拦截切换）、`id`、`tabindex`、`ariaLabel`。事件：`update:modelValue`/`change`/`input`。实例暴露 `focus()`/`checked`。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`、`useAriaProps`）；`@element-plus/components/form`（`useFormSize`/`useFormDisabled`/`useFormItem`/`useFormItemInputId`，实现禁用继承、尺寸继承、表单校验联动与无障碍 id 关联）；`@element-plus/components/icon` + `Loading` 图标；`@element-plus/constants`（`UPDATE_MODEL_EVENT`/`CHANGE_EVENT`/`INPUT_EVENT`）；`@element-plus/utils`（`addUnit`/`debugWarn`/`throwError`/`isPromise`/`isBoolean`/`NOOP` 等）。
  - 作为表单原子组件被各业务表单复用；无强下游依赖。

## 二、技术架构与实现设计
- `index.ts`：`withInstall(ElSwitch)`，`src/switch.ts` 导出类型与 `src/switch.vue`。
- `src/switch.ts`：定义 `SwitchProps`（含详尽 JSDoc）与废弃版 `switchProps`、`switchEmits`（三事件均校验值为 boolean|string|number）。
- `src/switch.vue`：核心交互逻辑。
  - **受控模型**：`isControlled = ref(props.modelValue !== false)`（历史遗留的受控判定），`actualValue = isControlled ? props.modelValue : false`，`checked = actualValue === props.activeValue`。
  - **样式与类**：`switchKls` 组合尺寸/`is-disabled`/`is-checked`；`coreStyle` 用 `addUnit` 处理 `width`；左右 `label` 类根据 `checked` 切换 `is-active`。
  - **原生 input 桥接**：隐藏 `<input type="checkbox" role="switch">` 作为可聚焦/可访问性载体，`true-value`/`false-value` 绑定 active/inactive 值，`@change="handleChange"`，`@keydown.enter="switchValue"`，`@click.prevent="switchValue"` 在容器层拦截点击。
  - **切换流程**：`switchValue()` 先做禁用与 `loading` 短路；无 `beforeChange` 直接 `handleChange`；有则执行并以 `isPromise`/`isBoolean` 类型断言，Promise 失败 `debugWarn` 吞掉、成功且为真才 `handleChange`。`handleChange()` 计算反向值（`checked?inactiveValue:activeValue`）并发出三个事件，再 `nextTick` 将原生 input 的 `checked` 同步回 `checked`。`watch(checked)` 负责同步原生 input 勾选态与表单校验。
  - **无障碍**：`aria-checked`/`aria-disabled`/`aria-label`、键盘 Enter 触发、输入 id 经 `useFormItemInputId` 与 form-item label 关联。

## 三、逻辑严密性评估
- **正确性**：受控双向绑定完整（update/change/input 三事件齐发）；`beforeChange` 支持同步布尔与异步 Promise 拦截，异步拒绝时静默取消切换，逻辑正确；原生 input 的 `checked` 在 `handleChange` 后 `nextTick` 回写，避免与原生 change 事件循环冲突。
- **边界**：
  - 初始 `modelValue` 既非 `activeValue` 也非 `inactiveValue` 时，`debugWarn` 并强制 emit `inactiveValue`，给出明确告警且不抛错崩溃，处理得当。
  - `loading` 时 `useFormDisabled` 返回 `true`，点击被 `switchDisabled` 短路，防止加载中重复切换。
  - 非布尔场景（`activeValue`/`inactiveValue` 为字符串/数字）`checked` 比较、`handleChange` 取反向值均仍正确。
- **潜在问题**：
  1. `isControlled` 仅由「初始 `modelValue !== false`」与「watch modelValue 后置 true」决定；若父组件始终不更新 `modelValue`（纯非受控用法）且初始为 `false`，组件会一直走 `actualValue=false` 分支——这其实是稳定的非受控退路，但语义上略显隐晦，易让维护者困惑，可考虑移除该历史逻辑。
  2. 多处 `input.value!` 非空断言，依赖模板中 input 始终存在；在 `v-if` 极端条件下可能为空，但当前模板无此分支，安全。
  3. `beforeChange` 返回既不 Promise 也非 boolean 时 `throwError`（运行时抛错），属于开发期强约束，合理。
- **结论**：功能完整、受控与异步拦截实现正确，仅 `isControlled` 历史逻辑略冗余，不影响正确性，无需紧急修改。

## 附：分析文件清单
- `packages/components/switch/index.ts`
- `packages/components/switch/src/switch.ts`
- `packages/components/switch/src/switch.vue`
- `packages/components/switch/style/css.ts`
- `packages/components/switch/style/index.ts`

# `packages/hooks/use-model-toggle/index.ts` 源码分析报告

## 一、功能逻辑
`useModelToggle`（经 `createModelToggleComposable(name)` 工厂生成）是 **`v-model`/visible 显隐状态管理的通用方案**：统一管理「受控（有 `onUpdate:xxx` 处理器）→ emit 更新事件由父级接管」与「非受控（prop 为 `null` 默认）→ 直接改本地 `indicator`」两种模式，并提供 `show/hide/toggle` 与 `onShow/onHide` 钩子、disabled 守卫、路由变化自动隐藏等能力。全库所有带 `v-model`/visible 的组件（Dialog、Drawer、Popper、Dropdown…）都基于它。

- **上下游**：依赖 `vue`（`computed`/`getCurrentInstance`/`onMounted`/`watch`）、`@element-plus/utils`（`buildProp`/`definePropType`/`isBoolean`/`isClient`/`isFunction`）；被组件 setup 中管理显隐状态处使用。
- **设计模式**：受控/非受控双模式状态机 + 组合式工厂。

## 二、技术架构与实现
- `_prop`/`_event`：`buildProp` 生成的 `{ type: Boolean|null, default: null }`（prop）与 `{ type: Function }`（update 事件）模板。
- `createModelToggleComposable(name)` 返回一个三元组：
  - `useModelToggleProps`：`{ [name]: _prop, ['onUpdate:'+name]: _event }`——组件直接展开到 props/emits。
  - `useModelToggle({ indicator, toggleReason, shouldHideWhenRouteChanges, shouldProceed, onShow, onHide })`：
    - `isModelBindingAbsent = props[name] === null`（判断是否非受控）。
    - `hasUpdateHandler = isFunction(props[onUpdate:name])`（判断受控）。
    - `doShow/doHide`：先判当前态避免重复；置 `indicator`、记 `toggleReason`、调 `onShow/onHide`。
    - `show`：disabled 或 `shouldProceed()` 返回 false 则拦截；`shouldEmit = hasUpdateHandler && isClient`；emit update(true)；若非受控或无处理器则 `doShow`。
    - `hide`：disabled 或 非 client 拦截；emit update(false)；非受控则 `doHide`。
    - `onChange(val)`：监听 `props[name]`；disabled 且要 show 时把 false emit 回去纠正；否则按 val 调 doShow/doHide。
    - `toggle`：依据 `indicator` 反向调用。
    - 路由守卫：若 `shouldHideWhenRouteChanges` 且存在 `$route`，watch `$route` 变化时 `hide()`。
    - `onMounted` 调 `onChange(props[name])` 同步初始态。
- 文件末尾用 `createModelToggleComposable('modelValue')` 预生成 `useModelToggle`/`useModelToggleProps`/`useModelToggleEmits` 并导出，作为默认 visible 管理方案。

## 三、逻辑评估
- **正确性**：受控/非受控分支清晰；`isModelBindingAbsent`（prop===null）作为「非受控」判据设计巧妙（用户传 null 即不接管）；disabled 与 `shouldProceed` 拦截到位；初始 `onMounted(onChange)` 同步外部 prop 变化。
- **边界**：`isClient` 守卫确保 SSR 不 emit；`onChange` 对 disabled 强行 show 的情况回 emit false 纠偏。
- **潜在局限**：`props[name] === null` 判定「非受控」依赖「用户不主动传 null」约定，注释已说明；若用户显式传 null 期望非受控则行为正确，设计自洽。
- **结论**：实现正确、是该库显隐状态的核心抽象，无需修改。

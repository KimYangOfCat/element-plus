# `button-group` 组件源码分析报告

> 说明：`button-group`（`<el-button-group>`）的组件源码（`.ts`/`.vue`）实际位于 `packages/components/button/src/`（`button-group.ts`、`button-group.vue`、`constants.ts`）；本目录 `packages/components/button-group/` 仅承载样式入口。本报告以 `button/src` 下相关文件为核心。

## 一、功能逻辑

`button-group` 用于将一组 `<el-button>` 组合成视觉连续的按钮组（相邻边框合并、圆角衔接），并统一向下派发 `size` 与 `type`，使组内所有按钮共享同一尺寸与类型。

- **对外 API（`ButtonGroupProps`）**：`size`（继承 `ButtonProps['size']`）、`type`（继承 `ButtonProps['type']`）、`direction`（`'horizontal' | 'vertical'`，默认 `'horizontal'`）。
- **关键交互**：组件本身仅做「容器 + 上下文提供」，无独立交互；通过 `provide(buttonGroupContextKey, ...)` 把 `size`/`type` 注入给内部每个 `<el-button>`。子按钮在 `use-button.ts` 中 `inject(buttonGroupContextKey)` 后，`_size` 取 `useFormSize(computed(() => buttonGroupContext?.size))`、`_type` 按 `props.type || buttonGroupContext?.type || globalConfig?.type || ''` 解析，从而继承组合层设置。
- **上下游关系**：
  - **依赖**：`vue`（`provide`/`reactive`/`toRef`）、`@element-plus/hooks`（`useNamespace`）、`button/src/constants` 的 `buttonGroupContextKey`、复用 `button.ts` 的 `buttonProps.size`/`type` 类型与 `ButtonProps`。
  - **被使用**：由业务层包裹多个 `<el-button>` 使用；其内部按钮依赖其注入的上下文。与 `button` 组件强耦合。

## 二、技术架构与实现设计

- **`button-group.ts`（Props 定义）**：`ButtonGroupProps` 接口（新）；`buttonGroupProps`（已 `@deprecated`，3.0.0 移除）复用 `buttonProps.size`/`buttonProps.type` 并补充 `direction`。保留旧结构仅为向后兼容。
- **`button-group.vue`（容器视图）**：
  - `defineOptions({ name: 'ElButtonGroup' })`。
  - `provide(buttonGroupContextKey, reactive({ size: toRef(props,'size'), type: toRef(props,'type') }))`：用 `reactive` + `toRef` 包装，保证 `props.size`/`props.type` 变化时子组件注入值响应式更新。
  - 模板为 `<div :class="[ns.b('group'), ns.bm('group', props.direction)]">` 包裹默认插槽；`direction` 通过 `ns.bm('group', direction)` 控制横向/纵向布局。
- **`constants.ts`**：`buttonGroupContextKey: InjectionKey<ButtonGroupContext>`（`ButtonGroupContext = { size?, type? }`），作为 group 与 button 之间的注入契约。
- **样式**：`button-group/style/css.ts` 引入 `base/style/css` + `el-button-group.css`；`index.ts` 引入 scss 全量入口。

## 三、逻辑严密性评估

- **正确性**：`provide` 用 `reactive` + `toRef` 包裹 `props.size`/`props.type`，子按钮能正确响应式继承组合层设置；`direction` 默认 `horizontal`，布局类名切换正确。
- **边界处理**：`size`/`type` 未设置时（默认 `undefined`/`''`），子按钮会回退到 `useFormSize`/`globalConfig` 的解析链，不会因 `undefined` 产生错误样式。
- **潜在问题**：
  1. `buttonGroupProps` 仍直接复用 `buttonProps.size`/`buttonProps.type` 的运行时 prop 定义（二者将在 3.0.0 移除），届时需一并迁移到 `ButtonGroupProps` 接口，存在同步维护成本。
  2. 该组件只 `provide` 不 `inject` 反向校验，若组内混入了非 `el-button` 元素（如原生 `<button>`/其它组件），这些元素不会响应 `size`/`type`，属于预期行为但使用者需知晓。
  3. 与 `button` 强耦合，但 `button` 的 `use-button.ts` 对 `buttonGroupContext` 做了 `inject(..., undefined)` 安全取值，脱离 group 使用按钮不会报错。
- **结论**：实现极简、职责单一（容器 + 上下文下发），设计合理；唯一需注意 3.0.0 旧 props 清理与 SSR 下 `direction` 静态类名的兼容性（无 JS 运行时依赖，SSR 安全）。

## 附：分析文件清单

- `packages/components/button/src/button-group.ts`
- `packages/components/button/src/button-group.vue`
- `packages/components/button/src/constants.ts`
- `packages/components/button/src/button.ts`（Provider 与 Consumer 的类型/优先级依赖）
- `packages/components/button/src/use-button.ts`（消费 `buttonGroupContextKey` 的逻辑）
- `packages/components/button-group/style/css.ts`
- `packages/components/button-group/style/index.ts`

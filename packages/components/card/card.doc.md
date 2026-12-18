# `card` 组件源码分析报告

## 一、功能逻辑

`card`（`<el-card>`）是通用卡片容器，提供可选的标题区（header）、内容区（body）与底部区（footer），并支持阴影显示策略（always/hover/never）与各区域自定义样式/类名。

- **对外 API（`CardProps`）**：`header`（标题文字，也可用 `#header` 插槽）、`footer`（底部文字，也可用 `#footer` 插槽）、`bodyStyle`（body 内联样式）、`headerClass`/`bodyClass`/`footerClass`（各区域自定义类名）、`shadow`（`'always'|'hover'|'never'`，控制阴影，默认回退 `always`）。
- **关键交互**：纯展示型容器，无事件逻辑；阴影态由 `ns.is('{shadow}-shadow')` 类控制，由 CSS 负责 `hover` 时的过渡效果；插槽优先于字符串 prop（`v-if="$slots.header || header"`，渲染时 `<slot name="header">{{ header }}</slot>` 使插槽覆盖默认文本）。
- **上下游关系**：
  - **依赖**：`vue`、`@element-plus/hooks`（`useNamespace`）、`@element-plus/components/config-provider`（`useGlobalConfig('card')` 取全局阴影默认）、`@element-plus/utils`（`buildProps`/`definePropType`/`ClassValue`/`StyleValue`）。
  - **被使用**：作为基础布局容器被众多业务组件/页面使用（如 result、table 容器等）；自身不被其它组件反向依赖。`card.ts` 导出的 `cardContextKey` 当前仓库内无任何 `provide`/`inject` 引用。

## 二、技术架构与实现设计

- **`card.ts`（Props/上下文定义）**：`CardProps` 接口（新）+ 已废弃的 `cardProps`（`buildProps`，3.0.0 移除）。`CardConfigContext` 描述可被全局配置注入的 `shadow`。导出 `cardContextKey: InjectionKey<CardConfigContext>`（注入键，但目前无提供方消费，详见评估）。
- **`card.vue`（视图）**：
  - `defineOptions({ name: 'ElCard' })`。
  - `globalConfig = useGlobalConfig('card')`，用于解析默认阴影：`ns.is(\`${shadow || globalConfig?.shadow || 'always'}-shadow\`)`。
  - 三段式结构：header（条件渲染 + 插槽覆盖默认）、body（绑定 `bodyStyle`/`bodyClass` 包裹默认插槽）、footer（同 header 模式）。
  - `useNamespace('card')` 生成 BEM 类名。
- **`instance.ts`**：`CardInstance` 类型。
- **样式**：`style/css.ts` 引入 `base/style/css` + `el-card.css`；`index.ts` 引入 scss 全量入口。

## 三、逻辑严密性评估

- **正确性**：插槽与 prop 的 `v-if="$slots.x || x"` + `<slot name="x">{{ x }}</slot>` 组合正确实现「插槽优先、prop 兜底」；阴影回退链 `shadow || globalConfig?.shadow || 'always'` 完整且合理。
- **边界处理**：所有 prop 均有 `withDefaults` 默认值（字符串空串、类名为 `undefined`、shadow 为 `undefined` 回退 always），不会出现 `undefined` 类名（`undefined` 在数组类绑定中被 Vue 忽略）。
- **潜在问题**：
  1. `cardContextKey` / `CardConfigContext` 在仓库内仅被定义、无任何 `provide` 或 `inject` 使用 —— 属于遗留/未接线的死代码。若设计意图是「允许子组件或 config-provider 注入卡片阴影配置」，目前并未接入（阴影实际走 `useGlobalConfig('card')` 而非 `cardContextKey`）。建议删除或补全接线。
  2. 组件未 `defineExpose` 任何实例方法/属性，属于纯展示组件，符合其定位。
  3. 无 SSR 风险：模板与逻辑均为静态/同步，不访问 `window`。
- **结论**：实现简洁、职责清晰，插槽/prop 优先级与阴影回退逻辑正确；唯一需处理的是 `cardContextKey` 死代码（删除或接入 config-provider 配置链路）。

## 附：分析文件清单

- `packages/components/card/src/card.ts`
- `packages/components/card/src/card.vue`
- `packages/components/card/src/instance.ts`
- `packages/components/card/style/css.ts`
- `packages/components/card/style/index.ts`

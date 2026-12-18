# `result` 组件源码分析报告

## 一、功能逻辑
`ElResult` 是一个**结果反馈页**组件，用于操作完成后的成功/警告/错误/信息展示，典型场景为支付结果、表单提交结果等。它提供图标区、标题、副标题与额外操作区（extra）四个区块，并支持通过插槽自定义。

- **对外 API**：
  - Props（`ResultProps`，由 `result.ts` 定义）：`title?: string`、`subTitle?: string`、`icon?: 'primary'|'success'|'warning'|'info'|'error'`（默认 `info`）。同时保留了已废弃的 `resultProps`（`buildProps` 版本，计划 3.0.0 移除）。
  - Slots：`icon`、`title`、`sub-title`、`extra`（其中 `extra` 必须有内容才渲染）。
- **依赖**：
  - `@element-plus/utils`：`buildProps`、`ExtractPublicPropTypes`
  - `@element-plus/icons-vue`：`CircleCheckFilled`、`CircleCloseFilled`、`InfoFilled`、`WarningFilled`
  - `@element-plus/hooks`：`useNamespace`
  - Vue：`computed`
- **被哪些组件使用**：仓库内 `packages/components` 下无其它组件直接引用 `result`（属公共叶子组件，主要供业务页面直接使用）；`index.ts` 通过 `withInstall` 注册为全局组件。

## 二、技术架构与实现设计
- `index.ts`：用 `withInstall(Result)` 包装并导出 `ElResult`，同时 `export * from './src/result'` 暴露 props/类型与图标映射表。
- `src/result.ts`：
  - `IconMap`：将语义键（primary/success/...）映射到类名键 `icon-primary`/`icon-success`/...。
  - `IconComponentMap`：将 `IconMap` 的类名键映射到具体图标组件（primary 与 info 共用 `InfoFilled`，success → `CircleCheckFilled`，warning → `WarningFilled`，error → `CircleCloseFilled`）。
  - `ResultProps` 接口 + 废弃的 `resultProps`（`buildProps`）。
- `src/result.vue`（`setup`）：
  - 根 `div.el-result`，依次渲染 `__icon`（含 `#icon` 插槽与动态 `<component :is>`）、`__title`（支持 `#title` 插槽）、`__subtitle`（支持 `#sub-title` 插槽）、`__extra`（仅 `$slots.extra` 存在时）。
  - `resultIcon` 计算属性：根据 `props.icon` 取 `IconMap` 类名（非法/缺省 fallback `'icon-info'`），再取 `IconComponentMap[iconClass]`（再 fallback `icon-info`），返回 `{ class, component }`。
- `style/css.ts` 与 `style/index.ts`：分别导入 base 样式与 `el-result` 的 CSS / SCSS 源，作为按需与全量构建入口。

设计模式：**配置表驱动**（图标通过两张 Map 解耦语义与组件），**插槽优先**（每个区块都允许插槽覆盖默认值）。

## 三、逻辑严密性评估
- **正确性**：图标查找做了两层 fallback（`IconMap` 缺省为 `icon-info`、`IconComponentMap` 缺省为 `icon-info`），即使传入非法 `icon` 也不会渲染空白或报错，行为稳健。
- **边界处理**：
  - `title`/`subTitle` 区块用 `v-if="title || $slots.title"` 双重判断，既支持 prop 也支持插槽。
  - `extra` 区块仅在存在 `#extra` 插槽时渲染，符合"可选操作区"语义。
  - `icon` 默认 `info`，保证始终有图标。
- **潜在问题**：
  - `IconMap` 中 `primary` 映射到 `icon-primary`，但 `IconComponentMap` 的键均为 `icon-*` 形式，二者通过 `iconClass` 衔接正确；不过 `primary` 与 `info` 视觉上都是 `InfoFilled`，二者区分度仅体现在 class 上，功能无差异（属设计取舍，非 bug）。
  - 已废弃的 `resultProps`/`ResultPropsPublic` 仍保留，需关注 3.0.0 的清理计划，避免与新 `ResultProps` 产生类型冲突。
- **结论**：组件实现正确、边界处理充分，结构清晰，无需修改。

## 附：分析文件清单
- `packages/components/result/index.ts`
- `packages/components/result/src/result.ts`
- `packages/components/result/src/result.vue`
- `packages/components/result/style/css.ts`
- `packages/components/result/style/index.ts`

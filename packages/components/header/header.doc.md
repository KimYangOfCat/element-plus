# `header` 组件源码分析报告

## 一、功能逻辑

`header`（导出名 `ElHeader`）是布局容器 `ElContainer` 的**顶栏**子组件，渲染为原生 `<header>` 元素，仅提供可选的 `height` 属性设置顶栏高度。与 `footer` 同理，其实现位于布局容器包 `packages/components/container/src/header.vue`，由 `container/index.ts` 通过 `withNoopInstall` 导出为 `ElHeader`，并作为 `ElContainer.Header` 静态属性挂载。

- **对外 API**：`height?: string | null`——顶栏高度，默认 `null`。
- **上下游**：
  - 依赖：`@element-plus/hooks`（`useNamespace`）。
  - 被使用：作为 `ElContainer` 子组件，配合 `<el-footer>`/`<el-aside>`/`<el-main>` 使用；`container.vue` 会据子节点中是否存在 `ElHeader`/`ElFooter` 自动判定容器纵向布局。

## 二、技术架构与实现设计

- **`container/src/header.vue`**：纯展示组件。
  - `useNamespace('header')` 生成类名 `el-header`。
  - `computed` 在 `props.height` 存在时通过 `ns.cssVarBlock({ height })` 输出 `--el-header-height` 变量，否则返回 `{}`。
  - `<header :class :style><slot /></header>` 渲染，插槽透传内容。
- **`container/index.ts`**：统一 `withInstall(Container, { Aside, Footer, Header, Main })`，使 `ElHeader` 在 `app.use(ElContainer)` 后可用。
- **`container/src/container.vue`**：据 `direction` 或子节点 `name` 推断 `isVertical`，决定整体 flex 排列方向。

> 注：`header` 与 `footer` 在结构与实现模式上完全对称，仅命名空间（`header`/`footer`）与元素标签（`<header>`/`<footer>`）不同。

## 三、逻辑严密性评估

- **正确性**：实现与 `footer` 一致且正确；CSS 变量注入与主题约定匹配。
- **边界**：`height` 透传为 CSS 变量，无类型校验但可接受任意 CSS 长度，符合设计意图。
- **潜在问题**：与 `footer` 同理，实现与目录分离，对按目录检索者不够直观，但属仓库既有组织方式；无逻辑缺陷。
- **结论**：实现正确、稳健，无需修改。

## 附：分析文件清单

- `packages/components/container/src/header.vue`（实际实现所在）
- `packages/components/container/index.ts`（注册/导出 ElHeader）
- `packages/components/container/src/container.vue`（父容器，布局方向推断）
- `packages/components/header/style/css.ts`（样式入口，仅导入预编译 CSS）
- `packages/components/header/style/index.ts`（样式入口，导入 scss 源）

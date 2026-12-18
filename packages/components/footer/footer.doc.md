# `footer` 组件源码分析报告

## 一、功能逻辑

`footer`（导出名 `ElFooter`）是布局容器 `ElContainer` 的**页脚**子组件，渲染为原生 `<footer>` 元素，仅提供可选的 `height` 属性以设置页脚高度。其实现代码并不在 `packages/components/footer/` 目录（该目录仅有样式），而是与 `header`/`aside`/`main` 一起位于布局容器包 `packages/components/container/` 中，由 `container/index.ts` 统一定义并导出 `ElFooter`（采用 `withNoopInstall` 方式注册为 `ElContainer` 的静态子组件）。

- **对外 API**：`height?: string | null`——页脚高度，默认 `null`（由 CSS 决定）。
- **上下游**：
  - 依赖：`@element-plus/hooks`（`useNamespace`）生成 BEM 类名。
  - 被使用：作为 `ElContainer` 的子组件，由用户在 `<el-container>` 内配合 `<el-header>`、`<el-aside>`、`<el-main>` 使用；`container.vue` 会通过插槽子节点的 `name === 'ElHeader' | 'ElFooter'` 自动推断容器是否为纵向布局。

## 二、技术架构与实现设计

- **`container/src/footer.vue`**：纯展示组件。
  - `useNamespace('footer')` 生成类名 `el-footer`。
  - `computed` 在 `props.height` 存在时通过 `ns.cssVarBlock({ height })` 输出形如 `--el-footer-height` 的 CSS 变量（由主题样式消费），否则返回空样式对象。
  - 默认插槽 `<slot />` 透传内容，整体 `<footer :class :style>` 渲染。
- **`container/index.ts`**：把 `Footer` 与 `Container`/`Aside`/`Header`/`Main` 一并 `withInstall`，并把 `Footer` 作为 `ElContainer.Footer` 静态属性挂载（便于 `app.use(ElContainer)` 后直接使用 `ElFooter`）。
- **`container/src/container.vue`**：父容器根据 `direction` prop 或子节点是否含 `ElHeader`/`ElFooter` 计算 `isVertical`，决定 `el-container` 的纵向/横向排列。

## 三、逻辑严密性评估

- **正确性**：功能极简且单一，props 默认值（`height: null`）与样式计算逻辑一致；`cssVarBlock` 用法与主题变量约定吻合，正确。
- **边界**：`height` 接受任意字符串（如 `'60px'`），透传给 CSS 变量，无类型校验——这是有意为之（兼容任意 CSS 长度）。不存在数组/对象误用风险。
- **潜在问题**：无实质逻辑分支，几乎不存在边界 bug；唯一可改进点是该组件实现与目录分离（位于 `container` 包），对按目录检索源码的读者不够直观，但这是仓库既有组织方式。
- **结论**：实现正确、稳健，无需修改。

## 附：分析文件清单

- `packages/components/container/src/footer.vue`（实际实现所在）
- `packages/components/container/index.ts`（注册/导出 ElFooter）
- `packages/components/container/src/container.vue`（父容器，提供布局方向推断）
- `packages/components/footer/style/css.ts`（样式入口，仅导入预编译 CSS）
- `packages/components/footer/style/index.ts`（样式入口，导入 scss 源）

# `packages/element-plus/plugin.ts` 源码分析报告

## 一、功能逻辑
`plugin.ts` 收集 **以「插件（Plugin）形式注册」的组件/指令**（而非普通组件）：`ElInfiniteScroll`、`ElLoading`、`ElMessage`、`ElMessageBox`、`ElNotification`、`ElPopoverDirective`。它们通过 `app.use` 注册为全局方法或指令（如 `v-infinite-scroll`、`$message`）。

- **上下游**：从 `@element-plus/components` 各子模块导入；被 `defaults.ts` 合并进总安装器。
- **设计模式**：指令/函数式组件清单（与普通组件分离，因注册方式不同）。

## 二、技术架构与实现
- 直接 `import` 各插件导出（这些导出本身已通过 `withInstallFunction`/`withInstallDirective` 附加 `install`），组装为 `Plugin[]` 默认导出。
- 与普通组件（`component.ts`）区分：普通组件用 `app.component` 注册，插件用 `app.use`（指令/全局方法）。

## 三、逻辑评估
- **正确性**：所列插件均带 `install`，数组类型 `Plugin[]` 正确。
- **设计价值**：把「全局方法类」能力独立维护，使 `makeInstaller` 能统一 `app.use` 处理。
- **结论**：实现正确、职责清晰，无需修改。

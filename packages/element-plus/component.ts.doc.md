# `packages/element-plus/component.ts` 源码分析报告

## 一、功能逻辑
`component.ts` 是 **全量组件注册清单**：从 `@element-plus/components` 逐个导入约 110+ 个组件（含子组件如 `ElButtonGroup`、`ElTableColumn`），组装为 `Plugin[]` 默认导出，供 `defaults.ts` 合并进安装器。

- **上下游**：依赖 `@element-plus/components` 各子模块；被 `defaults.ts` 消费。
- **设计模式**：组件清单（集中登记）。

## 二、技术架构与实现
- 顶部 112 行 `import` 各 `ElXxx`；末尾 `export default [ElAffix, ElAlert, ...] as Plugin[]`，顺序基本按字母/功能排列。
- 每个 `ElXxx` 均已通过 `withInstall` 附加 `install`（注册为组件）及 `setPropsDefaults`，故数组元素都是合法 `Plugin`。
- 涵盖布局（Container/Row/Col）、表单（Form/Input/Select）、数据展示（Table/Tree）、反馈（Dialog/Drawer/Message 走 plugin）、导航（Menu/Tabs）等全频谱组件。

## 三、逻辑评估
- **正确性**：导入与数组一一对应（约 112 项）；类型 `Plugin[]` 正确。
- **维护点**：新增组件必须在此同步 import + 数组项，否则不会随 `app.use(ElementPlus)` 注册（按需引入不受影响，因走子包路径）。
- **结论**：实现正确、是「全量注册」的权威清单，无需修改（新增组件时需随之更新）。

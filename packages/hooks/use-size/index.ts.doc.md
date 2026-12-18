# `packages/hooks/use-size/index.ts` 源码分析报告

## 一、功能逻辑
本文件是 **尺寸（size）相关 prop 与注入的集中定义**，提供：
- `useSizeProp`：基于 `buildProp` 的尺寸 prop 定义（`values: componentSizes`）。
- `useSizeProps`：`{ size: useSizeProp }` 供组件直接展开到 props。
- `SIZE_INJECTION_KEY` + `SizeContext`：尺寸注入 key 与上下文类型。
- `useGlobalSize()`：注入全局尺寸，返回 `computed<ComponentSize>`（空字符串表示未设置/继承）。

- **上下游**：依赖 `@element-plus/utils`（buildProp）、`@element-plus/constants`（componentSizes/ComponentSize）；被所有支持 `size` 的组件及 ConfigProvider（提供全局尺寸）使用。

## 二、技术架构与实现
- `useGlobalSize`：`inject(SIZE_INJECTION_KEY, {} as SizeContext)` 取全局尺寸，`unref(injectedSize.size) || ''` 派生，未注入时回落空串（表示继承默认）。
- 与 `ConfigProvider` 配合：ConfigProvider `provide(SIZE_INJECTION_KEY, { size })`，子组件 `useGlobalSize()` 读取。

## 三、逻辑评估
- **正确性**：注入/提供对称；回落空串符合「未设置即默认」语义。
- **设计价值**：把 size 的「prop 声明 + 全局注入」统一封装，避免重复样板。
- **结论**：实现正确、是 size 体系的关键拼图，无需修改。

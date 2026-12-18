# `packages/hooks/use-aria/index.ts` 源码分析报告

## 一、功能逻辑
本文件集中管理 **ARIA 相关 props**：
- `AriaProps` 接口：原生 `aria-label`/`aria-orientation`/`aria-controls` 的 TS 类型。
- `ariaProps`（已 `@deprecated`，3.0.0 移除）：用 `buildProps` 生成的对应运行时 prop 定义。
- `useAriaProps(arias)`：用 `lodash.pick` 从 `ariaProps` 中挑选指定 key，供组件展开到自身 props。

- **上下游**：依赖 `lodash-unified`（`pick`）、`@element-plus/utils`（`buildProps`）；被需要暴露 ARIA 属性的组件（如 Slider、Menu）使用。
- **设计意图**：统一 ARIA 属性声明，避免各组件重复定义。

## 二、技术架构与实现
- `useAriaProps<T extends keyof typeof ariaProps>(arias: T[])`：泛型约束只能挑 `ariaProps` 已有的 key，`pick` 后返回子对象，类型安全。
- `ariaProps` 虽 deprecated，仍保留以兼容现有 `useAriaProps` 调用方，待 3.0 迁移到 `AriaProps` 接口。

## 三、逻辑评估
- **正确性**：`pick` 与泛型约束一致；deprecated 标注清晰。
- **迁移路径**：注释提示改用 `AriaProps`，属主动技术债收敛。
- **结论**：实现正确、组织合理，无需修改（待 3.0 清理 deprecated 项）。

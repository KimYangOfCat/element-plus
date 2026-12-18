# `packages/hooks/use-popper-container/index.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **Popper 全局挂载容器管理**：
- `usePopperContainerId()`：基于 namespace 与 id 注入，派生 `id`（`${ns}-popper-container-${prefix}`）与 `#id` 选择器。
- `usePopperContainer()`：在 `onBeforeMount` 时，若容器不存在（或测试环境），创建该 `div` 并 `appendChild` 到 `body`，供 Popper 的 `Teleport` 目标使用。

- **上下游**：依赖 `vue`（computed/onBeforeMount）、`@element-plus/utils`（`isClient`）、`useGetDerivedNamespace`(use-namespace)、`useIdInjection`(use-id)；被 Popper、Tooltip、Select 等弹层组件使用。
- **设计模式**：全局单容器 + 懒创建（避免重复创建）。

## 二、技术架构与实现
- `usePopperContainerId`：组合 namespace 与 id 前缀生成确定性 id，便于 CSS 作用域与定位。
- `createContainer(id)`：建 div、设 id、挂在 body。
- `usePopperContainer`：`onBeforeMount` 中判断 `NODE_ENV==='test' || !querySelector(selector)` 才创建，避免测试重置 body 后缓存失效、以及重复创建。

## 三、逻辑评估
- **正确性**：懒创建 + 存在性检查避免重复容器；测试环境每次重建正确。
- **边界**：`isClient` 守卫 SSR；`onBeforeMount` 时机保证挂载前容器就绪。
- **潜在局限**：多实例共享同一容器 id（由 namespace+prefix 决定），若 prefix 冲突可能共享——但 prefix 来自全局 id 注入，基本唯一。
- **结论**：实现正确、设计合理，无需修改。

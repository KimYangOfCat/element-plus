# `packages/hooks/use-z-index/index.ts` 源码分析报告

## 一、功能逻辑
`useZIndex` 提供 **全局递增 z-index 管理**：维护模块级 `zIndex = ref(0)` 计数器，结合可选的注入覆盖，生成 `initialZIndex`（默认 2000）、`currentZIndex` 与 `nextZIndex()`（每次调用自增并返回当前值），确保弹层（Dialog、Message、Popper）层级不冲突。

- **上下游**：依赖 `vue`（computed/getCurrentInstance/inject/ref/unref）、`@element-plus/utils`（`debugWarn`/`isClient`/`isNumber`）；被所有需抬升层级的组件使用。
- **设计模式**：全局自增计数器 + provide/inject 覆盖 + SSR 守卫。

## 二、技术架构与实现
- `defaultInitialZIndex = 2000`：基础层级。
- `useZIndex(zIndexOverrides?)`：
  - `increasingInjection`：若有组件实例则 `inject(ZINDEX_INJECTION_KEY, initial)`，否则 `initial`（用于跨实例共享计数）。
  - `zIndexInjection`：显式覆盖或 `inject(zIndexContextKey)`。
  - `initialZIndex`：`unref(zIndexInjection)` 若为 number 则用，否则回落默认。
  - `currentZIndex = initialZIndex + zIndex.value`。
  - `nextZIndex()`：`increasingInjection.current++` 且 `zIndex.value = current`，返回 `currentZIndex`。
- 非客户端且未注入时 `debugWarn`，提示 SSR 需 provide 以保证水合一致。

## 三、逻辑评估
- **正确性**：自增 + 注入覆盖逻辑正确；SSR 告警到位。
- **边界**：`isNumber` 守卫避免非数字污染；模块级 `zIndex` 保证全局唯一递增。
- **结论**：实现正确、是层级管理的基石，无需修改。

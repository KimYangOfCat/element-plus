# `packages/hooks/use-id/index.ts` 源码分析报告

## 一、功能逻辑
本文件实现 **确定性 id 生成与注入体系**：
- `ID_INJECTION_KEY` + `ElIdInjectionContext`：全局 id 注入上下文（`prefix`/`current`）。
- `useIdInjection()`：取注入的 id 上下文，无实例时回落 `defaultIdInjection`（随机 prefix）。
- `useId(deterministicId?)`：返回 `Ref<string>`，优先用调用方传入的确定性 id，否则生成 `${ns}-id-${prefix}-${current++}` 形式的自增 id。

- **上下游**：依赖 `vue`（getCurrentInstance/inject/unref）、`@vueuse/core`（`computedEager`）、`@element-plus/utils`（`debugWarn`/`isClient`）、`useGetDerivedNamespace`(use-namespace)；被所有需唯一 id 的组件（表单、弹层、aria 关联）使用，并支撑 SSR 水合一致性。
- **设计模式**：集中计数器 + provide/inject + eager computed。

## 二、技术架构与实现
- `defaultIdInjection = { prefix: random, current: 0 }`：非 SSR 场景的兜底。
- `useId` 用 `computedEager`（非惰性 computed）立即计算 id，注释说明是为避免 SSR 下 `computed` 惰性导致 id 生成顺序不一致、水合失败。
- 非客户端且使用默认注入时 `debugWarn`，提示必须 `app.provide(ID_INJECTION_KEY,...)` 以保证水合一致。

## 三、逻辑评估
- **正确性**：eager 计算 + 自增计数器保证 SSR/CSR id 一致；注入缺失有清晰告警。
- **边界**：`deterministicId` 优先；`isClient` 守卫。
- **结论**：实现正确、对 SSR 友好，是 id 体系的基石，无需修改。

# `packages/hooks/use-namespace/index.ts` 源码分析报告

## 一、功能逻辑
`useNamespace` 实现 **BEM 命名空间生成器**，是 Element Plus 整个样式类名体系的基石：基于 `namespace`（默认 `el`）和 `block`，提供 `b/e/m/be/em/bm/bem`（各类 BEM 组合）与 `is`（状态类 `is-xxx`），以及 `cssVar/cssVarBlock/cssVarName/cssVarBlockName`（CSS 变量名生成）。支持通过 `namespaceContextKey` 注入自定义 namespace（主题定制）。

- **上下游**：依赖 `vue`（`computed`/`getCurrentInstance`/`inject`/`ref`/`unref`）；被几乎所有组件与 hooks（如 use-lockscreen、use-popper-container）调用以生成 class 与 CSS 变量。
- **设计模式**：纯函数式类名工厂 + provide/inject 命名空间覆盖。

## 二、技术架构与实现
- `_bem(namespace, block, blockSuffix, element, modifier)`：按 BEM 规则拼接 `ns-block[-blockSuffix][__element][--modifier]`，空片段跳过。
- `useGetDerivedNamespace(namespaceOverrides?)`：`override || inject(namespaceContextKey, ref('el'))`，回落 `defaultNamespace='el'`，`computed` 保证非空。
- `useNamespace(block, overrides?)`：返回一族函数：
  - `b(blockSuffix)`、`e(element)`、`m(modifier)`、`be/eb/em/bm/bem`：组合生成；参数为空返回 `''`（防止空类名）。
  - `is(name, state=true)`：`is-${name}`，state 为假返回 `''`。
  - `cssVar(obj)`：`--{ns}-{key}: value`（过滤空值）；`cssVarBlock(obj)`：`--{ns}-{block}-{key}`；`cssVarName/cssVarBlockName` 仅返回变量名。
- `statePrefix = 'is-'`、`defaultNamespace = 'el'`。

## 三、逻辑评估
- **正确性**：BEM 拼接规则正确；参数为空返回 `''` 避免污染 class；CSS 变量生成与 theme-chalk 的 `--el-*` 约定一致。
- **边界**：`unref` 兼容 ref/值；`namespaceContextKey` 注入支持多主题/命名空间共存。
- **设计价值**：全库统一类名生成，是样式一致性与可主题化的关键基础设施。
- **结论**：实现正确、设计精炼，无需修改。

# `packages/hooks/use-empty-values/index.ts` 源码分析报告

## 一、功能逻辑
`useEmptyValues` 统一处理 **「空值」语义与清除返回值**：提供 `emptyValues`（哪些值算空，默认 `['', undefined, null]`）、`valueOnClear`（清除时应返回的值，可为函数以支持 `undefined`）、`isEmptyValue(v)`（判断 v 是否空）三者，并支持从 ConfigProvider 通过 `emptyValuesContextKey` 注入全局默认。

- **上下游**：依赖 `vue`、`@element-plus/utils`（`buildProps`/`debugWarn`/`definePropType`/`isArray`/`isFunction`）、`lodash-unified`（`isEqual`）；被 Input、Select、Cascader 等需「清空行为可配置」的组件使用。
- **设计模式**：可注入的空值策略 + computed 派生 + 校验告警。

## 二、技术架构与实现
- 常量：`DEFAULT_EMPTY_VALUES`、`DEFAULT_VALUE_ON_CLEAR`、上下文 key。
- `useEmptyValues(props, defaultValue?)`：
  - `config = inject(emptyValuesContextKey, ref({}))`（无实例回落空 ref）。
  - `emptyValues`：props > 全局 config > 默认。
  - `valueOnClear`：props.valueOnClear（函数则调用）> config.valueOnClear > defaultValue > 默认；函数用于返回 `undefined`（因 `undefined` 不能作为 prop 值）。
  - `isEmptyValue(v)`：数组用 `some(isEqual)`（深度比较），否则 `includes`（引用/值比较）。
  - 末尾校验 `valueOnClear` 必须是 `emptyValues` 之一，否则 `debugWarn`。

## 三、逻辑评估
- **正确性**：优先级（props > 注入 > 默认）正确；数组用 `isEqual` 深度比较合理；函数式 `valueOnClear` 解决 `undefined` 不可作 prop 的问题，设计巧妙。
- **边界**：`isFunction` 守卫；`debugWarn` 提示配置错误。
- **潜在局限**：`isEmptyValue` 对数组的 `isEqual` 对对象元素做深比较，性能开销小（空值集合通常很小）。
- **结论**：实现正确、是空值策略的核心抽象，无需修改。

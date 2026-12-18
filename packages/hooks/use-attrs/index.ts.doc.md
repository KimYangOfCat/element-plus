# `packages/hooks/use-attrs/index.ts` 源码分析报告

## 一、功能逻辑
`useAttrs` 提供 **可控的 `$attrs` 过滤访问**：返回一个 `computed`，从当前实例的 `$attrs` 中排除指定键（`excludeKeys`），并可选择性排除事件监听（`excludeListeners`），便于组件「透传剩余属性」到内部元素而不带上 `class/style` 或事件。

- **上下游**：依赖 `vue`（computed/getCurrentInstance）、`lodash-unified`（`fromPairs`）、`@element-plus/utils`（`debugWarn`）；被需把外部 attribute 透传到内层原生元素的组件（如 Input 透传 input 属性）使用。
- **设计模式**：属性白/黑名单过滤 + 响应式 computed。

## 二、技术架构与实现
- `DEFAULT_EXCLUDE_KEYS = ['class','style']`：默认排除（避免覆盖组件自身 class/style）。
- `LISTENER_PREFIX = /^on[A-Z]/`：匹配事件监听键（如 `onClick`）。
- `allExcludeKeys`：合并 `excludeKeys` + 默认键。
- 若 `getCurrentInstance()` 为 `null`，`debugWarn` 并返回空对象（强制在 setup 顶部调用）。
- 主 `computed`：`Object.entries($attrs)` 过滤掉排除键与（若开启）监听键，再 `fromPairs` 重组。

## 三、逻辑评估
- **正确性**：过滤逻辑正确；实例缺失时安全告警。
- **边界**：`excludeKeys` 为 ComputedRef，随其变化 `allExcludeKeys` 也响应式更新；返回对象实时反映 `$attrs`。
- **结论**：实现正确、是属性透传的实用工具，无需修改。

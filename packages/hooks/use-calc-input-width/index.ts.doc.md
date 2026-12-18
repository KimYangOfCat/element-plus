# `packages/hooks/use-calc-input-width/index.ts` 源码分析报告

## 一、功能逻辑
`useCalcInputWidth` 用于 **自适应输入框最小宽度**：维护一个隐藏的「计算器元素」ref，监听其尺寸变化，把宽度写入 `calculatorWidth`，并派生出 `inputStyle.minWidth`（取测量宽度与 `MINIMUM_INPUT_WIDTH` 常量的较大值）。

- **上下游**：依赖 `vue`（computed/ref/shallowRef）、`@vueuse/core` 的 `useResizeObserver`、`@element-plus/constants` 的 `MINIMUM_INPUT_WIDTH`；被 Select、Cascader 等「按内容自适应宽度的输入控件」使用。
- **设计模式**：不可见测量元素 + ResizeObserver + computed 派生样式。

## 二、技术架构与实现
- `calculatorRef` 用 `shallowRef`（DOM 节点无需深响应）。
- `resetCalculatorWidth`：从 `getBoundingClientRect().width` 取宽，回退 0。
- `useResizeObserver(calculatorRef, resetCalculatorWidth)`：尺寸变化时自动更新。
- `inputStyle`：`minWidth = max(calculatorWidth, MINIMUM_INPUT_WIDTH)px`。

## 三、逻辑评估
- **正确性**：ResizeObserver 订阅在作用域结束自动解绑（VueUse 内部）。
- **边界**：`calculatorRef` 未挂载时 `?? 0` 兜底；常量下限保证最小可点区域。
- **结论**：实现正确、设计合理，无需修改。

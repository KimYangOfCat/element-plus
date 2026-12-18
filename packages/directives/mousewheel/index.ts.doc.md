# `packages/directives/mousewheel/index.ts` 源码分析报告

## 一、功能逻辑
`Mousewheel` 指令封装 **滚轮事件监听**：把 `wheel` 事件经 `normalize-wheel-es` 归一化后回调 `binding.value(event, normalized)`，并在元素上挂 `SCOPE`（命名空间）存储 handler 以便更新/卸载时清理。

- **上下游**：依赖 `normalize-wheel-es`；被 Select、Cascader、Table 等需要拦截滚动（如滚动切换选项、阻止页面滚动）的组件使用。
- **设计模式**：DOM 事件封装 + 元素级元数据（`SCOPE`）存储。

## 二、技术架构与实现
- `mousewheel(element, callback)`：先 `removeWheelHandler` 防重复；构造 `fn` 用 `normalizeWheel` 归一化后 `Reflect.apply(callback, this, [event, normalized])`；存 `element[SCOPE]={wheelHandler:fn}`，`addEventListener('wheel', fn, { passive:true })`（passive 提升滚动性能）。
- `removeWheelHandler`：移除监听并清 `SCOPE`。
- 指令钩子：`beforeMount` 绑定、`updated` 仅当 `binding.value !== oldValue` 时重绑、`unmounted` 清理。

## 三、逻辑评估
- **正确性**：`passive:true` + 归一化正确；更新时按值变化重绑避免冗余；卸载清理到位。
- **边界**：`element && addEventListener` 守卫；`SCOPE` 命名空间隔离各元素 handler。
- **结论**：实现正确、轻量，无需修改。

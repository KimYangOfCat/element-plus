# `packages/directives/click-outside/index.ts` 源码分析报告

## 一、功能逻辑
`ClickOutside` 指令实现 **「点击元素外部时触发回调」**：通过模块级 `nodeList`（Map<HTMLElement, handlers[]>）注册所有绑定元素，并在 `document` 上统一监听 `mousedown`/`mouseup`，在 `mouseup` 时对每个注册元素判断「点击是否发生在元素外部（及其 popper、排除项之外）」，若是则调用 `binding.value(mouseup, mousedown)`。

- **上下游**：依赖 `@element-plus/utils`（`isArray`/`isClient`/`isElement`）；被 Popper、Dropdown、Select、DatePicker 等弹层组件用于「点击外部关闭」。
- **设计模式**：模块级事件总线 + 多实例共享监听。

## 二、技术架构与实现
- 模块加载时（`isClient` 守卫）挂全局 `mousedown`（记 `startClick`）与 `mouseup`（遍历 `nodeList` 调各 `documentHandler`）。
- `createDocumentHandler(el, binding)`：构造判定函数，综合 `isBound/isTargetExists/isContainedByEl/isSelf/isTargetExcluded/isContainedByPopper` 六类「应忽略」条件，均不满足才触发 `binding.value`。`excludes`（binding.arg 可为元素数组或单元素）用于排除「点击某区域不算外部」（如嵌套弹层）。`popperRef` 取自 `binding.instance.popperRef`（弹层内容），点击弹层内不算外部。
- 指令钩子：`beforeMount` 注册、`updated` 按 `oldValue` 替换 handler（支持 value 变化）、`unmounted` 从 `nodeList` 删除该元素。

## 三、逻辑评估
- **正确性**：六条件短路判定准确；`updated` 用 `binding.oldValue` 定位旧 handler 替换，避免重复堆积；mouseup 时一次性消费 `startClick`。
- **边界**：`isClient` 守卫 SSR；多 handler 同元素用数组支持；`excludes` 支持数组/单元素两种形态。
- **潜在局限**：`nodeList` 为模块级全局 Map，跨组件实例共享但按 el 隔离，正确；`popperRef` 依赖组件实例上有该字段，属约定。
- **结论**：实现正确、是点击外部关闭的标准实现，无需修改。

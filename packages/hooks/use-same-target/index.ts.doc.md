# `packages/hooks/use-same-target/index.ts` 源码分析报告

## 一、功能逻辑
`useSameTarget` 解决 **「点击是否发生在同一元素上」判定** 问题：它返回 `onClick/onMousedown/onMouseup` 三个处理器，当且仅当 `mousedown` 与 `mouseup` 的 `e.target === e.currentTarget`（即同为目标元素，而非其子元素）时，才在 `click` 时触发 `handleClick`。

- **上下游**：依赖 `@element-plus/utils` 的 `NOOP`；被需要「只在点击自身（非内部子元素）时响应」的组件（如 Popper 的 reference、某些容器点击）使用。
- **设计意图**：区分「点在我身上」与「点在我的孩子身上」，源自 javascript.info 的鼠标事件顺序说明。

## 二、技术架构与实现
- `mousedown → onMousedown`：`mousedownTarget = e.target === e.currentTarget`。
- `mouseup → onMouseup`：`mouseupTarget = e.target === e.currentTarget`。
- `click → onClick`：仅当 `mousedownTarget && mouseupTarget` 为真才 `handleClick`，随后重置两者为 `false`（click 后重置，符合事件顺序 mousedown→mouseup→click）。
- 无 `handleClick` 时直接返回三个 `NOOP`，避免空调用。

## 三、逻辑评估
- **正确性**：事件顺序与标志位重置逻辑正确；可选链守卫到位。
- **边界**：无 handler 时安全返回 NOOP；跨元素按下/抬起不会误触发。
- **结论**：实现正确、巧用鼠标事件顺序，无需修改。

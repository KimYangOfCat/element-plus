# `packages/hooks/use-draggable/index.ts` 源码分析报告

## 一、功能逻辑
`useDraggable` 实现 **元素拖拽（拖动定位）**：通过 `dragRef`（拖拽手柄，如对话框标题栏）的 `mousedown` 启动拖拽，监听 `mousemove` 计算位移并 `translate` 到 `targetRef`（被拖拽元素），支持边界约束（`overflow` 为 false 时限制在视口内）、`isDragging` 状态、`resetPosition`/`updatePosition` 控制。

- **上下游**：依赖 `vue`（`onBeforeUnmount`/`onMounted`/`ref`/`watchEffect`）、`@element-plus/utils`（`addUnit`）、`lodash-unified`（`clamp`）；被 Dialog、Drawer 等可拖拽组件使用。
- **设计模式**：指针事件驱动的拖拽控制器。

## 二、技术架构与实现
- `transform = { offsetX, offsetY }`：累计位移（非响应式，避免无谓重渲染，仅在 `adjustPosition` 写 `style.transform`）。
- `onMousedown`：记录 `downX/downY`；注册 `mousemove`（计算 `moveX=offsetX+dx, moveY=offsetY+dy` → `adjustPosition`）与 `mouseup`（置 `isDragging=false` 并注销监听）。
- `adjustPosition(moveX, moveY)`：基于 `targetRect` 与视口计算 `minLeft/maxLeft/minTop/maxTop`；若 `!overflow` 用 `clamp` 约束；写 `target.style.transform = translate(addUnit(moveX), addUnit(moveY))`。
- `onDraggable/offDraggable`：`watchEffect` 依据 `draggable` 增减 `mousedown` 监听与 `window resize` 监听（`updatePosition` 重算边界）。
- `onBeforeUnmount(offDraggable)`：组件销毁清理。

## 三、逻辑评估
- **正确性**：位移累加（`offsetX + dx`）、边界 clamp、事件注册/注销配对均正确；`isDragging` 反映拖拽态。
- **边界**：`addUnit` 保证单位；`overflow` 为真时不做约束（允许拖出视口）；resize 时重算避免越界。
- **潜在局限**：`clamp` 的 `maxTop` 计算对 `targetHeight >= clientHeight` 取 0 偏移，逻辑合理；`transform` 非响应式，若外部需读位移需额外暴露（当前仅内部用）。
- **结论**：实现正确、是拖拽定位的可靠实现，无需修改。

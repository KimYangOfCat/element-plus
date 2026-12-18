# `packages/hooks/use-modal/index.ts` 源码分析报告

## 一、功能逻辑
`useModal` 实现 **模态实例栈（modal stack）与 Esc 关闭调度**：维护模块级 `modalStack`，组件 `visibleRef` 变真时压栈、变假时出栈；同时模块级挂一个 `keydown` 监听 `closeModal`，命中 Esc 时 `stopPropagation` 并关闭「栈顶」模态（后进先关），实现多模态层叠时只关最上层。

- **上下游**：依赖 `vue`（watch）、`@vueuse/core`（`isClient`/`useEventListener`）、`@element-plus/constants`（`EVENT_CODE`）、`@element-plus/utils`（`getEventCode`）；被 Dialog、Drawer 等模态组件使用。
- **设计模式**：全局模态栈 + 栈顶优先关闭。

## 二、技术架构与实现
- `modalStack: ModalInstance[]`：存放 `{ handleClose }`。
- `closeModal(e)`：`getEventCode(e)===esc` 时 `stopPropagation`（阻止下层模态同时响应）+ 取 `modalStack[length-1]` 调其 `handleClose`。
- `useModal(instance, visibleRef)`：`watch(visibleRef)` 变化做 `push`/`splice(indexOf)`。
- 模块级 `if (isClient) useEventListener(document,'keydown',closeModal)`：全局仅挂一次。

## 三、逻辑评估
- **正确性**：栈顶优先、stopPropagation 防穿透，逻辑正确；`indexOf` 出栈安全。
- **边界**：`isClient` 守卫 SSR；空栈直接返回。
- **潜在局限**：与 `useEscapeKeydown` 并存时，Esc 可能既关模态又触发其他 handler，但 `stopPropagation` 仅阻止同元素冒泡链，跨栈 handler 仍各自运行——属协作设计，需组件层协调。
- **结论**：实现正确、健壮，是模态栈的核心，无需修改。

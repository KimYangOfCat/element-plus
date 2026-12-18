# `packages/hooks/use-escape-keydown/index.ts` 源码分析报告

## 一、功能逻辑
`useEscapeKeydown` 提供 **全局 Esc 键统一调度**：维护模块级 `registeredEscapeHandlers` 数组（所有打开的弹层共享），仅在首个处理器注册时挂一个 `document` 级 `keydown` 监听（`cachedHandler`），命中 `EVENT_CODE.esc` 时遍历调用所有已注册 handler；组件卸载时移除自身。

- **上下游**：依赖 `vue`（onMounted/onBeforeUnmount）、`@element-plus/utils`（`getEventCode`/`isClient`）、`@element-plus/constants`（`EVENT_CODE`）；被 Dialog、Drawer、Dropdown 等所有需 Esc 关闭的组件使用。
- **设计模式**：模块级单例调度器（类似事件总线），聚合多实例的 Esc 处理。

## 二、技术架构与实现
- `cachedHandler`：取 `getEventCode(e)`，若为 `esc` 则遍历 `registeredEscapeHandlers`。
- `useEscapeKeydown(handler)`：`onMounted` 时若数组为空则挂监听并 `push` 自身；`onBeforeUnmount` 时 `filter` 移除自身，数组空则摘监听。

## 三、逻辑评估
- **正确性**：注册/卸载配对精确；首个注册挂监听、末个卸载摘监听，避免泄漏。
- **边界**：`isClient` 守卫 SSR；多实例共存时全部收到 Esc（由各自决定是否响应），符合「谁打开谁响应」的协作预期。
- **结论**：实现正确、是全局 Esc 调度的可靠中枢，无需修改。

# `packages/hooks/use-teleport/index.ts` 源码分析报告

## 一、功能逻辑
`useTeleport` 封装 **Teleport 到全局节点的显示/隐藏与渲染**：管理一个「全局挂载的 DOM 节点」，并提供 `showTeleport/hideTeleport`（控制节点创建/销毁与可见标志）、`renderTeleport`（根据 `appendToBody` 决定是直接渲染内容还是用 `Teleport` 到该节点）、`isTeleportVisible` 标志。

- **上下游**：依赖 `vue`（Teleport/h/onUnmounted/ref）、`@element-plus/utils`（`NOOP`/`createGlobalNode`/`isClient`/`removeGlobalNode`）；被 Popper、Tooltip、Select 等 `teleport` 类弹层使用。
- **设计模式**：全局节点生命周期管理 + 条件 Teleport 渲染。

## 二、技术架构与实现
- 非客户端：直接返回全 NOOP 的安全桩，保证 SSR 不报错。
- `showTeleport`：置 `isTeleportVisible=true`；若 `$el` 已存在则提前返回（支持延时显示策略，内容可进入），否则 `createGlobalNode()` 建节点。
- `hideTeleport`：置 false 并 `removeGlobalNode` + 置 `$el=null`。
- `renderTeleport`：`appendToBody!=true` → 直接 `contentRenderer()`（就地渲染）；否则 `isTeleportVisible` 时 `[h(Teleport,{to:$el}, contentRenderer())]`，否则 `undefined`。
- `onUnmounted(hideTeleport)`：组件销毁时清理节点。

## 三、逻辑评估
- **正确性**：节点创建/销毁配对、unmounted 清理到位；延迟显示（先 show 建节点、内容后进入）设计合理。
- **边界**：`isClient` 守卫；`$el` 复用逻辑防止重复创建。
- **结论**：实现正确、是 teleport 弹层的标准封装，无需修改。

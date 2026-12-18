# `packages/hooks/use-ordered-children/index.ts` 源码分析报告

## 一、功能逻辑
`useOrderedChildren` 解决 **「父组件需要按 DOM 实际顺序维护子组件列表」** 的问题（如 Tabs、Steps、Menu 需根据子项渲染顺序高亮/联动）。它通过 `addChild`/`removeChild` 收集子组件实例到以 `uid` 为键的 map，并提供 `ChildrenSorter` 组件，在每次渲染/子节点 DOM 移动时按真实 DOM 顺序重排出 `orderedChildren`。

- **上下游**：依赖 `vue`（`defineComponent`/`h`/`isVNode`/`onMounted`/`shallowRef`/`triggerRef`）、`@element-plus/utils`（`flattedChildren`）；被 Tabs、Steps、RadioGroup 等需要有序子项管理的组件使用。
- **设计模式**：子组件自注册 + DOM 顺序重排 + 隔离渲染器。

## 二、技术架构与实现
- `getOrderedChildren(vm, childComponentName, children)`：用 `flattedChildren(vm.subTree)` 拍平，过滤出 `type.name === childComponentName && 有 component` 的 VNode，按 `uid` 从 `children` map 取回实例。
- `addChild(child)`：`children[uid]=child` + `triggerRef`；`onMounted` 时把子节点登记到 `parentNode` 的 `nodesMap`，并 **重写 `parentNode.insertBefore`**——当移动的是已登记子节点时 `triggerRef(children)` 触发重排（应对虚拟列表/DOM 移动导致顺序变化）。
- `removeChild(child)`：删 map 项 + 从 `nodesMap` 移除登记节点。
- `sortChildren()`：调用 `getOrderedChildren` 更新 `orderedChildren`。
- `ChildrenSorter`：一个会在渲染时 `sortChildren()` 的组件，并用 `IsolatedRenderer`（`h(IsolatedRenderer, { render: slots.default })`）隔离依赖收集，避免 `sortChildren` 的 effect 误追踪 slot 内容，造成无限更新。

## 三、逻辑评估
- **正确性**：`insertBefore` 重写 + `triggerRef` 思路是处理「DOM 顺序≠声明顺序」的成熟手段；`IsolatedRenderer` 隔离渲染避免响应性陷阱。
- **边界**：`nodesMap` 用 `WeakMap<ParentNode, Node[]>` 防止父节点内存泄漏；`triggerRef` 显式触发 shallowRef 更新。
- **潜在局限**：`insertBefore` 重写仅在 `onMounted` 后生效，若子项在挂载前移动不适用（极少见）；`ChildrenSorter` 强制渲染一次以排序，有轻微开销。
- **结论**：实现正确、设计精巧，是有序子项管理的可靠方案，无需修改。

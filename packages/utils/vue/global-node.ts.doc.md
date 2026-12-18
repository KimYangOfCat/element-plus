# `packages/utils/vue/global-node.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/global-node.ts` 管理 **全局挂载节点（global node）**，为 `Teleport`/`appendTo` 类组件（Message、Notification、Tooltip、Popper 等）提供统一的「脱离当前 DOM 树、挂到 body（或指定容器）」的能力，并支持运行时切换挂载目标。

- **核心导出**：`createGlobalNode(id?)`、`removeGlobalNode(el)`、`changeGlobalNodesTarget(el)`
- **上下游关系**：
  - 依赖：`isClient`（来自 `../browser`，SSR 安全）。
  - 被 `Message`、`Notification`、`Loading`、`Popper` 等需要 `teleport` 到全局容器的组件调用。

## 二、技术架构与实现设计

### 1. 模块级状态
```ts
const globalNodes: HTMLElement[] = []          // 所有已创建全局节点的注册表
let target: HTMLElement | undefined = !isClient ? undefined : document.body  // 默认挂到 body
```
- `target` 在 SSR（非客户端）时为 `undefined`，保证服务端不触碰 `document`。

### 2. `createGlobalNode(id?)`
- `document.createElement('div')`，可选写 `id`；若 `target` 存在则 `appendChild` 并登记到 `globalNodes`。返回该 `div` 供组件 `Teleport` 使用。

### 3. `removeGlobalNode(el)`
- 从 `globalNodes` 移除登记并 `el.remove()` 从 DOM 卸载。

### 4. `changeGlobalNodesTarget(el)`
- 切换挂载目标：若 `el === target` 直接返回；否则更新 `target` 并把所有已注册 `globalNodes` 迁移到新 `target`（`el.contains(target)` 守卫避免把容器挂到自身内部）。

### 关键设计点
- **集中注册表**：`globalNodes` 数组让 `changeGlobalNodesTarget` 能批量迁移，支持「整站切换挂载根」（如微前端场景下挂到指定沙箱）。
- **幂等切换**：`el === target` 提前返回，避免重复迁移。

## 三、逻辑严密性评估

- **SSR 安全**：`target` 初始化守卫、`createGlobalNode` 的 `if (target)` 守卫均避免 `document` 访问。
- **边界处理**：`removeGlobalNode` 用 `indexOf` 定位后 `splice`，即使重复移除也安全（第二次 `indexOf` 为 -1，`splice(-1,1)` 会误删末尾元素——属轻微隐患）。
- **潜在缺陷**：`removeGlobalNode` 未校验 `indexOf(el) !== -1` 即 `splice`，对已移除节点会误删 `globalNodes` 末位元素，导致注册表错位。建议先判 `idx >= 0` 再 `splice`。
- **结论**：整体实现正确、设计合理；仅 `removeGlobalNode` 的重复移除存在注册表错位风险，建议增加索引校验。

# `anchor-link` 组件源码分析报告

## 一、功能逻辑
`anchor-link`（锚点项）是 `anchor` 的子项，渲染为可点击链接 `<a>`，向父级 `anchor` 注册自身目标元素，并随 `currentAnchor` 高亮；支持 `sub-link` 嵌套展示。

- **对外 API**：props（`title`、`href`）；事件由父组件统一处理（点击经 `inject` 的 `handleClick` 冒泡到 `anchor` 的 `click` emit）。
- **关键交互**：点击 → `contextHandleClick(e, href)` → 父组件 `emit('click')` 并平滑滚动；`href` 变化时 `removeLink` 旧值、`addLink` 新值。
- **上下游依赖**：
  - 上游：`anchor` 通过 `provide(anchorKey)` 下发 `ns`/`direction`/`currentAnchor`/`addLink`/`removeLink`/`handleClick`；本组件通过 `inject(anchorKey)!` 消费。
  - 下游：作为 `anchor` 的插槽内容使用，无独立子组件。
- **说明**：本组件源码实际位于 `packages/components/anchor/src/anchor-link.ts` 与 `anchor-link.vue`（与 `anchor` 同仓同目录），`packages/components/anchor-link/` 仅含 `style` 入口（见下文清单）。

## 二、技术架构与实现设计
- `src/anchor-link.ts`：定义 `AnchorLinkProps` 接口（`title`、`href`，均可选）+ 废弃 `anchorLinkProps`（`buildProps`）。
- `src/anchor-link.vue`：
  - 结构：根 `div`（`ns.e('item')`）→ `<a>`（`ns.e('link')` + `is('active', currentAnchor===href)`，`href` 绑定，`@click=handleClick`）展示 `title` 或默认插槽 → 可选 `sub-link` 插槽（仅垂直方向渲染，`ns.e('list')`）。
  - `inject(anchorKey)!` 解构父级 API；`cls` computed 依据 `currentAnchor` 计算 `active` 修饰。
  - `handleClick(e)`：转发 `contextHandleClick(e, props.href)`，由父级统一执行滚动与 emit。
  - 生命周期注册：`onMounted` 若 `href` 存在则 `addLink({ href, el: linkRef })`；`onBeforeUnmount` `removeLink(href)`；`watch(()=>props.href,...)` 在 href 变更时先删旧再加新（均包 `nextTick` 保证 DOM 就绪）。
- `style/css.ts`、`style/index.ts`：分别引入 `base` 样式与 `el-anchor-link.css`/`src/anchor-link.scss`。

## 三、逻辑严密性评估
- **正确性**：`addLink/removeLink` 在挂载、卸载、href 变更三处均成对维护 `links` 注册表，避免悬挂引用；`active` 高亮完全由父级 `currentAnchor` 驱动，单一数据源。
- **边界处理**：`inject(anchorKey)!` 使用非空断言，要求 `anchor-link` 必须置于 `anchor` 内（与组件设计一致，单独使用会运行时报错——属合理约束）；`sub-link` 仅在 `direction==='vertical'` 渲染，符合水平锚点不嵌套的语义。
- **潜在问题**：
  1. `linkRef.value!` 在 `addLink` 时以非空断言取值，`onMounted` 后 DOM 必然存在，安全；但 `watch(href)` 内的 `nextTick` 回调中 `linkRef.value` 可能已被卸载（极端情况下 `onBeforeUnmount` 先触发移除），此时 `addLink` 用的是旧 el，理论上有极小竞态——实践中 href 变更与卸载不会同时发生，风险极低。
  2. 多个 `anchor-link` 同 `href` 时父级 `links` 键覆盖问题同 `anchor` 评估。
- **结论**：实现简洁、与父组件协作清晰，逻辑严密，无需修改。

## 附：分析文件清单
- packages/components/anchor/src/anchor-link.ts
- packages/components/anchor/src/anchor-link.vue
- packages/components/anchor-link/style/css.ts
- packages/components/anchor-link/style/index.ts

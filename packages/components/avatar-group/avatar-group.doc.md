# `avatar-group` 组件源码分析报告

## 一、功能逻辑
`avatar-group`（头像组）将多个 `avatar` 聚合展示，支持统一 `size`/`shape`，并可折叠超额头像为"+N"并（可选）以 tooltip 展示被隐藏的头像。

- **对外 API**：props（`size`、`shape`、`collapseAvatars`、`collapseAvatarsTooltip`、`maxCollapseAvatars` 默认 1、`effect`、`placement`、`popperClass`、`popperStyle`、`collapseClass`、`collapseStyle`）。
- **关键交互**：当开启 `collapseAvatars` 且子头像数 > `maxCollapseAvatars` 时，仅渲染前 N 个，尾部追加一个 `ElTooltip` 包裹的折叠 `ElAvatar`（显示 `+隐藏数`）； tooltip 启用时悬浮展示所有隐藏头像的克隆节点。
- **上下游依赖**：
  - 上游：`@element-plus/components/tooltip`（`ElTooltip`）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/utils`（`flattedChildren`）；`avatar.vue` 通过 `inject(avatarGroupContextKey)` 读取本组件 `provide` 的 `size`/`shape`。
  - 下游：包裹 `ElAvatar` 使用；源码位于 `packages/components/avatar/src/avatar-group.tsx` 与 `avatar-group-props.ts`（与 `avatar` 同仓），`packages/components/avatar-group/` 仅含 `style` 入口。

## 二、技术架构与实现设计
- `src/avatar-group-props.ts`：定义 `avatarGroupProps`（`buildProps`；`placement` 取 `@popperjs/core` 的 `placements`，`effect` 取 popper effect；折叠相关布尔/数字项），并导出 `AvatarGroupProps`/`Public` 类型。
- `src/avatar-group.tsx`（核心，`defineComponent` + JSX）：
  - `setup`：`provide(avatarGroupContextKey, reactive({ size: toRef(props,'size'), shape: toRef(props,'shape') }))`，使子 `avatar` 响应式继承。
  - 渲染函数：先 `flattedChildren(slots.default?.() ?? [])` 取得扁平子节点（兼容嵌套/片段）；当 `collapseAvatars && avatars.length > maxCollapseAvatars` 时 `slice(0, max)` 可见 + `slice(max)` 隐藏。
  - 折叠头像：`visibleAvatars.push(<ElTooltip ... disabled={!collapseAvatarsTooltip}>` 默认插槽渲染一个 `ElAvatar`（`+{hiddenAvatars.length}`），`content` 插槽 `map` 隐藏节点并 `cloneVNode(node, { key })` 后展示。
  - 返回 `<div class={ns.b()}>{visibleAvatars}</div>`。
- `style/css.ts` / `style/index.ts`：引入 `base`、`el-avatar-group.css`/`scss` 与 `tooltip/style`。

## 三、逻辑严密性评估
- **正确性**：`flattedChildren` 保证任意嵌套子节点都能被统计与切片；`reactive + toRef` 提供响应式上下文，子头像尺寸/形状随 group 变化；`cloneVNode` 为隐藏节点补 `key` 避免 Vue 复用告警。
- **边界处理**：`maxCollapseAvatars` 默认 1、且需 `collapseAvatars` 为真才折叠；`collapseAvatarsTooltip` 为假时 tooltip `disabled`，折叠头像仅为静态 `+N`；空默认插槽返回空数组不报错。
- **潜在问题**：
  1. 折叠头像内部再嵌套 `ElAvatar`，若该 `ElAvatar` 未传 `size`/`shape` 会再次 `inject` group 上下文（来自同一 provide）而继承，行为一致、无递归风险（仅单层）。
  2. `cloneVNode` 克隆隐藏节点用于 tooltip 展示，原节点仍保留在 `hiddenAvatars` 中（虽然未渲染，因 `slice` 已排除），不会重复上树，安全。
  3. `props.size`/`shape` 传给折叠 `ElAvatar` 为具体值（非响应式 ref），当 group props 变化时折叠头像不会自动更新——属轻微一致性缺口（实际 group 的 `provide` reactive 仅作用于被 `inject` 的子节点，折叠头像显式传值是普通 prop，若 group `size` 变化此处需重渲染，因 `setup` 渲染函数依赖 `props` 会触发，故实际会更新；可接受）。
- **结论**：实现合理、协作清晰，逻辑严密，无需修改。

## 附：分析文件清单
- packages/components/avatar/src/avatar-group.tsx
- packages/components/avatar/src/avatar-group-props.ts
- packages/components/avatar/src/constants.ts
- packages/components/avatar/src/instance.ts
- packages/components/avatar-group/style/css.ts
- packages/components/avatar-group/style/index.ts

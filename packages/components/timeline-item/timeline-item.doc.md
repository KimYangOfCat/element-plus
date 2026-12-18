# `<TimelineItem>` 组件源码分析报告

## 一、功能逻辑
`ElTimelineItem` 是 `ElTimeline` 的子项组件，渲染单条时间线记录：左侧节点（圆点/图标/自定义 dot 插槽）、连接尾线（tail）、右侧时间戳与内容。它通过 `inject` 读取父级 `ElTimeline` 的 `mode`，以配合实现左右交替等布局。

- **对外 API**：
  - Props（`timelineItemProps` / `TimelineItemProps`）：`timestamp`、`hideTimestamp`、`center`（垂直居中）、`placement`（'top' | 'bottom' 时间戳位置，默认 'bottom'）、`type`（节点配色）、`color`（节点背景色）、`size`（'normal' | 'large'）、`icon`（图标组件）、`hollow`（空心节点）。
  - 插槽：`default`（内容）、`dot`（自定义节点）。
- **上下游调用关系**：
  - 依赖：父级 `ElTimeline` 通过 `TIMELINE_INJECTION_KEY` 提供 `TimelineProvider`（取 `props.mode`）；`ElIcon`（icon 组件）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/utils`（`buildProps`/`iconPropType`）。
  - 被使用：作为 `ElTimeline` 的子组件，由 `timeline/index.ts` 以 `withInstall(..., { TimelineItem })` 与 `withNoopInstall` 双重导出；组件库内无第三方复用。
- **关键交互**：`placement` 控制时间戳位于内容上方/下方；`$slots.dot` 存在时渲染自定义节点并隐藏默认节点；`color` 直接作为节点背景内联样式。

## 二、技术架构与实现设计
- `src/timeline-item.ts`：定义 `TimelineItemProps` 类型接口与 `timelineItemProps`（`buildProps` 运行时版，标注 `@deprecated` 3.0.0 移除）。注意运行时版 `type` 的 `values` 未含 `''`（而类型版允许 `''`），存在细微不一致。
- `src/timeline-item.vue`：核心渲染。
  - 模板结构：`<li>` 内含 `tail`（尾线 div）、默认节点 `node`（含 `backgroundColor: color` 内联样式 + 可选 `el-icon`）或 `dot` 插槽、`wrapper`（时间戳 + `content` 插槽）。时间戳按 `placement` 上/下渲染，受 `hideTimestamp` 控制。
  - `defaultNodeKls`：组合 `node` 元素类、`em('node', size)`、`em('node', type)`、`is('hollow')`，由 CSS 决定形状/配色。
  - `timelineItemKls`：组合 `b()`、`e('center')`（受 `center` prop）、`is(timelineProps.mode)`（来自 inject 的父级 mode）。
  - `inject(TIMELINE_INJECTION_KEY)!`：非空断言取父级 provider。

## 三、逻辑严密性评估
- **正确性**：节点/尾线/时间戳/内容的结构与条件渲染逻辑正确；`color` 内联覆盖、图标与 `hollow` 互斥处理合理。
- **边界处理**：`hideTimestamp` 与 `placement` 组合能正确隐藏或定位时间戳；`$slots.dot` 判断避免默认节点与自定义节点同时出现。
- **潜在问题**：
  - `inject(...)!` 使用非空断言：当 `ElTimelineItem` 脱离 `ElTimeline` 单独使用时，注入值为 `undefined`，访问 `timelineProps.mode` 会抛 `Cannot read properties of undefined`，应改用 `inject(key, defaultValue)` 提供安全默认（`mode: 'start'`）。
  - `defaultNodeKls` 中 `ns.em('node', props.size || '')` 与 `ns.em('node', props.type || '')`：当 `size`/`type` 为空字符串时仍生成形如 `el-timeline-item__node--` 的空修饰类，属无害冗余。
  - 运行时 `timelineItemProps.type.values` 缺少 `''`，与类型版 `TimelineItemProps.type` 允许 `''` 不一致，可能导致插件/校验层面告警差异。
  - `inject` 获取的是父级整个 `slots`，但子项实际并未消费父级 `slots`（仅用 `props.mode`），provider 暴露 `slots` 属于冗余传递，可简化为仅提供 `props`。
- **结论**：作为展示型子组件实现正确、样式驱动清晰；主要风险是 `inject` 非空断言导致的独立使用崩溃，建议补默认值；其余为轻微不一致/冗余，无需紧急修复。

## 附：分析文件清单
- packages/components/timeline/src/timeline-item.ts
- packages/components/timeline/src/timeline-item.vue
- （注：`TimelineItem` 与 `Timeline` 同处 `packages/components/timeline/` 包，相关文件已并入 `timeline.doc.md` 的清单；本组件无独立 src 目录，其安装入口见 `packages/components/timeline/index.ts`）

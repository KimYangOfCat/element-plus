# `<Timeline>` 组件源码分析报告

## 一、功能逻辑
`ElTimeline` 是时间轴容器组件，负责纵向排列一组 `ElTimelineItem`，并提供整体布局模式（`mode`）与正逆序（`reverse`）控制。它通过 `provide` 把自身 `props`/`slots` 下发给每个 `TimelineItem`，使子项能感知父级的 `mode`（用于左右交替布局）。

- **对外 API**：
  - Props（`timelineProps` / `TimelineProps`）：`mode`（'start' | 'alternate' | 'alternate-reverse' | 'end'，默认 'start'）、`reverse`（是否倒序）。
  - 子组件：通过 `withInstall(Timeline, { TimelineItem })` 把 `ElTimelineItem` 作为静态属性挂载，同时单独以 `withNoopInstall` 导出 `ElTimelineItem`。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`）、`@element-plus/utils`（`withInstall`/`withNoopInstall`/`buildProps`/`flattedChildren`）、自身 `tokens`（`TIMELINE_INJECTION_KEY`、`TimelineProvider`）。子组件 `TimelineItem` 注入该 key。
  - 被使用：仅 `packages/components/index.ts` 与 `element-plus/component.ts` 统一导出，组件库内无其他组件复用，为终端用户级组件。
- **关键交互**：`reverse` 直接对扁平化后的子节点数组 `reverse()`；`mode` 通过 `is(mode)` class 与子项共享，由 CSS 控制节点/内容左右分布。

## 二、技术架构与实现设计
- `index.ts`：注册 `ElTimeline` 并挂载 `TimelineItem` 子组件（父子同包安装模式），导出全部类型与 token。
- `src/tokens.ts`：定义 `TimelineProvider`（含 `props`、`slots`）与注入 key（字符串 `'timeline'`）。
- `src/timeline.ts`：用 `defineComponent` 实现，`setup` 中 `provide(TIMELINE_INJECTION_KEY, { props, slots })`；`timelineKls` 组合 `b()` 与 `is(mode)`；渲染函数用 `flattedChildren(slots.default())` 拍平具名/嵌套节点，再以 `h('ul', ...)` 包成列表，`reverse` 时反转顺序。
- `src/timeline-item.ts` / `timeline-item.vue`：见 `timeline-item.doc.md`（同包内的子组件报告）。
- `style/*`：挂载 `el-timeline` 样式。

## 三、逻辑严密性评估
- **正确性**：`flattedChildren` 拍平 vnode 后渲染 `<ul>` + `<li>` 结构语义正确；`provide`/`inject` 单向数据流合理。
- **边界处理**：
  - `slots.default?.() ?? []` 对无子节点做了空值兜底，避免 `flattedChildren` 接收 undefined。
  - `reverse` 在渲染函数内对 `children` 调用 `reverse()`，每次渲染都基于原始数组副本（`flattedChildren` 返回新数组），不会累积反转，行为确定。
- **潜在问题**：
  - 注入 key 使用裸字符串 `'timeline'` 而非 `Symbol` 或 `InjectionKey`，存在跨包/跨层级命名冲突风险；`timeline-item.vue` 中 `inject(...)!` 使用非空断言，若 `<ElTimelineItem>` 脱离 `<ElTimeline>` 独立使用会运行时报错（但 `mode` 此时取 `undefined`，仅影响布局 class）。
  - `mode` 的 `alternate` 系列布局完全依赖 CSS（`.el-timeline-item.is-alternate` 等），若 `provide` 失败则子项拿到 `undefined.mode`，class 退化为 `is(undefined)`，样式缺失——属强耦合但可接受。
  - 渲染函数未对子节点类型做校验，`flattedChildren` 会把非 `TimelineItem` 的节点也一并渲染进 `<ul>`，可能破坏结构（依赖用户规范使用）。
- **结论**：实现简洁正确，作为纯展示容器足够稳健；主要风险在于裸字符串注入 key 与 `inject` 非空断言，建议改用 `InjectionKey<Symbol>` 以彻底规避冲突。

## 附：分析文件清单
- packages/components/timeline/index.ts
- packages/components/timeline/src/timeline.ts
- packages/components/timeline/src/timeline-item.ts
- packages/components/timeline/src/timeline-item.vue
- packages/components/timeline/src/tokens.ts
- packages/components/timeline/style/css.ts
- packages/components/timeline/style/index.ts

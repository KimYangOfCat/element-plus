# `skeleton` 组件源码分析报告

## 一、功能逻辑
`ElSkeleton` 是**骨架屏加载占位组件**：在内容加载完成前展示占位骨架（可动画），加载完成后切换为真实内容。它既可整体包裹业务内容（用默认插槽承载真实 DOM、用 `#template` 插槽定义占位骨架），也可通过 `count` 直接生成多份默认占位段落。其附属组件 `ElSkeletonItem`（`ElSkeleton.SkeletonItem`）渲染单个占位形状。

- **对外 API**（`SkeletonProps`，见 `skeleton.ts`）：
  - `animated?: boolean`：是否开启动画
  - `count?: number`（默认 `1`）：渲染几份占位
  - `rows?: number`（默认 `3`）：未提供 `#template` 时的段落行数
  - `loading?: boolean`（默认 `true`）：是否处于加载态
  - `throttle?: ThrottleType`：加载态切换的节流/延迟（毫秒或 `{ leading, trailing }`）
  - 附属 `ElSkeletonItem` 的 `variant`（见 `skeleton-item.ts`，默认 `text`，枚举 9 种形状）
  - 暴露 `uiLoading`（当前实际展示的加载态，经节流后）
- **依赖**：
  - `@element-plus/utils`：`buildProps`、`definePropType`、`ExtractPublicPropTypes`
  - `@element-plus/hooks`：`useNamespace`、`useThrottleRender`、`ThrottleType`
  - `@element-plus/icons-vue`：`PictureFilled`（`image` 变体占位图标）
  - Vue：`toRef`
- **被哪些组件使用**：仓库内 `packages/components` 下无其它组件直接引用 `skeleton`/`skeleton-item`（属公共叶子组件）；`skeleton/style` 会引入 `skeleton-item/style` 的样式承接模块。

## 二、技术架构与实现设计
- `index.ts`：`withInstall(Skeleton, { SkeletonItem })` 将 `ElSkeletonItem` 作为 `ElSkeleton` 的静态属性挂载，同时 `withNoopInstall(SkeletonItem)` 让其可独立注册；重导出 `skeleton` 与 `skeleton-item`。
- `src/skeleton.ts`：`SkeletonProps` 接口 + 废弃 `skeletonProps`；`throttle` 类型来自 `ThrottleType`。
- `src/skeleton-item.ts`：`SkeletonItemProps`（`variant` 枚举）+ 废弃 `skeletonItemProps`。
- `src/skeleton.vue`（`setup`）：
  - `uiLoading = useThrottleRender(toRef(props,'loading'), props.throttle)`：将 `loading` 经过节流/延迟后再决定展示骨架还是真实内容，避免闪烁。
  - `v-if="uiLoading"`：展示骨架容器 `el-skeleton`（可加 `is-animated`），`v-for="i in count"` 循环，每轮渲染 `#template` 插槽（缺省时渲染 1 个 `el-skeleton-item variant="p"` 的"首段" + `rows` 个段落占位，并对末段加 `is-last`）。
  - `v-else`：渲染真实内容的默认插槽。
  - `defineExpose({ uiLoading })` 暴露内部状态。
- `src/skeleton-item.vue`（`setup`）：渲染 `<div class="el-skeleton__item el-skeleton__<variant>">`，`variant==='image'` 时内嵌 `PictureFilled`。
- `style/*`：base + `el-skeleton`（含 `skeleton-item` 样式承接）；`skeleton-item` 实际样式来自其承接目录。

设计模式：**节流渲染（useThrottleRender）** 防闪烁、**条件插槽切换**（loading 骨架 vs 真实内容）、**附属组件挂载**。

## 三、逻辑严密性评估
- **正确性**：`loading` 经 `useThrottleRender` 节流，配合 `count`/`rows` 生成占位，逻辑正确；`uiLoading` 暴露让外部可感知真实展示态。
- **边界处理**：
  - `count` 控制循环份数；`rows` 控制默认段落数，`rows>1` 时末段加 `is-last`（用于样式差异）。
  - `variant` 默认 `text`，非法值由 `ns.e(variant)` 生成对应类、样式表兜底。
  - 未提供 `#template` 时有内置默认占位，保证可用。
- **潜在问题 / 观察**：
  - 默认模板中 `<slot :key="i" name="template">` 与外层 `v-for :key="i"` 同时存在 `key`，`key` 加在 `<slot>` 上是非典型用法（slot 不是真实节点，key 实际无效），但不会引发错误，可忽略或清理。
  - 骨架容器上 `v-bind="$attrs"` 把未声明属性透传，但 `skeleton.vue` 未 `inheritAttrs:false`，默认会同时透传到根 `<div>`；与显式 `v-bind` 可能重复，但 Vue 会合并，风险低。
  - `uiLoading` 依赖 `useThrottleRender` 的定时器/raf 实现，组件卸载时的清理由该 hook 负责，需确认其 `onBeforeUnmount` 已正确处理（属 hooks 层责任）。
  - `ElSkeletonItem` 实际实现位于本包内，但对外样式入口分散在 `skeleton-item` 承接目录，需保证两者一起引入（见 `skeleton-item.doc.md`）。
- **结论**：骨架屏实现正确、节流防闪烁设计合理，仅存在 `slot` 上冗余 `key`、attrs 透传等轻微瑕疵，整体无需修改。

## 附：分析文件清单
- `packages/components/skeleton/index.ts`
- `packages/components/skeleton/src/skeleton.ts`
- `packages/components/skeleton/src/skeleton.vue`
- `packages/components/skeleton/src/skeleton-item.ts`
- `packages/components/skeleton/src/skeleton-item.vue`
- `packages/components/skeleton/style/css.ts`
- `packages/components/skeleton/style/index.ts`
- （样式承接目录一并参考：`packages/components/skeleton-item/style/css.ts`、`packages/components/skeleton-item/style/index.ts`）

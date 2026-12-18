# `<Text>` 组件源码分析报告

## 一、功能逻辑
`ElText` 是一个纯展示型文本组件，用于渲染不同「类型（type）」「尺寸（size）」的文本，并提供截断（truncated）与多行截断（line-clamp）能力。当内容被截断时，自动把完整文本写入 `title` 属性以实现原生悬浮提示。

- **对外 API**：
  - Props（类型化 `TextProps`，源码见 `src/text.ts`）：`type`（primary/success/info/warning/danger/''）、`size`（ComponentSize）、`truncated`（是否单行截断）、`lineClamp`（最大行数，number/string）、`tag`（渲染标签，默认 `span`）。
  - 暴露实例属性 `isTruncated`（ref<boolean>，当前是否处于截断状态）。
- **上下游调用关系**：
  - 依赖：`@vueuse/core`（`useElementSize` / `useMutationObserver`）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/components/form`（`useFormSize`）、`@element-plus/utils`（`withInstall`、`cAF`、`isUndefined`、`rAF`）。样式依赖 `base` 与 `el-text.css`。
  - 被使用：`tree-node-content.vue`（tree）与 `tree-v2/.../tree-node-content.ts` 通过 `ElText` 渲染节点标签文本；`packages/components/index.ts` 与 `element-plus/component.ts` 统一导出。
- **关键交互**：通过 `useElementSize` 监听元素尺寸变化 + `useMutationObserver` 监听 DOM（class/style/子树/字符）变化，配合 rAF 防抖计算是否产生溢出，从而决定是否给 `title` 赋值及 `is-truncated` class。

## 二、技术架构与实现设计
- `index.ts`：使用 `withInstall` 包裹 `text.vue`，导出 `ElText` 与类型，完成组件注册入口。
- `src/text.ts`：定义 `TextProps` 接口（推荐）并保留 `textProps`（`buildProps` 运行时版，已标记 `@deprecated`，3.0.0 后移除）和 `TextPropsPublic`、`TextInstance`。类型与运行时 props 并存，便于 TS 用户与插件生态兼容。
- `src/text.vue`：核心实现。
  - `textKls` computed：组合 `b()` 基础类、`m(type)`、`m(size)`、`is('truncated')`、`is('line-clamp')`。
  - `bindTitle`：rAF 内读取 `offsetWidth/scrollWidth`（truncated 模式）或 `offsetHeight/scrollHeight`（line-clamp 模式），比较判断是否溢出并设置 `isTruncated`。用 `cAF` 取消上一帧，避免多次重排。
  - 模板：`<component :is="tag">` 动态标签；`title` 优先用 `$attrs.title`，否则在截断时取 `textRef.textContent`；内联 `-webkit-line-clamp` 样式。
  - 监听：`watch([width, height, truncated, lineClamp], bindTitle, { flush:'post' })` 在 DOM 更新后计算；`useMutationObserver` 覆盖 slot 内容/样式动态变化。`onMounted` 初次计算，`onBeforeUnmount` 清理 rAF。
  - `defineExpose({ isTruncated })` 暴露状态。
- `style/css.ts` 与 `style/index.ts`：分别引入编译后 CSS 与 SCSS 源，完成样式挂载。

## 三、逻辑严密性评估
- **正确性**：rAF + MutationObserver + post-watch 的组合能在内容/尺寸变化后准确判定溢出；用 `cAF` 取消挂起帧避免竞态，设计合理。
- **边界处理**：
  - 对 `width/scrollWidth` 均做“真值”判断（`width && scrollWidth && scrollWidth > width`），避免 0 尺寸下的误判。
  - `$attrs.title ?? (…)` 保留用户自定义 title 的优先级，符合直觉。
  - `lineClamp` 为 `undefined` 时 `is('line-clamp')` 为 false，不影响单行截断分支。
- **潜在问题**：
  - MutationObserver 监听 `subtree/childList/characterData` 且未加 `attributeOldValue`，组件内部 slot 频繁变动时会触发较密集的 rAF，虽已用 rAF 合并，但重型场景下仍有性能开销。
  - `title` 在元素尺寸为 0（如 `display:none` 父级、SSR 首帧）时不会设置，属可接受行为，但若 `lineClamp` 行高依赖字体异步加载，`onMounted` 时量算可能早于字体就绪，导致首帧 `isTruncated` 偏差（后续 observer/resize 会修正）。
  - `textProps` 与 `TextProps` 两套定义存在长期维护成本（已标注 deprecate）。
- **结论**：实现正确、轻量、边界处理到位，整体稳健；仅存在高频更新场景下的性能与首帧字体量算两个轻微可优化点，无需修复。

## 附：分析文件清单
- packages/components/text/index.ts
- packages/components/text/src/text.ts
- packages/components/text/src/text.vue
- packages/components/text/style/css.ts
- packages/components/text/style/index.ts

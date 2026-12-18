# `<splitter>` 组件源码分析报告

## 一、功能逻辑
`Splitter`（含内置 `SplitterPanel` 与 `SplitBar`）是面板分割/拖拽布局组件：在容器（horizontal/vertical）内排列多个 `SplitterPanel`，面板间由可拖拽的 `SplitBar` 分隔，支持鼠标与触摸拖拽改变相邻面板尺寸、设置 min/max 约束、`lazy` 延迟提交、`collapsible` 折叠，并通过 `resizeStart`/`resize`/`resizeEnd`/`collapse` 事件对外通知。

- **对外 API**：
  - `<el-splitter>`：`layout`（`horizontal`/`vertical`）、`lazy`；事件 `resize-start`/`resize`/`resize-end`/`collapse`。
  - `<el-splitter-panel>`：`size`、`min`、`max`、`resizable`(默认 true)、`collapsible`(boolean 或 `{start,end}`)；事件 `update:size`；插槽 `start-collapsible`/`end-collapsible`。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`、`useOrderedChildren` 收集子面板并排序）；`@vueuse/core` 的 `useElementSize`（容器尺寸监听）；`@element-plus/utils`（`isPercent`/`isPx`/`parsePx`/`percentToRatio`/`clamp`(lodash)/`throwError`/`isObject`/`buildProps`）；`@element-plus/icons-vue`（`ArrowLeft/Right/Up/Down`）。
  - `index.ts` 通过 `withInstall(Splitter, { SplitPanel })` 与 `withNoopInstall` 同时导出 `ElSplitter` 与 `ElSplitterPanel`；`splitter-panel/` 目录仅保留样式入口（见附），真正的 `SplitterPanel` 实现位于本目录 `src/split-panel.vue`。
  - 作为布局原子组件被业务页面复用；本身无强下游组件依赖。

## 二、技术架构与实现设计
- **状态中枢（依赖注入）**：`splitter.vue` 通过 `provide(splitterRootContextKey, reactive({...}))` 向所有 `SplitterPanel` 注入容器上下文（panels 列表、pxSizes/percentSizes、layout、lazy、movingIndex、containerSize、各类回调、注册/注销方法）。`SplitterPanel` 用 `inject` 取回并 `throwError` 强约束其必须被 `<el-splitter>` 包裹。
- **子面板登记（useOrderedChildren）**：`splitter.vue` 用 `useOrderedChildren(getCurrentInstance(), 'ElSplitterPanel')` 按 DOM 顺序收集面板实例，并渲染 `<panels-sorter />` 在子面板动态变动时重排 DOM，保证逻辑顺序与视觉顺序一致。
- **尺寸计算（useSize）**：核心是把每个面板的 `size`（支持 `px`/`百分比`/`数字`）归一化为「占比数组」`percentSizes`，使其总和=1：
  - 遍历面板，将 `size` 解析为 ratio（px 与 number 除以 `containerSize`）；未设置的计入 `emptyCount`。
  - 若 `totalPtg > 1` 或没有空项，则按 `1/totalPtg` 整体缩放；否则把剩余 `(1-totalPtg)/emptyCount` 平均分配给空项。
  - `pxSizes = percentSizes.map(ptg => ptg * containerSize)`，实现「按比例自适应容器宽高」。
- **拖拽算法（useResize，最核心）**：
  - `onMoveStart`：缓存当前 `pxSizes` 为 `cachePxSizes`，重置 `lazyOffset` 与 `movingIndex` 为 `{index, confirmed:false}`。
  - `onMoving(index, offset)`：
    1. **确认拖拽索引**：当 `offset<0` 而当前面板已为 0 时，向左回溯找到最近一个 `cachePxSizes[i]>0` 的面板作为实际可拖拽索引（`confirmedIndex`），避免在被折叠的空面板上无效拖拽。
    2. **约束求解**：以 `mergedIndex` 与 `mergedIndex+1` 两个相邻面板为单位，取各自的 min/max（px/百分比/数字经 `getLimitSize` 换算为像素，默认 min=0、max=containerSize），对 `offset` 做四步钳制（startMin→endMin→startMax→endMax），保证两面板均不越界。
    3. **应用**：`numSizes[mergedIndex]+=offset`、`numSizes[mergedIndex+1]-=offset`，写入 `lazyOffset`（供 CSS 变量 `--el-splitter-bar-offset` 实时显示拖拽条位移）；非 `lazy` 模式立即通过 `updatePanelSizes` 写回各 `panel.size`，`lazy` 模式延迟到 `onMoveEnd` 提交。
  - `onMoveEnd`：若 `lazy` 则提交尺寸，`movingIndex=null`，清空缓存。
  - `onCollapse(index, type)`：折叠/展开相邻面板。首次折叠把各面板当前尺寸（≤0 者用 min）存入 `cacheCollapsedSize`；再点则按 `cacheCollapsedSize[index]` 在 `clamp(0,total)` 范围内恢复，实现「二次点击还原」。
- **面板渲染（split-panel.vue）**：`registerPanel(_panel)` 在 setup 时登记自身状态对象（`uid`/`getVnode`/`setIndex`/展开后的 props/`collapsible` computed），`onBeforeUnmount` 注销。`isResizable` 综合自身与下一面板的 `resizable` 及二者是否均为 0（折叠态）;`isShowBar` 末面板不渲染拖拽条。`size` 与 `props.size` 双向同步（用 `isSizeUpdating` 标志防止回环），渲染时 `flexBasis: panelSize px`。
- **拖拽条（split-bar.vue）**：负责交互层。`onMousedown`/`onTouchStart` 记录起点、`moveStart` 后挂全局 `mousemove/touchmove` 监听，按 `layout` 取 X/Y 偏移 `emit('moving', index, offset)`；`onMouseUp/onTouchEnd` 解绑并 `emit('moveEnd')`；`startCollapsible`/`endCollapsible` 控制折叠箭头显隐与点击，图标按布局取 `ArrowLeft/Right/Up/Down`。

## 三、逻辑严密性评估
- **正确性**：归一化与钳制算法正确，拖拽时两相邻面板此消彼长、总量守恒；`confirmedIndex` 回溯避免了空面板（折叠态）拖拽失效；`lazy` 延迟提交与 CSS 变量实时反馈兼顾性能与手感；折叠缓存 `cacheCollapsedSize` 使二次点击可还原，逻辑自洽。
- **边界**：`useContainer` 依 layout 取 width/height；`useSize` 对 `0`、百分比、px、未设值均有分支处理；`onMoving` 中 `limitSizes` 越界用默认 0/containerSize 兜底；`SplitterPanel` 脱离 `<el-splitter>` 时 `throwError` 明确报错。
- **潜在问题**：
  1. **`min`/`max` 动态失效**：`split-panel.vue` 中 `_panel` 用 `...props` 一次性展开快照，仅 `size`/`resizable` 通过 watch 回写同步，`min`/`max` 并未被 watch。若父组件在运行期修改面板的 `min`/`max`，`useResize` 读取的 `item.min/max` 仍是初始值，约束不会更新。属潜在逻辑缺陷（低概率使用场景），建议对 `min`/`max` 也做响应式同步。
  2. **钳制顺序耦合**：`onMoving` 的四步钳制依次作用于同一 `numSizes`，极端下（如 `min>max` 或容器尺寸为 0）可能出现互相抵消，但属非法配置，影响有限。
  3. **无键盘可访问性**：`split-bar` 仅支持鼠标/触摸，`role`/键盘调整尺寸缺失，无障碍能力弱于鼠标交互。
  4. `useResize` 中 `watch(lazy)` 在 lazy 切换且正在拖拽时分发合成 `mouseup` 以中止拖拽，属防御性处理，合理。
- **结论**：整体设计清晰、算法正确、交互完整；唯一需关注的是 `min`/`max` 未做响应式同步的隐患，建议补一个 watch 同步，否则无需修改。

## 附：分析文件清单
- `packages/components/splitter/index.ts`
- `packages/components/splitter/src/splitter.ts`
- `packages/components/splitter/src/splitter.vue`
- `packages/components/splitter/src/split-panel.ts`
- `packages/components/splitter/src/split-panel.vue`
- `packages/components/splitter/src/split-bar.vue`
- `packages/components/splitter/src/type.ts`
- `packages/components/splitter/src/hooks/index.ts`
- `packages/components/splitter/src/hooks/useContainer.ts`
- `packages/components/splitter/src/hooks/usePanel.ts`
- `packages/components/splitter/src/hooks/useResize.ts`
- `packages/components/splitter/src/hooks/useSize.ts`
- `packages/components/splitter/style/css.ts`
- `packages/components/splitter/style/index.ts`

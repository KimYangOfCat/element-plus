# `carousel-item` 组件源码分析报告

> 说明：`carousel-item`（`<el-carousel-item>`）的组件源码（`.ts`/`.vue`）与核心逻辑 hook 实际位于 `packages/components/carousel/src/`（`carousel-item.ts`、`carousel-item.vue`、`use-carousel-item.ts`）；本目录 `packages/components/carousel-item/` 仅承载样式入口。本报告以 `carousel/src` 下相关文件为核心，并关联父组件 `carousel` 的上下文契约。

## 一、功能逻辑

`carousel-item` 是 `carousel` 的**单个幻灯片子项**，自身不独立工作，必须在 `<el-carousel>` 内使用。它负责：渲染单个 slide、根据父级 `activeIndex` 计算自身的位移（`translate`）与缩放（`scale`）、维护活跃/在 stage/悬停/动画等状态，并通过 `carouselContextKey` 注入的上下文向父级注册自己。

- **对外 API（`CarouselItemProps`）**：`name?`（用于 `setActiveItem(name)` 定位）、`label?`（对应指示器的文本标签）。
- **关键交互**：
  - 注册：组件挂载时 `useCarouselItem` 构造 `carouselItemContext`（含 `props`/`states`/`uid`/`getVnode`/`translateItem`）并 `carouselContext.addItem(...)`；卸载时 `removeItem`，实现父级对子项的动态收集。
  - 定位：`translateItem(index, activeIndex, oldIndex)` 由父级 `resetItemPosition` 调用，计算每个 item 的 `translate`/`scale`/`inStage`/`active`/`animating`/`ready`。
  - 点击（card 模式）：`handleItemClick` 通过 `uid` 找到自身在 `items` 中的索引并 `setActiveItem(index)`。
- **上下游关系**：
  - **依赖**：`vue`、`@element-plus/hooks`（`useNamespace`）、`@element-plus/utils`（`debugWarn`/`isUndefined`）、父级 `carousel/src/constants`（`carouselContextKey`/`CAROUSEL_ITEM_NAME`/`CarouselItemContext`）、父级 `carousel` 的 `provide` 上下文、`carousel/src/use-carousel-item.ts`。
  - **被使用**：被 `carousel` 组件作为默认插槽子项使用；自身不反向依赖其它业务组件。

## 二、技术架构与实现设计

- **`carousel-item.ts`（Props 定义）**：`CarouselItemProps` 接口（新）+ 已废弃 `carouselItemProps`（`buildProps`，3.0.0 移除）。
- **`use-carousel-item.ts`（核心定位算法）**：
  - `inject(carouselContextKey)!` 取得父级上下文（缺失时 `debugWarn`）。
  - 七个状态 ref：`hover`/`translate`/`scale`/`active`/`ready`/`inStage`/`animating`。
  - `processIndex(index, activeIndex, length)`：非 card + loop + 长度>2 时，对跨越半圈的项做「±length」偏移，使其绕到另一侧以实现无缝循环（返回 -1/length/length+1/-2 等特殊标记值）。
  - `calcTranslate(index, activeIndex, isVertical)`：普通模式位移 = 容器尺寸 × (index - activeIndex)。
  - `calcCardTranslate(index, activeIndex)`：card 模式按 `parentWidth` 与 `cardScale` 计算 inStage / 左 / 右三种位移；`inStage` 判定为 `|index-activeIndex|<=1`。
  - `translateItem`：综合设置 `active`/`inStage`/`translate`/`scale`/`ready`，并当自身为 active 时调用 `carouselContext.setContainerHeight(自身 offsetHeight)`（支持 `height='auto'`）。
  - `handleItemClick`：card 模式点击自身切到该 item。
  - 构造 `carouselItemContext`（`states` 用 `reactive` 包裹便于父级直接读写）并 `addItem`；`onBeforeUnmount` `removeItem`。
- **`carousel-item.vue`（视图）**：`defineOptions({ name: CAROUSEL_ITEM_NAME })`；`v-show="ready"` 初始隐藏避免抖动；`itemKls` 组合 `is-active`/`is-in-stage`/`is-hover`/`is-animating` 及 card 修饰类；`itemStyle` 由 `translate`/`scale` 拼出 `transform`（`translateX/Y + scale`）；card 模式下非 active 显示遮罩 `el-carousel__mask`；`click` 调 `handleItemClick`。
- **`constants.ts`（共享契约）**：`CarouselItemContext`/`CarouselItemStates` 类型描述子项向父级注册的数据结构；`carouselContextKey` 注入键。
- **样式**：`carousel-item/style/css.ts` 引入 `base/style/css` + `el-carousel-item.css`；`index.ts` 引入 scss 全量入口。

## 三、逻辑严密性评估

- **正确性**：`processIndex` 的循环偏移逻辑与 `calcTranslate`/`calcCardTranslate` 位移公式与父级 `resetItemPosition` 一致，配合父级 `setActiveItem` 的回环可正确实现无缝轮播；`states` 用 `reactive` 暴露给父级直接修改（`item.states.hover = true`），耦合但高效。
- **边界处理**：`inject(carouselContextKey)!` 强制非空，缺失时 `debugWarn` 但随后 `instance`/`carouselContext` 访问仍可能抛错——实际使用中 item 必在 carousel 内，风险极低；`calcTranslate` 在 `rootEl` 缺失时返回 0 避免 NaN。
- **潜在问题**：
  1. **强制 `inject` 非空**：`const carouselContext = inject(carouselContextKey)!` 后即使 `!carouselContext` 仅 `debugWarn` 而不 return，后续 `carouselContext.items` 等访问会在脱离父级时抛异常。建议改为「warn 后 early return 或抛出更明确错误」，但目前约束「必须在 carousel 内」可规避。
  2. **`states` 通过 `reactive` 直接暴露给父级可变**：父级 `handleButtonEnter` 直接写 `item.states.hover`，属于子→父反写，违反单向数据流直觉，但作为同组件家族内部契约可接受；需注意未来重构时此隐式耦合。
  3. **card 模式 `calcCardTranslate` 依赖 `offsetWidth/Height`**：首次渲染 `root` 未挂载时可能为 0，依赖父级挂载后 `resetItemPosition`/ResizeObserver 校正。
  4. 旧 `carouselItemProps`/`CarouselItemPropsPublic` 已废弃，3.0.0 需清理。
- **结论**：作为 carousel 的子项，其定位算法与父级协作紧密、实现正确；主要可优化点是「强制 inject 在缺失时应提前终止」以及 `states` 直接暴露给父级的可变契约。整体质量良好，无需紧急修改。

## 附：分析文件清单

- `packages/components/carousel/src/carousel-item.ts`
- `packages/components/carousel/src/carousel-item.vue`
- `packages/components/carousel/src/use-carousel-item.ts`
- `packages/components/carousel/src/constants.ts`（子项与父级的上下文契约）
- `packages/components/carousel/src/use-carousel.ts`（父级如何消费 `CarouselItemContext`）
- `packages/components/carousel-item/style/css.ts`
- `packages/components/carousel-item/style/index.ts`

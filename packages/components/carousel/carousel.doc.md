# `carousel` 组件源码分析报告

## 一、功能逻辑

`carousel`（`<el-carousel>`）是轮播/走马灯组件，支持自动播放、箭头/指示器导航、卡片（card）模式、垂直方向、循环播放、悬停暂停等，并通过 `v-model`-like 暴露 `setActiveItem`/`prev`/`next` 控制当前幻灯片。

- **对外 API（`CarouselProps`）**：`initialIndex`、`height`、`trigger`（`hover`/`click`）、`autoplay`、`interval`、`indicatorPosition`（`''`/`none`/`outside`）、`arrow`（`always`/`hover`/`never`）、`type`（`''`/`card`）、`cardScale`（card 下副卡缩放，默认 0.83）、`loop`、`direction`（`horizontal`/`vertical`）、`pauseOnHover`、`motionBlur`（运动模糊滤镜）。
- **事件（`CarouselEmits`）**：`change(current, prev)`（携带新/旧索引，均 `isNumber` 守卫）。
- **关键交互**：
  - 自动播放：`startTimer` 按 `interval` 周期调用 `playSlides`（到末尾后按 `loop` 回到 0）；悬停 `pauseOnHover` 时 `pauseTimer`。
  - 箭头/指示器：点击箭头 `throttledArrowClick`（300ms 节流）调 `setActiveItem`；指示器点击 `handleIndicatorClick`，hover 触发 `handleIndicatorHover`（受 `trigger` 控制）。
  - card 模式：箭头 hover 时 `handleButtonEnter` 高亮相邻 stage 卡片（`itemInStage` 计算左右方向）。
  - 子项注册：通过 `provide(carouselContextKey)` 把 `items`/`addItem`/`removeItem`/`setActiveItem`/`setContainerHeight`/`isCardType`/`isVertical`/`loop`/`cardScale` 下发给所有 `el-carousel-item`。
- **上下游关系**：
  - **依赖**：`vue`、`lodash-unified`（`throttle`）、`@vueuse/core`（`useResizeObserver`）、`@element-plus/hooks`（`useNamespace`/`useOrderedChildren`）、`@element-plus/constants`（`CHANGE_EVENT`）、`@element-plus/utils`（`debugWarn`/`flattedChildren`/`isString`）、自身 `carousel-item`（`CarouselItemContext`）、`icon`/`icons-vue`（`ArrowLeft`/`ArrowRight`）。
  - **被使用**：被业务层直接使用；`carousel-item` 必须作为其子组件（通过 `useOrderedChildren` 与 `carouselContextKey` 关联）。

## 二、技术架构与实现设计

整体采用「容器 `carousel.vue` + 逻辑 hook `use-carousel.ts` + 自注册子项（carousel-item）+ 注入上下文」的架构。

- **`carousel.ts`**：`CarouselProps`/`CarouselEmits`（change 守卫）；旧 `carouselProps` 已废弃。
- **`use-carousel.ts`（核心控制逻辑）**：
  - `useOrderedChildren(getCurrentInstance(), CAROUSEL_ITEM_NAME)` 收集并排序所有 `el-carousel-item`（`items`/`addItem`/`removeItem`/`ItemsSorter`）。
  - `activeIndex` 驱动一切；`setActiveItem(index|name)` 支持按 `name` 查找、整数校验（`debugWarn`）、越界按 `loop` 回环；`resetItemPosition` 遍历 `items` 调各 item 的 `translateItem` 重排位置；`playSlides` 递增或回环。
  - 节流：`throttledArrowClick`/`throttledIndicatorHover`（`THROTTLE_TIME=300`）。
  - 两元素特例（`isItemsTwoLength` + `PlaceholderItem`）：当仅 2 个 item 且 `loop` 且非 card 时，多渲染一份占位副本以支持循环（修复 issue #12139），并 `isTwoLengthShow` 控制指示器显示，对外 `activeIndex` 取 `index % 2`。
  - 生命周期：`onMounted` 内 `watch(items)` 初始化 `initialIndex`，启动 `ResizeObserver` 在尺寸变化时 `resetItemPosition`；`onBeforeUnmount` 清理定时器与 observer。
  - `provide(carouselContextKey, {...})` 下发上下文。
- **`carousel.vue`（视图）**：渲染左右箭头（`<transition>` 包裹）、容器（含 `PlaceholderItem` + 默认插槽）、指示器列表（`ItemsSorter` 包裹，受 `isTwoLengthShow`/`hasLabel`/`isVertical` 控制）、可选 `motionBlur` 的 SVG 滤镜；`handleTransitionStart/End` 在 card + motionBlur 下切换过渡类；`defineExpose` 暴露 `activeIndex`/`setActiveItem`/`prev`/`next`。
- **`constants.ts`**：`carouselContextKey`（`CarouselContext`）、`CarouselItemContext`/`CarouselItemStates` 类型、`CAROUSEL_ITEM_NAME='ElCarouselItem'`。
- **`instance.ts`**：`CarouselInstance`/`CarouselItemInstance` 类型。
- **样式**：`style/css.ts` 引入 `base/style/css` + `el-carousel.css`；`index.ts` 引入 scss 全量入口。

## 三、逻辑严密性评估

- **正确性**：`useOrderedChildren` 保证子项按 VNode 顺序注册；`setActiveItem` 的越界回环与整数校验稳健；`playSlides` 在末尾回环逻辑正确；节流避免高频点击抖动；两元素循环占位方案解决了 2-item 无法 loops 的渲染问题。
- **边界处理**：`startTimer` 对 `interval<=0`/`!autoplay`/已存在 timer 直接 return；`calcTranslate` 在 `rootEl` 缺失时返回 0；`arrowDisplay` 在垂直方向隐藏箭头；`setActiveItem` 对 `NaN`/非整数 index 报错并 return。
- **潜在问题**：
  1. **`setActiveItem` 中 `oldIndex === activeIndex.value` 时仅 `resetItemPosition(oldIndex)` 而不 emit change**：当点击当前项或回环值相等时不触发 `change`，符合预期；但若通过 `name` 解析后 `index` 恰好等于当前值，同样不 emit，行为一致。
  2. **`PlaceholderItem` 仅在非 card + 2 项 + loop 场景渲染副本**，但 `items` 仍只计 2 个真实 item，`activeIndex % 2` 映射保证指示器与高亮一致——逻辑自洽，但属于较 tricky 的特例，维护成本较高。
  3. **card 模式下 `calcCardTranslate` 依赖 `carouselContext.root.value.offsetWidth/Height`**：初次渲染若 `root` 尚未挂载，可能取到 0，需依赖 `ResizeObserver`/`resetItemPosition` 在挂载后校正。
  4. `loop` watch 调 `setActiveItem(activeIndex.value)` 重新计算位置，处理正确；`autoplay`/`interval` watch 重启/重置定时器，逻辑完备。
  5. 旧 `carouselProps`/`CarouselPropsPublic` 已废弃，3.0.0 需清理。
- **结论**：实现成熟、交互完备，自动播放/循环/卡片/垂直/两元素特例均处理得当；主要风险点是 card 模式下依赖 offset 尺寸需在挂载后校正（已有 observer 兜底），以及两元素占位的特例复杂度。整体无需紧急修改。

## 附：分析文件清单

- `packages/components/carousel/src/carousel.ts`
- `packages/components/carousel/src/carousel.vue`
- `packages/components/carousel/src/carousel-item.ts`
- `packages/components/carousel/src/carousel-item.vue`
- `packages/components/carousel/src/constants.ts`
- `packages/components/carousel/src/instance.ts`
- `packages/components/carousel/src/use-carousel.ts`
- `packages/components/carousel/src/use-carousel-item.ts`
- `packages/components/carousel/style/css.ts`
- `packages/components/carousel/style/index.ts`

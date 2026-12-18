# `packages/utils/dom/scroll.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/dom/scroll.ts` 提供 **滚动容器探测、滚动条宽度测量、平滑滚动动画** 能力，是 Select / Dropdown / Cascader / 虚拟列表等滚动相关组件的底层支撑。

- **核心导出**：`isScroll`、`getScrollContainer`、`getScrollBarWidth`、`scrollIntoView`、`animateScrollTo`、`getScrollElement`、`getScrollTop`
- **上下游关系**：
  - 依赖：`isClient`(../browser)、`easeInOutCubic`(../easings)、`isFunction/isWindow`(../types)、`rAF/cAF`(../raf)、`getStyle`(./style)、`isShadowRoot`(./aria)。
  - 被 `Select`、`Dropdown`、`Cascader`、`InfiniteScroll`、`Table` 等调用。

## 二、技术架构与实现设计

### 1. `isScroll(el, isVertical?)`
- 根据 `isVertical`（`undefined`→`overflow`、true→`overflow-y`、false→`overflow-x`）读取 `getStyle` 的 overflow 值，判断是否含 `scroll|auto|overlay`。
- `overlay` 是 WebKit 旧滚动条模式，纳入判断以保证 macOS 等平台正确识别。

### 2. `getScrollContainer(el, isVertical?)`
- 从 `el` 向上遍历 `parentNode`/`shadowRoot.host`，返回第一个 `isScroll` 为真的祖先；遇到 `window/document/documentElement` 返回 `window`。
- 正确处理 Shadow DOM：遇 `isShadowRoot` 跳到 `parent.host`。

### 3. `getScrollBarWidth(namespace)`
- 惰性单例：首次创建 `outer`（带 `${namespace}-scrollbar__wrap` 类）测 `offsetWidth`，设 `overflow:scroll` 后再测内层 `inner` 宽度，差值即滚动条宽度，缓存后复用。
- 结果用于补偿布局（如隐藏原生滚动条时的 padding）。

### 4. `scrollIntoView(container, selected)`
- 计算 `selected` 相对 `container` 的 top（`offsetTop` + 所有 `offsetParent` 累加）与 bottom；若超出视口上/下边界则调整 `container.scrollTop`。
- `selected` 为空时直接 `scrollTop=0`。

### 5. `animateScrollTo(container, from, to, duration, callback)`
- 用 `easeInOutCubic` 缓动 + `rAF` 逐帧更新 `scrollTop`（Window 用 `scrollTo`）；返回取消函数（调用 `cAF`）。`time>=duration` 后执行 `callback`。

### 6. `getScrollElement` / `getScrollTop`
- Window 场景映射到 `documentElement` / `window.scrollY`，否则原样返回容器/`scrollTop`。

## 三、逻辑严密性评估

- **边界处理**：全部以 `isClient` 守卫，SSR 安全；空 `selected`、ShadowRoot、循环终止均正确。
- **性能**：`getScrollBarWidth` 单例缓存避免重复 DOM 测量，设计合理。
- **潜在限制**：`scrollIntoView` 基于 `offsetParent` 累加，在带 `transform` 的祖先下可能偏移；`animateScrollTo` 的 `callback` 类型声明为 `unknown`，缺乏类型约束。
- **结论**：实现正确、健壮，是滚动交互的可靠基座；建议将 `animateScrollTo` 的 `callback` 类型收紧为 `() => void`。

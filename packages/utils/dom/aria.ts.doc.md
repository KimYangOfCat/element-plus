# `packages/utils/dom/aria.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/dom/aria.ts` 提供 **可访问性（a11y）与焦点管理** 工具集，是 Dialog / Dropdown / Cascader / 焦点陷阱（focus-trap）等组件实现键盘导航与无障碍访问的底层支撑。

- **核心导出**：`isShadowRoot`、`isVisible`、`obtainAllFocusableElements`、`isFocusable`、`triggerEvent`、`isLeaf`、`getSibling`、`focusElement`、`focusNode`
- **上下游关系**：
  - 依赖：`process.env.NODE_ENV`（测试环境短路）、`getComputedStyle`、`Element`/`ShadowRoot` 运行时类型守卫。
  - 被 `utils/dom/style.ts`、`utils/dom/scroll.ts` 反向依赖（`isShadowRoot`）；被 `focus-trap`、弹层、级联选择器广泛调用。

## 二、技术架构与实现设计

### 1. 运行时类型守卫
- `isShadowRoot(e)`、`isHTMLElement(e)`：用 `instanceof` + `typeof X === 'undefined'` 守卫，确保 SSR / 老环境不抛错。

### 2. 可见性与可聚焦性
- `isVisible(el)`：测试环境下恒 `true`；否则用 `getComputedStyle` 的 `position==='fixed'` 直接判不可见，否则用 `offsetParent !== null` 判定（注释自陈这是 `position:fixed` 的已知坑）。
- `isFocusable(el)`：综合 `tabIndex`、disabled、aria-disabled 及节点名（A/INPUT/BUTTON/SELECT/TEXTAREA）判定；对 `input[type=hidden|file]` 排除。

### 3. 焦点集合与遍历
- `obtainAllFocusableElements(el)`：用 `querySelectorAll(FOCUSABLE_ELEMENT_SELECTORS)` 查全部，再 `filter(isFocusable && isVisible)`。
- `isLeaf(el)`：`!getAttribute('aria-owns')` → 判定为叶子（用于树/级联展开判定）。
- `getSibling(el, distance, elClass)`：在父节点中按 class 查找兄弟节点并偏移 `distance`。
- `focusElement(el, options?)`：若元素不可聚焦且无 tabindex，则临时加 `tabindex=-1` 聚焦后再清理，保证可聚焦性。
- `focusNode(el)`：`focusElement` + 非叶子时 `click()`，用于级联/树节点的「聚焦并展开」。

### 4. `triggerEvent(elm, name, ...opts)`
- 按事件名前缀（mouse/click→MouseEvents，key→KeyboardEvent，否则 HTMLEvents）`createEvent` + `initEvent` + `dispatchEvent`，用于程序化触发 DOM 事件（测试与无障碍交互）。

## 三、逻辑严密性评估

- **SSR 安全**：所有浏览器 API 均做 `typeof` 守卫。
- **边界处理**：`focusElement` 的临时 tabindex 清理逻辑正确；`triggerEvent` 的 `initEvent` 在已废弃 API 上仍广泛可用。
- **已知局限（作者自注）**：`isVisible` 对 `position:fixed` 直接判不可见，可能误判固定定位元素；`isVisible` 在测试环境恒真，可能掩盖真实可见性问题。
- **结论**：实现正确、覆盖面广，是 a11y 交互的可靠基座；`isVisible` 的 fixed 判定局限属已知技术债，调用方已规避。

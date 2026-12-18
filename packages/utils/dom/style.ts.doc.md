# `packages/utils/dom/style.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/dom/style.ts` 提供 **class 与 inline style 的读写、单位换算** 工具，是组件样式动态控制（过渡动画、尺寸、滚动条补偿）的基座。

- **核心导出**：
  - class 操作：`classNameToArray`、`hasClass`、`addClass`、`removeClass`
  - style 读写：`getStyle`、`setStyle`、`removeStyle`
  - 单位/解析：`addUnit`、`percentToRatio`、`parsePx`、`isPercent`、`isPx`
- **上下游关系**：
  - 依赖：`isNumber/isObject/isString/isStringNumber`（来自 `../types`）、`isClient`（来自 `../browser`）、`camelize`（来自 `../strings`）、`entriesOf/keysOf`（来自 `../objects`）、`debugWarn`（来自 `../error`）、`isShadowRoot`（来自 `./aria`）。
  - 被几乎所有需要动态样式的组件调用（`Transition`、滚动条计算、`Table`、`Image`、`Drawer` 等）。

## 二、技术架构与实现设计

### 1. class 操作
- `classNameToArray(cls)`：按空格拆分并过滤空串，支持多类名批量操作。
- `hasClass`：含空格抛错（防止误用），否则用 `classList.contains`。
- `addClass/removeClass`：用展开运算符批量添加/移除 `classNameToArray` 结果。

### 2. style 读写
- `getStyle(el, styleName)`：
  - SSR/空值/ShadowRoot 守卫返回 `''`（`isShadowRoot` 避免穿透 shadow DOM 取样式）。
  - `camelize` 把 `kebab-case` 转为驼峰；`float` 特判为 `cssFloat`（历史兼容）。
  - 优先读 `element.style`（内联），取不到再读 `getComputedStyle`（计算样式），`try/catch` 兜底回退内联。
- `setStyle`：对象形式则递归逐个属性设置；否则 `camelize` 后直接赋值 `element.style[key]`。
- `removeStyle`：对象形式递归；否则置 `''`（等同于删除）。

### 3. 单位与解析
- `addUnit(value, defaultUnit='px')`：数值或「数字字符串」追加 `px`；纯字符串原样；其他类型 `debugWarn` 告警并返回 `undefined`（注意：返回的是 `undefined` 而非 `''`，调用方应判空）。
- `percentToRatio('50%')→0.5`、`parsePx('100px')→100`、`isPercent/isPx` 后缀判定。

## 三、逻辑严密性评估

- **边界处理**：SSR、`null`/空值、ShadowRoot、非法选择器均已覆盖。
- **健壮性**：`getStyle` 的 `try/catch` 与 `getComputedStyle` 兜底合理。
- **潜在问题**：`addUnit` 在值既非 number/数字串/string 时返回 `undefined` 并告警，但函数签名返回 `string`；类型与运行时不一致（返回 `undefined`）。属轻微类型缺陷，实际调用方多数为数值/字符串，影响有限，但建议将返回类型补为 `string | undefined`。
- **结论**：整体实现正确、健壮；仅 `addUnit` 返回类型与运行时不符这一处小瑕疵，建议后续修正类型声明。

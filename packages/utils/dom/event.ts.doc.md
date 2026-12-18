# `packages/utils/dom/event.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/dom/event.ts` 提供 **跨平台事件处理与键盘事件归一化** 工具，是组件键盘交互（下拉、选择器、级联、对话框等）的底层支撑。

- **核心导出**：
  - `composeEventHandlers`：合成「用户自定义处理器」与「组件内部处理器」，支持拦截。
  - `whenMouse`：仅当指针类型为鼠标时触发的包装器。
  - `getEventCode` / `getEventKey`：将 `KeyboardEvent` 归一化为稳定的事件码 / 键名，兼容 Android 异常行为。
- **上下游关系**：
  - 依赖：`EVENT_CODE`（来自 `@element-plus/constants`）、`isAndroid`（来自 `../browser`）。
  - 被 `Dropdown`、`Select`、`Cascader`、`Tree`、弹出层等需要键盘导航的组件广泛使用。

## 二、技术架构与实现设计

### 1. `composeEventHandlers`
```ts
const handleEvent = (event) => {
  const shouldPrevent = theirsHandler?.(event)   // 先执行用户传入的 handler
  if (checkForDefaultPrevented === false || !shouldPrevent)
    return oursHandler?.(event)                  // 未阻止才执行内部 handler
}
```
- **设计模式**：责任链 / 合成模式。用户 handler 返回真值时拦截内部逻辑，模拟 `event.preventDefault()` 的拦截语义，但更轻量。
- `checkForDefaultPrevented` 默认 `true`，即默认的「拦截即停止」语义；设 `false` 则两个 handler 都执行。

### 2. `whenMouse`
- 包装 handler，仅当 `e.pointerType === 'mouse'` 时执行；用于区分触摸/笔/鼠标，避免移动端误触发 hover 类逻辑。

### 3. `getEventCode` / `getEventKey`
- **问题背景**：Android WebView 中 `event.code` 恒为 `''`，`event.key` 在 `keyup` 时可能为空。
- **解决方案**：
  - 优先用 `event.code`（非 `Unidentified`）。
  - 退化到 `getEventKey`：优先 `event.key`；若 Android 且 `keyup`，取 `input.value` 中光标前一字符作为键。
  - 对空格 `' '` 映射为 `EVENT_CODE.space`。
  - 若键名属于 `EVENT_CODE` 枚举值，直接返回。

## 三、逻辑严密性评估

- **跨平台健壮性**：针对 Android 的特殊退化分支是真实痛点修复，逻辑正确。
- **类型安全**：`getEventKey` 返回值可能为 `''`，`getEventCode` 对空值返回 `''`，调用方需自行判空（如 `if (!code) return`），组件层已遵守。
- **潜在限制**：`getEventKey` 的 Android 分支读取 `target.selectionStart`，若 `target` 非输入框会 `undefined - 1 = NaN`，但被 `charAt(NaN)` 容错为 `''`，不会崩溃，安全性可接受。
- **结论**：实现正确，是组件键盘交互的可靠基座，无需修改。

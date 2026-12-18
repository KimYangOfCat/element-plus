# `packages/directives/repeat-click/index.ts` 源码分析报告

## 一、功能逻辑
`vRepeatClick` 指令实现 **「按住鼠标连发点击」**（用于步进器、数字输入框的按住递增/递减）：`mousedown` 后先立即触发一次 `handler()`，延迟 `delay`（默认 600ms）后每 `interval`（默认 100ms）重复触发，直到 `mouseup` 停止。

- **上下游**：依赖 `@element-plus/utils`（`isFunction`）；被 InputNumber 的加减按钮等使用。
- **设计模式**：定时器编排（delay + interval）+ 元素级元数据。

## 二、技术架构与实现
- `REPEAT_INTERVAL=100`、`REPEAT_DELAY=600` 常量。
- `binding.value` 可为函数或 `{ interval, delay, handler }` 对象（`isFunction` 区分）。
- `start(evt)`：`evt.button!==0` 忽略（仅左键）；`clear()` 后 `handler()` 立即触发；`document.addEventListener('mouseup', clear, { once:true, capture:true })`；`delayId=setTimeout(()=> intervalId=setInterval(handler, interval), delay)`。
- `clear()`：清 `delayId`/`intervalId`。
- 元素用 `SCOPE` 存 `{ start, clear }`；`beforeMount` 绑 `mousedown`，`unmounted` 解绑 `mousedown` 与 `clear`（含 `document` 上的 mouseup）。

## 三、逻辑评估
- **正确性**：delay→interval 两阶段定时器、mouseup once 清理、卸载全清理均正确。
- **边界**：`button!==0` 忽略右键/中键；`handler` 兼容函数或对象两种 value。
- **结论**：实现正确、是连发点击的标准实现，无需修改。

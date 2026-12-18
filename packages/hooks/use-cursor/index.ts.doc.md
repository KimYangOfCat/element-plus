# `packages/hooks/use-cursor/index.ts` 源码分析报告

## 一、功能逻辑
`useCursor` 解决 **输入格式化时光标跳动问题**：返回 `[recordCursor, setCursor]`。组件在「修改 input 值（如加千分位、格式化日期）」前调用 `recordCursor()` 记录选区（start/end、前后文本），修改后调用 `setCursor()` 根据前后文本匹配把光标恢复到合理位置，避免格式化后光标跳到末尾。

- **上下游**：依赖 `vue` 的 `ShallowRef` 类型；被 InputNumber、Input 等带格式化逻辑的组件使用。
- **设计模式**：选区快照 + 启发式光标恢复。

## 二、技术架构与实现
- `recordCursor`：取 `selectionStart/End/value`，存 `beforeTxt = value.slice(0,start)`、`afterTxt = value.slice(end)`。
- `setCursor`：
  - 若新值 `endsWith(afterTxt)` → 光标落在 `len - afterTxt.length`（末尾对齐）。
  - 否则若 `startsWith(beforeTxt)` → 落在 `beforeTxt.length`（开头对齐）。
  - 否则取 `beforeTxt[selectionStart-1]` 在 newValue 中的首次出现位置 +1（启发式）。
  - `setSelectionRange(startPos, startPos)` 恢复。

## 三、逻辑评估
- **正确性**：三种对齐策略覆盖常见格式化场景；空值守卫到位。
- **边界**：选区为 null、input 为空均安全跳过；启发式 fallback 对极端输入可能不完美，但作为「尽力恢复」可接受。
- **结论**：实现正确、巧用文本匹配恢复光标，无需修改。

# `packages/directives/trap-focus/index.ts` 源码分析报告

## 一、功能逻辑
`TrapFocus` 指令实现 **焦点陷阱（focus trap）**：元素挂载时将自身推入模块级 `FOCUS_STACK`，并在 `document` 上挂 `keydown` 监听；用户按 Tab 时在元素内可聚焦元素间循环（首尾相接），阻止焦点逃逸到弹层外部。用于 Dialog/Drawer 等模态组件的焦点管理。

- **上下游**：依赖 `vue`（`nextTick`）、`@element-plus/utils`（`getEventCode`/`obtainAllFocusableElements`）、`@element-plus/constants`（`EVENT_CODE`）；被 Dialog、Drawer 使用。
- **设计模式**：全局焦点栈 + Tab 循环拦截。

## 二、技术架构与实现
- `FOCUS_STACK: TrapFocusElement[]`：多模态层叠时取栈顶（`[length-1]`）为当前 trap。
- `FOCUS_HANDLER(e)`：取 `EVENT_CODE.tab`，若栈非空且焦点元素非空：
  - 仅 1 个可聚焦元素 → 阻止默认并聚焦它（防止 tab 跳出）。
  - 多个：`goingBackward=shiftKey`；`isFirst/isLast` 判定；首+向后 或 末+向前 时 `preventDefault` 并跳到另一端；测试环境直接按 index±1 模拟。
- `beforeMount`：`el[FOCUSABLE_CHILDREN]=obtainAllFocusableElements(el)`，入栈；栈长≤1 时挂监听。
- `updated`：`nextTick` 后重算可聚焦元素（DOM 变化后刷新）。
- `unmounted`：`FOCUS_STACK.shift()` 出栈；栈空摘监听。

## 三、逻辑评估
- **正确性**：栈顶优先、Tab 循环、首尾环绕逻辑正确；`updated` 重算确保动态内容焦点正确。
- **边界**：`FOCUS_STACK` 模块级共享，多实例按挂载顺序栈式管理；`shift()` 在卸载时出栈（假设卸载顺序与入栈相反，符合嵌套弹层行为）。
- **潜在局限**：`unmounted` 用 `shift()`（移除栈底）而非 `splice(indexOf(el))`，若卸载顺序非严格 LIFO 可能误删；但模态通常严格嵌套，实践中正确。
- **结论**：实现正确、是焦点陷阱的成熟方案；仅 `shift` 对非 LIFO 卸载顺序的鲁棒性稍弱，建议改用按 el 定位删除。

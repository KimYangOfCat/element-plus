# `focus-trap` 组件源码分析报告

## 一、功能逻辑

`focus-trap` 是一个渲染为 `<slot>` 的**无渲染（renderless）聚焦陷阱组件** `ElFocusTrap`，用于在弹层（Dialog、Drawer、ImageViewer 等）打开时把键盘 Tab 焦点限制在其提供的容器元素内，防止焦点逃逸到背景页面，并支持按 ESC 请求关闭、循环 Tab、进入/离开陷阱时归还/恢复焦点。

- **对外 API（props）**：`trapped`（是否激活陷阱）、`loop`（Tab 到边缘是否循环）、`focusTrapEl`（受控的陷阱容器 DOM）、`focusStartEl`（初始聚焦目标：`container`/`first`/`HTMLElement`）。
- **事件**：`focusAfterTrapped`、`focusAfterReleased`、`focusin`、`focusout`、`focusout-prevented`（自定义焦点拦截事件）、`release-requested`（ESC 触发）。
- **上下游**：
  - 依赖：`@element-plus/constants`（EVENT_CODE）、`@element-plus/hooks`（`useEscapeKeydown`、`useFocusReason` 在 utils 中）、`@element-plus/utils`（`getEventCode`、`isString`、`focusElement`）；自身 `src/utils.ts` 提供焦点工具，`src/tokens.ts` 提供注入 Key 与事件常量。
  - 被使用：作为基础能力被大量浮层组件引用——`image-viewer/src/image-viewer.vue`、`dialog`、`drawer`、`popover`、`select` 等弹层组件通过 `<el-focus-trap>` 包裹内容。

## 二、技术架构与实现设计

- **`index.ts`**：导出 `ElFocusTrap` 组件及 `tokens`、`utils` 中的类型与函数。
- **`tokens.ts`**：定义事件名常量（`FOCUS_AFTER_TRAPPED`/`FOCUS_AFTER_RELEASED`/`FOCUSOUT_PREVENTED`）、`EventInit` 默认配置，以及注入键 `FOCUS_TRAP_INJECTION_KEY` 与 `FocusTrapInjectionContext`（透出 `focusTrapRef` 与 `onKeydown` 供子组件复用）。
- **`utils.ts`**：聚焦管理核心。
  - `focusableStack`：一个**全局焦点层栈**，新层 `push` 时自动 `pause()` 当前层，移除时 `resume()` 上一层——支持嵌套弹层（如弹层内再弹弹层）的焦点隔离。
  - `obtainAllFocusableElements`：用 `TreeWalker` 收集可聚焦元素，跳过 `disabled`/`hidden`/隐藏 input。
  - `tryFocus`/`focusFirstDescendant`/`getEdges`：聚焦首/末元素与边界判断；`getVisibleElement`/`isHidden` 过滤不可见元素。
  - `createFocusOutPreventedEvent`：生成可取消的焦点拦截事件，`useFocusReason` 全局监听鼠标/触摸/键盘以记录焦点来源（`pointer`/`keyboard`）——这是判断“焦点由用户事件引起还是脚本自动聚焦”的依据。
- **`focus-trap.vue`**：核心组件。
  - 通过 `provide(FOCUS_TRAP_INJECTION_KEY, { focusTrapRef, onKeydown })` 向子树共享 `onKeydown`。
  - 监听 `forwardRef`（陷阱容器）的 `keydown`/`focusin`/`focusout`，在 `props.trapped` 时：Tab 到首尾边界时调用 `tryFocus` 循环（若 `loop`）或拦截 `preventDefault`；`focusout` 到容器外时通过 `setTimeout(0)` 重新夺回焦点（给嵌套层留出暂停时间）。
  - `startTrap`/`stopTrap` 负责把焦点层压入/弹出 `focusableStack`，并在进入时根据 `focusStartEl` 决定初始聚焦目标、离开时把焦点归还 `lastFocusBeforeTrapped`（或 `document.body`）。
  - `useEscapeKeydown` 在按下 ESC 且激活时发出 `release-requested`，由宿主决定是否关闭。

## 三、逻辑严密性评估

- **正确性**：全局 `focusableStack` 的 `pause/resume` 机制正确地处理了嵌套弹层场景；边界 Tab 处理与焦点归还逻辑完整。`onBeforeUnmount` 清理了 DOM 监听与 `focusLayer`，避免泄漏。
- **边界**：`startTrap` 用 `nextTick` 等待 `forwardRef` 解析；`stopTrap` 对 `lastFocusBeforeTrapped` 为空时回退到 `document.body`，稳妥。`isFocusCausedByUserEvent` 通过时间戳比较，能区分自动聚焦与用户聚焦。
- **潜在问题**：
  - `onKeydown` 在 Tab 处理中直接读取 `document.activeElement`，在 SSR/服务端渲染时 `document` 不存在——但本组件仅在浏览器事件回调中使用，风险低。
  - `setTimeout(0)` 夺回焦点的时延在极端快速切换下可能偶发闪烁，但代码已用 `focusLayer.paused` 守卫降低风险。
- **结论**：实现成熟、健壮，是浮层可访问性（a11y）的关键基础设施，无需修改。

## 附：分析文件清单

- `packages/components/focus-trap/index.ts`
- `packages/components/focus-trap/src/focus-trap.vue`
- `packages/components/focus-trap/src/tokens.ts`
- `packages/components/focus-trap/src/utils.ts`
- `packages/components/focus-trap/style/css.ts`（样式入口，仅导入预编译 CSS）
- `packages/components/focus-trap/style/index.ts`（样式入口，导入 scss 源）

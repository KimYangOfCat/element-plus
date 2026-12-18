# `<drawer>` 组件源码分析报告

## 一、功能逻辑
`ElDrawer` 抽屉组件：从屏幕边缘滑出的模态面板（默认右侧 `rtl`），用于承载表单/详情等内容。复用 `dialog` 的整套开合状态机（`useDialog`）、遮罩（`el-overlay`）、焦点陷阱（`el-focus-trap`）、`v-model`/`beforeClose`/锁滚动/延迟等能力，并扩展抽屉特有特性：开启方向（`direction: ltr/rtl/ttb/btt`）、尺寸（`size`，默认 `30%`）、是否带头部（`withHeader`）、可拖拽调整尺寸（`resizable`，含 `minSize`/`maxSize` 约束）、`modalFade` 遮罩淡入淡出。对外派发 `open`/`opened`/`close`/`closed`/`openAutoFocus`/`closeAutoFocus` 以及 `resize-start`/`resize`/`resize-end` 拖拽事件。

- **上下游调用关系**：
  - 依赖：复用 `@element-plus/components/dialog`（`dialogProps`/`dialogEmits`/`dialogPropsDefaults`/`useDialog` —— **核心逻辑直接继承 Dialog**）；子组件 `@element-plus/components/overlay`、`@element-plus/components/focus-trap`、`@element-plus/components/icon`；`@element-plus/icons-vue`（`Close`）；hooks（`useNamespace`/`useLocale`/`useDeprecated`）；`@vueuse/core`（`useEventListener`/`useWindowSize`/`clamp`）；utils（`addUnit`/`isObject`/`isPercent`/`isPx`/`parsePx`/`percentToRatio`）。
  - 被使用：作为基础侧边浮层，被 `message-box` 等或其他业务侧边面板复用遮罩/焦点/锁滚动模式，亦直接被用户使用。
  - 对外 API：`props`（`DrawerProps extends DialogProps`）、`emits`（`drawerEmits` 在 `dialogEmits` 基础上加 resize 三事件）、`expose`（`handleClose`）。

## 二、技术架构与实现设计
架构与 Dialog 高度同源，差异在「内容结构与尺寸拖拽」：

- **`src/drawer.vue`（容器/外壳）**：
  - 模板：`<teleport>`（同 dialog 的 `appendTo`/`appendToBody` 逻辑）→ `<transition :name="ns.b('fade')" @after-enter/after-leave/before-leave>`（固定过渡名 `drawer-fade`，钩子直接接 `useDialog` 的 `afterEnter/afterLeave/beforeLeave`）→ `<el-overlay v-show="visible" @click="onModalClick">`（`modal`/`modalClass`/`penetrable`/`zIndex` 配置，`ns.is('drawer')` 修饰）→ `<el-focus-trap :focus-trap-el="drawerRef" :focus-start-el="focusStartRef">` → 抽屉根 div（`ref="drawerRef"`，`role="dialog" aria-modal`，`direction`/`open`/`dragging` 类，`:style="{ [isHorizontal?'width':'height']: size }"`，`@click.stop` 阻止冒泡到遮罩关闭）。
  - 头部：`withHeader` 时渲染 `header`（优先 `#header` 作用域插槽含 `close`/`titleId`/`title-class`，退化 `#title` 已 `@deprecated`），关闭按钮 `@click="handleClose"`；内部 `focusStartRef`（`.sr-focus` 视觉隐藏，作为焦点起点）。
  - 主体：`v-if="rendered"` 懒渲染 `body`（`id=bodyId`，默认插槽）；`#footer` 具名插槽；`resizable` 时渲染 `draggerRef` 拖拽手柄 div（`:style="{ zIndex }"`）。
  - `penetrable = computed(() => props.modalPenetrable && !props.modal)`：注意**未像 dialog 那样叠加 `!fullscreen` 条件**（Drawer 无 fullscreen 语义，符合预期）。
  - `useDialog(props, drawerRef)`：复用 dialog 全部逻辑，`drawerRef` 直接绑在抽屉根 div（不像 dialog 经 content 间接绑定）；`useResizable(props, draggerRef, emit)` 提供尺寸拖拽。
  - `defineExpose({ handleClose })`（drawer 仅暴露 `handleClose`，比 dialog 暴露更少）。
- **`src/composables/useResizable.ts`（拖拽尺寸）**：`useResizable(props, target, emit)`：
  - `isHorizontal`（ltr/rtl 为水平，否则垂直）、`sign`（ltr/ttb 为 +1，rtl/btt 为 -1——方向决定拖拽增量符号）、`windowSize`（`useWindowSize` 取视口宽/高）。
  - `parseSizeToPixels`：把 `size` 的 `%`/`px`/数字解析为像素（百分比经 `percentToRatio(windowSize)`）。
  - `getSize = clamp(startSize + sign*offset, minSize, maxSize)`：实时尺寸经 `clamp` 约束在 `resizableOptions` 的 `minSize`(默认 4px)/`maxSize`(默认 windowSize) 之间。
  - 拖拽流程：`onMousedown`（首次记录 `startSize = getActualSize()` 通过 `target.closest('[aria-modal="true"]')` 取真实像素尺寸）→ `useEventListener` 绑定 `mousemove`/`mouseup`；`onMouseMove` 计算 `offset`（水平取 pageX 差，垂直取 pageY 差）并 `emit('resize')`；`onMouseUp` 收尾（`startSize=getSize`，重置 offset，清理监听，`emit('resize-end')`），用 `isResizing` 守卫避免误触发；`onBeforeUnmount` 解绑。
  - 返回 `size`：`hasStartedDragging` 后用 `${getSize}px`，否则 `addUnit(props.size)`（未拖拽时保持原始单位，支持 `%`）。
  - `watch([props.size, props.resizable])`：尺寸/模式变化时重置拖拽状态。
- **`src/drawer.ts`**：`DrawerProps extends DialogProps`（direction/resizable/size/withHeader/modalFade/headerAriaLevel，含 JSDoc）；`drawerProps`（`buildProps`，展开 `dialogProps`，并对 `resizable` 增加 validator）、`drawerEmits`（展开 `dialogEmits` + resize 三事件，均校验 `MouseEvent & number`）。
- **`index.ts`**：安装导出 `ElDrawer`，重导出 `./src/drawer`。
- **`style/`**：引入 base、theme-chalk `drawer` 及 `overlay` 样式。

## 三、逻辑严密性评估
- **正确性**：完美复用 `useDialog` 的状态机/`v-model`/焦点/锁滚动，避免重复实现；`useResizable` 的 `sign` 方向与 `direction` 严格对应（rtl/btt 需反向增量），`clamp` 约束尺寸上下限，`getActualSize` 通过 `closest('[aria-modal]')` 取真实像素——方向、边界、真实尺寸三者自洽；拖拽监听经 `useEventListener` 自动清理，卸载安全。
- **边界处理**：`resizable` 未开启时 `onMousedown` 直接 return；`watch(size/resizable)` 及时重置避免脏状态；`hasStartedDragging` 区分「原始单位展示」与「像素拖拽」，百分比尺寸在拖拽前不被破坏；`modalFade`/`penetrable` 语义与 dialog 一致。
- **潜在问题**：
  1. **`modalFade` 声明但未使用**：模板中过渡名硬编码 `ns.b('fade')`，`modalFade=false` 并不会关闭遮罩淡入淡出动画，属「死 prop」——与文档/类型声明不符，建议要么在 `modalFade` 为 false 时清空过渡名，要么移除该 prop。这是本组件最明确的实现瑕疵。
  2. `useResizable` 的 `target` 传的是 `draggerRef`（拖拽手柄），`onMousedown` 经 `useEventListener(target,'mousedown',...)` 绑定到手柄，但 `getActualSize` 用 `target.closest('[aria-modal]')` 向上找抽屉根——依赖手柄是抽屉子节点，结构正确；若未来模板调整层级需留意。
  3. `size` 拖拽后转为像素字符串，但 `watch(props.size)` 重置 `hasStartedDragging` 会切回 `addUnit(props.size)`，再次拖拽重新量测——符合预期，但外部若想「保存并恢复用户拖拽后的尺寸」需自行记忆。
- **结论**：Drawer 通过对 `useDialog` 的继承实现了高质量复用，拖拽尺寸逻辑（`sign`/`clamp`/`getActualSize`）设计严谨；唯一明确缺陷是 `modalFade` 形同虚设，建议修复或移除，其余无需修改。

## 附：分析文件清单
- `packages/components/drawer/index.ts`
- `packages/components/drawer/src/drawer.ts`
- `packages/components/drawer/src/drawer.vue`
- `packages/components/drawer/src/composables/useResizable.ts`
- `packages/components/drawer/style/css.ts`
- `packages/components/drawer/style/index.ts`

# `<collapse-transition>` 组件源码分析报告

## 一、功能逻辑

`ElCollapseTransition` 是一个**高度过渡包裹组件**，基于 Vue 内置 `<transition>` 实现"展开/收起"的平滑高度动画（常用于折叠面板内容区、菜单子项等）。它不引入额外依赖，仅通过拦截 transition 钩子在元素上动态设置 `max-height`/`padding` 以模拟高度过渡。

- **对外 API**：无 props、无 emits。包裹默认插槽的单个子元素，子元素在其插入/移除（如 `v-show`/`v-if`）时获得高度展开/收起动画。过渡名 `el-collapse-transition`。
- **上下游调用关系**：
  - 依赖 `useNamespace`（`@element-plus/hooks`）生成过渡名 `el-collapse-transition`。
  - 依赖 Vue 内置 `transition` 的 JS 钩子（`beforeEnter/enter/afterEnter/enterCancelled/beforeLeave/leave/afterLeave/leaveCancelled`）。
  - 被 `ElCollapseItem`（`collapse/src/collapse-item.vue`）用于内容区过渡；亦可作为通用工具组件被其他需要高度折叠动画的组件复用。

## 二、技术架构与实现设计

### 1. `index.ts`（安装入口）
`withInstall(CollapseTransition)` 注册为 `ElCollapseTransition`，并默认导出。

### 2. `collapse-transition.vue`（核心）
- 模板：`<transition :name="ns.b()" v-on="on"><slot /></transition>`——把一整套钩子对象 `on` 通过 `v-on` 一次性绑定到原生 transition 上，结构清晰。
- `reset(el)`：动画结束后还原 `maxHeight`、`overflow` 与 `paddingTop`/`paddingBottom`（从 `dataset` 中恢复旧值），避免内联样式残留影响布局。
- 展开（enter）流程：
  - `beforeEnter`：保存原 `paddingTop/Bottom` 至 `dataset`，若存在固定 `height` 则记入 `elExistsHeight`；随后将 `maxHeight/paddingTop/paddingBottom` 置 0（起始折叠态）。
  - `enter`（`requestAnimationFrame` 中）：设置 `overflow:hidden`，并将 `maxHeight` 设为 `elExistsHeight`（有固定高度时）或 `scrollHeight`（内容真实高度）或 0（空内容），同时恢复 padding，触发浏览器过渡。
  - `afterEnter`：清空 `maxHeight`、还原 `overflow`，让元素回到自然高度（避免固定 px 高度导致后续内容变化不自适应）。
  - `enterCancelled` → `reset`。
- 收起（leave）流程：
  - `beforeLeave`：保存 `paddingTop/Bottom/overflow`，将 `maxHeight` 设为当前 `scrollHeight`（从自然高度开始），并 `overflow:hidden`。
  - `leave`：若存在内容高度则将 `maxHeight/paddingTop/paddingBottom` 置 0，触发收起过渡。
  - `afterLeave`/`leaveCancelled` → `reset`。
- 兼容性处理：`if (!el.dataset) el.dataset = {}` 防御极老环境无 `dataset`。

### 3. 样式层（`collapse-transition/style`）
引入 `base/style` 与 `collapse-transition.scss` / `el-collapse-transition.css`（提供 `.el-collapse-transition-enter-active/.leave-active` 等 `transition` 时序规则）。

## 三、逻辑严密性评估

- **正确性**：采用"先固定到像素高度再归零/还原"的经典 height-auto 过渡技巧，`requestAnimationFrame` 确保起始样式（0）先被浏览器绘制，从而让 `max-height` 变化能触发过渡；`afterEnter` 清空 `maxHeight` 使元素恢复自适应高度，避免固定高度陷阱。展开与收起对称、逻辑闭环。
- **边界处理**：
  - 空内容（`scrollHeight === 0`）时 `maxHeight` 直接为 0，不会闪烁。
  - 元素已有固定 `height`（`elExistsHeight`）时优先使用该值，兼容非 auto 高度场景。
  - `reset` 在 enter/leave 取消时调用，清理内联样式，避免状态污染。
  - `dataset` 缺失时兜底初始化，鲁棒。
- **潜在问题**：
  - 过渡依赖 `max-height` 而非真实 `height`，若内容**在过渡过程中高度动态变化**（如异步加载），`afterEnter` 已清空 `maxHeight` 故最终无碍，但过渡期间 `max-height` 取的是进入瞬间的 `scrollHeight`，若内容在 `beforeEnter`→`enter` 之间变化可能不够精确（属通用过渡组件的通病，影响极小）。
  - 该组件只能包裹**单个根子节点**（Vue transition 限制），多根节点会失效，需在文档/使用时约束；当前无开发期告警。
  - `reset` 直接读取 `el.dataset.oldOverflow` 等，若某钩子未设置对应字段（理论上 enter 流程会先设），可能取到 `undefined` 而赋 `undefined`——但 enter 流程已保证 `oldOverflow` 在 `enter` 中赋值，安全。
- **结论**：实现精简、对称、健壮，是高度折叠过渡的成熟封装；仅建议明确"单根子节点"约束说明，无需代码修改。

## 附：分析文件清单

- `packages/components/collapse-transition/index.ts`
- `packages/components/collapse-transition/src/collapse-transition.vue`
- `packages/components/collapse-transition/style/index.ts`
- `packages/components/collapse-transition/style/css.ts`

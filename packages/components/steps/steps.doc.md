# `<steps>` 组件源码分析报告

## 一、功能逻辑
`Steps` 是步骤条容器组件，按 `direction`（horizontal/vertical）排列多个 `Step`，根据 `active` 高亮当前步骤，并以 `finishStatus`/`processStatus` 区分已完成、进行中、等待、错误、成功等状态，支持等宽/自适应间距（`space`）、居中（`alignCenter`）、简洁主题（`simple`）与连接线进度动画。

- **对外 API**：`space`（单步宽度，支持百分比/数字/空=自适应）、`active`（默认 0）、`direction`（默认 horizontal）、`alignCenter`、`simple`、`finishStatus`（默认 finish）、`processStatus`（默认 process）。事件：`change(newVal, oldVal)`。子组件 `Step`（`ElStep`，`withNoopInstall` 导出）：`title`、`icon`、`description`、`status`（空时由父级自动推导）。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`、`useOrderedChildren` 收集子 Step 并排序渲染 `<steps-sorter />`）；`@element-plus/components/icon` + `@element-plus/icons-vue` 的 `Check`/`Close`；`@element-plus/constants`（`CHANGE_EVENT`）；`@element-plus/utils`（`buildProps`、`isNumber`、`iconPropType`）。
  - `steps/index.ts` 通过 `withInstall(Steps, { Step })` 同时导出 `ElSteps` 与 `ElStep`；真正的 `Step` 实现位于本目录 `src/item.vue`，而 `packages/components/step/` 仅保留样式入口（见 `step.doc.md`）。
  - 作为通用流程展示组件被各业务向导/表单复用，无强下游依赖。

## 二、技术架构与实现设计
- **容器（steps.vue）**：`useOrderedChildren(getCurrentInstance(), 'ElStep')` 收集子 Step 实例存入 `steps`，渲染 `<steps-sorter />` 在子节点变动时重排 DOM 保证顺序；`watch(steps)` 为每个 Step `setIndex(i)` 设定序号；`provide(STEPS_INJECTION_KEY, { props, steps, addStep, removeStep })` 注入父级上下文（注意此处用**字符串 key** `'ElSteps'`，非 `InjectionKey`）；`watch(active)` 触发 `change` 事件。
- **子项（item.vue / Step）**：
  - `inject(STEPS_INJECTION_KEY)` 取父上下文，在 setup 末尾 `parent.addStep(stepItemState)` 登记自身（`uid`/`getVnode`/`currentStatus`/`internalStatus`/`setIndex`/`calcProgress`），`onBeforeUnmount` 注销。
  - **状态推导 `updateStatus(activeIndex)`**：`activeIndex > index` → `finishStatus`；`=== index`（且前一步非 error）→ `processStatus`；否则 `wait`。并调用前一步的 `calcProgress(internalStatus)` 驱动连接线动画。
  - **进度动画 `calcProgress(status)`**：根据 `stepDiff = active - beforeActive` 计算 `transitionDelay`（相邻步为 0，跨步按 `(index+1-beforeActive)*150` 级联延时），设置连接线 `line-inner` 的宽/高（process/wait 为 0，否则 100%）与 `borderWidth`，实现逐级推进的视觉过渡。
  - **布局 `style`（computed）**：`flexBasis` 优先取 `space`（数字→px）；否则 `100/(stepsCount - (alignCenter?0:1))%`；纵向直接返回，末步再限制 `maxWidth = 100/stepsCount%`。`containerKls` 组合 simple/direction/flex/center 修饰类。
  - `currentStatus` 为 `props.status || internalStatus`，允许单步强制覆盖状态。

## 三、逻辑严密性评估
- **正确性**：状态推导基于序号与 active 比较，逻辑清晰；`calcProgress` 级联延时让跨步切换有「逐格点亮」动画，符合预期；`isLast` 用 `uid` 比对避免索引错位。
- **边界**：`simple` 模式跳过连接线与数字编号，仅显示箭头；纵向忽略 `space` 百分比换算（直接透传 style）；`currentStatus` 优先 props 覆盖。
- **潜在问题**：
  1. **`step/step` 目录为纯样式别名**：`packages/components/step/` 下只有 `style/css.ts` 与 `style/index.ts`，组件本体在 `steps/src/item.vue`；若外部想单独 import `ElStep` 必须经由 `steps` 入口，目录拆分稍显割裂（属历史/分包结构，非 bug）。
  2. **字符串注入 key**：`STEPS_INJECTION_KEY = 'ElSteps'` 为字符串而非 `InjectionKey<IStepsInject>`，`inject` 后需 `as IStepsInject` 强转；若 Step 脱离 Steps 使用会拿到 `undefined` 并随后报错，缺少 `inject` 默认值兜底（但 Step 不被独立注册为可脱离使用的组件，影响有限）。
  3. **单步场景除零**：`stepsCount===1` 时 `100/(1-1)=Infinity%`，末步 `maxWidth=100%` 也无济于事，单步展示会异常；属极端用法。
  4. `updateStatus` 仅在「前一步非 error」时把当前步置为 process，若中途某步被设为 `error`，其后续步骤状态联动依赖各 Step 各自的 watch 重算，存在多实例 watch 竞态但结果稳定。
- **结论**：整体实现正确、动画处理巧妙；仅需关注单步除零与字符串注入 key 的健壮性，建议对 `stepsCount` 做 `Math.max(1, ...)` 防护，否则无需修改。

## 附：分析文件清单
- `packages/components/steps/index.ts`
- `packages/components/steps/src/steps.ts`
- `packages/components/steps/src/steps.vue`
- `packages/components/steps/src/item.ts`
- `packages/components/steps/src/item.vue`
- `packages/components/steps/src/tokens.ts`
- `packages/components/steps/style/css.ts`
- `packages/components/steps/style/index.ts`

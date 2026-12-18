# `<step>` 组件源码分析报告

## 一、功能逻辑
`Step`（`ElStep`）是步骤条中的**单个步骤项**，本身不独立使用，必须作为 `<el-steps>` 的子节点存在。它负责渲染图标/序号、标题、描述与连接线进度动画，并根据父级 `active` 自动推导自身状态（wait/process/finish/error/success），也允许通过 `status` 强制覆盖。

- **对外 API**：`title`、`icon`（`IconPropType`）、`description`、`status`（默认 `''`，空时由父级推导）。插槽：`icon`/`title`/`description`。实例状态由父级 `Steps` 通过 `StepItemState` 统一调度（`internalStatus`/`currentStatus`/`calcProgress`/`setIndex`）。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks`（`useNamespace`）；`@element-plus/components/icon` + `@element-plus/icons-vue` 的 `Check`/`Close`；`@element-plus/utils`（`isNumber`、`buildProps`、`iconPropType`）；通过 `inject(STEPS_INJECTION_KEY)` 接入 `steps` 父级上下文。
  - **重要结构说明**：`packages/components/step/` 目录**仅包含样式入口**（`style/css.ts`、`style/index.ts`），真正的 `Step` 实现位于 **`packages/components/steps/src/item.vue`**（由 `steps/index.ts` 以 `withNoopInstall(Step)` 导出为 `ElStep`）。因此本目录为分包/样式树-shaking 用途的「薄别名目录」，逻辑分析以 `steps/src/item.vue` 为准。
  - 被 `steps` 容器在渲染 `<slot />` 时收集，无独立下游依赖。

## 二、技术架构与实现设计
（逻辑实现见 `steps/src/item.vue`，详见 `steps.doc.md`「二、技术架构」小节；此处聚焦本目录职责）
- `step/style/index.ts`：引入 base 样式与 `theme-chalk/src/step.scss`，作为 `ElStep` 的样式入口（供按需引入/完整引入复用）。
- `step/style/css.ts`：引入已编译的 `el-step.css` 与 base css，供全量 css 引入场景。
- 组件本体 `item.vue` 的关键设计（摘要）：
  - `stepItemState` 在 setup 时 `parent.addStep(...)` 注册、`onBeforeUnmount` 注销；`setIndex` 由父级 `watch(steps)` 调用以写入序号。
  - `onMounted` 内 `watch([active, processStatus, finishStatus], ..., {immediate:true})` 驱动 `updateStatus` → `internalStatus`；`currentStatus = props.status || internalStatus`。
  - `updateStatus(activeIndex)` 依据 `activeIndex` 与 `index` 大小关系推导状态，并触发前一步 `calcProgress` 设置连接线宽高与 `transitionDelay` 级联动画。
  - `style` 依据 `space`/`alignCenter`/`stepsCount` 计算 `flexBasis` 与末步 `maxWidth`。

## 三、逻辑严密性评估
- 因 `step/` 仅含样式文件，逻辑评估对象为 `steps/src/item.vue`（已并入 `steps.doc.md` 的第三部分）。核心结论：状态推导与级联动画正确；需注意 **`inject` 无默认值兜底**（脱离 Steps 使用会报错）、**单步 `stepsCount===1` 时 `flexBasis` 出现 `Infinity%` 除零** 两个潜在问题，建议加 `Math.max(1, stepsCount)` 防护。其余无功能性缺陷。

## 附：分析文件清单
- `packages/components/step/style/css.ts`
- `packages/components/step/style/index.ts`
- （实际组件实现，跨目录引用）`packages/components/steps/src/item.vue`
- （实际组件实现，跨目录引用）`packages/components/steps/src/item.ts`

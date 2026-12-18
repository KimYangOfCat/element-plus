# `OptionGroup` 组件源码分析报告

> 说明：`packages/components/option-group/` 目录本身仅含 `style/` 样式再导出文件，组件的真正实现位于 `packages/components/select/src/option-group.vue`（作为 `ElOptionGroup` 与 `ElSelect` 一起打包发布）。本报告依据其真实实现源码撰写。

## 一、功能逻辑

`ElOptionGroup` 是 `ElSelect` 内部的选项分组容器，用于将一组 `ElOption` 在视觉与逻辑上归类，并支持整组禁用。它自身不承载选中值，仅作为结构/状态的组织者。

- **对外 API**
  - props：`label?: string`（分组标题）、`disabled?: boolean`（整组禁用，向下传递给组内所有 option）。
  - 无自定义事件；通过 Vue `provide` 向后代 `ElOption` 注入分组上下文。
- **上下游关系**
  - 上游依赖：`@vueuse/core` 的 `useMutationObserver`、内部工具 `ensureArray/isArray`（`@element-plus/utils`）、`useNamespace`（`@element-plus/hooks`）、`select/token` 中的 `selectGroupKey`、`select/type` 类型。
  - 被谁使用：仅 `packages/components/select/src/select.vue` 通过 `ElOptionGroup` 直接渲染；`select` 的 `index.ts` 会导出它。样式再导出由 `packages/components/option-group/style` 提供，被 `select/style` 引用。
- **关键交互**：根据子选项可见性自动隐藏空分组（`v-show="visible"`）；整组 `disabled` 时，组内 option 通过注入的上下文感知禁用态。

## 二、技术架构与实现设计

文件职责：
1. `select/src/option-group.vue`（核心）：`defineComponent` + `setup`。
   - `provide(selectGroupKey, reactive({ ...toRefs(props) }))`：把 `label`/`disabled` 以响应式对象注入，后代 option 据此判断所属分组及禁用。
   - `groupRef`：根 `<ul>` 引用，供 `useMutationObserver` 监听子树变化。
   - `children`：保存组内所有 `ElOption` 组件实例的 `proxy`（公开实例）。
   - `visible = computed(() => children.value.some(o => o.visible === true))`：任意子项可见则分组可见，实现「无可见选项即隐藏整组」。
   - `flattedChildren(node)`：递归遍历 VNode 子树，通过 `isOption` 判定（`node.type.name === 'ElOption' && node.component?.proxy`）收集 option 公开实例；支持 `child.children` 数组与 `child.component.subTree` 两种嵌套形态。
   - `updateChildren()`：`children.value = flattedChildren(instance.subTree)`。
   - `onMounted(updateChildren)` + `useMutationObserver(groupRef, updateChildren, { attributes, subtree, childList })`：初次挂载及后续 DOM/属性变更（如动态增删 option）时刷新子项列表，保证 `visible` 始终准确。

2. `option-group/style/css.ts`、`option-group/style/index.ts`：纯样式再导出，导入 `base/style` 与 `theme-chalk/el-option-group.css`（或 `.scss`）。

设计模式：**依赖注入（provide/inject）+ 观察者（MutationObserver）**。组件本身是无渲染/轻渲染的结构性封装，逻辑集中在「探测子节点 → 计算可见性 → 注入上下文」。

## 三、逻辑严密性评估

- **正确性**：可见性计算 `some(option.visible === true)` 逻辑正确；`reactive({...toRefs(props)})` 让分组禁用态实时传递给 option。
- **边界处理**
  - 对动态增删 option 通过 MutationObserver 兜底，避免 `children` 陈旧。
  - `isOption` 对 `node.component?.proxy` 做了判空，避免未挂载组件导致报错。
- **潜在问题**
  - **脆弱的组件名匹配**：`isOption` 依赖 `node.type.name === 'ElOption'`。在组件被重命名、或生产构建开启名称混淆（虽 EP 一般保留 `name` 选项）时可能失效；更稳健的做法是依赖 `selectGroupKey` 反向收集，但当前实现可接受。
  - `flattedChildren` 对普通（非 option）带 `subTree` 的组件会递归进其子树，理论上可能误收集深层 option，但实际使用场景中 group 内仅含 option，风险可控。
  - 仅监听 `attributes`，若父级通过修改 class 以外方式控制显隐（如 `v-if` 切换）已由 `childList` 覆盖，基本完整。
- **结论**：实现正确、健壮，作为 Select 内部组件无需修改；唯一需留意的是以组件 `name` 字符串做类型判定的耦合方式。

## 附：分析文件清单
- `packages/components/select/src/option-group.vue`（真实实现）
- `packages/components/option-group/style/index.ts`
- `packages/components/option-group/style/css.ts`

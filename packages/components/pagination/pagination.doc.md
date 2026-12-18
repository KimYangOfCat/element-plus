# `Pagination` 组件源码分析报告

## 一、功能逻辑

`ElPagination` 是分页器，支持页码切换、每页条数切换、跳页、总条数显示等，并允许通过 `layout` 字符串自定义区块顺序（含右对齐分隔符 `->`）。

- **对外 API**
  - props（`paginationProps`）：`total` / `pageCount`（二选一确定总页数）、`pageSize`/`defaultPageSize`、`currentPage`/`defaultCurrentPage`、`pagerCount`（奇数 5~21，默认 7）、`layout`（默认 `'prev, pager, next, jumper, ->, total'`）、`pageSizes`、`popperClass/popperStyle`、`prevText/prevIcon/nextText/nextIcon`、`teleported`、`small`（弃用→`size`）、`size`、`background`、`disabled`、`hideOnSinglePage`、`appendSizeTo`。
  - emits：`update:current-page`、`update:page-size`、`size-change`、`change`、`current-change`、`prev-click`、`next-click`。
  - 子组件：`Prev`/`Next`/`Pager`/`Sizes`/`Jumper`/`Total`（均内部 `ElPaginationXxx`）。
- **上下游关系**
  - 上游依赖：`@element-plus/utils`（`buildProps`/`debugWarn`/`definePropType`/`iconPropType`/`mutable`/`isNumber`）、`@element-plus/hooks`（`useLocale`/`useNamespace`/`useGlobalSize`/`useSizeProp`/`useDeprecated`）、`@element-plus/constants`（`CHANGE_EVENT`）、`@element-plus/icons-vue`（`ArrowLeft/ArrowRight`）、`@element-plus/components/select`（`ElSelect/ElOption`，供 Sizes）、`@element-plus/components/input`（`ElInput`，供 Jumper）、`lodash-unified`（`isEqual`）。
  - 被谁使用：被 `Table` 等组件内部使用；样式依赖 `select/style`、`input/style`。
- **关键交互**：v-model 双写（`current-page`/`page-size`）+ 默认值的内部桥接；`layout` 解析为区块并按 `->` 拆分为左右两组；页码折叠算法（`Pager`）处理 `showPrevMore/showNextMore`。

## 二、技术架构与实现设计

核心文件 `pagination.ts`（`defineComponent`，渲染函数式 `setup` 返回 `() => VNode`）：
1. **桥接双向绑定**：`isAbsent = v => typeof v !== 'number'`。
   - `innerPageSize`/`innerCurrentPage` ref 持有内部值（来自 `defaultXxx`）。
   - `pageSizeBridge`/`currentPageBridge` 计算属性：`get` 优先取 prop 否则内部值；`set` 写入内部值（若 prop 缺席）并发射 `update:`/`change` 事件（仅当监听器存在时发射）。
   - `pageCountBridge`：`pageCount` 直接优先，否则 `Math.max(1, ceil(total/pageSize))`。
   - `assertValidUsage`：校验「必须给 total 或 pageCount」「受控 prop 必须有对应 update 监听器」「含 sizes 时 pageCount/pageSize 的监听要求」，不合法时 `debugWarn` 并返回 `null`（渲染空）。
2. **布局编排**：`TEMPLATE_MAP` 映射各 layout key 到对应子组件 VNode；`components = layout.split(',').map(trim)`；遇 `->` 切换 `haveRightWrapper` 将后续区块放入 `rightWrapperChildren`；首/尾元素加 `is-first/is-last`。
3. **事件**：`prev/next` 修改 `currentPageBridge`（内部已 clamp 到 `[1, pageCount]`）；`handleCurrentChange`/`handleSizeChange` 由子组件经 `provide` 的 `elPaginationKey` 回调触发。
4. **子组件协作**（均通过 `usePagination()` 注入或 props 通信）：
   - `pager.ts/vue`：核心**页码折叠算法**。依据 `currentPage/pagerCount/pageCount` 计算 `showPrevMore/showNextMore` 及中间页码数组 `pagers`；点击 `more` 时按 `pagerCount-2` 偏移跳转；`onEnter`/`onPagerClick` 处理键盘与鼠标选中。`watch` 同步 `quickPrev/NextHover` 状态。
   - `sizes.ts/vue`：封装 `ElSelect` + `ElOption`，`handleChange` → `pagination.handleSizeChange`；监听 `pageSizes` 变化自动纠正当前 pageSize。
   - `jumper.ts/vue`：封装 `ElInput(type=number)`，`handleChange` → `changeEvent` 跳转并清空临时输入。
   - `prev.ts/vue`、`next.ts/vue`：按钮，`internalDisabled` 由 `currentPage<=1` 或 `>=pageCount` 推导；`next` 默认 `pageCount=50` 仅为占位类型默认值。
   - `total.ts/vue`：展示「共 X 条」。
5. `constants.ts`：`elPaginationKey` 注入上下文 `{ currentPage, pageCount, disabled, changeEvent, handleSizeChange }`；`usePagination.ts` 供子组件 `inject`。

设计模式：**受控/非受控桥接 + 组合子组件 + provide/inject 事件总线 + 渲染函数布局编排**。

## 三、逻辑严密性评估

- **正确性**：页码折叠算法覆盖「仅前省略 / 仅后省略 / 前后都省略 / 都不省略」四种情形，边界 `pageCount>0`、页码 clamp 正确；`currentPageBridge` set 中 `clamp` 到 `[1, pageCount]` 防止越界。
- **边界处理**
  - 受控用法强制要求 update 监听器（否则 `assertValidUsage=false` 不渲染），避免「只传 `:current-page` 不监听」的静默失效。
  - `watch(pageCountBridge)`：总页数变小后自动把当前页收敛到新 `pageCount`。
  - `pagerCount` validator 限制为 5~21 的奇数，保证折叠偏移计算（半值）为整数。
- **潜在问题**
  - `assertValidUsage` 静态校验在 `setup` 计算，但 `props.total` 等若异步变化，已通过的校验不会重新拦截；不过运行时 `clamp` 已兜底。
  - `next.ts` 的 `pageCount` 默认 `50` 只是 `buildProps` 的类型默认值（实际由父级传入），但若独立使用不传 `pageCount` 会显示 `disabled` 计算异常——属于「不可独立使用」的隐式约束，文档已约定需配合。
  - `change` 事件用 `flush:'post'` 的 `watch([currentPageBridge, pageSizeBridge])` 发射，确保 DOM/桥接更新后再通知，时序合理。
  - `small` 与 `size` 并存（已标记弃用），迁移到 `size` 后行为一致。
- **结论**：实现严谨、边界考虑充分，是 EP 中较复杂的受控组件典范，无需修改。

## 附：分析文件清单
- `packages/components/pagination/index.ts`
- `packages/components/pagination/src/constants.ts`
- `packages/components/pagination/src/pagination.ts`
- `packages/components/pagination/src/usePagination.ts`
- `packages/components/pagination/src/components/prev.ts`
- `packages/components/pagination/src/components/prev.vue`
- `packages/components/pagination/src/components/next.ts`
- `packages/components/pagination/src/components/next.vue`
- `packages/components/pagination/src/components/pager.ts`
- `packages/components/pagination/src/components/pager.vue`
- `packages/components/pagination/src/components/sizes.ts`
- `packages/components/pagination/src/components/sizes.vue`
- `packages/components/pagination/src/components/jumper.ts`
- `packages/components/pagination/src/components/jumper.vue`
- `packages/components/pagination/src/components/total.ts`
- `packages/components/pagination/src/components/total.vue`
- `packages/components/pagination/style/index.ts`
- `packages/components/pagination/style/css.ts`

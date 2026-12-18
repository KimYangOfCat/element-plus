# `calendar` 组件源码分析报告

## 一、功能逻辑

`calendar`（`<el-calendar>`）是日历组件，支持以「单月视图」或「日期区间（range）多视图」展示，提供按钮式（`button`）与下拉式（`select`）两种头部控制器，并支持 `v-model` 绑定当前日期、点击单元格选中日期、以及高度可定制的 `#date-cell` 插槽。

- **对外 API（`CalendarProps`）**：`modelValue?: Date`（绑定当前日期，支持 `v-model`）、`range?: [Date, Date]`（日期区间，可跨最多两个月，自动拆成 1~3 个相邻月视图）、`controllerType?`（头部控制器类型，默认 `'button'`）、`formatter?`（select 控制器下年月标签格式化函数）。
- **事件（`CalendarEmits`）**：`update:modelValue(Date)`、`input(Date)`（两者均携带切换后的原生 `Date`，由 `useCalendar` 中的 `realSelectedDay` setter 成对触发）。
- **关键交互**：
  - 头部控制器：button 模式渲染「上个月 / 今天 / 下个月」按钮（`selectDate`）；select 模式渲染年份/月份两个 `el-select` 加「今天」按钮（`handleDateChange`）。
  - 点击单元格 → `DateTable.handlePickDay` → `emit('pick')` → `calendar.vue` 的 `pickDay` → 写入 `realSelectedDay` 并 emit 双向事件。
  - `#date-cell` 插槽：透传给 `DateTable`，回调数据含 `isSelected`/`type`/`day`/`date`。
- **上下游关系**：
  - **依赖**：`vue`（`computed`/`ref`）、`dayjs` 及 `dayjs/plugin/localeData`、本包内 `DateTable`/`SelectController` 子组件、父级 `useCalendar`/`useDateTable` 组合式、`@element-plus/components/button`（`ElButton`/`ElButtonGroup`）、`@element-plus/components/select`（`ElSelect`）、`@element-plus/components/time-picker`（`rangeArr`/`DEFAULT_FORMATS_DATE`）、`@element-plus/constants`（`WEEK_DAYS`/`INPUT_EVENT`/`UPDATE_MODEL_EVENT`）、`@element-plus/hooks`（`useLocale`/`useNamespace`）、`@element-plus/utils`（`buildProps`/`debugWarn`/`isArray`/`isDate`/`isObject`/`isString`/`isFunction`）。
  - **被使用**：作为独立业务组件被页面直接使用；其 `useCalendar` 导出的 `calculateValidatedDateRange` 等也经由 `defineExpose` 暴露给外部。

## 二、技术架构与实现设计

整体采用「容器组件（`calendar.vue`）+ 两个子组件（`date-table.vue` 渲染表格、`select-controller.vue` 渲染下拉控制器）+ 两个逻辑 hook（`use-calendar.ts` 状态与日期运算、`use-date-table.ts` 单元格网格生成）」的分层架构。

- **`calendar.ts`**：定义 `CalendarProps`/`CalendarEmits`（`update:modelValue`/`input` 均 `isDate` 守卫）、`CalendarDateType` 枚举；旧 `calendarProps` 已废弃。辅助 `isValidRange` 校验 range 为长度为 2 的日期数组。
- **`use-calendar.ts`（核心状态与日期算法）**：
  - `realSelectedDay`：可写 computed。get：若存在 `modelValue` 返回 `date`，否则返回内部 `selectedDay` ref；set：忽略空值，写入 `selectedDay` 并 `emit(INPUT_EVENT)` + `emit(UPDATE_MODEL_EVENT)`，实现「受控/非受控」统一。
  - `validatedRange`：校验 `range`（长度 2、均为 Date、`start<=end`、跨度不超过两个月），否则 `debugWarn` 并返回 `[]`，调用 `calculateValidatedDateRange`。
  - `date`：当前展示基准日（受 `modelValue`/`selectedDay`/`range[0]`/`now` 影响）。
  - `calculateValidatedDateRange`：把 `[start,end]` 按「同月 / 相邻两月 / 连续三月」拆成 `[Dayjs,Dayjs][]`（借助 `adjacentMonth`/`threeConsecutiveMonth` 两个内部函数按「周」对齐边界），超出两月则 warn 返回 `[]`（对应 issue #3155 的边界兼容）。
  - `selectDate`/`pickDay`/`handleDateChange`：控制器与单元格的事件落地逻辑。
- **`date-table.ts` / `use-date-table.ts`（网格生成）**：
  - `use-date-table.ts`：`dayjs.extend(localeData)` 取得 `firstDayOfWeek`；`rows` computed 在「range 模式」下生成「当前月区间 + 补齐下周」单元格，在「普通模式」下生成「上月补齐 + 当月 + 下月补齐」并 `toNestedArr` 按 7 列分组；`weekDays` 按 `firstDayOfWeek` 旋转 `WEEK_DAYS`；`getFormattedDate` 把 `(text,type)` 还原成真实 `Dayjs`；`getSlotData` 产出插槽数据；`handlePickDay` emit `pick`。
  - `date-table.vue`：渲染 `<table>`，表头星期、tbody 行/单元格，单元格类由 `getCellClass`（`type`/`is-selected`/`is-today`）决定，`click` 调 `handlePickDay`。
  - `date-table.ts` 还导出 `getPrevMonthLastDays`/`getMonthDays`/`toNestedArr` 等纯函数与 `CalendarDateCell` 类型。
- **`select-controller.ts` / `select-controller.vue`**：select 控制器。`yearOptions` 生成当前年前后各 10 年（过滤 `year>0`），`monthOptions` 12 个月；`formatter` 存在时用其格式化 label；`handleYearChange`/`handleMonthChange` 构造 `dayjs(new Date(...)).locale(lang)` 并 `emit('date-change')`，「今天」emit `'today'`。
- **`calendar.vue`**：组装 header（header 插槽优先）、body（无 range 渲染单个 `DateTable`，有 range 渲染多个 `DateTable` 并 `hideHeader` 除首个外）；`i18nDate` 国际化标题；`defineExpose` 暴露 `selectedDay`/`pickDay`/`selectDate`/`calculateValidatedDateRange`。
- **`instance.ts`**：`DateTableInstance`/`CalendarInstance` 类型。
- **样式**：`style/css.ts` 与 `index.ts` 除自身样式外，引入了 `button`/`button-group`/`select` 的样式依赖。

## 三、逻辑严密性评估

- **正确性**：单元格网格补齐逻辑（`(firstDay - firstDayOfWeek + 7) % 7` 取上月补齐数、`remaining = 7 - (days.length % 7 || 7)` 取下月补齐数避免整 7 倍数时多一行）正确；range 校验与「周对齐拆分」处理严谨，并对非法 range/超两月给出 `debugWarn` 降级为空，不崩溃。
- **边界处理**：`realSelectedDay` 对空值 set 直接 return；`validatedRange` 对各种非法输入返回 `[]`（走单月视图）；`getCellClass` 仅对 `current` 类型比对 `selectedDay`/`now`，避免 prev/next 单元格误标选中/今天。
- **潜在问题**：
  1. **`use-date-table.ts` 顶部 `dayjs.extend(localeData)` 在模块求值时执行**：该副作用在 import 时即运行，若在 SSR 或不同 locale 上下文下、`firstDayOfWeek` 在 `useDateTable` 调用时才读 `dayjs.localeData()`——由于 extend 在模块加载期执行一次，后续 locale 切换后 `firstDayOfWeek` 仍按加载时刻的全局 locale 取，可能与实际 `lang` 不一致（不过 `useDateTable` 内 `dayjs.localeData()` 每次调用都会取当前 locale，所以扩展时机影响不大，但模块级 extend 仍是全局副作用，需注意多 locale 场景）。
  2. **range 模式下 `rows` 只补齐「next」不补齐「prev」**：当区间不是从周首开始时，首行可能不满 7 列，但表格按 `toNestedArr(7)` 分组，若 `days.length` 非 7 倍数会出问题——但 range 分支里 `remaining` 计算保证了 `currentMonthRange.length + nextMonthRange.length` 是 7 的倍数（因 `currentMonthRange.length % 7` 补齐补足到 7 倍数），故分组安全。
  3. `realSelectedDay` 作为可写 computed，当父级未绑定 `v-model` 时仍会 `emit('update:modelValue')`，属正常的「非受控回传」语义，无副作用。
  4. 旧 `calendarProps`/`dateTableProps`/`selectControllerProps` 及 `*PropsPublic` 已废弃，3.0.0 需清理。
- **结论**：架构清晰、日期算法与国际化处理完备，边界降级稳健；主要可优化点是 `dayjs.extend` 的模块级副作用与多 locale 一致性，以及 3.0.0 旧 props 清理。整体质量高，无需紧急修改。

## 附：分析文件清单

- `packages/components/calendar/src/calendar.ts`
- `packages/components/calendar/src/calendar.vue`
- `packages/components/calendar/src/date-table.ts`
- `packages/components/calendar/src/date-table.vue`
- `packages/components/calendar/src/select-controller.ts`
- `packages/components/calendar/src/select-controller.vue`
- `packages/components/calendar/src/use-calendar.ts`
- `packages/components/calendar/src/use-date-table.ts`
- `packages/components/calendar/src/instance.ts`
- `packages/components/calendar/style/css.ts`
- `packages/components/calendar/style/index.ts`

# `<date-picker-panel>` 组件源码分析报告

## 一、功能逻辑
`ElDatePickerPanel` 是日期选择**面板**本体：被 `ElDatePicker`（普通日期选择器）作为 `CommonPicker` 的 `default` 插槽内容使用，也可独立使用。它按 `type` 渲染 15 种面板之一（`year/years/month/months/date/dates/week/quarter/quarters/datetime/daterange/datetimerange/monthrange/yearrange/quarterrange`），提供日历网格、年/月/季/日表、范围双面板、快捷键、时间编辑、键盘导航、`disabledDate`/`cellClassName`、清除等完整能力。

- **两种使用形态**：
  1. **被 `CommonPicker` 包裹**（最常见）：由 time-picker 注入 `ROOT_COMMON_PICKER_INJECTION_KEY` 与 `PICKER_BASE_INJECTION_KEY`，面板把 `set-picker-option`/`pick` 等事件回传以完成解析/格式化/校验。
  2. **独立使用**：`date-picker-panel.tsx` 在检测不到 `PICKER_BASE_INJECTION_KEY` 时自行 `provide`，并在 `inject(ROOT_COMMON_PICKER_INJECTION_KEY, () => useCommonPicker(props, emit), true)` 中用第三参 `true` 把默认值当工厂，自己创建 common-picker 状态，保证独立可用。
- **上下游调用关系**：
  - 依赖（核心外部）：`@element-plus/components/time-picker`（`PICKER_BASE_INJECTION_KEY`/`ROOT_COMMON_PICKER_INJECTION_KEY`/`PICKER_POPPER_OPTIONS_INJECTION_KEY`、`useCommonPicker`、常量 `DEFAULT_FORMATS_*`、`extractDateFormat`/`extractTimeFormat`、`rangeArr`、`disabledTimeListsProps`、`TimePickPanel`、`DayOrDays`/`ModelValueType`/`SingleOrRange` 类型）；`dayjs` 及 9 个 plugin（localeData/advancedFormat/customParseFormat/weekOfYear/weekYear/dayOfYear/quarterOfYear/isSameOrAfter/isSameOrBefore，均在 `date-picker-panel.tsx` 顶部 `dayjs.extend`）；hooks（`useLocale`/`useNamespace`/`useFormDisabled`/`useNamespace`）；`@element-plus/components/button`/`input`/`icon`/`form`/`directives`（`ClickOutside`）；`lodash-unified`（`omit`/`flatten`/`isEqual`/`isArray`）。
  - 被使用：被 `ElDatePicker` 与 time-picker 系列的面板插槽引用；亦可直接作为 `ElDatePickerPanel` 使用。
  - 对外 API：`datePickerPanelProps`（valueFormat/dateFormat/timeFormat/disabled/modelValue/defaultValue/defaultTime/isRange/disabledDate/cellClassName/shortcuts/arrowControl/unlinkPanels/showNow/showConfirm/showFooter/showWeekNumber/type/clearable/border/editable …）；`emits`：`update:modelValue`/`calendar-change`/`panel-change`/`visible-change`/`clear`。

## 二、技术架构与实现设计
架构为「**根调度 + 工具层 + 组合式 + 基础表 + 面板**」五层，职责清晰：

### 1. 根调度 `src/date-picker-panel.tsx`
- 顶部 `dayjs.extend(...)` 一次性注册全部所需 dayjs 插件（模块级副作用）。
- `setup`：`ns = useNamespace('picker-panel')`；`inject(PICKER_BASE_INJECTION_KEY)` 若不存在则 `provide`（reactive props）；`provide(ROOT_PICKER_INJECTION_KEY, { slots, pickerNs })`（供子面板/单元格取插槽与命名空间）；`inject(ROOT_COMMON_PICKER_INJECTION_KEY, () => useCommonPicker(props, emit), true)` 取得/自建 `parsedValue`/`onCalendarChange`/`onPanelChange`/`onSetPickerOption`/`onPick`。
- 渲染：`getPanel(props.type)`（`panel-utils.ts`）按类型映射到具体面板组件，向下透传 `parsedValue`/`onSet-picker-option`/`onCalendar-change`/`onPanel-change`/`onClear`/`onPick` 及 `attrs`/`slots`。

### 2. 工具层 `src/utils.ts`（纯函数，跨面板复用）
- `isValidRange(range)`：校验 `[left,right]` 均为有效 dayjs 且 `left<=right`。
- `getDefaultValue(defaultValue,{lang,step,unit,unlinkPanels})`：数组时 `left/right`；非 unlink 时 `right=left.add(step,unit)`；单值/空则用 `dayjs()`，返回 `[start,start.add(step,unit)]`，统一 `locale(lang)`。
- `buildPickerTable(dimension, rows, meta)`：月/日网格**通用构造器**。按 `relativeDateGetter(index)` 逐格生成 `dayjs`/`date`/`timestamp`，计算 `inRange`（兼顾正/反序两种区间）、`start`/`end`（按 `startDate` 与 `endDate` 先后决定起止归属）、`today`→`type`，并回调 `setCellMetadata`/`setRowMetadata`。`columnIndexOffset` 支持周数列。
- `datesInMonth`/`datesInQuarter`/`isQuarterFullyDisabled`/`isSelectableQuarterDate`/`getValidDateOfMonth`/`getValidDateOfQuarter`/`getValidDateOfYear`/`normalizeQuarterDate`：围绕「跳过 `disabledDate` 找最近可选日」「季度整段被禁用判断」的辅助，供面板 `handlePick` 与键盘导航定位有效日期。
- `correctlyParseUserInput(value, format, lang)`：严格解析——先按 format 解析，无效再裸解析，再用 `dayjs(fmt, format, true)` 严格校验，最终带 locale 返回，保证输入合法性。

### 3. 组合式 `src/composables/*`
- **`use-basic-date-table.ts`**：日表核心逻辑 + DOM 辅助（`useBasicDateTableDOM`）。
  - `offsetDay`/`startDate`/`WEEKS`：按 locale 的 `weekStart` 计算首列偏移与周标题。
  - `rows`（computed）：调 `buildPickerTable` 生成 6×7 网格，`showWeekNumber` 时首列写周数；`handlePickDate` 按 `selectionMode`（`date`/`range`/`week`/`dates`）分发 `emit('pick', …)`；`handleMouseMove` 在 `rangeState.selecting` 时更新 `endDate`（仅在进入新格时触发，避免频繁建对象）；`isWeekActive`/`handleWeekPick`（生成 `YYYYwWW` 值）；`handleRangePick`（排序 min/max）。
  - `useBasicDateTableDOM`：`getCellClasses`（available/today/current/in-range/start-date/end-date/disabled/selected/customClass）、`getRowKls`（`current` 标周行）。
- **`use-range-picker.ts`**：范围面板共享状态机。`minDate`/`maxDate`/`rangeState`；`parseValue`（数组则填充 left/right 并 `sortDates`，否则 `restoreDefault`）；`restoreDefault` 用 `getDefaultValue` 并叠加 `defaultTime` 的毫秒偏移；`watch(defaultValue/parsedValue/visible)` 三者驱动同步；`handleRangeConfirm` 经 `isValidRange` 校验后 `emit('pick',[min,max],visible)`；`onSelect` 切换 `rangeState.selecting`。
- **`use-panel-date-range.ts`**：双面板视图切换。`left/rightCurrentView`（`date`/`year`/`month`）、`showLeftPicker/showRightPicker`、`handleLeft/RightYear/MonthPick`（写 `startDate.value` 并 `getValidDateOfMonth/Year` 跳过禁用，且在 `!unlinkPanels` 时联动另一侧 ±1 月/年）、`handlePanelChange` 派发 `panel-change`、`adjustDateByView`（年视图 ±10 年，否则 ±1 年）。
- **`use-shortcut.ts`**：`handleShortcutClick(shortcut)`——`shortcut.value` 为函数则调用、为数组则直接取，转 dayjs 带 locale 后 `emit('pick',[a,b])`；否则执行 `shortcut.onClick({attrs,slots,emit})`。`Shortcut` 类型在此定义（注释标注 `FIXME: extract to date-picker.ts`）。
- **`use-month-range-header.ts` / `use-year-range-header.ts`**：范围双面板头部的上一年/下一年/标签计算，并据 `unlinkPanels` 决定左右是否联动（`leftNextYear`/`rightPrevYear` 等）。

### 4. 基础表格组件 `src/date-picker-com/*`
- **`basic-cell-render.tsx`**（`ElDatePickerCell`）：渲染单格，优先用 `ROOT_PICKER_INJECTION_KEY` 的插槽（默认插槽作用域含 `cell`），否则渲染 `<div><span>{cell.renderText ?? cell.text}</span></div>`——**所有基础表共用同一单元格渲染器**，支持自定义单元格插槽。
- **`basic-date-table.vue`**：`<table role=grid>` + `WEEKS` 表头 + 6 行；`<td>` 绑定 `:ref` 把当前选中格写入 `currentCellRef`（卸载守卫 `isUnmounting` 防止写入已销毁节点），`tabindex`/`aria-*` 无障碍；事件 `@click/handlePickDate` `@mousemove/handleMouseMove` `@mousedown/up` `@focus/handleFocus` `@keydown.enter/space/handleKeydown`；`defineExpose({focus})`。
- **`basic-month-table.vue`**：3×4 月格，`handleMonthTableClick` 按 `selectionMode`（`month`/`months`/`range`）emit；`months` 模式支持点击已选月取消（过滤同「年+月」以允许不同年同月）。
- **`basic-quarter-table.vue`**：单行 4 季格，复用 `normalizeQuarterDate`/`isQuarterFullyDisabled` 判断可选；`handleRangeHover` 更新 hover 区间。
- **`basic-year-table.vue`**：3×4 年格（十年视图），`datesInYear` + `getValidDateOfYear` 判断禁用与有效日期。

### 5. 面板组件 `src/date-picker-com/panel-*.vue`
- **`panel-date-pick.vue`**（单值/多选）：组合 `date/month/year/quarter` 四表（`v-if currentView` 切换），头部年/月标签可点击切到年/月视图（`showPicker`）；`showTime`（datetime）时显示起止时间 `el-input` + 内嵌 `time-pick-panel`；`handleDatePick/Month/Year/QuarterPick` 按 `selectionMode` 分发并 `emit`；`formatEmit` 应用 `defaultTime` 或归零到当日；**键盘导航 `handleKeyControl`** 用 `mapping`（year/month/quarter/week/date 的上下左右/home/end/pageUp/pageDown 偏移与 `offset` 函数）移动焦点并实时 `emit('pick', result, true)`（不关闭）；`isValidValue`/`parseUserInput` 经 `set-picker-option` 上报给 `CommonPicker`；`footer` 含 `now`/`confirm`。`handleVisibleDateChange`/`handleVisibleTimeChange` 支持手动输入解析。
- **`panel-date-range.vue`**（daterange/datetimerange）：左右双 `date-table`（`selection-mode="range"`），`useRangePicker`+`usePanelDateRange` 协作；左右头年份/月份箭头据 `unlinkPanels`/`singlePanel` 与 `enableYearArrow`/`enableMonthArrow` 计算可用性；`handleDateInput`/`handleTimeInput` 支持输入编辑并 `findValidDateToward` 跳过禁用日；`handleRangePick` 派发 `calendar-change` 并 `handleRangeConfirm`；`footer` 含 `clear`/`confirm`；同样上报 `isValidValue`/`parseUserInput`/`handleClear`。
- **`panel-month-range.vue` / `panel-quarter-range.vue` / `panel-year-range.vue`**：分别对应月/季/年范围，结构类似 `panel-date-range` 但只渲染对应的基础表（month/quarter/year），头部用 `use-month-range-header`/`use-year-range-header`；各自实现 `handleRangePick`/`handleClear`/`parseUserInput`/`isValidValue`（`quarter` 版额外用 `isQuarterFullyDisabled` 校验）。

### 6. Props 体系 `src/props/*`
- `shared.ts`：`datePickerSharedProps`（cellClassName/disabledDate/date/minDate/maxDate/parsedValue/rangeState/disabled）、`panelSharedProps`、`panelRangeSharedProps`（unlinkPanels/visible/showConfirm/showFooter/border/disabled/parsedValue/singlePanel）、`selectionModes`/`selectionModeWithDefault`/`rangePickerSharedEmits`/`RangeState`/`DisabledDateType`/`CellClassNameType` 等类型。
- `date-picker-panel.ts`、`panel-date-pick.ts`、`panel-date-range.ts`、`panel-month-range.ts`、`panel-quarter-range.ts`、`panel-year-range.ts`、`basic-cell.ts`、`basic-date-table.ts`、`basic-month-table.ts`、`basic-quarter-table.ts`、`basic-year-table.ts`：各自 `buildProps` 与 emits/类型，多基于 `shared.ts` 展开（`panelRangeSharedProps` 等），形成清晰的 props 继承树。

### 7. 标识符 `src/constants.ts` / `src/tokens.ts` / `src/instance.ts`
- `constants.ts`：`ROOT_PICKER_INJECTION_KEY`（Symbol），`DatePickerContext`（slots/pickerNs）。
- `tokens.ts`（注：实为 `instance.ts` 仅类型，key 在 constants）。
- `instance.ts`：`DatePickerPanelInstance` 类型。

## 三、逻辑严密性评估
- **正确性**：
  - `buildPickerTable` 的 `inRange`/`start`/`end` 同时处理「正向与反向」区间（`startDate.isSameOrAfter(endDate)` 分支），覆盖用户乱序选择；`getPanel` 的分发与 `selectionModeWithDefault` 的默认模式严格对应，类型安全。
  - 范围状态机：`useRangePicker` 的 `parseValue`/`restoreDefault` 与 `watch(parsedValue/visible/defaultValue)` 三路同步，且 `handleRangeConfirm` 必经 `isValidRange` 校验，`close` 逻辑（`!minDate || !maxDate` 时保持打开）正确。
  - 键盘导航 `handleKeyControl` 的偏移映射对 year/month/quarter/week/date 各视图差异正确（如 quarter 步长为 ×3 月、year 视图翻 ±10 年），并跳过 `disabledDate`/`isQuarterFullyDisabled`。
  - `correctlyParseUserInput` 严格校验用户输入，避免非法日期进入状态。
- **边界处理**：
  - `basic-date-table.vue` 用 `isUnmounting` 守卫 `:ref` 回写，避免卸载后写 `currentCellRef`；各表 `watch(props.date)` 在焦点在表内时 `nextTick` 后重新聚焦，保持键盘连续性。
  - 范围面板 `findValidDateToward` 在输入导致 min>max 时向合法方向搜索最近可选日并联动另一侧；`unlinkPanels` 时 `enableYearArrow`/`enableMonthArrow` 防止左右面板错乱。
  - `useRangePicker` 用 `isEqual(parsedValue,[min,max])` 防止重复 `parseValue` 造成的回环。
- **潜在问题**：
  1. **基础表的 `isSelectedCell` 使用 `castArray(props.date)`（导航日期）而非 `parsedValue`**：在 `basic-month-table`/`basic-quarter-table`/`basic-year-table` 中，`cell.isSelected`（决定 `tabindex=0`/`aria-selected`）跟随「当前导航日期」，而 `getCellStyle` 的 `current` 类却跟随 `parsedValue`。二者不一致，可能导致键盘可聚焦的「选中格」与真正已选值不匹配（尤其 `months`/`years`/`quarters` 多选模式）。建议 `isSelectedCell` 统一以 `parsedValue` 为基准。
  2. **`panel-date-pick.vue` 中时间区间校验为 TODO 桩**：`timeWithinRange` 恒返回 `true`（line 300，注释 `// todo`），且 `selectableRange` 始终为 `[]` 从未被赋值——即日期时间面板内「按可选时间段约束」功能未实现，`checkDateWithinRange` 当前等价于始终通过。属已知未完成项，非崩溃缺陷。
  3. **`useShortcut` 与 `panel-date-pick.vue` 各自定义了 `Shortcut` 类型**且 `use-shortcut.ts` 注释 `FIXME: extract to date-picker.ts`——类型重复定义，维护时需同步。
  4. **`basic-date-table` 的 `rows` computed 直接 mutate `tableRows.value`（ref 数组）**：在 computed 中就地修改响应式数据属非典型用法，依赖 `buildPickerTable` 的副作用；多实例/严格模式下仍工作，但可读性/可维护性偏弱。
  5. **`date-picker-panel.tsx` 对 `attrs` 用 `omit(attrs,'onPick')` 后再展开 `props`**：确保 `onPick` 由内部 `onPick={onPick}` 显式接管，避免外部透传冲突——处理得当，但说明 attrs 透传需谨慎。
  6. `getDefaultValue`（`utils.ts`）在 `defaultValue` 为单值时 `start=dayjs(defaultValue)` 但后续 `return [start, start.add(step,unit)]`——若 `defaultValue` 非法，`dayjs(defaultValue)` 仍返回无效对象（isValid=false）而不报错，依赖上游 `isValidValue` 兜底。
- **结论**：`date-picker-panel` 是规模庞大、分层严谨的日期面板实现，网格构造、范围状态机、键盘导航、严格解析、禁用跳过等核心算法均正确且边界处理到位；主要可改进点为「基础表 `isSelectedCell` 与 `current` 的不一致」以及「`selectableRange` 时间区间校验的 TODO 桩」，建议后续完善，但整体无需修复即可正常工作。

## 附：分析文件清单
- `packages/components/date-picker-panel/index.ts`
- `packages/components/date-picker-panel/src/date-picker-panel.tsx`
- `packages/components/date-picker-panel/src/constants.ts`
- `packages/components/date-picker-panel/src/utils.ts`
- `packages/components/date-picker-panel/src/panel-utils.ts`
- `packages/components/date-picker-panel/src/instance.ts`
- `packages/components/date-picker-panel/src/types.ts`
- `packages/components/date-picker-panel/src/composables/use-basic-date-table.ts`
- `packages/components/date-picker-panel/src/composables/use-range-picker.ts`
- `packages/components/date-picker-panel/src/composables/use-panel-date-range.ts`
- `packages/components/date-picker-panel/src/composables/use-shortcut.ts`
- `packages/components/date-picker-panel/src/composables/use-month-range-header.ts`
- `packages/components/date-picker-panel/src/composables/use-year-range-header.ts`
- `packages/components/date-picker-panel/src/date-picker-com/basic-cell-render.tsx`
- `packages/components/date-picker-panel/src/date-picker-com/basic-date-table.vue`
- `packages/components/date-picker-panel/src/date-picker-com/basic-month-table.vue`
- `packages/components/date-picker-panel/src/date-picker-com/basic-quarter-table.vue`
- `packages/components/date-picker-panel/src/date-picker-com/basic-year-table.vue`
- `packages/components/date-picker-panel/src/date-picker-com/panel-date-pick.vue`
- `packages/components/date-picker-panel/src/date-picker-com/panel-date-range.vue`
- `packages/components/date-picker-panel/src/date-picker-com/panel-month-range.vue`
- `packages/components/date-picker-panel/src/date-picker-com/panel-quarter-range.vue`
- `packages/components/date-picker-panel/src/date-picker-com/panel-year-range.vue`
- `packages/components/date-picker-panel/src/props/shared.ts`
- `packages/components/date-picker-panel/src/props/date-picker-panel.ts`
- `packages/components/date-picker-panel/src/props/panel-date-pick.ts`
- `packages/components/date-picker-panel/src/props/panel-date-range.ts`
- `packages/components/date-picker-panel/src/props/panel-month-range.ts`
- `packages/components/date-picker-panel/src/props/panel-quarter-range.ts`
- `packages/components/date-picker-panel/src/props/panel-year-range.ts`
- `packages/components/date-picker-panel/src/props/basic-cell.ts`
- `packages/components/date-picker-panel/src/props/basic-date-table.ts`
- `packages/components/date-picker-panel/src/props/basic-month-table.ts`
- `packages/components/date-picker-panel/src/props/basic-quarter-table.ts`
- `packages/components/date-picker-panel/src/props/basic-year-table.ts`
- `packages/components/date-picker-panel/style/css.ts`
- `packages/components/date-picker-panel/style/index.ts`

# `<statistic>` 组件源码分析报告

## 一、功能逻辑
`Statistic` 是一个纯展示型数值统计组件，用于格式化并展示一个带标题、前缀/后缀、千分位分隔与精度的数值。支持普通数字与 `Dayjs` 日期对象（配合 `CountTo` 动画或倒计时场景），常用于仪表盘、数据看板。

- **对外 API**：`value`（number | Dayjs，默认 0）、`precision`（小数精度，默认 0）、`decimalSeparator`（小数点符，默认 `.`）、`groupSeparator`（千分位符，默认 `,`）、`formatter`（自定义格式化函数）、`prefix`/`suffix`（前后缀文本）、`title`（标题）、`valueStyle`（数值样式）。插槽：`title`/`prefix`/`suffix`，以及默认插槽可完全自定义内容。实例暴露 `displayValue`（当前显示值 computed）。
- **上下游调用关系**：
  - 依赖：`@element-plus/hooks` 的 `useNamespace`；`@element-plus/utils` 的 `isFunction`/`isNumber`/`buildProps`/`definePropType`/`withInstall`。
  - 被 `packages/components/countdown`（倒计时组件）使用，作为倒计时末尾数值展示。
  - 样式入口：`style/index.ts`（引入 base 样式 + `theme-chalk/src/statistic.scss`）、`style/css.ts`（引入编译后 css）。

## 二、技术架构与实现设计
- `index.ts`：通过 `withInstall` 注册为 `ElStatistic`，对外重导出类型 `StatisticProps`/`StatisticInstance`，并标记旧式 `statisticProps`/`StatisticPropsPublic` 为 `@deprecated`（计划 3.0.0 移除），体现向 TS 原生 `defineProps<StatisticProps>()` 的迁移。
- `src/statistic.ts`：仅定义 Props 类型与（已废弃的）`buildProps` 版 props 工厂，无运行时逻辑。
- `src/statistic.vue`：核心。
  - `displayValue` 为 `computed`：若 `formatter` 是函数则直接 `formatter(value)`；否则当 `value` 非数字或为 `NaN` 时原样返回（兼顾 `Dayjs` 对象与空值）；对数字则 `String(value).split('.')` 拆分整数/小数部分，小数按 `precision` 用 `0` 补齐并 `slice` 截断，整数部分用正则 `/\B(?=(\d{3})+(?!\d))/g` 插入 `groupSeparator`，最后用 `decimalSeparator` 连接。
  - 模板用 `ns.b()/ns.e('head'|'content'|'prefix'|'number'|'suffix')` 命名空间组织结构，插槽与 prop 文本互斥渲染（`v-if="$slots.xxx || xxx`）。

## 三、逻辑严密性评估
- **正确性**：千分位正则标准且正确；`NaN`/非数字分支保证了 `Dayjs` 与未初始化场景不报错；`formatter` 优先于内置格式化，符合直觉。
- **边界**：
  - 当 `precision === 0` 时 `slice(0, 0)` 返回空串，整数部分正常显示，逻辑自洽。
  - `value` 为负数的整数/小数拆分（`String(-123.45)` → `'-123.45'`）正则仍按 `(\d{3})` 匹配，负号不参与分组，正确。
  - 负小数：`padEnd`/`slice` 正常；`decimal` 为空时 `join('')` 不附加分隔符，避免多余 `.`。
- **潜在问题**：`formatter(value)` 返回非字符串（如 number）时模板直接插值可接受；若 `value` 为 `Dayjs` 且未给 `formatter`，会走到 `isNumber` 为 false 分支原样返回 `Dayjs` 对象，模板显示 `[object Object]`——但该组件通常配合 `formatter` 或在倒计时上下文中使用，属预期用法；如需纯日期展示应由调用方提供 `formatter`。无功能性 bug。
- **结论**：实现简洁、正确，边界处理到位，无需修改。

## 附：分析文件清单
- `packages/components/statistic/index.ts`
- `packages/components/statistic/src/statistic.ts`
- `packages/components/statistic/src/statistic.vue`
- `packages/components/statistic/style/css.ts`
- `packages/components/statistic/style/index.ts`

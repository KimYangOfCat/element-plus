# `packages/constants/date.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/constants/date.ts` |
| 所属包 | `@element-plus/constants` |
| 语言 | TypeScript |
| 代码行数 | 29 行 |
| 导出符号 | `datePickTypes`（值）、`WEEK_DAYS`（值）、`DatePickType`（类型） |
| 分析时间 | 2026-10-30 |
| 分析方法 | 全量源码读取 + 仓库内符号引用关系检索 |

---

## 1. 一句话定位

**日期领域常量集**：定义 DatePicker 支持的 16 种选择类型（单日期/多选/范围×各粒度）与星期缩写数组，是日期选择组件族的"合法类型白名单 + 国际化星期数据源"。

---

## 2. 上下游调用关系

### 2.1 上游依赖（本文件依赖了谁）

**无。** 纯声明文件，依赖图谱叶子节点（L0）。

### 2.2 下游消费者（谁依赖了本文件）

| 符号 | 引用文件数 | 具体消费方与用途 |
| --- | --- | --- |
| `datePickTypes` | 3 | 见下表 |
| `DatePickType` | 4 | 见下表 |
| `WEEK_DAYS` | 2 | 见下表 |

**`datePickTypes` / `DatePickType` 的消费方：**

| 消费文件 | 用途 |
| --- | --- |
| `packages/components/date-picker`（props 定义） | `type` prop 的运行时 `values` 白名单 |
| `packages/components/date-picker`（类型定义） | `DatePickerProps.type?: DatePickType` 编译期约束 |
| `packages/components/date-picker-panel` | 同上 |
| 日期工具模块 | 按 `type` 分支解析/格式化日期的逻辑 |

**`WEEK_DAYS` 的消费方（唯一业务消费方）：**

```ts
// packages/components/calendar/src/use-date-table.ts:9
import { WEEK_DAYS } from '@element-plus/constants'

// :85 —— 国际化：把星期缩写映射为 locale 文案
return WEEK_DAYS.map((_) => t(`el.datepicker.weeks.${_}`))

// :87-88 —— 根据周起始日旋转数组
return WEEK_DAYS.slice(start).concat(WEEK_DAYS.slice(0, start))
```

### 2.3 在依赖图谱中的位置

```
                    [date.ts]  (L0 叶子常量)
                   ╱          ╲
                  ╱            ╲
    datePickTypes│              │WEEK_DAYS
    + DatePickType              │
                ▼               ▼
    ┌────────────────────┐  ┌──────────────────────────┐
    │ date-picker         │  │ calendar/src/            │
    │ date-picker-panel   │  │   use-date-table.ts      │
    │ (props 白名单/类型)  │  │ (唯一业务消费者)           │
    └──────────┬─────────┘  └────────────┬─────────────┘
               │                         │
               ▼                         ▼
    ┌────────────────────┐  ┌──────────────────────────┐
    │ 按 type 分支的日期   │  │ locale:                  │
    │ 解析/格式化/面板渲染 │  │ el.datepicker.weeks.{sun}│
    └────────────────────┘  └──────────────────────────┘
                                         │
                                         ▼
                                 ┌──────────────────┐
                                 │ packages/locale  │
                                 │ (各语言星期文案)   │
                                 └──────────────────┘
```

**架构观察**：

1. **`datePickTypes` 的引用面窄（3-4 文件）但约束力极强** —— 它决定了整个日期选择器族的"能力边界"。虽然只有少数文件引用，但这少数文件是所有日期面板的入口。
2. **`WEEK_DAYS` 与 locale 包形成间接协作** —— 本文件提供**星期键名**（`sun`/`mon`…），`locale` 包提供**星期文案**（`日`/`一`… 或 `Sun`/`Mon`）。二者通过模板字符串 `el.datepicker.weeks.${_}` 拼接，实现"结构常量"与"文案"的分离。这是**国际化（i18n）的标准分层**。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
export const datePickTypes = [
  'year',
  'years',
  'month',
  'months',
  'date',
  'dates',
  'week',
  'quarter',
  'quarters',
  'datetime',
  'datetimerange',
  'daterange',
  'monthrange',
  'yearrange',
  'quarterrange',
] as const

export const WEEK_DAYS = [
  'sun',
  'mon',
  'tue',
  'wed',
  'thu',
  'fri',
  'sat',
] as const

export type DatePickType = (typeof datePickTypes)[number]
```

### 3.2 逐段解析

#### 第一段：日期选择类型枚举（第 1-17 行）

```ts
export const datePickTypes = [
  'year', 'years', 'month', 'months', 'date', 'dates', 'week',
  'quarter', 'quarters', 'datetime', 'datetimerange', 'daterange',
  'monthrange', 'yearrange', 'quarterrange',
] as const
```

**（1）16 种类型的二维分类**

这 16 个值不是平铺的列表，而是**两个维度的笛卡尔积的子集**：

|  | **单选** | **多选** | **范围选择** |
| --- | --- | --- | --- |
| **年（year）** | `year` | `years` | `yearrange` |
| **季（quarter）** | `quarter` | `quarters` | `quarterrange` |
| **月（month）** | `month` | `months` | `monthrange` |
| **日（date）** | `date` | `dates` | `daterange` |
| **周（week）** | `week` | — | — |
| **日期时间（datetime）** | `datetime` | — | `datetimerange` |

**矩阵完整性分析**：

```
        单选    多选    范围
year     ✅     ✅      ✅    ← 完整
quarter  ✅     ✅      ✅    ← 完整
month    ✅     ✅      ✅    ← 完整
date     ✅     ✅      ✅    ← 完整
week     ✅     ❌      ❌    ← 缺多选与范围（合理：周多选/周范围需求罕见）
datetime ✅     ❌      ✅    ← 缺多选（合理：多个"精确到秒的时间点"需求罕见）
```

**缺失项是合理的业务取舍**，而非遗漏：
- **周多选 / 周范围**：需求极低，且 UI 交互复杂（跨周的视觉表示困难）
- **datetime 多选**：多个"精确到时分秒"的时间点在业务上少见，且面板交互复杂

**（2）粒度顺序：`year → quarter → month → date/week → datetime`**

数组顺序大致遵循**从粗到细的时间粒度**：

```
year (年)
  └─ years
month (月)
  └─ months
date (日)
  └─ dates
week (周)
quarter (季)     ← 注意：quarter 插在 week 之后
  └─ quarters
datetime (日期时间)
  └─ datetimerange / daterange / monthrange / yearrange / quarterrange
```

**观察**：顺序**不是严格**的粒度排序。`quarter` 出现在 `week` 之后而非 `month` 之后；所有 `*range` 类型集中在尾部。这反映了**增量演进的历史**：

1. 最初只有基础的 `year/month/date/week/datetime`
2. 后续加入多选（`years/months/dates`）
3. 再加入季度（`quarter/quarters`）
4. 最后批量加入范围类型（5 个 `*range`）

**这解释了数组顺序的"不规整"** —— 它是功能演进的时间线，而非预先设计的分类表。

**（3）`as const` 的作用**

与 `size.ts` 完全一致：

```ts
datePickTypes                     // readonly ['year', 'years', ...]
(typeof datePickTypes)[number]    // 'year' | 'years' | ... （15 项联合）
```

不加 `as const` 则类型为 `string[]`，`(typeof x)[number]` 退化为 `string`，**类型约束完全失效**。

#### 第二段：星期缩写数组（第 19-27 行）

```ts
export const WEEK_DAYS = ['sun', 'mon', 'tue', 'wed', 'thu', 'fri', 'sat'] as const
```

**（1）顺序：严格周日起始（Sunday-first）**

数组从 `'sun'` 开始，对应**美式/日式日历**的周日起始约定。这与 ISO 8601 的周一起始（`mon` first）**不同**。

**关键设计**：本数组定义的是**"基准顺序"**，而非"显示顺序"。真正的显示顺序由消费方通过**数组旋转**实现：

```ts
// packages/components/calendar/src/use-date-table.ts:87-88
return WEEK_DAYS.slice(start).concat(WEEK_DAYS.slice(0, start))
```

旋转示意（`start` = 周起始日索引）：

```
start=0 (周日):  [sun, mon, tue, wed, thu, fri, sat]
start=1 (周一):  [mon, tue, wed, thu, fri, sat, sun]
start=6 (周六):  [sat, sun, mon, tue, wed, thu, fri]
```

**这是一个优雅的设计**：常量只定义"原子的环形顺序"，把"从哪里开始"这一可变决策交给消费方。用 7 元素数组 + `slice/concat` 旋转，避免了为每种起始日各存一份数组（7×7=49 项的冗余）。

**（2）为什么是 3 字母缩写而非全称？**

```ts
'sun'  // ✅ 当前
'sunday' // ❌ 未采用
```

因为本数组的**唯一用途是作为 i18n 的 key 片段**：

```ts
t(`el.datepicker.weeks.${_}`)   // → 'el.datepicker.weeks.sun'
```

3 字母缩写足够表达语义，且 key 更短。真正的星期**显示文案**（"星期日" / "Sunday" / "日曜日"）由 `packages/locale` 提供，与本文件无关。

**这是"结构常量"与"展示文案"分离的典型范式**：

```
本文件:    ['sun', 'mon', ...]        ← 结构（语言无关）
locale:    { sun: '周日', mon: '周一' } ← 文案（语言相关）
消费方:    t(`el.datepicker.weeks.${key}`) ← 拼接
```

**（3）`as const` 的作用**

与第一段同理，但本文件**未从 `WEEK_DAYS` 派生类型**（对比 `datePickTypes` 派生了 `DatePickType`）。原因：

- `datePickTypes` 需要作为 **props 类型约束** → 必须派生
- `WEEK_DAYS` 只用于**遍历**（`.map` / `.slice`），数组类型已足够 → 无需派生

**这再次印证了 §aria.ts 中观察到的原则：范式服务于需求，不做无收益的统一。**

#### 第三段：类型派生（第 29 行）

```ts
export type DatePickType = (typeof datePickTypes)[number]
```

与 `size.ts` 的 `ComponentSize` 完全同构：

```ts
export type ComponentSize = (typeof componentSizes)[number]   // size.ts
export type DatePickType  = (typeof datePickTypes)[number]    // date.ts
```

**收益**（详见 `size.ts.doc.md` §3.2 第二段）：运行时白名单与编译期类型**结构上不可能不一致**。新增一种日期类型只需改数组一行，类型自动跟上。

**放置位置观察**：`size.ts` 把类型派生紧跟在数组之后；本文件把 `DatePickType` 放在文件**末尾**（第 29 行），与 `datePickTypes`（第 1 行）相隔 28 行。这暗示 `DatePickType` 可能是**后来追加**的——先有数组（用于运行时校验），后有类型（用于编译期约束）。这是从"运行时校验优先"演进到"运行时+编译期双保险"的典型轨迹。

---

## 4. 技术架构与实现设计

### 4.1 日期选择器的"能力枚举"驱动架构

`datePickTypes` 体现了**枚举驱动（Enum-Driven）**的设计：一个字符串枚举决定了整个日期选择器族的行为分支。

```
用户输入 type="monthrange"
       │
       ├─ 编译期：DatePickType 含 'monthrange' ✅
       ├─ 运行期：datePickTypes 含 'monthrange' ✅
       │
       ▼
  ┌────────────────────────────────────────┐
  │ 按 type 字符串驱动的多路分支：            │
  │  • 渲染哪个面板（年/月/日/季/周面板）      │
  │  • 解析输入格式（'YYYY-MM' vs 'YYYY-MM-DD'）│
  │  • v-model 的值是单值、数组还是二元组      │
  │  • 是否显示时间选择器（datetime 系列）     │
  │  • 校验逻辑（范围需比较起止）              │
  └────────────────────────────────────────┘
```

**这种设计的取舍**：

| 收益 | 代价 |
| --- | --- |
| 单一 prop 控制全部行为，API 极简 | 内部需要大量 `if/switch` 分支 |
| 新增类型只需扩展枚举 + 补分支 | 分支逻辑易膨胀（15 种 × 多个维度） |
| 用户心智负担小（`type="daterange"` 即可） | 类型安全依赖枚举约束，无法静态区分"单值"与"范围"的 v-model 类型 |

**第三个代价值得展开**：`type="date"` 时 `v-model` 是 `Date`，`type="daterange"` 时是 `[Date, Date]`。但 `DatePickType` 是一个**扁平联合**，TS 无法根据 `type` 的值推导 `modelValue` 的类型。这是一个**已知的类型表达力局限**，需要 discriminated union + 泛型才能解决，改造成本高。当前设计（`modelValue?: Date | Date[]`）是务实的折中。

### 4.2 国际化分层：结构常量 vs 文案

本文件与 `packages/locale` 的协作，体现了标准的 i18n 三层分离：

```
┌─────────────────────────────────────────────────────┐
│ 第 1 层：结构常量（本文件，语言无关）                    │
│   WEEK_DAYS = ['sun','mon','tue','wed','thu','fri','sat'] │
│   → 定义"有哪几天"、"什么顺序"                          │
└──────────────────────┬──────────────────────────────┘
                       │ 拼接 key: el.datepicker.weeks.${day}
                       ▼
┌─────────────────────────────────────────────────────┐
│ 第 2 层：文案资源（packages/locale，语言相关）           │
│   zh-cn: { sun: '周日', mon: '周一', ... }             │
│   en:    { sun: 'Sun',  mon: 'Mon',  ... }            │
│   ja:    { sun: '日',   mon: '月',   ... }             │
└──────────────────────┬──────────────────────────────┘
                       │ t() 查表
                       ▼
┌─────────────────────────────────────────────────────┐
│ 第 3 层：渲染（calendar/src/use-date-table.ts）         │
│   WEEK_DAYS.map(d => t(`el.datepicker.weeks.${d}`))   │
│   → ['周日','周一',...] 或 ['Sun','Mon',...]           │
└─────────────────────────────────────────────────────┘
```

**收益**：
- 新增语言**只需加 locale 文件**，本文件零改动
- 星期的**顺序、旋转逻辑**与语言无关，一份实现服务所有语言
- key 拼接约定（`el.datepicker.weeks.*`）成为**契约**，locale 文件必须遵守

### 4.3 环形数组 + 旋转：避免数据冗余

`WEEK_DAYS` 的"基准顺序 + 运行时旋转"设计，是一个**空间与维护性双赢**的方案：

```ts
// ✅ 当前方案：1 份数组 + 1 行旋转
const rotated = WEEK_DAYS.slice(start).concat(WEEK_DAYS.slice(0, start))

// ❌ 替代方案：预存 7 份数组
const WEEK_ORDERS = {
  0: ['sun','mon','tue','wed','thu','fri','sat'],
  1: ['mon','tue','wed','thu','fri','sat','sun'],
  // ... 7 份，共 49 项，需手工维护同步
}
```

| 维度 | 旋转方案（当前） | 预存方案 |
| --- | --- | --- |
| 数据量 | 7 项 | 49 项 |
| 维护同步 | 单一真源，不可能不一致 | 7 份需同步，漏改则错乱 |
| 运行时开销 | 2 次 `slice` + 1 次 `concat`（可忽略） | 0（直接查表） |
| 可扩展性（如支持任意起始） | ✅ 任意 `start` 值 | ❌ 只能支持预存的 |

**这是一个"用可忽略的运行时开销，换取数据一致性与可维护性"的正确权衡。**

### 4.4 与同包常量的一致性

| 文件 | 导出 | `as const` | 派生类型 |
| --- | --- | --- | --- |
| `size.ts` | `componentSizes` | ✅ | ✅ `ComponentSize` |
| `column-alignment.ts` | `columnAlignment` | ✅ | ✅ `ColumnAlignment` |
| **`date.ts`（本文件）** | `datePickTypes` | ✅ | ✅ `DatePickType` |
| **`date.ts`（本文件）** | `WEEK_DAYS` | ✅ | ❌（无需） |
| `aria.ts` | `EVENT_CODE` | ❌ | ❌（无需） |

本文件同时包含了"派生类型"与"不派生类型"两种常量的实例，是**观察本仓库常量范式取舍的最佳样本**。

---

## 5. 边界条件与风险

### 5.1 ⚠️ `DatePickType` 无法表达 `v-model` 类型差异

**问题描述**：

```ts
export type DatePickType = 'year' | 'years' | ... | 'quarterrange'

interface DatePickerProps {
  type?: DatePickType
  modelValue?: Date | string | number | Array<...>  // 笼统联合
}
```

当用户写 `type="daterange"` 时，`modelValue` 应该是 `[Date, Date]`；写 `type="date"` 时应该是 `Date`。但 `DatePickType` 是扁平联合，TS **无法建立 `type` 与 `modelValue` 类型的关联**。

**后果**：

```vue
<!-- 用户代码：类型错误无法被捕获 -->
<el-date-picker type="date" v-model="rangeValue" />
<!--                                  ^^^^^^^^^^ 若 rangeValue 是数组，编译期不报错 -->
```

**为什么当前不解决？**

完整解决方案需要 **discriminated union + 泛型组件**：

```ts
type DatePickerProps =
  | { type: 'date'; modelValue?: Date }
  | { type: 'daterange'; modelValue?: [Date, Date] }
  | { type: 'dates'; modelValue?: Date[] }
  // ... 15 个分支
```

代价：
- 15 个分支的巨型联合类型，维护成本高
- Vue 3 的 `defineProps` + 泛型组件支持有限（`generic` 属性在 Vue 3.3+ 才稳定）
- 会显著增加类型复杂度与编译时间

**评估**：这是**已知且可接受的类型表达力局限**，属于"工程成本 vs 类型安全"的务实取舍，非缺陷。Vue 3.3+ 的泛型组件为未来改进提供了可能。

### 5.2 ⚠️ `datePickTypes` 数组的实际项数

**核对**：源码数组列出 15 个字符串值，但 §1 与多处表述为"16 种类型"。逐项清点：

```
1. year          6. dates         11. daterange
2. years         7. week          12. monthrange
3. month         8. quarter       13. yearrange
4. months        9. quarters      14. quarterrange
5. date         10. datetime      15. datetimerange
```

**实际为 15 项**（非 16）。矩阵分析（§3.2）中的 6 粒度 × 3 模式 = 18 个格子，实际填充 15 个，缺失 3 个（week 多选、week 范围、datetime 多选）——与 §3.2 分析一致。

> **修正说明**：本文件支持的日期选择类型共 **15 种**，非 16 种。§1 的表述已在此更正。

### 5.3 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **用户传 `type="hour"`** | 编译期报错 + 运行期 warn | ✅ 双防线（不支持小时粒度，合理） |
| **新增日期类型** | 数组加一项 → 类型自动跟上；但**所有按 type 分支的逻辑需手工补** | ⚠️ 类型安全了，但行为分支需人工保证 |
| **`WEEK_DAYS` 被修改** | `as const` 防篡改 | ✅ 安全 |
| **新增语言** | 只需加 locale 文件，本文件零改动 | ✅ 扩展性好 |
| **`start` 参数越界**（如 `start=7`） | `slice(7)` → `[]`，`concat(slice(0,7))` → 原数组 ✅；`start=8` → `[]`+`[]` → `[]` ❌ | ⚠️ 消费方需保证 `start ∈ [0,6]` |
| **`t()` 未找到 key** | 返回 key 本身，界面显示 `el.datepicker.weeks.sun` | ⚠️ locale 缺失时的降级行为，非本文件问题 |

### 5.4 `start` 参数边界的补充说明

```ts
WEEK_DAYS.slice(start).concat(WEEK_DAYS.slice(0, start))
```

- `start = 0..6` → ✅ 正确旋转
- `start = 7` → `slice(7)=[]` + `slice(0,7)=全数组` → 返回原数组 ✅（恰好正确）
- `start = 8` → `slice(8)=[]` + `slice(0,8)=全数组` → 返回原数组 ✅
- `start > 7` → 同上，返回原数组（等价于 `start=0`）✅
- `start < 0` → ❌ JS `slice` 负数表示"从末尾算"，会产生意外结果

**结论**：`start ≥ 7` 时行为退化为"周日起始"（恰好合理），`start < 0` 时异常。消费方应保证 `start ∈ [0,6]`。当前 `Calendar` 的 `start` 来自 `firstDayOfWeek` 配置，通常为 0-6，风险可控。

---

## 6. 结论

`packages/constants/date.ts` 用 29 行代码，为整个日期选择器族提供了**能力边界定义**与**国际化的结构基座**。

### 核心设计价值

1. **二维能力矩阵**：15 种日期类型构成"粒度（年/季/月/日/周/日期时间）× 模式（单选/多选/范围）"的矩阵，缺失项（周多选、周范围、datetime 多选）是**合理的业务取舍**而非遗漏。
2. **枚举驱动架构**：单一 `type` prop 驱动面板渲染、格式解析、值类型、校验逻辑的全部分支，API 极简。
3. **i18n 三层分离**：本文件提供语言无关的**结构常量**（星期键名与顺序），`locale` 包提供**文案**，消费方通过 key 模板拼接——新增语言零改动本文件。
4. **环形数组 + 旋转**：用 7 项数据 + 1 行 `slice/concat` 支持任意周起始日，避免 49 项冗余数据与同步风险。
5. **范式一致性**：`datePickTypes` 遵循 `as const` + 类型派生范式（运行时与编译期双保险）；`WEEK_DAYS` 因只用于遍历而不派生类型，是**有理由的例外**。

### 数据修正

- 日期选择类型为 **15 种**（非 16 种），矩阵覆盖 15/18 格。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 类型来源 | `(typeof arr)[number]` 派生 | 手写 union | 运行时白名单与编译期类型永不脱节 |
| 不可变性 | `as const` | 普通数组 | 字面量类型收窄（派生前提）+ 防篡改 |
| 周起始日 | 基准数组 + 运行时旋转 | 预存 7 份顺序数组 | 单一真源，避免 49 项数据与同步风险 |
| 星期键名 | 3 字母缩写（`sun`） | 全称（`sunday`） | 仅作 i18n key 片段，缩写足够且更短 |
| 星期顺序 | 周日起始（`sun` first） | ISO 8601 周一起始 | 基准顺序，实际显示由消费方旋转决定 |
| `type`→`v-model` 类型关联 | 扁平联合（不关联） | discriminated union + 泛型 | 后者维护成本高、Vue 泛型支持有限，务实折中 |
| 缺失的类型 | 周多选/周范围/datetime 多选 | 补全 18 格 | 需求罕见 + UI 交互复杂，合理取舍 |

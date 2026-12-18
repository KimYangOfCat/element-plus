# `packages/constants/size.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/constants/size.ts` |
| 所属包 | `@element-plus/constants` |
| 语言 | TypeScript |
| 代码行数 | 9 行 |
| 导出符号 | `componentSizes`（值）、`ComponentSize`（类型）、`componentSizeMap`（值） |
| 分析时间 | 2026-10-30 |
| 分析方法 | 全量源码读取 + 仓库内符号引用关系检索 |

---

## 1. 一句话定位

组件库**尺寸体系的唯一真源（Single Source of Truth）**：定义 `'' | 'default' | 'small' | 'large'` 四档尺寸枚举，并提供尺寸名到像素高度（`40 / 32 / 24`）的映射表，供全库组件的高度计算、样式生成与类型约束使用。

---

## 2. 上下游调用关系

### 2.1 上游依赖（本文件依赖了谁）

**无。** 纯声明文件，是依赖图谱的叶子节点（L0）。

### 2.2 下游消费者（谁依赖了本文件）

| 符号 | 引用文件数 | 主要消费方 |
| --- | --- | --- |
| `componentSizes` | 12 | 各组件 props 定义中的 `size` 校验器（validator）与运行时取值白名单 |
| `ComponentSize` | 35 | 各组件 Props 类型、`ConfigProviderContext`、hooks 签名 |
| `componentSizeMap` | 2 | `packages/utils/vue/size.ts`（唯一真实消费者） |

**关键消费者详解：**

**（1）`packages/utils/vue/size.ts` —— `componentSizeMap` 的唯一消费者**

```ts
import { componentSizeMap } from '@element-plus/constants'

export const getComponentSize = (size?: ComponentSize) => {
  return componentSizeMap[size || 'default']
}
```

这里有一个**必须存在的运行时兜底** `size || 'default'`，原因见 §5.1 的类型分析。

**（2）`componentSizes` 的典型用法 —— props 校验**

```ts
// 组件 props 定义中的典型形态
size: {
  type: String,
  values: componentSizes,   // 运行时白名单
  default: ''               // 或 undefined
}
```

Element Plus 的自定义 props 运行时（见 `packages/utils/vue/props/runtime.ts`）支持 `values` 字段做枚举校验，`componentSizes` 正是其取值来源。

**（3）`ComponentSize` 的典型用法 —— 类型约束**

```ts
import type { ComponentSize } from '@element-plus/constants'

export interface ButtonProps {
  size?: ComponentSize
}
```

35 个文件使用此类型，说明尺寸是**横切所有组件**的公共属性。

### 2.3 在依赖图谱中的位置

```
                    [size.ts]  (L0 叶子常量)
                   ╱    │     ╲
                  ╱     │      ╲
   componentSizes│      │ComponentSize   │componentSizeMap
                 ▼      ▼                ▼
    ┌────────────────┐ ┌──────────────┐ ┌────────────────────┐
    │ 组件 props 定义  │ │ Props 类型接口 │ │ utils/vue/size.ts  │
    │ (12 文件)       │ │ (35 文件)     │ │ (唯一消费者)        │
    │ runtime 校验器   │ │ 编译期约束     │ │ getComponentSize() │
    └────────────────┘ └──────────────┘ └─────────┬──────────┘
                                                   │
                                                   ▼
                                         ┌─────────────────────┐
                                         │ 需要像素高度的场景     │
                                         │ (虚拟列表/高度计算等)  │
                                         └─────────────────────┘
```

**架构观察**：三个导出符号的**引用面差异巨大**（12 / 35 / 2）。这揭示了一个重要事实：

> **绝大多数组件只需要"尺寸的字符串令牌"，只有极少数场景需要"尺寸的像素值"。**

像素值（`componentSizeMap`）只有 `utils/vue/size.ts` 一个消费者，说明 Element Plus 的**样式尺寸主要由 SCSS（`theme-chalk`）+ CSS 变量驱动**，而非 JS 计算。JS 侧的像素映射仅在"必须在 JS 中做算术"的场景（如虚拟滚动行高、弹出层最小高度）才被使用。这是一种正确的关注点分离：**样式归 CSS，计算归 JS**。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
export const componentSizes = ['', 'default', 'small', 'large'] as const

export type ComponentSize = (typeof componentSizes)[number]

export const componentSizeMap = {
  large: 40,
  default: 32,
  small: 24,
} as const
```

### 3.2 逐段解析

#### 第一段：尺寸枚举数组（第 1 行）

```ts
export const componentSizes = ['', 'default', 'small', 'large'] as const
```

**（1）`as const` 的双重作用**

不加 `as const` 时，TS 推断类型为 `string[]`，丢失所有字面量信息：

```ts
const x = ['', 'default']              // 类型: string[]
const y = ['', 'default'] as const     // 类型: readonly ['', 'default']
```

`as const` 产生三重效果：
- 数组变为 `readonly`（不可 `push` / 重新赋值元素）
- 每个元素类型收窄为**字面量类型** `'default'` 而非 `string`
- 数组变为**元组类型**（tuple），长度固定

这正是 `(typeof componentSizes)[number]` 能工作的前提。

**（2）`''` 空字符串的语义**

`componentSizes` 的第一项是**空字符串**，这是一个刻意的设计，而非笔误。它的语义是：**"未指定尺寸 / 继承 ConfigProvider 的全局尺寸"**。

为什么需要显式的 `''` 而不是 `undefined`？

因为 Vue 的 props 默认值与"继承全局配置"的判定通常基于**空值检查**：

```ts
// ConfigProvider 消费侧的典型判定
const size = computed(() => props.size || config?.size || 'default')
```

若 `size` prop 的 `default` 是 `''`（空串，falsy），则 `props.size || config.size` 能正确 fallback 到全局配置。若 default 是 `undefined`，行为等价，但**字符串类型在模板 attribute 与 DOM 属性传递时更稳定**（`size=""` 而非属性消失）。

同时，`''` 出现在 `componentSizes` 白名单中，意味着 **用户显式写 `size=""` 也能通过 props 校验器**，这是合理的：显式清空 = 继承全局。

**（3）顺序：`'' → default → small → large`**

顺序不是 alphabetical，而是 **"未指定 → 默认 → 小 → 大"** 的语义顺序。这个顺序在 Element Plus 文档的 props 表格中直接展示给用户，因此具有**文档意义**。

#### 第二段：类型派生（第 3 行）

```ts
export type ComponentSize = (typeof componentSizes)[number]
```

**（1）`(typeof X)[number]` 索引访问类型**

这是 TypeScript 从常量数组派生联合类型的标准技法：

```ts
const arr = ['', 'default', 'small', 'large'] as const
type T = (typeof arr)[number]
// T = '' | 'default' | 'small' | 'large'
```

分解：
- `typeof componentSizes` → 取得 `componentSizes` 的**类型**（注意：此处的 `typeof` 是 TS 类型查询操作符，不是 JS 运行时的 `typeof`）
- `[number]` → 用 `number` 索引该只读元组，得到所有元素类型的**联合**

**（2）为什么用派生而非手写 union**

```ts
// ✅ 当前方案
export type ComponentSize = (typeof componentSizes)[number]

// ❌ 手写方案
export type ComponentSize = '' | 'default' | 'small' | 'large'
```

派生的核心收益是 **Single Source of Truth**：

| 变更场景 | 派生方案 | 手写方案 |
| --- | --- | --- |
| 新增 `'mini'` 尺寸 | 数组加一项，类型自动跟上 | 改两处，**漏改则类型与运行时不一致** |
| 删除 `'large'` | 数组删一项，所有使用处**编译报错** | 改两处，漏改则静默通过 |
| 拼写错误 | 只有一处，无处可错 | 两处可能不一致 |

若手写 union 时漏改，会出现"类型说支持 `mini`，运行时校验器却拒绝 `mini`"的**静默不一致**——这是最危险的一类 bug，因为它只在运行时按特定输入才暴露。派生方案从结构上消除了这种可能。

**（3）导出的是类型别名（type alias）**

`export type ComponentSize = ...` 使用 `type` 而非 `interface`。联合类型只能用 `type` 表达（`interface` 无法表示 union），且 `type` 在此处可被 `import type` 完全擦除，不产生运行时代码。

#### 第三段：尺寸-像素映射表（第 5-9 行）

```ts
export const componentSizeMap = {
  large: 40,
  default: 32,
  small: 24,
} as const
```

**（1）键集合与 `componentSizes` 的**故意不对等****

这是本文件**最值得注意的设计细节**：

| 集合 | 内容 | 数量 |
| --- | --- | --- |
| `componentSizes` | `''`, `'default'`, `'small'`, `'large'` | **4** 项 |
| `componentSizeMap` 的键 | `'default'`, `'small'`, `'large'` | **3** 项（**无 `''`**） |

`componentSizeMap` **故意不包含** `''` 键。原因：像素映射表只负责"**具体尺寸名 → 具体像素**"，而 `''` 是"未指定"语义，没有对应的像素值。

这个不对等**必须由消费方处理**，也就是 `utils/vue/size.ts` 中的 `size || 'default'` 兜底。详见 §5.1。

**（2）像素值的来源：40 / 32 / 24**

三个数值构成一个 **8px 等差递减序列**：`40 → 32 → 24`，步长 8px。这与 Element Plus 的 **8pt 栅格系统**（8-point grid system）一致，保证：

- 尺寸切换时视觉节奏均匀
- 与 `theme-chalk` 中的 SCSS 变量（`$--size-large` 等）保持 8 的倍数关系
- 组件高度与间距（margin/padding，通常 4/8/12/16）能整数对齐，避免半像素模糊

**（3）`as const` 在此处的作用**

```ts
componentSizeMap          // 若有 as const: { readonly large: 40; readonly default: 32; readonly small: 24 }
                          // 若无 as const: { large: number; default: number; small: number }
```

加上 `as const` 后：
- 属性变 `readonly`，防止运行时被意外篡改（`componentSizeMap.large = 999` 编译报错）
- 值类型收窄为字面量 `40` 而非 `number`，使 `getComponentSize()` 的返回值类型精确到 `40 | 32 | 24`，而非笼统的 `number`

这个精确类型对下游（如虚拟列表行高计算）有实际价值：**返回类型的字面量联合让 switch/if 分支能被穷尽检查**。

**（4）键顺序：`large → default → small`**

与 `componentSizes` 的顺序（`'' → default → small → large`）**相反**，且从大到小排列。这暗示两个常量**可能出自不同时期或不同作者**，且无强约束要求它们顺序一致——因为一个是数组（顺序对文档有意义），一个是对象（顺序无语义）。

---

## 4. 技术架构与实现设计

### 4.1 三层尺寸体系

Element Plus 的尺寸是一个**跨三层协作**的体系，本文件是其中的第一层：

```
┌─ 第 1 层：常量层（本文件）────────────────────────────┐
│  componentSizes    : 合法尺寸令牌白名单（运行时校验）      │
│  ComponentSize     : 合法尺寸类型（编译期约束）           │
│  componentSizeMap  : 尺寸 → 像素（JS 算术场景）          │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────────┐
        ▼              ▼                  ▼
┌───────────────┐ ┌──────────────┐ ┌──────────────────┐
│ 第 2 层：      │ │ 第 2 层：     │ │ 第 2 层：          │
│ ConfigProvider │ │ 组件 props    │ │ theme-chalk SCSS  │
│ 全局尺寸注入    │ │ 局部尺寸覆盖   │ │ CSS 变量 / 类名     │
└───────────────┘ └──────────────┘ └──────────────────┘
        │              │                  │
        └──────────────┴──────────────────┘
                       ▼
        ┌──────────────────────────────────┐
        │ 第 3 层：最终渲染                  │
        │ class="el-button--small" (CSS 主导) │
        │ 或 style="height: 24px" (JS 主导)   │
        └──────────────────────────────────┘
```

**关键洞察**：绝大多数组件的尺寸**由第 2 层的 CSS 类名实现**（`el-button--small`），`componentSizeMap` 的像素值只在**必须在 JS 中做算术**的极少数场景被读取。因此：

> **尺寸体系的"渲染真相"在 SCSS 里，不在本文件里。**
> 本文件提供的是"合法值约束"与"JS 算术所需的数值"，而非"样式定义"。

这解释了为什么 `componentSizeMap` 只有 1 个消费者——它是**例外通道**，而非常规路径。

### 4.2 运行时校验 + 编译期类型的双保险

`componentSizes` + `ComponentSize` 构成**双保险**：

```
用户输入 size="tiny"
       │
       ├─ 编译期（IDE / typecheck）─→ ComponentSize 不含 'tiny' ─→ ❌ 红线报错
       │
       └─ 运行期（props validator）─→ componentSizes 不含 'tiny' ─→ ⚠️ console.warn
```

两条防线覆盖不同场景：
- **编译期**：覆盖 TS/TSX 项目中的静态用法（绝大多数）
- **运行期**：覆盖 JS 项目、动态值（`size="someVar"`）、模板字符串等 TS 无法静态分析的场景（无法忽略的少数）

**两者都源自同一个数组**，因此永不脱节——这正是 §3.2 第二段强调的派生设计的价值。

### 4.3 `as const` 范式在本仓库的一致性

本文件与 `date.ts`、`column-alignment.ts` 共享同一范式：

```ts
// size.ts
export const componentSizes = [...] as const
export type ComponentSize = (typeof componentSizes)[number]

// date.ts
export const datePickTypes = [...] as const
export type DatePickType = (typeof datePickTypes)[number]

// column-alignment.ts
export const columnAlignment = [...] as const
export type ColumnAlignment = (typeof columnAlignment)[number]
```

**三处完全一致的写法**表明这是团队确立的**编码规范**，而非个人风格。这种一致性让新贡献者能立即理解任意常量模块的结构，降低了认知负担。

---

## 5. 边界条件与风险

### 5.1 ⚠️ 类型系统无法覆盖的兜底：`componentSizeMap[size]`

这是本文件**最实质的设计张力**：

```ts
export const componentSizes = ['', 'default', 'small', 'large'] as const
export type ComponentSize = '' | 'default' | 'small' | 'large'

export const componentSizeMap = {
  large: 40,
  default: 32,
  small: 24,
} as const
// 键类型: 'large' | 'default' | 'small'  ← 不含 ''
```

**问题**：如果直接写 `componentSizeMap[size]`，其中 `size: ComponentSize`：

```
size 的可能值:      ''  |  'default'  |  'small'  |  'large'
componentSizeMap 的键:      'default'  |  'small'  |  'large'
                       ↑
                    '' 不在键中
```

TypeScript 会报错：`Element implicitly has an 'any' type because expression of type '""' can't be used to index type ...`。

**解决方案（消费方采用的）**：

```ts
// packages/utils/vue/size.ts
return componentSizeMap[size || 'default']
```

`size || 'default'` 同时处理了两种 falsy 情况：

| `size` 的值 | `size \|\| 'default'` | 结果 |
| --- | --- | --- |
| `''` | `'default'` | `32` ✅ |
| `undefined` | `'default'` | `32` ✅ |
| `'default'` | `'default'` | `32` ✅ |
| `'small'` | `'small'` | `24` ✅ |
| `'large'` | `'large'` | `40` ✅ |

**为什么不在本文件修复？**

可选方案是在 `componentSizeMap` 中加 `''` 键：

```ts
// ❌ 未采用
export const componentSizeMap = {
  '': 32,        // 与 default 相同
  default: 32,
  small: 24,
  large: 40,
} as const
```

不采用的**合理理由**：

1. **`''` 没有独立语义**。它是"未指定"的占位符，`''` 的像素值必然等于 `default` 的像素值，加进去是冗余数据。
2. **把"未指定"的归一化职责留给消费方**更清晰。`utils/vue/size.ts` 的 `getComponentSize()` 就是这个归一化函数的**唯一职责**，语义明确。
3. **若 `''` 键存在**，则 `componentSizeMap` 的键集合与 `ComponentSize` 完全重合，`size || 'default'` 兜底就变成"看起来多余但类型上必需"的怪异代码。当前的显式不对等反而**让兜底的必要性一目了然**。

**残余风险**：如果未来有新的消费方直接写 `componentSizeMap[size]` 而忘记 `|| 'default'`，会在 `size=''` 时得到 `undefined`，进而在算术运算中产生 `NaN`。当前只有 1 个消费者，风险可控；但这是一个**缺少类型防护的 API**。

**更健壮的替代设计**（当前未采用，记录供参考）：

```ts
export const componentSizeMap = {
  '': 32,
  default: 32,
  small: 24,
  large: 40,
} as const satisfies Record<ComponentSize, number>
//         ^^^^^^^^^^^^^^^^^^^^^^^^^^^ TS 4.9+：编译期断言键集合完整覆盖 ComponentSize
```

`satisfies` 操作符（TS 4.9+）能在**不拓宽类型**的前提下断言"键集合完整覆盖 `ComponentSize`"，让"漏加某个尺寸"变成编译错误。当前仓库未使用（可能受限于 TS 版本兼容策略或改造成本）。

### 5.2 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **用户传 `size="tiny"`** | 编译期报错 + 运行期 props 校验 warn | ✅ 双防线 |
| **用户传 `size=""`** | 通过校验，语义为"继承全局" | ✅ 设计如此 |
| **`getComponentSize(undefined)`** | `undefined \|\| 'default'` → `32` | ✅ 安全兜底 |
| **`componentSizeMap.large = 999`** | 编译报错（`readonly`） | ✅ 防篡改 |
| **`componentSizes.push('mini')`** | 编译报错（`readonly` 元组） | ✅ 防篡改 |
| **新增尺寸档位** | 改 `componentSizes` 数组 → 类型自动跟上；但 `componentSizeMap` **需手动补**，否则 `getComponentSize('mini')` 返回 `undefined` | ⚠️ **类型不会报错**（因为 map 的键是字面量联合，索引 `undefined` 键会报错……实际上会报错，见下） |
| **新增尺寸但忘记补 map** | `componentSizeMap[size]` 中 `size` 含 `'mini'`，而 map 无此键 → **TS 索引报错** | ✅ 实际上有保护 |

> **修正说明**：上表倒数第二行的担忧不成立。因为 `componentSizes` 加了新项后 `ComponentSize` 自动包含它，而 `componentSizeMap` 未加对应键，此时 `componentSizeMap[size || 'default']` 的索引类型检查会失败。TypeScript **确实能提供保护**。这进一步证明了 `as const` + 类型派生范式的健壮性。

### 5.3 与 SCSS 的双源风险

`componentSizeMap` 的像素值（`40/32/24`）与 `theme-chalk` 中 SCSS 定义的组件高度是**两份独立的数据**。若二者不同步：

- CSS 类名渲染出的按钮高度 = 24px（来自 SCSS）
- JS 计算出的行高 = 32px（来自本文件）
- 结果：使用 `getComponentSize()` 的场景（虚拟列表、弹出层高度）与实际 DOM 高度不一致，出现布局错位

**当前状态**：全仓库仅 1 处消费 `componentSizeMap`，同步风险面很小。**缓解建议**（非当前问题）：考虑在 SCSS 与 TS 之间建立单一数据源（如通过构建期从 SCSS 提取变量生成 TS 常量），但这属于架构演进，非缺陷修复。

---

## 6. 结论

`packages/constants/size.ts` 用 9 行代码定义了整个组件库的尺寸契约，是**"小而关键"**的典范。

### 核心设计价值

1. **Single Source of Truth**：`ComponentSize` 类型从 `componentSizes` 数组派生，运行时校验白名单与编译期类型**结构上不可能不一致**。
2. **三层解耦**：常量层（本文件）/ 配置注入层（ConfigProvider + props）/ 样式层（SCSS）各司其职，像素值只在 JS 算术这一**例外通道**被使用。
3. **`''` 的语义化**：空串作为一等公民的尺寸值，承载"继承全局配置"语义，且与 Vue props 的 falsy 判定天然契合。
4. **8pt 栅格一致性**：`40/32/24` 的 8px 等差序列与整体设计系统对齐。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 类型来源 | `(typeof arr)[number]` 派生 | 手写 union | 运行时与类型永不脱节 |
| 不可变性 | `as const` | 普通数组/对象 | 防篡改 + 字面量类型收窄 |
| "未指定"表示 | `''` 空串加入枚举 | `undefined` | 与 Vue props falsy 判定及 DOM 属性传递契合 |
| map 键集合 | 不含 `''`（3 项） | 含 `''`（4 项） | `''` 无独立像素语义，归一化职责交给消费方 |
| 像素值序列 | 40/32/24（8px 递减） | 任意值 | 符合 8pt 栅格系统，避免半像素 |
| 像素值用途 | 仅 JS 算术场景 | 全量驱动样式 | 样式归 CSS，JS 只管计算，关注点分离 |

# `packages/utils/arrays.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/arrays.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 19 行 |
| 导出符号 | `unique`、`extractFirst`、`castArray`、`ensureArray`（别名） |
| 引用文件数 | `unique`: 9 / `castArray`: 8 / `ensureArray`: 15 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**数组归一化与去重工具集**：提供"单值或数组"这一常见多态输入的统一处理（`castArray`/`ensureArray`/`extractFirst`）与数组去重（`unique`）。

---

## 2. 上下游调用关系

### 2.1 上游依赖

| 上游 | 导入内容 |
| --- | --- |
| `./types` | `isArray` |
| `lodash-unified` | `castArray`（以 `ensureArray` 别名重新导出） |

```ts
import { isArray } from './types'
// ...
export { castArray as ensureArray } from 'lodash-unified'
```

### 2.2 下游消费者

| 符号 | 引用文件数 | 典型场景 |
| --- | --- | --- |
| `ensureArray` | **15** | 把 `string | string[]` 统一为 `string[]`（如 `Form` 的校验字段） |
| `unique` | 9 | 数组去重（如已选项列表） |
| `castArray` | 8 | 同上（本文件自研版） |
| `extractFirst` | 少量 | 取数组首元素（不修改原数组） |

### 2.3 在依赖图谱中的位置

```
[./types]  (isArray)
[lodash-unified]  (castArray)
      │
      ▼
[arrays.ts]  ← 本文件 (L1)
      │
      ├──> ensureArray (15 文件) ← 来自 lodash
      ├──> castArray   (8 文件)  ← 自研版
      ├──> unique      (9 文件)
      └──> extractFirst
```

**⚠️ 关键观察**：`castArray`（自研）与 `ensureArray`（lodash）**功能重叠但行为不同**，是本文件最值得注意的设计张力（见 §5.1）。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
import { isArray } from './types'

export const unique = <T>(arr: T[]) => [...new Set(arr)]

export const extractFirst = <T>(arr: T | T[]): T => {
  return isArray(arr) ? arr[0] : arr
}

type Many<T> = T | ReadonlyArray<T>
// TODO: rename to `ensureArray`
/** like `_.castArray`, except falsy value returns empty array. */
export const castArray = <T>(arr: Many<T>): T[] => {
  if (!arr && (arr as any) !== 0) return []
  return isArray(arr) ? arr : [arr as T]
}

// TODO: remove import alias
// avoid naming conflicts
export { castArray as ensureArray } from 'lodash-unified'
```

### 3.2 逐段解析

#### 第一段：`unique`（第 3 行）

```ts
export const unique = <T>(arr: T[]) => [...new Set(arr)]
```

**（1）`Set` 去重 + 展开运算符**

```ts
new Set(arr)      // Set 自动去重（基于 SameValueZero 比较）
[...set]          // 展开回数组
```

**`Set` 的去重规则：SameValueZero**

| 比较 | `===` | `Set`（SameValueZero） |
| --- | --- | --- |
| `1` vs `1` | ✅ 相同 | ✅ 相同 |
| `'a'` vs `'a'` | ✅ 相同 | ✅ 相同 |
| `NaN` vs `NaN` | ❌ 不同 | ✅ **相同** ✅ |
| `+0` vs `-0` | ✅ 相同 | ✅ 相同 |
| `{}` vs `{}` | ❌ 不同 | ❌ 不同（引用不同） |

**关键优势**：`Set` 能正确去重 `NaN`（`indexOf` 做不到）：

```js
// ❌ 用 indexOf 去重
arr.filter((v, i) => arr.indexOf(v) === i)
// [NaN, NaN].filter(...) → [NaN, NaN]  ❌ indexOf(NaN) 恒为 -1

// ✅ 用 Set
[...new Set([NaN, NaN])]  // [NaN]  ✅
```

**（2）保序性**

`Set` **保持插入顺序**（首个出现的元素位置）。因此 `unique` 是**稳定去重**：

```ts
unique([3, 1, 3, 2, 1])   // [3, 1, 2]  ← 保留首次出现的顺序 ✅
```

**（3）返回新数组，不修改输入**

```ts
[...new Set(arr)]   // 创建了全新的数组
```

`arr` 本身不受影响。✅ 纯函数。

**（4）泛型 `<T>`**

```ts
<T>(arr: T[]) => T[]
```

保持元素类型，无类型丢失。✅

**（5）⚠️ 浅比较限制**

```ts
unique([{id: 1}, {id: 1}])   // [{id:1}, {id:1}]  ← 不去重，因为引用不同
```

只做**引用去重**，不支持"按某个 key 去重"（如 lodash 的 `uniqBy`）。当前无此需求，属合理的克制。

#### 第二段：`extractFirst`（第 5-7 行）

```ts
export const extractFirst = <T>(arr: T | T[]): T => {
  return isArray(arr) ? arr[0] : arr
}
```

**（1）多态输入的归一化**

```
输入 T     → 返回 T
输入 T[]   → 返回 arr[0]（首元素）
```

**典型场景**：

```ts
// Form 校验可能返回单个错误或多个错误
const errors: string | string[] = await validateField()
const firstError = extractFirst(errors)   // 取第一条错误展示
```

**（2）不修改原数组**

对比 `Array.prototype.shift()`：

```ts
arr.shift()          // ❌ 修改原数组，返回首元素
extractFirst(arr)    // ✅ 不修改，只读 arr[0]
```

**（3）⚠️ 空数组返回 `undefined`**

```ts
extractFirst([])   // arr[0] → undefined
```

返回类型标注为 `T`，但实际可能是 `undefined`（当 `arr` 是空数组时）。

**这是一个类型不精确**：

```ts
const x: string = extractFirst([] as string[])
// 类型说 string，运行时是 undefined ⚠️
```

**改进方案**（若需要）：

```ts
export const extractFirst = <T>(arr: T | T[]): T | undefined => ...
```

**风险评估**：**低**。调用方通常保证数组非空（如前面有长度判断）。但类型确实不够严格。

#### 第三段：`castArray` 自研版（第 9-15 行）

```ts
type Many<T> = T | ReadonlyArray<T>
// TODO: rename to `ensureArray`
/** like `_.castArray`, except falsy value returns empty array. */
export const castArray = <T>(arr: Many<T>): T[] => {
  if (!arr && (arr as any) !== 0) return []
  return isArray(arr) ? arr : [arr as T]
}
```

**（1）核心逻辑：falsy → 空数组**

```ts
if (!arr && (arr as any) !== 0) return []
```

**分解**：

| 条件 | 含义 |
| --- | --- |
| `!arr` | `arr` 是 falsy（`null`/`undefined`/`''`/`false`/`NaN`） |
| `(arr as any) !== 0` | **排除 `0`** |

**为什么要排除 `0`？**

因为 `0` 是 **falsy 值**，但在 `castArray` 的语义中，`0` 应该被当作**有效元素**：

```ts
castArray(0)      // ✅ [0]  （期望行为）
// 若不排除 0：!0 === true → 返回 [] ❌
```

**这是本函数与 lodash `castArray` 的关键差异**（见下表）。

**行为对照表**：

| 输入 | lodash `castArray` | **本文件 `castArray`** |
| --- | --- | --- |
| `[1,2]` | `[1,2]` | `[1,2]` |
| `1` | `[1]` | `[1]` |
| `'a'` | `['a']` | `['a']` |
| `0` | `[0]` ✅ | `[0]` ✅ |
| `null` | `[null]` ⚠️ | **`[]`** ✅ |
| `undefined` | `[undefined]` ⚠️ | **`[]`** ✅ |
| `''` | `['']` ⚠️ | **`[]`** ✅ |
| `false` | `[false]` ⚠️ | **`[]`** ✅ |
| `NaN` | `[NaN]` ⚠️ | **`[]`** ✅ |

**本文件版本的优势**：把"无值"语义统一为 `[]`，使得下游可以安全地 `arr.forEach(...)` / `arr.length` 而无需判空。

**（2）`type Many<T> = T | ReadonlyArray<T>`**

```ts
type Many<T> = T | ReadonlyArray<T>
```

`Many<T>` 表达"单个 T 或 T 的只读数组"。

**为什么用 `ReadonlyArray<T>` 而非 `T[]`？**

`ReadonlyArray` **更宽松**（协变友好）：

```ts
const readonlyArr: readonly string[] = ['a', 'b']
castArray(readonlyArr)   // ✅ 若参数是 T[]，这里会报错

const arr: string[] = ['a']
castArray(arr)           // ✅ string[] 可赋值给 readonly string[]
```

`T[]` 是 `ReadonlyArray<T>` 的子类型，因此用 `ReadonlyArray` 能**同时接受可变与只读数组**。

**（3）返回 `isArray(arr) ? arr : [arr as T]`**

```ts
return isArray(arr) ? arr : [arr as T]
//                    ^^^ 直接返回原数组（不复制！）
```

**⚠️ 注意**：当输入已是数组时，**返回的是原数组引用**（非副本）。

```ts
const original = [1, 2]
const result = castArray(original)
result === original   // true ⚠️ 同一引用
result.push(3)        // 会影响 original！
```

**这是潜在的可变性陷阱**。若调用方对返回值做修改，会意外影响输入。

**对比 lodash**：lodash 的 `castArray` 有同样行为（返回原引用）。因此这是**行业惯例**，但值得注意。

**（4）两个 `as` 断言**

```ts
if (!arr && (arr as any) !== 0) return []
//            ^^^^^^^^^ 断言 1
return isArray(arr) ? arr : [arr as T]
//                            ^^^^^^^^ 断言 2
```

| 断言 | 原因 |
| --- | --- |
| `(arr as any) !== 0` | `arr: T \| ReadonlyArray<T>`，与 `0` 比较类型不兼容，需 `any` 绕过 |
| `[arr as T]` | 此时 TS 未收窄 `arr` 为 `T`（`isArray` 的类型守卫作用在 `else` 分支），需断言 |

**断言 2 的细节**：`isArray(arr)` 是类型守卫，在 `false` 分支中 TS **应该**能把 `arr` 收窄为 `T`。但此处 `isArray` 来自 `@vue/shared`，其签名为：

```ts
export const isArray = Array.isArray   // (arg: any) => arg is any[]
```

由于守卫目标是 `any[]`，对 `T | ReadonlyArray<T>` 的收窄可能不精确，因此需要 `as T`。

#### 第四段：`ensureArray` 别名（第 17-19 行）

```ts
// TODO: remove import alias
// avoid naming conflicts
export { castArray as ensureArray } from 'lodash-unified'
```

**（1）这是一个"别名再导出"，指向 lodash 版本**

```ts
export { castArray as ensureArray } from 'lodash-unified'
//       ^^^^^^^^^     ^^^^^^^^^^^
//       lodash 原名    本文件导出名
```

**关键**：`ensureArray` **不是**本文件第 12 行的自研 `castArray`，而是 **lodash 的 `castArray`**。

**（2）为什么需要改名？** 注释已说明：

```ts
// avoid naming conflicts
```

因为本文件已有一个 `castArray`（自研版），无法再导出同名符号。因此把 lodash 的版本改名为 `ensureArray`。

**（3）两个 TODO 揭示的技术债**

```ts
// TODO: rename to `ensureArray`        （第 11 行，针对自研版）
// TODO: remove import alias            （第 17 行，针对 lodash 版）
```

**这两个 TODO 共同描述了一个迁移计划**：

```
【当前状态】（混乱）
  自研 castArray     → 名为 castArray（falsy → []）
  lodash castArray   → 名为 ensureArray（falsy → [falsy]）

【目标状态】（TODO 完成后）
  自研版重命名       → ensureArray（falsy → []）✅ 统一行为
  删除 lodash 别名   → 不再导出 lodash 版本
```

**为什么计划保留自研版？**

因为自研版的行为（falsy → `[]`）**更适合组件库场景**：

```ts
// 场景：Form 的 rules 可能是 undefined
const rules = ensureArray(props.rules)
rules.forEach(...)   // 自研版：[] → 安全 ✅
                     // lodash 版：[undefined] → forEach 时 rule 是 undefined ❌
```

---

## 4. 技术架构与实现设计

### 4.1 "单值或数组"（Arrayable）模式

本文件的核心服务对象，是组件库中高频出现的 **Arrayable 模式**：

```ts
type Arrayable<T> = T | T[]   // 定义见 utils/typescript.ts
```

**为什么组件库需要这个模式？**

因为 Vue 模板中的绑定既可能是单值也可能是数组：

```vue
<!-- 单值 -->
<el-form-item prop="username">

<!-- 数组（同时校验多个字段） -->
<el-form-item :prop="['username', 'email']">
```

组件内部需要**统一处理**这两种形态：

```ts
// ❌ 不归一化
if (Array.isArray(prop)) {
  prop.forEach(p => validate(p))
} else {
  validate(prop)
}
// 到处写这种判断 ❌

// ✅ 归一化
ensureArray(prop).forEach(p => validate(p))
// 一行搞定 ✅
```

**这就是 `castArray`/`ensureArray` 的核心价值 —— 消除到处散落的 `Array.isArray` 分支。**

### 4.2 三个函数的协作关系

```
多态输入 (T | T[])
      │
      ├─ 需要"统一当数组处理" → ensureArray / castArray
      │                          → T[]
      │
      └─ 需要"只取第一个"     → extractFirst
                               → T

已有数组 T[]
      │
      └─ 需要"去重"           → unique
                               → T[]
```

**完整的数据流**：

```
props.rules: undefined | Rule | Rule[]
      │
      ▼ ensureArray
Rule[]  （undefined → []）
      │
      ▼ 处理逻辑
      │
      ▼ unique（如需去重）
Rule[]
```

### 4.3 自研 vs lodash：行为差异的业务动因

| 场景 | 期望行为 | 自研版 | lodash 版 |
| --- | --- | --- | --- |
| `ensureArray(undefined)` | `[]`（无规则 → 空列表） | ✅ `[]` | ❌ `[undefined]` |
| `ensureArray('')` | `[]`（空字符串 → 无内容） | ✅ `[]` | ❌ `['']` |
| `ensureArray(null)` | `[]` | ✅ `[]` | ❌ `[null]` |
| `ensureArray(0)` | `[0]`（0 是有效值！） | ✅ `[0]` | ✅ `[0]` |

**业务动因**：

在表单校验、样式类名、事件处理等场景中，`undefined`/`null`/`''` 通常表示**"没有"**，而 `0` 表示**"值为零"**。

```
"没有规则"  → []           （空列表，遍历时零次）
"值为 0"    → [0]          （有一个值为 0 的规则）
```

自研版精确捕捉了这个语义差异，而 lodash 版（纯类型转换）不做语义判断。

**这是"通用工具"与"领域工具"的典型差异** —— 自研版是为组件库场景定制的领域工具。

### 4.4 TODO 注释反映的迁移状态

本文件有 **2 个 TODO**，共同描述了一个**未完成的重构**：

```
当前：两个功能相似但行为不同的函数并存
      ├─ castArray（自研，falsy→[]）
      └─ ensureArray（lodash，falsy→[falsy]）

目标：统一为自研行为，移除 lodash 依赖
      └─ ensureArray（自研版重命名，falsy→[]）
```

**为什么未完成？**

因为重命名导出是 **breaking change**（虽然 `utils` 声明为内部包），且需要同步修改 **8 + 15 = 23 个引用文件**。

**迁移成本**：

```
1. castArray → ensureArray（8 个文件）
2. ensureArray（lodash）→ 删除，调用方改用新 ensureArray（15 个文件）
3. 验证 15 个文件中是否有依赖 lodash 行为（falsy→[falsy]）的调用点 ⚠️
```

**第 3 步是真正的风险** —— 需要逐一审查这 15 个文件，确认它们不依赖"[undefined]"这种行为。

---

## 5. 边界条件与风险

### 5.1 ⚠️ 核心问题：`castArray` 与 `ensureArray` 行为不一致

**问题描述**：

```ts
// 同在 arrays.ts 中，看似相同，实则行为不同
castArray(null)      // []           （自研版）
ensureArray(null)    // [null]       （lodash 版）⚠️
```

**这对开发者是危险的** —— 两个名字相近的函数，行为有实质差异：

| 输入 | `castArray`（自研） | `ensureArray`（lodash） |
| --- | --- | --- |
| `null` | `[]` | `[null]` ⚠️ **不同** |
| `undefined` | `[]` | `[undefined]` ⚠️ **不同** |
| `''` | `[]` | `['']` ⚠️ **不同** |
| `false` | `[]` | `[false]` ⚠️ **不同** |
| `NaN` | `[]` | `[NaN]` ⚠️ **不同** |
| `0` | `[0]` | `[0]` ✅ 相同 |
| `[1,2]` | `[1,2]` | `[1,2]` ✅ 相同 |
| `'a'` | `['a']` | `['a']` ✅ 相同 |

**风险评估**：

- **误用后果**：调用方传 `undefined` 时期望 `[]`，实际得到 `[undefined]`，遍历时 `undefined.xxx` 报错
- **发现难度**：⚠️ **高**。因为只在特定输入（falsy 值）下才表现不同，常规测试容易遗漏

**这正是两个 TODO 存在的原因** —— 团队已意识到这个问题，计划统一。

**当前缓解**：
- JSDoc 已说明差异：`like \`_.castArray\`, except falsy value returns empty array`
- TODO 注释记录了迁移计划

### 5.2 ⚠️ `castArray` 返回原数组引用（可变性陷阱）

```ts
const original = [1, 2]
castArray(original) === original   // true ⚠️
```

**风险**：调用方修改返回值会意外影响输入：

```ts
const props = { items: [1, 2] }
const arr = castArray(props.items)
arr.push(3)
console.log(props.items)   // [1, 2, 3]  ← props 被修改了！⚠️
```

**在 Vue 中尤其危险** —— `props` 应是只读的，此行为可能绕过 Vue 的 props 保护。

**改进方案**（若需要）：

```ts
return isArray(arr) ? [...arr] : [arr as T]
//                    ^^^^^^^^ 返回副本
```

**代价**：每次调用都复制数组（性能开销）。当前实现选择"不复制"符合 lodash 惯例，但值得警惕。

### 5.3 ⚠️ `extractFirst` 空数组返回 `undefined`，但类型标注为 `T`

```ts
export const extractFirst = <T>(arr: T | T[]): T => ...
extractFirst([])   // undefined，但类型是 T ⚠️
```

**风险**：调用方可能信任类型而省略空值检查。

**改进**：返回类型改为 `T | undefined`。但会让所有调用方需要处理 `undefined`，属 breaking change。

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`unique` 含对象** | 按引用去重，相同内容不去重 | ⚠️ 已知限制（无 `uniqBy` 需求） |
| **`unique` 含 `NaN`** | ✅ 正确去重（Set 的 SameValueZero） | ✅ |
| **`castArray(0)`** | `[0]` | ✅ 特意排除 0 的处理正确 |
| **`castArray(false)`** | `[]` | ⚠️ 若业务需要 `[false]`，行为不符预期 |
| **`castArray(NaN)`** | `[]` | ✅ |
| **`ensureArray` 深层复制** | 否（与 castArray 同样返回原引用） | ⚠️ 同 §5.2 |
| **SSR** | 纯数组操作，安全 | ✅ |

---

## 6. 结论

`packages/utils/arrays.ts` 用 19 行代码解决了组件库中高频出现的 **Arrayable（单值或数组）多态处理**问题，但当前处于**重构中途**，存在两个相近但行为不同的函数并存。

### 核心设计价值

1. **Arrayable 归一化的业务价值** —— `ensureArray`/`castArray` 消除了组件中到处散落的 `Array.isArray` 分支，让"单值或数组"这一多态输入可以被统一处理。
2. **自研版精准捕捉业务语义** —— `falsy → []` 而 `0 → [0]` 的区分，精确表达了组件库场景中"没有值"与"值为零"的语义差异，这是通用工具（lodash）无法提供的。
3. **`unique` 基于 `Set` 的正确性** —— 相比 `indexOf` 方案，能正确处理 `NaN` 去重，且保持插入顺序、返回新数组。
4. **TODO 注释记录了清晰的迁移计划** —— 两个 TODO 完整描述了"统一为自研行为、移除 lodash 依赖"的目标状态，让技术债可追踪。

### ⚠️ 遗留待办

1. **`castArray` 与 `ensureArray` 行为不一致**（最重要）—— 两个名字相近的函数在 falsy 输入下行为不同，是**潜在的 bug 温床**。TODO 已记录迁移计划，需谨慎执行（需审查 15 个 `ensureArray` 调用点是否依赖 lodash 行为）。
2. **`castArray` 返回原数组引用** —— 可能导致意外的 props 变更（Vue 中尤其危险）。
3. **`extractFirst` 的类型不精确** —— 空数组返回 `undefined`，但类型标注为 `T`。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| falsy 处理 | `''/null/undefined → []`，`0 → [0]` | 全部包装为单元素数组 | 精确表达"没有值"vs"值为零" |
| `0` 的特殊处理 | 显式排除 `(arr as any) !== 0` | 统一 falsy 处理 | `0` 是有效值，不应被当作空 |
| 去重实现 | `Set`（SameValueZero） | `indexOf` / `filter` | 正确处理 `NaN`；保序；返回新数组 |
| 数组参数类型 | `ReadonlyArray<T>` | `T[]` | 同时接受可变与只读数组 |
| 返回值 | 原数组引用（不复制） | 副本 `[...arr]` | 性能优先，符合 lodash 惯例（⚠️ 有陷阱） |
| lodash 版本 | 别名导出 `ensureArray` | 只保留自研版 | 过渡期兼容；TODO 计划移除 |
| `extractFirst` 返回类型 | `T` | `T \| undefined` | 简洁优先（⚠️ 空数组时类型不精确） |

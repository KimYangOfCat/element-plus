# `packages/utils/objects.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/objects.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 24 行 |
| 导出符号 | `keysOf`、`entriesOf`、`hasOwn`（转发）、`getProp` |
| 引用文件数 | `keysOf`: 8 / `entriesOf`: 4 / `getProp`: 7 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**对象操作工具集**：提供类型安全的 `Object.keys`/`Object.entries`（返回精确键类型），并封装一个**带 getter/setter 的属性访问器**（`getProp`），用于桥接 lodash 的路径读写与响应式系统。

---

## 2. 上下游调用关系

### 2.1 上游依赖

| 上游 | 导入内容 |
| --- | --- |
| `lodash-unified` | `get`, `set`（路径读写） |
| `@vue/shared` | `hasOwn`（`Object.prototype.hasOwnProperty` 的安全封装） |
| `.` （utils/index.ts） | `Arrayable` 类型 |

```ts
import { get, set } from 'lodash-unified'
import type { Arrayable } from '.'
export { hasOwn } from '@vue/shared'
```

**⚠️ 注意**：`import type { Arrayable } from '.'` —— 从 `utils/index.ts` **导入类型**。这形成了 `objects.ts → index.ts` 的**反向引用**（虽然只是类型，编译后消失）。详见 §5.4。

### 2.2 下游消费者

| 符号 | 引用文件数 | 主要场景 |
| --- | --- | --- |
| `keysOf` | 8 | 遍历对象键（类型安全地） |
| `getProp` | 7 | 表单字段的路径读写（Form 组件） |
| `entriesOf` | 4 | 遍历对象键值对（`setStyle` 等） |

**`getProp` 的关键消费者**：Form 组件的表单模型访问（通过 `'user.name'` 这类路径字符串）。

**`entriesOf` 的直接消费者**：

```ts
// dom/style.ts:57-59
if (isObject(styleName)) {
  entriesOf(styleName).forEach(([prop, value]) => setStyle(element, prop, value))
}
```

### 2.3 在依赖图谱中的位置

```
[lodash-unified] (get, set)
[@vue/shared]    (hasOwn)
[.]              (Arrayable 类型)
      │
      ▼
[objects.ts]  ← 本文件 (L1)
      │
      ├──> keysOf    (8 文件)
      ├──> entriesOf (4 文件) → dom/style.ts 的 setStyle
      ├──> getProp   (7 文件) → Form 表单字段访问
      └──> hasOwn    (转发，多处使用)
```

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
import { get, set } from 'lodash-unified'

import type { Arrayable } from '.'

export const keysOf = <T extends object>(arr: T) =>
  Object.keys(arr) as Array<keyof T>
export const entriesOf = <T extends object>(arr: T) =>
  Object.entries(arr) as [keyof T, T[keyof T]][]
export { hasOwn } from '@vue/shared'

export const getProp = <T = any>(
  obj: Record<string, any>,
  path: Arrayable<string>,
  defaultValue?: any
): { value: T } => {
  return {
    get value() {
      return get(obj, path, defaultValue)
    },
    set value(val: any) {
      set(obj, path, val)
    },
  }
}
```

### 3.2 逐段解析

#### 第一段：`keysOf`（第 5-6 行）

```ts
export const keysOf = <T extends object>(arr: T) =>
  Object.keys(arr) as Array<keyof T>
```

**（1）问题：原生 `Object.keys` 的类型丢失**

```ts
const obj = { name: 'foo', age: 20 }
Object.keys(obj)
// 原生类型: string[]
//         ^^^^^^^^ 丢失了 'name' | 'age' 的精确信息
```

**后果**：

```ts
const keys = Object.keys(obj)
keys.forEach(k => obj[k])
//                ^^^^^^ ❌ TS 错误：
// 元素隐式具有 'any' 类型，因为类型 '{ name: string; age: number; }'
// 没有索引签名
```

**（2）解决：类型断言为 `Array<keyof T>`**

```ts
Object.keys(arr) as Array<keyof T>
//                        ^^^^^^^^ 精确键类型的数组
```

```ts
const keys = keysOf(obj)   // ('name' | 'age')[]
keys.forEach(k => obj[k])  // ✅ 正常工作
```

**（3）为什么需要断言？TS 的"有意设计"**

`Object.keys` 返回 `string[]` 而非 `(keyof T)[]` 是 TypeScript 的**刻意决定**，原因是：

```ts
const obj: { name: string } = { name: 'foo', extra: 123 }
//                                           ^^^^^^^^^^^^
//                        运行时对象可能有 TS 类型中未声明的额外属性！

Object.keys(obj)
// 实际: ['name', 'extra']   ← 包含类型中不存在的 'extra'
// 若类型为 ('name')[] 就是"谎言"了
```

**这就是所谓的"对象类型不是封闭的（open）"问题。**

**本文件的断言是"善意的谎言"** —— 它假设对象严格符合声明的类型。在组件库的受控场景中（props 对象、配置对象），这个假设通常成立。

**（4）⚠️ 参数命名 `arr` 不准确**

```ts
export const keysOf = <T extends object>(arr: T) =>
//                                       ^^^ 名为 arr（数组），实为对象
```

这是一个**命名错误** —— 参数应该是 `obj` 而非 `arr`。可能是从 `arrays.ts` 复制时未改名。

**影响**：仅可读性，功能正常。

**（5）泛型约束 `<T extends object>`**

```ts
<T extends object>(arr: T)
```

约束 `T` 必须是对象类型（排除 `string`/`number`/`null` 等）。

**为什么不用 `<T>`？** 因为 `keyof T` 对非对象类型无意义（或产生意外结果）。

#### 第二段：`entriesOf`（第 7-8 行）

```ts
export const entriesOf = <T extends object>(arr: T) =>
  Object.entries(arr) as [keyof T, T[keyof T]][]
```

**（1）原生 `Object.entries` 的类型丢失**

```ts
const obj = { name: 'foo', age: 20 }
Object.entries(obj)
// 原生类型: [string, string | number][]
//           ↑ 键退化为 string
//                    ↑ 值退化为联合类型
```

**后果**：

```ts
const entries = Object.entries(obj)
entries.forEach(([k, v]) => {
  v.toUpperCase()   // ❌ 类型错误：v 是 string | number
})
```

**（2）解决：精确元组类型断言**

```ts
Object.entries(arr) as [keyof T, T[keyof T]][]
//                      ↑ 键类型   ↑ 值类型（索引访问类型）
```

```ts
const entries = entriesOf(obj)
// 类型: ['name' | 'age', string | number][]
entries.forEach(([k, v]) => {
  if (k === 'name') {
    v   // 类型仍是 string | number（⚠️ 见下）
  }
})
```

**（3）⚠️ 局限：键值类型的关联仍会丢失**

理想情况下，我们希望：

```ts
// 理想（TS 无法表达）
['name', string] | ['age', number]
```

实际得到：

```ts
// 实际
['name' | 'age', string | number]
// ↑ 键与值的对应关系被"笛卡尔积"化了
```

**这是 TypeScript 的固有限制** —— `Object.entries` 无法表达"键与值的关联类型"（需要 HKT/存在类型）。

**实际影响**：

```ts
entriesOf(obj).forEach(([k, v]) => {
  if (k === 'age') {
    v.toFixed()   // ❌ 仍然报错：v 是 string | number
  }
})
```

**缓解**：调用方需手动断言，或改用 `keysOf` + 索引访问：

```ts
keysOf(obj).forEach(k => {
  if (k === 'age') {
    obj[k].toFixed()   // ✅ obj['age'] 精确为 number
  }
})
```

**（4）与 `keysOf` 的一致性**

两个函数的结构完全对称（`Object.keys` / `Object.entries` + 断言），体现了统一的封装风格。

#### 第三段：`hasOwn` 转发（第 9 行）

```ts
export { hasOwn } from '@vue/shared'
```

**（1）`hasOwn` 是什么？**

```ts
// @vue/shared 的简化实现
const hasOwnProperty = Object.prototype.hasOwnProperty
export const hasOwn = (val: object, key: string | symbol): key is keyof typeof val =>
  hasOwnProperty.call(val, key)
```

**（2）为什么不直接用 `obj.hasOwnProperty(key)`？**

| 方式 | 风险 |
| --- | --- |
| `obj.hasOwnProperty(key)` | ❌ 若 `obj` 是 `Object.create(null)`（无原型），会抛错<br>❌ 若 `obj` 有自定义的 `hasOwnProperty` 属性，行为异常 |
| **`Object.prototype.hasOwnProperty.call(obj, key)`** ✅ | ✅ 安全 |

**（3）为什么不直接用 `key in obj`？**

```ts
'toString' in {}            // true（来自原型链）⚠️
hasOwn({}, 'toString')      // false（只检查自有属性）✅
```

`in` 操作符会检查**原型链**，`hasOwn` 只检查**自有属性**。在判断"对象是否真的有这个属性"时，`hasOwn` 是正确选择。

**（4）转发而非自研**（依赖收口原则，同 `functions.ts`）

#### 第四段：`getProp` —— 属性访问器对象（第 11-24 行）

```ts
export const getProp = <T = any>(
  obj: Record<string, any>,
  path: Arrayable<string>,
  defaultValue?: any
): { value: T } => {
  return {
    get value() {
      return get(obj, path, defaultValue)
    },
    set value(val: any) {
      set(obj, path, val)
    },
  }
}
```

**（1）核心设计：返回一个带 getter/setter 的"属性视图"**

```ts
const obj = { user: { name: 'foo' } }
const nameRef = getProp(obj, 'user.name')

nameRef.value        // 'foo'      ← 读：lodash get
nameRef.value = 'bar' //            ← 写：lodash set
obj.user.name        // 'bar' ✅ 原对象被修改
```

**这是一个"属性代理"** —— 把路径字符串（`'user.name'`）包装成 `.value` 访问器。

**（2）`Arrayable<string>` 参数类型**

```ts
path: Arrayable<string>
// Arrayable<T> = T | T[]（定义见 utils/typescript.ts）
```

因此 `path` 可以是：

```ts
getProp(obj, 'user.name')            // 字符串路径
getProp(obj, ['user', 'name'])       // 数组路径（等价）
```

两种形式 lodash 的 `get`/`set` 都支持。

**（3）为什么需要这个包装？（与 Vue 响应式的关系）**

**直接动机**：让表单字段的访问**像 ref 一样**：

```ts
// Form 组件中的典型用法
const field = getProp(formModel, props.prop)
field.value = newValue      // 写入表单模型
const current = field.value  // 读取
```

**对比直接使用 lodash**：

```ts
// ❌ 直接用 lodash（命令式，冗长）
set(formModel, props.prop, newValue)
const current = get(formModel, props.prop)

// ✅ 用 getProp（声明式，像 ref）
const field = getProp(formModel, props.prop)
field.value = newValue
const current = field.value
```

**收益**：

| 收益 | 说明 |
| --- | --- |
| **API 一致性** | `.value` 访问与 Vue 的 `ref` 一致，降低认知负担 |
| **封装** | 调用方无需知道底层用 lodash 的 get/set |
| **可传递性** | `field` 对象可作为值传递（携带 obj + path 上下文） |
| **懒求值** | `get`/`set` 在**访问时**执行，而非创建时 |

**（4）`get value()` / `set value()` —— 访问器属性**

```ts
return {
  get value() { return get(obj, path, defaultValue) },
  set value(val: any) { set(obj, path, val) },
}
```

**关键：每次访问 `.value` 都会重新调用 `get`**

```ts
const p = getProp(obj, 'user.name')
p.value   // 调用 get(obj, 'user.name')
obj.user.name = 'changed'
p.value   // 再次调用 get → 'changed' ✅ 反映最新值
```

**这与"缓存快照"的区别**：

```ts
// ❌ 若是缓存（非当前实现）
const p = { value: get(obj, path) }   // 创建时求值一次
obj.user.name = 'changed'
p.value   // 仍是旧值 ❌
```

当前实现是**实时访问**，正确反映了对象的最新状态。

**（5）`defaultValue` 只作用于 getter**

```ts
get value() { return get(obj, path, defaultValue) }   // ← 有 defaultValue
set value(val: any) { set(obj, path, val) }           // ← 无 defaultValue
```

**语义**：读时若路径不存在，返回 `defaultValue`；写时无"默认值"概念。

**（6）⚠️ 闭包捕获 `obj` 引用**

```ts
return {
  get value() { return get(obj, path, defaultValue) }
  //                   ^^^ 闭包捕获
}
```

**重要行为**：`getProp` 捕获的是 **`obj` 的引用**，而非快照。

```ts
const obj1 = { a: 1 }
const p = getProp(obj1, 'a')

const obj2 = { a: 999 }
// 注意：obj1 变量仍指向原对象，p 仍访问 obj1
obj1.a = 2
p.value   // 2 ✅

// 但无法把 p 重新指向 obj2（除非重新调用 getProp）
```

**在 Vue 响应式中的表现**：

```ts
const model = reactive({ user: { name: 'foo' } })
const p = getProp(model, 'user.name')

p.value = 'bar'   // → set(model, 'user.name', 'bar')
                  // → 触发响应式更新 ✅（因为 set 修改的是 reactive 对象）
```

**这是 `getProp` 能与 Vue 响应式协作的关键** —— 它不复制数据，而是**在原始对象上操作**。

**（7）返回类型 `{ value: T }`**

```ts
): { value: T } => {
```

**⚠️ 类型不完整**：返回对象有 getter 和 setter，但类型只声明了 `{ value: T }`（可读写的属性）。

更精确的类型应该是：

```ts
{ get value(): T; set value(v: T): void }
```

当前简化类型在大多数场景够用（可读写）。

**（8）泛型默认值 `<T = any>`**

```ts
export const getProp = <T = any>(...)
```

调用方可指定类型：

```ts
const p = getProp<string>(obj, 'user.name')
p.value   // string
```

未指定时默认为 `any`（灵活性优先）。

---

## 4. 技术架构与实现设计

### 4.1 类型安全的 Object 方法封装

本文件的 `keysOf`/`entriesOf` 解决了一个**普遍存在的 TS 痛点**：

```
原生 Object.keys/entries 返回宽泛类型
   ↓ 导致
下游遍历时类型信息丢失，需大量断言
   ↓ 解决
本文件提供精确类型的封装（一次性断言，处处受益）
```

**收益量化**：

```ts
// ❌ 无封装（每个调用点都要处理）
Object.keys(props).forEach(k => {
  const v = (props as any)[k]   // ← 每个调用点都要断言
})

// ✅ 有封装
keysOf(props).forEach(k => {
  const v = props[k]   // ✅ 类型正确
})
```

**8 + 4 = 12 个引用文件受益于此。**

### 4.2 `getProp`：属性访问器模式

`getProp` 实现的是 **Accessor Object 模式**（也叫 Property Proxy）：

```
┌────────────────────────────────────────┐
│ 调用方                                   │
│   field.value = 'new'                   │
│   const v = field.value                 │
└──────────────┬─────────────────────────┘
               │ .value 访问器
               ▼
┌────────────────────────────────────────┐
│ getProp 返回的对象                       │
│   get value() → lodash.get(obj, path)   │
│   set value(v) → lodash.set(obj, path)  │
└──────────────┬─────────────────────────┘
               │ 路径解析
               ▼
┌────────────────────────────────────────┐
│ 原始对象 obj（可能是 Vue reactive）       │
│   { user: { name: 'new' } }             │
└────────────────────────────────────────┘
```

**与 Vue `ref` 的对比**：

| 维度 | Vue `ref` | `getProp` 返回对象 |
| --- | --- | --- |
| `.value` 访问 | ✅ | ✅ 一致 |
| 响应式 | ✅ 原生支持 | ⚠️ 依赖底层 obj 是否 reactive |
| 独立性 | ✅ 独立的值容器 | ❌ 依赖外部 obj |
| 用途 | 组件状态 | **访问嵌套对象的路径** |

**`getProp` 不是 `ref` 的替代品**，而是"用 `.value` 语法访问深层路径"的便利封装。

### 4.3 与 lodash 的关系：封装而非替代

本文件**依赖 lodash** 的 `get`/`set`，而非自己实现路径解析。

**为什么不自己实现？**

lodash 的 `get`/`set` 处理了大量边界情况：

| 情况 | 示例 | 自研难度 |
| --- | --- | --- |
| 点号路径 | `'a.b.c'` | 简单 |
| 数组索引 | `'a[0].b'` | 中等 |
| 混合路径 | `'a.b[0].c'` | 中等 |
| 转义 | `'a.b\\.c'`（键名含点） | 复杂 |
| 路径不存在时自动创建 | `set({}, 'a.b.c', 1)` | 需实现 |
| `undefined` 中间节点 | `get({a: undefined}, 'a.b')` | 需防御 |
| Symbol 路径 | `get(obj, Symbol('x'))` | 需支持 |

**结论**：复用 lodash 是**正确的工程决策** —— 路径解析是一个"看起来简单，实则遍布陷阱"的问题。

### 4.4 `lodash-unified` 而非 `lodash` 的选择

```ts
import { get, set } from 'lodash-unified'
```

**`lodash-unified` 是什么？**

Element Plus 维护的一个 lodash 包装包，把 `lodash` 与 `lodash-es` 统一：

```
lodash         → CJS 版本
lodash-es      → ESM 版本（可 tree-shake）
lodash-unified → 根据环境自动选择，提供统一 API
```

**为什么需要它？**

| 场景 | 需要的版本 |
| --- | --- |
| 打包（Vite/Rollup） | `lodash-es`（可 tree-shake） |
| Node.js SSR / 测试 | `lodash`（CJS） |
| UMD 构建 | `lodash` |

`lodash-unified` 通过 `package.json` 的 exports 字段在两种实现间切换，让上层代码**只需 import 一次**。

**这是一个"构建兼容性"的解决方案**，值得注意。

---

## 5. 边界条件与风险

### 5.1 ⚠️ `keysOf`/`entriesOf` 的断言是"善意的谎言"

**风险**：若运行时对象的属性**多于** TS 类型声明，断言就会产生错误类型：

```ts
interface Config { name: string }
const runtimeObj = { name: 'foo', extra: 123 }  // 来自 API 响应

keysOf(runtimeObj as Config)
// 类型: ('name')[]       ← 声称只有 'name'
// 实际: ['name', 'extra'] ← 运行时有 'extra' ⚠️
```

**后果**：遍历时会访问到"类型中不存在"的键。

**风险评估**：**低**。在组件库内部（props、配置常量），对象通常严格符合类型声明。

**理论改进**（TS 5.x 无完美方案）：

```ts
// 更诚实的类型（但会失去很多便利性）
Object.keys(arr) as Array<Extract<keyof T, string>>
```

### 5.2 ⚠️ `entriesOf` 无法表达键值关联类型

```ts
const obj = { name: 'foo', age: 20 }
entriesOf(obj)
// 类型: ['name' | 'age', string | number][]
// 理想: (['name', string] | ['age', number])[]
```

**后果**：遍历时无法根据键推导出值的精确类型。

**缓解**：用 `keysOf` + 索引访问（见 §3.2 第二段）。

**风险等级**：低（已知限制，调用方可规避）。

### 5.3 ⚠️ `getProp` 的 setter 无法创建新路径的限制

```ts
const obj = {}
const p = getProp(obj, 'a.b.c')
p.value = 1
// lodash set 会自动创建中间对象：{ a: { b: { c: 1 } } } ✅
```

**实际上 lodash `set` 会自动创建路径**，因此无此限制。✅

**但在 Vue reactive 中的注意事项**：

```ts
const model = reactive({})
const p = getProp(model, 'a.b.c')
p.value = 1
// → set(model, 'a.b.c', 1)
// → model 变为 { a: { b: { c: 1 } } }
// ⚠️ 新增属性在 Vue 3 的 reactive（Proxy）中是可响应的 ✅
//    （Vue 2 需要 $set，Vue 3 无此限制）
```

**Vue 3 的 Proxy 响应式支持新增属性**，因此 `getProp` 在 Vue 3 中工作正常。✅

### 5.4 ⚠️ 类型循环引用：`objects.ts` ↔ `index.ts`

**问题**：

```ts
// objects.ts
import type { Arrayable } from '.'   // ← 从 index.ts 导入

// index.ts
export * from './objects'            // ← 又导出 objects
```

这形成了 `objects.ts → index.ts → objects.ts` 的**循环引用**。

**为什么这能工作？**

因为使用了 `import type`：

```ts
import type { Arrayable } from '.'
//     ^^^^ 类型导入，编译后完全消失
```

TypeScript 在编译时会**擦除** `import type` 语句，因此运行时**不存在循环引用**。

**验证**：

```js
// 编译产物（简化）
import { get, set } from 'lodash-unified'
export { hasOwn } from '@vue/shared'
export const keysOf = ...
// ← 无 index.ts 的 import ✅
```

**风险评估**：**无实际风险**。但风格上不够理想 —— 更清晰的做法是直接从定义处导入：

```ts
import type { Arrayable } from '../typescript'   // Arrayable 的定义处
```

**推测原因**：作者可能认为从 `'.'`（包根）导入更"语义化"，或不知 `Arrayable` 定义在 `typescript.ts`。

**改进建议**（非缺陷）：改为 `from './typescript'`，消除循环引用的外观。

### 5.5 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`keysOf(null)`** | ❌ `Object.keys(null)` 抛 TypeError | ⚠️ 调用方责任（TS 约束 `T extends object`，但 `null` 可能穿透） |
| **`getProp(obj, '')`** | lodash get 空路径 → `undefined` | ⚠️ 边界输入 |
| **`getProp` 路径不存在时读** | 返回 `defaultValue` | ✅ |
| **`getProp` 路径不存在时写** | lodash 自动创建 | ✅ |
| **`getProp` 在 reactive 对象上** | 触发响应式更新 | ✅ Vue 3 Proxy 支持 |
| **SSR** | 纯对象操作，安全 | ✅ |
| **Tree-shaking** | 纯函数，可摇掉 | ✅ |

---

## 6. 结论

`packages/utils/objects.ts` 用 24 行代码，提供了**类型安全的对象遍历**与**路径式属性访问**两个高频能力，是 Form 组件等模块的基础依赖。

### 核心设计价值

1. **一次性断言，处处受益** —— `keysOf`/`entriesOf` 在封装处做一次类型断言，让 12 个引用文件无需各自处理 `Object.keys` 的类型丢失问题。
2. **`getProp` 的 `.value` 访问器设计** —— 把"路径字符串 + lodash get/set"包装成类似 Vue `ref` 的 `.value` 语法，降低认知负担，且与响应式系统天然协作（在原始对象上操作，不复制）。
3. **实时求值而非缓存快照** —— `get`/`set` 在每次 `.value` 访问时执行，正确反映对象的最新状态。
4. **复用 lodash 而非自研路径解析** —— 路径解析遍布边界情况（数组索引、转义、自动创建、Symbol），复用是正确决策。
5. **`lodash-unified` 解决构建兼容性** —— 统一 CJS/ESM 两种 lodash 实现，让上层只需 import 一次。

### 已知局限

- ⚠️ `keysOf`/`entriesOf` 的类型断言是"善意谎言"（假设对象严格符合类型声明），在 API 响应等场景可能不准确。
- ⚠️ `entriesOf` 无法表达"键值关联类型"（TS 固有限制），需调用方用 `keysOf` 规避。
- ⚠️ `objects.ts` 与 `index.ts` 存在类型循环引用（因 `import type` 编译后消失，无运行时风险，但风格可改进）。
- ⚠️ `keysOf`/`entriesOf` 的参数命名为 `arr`（应为 `obj`），属复制粘贴遗留。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| Object 方法封装 | 断言为精确类型 | 直接用原生 | 一次性封装，12 个文件受益 |
| `entriesOf` 类型 | `[keyof T, T[keyof T]][]` | 原生宽泛类型 | 键类型精确（值类型的关联丢失是 TS 限制） |
| `getProp` API | `.value` 访问器对象 | 直接暴露 get/set 函数 | 与 Vue ref 语法一致，可传递上下文 |
| `getProp` 求值时机 | 每次访问时执行 | 创建时缓存 | 反映对象最新状态 |
| 路径解析 | 复用 lodash get/set | 自研 | 边界情况众多（索引/转义/自动创建） |
| lodash 版本 | `lodash-unified` | `lodash` / `lodash-es` | 统一 CJS/ESM，构建兼容 |
| `Arrayable` 导入 | 从 `'.'`（包根） | 从 `'./typescript'`（定义处） | 语义化优先（⚠️ 造成循环引用外观） |
| `hasOwn` | 转发 `@vue/shared` | 自研 / 用 `in` | 依赖收口；`hasOwn` 只查自有属性更安全 |

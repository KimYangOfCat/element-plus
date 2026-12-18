# `packages/utils/strings.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/strings.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 14 行 |
| 导出符号 | `camelize`、`hyphenate`（转发），`kebabCase`（别名），`escapeStringRegexp`、`capitalize`（自有实现） |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**字符串处理工具集**：把 Vue 内部的命名转换函数收口转发，并补充 **正则转义** 与 **首字母大写（类型增强版）** 两个自有实现。

---

## 2. 上下游调用关系

### 2.1 上游依赖

| 上游 | 导入内容 |
| --- | --- |
| `@vue/shared` | `camelize`, `hyphenate`, `capitalize as toCapitalize` |

### 2.2 下游消费者

| 符号 | 引用文件数 | 主要场景 |
| --- | --- | --- |
| `camelize` | 约 10+（`dom/style.ts`、`vue/vnode.ts` 等） | kebab-case → camelCase（CSS 属性名、props key 规范化） |
| `kebabCase` / `hyphenate` | 若干 | 组件名 → CSS 类名 |
| `escapeStringRegexp` | 5 | 用户输入作为正则时的转义（搜索、过滤） |
| `capitalize` | 3 | 字符串首字母大写 |

**`camelize` 的关键消费者**：

```ts
// dom/style.ts:37
let key = camelize(styleName)   // 'font-size' → 'fontSize'

// vue/vnode.ts:131
props[camelize(key)] = raw[key]  // VNode props key 规范化
```

### 2.3 在依赖图谱中的位置

```
[@vue/shared]  (camelize, hyphenate, capitalize)
      │
      ▼
[strings.ts]  ← 本文件 (L1)
      │
      ├──> [dom/style.ts]   （CSS 属性名转换）
      ├──> [vue/vnode.ts]   （props key 规范化）
      └──> 5 个文件（escapeStringRegexp，用户输入转义）
```

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
import { camelize, hyphenate, capitalize as toCapitalize } from '@vue/shared'

export { camelize, hyphenate }
export const kebabCase = hyphenate

/**
 * fork from {@link https://github.com/sindresorhus/escape-string-regexp}
 */
export const escapeStringRegexp = (string = '') =>
  string.replace(/[|\\{}()[\]^$+*?.]/g, '\\$&').replace(/-/g, '\\x2d')

// NOTE: improve capitalize types. Restore previous code after the [PR](https://github.com/vuejs/core/pull/6212) merge
export const capitalize = <T extends string>(str: T) =>
  toCapitalize(str) as Capitalize<T>
```

### 3.2 逐段解析

#### 第一段：Vue 函数转发与别名（第 1-4 行）

```ts
import { camelize, hyphenate, capitalize as toCapitalize } from '@vue/shared'

export { camelize, hyphenate }
export const kebabCase = hyphenate
```

**（1）`capitalize as toCapitalize` 的改名原因**

```ts
import { capitalize as toCapitalize } from '@vue/shared'
//                  ^^^^^^^^^^^^^^^^^ 改名
```

**因为本文件要导出自己的 `capitalize`**（第 13-14 行，类型增强版）。若不改名，会**命名冲突**：

```ts
// ❌ 不改名会冲突
import { capitalize } from '@vue/shared'
export const capitalize = (str) => ...   // ❌ 重复声明
```

改名后，内部引用用 `toCapitalize`，对外导出的增强版用 `capitalize`。**这是"包装增强"模式的标准做法**。

**（2）`kebabCase = hyphenate` 的别名设计**

```ts
export const kebabCase = hyphenate
```

**同一个函数，两个名字**：

| 名字 | 来源 | 语义 |
| --- | --- | --- |
| `hyphenate` | Vue 内部命名 | "用连字符连接" |
| `kebabCase` | 通用编程术语 | "烤串命名法" |

**为什么要两个名字？**

- `hyphenate` 是 Vue 生态的既有叫法，转发它保持生态一致
- `kebabCase` 是**更广为人知的通用术语**（lodash 就叫 `kebabCase`）
- 提供两个名字，让不同背景的开发者都能找到熟悉的那个

**收益 vs 代价**：

| 维度 | 评价 |
| --- | --- |
| 开发者体验 | ✅ 两种命名习惯都支持 |
| API 冗余 | ⚠️ 同一功能两个名字，增加 API 面积 |
| 一致性风险 | ⚠️ 团队可能混用两个名字 |

**评估**：轻微冗余，但符合"降低认知摩擦"的目标。属于可接受的设计。

#### 第二段：正则转义（第 6-10 行）

```ts
/**
 * fork from {@link https://github.com/sindresorhus/escape-string-regexp}
 */
export const escapeStringRegexp = (string = '') =>
  string.replace(/[|\\{}()[\]^$+*?.]/g, '\\$&').replace(/-/g, '\\x2d')
```

**（1）为什么需要正则转义？（防正则注入）**

**问题场景**：

```ts
// 用户搜索 "hello(world"
const keyword = 'hello(world'
const regex = new RegExp(keyword)
// ❌ SyntaxError: Invalid regular expression: Unmatched ')' 
//    因为 '(' 与 ')' 是正则元字符

// ✅ 转义后
const regex = new RegExp(escapeStringRegexp(keyword))
// → /hello\(world/，按字面匹配 ✅
```

**这是"正则注入（Regex Injection）"防护** —— 与 SQL 注入、XSS 同类的输入处理问题。

**（2）两次 `replace` 的作用**

**第一次 `replace`**：

```ts
string.replace(/[|\\{}()[\]^$+*?.]/g, '\\$&')
```

| 部分 | 说明 |
| --- | --- |
| `/[...]/g` | 字符类，匹配其中任一字符，`g` 全局 |
| 字符集 `[|\\{}()[\]^$+*?.]` | 需要转义的正则元字符 |
| `'\\$&'` | 替换为 `\` + 原字符（`$&` 是"匹配到的完整内容"） |

**字符集中每个字符的含义**：

| 字符 | 正则中的含义 |
| --- | --- |
| `\|` | 或（alternation） |
| `\\` | 转义符本身 |
| `{` `}` | 量词 `{n,m}` |
| `(` `)` | 分组 |
| `[` `]` | 字符类 |
| `^` | 行首 / 取反 |
| `$` | 行尾 |
| `+` | 量词（1+） |
| `*` | 量词（0+） |
| `?` | 量词（0或1） |
| `.` | 任意字符 |

**第二次 `replace`**：

```ts
.replace(/-/g, '\\x2d')
```

**为什么 `-` 要单独处理，且用 `\x2d` 而非 `\-`？**

```
\-   在字符类外部是合法的，但在【字符类内部】有歧义：
     [a\-z] 中 \- 表示字面量 -
     但在某些解析器/老浏览器中可能不兼容

\x2d 是 - 的十六进制转义（2d = 45 = '-' 的 ASCII 码）
     ✅ 在任何上下文都无歧义
```

**收益**：`\x2d` 保证生成的正则在**任何位置**（尤其字符类内部 `[...]`）都正确解析。

**为什么 `-` 不在第一次的字符集中？**

因为若用 `'\\$&'` 替换 `-`，得到的是 `\-`，而非 `\x2d`。为了得到 `\x2d`，必须单独处理。

**（3）默认参数 `string = ''`**

```ts
(string = '') => ...
```

**防御性设计**：

```ts
escapeStringRegexp()          // '' → ''（不崩溃）✅
escapeStringRegexp(undefined) // '' → '' ✅
```

若无默认参数，`undefined.replace(...)` 会抛 `TypeError`。

**（4）`fork from escape-string-regexp` 的意义**

注释表明这是从 sindresorhus 的知名库**复制**（fork）而来，而非 npm 依赖。

**为什么不直接安装依赖？**

| 理由 | 说明 |
| --- | --- |
| **体积极小** | 该函数只有 2 行，引入一个 npm 包不划算 |
| **零依赖原则** | 组件库应尽量减少对外部包的依赖（减少版本冲突风险） |
| **可控性** | 自己维护可按需调整（如本文件就自定义了 `\x2d`） |
| **Tree-shaking** | 内联函数可完美摇掉 |

**这是"该抄就抄"的务实决策** —— 对于几行代码的工具，内联优于加依赖。

#### 第三段：类型增强的 `capitalize`（第 12-14 行）

```ts
// NOTE: improve capitalize types. Restore previous code after the [PR](https://github.com/vuejs/core/pull/6212) merge
export const capitalize = <T extends string>(str: T) =>
  toCapitalize(str) as Capitalize<T>
```

**（1）为什么需要包装 Vue 的 `capitalize`？**

**Vue 原版的返回类型**：

```ts
// @vue/shared
export const capitalize = (str: string) => str.charAt(0).toUpperCase() + str.slice(1)
// 返回类型: string  ← 丢失了字面量信息
```

**问题**：

```ts
const s = capitalize('hello')
//    ^? string  ← TS 只知道是 string，不知道是 'Hello'
```

**本文件的增强版**：

```ts
export const capitalize = <T extends string>(str: T) =>
  toCapitalize(str) as Capitalize<T>
// 返回类型: Capitalize<T>
```

```ts
const s = capitalize('hello')
//    ^? Capitalize<'hello'> = 'Hello'  ✅ 精确的字面量类型
```

**（2）泛型与 `Capitalize<T>` 的协作**

```ts
<T extends string>(str: T) => toCapitalize(str) as Capitalize<T>
```

| 部分 | 作用 |
| --- | --- |
| `<T extends string>` | 泛型参数 T，约束为 string 子类型 |
| `(str: T)` | 参数类型捕获为**字面量类型**（如 `'hello'`） |
| `Capitalize<T>` | TS 内置工具类型，把首字母转为大写 |
| `as Capitalize<T>` | 类型断言（因为 Vue 原版返回 `string`） |

**类型流转**：

```
输入 'hello'  (字面量类型)
   ↓ T = 'hello'
   ↓ Capitalize<'hello'>
输出类型 'Hello'  ✅
```

**（3）`as` 断言的必要性**

```ts
toCapitalize(str) as Capitalize<T>
//                   ^^^^^^^^^^^^^ 必须断言
```

因为 `toCapitalize` 的返回类型是 `string`，TS 无法自动推导出 `Capitalize<T>`。断言是**人为告诉 TS"我知道运行时结果就是这个类型"**。

**这是否是"类型谎言"？**

运行时 `toCapitalize('hello')` 确实返回 `'Hello'`，与 `Capitalize<'hello'>` 一致。因此**断言是诚实的**。

**边界情况**：

```ts
capitalize('')        // Capitalize<''> = ''  ✅ 运行时也返回 ''
capitalize('é')       // Capitalize<'é'> = 'É'  ✅
capitalize('123abc')  // Capitalize<'123abc'> = '123abc'  ✅（数字无大写）
```

TS 的 `Capitalize` 与 JS 的 `toUpperCase` 在绝大多数情况下一致。

**（4）NOTE 注释的意义**

```ts
// NOTE: improve capitalize types. Restore previous code after the [PR](https://github.com/vuejs/core/pull/6212) merge
```

这行注释说明了：

1. **当前做法的目的**：`improve capitalize types`（改进首字母大写的类型）
2. **这是临时方案**：`Restore previous code after the PR merge`（等 Vue 的 PR 6212 合并后恢复）
3. **引用了具体的上游 PR**：方便未来跟进

**这是一个优秀的"技术债注释"** —— 它不仅说明了"为什么这么做"，还指明了"什么时候可以撤销"。

---

## 4. 技术架构与实现设计

### 4.1 三种不同的"包装"模式

本文件展示了对外部函数**三种不同的包装策略**：

| 符号 | 模式 | 说明 |
| --- | --- | --- |
| `camelize`、`hyphenate` | **纯转发** | `export { camelize, hyphenate }`，无改动 |
| `kebabCase` | **别名** | `export const kebabCase = hyphenate`，换名字 |
| `capitalize` | **类型增强** | 包装 + 泛型 + 断言，改进返回类型 |

**决策依据**：

```
外部函数够用吗？
  ├─ 是，且命名合适 → 纯转发（camelize）
  ├─ 是，但命名不熟悉 → 加别名（kebabCase）
  └─ 否（类型不够好）→ 包装增强（capitalize）
```

**这体现了"最小化改动"的原则** —— 能转发就转发，只在必要时才包装。

### 4.2 正则转义的安全价值

`escapeStringRegexp` 防护的是**正则注入**，一种常被忽视的安全问题：

| 注入类型 | 防护手段 | 本仓库对应 |
| --- | --- | --- |
| SQL 注入 | 参数绑定 | 无数据库，不适用 |
| XSS | HTML 转义 | Vue 模板默认转义 |
| **正则注入** | **正则元字符转义** ✅ | **`escapeStringRegexp`** |

**攻击/故障场景**：

```ts
// 场景：用户搜索框输入，构造 RegExp 做高亮
const keyword = getUserInput()   // 用户输入 "("
new RegExp(keyword, 'g')
// ❌ SyntaxError → 页面崩溃（DoS 的一种简单形式）

// 更隐蔽的场景：ReDoS（正则表达式拒绝服务）
const keyword = '(a+)+$'
new RegExp(keyword)
// →  catastrophic backtracking，CPU 100%
```

**转义后的行为**：

```ts
escapeStringRegexp('(a+)+$')  // '\\(a\\+\\)\\+\\$'
new RegExp(...)                // 按字面匹配，无 ReDoS 风险 ✅
```

**⚠️ 局限**：`escapeStringRegexp` 只转义**语法元字符**，无法防止"合法但低效的正则"（如 `a{1000}{1000}`）。完整的 ReDoS 防护需要额外的复杂度分析。但对于"把用户输入当作字面量匹配"这一最常见场景，本函数足够。

### 4.3 依赖收口 + 零依赖的双重策略

本文件体现了两种相反但互补的策略：

| 策略 | 应用对象 | 理由 |
| --- | --- | --- |
| **依赖收口** | `camelize` / `hyphenate` / `capitalize` | 转发 `@vue/shared`，隔离上游变化 |
| **零依赖内联** | `escapeStringRegexp` | 函数体仅 2 行，内联优于加 npm 依赖 |

**决策标准**：

```
转发 vs 内联？
  ├─ 函数复杂 / 有边界情况 → 转发成熟实现（camelize 需处理 Unicode 等）
  ├─ 函数简单 / 无边界情况 → 内联（escapeStringRegexp 仅 2 行）
  └─ 上游未提供 → 内联自研
```

### 4.4 类型增强作为"临时补丁"的工程实践

`capitalize` 的包装是一个**等待上游修复的临时方案**，其工程实践值得借鉴：

```ts
// NOTE: improve capitalize types. Restore previous code after the [PR](https://github.com/vuejs/core/pull/6212) merge
```

**优秀的临时方案应具备**：

| 要素 | 本文件 |
| --- | --- |
| 说明"为什么" | ✅ `improve capitalize types` |
| 说明"何时可撤销" | ✅ `after the PR merge` |
| 提供可追踪的引用 | ✅ PR URL |
| 不破坏现有 API | ✅ 签名与 Vue 原版兼容（只是类型更精确） |

**反面案例**（应避免）：

```ts
// ❌ 坏的临时方案注释
// TODO: fix this
// hack here
```

本文件的注释是**可执行的知识** —— 未来维护者看到它，能立即判断"现在能否删除这段包装代码"。

---

## 5. 边界条件与风险

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`escapeStringRegexp()` 无参** | 默认 `''` → `''` | ✅ 防御性默认参数 |
| **`escapeStringRegexp(null)`** | ❌ `null.replace` → TypeError | ⚠️ 只处理了 `undefined`，未处理 `null` |
| **`escapeStringRegexp('a-b')`** | `'a\\x2db'` | ✅ 正确转义 `-` |
| **`capitalize('')`** | `''`（类型 `''`） | ✅ 类型与运行时一致 |
| **`capitalize('123')`** | `'123'` | ✅ |
| **`capitalize` 非字符串输入** | TS 类型约束 `T extends string` | ✅ 编译期拦截 |
| **`camelize('font-size')`** | `'fontSize'` | ✅ |
| **`camelize('--custom-prop')`** | `'-customProp'`（Vue 实现） | ⚠️ Vue 行为，非本文件问题 |
| **SSR** | 纯字符串操作，安全 | ✅ |

### 5.1 ⚠️ `escapeStringRegexp(null)` 会崩溃

```ts
export const escapeStringRegexp = (string = '') => ...
//                                        ^^^^ 默认值只在 undefined 时生效
```

| 输入 | 行为 |
| --- | --- |
| `undefined` | ✅ 走默认值 → `''` |
| `null` | ❌ `null.replace(...)` → TypeError |

**为什么？** ES6 默认参数只在值为 `undefined` 时生效，`null` 不触发。

**修复方案**（若需要）：

```ts
export const escapeStringRegexp = (string?: string | null) =>
  (string ?? '').replace(...)...
```

**风险评估**：**低**。5 个引用点的输入通常来自 props（有类型约束）或内部变量，不会是 `null`。

### 5.2 ⚠️ `capitalize` 的类型断言在极端情况下可能不准确

**TS 的 `Capitalize<T>`** 基于 Unicode 大小写映射的**简化实现**，与 JS 运行时 `toUpperCase()` 在极少数字符上可能不同：

| 字符 | JS `toUpperCase` | TS `Capitalize` |
| --- | --- | --- |
| `'ß'`（德语） | `'SS'`（变长！） | ⚠️ 可能不一致 |
| `'ﬁ'`（连字） | `'FI'` | ⚠️ 可能不一致 |
| 土耳其语 `'i'` | 取决于 locale | ⚠️ locale 无关 |

**影响**：类型断言声称 `Capitalize<'ß'>`，运行时返回 `'SS'`（2 字符）。类型与实际不符。

**实际风险**：**极低**。这些字符在组件库的 `capitalize` 使用场景（如生成组件名、CSS 类名）中不会出现。

### 5.3 ⚠️ 双命名（`hyphenate` / `kebabCase`）的一致性风险

两个名字指向同一函数，团队混用会降低代码一致性：

```ts
// 文件 A
import { hyphenate } from '@element-plus/utils'
// 文件 B
import { kebabCase } from '@element-plus/utils'
```

**影响**：可读性轻微下降（读者需要知道两者等价）。

**评估**：可接受。提供别名是常见的 API 友好性设计。

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **转义后用于字符类内部** | `[\x2d...]` 正确解析 | ✅ 正是 `\x2d` 的价值 |
| **重复转义** | 会双重转义（`\(` → `\\\(`） | ⚠️ 调用方不应重复调用 |
| **Tree-shaking** | 全部可摇掉 | ✅ |

---

## 6. 结论

`packages/utils/strings.ts` 用 14 行代码，展示了**三种不同的外部函数包装策略**，并提供了一个**常被忽视的安全工具**（正则转义）。

### 核心设计价值

1. **三种包装模式的正确选型** —— 纯转发（camelize/hyphenate，够用就转发）、别名（kebabCase，降低认知摩擦）、类型增强（capitalize，改进返回字面量类型）。体现了"最小化改动"原则。
2. **正则注入防护** —— `escapeStringRegexp` 转义 11 类正则元字符，防止用户输入导致 `SyntaxError` 崩溃或 ReDoS。`\x2d` 的特殊处理保证在字符类内部也正确解析。
3. **零依赖内联的正确决策** —— 2 行的 `escapeStringRegexp` 内联（fork）而非引入 npm 包，符合"小工具内联优于加依赖"的原则。
4. **类型增强的工程规范** —— `capitalize` 用泛型 + `Capitalize<T>` 提供精确的字面量返回类型，且 NOTE 注释指明了"何时可撤销这一临时方案"，是技术债管理的优秀范例。

### 已知局限

- ⚠️ `escapeStringRegexp(null)` 会抛 TypeError（默认参数只处理 `undefined`），风险低但存在。
- ⚠️ `capitalize` 的类型断言在极少数 Unicode 字符（如德语 `ß` → `SS`）上可能与运行时不符，实际场景不涉及。
- ⚠️ `hyphenate` / `kebabCase` 双命名可能降低代码一致性（可接受的设计取舍）。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| `camelize`/`hyphenate` | 纯转发 | 自研 | 够用就转发，依赖收口隔离上游变化 |
| `kebabCase` | 提供别名 | 只用 `hyphenate` | 覆盖两种命名习惯，降低认知摩擦 |
| `capitalize` | 泛型包装增强 | 纯转发 | 改进返回类型（`string` → `Capitalize<T>`） |
| `escapeStringRegexp` | 内联（fork） | npm 依赖 | 仅 2 行，零依赖原则；可自定义 `\x2d` |
| `-` 的转义 | `\x2d` 十六进制 | `\-` | 在字符类内部（`[...]`）无歧义 |
| 默认参数 | `string = ''` | 无 / `?? ''` | 防御 `undefined`（未覆盖 `null`） |
| 技术债注释 | 说明原因 + 撤销条件 + PR 引用 | 简单 TODO | 让临时方案可追踪、可执行 |

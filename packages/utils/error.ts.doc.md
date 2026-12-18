# `packages/utils/error.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/error.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 24 行 |
| 导出符号 | `throwError`（函数）、`debugWarn`（重载函数）；`ElementPlusError`（内部类，未导出） |
| 引用文件数 | `throwError`: 28 / `debugWarn`: 42 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**统一的错误处理与开发期警告系统**：提供带 `[scope]` 前缀的自定义错误类，区分"致命错误（抛出）"与"开发期警告（console.warn，生产环境静默）"两种处理路径。

---

## 2. 上下游调用关系

### 2.1 上游依赖

| 上游 | 导入内容 | 用途 |
| --- | --- | --- |
| `./types` | `isString` | 判断 `debugWarn` 的第一参数是 Error 还是字符串 |

```ts
import { isString } from './types'
```

### 2.2 下游消费者

| 符号 | 引用文件数 | 语义 |
| --- | --- | --- |
| `debugWarn` | **42** | 开发期警告（生产静默） |
| `throwError` | **28** | 致命错误（立即抛出） |

**引用面合计约 70 个文件** —— 这是 `utils` 包中**使用最广泛的基础设施之一**，说明错误处理的统一化做得相当彻底。

**典型消费模式**：

```ts
// 消费方定义自己的 SCOPE 常量
const SCOPE = 'utils/dom/style'          // dom/style.ts:10
const SCOPE = 'utils/vue/vnode'          // vue/vnode.ts:17

// 使用
debugWarn(SCOPE, 'binding value must be a string or number')
// → console.warn(ElementPlusError: [utils/dom/style] binding value must be ...)

throwError(SCOPE, 'something is required')
// → throw ElementPlusError: [scope] something is required
```

### 2.3 在依赖图谱中的位置

```
[./types]  (isString)
      │
      ▼
[error.ts]  ← 本文件 (L1 基础设施)
      │
      ├──> throwError  (28 文件) → 抛出，中断执行
      │
      └──> debugWarn   (42 文件) → console.warn（生产静默）
                │
                ▼
      ┌────────────────────────────┐
      │ 开发期：控制台可见            │
      │ 生产期：零开销（被摇掉）       │
      └────────────────────────────┘
```

**架构意义**：本文件是**错误处理的单一入口**。所有组件的错误/警告都带有 `[scope]` 前缀，使得：
- 开发者能立即定位问题来源模块
- 可通过 scope 批量过滤日志
- 生产环境自动静默（零性能开销）

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
import { isString } from './types'

class ElementPlusError extends Error {
  constructor(m: string) {
    super(m)
    this.name = 'ElementPlusError'
  }
}

export function throwError(scope: string, m: string): never {
  throw new ElementPlusError(`[${scope}] ${m}`)
}

export function debugWarn(err: Error): void
export function debugWarn(scope: string, message: string): void
export function debugWarn(scope: string | Error, message?: string): void {
  if (process.env.NODE_ENV !== 'production') {
    const error: Error = isString(scope)
      ? new ElementPlusError(`[${scope}] ${message}`)
      : scope
    // eslint-disable-next-line no-console
    console.warn(error)
  }
}
```

### 3.2 逐段解析

#### 第一段：自定义错误类（第 3-8 行）

```ts
class ElementPlusError extends Error {
  constructor(m: string) {
    super(m)
    this.name = 'ElementPlusError'
  }
}
```

**（1）为什么继承原生 `Error`？**

继承 `Error` 保留了原生能力：

| 能力 | 说明 |
| --- | --- |
| `error.message` | 错误消息 ✅ |
| `error.stack` | **调用栈**（调试关键）✅ |
| `throw error` / `catch` | 正常参与异常流程 ✅ |
| `instanceof Error` | 被第三方库识别 ✅ |

**⚠️ 为什么不继承会丢失 stack？**

```js
// ❌ 不继承
throw { message: 'error' }
// → 无 .stack 属性，无法定位调用位置

// ✅ 继承 Error
throw new ElementPlusError('error')
// → 有完整 stack ✅
```

**（2）`this.name = 'ElementPlusError'` 的作用**

```ts
this.name = 'ElementPlusError'
```

**默认情况**：`Error.prototype.name = 'Error'`，控制台显示：

```
Error: [scope] message
```

**设置后**：

```
ElementPlusError: [scope] message
↑ 一眼看出是 Element Plus 抛出的错误
```

**价值**：
- **来源可识别** —— 在混杂的日志中快速识别 EP 错误
- **可过滤** —— 错误监控 SDK 可按 `error.name` 过滤
- **品牌一致性** —— 与其他库的 `TypeError` 等区分

**（3）⚠️ 未调用 `Object.setPrototypeOf(this, ElementPlusError.prototype)`**

**这是 TypeScript 继承内置对象的经典陷阱**：

```ts
class ElementPlusError extends Error {
  constructor(m: string) {
    super(m)
    this.name = 'ElementPlusError'
  }
}

new ElementPlusError('x') instanceof ElementPlusError
// TS 编译到 ES5 时：❌ false！
// TS 编译到 ES2015+ 时：✅ true
```

**原因**：当 TS 的 `target` 编译到 **ES5** 时，`class extends Error` 会被转译为原型链模拟，但 `Error` 的构造函数返回一个**新的 Error 对象**，导致 `this` 的原型指向 `Error.prototype` 而非 `ElementPlusError.prototype`。

**标准修复**：

```ts
class ElementPlusError extends Error {
  constructor(m: string) {
    super(m)
    this.name = 'ElementPlusError'
    Object.setPrototypeOf(this, ElementPlusError.prototype)  // ← 修复
  }
}
```

**为什么本文件没有这行？**

因为 Element Plus 的现代构建目标（ES2015+ / ESM）下 **class 是原生的**，不存在此问题：

```js
// 编译到 ES2015+，class 保持原生
class ElementPlusError extends Error { ... }
new ElementPlusError('x') instanceof ElementPlusError  // ✅ true
```

**风险评估**：

| 构建目标 | `instanceof` 是否正确 |
| --- | --- |
| ES2015+ / ESM（现代） | ✅ 正确 |
| ES5（老浏览器兼容构建） | ⚠️ 可能不正确 |

**实际影响**：即使 `instanceof` 失效，`error.name`、`error.message`、`error.stack` 仍正常工作，且本文件内部**不依赖 `instanceof` 检查**（只依赖 `isString(scope)` 判断）。因此**实际无影响**。

**（4）`ElementPlusError` 未导出**

```ts
class ElementPlusError extends Error { ... }   // ← 无 export
```

**这是刻意的设计** —— 错误类**仅在 `error.ts` 内部使用**，外部通过 `throwError` / `debugWarn` 两个函数访问。

**收益**：
- **封装性** —— 未来可替换错误类实现，不影响外部
- **API 精简** —— 外部只需记两个函数
- **防止滥用** —— 避免各组件直接 `new ElementPlusError()` 导致风格不一

**代价**：外部无法 `instanceof ElementPlusError` 检查（只能通过 `error.name === 'ElementPlusError'`）。

#### 第二段：`throwError`（第 10-12 行）

```ts
export function throwError(scope: string, m: string): never {
  throw new ElementPlusError(`[${scope}] ${m}`)
}
```

**（1）返回类型 `never` 的意义**

```ts
function throwError(...): never
//                        ^^^^^
```

`never` 表示"**函数永不正常返回**"（要么抛异常，要么死循环）。

**这对 TypeScript 的控制流分析有实际价值**：

```ts
function getValue(x: string | number): string {
  if (typeof x === 'number') {
    throwError('scope', 'number not allowed')   // 返回 never
    // ← TS 知道这里之后的代码不可达
  }
  return x.toUpperCase()   // ✅ x 被收窄为 string，无需 else
}
```

若返回类型不是 `never`，TS 会认为"throwError 后还可能继续执行"，导致 `x` 未收窄，需要额外的 `else` 或断言。

**（2）`[${scope}] ${m}` 的消息格式**

```
[utils/dom/style] binding value must be a string or number
 ↑ scope          ↑ message
```

**`scope` 的价值**：

```
❌ 无 scope：
   "binding value must be a string or number"
   → 哪个模块报的？哪个组件？无从得知

✅ 有 scope：
   "[utils/dom/style] binding value must be a string or number"
   → 立即定位到 utils/dom/style.ts ✅
```

**scope 的命名惯例**（从 42 个调用点观察）：

| scope 示例 | 模块 |
| --- | --- |
| `'utils/dom/style'` | `utils/dom/style.ts` |
| `'utils/vue/vnode'` | `utils/vue/vnode.ts` |
| 各组件自定义 scope | 如 `'ElForm'`、`'ElTable'` |

**惯例**：scope 通常是**文件路径**或**组件名**，保证唯一性与可定位性。

**（3）`throw` 而非 `return`**

`throwError` **立即中断执行**。适用于"继续执行会导致更严重问题"的场景：

```ts
// 典型用法：必需的依赖缺失
if (!container) {
  throwError(SCOPE, 'container is required')
}
// 后续代码依赖 container 非空
```

**（4）⚠️ 生产环境也会抛出**

对比 `debugWarn`（有 `NODE_ENV` 判断），`throwError` **无条件抛出**。

**这是正确的设计** —— 致命错误不应因环境而隐藏。但意味着调用方必须确保：
- 只在真正的"编程错误"时调用（而非用户数据问题）
- 不会因用户输入触发（否则生产环境崩溃）

#### 第三段：`debugWarn` 的重载声明（第 14-16 行）

```ts
export function debugWarn(err: Error): void
export function debugWarn(scope: string, message: string): void
export function debugWarn(scope: string | Error, message?: string): void {
  // 实现签名
}
```

**（1）TypeScript 函数重载的三段结构**

```
┌─ 重载签名 1 ─────────────────────────┐
│ debugWarn(err: Error): void           │  ← 对外可见的调用形式
└──────────────────────────────────────┘
┌─ 重载签名 2 ─────────────────────────┐
│ debugWarn(scope: string, message: string): void │
└──────────────────────────────────────┘
┌─ 实现签名 ───────────────────────────┐
│ debugWarn(scope: string | Error, message?: string): void { │
│   // 实现（此签名对外不可见）           │  ← 必须兼容所有重载
│ }                                     │
└──────────────────────────────────────┘
```

**关键规则**：
- 前两个是**重载签名**（overload signatures），决定调用方看到的 API
- 第三个是**实现签名**（implementation signature），**对外不可见**
- 调用方只能用前两种形式，无法用 `debugWarn(err, message)` 这种混合形式 ✅

**（2）重载提供的两种调用形式**

```ts
// 形式 1：传入现成的 Error 对象
debugWarn(new Error('something wrong'))
debugWarn(caughtError)

// 形式 2：传入 scope + message
debugWarn('utils/dom/style', 'invalid value')
```

**形式 1 的用途**：转发捕获到的第三方错误：

```ts
try {
  someRiskyOperation()
} catch (e) {
  debugWarn(e as Error)   // 保留原始 Error（含 stack）
}
```

**形式 2 的用途**：主动发出带 scope 的警告（更常见）。

**（3）为什么需要重载而非联合类型？**

```ts
// ❌ 联合类型方案
function debugWarn(a: string | Error, b?: string): void

// 问题：允许非法组合
debugWarn(new Error('x'), 'unused message')   // ❌ 应该报错但没报
debugWarn('scope')                            // ❌ 缺 message 但没报
```

**重载的价值**：

```ts
debugWarn('scope', 'message')        // ✅ 匹配重载 2
debugWarn(error)                     // ✅ 匹配重载 1
debugWarn('scope')                   // ❌ 编译错误（无匹配重载）✅
debugWarn(error, 'message')          // ❌ 编译错误 ✅
```

**重载在编译期排除了非法参数组合**，这是联合类型做不到的。

#### 第四段：`debugWarn` 的实现（第 16-24 行）

```ts
export function debugWarn(scope: string | Error, message?: string): void {
  if (process.env.NODE_ENV !== 'production') {
    const error: Error = isString(scope)
      ? new ElementPlusError(`[${scope}] ${message}`)
      : scope
    // eslint-disable-next-line no-console
    console.warn(error)
  }
}
```

**（1）`process.env.NODE_ENV !== 'production'` 的生产剔除**

**这是本文件最重要的优化**：

```js
if (process.env.NODE_ENV !== 'production') {
  console.warn(error)
}
```

**构建时的处理流程**：

```
【开发环境构建】
  NODE_ENV = 'development'
  → if ('development' !== 'production') → if (true)
  → 代码保留 ✅

【生产环境构建】
  NODE_ENV = 'production'
  → if ('production' !== 'production') → if (false)
  → 死代码消除（DCE）：整个 if 块被移除 ✅
  → console.warn 完全消失
```

**收益**：

| 维度 | 效果 |
| --- | --- |
| **包体积** | 生产包中不含任何 `debugWarn` 的调用体 |
| **运行时性能** | 零开销（无函数调用、无字符串拼接） |
| **控制台清洁** | 生产环境无开发警告，不打扰终端用户 |

**为什么这能生效？** 因为打包器（Rollup/Vite/Webpack）会：
1. 把 `process.env.NODE_ENV` **静态替换**为字面量（`'production'`）
2. 常量折叠：`'production' !== 'production'` → `false`
3. 死代码消除：`if (false) { ... }` → 整体移除

**（2）`isString(scope)` 的类型守卫**

```ts
const error: Error = isString(scope)
  ? new ElementPlusError(`[${scope}] ${message}`)   // scope 被收窄为 string
  : scope                                            // scope 被收窄为 Error
```

**`isString` 的定义**（来自 `./types`）：

```ts
export { isString } from '@vue/shared'
// 签名: (val: any) => val is string
```

**类型守卫在三元表达式中的作用**：

```
scope: string | Error
   │
   ├─ isString(scope) 为 true  → scope 收窄为 string → 可模板拼接 ✅
   │
   └─ isString(scope) 为 false → scope 收窄为 Error  → 直接返回 ✅
```

**若无类型守卫**，则需断言 `scope as Error`，或 TS 报错。

**（3）`console.warn(error)` 而非 `console.warn(error.message)`**

```ts
console.warn(error)           // ✅ 当前
console.warn(error.message)   // 替代方案
```

**差异**：

| 形式 | 控制台输出 | 是否含 stack |
| --- | --- | --- |
| `console.warn(error)` | `ElementPlusError: [scope] message` + **可展开的调用栈** | ✅ |
| `console.warn(error.message)` | `[scope] message`（纯文本） | ❌ |

**传 Error 对象的优势**：浏览器控制台会显示**可展开的堆栈**，开发者可点击跳转到源码位置 —— 调试价值巨大。

**（4）`// eslint-disable-next-line no-console`**

```ts
// eslint-disable-next-line no-console
console.warn(error)
```

**原因**：大多数 ESLint 配置（含本仓库）启用了 `no-console` 规则，禁止直接使用 `console.*`（防止调试代码泄漏到生产）。

此处 **console.warn 是有意为之**（且被 `NODE_ENV` 保护），因此需要局部禁用规则。

**这个注释的价值**：表明"此处使用 console 是审查过的、有意的"，而非疏忽。

---

## 4. 技术架构与实现设计

### 4.1 两级错误处理策略

本文件建立了**清晰的两级错误策略**：

```
┌─────────────────────────────────────────────────────┐
│ throwError  —— 致命错误                               │
├─────────────────────────────────────────────────────┤
│ • 行为：立即 throw，中断执行                           │
│ • 环境：所有环境（含生产）                             │
│ • 适用：组件内部不变量被破坏、必需参数缺失               │
│ • 示例：'container is required'                       │
│ • 引用：28 个文件                                     │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ debugWarn  —— 开发期警告                              │
├─────────────────────────────────────────────────────┤
│ • 行为：console.warn，不中断执行                       │
│ • 环境：仅非生产环境（生产被 DCE 移除）                 │
│ • 适用：用法不当、可降级处理的问题                      │
│ • 示例：'binding value must be a string or number'    │
│ • 引用：42 个文件                                     │
└─────────────────────────────────────────────────────┘
```

**决策标准**：

```
问题发生后，程序还能安全继续吗？
  ├─ 能（有降级方案）   → debugWarn ✅
  └─ 不能（必然崩溃）   → throwError ✅
```

**实例对照**：

```ts
// debugWarn：值类型不对，但可以返回空字符串降级
export function addUnit(value?: string | number, defaultUnit = 'px') {
  if (!value && value !== 0) return ''
  if (isNumber(value) || isStringNumber(value)) return `${value}${defaultUnit}`
  else if (isString(value)) return value
  debugWarn(SCOPE, 'binding value must be a string or number')
  // ↑ 已有兜底路径，警告后返回 undefined
}

// throwError：容器不存在，后续逻辑无法进行
throwError(SCOPE, 'container is required')
```

### 4.2 Scope 模式：模块级错误命名空间

本文件推广的 **`[scope]` 前缀**是一个轻量但高效的实践：

```ts
// 每个模块定义自己的 SCOPE 常量
const SCOPE = 'utils/dom/style'
const SCOPE = 'utils/vue/vnode'

debugWarn(SCOPE, 'message')
```

**收益**：

| 收益 | 说明 |
| --- | --- |
| **快速定位** | `[utils/dom/style]` 直接指向文件 |
| **日志过滤** | 浏览器控制台可按 scope 文本过滤 |
| **错误聚合** | 监控 SDK 可按 scope 分组统计 |
| **避免歧义** | 不同模块的相似消息不会混淆 |

**对比无 scope 的方案**：

```
❌ "Invalid prop value"
   → 70 个调用点中哪一个？无法判断

✅ "[ElTable] Invalid prop value"
   → 立即定位到 Table 组件
```

### 4.3 DCE（死代码消除）的工程实践

`debugWarn` 的生产剔除是一个**教科书级的 DCE 应用**：

**三个必要条件**：

| 条件 | 本文件是否满足 |
| --- | --- |
| ① `process.env.NODE_ENV` 可被静态替换 | ✅ 打包器配置 `define` |
| ② 判断是简单的常量比较 | ✅ `!== 'production'` |
| ③ if 块内无副作用（外部看来） | ✅ 只有 console.warn |

**验证方法**（建议后续验证）：

```bash
# 构建生产包后搜索 debugWarn 特征字符串
grep -c "binding value must be" dist/element-plus.esm.js
# 期望：0（已被移除）
```

**⚠️ 一个潜在陷阱**：

```ts
debugWarn(SCOPE, `computed: ${expensiveCall()}`)
//                 ^^^^^^^^^^^^^^^ 参数求值在函数调用前
```

即使 `debugWarn` 内部被 DCE，参数 `expensiveCall()` 仍会执行（除非打包器能证明它无副作用）。

**本仓库的缓解**：`debugWarn` 的消息参数通常是**字面量字符串**，无此问题。但开发时需留意。

### 4.4 重载设计对 API 安全性的贡献

`debugWarn` 的重载设计体现了**用类型系统防止误用**的思想：

```ts
// 重载签名（对外）
debugWarn(err: Error): void
debugWarn(scope: string, message: string): void
```

**防止的误用**：

| 误用 | 是否被拦截 |
| --- | --- |
| `debugWarn()` | ✅ 编译错误 |
| `debugWarn('scope')` | ✅ 编译错误（缺 message） |
| `debugWarn(err, 'msg')` | ✅ 编译错误（Error 形式不接受第二参） |
| `debugWarn('scope', 123)` | ✅ 编译错误（message 必须是 string） |

**对比联合类型方案**（`scope: string | Error, message?: string`）：上述 4 种误用**全部无法拦截**。

**结论**：重载在此处不是"冗余的类型体操"，而是**实质提升了 API 安全性**。

---

## 5. 边界条件与风险

### 5.1 ⚠️ ES5 构建下 `instanceof ElementPlusError` 可能失效

**问题**：TS 编译到 ES5 时，`class extends Error` 的原型链可能不正确（缺少 `Object.setPrototypeOf`）。

**实际影响评估**：

| 检查方式 | ES5 构建 | 说明 |
| --- | --- | --- |
| `error.name === 'ElementPlusError'` | ✅ 正常 | `this.name` 已设置 |
| `error.message` | ✅ 正常 | 继承自 Error |
| `error.stack` | ✅ 正常 | 继承自 Error |
| `error instanceof ElementPlusError` | ⚠️ 可能 false | 原型链问题 |
| `error instanceof Error` | ✅ true | 一定成立 |

**缓解**：`ElementPlusError` **未导出**，外部无法做 `instanceof` 检查。内部也不依赖它。因此**实际无影响**。

**若未来需要导出该类**，应补上 `Object.setPrototypeOf(this, ElementPlusError.prototype)`。

### 5.2 ⚠️ `throwError` 在生产环境也会抛出

**风险**：若调用方误把"用户输入问题"当作"编程错误"，会导致生产环境白屏。

```ts
// ❌ 危险：用户输入触发 throwError
if (!isValid(userInput)) {
  throwError(SCOPE, 'invalid input')   // 用户输错就崩溃 ❌
}

// ✅ 正确：用户输入问题用警告 + 降级
if (!isValid(userInput)) {
  debugWarn(SCOPE, 'invalid input')    // 开发期提示
  return defaultValue                   // 降级处理
}
```

**当前评估**：28 个 `throwError` 调用点的审查列入后续轮次，确认它们都是"内部不变量"而非"用户输入校验"。

### 5.3 ⚠️ `debugWarn` 的参数求值无法被 DCE

```ts
debugWarn(SCOPE, `value: ${JSON.stringify(bigObject)}`)
//                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 生产环境仍会执行！
```

**问题**：即使 `debugWarn` 函数体被移除，参数的**求值开销**仍存在。

**风险场景**：

```ts
// ❌ 高开销参数
debugWarn(SCOPE, computedExpensiveMessage())
// 生产环境：函数体被移除，但 computedExpensiveMessage() 仍被调用
```

**当前评估**：本仓库的 `debugWarn` 调用**通常使用字面量字符串**，无此问题。但这是一个**需要持续警惕的陷阱**。

**缓解方案**（若未来需要）：

```ts
if (process.env.NODE_ENV !== 'production') {
  debugWarn(SCOPE, computedExpensiveMessage())
}
// 整个 if 块（含参数求值）被 DCE
```

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`debugWarn(undefined as any)`** | `isString(undefined)` → false → 当作 Error → `console.warn(undefined)` | ⚠️ TS 类型已拦截 |
| **`throwError` 的调用栈** | 包含 `throwError` 自身帧 | ✅ 正常 |
| **SSR（Node）中 `console.warn`** | 输出到服务端日志 | ✅ 正常 |
| **生产环境 `debugWarn`** | 完全无操作 | ✅ DCE 生效 |
| **错误被 try/catch 吞掉** | 调用方责任 | ⚠️ 无能为力 |
| **Tree-shaking** | `throwError` 无法摇掉（含 throw）；`debugWarn` 生产下整体移除 | ✅ |

### 5.5 ⚠️ `process.env` 在非打包环境可能未定义

**场景**：直接以 ESM 在浏览器中运行（无打包器），`process` 未定义。

```js
process.env.NODE_ENV   // ❌ ReferenceError: process is not defined
```

**实际影响**：

| 使用场景 | 是否有 process |
| --- | --- |
| Vite / Webpack 构建 | ✅ 打包器注入 |
| Node.js SSR | ✅ 原生支持 |
| **浏览器直接 ESM** | ❌ 未定义 |

**缓解**：Element Plus 的分发产物（ESM/UMD）已在构建时把 `process.env.NODE_ENV` 替换掉。只有"直接引用源码"的场景有风险，而这是非常规用法。

---

## 6. 结论

`packages/utils/error.ts` 用 24 行代码，为 70 个文件提供了**统一的、可定位的、生产安全**的错误处理机制，是 Element Plus 工程成熟度的体现。

### 核心设计价值

1. **两级错误策略清晰** —— `throwError`（致命，中断）vs `debugWarn`（警告，降级）。决策标准明确："问题发生后程序还能安全继续吗？"
2. **Scope 前缀的错误命名空间** —— 70 个调用点全部带 `[scope]` 前缀，让错误消息可定位、可过滤、可聚合。是低成本高收益的实践。
3. **生产环境的零开销剔除** —— `process.env.NODE_ENV !== 'production'` 配合打包器 DCE，使 42 个 `debugWarn` 调用在生产包中完全消失（体积 + 性能 + 控制台清洁三重收益）。
4. **函数重载提升 API 安全性** —— `debugWarn` 的两种调用形式（`Error` 单参 / `scope + message` 双参）通过重载在编译期排除 4 类误用，这是联合类型无法做到的。
5. **`never` 返回类型的控制流价值** —— `throwError` 返回 `never`，让 TS 能正确收窄后续代码的类型，减少冗余的判空分支。

### 已知局限

- ⚠️ ES5 构建下 `instanceof ElementPlusError` 可能失效，但类未导出、内部不依赖，实际无影响。
- ⚠️ `throwError` 在生产环境也会抛出，需确保 28 个调用点都是"内部不变量"而非"用户输入校验"（列入后续审查）。
- ⚠️ `debugWarn` 的参数求值无法被 DCE（若参数是高开销表达式），当前调用点均用字面量，无实际问题。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 错误类导出 | 不导出 `ElementPlusError` | 导出 | 封装实现；外部只需两个函数；防止风格不一 |
| 错误处理级别 | 两级（throw / warn） | 单一级别 | 致命错误与可降级问题需不同处理 |
| 生产剔除 | `process.env.NODE_ENV` + DCE | 运行时判断 / 无条件输出 | 零体积、零开销、控制台清洁 |
| `debugWarn` API | 函数重载（2 种形式） | 联合类型参数 | 编译期排除 4 类非法参数组合 |
| 控制台输出 | `console.warn(error)`（对象） | `console.warn(error.message)` | 保留可展开的调用栈，调试价值大 |
| `throwError` 返回类型 | `never` | `void` | 支持 TS 控制流分析与类型收窄 |
| `name` 属性 | 设为 `'ElementPlusError'` | 默认 `'Error'` | 错误来源可识别、可过滤 |
| `this.name` 设置位置 | 构造函数内 | protoype 上 | 每个实例独立（符合 Error 惯例） |
| `setPrototypeOf` | 不加 | 加上（ES5 修复） | 现代构建目标（ES2015+）下不需要 |
| eslint-disable | 局部禁用 `no-console` | 全局关闭规则 | 表明此处 console 是审查过的有意使用 |

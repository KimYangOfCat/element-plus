# `packages/utils/raf.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/raf.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 9 行 |
| 导出符号 | `rAF`、`cAF` |
| 引用文件数 | `rAF`: 46 / `cAF`: 11 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**动画帧调度的跨平台抽象**：把浏览器的 `requestAnimationFrame`/`cancelAnimationFrame` 封装为统一接口，并在非浏览器环境（SSR/Node/测试）自动降级为 `setTimeout`/`clearTimeout`。

---

## 2. 上下游调用关系

### 2.1 上游依赖

| 上游 | 导入内容 | 用途 |
| --- | --- | --- |
| `./browser` | `isClient` | 环境判定（是否浏览器） |

```ts
import { isClient } from './browser'
```

**注意**：这里用的是**相对路径** `./browser`，而非包别名 `@element-plus/utils`。这是包内部模块互相引用的正确做法（避免自引用）。

### 2.2 下游消费者

| 符号 | 引用文件数 | 说明 |
| --- | --- | --- |
| `rAF` | **46** | 动画帧调度，是 `utils` 包中高频工具之一 |
| `cAF` | **11** | 取消动画帧 |

**`rAF` 的主要消费场景**：

| 场景类别 | 代表用法 |
| --- | --- |
| **下一帧执行**（等待 DOM 更新） | `rAF(() => { /* 读取最新布局 */ })` |
| **动画循环** | `scroll.ts` 的 `animateScrollTo` 逐帧滚动 |
| **节流** | `throttleByRaf.ts`（本包的节流实现） |
| **组件内部** | 46 个文件中的各种"延迟到下一帧"需求 |

**直接依赖本文件的模块**：

```
raf.ts
  ├──> throttleByRaf.ts   （import { cAF, rAF }）
  └──> dom/scroll.ts      （import { cAF, rAF }）
```

### 2.3 在依赖图谱中的位置

```
[browser.ts]  (isClient)
      │
      ▼
[raf.ts]  ← 本文件 (L1)
      │
      ├──> [throttleByRaf.ts]  (节流工具)
      ├──> [dom/scroll.ts]     (滚动动画)
      │
      └──> 46 个组件/工具文件（经 utils/index.ts 导出）
                │
                ▼
      ┌──────────────────────────────┐
      │ 浏览器: requestAnimationFrame  │
      │ SSR/Node: setTimeout(16ms)    │
      └──────────────────────────────┘
```

**架构意义**：本文件是**动画调度的统一入口**。上层 46 个文件无需关心"当前是否在浏览器环境"，只需调用 `rAF(fn)`，由本文件负责环境适配。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
import { isClient } from './browser'

export const rAF = (fn: () => void) =>
  isClient
    ? window.requestAnimationFrame(fn)
    : (setTimeout(fn, 16) as unknown as number)

export const cAF = (handle: number) =>
  isClient ? window.cancelAnimationFrame(handle) : clearTimeout(handle)
```

### 3.2 逐段解析

#### 第一段：`rAF`（第 3-6 行）

```ts
export const rAF = (fn: () => void) =>
  isClient
    ? window.requestAnimationFrame(fn)
    : (setTimeout(fn, 16) as unknown as number)
```

**（1）三元分支：环境适配**

| 环境 | 行为 | 返回值 |
| --- | --- | --- |
| 浏览器（`isClient = true`） | `window.requestAnimationFrame(fn)` | `number`（帧 ID） |
| 非浏览器（SSR/Node） | `setTimeout(fn, 16)` | `Timeout` 对象（Node）或 `number`（浏览器 setTimeout） |

**（2）`16` 这个魔数的来源**

```ts
setTimeout(fn, 16)
```

**为什么是 16ms？**

```
60 FPS = 1000ms / 60 ≈ 16.67ms
→ 取 16ms 作为"一帧"的近似时长
```

| 刷新率 | 帧时长 |
| --- | --- |
| 60 Hz（主流） | 16.67 ms |
| 120 Hz（高刷屏） | 8.33 ms |
| 144 Hz | 6.94 ms |

**16ms 是 60Hz 的近似值**，覆盖了绝大多数显示设备。

**为什么不写 `16.67`？**

- `setTimeout` 只接受整数毫秒（小数会被截断或忽略）
- `16` 更简洁
- 精度差异（16 vs 16.67）在降级场景下无实际影响

**（3）`as unknown as number` 双重断言的目的**

```ts
setTimeout(fn, 16) as unknown as number
//                 ^^^^^^^^^^^^^^^^^^^^^^
```

**问题根源**：`setTimeout` 的返回类型在**不同环境下不同**：

```ts
// 浏览器 lib.dom.d.ts
function setTimeout(handler: TimerHandler, timeout?: number, ...args: any[]): number

// Node.js @types/node
function setTimeout(callback: (...args: any[]) => void, ms: number, ...args: any[]): NodeJS.Timeout
```

在同时引入了 DOM 与 Node 类型定义的项目中（本仓库就是：既要浏览器运行，又要 Node 跑测试/SSR），TS 会**合并/冲突**，导致 `setTimeout` 的返回类型不确定。

**双重断言的作用**：

```ts
setTimeout(fn, 16) as unknown as number
//  ①  先断言为 unknown（抹去原类型）
//      ②  再断言为 number（赋予目标类型）
```

**为什么需要两次断言，不能一次 `as number`？**

因为 `NodeJS.Timeout`（一个对象类型）与 `number` **没有重叠**，TS 不允许直接断言：

```ts
setTimeout(fn, 16) as number
// ❌ Conversion of type 'Timeout' to type 'number' may be a mistake
//     because neither type sufficiently overlaps with the other.

setTimeout(fn, 16) as unknown as number
// ✅ 经 unknown 中转，绕过类型检查
```

**这是 TS 类型系统中的常见 workaround**，用于"我知道类型不安全，但运行时没问题"的场景。

**⚠️ 潜在的类型不安全**：

在 Node 环境中，`rAF()` 返回的是**被伪装成 `number` 的 `Timeout` 对象**。若调用方做 `typeof handle === 'number'` 判断，会误判。

**实际影响**：`cAF(handle)` 接收 `handle: number`，在 Node 下传入的其实是 `Timeout` 对象，但它内部会走 `clearTimeout(handle)` 分支——而 `clearTimeout` 在 Node 下**正好接受 `Timeout` 对象**。因此：

```
运行时行为：✅ 正确（类型谎言，但运行时匹配）
类型系统：  ⚠️ 声明为 number，实际是 Timeout
```

**这是一个"类型谎言"** —— 它让签名统一（`handle: number`），代价是类型不完全准确。但从 API 设计看，这个取舍是**合理的**：统一签名让上层代码无需区分环境。

**（4）为什么 `rAF` 用箭头函数常量而非 `function` 声明？**

```ts
export const rAF = (fn: () => void) => ...   // ✅ 当前
export function rAF(fn: () => void) { ... }  // 替代方案
```

二者功能等价。箭头函数常量形式的优势：
- 与 `cAF` 风格统一
- 更简洁（省略 `return` 与花括号）
- 符合"工具函数用常量"的现代风格

#### 第二段：`cAF`（第 8-9 行）

```ts
export const cAF = (handle: number) =>
  isClient ? window.cancelAnimationFrame(handle) : clearTimeout(handle)
```

**（1）对称的环境适配**

与 `rAF` 完全对称：

| 环境 | `rAF` | `cAF` |
| --- | --- | --- |
| 浏览器 | `requestAnimationFrame` | `cancelAnimationFrame` |
| 非浏览器 | `setTimeout(fn, 16)` | `clearTimeout` |

**对称性是关键** —— 若 `rAF` 用 `setTimeout` 而 `cAF` 用 `cancelAnimationFrame`，会导致降级环境下**无法取消**已调度的回调（内存泄漏 + 意外执行）。

**（2）返回类型**

```ts
cAF(handle: number)  // 返回 void
```

`window.cancelAnimationFrame(handle)` 与 `clearTimeout(handle)` 都返回 `void`，因此无需断言。✅

**（3）⚠️ 类型签名与运行时的不一致（同 `rAF`）**

```ts
cAF = (handle: number) => ...
//      ^^^^^^^ 声明为 number
```

但在 Node 环境下，传入的 `handle` 实际是 `rAF` 返回的 `Timeout` 对象（被伪装成 `number`）。

**运行时正确性验证**：

```ts
// Node 环境
const handle = rAF(fn)   // 实际是 Timeout 对象，类型是 number（谎言）
cAF(handle)              // isClient = false → clearTimeout(Timeout) ✅ 正确
```

**结论**：类型声明不准确，但**运行时行为完全正确**。这是刻意的 API 简化。

---

## 4. 技术架构与实现设计

### 4.1 SSR 降级模式（Graceful Degradation）

本文件是**优雅降级**模式的典型应用：

```
理想路径（浏览器）：
  rAF → requestAnimationFrame → 与屏幕刷新同步，流畅动画
                                 页面隐藏时自动暂停，省电

降级路径（SSR/Node/测试）：
  rAF → setTimeout(fn, 16)    → 近似一帧的延迟执行
                                 无屏幕同步，但功能可用
```

**为什么必须降级？**

```
【不降级的后果】
SSR 渲染时组件调用 rAF(fn)
   ↓
window.requestAnimationFrame 不存在
   ↓
❌ TypeError: window.requestAnimationFrame is not a function
   ↓
SSR 渲染失败，页面 500
```

**降级的设计价值**：

| 收益 | 说明 |
| --- | --- |
| **SSR 可用** | 服务端渲染时 `rAF` 不崩溃，回调被调度（虽然 SSR 通常不等待它执行） |
| **测试可用** | Node 环境跑单测时，`rAF` 退化为 `setTimeout`，测试可正常进行 |
| **API 统一** | 上层 46 个文件无需写环境判断 |
| **零成本** | 一次 `isClient` 布尔判断，开销可忽略 |

### 4.2 为什么需要 `requestAnimationFrame`（而非直接 setTimeout）

**`rAF` 相比 `setTimeout` 的核心优势**：

| 维度 | `requestAnimationFrame` | `setTimeout(fn, 16)` |
| --- | --- | --- |
| **与屏幕刷新同步** | ✅ 在每次重绘前执行，动画流畅 | ❌ 可能与刷新周期错位，产生**画面撕裂/卡顿** |
| **后台标签页** | ✅ 自动暂停（省电、省 CPU） | ❌ 继续跑（浪费资源） |
| **帧率自适应** | ✅ 自动匹配 60/120/144Hz | ❌ 固定 16ms，高刷屏上浪费 |
| **批量优化** | ✅ 同帧的多个 rAF 回调批量执行，共享一次布局计算 | ❌ 各自独立触发 |

**关键差异：布局抖动（Layout Thrashing）的避免**

```
setTimeout 的问题：
  setTimeout(() => {
    el.style.width = '100px'    // 修改样式
    console.log(el.offsetWidth) // 读取布局 → 强制同步布局
  })
  // 若回调在帧中间执行，会触发额外的布局计算

rAF 的优势：
  rAF(() => {
    el.style.width = '100px'    // 所有 rAF 回调在帧开始时批量执行
  })
  // 浏览器在所有 rAF 回调执行完后，统一做一次布局计算 ✅
```

**`rAF` 的"下一帧"语义也是关键需求**：

```ts
// 常见用法：等待 DOM 更新后读取布局
await nextTick()          // Vue 更新 DOM
rAF(() => {
  const rect = el.getBoundingClientRect()  // ✅ 此时布局已稳定
})
```

### 4.3 为什么降级用 `setTimeout` 而非"空实现（NOOP）"？

**替代方案对比**：

| 方案 | 行为 | 问题 |
| --- | --- | --- |
| **降级为 `setTimeout(fn, 16)`** ✅ | 回调延迟 16ms 执行 | 无 |
| 空实现（不执行） | 回调永不执行 | ❌ 依赖回调的逻辑（如初始化）永久挂起 |
| 立即执行（同步调用） | 回调立即执行 | ❌ 破坏"下一帧"语义；SSR 时可能访问未挂载的 DOM |

**选择 `setTimeout` 的理由**：

1. **语义最接近** —— "延迟到下一帧"≈"延迟 16ms"
2. **保证执行** —— 回调一定会被调用，不会挂起逻辑
3. **可取消** —— 配合 `cAF` 的 `clearTimeout`，保持取消能力

**SSR 场景下的实际行为**：

```
服务端渲染时：
  rAF(fn) → setTimeout(fn, 16)
  ↓
  服务端渲染是同步的，通常在 16ms 内完成并发送 HTML
  ↓
  setTimeout 的回调在 Node 进程中被调度
  ↓
  ⚠️ 可能在 HTML 发送后才执行（此时已无意义，但无害）
```

**关键**：SSR 下回调执行"无意义但无害"，因为：
- 服务端不执行动画逻辑（动画是客户端的事）
- 回调内的 DOM 操作在 Node 中会被 `isClient` 等其他守卫拦截

### 4.4 与 `throttleByRaf` 的协作

本文件的两个导出在 `throttleByRaf.ts` 中被组合使用：

```ts
// throttleByRaf.ts
import { cAF, rAF } from './raf'

export function throttleByRaf(cb: (...args: any[]) => void) {
  let timer = 0
  const throttle = (...args: any[]): void => {
    if (timer) {
      cAF(timer)        // ← 取消上一帧的调度
    }
    timer = rAF(() => {  // ← 调度新的一帧
      cb(...args)
      timer = 0
    })
  }
  throttle.cancel = () => {
    cAF(timer)
    timer = 0
  }
  return throttle
}
```

**这个节流实现的精妙之处**：

```
高频事件（如 scroll/mousemove）：
  throttle(a) → 取消上一帧，调度帧①执行 a
  throttle(b) → 取消帧①，调度帧②执行 b
  throttle(c) → 取消帧②，调度帧③执行 c
  ↓
  帧③ 到达 → 执行 c（最新的参数）
  ↓
  结果：一帧内最多执行一次，且总是执行最新的调用 ✅
```

**为什么这依赖 `rAF` 的返回值？**

因为需要 `rAF` 返回**可取消的句柄**（handle）。这正是本文件统一返回 `number` 类型的价值——让 `cAF(timer)` 的调用签名一致，无需环境判断。

---

## 5. 边界条件与风险

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **SSR 环境** | 降级为 `setTimeout(fn, 16)` | ✅ 不崩溃 |
| **Web Worker** | `isClient = false` → `setTimeout` | ✅ 安全 |
| **jsdom（测试）** | `isClient = true` → jsdom 提供 rAF | ✅ 正常 |
| **老浏览器无 rAF** | ❌ `window.requestAnimationFrame is not a function` | ⚠️ 见 §5.1 |
| **回调抛错** | 异常向上传播，可能中断动画循环 | ⚠️ 调用方责任 |
| **重复取消** | `cAF(0)` 或重复 `cAF` 同一句柄 | ✅ 幂等，无害 |
| **后台标签页** | rAF 暂停，回调延迟到标签页恢复 | ✅ 符合预期（省电） |

### 5.1 ⚠️ 未处理"浏览器存在但无 rAF"的情况

**问题**：`isClient` 只检查 `window` 与 `document` 是否存在，**不检查 `requestAnimationFrame` 是否存在**。

```
理论场景：某环境有 window/document，但无 requestAnimationFrame
   ↓
isClient = true
   ↓
window.requestAnimationFrame(fn)
   ↓
❌ TypeError: window.requestAnimationFrame is not a function
```

**实际风险评估**：**极低**。理由：

`requestAnimationFrame` 自 2011 年起被所有主流浏览器支持（IE10+），覆盖率 > 99.9%。Element Plus 作为 Vue 3 组件库，其目标环境必然支持 rAF。

**对比**：`utils` 包中其他模块对类似问题有防御（如 `getStyle` 用 try/catch），本文件未防御是**合理的简洁性取舍**。

### 5.2 ⚠️ 类型系统的"谎言"

**问题**：

```ts
rAF(fn)   // 声明返回 number，Node 下实际返回 Timeout 对象
cAF(handle: number)  // 声明接收 number，Node 下实际接收 Timeout
```

**为什么这是可接受的？**

| 维度 | 分析 |
| --- | --- |
| **运行时正确性** | ✅ 完全正确（`clearTimeout` 在 Node 下接受 `Timeout`） |
| **API 简洁性** | ✅ 上层无需区分环境，签名统一 |
| **误用风险** | ⚠️ 若调用方写 `handle + 1` 或 `typeof handle === 'number'`，行为异常 |
| **替代方案成本** | ❌ 用 `number \| Timeout` 联合类型会让所有调用方都要处理两种情况 |

**评估**：这是一个**经过权衡的类型简化**。它牺牲了类型精确性，换取了 API 的统一与简洁。在"降级路径仅用于 SSR/测试（不关心句柄语义）"的前提下，代价可接受。

**改进方案**（若未来需要更严格）：

```ts
export type RafHandle = number | NodeJS.Timeout
export const rAF = (fn: () => void): RafHandle => ...
export const cAF = (handle: RafHandle) => ...
```

但这会让 `throttleByRaf` 的 `let timer = 0` 需改为 `let timer: RafHandle | undefined`，增加复杂度。当前方案更简单。

### 5.3 ⚠️ SSR 下的"幽灵定时器"

**问题**：

```
SSR 渲染时调用 rAF(fn) → setTimeout(fn, 16)
   ↓
服务端同步渲染完成，HTML 已发送
   ↓
16ms 后，setTimeout 回调在 Node 进程中执行
   ↓
若回调内有副作用（如修改全局变量）→ 污染后续请求 ⚠️
```

**实际风险**：**低**。因为：
1. SSR 下使用 `rAF` 的代码通常在 `onMounted` 中（SSR 不执行）
2. 即使在 `setup` 中，回调内的 DOM 操作会被其他守卫拦截
3. Node 进程每次请求是独立的模块状态（除非有模块级全局状态）

**缓解**：这是所有 SSR 降级方案的固有特性，非本文件缺陷。

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`fn` 为 `undefined`** | `requestAnimationFrame(undefined)` → 可能抛错 | ⚠️ 调用方责任（TS 类型已约束为 `() => void`） |
| **嵌套 `rAF` 调用** | 正常（每帧调度一次） | ✅ |
| **递归 `rAF`（动画循环）** | 正常，需配合终止条件 | ✅ `animateScrollTo` 即此模式 |
| **Tree-shaking** | 纯函数导出，可摇掉 | ✅ |

---

## 6. 结论

`packages/utils/raf.ts` 用 9 行代码，为 46 个文件提供了**跨环境统一的动画帧调度能力**，是 SSR 兼容与动画性能的关键基础设施。

### 核心设计价值

1. **优雅降级** —— 浏览器用 `requestAnimationFrame`（屏幕同步、后台暂停、批量优化），非浏览器降级为 `setTimeout(fn, 16)`（近似一帧）。上层零感知。
2. **签名统一的类型简化** —— 用 `as unknown as number` 双重断言抹平 Node/DOM 的 `setTimeout` 返回类型差异，让 `rAF`/`cAF` 的签名统一为 `number`。运行时完全正确，代价是类型精确性。
3. **对称性设计** —— `rAF` 与 `cAF` 的环境分支完全对称，保证降级路径下"调度/取消"能力完整，避免内存泄漏与意外执行。
4. **`16ms` 的合理性** —— 取 60Hz 帧长（16.67ms）的整数近似，覆盖绝大多数设备；降级场景下精度无实际影响。
5. **支撑上层抽象** —— 本文件是 `throttleByRaf`（rAF 节流）与 `animateScrollTo`（滚动动画）的基础，其返回的"可取消句柄"是这些抽象成立的前提。

### 已知局限

- ⚠️ 未防御"有 window 但无 requestAnimationFrame"的极端环境（覆盖率 > 99.9%，风险可忽略）。
- ⚠️ 类型签名是"善意的谎言"（Node 下 `handle` 实际是 `Timeout` 对象），误用可能异常，但 API 统一性收益更大。
- ⚠️ SSR 下产生"幽灵定时器"（HTML 发送后仍执行回调），是所有降级方案的固有特性，风险低。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 降级策略 | `setTimeout(fn, 16)` | 空实现 NOOP / 立即执行 | 保证执行、语义最接近、可取消 |
| 降级延迟 | `16` ms | `16.67` / `0` | 60Hz 帧长整数近似；setTimeout 用整数 |
| 类型处理 | `as unknown as number` 双重断言 | 联合类型 `number \| Timeout` | API 签名统一，上层零负担 |
| 环境判定 | `isClient`（来自 browser.ts） | 内联 `typeof window !== 'undefined'` | 依赖收口，统一判定逻辑 |
| 导出形式 | 箭头函数常量 | `function` 声明 | 简洁、与 `cAF` 风格统一 |
| 老浏览器兼容 | 不处理 | 加 `if (window.requestAnimationFrame)` 判断 | rAF 覆盖率 > 99.9%，不值得 |
| 内部导入 | 相对路径 `'./browser'` | 包别名 `'@element-plus/utils'` | 包内引用惯例，避免自引用 |

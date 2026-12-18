# `packages/utils/easings.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/easings.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 8 行 |
| 导出符号 | `easeInOutCubic`（唯一导出） |
| 引用文件数 | 2 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**动画缓动函数**：实现三次贝塞尔的 ease-in-out 缓动（先慢→中间快→后慢），为滚动动画提供符合直觉的速度曲线。

---

## 2. 上下游调用关系

### 2.1 上游依赖

**无。** 纯数学函数，无 import。

### 2.2 下游消费者

| 消费文件 | 用法 |
| --- | --- |
| `packages/utils/dom/scroll.ts:124` | `animateScrollTo()` 中计算每一帧的滚动位置 |
| `packages/utils/dom/scroll.ts:2` | import 语句 |

**唯一业务消费者是 `animateScrollTo`** —— 一个带缓动的滚动动画函数。

### 2.3 在依赖图谱中的位置

```
[easings.ts]  (L0 纯数学函数)
      │ easeInOutCubic
      ▼
[dom/scroll.ts: animateScrollTo]
      │
      ▼
┌────────────────────────────┐
│ 滚动动画（Backtop 回到顶部等） │
└────────────────────────────┘
```

**架构观察**：引用面极窄（仅 1 个业务消费者），但它是**动画质量的核心**——没有它，所有滚动动画都是线性生硬的。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
export function easeInOutCubic(t: number, b: number, c: number, d: number) {
  const cc = c - b
  t /= d / 2
  if (t < 1) {
    return (cc / 2) * t * t * t + b
  }
  return (cc / 2) * ((t -= 2) * t * t + 2) + b
}
```

### 3.2 逐段解析

#### 参数命名：Robert Penner 的经典约定

```ts
(t: number, b: number, c: number, d: number)
```

| 参数 | 含义 | 全称 | 典型值 |
| --- | --- | --- | --- |
| `t` | **当前时间** | time | 0 → duration |
| `b` | **起始值** | beginning | 起始滚动位置 |
| `c` | **目标值** | change（实际是 end value） | 目标滚动位置 |
| `d` | **总时长** | duration | 如 300 (ms) |

**⚠️ 一处命名陷阱**：参数名 `c` 在 Penner 原版中代表 **change**（变化量），但本实现中它被当作**目标值（end value）** 使用：

```ts
const cc = c - b   // ← 实际变化量 = 目标值 - 起始值
```

也就是说：
- **Penner 原版**：`c` = 变化量，直接用 `c`
- **本实现**：`c` = 目标值，需 `cc = c - b` 换算

**这不是 bug，而是 API 约定不同**。调用方 `animateScrollTo` 传入的是 `to`（目标值），与本实现匹配：

```ts
// dom/scroll.ts:124-129
easeInOutCubic(
  time > duration ? duration : time,  // t: 当前时间
  from,                                // b: 起始值
  to,                                  // c: 目标值 ← 注意是 to（目标），不是 delta
  duration                             // d: 总时长
)
```

**潜在改进（非缺陷）**：参数名 `c` 易误导，可改为 `end` 或加注释说明。

#### 第一段：计算变化量（第 2 行）

```ts
const cc = c - b
```

**`cc` 命名**：`c - b` = change 的变化量，双写 `c` 表示"真正的 change"。命名略晦涩但可接受。

**为什么不在函数开头 return（边界处理）？**

若 `c === b`（起止值相同），`cc = 0`，后续计算返回 `0 * ... + b = b` ✅ 正确。

#### 第二段：时间归一化（第 3 行）

```ts
t /= d / 2
```

**作用**：把时间从 `[0, d]` 映射到 `[0, 2]`。

```
原始: t ∈ [0, d]
  ↓ t /= (d/2)
归一化: t ∈ [0, 2]
```

**为什么要映射到 `[0, 2]` 而非 `[0, 1]`？**

因为 ease-in-out 是**分段函数**：
- `t ∈ [0, 1]`：前半段（ease-in，加速）
- `t ∈ [1, 2]`：后半段（ease-out，减速）

映射到 `[0, 2]` 后，可以用 `t < 1` 这个简单判断来分段，代码更简洁。

#### 第三段：前半段（ease-in，加速）（第 4-6 行）

```ts
if (t < 1) {
  return (cc / 2) * t * t * t + b
}
```

**数学形式**：`(cc/2) · t³ + b`

```
t=0   → (cc/2)·0 + b = b          （起点）
t=0.5 → (cc/2)·0.125 + b = b + cc·0.0625  （缓慢起步）
t=1   → (cc/2)·1 + b = b + cc/2   （到达中点）
```

**关键观察**：`t=1` 时结果为 `b + cc/2`，即**总变化量的一半**。这保证了前后两段在中点完美衔接。

**速度特性**：`t³` 的导数是 `3t²`，在 `t=0` 时导数为 0 → **起步速度为 0**，视觉上"缓慢启动"。

#### 第四段：后半段（ease-out，减速）（第 7 行）

```ts
return (cc / 2) * ((t -= 2) * t * t + 2) + b
```

**逐层拆解**（注意 `t -= 2` 的副作用）：

```ts
(t -= 2)      // t = t - 2，此时 t ∈ [-1, 0]
t * t * t     // t³，此时 t³ ∈ [-1, 0]
t³ + 2        // ∈ [1, 2]
(cc/2) * (t³ + 2)  // ∈ [cc/2, cc]
+ b           // ∈ [b + cc/2, b + cc]
```

**验证关键点**：

| 归一化 t | `t -= 2` | `t³ + 2` | 结果 |
| --- | --- | --- | --- |
| 1（后段起点） | -1 | -1 + 2 = 1 | `b + cc/2` ✅ 与前段终点一致 |
| 2（终点） | 0 | 0 + 2 = 2 | `b + cc` ✅ 到达目标 |

**⚠️ `t -= 2` 的副作用值得注意**：

```ts
return (cc / 2) * ((t -= 2) * t * t + 2) + b
//                  ^^^^^^^ 修改了参数 t 的值
```

在同一表达式中对 `t` 赋值再读取 3 次。JS 的求值顺序是**从左到右**，因此：
1. `t -= 2` → t 被更新
2. `* t` → 读作**更新后**的 t
3. `* t` → 同样

结果正确，但**可读性较差**。这是典型的"压缩表达式"写法，可能源自 CSS/JS 动画库的传统实现。

**等价的清晰写法**：

```ts
const t2 = t - 2
return (cc / 2) * (t2 * t2 * t2 + 2) + b
```

### 3.3 完整曲线形态

```
值
│                                    ●────── b+cc (终点)
│                              ╱
│                          ╱
│                      ╱          ← 后段：t³ 减速
│                  ╱
│              ● b+cc/2 (中点)
│            ╱
│         ╱                        ← 前段：t³ 加速
│      ╱
│   ╱
│●──────────────────────────────
 b (起点)
└─────────────────────────────────→ 时间
 0        0.5d        d
```

**关键特性**：
- **`t=0` 与 `t=d` 处速度为 0**（导数为 0）→ 起步与停止都平滑
- **中点 `t=d/2` 处速度最大** → 中间快速通过
- **曲线在中点 C² 连续**（位置、速度、加速度均连续）→ 无突变感

---

## 4. 技术架构与实现设计

### 4.1 为什么是 Cubic（三次）而非 Quad（二次）？

常见缓动函数族：

| 函数 | 公式 | 特性 |
| --- | --- | --- |
| Linear | `t` | 匀速，机械生硬 |
| Quad (二次) | `t²` | 温和加速 |
| **Cubic (三次)** ✅ | `t³` | **明显但不夸张的加减速** |
| Quart (四次) | `t⁴` | 更强的加减速 |
| Expo (指数) | `2^(10t)` | 极强，戏剧化 |

**选择 Cubic 的理由**：

滚动动画的**时长通常很短**（Element Plus 中约 300ms）。在短时间内：
- Linear → 显得机械、没有"物理感"
- Quad → 加速感偏弱
- **Cubic → 起步与停止明显柔和，中间快速，符合"惯性"直觉** ✅
- Quart/Expo → 加减速过于剧烈，短时长下显得"跳跃"

**Cubic 是 UI 动效的"黄金折中"** —— 这也是 Material Design 与 iOS 的默认缓动多为 cubic-bezier 的原因。

### 4.2 与 CSS `cubic-bezier` 的关系

CSS 中的 ease-in-out：

```css
transition-timing-function: ease-in-out;
/* 等价于 cubic-bezier(0.42, 0, 0.58, 1) */
```

而标准 `easeInOutCubic` 对应的贝塞尔近似是：

```css
cubic-bezier(0.645, 0.045, 0.355, 1)
```

**差异**：CSS 的 `ease-in-out` 比 `easeInOutCubic` 更"温和"。

**为什么 JS 中不直接用 CSS 缓动？**

因为 `animateScrollTo` 是**逐帧手动计算**滚动位置：

```ts
// scroll.ts 的逐帧循环
const scroll = () => {
  const time = Date.now() - startTime
  const nextScrollTop = easeInOutCubic(time, from, to, duration)
  container.scrollTop = nextScrollTop   // ← 每帧手动设置
  if (time < duration) handle = rAF(scroll)
}
```

**为什么不用 CSS transition 做滚动动画？**

| 方案 | 问题 |
| --- | --- |
| CSS `scroll-behavior: smooth` | ❌ 无法自定义缓动曲线；浏览器原生行为不一致 |
| CSS transition on `scrollTop` | ❌ `scrollTop` 不是可过渡的 CSS 属性 |
| **JS 逐帧 + 缓动函数** ✅ | ✅ 完全可控，跨浏览器一致 |

**结论**：滚动动画**必须**用 JS 逐帧实现，因此需要一个 JS 版的缓动函数——这就是本文件存在的根本原因。

### 4.3 数学等价性与精度

**验证：本实现与标准 easeInOutCubic 是否一致？**

标准定义（gre 的 easing functions）：

```js
function easeInOutCubic(t, b, c, d) {
  if ((t /= d / 2) < 1) return c / 2 * t * t * t + b
  return c / 2 * ((t -= 2) * t * t + 2) + b
}
```

标准版中 `c` 是**变化量**。本实现用 `cc = c - b`，其中 `c` 是目标值。

```
标准版: c_std = 目标值 - 起始值 = end - b
本实现: cc = c - b = end - b = c_std  ✅ 完全等价
```

**结论**：本实现与标准版**数学等价**，仅参数语义不同（目标值 vs 变化量）。

**精度考虑**：全程使用 `number`（IEEE 754 双精度浮点），在动画场景下精度远超需求（像素级）。无精度问题。

---

## 5. 边界条件与风险

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`d = 0`（时长为 0）** | `t /= 0/2` → `t /= 0` → `t = Infinity` 或 `NaN`<br>`Infinity < 1` false → 走后段 → `Infinity - 2 = Infinity`<br>结果 `NaN` 或 `Infinity` | ⚠️ **未处理**，但调用方保证了 `duration > 0` |
| **`t > d`（超出时长）** | 调用方用 `time > duration ? duration : time` 钳制 | ✅ 调用方已保护 |
| **`t < 0`** | `t < 1` → 前段 → `t³` 为负 → 结果小于 `b` | ⚠️ 理论风险，调用方不会产生负时间 |
| **`c === b`（起止相同）** | `cc = 0` → 全程返回 `b` | ✅ 正确 |
| **`b` 或 `c` 为负** | 正常计算（滚动位置不会为负，但函数支持） | ✅ |
| **超大数值** | 浮点溢出风险极低 | ✅ |

### 5.1 ⚠️ 缺少 `d = 0` 的防御

**问题**：若 `duration = 0`，会产生 `Infinity`/`NaN`，导致 `scrollTop = NaN`，滚动行为异常。

**调用方现状**：

```ts
// scroll.ts
animateScrollTo(container, from, to, duration, callback)
// duration 由调用方传入，通常来自组件 props（如 Backtop 的默认动画时长）
```

**风险评估**：**低**。因为：
1. 组件层的 `duration` 通常有默认值且 > 0
2. 即使为 0，浏览器对 `scrollTop = NaN` 的处理是"忽略赋值"，不会崩溃

**改进建议**（非缺陷）：

```ts
export function easeInOutCubic(t: number, b: number, c: number, d: number) {
  if (d <= 0) return c   // 时长为 0，直接返回目标值
  const cc = c - b
  // ...
}
```

### 5.2 ⚠️ `t -= 2` 的可读性问题

**问题**：在返回表达式中修改参数 `t`，然后三次读取，依赖 JS 从左到右的求值顺序。

**风险**：
- 若有人重构此行（如调换乘法顺序），会引入 bug
- 静态分析工具可能警告"修改参数"

**评估**：**当前正确**，但可读性可改进。属于"能工作但不优雅"的代码。

### 5.3 ⚠️ 参数名 `c` 的语义模糊

**问题**：`c` 在 Penner 约定中是 change（变化量），本实现中是 change 的**目标值**。

**后果**：
- 熟悉 Penner 缓动函数的开发者可能误传参数
- 缺少注释说明这一差异

**改进建议**：重命名参数或加 JSDoc：

```ts
/**
 * @param t current time
 * @param b beginning value
 * @param c end value (NOT change amount)
 * @param d duration
 */
```

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **重复调用** | 纯函数，无副作用（除参数 `t` 被修改，但 `t` 是值传递的 number） | ✅ 安全 |
| **Tree-shaking** | 纯函数导出，可摇掉 | ✅ |
| **SSR 环境** | 纯数学，无 DOM 访问 | ✅ 完全安全 |

---

## 6. 结论

`packages/utils/easings.ts` 用 8 行代码实现了一个**数学上精确、效果上优雅**的缓动函数，是滚动动画质量的核心保障。

### 核心设计价值

1. **分段三次函数** —— 用 `t ∈ [0,2]` 的归一化 + `t < 1` 分段判断，优雅地表达了 ease-in（加速）与 ease-out（减速）两段，且在中点 C² 连续。
2. **Cubic 是 UI 动效的黄金折中** —— 相比 Linear（生硬）、Quad（过弱）、Expo（过强），三次缓动在 300ms 级的短动画中提供最符合直觉的"惯性感"。
3. **数学等价性验证** —— 本实现的 `cc = c - b` 与标准 Penner 版本的 `c`（变化量）完全等价，仅参数语义不同。
4. **纯函数设计** —— 无 DOM 访问、无外部依赖，SSR 完全安全，可 tree-shake。

### 已知局限

- ⚠️ 未防御 `d = 0`（除零），但调用方保证 `duration > 0`，风险低。
- ⚠️ `t -= 2` 的表达式内赋值可读性较差（当前正确，但重构时易错）。
- ⚠️ 参数名 `c` 与 Penner 约定语义不符（是目标值而非变化量），缺少注释说明。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 缓动阶数 | Cubic（三次） | Linear / Quad / Expo | 短动画中加减速明显但不夸张，黄金折中 |
| 实现方式 | JS 逐帧计算 | CSS transition | `scrollTop` 不是可过渡属性，必须用 JS |
| 时间归一化 | 映射到 `[0, 2]` | 映射到 `[0, 1]` 后用 `t < 0.5` 判断 | 分段判断更简单（`t < 1`） |
| 参数语义 | 目标值（`to`） | 变化量（Penner 原版） | 与调用方 `animateScrollTo(from, to)` 匹配更自然 |
| 表达式风格 | 压缩（`t -= 2` 内联） | 展开为中间变量 | 源自传统动画库写法，牺牲可读性换简洁 |
| 边界防御 | 依赖调用方保证 | 函数内加 `if (d <= 0)` | 调用方已钳制 `t`；`d=0` 场景不存在 |

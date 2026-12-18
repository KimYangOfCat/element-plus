# `packages/utils/numbers.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/numbers.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 8 行（含 5 行 JSDoc） |
| 有效逻辑 | 3 行 |
| 导出符号 | `isGreaterThan` |
| 引用文件数 | 5 |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**浮点容差比较工具**：用 epsilon（默认 0.03）容忍浮点误差与浏览器渲染精度损失，判断 `a` 是否"显著大于" `b`。

---

## 2. 上下游调用关系

### 2.1 上游依赖

**无。** 纯函数，无 import。

### 2.2 下游消费者（谁依赖了本文件）

`isGreaterThan` 被 **5 个文件**引用。典型场景是**滚动位置/元素尺寸的边界判定**：

| 场景 | 为什么需要容差 |
| --- | --- |
| 滚动到底部判定 | `scrollHeight - scrollTop - clientHeight` 在浏览器缩放时可能是 `0.0001` 而非 `0` |
| 元素宽度比较 | 子像素渲染导致 `getBoundingClientRect()` 返回非整数 |
| 拖拽位置边界 | 鼠标坐标经过 CSS transform 后产生浮点误差 |
| 进度条/滑块边界 | 百分比换算产生的浮点误差 |

### 2.3 在依赖图谱中的位置

```
[numbers.ts]  (L0 纯数学函数)
      │ isGreaterThan
      ▼
┌──────────────────────────────┐
│ 5 个需要浮点容差比较的场景       │
│（滚动边界 / 尺寸比较 / 拖拽）     │
└──────────────────────────────┘
```

**架构观察**：这是 `utils` 包中**最新的文件之一**（在 `index.ts` 中排在倒数第二），属于"性能优化/精度修复"的后期产物。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
/**
 * Due to browser rendering and calculation precision loss issues,
 * boundary checks cannot be based solely on value equality;
 * a certain range of fluctuation is permissible.
 */
export function isGreaterThan(a: number, b: number, epsilon = 0.03) {
  return a - b > epsilon
}
```

### 3.2 逐段解析

#### 第一段：JSDoc 注释（第 1-5 行）

```ts
/**
 * Due to browser rendering and calculation precision loss issues,
 * boundary checks cannot be based solely on value equality;
 * a certain range of fluctuation is permissible.
 */
```

**这段注释的信息量超过了代码本身**，它明确说明了：

1. **问题的来源**：`browser rendering`（浏览器渲染）+ `calculation precision loss`（计算精度损失）
2. **为什么不能用 `>`**：`boundary checks cannot be based solely on value equality`（边界检查不能仅基于值相等/直接比较）
3. **解决方案**：`a certain range of fluctuation is permissible`（允许一定范围的波动）

**这段注释是必要的** —— 因为单纯看 `a - b > epsilon` 很容易被误认为是"写错了"（为什么不直接 `a > b`？）。注释解释了这是**刻意的容差设计**。

#### 第二段：函数实现（第 6-8 行）

```ts
export function isGreaterThan(a: number, b: number, epsilon = 0.03) {
  return a - b > epsilon
}
```

**（1）语义：`a` 是否"显著大于" `b`**

```
a - b > epsilon
等价于：a > b + epsilon
```

| 情况 | 结果 | 含义 |
| --- | --- | --- |
| `a - b > 0.03` | `true` | a 显著大于 b |
| `0 < a - b ≤ 0.03` | `false` | a 略大于 b，但在容差内 → **视为相等** |
| `a - b = 0` | `false` | 相等 |
| `a - b < 0` | `false` | a 小于 b |

**关键设计**：在 `(b, b + 0.03]` 这个区间内的差异**被视为噪声，判定为"不大于"**。

**（2）为什么用 `a - b > epsilon` 而非 `a > b + epsilon`？**

二者数学等价，但 `a - b` 的形式：

| 维度 | `a - b > epsilon` | `a > b + epsilon` |
| --- | --- | --- |
| 浮点精度 | ✅ 一次减法，误差小 | ⚠️ 一次加法，可能引入额外误差 |
| 可读性 | ✅ "差值是否超过阈值"，语义直白 | 中性 |
| 大数场景 | ✅ `a - b` 避免了 `b + epsilon` 在 `b` 极大时的精度丢失 | ⚠️ `b` 极大时 `b + 0.03` 可能等于 `b` |

**大数场景的精度差异示例**：

```js
const b = 1e16
b + 0.03 === b         // true ← 精度丢失，0.03 被"吞掉"
1e16 + 1 - b > 0.03    // false ← 同样丢失，但两者一致

// 对比
const a = 1e16 + 1
a > b + 0.03           // false ← b + 0.03 = b = 1e16，a = 1e16+1 > 1e16 → true
```

实际上在极端大数下两者都会失效，但 `a - b` 形式在**常规范围**（如像素值 0-10000）内表现一致且略优。

**（3）`epsilon = 0.03` 的取值依据**

**为什么是 0.03 而非 0.1 或 0.001？**

考虑典型应用场景（像素级比较）：

| epsilon | 效果 |
| --- | --- |
| `0`（无容差） | ❌ 浮点误差会导致边界抖动 |
| `0.001` | ⚠️ 太小，无法覆盖浏览器子像素渲染误差（通常 0.01-0.1 量级） |
| **`0.03`** ✅ | 约 1/33 像素，足够容忍渲染误差，又不至于误判真实差异 |
| `0.1` | ⚠️ 偏大，可能把"真实的小差异"误判为相等 |
| `1` | ❌ 过大，1 像素的差异在 UI 中是可感知的 |

**0.03 的量级判断**：
- 在高 DPI 屏幕（devicePixelRatio = 2 或 3）上，1 CSS 像素 = 2-3 物理像素
- 浏览器布局计算产生的误差通常在 `0.01` 量级
- `0.03` 提供了约 3 倍的安全边际，同时远小于人眼可辨的 0.5px

**这是一个"经验值 + 量级分析"的合理选择。**

**（4）为什么命名为 `isGreaterThan` 而非 `isSignificantlyGreaterThan`？**

命名较短，但**未体现"带容差"的语义**。调用方看到 `isGreaterThan(a, b)` 可能误以为等价于 `a > b`。

**改进建议**（非缺陷）：加 JSDoc 的 `@example` 说明差异：

```ts
/**
 * @example
 * isGreaterThan(1, 0.99)      // false (差值 0.01 < 0.03)
 * isGreaterThan(1.1, 0.99)    // true  (差值 0.11 > 0.03)
 */
```

---

## 4. 技术架构与实现设计

### 4.1 浮点比较的经典问题与解法

**（1）问题根源：IEEE 754 浮点表示**

```js
0.1 + 0.2 === 0.3        // false!
0.1 + 0.2                // 0.30000000000000004
```

**（2）浏览器渲染的额外误差源**

组件库场景中的误差不仅来自浮点运算，还有：

| 误差源 | 说明 |
| --- | --- |
| **子像素渲染** | 元素宽度可能是 `123.33333px`（如 `width: 33.33%`） |
| **CSS transform 缩放** | `scale(0.333)` 后坐标产生浮点误差 |
| **devicePixelRatio 换算** | CSS 像素 ↔ 物理像素的非整数换算 |
| **滚动位置取整** | 某些浏览器对 `scrollTop` 取整，某些不取整 |
| **zoom / 页面缩放** | 浏览器缩放下 `getBoundingClientRect()` 返回值不精确 |

**（3）经典问题案例：滚动到底部判定**

```js
// ❌ 无容差
const isBottom = scrollTop + clientHeight === scrollHeight
// 实际值：scrollTop + clientHeight = 1000.0000000000001
//        scrollHeight = 1000
// → false，但视觉上已经到底了 ❌

// ❌ 直接用 >
const isBottom = scrollTop + clientHeight > scrollHeight
// → 1000.0000000000001 > 1000 → true ✅（这次对了）
// 但如果误差是负的：999.9999999 > 1000 → false ❌（又错了）

// ✅ 用容差
const isBottom = !isGreaterThan(scrollHeight, scrollTop + clientHeight)
// → 1000 - 1000.0000000000001 = -1e-13，不 > 0.03 → true ✅
// → 1000 - 999.9999999 = 1e-7，不 > 0.03 → true ✅
// 两种情况都正确 ✅
```

**（4）解法分类**

| 方法 | 公式 | 适用 |
| --- | --- | --- |
| **绝对容差** ✅ 本文件 | `\|a - b\| < epsilon` | 数值量级已知且稳定（如像素 0-10000） |
| 相对容差 | `\|a - b\| < epsilon * max(\|a\|, \|b\|)` | 数值量级跨度大 |
| ULP 比较 | 比较浮点位模式 | 极高精度要求 |

**本文件选择绝对容差是正确的** —— 因为应用场景是像素值比较，量级稳定在 0-10000，绝对容差简单且足够。

### 4.2 单向比较的设计取舍

**观察**：本文件只提供了 `isGreaterThan`（大于），没有：
- `isLessThan`（小于）
- `isEqual`（相等）
- `isGreaterOrEqual`

**为什么？**

**（1）可通过参数顺序与取反组合出所有需求**：

```ts
isGreaterThan(a, b)           // a > b（带容差）
isGreaterThan(b, a)           // a < b（带容差）✅ 交换参数即可
!isGreaterThan(a, b)          // a <= b（含"约等于"与"小于"）
!isGreaterThan(a, b) && !isGreaterThan(b, a)  // a ≈ b（约等于）
```

**（2）"按需添加"的克制设计** —— 只实现实际用到的那个函数，避免 API 膨胀。

**这也印证了 `utils` 包的一贯原则**：不为"可能用到"预定义工具。

### 4.3 纯函数与可测试性

本函数是**理想的可测试单元**：

| 特性 | 说明 |
| --- | --- |
| 无副作用 | 不修改任何外部状态 |
| 无依赖 | 不 import 任何模块 |
| 确定性 | 相同输入恒定相同输出 |
| 无环境依赖 | SSR / 浏览器 / Node 均可用 |

**测试覆盖**（`__tests__` 中未见 `numbers.test.ts`，列入后续验证）：

理想的测试用例：
```ts
isGreaterThan(1, 0.99)          // false（差 0.01 < 0.03）
isGreaterThan(1.1, 0.99)        // true（差 0.11 > 0.03）
isGreaterThan(0.03, 0)          // false（差恰好 0.03，不 > 0.03）← 边界
isGreaterThan(0.031, 0)         // true
isGreaterThan(5, 5)             // false
isGreaterThan(1, 2, 0.5)        // false（自定义 epsilon）
isGreaterThan(2, 1, 0.5)        // true（自定义 epsilon）
```

---

## 5. 边界条件与风险

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`a - b` 恰好等于 `epsilon`** | `>` 严格比较 → `false` | ✅ 边界定义清晰（严格大于） |
| **`NaN` 输入** | `NaN > 0.03` → `false` | ⚠️ 静默返回 false，不抛错 |
| **`Infinity` 输入** | `Infinity - b > 0.03` → `true` | ✅ 数学上正确 |
| **`epsilon` 传负数** | 等价于放宽容差（允许 a < b 的情况） | ⚠️ 调用方责任 |
| **`epsilon = 0`** | 退化为 `a > b`（仍非 `>=`） | ✅ 合理 |
| **极大数值** | `a - b` 可能丢失精度 | ⚠️ 像素场景不涉及 |
| **SSR 环境** | 纯数学，完全安全 | ✅ |

### 5.1 ⚠️ `NaN` 的静默处理

**问题**：

```ts
isGreaterThan(NaN, 1)      // NaN - 1 = NaN; NaN > 0.03 → false
isGreaterThan(1, NaN)      // 1 - NaN = NaN; NaN > 0.03 → false
```

两者都返回 `false`，**不抛错、不警告**。

**影响**：若上游计算产生了 `NaN`（如 `0/0`、未初始化变量参与运算），本函数会静默返回 `false`，可能导致：

```
期望："滚动到底部了" → 触发加载更多
实际：scrollHeight 为 NaN → isGreaterThan 返回 false → 判定"未到底" → 不加载
→ 用户看到"无限滚动卡住"，且无报错
```

**风险评估**：**低**。因为：
1. `NaN` 通常在上游就有明显征兆（如元素未挂载）
2. 静默返回 `false` 是"安全方向"（不做危险操作）

**改进建议**（非缺陷）：可在开发环境下对 `NaN` 输入 `debugWarn`。但会增加代码复杂度，当前取舍合理。

### 5.2 ⚠️ 语义不完整：只有"大于"

**问题**：调用方若需要"约等于"判定，需写：

```ts
!isGreaterThan(a, b) && !isGreaterThan(b, a)
```

这比直观的 `isApproximatelyEqual(a, b)` 冗长。

**评估**：**非缺陷**。当前只有 5 个引用，按需组合可接受。若未来"约等于"需求增多，可考虑补充 API。

### 5.3 ⚠️ 函数名未体现"容差"语义

**问题**：`isGreaterThan(a, b)` 看起来等价于 `a > b`，但实际是 `a - b > 0.03`。

**潜在误用**：

```ts
// 开发者可能误以为这是普通比较
if (isGreaterThan(width, 100)) { /* 宽度超过 100 */ }
// 实际：宽度需超过 100.03 才为 true
```

**影响**：在像素级场景中，0.03 的差异几乎不可感知，误用后果轻微。

**评估**：命名可改进（如 `isGreaterThanWithTolerance`），但当前简洁性也是价值。JSDoc 已补充说明。

### 5.4 `epsilon` 作为可配置参数的双刃剑

**收益**：调用方可按场景调整容差（如高精度场景用 `0.001`，粗糙场景用 `0.1`）。

**风险**：不同调用方使用不同 epsilon，导致**跨组件的比较行为不一致**。

**当前状态**：5 个引用中若都使用默认 `0.03`，则行为一致。列入后续验证项。

---

## 6. 结论

`packages/utils/numbers.ts` 用 3 行有效代码解决了一个**真实且隐蔽的工程问题**——浏览器渲染与浮点计算导致的边界判定抖动。

### 核心设计价值

1. **问题导向的注释** —— 5 行 JSDoc 清晰说明了"为什么不能用值相等做边界检查"，其信息量超过代码本身，防止后人"优化"掉容差逻辑。
2. **绝对容差的正确选型** —— 应用场景是像素值比较（量级稳定 0-10000），绝对容差简单有效；相对容差/ULP 比较在此属过度设计。
3. **`epsilon = 0.03` 的量级合理性** —— 约 1/33 像素，足以覆盖浏览器子像素渲染误差（0.01 量级），又远小于人眼可辨的 0.5px，安全边际约 3 倍。
4. **`a - b > epsilon` 的形式优势** —— 相比 `a > b + epsilon`，一次减法精度损失更小，语义（"差值是否超阈值"）更直白。
5. **克制的单向 API** —— 只提供 `isGreaterThan`，通过参数交换与取反可组合出"小于/约等于/小于等于"，避免 API 膨胀。

### 已知局限

- ⚠️ `NaN` 输入静默返回 `false`（不抛错、不警告），属"安全方向"但可能掩盖上游问题。
- ⚠️ 函数名未体现"容差"语义，存在轻微误用可能（但 0.03 像素的差异在 UI 中不可感知）。
- ⚠️ `epsilon` 可配置带来跨组件不一致的潜在风险（需验证 5 个引用是否都用默认值）。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| 容差类型 | 绝对容差 | 相对容差 / ULP 比较 | 像素值量级稳定，绝对容差简单足够 |
| epsilon 值 | `0.03` | `0.001` / `0.1` / `1` | 覆盖渲染误差（0.01 量级）×3 安全边际，且 < 可感知差异 |
| 比较形式 | `a - b > epsilon` | `a > b + epsilon` | 减法精度损失更小，语义更直白 |
| API 完整性 | 仅 `isGreaterThan` | 完整的比较函数族 | 按需添加；参数交换/取反可组合 |
| 边界处理 | 严格 `>`（不含等于） | `>=` | 边界定义清晰，无歧义 |
| `NaN` 处理 | 静默返回 `false` | 抛错 / debugWarn | 简洁优先；false 是"安全方向" |
| 命名 | `isGreaterThan`（简洁） | `isGreaterThanWithTolerance` | 简洁性优先，JSDoc 补充说明语义 |

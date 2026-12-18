# `packages/utils/rand.ts` 源码分析报告

## 0. 元信息

| 项目 | 值 |
| --- | --- |
| 文件路径 | `packages/utils/rand.ts` |
| 所属包 | `@element-plus/utils` |
| 语言 | TypeScript |
| 代码行数 | 14 行（含 8 行 JSDoc） |
| 有效逻辑 | 4 行 |
| 导出符号 | `generateId`、`getRandomInt`（**均已废弃**） |
| 引用文件数 | 2 / 2（含定义处） |
| 分析时间 | 2026-10-30 |

---

## 1. 一句话定位

**随机数生成工具（已废弃）**：提供 ID 生成与随机整数生成，历史上用于组件内部唯一标识。现已被 Vue 3.5+ 的 `useId` 与 `useIdInjection` 取代。

---

## 2. 上下游调用关系

### 2.1 上游依赖

**无。** 纯函数，无 import。

### 2.2 下游消费者

| 符号 | 引用文件数 | 状态 |
| --- | --- | --- |
| `generateId` | 2（含定义处） | ⚠️ 已废弃 |
| `getRandomInt` | 2（含定义处） | ⚠️ 已废弃 |

**引用面极窄**，且两个符号都已标记 `@deprecated`。

### 2.3 在依赖图谱中的位置

```
[rand.ts]  (L1，废弃中的模块)
      │
      │ generateId / getRandomInt
      ▼
┌──────────────────────────────┐
│ 极少数历史遗留调用点             │
└──────────────────────────────┘

替代方案（新代码应走此路径）：
┌──────────────────────────────┐
│ Vue 3.5+ useId / useIdInjection│
└──────────────────────────────┘
```

**架构观察**：本文件与 `i18n.ts` 同处**废弃生命周期**。区别在于：本文件的废弃声明**提供了明确的替代方案**（`useId`），比 `i18n.ts` 更规范。

---

## 3. 源码逐段解析

### 3.1 完整源码

```ts
/**
 * @deprecated Use `useId` `useIdInjection` instead
 * Generate random number in range [0, 1000]
 * Maybe replace with [uuid](https://www.npmjs.com/package/uuid)
 */
export const generateId = (): number => Math.floor(Math.random() * 10000)

/**
 * @deprecated
 * Generating a random int in range (0, max - 1)
 * @param max {number}
 */
export const getRandomInt = (max: number) =>
  Math.floor(Math.random() * Math.floor(max))
```

### 3.2 逐段解析

#### 第一段：`generateId` 的废弃声明（第 1-5 行）

```ts
/**
 * @deprecated Use `useId` `useIdInjection` instead
 * Generate random number in range [0, 1000]
 * Maybe replace with [uuid](https://www.npmjs.com/package/uuid)
 */
```

**（1）废弃声明提供了替代方案**

```
@deprecated Use `useId` `useIdInjection` instead
```

这是**规范的废弃声明** —— 明确告知迁移路径。对比 `i18n.ts`（只说"已废弃"，未说替代方案），本文件更完善。

**`useId` 是什么？**

Vue 3.5 引入的组合式 API：

```ts
import { useId } from 'vue'

const id = useId()   // 返回如 'v-0' / 'v-1' 的稳定唯一 ID
```

**为什么 `useId` 优于 `generateId`？**

| 维度 | `generateId`（本文件） | `useId`（Vue 3.5+） |
| --- | --- | --- |
| **SSR 一致性** | ❌ **服务端与客户端生成不同的随机数 → hydration 不匹配** | ✅ 服务端/客户端生成相同的 ID |
| **确定性** | ❌ 每次调用不同 | ✅ 同一组件实例内稳定 |
| **可预测性** | ❌ 随机 | ✅ 递增（便于调试） |
| **类型** | `number` | `string \| undefined` |
| **冲突风险** | ⚠️ 理论存在（10000 取模） | ✅ 框架保证唯一 |

**核心问题：SSR hydration 不匹配**

```
【generateId 在 SSR 下的问题】

服务端渲染：
  generateId() → 随机数 4821
  <label for="4821">  <input id="4821">

客户端 hydration：
  generateId() → 随机数 9157（不同！）
  <label for="9157">  <input id="9157">

→ Vue 检测到 DOM 属性不匹配
→ ⚠️ Hydration mismatch 警告
→ 严重时会丢弃服务端 HTML，重新渲染（性能损失 + 闪烁）
```

这是**随机数 ID 在 SSR 框架中的经典问题**。`useId` 通过"SSR 与客户端使用相同的计数器"彻底解决了它。

**（2）⚠️ JSDoc 描述与实现不符**

```ts
/**
 * Generate random number in range [0, 1000]    ← 注释说 [0, 1000]
 */
export const generateId = (): number => Math.floor(Math.random() * 10000)
//                                                              ^^^^^ 实际是 10000
```

**这是一个明确的文档-实现不一致**：

| | 值 |
| --- | --- |
| 注释声称的范围 | `[0, 1000]` |
| 实际的范围 | `[0, 9999]`（`Math.random() * 10000` 取整） |

**推测原因**：历史上代码可能是 `Math.random() * 1000`，后来为了**降低 ID 冲突概率**而改为 `10000`，但**忘记更新注释**。

**实际范围验证**：

```js
Math.random()          // [0, 1)
Math.random() * 10000  // [0, 10000)
Math.floor(...)        // [0, 9999] 的整数
```

**影响**：仅文档不准确，**功能正常**。因函数已废弃，未修正。

**（3）`Maybe replace with uuid` 的犹豫**

```ts
* Maybe replace with [uuid](https://www.npmjs.com/package/uuid)
```

这个注释透露了当时的**技术选型犹豫**：

| 方案 | 优劣 |
| --- | --- |
| 保留随机数 | ✅ 零依赖 ❌ SSR 不一致、冲突风险 |
| 引入 `uuid` 库 | ✅ 真正唯一 ❌ 增加依赖体积 |

**最终演进**：两者都没选，而是等到了 Vue 3.5 的原生 `useId` —— **零依赖 + SSR 安全 + 框架保证唯一**。这是一个更好的结局。

#### 第二段：`generateId` 实现（第 6 行）

```ts
export const generateId = (): number => Math.floor(Math.random() * 10000)
```

**（1）`Math.random()` 的性质**

```
Math.random() → [0, 1) 的伪随机浮点数（不含 1）
```

**不是密码学安全**：`Math.random()` 使用可预测的 PRNG 算法，**不可用于安全场景**（如生成 token、密码）。但用于 UI 元素 ID 完全足够。

**（2）`Math.floor` vs `Math.round` vs `Math.ceil`**

```ts
Math.floor(Math.random() * 10000)   // ✅ [0, 9999]，均匀分布
Math.round(Math.random() * 10000)   // ❌ [0, 10000]，但 0 和 10000 概率减半（非均匀）
Math.ceil(Math.random() * 10000)    // ⚠️ [0, 10000]，但 0 的概率极低（几乎不会出现）
```

**`Math.floor` 是正确的选择** —— 它保证了**均匀分布**，每个整数概率相等（1/10000）。

**（3）冲突概率分析（生日悖论）**

生成 `n` 个 ID，至少一对冲突的概率：

```
P(冲突) ≈ 1 - e^(-n² / (2 × 10000))
```

| ID 数量 `n` | 冲突概率 |
| --- | --- |
| 10 | 0.5% |
| 50 | 11.8% |
| 100 | 39.3% |
| 200 | 86.5% |
| 500 | ≈ 100% |

**这意味着什么？**

一个包含 **100 个带 ID 元素**的页面（如大型表单、大表格），有 **39% 概率**出现 ID 冲突！

**ID 冲突的后果**：

```html
<!-- 冲突前 -->
<label for="4821">用户名</label>
<input id="4821">

<label for="4821">邮箱</label>    ← 相同的 ID！
<input id="4821">

<!-- 后果 -->
点击"邮箱"标签 → 聚焦到"用户名"输入框 ❌
```

**这是 `generateId` 被废弃的根本原因之一** —— 它在复杂页面上不可靠。

#### 第三段：`getRandomInt`（第 9-14 行）

```ts
/**
 * @deprecated
 * Generating a random int in range (0, max - 1)
 * @param max {number}
 */
export const getRandomInt = (max: number) =>
  Math.floor(Math.random() * Math.floor(max))
```

**（1）`Math.floor(max)` 的防御作用**

```ts
Math.floor(Math.random() * Math.floor(max))
//                          ^^^^^^^^^^^^^^^ 先对 max 取整
```

**为什么需要对 `max` 取整？**

若 `max = 10.7`：

```js
Math.random() * 10.7           // [0, 10.7)
Math.floor(...)                // [0, 10] 的整数 ← 但 10 的概率只有 0.7/10.7 ≈ 6.5%
                               //                   其他整数概率各 1/10.7 ≈ 9.3%
                               // ⚠️ 分布不均匀！

Math.random() * Math.floor(10.7)  // Math.random() * 10 → [0, 10)
Math.floor(...)                   // [0, 9] 的整数 ← 均匀分布 ✅
```

`Math.floor(max)` 保证**输出严格均匀**。

**（2）⚠️ JSDoc 的区间描述不准确**

```ts
* Generating a random int in range (0, max - 1)
```

| | 描述 |
| --- | --- |
| 注释声称 | `(0, max - 1)` —— 开区间，不含 0 与 max-1 |
| 实际 | `[0, max - 1]` —— **闭区间**，含 0 与 max-1 |

**验证**（`max = 10`）：

```js
getRandomInt(10)   // Math.floor(Math.random() * 10) → [0, 9] 的整数
//                                                     ↑ 含 0   ↑ 含 9 (= max-1)
```

**注释说"开区间"是错的**，实际是闭区间 `[0, max-1]`。

**可能的意图**：注释作者想表达"范围是 0 到 max-1"，但误用了数学开区间符号 `( )`（应为 `[ ]`）。

**（3）缺少边界检查**

```ts
getRandomInt(0)     // Math.floor(Math.random() * 0) = 0
getRandomInt(-5)    // Math.floor(Math.random() * -5) → [-5, 0] 的负整数 ⚠️
getRandomInt(0.5)   // Math.floor(0.5) = 0 → 返回 0
```

| 输入 | 输出 | 评估 |
| --- | --- | --- |
| `max = 5` | `[0, 4]` | ✅ 正常 |
| `max = 1` | `0` | ✅ 正常 |
| `max = 0` | `0` | ⚠️ 无意义但不崩溃 |
| `max < 0` | 负整数 | ⚠️ 异常输入，未防御 |
| `max` 为小数 | 先取整，正常 | ✅ 已处理 |

**评估**：缺少边界检查，但因函数已废弃且引用面极窄（2 个文件），风险可控。

---

## 4. 技术架构与实现设计

### 4.1 随机数 ID 的三大问题（及其演进解法）

本文件被废弃，本质上是因为"随机数 ID"这一方案存在**三个无法克服的缺陷**：

| 问题 | 表现 | 演进解法 |
| --- | --- | --- |
| **① SSR 不一致** | 服务端与客户端生成不同值 → hydration mismatch | Vue 3.5 `useId` ✅ |
| **② 冲突概率高** | 生日悖论：100 个元素有 39% 冲突率 | 框架级计数器（`useId`）✅ |
| **③ 不可预测** | 调试时每次 ID 不同，难以定位 | 递增 ID（`v-0`, `v-1`）✅ |

**解法对比**：

```
方案 A：Math.random()（本文件）
  → 三个问题全中 ❌

方案 B：uuid 库
  → 解决 ②③，但 SSR 仍不一致（除非用 SSR-safe uuid）
  → 增加依赖体积 ❌

方案 C：全局递增计数器
  let seed = 0; const id = ++seed
  → 解决 ②③，但 SSR 下服务端计数与客户端计数不同步 ❌

方案 D：Vue 3.5 useId ✅
  → 框架在 SSR 与客户端共享同一计数器（通过 app 上下文序列化）
  → 三个问题全解决 ✅
```

**Vue 3.5 `useId` 的 SSR 一致性原理**（简化）：

```
服务端渲染：
  app._context 维护计数器 idPrefix = 0, 1, 2, ...
  生成 ID: 'v-0', 'v-1', ...
  计数器状态随 HTML 一起序列化传输

客户端 hydration：
  恢复服务端传来的计数器状态
  生成 ID: 'v-0', 'v-1', ...  ← 与服务端一致 ✅
```

### 4.2 废弃策略的规范性

对比本仓库两个废弃模块的声明质量：

| 文件 | 废弃声明 | 替代方案 | 规范性 |
| --- | --- | --- | --- |
| **`rand.ts`（本文件）** | `@deprecated Use \`useId\` \`useIdInjection\` instead` | ✅ 明确 | ⭐⭐⭐ |
| `i18n.ts` | `@deprecated This function is deprecated...` | ❌ 未说明 | ⭐ |

**本文件是规范的废弃声明范例**，包含两个要素：
1. 标记 `@deprecated`
2. **指明替代方案**（`useId` / `useIdInjection`）

**`useIdInjection` 是什么？**

Vue 3.5 提供的配置，用于控制 `useId` 的行为：

```ts
app.use(ElementPlus, {
  idInjection: false   // 禁用自动 ID 注入
})
```

这允许应用禁用 ID 生成（如在严格的 CSP 环境或需要完全自定义 ID 的场景）。

### 4.3 为什么保留而不删除？

与 `i18n.ts` 相同的**渐进式废弃策略**：

```
阶段 1（当前）：标记 @deprecated + 继续导出
   ↓ 给下游（含外部项目）迁移时间
阶段 2：若干版本后移除导出
阶段 3：删除文件
```

**收益**：
- 避免 breaking change（遵循 semver）
- 外部项目的存量代码仍可运行
- IDE 的删除线提示引导新代码使用 `useId`

### 4.4 两个函数的实际需求差异

| 函数 | 原始需求 | 现替代方案 |
| --- | --- | --- |
| `generateId` | 组件内部唯一 ID（label/input 关联） | Vue 3.5 `useId` ✅ |
| `getRandomInt` | 随机整数（如随机延迟、随机位置） | 无直接替代 ⚠️ |

**观察**：`getRandomInt` 的需求（"生成随机整数"）**与 ID 无关**，把它和 `generateId` 一起放在 `rand.ts` 并一并废弃，略显粗糙。

**推测**：`getRandomInt` 的实际用途可能也是"生成随机数 ID"（只是允许指定范围），因此随 `generateId` 一并废弃。

---

## 5. 边界条件与风险

### 5.1 ⚠️ 文档与实现不一致（两处）

| 位置 | 注释声称 | 实际 |
| --- | --- | --- |
| `generateId` | `[0, 1000]` | `[0, 9999]` |
| `getRandomInt` | `(0, max - 1)` 开区间 | `[0, max - 1]` 闭区间 |

**影响**：仅文档误导，**功能正常**。因已废弃，未修正。

**改进建议**（若保留文件）：修正注释为 `[0, 9999]` 与 `[0, max - 1]`。

### 5.2 ⚠️ `Math.random()` 的 ID 冲突风险（已废弃，历史问题）

**量化**：100 个元素 → 39% 冲突率（详见 §3.2 第二段）。

**后果**：`<label for>` 与 `<input id>` 关联错乱、ARIA 属性失效。

**现状**：已被 `useId` 取代，新代码不受影响。

### 5.3 ⚠️ `Math.random()` 非密码学安全

**风险**：`Math.random()` 的 PRNG 算法可预测（V8 使用 xorshift128+，状态可从少量输出推断）。

**影响**：**本文件场景下无安全问题**（UI 元素 ID 不需要密码学安全）。但如果有人误用于生成 token/session，会产生安全漏洞。

**缓解**：函数名 `generateId` 未暗示安全性，误用概率低。

### 5.4 其他边界

| 边界场景 | 行为 | 评估 |
| --- | --- | --- |
| **`getRandomInt(0)`** | 返回 `0` | ⚠️ 无意义但不崩溃 |
| **`getRandomInt(-5)`** | 返回 `[-5, 0]` 的负整数 | ⚠️ 未防御异常输入 |
| **`getRandomInt(10.7)`** | 等价于 `getRandomInt(10)` → `[0, 9]` | ✅ 已处理小数 |
| **`generateId()` 连续调用** | 每次不同（伪随机） | ✅ 符合预期 |
| **SSR 环境** | 无 DOM 访问，可运行；但生成值不一致 | ⚠️ 正是废弃原因 |
| **Tree-shaking** | 纯函数，可摇掉 | ✅ |

---

## 6. 结论

`packages/utils/rand.ts` 是**废弃流程执行得较规范**的模块：标记了 `@deprecated`，并明确指明了替代方案（Vue 3.5 `useId`）。

### 核心观察

1. **废弃的根本原因是三个无法克服的缺陷** —— SSR hydration 不一致、生日悖论导致的 ID 冲突（100 元素 39% 冲突率）、不可预测性。`useId` 通过框架级共享计数器一次性解决全部三个。
2. **废弃声明规范** —— 提供了明确的迁移路径（`useId` / `useIdInjection`），比 `i18n.ts` 的"只说废弃不说替代"更完善，是仓库内的良好范例。
3. **实现细节基本正确** —— 使用 `Math.floor`（保证均匀分布）、对 `max` 先取整（保证小数输入下仍均匀）。这些是随机数实现的正确做法。
4. **文档存在两处不准确** —— `generateId` 的范围注释（`[0,1000]` vs 实际 `[0,9999]`）与 `getRandomInt` 的区间符号（开区间 vs 实际闭区间）。功能无影响，属历史遗留。

### 遗留待办

- ⚠️ 按废弃流程，未来版本应移除本文件，并同步更新 `utils/index.ts` 的 `export * from './rand'`。
- ⚠️ 若短期保留，建议修正两处 JSDoc 的不准确描述。

### 关键设计权衡速查

| 决策点 | 选择 | 放弃的方案 | 理由 |
| --- | --- | --- | --- |
| ID 生成方式 | `Math.random() * 10000` | 全局递增计数器 / uuid 库 | 零依赖（当时 Vue 3.5 未发布） |
| 取整方式 | `Math.floor` | `Math.round` / `Math.ceil` | 保证均匀分布 |
| `max` 处理 | 先 `Math.floor(max)` | 直接用 `max` | 小数输入下仍保证均匀 |
| 废弃策略 | 标记 + 继续导出 | 立即删除 | 渐进迁移，避免 breaking change |
| 废弃说明 | 指明替代方案（`useId`） | 仅标记废弃 | 降低迁移成本（规范做法） |
| 边界检查 | 无（`max` 可为 0/负数） | 加 `if (max <= 0) return 0` | 已废弃，引用面窄，不值得 |
| 文档修正 | 保留不准确的注释 | 修正为 `[0,9999]` | 已废弃，优先级低 |

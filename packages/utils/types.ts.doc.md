# `packages/utils/types.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/types.ts` 是 Element Plus 的 **运行时类型判定工具库**，对 Vue 与 lodash 的类型判断函数做统一收敛与补充，供全库运行时判型使用。

- **核心导出**：
  - 再导出（re-export）：`isArray/isFunction/isObject/isString/isDate/isPromise/isSymbol/isPlainObject`（来自 `@vue/shared`）。
  - 自实现：`isUndefined`、`isBoolean`、`isNumber`、`isEmpty`、`isElement`、`isPropAbsent`、`isStringNumber`、`isWindow`。
- **上下游关系**：
  - 依赖：`@vue/shared`（Vue 内部类型判断，零依赖）、`lodash-unified` 的 `isNil`。
  - 被 `utils` 内几乎所有模块及上层组件大量调用（是 `typeof`/`instanceof` 判定的统一来源）。

## 二、技术架构与实现设计

### 1. 再导出策略
- 直接 re-export `@vue/shared` 的判型函数，避免重复实现并保证与 Vue 内部判定一致（如 `isObject` 含数组，`isPlainObject` 排除数组/类）。

### 2. 自实现判定
- `isUndefined(v)` / `isBoolean(v)` / `isNumber(v)`：基础 `typeof` 判定，补齐 Vue 未直接暴露的简单类型。
- `isEmpty(v)`：`(!v && v !== 0)`（注意 `0` 视为非空）`||` 空数组 `||` 空对象（`!Object.keys(v).length`）。综合覆盖空值/空集合。
- `isElement(e)`：`instanceof Element` + `typeof` 守卫（SSR 安全）。
- `isPropAbsent(prop)`：用 `isNil`（lodash）判定 `null|undefined`，语义为「prop 是否缺省」。
- `isStringNumber(val)`：先 `isString` 再 `!Number.isNaN(Number(val))`，用于区分「数值字符串」与「带单位字符串」（决定 `addUnit` 是否追加 px）。
- `isWindow(v)`：`v === window` 严格判定。

## 三、逻辑严密性评估

- **正确性**：各判定语义明确，与 Vue 内部保持一致，SSR 守卫到位。
- **边界处理**：`isEmpty` 对 `0` 的特殊处理（`0` 不算空）符合表单/计数的实际语义；`isStringNumber` 排除了 `''`、`'abc'`、`'12px'`。
- **依赖选择**：使用 `lodash-unified`（统一 ESM/CJS 的 lodash 入口）的 `isNil`，避免直接依赖 `lodash` 增加体积，设计合理。
- **潜在注意点**：`isEmpty({})` 为 `true`，但 `isEmpty(new Map())` 为 `false`（因 `Object.keys` 对 Map 为空），调用方需注意仅用于纯对象/数组判空。
- **结论**：实现正确、完备，是全库判型的可靠单一来源，无需修改。

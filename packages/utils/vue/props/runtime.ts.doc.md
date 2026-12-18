# `packages/utils/vue/props/runtime.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/props/runtime.ts` 是 **EpProp 的运行时构建器**，把组件的「声明式 prop 定义（`EpPropInput`）」转换为 Vue 运行时可识别的 prop 描述对象，并在其中注入 `values`/`validator` 校验逻辑。

- **核心导出**：`epPropKey`（标记常量）、`definePropType`、`isEpProp`、`buildProp`、`buildProps`
- **上下游关系**：
  - 依赖：`vue` 的 `warn`、`lodash-unified` 的 `fromPairs`、`isObject`(../../types)、`hasOwn`(../../objects)、`EpProp*` 类型(./types)。
  - 被全库组件 `props.ts`（如 `ElButton`/`ElInput`）调用以声明 props。

## 二、技术架构与实现设计

### 1. 标记与判定
- `epPropKey = '__epPropKey'`：标记对象为已构建的 EpProp，避免 `buildProp` 对已是 EpProp 的输入重复处理。
- `definePropType<T>(val) => val`：身份函数，仅用于在 `as const` 场景下给值标注 `PropType<T>`（如 `iconPropType`）。
- `isEpProp(val)`：对象且含 `epPropKey` 则返回真，用于 `buildProp` 短路。

### 2. `buildProp(prop, key?)`
- **短路**：若 `prop` 非对象或已是 EpProp，原样返回（支持 `buildProps` 内混合原生 prop 与 EpProp）。
- **构造 validator**：
  - 若定义了 `values` 或 `validator`，生成组合校验器：
    - `values` → `allowedValues = Array.from(values)`；若 prop 有 `default`，把 `default` 也加入允许集（避免 default 自身不合法）。
    - `validator` 通过 `valid ||= validator(val)` 叠加。
    - 都不合法且 `allowedValues` 非空时，用 `warn` 输出「Expected one of [...]」提示。
  - 无 `values/validator` 则 validator 为 `undefined`。
- **产物**：`{ type, required: !!required, validator, [epPropKey]: true, ...(有 default 则加 default) }`，返回 `EpPropFinalized`。

### 3. `buildProps(props)`
- 遍历 `props` 的每一项，调用 `buildProp(option, key)`（`key` 用于校验报错定位），用 `fromPairs` 重组为对象返回。支持「原生 prop（`BooleanConstructor` 等）与 EpPropInput 混合」。

### 关键设计点
- **单一校验入口**：`values`（枚举）+ `validator`（自定义）在运行时合并为单个 Vue `validator`，错误提示统一。
- **default 合法性**：将 `default` 纳入 `allowedValues`，防止「默认值不在 values 列表」导致的自相矛盾告警。

## 三、逻辑严密性评估

- **正确性**：短路、合并、告警逻辑均正确；`buildProps` 的 `fromPairs` 重组与 `key` 透传无误。
- **边界处理**：`hasOwn(prop, 'default')` 精确判断 default 存在性，避免 `undefined` 被误判为「有默认」。
- **潜在注意点**：组合 validator 在每次 prop 变更时执行，含 `Array.from(values)` 与 `Set` 去重，对超高频更新（如 input 每键）的 prop 有微小开销；但 `values` 通常为静态，影响可忽略。
- **结论**：实现正确、设计精巧，是 EpProp 体系运行时的核心，无需修改。

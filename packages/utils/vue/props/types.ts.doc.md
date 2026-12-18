# `packages/utils/vue/props/types.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/props/types.ts` 定义 **EpProp（Element Plus Prop）的完整类型推导链**，是组件 prop 既能获得精确类型、又能在运行时被 `buildProp` 消费的类型基础。纯类型文件，无运行时代码。

- **核心导出（类型）**：`ExtractPropType`、`ResolvePropType`、`EpPropMergeType`、`EpPropInput`、`EpProp`、`EpPropFinalized`、`EpPropConvert`、`IfEpProp`、`NativePropType`、`IfNativePropType`、`EpPropInputDefault`
- **上下游关系**：
  - 依赖：`vue` 的 `ExtractPropTypes/PropType`、`vue-component-type-helpers` 思路、`epPropKey`(./runtime)、`util.ts` 的条件类型。
  - 被 `runtime.ts` 用作 `buildProp`/`buildProps` 的入参/出参类型，被全库组件 props 定义引用。

## 二、技术架构与实现设计

### 1. 基础提取
- `ExtractPropType<T>`：借助 `ExtractPropTypes<{ key: T }>` 提取单 prop 的运行时类型（处理 `StringConstructor`→`string` 等）。
- `ResolvePropType<T>`：把 `PropType<T>`/`Constructor`/`never` 归一为具体类型，用 `IfNever` 处理 `never`，并用 `required: true` 包裹以触发 `ExtractPropTypes` 求值。

### 2. 类型合并 `EpPropMergeType<Type, Value, Validator>`
- `| IfNever<UnknownToNever<Value>, ResolvePropType<Type>, never>`：有 `values` 时弃用 `Type`，改用 `Value` 联合（如 `'small'|'large'`）。
- `| UnknownToNever<Value> | UnknownToNever<Validator>`：叠加 `values` 与 `validator` 的类型。
- 实现「`type`/`values`/`validator` 三源合并」，例如 `EpPropMergeType<StringConstructor,'1',1>` → `1 | "1"`。

### 3. 输入/输出契约
- `EpPropInput`：声明期结构 `{ type?, required?, values?, validator?, default? }`，由 `buildProp` 消费。
- `EpProp`：输出结构 `{ readonly type: PropType<Type>; readonly required; readonly validator; [epPropKey]; ...default }`，`readonly` 保证不可变。
- `EpPropFinalized`：`EpProp<EpPropMergeType<...>, UnknownToNever<Default>, Required>`，即 `buildProp` 的最终返回类型。

### 4. 辅助判定
- `NativePropType`：原生 `Constructor | undefined | null`；`IfNativePropType` 用于 `buildProps` 区分原生 prop 与 EpPropInput。
- `EpPropInputDefault<Required, Default>`：required 时无 default；对象/数组 default 必须为工厂函数，其余可为值或工厂。
- `IfEpProp<T,Y,N>`：`T extends { [epPropKey]: true }` 判定。
- `EpPropConvert<Input>`：把 `EpPropInput` 转为 `EpPropFinalized`，供 `buildProps` 映射。

### 关键设计点
- **只读输出 + 标记**：`readonly` 与 `epPropKey` 双保险，既防误改又便于 `isEpProp` 运行时识别。
- **default 工厂约束**：对象/数组强制工厂函数，遵循 Vue「引用类型 default 须为函数」的规则，在类型层就拦截误用。

## 三、逻辑严密性评估

- **正确性**：类型推导链与 `runtime.ts` 的运行时行为一致（如 `required: true` 对应 `readonly required: true`，`values` 叠加对应 `allowedValues`）。
- **严谨性**：`EpPropInputDefault` 在类型层强制对象/数组用工厂函数，与 Vue 运行时规则吻合。
- **维护成本**：递归/条件类型较复杂，对 `tsc` 有少量开销；但属必要的类型精度投资。
- **结论**：实现正确、设计精妙，是 Element Plus prop 类型系统的核心，无需修改。

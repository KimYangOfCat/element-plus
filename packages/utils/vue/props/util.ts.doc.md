# `packages/utils/vue/props/util.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/props/util.ts` 提供 **EpProp 类型系统依赖的基础条件类型原语**，均为编译期工具类型，无运行时代码。

- **核心导出（类型）**：`Writable<T>`、`WritableArray<T>`、`IfNever<T,Y,N>`、`IfUnknown<T,Y,N>`、`UnknownToNever<T>`
- **上下游关系**：
  - 被 `props/types.ts` 用于 prop 类型的 `never`/`unknown` 归一化（如 `EpPropMergeType`、`EpPropInputDefault`）。

## 二、技术架构与实现设计

### 1. `Writable<T>` / `WritableArray<T>`
- 移除只读修饰（`-readonly`）；`WritableArray` 仅在 `T` 为 `readonly` 数组时展开为可写，否则原样。用于「从 `as const` 推导类型时恢复可写」，避免 `readonly` 约束传染。

### 2. `IfNever<T, Y, N>`
- `[T] extends [never] ? Y : N`：类型级 `never` 判定，用于区分「未提供」与「提供为 never」。

### 3. `IfUnknown<T, Y, N>`
- `[unknown] extends [T] ? Y : N`：判定 `T` 是否为 `unknown`（仅 `unknown` 能被 `unknown` 赋值），用于默认值回退。

### 4. `UnknownToNever<T>`
- `IfUnknown<T, never, T>`：把 `unknown` 归一为 `never`，使「未指定」在合并类型时退场。

### 关键设计点
- 全部基于分布式条件类型的 `[X] extends [Y]` 包裹技巧，避免 `never`/`unknown` 在条件类型中的退化（裸 `T extends never` 对 `never` 分发为空）。

## 三、逻辑严密性评估

- **正确性**：`[T] extends [never]` 与 `[unknown] extends [T]` 的包裹写法是处理 `never`/`unknown` 的标准模式，逻辑严谨。
- **复用性**：这些原语被 `types.ts` 多处引用，避免重复实现。
- **结论**：实现正确、精炼，是 EpProp 类型推导的可靠基石，无需修改。

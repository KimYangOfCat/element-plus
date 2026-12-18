# `packages/utils/vue/props/index.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/props/index.ts` 是 **Element Plus prop 类型系统（EpProp）** 的聚合入口，将 props 构建工具拆分为 `util`（类型工具）、`types`（类型定义）、`runtime`（运行时构建函数）三部分后统一收口。

- **核心职责**：纯 `export *` 聚合，无业务逻辑。
- **上下游关系**：上游 `../vue/index.ts`（`export * from './props'`）；下游全库所有组件的 `props.ts`（如 `ElButton` 的 size/type 定义）均通过此入口使用 `buildProp`/`buildProps` 与 `EpProp*` 类型。

## 二、技术架构与实现设计

- **拆分维度**：
  - `util.ts`：基础条件类型（`Writable`/`IfNever`/`IfUnknown`/`UnknownToNever`）。
  - `types.ts`：完整的 EpProp 类型推导链（`EpPropInput`→`EpPropFinalized` 等）。
  - `runtime.ts`：`buildProp`/`buildProps` 运行时实现 + `epPropKey` 标记。
- **设计意图**：将「声明期类型」与「运行期构建」分离，使组件 prop 既能获得精确类型，又能在运行时生成 Vue 可识别的 prop 描述对象。

## 三、逻辑严密性评估

- **职责清晰**：纯 re-export，无逻辑风险。
- **依赖方向**：`runtime` 依赖 `types` 的类型与 `util` 无关；`types` 依赖 `util`；聚合层不引入环。
- **结论**：实现正确，是 EpProp 体系的标准入口，无需修改。

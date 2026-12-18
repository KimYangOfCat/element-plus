# `packages/utils/vue/size.ts` 源码分析报告

## 一、文件定位与功能概述

`utils/vue/size.ts` 提供 **组件尺寸映射工具 `getComponentSize`**，将 `ComponentSize` 枚举解析为具体的尺寸数值/字符串，供组件在样式计算、间距、字号等场景统一取用。

- **核心导出**：`getComponentSize(size?: ComponentSize) => 具体尺寸值`
- **上下游关系**：
  - 依赖：`componentSizeMap`（来自 `@element-plus/constants`，尺寸→数值映射表）、`ComponentSize` 类型。
  - 被 `Button`、`Input`、`Select` 等需要按尺寸取具体像素/变量的组件调用。

## 二、技术架构与实现设计

### 实现逻辑
```ts
export const getComponentSize = (size?: ComponentSize) => {
  return componentSizeMap[size || 'default']
}
```
- 入参缺省或为空时回落到 `'default'` 键，保证始终返回有效尺寸值（不返回 `undefined`）。

### 关键设计点
1. **单一数据源**：尺寸数值集中在 `constants/componentSizeMap`，避免各组件硬编码尺寸，便于主题与多语言尺寸统一调整。
2. **安全回落**：`size || 'default'` 处理 `undefined` 与 `''`，防止取 `map[undefined]` 得 `undefined`。

## 三、逻辑严密性评估

- **边界处理**：缺省/空值均回落 `default`，不会返回 `undefined`。
- **类型安全**：`ComponentSize` 限定入参范围，`componentSizeMap` 以该联合类型为键，索引安全。
- **潜在限制**：若 `constants` 中 `componentSizeMap` 删除了某 key，返回 `undefined`；但 `default` 为恒常键，风险极低。
- **结论**：实现正确、极简、符合「尺寸统一管理」设计，无需修改。

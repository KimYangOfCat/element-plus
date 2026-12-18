# `packages/hooks/use-prop/index.ts` 源码分析报告

## 一、功能逻辑
`useProp` 是一个 **获取组件当前 props 的响应式计算属性**。它借助 `getCurrentInstance()` 取得当前组件实例，返回一个 `computed`，其值为 `vm.proxy.$props[name]`（即指定 prop 的实时值）。

- **上下游**：依赖 `vue`（computed/getCurrentInstance）；被各组件用于「在组合式函数内部响应式读取某个 prop」，避免把 prop 显式传参。
- **设计模式**：组件实例上下文读取 + computed 缓存，属于「上下文感知的 prop 访问器」。

## 二、技术架构与实现
```ts
export const useProp = <T>(name: string) => {
  const vm = getCurrentInstance()
  return computed(() => (vm?.proxy?.$props as any)?.[name])
}
```
- 通过可选链 `vm?.proxy?.$props?.[name]` 防御实例缺失（`getCurrentInstance` 在 setup 外为 `null`）。
- 泛型 `T` 仅用于调用方类型标注，运行时无约束。

## 三、逻辑评估
- **边界**：`vm` 为 `null` 时 `computed` 返回 `undefined`，不会崩溃。
- **已知局限**：`$props` 是响应式对象，computed 能正确追踪；但 `name` 为字符串硬编码，IDE 无法校验拼写，属通用取舍。
- **结论**：实现正确、极简，无需修改。

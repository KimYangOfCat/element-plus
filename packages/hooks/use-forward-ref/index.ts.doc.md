# `packages/hooks/use-forward-ref/index.ts` 源码分析报告

## 一、功能逻辑
本文件实现 **跨组件 ref 转发（forward ref）**：父组件 `provide` 一个 `setForwardRef`，子组件（或模板根）通过 `useForwardRefDirective` 生成的指令，在 `mounted/updated` 时把真实 DOM/组件实例写入该 setter，从而让「外层组件」能拿到「内层根节点」的 ref。

- **上下游**：依赖 `vue`（provide/InjectionKey/ObjectDirective/Ref）；被需要把内部 DOM 暴露给外部的组件（如 Tooltip 的 reference、Form 的 item）使用。
- **设计模式**：provide/inject + 自定义指令的 ref 转发。

## 二、技术架构与实现
- `ForwardRefInjectionContext = { setForwardRef }`；`FORWARD_REF_INJECTION_KEY = Symbol`。
- `useForwardRef(forwardRef)`：`provide` 一个 `{ setForwardRef: el => forwardRef.value = el }`。
- `useForwardRefDirective(setForwardRef)`：返回指令对象，`mounted/updated` 时 `setForwardRef(el)`，`unmounted` 时 `setForwardRef(null)`，覆盖元素整个生命周期。

## 三、逻辑评估
- **正确性**：指令三钩子覆盖挂载/更新/卸载，ref 同步与清理正确。
- **依赖方向**：与 `useForwardRef` 的 provide 配对，由消费方 inject 使用。
- **结论**：实现正确、是 ref 转发的清晰方案，无需修改。

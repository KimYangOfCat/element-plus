# `packages/hooks/use-deprecated/index.ts` 源码分析报告

## 一、功能逻辑
`useDeprecated` 提供 **API 废弃警告**：当 `condition`（MaybeRef<boolean>）为真时，通过 `debugWarn` 输出弃用提示，告知用户从 `from` 迁移到 `replacement`、涉及版本 `version` 与文档链接 `ref`。

- **上下游**：依赖 `vue`（unref/watch）、`@element-plus/utils`（`debugWarn`）；被各组件在「某废弃 API/属性被使用时」调用以提示迁移。
- **设计模式**：受控的一次性（immediate）告警。

## 二、技术架构与实现
```ts
watch(() => unref(condition), (val) => {
  if (val) debugWarn(scope, `[${type}] ${from} is about to be deprecated...`)
}, { immediate: true })
```
- `DeprecationParam` 含 `from/replacement/scope/version/ref/type`（默认 `API`）。
- `immediate:true` 使初始即检查，避免「首次渲染后未再变」而漏告警。

## 三、逻辑评估
- **正确性**：`unref` 兼容 ref/普通值；immediate 保证首检。
- **边界**：`condition` 反复变 true 会重复告警——但废弃警告通常只触发一次（条件成立即保持），可接受。
- **结论**：实现正确、轻量，是废弃治理的标准工具，无需修改。

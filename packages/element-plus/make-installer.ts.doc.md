# `packages/element-plus/make-installer.ts` 源码分析报告

## 一、功能逻辑
`makeInstaller` 是 **Element Plus 安装器工厂**：接收 `Plugin[]`，返回 `{ version, install }`。`install(app, options?)` 通过 `INSTALLED_KEY` 防止重复安装，遍历 `app.use(c)` 注册全部插件，若传 `options` 则 `provideGlobalConfig` 注入全局配置（来自 ConfigProvider）。

- **上下游**：依赖 `@element-plus/components/config-provider`（`provideGlobalConfig`）、`@element-plus/constants`（`INSTALLED_KEY`）、`./version`；被 `defaults.ts` 调用组装总安装器。
- **设计模式**：安装器工厂 + 幂等守卫 + 全局配置注入。

## 二、技术架构与实现
```ts
export const makeInstaller = (components: Plugin[] = []) => {
  const install = (app, options?) => {
    if (app[INSTALLED_KEY]) return          // 防重复安装
    app[INSTALLED_KEY] = true
    components.forEach((c) => app.use(c))   // 逐个注册
    if (options) provideGlobalConfig(options, app, true)
  }
  return { version, install }
}
```
- `INSTALLED_KEY`（来自 constants）作为 `app` 上的标记，避免 `app.use(ElementPlus)` 重复执行造成重复注册。
- `provideGlobalConfig(options, app, true)` 第三个参数 `true` 表示「作为全局配置根」注入，供全库 `useLocale`/`useGlobalSize` 等消费。

## 三、逻辑评估
- **正确性**：幂等守卫、批量注册、配置注入均正确；`version` 来自构建生成的 `./version`。
- **边界**：`app[INSTALLED_KEY]` 直接挂在 app 实例上（Symbol 键），与 constants 中 `INSTALLED_KEY` 一致。
- **结论**：实现正确、是插件化安装的可靠核心，无需修改。

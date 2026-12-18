# `breadcrumb` 组件源码分析报告

## 一、功能逻辑
`breadcrumb`（面包屑）展示层级导航路径，由 `breadcrumb` 容器与若干 `breadcrumb-item` 子项组成；容器下发 `separator`/`separatorIcon` 交由各 item 渲染分隔符，并自动为最后一项标记 `aria-current=page`。

- **对外 API**：
  - `breadcrumb`：props（`separator` 默认 `'/'`、`separatorIcon`）；无 emits；实例类型 `BreadcrumbInstance`。
  - `breadcrumb-item`：props（`to` 兼容 vue-router `RouteLocationRaw`、`replace`）；点击 `to` 时 `router.push/replace` 跳转；实例类型 `BreadcrumbItemInstance`。
- **关键交互**：`breadcrumb` 通过 `provide(breadcrumbKey, props)` 把分隔符配置下发给所有 `breadcrumb-item`；`item` 据 `breadcrumbContext` 渲染字符或图标分隔符，有 `to` 时 inner 加 `is-link` 且点击跳转；`onMounted` 时容器查询 `.el-breadcrumb__item` 集合并给末项写 `aria-current`。
- **上下游依赖**：
  - 上游（breadcrumb）：`@element-plus/hooks`（`useLocale`、`useNamespace`）；上游（item）：`@element-plus/components/icon`（`ElIcon`）、`vue-router`（`Router` 类型/运行时取 `instance.appContext.config.globalProperties.$router`）、`inject(breadcrumbKey)`。
  - 下游：二者成对使用；`breadcrumb` 通过 `withInstall(Breadcrumb, { BreadcrumbItem })` 把 `breadcrumb-item` 注册为子组件，`withNoopInstall(BreadcrumbItem)` 允许单独使用。

## 二、技术架构与实现设计
- `index.ts`：`withInstall(Breadcrumb, { BreadcrumbItem })` + `withNoopInstall(BreadcrumbItem)`，重导出 `breadcrumb`/`breadcrumb-item`/`constants` 与实例类型。
- `src/breadcrumb.ts`：`BreadcrumbProps` 接口 + 废弃 `breadcrumbProps`（`buildProps`；`separator` 默认 `'/'`、`separatorIcon` 用 `iconPropType`）。
- `src/breadcrumb.vue`：
  - 模板：根 `div`（`ns.b()`，`role=navigation`，`aria-label=t('el.breadcrumb.label')`）含默认插槽。
  - `provide(breadcrumbKey, props)` 下发分隔符配置；`onMounted` 用 `querySelectorAll(.${ns.e('item')})` 取所有项，给末项 `setAttribute('aria-current','page')`（无障碍：标示当前页）。
- `src/breadcrumb-item.ts`：`BreadcrumbItemProps` 接口（`to`、`replace`）+ 废弃 `breadcrumbItemProps`（`buildProps`）。
- `src/breadcrumb-item.vue`：
  - 模板：根 `span`（`ns.e('item')`）含 `inner` `span`（`is('link', !!to)`，`role=link`，`@click=onClick`）与分隔符区（`separatorIcon` 存在则渲染图标 `el-icon`，否则文本 `separator`，`role=presentation`）。
  - `inject(breadcrumbKey, undefined)` 读取分隔符；`router = instance.appContext.config.globalProperties.$router` 取全局路由实例。
  - `onClick`：无 `to` 或无 `router` 则直接返回（纯展示），否则 `replace? router.replace(to): router.push(to)`。
- `src/constants.ts`：`InjectionKey<BreadcrumbProps>`（`breadcrumbKey`）。
- `src/instances.ts`：导出 `BreadcrumbInstance`/`BreadcrumbItemInstance` 类型别名。

## 三、逻辑严密性评估
- **正确性**：容器 `provide` + item `inject` 实现配置下发，单一数据源；末项 `aria-current` 在 `onMounted` 通过 DOM 查询设置，符合面包屑语义；`separatorIcon` 优先于 `separator` 文本，逻辑合理。
- **边界处理**：`onClick` 同时判断 `props.to` 与 `router` 存在，避免无路由环境（如非 SPA）下点击报错；`separatorIcon` 缺失时安全回退文本分隔符；`inject` 用 `undefined` 默认值，单独使用 item（脱离 breadcrumb）时 `breadcrumbContext` 为 `undefined`，渲染会取 `undefined?.separator` → 无分隔符（可接受的降级）。
- **潜在问题**：
  1. `onMounted` 中 `breadcrumb.value!.querySelectorAll` 使用非空断言，容器 `ref` 在 mounted 后必有值，安全；但若插槽内容为异步/动态，后续新增 item 不会重新标记 `aria-current`（仅初次挂载时扫描），属已知限制（动态面包屑较少见）。
  2. `router` 取自 `appContext.config.globalProperties.$router`，依赖应用 `use(router)` 安装；若未安装则 `router` 为 `undefined`，`onClick` 已兜底，不报错。
  3. 各 item 的分隔符渲染依赖 `inject` 的 props 引用，容器 `separator` 变化时因 `provide(props)` 透传响应式 props 会更新，符合预期。
- **结论**：父子协作设计清晰、无障碍与边界处理到位，逻辑严密，无需修改。

## 附：分析文件清单
- packages/components/breadcrumb/index.ts
- packages/components/breadcrumb/src/breadcrumb.ts
- packages/components/breadcrumb/src/breadcrumb.vue
- packages/components/breadcrumb/src/breadcrumb-item.ts
- packages/components/breadcrumb/src/breadcrumb-item.vue
- packages/components/breadcrumb/src/constants.ts
- packages/components/breadcrumb/src/instances.ts
- packages/components/breadcrumb/style/css.ts
- packages/components/breadcrumb/style/index.ts

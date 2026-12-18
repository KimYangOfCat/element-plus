# `avatar` 组件源码分析报告

## 一、功能逻辑
`avatar`（头像）展示用户头像，支持图片、图标或文本三种形态，可设置尺寸/形状/图片填充方式，并向上抛出图片加载失败事件；可整体置于 `avatar-group` 中以继承尺寸与形状。

- **对外 API**：props（`size` 数字或 `ComponentSize`、`shape` `circle`/`square`、`icon`、`src`、`alt`、`srcSet`、`fit` 默认 `cover`）；emits（`error`，携带 `Event`）；实例类型 `AvatarInstance`。
- **关键交互**：图片加载失败（`@error`）→ `hasLoadError=true` + `emit('error')`，回退到图标/文本；`src`/`srcSet` 变更时重置 `hasLoadError` 以便重新尝试。
- **上下游依赖**：
  - 上游：`@element-plus/components/icon`（`ElIcon`）、`@element-plus/hooks`（`useNamespace`）、`@element-plus/utils`（`addUnit`、`isNumber`、`isString`）；`avatar-group` 通过 `avatarGroupContextKey` 注入 `size`/`shape`（见 `avatar-group` 报告）。
  - 下游：`avatar-group` 渲染时内部创建 `ElAvatar` 作为折叠头像；`avatar` 自身不被其它组件依赖。

## 二、技术架构与实现设计
- `index.ts`：`withInstall(Avatar, { AvatarGroup })` + `withNoopInstall(AvatarGroup)`，重导出 `avatar`/`constants`/`avatar-group-props` 与实例类型。
- `src/avatar.ts`：`AvatarProps` 接口 + 废弃 `avatarProps`（`buildProps`，`size` 支持数字/`componentSizes` 且 `validator` 校验数字，`fit` 默认 `cover`）+ `avatarEmits`（`error` 校验 `Event` 实例）。
- `src/avatar.vue`：
  - 模板：`<span>`（`avatarClass` + `sizeStyle`）内三态：有 `src||srcSet` 且未出错 → `<img>`（绑定 `src/alt/srcset/fitStyle`，`@error=handleError`）；否则有 `icon` → `<el-icon>`；否则默认插槽文本。
  - `inject(avatarGroupContextKey, undefined)`：若存在（在 group 内）则 `size`/`shape` 缺省时继承父级上下文。
  - `avatarClass`：数字 `size` 不加修饰（走 CSS 变量），字符串 `size` 加 `ns.m(size)`；`icon` 加 `m('icon')`；`shape` 加 `m(shape)`。
  - `sizeStyle`：仅当 `size` 为数字时输出 `ns.cssVarBlock({ size: addUnit(size) })`，否则 `undefined`（由 class 决定）。
  - `fitStyle`：`objectFit: props.fit`。
  - `watch([src, srcSet])`：重置 `hasLoadError`，保证换图重新加载。
- `src/constants.ts`：`AvatarGroupContext` 接口 + `InjectionKey`（被 `avatar.vue` 与 `avatar-group.tsx` 共用）。
- `src/instance.ts`：导出 `AvatarInstance`/`AvatarGroupInstance` 类型别名。

## 三、逻辑严密性评估
- **正确性**：三态渲染优先级 `图片(未错) > 图标 > 文本` 合理；`size` 数字与字符串两条路径互斥且各自正确；group 上下文注入用 `undefined` 默认值，独立使用安全。
- **边界处理**：`src/srcSet` 监听重置换错标志，修复"换图后仍显示错误态"的经典问题；`fit` 默认 `cover` 保证图片不留白边。
- **潜在问题**：
  1. 若 `src` 与 `icon` 同时提供，优先显示图片（即使图片后来 `error` 才回退图标），符合直觉。
  2. `sizeStyle` 仅在数字尺寸下输出 CSS 变量，字符串尺寸（如 `'small'`）依赖主题 class，二者不应混用，契约清楚。
  3. `hasLoadError` 用普通 `ref`，切换响应正常。
- **结论**：实现清晰、边界处理得当，逻辑严密，无需修改。

## 附：分析文件清单
- packages/components/avatar/index.ts
- packages/components/avatar/src/avatar.ts
- packages/components/avatar/src/avatar.vue
- packages/components/avatar/src/avatar-group-props.ts
- packages/components/avatar/src/avatar-group.tsx
- packages/components/avatar/src/constants.ts
- packages/components/avatar/src/instance.ts
- packages/components/avatar/style/css.ts
- packages/components/avatar/style/index.ts

# `loading` 组件源码分析报告

## 一、功能逻辑

`loading`（ElLoading）提供两种用法：① 指令 `v-loading`（绑定到元素或 `body`/`fullscreen`，支持 `modifiers`：`fullscreen`/`body`/`lock` 及 `element-loading-*` 属性）和 ② 服务式 `Loading(options)`（`$loading`）。两者最终都创建一个独立的 Loading 浮层（`createLoadingComponent`），覆盖在目标元素或 `document.body` 上，含遮罩、SVG spinner、可选文字与自定义 class。

- **上下游依赖**
  - 依赖：`vue`（`createApp`/`createVNode`/`h`/`reactive` 等）、`@element-plus/utils`（`addClass`/`removeClass`/`getStyle`/`hyphenate` 等）、`@element-plus/components/config-provider`（`useGlobalComponentSettings` 取 `ns`/`zIndex`）、`@element-plus/hooks`（`UseZIndexReturn`/`UseNamespaceReturn`）。
  - 被使用：`v-loading` 指令被广泛用于 `table`、`button` 等组件；`ElLoading` 被 `ElementPlus` 全局安装并挂 `$loading`。
- **设计模式**：命令式浮层（独立 `createApp` 挂载到 `document.createElement('div')`）+ 自定义指令封装 + 单例 `fullscreenInstance`。

## 二、技术架构与实现设计

- **`index.ts`**：`ElLoading.install` 在 app 上注册 `vLoading` 指令、挂 `$loading = Loading`，并保存 `app._context` 供指令/服务获取应用上下文。`directive`/`service` 分别导出。
- **`src/types.ts`**：`LoadingOptionsResolved`（内部已解析选项，含 `parent`/`target`/`visible` 等）与 `LoadingOptions`（用户侧，含 `target: HTMLElement|string` 与 `body`）。`LoadingParentElement` 扩展 `HTMLElement` 增加 `vLoadingAddClassList`。
- **`src/loading.ts`**：`createLoadingComponent(options, appContext)`。
  - 用 `reactive` 合并 `options` 并加入 `originalPosition`/`originalOverflow`/`visible`。
  - `close()`：先 `beforeClose` 校验，再 `setTimeout(handleAfterLeave, 400)` 配合 `afterLeaveFlag`，离场动画结束后由 `handleAfterLeave` 调用 `destroySelf`。
  - `destroySelf()`：维护 `loading-number` 计数，归零时移除 `parent` 上的 `el-loading-parent--relative`/`hidden` class；`loadingInstance.unmount()` 并清理内部实例引用。兼容 vue@3.2.12 之前的 `ns` 暴露方式（`vm.ns` 或 `vm._.exposed.ns`）。
  - 渲染：用 `defineComponent` 返回渲染函数，SVG spinner 由 `data.spinner || data.svg` 决定，文字 `data.text` 支持 `VNode`，外层 `Transition` + `vShow`。
- **`src/service.ts`**：`Loading(options, context)`。
  - `isClient` 守卫（SSR 直接返回 undefined）。
  - `resolveOptions`：解析 `target`（字符串用 `querySelector`，否则 `document.body`）、`parent`（body 或 `options.body` 则为 body）、`fullscreen`、`visible`、`fullscreen` 默认当 target 为 body 时为真。
  - `fullscreenInstance` 单例：已存在则复用。
  - `addStyle`：全屏时记录 body 原 position/overflow 并取 `nextZIndex()`；body 模式按目标 `getBoundingClientRect` 计算 top/left/height/width（含 body margin 修正与滚动偏移）；否则仅记录父级原 position。
  - `addClassList`：父级非定位元素时加 `parent--relative`；全屏且 `lock` 时加 `parent--hidden`（锁定滚动）。
  - `loading-number`：用于计数多个 loading 叠加时只在最后一个销毁时清理 relative class。
  - 通过 `nextTick` 设 `visible=true` 触发过渡。
- **`src/directive.ts`**：`vLoading` 指令（`// @ts-nocheck`）。
  - `INSTANCE_KEY` 挂在元素上存 `{instance, options}`；`getAttributeName` 将选项名转 `element-loading-*` 属性。
  - `createInstance`：从 `binding.value`（对象或布尔）及元素属性解析 `text`/`svg`/`spinner`/`background`/`customClass`/`fullscreen`(或 modifier)/`target`/`body`/`lock`；`options.target` 默认 `fullscreen ? undefined : el`；创建实例后注入 `vLoading._context`。
  - `updated`：无值时 `close()` 并清除；有值则 `updateOptions` 把新值写回原 `ref` 选项（响应式更新）。
  - `unmounted`：自动 `close()`。
- **`style/`**：引入 base 与各主题 `loading` 样式。

## 三、逻辑严密性评估

- **正确性**：`loading-number` 计数与 `vLoadingAddClassList` 的设计解决了「body 上同时存在 v-loading.body 与 fullscreen loading 时销毁顺序错乱导致定位丢失」的问题（见 `service.ts` 注释），考虑周到。全屏/body 模式的滚动锁与坐标计算包含 margin、scrollTop 修正，较为健壮。
- **边界处理**：
  - SSR：`isClient` 守卫、`addStyle`/`destroySelf` 中通过 `vm as any` 兼容不同版本 `ns`/`zIndex` 暴露位置。
  - `resolveOptions` 对 `target` 的 `querySelector` 失败回退 `document.body`。
- **潜在问题**：
  1. `loading.ts` 中 `destroySelf` 读取 `vm.ns`/`vm._.exposed.ns` 用 `as any` 强转，属于注释中明示的「hack」，若未来 Vue 内部结构调整可能失效，但目前工作正常。
  2. `directive.ts` 与 `loading.ts` 均带 `// @ts-nocheck`，类型安全较弱；`updateOptions` 仅处理 `isRef` 形式的选项，普通值不会回写（与 hooks 实现一致，非 bug）。
  3. `close()` 的 400ms 定时器硬编码，依赖 `onAfterLeave` 同步 `afterLeaveFlag`，若过渡时长配置变化（自定义 class 改变动画时长）可能不匹配，存在轻微时序耦合。
- **结论**：整体实现成熟、对复杂叠加与 SSR 场景处理得当；少量 `any` 强转与魔法数字（400ms）属可接受的工程取舍。

## 附：分析文件清单

- `packages/components/loading/index.ts`
- `packages/components/loading/src/types.ts`
- `packages/components/loading/src/loading.ts`
- `packages/components/loading/src/service.ts`
- `packages/components/loading/src/directive.ts`
- `packages/components/loading/style/css.ts`
- `packages/components/loading/style/index.ts`

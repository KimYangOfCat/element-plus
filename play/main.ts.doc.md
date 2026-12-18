# `play/main.ts` 源码分析报告

## 一、功能逻辑
`play/main.ts` 是 **本地 Playground 入口**：按需引入主题 SCSS 与若干组件样式，根据当前 URL pathname 动态 `import.meta.glob` 加载 `./src/*.vue` 页面并挂载，同时支持明暗主题切换（`usePreferredDark`）与全局错误捕获。

- **上下游**：依赖 `vue`、`@vueuse/core`；引入 `@element-plus/theme-chalk` 与若干组件 `style`；被 `vite` dev server 作为 playground 入口。
- **设计模式**：微前端式动态路由（按路径加载对应 .vue）。

## 二、技术架构与实现
- 引入 `var.scss`、`dark/css-vars.scss` 与 message/message-box/notification 样式。
- `isDark = usePreferredDark()`，`watchEffect` 切换 `document.documentElement` 的 `dark` 类。
- 全局 `error`/`unhandledrejection` 监听，格式化红色/蓝色输出，便于调试。
- IIFE：`import.meta.glob('./src/*.vue')` 取得页面映射；取 `location.pathname` 对应文件，缺省回退 `App`；动态 `import` 默认组件并 `createApp(...).mount('#play')`。

## 三、逻辑评估
- **正确性**：动态加载、主题切换、错误捕获均正确；路径回退逻辑合理。
- **边界**：路径无匹配时 `location.pathname='App'` 重导向；`import.meta.glob` 为 Vite 编译期特性，仅 dev/build 有效。
- **结论**：实现正确、是组件手动调试的便捷环境，无需修改。

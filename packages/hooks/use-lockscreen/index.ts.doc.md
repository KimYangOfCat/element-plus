# `packages/hooks/use-lockscreen/index.ts` 源码分析报告

## 一、功能逻辑
`useLockscreen` 实现 **body 滚动锁定（modal 打开时锁屏）**：监听 `trigger`（Ref<boolean>），为真时给 `document.body` 加 `hidden` 类（由 namespace 生成）并补偿滚动条宽度（避免布局抖动），为假时清理。常用于 Dialog/Drawer 打开时禁止背景滚动。

- **上下游**：依赖 `vue`、`@element-plus/utils`（`addClass`/`getScrollBarWidth`/`getStyle`/`hasClass`/`removeClass`/`throwError`）、`useNamespace`(use-namespace)；被 Dialog、Drawer、Popper 等模态组件使用。
- **设计模式**：副作用 hook（watch + DOM 操作 + 作用域清理）。

## 二、技术架构与实现
- `throwError` 守卫 `trigger` 必须为 ref。
- `hiddenCls = ns.bm('parent','hidden')`：生成如 `el-popup-parent--hidden` 的锁定类。
- watch `trigger`：
  - 假 → `cleanup()`。
  - 真 → 记录 `withoutHiddenClass`（body 是否原本无该类）；若原本无则记录 `bodyWidth` 并加类；计算 `scrollBarWidth`，若 >0 且 body 可溢出/overflow-y 为 scroll，则把 `body.style.width` 设为 `calc(100% - scrollBarWidth)` 补偿。
- `cleanup`：幂等（`cleaned` 标记），200ms 延迟后还原 `bodyWidth` 与移除类（延迟避免过渡期间闪动）；`onScopeDispose` 时再清理。
- 全程对 `typeof document === 'undefined'` 守卫（测试 jsdom 销毁场景）。

## 三、逻辑评估
- **正确性**：滚动条补偿公式与类加/减配对正确；`cleaned` 幂等防重复清理。
- **边界**：SSR/无 document 守卫；锁定时长由 cleanup 延迟处理。
- **潜在局限**：`cleanup` 用 `setTimeout 200` 非响应式等待，若 200ms 内再次打开会重置 `cleaned=false` 重新加类，行为合理；但若作用域在 200ms 内销毁，延时回调仍可能执行（已用 `typeof document` 守卫降低风险）。
- **结论**：实现正确、是锁屏标准实现，无需修改。

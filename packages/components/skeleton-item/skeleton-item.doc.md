# `skeleton-item` 组件源码分析报告

## 一、功能逻辑
`skeleton-item` 在本仓库中**不是一个独立实现的组件目录**，而是一个"样式/模块承接"目录：`skeleton-item/` 下仅有 `style/css.ts` 与 `style/index.ts` 两个样式入口文件，**没有任何 `.ts`/`.vue` 业务逻辑源码**。其真实组件实现位于 `skeleton` 包内（`skeleton/src/skeleton-item.vue` 与 `skeleton/src/skeleton-item.ts`），并通过 `skeleton/index.ts` 中的 `withNoopInstall(SkeletonItem)` 注册为 `ElSkeletonItem`。

- **功能**：`ElSkeletonItem` 是骨架屏中的**单个占位元素**，根据 `variant` 渲染不同形状的占位块（circle / rect / h1 / h3 / text / caption / p / image / button）。
- **依赖（实现所在处 `skeleton/src`）**：
  - `@element-plus/hooks`：`useNamespace`
  - `@element-plus/icons-vue`：`PictureFilled`（仅 `image` 变体展示占位图标的 `<picture-filled>`）
  - `@element-plus/utils`：`buildProps`
- **被哪些组件使用**：`skeleton/src/skeleton.vue` 在默认模板中大量使用 `el-skeleton-item`；对外作为 `ElSkeleton` 的附属组件 `ElSkeleton.SkeletonItem` 暴露，仓库内其它组件未直接引用（属公共叶子组件）。

## 二、技术架构与实现设计
- `skeleton-item/style/css.ts`：导入 `base/style/css` 与主题样式 `@element-plus/theme-chalk/el-skeleton-item.css`（按需/全量 CSS 入口）。
- `skeleton-item/style/index.ts`：导入 `base/style` 与 SCSS 源文件（带样式变量，用于完整构建链）。
- 样式承接目录的设计意图：让 `@element-plus/components/skeleton-item` 成为一个可被单独 import 的模块路径（便于按需引入样式与组件别名），其组件实体由 `skeleton` 包统一安装与导出。
- 真实实现（`skeleton/src/skeleton-item.{ts,vue}`，见 `skeleton.doc.md`）：
  - `skeleton-item.ts` 用 `buildProps` 定义 `variant`（默认 `text`，受限枚举）。
  - `skeleton-item.vue` 渲染 `<div class="el-skeleton__item el-skeleton__<variant>">`，当 `variant === 'image'` 时内部插入 `PictureFilled` 图标。

## 三、逻辑严密性评估
- **正确性**：`skeleton-item` 作为样式承接目录，文件职责清晰、无逻辑代码，不存在实现错误。
- **边界处理**：样式入口仅做 import 副作用，无运行时逻辑；真实组件的 `variant` 有 `default: 'text'` 与枚举校验，非法值会 fallback 到 `text`（因为 `ns.e(variant)` 对未知值仍生成 `el-skeleton__<value>` 类，由样式表兜底）。
- **潜在问题 / 结构观察**：
  - 该目录缺失 `index.ts` 与 `src/`，若外部代码直接 `import { ElSkeletonItem } from '@element-plus/components/skeleton-item'` 会失败——正确入口是 `@element-plus/components/skeleton`。这属于该组件"拆分目录但实现集中"的历史结构，使用时需注意。
  - 与 `skeleton` 包的耦合：样式通过 `skeleton/style` 间接依赖 `skeleton-item/style`，卸载/按需引入时必须同时处理两者。
- **结论**：本目录本身是纯粹的样式承接层，无需修改；组件逻辑的正确性取决于 `skeleton` 包内的实现（见 `skeleton.doc.md`）。

## 附：分析文件清单
- `packages/components/skeleton-item/style/css.ts`
- `packages/components/skeleton-item/style/index.ts`
- （组件实现实体位于 `packages/components/skeleton/src/skeleton-item.ts` 与 `packages/components/skeleton/src/skeleton-item.vue`，本报告一并参考）

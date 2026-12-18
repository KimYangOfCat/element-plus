# `internal/build-constants/build.config.ts` 源码分析报告

## 一、功能逻辑
本文件是 `@element-plus/build-constants` 内部包的 **unbuild 构建配置**。它驱动 unbuild（`defineBuildConfig`）把 `src/index` 入口编译为同时输出 ESM 与 CJS 双格式、并生成 `.d.ts` 类型声明的产物，供其他内部包（`@element-plus/build`、`@element-plus/build-utils`）以 workspace 依赖方式引用。

- **上下游**：被该包的 `build`/`stub` 流程消费（开发期 `pnpm stub` 走 `unbuild --stub` 生成代理，正式打包走 unbuild 真实构建）。产物经 `package.json` 的 `main`/`module`/`types` 字段对外暴露。
- **设计模式**：声明式构建配置（配置即代码），与三个内部包共用同一模板。

## 二、技术架构与实现设计
- `entries: ['src/index']`：仅编译索引入口，由 `src/index.ts` 再聚合 `pkg.ts`/`repo.ts` 的导出。
- `clean: true`：构建前清理 `dist`。
- `declaration: true`：借助 rollup 生成类型声明。
- `rollup.emitCJS: true`：在 ESM 产物外额外产出 CJS，保证 Node 旧环境可用。
- 与 `build-utils`、`build` 的 `build.config.ts` 内容完全一致，属于统一脚手架模板。

## 三、逻辑严密性评估
- **正确性**：配置标准、字段语义正确，双格式 + 声明输出满足内部依赖需求。
- **边界**：`entries` 仅列 `src/index`，若后续新增需要独立入口的非索引模块不会被打包，但这符合当前聚合导出设计，非缺陷。
- **潜在问题**：三份 `build.config.ts` 完全重复，属于刻意复用（unbuild 要求配置文件独立存在），无逻辑风险；若未来需差异化（如某包不需 CJS）则需分别维护。
- **结论**：实现正确、简洁，作为内部工具链脚手架无需修改。

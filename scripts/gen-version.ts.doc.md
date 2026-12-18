# `scripts/gen-version.ts` 源码分析报告

## 一、功能逻辑
`gen-version.ts` 是 **版本文件生成脚本**：读取环境变量 `TAG_VERSION`（CI 打 tag 时注入，形如 `v2.3.4`）或回退到 `packages/element-plus/package.json` 的 `version`，去掉 `v` 前缀后写入 `epRoot/version.ts`（`export const version = 'x.y.z'`）。该文件即为运行时 `makeInstaller` 所用的 `version`。

- **上下游**：依赖 `@element-plus/build-utils`（`epRoot`）、`consola`、`package.json`；输出供 `packages/element-plus/version.ts` 引用。
- **设计模式**：环境变量优先 + 本地兜底 + 文件写出。

## 二、技术架构与实现
- `getVersion()`：`TAG_VERSION` 存在则去 `v` 前缀返回，否则返回 `pkg.version`。
- `main()`：`consola.info` 打印，写入 `version.ts` 内容为 `export const version = '${version}'\n`。

## 三、逻辑评估
- **正确性**：版本解析与写出正确；环境变量优先符合 CI 语义。
- **边界**：`tagVer.startsWith('v')` 判断去掉前缀；无 tag 时回退 package.json。
- **结论**：实现正确、简洁，是发布流程的一环，无需修改。

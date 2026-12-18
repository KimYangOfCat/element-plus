# `scripts/update-version.ts` 源码分析报告

## 一、功能逻辑
`update-version.ts` 是 **发布版本写入脚本**：从环境变量读取 `TAG_VERSION` 与 `GIT_HEAD`，校验存在后，调用 `getWorkspacePackages` 找到 `element-plus`（或 `@element-plus/nightly`）、`@element-plus/eslint-config`、`@element-plus/metadata` 三个工作区包，把 `version` 与 `gitHead` 写入各自 `package.json`。用于发布时统一版本与 gitHead 元数据。

- **上下游**：依赖 `@element-plus/build-utils`（`errorAndExit`/`getWorkspacePackages`）、`consola`、`util.styleText`、`@pnpm/find-workspace-packages` 类型；修改工作区 package.json。
- **设计模式**：工作区包遍历 + 清单重写。

## 二、技术架构与实现
- `tagVersion`/`gitHead` 缺失 → `errorAndExit` 报错退出。
- `getWorkspacePackages()` 取全部工作区包，转成 `name→Project` map。
- `writeVersion(project)`：`project.writeProjectManifest({ ...manifest, version, gitHead })`。
- 依次写 `element-plus`、`eslint-config`、`metadata`。

## 三、逻辑评估
- **正确性**：工作区定位、清单写入正确；错误统一 `errorAndExit`。
- **边界**：nightly 包名回退（`@element-plus/nightly`）；`as any` 绕过严格类型写入。
- **结论**：实现正确、是发布流程的标准脚本，无需修改。

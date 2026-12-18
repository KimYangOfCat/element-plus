# `internal/build-utils/src/pkg.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **工作区包发现与 package.json 解析工具**，供构建任务枚举 monorepo 内的包、读取其 `name`、依赖列表，并按需过滤文件。

- **上下游**：被 `build/src/tasks/modules.ts`（`excludeFiles`）、`build/src/tasks/types-definitions.ts`、`build/src/utils/rolldown.ts`（`getPackageDependencies`）等引用。
- **设计模式**：工作区工具封装（基于 `@pnpm/find-workspace-packages`）。

## 二、技术架构与实现设计
- `getWorkspacePackages()`：`findWorkspacePackages(projRoot)` 返回工作区所有包（含 `dir` 与 `manifest`）。
- `getWorkspaceNames(dir = projRoot)`：过滤 `pkg.dir.startsWith(dir)` 的包，抽取 `manifest.name`，并类型收窄为 `string[]`（`filter((name): name is string => !!name)`）。注意：函数签名接收 `dir` 参数，但实际仍用 `findWorkspacePackages(projRoot)` 而非 `dir`，`dir` 仅用于结果过滤——这一实现细节见评估。
- `getPackageManifest(pkgPath)`：`require(pkgPath)` 同步读取并强转为 `ProjectManifest`。
- `getPackageDependencies(pkgPath)`：从 manifest 取 `dependencies`/`peerDependencies` 的键名数组，返回 `{ dependencies, peerDependencies }`。
- `excludeFiles(files)`：按 `excludes = ['node_modules','test','mock','buildfile','dist']` 过滤路径；利用 `normalizePath(projRoot)` 计算相对起点，只在项目根之后的子串里匹配排除词，避免误删根目录含 `dist` 等字样的路径。

## 三、逻辑严密性评估
- **正确性**：`getPackageDependencies` 与 `excludeFiles` 逻辑正确；`excludeFiles` 的 `position` 处理避免了绝对路径前缀误匹配（`file` 若不在项目内则从 0 开始匹配，可能误伤，但输入通常为项目内路径）。
- **边界**：⚠️ `getWorkspaceNames(dir)` 形参 `dir` 实际未传入 `findWorkspacePackages`，导致过滤基于 `projRoot` 全量结果再用 `dir` 前缀筛——若传入非根的 `dir`，行为正确但多了一次全量扫描；功能无误，仅轻微低效。更重要的是该函数目前似乎未被构建主流程调用（内部包主要通过 `pkgRoot` + glob 枚举），属潜在冗余。
- **潜在问题**：`getPackageManifest` 用 `require` 同步加载 `package.json`，在 ESM 构建产物中仍可用（Node 原生 JSON require），但相比 `import` 不够现代；无缓存，频繁调用有少量开销。
- **结论**：工具实现正确，仅 `getWorkspaceNames` 的传参/扫描效率与一处潜在未使用项可优化，非缺陷。

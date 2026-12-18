# `internal/build/src/utils/rolldown.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **Rolldown 构建的通用工具**：`generateExternal`（根据是否全量决定外部化依赖集合）、`writeBundles`（对一份 bundle 输出多份格式）、`formatBundleFilename`（生成带 `.min` 后缀的产物文件名）。被各 `tasks/*` 复用。

- **上下游**：被 `tasks/full-bundle.ts`、`tasks/modules.ts` 调用；依赖 `build-utils` 的 `getPackageDependencies`。
- **设计模式**：无状态工具函数集合（纯函数）。

## 二、技术架构与实现设计
- `generateExternal({ full })`：读取主包 `dependencies`/`peerDependencies`；返回判定函数 `(id) => boolean`：`packages = [...peerDependencies]`；若 `!full` 则追加 `'@vue'` 与 `dependencies`。返回 `[...new Set(packages)].some(pkg => id === pkg || id.startsWith(pkg + '/'))`——即匹配包名或子路径。
- `writeBundles(bundle, options)`：`Promise.all(options.map(o => bundle.write(o)))`，将同一 bundle 写入多份 `OutputOptions`。
- `formatBundleFilename(name, minify, ext)`：返回 `${name}${minify ? '.min' : ''}.${ext}`。

## 三、逻辑严密性评估
- **正确性**：`generateExternal` 逻辑清晰——全量包（`full:true`）只外部化 `peerDependencies`（因为要把 `dependencies` 打进 UMD/ESM 全量产物）；按需模块（`full:false`）额外外部化 `@vue` 与 `dependencies`（按需包不打包依赖，交由消费方提供）。`id.startsWith(pkg + '/')` 正确识别子路径导入。`writeBundles`/`formatBundleFilename` 无副作用、正确。
- **边界**：⚠️ `generateExternal` 中用 `id.startsWith(`${pkg}/`)` 判断子路径，但若某包名是另一包名的前缀（如 `vue` 与 `vue-router`），`id.startsWith('vue/')` 可能误判 `vue-router/...`？不会——`'vue-router/...'.startsWith('vue/')` 为 `false`（第 4 字符是 `-` 不是 `/`）。但 `pkgs` 集合含 `@vue` 时，`@vue/runtime-core` 的 `startsWith('@vue/')` 正确。整体边界安全。
- **潜在问题**：`generateExternal` 返回的函数每次调用都重新 `getPackageDependencies`（读 manifest），在多次调用（如多个任务各调一次）时略有重复 IO；但构建期可忽略。`peerDependencies` 在 `packages/element-plus` 中通常含 `vue`，故全量包始终外部化 `vue`（UMD 用全局 Vue），与 `full-bundle` 的 `globals:{vue:'Vue'}` 一致。
- **结论**：工具函数实现正确、职责清晰，是构建一致性的关键；无需修改。

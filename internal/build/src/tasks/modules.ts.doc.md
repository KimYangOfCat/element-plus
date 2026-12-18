# `internal/build/src/tasks/modules.ts` 源码分析报告

## 一、功能逻辑
本文件负责 **按需模块构建（per-module / preserveModules）**：把 `packages/*` 下所有组件、hooks、工具等源码按原目录结构分别打包为 `es`（`esm`，`.mjs`）与 `lib`（`cjs`，`.js`）两份，并单独处理 `style/index`、`style/css` 样式入口。对外暴露 `buildModules()` 供 `buildfile.ts` 并行调用。

- **上下游**：被 `buildfile.ts` 的 `execCommand(buildModules)` 调用；依赖 `ElementPlusAlias`/`SupplyValidator` 插件、`generateExternal`/`writeBundles`、`buildConfigEntries`、`build-utils` 的 `pkgRoot`/`excludeFiles`/`execCommand`。
- **设计模式**：任务函数 + Rolldown `preserveModules` 分块打包；组件与样式两次 glob 分别处理。

## 二、技术架构与实现设计
- 共享 `plugins = [ElementPlusAlias(), vue(), vueJsx(), SupplyValidator()]`。
- `buildModulesComponents()`：`glob(['**/*.{js,ts,vue}', '!**/style/(index|css).{js,ts,vue}'], cwd: pkgRoot, absolute)`，经 `excludeFiles` 过滤后作 `input`；`rolldown({ input, plugins, external: generateExternal({full:false}), treeshake:{ moduleSideEffects:false } })`；`writeBundles` 按 `buildConfigEntries` 输出：`format`、`dir: config.output.path`、`exports: cjs?'named':undefined`、`preserveModules:true`、`preserveModulesRoot: epRoot`、`sourcemap:true`、`entryFileNames:'[name].'+ext`。
- `buildModulesStyles()`：`glob('**/style/(index|css).{js,ts,vue}', cwd: pkgRoot)` 经 `excludeFiles` 后作 `input`；`treeshake:false`（样式入口需保留副作用）；`writeBundles` 输出到 `config.output.path/components`，同样 `preserveModules`。
- `buildModules()`：`Promise.all([ execCommand(buildModulesComponents), execCommand(buildModulesStyles) ])`。

## 三、逻辑严密性评估
- **正确性**：用 `preserveModules` 维持源码目录结构，输出 `es`/`lib` 双格式，满足按需引入；`full:false` 的 `generateExternal` 把 `dependencies` 也外部化（仅全量包才打包依赖），符合按需包预期。`treeshake` 在组件里关副作用、样式里关 tree-shake，分别适配逻辑代码与样式副作用，设计合理。
- **边界**：⚠️ `excludeFiles` 的 `excludes` 含 `'buildfile'`，用于排除路径中带该字样的文件——但 `pkgRoot` 下正常组件路径一般不会命中，属防御性过滤。⚠️ 样式 glob 用 `style/(index|css)`，要求样式入口严格命名为 `index`/`css`，与 `packages/*/style/` 约定一致。
- **潜在问题**：`buildModulesStyles` 未传 `external`，样式模块若引用外部包可能打进样式包；但样式入口通常只 re-export CSS 引用，体积小。另两路 `execCommand` 并行写不同 `dir`（`es`/`lib` 顶层 vs `es/components`、`lib/components`），目录不冲突。
- **结论**：按需模块构建实现正确、结构清晰；仅样式外部化可优化，整体无需修改。

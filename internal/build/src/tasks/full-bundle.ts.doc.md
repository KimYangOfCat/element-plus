# `internal/build/src/tasks/full-bundle.ts` 源码分析报告

## 一、功能逻辑
本文件负责 **整包（full bundle）构建**：将 `packages/element-plus/index.ts` 及其 Locale 语言包分别打包为 UMD + ESM 的「压缩」与「非压缩」双版本，输出到 `dist/element-plus/dist/`（主库）与 `dist/element-plus/dist/locale/`（各语言）。对外暴露 `buildFullBundle()` 供 `buildfile.ts` 调用。

- **上下游**：被 `buildfile.ts` 的 `execCommand(buildFullBundle)` 调用；依赖 `ElementPlusAlias`/`SupplyValidator` 插件、`formatBundleFilename`/`generateExternal`/`writeBundles` 工具、`build-constants` 的包信息、`build-utils` 的路径与 manifest。
- **设计模式**：任务函数 + Rolldown bundle 构建器；`minify` 双路并行（压缩/非压缩）。

## 二、技术架构与实现设计
- `banner = /*! Element Plus vX */`，取自 `getPackageManifest(epPackage).version`。
- `buildFullEntry(minify)`：插件 = `ElementPlusAlias()` + `vue()` + `vueJsx()` + `replacePlugin({'process.env.NODE_ENV':'"production"'})` + `SupplyValidator()`；`rolldown({ input: epRoot/index.ts, external: generateExternal({full:true}), treeshake:true })`；`writeBundles` 输出两份：UMD（`format:'umd'`、`exports:'named'`、`name:PKG_CAMELCASE_NAME`、`globals:{vue:'Vue'}`、`sourcemap/minify` 随 `minify`）与 ESM（`format:'esm'`、`sourcemap/minify` 随 `minify`），文件名由 `formatBundleFilename('index.full', minify, ext)` 生成。
- `buildFullLocale(minify)`：`glob('**/*.ts', cwd: localeRoot/lang)`，对每个语言文件 `rolldown({ input: file })` 后输出 UMD（`exports:'default'`、`name:'ElementPlusLocale'+UpperFirst(CamelCase(filename))`）与 ESM。注意 Locale 条目 `external` 默认不传（依赖全局 vue？此处 external 未显式设置，依赖 bundle 默认）。
- `buildFull(minify)`：返回 `async () => Promise.all([buildFullEntry(minify), buildFullLocale(minify)])`。
- `buildFullBundle()`：`Promise.all([ execCommand(buildFull(true),'buildFullMinified'), execCommand(buildFull(false),'buildFull') ])`，即压缩与非压缩并行。

## 三、逻辑严密性评估
- **正确性**：主库 UMD 注册为 `ElementPlus` 全局、依赖全局 `Vue`（`globals`）——典型的全量 UMD 用法；`process.env.NODE_ENV` 在构建期被替换为 `"production"`，保证产物无 dev 分支。`buildFullBundle` 并行跑压缩/非压缩两路，效率高且互不冲突（输出文件名不同）。
- **边界**：⚠️ `buildFullLocale` 未传入 `external`，对 `vue` 等依赖可能打进每个语言包（重复体积）；若期望外部化需补 `external`。当前语言包较小，影响有限，但属可优化点。⚠️ Locale UMD 的 `name` 用 `PKG_CAMELCASE_LOCAL_NAME + UpperFirst(CamelCase(filename))`，与消费端 `element-plus` 注册 Locale 的全局名需一致，依赖命名约定。
- **潜在问题**：`buildFullEntry` 将 `vue()`/`vueJsx()` 强转 `as Plugin`，因 Rolldown 插件类型与 Vite 插件类型不完全兼容，属类型桥接，运行时正常。`replacePlugin` 仅替换 `process.env.NODE_ENV` 一处，若代码用 `import.meta.env` 等则不会被处理（但全量包走 Rolldown 直打，确用 `process.env`）。
- **结论**：整包构建实现正确、覆盖压缩/非压缩与多语言，仅 Locale 外部化可优化；无需修改。

# `internal/build/src/tasks/types-definitions.ts` 源码分析报告

## 一、功能逻辑
本文件负责 **类型声明（.d.ts）生成**：用 Rolldown + `rolldown-plugin-dts` 将 `packages/*` 的 TS/Vue 源码打包成保留目录结构的类型声明，输出到 `dist/types`，供后续 `buildfile.ts` 的 `copyTypesDefinitions` 分发到 `es`/`lib`。对外暴露 `generateTypesDefinitions()`。

- **上下游**：被 `buildfile.ts` 的 `execCommand(generateTypesDefinitions)` 调用；依赖 `build-utils` 路径/`getPackageDependencies`、`build-info` 的 `target`、`rolldown-plugin-dts` 的 `dts`。
- **设计模式**：任务函数 + Rolldown `build()` + DTS 插件（emitDtsOnly）。

## 二、技术架构与实现设计
- `tsconfig = projRoot/tsconfig.web.json`：类型工程配置。
- `epDeps = getPackageDependencies(epPackage)`：取主包 `dependencies`/`peerDependencies` 键名，扁平为 `pkgExternal`。
- `external = [/^@floating-ui/, /^@vue/, /^vue/, /^csstype/, ...pkgExternal]`：正则 + 包名列表，外部化这些依赖，避免把第三方类型打进产物。
- `generateTypesDefinitions()`：`glob(['**/*.{ts,tsx,vue}', '!**/style/*.ts'], cwd: pkgRoot, absolute)` 经 `excludeFiles` 过滤作 `input`；`BuildOptions`：`external`、`tsconfig`、`transform:{ target }`（es2018）、`plugins: dts({ parallel:true, tsconfig, eager:true, vue:true, emitDtsOnly:true, compilerOptions:{ emitDeclarationOnly:true, declaration:true } })`、`output:{ preserveModules:true, preserveModulesRoot: epRoot, dir: buildOutput/types }`；返回 `build(options)`。

## 三、逻辑严密性评估
- **正确性**：`dts` 插件 `emitDtsOnly:true` 仅产出声明、不产出 JS，配合 `preserveModules` 维持与源码一致的类型目录结构，输出到 `dist/types` 作为临时集合区，再由 `buildfile` 拷贝分发——流程闭环正确。`external` 覆盖 `@vue`/`vue`/`@floating-ui`/`csstype` 及主包依赖，避免第三方类型被内联。
- **边界**：⚠️ `glob` 排除 `!**/style/*.ts` 但 `modules.ts` 的样式入口是 `style/index.ts`/`style/css.ts`——此处 `style/*.ts` 会排除 `style/index.ts`，但 `style/css.ts` 同样被排除；而 `modules.ts` 处理的是 `style/(index|css).{js,ts,vue}`，两套 glob 的排除/包含需保持一致：类型侧不生成 style 的 d.ts（样式入口的类型意义有限），由模块侧打包 JS 时附带。属合理分工，但两侧入口命名约定强耦合。
- **潜在问题**：`transform.target = 'es2018'` 作用于类型降级，需与 `tsconfig.web.json` 的 `target` 协调；`external` 用 `...pkgExternal`（字符串数组展开进正则数组），正则项与字符串项混用，Rolldown external 支持字符串/正则混合，正确。`eager:true` 会一次性加载全部，内存占用较高但对 CI 可接受。
- **结论**：类型生成实现正确、与上下游衔接良好；命名约定强耦合但属有意设计，无需修改。

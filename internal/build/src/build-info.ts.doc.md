# `internal/build/src/build-info.ts` 源码分析报告

## 一、功能逻辑
本文件定义 Element Plus 构建的 **模块格式配置中心（build matrix）**：声明要输出的目标模块（`esm`/`cjs`）、各自对应的 Rolldown `ModuleFormat`、文件扩展名、输出目录与 bundle 路径，并导出编译目标 `target`。供全量打包、模块打包、类型定义等任务统一读取，保证多格式产物一致。

- **上下游**：被 `tasks/modules.ts`（`buildConfigEntries`）、`tasks/full-bundle.ts`、`tasks/types-definitions.ts`（`target`）、`tasks/helper.ts` 引用。
- **设计模式**：构建矩阵配置（配置即数据）+ 类型驱动。

## 二、技术架构与实现设计
- `modules = ['esm', 'cjs'] as const`：字面量元组，派生类型 `Module`。
- `BuildInfo` 接口：含 `module`(`'ESNext'|'CommonJS'`)、`format`(`ModuleFormat`)、`ext`(`'mjs'|'cjs'|'js'`)、`output{name,path}`、`bundle{path}`。
- `buildConfig: Record<Module, BuildInfo>`：
  - `esm`：`format:'esm'`、`ext:'mjs'`、`output.name:'es'`、`output.path: epOutput/es`、`bundle.path:'element-plus/es'`。
  - `cjs`：`format:'cjs'`、`ext:'js'`、`output.name:'lib'`、`output.path: epOutput/lib`、`bundle.path:'element-plus/lib'`。
- `buildConfigEntries = Object.entries(buildConfig) as BuildConfigEntries`：把 Record 转成 `[Module, BuildInfo][]` 便于 `map` 生成多份 `OutputOptions`。
- 导出类型 `BuildConfig`/`BuildConfigEntries`，以及 `target = 'es2018'`（编译下界）。

## 三、逻辑严密性评估
- **正确性**：双格式配置自洽；`esm` 用 `.mjs`、`cjs` 用 `.js` 与 `format` 匹配；`output.path` 基于 `epOutput`（`dist/element-plus`）正确。
- **边界**：⚠️ `BuildInfo.ext` 类型含 `'mjs'|'cjs'|'js'`，但 `cjs` 实际取 `'js'`（而非 `'cjs'`）；`full-bundle` 任务里 `formatBundleFilename` 用的 `ext` 是调用方传入的 `'js'`/`'mjs'`，与这里的 `ext` 字段是两套命名，易混但各自自洽。当前无缺陷，仅命名需注意。
- **潜在问题**：`target='es2018'` 作为 `transform.target` 与 `dts` 生成的 tsconfig `target` 是分开的，本常量仅用于 `types-definitions` 的 `transform.target`；若需与 `tsconfig.web.json` 的 target 对齐需人工维护一致性。
- **结论**：配置正确、类型安全，是构建矩阵的核心，无需修改。

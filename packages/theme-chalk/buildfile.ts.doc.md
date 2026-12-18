# `packages/theme-chalk/buildfile.ts` 源码分析报告

## 一、功能逻辑
`buildfile.ts` 是 **主题样式（theme-chalk）构建脚本**：把 `src/*.scss` 用 `sass-embedded` 编译为 CSS，经 `lightningcss` 压缩（按指定浏览器 target），输出到 `dist/`（文件名 `index/base/display` 不加 `el-` 前缀，其余加 `el-` 前缀）；同时构建暗色 `css-vars.css`，并把源文件与产物复制到 `epOutput/theme-chalk`（发包目录）。

- **上下游**：依赖 `@element-plus/build-utils`（`epOutput`/`execCommand`）、`sass-embedded`、`lightningcss`、`tinyglobby`、`lodash-unified`（`chunk`）、`consola`；产出 `dist/` 与发包 `theme-chalk` 目录。
- **设计模式**：并行分块编译 + 压缩 + 复制。

## 二、技术架构与实现
- `compress(filename, css)`：用 `lightningcss.transform` 压缩，targets 指定 chrome85/firefox79/safari14/edge85。
- `processfiles(scssFiles)`：建 `dist`，逐文件 `compileAsync` → `compress` → 按 `noElPrefixFile` 正则决定前缀 → 写 `dist/${outputName}.css`，日志打印体积变化。
- `buildThemeChalk()`：`glob('src/*.scss')` → `chunk` 分 5 块并行编译。
- `buildDarkCssVars()`：单独编译 `src/dark/css-vars.scss` → `dist/dark/css-vars.css`。
- `copyThemeChalkSource()` / `copyThemeChalkBundle()`：把 `src/**` 与 `dist/**` 复制到 `epOutput/theme-chalk`。
- `buildTheme`：`execCommand(copyThemeChalkSource)` → 并行 `buildThemeChalk`+`buildDarkCssVars` → `copyThemeChalkBundle`。

## 三、逻辑评估
- **正确性**：分块并行、前缀规则、暗色独立处理、源/产物复制流程正确。
- **边界**：`noElPrefixFile = /(index|base|display)/` 控制基础样式不加强前缀；`chunk` 均分并行提升速度。
- **性能**：`lightningcss` 压缩 + 5 路并行，构建高效。
- **结论**：实现正确、是主题构建的核心脚本，无需修改。

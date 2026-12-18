# `internal/build/src/tasks/helper.ts` 源码分析报告

## 一、功能逻辑
本文件生成 **组件元信息（web-types / 文档属性表 / 组件名映射）**：调用 `components-helper` 的 `main()`，扫描 `docs/en-US/component/*.md` 的 API 表格，结合源码类型，输出供 IDE 自动补全与文档站点使用的 JSON（含 `tags`、`attributes`、`web-types` 等），输出到 `epOutput`。

- **上下游**：被 `buildfile.ts` 的 `buildHelper()`（同步）调用；依赖 `components-helper`、`build-utils` 路径/manifest、`build-info` 未直接用、`build-constants` 未直接用。
- **设计模式**：外部文档生成库（components-helper）的适配层 + 大量正则重写回调。

## 二、技术架构与实现设计
围绕 `main()` 的回调钩子：
- `typeMap = { vue: ['Component','VNode','CSSProperties','StyleValue'] }`：用于 `findModule` 判断某类型是否属于 `vue` 模块。
- `removeTag(str)`：删 `^\(...\)` 标注（如 `^(deprecated)`）。
- `reComponentName(title)`：`el-` + `hyphenate(removeTag(title))` 并 `-` 化空格。
- `reDocUrl(fileName, header)`：拼 `https://element-plus.org/en-US/component/${fileName}.html#${header}`。
- `reWebTypesSource(title)`：由 title 生成 `ElXxx` symbol。
- `reAttribute(value, key)`：按 key（`Name`/`Type`/`Accepted Values`/`Subtags` 等）做各类正则清洗与重写（v-model 映射、类型重写、`del` 删除等）。
- `reWebTypesType(type)`：用 `isCommonType`/`isUnionType`/`getTypeSymbol` 判断，公共/数字/联合/无 symbol 时原样返回，否则返回 `{ name, source:{ symbol, module } }`，`module` 由 `findModule` 给出（如 `vue`）。
- `rewriteType`/`transformEnum`/`transformFunction`：解析文档中 `<ExternalType ...>`/`<Enum :values=...>`/`<Function :params=... :returns=...>` 等特殊标记，转换为 web-types 类型串。
- `buildHelper()`：`getPackageManifest(epPackage)` 取 `name`/`version`；`TAG_VERSION` 环境变量（带 `v` 前缀时去前缀）覆盖版本；`entry` 用 glob 排除 `datetime-picker|message-box|message`；调用 `main({ ..., props:'Attributes', propsOptions:'Accepted Values', tableRegExp })`。

## 三、逻辑严密性评估
- **正确性**：钩子逻辑针对 Element Plus 文档约定（markdown API 表格、`^(...)` 标注、`<Enum>`/`<Function>` 标记、v-model 列）做了细致正则处理，能覆盖绝大多数组件。`tableRegExp` 正确匹配 `Attributes/Events/Slots/Directives` 各表。
- **边界**：⚠️ `entry` 排除 `datetime-picker|message-box|message` 三个目录（这些组件文档结构特殊，单独处理），需与文档实际命名保持一致。`TAG_VERSION` 从 CI tag 注入版本，逻辑正确。
- **潜在问题**：大量正则（如 `reAttribute` 的 Type 分支里用 `=_0!` 临时占位再还原 `|`）逻辑复杂、可读性低，但属文档生成域的固有复杂性；若文档表格格式微调，相应正则需维护。⚠️ `reWebTypesType` 中 `findModule` 仅匹配 `typeMap.vue`，其它模块的类型默认不标 `source.module`（即视为本地/全局），需与 web-types 消费端约定一致。
- **结论**：实现正确、覆盖面广，是 IDE 元数据生成的关键适配层；逻辑严密性良好，仅需随文档约定维护正则。

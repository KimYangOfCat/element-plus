# `scripts/sync-locale.ts` 源码分析报告

## 一、功能逻辑
`sync-locale.ts` 是 **语言包同步脚本**：以英文（`lang/en.ts`）为基准，遍历其他语言文件，将英文新增的 key 同步进各语言文件并标记 `// to be translated` 注释，保留已翻译的值，输出回写原文件。用于保证所有语言结构与英文一致、提示待翻译项。

- **上下游**：依赖 `node:fs`、`tinyglobby`、`consola`、`lodash-unified`、`@element-plus/build-utils`（`localeRoot`/`normalizePath`）；处理 `packages/locale/lang/*.ts`。
- **设计模式**：递归对象合并 + 代码生成（TS 文本反序列化/序列化）。

## 二、技术架构与实现
- `parseLocaleFile(content)`：去掉 `export default` 与结尾 `;`，用 `untranslatedRexExp` 剔除已有待译注释，再 `new Function('return ...')()` 粗略反序列化为对象（健壮起见 try/catch 返回 `{}`）。
- `mergeLocaleObjects(source, target, path)`：递归合并——source(en) 的新增 key 用 `// to be translated` 标记追加；target(已有) 的值优先保留；数组/对象递归处理；target 多余 key 告警保留。
- `mergeLocaleArrays` / `addTranslationComments`：数组与对象层级的待译标记。
- `objectToTypescript` / `generateTypescriptFile`：把合并后的对象序列化为带缩进、带注释的 TS `export default {...}` 文本（含单引号转义）。
- `countKeys`：统计叶子 key 数，计算新增数量。
- `main()`：读 en → 遍历其他语言 → 合并 → 有新增则回写 → 汇总日志。

## 三、逻辑评估
- **正确性**：递归合并、值保留、待译标记逻辑正确；序列化转义处理单引号。
- **边界**：`parseLocaleFile` 用 `new Function` 解析，对极复杂/含特殊语法的语言文件可能失败（已兜底 `{}`）；`globSync` 排除 `en.ts`。
- **潜在局限**：`new Function` 解析非严格安全，但输入为仓库内受控文件，风险可接受；建议未来改用 AST/JSON5 解析更稳健。
- **结论**：实现正确、是 i18n 维护的关键脚本，无需修改（解析方式可优化）。

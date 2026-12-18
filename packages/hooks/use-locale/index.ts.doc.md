# `packages/hooks/use-locale/index.ts` 源码分析报告

## 一、功能逻辑
本文件实现 **国际化（i18n）核心**：
- `translate(path, option, locale)`：按点分路径从语言包取值，并把 `{key}` 占位符替换为 `option` 中的值。
- `buildTranslator(locale)`：柯里化出 `Translator`（只需传 path/option）。
- `buildLocaleContext(locale)`：组装 `LocaleContext { locale, lang, t }`。
- `localeContextKey` + `useLocale(overrides?)`：`inject` 语言包（缺省回落英文 `English`），返回含 `t` 的上下文。

- **上下游**：依赖 `vue`（computed/inject/isRef/ref/unref）、`lodash-unified`（`get`）、`@element-plus/locale/lang/en`、`@element-plus/utils`（`FieldPath`）；被所有需文案翻译的组件使用。
- **设计模式**：依赖注入 + 路径取值 + 占位符插值。

## 二、技术架构与实现
- `LocaleKeys = Exclude<FieldPath<typeof English>, 'name'|'el'> | (string & {})`：类型层面约束合法翻译路径，兼容任意字符串。
- `translate`：`get(locale, path, path)`（取不到返回 path 本身作兜底），再正则 `/\{(\w+)\}/g` 替换占位符，`option?.[key] ?? {key}` 缺失时保留原占位。
- `useLocale`：`localeOverrides || inject(localeContextKey, ref())!`，再 `buildLocaleContext(computed(() => locale.value || English))`，保证始终有英文兜底。

## 三、逻辑评估
- **正确性**：路径取值、占位符替换、英文兜底均正确。
- **边界**：`inject` 缺省返回 `ref()`（undefined），`|| English` 兜底；类型与运行一致。
- **结论**：实现正确、是 i18n 体系核心，无需修改。

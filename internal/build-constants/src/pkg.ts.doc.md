# `internal/build-constants/src/pkg.ts` 源码分析报告

## 一、功能逻辑
本文件集中定义 Element Plus 的 **包级字符串常量**，为构建链与产物元数据提供统一、可复用的命名来源（包名、前缀、全称、Locale 命名空间、品牌名）。

- **上下游**：被 `build`（如 full-bundle 的 banner、`build-info` 的 bundle 路径）、`build-utils`、`metadata` 引用。
- **设计模式**：常量配置中心（constant definition），避免魔法字符串散落。

## 二、技术架构与实现设计
导出 5 个常量：
- `PKG_PREFIX = '@element-plus'`：npm scope / 内部包前缀。
- `PKG_NAME = 'element-plus'`：发布包名。
- `PKG_CAMELCASE_NAME = 'ElementPlus'`：UMD 全局变量名（如 `window.ElementPlus`）。
- `PKG_CAMELCASE_LOCAL_NAME = 'ElementPlusLocale'`：Locale UMD 命名空间前缀。
- `PKG_BRAND_NAME = 'Element Plus'`：展示用品牌名（用于 banner 注释）。

全部为字面量 `const`，编译期常量，无运行时计算。

## 三、逻辑严密性评估
- **正确性**：常量值与实际发包元数据（`package.json` 的 `name`、`element-plus`、UMD 注册名）一致，是构建一致性的关键锚点。
- **边界**：若仓库拆分/改名需同步修改此处，否则 banner 与 UMD 名会错位；属配置约束，非逻辑缺陷。
- **潜在问题**：无类型或运行时校验保证与 `package.json` 同步，依赖人工维护一致性。
- **结论**：正确、稳定的常量来源，无需修改。

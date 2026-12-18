# `internal/build/src/plugins/supply-validator.ts` 源码分析报告

## 一、功能逻辑
本文件实现 **Rolldown 插件 `SupplyValidator`**，用于在构建 Vue 组件时“补全” props 校验类型：Element Plus 许多组件的 `<script setup lang="ts">` 用 `defineProps<XxxProps>()` 声明 props，但模板/运行时需要显式 `props: XxxProps`（来自动态导入的类型对象）。该插件通过 AST 分析 `.vue` 文件的编译后脚本，注入对应的 `import` 并把 `props` 属性重写为具名 props 对象，使组件具备运行时 props 校验。

- **上下游**：被 `tasks/full-bundle.ts`、`tasks/modules.ts` 的 `plugins` 引用（作用于 `.vue` type=script 模块）。
- **设计模式**：基于 `oxc-parser` AST visitor + `magic-string` 代码重写的 Rolldown transform 插件。

## 二、技术架构与实现设计
- `extractPropsIndexesAndMergeProp(file, code)`：用 `parseSync` 解析，`Visitor` 收集 `props` 属性的 `[start,end]`（只取第一个，`propsIndexes`）以及 `mergeDefaults` 的导入声明 `[start,end+1]`（`mergePropsIndexes`）。
- `extractImportPropsStatements(file, code, name)`：解析 `{ lang:'ts' }`，找到导入名为 `name`（如 `ElButtonProps`）的 `ImportDeclaration`，返回其 `source.value`（导入路径）。
- `SupplyValidator()` 插件：
  - `transform.filter.id`：`include: /\.vue.*type=script/`、`exclude: /input-otp\.vue/`（该组件特殊处理，跳过）。
  - `handler(code, id)`：取 `vueFilePath = id.slice(0, id.indexOf('?'))`，读原始 `.vue` 源码 `fs.readFileSync`；正则提取 `defineProps<(\w+)(?:<\w+>)?>` 的 props 类型名 `propsType`。
  - 若 `propsType` 缺失或 `propsIndexes.length !== 2` 或无法切出 `<script lang="ts" setup>` 内容则提前 `return`（不修改）。
  - `propsName = 首字母小写(propsType)`，查 `reMapPropsName`（如 `elTooltipContentProps→useTooltipContentProps`、`cascaderComponentProps→cascaderProps`）做 name 重映射。
  - 查 `reMapImportFile`（如 `./types→./virtual-tree`）做导入路径重映射。
  - 用 `MagicString`：若有 `mergeDefaults` 导入则 `remove` 它；`prepend` 注入 `import { propsName } from 'importFilePath'`；`overwrite(propsIndexes, 'props: propsName')`。
  - 返回 `{ code: s.toString(), map: s.generateMap({ hires:true }) }`。

## 三、逻辑严密性评估
- **正确性**：核心思路可行——用 AST 定位 `props` 属性与 `mergeDefaults` 导入、用正则+按分隔符切出 `<script setup>` 内容、用 `magic-string` 精确重写，并生成 sourcemap。对“props 类型名 ↔ props 对象名”不一致的组件走 `reMapPropsName` 专门处理，覆盖已知特例。
- **边界**：⚠️ 多处脆弱点：1) `fs.readFileSync(vueFilePath)` 同步读取原始文件，要求 `id` 能还原出真实路径（`.vue?...` → 真实 `.vue`），在 Vite/Rolldown 的 Vue 插件下通常成立；但若虚拟模块或 query 变化会失败。2) `propsType[0].toLowerCase() + propsType.slice(1)` 假设 props 对象名 = 类型名首字母小写，对绝大多数 `ElXxxProps` 成立，特例靠 `reMapPropsName` 兜底。3) `mergePropsIndexes` 用 `specifier.end + 1`（含尾随换行），`remove` 区间可能多删/少删一个字符，依赖具体格式。4) `propsIndexes.length !== 2` 才退出——若组件有多个 `props`（理论上 `defineProps` 只一个），只处理第一个，符合预期。
- **潜在问题**：该插件强耦合源码文本格式（正则 `<script lang="ts" setup...>`、顺序依赖 `mergeDefaults` 在 `props` 之前等），源码风格大改会导致静默不注入（提前 `return`），从而失去运行时 props 校验——属潜在风险但当前组件库风格稳定。另 `input-otp.vue` 被整体 `exclude`，说明该组件 props 结构特殊，需人工保证其校验已通过其他途径提供。
- **结论**：实现巧妙且覆盖已知特例，但文本/AST 混合方式较脆弱，建议在组件库规范内谨慎维护；功能上正确，无需立即修改。

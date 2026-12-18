# `<col>` 组件源码分析报告

## 一、功能逻辑

`ElCol` 是**栅格系统的列组件**（Layout 栅格），与 `ElRow` 配合使用，通过 24 等分栅格实现响应式布局。它把传入的 `span/offset/pull/push` 以及断点响应式对象 `xs/sm/md/lg/xl` 转换为对应的 CSS 类名，并消费父级 `ElRow` 提供的 `gutter`（栅格间距）以计算自身左右内边距。

- **对外 API**（`ColProps`）：`tag`(默认 `div`)、`span`(默认 24)、`offset`/`pull`/`push`(默认 0)、`xs/sm/md/lg/xl`(`ColSize`：`number | {span,offset,pull,push}`)，用于 `<768 / ≥768 / ≥992 / ≥1200 / ≥1920px` 断点。
- **上下游调用关系**：
  - 依赖 `rowContextKey`（来自 `@element-plus/components/row`）：通过 `inject` 读取父 `ElRow` 的 `gutter`（响应式 ref，默认 `computed(() => 0)`）。
  - 依赖 `useNamespace`（`@element-plus/hooks`）：生成 `el-col` 类名。
  - 依赖 `@element-plus/utils`（`isNumber`/`isObject`/`buildProps`/`definePropType`/`mutable`）。
  - 被 `ElRow` 作为默认插槽子项使用；用户一般在 `<el-row>` 内书写多个 `<el-col>`。

## 二、技术架构与实现设计

### 1. `index.ts`（安装入口）
`withInstall(Col)` 注册为全局组件 `ElCol`，并 `export * from './src/col'` 导出类型与 props。

### 2. `col.ts`（类型与 props 定义）
- `ColSize` / `ColSizeObject`：断点值可为数字或对象（含 `span/offset/pull/push`）。
- `ColProps`：TS 接口形式的首选 props（3.0 起使用）。
- `colProps`（`buildProps`）：运行时 props，**标注 `@deprecated`**，各字段含默认值（`span:24`，其余 `0`，断点默认 `mutable({})`）。`mutable` 用于让 TS 接受空对象字面量作为可变默认值。

### 3. `col.vue`（核心组件）
- 模板：`<component :is="tag" :class="colKls" :style="style">` + 默认插槽。
- `style`（computed）：仅当 `gutter > 0` 时设置 `paddingLeft/paddingRight = gutter/2`（左右各半，使相邻列间距为 gutter）；否则返回空对象。
- `colKls`（computed）：
  - 基础属性 `pos = ['span','offset','pull','push']`：若为数字，`span` 直接生成 `el-col-{n}`；其余仅当 `>0` 时生成 `el-col-{prop}-{n}`（避免无意义 `0` 类）。
  - 响应式 `sizes = ['xs','sm','md','lg','xl']`：数字 → `el-col-{size}-{n}`；对象 → 遍历其键，`span` 生成 `el-col-{size}-{v}`，其余生成 `el-col-{size}-{prop}-{v}`。
  - 若 `gutter > 0`，附加 `is-guttered` 修饰类。
  - 返回 `[ns.b(), classes]`（`ns.b()` 为 `el-col` 基础类 + 状态/断点类数组）。

### 4. 样式层（`col/style`）
引入 `base/style` 与主题 `col.scss` / `el-col.css`。

## 三、逻辑严密性评估

- **正确性**：类名映射忠实于 24 栅格体系；`gutter` 通过左右 `padding` 各半的常规做法实现，与 `ElRow` 的负 margin 配合形成规范栅格间距；响应式对象遍历正确区分 `span` 与非 `span` 键。
- **边界处理**：
  - `inject(rowContextKey, { gutter: computed(() => 0) })` 提供了安全的默认值，即使 `ElCol` 不在 `ElRow` 内使用也不会报错（只是无 gutter 效果）。
  - `offset/pull/push` 仅在 `>0` 时生成类，避免冗余 `0` 类；`span` 即使为 0 也生成 `el-col-0`（CSS 中 `el-col-0 { display:none }`），是有意行为。
- **潜在问题**：
  - `span` 为 0 时仍生成 `el-col-0` 类（隐藏列），这是预期特性，但易与"未设置"混淆；使用对象断点 `{ span: 0 }` 同样生效。
  - 当 `ElCol` 脱离 `ElRow` 使用时虽不报错，但 `gutter` 语义失效，属合理使用限制。
  - `colKls` 中 `ns.b(\`${props[prop]}\`)` 当 `props[prop]` 为非整数（如用户误传字符串）时，`isNumber` 已拦截，安全。
- **结论**：实现简洁、正确，依赖注入默认值处理稳健，无需修改。

## 附：分析文件清单

- `packages/components/col/index.ts`
- `packages/components/col/src/col.ts`
- `packages/components/col/src/col.vue`
- `packages/components/col/style/index.ts`
- `packages/components/col/style/css.ts`
- （间接依赖：`@element-plus/components/row` 的 `rowContextKey`）

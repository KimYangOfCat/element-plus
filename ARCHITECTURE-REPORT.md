# Element Plus 技术架构与系统设计报告

> **扫描对象**：`element-plus` 仓库（分支 `dev`，HEAD `d951b0c`，2026-10-24）
> **报告日期**：2026-10-30
> **报告口径**：对仓库源码、配置、脚本、CI 工作流、文档源文件做静态扫描与抽样精读；当前工作区未安装依赖（无 `node_modules`），因此未执行构建、测试与类型检查，报告中的规模数据来自文件级统计，运行行为结论来自源码阅读。
> **结论先行**：Element Plus 是一个「单发布包 + 多源码包 + 自研构建工具链」的 Vue 3 组件库。它的架构重心不在运行时框架，而在**组件契约统一化**、**构建期产物治理**与**文档/元数据/类型三者的同源化**。

---

## 0. 摘要

### 0.1 一句话定位

面向中后台场景的 Vue 3 通用 UI 组件库，提供「全量插件安装 / ESM 按需导入 / UMD CDN / 单组件深引用」四种消费形态，并附带一套覆盖 83 个组件页面的多语言文档站。

### 0.2 关键规模指标

| 指标 | 数值 | 说明 |
|---|---:|---|
| 工作区包 | 9 + 5 | `packages/*` 9 个，`internal/*` 5 个工具包 |
| 组件目录（含 `src`） | 91 | 含内部基础设施组件 |
| 对外注册组件 | 136 | [component.ts](packages/element-plus/component.ts) 数组长度，含子组件 |
| 组件导出入口 | 87 | [components/index.ts](packages/components/index.ts) |
| 组合式 hooks | 33 | [hooks/index.ts](packages/hooks/index.ts) 导出 |
| 自定义指令 | 4 | click-outside / mousewheel / repeat-click / trap-focus |
| 插件式能力 | 6 | Message / MessageBox / Notification / Loading / InfiniteScroll / PopoverDirective |
| 语言包 | 68 | [locale/index.ts](packages/locale/index.ts) |
| 源码规模 | 1,116 文件 / 102,740 行 | `ts/tsx/vue`，排除测试与产物 |
| 测试规模 | 164 文件 / 68,160 行 | 测试/源码行数比约 0.66 |
| 组件测试覆盖 | 88 / 91 目录 | 仅 3 个目录无 `__tests__` |
| 样式规模 | 146 文件 / 18,517 行 | `theme-chalk/src` |
| 文档规模 | 83 页 / 14,686 行 | `docs/en-US` |
| 文档示例 | 604 个 `.vue` / 31,041 行 | `docs/examples` |
| SSR 用例 | 62 | `ssr-testing/cases` |
| CI 工作流 | 26 | `.github/workflows` |

### 0.3 五条核心结论

1. **「逻辑单包、物理多入口」是整套架构的支点。** 源码是 9 个 workspace 包，发布物却只有一个 `element-plus`；按需加载依靠 `preserveModules` 的文件级产物 + `exports` 映射 + `sideEffects` 白名单，而不是拆成几十个 npm 包。
2. **组件契约被高度模板化。** `buildProps` + `definePropType` + `interface XxxProps` + `withInstall` + `instance.ts` + `useXxx` 构成六段式范式，136 个注册组件、171 处 `buildProps`、130 处 `defineOptions` 说明这一范式已被严格执行。
3. **构建系统是自研的，且承担了大量「运行时本不该承担」的工作。** namespace、CSS 变量、`NODE_ENV` 替换、d.ts、web-types/attributes/tags、props 运行时校验修复，全部前置到构建期。
4. **没有全局状态库，只有依赖注入 + 局部 store。** ConfigProvider 通过 `InjectionKey` 下发 locale/namespace/zIndex/size；Table 自带命令式 store；Select/Form/Tree 用 context 注入通信。
5. **工程质量投入很重，但测试结构偏「单元 + SSR 冒烟」，缺少视觉回归与端到端。** 26 个 workflow、68k 行测试，却没有 Playwright/Cypress 一类的浏览器级断言。

---

## 1. 项目定位与技术边界

### 1.1 产品定位

- 面向 Vue 3 的通用组件库，覆盖中后台常见的表单、表格、选择器、弹层、导航、反馈场景。
- 桌面优先（`browserslist: > 1%, not ie 11, not op_mini all`），构建目标 `es2018`（[build-info.ts](internal/build/src/build-info.ts#L59)）。
- 双语文档体系以英文为源（`docs/en-US`），中文/西语由 Crowdin 在发布流水线中拉取。

### 1.2 四种交付形态

| 形态 | 入口 | 场景 |
|---|---|---|
| 全量插件 | `app.use(ElementPlus)` | 快速接入、内部系统 |
| ESM 按需 | `import { ElButton } from 'element-plus'` + tree-shaking | 现代构建工具 |
| 单组件深引用 | `element-plus/es/components/button/index.mjs` | 极致体积控制 |
| UMD / CDN | `dist/index.full.min.js`，全局 `ElementPlus` | 无构建环境、原型 |

样式的消费同样有两条路径：`element-plus/dist/index.css`（全量）与 `element-plus/es/components/button/style/css`（按需预编译）或 `.../style/index`（Sass 源码）。

### 1.3 技术边界与约束

- **仅 Vue 3**：`peerDependencies.vue: ^3.3.7`（[package.json](packages/element-plus/package.json#L91-L93)），内部大量使用 `script setup`、`defineOptions`、`defineExpose`。
- **运行时无 Node 依赖**：所有包在浏览器执行；Node 只用于构建、测试、文档。
- **SSR 可用但需配合**：`isClient` 守卫 93 处；z-index 在 SSR 下要求显式 provide，否则运行时会给出告警（[use-z-index](packages/hooks/use-z-index/index.ts#L49-L55)）。
- **RTL 非全局能力**：仅 Drawer 的 `direction`、RovingFocusGroup 的 `dir`、Scrollbar 的 RTL 偏移、Mention 的键盘方向做了适配，没有整套 logical-properties 方案。
- **主题定制分两层**：CSS 变量层（运行时换肤）与 SCSS 变量层（编译期换肤），后者要求使用 Sass。

---

## 2. 仓库结构与包拓扑

### 2.1 目录地图

```
element-plus/
├── packages/
│   ├── components/          91 个组件目录（每个含 src/、__tests__/、style/）
│   ├── element-plus/        发布入口：index.ts、defaults.ts、component.ts、plugin.ts
│   ├── hooks/               33 个组合式能力
│   ├── utils/               dom / vue / props / typescript 工具
│   ├── directives/          4 个指令
│   ├── constants/           size / event / key / date / aria 常量
│   ├── locale/              68 个语言包 + 类型
│   ├── theme-chalk/         SCSS 源 + 编译脚本
│   └── test-utils/          测试辅助（mount/scroll/event/style）
├── internal/
│   ├── build/               rolldown 构建编排（tasks/plugins/utils）
│   ├── build-utils/         路径、包读取、日志、execCommand
│   ├── build-constants/     包名、仓库常量
│   ├── metadata/            贡献者数据生成（Octokit）
│   └── eslint-config/       可发布的 ESLint flat config
├── docs/                    VitePress 文档站 + 604 个示例
├── play/                    本地调试场（Vite 8）
├── ssr-testing/             Puppeteer SSR 用例
├── scripts/                 版本、语言同步、发布辅助脚本
├── patches/                 async-validator 补丁
└── typings/                 Volar 全局组件声明、样式声明
```

### 2.2 工作区包清单

| 包名 | 版本 | 职责 | 依赖数 | peer |
|---|---|---|---:|---:|
| `element-plus` | 0.0.0-dev.1 | 发布入口、聚合导出、安装器 | 15 | 1 |
| `@element-plus/components` | 0.0.5 | 全部组件实现 | 9 | 1 |
| `@element-plus/hooks` | 0.0.5 | 组合式能力 | 4 | 1 |
| `@element-plus/utils` | — | 通用工具 | 5 | 2 |
| `@element-plus/directives` | 0.0.5 | 指令 | 3 | 1 |
| `@element-plus/constants` | — | 常量 | 0 | 0 |
| `@element-plus/locale` | 0.0.5 | 国际化 | 0 | 0 |
| `@element-plus/theme-chalk` | 0.1.0 | 样式 | 0 | 0 |
| `@element-plus/test-utils` | 0.0.5 | 测试工具 | 3 | 0 |

内部工具包：`@element-plus/build`、`build-utils`、`build-constants`、`metadata`、`eslint-config`。

### 2.3 依赖拓扑

```
element-plus
   │  export * from
   ├──> @element-plus/components ──┬──> @element-plus/hooks ──> @element-plus/utils
   │                               ├──> @element-plus/directives
   │                               ├──> @element-plus/constants
   │                               └──> @element-plus/locale
   ├──> @element-plus/constants / directives / hooks
   └──> dayjs（re-export）

样式：components/*/style/* ──> @element-plus/theme-chalk/src/*.scss
构建：internal/build ──> build-utils ──> build-constants
文档：docs ──> 源码 alias（dev）/ element-plus@latest（production）
```

约束是单向的：底层包不反向依赖 `components`。但组件之间允许横向深引用（如 `button.vue` 直接 `import { ElIcon } from '@element-plus/components/icon'`），这是后文风险章节的重点。

### 2.4 「单包多入口」的实现细节

- 构建使用 `preserveModules: true`，输出保持 `packages/` 下的源码形状：`es/components/button/index.mjs`、`es/hooks/use-namespace/index.mjs`（[modules.ts](internal/build/src/tasks/modules.ts#L21-L50)）。发布物结构可从 npm 包清单交叉验证。
- 发布包 `exports` 精确映射 `.`、`./es`、`./lib`、`./es/*`、`./lib/*`，并为通配路径同时声明 `.d.ts` 与目录 `index.d.ts` 两种类型解析（[package.json](packages/element-plus/package.json#L33-L73)）。
- `sideEffects` 只保留 `dist/*`、`theme-chalk/**`、`es|lib/components/*/style/*`，确保「样式副作用保留、其余可摇树」。
- 由于同一份源码可能以 ESM/CJS 两份产物共存，`Symbol('ElSelect')` 在跨副本时会不相等，因此 Select 的注入 key 特意使用字符串形式的 `Symbol('ElSelect')` 并加注释说明（[token.ts](packages/components/select/src/token.ts#L1-L10)）。这是多入口架构的典型副作用。

---
## 3. 功能全景与业务逻辑

### 3.1 官方分类（文档侧 83 个页面）

| 分类 | 数量 | 代表组件 |
|---|---:|---|
| Overview | 1 | 组件总览 |
| Basic | 12 | Button、Icon、Layout、Container、Link、Text、Scrollbar、Space、Splitter、Typography、Border、Color |
| Configuration | 1 | Config Provider |
| Form | 25 | Input、Select、Select V2、Date Picker、Time Picker、Cascader、Upload、Form、Transfer、TreeSelect… |
| Data | 23 | Table、Table V2、Tree、Tree V2、Pagination、Calendar、Carousel、Collapse、Descriptions、Image、Progress、Skeleton、Statistic… |
| Navigation | 9 | Menu、Tabs、Breadcrumb、Dropdown、Steps、Anchor、Affix、Backtop、Page Header |
| Feedback | 10 | Dialog、Drawer、Message、MessageBox、Notification、Loading、Alert、Popconfirm、Popover、Tooltip |
| Others | 2 | Divider、Watermark |

> 分类来自文档侧边栏源文件 [component.json](docs/.vitepress/crowdin/en-US/pages/component.json)；`promotion` 字段记录组件首次发布的版本（如 Input OTP 2.14.0），由文档插件渲染成版本标签。

### 3.2 组件的通用契约

所有对外组件基本遵循同一套能力约定：

- **受控/非受控**：`v-model` / `modelValue` + `update:modelValue`，表单类组件额外支持 `change`、`input`、`blur`、`focus` 等事件。
- **尺寸与禁用**：`size`（large/default/small）与 `disabled` 可通过 ConfigProvider/Form 继承，`useSize` 负责取值优先级。
- **插槽与实例**：具名插槽（header/footer/default/prefix/suffix…）+ `defineExpose` 暴露方法；`instance.ts` 统一导出实例类型。
- **命名空间**：所有 class 由 `useNamespace` 生成，支持全局改名。
- **可访问性**：表单控件普遍透传 `aria-*`，弹层使用 `role="dialog"` / `aria-modal`，并提供 `a11y`、`keyboardNavigation` 全局开关。

### 3.3 表单域子系统（Form / FormItem）

这是组件库中「契约最复杂」的一条链路：

1. `<el-form>` 持有 `model`、`rules`、`labelWidth`、`size`、`disabled` 等配置，通过 context 下发（[form.ts](packages/components/form/src/form.ts#L43-L100)）。
2. 每个 `<el-form-item prop="x">` 挂载时向 form 注册自身，并合并「form 级 rules[x]」与「item 级 rules」。
3. 校验时**每个 FormItem 创建一个 `AsyncValidator` 实例**，只校验自己的字段，且 `firstFields: true`（[form-item.vue](packages/components/form/src/form-item.vue#L287-L302)）。
4. 校验结果写回 `validateState` / `validateMessage`，并触发 `validate` 事件；Form 汇总所有字段的 Promise，失败时收集 `invalidFields`。
5. 提供 `validate` / `validateField` / `resetFields` / `clearValidate` / `scrollToField`，并支持 `scrollToError` + `scrollIntoViewOptions` 自动滚动到首个错误项。

设计取舍：**逐字段实例化校验器**换来了字段级独立校验、异步规则隔离与精确的错误定位，代价是大表单下会创建较多 validator 对象。

### 3.4 数据展示子系统

#### Table（v1）

- 自研 store：`store/index.ts` 定义 `mutations`，`watcher.ts` 维护响应式状态，`tree.ts` / `expand.ts` / `current.ts` 分别处理树形、展开行、当前行（[store/index.ts](packages/components/table/src/store/index.ts#L39-L60)）。
- 列注册：`ElTableColumn` 挂载时把列配置注册进 store，`table-layout.ts`（268 行）计算列宽、固定列、gutter。
- 渲染拆分：`table-header`、`table-body`、`table-footer` 各自有 render-helper / style-helper / event-helper，避免单文件膨胀。
- 能力：排序、筛选、行选择、展开行、树形数据、固定列、合计行、自定义列模板。
- 关键取舍：数据变更走**命令式 mutation**（而非全量 computed），代码注释明确说明这是为规避 Vue 对大型数组的响应式开销。

#### Table V2

- 完全独立的实现：虚拟化 grid + `renderers`（cell / header-cell / row / header-row）+ `auto-resizer`，复用 `virtual-list` 的 Grid 能力（[table-v2/src](packages/components/table-v2/src)）。
- 与 v1 共享样式变量但**不共享渲染内核**，属于「同一产品需求、两套技术路线」。

#### Tree / Tree V2

- v1：`model/node.ts` + `model/tree-store.ts` + `useDragNode` + `useKeydown`，支持拖拽、键盘导航、过滤、懒加载、复选框。
- v2：把树拍平成节点列表，交给 `virtual-list` 渲染，适合大节点量（[tree-v2/src/tree.vue](packages/components/tree-v2/src/tree.vue)）。

#### Pagination

- 独立组件，支持总数、每页条数、页码布局、`v-model:current-page` / `v-model:page-size`，并可由 Table 组合使用。

### 3.5 选择器子系统

| 组件 | 内核 | 关键机制 |
|---|---|---|
| Select | `useSelect` + `token.ts` 注入 | Option 自注册到 select context；下拉层用 popper；支持多选、折叠标签、远程搜索 |
| Select V2 | `virtual-list` | 与 v1 公共 API 对齐，内部用 `FixedSizeList` / `DynamicSizeList` 渲染选项（[select-dropdown.tsx](packages/components/select-v2/src/select-dropdown.tsx#L270)） |
| Cascader | `cascader-panel` + node/store | 面板独立成包，支持多级、懒加载、搜索 |
| Date Picker | `time-picker` 的 `CommonPicker` + `date-picker-panel` | 触发器与面板分离；面板含 date/datetime/daterange/monthrange/quarterrange/yearrange 六类 |
| Time Picker | `CommonPicker` + time panel | 与日期选择器共享输入框、弹层、格式化逻辑 |
| Time Select | 简化版时间下拉 | 固定候选时间列表 |

Date Picker 的包装层很薄：`ElDatePicker` 只负责 provide popper 配置、转发 expose，然后渲染 `CommonPicker` + `ElDatePickerPanel`（[date-picker.tsx](packages/components/date-picker/src/date-picker.tsx#L17-L40)）。这是「触发器通用化、面板特化」的典型拆分。

### 3.6 反馈与浮层子系统

#### Dialog

渲染链路：`teleport → transition → el-overlay → el-focus-trap → dialog-content`（[dialog.vue](packages/components/dialog/src/dialog.vue#L1-L80)）。

- `teleport` 到 `appendTo`（默认 body），`v-show` 控制显隐而非销毁。
- `el-focus-trap` 负责焦点循环、打开后聚焦、关闭后归还焦点。
- `useSameTarget` 判定 mousedown/mouseup 是否都发生在遮罩上，避免拖拽误关闭。
- `role="dialog"` + `aria-modal` + `aria-labelledby` / `aria-describedby`。
- z-index 由 `useZIndex` 分配，打开时 `bringToFront`。
- `rendered` 延迟渲染，避免首次打开前的无效 DOM。

#### Drawer

复用 Dialog 的容器思路，额外支持 `direction`（ltr/rtl/ttb/btt）与 `resizable`，因此出现了独立的 RTL 分支样式。

#### Message / Notification / MessageBox

- 函数式调用：`ElMessage(options)` → 规范化参数 → 创建 VNode → render 到容器 → 实例入池（[message/src/method.ts](packages/components/message/src/method.ts)）。
- 脱离组件树时，通过 `useGlobalComponentSettings` 取得 namespace / locale / zIndex / size（[use-global-config.ts](packages/components/config-provider/src/hooks/use-global-config.ts#L49-L78)）。
- `withInstallFunction` 让它们既可作为插件安装，也可直接调用。

#### Tooltip / Popover / Popconfirm / Dropdown / Tour

共享定位与内容层：`usePopper`（@popperjs/core）与 `useFloating`（@floating-ui/dom）并存；内容层统一处理 `teleport`、`appendTo`、`popper-container`、箭头、延迟显示/隐藏、点击外部关闭。

### 3.7 指令与插件

| 名称 | 类型 | 实现要点 |
|---|---|---|
| `v-click-outside` | 指令 | 监听 document 点击，判断 target 是否在元素内 |
| `v-mousewheel` | 指令 | 归一化滚轮事件 |
| `v-repeat-click` | 指令 | 长按连续触发 |
| `v-trap-focus` | 指令 | 焦点锁定 |
| `ElInfiniteScroll` | 指令插件 | 滚动监听 + `throttle` + `MutationObserver` 检测内容变化（[index.ts](packages/components/infinite-scroll/src/index.ts#L1-L17)） |
| `ElLoading` | 指令 + 服务 | 全屏/局部 loading，支持单例计数 |
| `ElMessage` / `ElMessageBox` / `ElNotification` | 函数插件 | VNode 渲染 + 实例池 |
| `ElPopoverDirective` | 指令插件 | 以指令方式使用 Popover |

### 3.8 国际化

- 数据结构：`{ name: 'en', el: { ... } }`，`el` 是嵌套翻译树（[en.ts](packages/locale/lang/en.ts#L1-L10)）。
- 取值：`t('el.datepicker.now')` 通过 `lodash.get` 取路径，支持 `{key}` 占位符替换（[use-locale](packages/hooks/use-locale/index.ts#L21-L34)）。
- 兜底：未注入 locale 时使用英文；ConfigProvider 可局部覆盖。
- 维护：`sync-locale.ts` 以 `en.ts` 为源，向其余 67 个语言文件补齐缺失键并打 `// to be translated` 标记（[sync-locale.ts](scripts/sync-locale.ts#L12-L19)）。

### 3.9 主题与暗色模式

- **设计令牌**：`common/var.scss` 用 SASS map 维护颜色、间距、字号、圆角、阴影；主色通过 `color.mix` 自动生成 `light-1..9` 与 `dark-2` 梯度（[var.scss](packages/theme-chalk/src/common/var.scss#L12-L90)）。
- **CSS 变量**：`set-component-css-var` mixin 把组件变量输出为 `--el-button-*`，组件样式用 `getCssVar('button', 'text-color')` 消费（[button.scss](packages/theme-chalk/src/button.scss#L1-L35)）。
- **BEM**：`@include b(button)` / `e()` / `m()` / `is()` 生成类名，与运行时 `useNamespace` 的命名规则严格对应。
- **暗色**：`html.dark` 作用域下重设 `--el-bg-color`、`--el-text-color`、`--el-border-color` 等变量，并有 `dark/css-vars.scss` 全量入口（[css-vars.scss](packages/theme-chalk/src/dark/css-vars.scss#L1-L30)）。
- **自定义前缀**：SCSS `$namespace` 与 ConfigProvider `namespace` 必须同步修改，文档中有专门说明。

### 3.10 可访问性、SSR 与兼容性

- **a11y**：`ConfigProvider` 提供 `a11y`（默认 true）与 `keyboardNavigation`（默认 true）开关；源码中 `aria-` 出现 294 次；FocusTrap、RovingFocusGroup、`use-aria` 构成基础能力；文档站有 skip-link。
- **SSR**：62 个 Puppeteer 用例逐组件验证；`usePopperContainer` 生成带 id 的容器，VitePress 通过 `postRender` 注入 teleport 标记（[docs 配置](docs/.vitepress/config/index.mts#L93-L110)）。
- **浏览器**：`es2018` 目标 + browserslist 排除 IE；`ResizeObserver` 在测试环境用 polyfill 注入，运行时依赖宿主浏览器。

---
## 4. 技术架构

### 4.1 分层架构

```
┌──────────────────────────────────────────────────────────────┐
│ 消费层：业务应用 / CDN / SSR                                  │
├──────────────────────────────────────────────────────────────┤
│ 入口层：element-plus（install / version / dayjs / 聚合导出）    │
├──────────────────────────────────────────────────────────────┤
│ 组件层：components（SFC + composable + style 入口）            │
│   ├─ 基础：button/icon/layout/space/text/…                    │
│   ├─ 表单：form/input/select/date-picker/upload/…             │
│   ├─ 数据：table/tree/pagination/…                            │
│   ├─ 导航：menu/tabs/breadcrumb/dropdown/…                    │
│   └─ 反馈：dialog/drawer/message/notification/tooltip/…       │
├──────────────────────────────────────────────────────────────┤
│ 能力层：hooks（33） / directives（4） / constants / locale     │
├──────────────────────────────────────────────────────────────┤
│ 基础层：utils（dom/vue/props/typescript）                      │
├──────────────────────────────────────────────────────────────┤
│ 样式层：theme-chalk（SCSS → CSS 变量 → 预编译 CSS）            │
├──────────────────────────────────────────────────────────────┤
│ 工具链：internal/build、build-utils、metadata、eslint-config   │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 组件实现范式（六段式）

以 Button 为例：

| 层 | 文件 | 职责 |
|---|---|---|
| 入口 | `index.ts` | `withInstall(Button, { ButtonGroup })` + 类型导出 |
| 契约 | `src/button.ts` | `ButtonProps` 接口 + `buttonProps` 运行时定义 + `buttonEmits` + 常量 |
| 视图 | `src/button.vue` | `defineProps<ButtonProps>()`、`withDefaults`、模板、`defineExpose` |
| 行为 | `src/use-button.ts` | 尺寸/类型/禁用派生、点击节流、空格插入 |
| 扩展 | `src/button-custom.ts` | 自定义颜色 → CSS 变量计算 |
| 类型 | `src/instance.ts` | `ButtonInstance` 实例类型 |

这套范式在 91 个组件目录中高度一致：171 处 `buildProps`、130 处 `defineOptions`、81 处 `withInstall`。

### 4.3 类型体系

- **运行时 props 与静态类型双轨**：`buildProps({...} as const)` 生成运行时声明，`interface XxxProps` 生成公开类型，二者通过 `ExtractPublicPropTypes` 对齐（[button.ts](packages/components/button/src/button.ts#L110-L230)）。
- **复杂类型**：`definePropType<T>([String, Object])` 保留泛型信息，避免 `PropType` 退化。
- **实例类型**：每个组件导出 `XxxInstance`，供 `ref<FormInstance>()` 使用。
- **全局组件声明**：[global.d.ts](typings/global.d.ts) 为 Volar 提供 `GlobalComponents` 与 `ComponentCustomProperties`（`$message`、`$notify` 等）。
- **构建期类型**：`rolldown-plugin-dts` + `vue: true` 直接从 SFC 生成 d.ts，先集中到 `dist/types` 再拷贝（[types-definitions.ts](internal/build/src/tasks/types-definitions.ts#L23-L56)）。

### 4.4 全局配置与依赖注入

```
app.use(ElementPlus, options)
        │
        ▼
makeInstaller.install → provideGlobalConfig(options, app, true)
        │
        ├─ configProviderContextKey  (完整配置)
        ├─ localeContextKey          (locale)
        ├─ namespaceContextKey       (namespace)
        ├─ zIndexContextKey          (zIndex)
        ├─ SIZE_INJECTION_KEY        (size)
        └─ emptyValuesContextKey     (emptyValues / valueOnClear)
                │
                ▼
        组件内 useLocale / useNamespace / useSize / useZIndex / useGlobalConfig
```

关键设计：

- 配置是 `computed` 合并的（嵌套 ConfigProvider 会做浅合并），因此支持局部覆盖（[use-global-config.ts](packages/components/config-provider/src/hooks/use-global-config.ts#L80-L132)）。
- 模块级 `globalConfig` ref 作为函数式组件的兜底，解决 `ElMessage()` 不在 setup 内的问题。
- ConfigProvider 还接受组件级配置：`button`、`card`、`dialog`、`link`、`message`、`table`，以及 `experimentalFeatures`（[config-provider-props.ts](packages/components/config-provider/src/config-provider-props.ts#L18-L97)）。

### 4.5 样式架构

```
SCSS 令牌 ($colors / $text-color / $border-color / $button …)
        │  @include set-component-css-var
        ▼
CSS 变量 (--el-*, --el-button-*)
        │  var() / getCssVar()
        ▼
组件样式 (BEM 选择器 .el-button、.el-button--primary、.is-disabled)
        │  sass-embedded 编译 + lightningcss 压缩
        ▼
dist CSS（全量 + 单组件）
```

- 每个组件提供两个 JS 样式入口：`style/index.ts`（开发态 Sass）与 `style/css.ts`（生产态预编译 CSS）。
- 样式产物既输出编译后的 CSS，也保留 `src/**` 供用户二次编译（[theme buildfile](packages/theme-chalk/buildfile.ts#L85-L104)）。
- 主题定制存在「变量覆盖」与「源码重编译」两种成本不同的路径，文档分别给出说明。

### 4.6 定位与浮层架构

- **两套定位引擎并存**：历史组件用 `@popperjs/core`（catalog 中实际指向 `@sxzz/popperjs-es` fork），新组件（Tour 等）用 `@floating-ui/dom`。`usePopper` 与 `useFloating` 都封装成返回 `styles` / `attributes` / `update` 的 hook。
- **统一容器**：`usePopperContainer` 在 body 下创建/复用 `#el-popper-container-*`，SSR 时由文档站注入对应 DOM。
- **z-index 调度**：`useZIndex` 维护全局递增计数器，弹层打开时取号，支持 `initialZIndex` 配置与 SSR 注入 provider。
- **关闭行为**：`useSameTarget`、`useEscapeKeydown`、`useDelayedToggle`、`usePreventGlobal` 组合出「点击外部关闭 / ESC 关闭 / 延迟显示 / 阻止全局滚动」等策略。

### 4.7 虚拟滚动架构

- `virtual-list` 是独立组件包，导出 `FixedSizeList`、`DynamicSizeList`、`FixedSizeGrid`、`DynamicSizeGrid` 四个构建器。
- 内部拆为 `builders`（计算可视区间）、`components`（渲染容器/子项）、`hooks`（滚动、触摸、尺寸）三层。
- 复用方：`select-v2`（选项列表）、`table-v2`（表格网格）、`tree-v2`（扁平化节点）。
- 这套抽象没有引入 `@tanstack/virtual-core` 等第三方库，属于自研。

### 4.8 状态管理策略

- **无 Pinia/Vuex**：全局只读配置走 DI，可写状态留在组件内部。
- **局部 store**：Table 用 `mutations` + `watcher` 的类 Vuex 结构；Cascader 有 `store.ts`；Select 用 context 对象。
- **context 注入**：Form、FormItem、Select、Option、Tree、Tabs、Menu 等通过 `InjectionKey` 通信，源码中 `InjectionKey` 出现 114 次。
- **副作用隔离**：滚动锁、z-index、全局事件监听都封装在 hooks 中，组件卸载时统一释放。

---
## 5. 系统设计

### 5.1 构建系统

入口 [buildfile.ts](internal/build/buildfile.ts#L72-L84)：

```
pnpm build
  └─ internal/build/start → jiti buildfile.ts
       ├─ clean + mkdir dist/element-plus
       ├─ buildHelper()                 # 文档表格 → web-types/attributes/tags
       └─ Promise.all
            ├─ generateTypesDefinitions()   # d.ts
            ├─ buildModules()               # 组件 JS + 样式 JS（ESM/CJS）
            ├─ buildFullBundle()            # UMD/ESM 全量包 + locale
            ├─ buildStyle()                 # theme-chalk
            └─ copyFiles()                  # package.json/README/LICENSE/global.d.ts
       ├─ copyTypesDefinitions()        # dist/types → es/、lib/
       └─ cleanupTypesDefinitions()
```

| 任务 | 实现 | 产物 |
|---|---|---|
| 组件模块 | rolldown + `preserveModules`，external 由 deps/peer 推导 | `es/**/*.mjs`、`lib/**/*.js` + sourcemap |
| 样式模块 | 单独 rolldown 构建 `style/(index|css)` | `es/components/*/style/*.mjs` |
| 全量包 | UMD + ESM，min/non-min，`process.env.NODE_ENV` 替换 | `dist/index.full(.min).js` / `.mjs` |
| 语言包 | 68 个 locale 文件逐个打包 | `dist/locale/*.js` / `.mjs` |
| 类型 | `rolldown-plugin-dts`（vue: true） | `es/**/*.d.ts`、`lib/**/*.d.ts` |
| 样式 | `sass-embedded` 编译 121 个入口 + `lightningcss` 压缩 | `theme-chalk/*.css`、`dark/css-vars.css` |
| 元数据 | `components-helper` 解析 Markdown 表格 | `web-types.json`、`attributes.json`、`tags.json` |

### 5.2 发布产物结构

```
dist/element-plus/
├── package.json          # 从源码包复制，含 exports/sideEffects
├── README.md / LICENSE / global.d.ts
├── es/                   # ESM 多入口（.mjs + .d.ts）
│   ├── index.mjs
│   ├── components/button/{index.mjs,src/*.mjs,style/*.mjs}
│   └── hooks|utils|locale|constants|directives/…
├── lib/                  # CJS 多入口（.js + .d.ts）
├── dist/                 # 全量包
│   ├── index.full.js / index.full.min.js
│   ├── index.full.mjs / index.full.min.mjs
│   ├── index.css
│   └── locale/*.js / *.mjs
└── theme-chalk/          # 全量 CSS + SCSS 源
    ├── index.css
    ├── el-*.css
    ├── dark/css-vars.css
    └── src/**
```

### 5.3 构建期元数据

`buildHelper()` 读取 `docs/en-US/component/*.md` 中的 Attributes / Events / Slots 表格，生成 IDE 所需的 `web-types.json`、`attributes.json`、`tags.json`（[helper.ts](internal/build/src/tasks/helper.ts#L191-L219)）。

这条链路的含义：**文档是 API 元数据的唯一来源**，组件 props 的 JSDoc 注释则服务另一条链路（类型提示与文档表格生成）。两者共同维护，存在双写成本。

### 5.4 发布体系

```
GitHub Release (tag vX.Y.Z)
   └─ publish-npm.yml
        ├─ test: pnpm lint && pnpm test
        └─ publish
             ├─ pnpm update:version   # TAG_VERSION → element-plus / eslint-config / metadata
             ├─ pnpm build
             ├─ cd dist/element-plus && pnpm publish
             ├─ publish @element-plus/eslint-config
             └─ publish @element-plus/metadata
   └─ publish-docs-deploy.yml（release 成功后触发）
        ├─ Crowdin 拉取 zh-CN / es-ES
        ├─ pnpm docs:gen-locale
        ├─ 安装 element-plus@latest
        ├─ 构建 metadata（贡献者数据）
        ├─ DOC_ENV=production pnpm docs:build
        └─ 部署 gh-pages + Vercel
```

版本号注入：`scripts/gen-version.ts` 写 `packages/element-plus/version.ts`；`update-version.ts` 用 `TAG_VERSION` 与 `GIT_HEAD` 更新三个待发布包。

### 5.5 文档系统

- **框架**：VitePress 1.6，`cleanUrls`、sitemap、Algolia DocSearch。
- **源码联动**：开发态把 `element-plus` alias 到 `packages/element-plus/index.ts`，`element-plus/es/*` alias 到 `packages/*`（[vite.ts](docs/.vitepress/config/vite.ts#L49-L66)）；生产构建安装最新发布包，保证文档验证的是「用户实际拿到的版本」。
- **Markdown 增强**：
  - `MarkdownTransform`：自动注入 demo import、源码链接、贡献者、changelog（[markdown-transform.ts](docs/.vitepress/plugins/markdown-transform.ts#L16-L55)）。
  - `api-table`：解析 `^[type]` 类型标注与 `^(2.x.0)` 版本标签。
  - `demo`：从 `docs/examples` 读取示例并渲染「代码 + 运行结果」。
  - `component-changelog`：按组件聚合 GitHub Release 记录。
- **i18n**：`docs/.vitepress/crowdin/en-US` 为源，`crowdin-generate.ts` 生成开发用镜像，CI 在发布时拉取译文。
- **辅助产物**：`generate-llms.ts` 生成面向 LLM 的文档索引；`metadata` 包生成贡献者数据。
- **规模**：193 个主题组件、604 个示例、83 个组件页面。

### 5.6 测试体系

| 层级 | 工具 | 规模 | 覆盖 |
|---|---|---|---|
| 单元/组件 | Vitest 5 + jsdom + VTU | 164 文件 / 68k 行 | 组件行为、props、事件、插槽、边界 |
| 组合式/hook | Vitest | 23 文件 | hooks 行为 |
| 工具函数 | Vitest | 20 文件 | utils |
| 指令 | Vitest | 4 文件 | 4 个指令 |
| SSR | Vitest + Puppeteer | 62 用例 | 逐组件 SSR 水合 |
| 文档站 | Vitest | `.vitepress/**/__tests__` | 文档插件逻辑 |

未覆盖：真实浏览器交互、视觉回归、跨浏览器、性能基准。

### 5.7 代码质量与规范

- **ESLint 10 flat config**：独立可发布包 `@element-plus/eslint-config`，内含 `typescript-eslint`、`eslint-plugin-vue`、`import`、`unicorn`、`jsonc`、`markdown`、`prettier`。
- **Prettier**：统一格式，`lint-staged` 在提交前对 `vue/js/ts/jsx/tsx/md/json/scss` 执行 eslint --fix + prettier。
- **提交规范**：commitlint + czg（`pnpm cz`），Husky 安装钩子。
- **类型检查**：5 套 tsconfig（web/play/node/vite-config/vitest），`pnpm typecheck` 串行执行。
- **依赖治理**：pnpm catalog 统一版本；`overrides` 修 `jwa`；`patchedDependencies` 修 `async-validator`；`minimumReleaseAge: 1440` 做 24 小时供应链隔离。

### 5.8 CI/CD 全景（26 个 workflow）

| 类别 | 工作流 | 触发 |
|---|---|---|
| 质量门禁 | `test-unit`（Node 22/24/26 矩阵）、`lint-typecheck`、`test-coverage`、`test-ssr` | PR / 手动 |
| 文档 | `pr-docs-build`、`pr-docs-deploy`、`publish-docs-deploy`、`publish-docs-deploy-manual`、`staging-docs` | PR / release / 手动 |
| 发布 | `publish-npm`、`publish-npm-nightly`、`publish-pr-commit-pkg`、`publish-build-product` | release / schedule / PR |
| 体积 | `publish-size-report`、`publish-size-report-comment` | PR |
| 协作 | 重复 issue、inactive、label、conflict、welcome、commit message 等 8 个 | issue / PR |

特点：**发布与文档部署强绑定**（docs deploy 由 release 成功触发），且 docs 构建使用「最新发布包 + Crowdin 译文 + metadata」三件套，保证线上文档与 npm 版本一致。

---
## 6. 质量属性评估

| 属性 | 评级 | 依据 |
|---|---|---|
| 功能完整性 | 强 | 83 个文档页面覆盖 7 大分类；表单/数据/选择器/反馈四大域均有 v1/v2 双实现 |
| 可组合性 | 强 | hooks 33 个、指令 4 个、ConfigProvider 细粒度子配置、组件可单独安装 |
| 按需加载 | 强 | preserveModules + exports + sideEffects；单组件/单样式均可深引用 |
| 类型质量 | 强 | props/emits/instance/expose 全量类型化；Volar 全局声明；d.ts 随包发布 |
| 可定制性 | 强 | CSS 变量 + SCSS 变量 + namespace + setPropsDefaults + 插槽 |
| 可访问性 | 中上 | aria 覆盖广、FocusTrap/RovingFocus 完善，但无系统性 a11y 测试 |
| SSR 兼容 | 中上 | 62 用例 + isClient 守卫，但依赖容器注入与 z-index provider |
| 测试充分性 | 中上 | 单元测试量大，但缺视觉回归/E2E/跨浏览器 |
| 构建可维护性 | 中 | 自研 rolldown 编排 + 两个补丁插件，升级耦合点集中 |
| 包体控制 | 中 | 按需路径优秀，但全量 UMD 与全量 CSS 体积偏大 |
| 国际化 | 强 | 68 语言 + 同步脚本 + 文档 Crowdin 流水线 |
| RTL | 弱 | 仅局部组件支持，无全局方向体系 |

---

## 7. 风险清单与改进建议

### 7.1 P0：直接影响升级或正确性

| # | 风险 | 证据 | 建议 |
|---|---|---|---|
| 1 | `SupplyValidator` 依赖 SFC 编译产物形态与命名约定 | 用 `oxc-parser` 匹配 `defineProps`、`mergeDefaults`，并维护 `reMapPropsName` / `reMapImportFile` 映射（[supply-validator.ts](internal/build/src/plugins/supply-validator.ts#L71-L135)） | 把该转换收敛为显式宏或代码生成；为 Vue 编译器升级建立快照测试 |
| 2 | 自研构建工具链的升级成本 | gulp→rollup→rolldown 的迁移痕迹仍在；`internal/build` 同时承担 6 类任务 | 补充构建产物的契约测试（文件清单、导出符号、d.ts 可解析性）；引入 `publint` / `arethetypeswrong` 校验 |
| 3 | 组件间深层横向引用 | `button.vue` 直接引 `@element-plus/components/icon`；`select-v2` 引 `virtual-list` | 用 `eslint-plugin-import` 或 dependency-cruiser 增加「组件不得反向依赖上层」的边界规则 |
| 4 | 多入口下的注入 key 身份问题 | `Symbol('ElSelect')` 注释说明跨副本风险 | 统一约定：所有跨包 InjectionKey 使用字符串 Symbol 或集中注册表 |

### 7.2 P1：影响长期维护效率

| # | 风险 | 证据 | 建议 |
|---|---|---|---|
| 5 | 缺视觉回归与 E2E | 仓库无 Playwright/Cypress 依赖，SSR 仅 Puppeteer 冒烟 | 选取 20 个高频组件建立截图基线；对弹层/表格做真实浏览器交互用例 |
| 6 | props 双写与 3.0 迁移债 | 239 处 `@deprecated`；`xxxProps` 与 `interface XxxProps` 并存 | 在 3.0 前建立 codemod；用 API Extractor 做 breaking change 检测 |
| 7 | 文档与源码可能漂移 | 生产文档构建安装 `element-plus@latest`，与源码分支不完全一致 | 在 docs 构建中注入版本号与 commit 链接；对 API 表格做源码比对 |
| 8 | 工具链过于前沿 | TS 6、Vite 8、Vitest 5、ESLint 10、rolldown 1.x 同时使用 | 在 CONTRIBUTING 中锁定 Node/pnpm 版本；为每个大版本升级建立升级 PR 模板 |
| 9 | 3 个组件目录缺测试 | `collapse-transition`、`color-picker-panel`、`row` | 补齐最小行为测试，或明确标注为纯样式/纯布局组件 |

### 7.3 P2：体验与体积

| # | 风险 | 建议 |
|---|---|---|
| 10 | 全量 UMD/CSS 体积偏大 | 提供官方体积预算与按组件体积报告；在文档中强化按需引入示例 |
| 11 | RTL 支持碎片化 | 引入 logical properties 或统一的 `dir` 上下文，优先覆盖表单与导航组件 |
| 12 | 缺少性能基准 | 为 Table/Tree/Select 的大数据场景建立 benchmark，防止回归 |
| 13 | 注释中仍有 39 处 TODO/FIXME | 纳入 issue 跟踪，避免长期悬挂 |

---

## 8. 附录

### 8.1 指标汇总

| 维度 | 数值 |
|---|---|
| 源码文件 | 1,116（ts 920 / tsx 31 / vue 165） |
| 源码行数 | 102,740 |
| 测试文件/行数 | 164 / 68,160 |
| 组件测试文件 | 117 |
| SCSS 文件/行数 | 146 / 18,517 |
| 文档页面/行数 | 83 / 14,686 |
| 文档示例/行数 | 604 / 31,041 |
| SSR 用例 | 62 |
| CI workflow | 26 |
| `buildProps` 调用 | 171 |
| `defineOptions` 调用 | 130 |
| `withInstall` 调用 | 81 |
| `InjectionKey` 引用 | 114 |

### 8.2 关键文件索引

| 关注点 | 文件 |
|---|---|
| 发布入口 | [packages/element-plus/index.ts](packages/element-plus/index.ts) |
| 组件注册表 | [packages/element-plus/component.ts](packages/element-plus/component.ts) |
| 安装器 | [packages/element-plus/make-installer.ts](packages/element-plus/make-installer.ts) |
| 组件总导出 | [packages/components/index.ts](packages/components/index.ts) |
| 安装协议 | [packages/utils/vue/install.ts](packages/utils/vue/install.ts) |
| 全局配置 | [packages/components/config-provider/src/hooks/use-global-config.ts](packages/components/config-provider/src/hooks/use-global-config.ts) |
| 命名空间 | [packages/hooks/use-namespace/index.ts](packages/hooks/use-namespace/index.ts) |
| z-index | [packages/hooks/use-z-index/index.ts](packages/hooks/use-z-index/index.ts) |
| 主题令牌 | [packages/theme-chalk/src/common/var.scss](packages/theme-chalk/src/common/var.scss) |
| 暗色主题 | [packages/theme-chalk/src/dark/css-vars.scss](packages/theme-chalk/src/dark/css-vars.scss) |
| 构建编排 | [internal/build/buildfile.ts](internal/build/buildfile.ts) |
| 模块构建 | [internal/build/src/tasks/modules.ts](internal/build/src/tasks/modules.ts) |
| 全量包 | [internal/build/src/tasks/full-bundle.ts](internal/build/src/tasks/full-bundle.ts) |
| 类型构建 | [internal/build/src/tasks/types-definitions.ts](internal/build/src/tasks/types-definitions.ts) |
| 样式构建 | [packages/theme-chalk/buildfile.ts](packages/theme-chalk/buildfile.ts) |
| 元数据生成 | [internal/build/src/tasks/helper.ts](internal/build/src/tasks/helper.ts) |
| 文档插件 | [docs/.vitepress/plugins/markdown-transform.ts](docs/.vitepress/plugins/markdown-transform.ts) |
| 测试配置 | [vitest.config.mts](vitest.config.mts) / [ssr-testing/vitest.config.ts](ssr-testing/vitest.config.ts) |
| 发布脚本 | [scripts/publish.sh](scripts/publish.sh) |

### 8.3 常用命令

```bash
pnpm install          # 安装（会触发 stub、gen:version、metadata dev）
pnpm dev              # 启动 play 调试
pnpm docs:dev         # 启动文档站
pnpm test             # 运行单元测试
pnpm test:ssr         # 运行 SSR 测试
pnpm typecheck        # 5 套 tsconfig 类型检查
pnpm lint             # ESLint
pnpm build            # 完整构建（dist/element-plus）
pnpm build:theme      # 仅构建样式
```

### 8.4 报告方法与局限

- 采用「目录遍历 + 关键文件精读 + 跨文件检索」的静态分析方式，统计口径为仓库当前工作区文件（排除 `node_modules`、`dist`）。
- 未执行 `pnpm install` / `pnpm build` / `pnpm test`，因此：
  - 构建产物的实际文件清单以构建脚本与 npm 已发布包结构交叉推断；
  - 测试数量为文件与代码行统计，非用例通过数；
  - bundle 体积未在本仓库构建产物上测量。
- 运行时行为结论均来自源码阅读，未做浏览器验证。
- 版本相关结论基于当前 `dev` 分支（HEAD 2026-10-24），发布版本可能领先或落后于该分支。

---

*报告结束。*

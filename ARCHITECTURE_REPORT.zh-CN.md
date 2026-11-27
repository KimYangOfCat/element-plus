# Element Plus 技术架构分析报告

> 分析对象：Element Plus 当前工作区  
> 快照：`dev` 分支，提交 `d951b0cce`  
> 报告日期：2026-11-04  
> 分析方式：源码与配置的静态审阅；未执行依赖安装、全量构建、Lint、类型检查或测试。  
> 说明：报告中的“事实”可由所附源码位置复核；“评价/建议”是基于这些事实的架构判断，不代表运行基准或测试结论。

---

## 1. 执行摘要

Element Plus 是一个面向 Vue 3 的 TypeScript UI 组件库，而不是一个包含后端服务的业务应用。其技术架构可以概括为：

**以 pnpm Workspace 组织源码，以 `element-plus` 单一主包作为主要交付边界，以 Vue Composition API、Composables 和 Provide/Inject 实现组件复用，以独立 Theme Chalk 管理样式，以 Rolldown 多目标构建和 Vite 生态支撑开发、文档与发布。**

### 核心结论

1. **宏观分层清晰，但不是严格的单向分层。** `element-plus` 负责聚合，组件复用 hooks、utils、constants、directives；同时组件之间存在大量横向组合，例如表单、浮层、图标、滚动条等基础能力被其他组件直接引用。
2. **源码模块化与发布模块化是两件事。** Workspace 中有多个运行时包，但正式发布脚本的主产品是 `element-plus`，主题、类型和深层模块一并复制到主包；另外发布 ESLint 配置和元数据包。
3. **组件公共 API 设计较完整。** 组件统一封装安装能力，类型导出、实例类型、样式入口、测试和文档均有明确约定；全量安装、按需加载、ESM、CJS、UMD、SCSS/CSS 等消费方式都有对应产物。
4. **当前主构建体系已经是 Rolldown。** 并行生成保留模块的 ESM/CJS、全量 UMD/ESM、类型声明和主题；内部构建工具包自身才使用 unbuild。不应再用“Gulp 主构建”描述当前快照。
5. **质量工具链完整，但部分信号偏“报告型”。** 单元测试、SSR 冒烟、覆盖率、体积报告、产物差异、跨平台文档构建和 PR 预览包均已配置；SSR 断言、Hydration 验证和覆盖率/体积门禁仍有增强空间。
6. **主要架构成本集中在“约定和自定义工具”。** 自定义 props 构建转换、多个组件注册清单、内部包依赖清单不完全同步，需要针对性的一致性检查，而不是大规模重构。

### 总体评价

该架构适合组件数量多、公共 API 稳定、消费方式多样、文档与发布自动化要求高的成熟 UI 库。当前没有证据支持推翻现有 Monorepo 或组件模型。更合理的演进方向是：**保持运行时和交付模型稳定，加强构建产物验证、SSR/Hydration 测试和内部边界治理。**

---

## 2. 技术栈与环境基线

| 领域 | 当前方案 | 架构含义 |
|---|---|---|
| 组件运行时 | Vue 3；主包 peer 范围为 `^3.3.7`，Workspace 开发目录固定 Vue `3.5.25` | 消费者兼容范围与仓库实际编译/测试版本需要区分 |
| 语言 | TypeScript，严格模式；Vue SFC 与 TSX 并存 | 组件、测试和构建脚本共享类型化工程体系 |
| 包管理 | pnpm `12.15.0` Workspace；catalog 统一关键依赖版本 | 减少多包版本漂移，`workspace:*` 表达内部依赖 |
| Node 基线 | `>=22.13.0`，`.nvmrc` 为 `22.13.0`；CI 覆盖 22.13、24、26 | 这是仓库开发/构建基线，不应误读为浏览器组件消费者的 Node 要求 |
| 主构建 | Rolldown、Vue/Vue JSX 插件、rolldown-plugin-dts | 同时处理多入口模块、全量包和声明文件 |
| 构建辅助 | Oxc Parser、MagicString、unbuild、jiti/tsx | 自定义源码转换与内部工具包 stub/构建 |
| 样式 | SCSS、Sass Embedded、LightningCSS、BEM、CSS Variables | 源码主题定制与预编译 CSS 两条消费路径 |
| 开发/文档 | Vite、VitePress、Vue JSX、unplugin-vue-components、UnoCSS | 本地源码 alias、可运行示例和文档站一体化 |
| 测试 | Vitest、Vue Test Utils、jsdom、V8 Coverage、Puppeteer | 以组件单元测试为主，SSR 使用真实构建产物做冒烟 |
| 质量与交付 | ESLint、Prettier、Husky、lint-staged、commitlint、GitHub Actions | 本地提交约束与 CI 检查、发布、文档部署相结合 |

主要依据：[根 package.json](package.json#L3-L38)、[pnpm-workspace.yaml](pnpm-workspace.yaml#L1-L33)、[主包 package.json](packages/element-plus/package.json#L91-L125)、[TypeScript 基础配置](tsconfig.base.json#L1-L29)、[Node 版本文件](.nvmrc#L1)。

### 关键外部运行时依赖

- `@vueuse/core`：补充 DOM、响应式和生命周期相关 Composables。
- `lodash-unified`：统一 Lodash 使用方式，ESLint 禁止直接引入 `lodash` 或 `lodash-es`。
- `dayjs`：日期时间组件能力。
- `async-validator`：表单校验。
- `@popperjs/core` 与 `@floating-ui/dom`：当前源码中并存于 Popper 和 Floating 相关能力；Workspace 将前者映射到 `@sxzz/popperjs-es`。
- `@element-plus/icons-vue`：独立图标包。
- `async-validator` 另有 Workspace patch，说明项目会对关键上游行为做受控修正。

这些依赖属于主包运行或构建体系；Pinia、Vue I18n、DocSearch 等主要服务于文档站，不应算作组件库核心运行时架构。

---

## 3. Monorepo 组织与交付边界

Workspace 包含 `packages/*`、`internal/*`、`docs` 和 `play`，见 [pnpm-workspace.yaml](pnpm-workspace.yaml#L1-L5)。

| 区域 | 主要职责 | 交付属性 |
|---|---|---|
| `packages/element-plus` | 主入口、全量安装器、版本、公共导出和发布清单 | 核心 NPM 主包源 |
| `packages/components` | 各组件、插件式组件、样式入口、组件测试 | 被聚合进主包 |
| `packages/hooks` | 跨组件 Composables，如 namespace、locale、ID、z-index、浮层等 | 源码复用层，部分由主入口导出 |
| `packages/utils` | 安装器、props 工具、DOM/Vue/TypeScript 工具 | 内部共享层，不作为主入口整体导出 |
| `packages/constants` | 公共常量、事件和注入键等 | 底层共享，部分由主入口导出 |
| `packages/directives` | ClickOutside、RepeatClick、TrapFocus、Mousewheel 等 | 独立源码包并由主入口导出 |
| `packages/locale` | 组件语言包及语言类型 | 主包深层模块与全量 locale 产物来源 |
| `packages/theme-chalk` | SCSS 源、CSS Variables、暗色主题、逐组件样式 | 编译并复制到主包 `theme-chalk` |
| `packages/test-utils` | 测试辅助 | 私有测试工具 |
| `internal/build` | 主产物构建任务和自定义 Rolldown 插件 | 私有构建工具 |
| `internal/build-utils` | 路径、Workspace、进程等构建辅助 | 私有构建工具 |
| `internal/build-constants` | 包名、品牌名、仓库等构建常量 | 构建期共享 |
| `internal/metadata` | 贡献者元数据生成 | 独立元数据发布包 |
| `internal/eslint-config` | 共享 ESLint Flat Config | 独立发布包 |
| `docs` | VitePress 文档、示例、多语言、文档插件 | 私有文档站 |
| `play` | 本地组件调试场 | 私有 Vite 应用 |

**关键判断：** 不能仅根据目录名或各包的 `package.json` 就认为它们都是独立发布产品。正式脚本明确发布主包、ESLint 配置和元数据，见 [publish.sh](scripts/publish.sh#L5-L23)。主题和运行时模块则进入 `dist/element-plus`。

---

## 4. 总体运行时架构

```mermaid
flowchart TB
    Consumer[消费者应用] --> EP[element-plus 聚合入口]

    EP --> Components[components]
    EP --> Directives[directives]
    EP --> Hooks[hooks]
    EP --> Constants[constants]

    Components --> Hooks
    Components --> Utils[utils]
    Components --> Constants
    Components --> Directives
    Components -. 组件内部横向组合 .-> Components

    Hooks --> Utils
    Hooks --> Constants
    Hooks --> Locale[locale]
    Directives --> Utils
    Directives --> Constants
    Utils --> Constants

    Components -. style/index.ts 或 style/css.ts .-> Theme[theme-chalk]

    Vue[Vue 3] --> EP
    External[VueUse / Dayjs / Validator / Popper / Floating UI] --> Components
```

### 4.1 聚合入口

[主入口](packages/element-plus/index.ts#L1-L13) 做三类事情：

1. 导出 components、constants、directives、hooks 的公共能力；
2. 暴露默认安装器、`install` 和 `version`；
3. 额外导出 `dayjs`，保持既有公共使用方式。

默认安装器由组件列表和插件列表组成，见 [defaults.ts](packages/element-plus/defaults.ts#L1-L5)。安装时通过应用级标记避免重复安装，并可将全局配置写入应用上下文，见 [make-installer.ts](packages/element-plus/make-installer.ts#L8-L21)。

Locale 还有独立的 [locales.ts](packages/element-plus/locales.ts#L1) 子入口，主入口并不直接整体导出 locale/utils。**组件被导出与被全量安装也不是同一概念**：例如 Overlay、VirtualList 出现在 [components 总出口](packages/components/index.ts#L42-L46) 中，但不在 [全量注册清单](packages/element-plus/component.ts#L117-L229) 中。因此，公共导出面与 `app.use(ElementPlus)` 后的全局模板注册面是两个有意区分的白名单。

### 4.2 不是“严格分层”，而是“分层 + 组件组合”

底层包通过 ESLint 限制不允许反向依赖组件或构建工具，见 [共享 ESLint 配置](internal/eslint-config/index.js#L389-L479)。这有助于避免 utils/hooks 反向绑定具体组件。

组件层则允许大量横向依赖：

- Button 使用 Form 和 ConfigProvider 的上下文；
- Tooltip/Popper 被 Select、Dropdown、DatePicker 等复用；
- Icon、Scrollbar、FocusTrap、VirtualList 是其他复杂组件的组成块；
- 样式入口也显式导入所依赖组件的样式。

因此，组件库的真实结构更接近**能力网络和组合式组件图**，而不是每个组件完全孤立的目录集合。架构治理重点应是基础组件契约和循环依赖控制，而非追求组件之间“零引用”。

---

## 5. 组件设计与公共 API 模型

### 5.1 典型组件目录

```text
button/
├── index.ts                 # 可安装导出、子组件、公共类型
├── src/
│   ├── button.vue           # 视图与 setup
│   ├── button.ts            # props、emits、配置类型
│   ├── use-button.ts        # 行为和上下文组合
│   ├── button-custom.ts     # 局部扩展逻辑
│   ├── constants.ts         # 注入键等
│   └── instance.ts          # 对外实例类型
├── style/
│   ├── index.ts             # SCSS 源入口
│   └── css.ts               # 预编译 CSS 入口
└── __tests__/
    └── button.test.tsx
```

这是一种**视图、行为、契约、安装、样式、测试分离**的组件模式，既支持简单 SFC，也允许复杂组件继续拆分 composables 和内部组件。

### 5.2 安装与子组件挂载

Button 的 [组件入口](packages/components/button/index.ts#L1-L18) 使用 `withInstall` 和 `withNoopInstall`：

- 主组件获得 `install(app)`；
- ButtonGroup 可作为附加子组件一起注册；
- 子组件也有独立、无额外副作用的安装形式；
- 同时导出 props、constants 和实例类型。

通用安装工具还处理函数式插件、指令以及应用上下文保存，见 [install.ts](packages/utils/vue/install.ts#L43-L86)。函数式插件保存 `app._context`，使命令式创建的组件能够继承应用级配置。

### 5.3 Props、Emits、Slots 与实例类型

当前源码同时存在两种 props 表达：

- 运行时对象：通过 `buildProps` 描述类型、默认值和候选值；
- 类型式 SFC：通过 `defineProps<ButtonProps>()` 与 `withDefaults` 定义，并保留相应运行时 props 对象供构建转换使用。

Button 示例可见 [button.vue](packages/components/button/src/button.vue#L29-L73) 和 [button.ts](packages/components/button/src/button.ts#L28-L105)。Emits 使用带参数校验的对象形式，实例通过 `InstanceType<typeof Component>` 导出，视图通过 `defineExpose` 明确公开内部能力。

**评价：** 这种模型兼顾 Vue 运行时行为和 TypeScript 公共 API，但也形成了“类型声明、运行时 props、构建转换”三者需要保持一致的管理成本。

### 5.4 行为复用与上下文优先级

[use-button.ts](packages/components/button/src/use-button.ts#L14-L103) 展示了典型优先级：

- 组件自身 props；
- ButtonGroup 注入上下文；
- ConfigProvider 全局组件配置；
- Form/FormItem 提供的尺寸和禁用状态；
- 组件默认值。

这种设计避免每个输入类组件重复实现表单和全局配置逻辑，也让应用可以通过统一入口控制组件行为。

### 5.5 全局配置、国际化和命名空间

[ConfigProvider](packages/components/config-provider/src/hooks/use-global-config.ts#L80-L144) 通过 Provide/Inject 分发：

- locale；
- namespace；
- z-index；
- size；
- empty values；
- 各组件专属配置。

嵌套配置通过合并实现局部覆盖。模块级 `globalConfig` 还为 ElMessage 等没有当前组件实例的命令式 API 提供默认配置。

[useLocale](packages/hooks/use-locale/index.ts#L21-L54) 默认回退英语，通过路径读取和 `{key}` 插值翻译。[useNamespace](packages/hooks/use-namespace/index.ts#L45-L122) 同时生成 BEM 类名和 CSS 变量名，使运行时类名与主题命名约定一致。

### 5.6 命令式组件与 SSR 防护

Message 等组件并非只做声明式渲染，而是通过 `createVNode`、`render` 和 DOM 挂载手动管理实例，并维护实例分组和关闭逻辑，见 [Message method](packages/components/message/src/method.ts#L129-L191)。在非浏览器环境会返回空操作结果，见 [同文件](packages/components/message/src/method.ts#L194-L225)。

这类服务包含模块级共享状态：安装时保存的 `_context` 和 Message 实例队列并非天然按 Vue App 隔离。API 允许显式传入 `AppContext`，属于现有缓解方式；多应用同页或同进程场景应把上下文隔离作为专项测试对象，而不能默认这些状态已经按应用隔离。Message 源码还明确留下了与 Notification 实现重复的抽象 TODO，见 [method.ts](packages/components/message/src/method.ts#L35-L38)，这是局部复用改进点，不影响总体组件模型判断。

SSR 相关基础设计包括：

- `isClient` 防止服务端访问浏览器 DOM；
- `ID_INJECTION_KEY` 提供可预测的 ID 序列；
- `ZINDEX_INJECTION_KEY` 隔离层级计数；
- 文档构建处理 Teleport 容器 markup。

相关证据：[use-id](packages/hooks/use-id/index.ts#L18-L49)、[use-z-index](packages/hooks/use-z-index/index.ts#L18-L55)、[VitePress postRender](docs/.vitepress/config/index.mts#L93-L110)。

---

## 6. 主题与样式架构

### 6.1 两套样式入口

每个组件通常提供：

- `style/index.ts`：引入基础样式和 Theme Chalk 的 SCSS 源文件；
- `style/css.ts`：引入基础 CSS 和编译后的 `el-*.css`。

Button 的 [SCSS 入口](packages/components/button/style/index.ts#L1-L2) 与 [CSS 入口](packages/components/button/style/css.ts#L1-L2) 是典型例子。依赖组件的样式也在入口中显式声明，使按需引入时样式依赖可随模块图传播。

**组件 JS 入口并不隐式导入这些样式，JS 按需与样式按需是两个相互独立的步骤。** 无论是手工深层导入还是自动导入插件，都需要采用与构建方式匹配的样式策略。

### 6.2 BEM 与 CSS Variables

样式侧通过 SCSS mixins 生成 BEM 选择器，配置包括命名空间、元素/修饰符分隔符和状态前缀，见 [SCSS config](packages/theme-chalk/src/mixins/config.scss#L1-L5) 与 [BEM mixins](packages/theme-chalk/src/mixins/mixins.scss#L60-L115)。

公共变量文件通过 Sass Map 管理颜色、文字、边框、填充、背景等设计令牌，并生成色阶，见 [var.scss](packages/theme-chalk/src/common/var.scss#L12-L96)。暗色主题以 `html.dark` 为作用域覆盖 CSS 变量，见 [dark/css-vars.scss](packages/theme-chalk/src/dark/css-vars.scss#L8-L29)。

这形成了三层定制能力：

1. SCSS 编译期变量和命名空间；
2. CSS Variables 运行时主题；
3. `html.dark` 暗色变量覆盖。

命名空间同时存在于 TS 运行时和 Sass 编译期。ConfigProvider 的说明也要求与 Sass `$namespace` 配合，见 [config-provider-props.ts](packages/components/config-provider/src/config-provider-props.ts#L80-L89)；只修改运行时前缀不会自动重写既有 CSS。

### 6.3 样式构建与 Tree-shaking

[Theme 构建脚本](packages/theme-chalk/buildfile.ts#L30-L103) 执行：

1. 复制 SCSS 源；
2. 并行编译逐组件 SCSS 和暗色变量；
3. 使用 LightningCSS 按浏览器目标压缩；
4. 将产物和源码复制到主包 `theme-chalk`。

普通模块构建与样式入口构建分开：前者启用 tree-shaking，后者关闭 tree-shaking；发布清单又通过 `sideEffects` 白名单保留样式文件，见 [主包 sideEffects](packages/element-plus/package.json#L83-L90)。这是按需加载场景下的重要配套设计。

---

## 7. 构建、产物与发布架构

### 7.1 主构建流程

根 `pnpm build` 进入 [internal/build/buildfile.ts](internal/build/buildfile.ts#L72-L88)：

```mermaid
flowchart LR
    A[清理并创建 dist/element-plus] --> B[生成 IDE helper 元数据]
    A --> C{并行任务}
    C --> D[类型声明]
    C --> E[保留模块 ESM + CJS]
    C --> F[全量 UMD + ESM]
    C --> G[Theme Chalk + 全量 CSS]
    C --> H[package/README/LICENSE/global.d.ts]
    D --> I[类型复制到 es 和 lib]
    E --> I
    F --> J[dist/element-plus]
    G --> J
    H --> J
    I --> J
```

这些并行任务结束后复制类型并清理中间目录。CI 多处为主构建设置 4 GB Node 堆内存，说明完整构建属于资源较重的工程任务；这只是构建资源特征，不代表运行时内存开销。

构建前置依赖来自根 `postinstall`：递归为三个内部工具包建立 unbuild stub、生成版本文件、以 DEV 模式生成空贡献者元数据，见 [根 package.json](package.json#L36-L38)。这使普通主包构建不依赖 GitHub 在线贡献者查询；正式 metadata 包发布前则仍会执行在线生产生成。

### 7.2 保留模块构建

[modules.ts](internal/build/src/tasks/modules.ts#L21-L86) 分别处理普通模块和样式入口：

- 普通源码使用多入口 Rolldown、`preserveModules`、ESM/CJS 双输出和 source map；
- ESM 输出到 `es/*.mjs`，CJS 输出到 `lib/*.js`；
- 主包 dependencies、peer dependencies 和 Vue 相关包作为外部依赖；
- 样式入口独立构建并关闭 tree-shaking。

[build-info.ts](internal/build/src/build-info.ts#L26-L59) 虽定义了 `target = 'es2018'`，但当前它只传入声明生成任务的 `transform.target`；普通模块和全量 JS 任务没有显式设置同一 JS target。因此，**不能仅凭这个常量宣称全部 JS 产物均已按 ES2018 转译，实际语法下限应通过产物检查确认。** CSS 则另有明确的 LightningCSS 浏览器目标。

主题导入还有专门的 [ElementPlusAlias](internal/build/src/plugins/element-plus-alias.ts#L5-L23)：它把 Workspace 的 `@element-plus/theme-chalk` 引用改写为最终主包名下的 `element-plus/theme-chalk` 并标记 external，使发布后的按需样式入口不依赖原 Workspace 包名。

### 7.3 全量构建

[full-bundle.ts](internal/build/src/tasks/full-bundle.ts#L30-L81) 生成：

- `dist/index.full.js` 与压缩版本：UMD，外部化 Vue，浏览器全局名为 `ElementPlus`；
- `dist/index.full.mjs` 与压缩版本：全量 ESM；
- 每种 locale 的 UMD/ESM 及压缩产物。

全量模式只将 peer dependencies 外部化，因此普通 dependencies 会进入全量 bundle；模块化模式则保留这些依赖为消费者安装的外部包，见 [generateExternal](internal/build/src/utils/rolldown.ts#L5-L18)。

### 7.4 类型声明

[types-definitions.ts](internal/build/src/tasks/types-definitions.ts#L23-L57) 使用 Rolldown 与 `rolldown-plugin-dts`：

- 从 TS、TSX、Vue 文件生成声明；
- 开启 Vue 声明支持、并行和 eager 模式；
- 保留模块结构；
- 将同一套声明复制到 ESM/CJS 两个目录。

此外，根 `typecheck` 分成 web、play、node、vite-config、vitest 五类，见 [根 scripts](package.json#L25-L30)，比单一 tsconfig 更贴合浏览器源码、Node 工具和测试环境的差异。

### 7.5 自定义 SupplyValidator 插件

[SupplyValidator](internal/build/src/plugins/supply-validator.ts#L71-L135) 是本项目构建体系中最特殊的部分：

- 使用 Oxc Parser 分析 Vue 编译后的脚本；
- 回读原始 SFC，识别 `defineProps<Type>()` 及其类型导入；
- 推导对应运行时 props 导出名；
- 使用 MagicString 注入导入并替换编译结果中的 props；
- 对 Tooltip、Cascader、Tree 等特殊情况硬编码名称或路径重映射，并排除 Input OTP。

**评价：** 它让类型式 props 与运行时 props 能力共存，但也将构建正确性绑定到源码命名、Vue 编译输出和少量例外清单。该插件应被视为核心编译基础设施，而不是普通构建辅助代码。

### 7.6 发布产物和消费方式

[主包 exports](packages/element-plus/package.json#L30-L90) 对应以下消费模型：

| 消费方式 | 入口/产物 | 说明 |
|---|---|---|
| 全量安装 | `element-plus` 默认导出 + `app.use` | 注册组件和插件，可传全局配置 |
| 按需 ESM | `es/index.mjs`、`es/*` | 保留模块，配合打包器 tree-shaking 和样式入口 |
| CommonJS | `lib/index.js`、`lib/*` | Node/传统 CJS 工具链 |
| 浏览器/CDN | `dist/index.full.js`、压缩版、全量 CSS | UMD；Vue 作为外部全局依赖 |
| 全量 ESM | `dist/index.full.mjs` | 单文件全量模块 |
| 类型 | `es/index.d.ts`、`lib/index.d.ts`、`global.d.ts` | 主入口、深层模块和全局组件类型 |
| IDE 元数据 | `tags.json`、`attributes.json`、`web-types.json` | 构建时从英文 API 文档提取 |
| 主题 | `theme-chalk` CSS 与 SCSS 源 | 预编译或源码定制 |

构建器从文档生成 IDE 元数据，见 [helper.ts](internal/build/src/tasks/helper.ts#L191-L220)。这使文档不仅面向人，也成为工具链元数据来源；相应地，API 表格格式会影响生成结果。

`exports` 还保留了通配符深层路径，兼容性较好，但也意味着很多内部路径可能成为事实上的公共 API，后续调整目录时需要考虑深层导入用户。

### 7.7 版本与发布

- `version.ts` 由安装后脚本生成，且被 Git 忽略，见 [gen-version.ts](scripts/gen-version.ts#L7-L24) 与 [.gitignore](.gitignore#L11-L15)。
- GitHub Release 创建后，发布工作流先运行 Lint 和单元测试，再执行发布，见 [publish-npm.yml](.github/workflows/publish-npm.yml#L3-L45)。
- 发布脚本更新版本和 Git Head、构建主包，再发布主包、ESLint 配置和元数据。
- Nightly 通过定时工作流修改包名并发布，见 [publish-npm-nightly.yml](.github/workflows/publish-npm-nightly.yml#L60-L79) 与 [nightly.sh](scripts/nightly.sh#L1-L5)。
- PR/commit 可通过 `pkg-pr-new` 提供预览包，见 [publish-pr-commit-pkg.yml](.github/workflows/publish-pr-commit-pkg.yml#L37-L66)。
- 正式 NPM 发布成功后，文档工作流安装最新主包、生成元数据、构建并部署文档，见 [publish-docs-deploy.yml](.github/workflows/publish-docs-deploy.yml#L75-L97)。

---

## 8. 开发体验与文档架构

### 8.1 Playground

[play/vite.config.mts](play/vite.config.mts#L43-L80) 将 `element-plus` 及深层路径 alias 到当前源码，并集成 Vue、Vue JSX、组件自动导入和 HTTPS 可选支持。它用于快速手工复现，不需要先构建完整主包。

### 8.2 文档站

文档不是简单静态 Markdown，而是一个可执行的 VitePress/Vue 应用：

- 自定义 Markdown 容器处理 demo、API 表格、标签、提示等，见 [文档 Markdown 插件](docs/.vitepress/config/plugins.ts#L13-L22)；
- Demo 插件读取 Vue 示例，生成 TS/JS 展示源码并挂载实际组件，见 [demo.ts](docs/.vitepress/plugins/demo.ts#L19-L55)；
- Markdown Transform 自动导入示例、追加组件源码/样式/文档链接和贡献者区域，见 [markdown-transform.ts](docs/.vitepress/plugins/markdown-transform.ts#L100-L177)；
- 组件更新日志通过 Vite 虚拟模块注入，见 [component-changelog.ts](docs/.vitepress/plugins/component-changelog.ts#L5-L30)；
- 使用 Crowdin 和 Vue I18n 处理文档多语言；
- 构建时额外生成 `llms.txt` 和 `llms-full.txt`，见 [generate-llms.ts](docs/.vitepress/build/generate-llms.ts#L115-L139)。

开发及 PR 预览通常 alias 到本地源码；正式部署显式设置 `DOC_ENV=production`，使用发布后的最新 NPM 包，见 [文档 Vite alias](docs/.vitepress/config/vite.ts#L49-L66)。这让 PR 验证当前改动、正式文档展示已发布版本两种目标可以分离。

---

## 9. 测试、质量保障与 CI

### 9.1 现有质量层次

| 层次 | 当前实现 | 主要价值 |
|---|---|---|
| 静态规范 | ESLint Flat Config、Prettier、import 排序和限制、JSON/Markdown/Vue 支持 | 统一风格，并约束部分依赖方向 |
| 类型检查 | web/play/node/vite-config/vitest 五个 tsconfig 入口 | 分离浏览器、Node、配置和测试类型环境 |
| 单元测试 | Vitest + Vue Test Utils + jsdom + TSX | 覆盖组件属性、事件、插槽、上下文、交互和工具函数 |
| 测试环境适配 | 全局 ResizeObserver polyfill | 补足 jsdom 浏览器能力 |
| 覆盖率 | V8，text/json-summary/json，PR 变更文件报告 | 提供覆盖情况和变更反馈 |
| SSR | 真实主包构建 + Vue Server Renderer + Puppeteer | 检查大量示例能否完成服务端渲染并放入浏览器页面 |
| 文档构建 | Ubuntu 与 Windows、Node 24；先构建主包和元数据再构建文档 | 同时验证源码、构建工具、示例和跨平台路径 |
| 体积反馈 | compressed-size-action | 比较 JS/MJS/CSS 产物大小 |
| 产物差异 | 对比最新 NPM tarball 与本地构建，生成 PR 评论 | 发现新增/缺失发布文件 |
| 提交约束 | Husky + lint-staged + commitlint | 提交前格式化/Lint，统一 Conventional Commit |
| CI 兼容性 | 单元测试覆盖 Node 22.13、24、26 | 验证开发工具链的 Node 版本兼容性 |

核心配置：[vitest.config.mts](vitest.config.mts#L5-L26)、[vitest.setup.ts](vitest.setup.ts#L1-L7)、[单元测试工作流](.github/workflows/test-unit.yml#L19-L47)、[文档构建工作流](.github/workflows/pr-docs-build.yml#L17-L76)。

### 9.2 SSR 测试的真实边界

[ssr-testing/demo.spec.puppeteer.tsx](ssr-testing/demo.spec.puppeteer.tsx#L31-L68) 对每个示例执行：

1. 创建 Vue 应用并安装构建后的 Element Plus；
2. 提供 ID 和 z-index 上下文；
3. `renderToString`；
4. 将 HTML 注入 Puppeteer 页面；
5. 以 `expect(true).toBe(true)` 结束。

因此它主要能捕获**导入、渲染或浏览器步骤抛出的异常**，不能证明：

- 输出 HTML 内容正确；
- 客户端 Hydration 成功且无 mismatch；
- Teleport、焦点、弹层和键盘交互正确；
- 浏览器控制台没有错误；
- 视觉效果或可访问性没有回归。

本次检查的 GitHub Actions 中也未发现 Playwright/Cypress 或 axe 的 CI 入口；该结论仅限当前工作流配置，不排除组件单测覆盖了个别可访问性行为。

### 9.3 报告型信号与硬门禁

- 覆盖率配置未看到项目自定义 `thresholds`，工作流主要生成变更文件报告，见 [test-coverage.yml](.github/workflows/test-coverage.yml#L39-L45)。
- 文件差异脚本生成 `diff.txt`，后续生成表格和评论；超过阈值会显示提醒，但未在脚本中显式失败，见 [build-table.ts](scripts/build-table.ts#L36-L54)。
- 包体积工作流生成压缩体积评论，适合观察趋势；是否阻断合并还取决于 GitHub 分支保护等仓库外配置，当前源码不能证明。

这些机制仍有价值，但应准确理解为**反馈和审查辅助**，不能全部等同于自动质量门禁。

---

## 10. 架构优势

1. **交付模型完整。** ESM/CJS/UMD、全量/按需、类型、SCSS/CSS、locale 和 IDE 元数据均有明确产物。
2. **公共组件模式统一。** 安装器、实例类型、样式入口和测试目录降低新组件的学习成本。
3. **复用方式符合 Vue 3。** Composables 与 Provide/Inject 用于表单、全局配置、浮层、ID 和层级，不依赖额外全局状态框架。
4. **样式和逻辑解耦但保持映射。** BEM 与 CSS Variables 在 TS/SCSS 两侧使用一致命名，按需样式依赖显式声明。
5. **构建与文档深度联动。** 文档示例可执行，API 文档可生成 IDE 元数据，PR 可输出文档和预览包。
6. **依赖方向已有部分防护。** ESLint 限制底层包引用组件和构建工具，并统一 Lodash 入口。
7. **CI 覆盖面较广。** 多 Node 版本、跨平台文档、SSR、覆盖率、体积和发布文件差异都有自动化入口。
8. **依赖供应链管理有细节。** pnpm catalog、overrides、patch、最小发布时间策略和锁文件共同控制外部依赖。

---

## 11. 风险与改进建议（按优先级）

### P1：把 SSR 冒烟升级为 SSR + Hydration 验证

**事实依据：** 当前唯一结束断言为恒真，见 [SSR 测试](ssr-testing/demo.spec.puppeteer.tsx#L60-L68)。

**建议：**

- 至少断言服务端 HTML 非空并包含目标组件标志；
- 在浏览器端实际挂载/Hydrate，而不仅是 `innerHTML` 注入；
- 捕获 `pageerror`、console error 和 Vue Hydration 警告并使测试失败；
- 对 Teleport、ID、z-index、弹层和焦点组件增加专项用例；
- 优先采用目标明确的行为断言，避免仅依赖大面积 HTML 快照。

**验收结果：** 服务端输出错误、ID 不一致、Hydration mismatch 或浏览器运行异常能够使 CI 失败。

### P1：增加“已构建主包”的消费者烟雾测试

**原因：** 单元测试大多直接引用源码，SSR 使用全量安装；它们不能完全覆盖 exports 映射、深层 ESM/CJS、类型解析、CSS 路径和 tree-shaking。

**建议：** 构建后以一个最小外部夹具验证：

- Node ESM 与 CJS 主入口导入；
- 典型按需组件及样式路径；
- TypeScript 对主入口和深层入口的解析；
- 一个小型 Vite 应用的 tree-shaking 结果；
- UMD + CDN 场景的最小渲染。

可评估 publint、Are The Types Wrong 等工具，但应以当前发布兼容目标为准，不必为追求工具“全绿”破坏历史导入路径。

### P2：为自定义 props 构建转换建立专项回归测试

**事实依据：** [SupplyValidator](internal/build/src/plugins/supply-validator.ts#L71-L135) 依赖 AST、原始 SFC 文本、命名推导和硬编码例外。

**建议：**

- 为普通类型式 props、泛型、默认值、特殊名称和排除组件建立 fixtures；
- 断言转换后的运行时 props、默认值和校验行为；
- 验证 source map 和 ESM/CJS 输出；
- 将 Vue 或 Rolldown 升级与这组测试绑定；
- 长期可研究减少命名推导和硬编码重映射，但不必立即替换可用方案。

### P2：校正内部包依赖清单，强化边界可见性

**事实依据：** [hooks 的 package.json](packages/hooks/package.json#L11-L23) 未声明 utils/constants/locale，但源码实际引用它们，例如 [use-locale](packages/hooks/use-locale/index.ts#L1-L7) 和 [use-id](packages/hooks/use-id/index.ts#L1-L4)。根 Workspace 的依赖和 alias 使当前开发可工作。

**影响判断：** 主包统一发布降低了消费者直接受影响的可能性，但会削弱内部包独立分析、独立测试和未来拆包能力。

**建议：**

- 对齐内部包的源码 imports 与 manifest；
- 增加自动一致性检查，而不仅依靠 code review；
- 继续保留现有 ESLint 层级约束，并关注组件层循环依赖；
- 明确哪些包是“仅供源码组织”，避免将非独立发布包误认为稳定公共包。

### P2：统一版本生成时机和预览包版本口径

当前版本链有三个有证据的边界：

1. 根 `pnpm build` 本身不刷新被 Git 忽略的 `version.ts`，正式流程依靠安装、版本更新和构建的执行顺序保持一致；
2. PR/commit 预览先构建，再只把 `dist/element-plus/package.json` 改成最新 Release 版本，因此运行时 `version`、全量 banner 和 IDE helper 仍可能来自源清单的 `0.0.0-dev.1`，见 [预览包工作流](.github/workflows/publish-pr-commit-pkg.yml#L34-L58)；
3. [gen-version.ts](scripts/gen-version.ts#L7-L13) 会移除 tag 前导 `v`，而 [update-version.ts](scripts/update-version.ts#L31-L43) 原样写入 `TAG_VERSION`。不带 `v` 的 tag 不受影响，带 `v` 时才存在规范化差异。

**建议：** 用一个共享版本解析函数统一去 `v`、写清单、生成运行时版本和 helper/banner；PR 预览应在构建前确定版本，而不是构建后只改清单。增加断言，确保 `package.json`、运行时 `version`、banner 和 IDE 元数据口径一致。

### P2：减少组件清单的非预期漂移，同时保留白名单语义

新增组件涉及组件聚合入口、全量安装列表、主题总入口、全局类型和文档导航等多个位置。生成脚本目前会更新组件聚合入口和全局类型，见 [gc.sh](scripts/gc.sh#L108-L115)，但全量组件列表和主题总入口仍有独立清单，例如 [component.ts](packages/element-plus/component.ts#L1-L229) 与 [主题 index.scss](packages/theme-chalk/src/index.scss#L1-L116)。

**建议：**

- 将组件元信息作为单一来源，生成或校验需要同步的清单；
- 若保留手写以控制公共 API，则在 CI 按明确规则检查“源码目录—导出—安装—样式—全局类型—文档”，而不是机械要求所有列表相等；
- 分别维护公共导出白名单和全量注册白名单。Overlay、VirtualList 等现有差异说明“可导入但不全局注册”是有意语义，不应被一致性工具误报。

### P3：将关键质量报告逐步转化为预算门禁

- 为核心 hooks/utils 和变更组件设置覆盖率基线，避免一开始追求全库统一高阈值；
- 对全量 JS/CSS、关键按需组件设置体积预算，超限要求说明；
- 对意外新增/删除发布文件提供可选严格模式；
- 为文档增加显式类型检查入口，先基线化存量问题，再阻止新增错误。

这些门禁应渐进引入，避免历史债务导致 CI 长期红色后被忽略。

### P3：提高发布脚本的抗变更能力

[Nightly 脚本](scripts/nightly.sh#L1-L5) 使用固定文本和固定行号 `sed` 修改包名并删除发布脚本片段，后续脚本重构容易造成误改，宜改成显式参数或独立发布入口。正式三包按主包、ESLint 配置、metadata 顺序发布且没有跨包事务；metadata 还需要在线 GitHub 数据，后续失败不会回滚先前包。建议发布前尽量完成所有可失败的生产构建与校验，并记录部分发布后的恢复流程。

---

## 12. 建议演进顺序

### 第一阶段：不改架构，补验证

1. 修正 SSR 恒真断言，加入 Hydration 和浏览器错误捕获；
2. 增加构建后主包的 ESM/CJS/类型/按需样式消费测试；
3. 为 SupplyValidator 建立最小 fixture 测试集。

### 第二阶段：补一致性治理

1. 对齐内部包 manifests 和真实 imports；
2. 统一正式版、预览包的版本生成时机和输出口径；
3. 对组件导出、安装、主题和全局类型做带白名单语义的一致性校验；
4. 将覆盖率、体积和产物差异中最重要的指标转为适度门禁。

### 第三阶段：根据真实痛点局部演进

只有在构建速度、维护成本或公共 API 问题有数据支撑时，再考虑：

- 简化 props 双模型与自定义转换；
- 梳理 Popper/Floating 两类浮层能力的长期边界；
- 缩小通配符深层 exports 带来的隐性公共 API；
- 对高耦合复杂组件做局部拆分，而非全库统一重写。

---

## 13. 结论

Element Plus 当前架构的核心不是某一个打包器或目录结构，而是以下组合：

- **统一组件契约与安装模型；**
- **Composables/Provide-Inject 驱动的跨组件能力复用；**
- **逻辑、主题、文档和元数据相互连接；**
- **单主包、多格式、多消费方式的发布体系；**
- **高度自动化但也高度依赖约定的构建工具链。**

整体设计成熟且适合项目规模。短期最高收益不是调整 Monorepo 或替换 Vue 组件模型，而是提高验证强度：**让 SSR 测试真正验证 Hydration，让发布产物在消费者视角被测试，让自定义构建规则和注册清单具有自动一致性保障。**

---

## 附录 A：本次核查范围

重点阅读了：

- Workspace、依赖、TypeScript、ESLint 和根脚本配置；
- 主入口、安装器、Button、ConfigProvider、Message、Form、Popper 及关键 hooks；
- Theme Chalk 的变量、BEM、暗色主题和构建脚本；
- Rolldown 模块、全量包、类型、主题、helper 和自定义插件任务；
- Vitest、SSR、GitHub Actions、NPM/Nightly/PR 包和文档部署流程；
- Playground、VitePress、Markdown/Demo/元数据插件。

## 附录 B：验证状态

本次只执行了用于记录快照的只读 Git 命令：

```text
git rev-parse --short HEAD
git branch --show-current
git status --short
```

结果为 `d951b0cce`、`dev`，开始分析时工作区无变更。

**未运行：** `pnpm install`、`pnpm build`、`pnpm lint`、`pnpm typecheck`、`pnpm test`、`pnpm test:ssr`、`pnpm docs:build`。因此本报告不声明这些检查当前通过，也不提供性能、覆盖率或产物体积的实测数值。

# `<collection>` 组件源码分析报告

## 一、功能逻辑

`collection` 是一套**通用的"容器—子项"收集基础设施**（并非最终用户组件，而是被其他组件复用的底层机制）。它提供 `createCollectionWithScope(name)` 工厂，按命名空间动态创建一对 `El<Name>Collection`（容器）与 `El<Name>CollectionItem`（子项）组件，并在容器内向后代注入 `itemMap`/`getItems`/`collectionRef`，使父组件能够收集并有序访问其下所有子项 DOM 与属性（典型用途：菜单/下拉/列表项排序、键盘导航、计数等）。

- **对外 API**：本包不导出可配置 props 的组件，核心导出为：
  - `createCollectionWithScope(name)`：返回 `{ COLLECTION_INJECTION_KEY, COLLECTION_ITEM_INJECTION_KEY, ElCollection, ElCollectionItem }`。
  - `COLLECTION_ITEM_SIGN`（`data-el-collection-item`）：子项 DOM 上挂载的标识属性，用于容器在 DOM 中定位并排序子项。
  - 类型 `ElCollectionInjectionContext` / `ElCollectionItemInjectionContext`（`tokens.ts`）。
- **上下游调用关系**：
  - 依赖 Vue 的 `provide`/`inject`/`ref`/`onMounted`/`onBeforeUnmount` 与 `InjectionKey`。
  - `ElCollectionItem` 通过 `inject(COLLECTION_INJECTION_KEY)` 获取容器注入，并在 `onMounted` 时把自身 DOM（`collectionItemRef`）与 `attrs` 注册进容器的 `itemMap`；`onBeforeUnmount` 时注销。
  - 被 `roving-focus-group`（`roving-focus-group/src/roving-focus-group.ts`）通过 `createCollectionWithScope('RovingFocus')` 创建可聚焦项集合；被 `dropdown`（`dropdown/src/dropdown-item-impl.vue` 直接引用 `COLLECTION_ITEM_SIGN`）用于收集下拉项。属于 Select/Dropdown/Menu 等有"项集合"需求组件的公共基座。

## 二、技术架构与实现设计

### 1. `tokens.ts`（类型定义）
- `CollectionItem<T>`：`{ ref: HTMLElement | null } & T`——子项记录（DOM 引用 + 透传属性）。
- `ElCollectionInjectionContext`：`{ itemMap: Map<HTMLElement, CollectionItem>, getItems, collectionRef }`。
- `ElCollectionItemInjectionContext`：`{ collectionItemRef }`。

### 2. `collection.vue` / `collection-item.vue`（占位组件）
- 两个 `.vue` 均为极简 `<slot />` 渲染器，且 `inheritAttrs: false`（避免把容器/子项上的属性误落到根节点）。`collection-item.vue` 显式 `name: 'ElCollectionItem'`，但真正的组件身份由工厂 `Object.assign` 覆盖。

### 3. `collection.ts`（核心工厂 `createCollectionWithScope`）
- 以 `name` 生成 `COLLECTION_NAME`、注入 key（`Symbol`，保证命名空间隔离），避免不同功能（如 RovingFocus 与 Dropdown）的 collection 互相干扰。
- `ElCollection`（`Object.assign(Collection, { name, setup })`）：
  - `setup` 内维护 `collectionRef`（`ref<HTMLElement>`）与 `itemMap`（`new Map()`）。
  - `getItems`：先 `querySelectorAll('[data-el-collection-item]')` 得到**DOM 文档顺序**节点数组；再把 `itemMap.values()` 依据各自 `ref` 在 `orderedNodes` 中的索引排序返回——实现"逻辑集合按视觉 DOM 顺序排序"，对键盘导航/顺序遍历至关重要。
  - `provide(COLLECTION_INJECTION_KEY, { itemMap, getItems, collectionRef })`。
- `ElCollectionItem`（`Object.assign(CollectionItem, { name, setup })`）：
  - `inject(COLLECTION_INJECTION_KEY, undefined)!`（要求必须处于某 collection 容器内）。
  - 再 `provide(COLLECTION_ITEM_INJECTION_KEY, { collectionItemRef })`（供更深层子组件访问自身 ref）。
  - `onMounted`：把 `{ ref: collectionItemEl, ...attrs }` 写入 `itemMap`（key 为 DOM 元素）。
  - `onBeforeUnmount`：从 `itemMap` 删除自身，防止内存泄漏与脏数据。

### 4. `test-helper/index.ts`（测试辅助）
提供 `TestCollection` 与两个简易子组件 `CollectionChildComponent`/`CollectionItemChildComponent`，仅用于单元测试验证收集机制。

## 三、逻辑严密性评估

- **正确性**：`itemMap`（以 DOM 为 key） + `getItems` 中按 DOM 顺序排序的设计，正确解决了"响应式集合中 Map 迭代顺序不等于视觉顺序"的问题，是键盘/方向键导航可靠的前提。`onMounted` 注册 + `onBeforeUnmount` 注销保证集合随生命周期一致。
- **边界处理**：
  - `inject(..., undefined)!` 在子项缺失父容器时会因 `!` 抛错，属"约定式强约束"——子项必须置于 collection 内（符合使用约定，但缺少开发期友好告警）。
  - `getItems` 在 `collectionRef` 为空时直接返回 `[]`，不会崩溃。
  - 命名空间化 `Symbol` key 隔离不同 collection 实例，避免全局污染。
- **潜在问题**：
  - `getItems` 每次调用都执行 `querySelectorAll` + `indexOf` 排序，多子项且高频调用（如每次按键）时算法复杂度为 O(n²)（`indexOf` 对内层遍历），对超大集合（数百项）可能有性能损耗；但对菜单/下拉等常规规模可接受。
  - `itemMap` 以 DOM 元素为 key：若同一 DOM 因 `v-for` key 复用导致元素重用时，注册/注销由挂载/卸载钩子保证，逻辑自洽；但 SSR 场景 `onMounted` 不执行则集合为空（通常 collection 用于交互组件，SSR 影响有限）。
  - `test-helper` 目录尽管位于 `src` 同级的 `test-helper`，不属于 `__tests__`，按任务要求已一并纳入分析，但它是测试设施，不应被生产导入。
- **结论**：这是一个设计精良、命名空间隔离、顺序可靠的基础收集机制，被多个上层组件复用；主要可优化点为 `getItems` 的排序性能与缺失父容器时的开发期提示，整体无需修改。

## 附：分析文件清单

- `packages/components/collection/index.ts`
- `packages/components/collection/src/collection.ts`
- `packages/components/collection/src/collection.vue`
- `packages/components/collection/src/collection-item.vue`
- `packages/components/collection/src/tokens.ts`
- `packages/components/collection/test-helper/index.ts`
- （无 style 目录：该基础设施组件不产出自身样式）
- （被使用方：`roving-focus-group/src/roving-focus-group.ts`、`dropdown/src/dropdown-item-impl.vue`）

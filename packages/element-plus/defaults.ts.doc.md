# `packages/element-plus/defaults.ts` 源码分析报告

## 一、功能逻辑
`defaults.ts` 组装 **Element Plus 默认安装器**：合并 `component.ts`（普通组件列表）与 `plugin.ts`（插件列表）为 `Plugin[]`，经 `makeInstaller` 生成默认导出的安装器实例。

- **上下游**：依赖 `./make-installer`、`@element-plus/components`（component.ts 与 plugin.ts）；被 `index.ts` 作为默认导出与 `install`/`version` 来源。
- **设计模式**：清单聚合 + 工厂实例化。

## 二、技术架构与实现
```ts
import { makeInstaller } from './make-installer'
import Components from './component'
import Plugins from './plugin'
export default makeInstaller([...Components, ...Plugins])
```
- 把组件清单（约 110+ 组件）与插件清单（6 个）摊平为一个数组，交给 `makeInstaller` 处理。
- 这是全库「主入口 = 所有组件 + 插件」的定义点。

## 三、逻辑评估
- **正确性**：数组合并 + 工厂调用正确；类型 `Plugin[]` 与 `makeInstaller` 入参一致。
- **维护点**：新增组件需同步 `component.ts` 的 import 与数组（有脚本/约定保证）。
- **结论**：实现正确、是安装器装配的标准做法，无需修改。

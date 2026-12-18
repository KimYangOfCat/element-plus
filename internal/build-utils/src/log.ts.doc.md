# `internal/build-utils/src/log.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **构建过程日志与命令执行包装**：`errorAndExit` 用于致命错误退出，`execCommand` 用于给任意异步任务包裹计时与彩色日志，统一构建输出的可观测性。

- **上下游**：被 `build/buildfile.ts`、`build/src/tasks/*`、`metadata/contributor.ts` 等几乎所有脚本用于包裹任务并打印耗时。
- **设计模式**：装饰器式命令包装（AOP 计时 + 日志切面）。

## 二、技术架构与实现设计
- `type Awaitable<T> = Promise<T> | T`：兼容同步/异步任务。
- `errorAndExit(err)`：`consola.error` 打印后 `process.exit(1)` 立即退出（返回类型 `never`）。
- `execCommand(fnc, overrideName?)`：
  - 用 `styleText('cyan', ...)` 给命令名上色；优先用 `overrideName`，否则用函数名 `fnc.name`。
  - `performance.now()` 记录起止，计算耗时；`<1000ms` 显示 `xx.xxms`，否则 `x.xxs`。
  - 成功打印带品红耗时的结束日志；异常经 `catch` 转入 `errorAndExit`（进程退出 1）。

## 三、逻辑严密性评估
- **正确性**：计时与日志逻辑正确；`fnc.name` 在任务为具名函数/箭头函数赋值时可用，若传入匿名箭头（如 `() => buildModules`）则 `fnc.name === ''`，此时会显示空青色名——但 `buildfile.ts` 中多数任务都显式传入 `overrideName`，规避了该问题。
- **边界**：`execCommand` 的 `fnc` 若本身已捕获错误仅 `return` 而不抛出，则错误被吞、流程继续，符合“包装即日志”的语义；真正的致命错误依赖抛出后由 `catch` 退出。
- **潜在问题**：`errorAndExit` 直接 `process.exit(1)` 不会执行任何清理/flush，构建中已写入的异步 I/O 可能未落盘；在 CI 中一般可接受。另 `styleText` 为 Node ≥ 20.12 的 `node:util` API，需运行环境满足，否则构建会崩溃——属环境约束。
- **结论**：实现正确、实用；仅需注意 Node 版本与 `fnc.name` 匿名场景，整体无需修改。

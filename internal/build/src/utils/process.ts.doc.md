# `internal/build/src/utils/process.ts` 源码分析报告

## 一、功能逻辑
本文件提供 **子进程命令执行封装 `run`**，用于在 Node 构建脚本中调用其它 npm/pnpm 脚本或 CLI（如 `pnpm run -C packages/theme-chalk build`），并把进程退出码映射为 Promise 的成功/失败，便于在 `async` 构建流程中以 `await` 串/并行执行外部命令。

- **上下游**：被 `buildfile.ts` 的 `buildStyle()`（`run('pnpm run -C packages/theme-chalk build')`）调用；是构建链跨脚本协作的桥梁。
- **设计模式**：基于 `child_process.spawn` 的 Promise 化封装（回调 → Promise）。

## 二、技术架构与实现设计
- `run(command, cwd = projRoot)`：用 `command.split(' ')` 得到 `[cmd, ...args]`；`consola.info` 打印绿色命令串（`styleText('green', ...)`）。
- `spawn(cmd, args, { cwd, stdio:'inherit', shell: process.platform === 'win32' })`：`stdio:'inherit'` 让子进程直接复用父进程的标准流；Windows 下用 `shell:true` 以支持 `pnpm run` 之类复合命令。
- 注册 `app.on('close', code => {...})`：进程退出时 `removeListener('exit', onProcessExit)`；`code===0` 则 `resolve()`，否则 `reject(new Error('Command failed...'))`。
- `process.on('exit', onProcessExit)`：`onProcessExit = () => app.kill('SIGHUP')`，保证父进程退出时子进程被终止，避免孤儿进程。返回 `new Promise`。

## 三、逻辑严密性评估
- **正确性**：退出码语义正确（0 成功、非 0 失败 reject）；`stdio:'inherit'` + `shell` 适配跨平台；`exit` 时 `kill` 子进程防止泄漏，逻辑严密。
- **边界**：⚠️ `command.split(' ')` 按空格简单切分，若命令参数含带空格的路径（如 `pnpm run -C "packages/foo bar" build`）会被错误切分——但当前调用（`pnpm run -C packages/theme-chalk build`）无空格参数，故安全。属于对简单命令格式的隐含约束。
- **潜在问题**：`spawn` 的 `args` 若为空数组（命令无参数），Windows `shell:true` 下通常仍正常。错误对象仅含命令与退出码，缺乏 stderr（因 `inherit` 未捕获），排错时需看控制台输出——可接受。
- **结论**：实现正确、跨平台稳健，是构建链执行外部脚本的可靠封装；仅需留意参数含空格的边界，当前无碍。

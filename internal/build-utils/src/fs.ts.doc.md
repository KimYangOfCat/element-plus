# `internal/build-utils/src/fs.ts` 源码分析报告

## 一、功能逻辑
本文件提供两个 **文件系统辅助函数**，用于构建过程中安全地写 JSON 与按需创建目录。

- **上下游**：被 `internal/metadata/src/contributor.ts`（`ensureDir` + `writeJson`）等脚本使用；属于 `@element-plus/build-utils` 公共工具，被多脚本引用。
- **设计模式**：小而专的纯工具函数（单一职责）。

## 二、技术架构与实现设计
- `writeJson(path, data, spaces = 0)`：用 `JSON.stringify(data, undefined, spaces)` 序列化后，以 `utf-8` 经 `fs/promises.writeFile` 写出。`spaces` 控制缩进（默认紧凑 0）。
- `ensureDir(path)`：先 `existsSync` 判断，不存在才 `mkdir(path, { recursive: true })` 递归创建。返回 `Promise`（异步），避免重复建目录报错。

## 三、逻辑严密性评估
- **正确性**：两个函数行为正确。`writeJson` 的 `undefined` replacer 表示对键不做过滤，`spaces` 默认 0 生成单行紧凑 JSON，适合产物文件。
- **边界**：`ensureDir` 用同步 `existsSync` + 异步 `mkdir`，在并发调用同一路径时仍安全（`mkdir recursive` 已存在会 reject？Node 中已存在目录抛 `EEXIST` 错误）。⚠️ 此处存在潜在竞态：两个并发 `ensureDir` 同时通过 `existsSync` 判断“不存在”后，其中一个 `mkdir` 成功、另一个因目录已存在而抛 `EEXIST`。当前使用场景（构建串行/单路径）未触发，但严格来说应改为 `mkdir(..., { recursive: true })` 并吞掉 `EEXIST`，或先 `mkdir` 再忽略已存在错误，才更健壮。
- **潜在问题**：`writeJson` 未保证父目录存在，若 `path` 含不存在的父级会抛 `ENOENT`；调用方需自行 `ensureDir`。职责分离合理，但调用点需注意顺序。
- **结论**：实现基本正确，仅 `ensureDir` 的并发健壮性有微小改进空间；当前可用，无需强制修改。

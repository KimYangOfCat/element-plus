# `scripts/build-table.ts` 源码分析报告

## 一、功能逻辑
`build-table.ts` 是一个 **CI 辅助脚本**：读取 `tmp/diff.txt`（构建产物 diff 列表，每行 `source:filename`），解析为「新增/移除」状态表（Markdown 表格），并在变更文件数超过 `THRESHOLD`（默认 40）时追加警告提示，最终写入 `tmp/diff.md`，用于 PR 评论展示产物变更清单。

- **上下游**：纯 Node 脚本（`fs/promises`、`path`），由 CI 流水线调用；输入 `tmp/diff.txt`、输出 `tmp/diff.md`。
- **设计模式**：文本解析 + Markdown 生成。

## 二、技术架构与实现
- `threshold = Number(process.env.THRESHOLD) || 40`。
- 读取 diff 文本 → `split('\n')` → `trim` → 过滤空行 → `split(':')` 得 `[source, filename]`。
- 空列表 → 输出空字符串。
- 否则 `reduce` 构造 Markdown 表格：每行 `|filename|status|`，状态由 `source` 是否以 `./dist` 开头决定（是→Added 🟢，否→Removed ⛔️）。
- 前缀「Total changed files」+ 超阈值警告 + `<details>` 折叠 + 生成署名。
- 写入 `tmp/diff.md`。

## 三、逻辑评估
- **正确性**：解析与表格生成正确；阈值判断简单有效。
- **边界**：空 diff 直接输出空；`process.env.THRESHOLD` 非数字时 `Number(...)` 为 NaN → `NaN || 40` → 40，兜底正确。
- **潜在局限**：`split(':')` 假设 filename 不含 `:`（路径在 Windows 可能含 `C:`），存在误分割风险；属 CI 脚本小瑕疵。
- **结论**：实现正确、满足 CI 展示需求，无需修改（注意路径含冒号的小隐患）。

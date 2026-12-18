# `internal/build-constants/src/repo.ts` 源码分析报告

## 一、功能逻辑
本文件定义 Element Plus **GitHub 仓库元信息常量**，供需要访问仓库 URL、拼接文档链接或调用 GitHub API 的内部工具（主要是 `metadata/contributor.ts` 的贡献者抓取脚本）使用。

- **上下游**：被 `internal/metadata/src/contributor.ts` 引用，用于构造 GraphQL 查询的 `owner/name/branch`。
- **设计模式**：常量配置中心，与 `pkg.ts` 同源同构。

## 二、技术架构与实现设计
导出 4 个常量：
- `REPO_OWNER = 'element-plus'`：仓库所有者。
- `REPO_NAME = 'element-plus'`：仓库名。
- `REPO_PATH = 'element-plus/element-plus'`：由前两者拼接的 `owner/name` 路径。
- `REPO_BRANCH = 'dev'`：贡献者统计所基于的分支（历史提交查询锚点）。

均为编译期字符串常量。

## 三、逻辑严密性评估
- **正确性**：常量与公开仓库一致，`REPO_PATH` 拼接逻辑正确。
- **边界**：`REPO_BRANCH` 硬编码为 `dev`，若主分支更名或统计需基于 `main`，需手动更新；属预期配置。
- **潜在问题**：无。
- **结论**：正确、稳定的仓库常量，无需修改。

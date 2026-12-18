# `internal/metadata/src/contributor.ts` 源码分析报告

## 一、功能逻辑
本文件是 **贡献者元数据生成脚本**：通过 GitHub GraphQL API 按组件维度抓取每个组件相关目录（`packages/components/<c>`、`packages/theme-chalk/src/<c>.scss`、`docs/examples/<c>`、`docs/en-US/component/<c>.md`）的提交历史，统计每位贡献者的提交次数，输出 `internal/metadata/dist/contributors.json`。被 `postinstall`（`pnpm run -C internal/metadata dev`）及手动运行调用。

- **上下游**：被 root `postinstall` 的 `pnpm run -C internal/metadata dev` 调用；依赖 `@element-plus/build-utils`（`ensureDir`/`errorAndExit`/`projRoot`/`writeJson`）、`@element-plus/build-constants`（`REPO_*`）；运行时需 `GITHUB_TOKEN` 环境变量与 `octokit`。
- **设计模式**：分页游标抓取（cursor pagination）+ 分块（chunk）限流 + 统计聚合。

## 二、技术架构与实现设计
- 类型：`FetchOption`（含 `after` 游标）、`ApiResult`（含 `pageInfo`/`nodes`）、`ApiResponse`（`repository.object` 下 `path0..pathN`）、`ContributorInfo`（login/name/email/avatar/count）。
- `fetchCommits(options)`：构造 GraphQL 查询，对 `REPO_BRANCH` 的 `Commit` 按每个 `option.path` 取 `history`（含 `after` 游标），字段含 `oid`/`author{avatarUrl,date,email,name,user{login}}` 与 `pageInfo`。调用 `octokit.graphql`，返回 `Record<index, ApiResult>`（以数字下标映射 `options` 顺序）。
- `calcContributors(commits)`：按 `author.user?.login` 聚合，无 login 跳过；累计 `count`，按 `count` 降序返回。
- `getContributorsByComponents(components)`：为每个组件展开 4 个 `FetchOption`；`do...while` 循环：抓取 → 把各结果 `nodes` 按 `options[i].key` 追加到 `commits[component]` → 用 `pageInfo.hasNextPage/endCursor` 更新 `after` 并过滤掉无下一页的项 → 直到 `options` 为空（全部翻页完成）。最后 `mapValues(commits, nodes => calcContributors(uniqBy(nodes, 'oid')))`（按 commit oid 去重再统计）。
- `getContributors()`：校验 `GITHUB_TOKEN`；`glob('*', { onlyDirectories:true })` 列 `packages/components` 下组件目录；`chunk(components, 10)` 每批并发抓取并合并结果。
- `main()`：`ensureDir(dist)`；若 `DEV` 环境变量且 `pathDest` 已存在则直接返回（开发缓存），否则 `getContributors().catch(errorAndExit)`；`writeJson(pathDest, contributors)`。文件末尾 `main()` 立即执行。

## 三、逻辑严密性评估
- **正确性**：游标分页逻辑正确——每轮用上一轮 `endCursor` 续拉，直到所有 path 的 `hasNextPage` 为 `false`；`Object.values(results).entries()` 与 `options` 下标对齐，保证结果归到正确组件。`uniqBy(nodes,'oid')` 去重避免跨多 path 同一 commit 重复计数。分块 10 个组件一批控制单次 GraphQL 的 `pathN` 数量，规避查询过大。
- **边界**：⚠️ `fetchCommits` 返回用 `Object.fromEntries` 重建为数字键映射，依赖 `response.object` 的键名恰为 `path0..pathN` 且与 `options` 顺序一致——`graphql` 响应键即模板里的 `path${index}`，成立。⚠️ `octokit` 在模块顶层 `new Octokit({ auth: GITHUB_TOKEN })` 即实例化，若 `GITHUB_TOKEN` 缺失会在构造时（而非 `getContributors` 的显式校验处）先出问题；但 `getContributors` 仍会抛 `GITHUB_TOKEN is empty` 兜底（实际 `Octokit` 构造时 token 为 `undefined` 不一定抛错，仅请求时 401）。错误信息与 `DEV` 缓存路径配合，开发态不重复请求，合理。
- **潜在问题**：1) `chunk(components, 10)` 每批 `getContributorsByComponents` 内部对所有 4×10=40 个 path 串行翻页（`await fetchCommits` 在 `do...while` 内逐轮串行），大仓库可能慢但正确。2) 仅统计 `REPO_BRANCH=dev` 分支历史，其它分支贡献不计。3) `main()` 在 `DEV` 且文件已存在时 `return` 但 `contributors` 变量未赋值即跳过 `writeJson`——此处直接 `return`（函数返回 `undefined`），不会写空文件，符合“缓存命中”意图；但 `return` 的是 `main` 函数内的 Promise，外层 `main()` 调用不关心返回值，正确。4) `process.env.DEV` 作真值判断——任意非空字符串（如 `"false"`）都会被视为 truthy，但工程上一般用 `DEV=1`/`DEV=true`，可接受。
- **结论**：实现正确、分页与去重逻辑严密，是贡献者墙数据的可靠生成器；仅 token 实例化时机与 `DEV` 字符串真值判定有微小瑕疵，整体无需修改。

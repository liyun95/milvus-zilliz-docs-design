# TOC-WP2 Shadow Mode 影子比对引擎与 Fetch 旁路接入

**依赖**　[TOC-WP1](./TOC-WP1-toc-schema-validator-and-exporter.md)　**状态**　[比对引擎 #2326](https://github.com/zilliztech/zdoc/pull/2326) 已交付。[#2386](https://github.com/zilliztech/zdoc/pull/2386) 后 Git TOC 跳过此旁路。连续 3–5 天的历史比对结果尚未在本卡归档。

## 迁移期目标

下文记录切流前的目录比对流程。当前 Git 发布器的 shadow 验收见 [WP4](./TOC-WP4-single-push-router-and-incremental-publish.md)。

交付 `packages/docs-tooling/src/toc/core/shadow-compare.ts`、`pnpm docs-tooling toc shadow-compare` CLI，提交由 `toc export-feishu` 生成并审校通过的初始 `toc/{en,zh-CN}/guides/` 基线文件，并将只读旁路影子比对接入 `.github/workflows/_assemble-guides.yml`。在不改变现网权威发布路径的前提下，每次生产 Fetch 自动比对 6 项规范化产物并产出结构化 `toc-shadow-diff.json` 报告，直至达到 **连续 3–5 天生产 Fetch Diff = 0** 的切流退出门槛。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 3 技术设计 | [13 §4、§6.1–§6.2、§7.1](../../design/13-git-toc-and-pure-git-fetch.md) | 6 项规范化对比轴、`TOC_SHADOW_DIFF_NONZERO` 告警协议与 3–5 天 0-diff 退出条件 |
| Guides 组装工作流与侧边栏脚本 | `zdoc:.github/workflows/_assemble-guides.yml`、`scripts/docs-workflow/generate-guides-sidebars.js` | 找到最准确的旁路挂载点（紧接 `publish-group --stage publish` 之后，读写均不触碰 `dev` 写路径） |
| 现网侧边栏运行态与通道插件 | `zdoc:packages/site-config/src/sidebars/{en/guides.legacy.ts,en/byoc.legacy.ts,zh-CN/guides.ts,zh-CN/byoc.ts}`、`apps/docs/plugins/release-channel-routes/index.js` | 确保比对双方在同一个 post-`transformReleaseNotes` 规范化语义层对比 |
| 日文侧边栏标签生成 | `zdoc:scripts/docs-workflow/generate-ja-sidebar-labels.js`、`config/translation/ja-JP-sidebar-labels.json` | 校验 `toc/en/guides/` 全部 `category:` / `ref:` / `link:` 键在日文词典中的映射与现网一致 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/toc/core/shadow-compare.ts`（纯对比核心） | `packages/site-config/**`（仍以飞书生成的侧边栏为权威，不切流） |
| `packages/docs-tooling/src/toc/adapters/shadow-inputs.ts`、`commands/shadow-compare.ts` | `packages/docs-tooling/src/shared-docs/**`、`lark/**`（只读消费，不改写） |
| `packages/docs-tooling/src/cli-main.ts`（注册 `toc shadow-compare`） | `devOwnedPaths` |
| `toc/en/guides/**`、`toc/zh-CN/guides/**`（初始导出基线 YAML；可拆成独立内容 PR 或随本卡提交） | `.github/workflows/sync-master-tooling-to-dev.yml` |
| `scripts/docs-workflow/guides-toc-shadow-compare.js`（经 `scripts/lib/load-typescript.js` 调用，遵守 TS 运行时边界） | |
| `.github/workflows/_assemble-guides.yml`（新增 `continue-on-error` 只读旁路步骤 + 上传 `toc-shadow-diff-<site>` artifact + 写入 `GITHUB_STEP_SUMMARY`） | |
| `scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`CODEOWNERS`（登记 `/toc/`） | |

## 接口与行为约定

1. **6 项规范化对比轴（`core/shadow-compare.ts`）**：
   - **Axis 1 — 规范化侧边栏树**：比对 post-`transformReleaseNotes` + 空分类裁剪后的 `guides.sidebar`、`guides-byoc.sidebar` 与 `releasesSidebar`（节点层级、顺序、`type`、`key`、`label`、`id`/`href`、`link`、`customProps.channel`/`navOnly`；对中文同时比对拼接 `tools.sidebar` 后的完整树）。
   - **Axis 2 — 有效发布页面集合**：比对 SaaS 与 BYOC 各自有效页面 `docId` / `slug` 集合与目标归属。
   - **Axis 3 — 通道路由清单**：比对由 `toc/` 推导的 `next` / `retire-in-next` 路由集合与现网 Markdown frontmatter（同 `apps/docs/plugins/release-channel-routes/index.js` 规则）扫描出的 `release-channel-routes.txt` / `release-channel-retired-routes.txt` 集合。
   - **Axis 4 — 站内快捷 `link` 解析**：比对全部 `ref:` / `link:` 节点的解析后 `href`（SaaS `/docs/...` vs BYOC `/docs/byoc/...`）与锚点。
   - **Axis 5 — 页面与源目录绑定映射**：比对每篇页面在 `toc/` 绑定的源目录（`shared-docs` / `cloud-docs` / `localized-docs` 或过渡期未迁飞书页）与 Fetch 实际消费的来源。
   - **Axis 6 — 日文侧边栏标签映射（EN 站点）**：比对 `generate-ja-sidebar-labels.js` 基于现网侧边栏与基于 `toc/` 编译侧边栏产出的 `docusaurus-plugin-content-docs/current.json` 与 `docusaurus-plugin-content-docs-byoc/current.json` 键值映射 100% 字节一致。
2. **输出契约与非阻断告警**：
   - 输出 `toc-shadow-diff.json`：`{ schema_version: 1, site, master_sha, dev_baseline_sha, ok: boolean, total_diffs: number, axes: { sidebars, publish_sets, channel_routes, inline_links, source_bindings, ja_sidebar_labels }, diffs: [...] }`；
   - `total_diffs > 0` 时发出诊断码 `TOC_SHADOW_DIFF_NONZERO`；
   - CLI 默认 `--fail-on-diff` 返回非零（用于回归测试与 CI），在 `_assemble-guides.yml` 旁路调用时加 `--report-only`（只读记录 artifact + Step Summary，**绝不阻断或污染生产 Fetch 发布**）。
3. **只读隔离保证**：
   - `guides-toc-shadow-compare.js` 不得修改工作区中任何 `content/`、`generated/`、`i18n/` 文件，报告一律写入 `tmp/` 或 `$RUNNER_TEMP`。

## 原始验收清单

以下记录当时提出的验收条件，空框表示本卡未逐项附上验收证据。当前交付状态和证据缺口见[实施计划](../git-toc-and-feishu-retirement.md)。

- [ ] `shadow-compare.ts` 位于 `toc/core/` 并通过 `core-boundary.test.ts` 纯核边界测试。
- [ ] Vitest 单测覆盖 6 个对比轴的 0-diff 通过与每一轴的精准差异检出（`TOC_SHADOW_DIFF_NONZERO`），含 `ja-JP` 键失配、顺序偏移、遗漏 `releasesSidebar` 项、遗漏 `next` 路由等合成故障。
- [ ] 使用对应时期的 dev 快照，在隔离目录运行 `pnpm docs-tooling toc shadow-compare --site all --dev-root <dev-checkout>`，核对双站六项差异及报告。
- [ ] `_assemble-guides.yml` 接入只读旁路步骤，并通过 `pnpm test:for-change -- --base origin/master --head HEAD`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm test:replay:fetch`（或 `cloud-pages`）与 `git diff --check`。
- [ ] 上线观察退出条件（由人工/验收记录确认，不阻塞本 PR 合入）：连续 **3–5 天**真实生产 Fetch 的 EN 与 ZH `toc-shadow-diff.json` 均为 `total_diffs === 0`。

## 不做

- 不切换生产侧边栏权威源（归属 `TOC-WP3`）。
- 不修改 `shared-docs/adapters/` 或冻结飞书 Bitable（归属 `TOC-WP3`）。
- 不修改 `push: master` 触发入口（归属 `TOC-WP4`）。

## 已知的坑

1. **Wave 2–4 迁移期间的动态同步**：在 Phase 2 尚未 100% 迁完前，每批迁完或飞书改目录若产生 diff，应及时重跑 `toc export-feishu` 刷新 `toc/` YAML，确保进入切流前连续 3–5 天 0-diff。
2. **禁止污染 `guides-assembly-identity.js` 缓存指纹**：旁路报告不得写入 `generated/`，避免误触发不必要的全量重编或破坏缓存复用。

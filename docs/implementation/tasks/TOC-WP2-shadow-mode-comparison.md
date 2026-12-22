# TOC-WP2 Shadow Mode 影子比对引擎与 Fetch 旁路接入

**依赖**　[TOC-WP1](./TOC-WP1-toc-schema-validator-and-exporter.md)　**状态**　[比对引擎 #2326](https://github.com/zilliztech/zdoc/pull/2326) 已交付。[#2386](https://github.com/zilliztech/zdoc/pull/2386) 后 Git TOC 跳过此旁路。已复核原始运行日志和切换前后产物。连续观察时长未达原门槛，待负责人决定如何验收。

## 2026-12-23 历史复核

**现有记录支持目录切换，无法证明连续 3–5 天的双站零差异。** 第一次双站零差异与首次观测到 Git 目录的两次任务，启动时间相隔约 20 小时。建议保留现有 Git 目录，由发布负责人决定是否接受下述历史对照和回退证据。若必须重新观察，应在隔离副本对同一版本的两套输入做只读对照。不得为补报告切换线上目录或把今日的结果回填为当时的观察。

### 运行记录

按 UTC 核对 12 月 15–21 日 `master` 上 [Fetch 工作流](https://github.com/zilliztech/zdoc/actions/workflows/fetch-docs.yml)的历史任务。排除 [#2326](https://github.com/zilliztech/zdoc/pull/2326) 之前启动的两次，剩余 33 次。原影子报告归档已无法检索。以下按两站执行日志的计数和步骤状态分类。英文包含日文侧栏标签，中文跳过该项。

| 观察 | 次数 | 证据 |
| --- | ---: | --- |
| 两站所有适用项均为零 | 5 | [首次](https://github.com/zilliztech/zdoc/actions/runs/49516300189)、[第二次](https://github.com/zilliztech/zdoc/actions/runs/49612936076)、[第三次](https://github.com/zilliztech/zdoc/actions/runs/49699632356)、[第四次](https://github.com/zilliztech/zdoc/actions/runs/49715761927)、[切换前](https://github.com/zilliztech/zdoc/actions/runs/49729073742)。第三次 Fetch 整体失败，不计为一次成功发布 |
| Git 目录启用后仍执行旧比对 | 3 | [手动检查](https://github.com/zilliztech/zdoc/actions/runs/49736736456)、[实际写入](https://github.com/zilliztech/zdoc/actions/runs/49741344361)和[定时检查](https://github.com/zilliztech/zdoc/actions/runs/49771973129)均报英文 168 项、中文 136 项 |
| 日志明确跳过 | 9 | [#2386](https://github.com/zilliztech/zdoc/pull/2386) 让 Git 目录跳过旧比对，见[后续任务](https://github.com/zilliztech/zdoc/actions/runs/49868750241) |
| 没有双站比对结果 | 16 | 不计为零差异。无比对输出也不能证明发布成功 |

### 重放和差异定位

1. 使用当前比对器和 [#2326 的源码](https://github.com/zilliztech/zdoc/tree/7ec168b64b3c1293064f8e2d95efd9dff513f243)，对照[同轮双站发布完成时的目录](https://github.com/zilliztech/zdoc/tree/d0926ab3ff2f598c1a92dfa8ae08f7cd71fd2316)。`toc shadow-compare --site all --fail-on-diff` 通过。
2. 固定 [12 月 16 日同一份发布源码和比对器](https://github.com/zilliztech/zdoc/tree/34a4a8711d76c3dad242ada5539e908c6fc1d692)。隔离读取[切换前](https://github.com/zilliztech/zdoc/tree/711154b116cf09298a3c4d4f05e8542c8c1343fb)和[切换后](https://github.com/zilliztech/zdoc/tree/f1f07272615a1f570b0154680b4e58c90b99c22d)的两站文档、侧栏与快照。工具依赖使用本地已安装版本。两次输出逐轴符合原始日志。用今天的编译器读取同一份切换后产物，还会多出英文 8 项和中文 4 项，涉及后来派生的链接键和日文标签键。历史结论按当时的工具计数。
3. 旧比对器[只加载原有侧栏](https://github.com/zilliztech/zdoc/blob/34a4a8711d76c3dad242ada5539e908c6fc1d692/packages/docs-tooling/src/toc/adapters/dev-sidebar-reader.ts#L224-L252)。切换后新增独立的 `releases.sidebar.js`。英文 42 项、中文 34 项发布说明均逐项匹配原记录。每项在侧栏、文档 ID、归属和源稿绑定各计一次，共 304 项。
4. 用[英文](https://github.com/zilliztech/zdoc/blob/34a4a8711d76c3dad242ada5539e908c6fc1d692/packages/site-config/src/sidebars/en/guides-layout.ts#L43-L59)和[中文](https://github.com/zilliztech/zdoc/blob/34a4a8711d76c3dad242ada5539e908c6fc1d692/packages/site-config/src/sidebars/zh-CN/guides-layout.ts#L62-L81)站点实际的侧栏转换函数复核。两站的主目录、BYOC 目录、发布说明共六组，层级、顺序、标签、文档 ID 与链接目标一致。两站发布说明的转换结果分别完全相同。本项比较没有运行历史站点浏览器或重现线上部署。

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

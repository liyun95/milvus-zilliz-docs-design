# CD-WP5 飞书存量导出（`cloud-docs import-feishu`）与零回归等价 Diff CLI

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2（批量迁移引擎 · 可与 CD-WP2/CD-WP3 并行）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)　**状态**：待启动

## 目标

实现一键、可审计、零静默漂移的飞书存量 Cloud-only Guides 导出 CLI（`pnpm docs-tooling cloud-docs import-feishu`）与迁前/迁后等价 Diff 校验器（`pnpm docs-tooling cloud-docs verify-migration`）：直接读取 `origin/dev` 已认证快照（`guides-uat-last-success.json`）与现网 `content/en/{guides,byoc}/` MDX，自动完成壳子剥离、SaaS/BYOC 逐段比对与 `<include target="saas|paas">` 候选提取、`faqs` 按 H2 拆分为独立 `page-id` 页面、基于快照 `doc_token → slug` 映射表的飞书互链批量改写（无法解析显式报 `IMPORT_UNRESOLVED_FEISHU_LINK`）、存量 `<NextChannel>` 原样保留、存量图片 URL 零搬迁清单校验，以及对每个迁移页面自动执行 `cloud-docs build` 对比现网 `origin/dev` MDX 的零回归 Diff 门禁。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §4.1、§5、§6](../../design/12-cloud-only-guides.md#41-飞书存量导出-clicloud-docs-import-feishu) | 存量导出 6 步规则、双图床策略、`IMPORT_UNRESOLVED_FEISHU_LINK` 与零回归 Diff 门禁 |
| 现有中文飞书底稿导入 CLI 范式 | `zdoc:packages/docs-tooling/src/localized-docs/core/{strip-en,bootstrap}.ts`、`commands/bootstrap.ts` | 参照剥壳、报告输出与确定性分段比对实现风格 |
| 现网 `faqs` H2 拆页与飞书快照结构 | `zdoc:packages/docs-tooling/src/lark/larkDocWriter.js`（`write_faqs`、`L1330–L1415`）、`zdoc:packages/docs-tooling/src/lark/sourceSnapshot.js`、`zdoc:packages/docs-tooling/src/shared-docs/adapters/guides-snapshot.ts` | 确认 `guides-uat-last-success.json` 字段与 `faqs` 现网拆页后的标题、slug、`## Contents` 与 `###` 锚点规则 |
| `CD-WP1` 编译与校验引擎 | `zdoc:packages/docs-tooling/src/cloud-docs/core/{compile,config,links,images}.ts`、`commands/build.ts` | 导入后立即自跑编译并与 `origin/dev` 现网 MDX 做零回归等价比对 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/cloud-docs/core/{import-feishu,saas-byoc-diff,faq-splitter,feishu-link-rewriter,equivalence-diff}.ts`（新增，纯计算） | `packages/docs-tooling/src/lark/**`（不改线上 Fetch 逻辑） |
| `packages/docs-tooling/src/cloud-docs/adapters/dev-snapshot-reader.ts`（新增：安全读取本地/指定 `dev` 检出或 Git ref 的 `guides-uat-last-success.json` 与 `content/en/{guides,byoc}/` MDX） | `packages/docs-tooling/src/shared-docs/**`、`packages/docs-tooling/src/localized-docs/**` |
| `packages/docs-tooling/src/cloud-docs/commands/{import-feishu,verify-migration}.ts`（新增） | `.github/workflows/**` |
| `packages/docs-tooling/src/cloud-docs/testing/{import-feishu,saas-byoc-diff,faq-splitter,feishu-link-rewriter,equivalence-diff}.test.ts`（新增，含基于真实脱敏结构构造的 `platform-privileges` / 双手册差异 / `faqs` / 飞书互链 fixtures） | `devOwnedPaths` |
| `packages/docs-tooling/src/cli-main.ts`（注册 `cloud-docs import-feishu` 与 `cloud-docs verify-migration`） | |
| `scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **导入命令与输入源（`commands/import-feishu.ts`、`adapters/dev-snapshot-reader.ts`）**：
   - `pnpm docs-tooling cloud-docs import-feishu --dev-ref <git-ref|dir> --pages <page-id,...> [--out-root cloud-docs/guides] [--report-out <file>] [--link-overrides <json>] [--skip-verify]`
   - 默认通过只读 Git 对象或只读目录读取已认证快照 `packages/docs-tooling/src/lark/meta/snapshots/guides-uat-last-success.json`（记录 `migrated_from_dev_sha`）以及对应 `content/en/guides/...` 与 `content/en/byoc/...` 现网 MDX；
   - 自动排除已归属 `shared-docs/guides/pages/` 的页面（防止误导共源页），若用户显式指定共源页则报错拦截。
2. **剥壳与 `page.yaml` 生成（`core/import-feishu.ts`）**：
   - 剥离发布态导航 front matter（`slug`、`sidebar_label`、`sidebar_position`、`token`、`custom_edit_url`、`type`、`displayed_sidebar`、`beta`、`added_since`、`last_modified`、`deprecate_since`、`notebook`）与自动注入的 Docusaurus `import` 行；保留作者元数据（`title`、`description`/`summary`、`keywords`）与正文；
   - 生成严格对齐 `CD-WP1` Schema 的 `page.yaml`：
     - `schema_version: 1`
     - `publish`（精确列出该页实际在现网 `guides` 与/或 `guides-byoc` 的相对输出路径）
     - `metadata.beta`（仅现网存在非空/非 `FALSE` 标签时写入）
     - `legacy_feishu: { doc_token, migrated_from_dev_sha }`
   - **存量 `<NextChannel>` 原样保留**：不做语法改写，确保 Phase 2 迁入期 0 漂移。
3. **SaaS / BYOC 自动逐段比对（`core/saas-byoc-diff.ts`）**：
   - 当同一页面同时存在 `content/en/guides/...` 与 `content/en/byoc/...` 现网产物时：
     - 先利用 `config/guides/en/Variables.json`（及已知 SaaS/BYOC 常见产品名变量对）做反向变量归一化比对；若差异 100% 可由 `{{var.*}}` 解释，自动归一化为单一共享段落（无 `<include>` 噪音）；
     - 若存在实质内容差异（新增/删除/不同段落、表格行或代码块），**绝不静默以 SaaS 覆盖 BYOC**，而是自动包裹 `<include target="saas">` 与 `<include target="paas">` 候选块，并在导入报告（`--report-out`）中按页标红 `needs_manual_review: true` 列出差异行号交人工复核。
4. **`faqs` 拆页导出（`core/faq-splitter.ts`）**：
   - 识别现网由 `larkDocWriter.js` `write_faqs` 按 H2 自动拆分的 `faqs` 容器记录；
   - 直接将每个现网已生成的独立子 FAQ 页面（排除 `faqs.md` 聚合容器本身）拆分为独立的 `cloud-docs/guides/pages/<faq-page-id>/{page.yaml,source.md}`，保留每个子页原有的标题、slug、问题 `### ...{#anchor}` 锚点与 `publish` 路径，避免 Phase 3 仍需保留 `write_faqs` 特殊黑盒逻辑。
5. **飞书内部互链批量改写（`core/feishu-link-rewriter.ts`）**：
   - 从 `guides-uat-last-success.json` 构建完整 `doc_token → canonical_slug / site_path`（含已知锚点映射与可选 `--link-overrides` 人工补充表）；
   - 扫描导出的 `source.md`（忽略代码块与行内代码），将所有 `https://*.feishu.cn/(wiki|doc|docs|docx)/<token>(#...)?` 与 `larksuite.com` 内部链接改写为规范站内路径（`/docs/<slug>` 或相对路径）；
   - 若遇到快照与 `--link-overrides` 均无法解析的飞书链接，**显式阻断并报 `IMPORT_UNRESOLVED_FEISHU_LINK`**（列出文件、行号、原 URL 与 `doc_token`），禁止产出半成品断链。
6. **存量图片零搬迁清单与零回归等价 Diff 门禁（`core/equivalence-diff.ts`、`commands/verify-migration.ts`）**：
   - 存量历史图片 URL 保持原样不搬迁，输出每页图片 URL 清单供审计，同时确保导入目录零本地图片二进制；
   - `verify-migration` 对每个导出页立即调用 `CD-WP1` 编译输出 SaaS 与/或 BYOC MDX，并与 `origin/dev` 现网 MDX 执行结构化零回归比对：
     1. 规范化正文文本逐段一致（仅允许显式声明的预期差异，如 `custom_edit_url` 指向 `master/cloud-docs/...`）；
     2. 标题与 `{#anchor}` 集合 100% 一致（双通道分别检查无误重名）；
     3. `<NextChannel>` 边界与 CURRENT/NEXT 投影文本一致；
     4. SaaS / BYOC 双输出完整覆盖；
     5. 图片 URL 集合 100% 一致；
   - 存在任意非预期漂移时退出非零码并输出逐块 unified diff 诊断报告。

## 完成的定义

- [ ] Vitest 单测覆盖：
  - 普通单手册页与双手册零差异页剥壳导出 + `verify-migration` 0 漂移通过；
  - 实质 SaaS/BYOC 差异页：变量级差异自动归一为 `{{var.*}}`，实质段落差异生成 `<include target="saas|paas">` 并在报告中标红，绝不以 SaaS 覆盖 BYOC；
  - `faqs` 容器记录准确拆为多篇独立 `page-id` 页面且问题 `###` 锚点 0 漂移；
  - 飞书互链改写：已知 `doc_token` 准确改写（保留 fragment），未知 `doc_token` 报 `IMPORT_UNRESOLVED_FEISHU_LINK`，通过 `--link-overrides` 补齐后通过；
  - 含 `<NextChannel>` 同名标题页原样保留并经双路编译与等价 Diff 0 漂移通过；
  - 试图导入已归属 `shared-docs` 的页面被拒绝；
  - 故意篡改一行正文、删掉一个锚点或漏掉 BYOC 差异时，`verify-migration` 准确失败并定位差异。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/cloud-docs --pool=forks --isolate --maxWorkers=1`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。

## 不做

- 不在本 PR 中把批量导出的真实业务页面提交到 `master:cloud-docs/guides/pages/`（Wave 0 样本页导入与切流归属 `CD-WP6`，Wave 1–3 在独立内容迁移 PR 推进）。
- 不批量重传历史存量 S3/OSS 图片。
- 不修改 Fetch 路由或任何工作流文件。

## 已知的坑

- **现网 MDX 的转义与空行规范化**：飞书旧 `larkDocWriter.js` 产出的 MDX 在某些位置可能有尾随空格或历史组件缩进；`equivalence-diff.ts` 须区分「语义等价的无害空白」与「真实内容/锚点/表格/代码块/通道漂移」，并在报告中透明披露所有归一化规则，避免误放行真实破坏（例如破坏 Markdown 表格列数或代码块缩进）。
- **`faqs` 现网 `## Contents` 目录段**：`larkDocWriter.js` `write_faqs` 生成的现网 FAQ 子页顶部自带 `## Contents` 锚点列表；导出时保持与现网逐字一致，避免迁前迁后目录结构意外变化。
- **读取 `origin/dev` 快照不要触发 partial-clone 全仓库拉取**：使用 `git show <dev-ref>:<exact-path>` 精准读取单个快照与目标 MDX 文件，严禁执行 `git rev-list --objects --all` 等全量对象扫描命令。

# CD-WP3 过渡期 Fetch 混源路由（按 `page_url` 绑定、`publish` 接管）与 WP14 守卫扩展

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2a（Fetch 接入 · 可与 CD-WP2/CD-WP5 并行，先于 CD-WP4 共享编排接线合入）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)　**状态**：待启动

## 目标

在 Phase 3 退役飞书多维表格之前，将 `cloud-docs/guides/` 接入英文 Guides Fetch 流水线，实现与 `shared-docs` 和未迁移飞书页的过渡期三源安全共存：识别指向 `master/cloud-docs/guides/pages/<page-id>` 的 `Docs` 链接为 `kind: 'cloud-page'`，采用与中文 `localizedPageRouting.js` 一致的 **`page_url` 身份绑定**（不再绑定易漂移的飞书 `record_id`），由 **`page.yaml` 的 `publish` 正式接管飞书表格 `targets` 列**（表格仅保留侧边栏目录结构与整页 `current / next` 通道），新增双源重名 fail-closed 阻断（`CLOUD_FEISHU_DUPLICATE`）、`active.json` 旧飞书 token 互链桥接，并将 WP14 飞书所有权守卫同步扩展覆盖 `cloud-page`。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §2.1、§2.3、§4.2、§5](../../design/12-cloud-only-guides.md#42-过渡期混源路由按-page_url-绑定防双源重名与-wp14-守卫) | `page_url` 绑定、`page.yaml` `publish` 接管 `targets`、`CLOUD_FEISHU_DUPLICATE`、WP14 守卫扩展 |
| 现有英文共享页路由与 WP14 守卫 | `zdoc:packages/docs-tooling/src/lark/sharedPageRouting.js`、`zdoc:packages/docs-tooling/src/shared-docs/core/handoff/source-state.ts` | 确认 `classifySourceRoute`、`checkFeishuWriteOwnership`、`active.json` 与 `OWNERSHIP_REVERTED`/`OWNERSHIP_PATH_MISMATCH` 实现 |
| 现有中文 `page_url` 绑定范式 | `zdoc:packages/docs-tooling/src/lark/localizedPageRouting.js`、`zdoc:packages/docs-tooling/src/localized-docs/core/handoff/{routing,source-state}.ts`、`zdoc:packages/docs-tooling/src/localized-docs/adapters/handoff/fetch-build.ts` | 直接复用已验证的按 `page_url` 解耦 `record_id` 与固定 `masterCommit` Git 对象读取模式 |
| 现有 Guides Fetch、Checkpoint、Preflight、Table 与契约脚本 | `zdoc:packages/docs-tooling/src/workflows/groups.ts`、`zdoc:packages/docs-tooling/src/lark/{sourceSnapshot,sourceCompleteness,incrementalFetchPlanner,guidesBasePreflight,larkDocWriter,sharedPageBundle}.js`、`zdoc:scripts/docs-workflow/{guides-shared-sources,guides-localized-sources,guides-stage-artifact,guides-assembly-identity,guides-cache-save-decision,guides-tables,render-guides-table}.js`、`zdoc:scripts/validate-guides-source-contract.js`、`zdoc:.github/workflows/{_fetch-guides-sources,_assemble-guides}.yml` | 逐一核对 `GUIDES_CHECKPOINT_PATHS`、`isGitSourced`、`source_kind` 判别式、Table 目标归属、Writer 三路 Bundle 与 `validate-guides-source-contract.js` 对账逻辑 |
| `zdoc` 发布安全契约 | `zdoc:AGENTS.md`（Publication workflow safety） | 严禁可复用工作流重入 `docs-production-dev` 并发锁 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/cloud-docs/core/handoff/{source-state,routing,receipt}.ts`（新增：纯计算——`cloud-page` 路由分类、`page_url` 身份绑定、`CLOUD_FEISHU_DUPLICATE` 检测、`active.json` 与凭据校验、WP14 写保护扩展） | `packages/docs-tooling/src/shared-docs/core/**`（不破坏既有 `shared-page` 路由与凭据语义） |
| `packages/docs-tooling/src/cloud-docs/adapters/handoff/{routing,fetch-build}.ts`（新增：从固定 `masterCommit` 读取 `cloud-docs/guides/` 与 `config/guides/en/` 并调用 `CD-WP1` 编译生成双手册 MDX 与凭据） | `packages/docs-tooling/src/localized-docs/**`（中文逻辑归属 `CD-WP4`） |
| `packages/docs-tooling/src/workflows/groups.ts`（将 `generated/en/manifests/cloud-pages/guides` 加入 `GUIDES_CHECKPOINT_PATHS`） | `devOwnedPaths` |
| `packages/docs-tooling/src/lark/{sharedPageRouting,sharedPageAliases,sharedPagePublication,guidesBaseRecordSemantics,sourceSnapshot,sourceCompleteness,incrementalFetchPlanner,guidesBasePreflight,larkDocWriter}.js`（及对应 `.test.js`：接入 `cloud-page` 判别式、`cloudPageBundle.js`、按 `page_url` 绑定、`publish` 接管、`isGitSourced` 与 WP14 守卫，保持 `shared-page`/`localized-page`/纯飞书页零回归） | |
| `packages/docs-tooling/src/lark/cloudPageBundle.js` 与 `.test.js`（新增，对称于 `sharedPageBundle.js`/`localizedPageBundle.js`，支持按 `page.yaml` `publish[].path` 输出而不强绑飞书表路径） | |
| `scripts/docs-workflow/guides-cloud-sources.js` 与 `.test.js`（新增，经 `scripts/lib/load-typescript.js` 加载 `.ts` 适配器） | |
| `scripts/docs-workflow/{guides-stage-artifact,guides-assembly-identity,guides-cache-save-decision,guides-tables,render-guides-table}.js`、`scripts/validate-guides-source-contract.js`（及对应单测：纳入 `cloud-page` 打包、语义/缓存身份、按 `publish` 覆盖 Table 目标与按 `page_url`/`cloud-<page-id>` 契约对账） | |
| `.github/workflows/{_fetch-guides-sources,_assemble-guides}.yml`（仅在 `site == 'en'` 传递并合入 `cloud-pages` 源产物与凭据，绝不改动并发锁） | |
| `scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **`git:cloud-docs` 路由识别与互斥（`core/handoff/source-state.ts` + `sharedPageRouting.js`）**：
   - 精确匹配 `^https://github\.com/zilliztech/zdoc/tree/master/cloud-docs/guides/pages/([a-z0-9]+(?:-[a-z0-9]+)*)/?$`（保留原始字节匹配，拒绝编码/穿越路径与保留名 `active`）；
   - 在 `site=en` 下命中且存在于 pinned `masterCommit` 的 `cloud-docs/guides/pages/<page-id>/` 时，返回 `{ kind: 'cloud-page', group: 'guides', page: '<page-id>', directory: 'cloud-docs/guides/pages/<page-id>', url }`；目录不存在报 `OWNERSHIP_CONFIG_MISSING`；
   - 在 `site=zh-CN` 下误填 `cloud-docs/...` URL 时，fail-closed 报 `OWNERSHIP_PATH_MISMATCH`（与英文站拦截 `localized-docs/...` 对称）。
2. **`page_url` 主键绑定与 `page.yaml` `publish` 接管飞书 `targets`**：
   - 对所有 `cloud-page` 采用规范化 `page_url`（与 `localizedPageRouting.js` 相同的层级推导与显式 `Page URL` 规则）作为唯一激活与回退主键，彻底解耦易漂移的飞书 `record_id`（重构飞书目录导致 `record_id` 变化但 `page_url` 不变时零断链、零误报）；
   - **目标手册权威切换（贯穿 Preflight / Table 调度 / Writer / Contract 全链路）**：页面一旦切换为 `kind: 'cloud-page'`，输出目标手册集合（`guides` / `guides-byoc`）与各手册落盘路径**完全以 `cloud-docs/guides/pages/<page-id>/page.yaml` 的 `publish` 为唯一真相源**，忽略飞书多维表格中该记录的 `targets` 列；飞书多维表格仅继续提供侧边栏目录树结构（父子顺序、`sidebar_label`、`sidebar_position`）与整页 `current / next` 通道。具体必须贯通以下 5 处现网硬检查：
     1. `guidesBasePreflight.js`：识别 `cloud-page` 不再强制要求飞书 `doc_token`/`doc_link`，按 `publish` 构造 `buildCanonicalPathClaims`；
     2. `scripts/docs-workflow/guides-tables.js`：`currentOwnership` 对 `source_kind === 'cloud-page'` 按 `publish` 推导目标（`guides` → `zilliz.saas`，`guides-byoc` → `zilliz.paas`），防止飞书表仅勾选 SaaS 时漏调度 BYOC table render job；
     3. `cloudPageBundle.js` + `larkDocWriter.js` + `render-guides-table.js`：为 Writer 接入第三路 `this.cloudBundle`（与 `sharedBundle`/`localizedBundle` 并列），支持写出、旧飞书互链解析、WP14 写入检查与单页回退，且**允许按 `publish[].path` 输出而不像 `sharedPageBundle.js` 强绑飞书表路径**；
     4. `scripts/validate-guides-source-contract.js`：对 `cloud-page` 改用 `page_url` + `cloud-pages/guides/active.json` + `publish` 目标集 + `cloud-<page-id>` token（含旧 `feishu_aliases`）对账，不再按 `record_id` 或飞书 `Targets` 误拦；
     5. `packages/docs-tooling/src/workflows/groups.ts`（`GUIDES_CHECKPOINT_PATHS`）、`guides-stage-artifact.js`、`sourceSnapshot.js`、`sourceCompleteness.js`、`guides-assembly-identity.js`、`guides-cache-save-decision.js`、`incrementalFetchPlanner.js`（`isGitSourced`）：全部纳入 `'cloud-page'` 与 `generated/en/manifests/cloud-pages/guides`，确保 Checkpoint 白名单不拒收、且切换后的 Cloud-only 页不再误计入飞书 `fullFetchThreshold` 触发全量抓取；
   - 输出路径严格隔离在 `content/en/guides/...` 与 `content/en/byoc/...`（禁止写入 `home.md`、`reference/`、`content/zh-CN/`、`i18n/`）。
3. **双源冲突 fail-closed 阻断（`CLOUD_FEISHU_DUPLICATE`）**：
   - 在路由预检阶段，检测任意规范化 `page_url` 或 `slug` 是否同时命中一条 `cloud-page`（或 `cloud-docs/guides/pages/` 中对应 `publish` 路径）与一条未切流的飞书源记录（或双 `cloud-page` 冲突）；命中即 fail-closed 阻断并报错 `CLOUD_FEISHU_DUPLICATE`，列出冲突双方的 `page_id` / `record_id` / `page_url`，杜绝静默覆盖或双源并存。
4. **`active.json` 飞书 token 桥接与 WP14 飞书所有权守卫**：
   - `generated/en/manifests/cloud-pages/guides/active.json`（`schema_version: 1`）按 `page_url` 与 `page_id` 记录已激活 `cloud-page`，同时保留 `feishu_doc_token`（取自 `page.yaml` `legacy_feishu.doc_token` 或切流前飞书记录）、`feishu_aliases` 与历史标题锚点映射 `anchors`，接入 `sharedPageAliases.js` 使尚未迁出的飞书页面指向已迁出 `cloud-page` 的链接自动解析不断链；
   - 扩展 WP14 飞书所有权守卫（`checkFeishuWriteOwnership` / `assertFeishuWriteAllowed`）：
     - 已在 `cloud-pages/guides/active.json` 激活的 `page_url` 若在飞书表格中被改回飞书链接 → 报 `OWNERSHIP_REVERTED` 阻断；
     - 飞书抓取/写入/对账任务若企图覆写 `cloud-pages/guides/<page-id>.json` 已声明归属的输出路径 → 报 `OWNERSHIP_WRITE_DENIED` 阻断。
5. **固定 `masterCommit` 编译、缓存身份与事务级单页回退（`adapters/handoff/fetch-build.ts`、`guides-cloud-sources.js`）**：
   - 严格通过 Git 对象命令读取 pinned `masterCommit` 下的 `cloud-docs/guides/pages/<page-id>/{page.yaml,source.md}` 与 `config/guides/en/{Variables.json,product-names.yaml,fragments/**}`（绝不读脏工作区）；
   - 将上述文件 SHA-256 纳入英文 Guides 渲染缓存身份——**飞书表格记录未变，但 `master` 上 `cloud-docs/` 或 `config/guides/en/` 更新时必须命中重生成**；
   - 单页构建失败时按 `page_url` 回退保留上次已验证的 `dev` 产物与凭据，不影响同批兄弟页；成功页在同一 `dev` 检查点提交中原子落盘 `content/en/{guides,byoc}/...` 与 `generated/en/manifests/cloud-pages/guides/{<page-id>,active,_publication}.json`。

## 完成的定义

- [ ] Vitest 与 Node 测试覆盖：
  - `cloud-docs/core/handoff/**` 纯核心单测 + `core-boundary.test.ts` 通过；
  - `sharedPageRouting.test.js` 覆盖：`cloud-page` 识别、保留名 `active` / 路径穿越拦截、`site=zh-CN` 互斥拦截、`page_url` 绑定在 `record_id` 变化时保持稳定、`page.yaml` `publish` 接管飞书 `targets` 列、`CLOUD_FEISHU_DUPLICATE` 双源重名阻断、`OWNERSHIP_REVERTED` 与 `OWNERSHIP_WRITE_DENIED` 拦截；
  - `guides-cloud-sources.test.js`、`cloudPageBundle.test.js`、`guides-tables.test.js` 与 `validate-guides-source-contract` 相关测试覆盖：固定 `masterCommit` 构建、飞书记录未变而 Git 源码变更命中重生成、`GUIDES_CHECKPOINT_PATHS` 放行 `cloud-pages/guides`、`incrementalFetchPlanner` 将 `cloud-page` 计为 `isGitSourced` 不触发全量抓取、飞书 `Targets` 仅勾 SaaS 但 `page.yaml` 声明双手册时成功调度并产出 `guides` + `byoc`、单页失败回退保留旧产物、`active.json` 飞书 token 桥接解析未迁出飞书页互链；
  - 既有 `shared-page` 与 `localized-page` 路由/回放测试零回归。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/cloud-docs --pool=forks --isolate --maxWorkers=1`
  - `node --test packages/docs-tooling/src/lark/sharedPageRouting.test.js scripts/docs-workflow/guides-cloud-sources.test.js`
  - `pnpm test:replay:shared-pages`、`pnpm test:replay:localized-pages`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。

## 不做

- 不编写完整真实保留产物隔离回放套件 `replay-cloud-pages.test.js` 与 Wave 0 切流（归属 `CD-WP6`；本卡在单测与合成夹具层面完成验证）。
- 不修改中文 `localized-docs` 核心或工作流（归属 `CD-WP4`）。
- 不修改线上生产飞书多维表格记录或真实 `origin/dev`。

## 已知的坑

- **严禁在可复用工作流重新申请 `docs-production-dev` 锁**：`_fetch-guides-sources.yml` 与 `_assemble-guides.yml` 是被 `fetch-docs.yml` 调用的可复用工作流，`scripts/validate-workflow-policy.js` 明确禁止它们声明 `concurrency.group: docs-production-dev`。
- **切流当次与存量 `guides-uat-last-success.json` 快照的 `targets` 差异**：切流前飞书记录可能在 `targets` 列只勾选了 SaaS 或写成了不同组合；一旦切为 `cloud-page`，必须以 `page.yaml` `publish` 决定最终产物集合，同时在 `render-guides-table.js` 与侧边栏组装阶段同步确认双手册侧边栏均按 `publish` 正确收录该页（避免“文件写出了 `byoc/` 但 BYOC 侧边栏漏挂”）。
- **零图片入库下的 Fetch 媒体阶段**：`cloud-docs` 在 PR 合并前已将图片全部转为不可变 HTTPS URL，Fetch 阶段**无需**执行 `sharedImageUploader` 上传；但 `guides-cloud-sources.js` 仍须在编译校验时确认源码零本地图片路径，防止绕过 PR 门禁的异常提交进入 `dev`。

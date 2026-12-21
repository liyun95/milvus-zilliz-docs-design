# Phase 2：Cloud-only Guides 上 Git 工程实施计划与任务拆解

**状态**：✅ **Phase 2 全量结项上线（2026-12-16）**——`CD-WP0`–`CD-WP6` 全部工程工作包与 Wave 0–4 全量正文迁移已激活上线（EN Guides **428/428** = `294` Cloud-only + `134` Shared，ZH Guides **367/367** Localized，**0 飞书正文源、0 飞书图片媒体**；最终激活验收 Fetch [`#49729073742`](https://github.com/zilliztech/zdoc/actions/runs/49729073742) → `origin/dev@711154b11`） · **产品需求**：[Phase 2 PRD：Cloud-only Guides 上 Git](../prd/cloud-only-guides.md) · **技术契约**：[12 Cloud-only 文档源码、共享资产收口与全量迁移](../design/12-cloud-only-guides.md) · **跨阶段总览**：[Phase 2–4 实施路线图](./phase-2-to-4-roadmap.md)

本文定义 Phase 2（Cloud-only Guides 上 Git + 零图片入库 + 手册级共享资产收口 + 中文 `cloud_page`/`zh_only`/BYOC 扩展）在 [`zilliztech/zdoc`](https://github.com/zilliztech/zdoc) 中的工程拆包、并行波次、核心边界以及 **Controller（拆包、接口锁定与审阅）+ 并行 Worker + 一卡一 PR** 协作规约。

---

## 1. 协作模式与一卡一 PR 铁律

- **分工**：
  - **Controller（Coordinator）**：负责任务卡拆解、接口与错误码锁定、按波次派发实施、对每个 PR 做深度 Code Review（核心纯度、权限与安全边界、`zdoc` 契约与 `test-matrix.json` 覆盖）并向推动者汇报。
  - **实现 Worker**：在独立 worktree（严格位于 `zdoc/.claude/worktrees/`）中按单张任务卡实现代码与测试，不越界修改其他工作包路径或 `devOwnedPaths`；交付前自跑任务卡「完成的定义」列出的全部检查命令并给出实跑证据。
- **一卡一 PR**：7 个工作包（`CD-WP0`–`CD-WP6`）各自对应 `zilliztech/zdoc` `master` 上的独立 PR；不叠 PR，前置依赖合入 `master` 后下游再从最新 `master` 拉出分支（同波次并发包严格不重叠核心文件）。
- **代码语言约定**：合入 `zilliztech/zdoc` 的代码、注释、测试名、报错文案、提交信息、PR 标题与说明一律使用英文（Conventional Commits，如 `feat(cloud-docs): ...`）。
- **与 Phase 1 收尾解耦**：剩余可共源页面的核查与扩面迁移作为 Phase 1 收尾在独立通道推进，不阻塞 `CD-WP0`–`CD-WP6` 与 Wave 0–2 确定性 Cloud-only 池切流；仅最终收尾等待 Phase 1 共源清单锁定。

---

## 2. 工作包总览、依赖关系与并行波次

```text
波次 0（前置共享资产底座）
  CD-WP0 (config/guides/{en,zh-CN}/ 手册级共享资产收口 + 旧凭据向下兼容 + 变量域名防火墙)
     │
     ▼
波次 1（核心编译、CI 单测接线与统一图床上传引擎）
  CD-WP1 (cloud-docs 核心、projectCurrentNext 双路编译、站内路由校验、统一 S3/OSS image upload CLI、site-validation Vitest 接线)
     │
     ├──────────────────────────┬──────────────────────────┐
     ▼                          ▼                          ▼
波次 2a（三路完全并行，零重叠核心编排文件）
  CD-WP2 (两阶段安全 PR Bot    CD-WP3 (Fetch 混源路由     CD-WP5 (飞书存量导出 +
   + cloud-docs-validate       + Checkpoint/Preflight/     4-token 互链改写 +
   + .vscode + CODEOWNERS)     Writer 全链路 + WP14 守卫)  faqs 整组拆页 + 等价 Diff)
     │                          │                          │
     └────────────┬─────────────┘                          │
                  ▼                                        │
波次 2b（待 CD-WP2 门禁与 CD-WP3 共享 Guides 编排合入后收尾） │
  CD-WP4 (localized-docs 扩展：publish/多输出 BYOC/        │
   cloud_page/zh_only/baseline/draft/08:00 调度 +          │
   中文 OSS 零入库门禁与 Vitest 接线)                       │
                  │                                        │
                  └───────────────────┬────────────────────┘
                                      ▼
波次 3（端到端回放验收与 Wave 0 试点）
  CD-WP6 (真实保留产物隔离 bare remote 回放 + AGENTS.md 登记 + 7 类试点验收 + Wave 0 样本页切流)
                                      │
                                      ▼
               内容迁移波次：Wave 1 → Wave 2（确定性 Cloud-only 池）→ Wave 3 → Wave 4（全量收尾）
```

> **关于波次 2a / 2b 协作边界**：`CD-WP2`、`CD-WP3`、`CD-WP5` 在 `CD-WP1` 合入后即可**三路完全并行**；`CD-WP4` 的纯核心部分（`config.ts`/`baseline.ts`/`draft.ts`/`assemble.ts`/`en-reader.ts`/`schedule.ts`）也可在 `CD-WP1` 后提前开发，但其共享编排接线（`guides-tables.js`、`validate-guides-source-contract.js`）与 `localized-docs-validate.yml` 门禁等待 `CD-WP3` 与 `CD-WP2` 合入 `master` 后再收尾合入，避免跨卡合并冲突。所有新增 `.js` 编排脚本若需引用 `.ts` 模块，统一经 `scripts/lib/load-typescript.js` 加载以遵守 `pnpm test:typescript-runtime-boundary`。

| 编号 | 名称 | 核心交付范围 | 依赖 | 预计波次 | 任务卡 |
|---|---|---|---|---|---|
| **CD-WP0** | 手册级共享资产收口 | 迁移共用 `Variables.json`（EN/ZH）与英文 `product-names.yaml` 至 `config/guides/{en,zh-CN}/`（留守上游专属 `source.yaml`/`links.yaml`/`cloud-sdk-tabs.yaml`），更新读取路径与历史 `dev` 凭据 / `guides-shared-regeneration.js` 向下兼容 | 无 | 波次 0 | [CD-WP0](./tasks/CD-WP0-shared-guides-config-consolidation.md) |
| **CD-WP1** | `cloud-docs` 核心、双路编译与统一图片上传 | `cloud-docs/guides/` Schema（对齐 `shared-docs` `publish`/`metadata` 方言、`publish[].path` 变更检测、`custom_edit_url`）、`projectCurrentNext` 双路投影 + `filter.ts` + `@zilliz/mdtomd` + `site` + `merge`、`zdoc` 站内互链/锚点与图床 URL 校验、`docs-tooling image upload`（S3/OSS SHA-256 不可变上传）与 `cloud-docs check`/`build` CLI | CD-WP0 | 波次 1 | [CD-WP1](./tasks/CD-WP1-cloud-docs-core-and-image-upload.md) |
| **CD-WP2** | PR 图片自动上云 Bot、门禁与权限 | `.vscode/settings.json` 原生 `Cmd+V` 贴图配置、`.github/workflows/cloud-docs-image-offload.yml`（仅带本地图时触发：上传 S3/OSS、改写 URL、删图、`--force-with-lease` 单 commit 重写、PR 评论与触发校验）、`.github/workflows/cloud-docs-validate.yml`（含 `CLOUD_LOCAL_IMAGE_FORBIDDEN`/`CLOUD_UNTRUSTED_IMAGE_URL`/`CLOUD_IMAGE_UNREACHABLE`）、`CODEOWNERS` 与工作流策略守卫 | CD-WP1 | 波次 2 | [CD-WP2](./tasks/CD-WP2-pr-image-offload-bot-and-validate.md) |
| **CD-WP3** | Fetch 混源路由与 WP14 守卫 | 扩展 `sharedPageRouting.js` 识别 `git:cloud-docs`（`kind: 'cloud-page'`）并按 `page_url` 绑定、`page.yaml` `publish` 接管飞书表格 `targets` 列、`CLOUD_FEISHU_DUPLICATE` 阻断、`active.json` 旧飞书 token 桥接、WP14 飞书所有权守卫覆盖 `cloud-page` 与 Fetch 入口接线 | CD-WP1 | 波次 2 | [CD-WP3](./tasks/CD-WP3-mixed-source-fetch-routing-and-guard.md) |
| **CD-WP4** | `localized-docs` 扩展与原生中文支持 | 中文 `page.yaml` 补齐 `publish`/`metadata.beta`、`en_source.cloud_page`（`manual` 默认 `guides` 并放开 `guides-byoc`）、`mode: zh_only`、`bilingual_sync`；`baseline.ts`/`draft.ts`/`schedule.ts`/`en-reader.ts`/`translate-zh-guides.yml` 全链适配；中文多输出 `publish` 放开 `content/zh-CN/byoc/`；接入 `CD-WP2` 零图片入库门禁与 `site-validation.yml` Vitest 单测 | CD-WP1, CD-WP2, CD-WP3 | 波次 2b | [CD-WP4](./tasks/CD-WP4-localized-docs-cloud-and-zh-only.md) |
| **CD-WP5** | 飞书存量导出与等价 Diff CLI | `cloud-docs import-feishu`：读取 `origin/dev` 已认证快照与现网 MDX、剥壳还原、SaaS/BYOC 自动比对提取 `<include target="saas\|paas">`、`faqs` 按 H2 拆页、飞书互链改写（`IMPORT_UNRESOLVED_FEISHU_LINK`）、原样保留 `<NextChannel>`、零回归等价 Diff 门禁 | CD-WP1 | 波次 2 | [CD-WP5](./tasks/CD-WP5-feishu-import-and-equivalence-diff-cli.md) |
| **CD-WP6** | 隔离回放验收与 Wave 0 试点切流 | 新增 `pnpm test:replay:cloud-pages` 真实保留产物隔离 bare remote 回放套件，完整验证 7 类试点场景；使用 `CD-WP5` 导入并切流 6–8 篇 Wave 0 样本页（含 `platform-privileges`、`faqs` 拆页、双手册差异页、含 `<NextChannel>` 同名标题页与 1 篇 `zh_only` 页） | CD-WP0..CD-WP5 | 波次 3 | [CD-WP6](./tasks/CD-WP6-replay-verification-and-wave0-pilot.md) |

---

## 3. 通用质量与仓库门禁（所有工作包必须遵守）

1. **分支与所有权铁律**：
   - `config/guides/`、`cloud-docs/`、`localized-docs/`、`.vscode/settings.json` 与所有工具/工作流均在 `master` 通过 PR 开发，经既有 master-to-dev 同步流程进入 `dev`；
   - 严禁在 `master` 直接修改 `deploy/contracts/master-tooling-sync.json` 中的 `devOwnedPaths`（`content/`、`generated/`、`i18n/`、`packages/docs-tooling/src/lark/meta/snapshots/` 等）；
   - **`master` 与合入后的 PR 历史严禁保留任何文档图片二进制文件**。
2. **代码与测试矩阵零缺口**：
   - 每个 PR 必须运行 `pnpm test:for-change -- --base origin/master --head HEAD`（或列出所有变更路径）；若出现未映射路径，必须在同一 PR 同步更新 `scripts/docs-workflow/test-matrix.json` 与 `.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`，并跑绿 `pnpm test:workflow-matrix` 与 `pnpm test:workflow-policy` 以及矩阵返回的全部测试集合。
3. **核心纯度与运行时边界**：
   - `packages/docs-tooling/src/cloud-docs/core/` 与 `packages/docs-tooling/src/localized-docs/core/` 必须保持纯计算，不得直接 import `node:fs`、网络、Git 或 `packages/docs-tooling/src/lark/`（通过独立边界单测 `core-boundary.test.ts` 锁定）；
   - 严格通过 `pnpm test:typescript-runtime-boundary` 与 `pnpm typecheck`。
4. **回放与生产安全**：
   - 任何 Fetch/路由/凭据改动都必须通过隔离本地 bare remote 的真实保留产物回放，严禁触碰真实 `origin/dev`；
   - 不得为了补验证证据开启付费 Translation 任务；
   - 在独立 worktree 运行 `pnpm build:en` / `pnpm build:zh-CN` 前，先核验 `test -e apps/docs/node_modules/jiti`。
5. **关键外部前置配置（需仓库管理员配合，不阻塞离线代码研发）**：
   - `CD-WP2` 上线启用 PR Bot 自动写回前，**必须**在 `zilliztech/zdoc` 配置专用 Bot App / PAT Token（`secrets.CLOUD_DOCS_IMAGE_BOT_TOKEN`，具备同仓分支 `contents: write`、`pull-requests: write`），确保写回后原生触发 `pull_request: synchronize` 让 `Site validation gate`、`cloud-docs-validate` 与 `localized-docs-validate` 同步重跑（严禁用 `github.token` + `workflow_dispatch` 伪兜底）；
   - `CD-WP2` 合入 `master` 后，仓库管理员需将 `cloud-docs-validate` 加入 `master` Branch Protection 必过检查清单，并确认 `@zilliztech/techcomms` 在仓内具备 Write 权限后再切 `.github/CODEOWNERS`（否则试点期暂沿用 `@liyun95`）。

---

## 4. 工程上线后的分波次内容迁移门禁（Wave 0–3）

| 波次 | 范围 | 准入与退出条件 |
|---|---|---|
| **Wave 0（试点）** | 6–8 篇高代表性样本页（普通双手册页、含 `<NextChannel>` 同名标题页、实质 SaaS/BYOC 差异页、`platform-privileges` 复杂表格页、无后缀相对互链页、1 篇 `zh_only` 中文页 + 1 篇 `en_source.cloud_page` 中文页；另视时间整组原子切流 `faqs` 或在 Wave 1 首批整组原子切流） | 由 `CD-WP6` 交付，7 类试点场景全部通过，只读 Fetch + 正式零翻译 Fetch + UAT 验收 0 意外漂移 |
| **Wave 1** | 确定性 Cloud-only 核心模块（如 Access Control / Billing / Organization / Clusters 管理页，约 30–50 篇 EN + 对应 ZH） | 逐模块批导 PR，每篇通过 `cloud-docs import-feishu` 零回归 Diff 门禁与 `cloud-docs-validate`；无 `IMPORT_UNRESOLVED_FEISHU_LINK` 遗留 |
| **Wave 2** | 剩余确定性 Cloud-only 英文页与全部对应中文页（含剩余 `zh_only` 原生中文页） | 批量切流后确认连续多日生产 Fetch 0 回退、0 断链；此时可并行提前启动 Phase 3 `TOC-WP1`/`TOC-WP2` Shadow Mode |
| **Wave 3** | 迁移开发、部署和工具等指南，如 [英文开发指南 #2268](https://github.com/zilliztech/zdoc/pull/2268) 与[中文开发指南 #2300](https://github.com/zilliztech/zdoc/pull/2300) | 对齐英文和中文页面归属、路径及手册 |
| **Wave 4（实际收尾）** | 补齐[发布说明 #2347](https://github.com/zilliztech/zdoc/pull/2347)、[FAQ #2338](https://github.com/zilliztech/zdoc/pull/2338)、[存储集成 #2339](https://github.com/zilliztech/zdoc/pull/2339)与[中文尾批 #2362](https://github.com/zilliztech/zdoc/pull/2362) | 完成正文迁移，进入 Phase 3 目录切流验收 |

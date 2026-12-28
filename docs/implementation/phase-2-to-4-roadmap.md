# Phase 2–4 工程实施计划与工作包拆解

**2026-12-23**　Phase 2 正文迁移完成。Phase 3 Git 目录和自动发布已落地，历史依赖尚待清理。Phase 4 英文预览试点已通过 UAT。最新[隔离验收](feature-rollout-rehearsal-2026-12-23.md)通过英文双功能对照。文档负责人用现有权限自查，已核对一组历史部署。自动调度与首次生产转正另行评审，中文需求归入 FF-WP3。

参见[第三、四阶段验收清单](phase-3-4-acceptance-2026-12-23.md)。同步专项校验和 Shared 发布记录查找已有修复。典型增量的 10 分钟目标仍待复测，旧权限和回退路径继续保留。英文转正由负责人先走读，再等业务窗口。

沿用 Phase 1 与中文 Guides 已验证的 **Controller（拆包、接口锁定与审阅）+ 并行 Worker + 一卡一 PR** 协作模式；每张 PR 须满足 `pnpm test:for-change` 零矩阵缺口、分支保护检查全绿与真实保留产物隔离回放验收。

Phase 4 使用 Phase 2 的 Git 正文和 Phase 3 的 Git 目录与发布能力。旧飞书路径的最终清理可独立推进。

> 历史迁移按页面归属分批进行，正文迁移和目录影子比对曾并行推进。

---

## 1. Phase 2：Cloud-only Guides 上 Git（7 个工程 WP + Wave 0–4 全量迁移 · ✅ 已结项上线）

> **详细实施计划与任务卡**：见 [Phase 2 工程实施计划与任务拆解](./cloud-only-guides.md)（`CD-WP0`–`CD-WP6` 及 Wave 0–4 均已 100% 激活上线：EN 428/428 + ZH 367/367，0 飞书正文与图片）。

```text
CD-WP0 (config/guides/{en,zh-CN}/ 手册级共享资产收口 + 旧凭据兼容)
  │
  ▼
CD-WP1 (cloud-docs Schema + 复用 filter.ts / validateSourceShell / validateChannelTags + md2md 编译)
  ├───────────────────────────────┬───────────────────────────────┐
  ▼                               ▼                               ▼
CD-WP2 (PR 校验门禁 +         CD-WP3 (Fetch 混源路由 +        CD-WP4 (localized-docs 扩展：
 CODEOWNERS)                   page_url 绑定 + WP14 守卫)      cloud_page / zh_only + OSS 上传)
  └───────────────────────────────┴───────────────┬───────────────┘
                                                  ▼
                                    CD-WP5 (飞书存量导出 + 零回归 Diff CLI)
                                                  │
                                                  ▼
                                    CD-WP6 (真实保留产物隔离回放 + Wave 0 试点切流)
                                                  │
                                                  ▼
                         Wave 1 → Wave 2（确定性 Cloud-only 池）→ Wave 3 → Wave 4（全量收尾）
```

| 编号 | 名称 | 核心交付范围 | 依赖 | 验收重点 | 任务卡 |
|---|---|---|---|---|---|
| **CD-WP0** | 手册级共享资产收口 | 新建 `config/guides/{en,zh-CN}/` 统一承载共用 `Variables.json`、英文 `product-names.yaml` 与按需 `fragments/`（上游专属 `source.yaml`/`links.yaml`/`cloud-sdk-tabs.yaml` 留守 `shared-docs/guides/`）；迁移读取路径并保持旧 `dev` 凭据与 `guides-shared-regeneration.js` 向下兼容 | 无 | `pnpm test:for-change` 全绿 + 只读 Fetch 验证既有共源 EN/ZH 零漂移 | [CD-WP0](./tasks/CD-WP0-shared-guides-config-consolidation.md) |
| **CD-WP1** | `cloud-docs` 核心与双路编译 | `cloud-docs/guides/` Schema（对齐 `shared-docs` `publish`/`metadata` 方言、`publish[].path` 变更告警与 `custom_edit_url`）、统一 `image upload` 模块（EN 复用 `sharedImageUploader` 传 S3、ZH 传阿里云 OSS 不可变 `shared/<sha256>.<ext>`）、`zdoc` 站内互链/锚点与图床 URL 校验器（仅复用 `references.ts`/`anchors.ts`）、`projectCurrentNext` 轻量双路投影 + `filter.ts` + `@zilliz/mdtomd` + `site` + `shared-docs/core/merge` 与 `check`/`build` CLI | CD-WP0 | 单源双手册产物、双通道无同名标题锚点冲突与 `cloud-pages/<id>.json` 凭据达标 | [CD-WP1](./tasks/CD-WP1-cloud-docs-core-and-image-upload.md) |
| **CD-WP2** | PR 图片自动上云 Bot、门禁与权限 | `.vscode/settings.json` 原生 `Cmd+V` 贴图配置 + 两阶段受信任隔离的 PR Bot（`cloud-docs-image-offload-prepare.yml` 无 Secrets 收集 → `cloud-docs-image-offload.yml` `workflow_run` 受信任 `master` 上下文上传 S3/OSS、原地改写绝对 URL、删图、`--force-with-lease` 单 commit 重写、PR 评论预览与 `git pull --rebase` 提示、必配 `CLOUD_DOCS_IMAGE_BOT_TOKEN` 原生重触必过 CI）；`cloud-docs-validate.yml`（无 `paths` 过滤 + 零图片入库硬门禁）、`master` 分支保护登记、`CODEOWNERS` 与工作流策略守卫 | CD-WP1 | 带图 PR 自动清洗变绿、纯文字 PR 不触发 Bot、Fork PR 清晰拦截，审批归属生效 | [CD-WP2](./tasks/CD-WP2-pr-image-offload-bot-and-validate.md) |
| **CD-WP3** | Fetch 混源路由与 WP14 守卫 | 扩展 `sharedPageRouting.js` 与 Guides Fetch/Checkpoint/Preflight/Table/Writer 全链路识别 `git:cloud-docs` 并按 `page_url` 绑定（`page.yaml` `publish` 接管飞书表格 `targets` 列）、增加双源重名 fail-closed 拦截（`CLOUD_FEISHU_DUPLICATE`）、`active.json` 旧飞书 token 桥接、WP14 防误改守卫覆盖 `cloud-page` | CD-WP1 | 混源渲染、重名阻断、历史互链解析与飞书误改拦截全通过 | [CD-WP3](./tasks/CD-WP3-mixed-source-fetch-routing-and-guard.md) |
| **CD-WP4** | `localized-docs` 扩展与原生中文支持 | 中文 `page.yaml` 补齐 `publish`/`metadata.beta`、`en_source.cloud_page`（`manual` 默认 `guides` 并放开 `guides-byoc`，扩展 `baseline.ts`/`draft.ts`/`en-reader.ts`/`schedule.ts`/`translate-zh-guides.yml`）、`mode: zh_only`、可选 `bilingual_sync`；`assemble.ts` 接入 `filter.ts` 并打通中文多输出 `content/zh-CN/byoc/` 交接；中文换图接入 `CD-WP2` PR Bot 阿里云 OSS 自动上云、零入库门禁与 `site-validation.yml` Vitest 单测 | CD-WP1, CD-WP2, CD-WP3 | 英译中自动起草、中文 BYOC 双手册、原生中文 PR 校验、旧配置兼容与 OSS 零入库闭环全通 | [CD-WP4](./tasks/CD-WP4-localized-docs-cloud-and-zh-only.md) |
| **CD-WP5** | 飞书存量导出与等价 Diff CLI | `cloud-docs import-feishu`（快照剥壳、SaaS/BYOC 差异提取为 `<include target="saas\|paas">`、`faqs` 拆为独立页、飞书互链改写、原样保留存量 `<NextChannel>`、迁前迁后零回归 Diff） | CD-WP1 | 不可解析互链阻塞、大差异标红、0 漂移门禁生效 | [CD-WP5](./tasks/CD-WP5-feishu-import-and-equivalence-diff-cli.md) |
| **CD-WP6** | 隔离回放与 Wave 0 试点 | 真实保留产物隔离 bare remote 回放；6–8 篇样本页（含复杂表格页与 1 篇 `zh_only`）通过 7 类试点场景并完成切流 | 全部前置 WP | 7 类试点验收全绿，发布证据闭环 | [CD-WP6](./tasks/CD-WP6-replay-verification-and-wave0-pilot.md) |

- **工程周期预估（并行模式）**：7 个 WP 约 **5–7 天**完成代码合入与 Wave 0 验收；实际迁移延续至 Wave 4。

---

## 2. Phase 3 · Git 目录、自动发布与飞书退役

> [Phase 3 工程实施计划与任务拆解](./git-toc-and-feishu-retirement.md)记录现状、历史验收证据和清理条件。

| 编号 | 名称 | 状态 | 核心交付范围 | 任务卡 |
|---|---|---|---|---|
| **TOC-WP1** | `toc/` Schema、校验与导出 CLI | ✅ 已上线（[`#2319`](https://github.com/zilliztech/zdoc/pull/2319) + 瘦身 [`#2386`](https://github.com/zilliztech/zdoc/pull/2386)/[`#2387`](https://github.com/zilliztech/zdoc/pull/2387)） | `toc/{en,zh-CN}/guides/` 声明式目录、`toc validate`/`build`/`export-feishu`/`pr-diff`、默认派生零手写 `key:`、`extra_sidebars` 简写与 `toc-validate.yml` PR 门禁 | [TOC-WP1](./tasks/TOC-WP1-toc-schema-validator-and-exporter.md) |
| **TOC-WP2** | 目录影子比对 | 比对工具已交付 | [#2326](https://github.com/zilliztech/zdoc/pull/2326) 实现六项比对。双站历史日志和侧栏结果已复核，连续观察时长未达 3–5 天，待负责人决定验收方式 | [TOC-WP2](./tasks/TOC-WP2-shadow-mode-comparison.md) |
| **TOC-WP3** | Git 目录与 Shared 适配 | 已切流 | [#2330](https://github.com/zilliztech/zdoc/pull/2330) 和 [#2332](https://github.com/zilliztech/zdoc/pull/2332) 接入 Git 目录，发布收据确认 `toc_source: git` | [TOC-WP3](./tasks/TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md) |
| **TOC-WP4** | 同步与自动发布 | 已有生产写入 dev 的证据 | [#2343](https://github.com/zilliztech/zdoc/pull/2343) 提供离线内核，[#2440](https://github.com/zilliztech/zdoc/pull/2440) 将自动发布接入同步流程。[#2629](https://github.com/zilliztech/zdoc/pull/2629) 加入 Shared 复用和锁内提前退出，实际命中、翻译与异常恢复仍需分别验收 | [TOC-WP4](./tasks/TOC-WP4-single-push-router-and-incremental-publish.md) |
| **TOC-WP5** | 旧依赖清理 | 待验收 | 先迁移工作流、快照和回放消费者，保留 Fetch 回退和 Reference，再逐项清理 | [TOC-WP5](./tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) |

---

## 3. Phase 4 · 按特性发布

**2026-12-22**　[英文业务试点](feature-release-pilot.md)已到 UAT。按[独立实施计划](feature-based-release.md)推进。保留 current / next 两个视图和 Shared 的独立版本流程。

| 工作包 | 已具备 | 待验收 | 依赖 |
| --- | --- | --- | --- |
| [FF-WP1 核心与发布验证](tasks/FF-WP1-feature-release-pilot.md) | 英文正文、单页目录、英文预览 UAT、隔离组合与增量对照、只读审批核验 | [负责人走读和环境核对](tasks/FF-WP1-jenkins-acceptance.md)、首次转正与恢复 | Git Guides 与目录 |
| [FF-WP2 生命周期](tasks/FF-WP2-feature-lifecycle.md) | 旧页兼容、人工核对 | 急修提醒、分批迁移、等价清理 | WP1 组合样本，清理另需生产验收 |
| [FF-WP3 中文](tasks/FF-WP3-feature-localization.md) | 中文单页绑定与现有翻译流程 | 译文复用、原生中文可行性 | WP1 已发布英文样本 |

**后续提案（待评审）**　[按 Cloud 版本分批发布](../design/14d-cloud-release-batches.md)在现有三个工作包之外补充多人确认、部分提升和 REST 补发。先做只读盘点，再按[验收清单](cloud-release-batches.md)逐项验证。既有试点的完成记录不能作为新流程的发布证据。

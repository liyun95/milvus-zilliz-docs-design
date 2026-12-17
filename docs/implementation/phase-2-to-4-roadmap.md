# Phase 2–4 工程实施计划与工作包拆解

**状态**：Phase 2 已 100% 结项上线；Phase 3 已完成 `TOC-WP1`–`TOC-WP3`、`TOC-WP4a`、`GUIDES_TOC_SOURCE=git` 切流及 `toc/` 体验瘦身（连续两班定时 Fetch `#49771973129`、`#49868750241` 全绿），`TOC-WP4b` 方案已完成对抗式复审修订、待二轮复审（2026-12-17，基于 `zilliztech/zdoc` `origin/master@a2f4a128f` / `origin/dev@2bc09df92`） · **产品需求**：[Phase 2 PRD](../prd/cloud-only-guides.md) / [Phase 3 PRD](../prd/git-toc-and-feishu-retirement.md) / [Phase 4 PRD](../prd/feature-based-release.md) · **技术契约**：[技术设计 12](../design/12-cloud-only-guides.md) / [技术设计 13](../design/13-git-toc-and-pure-git-fetch.md) / [技术设计 14](../design/14-feature-based-release.md)

沿用 Phase 1 与中文 Guides 已验证的 **Controller（拆包、接口锁定与审阅）+ 并行 Worker + 一卡一 PR** 协作模式；每张 PR 须满足 `pnpm test:for-change` 零矩阵缺口、分支保护检查全绿与真实保留产物隔离回放验收。

按**三段线性路线（路线甲）**分阶段交付，每阶段聚焦单一目标：先完成 Cloud-only 正文上 Git（Phase 2），再完成 `toc/` 目录上 Git 与飞书多维表格退役（Phase 3），最后在 100% 纯 Git 正文 + `toc/` 底座上一步到位交付完整版按特性发布（Phase 4，与 `shared-docs` 上游版本线保持清晰解耦）。

> **与 Phase 1 收尾的协作边界**：剩余可共源页面的核查与扩面迁移作为 Phase 1 收尾在独立工作流推进，不阻塞 Phase 2 工程研发与 Wave 0–2（优先切流确定性 Cloud-only 池）；仅 Wave 3 最终收尾等待 Phase 1 共源清单锁定即可。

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
                         Wave 1 → Wave 2（确定性 Cloud-only 池）→ Wave 3（全量收尾）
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

- **工程周期预估（并行模式）**：7 个 WP 约 **5–7 天**完成代码合入与 Wave 0 验收；随后进入 Wave 1–3 分波次迁移。

---

## 2. Phase 3：Git 目录（`toc/`）、飞书退役与纯 Git 自动发布（5 个工程 WP · 🚧 切流完成，推进 `TOC-WP4b`）

> **详细实施计划与任务卡**：见 [Phase 3 工程实施计划与任务拆解](./git-toc-and-feishu-retirement.md)（含最新现网校准、已合入 PR 证据与 `TOC-WP4b` 修订方案）。

| 编号 | 名称 | 状态 | 核心交付范围 | 任务卡 |
|---|---|---|---|---|
| **TOC-WP1** | `toc/` Schema、校验与导出 CLI | ✅ 已上线（[`#2319`](https://github.com/zilliztech/zdoc/pull/2319) + 瘦身 [`#2386`](https://github.com/zilliztech/zdoc/pull/2386)/[`#2387`](https://github.com/zilliztech/zdoc/pull/2387)） | `toc/{en,zh-CN}/guides/` 声明式目录、`toc validate`/`build`/`export-feishu`/`pr-diff`、默认派生零手写 `key:`、`extra_sidebars` 简写与 `toc-validate.yml` PR 门禁 | [TOC-WP1](./tasks/TOC-WP1-toc-schema-validator-and-exporter.md) |
| **TOC-WP2** | Shadow Mode 影子比对 | ✅ 已完成（[`#2326`](https://github.com/zilliztech/zdoc/pull/2326)） | 6 项规范化对比轴与 `_assemble-guides.yml` 只读旁路；连续多轮 0-diff 达成切流门槛，切流后由 `#2386` 在 `git` 模式自动跳过 | [TOC-WP2](./tasks/TOC-WP2-shadow-mode-comparison.md) |
| **TOC-WP3** | 控制面权威切流与 `shared-docs` 适配 | ✅ 已上线（[`#2330`](https://github.com/zilliztech/zdoc/pull/2330)/[`#2332`](https://github.com/zilliztech/zdoc/pull/2332)） | 仓库变量 `GUIDES_TOC_SOURCE=git` 已上线（保留 1–2 周 `feishu` 回退窗），首班纯 Git TOC 生产 Fetch [`#49741344361`](https://github.com/zilliztech/zdoc/actions/runs/49741344361) 与两班定时 Fetch [`#49771973129`](https://github.com/zilliztech/zdoc/actions/runs/49771973129)/[`#49868750241`](https://github.com/zilliztech/zdoc/actions/runs/49868750241) 验收全绿，`shared-docs/adapters/` 脱离飞书快照 | [TOC-WP3](./tasks/TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md) |
| **TOC-WP4** | 单一 `push: master` 分流与纯 Git 增量自动发布 | 🚧 **`WP4a` ✅ 已合入（[`#2343`](https://github.com/zilliztech/zdoc/pull/2343)）<br>`WP4b` 📋 已修订待复审** | `WP4a` 离线骨架已合入；`WP4b` 按 **PR A（引擎现网等价加固与双视界）→ PR B（3-Job 路由、Policy 闭环与只读干跑，开关默认 `false`）→ 准入关 C（多 writer 对账、翻译容量/删页闭环、双树 T2 与 4 层验收）** 推进 | [TOC-WP4](./tasks/TOC-WP4-single-push-router-and-incremental-publish.md) |
| **TOC-WP5** | 历史桥接、旧工作流与 Lark Guides 代码清理 | ⏳ 待回退观察窗满期启动 | 全仓 0 残留 `feishu.cn` 互链验证；退役 `_render-guides-table.yml` / `fetch-guides-requested.yml`、移除 Guides 飞书凭证与死代码（保留 SDK Reference 最小路径，且在 T1/T2/T3 消费方迁离前保留在用快照与必需 `active.json` 证据） | [TOC-WP5](./tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) |

---

## 3. Phase 4：按特性发布（Feature-based Release，3 个轻量工程 WP）

经过与 `shared-docs` 的彻底解耦（不改动 `shared-docs` 内核与 `lock.yaml` Promote 链），Phase 4 在完备的纯 Git 正文 + `toc/` 底座上一步到位交付段落级 + 整页级按特性发布：

| 编号 | 名称 | 核心交付范围 | 依赖 | 退出门槛 |
|---|---|---|---|---|
| **FF-WP1** | Feature Flags 纯内核与 `cloud-docs`/`toc/` 接入 | `releases/features/<id>.yaml` Schema（必填 3 行 + 可选 `depends_on`/`sites`）、唯一 `<Feature>` 标签解析（含同表并发拦截）、以 `features/project.ts` 替换 Phase 2 `projectCurrentNext`、`toc/` 扩展 `feature`/`retired_by` 绑定（含观察期 `TOC_ORPHAN_PAGE` 豁免）、分级 `CODEOWNERS` 与发布依赖图纳入 `releases/features/` | TOC-WP4 | `platform-privileges` 表格整行替换、`toc/` 整页联动、冲突/同表/嵌套/外内序/倒序全拦 |
| **FF-WP2** | Hotfix 检测、存量转换与一键清理 CLI | `hotfix.ts`（按 `section anchor + <Next> 相似度` 对比 `base`/`head` 哈希，覆盖所有未发 `<Next id="...">` 分支）；`features migrate-legacy-next` 存量零漂移转换并开启 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`；`features cleanup <id>` 折叠正文（含 `depends_on` 后继外层 ID 重绑定）、清理 `toc/` 与旧页 `ja-JP` 缓存、删除特性 YAML 与 100% 字节等价门禁 | FF-WP1 | Hotfix 不阻断急修；存量清零后禁原始 `<NextChannel>` 生效；清理 0 字节漂移 |
| **FF-WP3** | 中文两类路径防噪音联动 | 守住设计 11 `dev` 英文单向消费边界：日常英译中复用 `handoff/promote.ts` 并增强 `diff.ts` 支持同页多特性（发 A 留 B）复用已有译文零重译；`zh_only` 与 `bilingual_sync` 页直接支持 `<Feature>` 投影并接入 `mergeMarkdown` 合并双路与 `cleanup-feature` 折叠 | FF-WP1 | 通道提升与清理 0 误触重译 PR；原生中文 `<Feature>` 双路合并全通；`shared-docs` 零回归 |

- **工程周期预估（并行模式）**：3 个 WP 约 **3–4 天**完成交付与全生命周期闭环验收。

# milvus-zilliz-docs-design

Milvus × Zilliz Cloud 文档协作体系的**维护指南、产品方案与技术设计仓库**，供文档团队与工程团队共同使用和演进。

目标是将共享与本地化文档逐步纳入 Git 流水线管理，减少跨产品重复维护与人工翻译搬运，并逐步完成飞书多维表格退役与纯 Git 发布；Milvus 继续沿用既有发布流程。

> **双仓分工**：本仓库维护**体系导航、文档维护者操作指南、产品方案（PRD）与技术设计**；工具侧的**线上运维、Fetch 发布、恢复与排障手册**随代码维护在 [`zilliztech/zdoc`](https://github.com/zilliztech/zdoc/blob/master/README.md)（`README.md` 与 `runbook/`）。

---

## 按角色快速进入

### 我是文档维护者（日常写作 / 审 PR / 发版）

- **[文档维护指南目录](docs/guides/README.md)**（只收录已上线跑通的日常操作）
  - [英文共享页日常维护指南](docs/guides/en-shared-guides.md) — 同源内容改哪里、审上游更新 PR、UAT 升版到 Prod、新页接入与常见排障
  - [中文 Guides 翻译审校与维护指南](docs/guides/zh-guides-review.md) — 每日自动翻译 PR 审校、网页改稿、暂缓/手工模式切换与新页接入
- **[共享页写法速查](docs/prd/authoring-spec.md)** — 文件结构、命名块、`transforms` 与错误码速查附录
- **[术语表](docs/glossary.md)** — 统一概念与名词定义

### 我是工具 / 工程维护者（架构与运维）

- **[技术设计](docs/design/README.md)** — 系统架构、接口规则、双通道合并、归属守卫、中文翻译管线与 Phase 2–4 技术设计
- **[Phase 2–4 工程路线图](docs/implementation/phase-2-to-4-roadmap.md)** — Cloud-only 上 Git（7 WP）、Git `toc/` 与退役飞书（5 WP）及按特性发布（3 WP）的工作包拆解与依赖
- **[zdoc 运维 Runbook](https://github.com/zilliztech/zdoc/blob/master/README.md)** — 生产 Fetch、Master→Dev 同步、恢复与回放操作（维护在 `zdoc` 仓库）
- **[实施记录与验收基线](docs/implementation/README.md)** — Phase 1（WP0–WP15）与中文 Guides（ZH-WP0a–ZH-WP6b）交付地图与需求清单

---

## 各工作线全景

[第三、四阶段验收清单](docs/implementation/phase-3-4-acceptance-2026-12-23.md)按文档工程、负责人、部署平台和业务窗口分工。作者可继续走日常维护流程。

| 工作线 | 当前状态 | 面向维护者 | 方案与技术设计 |
| --- | --- | --- | --- |
| **英文 Shared Guides（Phase 1）** | ✅ **工程结项，134 篇已上线**（与 Cloud-only 一起在 Phase 2 切换时共 428 篇英文指南） | [英文共享页日常维护指南](docs/guides/en-shared-guides.md) | [Phase 1 PRD](docs/prd/shared-guides.md) · [技术设计 01–09](docs/design/README.md) |
| **中文 Guides 翻译管线（Phase 1）** | ✅ **工程结项，367/367 全量上线**（工作日 08:00 自动巡检） | [中文 Guides 翻译审校指南](docs/guides/zh-guides-review.md) | [中文 Guides 方案](docs/prd/zh-cn-guides.md) · [技术设计 11](docs/design/11-zh-cn-translation-pipeline.md) |
| **Cloud-only Guides 上 Git（Phase 2）** | ✅ **全量结项上线**（切换时 EN 428/428 + ZH 367/367，0 飞书正文与图片） | [Cloud-only 作者指南](https://liyun95.github.io/zilliz-writers-toolkit/workflows/cloud-only-guides/) | [Phase 2 PRD](docs/prd/cloud-only-guides.md) · [技术设计 12](docs/design/12-cloud-only-guides.md) · [实施计划与任务卡](docs/implementation/cloud-only-guides.md) |
| **Git 目录（`toc/`）与飞书退役（Phase 3）** | Git 目录、自动发布与复用优化已运行，恢复和历史依赖清理待验收 | [目录指南](https://liyun95.github.io/zilliz-writers-toolkit/workflows/sidebar-navigation/) · [发布与回退](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback) | [Phase 3 PRD](docs/prd/git-toc-and-feishu-retirement.md) · [技术设计 13](docs/design/13-git-toc-and-pure-git-fetch.md) · [实施计划与任务卡](docs/implementation/git-toc-and-feishu-retirement.md) |
| **按特性发布（Phase 4）** | 英文预览已通过 UAT，转正与撤回已完成[隔离验收](docs/implementation/feature-rollout-rehearsal-2026-12-23.md)。已[只读核对历史部署](docs/implementation/tasks/FF-WP1-jenkins-acceptance.md#用现有权限核对一次发布)，未启用自动调度，功能仍在预览 | [操作手册](https://github.com/zilliztech/zdoc/blob/master/runbook/release-channel-gating.md#releasing-one-feature-in-git-managed-guides) · [试点复盘](docs/implementation/feature-release-pilot.md) | [PRD](docs/prd/feature-based-release.md) · [技术设计 14](docs/design/14-feature-based-release.md) · [实施计划](docs/implementation/feature-based-release.md) |
| **Cloud 分批发布（Phase 4 扩展）** | 2026-12-28 提案，待工程验证 | 当前仍按[单特性流程](https://liyun95.github.io/zilliz-writers-toolkit/workflows/feature-based-releases/)操作 | [需求](docs/prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](docs/design/14d-cloud-release-batches.md) · [开发任务](docs/implementation/tasks/cloud-release-batches.md) · [验收及手册更新依据](docs/implementation/cloud-release-batches.md) |
| **SDK Reference** | 🚧 **试点 / 演进中** | — | [SDK Reference PRD](docs/prd/sdk-reference.md) · [技术设计 10](docs/design/10-sdk-reference.md) |

2026-12-22 的 [Git Guides 发布收据](https://github.com/zilliztech/zdoc/blob/4b4243bd32763875a7860cdad3716cb74b4217e2/generated/guides-publish-state.json)记录了英文 429 篇（134 篇 Shared、295 篇 Cloud）和中文 367 篇。该记录对应写入 `dev` 的产物。环境部署另行核对。

> 完整 PRD 目录见 [docs/prd/README.md](docs/prd/README.md)。

---

## 线上真实范例与历史归档

### 线上真实范例（推荐直接对照 `zdoc` `master`）

- 仅变量替换（整篇复用）：[`delete-entities`](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/delete-entities)
- 补充 Cloud CLI 示例：[`filtered-search`](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/filtered-search)
- Cloud 差异替换 + 中文双通道示例：[`manage-collections`（EN）](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/manage-collections) · [`manage-collections`（ZH）](https://github.com/zilliztech/zdoc/tree/master/localized-docs/zh-CN/guides/pages/manage-collections)

<details>
<summary>历史实施记录、早期原型样例与前期调研归档（工程审计与回溯用）</summary>

- **实施记录与任务卡（Phase 1 已结项）**：
  - [Phase 1 实现指南与项目地图](docs/implementation/README.md)（WP0–WP15，0 / 152 待办）
  - [Phase 1 实施计划](docs/implementation/phase-1.md)（原始范围与验收基线）
  - [中文 Guides 工程实施计划](docs/implementation/zh-cn-guides.md)（ZH-WP0a–ZH-WP6b，95/95 激活）
  - [方案总览（2026-10-13 对齐会冻结稿）](docs/prd/shared-guides-proposal.md)
- **早期设计原型样例（`examples/`，早于最终接口定稿，日常写作请优先对照上方线上范例）**：
  - [Delete Entities 原型](examples/delete-entities/walkthrough.md)
  - [Filtered Search 原型](examples/filtered-search/walkthrough.md)
  - [双 commit 通道原型](examples/filtered-search/two-commit/walkthrough.md)
- **前期调研与核验证据（`research/`）**：
  - [行业实践](research/open-source-and-cloud-docs-practices.md)、[现有工具链](research/current-publication-chains-audit.md)、[能力复用](research/md2md-zdoc-reuse-audit.md)、[恢复能力](research/recovery-capability-audit.md)、[代码变体与发布通道](research/zdoc-variants-and-channels-audit.md)

</details>

---

## 目录结构

- `docs/guides/`：面向文档维护者的日常操作指南（随新能力上线逐篇补充）。
- `docs/prd/`：各工作线产品方案与需求文档。
- `docs/design/`：面向工具维护者的技术设计与接口约定。
- `docs/implementation/`：工作包拆解、任务卡、walkthrough 与需求覆盖清单（Phase 1 已结项归档；含 Phase 2–4 工程路线图）。
- `examples/` & `research/`：早期设计原型样例与前期调研审计证据。

# milvus-zilliz-docs-design

Milvus × Zilliz Cloud 文档同源设计仓库，维护方案、架构、实施约定与设计样例，供文档团队和工程团队共同评审、演进和参考。

目标是让共享正文在 **milvus-docs** 维护一份，由 **zdoc** 消费并结合 Cloud 产品差异生成页面，逐步让飞书退出文档生产链。Milvus 继续使用既有发布流程。

当前已完成 Phase 1 全部工程交付并进入全量生产运行（2026-12-07）：英文 `shared-docs` 全部工作包（WP0–WP15）已在 `zilliztech/zdoc` `origin/master`（`7c6e216a0`）**100% 结项**（`spec/pending.json` = `{}`，**0 / 152** 待办），英文 Guides **95/95** 篇已在 `dev` 激活；中文 Guides 翻译管线已完成 **95/95** 篇建仓，其中 **94/95** 篇已在 `dev`（`9b1cdcc5a`）切流上线（仅余 `trie-index-type` 1 篇待定时首译切流）。详细交付记录见[Phase 1 实现指南 §4.4 项目地图](docs/implementation/README.md#44-项目地图)与[中文 Guides 工程实施计划](docs/implementation/zh-cn-guides.md)，原始范围与验收基线见[Phase 1 实施计划](docs/implementation/phase-1.md)。

## 设计文档

| 文档 | 回答的问题 |
|---|---|
| [产品方案与需求（PRD）](docs/prd/README.md) | 各工作线方案与产品需求总入口（含共享文档、SDK Reference 与中文 Guides） |
| ├─ [方案总览](docs/prd/shared-guides-proposal.md) | 为什么改、目标工作方式是什么、怎样逐步演进？（2026-10-13 对齐会材料，已冻结） |
| ├─ [Phase 1 产品需求](docs/prd/shared-guides.md) | Phase 1 交付后，文档工程师和文档负责人怎样工作、网站上看到什么、出错时怎样处理？（评审与验收依据） |
| ├─ [共享页写法速查](docs/prd/authoring-spec.md) | 产品需求的附录：作者要写的文件、字段与出错情形速查表（中文部分待试点后补全） |
| ├─ [SDK Reference 产品需求](docs/prd/sdk-reference.md) | 从 `web-content` 生成 Cloud SDK Reference 的产品需求（Rust 试点，草稿） |
| ├─ [中文 Guides 翻译方案（对齐稿）](docs/prd/zh-cn-guides.md) | 为什么把中文 Guides 迁入 Git、文档团队每天怎么审/写、怎么接进现有系统与平滑切流（2026-11-26 已定稿） |
| ├─ [Phase 2 产品需求：Cloud-only Guides 上 Git](docs/prd/cloud-only-guides.md) | 手册级共享资产收口（`config/guides/`）、Cloud-only 英文/中文上 Git、既有 `<include>` 双手册过滤与分波次迁移 |
| ├─ [Phase 3 产品需求：Git 目录（`toc/`）与飞书退役](docs/prd/git-toc-and-feishu-retirement.md) | EN/ZH 独立 `toc/` 目录树、Shadow Mode 零停机退役飞书多维表格与纯 Git 增量自动发布 |
| └─ [Phase 4 产品需求：按特性发布](docs/prd/feature-based-release.md) | `releases/features/<id>.yaml`、唯一 `<Feature>` 标签（含表格整行替换）、`toc/` 整页联动、Hotfix 哈希检测与一键清理 |
| [技术设计](docs/design/README.md) | 工具怎样实现产品需求：架构、数据文件、各环节的实现规则？（面向 zdoc 与 md2md 维护者） |
| [Phase 1 实施计划](docs/implementation/phase-1.md) | Phase 1 做什么、按什么顺序、怎样算完成？含待确认事项的唯一清单（面向实施者与评审人） |
| [Phase 1 实现指南](docs/implementation/README.md) | 共享文档 Phase 1 实现怎样切分工作包、验证与审阅？含任务卡（面向实现 Agent 与审阅人） |
| [中文 Guides 工程实施计划](docs/implementation/zh-cn-guides.md) | 中文 Guides 翻译与发布流水线的工作包拆解、依赖顺序、去阻塞策略与首批任务卡（ZH-WP0a–ZH-WP6b） |
| [Phase 2–4 工程路线图](docs/implementation/phase-2-to-4-roadmap.md) | Phase 2 Cloud-only 上 Git（7 WP）、Phase 3 Git `toc/` 与退役飞书（5 WP）及 Phase 4 按特性发布（3 WP）的工作包拆解与依赖 |
| [术语表](docs/glossary.md) | 本方案用到的术语分别指什么？ |

## 设计样例

- [Delete Entities](examples/delete-entities/walkthrough.md)：整篇复用，仅通过变量处理连接值差异。
- [Filtered Search](examples/filtered-search/walkthrough.md)：产品名与连接变量、共享多语言代码，以及 Cloud CLI 的补充。
- [双 commit 通道](examples/filtered-search/two-commit/walkthrough.md)（原型，规则见技术设计 04）：Prod 与 UAT 各读一个 milvus-docs 版本，不同的块自动包进 NextChannel。

OpenAI embedding 页是第三个试点候选，用于验证前提条件整节替换和凭证参数的代码行替换，尚未制作样例；差异分析见 [zdoc 代码变体与发布通道核验](research/zdoc-variants-and-channels-audit.md#3-openai-页对照)。

每篇样例包含作者输入、生成结果及适用边界，具体说明随样例维护。样例仍是接口定义之前的草案写法，与[产品需求](docs/prd/shared-guides.md)、[技术设计](docs/design/README.md)不一致处以它们为准，待接口确认后更新。

## 目录与维护

- `docs/`：当前方案、架构与工程约定。
- `examples/`：用于验证约定的独立样例。
- `research/`：行业调研与现有工程能力的核验依据。

调研入口：[行业实践](research/open-source-and-cloud-docs-practices.md)、[现有工具链](research/current-publication-chains-audit.md)、[能力复用](research/md2md-zdoc-reuse-audit.md)、[恢复能力](research/recovery-capability-audit.md)、[代码变体与发布通道](research/zdoc-variants-and-channels-audit.md)。事实核验以各文档记录的日期和固定修订为准。

设计结论更新到对应文档，接口变更同步检查受影响样例，会议安排和评审问题留在具体提案中。生产原文与工具实现仍在各产品仓库维护，本仓库保留设计及其验证材料。

# 产品方案与需求（PRD）

本目录汇集各工作线的产品方案、需求文档与作者速查，面向文档团队与工程团队评审对齐。各工作线的工程实现规则见[技术设计](../design/README.md)，排期与任务卡见[实施与实现](../implementation/README.md)，统一术语见[术语表](../glossary.md)。

| 工作线 | 文档 | 定位 | 状态 |
|---|---|---|---|
| **共享文档（英文 Guides）** | [方案总览](./shared-guides-proposal.md) | 为什么改、目标工作方式与演进路线（2026-10-13 对齐会材料） | 已冻结 |
| **共享文档（英文 Guides）** | [Phase 1 产品需求](./shared-guides.md) | Phase 1 交付行为、10 个核心场景与作者写法（评审与验收依据） | 已评审（Phase 1） |
| **共享文档（英文 Guides）** | [共享页写法速查](./authoring-spec.md) | PRD 附录：作者要写的文件、字段与错误定位速查（中文部分待试点后补全） | 草稿（待补中文速查） |
| **SDK Reference** | [SDK Reference 产品需求](./sdk-reference.md) | 从 `web-content` 生成 Cloud SDK Reference（Rust 试点）的产品需求 | 草稿 |
| **中文 Guides 翻译** | [中文 Guides 翻译方案（对齐稿）](./zh-cn-guides.md) | 中文 Guides 迁入 Git、日常增量审校、双通道发布与平滑切流方案 | 已对齐定稿（2026-11-26） |
| **Cloud-only Guides（Phase 2a）** | [Cloud-only Guides 上 Git](./cloud-only-guides.md) | 手册共享资产收口（`config/guides/`）、Cloud-only 中英文迁入 Git、双手册投影与分波次切流 | 评审对齐稿（2026-12-07） |
| **按特性发布（Phase 2b）** | [全局按特性发布（Feature Flags）](./feature-based-release.md) | 全局 `releases/features/<id>.yaml`、JSX 特性标签、并行特性/急修/单发/撤回/清理与全站联动 | 评审对齐稿（2026-12-07） |
| **Git 目录与退役飞书（Phase 3）** | [Git 目录管理、飞书多维表格退役与纯 Git 自动发布](./git-catalog-and-feishu-retirement.md) | EN/ZH 独立目录树、Shadow Mode 零停机退役 Bitable、合入自动触发纯 Git 增量发布 | 评审对齐稿（2026-12-07） |

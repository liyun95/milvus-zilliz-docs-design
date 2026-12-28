# 产品方案与需求（PRD）

本目录汇集各工作线的产品方案与需求文档，面向文档团队与工程团队评审对齐。日常操作请直接看[文档维护指南](../guides/README.md)，工程实现规则见[技术设计](../design/README.md)，实施与结项记录见[实施与实现](../implementation/README.md)，统一术语见[术语表](../glossary.md)。

| 工作线 | 文档 | 定位 | 状态 |
|---|---|---|---|
| **共享文档（英文 Guides）** | [方案总览](./shared-guides-proposal.md) | 为什么改、目标工作方式与演进路线（2026-10-13 对齐会材料） | 历史提案（已冻结） |
| **共享文档（英文 Guides）** | [Phase 1 产品需求](./shared-guides.md) | Phase 1 交付行为、10 个核心场景与作者写法（验收依据） | 已落地（As-Built） |
| **共享文档（英文 Guides）** | [共享页写法速查](./authoring-spec.md) | PRD 附录：文件结构、字段与错误定位速查（日常流程见 [Guides](../guides/README.md)） | 速查附录（已落地） |
| **中文 Guides 翻译** | [中文 Guides 翻译方案（对齐稿）](./zh-cn-guides.md) | 中文 Guides 迁入 Git、日常增量审校、双通道发布与平滑切流方案 | 已落地（As-Built） |
| **Cloud-only Guides（Phase 2）** | [Cloud-only Guides 上 Git](./cloud-only-guides.md) | 零图片入库（PR Bot 自动上云剥离）、Cloud-only 中英文迁入 Git、既有 `<include>` 双手册过滤与分波次切流 | [正文迁移已完成](../implementation/cloud-only-guides.md) |
| **Git 目录与退役飞书（Phase 3）** | [Git 目录（`toc/`）、飞书多维表格退役与纯 Git 自动发布](./git-toc-and-feishu-retirement.md) | EN/ZH 独立 `toc/` 目录树、Shadow Mode 零停机退役 Bitable、合入自动触发纯 Git 增量发布 | [Git 发布已运行，清理待验收](../implementation/git-toc-and-feishu-retirement.md) |
| **按特性发布（Phase 4）** | [按特性发布（Feature-based Release）](./feature-based-release.md) | 功能归属、发布通道、独立转正与撤回、兼容条件 | 英文 UAT 试点（2026-12-21） |
| **Cloud 分批发布（Phase 4 扩展）** | [按 Cloud 版本分批发布](./feature-based-release.md#按-cloud-版本分批发布) | 按版本汇总、多人确认、部分发布和存量补发 | 提案（2026-12-28） |
| **SDK Reference** | [SDK Reference 产品需求](./sdk-reference.md) | 从 `web-content` 生成 Cloud SDK Reference（Rust 试点）的产品需求 | 草稿 / 演进中 |

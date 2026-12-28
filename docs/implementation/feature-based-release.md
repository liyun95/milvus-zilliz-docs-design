# Phase 4 实施计划 · 按特性发布

2026-12-23 更新。适用于 zdoc Git Guides。[PRD](../prd/feature-based-release.md) · [技术设计 14](../design/14-feature-based-release.md) · [路线图](phase-2-to-4-roadmap.md) · [StructArray 复盘](feature-release-pilot.md)

[12 月 23 日隔离验收](feature-rollout-rehearsal-2026-12-23.md)包含两个功能、部署登记、双视图检查、历史迁移和中文复用。登记、浏览器采集和急修提示的使用范围以 [zdoc 操作手册](https://github.com/zilliztech/zdoc/blob/master/runbook/feature-release.md)为准。已用现有权限[对照历史部署和站点版本](tasks/FF-WP1-jenkins-acceptance.md#用现有权限核对一次发布)，没有启动部署。

[三轮走读与发布条件](phase-3-4-acceptance-2026-12-23.md#第四阶段)说明每本手册应出现的内容。测试先由文档负责人完成。真实转正需要业务批准与新候选的当前部署记录。

## 当前基线

| 能力 | 证据 | 下一道验收 |
| --- | --- | --- |
| 功能声明、英文投影、单页目录绑定、只读影响报告 | [工具 PR #2557](https://github.com/zilliztech/zdoc/pull/2557) 和[测试](https://github.com/zilliztech/zdoc/tree/master/packages/docs-tooling/src/features/testing) | 复核目录、依赖与页面组合样本 |
| 跨页预览和产品过滤 | [内容 PR #2562](https://github.com/zilliztech/zdoc/pull/2562) 和[同步 PR #2564](https://github.com/zilliztech/zdoc/pull/2564)，英文 UAT 四个页面符合预期 | 文档负责人在同一候选上核对两种视图及手册差异 |
| 发 A 留 B、回到预览 | 已完成隔离组合与[转正和撤回对照](https://github.com/liyun95/zdoc/actions/runs/50974001481) | 由文档负责人自行走读。首次生产发布按业务窗口另行授权 |
| 站点构建和审批 | 声明变化仍触发两站处理。已有只读负责人审核检查 | [内部任务、页面验收与人工放行](tasks/FF-WP1-jenkins-acceptance.md) |
| 兼容、清理和中文 | 旧页可继续使用现有语法。中文目录可绑定单页 | 评审[作者工具](../design/14b-feature-lifecycle-audit.md)与[中文复用方案](../design/14c-feature-localization.md)，等待首发和恢复演练后再清理 |

## 交付顺序

**新增提案 · 2026-12-28**　[按 Cloud 版本分批发布的实施与验收](cloud-release-batches.md)列出新流程的验证样本和手册更新条件。下表仍是原试点的交付记录。

| 批次 | 主责与依赖 | 独立交付物 | 通过条件 |
| --- | --- | --- | --- |
| 0 · 统一作者入口 | 文档团队，基于已合入的工具 | PRD、技术设计、本文、任务卡、复盘、Toolkit 和 zdoc Skill | 示例经真实 CLI 核验，网站构建和 Skill 契约通过。分别记录评审、合并和发布状态 |
| 1 · 扩大试点 | 作者与文档负责人，依赖批次 0 | [FF-WP1](tasks/FF-WP1-feature-release-pilot.md) 的组合用例、负责人走读和发布检查表 | 同一候选中 A 进入 current、B 仍在 next，撤回后正文和目录恢复。未授权上线时止于隔离环境或指定 UAT |
| 2 · 降低等待与误发风险 | 工程与发布负责人，依赖批次 1 的基准用例 | 按[设计 14A](../design/14a-english-guides-uat.md)先只读核对已完成的构建，再按自动调度的实际缺口安排联调 | 等价、拒绝错误版本、重复事件去重和失败回退均有证据，生产仍需审批 |
| 3 · 内容生命周期 | 作者与工程，依赖批次 1 | [FF-WP2](tasks/FF-WP2-feature-lifecycle.md) 的急修提示、迁移及清理分别评审 | 在真实旧页比较通道输出，恢复演练通过后再考虑弃用 |
| 4 · 中文扩展 | 本地化团队，依赖批次 1 的英文样本 | [FF-WP3](tasks/FF-WP3-feature-localization.md) 的译文复用验证与原生中文可行性结论 | 守住已发布英文输入边界，已有双发页保持兼容，由中文负责人决定是否扩大 |

批次 2、3、4 可以独立推进。每个可独立回退的交付物单独评审。首次生产验证由业务窗口决定，不要求先完成中文扩展或批量迁移。保留 Shared Guides 的独立 Promote 和既有 Jenkins 部署审批。

## 实施与交接

1. 在当前基线核对 [zdoc runbook](https://github.com/zilliztech/zdoc/blob/master/runbook/release-channel-gating.md#releasing-one-feature-in-git-managed-guides)。工程改动先按 `pnpm test:for-change -- <paths>` 选取检查，对 PR 完整差异再跑一次。内容和工具走受审的 `master` PR，经验证的同步流程进入 `dev`。
2. 工程 PR 记录目标、非目标、依赖、失败恢复和测试结果。涉及发布或翻译时，按仓库要求使用隔离远端回放保留产物，核对输入、清单、构建和发布收据。遇到未知远端状态先停止核实。
3. 发布记录按站点保存功能 ID、声明前后状态、依赖、评审结论、源提交、发布收据、候选摘要、当前与预览页面、验收人和时间。环境细节保留在内部记录。没有证据的项标注未验证。
4. 转正、撤回和删除由文档负责人审核。紧急恢复由发布负责人按已有流程处理，先恢复有成功生产发布记录的同站镜像，再对齐源稿。完成后同步更新任务卡和作者指南。

## 本轮交付物的验收

- 设计仓库首页、PRD、技术设计和路线图能找到试点边界、后续任务和真实证据。
- Toolkit 首页、侧栏、工作流、排错页和 AI 导出可找到 `workflows/feature-based-releases`。已有通道说明继续服务兼容场景。
- zdoc 的 `.agents/skills/zdoc-guides-writer/SKILL.md` 与 Claude 别名共用一个来源。以两篇英文指南和一个新目录项为样例，确认代理能区分模拟、转正和部署，且不向中文或 Shared 正文复制标签。

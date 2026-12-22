# TOC-WP5 · Guides 历史依赖与飞书凭证清理

**待验收。** 依赖 [WP4](./TOC-WP4-single-push-router-and-incremental-publish.md) 的稳定运行、可恢复性和消费方迁移。原计划保留 1–2 周观察窗。时间届满后仍需逐项确认退出条件。此任务不阻塞已经开始的 [Phase 4 英文试点](../feature-release-pilot.md)。

[设计 13](../../design/13-git-toc-and-pure-git-fetch.md) · [实施计划](../git-toc-and-feishu-retirement.md) · [发布与回退手册](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback)

## 12 月 23 日核查结果

[隔离验收](../feature-rollout-rehearsal-2026-12-23.md)在 master `34f171baac` 和 dev `4b4243bd32` 复核了既有依赖。空环境构建和三个离线回放套件通过。上游 Geometry 链接、Fetch 回退调用、历史权限归档与恢复核对尚未完成。下面各项按整体退出条件记录，不凭一次构建勾选清理完成。

## 先核查依赖

以下是 [zdoc 4c86a012d8](https://github.com/zilliztech/zdoc/tree/4c86a012d8e43c60afbfc103d1d280ccdd55ec13) 的检查范围。实施前重新核查受审版本、真实 dev 基线、工作流调用和恢复演练。

| 范围 | 风险 | 允许清理的条件 |
| --- | --- | --- |
| `_fetch-guides-sources.yml`、`_render-guides-table.yml` | [fetch-docs.yml](https://github.com/zilliztech/zdoc/blob/4c86a012d8/.github/workflows/fetch-docs.yml) 仍在两站调用。`fetch-guides-requested.yml` 与 `_fetch-guides-requested-sources.yml` 已不在这版工作流目录 | 先迁移全部调用方，验证 Git 正常发布、Fetch 回退和只读诊断，更新工作流策略与回放合同后再移除无引用文件 |
| 历史侧栏覆写、`sidebarLables.json`、`guides-layout.ts`、`transformReleaseNotes` 和 `insertToolsSidebarFragment` | 旧目录分支、导出器、回放、日文映射或其他手册可能仍使用 | 分项记录调用图与替代路径。比较两站 SaaS、BYOC、Tools、Release Notes、路由及日文标签 |
| `guides-uat-last-success.json`、`guides-zh-CN-uat-last-success.json`、`active.json` 和产物凭据 | 真实快照回放、Shared、Cloud 和中文发布校验仍需历史证据 | 替代读取路径须通过历史产物与恢复回放，保留旧记录可追溯性。不可按文件名批量删除 |
| `GUIDES_TOC_SOURCE=feishu` 与旧表格 | 旧目录回退和发布方回退是两项独立变更 | 归档只读权限记录、目录差异和恢复方案。证明保留 Git TOC 的 Fetch 回退路径可用后，再评审旧目录分支 |
| Reference 与共享基础设施 | SDK 仍可能使用 Lark Drive、快照和覆写目录 | 保留 `config/lark-docs.config.ts` 中仍在用的配置、共享依赖以及 `devOwnedPaths` 父目录。此卡不迁移 SDK 或修改 Shared 核心 |

## 验收顺序

1. **链接审计。** 在 `cloud-docs/`、`shared-docs/`、`localized-docs/`、`toc/` 与 dev 的 `content/{en,zh-CN}/{guides,byoc}` 中检查读者可见的链接和图片。列出未改写的内部飞书或 Lark 地址，逐条修复并重扫。公开帮助页和历史来源元数据单列。验收要求可发布内容中内部文档互链为零。
2. **凭证隔离。** 用空环境启动隔离验证，仅允许必要的工具链路径、临时目录和非敏感构建参数。使用干净的临时 HOME，不继承 `APP_ID`、`APP_SECRET`、`FEISHU_*`、`LARK_*` 或其他飞书凭证。预置锁定依赖和真实保留输入，阻断并记录对飞书 API 的请求。仅保存变量名和请求计数。验收同时要求凭证注入和 API 调用为零。
3. **所有权。** 对照 [master-tooling-sync.json](https://github.com/zilliztech/zdoc/blob/4c86a012d8/deploy/contracts/master-tooling-sync.json) 和测试矩阵区分工具、dev 发布状态和派生文件。工具和策略经 master PR 同步。dev 专属文件只能经受控发布或修复流程对账，派生文件在精确候选上重新生成。禁止在 master 直接删除 dev 专属快照或侧栏。
4. **隔离回放。** 预检归档，使用本地裸仓和固定提交，保留原始证据。确认 `test -e apps/docs/node_modules/jiti`，运行 `pnpm test:replay:git-toc`、`pnpm test:replay:cloud-pages`、`pnpm test:replay:pure-git-publish` 和 `pnpm test:replay:all`。另做真实保留产物回放，核对本地化输入清单、发布凭据和完整链接报告。禁止向真实 dev 写入或为补证启动付费翻译。
5. **发布决策。** 每项清理独立提审，附涉及的调用方、变更前后对照、失败恢复方法和负责人。变更前运行 `pnpm test:for-change -- <paths>`，交付前运行 `pnpm test:for-change -- --base origin/master --head HEAD` 并执行选中测试。任一依赖未迁离、证据缺失或远端状态未知时保留原路径。

## 完成条件

- [ ] 链接、工作流权限和零飞书凭证审计通过。策略测试覆盖所有仍能进入 Guides 的工作流及共享调用方，保留 Reference 所需权限。
- [ ] `pnpm check:localization-input-inventory`、`pnpm build:en`（含日文）和 `pnpm build:zh-CN` 在隔离基线通过。检查两站目录、直达链接、待发和退役路由以及已绑定功能的页面。
- [ ] 覆盖 SDK Reference、REST、CLI、Shared Promote、日文派发与中文增量翻译。运行 `pnpm test:rest-publication-contract`、`pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck` 和 `git diff --check`。
- [ ] 记录回放输入、结果、环境、归档权限与恢复验收。真实 UAT、翻译及生产证据分别核查，不将本地构建视为线上验收。

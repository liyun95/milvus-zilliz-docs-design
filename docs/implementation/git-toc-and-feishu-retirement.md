# Phase 3 实施计划 · Git 目录、自动发布与飞书退役

**2026-12-23**　Git 目录和 Git Guides 自动发布已运行。尚未完成的工作集中在回退、翻译、性能证据和历史依赖清理。作者可继续使用[目录指南](https://liyun95.github.io/zilliz-writers-toolkit/workflows/sidebar-navigation/)和[按特性发布指南](https://liyun95.github.io/zilliz-writers-toolkit/workflows/feature-based-releases/)。

[产品需求](../prd/git-toc-and-feishu-retirement.md) · [设计 13](../design/13-git-toc-and-pure-git-fetch.md) · [总路线图](./phase-2-to-4-roadmap.md)

## 1. 核验基线与验收范围

[12 月 23 日隔离核对](feature-rollout-rehearsal-2026-12-23.md)覆盖双站构建、链接报告、回退工作流和路由清单。[逐批耗时与依赖审计](phase-3-4-acceptance-2026-12-23.md#第三阶段)覆盖 15 批发布。Geometry 在英文、日文的两本手册中共四处引用同一内部链接，旧抓取入口仍传递应用凭证。保留现有回退与权限配置。

12 月 22 日的[优化与回放记录](tasks/TOC-WP4-single-push-router-and-incremental-publish.md#12-月-22-日复核)补充了后来合入的复用和快速退出能力。下面保留 12 月 21 日的取证基线。

按 [master 4c86a012d8](https://github.com/zilliztech/zdoc/tree/4c86a012d8e43c60afbfc103d1d280ccdd55ec13) 核对实现，按 [dev 50123a692c](https://github.com/zilliztech/zdoc/blob/50123a692c2d6b39adebec35e475ad08fc1fe4a5/generated/guides-publish-state.json) 核对发布状态。该收据对应 `master ab5830d7ba56`。代码核验版本比这次发布更新。

| PRD 目标 | 可复核证据 | 仍需补齐 |
| --- | --- | --- |
| 中英文目录由 Git 驱动 | [Git TOC 写入](https://github.com/zilliztech/zdoc/actions/runs/49741344361)、定时运行 [49771973129](https://github.com/zilliztech/zdoc/actions/runs/49771973129) 与 [49868750241](https://github.com/zilliztech/zdoc/actions/runs/49868750241)和后续 `toc_source: git` 收据 | [历史双站复核](./tasks/TOC-WP2-shadow-mode-comparison.md)覆盖五次零差异与切换前后目录。连续观察不足 3–5 天，需决定替代验收方式。另待 Bitable 权限归档和硬编码依赖清单 |
| 自动合批并写入 dev | [同步 #2572](https://github.com/zilliztech/zdoc/pull/2572) 及 [Guides 发布](https://github.com/zilliztech/zdoc/actions/runs/50777550441)包含多个 master 提交，另有[仅 Guides 样本](https://github.com/zilliztech/zdoc/actions/runs/50793281695) | 对典型文档变更分别统计合并至 dev、排队和执行耗时，验证 10 分钟目标及失败后的补发。混合改动和全量重建单列 |
| Guides 零飞书依赖 | 现有 Git TOC 和发布器提供验证入口 | 在隔离环境验证零凭证构建、历史回放、UAT 路由、中文和日文翻译以及 Reference 回归。发布收据无法证明这些结果 |

## 2. 工作包与交付顺序

```text
WP1 目录结构 → WP2 迁移比对 → WP3 切换 Git 目录
                                  ↓
                       WP4a 离线发布 → WP4b 接入同步
                                         ├─ Phase 4 英文试点
                                         └─ WP5 旧依赖清理（待验收）
```

| 工作包 | 实际交付 | 后续边界 |
| --- | --- | --- |
| [WP1](./tasks/TOC-WP1-toc-schema-validator-and-exporter.md) | [#2319](https://github.com/zilliztech/zdoc/pull/2319) 实现目录结构、编译、校验和导出，[#2386](https://github.com/zilliztech/zdoc/pull/2386) 简化作者语法 | 保留现行单页功能绑定及导航约束 |
| [WP2](./tasks/TOC-WP2-shadow-mode-comparison.md) | [#2326](https://github.com/zilliztech/zdoc/pull/2326) 接入迁移比对 | Git TOC 下跳过此旧比对。发布器 shadow 另有用途 |
| [WP3](./tasks/TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md) | [#2330](https://github.com/zilliztech/zdoc/pull/2330)、[#2332](https://github.com/zilliztech/zdoc/pull/2332) 接入 Git 目录与 Shared 适配器 | 仍有历史快照用于回放和产物校验 |
| [WP4](./tasks/TOC-WP4-single-push-router-and-incremental-publish.md) | [#2343](https://github.com/zilliztech/zdoc/pull/2343)、[#2440](https://github.com/zilliztech/zdoc/pull/2440) 交付规划器和同步后发布 | 先核对真实收据，再评估额外加固。按站水位、三作业拆分和跨运行熔断属于早期提案 |
| [WP5](./tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) | 待退出条件确认 | 先确认回退窗口与替代路径，迁移依赖，再逐项退役。不得删除仍有调用方的流程 |

历史调查见[12 月 17 日的实施计划](https://github.com/liyun95/milvus-zilliz-docs-design/blob/fd1c987d11d43f368a6f2b00b32c1a26575ffd7a/docs/implementation/git-toc-and-feishu-retirement.md)。其中的旧路径及当时发现的缺口须在执行前重新核实。

## 3. 通用质量与安全门禁（全 Phase 3 严守）

1. **一卡一 PR + 英文规范**：所有合入 `zdoc` 的代码、注释、测试名、报错、Commit 与 PR 说明一律英文（Conventional Commits）；向推动者汇报用中文。
2. **纯核心边界铁律**：`packages/docs-tooling/src/toc/core/**` 严禁直接导入 `node:fs`、`node:child_process`、网络、`lark/`、`adapters/` 或 `commands/`，由 `packages/docs-tooling/src/toc/testing/core-boundary.test.ts` 强制锁定。
3. **测试矩阵与工作流策略零缺口**：每个 PR 必须跑通 `pnpm test:for-change -- --base origin/master --head HEAD`、`pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck` 与 `git diff --check`。
4. **生产队列与安全底线**：
   - 绝不触碰真实 `origin/dev` 或启动付费 Translation；所有回放严格使用本地临时 bare remote；
   - 保持唯一生产写锁 `concurrency: { group: docs-production-dev, queue: max }`，可复用子工作流不得重申该锁；遇 `REMOTE_STATE_UNKNOWN` 立即安全停机。
5. **Partial Clone 安全**：严禁运行 `git rev-list --objects --all` 等全量对象扫描命令。

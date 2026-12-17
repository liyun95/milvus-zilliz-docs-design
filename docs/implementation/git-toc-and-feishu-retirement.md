# Phase 3：Git 目录（`toc/`）、飞书退役与纯 Git 自动发布工程实施计划与任务拆解

**状态**：🚧 **核心控制面已切流上线（2026-12-17，基于 `zilliztech/zdoc` `origin/master@a2f4a128f` 与 `origin/dev@2bc09df92` 核验）**——`TOC-WP1`–`TOC-WP3`、`TOC-WP4a`、`GUIDES_TOC_SOURCE=git` 切流及 `toc/` 体验瘦身已全部上线（连续两班定时 Fetch `#49771973129`、`#49868750241` 全绿，`#2384` T2 金丝雀 8/8 通过）；`TOC-WP4b` 方案已完成对抗式复审修订，待二轮复审通过后实施 · **产品需求**：[Phase 3 PRD：Git 目录与飞书多维表格退役](../prd/git-toc-and-feishu-retirement.md) · **技术契约**：[13 Git 目录（`toc/`）、飞书退役与纯 Git 发布](../design/13-git-toc-and-pure-git-fetch.md) · **跨阶段总览**：[Phase 2–4 实施路线图](./phase-2-to-4-roadmap.md)

本文定义 Phase 3（EN/ZH 声明式 `toc/` 目录编译与校验、Shadow Mode 连续 0-diff 影子比对、`GUIDES_TOC_SOURCE=git` 权威切流与 `shared-docs` 适配器脱离飞书快照、单一 `push: master` 纯 Git 增量发布、以及零飞书 API 凭证收官）在 [`zilliztech/zdoc`](https://github.com/zilliztech/zdoc) 中的 5 个工作包拆解（`TOC-WP1`–`TOC-WP5`）、并行提速边界以及现网代码核验校准点。

---

## 1. 现网源码核验校准（必须严格遵守，防止踩坑）

在拆解任务卡前，已对照 `origin/master@ad9a0749d` 与 `origin/dev@5034a6de1` 实测核验以下 6 项关键现实，修正了设计 13 中与现网存在细微偏差的假设：

| # | 现网实况（实测验证） | 工程落地方案（锁定到对应 WP） |
|---|---|---|
| **1** | `sidebar-overrides/en/guides*.json` 与 `packages/docs-tooling/src/lark/meta/sidebarLables.json` 在 Guides 运行时**已是死代码**（`en/guides.legacy.ts` 与 `byoc.legacy.ts` 未调用 `applyOverrides`，现网 `guides*.sidebar.js` 中 0 条 `customProps.icon` / `collapsed`） | `TOC-WP1` 的 `toc/` Schema 完整支持可选 `icon`/`collapsed`/`label` 字段，但 **`toc export-feishu` 默认按现网实产导出（不把死覆写塞进初始 YAML）**，确保 `TOC-WP2` Shadow Mode 能达到 0-diff；`TOC-WP5` 清理这些死文件 |
| **2** | `config/translation/ja-JP-sidebar-labels.json` 现有 **129 条**词典键中，除 106 条 `category:` 与 1 条裸键 `"Release notes"` 外，还有 **15 条 `ref:` 与 7 条 `link:`**（共 22 条链接键） | `TOC-WP1` 在 `toc/` Schema 中除 `group.key` 外，**同时支持 `link` 节点的可选 `key` 字段**（以及必要时 `page` 节点的 `key`），`toc export-feishu` 自动保留全部既有 `category:` / `ref:` / `link:` 键，100% 保护 129 条日文侧边栏翻译 |
| **3** | 现网顶层分区顺序：EN SaaS 顺序为 `Get Started → Development → Management → Client Libraries(第4) → Tools → AI Models → Architecture → Solution`；EN BYOC 把 **`Deployment` 排在第 1 位**；ZH 的产品架构与解决方案 `key` 分别为 `category:tutorials/product-architecture` 与 `category:tutorials/solutions` | `toc/en/guides/index.yaml` 将 `Deployment`（`targets: [paas]`）排在第 1 位、`Solution`（`targets: [saas]`）排在末位、`Client Libraries` 排第 4——单份列表过滤后**同时 100% 精确还原 EN SaaS 与 EN BYOC 顶层顺序**，无需额外排序字段 |
| **4** | `release-channel-routes.txt` 与 `release-channel-retired-routes.txt` **不是由 Fetch 直接写出的**，而是由 Docusaurus `postBuild` 插件 `apps/docs/plugins/release-channel-routes/index.js` 扫描 Markdown frontmatter（`channel:` + `token:`）生成的 | `TOC-WP1` / `TOC-WP3` 在页面编译产物 frontmatter 注入规范的 `channel` 与 `sidebar_custom_props`（含同 slug `next` + `retire-in-next` 的 `navOnly: true` 语义）；`TOC-WP2` Shadow Mode 计算并比对由 `toc/` 推导出的预期屏蔽/退役路由集合与现网插件产出 |
| **5** | `packages/docs-tooling/src/shared-docs/` 中耦合 `guides-uat-last-success.json`、`active.json`、`record_id`、`tableId` 的非测试文件约 **24 个**（集中在 `adapters/guides-snapshot.ts`、`build-page.ts`、`promotion.ts` 及 `adapters/updates/*`） | `TOC-WP3` 通过在 `shared-docs/adapters/` 引入统一的 **Git `toc/` + manifest 适配器层**（保持 `shared-docs/core/` 纯核零改动、兼容 `GuidesBase` / 证据契约），将 `build-page`、`promotion` 与 `updates` 全部平滑脱离飞书快照与 `record_id` |
| **6** | `deploy/contracts/master-tooling-sync.json` 中的 `devOwnedPaths` 包含 `sidebar-overrides/en` 和 `packages/docs-tooling/src/lark/meta/{assembly,reports,snapshots}`，但其中仍存放着 **SDK Reference**（`python`/`java`/`go`/`cpp`/`node`/`cli`/`restful`）的覆写与快照 | `TOC-WP5` 仅删除其中 Guides 专属文件，**保留父目录在 `devOwnedPaths` 中**，严禁误伤 SDK Reference |
| **7** | **2026-12-16/17 现网校准（`a2f4a128f` / `2bc09df92`）**：① `#2384`（`6d99c54aa`）建立了 T1/T2/T3 三段式 dev 兼容性链，且 `03:23 UTC` `dev_real_asset_replay` 直接检出 `dev`；② 现网 `merge-base(dev, master) == master` 时 `snapshots` 回执仍落后于源文件，证明 `merge-base` 不可当作 Guides 发布基线；③ `origin/master` 残留 480 个中文 Guides 旧文件、`WP4a` 默认图床与生产不一致、缺少中文真实 `aliyunOssValidator` / `backfill-code-rules` / 共享图片 S3 闭环；④ `GUIDES_TOC_SOURCE=git` 刚切流需保留 1–2 周回退窗，且 `replay-cloud-pages.js` 仍消费 Guides 快照 | **`TOC-WP4b` 与 `TOC-WP5` 校准**：① `TOC-WP4b` 按 **PR A（引擎现网等价加固与双视界）→ PR B（3-Job 路由、完整 Policy 闭环、固定只读干跑，开关默认关闭）→ 切流准入关 C（Fetch 多 writer 对账、翻译容量/删页闭环、双树 T2 与全场景演练）** 交付；② 旧 workflow 退役移入 `TOC-WP5`，`fetch-docs.yml` 观察期内维持现网频率；③ `TOC-WP5` 严禁在 T1/T2/T3 消费方迁离前删除 `guides*.json` 快照与必需 `active.json` 证据 |

---

## 2. 工作包总览、依赖关系与推进波次

```text
【可与 Phase 2 Wave 2–4 并行启动，零生产影响】
  TOC-WP1 (packages/docs-tooling/src/toc/ 纯核心 + 校验 + 编译 + toc export-feishu + 初始 toc/ 导出 + PR 门禁)
     │
     ▼
  TOC-WP2 (Fetch 组装旁路 Shadow Mode 影子比对 6 项产物 + toc-shadow-diff.json 产物留存)
     │
     │  ── 硬闸口：Phase 2 100% 正文上 Git + 连续 3–5 天生产 Fetch Shadow Diff = 0 ──
     ▼
  TOC-WP3 (GUIDES_TOC_SOURCE=git 权威切流 + 1–2 周只读回退开关 + shared-docs/adapters/ 脱离飞书快照 + 飞书 Bitable 只读归档)
     │
     ▼
  TOC-WP4 (单一 push: master 双视界路由 + 引擎现网等价加固 + 双树 T2 + 开关灰度切流，PR A / PR B / 准入关 C)
     │
     │  ── 硬闸口：切流稳定 ≥ 1–2 周 + 纯 Git 发布与多 writer 对账全绿 ──
     ▼
  TOC-WP5 (全仓 0 飞书互链核验 + 退役旧 Guides 触发器 + 移除 Guides 飞书 API 凭证/死代码，保留在用快照直至回放迁移)
```

| 编号 | 名称 | 状态 | 核心交付范围 / 实证 | 任务卡 |
|---|---|---|---|---|
| **TOC-WP1** | `toc/` Schema、编译器、PR 校验与导出 CLI | ✅ **已上线**（[`#2319`](https://github.com/zilliztech/zdoc/pull/2319) + 瘦身 [`#2386`](https://github.com/zilliztech/zdoc/pull/2386)/[`#2387`](https://github.com/zilliztech/zdoc/pull/2387)） | `packages/docs-tooling/src/toc/` 纯核边界、`toc validate`/`build`/`export-feishu`/`pr-diff`、`.github/workflows/toc-validate.yml`；切流后完成体验瘦身（显式 `key:` `220→0`、`extra_sidebars` 简写、非阻断防误发 Prod 提醒、`ja-JP` 标签 0 缺失，`origin/dev@d96af8777`） | [TOC-WP1](./tasks/TOC-WP1-toc-schema-validator-and-exporter.md) |
| **TOC-WP2** | Shadow Mode 影子比对引擎与 Fetch 旁路接入 | ✅ **已完成**（[`#2326`](https://github.com/zilliztech/zdoc/pull/2326)） | 6 项规范化对比轴与 `_assemble-guides.yml` 只读旁路；连续多轮生产 Fetch EN/ZH 均达成 0-diff；切流后由 `#2386` 在 `git` 模式自动跳过 | [TOC-WP2](./tasks/TOC-WP2-shadow-mode-comparison.md) |
| **TOC-WP3** | `GUIDES_TOC_SOURCE=git` 权威切流与 `shared-docs` 适配 | ✅ **已切流上线**（[`#2330`](https://github.com/zilliztech/zdoc/pull/2330) + [`#2332`](https://github.com/zilliztech/zdoc/pull/2332)） | 仓库变量 `GUIDES_TOC_SOURCE=git` 生效；干跑 [`#49736736456`](https://github.com/zilliztech/zdoc/actions/runs/49736736456) 1,362 文件零正文漂移，首班线上生产 Fetch [`#49741344361`](https://github.com/zilliztech/zdoc/actions/runs/49741344361) → `origin/dev@ab174f1ee` 验收通过（`releases.sidebar.js` EN 42 / ZH 34 上线）；当前保留 1–2 周 `feishu` 回退窗 | [TOC-WP3](./tasks/TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md) |
| **TOC-WP4a** | 增量依赖图规划器与离线纯 Git 发布核心 | ✅ **已合入 `master`**（[`#2343`](https://github.com/zilliztech/zdoc/pull/2343) `2652f4533`） | `toc/core/incremental-plan.ts`、`scripts/docs-workflow/pure-git-guides-publish.js` 与 10 组隔离 bare remote 端到端回放（`replay-pure-git-publish.test.js`，10/10 全绿） | [TOC-WP4](./tasks/TOC-WP4-single-push-router-and-incremental-publish.md) |
| **TOC-WP4b** | 单一 `push: master` 路由接入、现网等价加固与切流准入 | 📋 **已完成对抗式复审修订，待二轮复审**（PR A + PR B + 准入关 C） | 补齐 8 项 P0 / 13 项 P1（双视界路由 + 显式 bootstrap + 多 writer 摘要对账 + 480 文件精确恢复 + 真实中文 OSS validator / `backfill-code-rules` + 生产图床与共享图片 S3 闭环 + 双树 T2 + 完整 Policy/3-Job 条件/凭证隔离 + 翻译 1 MiB 缓冲区与删页对账），置于 `PURE_GIT_AUTO_PUBLISH=false` 下分阶段验收切流 | [TOC-WP4](./tasks/TOC-WP4-single-push-router-and-incremental-publish.md) |
| **TOC-WP5** | 零飞书凭证收官、旧工作流退役与历史代码清理 | ⏳ **待 1–2 周回退观察窗满期启动** | 全仓 0 残留 `feishu.cn` 互链验证；退役 `_render-guides-table.yml` / `fetch-guides-requested.yml`、删除 `sidebar-overrides/en/guides*.json` / `sidebarLables.json` / `zh-CN/guides-layout.ts`、移除 Guides 飞书 API 凭证依赖（严格保留 SDK Reference 最小路径，且在 T1/T2/T3 消费方迁离前保留在用 Guides 快照与必需 `active.json` 证据） | [TOC-WP5](./tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) |

---

## 3. 通用质量与安全门禁（全 Phase 3 严守）

1. **一卡一 PR + 英文规范**：所有合入 `zdoc` 的代码、注释、测试名、报错、Commit 与 PR 说明一律英文（Conventional Commits）；向推动者汇报用中文。
2. **纯核心边界铁律**：`packages/docs-tooling/src/toc/core/**` 严禁直接导入 `node:fs`、`node:child_process`、网络、`lark/`、`adapters/` 或 `commands/`，由 `packages/docs-tooling/src/toc/testing/core-boundary.test.ts` 强制锁定。
3. **测试矩阵与工作流策略零缺口**：每个 PR 必须跑通 `pnpm test:for-change -- --base origin/master --head HEAD`、`pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck` 与 `git diff --check`。
4. **生产队列与安全底线**：
   - 绝不触碰真实 `origin/dev` 或启动付费 Translation；所有回放严格使用本地临时 bare remote；
   - 保持唯一生产写锁 `concurrency: { group: docs-production-dev, queue: max }`，可复用子工作流不得重申该锁；遇 `REMOTE_STATE_UNKNOWN` 立即安全停机。
5. **Partial Clone 安全**：严禁运行 `git rev-list --objects --all` 等全量对象扫描命令。

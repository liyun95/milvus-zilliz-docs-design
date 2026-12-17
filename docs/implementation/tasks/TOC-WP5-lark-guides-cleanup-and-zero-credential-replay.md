# TOC-WP5 零飞书凭证收官、历史桥接与 Lark Guides 代码清理

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 3 · 波次 5（最终收官）　**依赖**：[TOC-WP4](./TOC-WP4-single-push-router-and-incremental-publish.md) + 切流稳定 ≥ 1–2 周　**状态**：待启动

## 目标

在 1–2 周只读回退观察窗确认零异常满期后，完成 Guides 对飞书多维表格与飞书 API 的彻底解耦：全仓扫描确认 0 残留 `feishu.cn` 互链，退役旧飞书触发工作流（`_render-guides-table.yml`、`fetch-guides-requested.yml`、`_fetch-guides-requested-sources.yml`，原计划在 WP4 退役、现承接至回退窗满期后统一清理），删除死代码（`sidebar-overrides/en/guides*.json`、`sidebarLables.json`、`zh-CN/guides-layout.ts`、`transformReleaseNotes` 硬编码补丁）、移除 `GUIDES_TOC_SOURCE=feishu` 回退分支与纯飞书过渡回退逻辑（**在 T1/T2/T3 与发布权威完成迁移解耦前，保留仍在被消费的 Guides 快照与必需 `active.json` 历史证据**）、移除 Guides 工作流全部飞书 API 凭证依赖（同时**严格保留 SDK Reference `python`/`java`/`go`/`cpp` 的最小 Lark Drive 路径与 `devOwnedPaths` 父目录**），并通过**零飞书 API 凭证**的全站构建与隔离回放验收。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 3 技术设计 | [13 §1.1、§2.3、§7.1](../../design/13-git-toc-and-pure-git-fetch.md) | 零飞书凭证验收门槛、SDK Reference 隔离边界与历史补丁清理清单 |
| Phase 3 校准表 #1 & #6 | [git-toc-and-feishu-retirement.md §1](../git-toc-and-feishu-retirement.md) | 确认 `devOwnedPaths` 父目录仍为 SDK Reference 服务，只删 Guides 专属文件不删父目录 |
| 历史覆写与补丁文件 | `zdoc:sidebar-overrides/en/guides.json`、`sidebar-overrides/en/guides-byoc.json`、`packages/docs-tooling/src/lark/meta/sidebarLables.json`、`packages/site-config/src/sidebars/{en/guides.legacy.ts,zh-CN/guides.ts,zh-CN/guides-layout.ts}` | 逐项核实零调用方后安全删除/简化 |
| Lark 凭证与 SDK 边界 | `zdoc:config/lark-docs.config.ts`、`packages/docs-tooling/src/lark/**`、`.github/workflows/fetch-docs.yml`、`scripts/validate-workflow-policy.js` | 精准剥离 Guides 专属 Lark 代码与 `APP_ID`/`APP_SECRET` 依赖，严禁伤及 SDK Reference |

## 范围

| 可以改 | 不能改 |
|---|---|
| 删除 `packages/docs-tooling/src/lark/meta/sidebarLables.json`、简化 `packages/site-config/src/sidebars/{en/guides.legacy.ts,zh-CN/guides.ts}`（移除 `transformReleaseNotes` 与 `insertToolsSidebarFragment`，直接读取 `toc/` 生成的 `guides.sidebar.js` / `guides-byoc.sidebar.js` / `releases.sidebar.js`），删除 `packages/site-config/src/sidebars/zh-CN/guides-layout.ts` | `config/lark-docs.config.ts` 中 SDK Reference（`python`/`java`/`go`/`cpp`）配置与对应 Lark Drive 抓取代码 |
| 清理 Guides 专用 Lark 模块、退役删除 `.github/workflows/_render-guides-table.yml`、`.github/workflows/fetch-guides-requested.yml` 与 `.github/workflows/_fetch-guides-requested-sources.yml`（同步清理 `validate-workflow-policy.js` 中引用）、按需评估调整 `fetch-docs.yml` Guides 巡检频率、移除 `GUIDES_TOC_SOURCE=feishu` 回退分支及纯飞书过渡回退逻辑（保留 T1/T2/T3 与发布权威仍在消费的快照与必需 `active.json` 证据，待消费方迁离后再行清理） | `deploy/contracts/master-tooling-sync.json` 中 SDK Reference 仍依赖的 `devOwnedPaths` 父目录（`sidebar-overrides/en`、`packages/docs-tooling/src/lark/meta/snapshots` 等） |
| 清理 Guides 工作流中的飞书 API 凭证注入（`APP_ID`、`APP_SECRET`、`LARK_*` 等不再传给 Guides 作业），并在 `scripts/validate-workflow-policy.js` 锁定「Guides 工作流禁止声明飞书 API 凭证」规则 | `packages/docs-tooling/src/shared-docs/core/**` |
| 更新 `deploy/contracts/path-filters.json`、`scripts/validate-guides-coverage.js`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`README.md` 与 `runbook/` 运维手册 | ① 不在 `master` 直接删除 `devOwnedPaths` 里的文件（`sidebar-overrides/en/guides*.json`、`zh-CN/sidebars/tools.sidebar.js` 等通过受控 `dev` 对账步骤与 `localization-inputs.inventory.json` 刷新同步移除）；② **在 T1/T2/T3 实资产回放（`replay-cloud-pages.js`）及 `shared-pages`/`cloud-pages`/`localized-pages` 发布权威完成迁移解耦前，严禁删除仍在被消费的 `guides-uat-last-success.json`、`guides-zh-CN-uat-last-success.json` 与必需的 `active.json` 历史证据** |

## 接口与行为约定

1. **全仓零飞书互链前置审计**：
   - 扫描 `cloud-docs/`、`shared-docs/`、`localized-docs/`、`toc/` 与 `origin/dev:content/{en,zh-CN}/{guides,byoc}`，确认 0 条未改写的内部 `zilliverse.feishu.cn` / `larksuite.com` 文档互链（允许公开帮助页 `open.feishu.cn` / `open.larksuite.com`）。
2. **Guides 零飞书 API 凭证运行契约**：
   - 在完全清空 `APP_ID`、`APP_SECRET`、`FEISHU_*`、`LARK_*` 环境变量的隔离环境中，Guides 校验、编译、隔离 bare remote 回放、EN 整站构建（含 `ja-JP`）与 ZH 整站构建全部 100% 通过。
   - `scripts/validate-workflow-policy.js` 新增策略守卫：任何 Guides 发布/校验工作流不得引用飞书 API Secrets。
3. **SDK Reference 零回归证明**：
   - 保留 `sidebar-overrides/en/{cli,go,java,node,python,restful}.json` 及 `packages/docs-tooling/src/lark/meta/snapshots/{pymilvus30,javaV230,gov230,cppv30,nodejs30,cliv14}-uat-last-success.json` 与对应单测/契约测试全部绿灯。
4. **运维文档同步更新**：
   - 更新 `README.md` 与 `runbook/` 中涉及 Guides 飞书多维表格发布与恢复的旧操作说明，替换为 `toc/` 目录管理与纯 Git 发布 runbook。

## 完成的定义

- [ ] 全仓内部 `feishu.cn` 互链扫描结果为 0。
- [ ] 在 `env -u APP_ID -u APP_SECRET` 零飞书凭证隔离环境下，全部通过：
  - `pnpm test:replay:git-toc`、`pnpm test:replay:cloud-pages`、`pnpm test:replay:all`
  - `pnpm check:localization-input-inventory`
  - `pnpm build:en`（含 `ja-JP`）与 `pnpm build:zh-CN`（隔离验证前确认 `test -e apps/docs/node_modules/jiti`）。
- [ ] SDK Reference 相关全部单测与 REST/CLI 契约测试（`pnpm test:rest-publication-contract`）0 回归。
- [ ] `pnpm test:for-change -- --base origin/master --head HEAD`、`pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check` 全绿。
- [ ] Guides 飞书多维表格归档确认，Phase 3 全部 DoD 达成，可正式进入 Phase 4（`FF-WP1`）。

## 不做

- 不迁移或改动 SDK Reference（`python`/`java`/`go`/`cpp`/`node`）的 Lark Drive 抓取链路。
- 不提前引入 Phase 4 `<Feature>` 语法或特性开关（归属 `FF-WP1`）。

## 已知的坑

1. **切勿在 `master` PR 直接 `git rm` `devOwnedPaths` 文件，且严禁提前删除仍在消费的快照**：`sidebar-overrides/en/guides*.json`、`generated/zh-CN/sidebars/tools.sidebar.js` 属于 `devOwnedPaths`，须按仓库分支所有权契约在 `dev` 对账清理并同步更新 `localization-inputs.inventory.json`；而 `packages/docs-tooling/src/lark/meta/snapshots/guides*.json` 与必要 `active.json` 证据目前仍被 T1/T2/T3 回放（`replay-cloud-pages.js`）与发布权威消费，**必须在所有消费方完成迁移替代后再行清理**，避免误断 PR CI 与回放门禁。
2. **清理死测试前先核验是否覆盖 SDK Reference**：删除 Guides 专用 Lark 测试时，确保未误删共享给 SDK Reference 的通用工具测试。

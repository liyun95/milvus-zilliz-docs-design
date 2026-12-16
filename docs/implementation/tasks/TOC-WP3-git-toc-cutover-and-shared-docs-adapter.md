# TOC-WP3 `GUIDES_TOC_SOURCE=git` 权威切流、`shared-docs` 适配与飞书多维表格冻结

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 3 · 波次 3（权威源切换）　**依赖**：[TOC-WP2](./TOC-WP2-shadow-mode-comparison.md) + Phase 2 100% 正文上 Git　**状态**：✅ 已完成并切流上线（PR [`#2330`](https://github.com/zilliztech/zdoc/pull/2330) `cea9491cc` + PR [`#2332`](https://github.com/zilliztech/zdoc/pull/2332) `bd00253eb`；仓库变量 `GUIDES_TOC_SOURCE=git` 已生效，干跑 [`#49736736456`](https://github.com/zilliztech/zdoc/actions/runs/49736736456) 1,362 文件零正文漂移，首班线上生产 Fetch [`#49741344361`](https://github.com/zilliztech/zdoc/actions/runs/49741344361) → `origin/dev@ab174f1ee` 验收通过，当前处于 1–2 周 `feishu` 一键回退观察窗）

## 目标

将 EN 与 ZH Guides 的侧边栏导航和整页通道路由权威源从飞书多维表格切换至 `master:toc/`（通过可配置变量 `GUIDES_TOC_SOURCE=git`，保留 1–2 周切回 `feishu` 的应急回退开关）；同步将 `packages/docs-tooling/src/shared-docs/adapters/` 与 `shared-docs-promote-guides.yml` 从飞书快照/`record_id` 切换至 Git `toc/` + `shared-pages/` 发布凭据（严守 `shared-docs/core/` 纯核零改动）；交付 `pnpm test:replay:git-toc` 隔离回放套件，并在生产验收通过后将 EN/ZH Guides 飞书多维表格降权为只读归档。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 3 技术设计 | [13 §2.3、§3、§6.1、§7](../../design/13-git-toc-and-pure-git-fetch.md) | 控制面切流契约、回退开关窗口与 6 类验收场景 |
| Guides 侧边栏与组装链 | `zdoc:scripts/docs-workflow/generate-guides-sidebars.js`、`guides-tables.js`、`guides-assembly-identity.js`、`.github/workflows/_assemble-guides.yml`、`scripts/validate-guides-source-contract.js` | 接入 `GUIDES_TOC_SOURCE=git` 驱动侧边栏与页面通道注入，同时保留 `feishu` 回退路径 |
| 运行时侧边栏消费 | `zdoc:packages/site-config/src/sidebars/{en/guides.legacy.ts,en/byoc.legacy.ts,zh-CN/guides.ts,zh-CN/byoc.ts,zh-CN/guides-layout.ts}` | 在 `GUIDES_TOC_SOURCE=git` 下直接消费 `toc build` 产出的 `guides.sidebar.js`、`guides-byoc.sidebar.js` 与 `releases.sidebar.js`（同时兼容过渡期中文 `tools.sidebar.js` 契约） |
| `shared-docs/adapters/` 飞书耦合点 | `zdoc:packages/docs-tooling/src/shared-docs/adapters/{guides-snapshot.ts,types.ts,build-page.ts,promotion.ts}`、`commands/build.ts`、`adapters/updates/{batch-collection-contract.ts,guides-provider.ts,selected-lifecycle.ts,lifecycle.ts,runner.ts,batch-candidate.ts,batch-collection.ts,batch-discovery.ts,batch-scope-membership.ts,batch-scope-published-dependencies.ts,batch-source.ts,candidate.ts,guides-batch-registry.ts,local-runner.ts}` | 全面盘点 ~24 个依赖 `guides-uat-last-success.json` / `active.json` / `record_id` / `tableId` 的适配器文件，统一通过 `TocGuidesControlPlane` 适配器切至 Git `toc/` |
| Shared Docs 晋升工作流 | `zdoc:.github/workflows/shared-docs-promote-guides.yml`、`scripts/docs-workflow/shared-guides-promote/prepare.mjs` | 确认 WP13 UAT 晋升证据校验脱离 `record_id` 改为按 `page_id` + `toc/` + `shared-pages/` 凭据验签 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/toc/adapters/control-plane.ts`（新增：将 `toc/` + `shared-docs`/`cloud-docs`/`localized-docs` 清单投影为统一控制面视图） | `packages/docs-tooling/src/shared-docs/core/**`（严格禁止改 `shared-docs` 纯核与 `lock.yaml` 语义） |
| `scripts/docs-workflow/generate-guides-sidebars.js`、`guides-tables.js`、`guides-assembly-identity.js`、`guides-shared-publication.js`、`guides-cloud-sources.js`、`guides-localized-sources.js`、`validate-guides-source-contract.js` | `packages/docs-tooling/src/lark/` 中 SDK Reference（`python`/`java`/`go`/`cpp`/`node`/`cli`）代码 |
| `.github/workflows/_assemble-guides.yml`、`fetch-docs.yml`（支持 `GUIDES_TOC_SOURCE=git\|feishu` 开关，默认切换至 `git` 并保留应急回退） | `devOwnedPaths` |
| `packages/site-config/src/sidebars/{en/guides.legacy.ts,zh-CN/guides.ts}`（兼容加载 `releases.sidebar.js`，过渡期不破坏既有回退） | 不删除飞书代码或飞书凭证（留待 1–2 周回退窗满后的 `TOC-WP5`） |
| `packages/docs-tooling/src/shared-docs/adapters/**`、`commands/build.ts`、`.github/workflows/shared-docs-promote-guides.yml`、`scripts/docs-workflow/shared-guides-promote/**`（`toc` 控制面适配） | |
| `scripts/docs-workflow/replay-git-toc.test.js`、`package.json`（新增 `test:replay:git-toc`）、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`scripts/validate-workflow-policy.{js,test.js}` | |

## 接口与行为约定

1. **`GUIDES_TOC_SOURCE` 切换与 1–2 周安全回退**：
   - `GUIDES_TOC_SOURCE` 支持 `'git' | 'feishu'`；
   - 当 `GUIDES_TOC_SOURCE=git` 时：
     - Guides 组装阶段由 `toc build` 直接产出 `guides.sidebar.js`、`guides-byoc.sidebar.js`、`releases.sidebar.js`（及为兼容现有 `localization-inputs.inventory.json` 过渡期按需生成的 `zh-CN/sidebars/tools.sidebar.js`），不再调用 `standalone-cli.js --sidebarOnly` 读飞书表结构；
     - 页面 frontmatter 的 `channel: next | retire-in-next` 与 `sidebar_custom_props` 由 `toc/` 节点有效通道驱动（`apps/docs/plugins/release-channel-routes/index.js` 自动据此产出 `release-channel-routes.txt` 与 `release-channel-retired-routes.txt`）；
     - `guides-assembly-identity.js` 缓存指纹纳入 `toc/{en,zh-CN}/guides/**` 树哈希；
     - `generate-ja-sidebar-labels.js` 消费由 `toc/` 编译的 EN 双手册侧边栏，129 条日文标签 0 丢失。
   - 当紧急切回 `GUIDES_TOC_SOURCE=feishu` 时，仍可完整回退至既有飞书组装路径（保留 1–2 周窗口）。

2. **`shared-docs/adapters/` 脱离飞书快照与 `record_id`（严守 `shared-docs/core/` 零改动）**：
   - 在 `packages/docs-tooling/src/shared-docs/adapters/` 引入 `TocGuidesAdapter`（读取 `master:toc/en/guides/` + `dev:generated/en/manifests/shared-pages/guides/<page>.json`）：
     - **`build-page.ts` & `commands/build.ts`**：优先从 `toc/` 解析每页 `release_channel` 与 `channelAbsent` 集合，不再硬依赖 `guides-uat-last-success.json`；
     - **`promotion.ts` & `shared-docs-promote-guides.yml`**：UAT 晋升证据校验改为核验 `toc/` 有效通道 + `shared-pages/guides/<page>.json` 凭据 + `release-channel-routes.txt` 实产，不再要求 `active.json` 中的 `record_id` 1:1 匹配；
     - **`adapters/updates/*`**：`batch-collection-contract.ts`、`guides-provider.ts`、`selected-lifecycle.ts`、`batch-scope-membership.ts` 等在 Git TOC 模式下接受基于 `page_id` + `toc/` 状态的身份契约（`recordId` / `tableId` 可选或使用确定性 Git TOC 控制面标识，`retireReason` 兼容 `retire-in-next` 与从 `toc/` 移除），确保 `shared-guides-update.yml`、`shared-guides-batch-qualify.yml`、`shared-guides-validate.yml`、`shared-guides-finalize.yml` 全部在无飞书快照更新下稳定绿灯。

3. **隔离回放套件 `pnpm test:replay:git-toc`**：
   - 使用本地临时 bare remote 与真实保留产物，端到端验证：
     - EN + ZH 在 `GUIDES_TOC_SOURCE=git` 下零飞书 API 调用完成组装、构建与 `validate-guides-source-contract` / `validate-guides-coverage` / `validate-generated-sidebars` / `build:en` / `build:zh-CN`；
     - 原子页面拆分预演（`channel: next` + `retire-in-next`）与发版原子切换（删旧放新）两阶段 UAT/Prod 隔离；
     - `shared-docs promote-guides` 与 `shared-guides-update` 离线校验通过；
     - 切回 `GUIDES_TOC_SOURCE=feishu` 回退路径仍可用。

## 完成的定义

- [ ] 切流前置硬条件全部归档确认：Phase 2 Wave 0–4 正文 100% 上 Git 且 0 fallback；`TOC-WP2` Shadow Mode EN/ZH 均连续 3–5 天 `total_diffs === 0`。
- [ ] `packages/docs-tooling/src/shared-docs/core/**` 保持 0 改动（`git diff origin/master -- packages/docs-tooling/src/shared-docs/core/` 为空）。
- [ ] 全套相关单测与回放全绿：
  - `pnpm test:replay:git-toc`
  - `pnpm test:replay:cloud-pages`、`pnpm test:replay`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 矩阵缺口，跑完返回全部命令）
  - `pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。
- [ ] 合入后人工操作收口：运行一次 `GUIDES_TOC_SOURCE=git` 零翻译生产 Fetch 验收全站 EN/ZH/JA 产物无回归 → 经管理员审批将 EN/ZH Guides 飞书多维表格写权限收回，置为只读归档并开始 1–2 周回退观察窗。

## 不做

- 不修改 `sync-master-tooling-to-dev.yml` 架构或上线 `push: master` 增量自动发布（归属 `TOC-WP4`）。
- 不删除 `sidebar-overrides/en/guides*.json`、`sidebarLables.json`、`active.json` 桥接或 Guides 飞书 API 凭证（留待回退窗满后的 `TOC-WP5`）。

## 已知的坑

1. **`shared-docs/adapters/updates/` 强校验契约**：切勿直接删掉原有字段导致历史回放 fixture 失效；通过向后兼容的 schema union（`source: 'git-toc' | 'feishu-snapshot'`）保留历史回放测试全绿。
2. **Docusaurus `release-channel-routes` 插件与 `nginx.conf` 冲突检查**：切流后 `next` / `retire-in-next` 路由仍受 `deploy/contracts/nginx-gate-guards.js` 强校验，测试必须覆盖 `retire-in-next` 不提前写 301 的契约。

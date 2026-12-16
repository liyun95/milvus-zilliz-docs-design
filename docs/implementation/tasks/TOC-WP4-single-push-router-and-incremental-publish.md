# TOC-WP4 单一 `push: master` 分流入口与纯 Git 增量自动发布

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 3 · 波次 4（分钟级合入即发布）　**依赖**：[TOC-WP3](./TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md)（✅ 已上线）

**状态**：
- **`TOC-WP4a`（增量规划器 + 离线纯 Git 发布核心 + 10 组裸仓回放）**：✅ **已合入 `origin/master`**（PR [`#2343`](https://github.com/zilliztech/zdoc/pull/2343) `2652f4533`，基于 `origin/master@3a62c4ca1` 核验）
- **`TOC-WP4b`（T2 预写金丝雀闭环 + 单一 `push: master` 路由接线 + 开关灰度验收）**：📋 **方案待与 Anthony 对齐（2026-12-16，尚未动代码）**

---

## 目标

将 `push: master` 收口为**唯一路径分流路由入口**（就地升级 `.github/workflows/sync-master-tooling-to-dev.yml`），在仓库总开关 `PURE_GIT_AUTO_PUBLISH`（默认 `false`）保护下交付纯 Git 增量自动发布流水线：
- 典型文档/目录 PR 合入 `master` 后 **3–8 分钟、≤ 10 分钟**写入 `dev`；
- 实现并发合批（持锁时消费最新 `origin/master` HEAD）、单次失败自动自愈、同提交刷新 `localization-inputs.inventory.json` 与保活 `ja-JP` 英文检查点签名；
- 完整接入 `#2384`（`6d99c54aa`）引入的 **T2 预写实资产回放金丝雀**，确保纯 Git 写入路径同样严守「PR CI 绿 ⇒ sync 绿」不变式。

> **范围校准（2026-12-16）**：原设计中退役 `_render-guides-table.yml`、`_fetch-guides-requested-sources.yml` 与 `fetch-guides-requested.yml` 的动作**推迟至 [TOC-WP5](./TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)**，以保证 `GUIDES_TOC_SOURCE=feishu` 的 1–2 周应急回退窗口完整可用。

---

## `TOC-WP4a` 已交付资产（已合入 `zdoc#2343`）

| 组件（`origin/master`） | 已实现能力 | 实测状态 |
|---|---|---|
| `packages/docs-tooling/src/toc/core/incremental-plan.ts` | 纯依赖图规划器：`noop \| guides-only \| tooling-only \| mixed` 分流、单页/目录/配置/内核影响面计算、`en.needsUpstreamMilvusRepo` 判定、`forbiddenDevOwned` fail-closed | 已合入，纯 core 零 I/O |
| `scripts/docs-workflow/pure-git-guides-publish.js` | 纯 Git 增量发布引擎：隔离 worktree 编译、刷新 `localization-inputs.inventory.json`、写入 `generated/guides-publish-state.json`、严格拆分 EN（`docs(guides): publish fetched content`）与 ZH（`docs(guides-zh-CN): publish pure-git guides`）提交、`siteValidationCommands` 写前验证钩子、`REMOTE_STATE_UNKNOWN` 安全停机与漂移重试、零飞书凭证剥离 | 已合入，CLI 尚待暴露验证与 `--plan-only` 参数 |
| `scripts/docs-workflow/replay-pure-git-publish.test.js` | 10 组隔离 bare remote 端到端回放（`[WP4a-1]` ~ `[WP4a-10]`）：单页 EN 增量 + `ja-JP` checkpoint、EN/ZH 双提交隔离、3 PR 并发合批与中途失败自愈、路由分流与 `devOwnedPaths` 守卫、`REMOTE_STATE_UNKNOWN`、内核全量回退、`home.md` 保护与 `siteValidationCommands` 执行 | 10/10 全绿 |

---

## 要读的（`TOC-WP4b` 实施前置核验）

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 3 技术设计 | [13 §5、§6.1、§7.1](../../design/13-git-toc-and-pure-git-fetch.md) | 依赖图增量矩阵、单一 `push: master` 三类路径分流表与三项现网硬约束 |
| 现网 `push: master` 同步与契约测试 | `zdoc:.github/workflows/sync-master-tooling-to-dev.yml`、`scripts/docs-workflow/master-tooling-sync.js`、`regenerate-sync-candidate.js`、`deploy/contracts/master-tooling-sync.json`、`deploy/contracts/master-tooling-sync-workflow.test.mjs` | 掌握现网 `tooling_sha="$GITHUB_SHA"` 强断言、`verifySyncCandidate` 契约与 `17 */6 * * *` 定时 sync 机制 |
| T1/T2/T3 兼容性链（`#2384`） | `zdoc:.github/workflows/_assemble-guides.yml`（`Pre-write real-asset replay canary`）、`scripts/docs-workflow/replay-cloud-pages.{js,test.js}`、`scripts/docs-workflow/replay-harness-contract.test.js`、`runbook/replay-harnesses.md` | 确保纯 Git EN 写路径在 push `dev` 前执行同等 fail-closed T2 金丝雀并加契约锁死 |
| `ja-JP` 检查点与翻译派发 | `zdoc:scripts/docs-workflow/build-manual-translation-handoff.js`、`.github/workflows/translation-dispatcher.yml`、`.github/workflows/translate-zh-guides.yml` | 确认 `docs(guides): publish fetched content` + `commitTouchesEnglishSource`（`content/en` / `generated/en`）检测逻辑 |
| Guides 检查点边界 | `zdoc:packages/docs-tooling/src/workflows/groups.ts`、`.github/workflows/_fetch-guides-sources.yml` | 确认 `fetch-docs.yml` 不会删除根目录 `generated/guides-publish-state.json`，并复用 `guides-shared-sources.js --operation prepare-upstream` 按需拉取 `milvus-docs` |
| 工作流策略守卫 | `zdoc:scripts/validate-workflow-policy.{js,test.js}` | 掌握 `PRODUCTION_QUEUE_OWNERS`、`TOP_LEVEL_WRITER_INVENTORY`、`TOP_LEVEL_DIRECT_PUSH_JOBS` 的强校验点 |

---

## `TOC-WP4b` 需与 Anthony 对齐的 5 项关键决策

### 决策 1：单一 `push: master` 路由架构、总开关保护与双视界（Dual-Horizon）判定

就地升级 `.github/workflows/sync-master-tooling-to-dev.yml`，保持全仓**唯一** `push: master` 写 `dev` 入口，继续共用 `concurrency: { group: docs-production-dev, queue: max }`，不新增第二个写锁。

1. **仓库总开关 `vars.PURE_GIT_AUTO_PUBLISH`（默认 `false`）**：
   - `PURE_GIT_AUTO_PUBLISH != 'true'`（且非手动 `pure_git_guides_mode=dry_run`）：**100% 保持现网行为**（`tooling_sha="$GITHUB_SHA"`，仅走现有 `master-tooling-sync` PR），合入代码零风险。
   - `PURE_GIT_AUTO_PUBLISH == 'true'`：在 `push: master` 获取队列锁后实时解析最新 `origin/master` HEAD（并发 PR 自动合批，5 分钟连合 5 个 PR 最多执行 2 轮），并按**双视界**路由：
2. **双视界防漏判定（Dual-Horizon）**：
   - **Tooling 视界** = `git merge-base origin/dev <target_master_sha> .. <target_master_sha>`：判断是否有**尚未合入 `dev`** 的非 Guides 工具改动（避免漏掉之前失败或积压的工具提交）。
   - **Guides 视界** = `last_published_master_sha`（取 `dev:generated/guides-publish-state.json`，不存在或非祖先时回退 `merge-base`）`.. <target_master_sha>`：精准计算本次需要重编的 Guides 增量页面，避免重复重编已发布的 `guides-only` 提交。
3. **四类路由行为**：
   - **`guides-only`**（Tooling 视界无工具改动，Guides 视界有变更）：**跳过耗时 20–30 分钟的 `master-tooling-sync` PR**，直走纯 Git Guides 增量发布（3–8 分钟写 `dev`）。对应的 `cloud-docs/`、`shared-docs/`、`localized-docs/`、`toc/` 源码祖先由既有的 **`schedule: '17 */6 * * *'`** 定时 sync 或下一次 `tooling-only`/`mixed` PR 无冲突合并入 `dev`（这些路径均不在 `devOwnedPaths` 中，`verifySyncCandidate` 零冲突，T3 由写前 T2 保障全绿）。
   - **`tooling-only`**（仅有工具/前端/Nginx 301/REST/CLI/Terraform 改动）：仅走现网 `master-tooling-sync` PR，完全不变。
   - **`mixed`**（同时含工具或编译内核改动与 Guides 影响）：**先走 `master-tooling-sync` PR 合入 `dev`，再以更新后的 `dev` 为基线执行纯 Git Guides 发布**。
   - **`noop`**：安全退出，0 写入。
4. **`schedule: '17 */6 * * *'` 与 `workflow_dispatch`**：
   - 定时 `17 */6 * * *` 始终允许运行 `master-tooling-sync` 完成 `master→dev` 源码祖先收敛，并在存在未发布 Guides 增量时补齐。
   - `workflow_dispatch` 保留精确 40 位 `tooling_sha` 手动同步，同时新增可选 `pure_git_guides_mode: auto | off | dry_run`，支持切流前对真实 `origin/master` + `origin/dev` 执行零写入干跑。

### 决策 2：将 `#2384` T2 预写回放金丝雀 & Docusaurus 构建门禁接入纯 Git 写路径

在 `pure-git-guides-publish.js` 的隔离 `validationWorktree`（组合 `masterSha` 的测试框架 × `publicationWorktree` 新生成的 `guides-uat-last-success.json`）内，**push `dev` 前 fail-closed 执行**：
- **EN 受影响**：
  1. `pnpm check:localization-input-inventory`
  2. `node --test scripts/docs-workflow/replay-cloud-pages.test.js`（**T2 预写实资产金丝雀**，~70s，禁止 `continue-on-error`）
  3. `node scripts/run-doc-build-stage.js --build "pnpm run build:en" --skipLinkChecks --skipCardReporting`
- **ZH 受影响**：
  1. `pnpm check:localization-input-inventory`
  2. `node scripts/run-doc-build-stage.js --build "pnpm run build:zh-CN:site" --skipLinkChecks --skipCardReporting`
- 同步在 `scripts/docs-workflow/replay-harness-contract.test.js` 增加契约断言锁死纯 Git EN 写路径的 T2 金丝雀，并更新 `README.md` 与 `runbook/replay-harnesses.md` 的 T1/T2/T3 链路说明。
- **端到端耗时预算**：EN 单页 ~4–7 min，ZH 单页 ~3–5 min，均落在 **3–8 min（≤ 10 min）** 目标区间内。

### 决策 3：既有契约测试与 3-Job 拆分的显式更新点

1. **Workflow 拆分 3 个职责隔离的 Job**：`plan`（`contents: read`）→ `sync_tooling`（`actions/contents/pull-requests: write`，沿用既有 PR 合并逻辑）→ `publish_guides`（`contents: write`，**零飞书 secrets、零 PR 权限**）。
2. **`deploy/contracts/master-tooling-sync-workflow.test.mjs`**：
   - 更新 `push` 触发的 `tooling_sha` 断言：`PURE_GIT_AUTO_PUBLISH != 'true'` 维持 `$GITHUB_SHA`；`PURE_GIT_AUTO_PUBLISH == 'true'` 允许锁内解析最新 `origin/master` HEAD；`workflow_dispatch` 始终严格校验精确 `inputs.tooling_sha`。
   - 保持 `sync_tooling` **严禁直推 `dev`**（必须走 PR 合并）；允许 `publish_guides` 通过 `scripts/docs-workflow/pure-git-guides-publish.js` 执行受控 fast-forward 推送 + `REMOTE_STATE_UNKNOWN` 探针（与 `fetch-docs.yml` / `publish-translation.yml` 同构，保活 `ja-JP` 所需的线性 `docs(guides): publish fetched content` 提交拓扑）。
3. **`scripts/validate-workflow-policy.js`**：同步更新 `TOP_LEVEL_WRITER_INVENTORY` 与 `TOP_LEVEL_DIRECT_PUSH_JOBS` 中 `sync-master-tooling-to-dev.yml` 的 job 列表为 `['sync_tooling', 'publish_guides']`，确认无新增顶层写工作流、无重复并发锁。

### 决策 4：旧工作流退役延后至 `TOC-WP5` & 保留定时 `fetch-docs.yml` 观察期

- **不删除** `_render-guides-table.yml`、`fetch-guides-requested.yml`、`_fetch-guides-requested-sources.yml`（保留 1–2 周 `GUIDES_TOC_SOURCE=feishu` 回退窗，移入 `TOC-WP5`）。
- **暂不调整** `fetch-docs.yml` 的 `0 2,10,18 * * *` 巡检频率：已核实 `groups.ts` 不会误删 `generated/guides-publish-state.json`，定时 Fetch 继续负责 SDK Reference 并充当首周灰度安全网。
- **按需拉取 `milvus-docs`**：仅当 `plan.en.needsUpstreamMilvusRepo == true` 时才调用 `guides-shared-sources.js --operation prepare-upstream`；纯 `cloud-docs/` 与 `localized-docs/` PR **零外部仓库克隆**。

### 决策 5：零飞书凭证与下游翻译隔离

- `publish_guides` 仅传入 `ZH_CN_IMAGE_BED_URL` 变量与 `DOCS_TOOLING_ALIYUN_VALIDATOR_PROVIDER`，**不挂载任何飞书/Figma/LLM secrets**。
- 严禁在 `WP4b` 自动触发付费翻译：`ja-JP` 由 `translation-dispatcher.yml`（每小时 `:30`）通过 `resolvePublishedSourceUnit('guides')` 消费 `dev` 上的 `docs(guides): publish fetched content`；`zh-CN` 由 `translate-zh-guides.yml`（工作日 `08:00`）读取 `dev` 快照。

---

## `TOC-WP4b` 建议 2-PR 拆分与修改范围

| PR | 可以改 | 不能改 | 生产影响 |
|---|---|---|---|
| **PR A：引擎 CLI 与 T2 门禁就绪** | `scripts/docs-workflow/pure-git-guides-publish.js`（新增 `--plan-only` 双视界分类、`--en-validation-command` / `--zh-validation-command` 可重复 CLI 参数、`--github-output`）、`scripts/docs-workflow/replay-pure-git-publish.test.js`（新增双视界路由、T2 fail-closed 拦截与 `--plan-only` 回归用例） | 所有 `.github/workflows/*.yml`、`packages/docs-tooling/src/shared-docs/core/**`、`devOwnedPaths` | **0 影响** |
| **PR B：单一 `push: master` 路由接线（默认关闭）** | `.github/workflows/sync-master-tooling-to-dev.yml`、`deploy/contracts/master-tooling-sync-workflow.test.mjs`、`scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/replay-harness-contract.test.js`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`README.md`、`runbook/replay-harnesses.md` | `_render-guides-table.yml` / `fetch-guides-requested.yml`（延后 `TOC-WP5`）、`publish-translation.yml`、`devOwnedPaths` | **0 影响**（`PURE_GIT_AUTO_PUBLISH` 默认 `false`） |

---

## 完成的定义（切流前 4 层验证关卡）

### 第 1 层：设计对齐（改代码前）
- [ ] Anthony 确认上述 **5 项设计决策**（双视界与 `guides-only` 跳过 sync PR、T2 金丝雀接入、契约测试更新、旧 workflow 延后至 `WP5`）。
- [ ] `GUIDES_TOC_SOURCE=git` + `toc/` 体验瘦身已稳跑至少 **1–2 班定时 Fetch**，0 报错、0 回退。

### 第 2 层：本地 & PR 级离线契约与回放门禁（合入 `master` 前）
- [x] `WP4a`：`incremental-plan.ts` 通过 `core-boundary.test.ts`，`replay-pure-git-publish.test.js` 10/10 隔离裸仓回放全绿（PR `#2343`）。
- [ ] `WP4b` PR A & PR B 在独立 worktree 与 GitHub CI 均全绿，且经独立 adversarial review 批准：
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 矩阵缺口）
  - `pnpm test:replay:pure-git-publish`（含新增双视界 + T2 fail-closed 拦截用例）
  - `pnpm test:replay:cloud-pages`、`pnpm test:replay:contract`、`pnpm test:replay:all`
  - `pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`
  - `node --test deploy/contracts/master-tooling-sync-workflow.test.mjs scripts/docs-workflow/master-tooling-sync.test.js`
  - `pnpm typecheck`、`actionlint`、`git diff --check`

### 第 3 层：合入后「开关关闭 + 真实数据只读干跑」（零写入 `dev`）
- [ ] PR B 合入 `master` 时保持 `PURE_GIT_AUTO_PUBLISH` 未设置（等效 `false`），确认 1 次普通 `master-tooling-sync` 正常落盘 `dev`（0 回归）。
- [ ] 手动触发 `sync-master-tooling-to-dev.yml` `workflow_dispatch`（`pure_git_guides_mode=dry_run`），对着真实 `origin/master` 与 `origin/dev` 验证：`status: "dry_run"`、路由准确、T2 金丝雀 + inventory + 站点构建全绿、`origin/dev` 0 写入。

### 第 4 层：低峰期单 PR 灰度实测（确认全部指标后再常开）
开启 `gh variable set PURE_GIT_AUTO_PUBLISH --body true` 后依次验收：
- [ ] **样本 1（单篇 EN `cloud-docs` 微调）**：跳过 sync PR、0 次 `milvus-docs` 克隆、耗时 **3–8 min（≤ 10 min）**、T2 + `build:en` + inventory 全绿、`dev` 单条 EN commit subject 严格为 `docs(guides): publish fetched content` 且仅触及 EN 路径 + `guides-publish-state.json`。
- [ ] **样本 2（单篇 ZH `localized-docs` 微调）**：耗时 **3–6 min**、`dev` 单条 ZH commit subject 为 `docs(guides-zh-CN): publish pure-git guides`，不触及 `content/en` / `generated/en`。
- [ ] **样本 3（次日联动闭环）**：下一次 `17 */6 * * *` `master-tooling-sync` 成功收敛源码祖先且 `verifySyncCandidate`/T3 全绿；下一班 `translation-dispatcher` 精准命中 EN checkpoint SHA（`ja-JP` 0 停译）；次日 `08:00` `translate-zh-guides` 0 回归；下一班定时 `fetch-docs.yml` 未删除 `generated/guides-publish-state.json` 且 0 fallback。

### 一键应急回退
- 灰度期间若出现任何异常，1 秒执行 `gh variable set PURE_GIT_AUTO_PUBLISH --repo zilliztech/zdoc --body false` 立即退回现网行为（无需回滚代码），与 `GUIDES_TOC_SOURCE=git|feishu` 完全正交；遇 `REMOTE_STATE_UNKNOWN` 严格安全停机核实，禁止 force-push 或盲目重试。

---

## 不做

- 不在 1–2 周回退观察窗期满前删除 `_render-guides-table.yml`、`fetch-guides-requested.yml`、Guides 飞书代码、历史覆写文件或飞书 API 凭证（统一留待 `TOC-WP5`）。
- 不实现 Phase 4 `<Feature>` 标签或 `releases/features/*.yaml`（留待 `FF-WP1`）。

## 已知的坑

1. **`master-tooling-sync-workflow.test.mjs` 两处强断言**：该测试当前断言 `push` 事件必须传 `tooling_sha="$GITHUB_SHA"` 且 workflow 文件不直推 `refs/heads/dev`；`WP4b` 需精准区分「`sync_tooling` 仍严守 PR 合并」与「`publish_guides` 受控 fast-forward 推送」，不可整体削弱 `sync_tooling` 契约。
2. **`ja-JP` 停译隐形雷区**：切勿把 EN 与 ZH 产物塞进同一条提交或用 merge commit 包裹，否则 `commitTouchesEnglishSource` 或精确 subject 匹配会失效导致 `ja-JP` 静默停译。
3. **`guides-only` 后紧跟 `tooling-only` 的双视界盲区**：若仅看 `last_published_master_sha..HEAD` 判断是否需要 `sync_tooling`，可能遗漏之前失败未合入 `dev` 的 tooling 提交；必须用 `merge-base(dev, HEAD)..HEAD` 判 tooling 视界、用 `last_published_master_sha..HEAD` 判 Guides 视界。

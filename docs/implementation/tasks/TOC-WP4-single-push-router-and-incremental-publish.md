# TOC-WP4 单一 `push: master` 分流入口与纯 Git 增量自动发布

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 3 · 波次 4（纯 Git 增量自动发布）　**依赖**：[TOC-WP3](./TOC-WP3-git-toc-cutover-and-shared-docs-adapter.md)（✅ 已上线）

**状态（2026-12-17，基于 `zdoc` `origin/master@a2f4a128f` / `origin/dev@2bc09df92` 核验）**：
- **`TOC-WP4a`（增量规划器 + 离线纯 Git 发布核心 + 10 组合成裸仓回放）**：✅ **已合入 `origin/master`**（PR [`#2343`](https://github.com/zilliztech/zdoc/pull/2343) `2652f4533`）
- **`TOC-WP4b`（现网等价加固 + 单一 `push: master` 路由接线 + 分阶段生产切流门禁）**：📋 **已完成对抗式设计复审修订（补齐 8 项 P0、13 项 P1 与 4 项 P2），待复审通过后按 PR A → PR B → 切流准入关 C 实施**

---

## 目标

将 `push: master` 收口为**唯一路径分流路由入口**（就地升级 `.github/workflows/sync-master-tooling-to-dev.yml`），在仓库总开关 `PURE_GIT_AUTO_PUBLISH`（默认 `false`）保护下交付具备**现网生产等价性**的纯 Git 增量自动发布流水线：
- **安全优先于加速**：彻底消除 `merge-base` 误当 Guides 发布基线的漏发风险、消除定时 Fetch 双写导致的 revert/漂移风险、补齐中文构建 worktree 清理（480 个历史残留）、真实 Aliyun OSS validator 注入、中文代码语言规范化、生产图床与共享图片对象校验/上传闭环；
- **端到端验证等价**：完整纳入 `#2384`（`6d99c54aa`）建立的 T1/T2/T3 兼容性链（同时覆盖实际待推 `dev` 树与前向 `master` 树）、跨站构建范围（含 `canonicalEnglishTools`）、以及固定不可由输入扩展的生产验证配置；
- **可控提速与分级预算**：单站热路径（warm path）文档/目录 PR 写入 `dev` 的目标执行耗时为 **≤ 10 分钟**（双站、共享上游重建、bootstrap、内核全量重建与 `mixed` 分别单列预算与超时），排队耗时与持锁执行耗时分开度量；
- **下游零回归**：同提交刷新 `localization-inputs.inventory.json`、保活线性 EN 提交 `docs(guides): publish fetched content` 以衔接 `ja-JP` 增量翻译（同步消除 `commitSubjects` 1 MiB 缓冲区隐患与纯删页对账缺口），并在 `REMOTE_STATE_UNKNOWN` 时触发跨 run 熔断。

> **范围边界（统一口径）**：旧飞书触发工作流 `_render-guides-table.yml`、`fetch-guides-requested.yml`、`_fetch-guides-requested-sources.yml` 的退役**统一推迟至 [TOC-WP5](./TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)**（1–2 周 `GUIDES_TOC_SOURCE=feishu` 回退观察窗期满后执行）；`fetch-docs.yml` 的现有定时巡检（`0 2,10,18 * * *`）在首轮切流观察期内保持不变，待纯 Git 稳定运行后再独立评估调频。

---

## `TOC-WP4a` 已交付资产与现网核验缺口

`WP4a`（`#2343`）已交付了核心离线骨架，但 2026-12-17 对照 `origin/master@a2f4a128f` 与 `origin/dev@2bc09df92` 逐行核验后，确认存在 **5 项必须先在 `WP4b` PR A 中补齐的现网等价性缺口**：

| 组件（`origin/master`） | 已交付能力 | 实证发现的现网等价性缺口（`WP4b` PR A 必须修复） |
|---|---|---|
| `packages/docs-tooling/src/toc/core/incremental-plan.ts` | 单组 `changedPaths` 分类（`noop \| guides-only \| tooling-only \| mixed`）、`forbiddenDevOwned` | ① 仅接受单组 `changedPaths`，不能直接承担双视界（Tooling vs Guides）路由；② 结构性源码增删（增删页目录/所有权迁移）当前未强制走 `sync_tooling`；③ `needsUpstreamMilvusRepo` 仅靠路径启发，未结合实际 shared receipt 引擎身份预检（如 `#2365` 改动 `manuals/**`） |
| `scripts/docs-workflow/pure-git-guides-publish.js` | 隔离 worktree 编译、拆分 EN/ZH 提交、`REMOTE_STATE_UNKNOWN` 单次停机 | ① `resolveDiffBase` 无状态时回退 `merge-base`（现网 `snapshots` 页实证漏发）；② `seedWorktreeFromBaseline` 用 `mirrorDeletes: false`，中文 `master` 残留 480 个旧文件必挂 baseline 校验；③ CLI 未注入真实 `aliyunOssValidator`，且缺 `localized-docs backfill-code-rules`；④ EN/ZH 图床默认值（`assets.zilliz.com` / `zdoc-images.zilliz.com.cn`）与生产变量不符，且缺共享图片 S3 校验/上传闭环；⑤ `recomputeTableDigests` 与现网 candidate 阶段摘要存在 0/10、0/9 语义差异；⑥ 接受任意 `bash -c` 验证命令且允许空验证数组 |
| `scripts/docs-workflow/replay-pure-git-publish.test.js` | 10 组小型合成 bare remote 回放（`[WP4a-1]` ~ `[WP4a-10]`） | 中文测试注入 mock `aliyunOssValidator`、未使用真实 480 文件分支树差异、未覆盖真实 `snapshots` 漏发反例、Fetch 中间发布再 revert、`retire-in-next` 跨批拦截与双树 T2 校验 |

---

## 要读的（`TOC-WP4b` 实施前置源码清单）

| 领域 | 源码位置（均以最新 `origin/master` / `origin/dev` 为准） | 核验重点 |
|---|---|---|
| 同步与所有权契约 | `.github/workflows/sync-master-tooling-to-dev.yml`、`scripts/docs-workflow/master-tooling-sync.js`、`regenerate-sync-candidate.js`、`ownership-gate.js`、`deploy/contracts/master-tooling-sync.json`、`deploy/contracts/master-tooling-sync-workflow.test.mjs`、`deploy/contracts/README.md` | `verifySyncCandidate`、`candidateDerivedPaths`（含 `localization-inputs.inventory.json` 双边冲突风险）、`queue: max` 真实语义与既有强断言 |
| 引擎与工作流策略 | `packages/docs-tooling/src/toc/core/incremental-plan.ts`、`scripts/docs-workflow/pure-git-guides-publish.js`、`scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json` | 策略硬编码点（`L1812`、`L1828–1867`、`L1977–1985`、`L3583`）与完整 `test:for-change` 命令并集 |
| 中文组装与图床/校验 | `.github/workflows/_assemble-guides.yml`（`L213–242`、`L489–506`）、`packages/docs-tooling/src/cli-main.ts`、`packages/docs-tooling/providers/aliyun-oss-validator.mjs`、`scripts/docs-workflow/guides-shared-images.js`、`guides-shared-sources.js`、`sharedPagePublication.js`（`L323–353`） | 真实 HTTP HEAD `aliyunOssValidator` 加载、`backfill-code-rules`、S3 条件上传/校验、`GIT_NO_LAZY_FETCH=1` 历史 blob 依赖 |
| T1/T2/T3 与构建范围 | `scripts/docs-workflow/replay-cloud-pages.{js,test.js}`、`replay-harness-contract.test.js`、`.github/workflows/replay-tests.yml`、`site-validation.yml`、`publish-sites.yml`、`deploy/contracts/path-filters.json`、`scripts/run-doc-build-stage.js`（`L23`） | 双树兼容（`dev` × 新快照 & `master` × 新快照）、`canonicalEnglishTools` 双站依赖、`run-doc-build-stage.js` 信号/异常退出码修复 |
| 翻译检查点与定时 Fetch | `scripts/docs-workflow/build-manual-translation-handoff.js`（`commitSubjects`）、`translation-dispatcher.js`、`translation-dispatch-plan.js`、`scripts/translation/sourceChanges.js`、`.github/workflows/fetch-docs.yml`、`packages/docs-tooling/src/workflows/groups.ts` | `commitSubjects` 1 MiB 缓冲区逼近（`1,012,184 / 1,048,576` 字节）、纯删除页面对账、元数据提交不误刷翻译退避预算、多 writer 共存对账 |

---

## 核心架构与硬性契约（已吸收全部 8 P0 + 13 P1 + 4 P2）

### 1. 发布状态、双视界路由与多 Writer 对账契约（解决 P0-1、P0-2、P1-1、P1-7、P1-8）

1. **禁止将 `merge-base(dev, master)` 当作 Guides 已发布基线**：
   - 现网已存在直接反例（`origin/master@a2f4a128f` = `merge-base(dev, master)`，`ahead_by = 0`，但 `dev` 上 `snapshots` 源文件已随 sync 更新为 `246849b9161c`，实际发布回执 `snapshots.json` 仍停留在旧源文件 `4d97331e7b3e`）。
   - **首次启用**：当 `dev` 上不存在 `generated/guides-publish-state.json` 时，**严禁回退 `merge-base` 并误判 `noop`**；必须执行**显式受控 bootstrap**（或从经过认证的各站点发布回执反推待发差异，逐页核对 `master` 源文件与 `dev` 回执哈希）。
   - **五类状态错误严格区分**：`absent`（首次启用 → 受控 bootstrap）、`corrupted_json`、`git_read_error`、`unreachable_sha`、`non_ancestor_sha`；后四类一律 **fail-closed 报错或进入受控全量重建**，严禁降级为“状态缺失”或 `noop`。
2. **升级 `generated/guides-publish-state.json`（Schema v2）实现多 Writer 对账**：
   - 按站点（`en`、`zh-CN`）分别持久化：
     - `published_master_sha`（经认证的输入 `master` SHA）；
     - `control_plane_source`（`git-toc`）与 `toc_tree_sha256`；
     - `managed_outputs_sha256` 与 `authorities_sha256`（托管 Guides 产物、receipt 与 `_publication.json` / snapshot 的摘要）；
     - `compiler_kernel_fingerprint`（编译内核身份摘要）；
     - `pending_mixed_sync`（若 `mixed` 阶段 1 `sync_tooling` 已合入而阶段 2 `publish_guides` 失败，记录状态但不前进 `published_master_sha`）；
     - `remote_state_unknown_lock`（跨 run 熔断记录，见第 5 节）。
   - **进入 `noop` 前强对账**：核验当前 `dev` 实际产物/回执摘要与控制面是否仍与 `guides-publish-state.json` 一致。一旦发现定时 `fetch-docs.yml`、手动 requested Fetch、回退或单站发布改动了 `dev` 实际产物（如 `A → Fetch 发 B → C 回滚回 A` 导致 `git diff A..C` 为空），**禁止 `noop`**，自动转入对账重算或受控重建。
3. **独立双视界路由函数（`planDualHorizonRoute`）**：
   - 在 `plan` Job 锁内固定不可变身份：`T`（选定目标 `master` SHA）、`D`（经认证的远端 `dev` baseline SHA）、`S_en` / `S_zh`（经认证的各站点 Guides 发布基线，首次为 `bootstrap`）。
   - 独立计算两个视界（并同时在两个视界执行 `forbiddenDevOwned` 所有权校验）：
     - **`toolingDelta = diff(merge-base(D, T), T)`** → 判断 `needsToolingSync`（排除纯 Guides 内容/目录编辑；但**新增/删除源目录、所有权迁移等结构性变更强制纳入 `needsToolingSync = true`**，见第 3 节）。
     - **`guidesDelta_site = diff(S_site, T)`**（或 bootstrap/对账重建）→ 判断 `needsGuidesPublish` 与受影响站点/页面。**严禁**让 `guidesDelta` 中已经合入 `dev` 的历史工具路径反向触发重复 `sync_tooling`。
   - **手动历史 SHA 守卫**：`workflow_dispatch` 显式指定早于当前 `published_master_sha` 的历史 `tooling_sha` 时，**禁止**自动回写过时 Guides（历史 SHA 仅允许用于既有精确 `sync_tooling` 或只读 `dry_run`）。
   - **四组必覆盖时序契约**：
     1. `M1 (guides-only) → M2 (guides-only) → M3 (tooling-only) → schedule`：`M1`/`M2` 快发或合批，`M3` 一次 sync 收敛全部源码且不重复触发 Guides 发布，`schedule` 若净增量与祖先均已收敛则零写退出（若发生净 diff 为空但祖先未收敛，由验收明确覆盖边界）。
     2. `mixed`（sync 成功 → publish 失败 → 修复 PR `F`）：`sync_tooling` 不覆盖 `S`，新一轮从 `S` 到 `F` 补发全部未发布 Guides。
     3. 开关 `true → false → true`：重新开启时先核验实际 `dev` 产物摘要与 `guides-publish-state.json`，识别期间 Fetch 发布/回滚/部分成功。
     4. 5 个排队 PR 同时抵达：已发布同一 `T` 的后续排队 run 在 `plan` 校验双视界与产物身份均一致后零写 `noop` 退出；对同一失败 `T` 做失败去重告警，避免后续排队 run 重复盲跑。
4. **不可越过的共享页退役检查点（P1-7）**：
   - 禁止将 `M1（标 retire-in-next）` 与 `M2（删除页面）` 跨越未发布的中间态合批为仅消费 `M2`（会触发 `OWNERSHIP_REVERTED`）。删除 PR 必须先验证 `dev` 已持有 `retire-in-next` 发布证据；对 T1 仍依赖源目录的场景，先经合法 `hidden`/`unlisted` 过渡并验证退役，再清理目录。
5. **消除 `localization-inputs.inventory.json` 双边冲突盲区（P1-8）**：
   - 补齐 `ownership-gate.js` 规则，禁止 `master` PR 手工修改 `deploy/contracts/localization-inputs.inventory.json`（该文件为 `candidateDerivedPaths`，仅由自动化工具生成）；保留非预期合并冲突时的安全停机原则。

---

### 2. 引擎生产等价性修复（解决 P0-3、P0-4、P0-5、P1-3、P1-4、P1-6）

1. **精确恢复 `buildWorktree` 的 `dev` 基线（P0-3）**：
   - 修复 `seedWorktreeFromBaseline`：对 `SEED_DEV_OWNED_DIRS` 启用精确 `dev` 状态恢复（`mirrorDeletes: true`，同时严格尊重 `masterAuthoritativePaths`、正确处理 `dev` 中不存在的子树及其他发布方托管目录），彻底清除 `master` 残留的 **480 个**历史中文 Guides 文件（`content/zh-CN/guides/tutorials` 265 个 + `content/zh-CN/byoc/tutorials` 215 个）。
2. **补齐中文真实 Aliyun OSS Validator 与代码语言规范化（P0-4）**：
   - 复用 `packages/docs-tooling/src/cli-main.ts` 的安全 provider 加载机制，在 CLI 模式下根据 `DOCS_TOOLING_ALIYUN_VALIDATOR_PROVIDER` 与 `IMAGE_BED_URL`（`= vars.ZH_CN_IMAGE_BED_URL`）注入真实的 HTTP HEAD `aliyunOssValidator`（只读 `HEAD` 请求，不需 OSS 写权限）。
   - 在 `buildAndValidateChineseSite` 的 `stageLocalizedOutputs` 之后、`publish-group --stage validate` 之前，补齐与 `_assemble-guides.yml` L213–242 等价的中文代码语言规范化步骤：`pnpm docs-tooling localized-docs backfill-code-rules --root ... --include guides|byoc --apply`。
3. **锁定生产图床与共享图片存在性/上传闭环（P0-5）**：
   - **生产模式禁止使用测试默认图床**：必须显式传入 `--en-image-base-url`（生产值 `vars.IMAGE_BED_URL` = `https://zdoc-images.s3.us-west-2.amazonaws.com`）与 `--zh-image-base-url`（生产值 `vars.ZH_CN_IMAGE_BED_URL` = `https://zdoc-images.oss-cn-hangzhou.aliyuncs.com`），缺失即 fail-closed。
   - **共享图片闭环**：当本次发布触发 shared-page 生成并引用图片时，对所有产出图片执行 S3 对象存在性与内容摘要校验；若存在尚未上传的对象，在真实发布模式下经由独立的最小权限 `guides-shared-images.js` 步骤完成条件上传 + 读回校验，对象缺失或校验失败一律阻断推送 `dev`。`dry_run` 严格禁止任何 S3 写操作，且绝不把 `--mode skip` 当作图片已存在的证据。
4. **基于真实 Receipt 预检决定是否拉取 `milvus-docs`（P1-3）**：
   - 按顺序执行：① 在精确 `(T, D)` 上生成 `synthesize-fetch` preparation → ② 执行真实 shared receipt 复用预检（同时核对图床 URL 与 `sharedPageRenderIdentity` 引擎身份，避免如 `#2365` 改 `manuals/**` 导致误跳上游而报 `MISSING_MILVUS_REPO`）→ ③ 确需重建时调用 `guides-shared-sources.js --operation tracking` 读取 `shared-docs/guides/source.yaml`（`v3.0.x`）→ ④ 使用固定官方仓库地址调用 `--operation prepare-upstream` → ⑤ 严格校验输出状态为 `ready` 且 repo/track/current/next pin 均可认证。“零克隆”仅作为 100% 满足复用预检时的优化路径。
5. **历史 Git 对象完整性与工作区依赖校验（P1-4）**：
   - `sync_tooling` 保留现网 `filter: blob:none` 契约；
   - **`publish_guides` 采用与 Fetch 一致的 `fetch-depth: 0`（不加 `filter: blob:none`）完整检出**，避免 `sharedPagePublication.js` L323 在 `GIT_NO_LAZY_FETCH=1` 下读取历史 `dev_commit`（如 `c9302cf07`）快照 blob 时失败；
   - 在选定 `T` 上运行 `pnpm install --frozen-lockfile`，并在 `validationWorktree` 内强制断言 `test -e apps/docs/node_modules/jiti` 及实际模块解析可用。
6. **快照与摘要三阶段等价性审计（P1-6）**：
   - 针对核验发现的 `recomputeTableDigests` 与现网 promoted snapshot 摘要（`0/10` EN、`0/9` ZH）差异，在 PR A 落地前用同一 `(T, D)` 对比现网 Git TOC Fetch 与纯 Git 引擎的 `candidate` / `effective` / `promoted` 三阶段产物（`records`、`navigation_records`、`table_digests`、receipts、`_publication.json` binding 与零变更字节稳定性），明确每类摘要的生成阶段，**禁止**为过测试而私自篡改现网摘要语义。

---

### 3. 双树 T2 兼容、跨站构建范围与固定安全边界（解决 P0-6、P0-8、P1-9、P1-10）

1. **T2 双树兼容性验证 + 结构性变更强制 Sync（P0-6）**：
   - 明确区分三棵树：① 前向验证树（最新 `master` × 新快照）、② 实际待推 `dev` 候选树（`publication candidate` = 实际 `dev` × 新快照）、③ 未来 `sync candidate`（最新 `master` × 新快照）。
   - 推送 `dev` 前必须在 **EN 受影响时**：
     - 锁定 `packages/docs-tooling/src/lark/meta/snapshots/guides-uat-last-success.json` 路径、文件存在性及精确 Git blob SHA-256，证明 T2 校验的字节与待推提交完全一致；
     - 在**前向 `master` 树**与**实际待推 `dev` 候选树**上验证 `replay-cloud-pages.test.js`（fail-closed，禁止 `continue-on-error`），消除 `03:23 UTC` `dev_real_asset_replay` 窗口失败；
     - 凡涉及**新增/删除 `cloud-docs/`、`shared-docs/`、`localized-docs/` 页面目录或所有权迁移**的结构性变更，默认路由至 `sync_tooling`（`mixed`），仅纯页面正文/变量/`toc/` 排序等非结构性增量走 `guides-only` 跳过 sync。
   - 不再宣称“T2 单独即可保证 T3 永久绿灯”（明确 CD-WP6-8 校验前 30 条记录窗口，与完整 `site-validation.yml` 互补）。
2. **基于最终候选变更路径计算验证范围 + 修复构建包装器（P1-9、P1-10）**：
   - 根据待推送候选（`D..Z`）的**实际变更路径**结合 `deploy/contracts/path-filters.json` 计算构建与验证范围，确保触及跨站依赖（如 `generated/en/sidebars/guides.sidebar.js` 属于 `canonicalEnglishTools`）时强制覆盖双站构建、日文首页存在性及中文 Tools 可达性检查。
   - 修复 `scripts/run-doc-build-stage.js` L23 的退出码缺陷（原 `return result.status || 0` 在 `result.error` 或被信号终止 `status === null` 时误返 `0`），改为显式失败退出。
   - 明确记录：`GITHUB_TOKEN` 推送 `dev` 不会自动触发 `site-validation.yml`（`on: push: dev`），也不直接触发外部 Jenkins UAT 部署（由 `scripts/doc-publish-bot` 独立编排）；因此纯 Git 链路自身必须闭环完成写前站点校验，并在切流验收中分别记录 `dev` 写入 SHA、站点验证结果与 Jenkins 实际部署 SHA（若需由工作流派发外部 validation，必须由独立具备 `actions: write` 的步骤显式传入 `D..Z` 范围）。
3. **最小权限与不可注入的固定生产验证配置（P0-8）**：
   - **生产入口禁止接受任意 `--en-validation-command` / `--zh-validation-command` 字符串执行 `bash -c`**；改为内置不可由外部输入扩展的固定验证档位（如 `--validation-profile production`，禁止空验证数组），并在代码层硬锁目标仓库（`zilliztech/zdoc`）、目标分支（`dev`）、可信 workflow ref（`refs/heads/master`）与不可变 `T`。
   - **构建/验证与写入凭证隔离**：构建与验证阶段 `actions/checkout@v5` 显式设置 `persist-credentials: false`（worktree 共享 `.git/config`，单靠 worktree 无法隔离凭证）；仅在验证全部通过后的最小权限推送阶段注入本次运行所需的推送认证并核验候选提交 SHA。
   - **真正的只读 `dry_run`**：`workflow_dispatch` 的 `dry_run` 走严格 `permissions: { contents: read }` 的独立只读路径，物理禁止创建 sync PR、push `dev`、上传 S3 对象或派发翻译。
   - **有界输出（P2-1）**：`--github-output` 仅输出枚举、SHA、布尔值与计数（严控远低于 GitHub 1 MB Job output 上限）；完整结构化审计证据（不含原始 1.3 MB 全量快照拷贝）写入上传 artifact。

---

### 4. 单一 `push: master` 3-Job DAG、Workflow Policy 完整清单与并发/耗时预算（解决 P0-7、P1-2、P1-5、P1-12）

1. **强制 3-Job 串联条件与 `sync` 合并后远端认证（P0-7）**：
   - Workflow 内拆分为 `plan`（`contents: read`）→ `sync_tooling`（`actions/contents/pull-requests: write`，仍严守 PR 合并绝不直推 `dev`）→ `publish_guides`（构建验证与最小权限推送隔离，零飞书/LLM secrets，零 PR 权限），三者共用文件级唯一锁 `concurrency: { group: docs-production-dev, queue: max }`，**任何 Job 均不得重申队列锁**。
   - **`publish_guides` 强制条件契约**（防止 `sync_tooling` 跳过导致 `publish_guides` 静默跳过，同时防止 `sync_tooling` 失败/取消后误发布）：
     ```yaml
     needs: [plan, sync_tooling]
     if: >-
       ${{ !cancelled() && needs.plan.result == 'success' &&
           needs.plan.outputs.publish_guides == 'true' &&
           (
             (needs.plan.outputs.sync_tooling == 'false' && needs.sync_tooling.result == 'skipped') ||
             (needs.plan.outputs.sync_tooling == 'true' && needs.sync_tooling.result == 'success' && needs.sync_tooling.outputs.verified_merge == 'true')
           ) }}
     ```
   - `sync_tooling` 执行 `gh pr merge ... --match-head-commit` 后，必须重新 `git fetch origin dev` 并认证：① PR 状态为 `MERGED`、② `candidate_sha` 与 `T` 均为新远端 `dev` SHA 的祖先，随后输出 `verified_merge=true` 与 `verified_dev_sha` 供 `publish_guides` 消费。
   - **明确 `mixed` 为两阶段事务**：`sync_tooling` 成功而 `publish_guides` 失败时，`dev` 已合法前进到 `verified_dev_sha`，Guides 发布状态 `S` 保持未前进，下一轮修复 PR 合并后自动完成阶段 2 补发（已同步修正 [设计 13 §6.1](../../design/13-git-toc-and-pure-git-fetch.md)）。
2. **`scripts/validate-workflow-policy.js` 与契约测试完整更新清单（P1-5）**：
   - `Policy L1812–1814`：`build:zh-CN:site` 白名单精确纳入受控纯 Git Guides 验证入口（不放宽 `containsFullValidationCommand`）；
   - `Policy L1828–1835`：将 `sync-master-tooling-to-dev.yml` 纳入严格按 Job 枚举的权限守卫（顶层 `permissions: { contents: read, actions: read }`，仅精确声明的 writer Job 提权）；
   - `Policy L1865–1867`：移除 `directPushJobs === ['sync']` 硬编码，区分 `sync_tooling` 推临时同步分支与 `publish_guides` 经受控 Node 引擎推 `dev` 的权限/目标/凭证契约；
   - `Policy L1977–1985`：按 Job 分别校验 `checkout`（`sync_tooling` 保持 `blob:none` 与 `github.sha`，`publish_guides` 保持完整 `fetch-depth: 0` 与选定 `T`）；
   - `Policy L3583–3585`：将 `publish_guides` 显式纳入禁止注入飞书 API Secrets 的校验列表；
   - 同步更新 `deploy/contracts/master-tooling-sync-workflow.test.mjs`、`scripts/validate-workflow-policy.test.js`、`scripts/docs-workflow/replay-harness-contract.test.js`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`README.md` 与 `runbook/replay-harnesses.md`。
3. **并发语义与分级耗时预算（P1-2、P1-12）**：
   - `concurrency: { group: docs-production-dev, queue: max }` 在 GitHub Actions 中为「1 个运行中 + 最多 100 个 FIFO pending（队满取消新增）」，5 次 push 会产生 5 个 run，仅在理想时序下压缩为 1–2 次实际构建；因此将「合批减少重复构建」定为测试条件下的优化目标而非硬次数承诺。
   - 基于 2026-12-16/17 真实生产 runner 实测（`EN build ~341s / Job 408s`、`ZH build ~263s / Job 332s`、`T2 ~64s`、近期实际 `sync` 耗时 `~8m37s–8m51s`），建立分级预算与超时：
     | 场景 | 目标持锁执行耗时 | 首轮 Job 超时预算 | 优化策略 |
     |---|---|---|---|
     | 单站热路径（EN 或 ZH 单页 `guides-only`，无需上游重编） | **目标 ≤ 10 min**（灰度采样后锁定 P50/P95） | `30 min` | 单站编译 + 定向验证 |
     | 双站同时变更（EN + ZH） | **10–15 min**（串联仅构建 + T2 已达 ~668s） | `60 min` | 优先并行 EN/ZH 独立构建验证，保持单一最终 writer 串行提交 |
     | `shared` 重建 / `bootstrap` / 内核 `rebuildAll` / `mixed` | **15–30 min** | `60 min`（`mixed` 含 sync 仍维持 `120 min` 总上限） | 全量校验优先于延迟 |
   - 所有灰度指标**分开统计**：排队等待耗时（曾实测等待 Fetch `45m32s`）、持锁规划/构建/发布耗时、以及 P50/P95。

---

### 5. 下游翻译容量/对账补齐与跨 Run 熔断回退（解决 P1-11、P1-13、P2-2）

1. **`ja-JP` 翻译派发基础设施补齐（P1-11、P2-2）**：
   - **解除 1 MiB `ENOBUFS` 隐患**：改造 `scripts/docs-workflow/build-manual-translation-handoff.js` 的 `commitSubjects`（当前 `origin/dev` 历史输出已达 `1,012,184` 字节，距 Node `spawnSync` 默认 `1,048,576` 字节上限仅剩 `36,392` 字节），改为流式读取 / `--grep` 精确 subject 预过滤或安全分页，并补齐 > 1 MiB 历史回归测试。
   - **纯删页对账证据**：针对 `sourceChanges.js` 仅收集 `A/M`、`pending=0` 时不生成 reconciliation plan 的缺口，在纯 Git 发生 EN 删除页面时产出等价的零付费 pending reconciliation 证据，衔接日文旧页清理。
   - **区分纯元数据提交与实际英文正文变更**：避免仅 `generated/en` 元数据变化产生的新 checkpoint 误刷新 `translation-dispatch-plan.js` 中已有 blocked backlog 的退避预算（补回归测试）。
2. **完整回退与 `REMOTE_STATE_UNKNOWN` 跨 Run 熔断闭环（P1-13）**：
   - **`PURE_GIT_AUTO_PUBLISH=false` 操作语义**：将仓库变量设为 `false` 仅阻断后续新触发进入自动发布（操作耗时约 1 秒），**不会**中止已进入写入流程的在途任务，也不会自动回滚已推送的 commit 或 S3 对象。
   - **推送前最终二次门禁**：在真正执行 `git push` 前，再次核验 `PURE_GIT_AUTO_PUBLISH`（与控制面 `GUIDES_TOC_SOURCE=git`）、无 `REMOTE_STATE_UNKNOWN` 锁、且远端 `dev` 仍与预期基线一致。
   - **`REMOTE_STATE_UNKNOWN` 跨 Run 熔断**：不仅停止当前 Engine，还需阻断后续排队的自动 writer 继续盲目写入（例如通过远端可查验的熔断标记或自动暂停策略），直至人工只读认证候选 commit 的远端祖先关系后解除。
   - **双开关正交切换程序**：若需切回 `GUIDES_TOC_SOURCE=feishu`，必须先确认无在途写任务并补齐观察窗口内的目录增量；未来重新启用纯 Git 前，须先执行各站点产物基线重认证（见第 1 节）。

---

## 实施拆分（PR A + PR B + 独立生产切流准入关 C）

按复审结论扩大 PR A / PR B 的合理修改范围，并将共存对账、翻译闭环与生产演练作为独立的**切流准入关 C**（未清零全部 P0 前严禁将 `PURE_GIT_AUTO_PUBLISH` 置为 `true`）：

| 交付阶段 | 核心修改范围 | 生产影响与准入门槛 |
|---|---|---|
| **PR A：引擎现网等价加固与双视界规划器** | `packages/docs-tooling/src/toc/core/incremental-plan.ts`（双视界路由 + 结构性变更强走 sync）、`scripts/docs-workflow/pure-git-guides-publish.js`（Schema v2 状态与对账、显式 bootstrap、5 类状态错误、精确 `mirrorDeletes: true` 工作树恢复、真实 `aliyunOssValidator` 注入、`backfill-code-rules`、强制生产图床、共享图片存在性/上传校验、receipt 预检上游准备、固定 `--validation-profile production`、有界 `--github-output`、跨站验证路径判定）、`scripts/run-doc-build-stage.js`（L23 退出码修复）、`scripts/docs-workflow/ownership-gate.js`（禁 `master` 手改 `inventory`）、`scripts/docs-workflow/replay-pure-git-publish.test.js`（真实分支树 480 文件回放、真实 `snapshots` 漏发回归、真实 CLI OSS 3 场景、T2 双树、故障注入） | **0 生产影响**（不改任何 workflow）；全部真实数据隔离回放、snapshot 三阶段等价比对与故障注入全绿 |
| **PR B：单一 `push: master` 路由接线与策略闭环（默认关闭）** | `.github/workflows/sync-master-tooling-to-dev.yml`（`plan` / `sync_tooling` / `publish_guides` + 强制 `if` 条件 + sync 后远端祖先认证 + 真正只读 `dry_run` + `publish_guides` 完整 `fetch-depth: 0` + 凭证隔离）、`scripts/validate-workflow-policy.{js,test.js}`（完整 6 处策略更新）、`deploy/contracts/master-tooling-sync-workflow.test.mjs`、`scripts/docs-workflow/replay-harness-contract.test.js`（锁死纯 Git EN T2 双树门禁）、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`README.md`、`runbook/replay-harnesses.md` | **0 生产影响**（`PURE_GIT_AUTO_PUBLISH` 默认 `false`，现网 sync 全部契约保持 100% 有效）；`test:for-change` 全量命令并集与 `actionlint` 全绿 |
| **切流准入关 C：共存对账、翻译闭环与生产演练** | ① `scripts/docs-workflow/build-manual-translation-handoff.js`（解除 `commitSubjects` 1 MiB 缓冲区隐患 + 回归）及纯删页零付费对账证据、元数据提交退避保护回归；② 完成 L3 真实数据只读干跑（真 `noop` + 强制影响面干跑）；③ 完成 L4 全场景灰度演练、耗时采集与回退/重启用演练 | **所有 P0 消除且准入关 C 全部签核通过后，方可将 `PURE_GIT_AUTO_PUBLISH` 切换为 `true`** |

---

## 完成的定义（重写后的 4 层验证关卡）

### L1：设计与现网基线核验（改代码前）
- [ ] 本任务卡经独立对抗式复审确认 8 项 P0、13 项 P1、4 项 P2 全部闭环并拿到 `APPROVE`。
- [ ] 记录切流前现网基线事实：`T`、`D`、仓库真实图床变量（`IMAGE_BED_URL`、`ZH_CN_IMAGE_BED_URL`）、`guides-publish-state.json` 存在性、各站点产物/回执摘要与当前 shared engine render identity。
- [x] `GUIDES_TOC_SOURCE=git` + `toc/` 瘦身 + `#2384` T2 金丝雀已稳跑 2 班定时 Fetch（`#49771973129`、`#49868750241`，T2 8/8 通过，0 回退）。

### L2：本地与 PR 级离线回放、真实保留产物回放与契约门禁（合入 `master` 前）
必须覆盖 `pnpm test:for-change -- --base origin/master --head HEAD` 返回的**完整命令并集**（含 TOC Vitest、`test:replay:git-toc`、`regenerate-sync-candidate.test.js`、`test:replay:pure-git-publish`、`test:replay:cloud-pages`、`test:replay:contract`、`test:replay:all`、`test:workflow-matrix`、`test:workflow-policy`、`test:typescript-runtime-boundary`、`typecheck`、`actionlint`、`git diff --check`），且合成裸仓回放**不能替代真实 retained-artifact replay**，必须逐项实证：
- [ ] 真实 `origin/master` vs `origin/dev` 480 个中文历史残留文件恢复通过；
- [ ] 真实 `snapshots` 页（`merge-base == master` 但回执落后）首次启用不漏发；
- [ ] 首次 `mixed`、双视界 `M1→M2→M3→schedule`、`mixed` 半失败后修复 PR `F` 自愈；
- [ ] 开关 `true → false → true`、Fetch 中间发布再 revert（`A → B → A`）对账不误判 `noop`；
- [ ] 同一失败 HEAD 排队去重；`M1 (retire-in-next)` + `M2 (delete)` 跨批拦截；
- [ ] 历史 Git 对象（如 `c9302cf07` snapshot blob）在发布路径完整可读；
- [ ] 中文真实 CLI OSS validator 3 场景（200 通过 / 404 阻断 / provider 缺失阻断）+ `backfill-code-rules`；
- [ ] 共享图片缺失阻断与 S3 校验闭环；
- [ ] 真实 Fetch vs 纯 Git 引擎三阶段 snapshot/digest/receipt 等价性比对；
- [ ] T2 实际待推 `dev` 树 + 前向 `master` 树双树校验、跨站 `canonicalEnglishTools` 构建、`run-doc-build-stage.js` 异常退出码；
- [ ] `REMOTE_STATE_UNKNOWN` 跨 run 熔断阻塞后续自动 writer；
- [ ] `commitSubjects` > 1 MiB 回归、纯删页对账证据与元数据提交不误刷翻译退避预算。

### L3：合入后「开关关闭 + 真实数据只读干跑」（零外写）
- [ ] PR B 合入 `master` 时保持 `PURE_GIT_AUTO_PUBLISH=false`，确认至少 1 次普通 `master-tooling-sync` 正常落盘 `dev`（0 回归）。
- [ ] 分别执行两次真实只读干跑（均在 `contents: read` 权限下运行）：
  1. **真实 `noop` 干跑**：验证状态/产物均一致时零外写安全退出；
  2. **强制有影响面的真实干跑**（bootstrap 或真实待发布 diff）：必须**真正经过编译、T2 双树金丝雀、inventory 检查与站点构建**，并证明 `origin/dev` SHA、PR 列表、S3/OSS 对象存储与翻译派发均 **0 写入**。

### L4：分场景生产灰度与回退演练（全部签核后再常开）
开启 `PURE_GIT_AUTO_PUBLISH=true` 后，依次验收并分别记录**排队耗时、持锁执行耗时、`dev` 写入 SHA、站点验证结果、Jenkins UAT 部署 SHA**：
- [ ] **EN 单页 `cloud-docs` 微调**（验证热路径耗时、EN 线性提交 `docs(guides): publish fetched content` 与 T2 双树）；
- [ ] **ZH 单页 `localized-docs` 微调**（验证真实 OSS validator、`backfill-code-rules`、ZH 独立提交不触及 EN 路径）；
- [ ] **双语同时变更**（验证双站构建预算、EN→ZH 提交拓扑与 `D..Z` 站点验证）；
- [ ] **带新图的 `shared-docs` 改动**（验证真实 receipt 预检、`prepare-upstream` 认证与 S3 图片上传/存在性校验）；
- [ ] **`toc/` 增删页（结构性变更）**（验证走 `sync_tooling` 路径、`dev_real_asset_replay` 03:23 UTC 无漂移）；
- [ ] **`mixed` 半失败自愈**（验证阶段 1 sync 成功、阶段 2 失败后修复 PR 完整补发）；
- [ ] **定时 `fetch-docs.yml` 插入 + 后续 `17 */6 * * *` 定时 sync 共存**（验证对账准确、`verifySyncCandidate` / T3 全绿）；
- [ ] **下游翻译闭环**（核验 `ja-JP` dispatcher 检查点识别、删页对账证据及次日 `08:00` 中文增量翻译 0 回归）；
- [ ] **完整回退与重启用演练**（关闭 `PURE_GIT_AUTO_PUBLISH=false` → 确认在途任务收尾 → 定时 Fetch 正常接管 → 重新认证基线后恢复开启）。

---

## 不做

- 不在 1–2 周回退观察窗期满前删除 `_render-guides-table.yml`、`fetch-guides-requested.yml`、Guides 飞书代码、历史覆写文件或飞书 API 凭证（统一留待 `TOC-WP5`）。
- 不实现 Phase 4 `<Feature>` 标签或 `releases/features/*.yaml`（留待 `FF-WP1`）。

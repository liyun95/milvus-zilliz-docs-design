# CD-WP0 手册级共享资产收口（`config/guides/{en,zh-CN}/`）与旧凭据兼容

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 0（前置共享资产底座）　**依赖**：无　**状态**：待启动

## 目标

将 Guides 手册内由 `shared-docs`、`cloud-docs` 与 `localized-docs` 共用的语言级配置收口至 `master:config/guides/{en,zh-CN}/` 唯一真相源：迁移英文 `shared-docs/guides/{Variables.json,product-names.yaml}` 至 `config/guides/en/`，迁移中文 `localized-docs/zh-CN/guides/Variables.json` 至 `config/guides/zh-CN/`，同时保留 Milvus 上游共源专属文件在 `shared-docs/guides/` 不动，并保证所有历史 `dev` 凭据（`shared-pages/`、`localized-pages/`）与 `guides-shared-regeneration.js` 向下兼容、既有共源 EN/ZH 页面零漂移。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §1.2](../../design/12-cloud-only-guides.md#12-master-目录结构与-cd-wp0-前置共享资产收口) 与 [§5](../../design/12-cloud-only-guides.md#5-异常矩阵与错误码) | 明确搬迁与留守边界、`SHARED_CONFIG_LEGACY_DRIFT` 与旧凭据兼容契约 |
| 分支所有权契约 | `zdoc:deploy/contracts/master-tooling-sync.json` | 确认 `config/guides/` 不在 `devOwnedPaths` 中（仅 `config/generated` 归 `dev`） |
| 英文共享页读取与身份计算 | `zdoc:packages/docs-tooling/src/shared-docs/adapters/{build-page,inspect-page,update-inputs,promotion,links-input}.ts`、`zdoc:packages/docs-tooling/src/shared-docs/adapters/updates/guides-provider.ts`、`zdoc:packages/docs-tooling/src/lark/sharedPageRenderIdentity.js` | 确认 `Variables.json` / `product-names.yaml` 全部读取点与 `OVERLAY_TOP` 哈希边界 |
| 英文共享页发布与再生验证 | `zdoc:packages/docs-tooling/src/lark/sharedPageFetch.js`、`zdoc:packages/docs-tooling/src/shared-docs/core/handoff/recovery.ts`、`zdoc:scripts/docs-workflow/guides-shared-sources.js`、`zdoc:scripts/docs-workflow/guides-shared-regeneration.js`、`zdoc:scripts/docs-workflow/replay-shared-pages.js` | 确认 `gitInventory`、`inputs.zdoc.files`、`auditRecoveryInputs` 与新旧双期凭据兼容位置 |
| 上游更新与提案脚本 | `zdoc:scripts/docs-workflow/shared-guides-update/prepare.py`、`zdoc:scripts/docs-workflow/shared-docs-cloud-pages-propose.js`、`zdoc:scripts/docs-workflow/shared-docs-manual-cloud-propose.js`、`zdoc:scripts/docs-workflow/shared-docs-manual-stage-cloud-patches.js` | 确认全部硬编码 `shared-docs/guides/Variables.json` / `product-names.yaml` 的批处理与提案脚本 |
| 门禁与路径过滤 | `zdoc:deploy/contracts/path-filters.json`、`zdoc:packages/docs-tooling/src/shared-docs/testing/variables.test.ts` | 确认 `sharedDocsGate` 路径过滤与 `LOCAL_OR_PREPRODUCTION` 变量域名防火墙覆盖范围 |
| 中文共享页读取与交接 | `zdoc:packages/docs-tooling/src/localized-docs/adapters/fs-reader.ts`、`zdoc:packages/docs-tooling/src/localized-docs/adapters/detect-changes.cjs`、`zdoc:packages/docs-tooling/src/localized-docs/core/handoff/receipt.ts`、`zdoc:packages/docs-tooling/src/localized-docs/adapters/handoff/{routing,fetch-build}.ts`、`zdoc:scripts/docs-workflow/guides-localized-sources.js` | 确认中文 `Variables.json` / `fragments/` 读取路径、历史凭据 `inputs.source_files` 校验与 PR 变更检测路径 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `config/guides/en/{Variables.json,product-names.yaml}`（从 `shared-docs/guides/` 迁移） | `shared-docs/guides/{source.yaml,links.yaml,presentation/cloud-sdk-tabs.yaml}` 与 `shared-docs/guides/pages/**`（留守原位） |
| `config/guides/zh-CN/Variables.json`（从 `localized-docs/zh-CN/guides/` 迁移） | `shared-docs/{node,rust}/Variables.json`（SDK Reference 独立手册，不动） |
| `packages/docs-tooling/src/shared-docs/**`（仅共享配置路径解析 helper、读取点、测试与 fixtures） | `packages/docs-tooling/src/cloud-docs/**`（尚不存在，归属 `CD-WP1`） |
| `packages/docs-tooling/src/localized-docs/**`（仅共享配置路径解析、读取点、`detect-changes.cjs` 与测试） | `.github/workflows/fetch-docs.yml`、`translate-codex.yml`、`publish-translation.yml` |
| `packages/docs-tooling/src/lark/{sharedPageRenderIdentity,sharedPageFetch}.js`（及对应单测） | `devOwnedPaths`（`content/`、`generated/`、`i18n/` 等） |
| `scripts/docs-workflow/{guides-shared-sources,guides-shared-regeneration,guides-localized-sources,replay-shared-pages,replay-localized-pages}.js`（及对应单测） | |
| `scripts/docs-workflow/shared-guides-update/prepare.py`、`scripts/docs-workflow/{shared-docs-cloud-pages-propose,shared-docs-manual-cloud-propose,shared-docs-manual-stage-cloud-patches}.js`（更新 `Variables.json` / `product-names.yaml` 规范路径及对应单测） | |
| `deploy/contracts/path-filters.json`（将 `config/guides/en/**` 加入 `sharedDocsGate`） | |
| `.github/workflows/{shared-docs-validate,localized-docs-validate}.yml`（如变更检测需纳入 `config/guides/{en,zh-CN}/**`） | |
| `.github/CODEOWNERS`（追加 `/config/guides/` 归属条目：核验 `@zilliztech/techcomms` 具备 Write 权限后写团队名，否则试点期暂沿用 `@liyun95`，不改现有条目语义） | |
| `scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`scripts/validate-workflow-policy.{js,test.js}` | |

## 接口与行为约定

1. **搬迁与唯一真相源约束**：
   - 将 `shared-docs/guides/Variables.json` 与 `shared-docs/guides/product-names.yaml` 移动至 `config/guides/en/`（使用 `git mv` 保留历史，并在原路径删除）；
   - 将 `localized-docs/zh-CN/guides/Variables.json` 移动至 `config/guides/zh-CN/`（若 `localized-docs/zh-CN/guides/fragments/` 已存在则同步迁入 `config/guides/zh-CN/fragments/`，否则按需支持空位目录）；
   - 提供公共路径解析 helper（例如 `resolveGuidesSharedConfigRoot(repoRoot, site)`），支持显式 `--shared-config` / 测试根覆盖，默认定位到 `config/guides/<site>/`；
   - **防双份漂移校验（`SHARED_CONFIG_LEGACY_DRIFT`）**：当仓库工作树同时存在旧路径（`shared-docs/guides/{Variables.json,product-names.yaml}` 或 `localized-docs/zh-CN/guides/Variables.json`）与 `config/guides/{en,zh-CN}/` 对应文件时，`shared-docs` 与 `localized-docs` 校验命令一律 fail-closed 报错 `SHARED_CONFIG_LEGACY_DRIFT`，禁止双份并存；
   - 组级为非 `guides` 的手册（如 `shared-docs/node`、`shared-docs/rust`）继续读取各自组目录内的 `Variables.json`，不受 `config/guides/en/` 影响。
2. **渲染身份、抓取盘点、路径过滤与变量域名防火墙同步**：
   - `packages/docs-tooling/src/lark/sharedPageFetch.js` 对 `group === 'guides'` 时，将 `config/guides/en/` 与 `shared-docs/guides/` 一并纳入 `gitInventory` 盘点，避免 `guides-shared-sources.js` 报 `Missing pinned input: Variables.json`；
   - `packages/docs-tooling/src/lark/sharedPageRenderIdentity.js` 对 `group === 'guides'` 时，将 `config/guides/en/Variables.json`、`config/guides/en/product-names.yaml` 以及按需存在的 `config/guides/en/fragments/**` 纳入 `overlayInventory`（保留 `shared-docs/guides/{source.yaml,links.yaml,presentation/cloud-sdk-tabs.yaml}`），确保修改共享变量或产品名规则会正确触发重渲染；
   - `scripts/docs-workflow/shared-guides-update/prepare.py`、`shared-docs-cloud-pages-propose.js`、`shared-docs-manual-cloud-propose.js`、`shared-docs-manual-stage-cloud-patches.js` 同步改用规范共享配置路径；
   - `deploy/contracts/path-filters.json` 将 `config/guides/en/**` 加入 `sharedDocsGate`（确保改共享变量触发 `site-validation.yml` 的 `shared_docs_tests`）；`packages/docs-tooling/src/shared-docs/testing/variables.test.ts` 扩展扫描 `config/guides/{en,zh-CN}/Variables.json`，保住 `LOCAL_OR_PREPRODUCTION` 内网/预发域名防火墙；
   - `packages/docs-tooling/src/shared-docs/adapters/detect-groups.cjs` 与 `packages/docs-tooling/src/localized-docs/adapters/detect-changes.cjs` 同步监听 `config/guides/en/**` 与 `config/guides/zh-CN/**`，确保修改共享配置时 PR 校验不会静默跳过。
3. **历史与新双期 `dev` 凭据校验兼容**：
   - 新生成的 `shared-pages/guides/<page>.json` 与 `localized-pages/guides/<page>.json` 凭据一律在 `inputs.zdoc.files` / `inputs.source_files` 中记录规范路径 `config/guides/{en,zh-CN}/...`；
   - `scripts/docs-workflow/guides-shared-regeneration.js`（`verifyInventory`）、`packages/docs-tooling/src/shared-docs/core/handoff/recovery.ts`（`auditRecoveryInputs`）与 `packages/docs-tooling/src/localized-docs/core/handoff/receipt.ts`（`inputs.source_files`）必须同时支持**双期校验**：
     - 迁移前的历史 `dev` 凭据（pinned commit 上文件仍在旧路径）按旧路径还原并通过校验，不破坏已保留的真实历史检查点回放；
     - 迁移后的新凭据按规范路径 `config/guides/{en,zh-CN}/...` 校验，不得继续硬要求 `${overlayRoot}/Variables.json` 或 `localized-docs/zh-CN/guides/Variables.json` 而误报 `PUBLISH_REGEN_MISMATCH` / `RECOVER_INPUT_MISSING`。
4. **片段目录（`fragments/`）支持**：
   - 当 `config/guides/{en,zh-CN}/fragments/` 存在时，作为 `@zilliz/mdtomd/preprocess.js` 的 `fragmentRoot`（若目录不存在则沿用现有安全空临时目录约定，拒绝符号链接与路径穿越）。

## 完成的定义

- [ ] 仓库根目录 `config/guides/en/{Variables.json,product-names.yaml}` 与 `config/guides/zh-CN/Variables.json` 就位，旧路径已删除且无残留硬编码引用（除显式兼容历史凭据的代码与测试外）。
- [ ] 单测覆盖：
  - `SHARED_CONFIG_LEGACY_DRIFT`：新旧路径并存时 EN/ZH 校验均确定性报错；
  - `sharedPageRenderIdentity`：修改 `config/guides/en/Variables.json` 或 `product-names.yaml` 改变 `inputs_sha256`，且不影响 `shared-docs/node` 与 `shared-docs/rust`；
  - `guides-shared-regeneration.test.js`、`recovery` 与 `localized-docs` `receipt.test.ts`：验证历史旧路径凭据与新规范路径凭据均可准确再生与恢复校验；
  - `variables.test.ts`：验证 `config/guides/{en,zh-CN}/Variables.json` 已纳入 `LOCAL_OR_PREPRODUCTION` 防火墙；
  - `localized-docs` 全套单测及 `detect-changes.test.ts`：修改 `config/guides/zh-CN/Variables.json` 触发中文校验，且 `config/guides/zh-CN/fragments/` 尚未创建时 `fs-reader.ts` 安全回退空目录不报错。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/localized-docs --pool=forks --isolate --maxWorkers=1`
  - `node scripts/testing/run-vitest-groups.mjs --scope shared-docs --phases light-1,light-2,light-3`
  - `pnpm test:replay:shared-pages`、`pnpm test:replay:localized-pages`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，并跑完返回的全部命令）
  - `pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`
- [ ] 额外只读核验（在 PR 说明记录证据）：用 `group=guides` 只读试跑验证既有共源英文与中文页编译输出与迁前 **0 字节漂移**。

## 不做

- 不新建 `packages/docs-tooling/src/cloud-docs/` 或 `cloud-docs/guides/` 页面（归属 `CD-WP1`）。
- 不移动 `shared-docs/guides/{source.yaml,links.yaml,presentation/cloud-sdk-tabs.yaml}` 或 SDK `Variables.json`。
- 不修改任何 `dev` 分支产物或触发生产发布/翻译。

## 已知的坑

- **隔离测试 fixtures 路径**：`packages/docs-tooling/src/shared-docs/fixtures/pilots/` 与 `localized-docs/testing/` 中的合成测试目录可能把 `Variables.json` 放在临时根下而非仓库根 `config/guides/`；路径解析 helper 须支持「显式传入 `sharedConfigRoot` → 存在 `config/guides/<site>` 时优先读取 → 隔离 fixture 测试根回退（仅当显式非仓库根且无双份冲突时）」，避免强行重写数百个历史合成 fixture 导致超范围扩散。
- **`guides-shared-regeneration.js` 的 `assertToolIdentity` 与 `verifyInventory`**：注意 `verifyInventory` 检查的是 `receipt.inputs.zdoc.commit` 那个历史 commit 上的文件清单；历史 commit 上文件仍在旧路径，因此兼容逻辑必须基于「按凭据 pinned commit 还原旧路径 vs 新路径」而非硬编码当前 HEAD 路径。
- **`shared-docs-validate.yml` / `localized-docs-validate.yml` 策略测试**：如果更新了这两个工作流的 `detect-changes` 或 `detect-groups`，必须同步检查 `scripts/validate-workflow-policy.js` 与 `.test.js`，切勿引入 `on.pull_request.paths` 过滤器（必过检查严禁带 `paths` 过滤）。

# CD-WP4 `localized-docs` 扩展（`publish`/BYOC、`cloud_page`、`zh_only`、`bilingual_sync` 与 OSS 零入库门禁）

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2b（中文流水线扩展 · 纯核心可在 CD-WP1 后提前开工，共享编排与门禁接线待 CD-WP2、CD-WP3 合入后收尾）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)、[CD-WP2](./CD-WP2-pr-image-offload-bot-and-validate.md)、[CD-WP3](./CD-WP3-mixed-source-fetch-routing-and-guard.md)　**状态**：待启动

## 目标

扩展 `packages/docs-tooling/src/localized-docs/` 与 `.github/workflows/localized-docs-validate.yml`，让全部中文 Guides（含共源英译中、Cloud-only 英译中、`guides-byoc` 双手册/BYOC 专属页、以及中国站原生独有 `zh_only` 页）统一落入一套 `localized-docs/zh-CN/guides/` 体系，为 Phase 3 `toc/` 退役飞书打好单一真相源地基，并打通中文新增/替换 UI 截图经 `CD-WP2` PR Bot 自动上传阿里云 OSS 与零图片入库硬门禁闭环。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §2.2、§3.1、§3.3、§5](../../design/12-cloud-only-guides.md#22-localized-docszh-cnguidespagespage-idpageyaml-扩展补齐-phase-3-单一真相源) | `page.yaml` 新字段完整行为矩阵、`adapters/en-reader.ts` 扩展、BYOC 放开与错误码 |
| 现有中文核心与适配器 | `zdoc:packages/docs-tooling/src/localized-docs/core/{types,config,baseline,draft,assemble,schedule,review-gate}.ts`、`core/handoff/{receipt,routing}.ts`、`adapters/{en-reader,fs-reader}.ts`、`adapters/handoff/fetch-build.ts` | 确认现有 `VALID_MODES`、`resolvePageLifecycleState`、`EN_BASELINE_FIELDS`、`draft.ts` provenance 校验、`GUIDES_CONTENT_ROOT`、单数 `output` 与 `sharedReceiptPath` 硬编码位置 |
| 现有中文 PR 校验、定时调度与多输出交接 | `zdoc:.github/workflows/{localized-docs-validate,translate-zh-guides,site-validation}.yml`、`zdoc:packages/docs-tooling/src/localized-docs/commands/{check,build,pr-check,schedule}.ts`、`zdoc:packages/docs-tooling/src/lark/localizedPageBundle.js`、`zdoc:scripts/docs-workflow/{guides-localized-sources,guides-tables}.js`、`zdoc:scripts/validate-guides-source-contract.js`、`zdoc:scripts/validate-workflow-policy.js` | 确认 `translate-zh-guides.yml` 稀疏检出路径、单输出 `localizedPageBundle`/`finalizeLocalizedPublication` 边界及 `validateLocalizedDocsWorkflow` 策略硬断言 |
| 阿里云 OSS 校验契约 | `zdoc:packages/docs-tooling/providers/aliyun-oss-validator.mjs`、`CD-WP1` `packages/docs-tooling/src/cloud-docs/core/images.ts` | 复用零图片入库与 OSS 白名单/禁 Amazon S3 校验 |
| 产品过滤模块 | `zdoc:packages/docs-tooling/src/shared-docs/core/transforms/filter.ts`、`zdoc:packages/docs-tooling/src/lark/codeVariantFilter.js` | 在中文 `assemble.ts` 接入 `<include target="saas\|paas">` / `<exclude>` 与代码块行级过滤 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/localized-docs/core/{types,config,baseline,draft,assemble,schedule,review-gate}.ts` | `packages/docs-tooling/src/shared-docs/core/**`（只读复用 `filter.ts`） |
| `packages/docs-tooling/src/localized-docs/core/handoff/{receipt,routing}.ts` | `packages/docs-tooling/src/cloud-docs/core/**`（只读复用 `images.ts` 与 `CloudPageReceipt` 类型/校验） |
| `packages/docs-tooling/src/localized-docs/adapters/{en-reader,fs-reader}.ts`、`adapters/handoff/fetch-build.ts` | `.github/workflows/fetch-docs.yml`、`translate-codex.yml`、`publish-translation.yml` |
| `packages/docs-tooling/src/localized-docs/commands/{check,build,pr-check,schedule}.ts` | `devOwnedPaths` |
| `packages/docs-tooling/src/lark/{localizedPageBundle,localizedPageRouting}.js`、`scripts/docs-workflow/{guides-localized-sources,guides-tables}.js`、`scripts/validate-guides-source-contract.js`（扩展中文多输出 `publish` 放开 `content/zh-CN/byoc/` 并接管飞书 `Targets`，保持 95 篇既有存量页单输出零回归） | |
| `.github/workflows/translate-zh-guides.yml`（稀疏检出补充 `/content/en/byoc/` 与 `/generated/en/manifests/cloud-pages/guides/`） | |
| `.github/workflows/localized-docs-validate.yml`（接入零图片入库与阿里云 OSS URL 校验参数，保持无 `paths` 过滤与只读权限） | |
| `.github/workflows/site-validation.yml`、`deploy/contracts/path-filters.json`、`scripts/testing/run-vitest-groups.mjs`（接入 `packages/docs-tooling/src/localized-docs` Vitest 单测门禁，含 `core-boundary.test.ts`） | |
| `packages/docs-tooling/src/localized-docs/testing/**`（新增全部新契约单测与集成测试） | |
| `scripts/validate-workflow-policy.{js,test.js}`（同步更新 `validateLocalizedDocsWorkflow` 与 `translate-zh-guides.yml` 策略断言）、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **中文 `page.yaml` Schema 向后兼容扩展（`core/config.ts`、`core/types.ts`）**：
   - 保持 `schema_version: 1` 与 Phase 1 全部 95 篇既有配置 **100% 向后兼容**；
   - `mode` 扩展为 `'incremental' | 'manual' | 'paused' | 'zh_only'`：
     - `mode !== 'zh_only'`：`en_source` 必填；`shared_page` 与 `cloud_page` **二选一互斥**（同时填写或均缺失报 `CONFIG_FIELD_INVALID`）；`en_source.manual` 可省略（默认 `'guides'`），显式允许 `'guides' | 'guides-byoc'`；
     - `mode === 'zh_only'`：**禁止填写 `en_source`**（存在即报 `CONFIG_FIELD_INVALID`），且**禁止目录内存在 `.baseline.json`**（存在即报 `ZH_ONLY_PAGE_HAS_BASELINE`），要求 `source.md` 存在；**同步扩展 `resolvePageLifecycleState`**，为 `mode === 'zh_only'` 返回专用状态（如 `'zh-only-ready'` / 缺 `source.md` 时 `'source-missing-error'`），绝不可误落入 `'baseline-missing-error'` 导致每天 08:00 误报阻塞！
   - 新增可选 `publish`（与 `cloud-docs` 完全同构的非空数组 `[{ manual: 'guides' | 'guides-byoc', path: string }]`，Phase 2 对存量 Phase 1 页可选，新迁入的 Cloud-only / `zh_only` 页推荐/要求填写）与可选 `metadata`（支持 `beta`，沿用 `zdoc` 字符串枚举且拒绝 `BYOC`）；
   - 新增可选布尔 `bilingual_sync?: boolean`（默认省略即 `false`），同时继续兼容读取既有 `sync_policy?: 'independent' | 'bilingual_sync'`；若两者同时出现且语义冲突（例如 `bilingual_sync: true` 且 `sync_policy: independent`，或 `bilingual_sync: false` 且 `sync_policy: bilingual_sync`），报 `CONFIG_FIELD_INVALID`。
2. **基线、草稿、英文来源适配器与 08:00 调度全链适配（`core/baseline.ts`、`core/draft.ts`、`adapters/en-reader.ts`、`core/schedule.ts`、`commands/schedule.ts`、`.github/workflows/translate-zh-guides.yml`）**：
   - `core/baseline.ts`：扩展 `EN_BASELINE_FIELDS` 与 `validateBaselineConsistency`，支持 `en_baseline` 携带 `shared_page` 或 `cloud_page`（二选一，严格与 `page.yaml` `en_source` 匹配），并放开 `en_baseline.manual` 允许 `'guides' | 'guides-byoc'`；
   - `core/draft.ts`：扩展 `EnProvenanceSummary` 的 `provenanceMode: 'shared-receipt' | 'cloud-receipt' | 'file-direct'`，放开 `sharedPage`/`cloudPage` 对应校验；
   - `adapters/en-reader.ts`：`ReadEnSnapshotOptions` 兼容 `{ sharedPage: string }` 与 `{ cloudPage: string }`（二选一），支持 `manual: 'guides' | 'guides-byoc'`；当配置 `en_source.cloud_page` 时，读取 `generated/en/manifests/cloud-pages/guides/<cloud_page>.json`（经 `CD-WP1` 统一 `CloudPageReceipt` 校验，读取 `dev_commit`、`channel` 与 `outputs.find(o => o.manual === manual)` 的 `path`/`sha256`，防符号链接与边界检查），核验文件 SHA-256 后输出完全同构的 `VerifiedEnSnapshot`；
   - `core/schedule.ts` 与 `commands/schedule.ts`：在最前端与 `mode === 'paused'` 并列早退 `mode === 'zh_only'`（记录 `skipped: 'zh-only'`，不读英文快照、不生 PR、不发 `manual` 告警）；`resolveHistoricalEn` 与扫描主循环同步兼容 `cloud_page` 与 `cloud-pages/` 凭据路径；
   - `.github/workflows/translate-zh-guides.yml`：将 `/content/en/byoc/` 与 `/generated/en/manifests/cloud-pages/guides/` 补入 `dev` 稀疏检出列表，确保 08:00 调度实际检出得到 `cloud_page` 凭据与 BYOC 英文源文件。
3. **中文单源双手册过滤与完整多输出 `content/zh-CN/byoc/` 交接链路（`core/assemble.ts`、`core/handoff/receipt.ts`、`adapters/handoff/fetch-build.ts`、`localizedPageBundle.js`、`guides-localized-sources.js`、`guides-tables.js`、`validate-guides-source-contract.js`）**：
   - `assembleLocalizedPage` 在 `@zilliz/mdtomd` 预处理前接入 `shared-docs/core/transforms/filter.ts` `filterContent` + `codeVariantFilter.js`（`guides` → `zilliz.saas` + `title_suffix: 'Cloud'`，`guides-byoc` → `zilliz.paas` + `title_suffix: 'BYOC'`），将中文 `source.md` 行标记为 Cloud-authored，标签错误复用 `TRANSFORM_CONTENT_MARKUP`；
   - 完整扩展单输出 Handoff 链路为向下兼容的多输出契约：
     1. `core/handoff/receipt.ts`：`isAllowedLocalizedGuidesOutputPath` 放开 `content/zh-CN/byoc/`（继续严禁 `home.md`/`index.md`、`tutorials/tools/`、英文/日文与 Reference 路径）；`LocalizedReceipt` 保留单数 `output` 兼容存量无 `publish` 的 95 篇历史页，同时支持声明了 `publish` 的页面记录多 manual `outputs: [{ manual, path, sha256 }]`；
     2. `adapters/handoff/fetch-build.ts`：当 `pageConfig.publish` 存在时，按每个目标 `manual` 分别执行 `assembleLocalizedPage` 产出干净的双手册 MDX（不走 `adaptFrontMatterSuffixForByoc` 机械后缀改写）；
     3. `localizedPageBundle.js` 与 `guides-localized-sources.js`（含 `finalizeLocalizedPublication`）：识别并校验多 `outputs`，原子写入全部声明的 `content/zh-CN/{guides,byoc}/...` 输出；
     4. `guides-tables.js` 与 `validate-guides-source-contract.js`（在 `CD-WP3` 合入的共享接口之上）：当中文页面带有 `publish` 时，以 `page.yaml` `publish` 接管飞书表格 `Targets` 列，确保双手册均被调度渲染并通过契约对账，同时保持无 `publish` 的 95 篇存量页 100% 零回归。
4. **中文零图片入库、阿里云 OSS 门禁与 PR CI Vitest 接线（`commands/pr-check.ts`、`.github/workflows/localized-docs-validate.yml`、`.github/workflows/site-validation.yml`）**：
   - 复用 `CD-WP1` `cloud-docs/core/images.ts` 与 `adapters/image-reachability.ts`：
     - 拦截 PR 中残留本地图片二进制与 `source.md` 本地相对路径（`CLOUD_LOCAL_IMAGE_FORBIDDEN`；Fork 携带本地图提示 `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED`）；
     - 校验全部中文图片 URL 为 `https://` 且命中阿里云 OSS `ZH_CN_IMAGE_BED_URL` origin（或显式历史白名单），**硬拒任何 Amazon S3 域名**（`CLOUD_UNTRUSTED_IMAGE_URL`，与 `aliyun-oss-validator.mjs` 对齐）；
     - 对 PR 新增或修改的图片 URL 执行轻量 `HEAD` 检查（`CLOUD_IMAGE_UNREACHABLE`）；
   - 更新 `.github/workflows/localized-docs-validate.yml` 传入 `ZH_CN_IMAGE_BED_URL: ${{ vars.ZH_CN_IMAGE_BED_URL }}` 与 `--base`/`--head` 参数，并同步更新 `scripts/validate-workflow-policy.js` 中 `validateLocalizedDocsWorkflow` 精确参数断言；
   - 在 `site-validation.yml` / `deploy/contracts/path-filters.json` 接入 `packages/docs-tooling/src/localized-docs` Vitest 单测门禁（含 `core-boundary.test.ts`）。

## 完成的定义

- [ ] Vitest 单测覆盖：
  - `config.test.ts`、`baseline.test.ts`、`draft.test.ts`：覆盖 `mode: zh_only`（`resolvePageLifecycleState` 返回 `'zh-only-ready'` 而非 `'baseline-missing-error'`）、`en_source.cloud_page`、`en_source.manual: guides-byoc`、`publish`、`metadata.beta`、`bilingual_sync` 与 `sync_policy` 兼容及冲突报 `CONFIG_FIELD_INVALID`、`zh_only` 带 `en_source` 报 `CONFIG_FIELD_INVALID`、`zh_only` 带 `.baseline.json` 报 `ZH_ONLY_PAGE_HAS_BASELINE`；
  - `en-reader.test.ts`：覆盖 `provenanceMode: 'cloud-receipt'` 读取 `guides` 与 `guides-byoc` 产物、校验 `dev_commit` / `channel` / SHA-256、防符号链接/路径逃逸；
  - `schedule.test.ts` & `schedule-cmd.test.ts`：`zh_only` 自动早退跳过（不触发 `blocked` 告警）、`cloud_page` 与 `guides-byoc` 正常触发增量起草；
  - `assemble.test.ts`、`receipt.test.ts`、`handoff.test.ts`、`localizedPageBundle.test.js`、`guides-localized-sources.test.js`：中文 `<include target="saas|paas">` 过滤生效、`publish` 双手册原子写出 `content/zh-CN/guides/` + `content/zh-CN/byoc/`（不经机械后缀改写）、越界路径与 `tutorials/tools/` 继续拦截；
  - `site-validation.yml` 已接入 `packages/docs-tooling/src/localized-docs` Vitest 门禁，`scripts/validate-workflow-policy.test.js` 全绿；
  - `pr-check.test.ts`：拦截本地图片残留（`CLOUD_LOCAL_IMAGE_FORBIDDEN`）、拦截中文页误用 Amazon S3 域名（`CLOUD_UNTRUSTED_IMAGE_URL`）、拦截死链图（`CLOUD_IMAGE_UNREACHABLE`），放行合法阿里云 OSS URL；
  - 既有 95 篇 Phase 1 `localized-docs/zh-CN/guides/` 配置运行 `localized-docs check` 全部零回归通过。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/localized-docs --pool=forks --isolate --maxWorkers=1`
  - `pnpm test:replay:localized-pages`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。

## 不做

- 不修改 95 篇既有中文 Guides 的 `page.yaml`（补齐存量中文 `publish` 留到 Phase 3 `TOC-WP1` `toc export-feishu` 统一自动化处理）。
- 不修改 `cloud-docs-image-offload.yml` 的核心上传逻辑（归属 `CD-WP2`，本卡仅消费其清洗结果并在 `localized-docs-validate` 实施合并门禁）。
- 不向 `master` 提交真实的 Wave 0 `zh_only` 页面（归属 `CD-WP6`）。

## 已知的坑

- **保留对 95 篇 Phase 1 中文页的零回归兼容**：这 95 篇页面已全部在 `dev` 上线，目前 `page.yaml` 没有 `publish` 字段且使用 `en_source.shared_page` 与 `sync_policy`；所有新字段对存量页必须严格可选，不可破坏现有 `localized-docs check` 与 `replay-localized-pages.test.js`。
- **中文页历史合法非 OSS 域名兼容**：如果少量存量中文页正文还保留历史合法非 S3 图片域名，需核查实际 95 篇存量中文页后再决定是否把 `CLOUD_IMAGE_UNREACHABLE` 仅限定于 PR 新增/修改的图片 URL（设计 12 §3.3 已明确 `HEAD` 检查仅针对 PR 新增或修改的 URL，避免无关历史外链抖动阻断文字 PR）。
- **`validateLocalizedDocsWorkflow` 精确命令断言**：`scripts/validate-workflow-policy.js` 对 `localized-docs-validate.yml` 的 CLI 参数有精确子串校验，新增 `--base`/`--head` 与 `ZH_CN_IMAGE_BED_URL` 时须同步更新策略文件及其变异测试。
- **核心纯度边界**：`packages/docs-tooling/src/localized-docs/testing/core-boundary.test.ts` 会严格检查 `localized-docs/core/` 的 import 边界；复用 `shared-docs/core/transforms/filter.ts` 或 `cloud-docs/core/images.ts` 时确保只引入纯 `core/` 模块，不引入任何 `adapters/` 或 `lark/`。

# CD-WP4 `localized-docs` 扩展（`publish`/BYOC、`cloud_page`、`zh_only`、`bilingual_sync` 与 OSS 零入库门禁）

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2（中文流水线扩展 · 核心逻辑可与 CD-WP2/3/5 并行，PR 校验接线对齐 CD-WP2）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)、[CD-WP2](./CD-WP2-pr-image-offload-bot-and-validate.md)　**状态**：待启动

## 目标

扩展 `packages/docs-tooling/src/localized-docs/` 与 `.github/workflows/localized-docs-validate.yml`，让全部中文 Guides（含共源英译中、Cloud-only 英译中、`guides-byoc` 双手册/BYOC 专属页、以及中国站原生独有 `zh_only` 页）统一落入一套 `localized-docs/zh-CN/guides/` 体系，为 Phase 3 `toc/` 退役飞书打好单一真相源地基，并打通中文新增/替换 UI 截图经 `CD-WP2` PR Bot 自动上传阿里云 OSS 与零图片入库硬门禁闭环。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §2.2、§3.1、§3.3、§5](../../design/12-cloud-only-guides.md#22-localized-docszh-cnguidespagespage-idpageyaml-扩展补齐-phase-3-单一真相源) | `page.yaml` 新字段完整行为矩阵、`adapters/en-reader.ts` 扩展、BYOC 放开与错误码 |
| 现有中文核心与适配器 | `zdoc:packages/docs-tooling/src/localized-docs/core/{types,config,assemble,schedule,review-gate}.ts`、`core/handoff/{receipt,routing}.ts`、`adapters/{en-reader,fs-reader}.ts`、`adapters/handoff/fetch-build.ts` | 确认现有 `VALID_MODES`、`ROOT_ALLOWED_FIELDS`、`GUIDES_CONTENT_ROOT = 'content/zh-CN/guides/'` 与 `sharedReceiptPath` 硬编码位置 |
| 现有中文 PR 校验与定时工作流 | `zdoc:.github/workflows/localized-docs-validate.yml`、`zdoc:.github/workflows/translate-zh-guides.yml`、`zdoc:packages/docs-tooling/src/localized-docs/commands/{check,build,pr-check,schedule}.ts` | 确认 `pr-check` 与 08:00 调度入口 |
| 阿里云 OSS 校验契约 | `zdoc:packages/docs-tooling/providers/aliyun-oss-validator.mjs`、`CD-WP1` `packages/docs-tooling/src/cloud-docs/core/images.ts` | 复用零图片入库与 OSS 白名单/禁 Amazon S3 校验 |
| 产品过滤模块 | `zdoc:packages/docs-tooling/src/shared-docs/core/transforms/filter.ts`、`zdoc:packages/docs-tooling/src/lark/codeVariantFilter.js` | 在中文 `assemble.ts` 接入 `<include target="saas\|paas">` / `<exclude>` 与代码块行级过滤 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/localized-docs/core/{types,config,assemble,schedule,review-gate}.ts` | `packages/docs-tooling/src/shared-docs/core/**`（只读复用 `filter.ts`） |
| `packages/docs-tooling/src/localized-docs/core/handoff/{receipt,routing}.ts` | `packages/docs-tooling/src/cloud-docs/core/**`（只读复用 `images.ts` 与 `CloudPageReceipt` 类型/校验） |
| `packages/docs-tooling/src/localized-docs/adapters/{en-reader,fs-reader}.ts`、`adapters/handoff/fetch-build.ts` | `.github/workflows/fetch-docs.yml`、`translate-codex.yml`、`publish-translation.yml` |
| `packages/docs-tooling/src/localized-docs/commands/{check,build,pr-check,schedule}.ts` | `devOwnedPaths` |
| `packages/docs-tooling/src/lark/localizedPageBundle.js`、`localizedPageRouting.js`、`scripts/docs-workflow/guides-localized-sources.js`（仅放开中文按 `publish` 生成 `content/zh-CN/byoc/` 与过滤输出，保持 95 篇既有存量页零回归） | |
| `.github/workflows/localized-docs-validate.yml`（接入零图片入库与阿里云 OSS URL 校验参数，保持无 `paths` 过滤与只读权限） | |
| `packages/docs-tooling/src/localized-docs/testing/**`（新增全部新契约单测与集成测试） | |
| `scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **中文 `page.yaml` Schema 向后兼容扩展（`core/config.ts`、`core/types.ts`）**：
   - 保持 `schema_version: 1` 与 Phase 1 全部 95 篇既有配置 **100% 向后兼容**；
   - `mode` 扩展为 `'incremental' | 'manual' | 'paused' | 'zh_only'`：
     - `mode !== 'zh_only'`：`en_source` 必填；`shared_page` 与 `cloud_page` **二选一互斥**（同时填写或均缺失报 `CONFIG_FIELD_INVALID`）；`en_source.manual` 可省略（默认 `'guides'`），显式允许 `'guides' | 'guides-byoc'`；
     - `mode === 'zh_only'`：**禁止填写 `en_source`**（存在即报 `CONFIG_FIELD_INVALID`），且**禁止目录内存在 `.baseline.json`**（存在即报 `ZH_ONLY_PAGE_HAS_BASELINE`），要求 `source.md` 存在；
   - 新增可选 `publish`（与 `cloud-docs` 完全同构的非空数组 `[{ manual: 'guides' | 'guides-byoc', path: string }]`，Phase 2 对存量 Phase 1 页可选，新迁入的 Cloud-only / `zh_only` 页推荐/要求填写）与可选 `metadata`（支持 `beta`，沿用 `zdoc` 字符串枚举且拒绝 `BYOC`）；
   - 新增可选布尔 `bilingual_sync?: boolean`（默认省略即 `false`），同时继续兼容读取既有 `sync_policy?: 'independent' | 'bilingual_sync'`；若两者同时出现且语义冲突（例如 `bilingual_sync: true` 且 `sync_policy: independent`，或 `bilingual_sync: false` 且 `sync_policy: bilingual_sync`），报 `CONFIG_FIELD_INVALID`。
2. **英文来源适配器扩展（`adapters/en-reader.ts`）**：
   - `ReadEnSnapshotOptions` 兼容 `{ sharedPage: string }` 与 `{ cloudPage: string }`（二选一），支持 `manual: 'guides' | 'guides-byoc'`；
   - 新增 `provenanceMode: 'cloud-receipt'`（与现有 `'shared-receipt'` 并列）：
     - 当配置 `en_source.cloud_page` 时，读取 `generated/en/manifests/cloud-pages/guides/<cloud_page>.json`（经 `CD-WP1` `CloudPageReceipt` 严格校验，含防符号链接与边界检查）；
     - 按 `en_source.manual`（默认 `'guides'`，或 `'guides-byoc'`）定位 `receipt.outputs[<manual>].output_path` 并核验文件 SHA-256，执行 `stripEnShell` 与分段摘要计算，向上游 `diff.ts` / `draft.ts` / `schedule.ts` 输出完全同构的 `VerifiedEnSnapshot`。
3. **08:00 定时调度跳过 `zh_only` 与支持 `cloud_page`（`core/schedule.ts`、`commands/schedule.ts`）**：
   - 遇到 `mode: 'zh_only'` 页面时，调度器自动记录为 `skipped: 'zh-only'`，不读取英文快照、不生成翻译 PR、不触发 `manual` 变更通知；
   - 遇到 `en_source.cloud_page` 的 `incremental` / `manual` 页面时，通过扩展后的 `en-reader.ts` 读取 `cloud-pages/` 凭据正常执行按段增量起草或变更提醒。
4. **中文单源双手册过滤与 `content/zh-CN/byoc/` 输出解锁（`core/assemble.ts`、`core/handoff/receipt.ts`、`adapters/handoff/fetch-build.ts`）**：
   - `assembleLocalizedPage` 在 `@zilliz/mdtomd` 预处理前接入 `shared-docs/core/transforms/filter.ts` `filterContent` + `codeVariantFilter.js`（`guides` → `zilliz.saas`，`guides-byoc` → `zilliz.paas`），将中文 `source.md` 行标记为 Cloud-authored，标签错误复用 `TRANSFORM_CONTENT_MARKUP`；
   - 扩展 `core/handoff/receipt.ts` 的 `isAllowedLocalizedGuidesOutputPath`：在 `content/zh-CN/guides/` 之外放开 `content/zh-CN/byoc/`（继续严禁 `home.md`/`index.md`、`tutorials/tools/`、英文/日文与 Reference 路径），允许同一中文 `source.md` 按 `publish` 声明直接产出干净的 SaaS 与 BYOC 两份中文 MDX（取代对新页机械改写后缀的旧做法，同时保持无 `publish` 字段的既有 95 篇 Phase 1 中文页零回归）。
5. **中文零图片入库与阿里云 OSS 门禁（`commands/pr-check.ts`、`.github/workflows/localized-docs-validate.yml`）**：
   - 复用 `CD-WP1` `cloud-docs/core/images.ts` 与 `adapters/image-reachability.ts`：
     - 拦截 PR 中残留本地图片二进制与 `source.md` 本地相对路径（`CLOUD_LOCAL_IMAGE_FORBIDDEN`；Fork 携带本地图提示 `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED`）；
     - 校验全部中文图片 URL 为 `https://` 且命中阿里云 OSS `ZH_CN_IMAGE_BED_URL` origin（或显式历史白名单），**硬拒任何 Amazon S3 域名**（`CLOUD_UNTRUSTED_IMAGE_URL`，与 `aliyun-oss-validator.mjs` 对齐）；
     - 对 PR 新增或修改的图片 URL 执行轻量 `HEAD` 检查（`CLOUD_IMAGE_UNREACHABLE`）；
   - 更新 `.github/workflows/localized-docs-validate.yml` 传入 `ZH_CN_IMAGE_BED_URL: ${{ vars.ZH_CN_IMAGE_BED_URL }}` 与 `--base`/`--head` 参数，确保带本地图的中文 PR 经 `CD-WP2` PR Bot 上传阿里云 OSS 并重写为单 commit 后，`localized-docs-validate` 自动变绿。

## 完成的定义

- [ ] Vitest 单测覆盖：
  - `config.test.ts`：覆盖 `mode: zh_only`、`en_source.cloud_page`、`en_source.manual: guides-byoc`、`publish`、`metadata.beta`、`bilingual_sync` 与 `sync_policy` 兼容及冲突报 `CONFIG_FIELD_INVALID`、`zh_only` 带 `en_source` 报 `CONFIG_FIELD_INVALID`、`zh_only` 带 `.baseline.json` 报 `ZH_ONLY_PAGE_HAS_BASELINE`；
  - `en-reader.test.ts`（新增或扩展）：覆盖 `provenanceMode: 'cloud-receipt'` 读取 `guides` 与 `guides-byoc` 产物、校验 SHA-256、防符号链接/路径逃逸；
  - `schedule.test.ts`：`zh_only` 自动跳过、`cloud_page` 正常触发增量起草；
  - `assemble.test.ts` 与 `receipt.test.ts`：中文 `<include target="saas|paas">` 过滤生效、`content/zh-CN/byoc/` 输出路径放行、越界路径与 `tutorials/tools/` 继续拦截；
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
- **核心纯度边界**：`packages/docs-tooling/src/localized-docs/testing/core-boundary.test.ts` 会严格检查 `localized-docs/core/` 的 import 边界；复用 `shared-docs/core/transforms/filter.ts` 或 `cloud-docs/core/images.ts` 时确保只引入纯 `core/` 模块，不引入任何 `adapters/` 或 `lark/`。

# CD-WP1 `cloud-docs` 核心引擎、双路投影编译与统一图片上传模块

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 1（核心引擎底座）　**依赖**：[CD-WP0](./CD-WP0-shared-guides-config-consolidation.md)　**状态**：待启动

## 目标

在 `packages/docs-tooling/src/cloud-docs/` 建立 Cloud-only 英文 Guides 的纯核心模块、适配器与离线 CLI（`cloud-docs check`、`cloud-docs build`）以及跨站点复用的统一图床上传 CLI（`image upload`）：实现对齐 `shared-docs` 方言的 `page.yaml` 校验、复用 `validateSourceShell`/`validateChannelTags`/`filter.ts`/`codeVariantFilter.js` 的单源双手册（SaaS + BYOC）与 `projectCurrentNext` 双路投影合并编译链（避免双通道同名标题锚点冲突，为 Phase 4 留出零重构替换点）、`zdoc` 站内互链/锚点与图床 URL 合规校验器，以及同时支持英文 AWS S3 与中文阿里云 OSS 的不可变 `shared/<sha256>.<ext>` 上传能力。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §2.1、§2.3、§3.1–3.3、§5](../../design/12-cloud-only-guides.md#2-数据契约) | `page.yaml`、发布凭据 schema、双路投影编译顺序、零图片入库校验与错误码 |
| `shared-docs` 核心可复用模块 | `zdoc:packages/docs-tooling/src/shared-docs/core/{config,variables,yaml}.ts`、`core/transforms/filter.ts`、`core/site/{index,components,front-matter}.ts`、`core/merge/`、`core/links/{references,anchors}.ts`、`core/product-names/`、`adapters/build-page.ts`、`adapters/channel-heading-aliases.ts` | 直接复用 `parsePageConfig` 方言、`filterContent`、`adaptPage`、`mergeMarkdown`、`collectReferences`、锚点算法、产品名检查，以及核对 `finalizeFetchFrontMatter` / `addLegacyCloudAnchors` / `aliasChannelHeadings` 行为 |
| PR CI Vitest 分组接入 | `zdoc:.github/workflows/site-validation.yml`、`zdoc:deploy/contracts/path-filters.json`、`zdoc:scripts/testing/run-vitest-groups.mjs` | 将 `packages/docs-tooling/src/cloud-docs` Vitest（含 `core-boundary.test.ts`）接入 PR CI 门禁 |
| `localized-docs` 壳子与通道校验 | `zdoc:packages/docs-tooling/src/localized-docs/core/assemble.ts`（`validateSourceShell`、`validateChannelTags`）与 `core/ui-tags.ts` | 直接复用最小源稿壳子规则与 `<NextChannel>`/`<UI>` 校验，避免重复造轮子 |
| 代码块产品过滤 | `zdoc:packages/docs-tooling/src/lark/codeVariantFilter.js` | 确认 `# include-next-line saas\|paas` 与 `# current/next-channel-*` 指令语义 |
| 既有 S3 上传与 OSS 契约 | `zdoc:packages/docs-tooling/src/lark/sharedImageUploader.js`、`zdoc:packages/docs-tooling/src/lark/larkImageDownloader.js`、`zdoc:packages/docs-tooling/providers/aliyun-oss-validator.mjs` | 复用 `SharedImageUploader`（`@aws-sdk/client-s3`）与 `ali-oss` 环境变量契约（`OSS_ACCESS_KEY_ID`/`OSS_ACCESS_KEY_SECRET`/`OSS_REGION`/`OSS_BUCKET`/`OSS_ENDPOINT`/`ZH_CN_IMAGE_BED_URL`） |
| CLI 入口与日文翻译映射 | `zdoc:packages/docs-tooling/src/cli-main.ts`、`zdoc:packages/docs-tooling/src/translation/targets.ts` | 确认子命令注册方式与 `publish[].path` 变动影响日文映射的原因 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/cloud-docs/core/**`（新增：types、config、project-channel、links、images、compile、receipt、path-change-guard） | `packages/docs-tooling/src/lark/**`（不改 Fetch 路由，归属 `CD-WP3`；`adapters/` 可复用 `sharedImageUploader.js`） |
| `packages/docs-tooling/src/cloud-docs/adapters/**`（新增：fs-reader、md2md、mdx、image-uploader、image-reachability、zdoc-site-index） | `packages/docs-tooling/src/localized-docs/**`（只读复用，不改中文逻辑，归属 `CD-WP4`） |
| `packages/docs-tooling/src/cloud-docs/commands/**`（新增：check、build、image-upload） | `.github/workflows/**`（PR Bot 与 `cloud-docs-validate.yml` 归属 `CD-WP2`） |
| `packages/docs-tooling/src/cloud-docs/testing/**`（新增：合成 fixtures、`core-boundary.test.ts` 与全套 Vitest 单测） | `packages/docs-tooling/src/shared-docs/core/**`（只读复用；如需提取纯 helper 须确保零行为改动并全跑 `shared-docs` 测试） |
| `packages/docs-tooling/src/cli-main.ts`（注册 `cloud-docs` 与 `image` 子命令） | `devOwnedPaths` |
| `.github/workflows/site-validation.yml`、`deploy/contracts/path-filters.json`、`scripts/testing/run-vitest-groups.mjs`（接入 `cloud-docs` Vitest 单测门禁，不改 `shared-docs` 既有分组） | |
| `scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **`cloud-docs/guides/pages/<page-id>/page.yaml` Schema（`core/config.ts`）**：
   - `<page-id>` 匹配 `/^[a-z0-9]+(?:-[a-z0-9]+)*$/`，禁止 `active` 等保留名、路径穿越与符号链接；
   - 允许顶层字段：`schema_version: 1`（必填）、`publish`（必填非空数组，每项 `{ manual: 'guides' | 'guides-byoc', path: string }`，同 `manual` 不可重复，`path` 为相对路径且无穿越）、`metadata`（可选，允许键严格对齐 `shared-docs/core/config.ts` 白名单：`title`/`description`/`beta`/`added_since`/`last_modified`/`deprecate_since`/`notebook`/`type`/`token`/`sidebar_position`/`keywords`，其中 `beta` 沿用既有字符串枚举且拒绝 `BYOC`；`title_suffix` / `displayed_sidebar` 由手册 `presentation` 提供，不写入 `metadata`）、`legacy_feishu`（可选 `{ doc_token: string, migrated_from_dev_sha?: string }`）；
   - **显式拒绝 `source`、`transforms`、`feishu_record_id`、`owner`、`slug`**（`page_id` 即目录名/扁平 URL slug；若 `page.yaml` 与 `source.md` front matter 均省略 `title` / `description`，编译前按 `localized-docs/core/assemble.ts` 同款规则自动从正文提取首行 H1 与首段摘要回退注入 `AdaptPageInput.metadata`，避免 `front-matter.ts` 强校验报 `ADAPT_UNSUPPORTED_MARKUP`）；
   - 提供纯函数 `detectPublishPathChanges(baseConfig, headConfig)`：当已有页面的 `publish[].path` 被修改时输出结构化告警（提示将影响 `ja-JP` 相对路径绑定与重译，供 `CD-WP2` 在 PR 摘要强提示）。
2. **`projectCurrentNext` 轻量双路投影与完整编译链（`core/project-channel.ts`、`core/compile.ts`）**：
   - 编译顺序严格按设计 12 §3.2 锁定：
     1. 校验 `page.yaml`、复用 `validateSourceShell`（报 `SOURCE_SHELL_FORBIDDEN`）与 `validateChannelTags`（报 `CHANNEL_TAG_INVALID`）及 `scanUiTags`；
     2. **`projectCurrentNext(sourceBody)`**：将 `<NextChannel action="include|exclude">` 与代码块内 `# current-channel-*` / `# next-channel-*` 通道指令投影为纯净的 `{ currentMarkdown, nextMarkdown, hasChannelDiff }`（纯函数独立文件，Phase 4 直接由 `features/project.ts` 替换，下游零重构）；
     3. 对 `page.yaml` `publish` 中每个目标手册（`guides` → `zilliz.saas`，`guides-byoc` → `zilliz.paas`）× 每个通道（`current` / `next`；无通道差异时只编一次并复用）：
        - 将所有行标记为 Cloud-authored（`origin.kind !== 'source'`），执行 `shared-docs/core/transforms/filter.ts` `filterContent`（报 `TRANSFORM_CONTENT_MARKUP`）与代码块级 `codeVariantFilter`（`# include-next-line saas|paas`）；
        - 通过 `@zilliz/mdtomd/preprocess.js` 展开 `config/guides/en/Variables.json` 与按需存在的 `config/guides/en/fragments/`；
        - 执行 `shared-docs/core/site` `adaptPage`（生成 Tabs、Admonition、front matter、独立标题锚点集合，彻底消除 `<NextChannel>` 双版本同名标题的 `{#...-1}` 误冲突；**注意保留页面显式自定义 `{#custom-id}` 锚点语义而不被 `adaptPage` 强行抹除，且不得让 `finalizeFetchFrontMatter` 硬编码覆盖 `token: shared-${pageId}`**——`cloud-docs` 统一产出 `token: cloud-${pageId}` 或显式传入 `token`），并在适配后复用 `addLegacyCloudAnchors` 与 `shared-docs/core/product-names` 产品名检查；
        - 执行 `zdoc` 站内互链/锚点校验与图床 URL 合规校验（见第 3 条）；
     4. 对每个目标手册，若存在通道差异则调用 `shared-docs/core/merge` 合并 `current` 与 `next`（同通道同名小标题冲突时复用 `aliasChannelHeadings`）产出标准 `<NextChannel>` MDX，注入 `custom_edit_url: https://github.com/zilliztech/zdoc/edit/master/cloud-docs/guides/pages/<page-id>/source.md` 与 `token: cloud-${pageId}`，并通过 MDX 语法校验；
     5. 计算各目标手册 `sha256`、`channels.{current_sha256,next_sha256}`，生成符合设计 12 §2.3 统一契约的发布凭据 `CloudPageReceipt`（含 `master_sha`、`dev_commit`、`channel: null | 'next' | 'retire-in-next'` 与 `outputs: [{ manual, path, sha256, channels }]`，写入 `generated/en/manifests/cloud-pages/guides/<page-id>.json`）。
3. **`zdoc` 站内互链/锚点校验与零图片入库校验（`core/links.ts`、`core/images.ts`）**：
   - **互链与锚点**：仅复用 `shared-docs/core/links/{references.ts,anchors.ts}`（**绝不复用 `links/map.ts`**）；支持校验无后缀相对链接（`./cluster-privileges`）、`/docs/...` 绝对站内路径与 `#anchor` 页内/跨页锚点；支持传入站点路由与锚点索引（离线测试用合成索引，实网由 `adapters/zdoc-site-index.ts` 汇总 `cloud-docs/`、`shared-docs/` 与 `dev` 现网页面索引）；
   - **零图片入库纯校验（`core/images.ts` — 供 `cloud-docs` 与 `CD-WP2`/`CD-WP4` 复用）**：
     - 扫描 Markdown `![]()` 与 HTML `<img src="...">`（忽略代码块与行内代码），若存在任意本地相对/绝对文件路径（非 `https://`），报 `CLOUD_LOCAL_IMAGE_FORBIDDEN`；
     - 扫描变更文件树或页面目录，若存在任意图片二进制扩展名（`.png/.jpg/.jpeg/.gif/.webp/.svg/.avif/.bmp/.ico`），报 `CLOUD_LOCAL_IMAGE_FORBIDDEN`；
     - 校验所有图片 URL 必须为 `https://` 且命中配置白名单域名（英文 S3 `IMAGE_BED_URL` origin / 历史合法存量域名只读豁免清单；中文阿里云 OSS `ZH_CN_IMAGE_BED_URL` origin，严禁 Amazon S3 域名），违规报 `CLOUD_UNTRUSTED_IMAGE_URL`；
     - 提供 `verifyImageUrlsReachable(urls, fetchImpl)` 适配器：对 PR 新增或修改的图片 URL 并发执行 `HEAD`（并发度 8，超时 15s），未返回 `200 OK` 或 `Content-Type` 非 `image/*` 时报 `CLOUD_IMAGE_UNREACHABLE`。
4. **统一图片上传模块与 CLI（`adapters/image-uploader.ts`、`commands/image-upload.ts`）**：
   - 命令：`pnpm docs-tooling image upload <files...> --site <en|zh-CN> [--dry-run] [--json]`；
   - **EN (`--site en`)**：直接复用 `packages/docs-tooling/src/lark/sharedImageUploader.js`（`SharedImageUploader`，AWS S3 `IMAGE_BED_URL/shared/<sha256>.<ext>`，条件上传 `IfNoneMatch: '*'` + SHA-256 回读验证，失败报 `PUBLISH_IMAGE_UPLOAD_FAILED`）；
   - **ZH (`--site zh-CN`)**：新建对称的 `AliyunOssSharedImageUploader`（使用仓库已有 `ali-oss` 依赖 + `OSS_ACCESS_KEY_ID`/`OSS_ACCESS_KEY_SECRET`/`OSS_REGION`/`OSS_BUCKET`/`OSS_ENDPOINT`/`ZH_CN_IMAGE_BED_URL`），同样采用内容寻址键 `shared/<sha256>.<ext>`、先查存在再条件写入（`x-oss-forbid-overwrite: true`）并执行 SHA-256 回读验证、32 MiB 大小上限，失败报 `PUBLISH_IMAGE_UPLOAD_FAILED`；
   - `--json` 输出结构化数组 `[{ file, sha256, key, url, site, uploaded: boolean }]`，同时直接供 `CD-WP2` PR Bot 与后续自动截图 Agent Skill 消费。
5. **离线 CLI 子命令（`commands/check.ts`、`commands/build.ts`）**：
   - `pnpm docs-tooling cloud-docs check --root <dir> [--shared-config <dir>] [--page <page-id>...] [--check-image-urls] [--json]`
   - `pnpm docs-tooling cloud-docs build --root <dir> --out <dir> [--shared-config <dir>] [--page <page-id>...]`（拒绝覆盖非空目录或符号链接，写出各手册 MDX 与 `cloud-pages/<page-id>.json` 凭据）。

## 完成的定义

- [ ] `packages/docs-tooling/src/cloud-docs/testing/core-boundary.test.ts` 断言 `cloud-docs/core/**` 零引入 `node:fs`、`node:child_process`、`lark/` 或网络模块。
- [ ] `site-validation.yml` 与 `deploy/contracts/path-filters.json` 已接入 `packages/docs-tooling/src/cloud-docs` Vitest（含 `core-boundary.test.ts`），改 `cloud-docs` 工具代码时 PR CI 自动必跑。
- [ ] 全套 Vitest 单测覆盖：
  - `page.yaml` 合法/非法字段、`publish` 双手册与重复手册拦截、`beta: BYOC` 拦截、`detectPublishPathChanges` 告警；无 front matter 的极简 `source.md` 自动提取 H1 与首段摘要通过 `adaptPage`；
  - `projectCurrentNext` + 双路编译：**同页 `<NextChannel>` 内含同名 `## Prerequisites` 标题时，CURRENT 与 NEXT 视图各自锚点均为 `#prerequisites`（无 `{#prerequisites-1}` 误重名）**，合并产物含标准 `<NextChannel>`、`token: cloud-<page-id>`（绝非 `shared-`）、自定义 `{#custom-id}` 锚点与 `addLegacyCloudAnchors`/`aliasChannelHeadings` 生效且通过 MDX 校验；
  - 单源双手册编译：`<include target="saas">` / `<include target="paas">` / `<exclude>` 与 `# include-next-line saas|paas` 分别准确生成 `guides` 与 `guides-byoc` 产物，未闭合标签报 `TRANSFORM_CONTENT_MARKUP`；
  - 站内互链校验：放行合法 `./cluster-privileges`、`/docs/...` 与 `#anchor`，拦截断链与无效锚点；
  - 零图片入库校验：`CLOUD_LOCAL_IMAGE_FORBIDDEN`、`CLOUD_UNTRUSTED_IMAGE_URL`、`CLOUD_IMAGE_UNREACHABLE` 全覆盖；
  - `image upload` 契约测试（使用假 S3 / 假 OSS 客户端）：覆盖 SHA-256 幂等跳过、首次上传、并发冲突 412/409 后回读通过、字节摘要篡改报 `PUBLISH_IMAGE_UPLOAD_FAILED`、`--json` 输出契约；
  - `cli-main.ts` 集成测试跑通 `cloud-docs check`、`cloud-docs build` 与 `image upload --dry-run --json`。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/cloud-docs --pool=forks --isolate --maxWorkers=1`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。

## 不做

- 不新增 `.github/workflows/cloud-docs-*.yml` 或 `.vscode/settings.json`（归属 `CD-WP2`）。
- 不接入 Fetch 混源路由（归属 `CD-WP3`）、不改 `localized-docs/`（归属 `CD-WP4`）、不实现 `import-feishu`（归属 `CD-WP5`）。
- 不向 `master:cloud-docs/guides/pages/` 提交真实业务页面（测试使用 `testing/fixtures/` 合成目录）。

## 已知的坑

- **阿里云 OSS 条件写（不可覆盖）**：`ali-oss` 传 `headers: { 'x-oss-forbid-overwrite': 'true' }` 遇到已存在对象时返回 `409 FileAlreadyExists`，需像 `SharedImageUploader` 处理 S3 `409/412` 一样捕获后执行回读校验 SHA-256，确保并发上传幂等且永不静默覆盖。
- **`finalizeFetchFrontMatter` 硬编码 `token: shared-${pageId}`**：`shared-docs/core/site/front-matter.ts` 在传 `customEditUrl` 时会覆写 `token` 为 `shared-<id>`，导致后续 `validate-guides-source-contract.js` 校验失败；`cloud-docs` 编译层须显式注入 `token: cloud-<page-id>`（或为 `finalizeFetchFrontMatter` 提供不破坏 `shared-docs` 默认值的可选 `tokenPrefix`/`token` 参数）。
- **`adaptPage` 默认剥除显式 `{#custom-id}` 锚点**：`shared-docs/core/site/index.ts` 会清除原标题末尾 `{#...}` 并用 `headingAnchor` 重算；对迁移自飞书 FAQ 或自定义锚点的 `cloud-docs` 页面，必须在适配阶段显式保留已声明的合法 `{#custom-id}`（或在单测锁定锚点不漂移），避免 `## Contents` 页内链接全部失效。
- **存量合法外部图片域名白名单**：历史从飞书/Milvus 迁入的正文可能带有少量官方历史静态资源域名，设计 `core/images.ts` 时将「允许域名白名单」设为显式可配置参数（默认严格等于当前 `IMAGE_BED_URL` / `ZH_CN_IMAGE_BED_URL` origin，支持显式配置历史只读兼容域名列表，但中文站始终硬拒 Amazon S3 域名，与 `aliyun-oss-validator.mjs` 对齐）。

# 12 Cloud-only 文档源码、共享资产收口与全量迁移

本篇定义 Phase 2 的技术实现与验收契约：手册级共享资产收口（`config/guides/{en,zh-CN}/`）、**零图片入库架构**（`cloud-docs-image-offload.yml` PR Bot 自动上传 S3/OSS 并按需 `--force-with-lease` 剥离 + `image upload` 共享模块 + 合并门禁）、Cloud-only 英文源码目录（`cloud-docs/guides/`）、SaaS/BYOC 双手册产品过滤（复用 `zdoc` 既有 `<include>/<exclude>`）与双通道投影合并编译链、中文 `localized-docs` 扩展（`publish`/BYOC 过滤、`metadata.beta`、`en_source.cloud_page`、`mode: zh_only`、可选 `bilingual_sync`），以及飞书存量页自动化导出、零回归比对、按 `page_url` 绑定的过渡期混源路由与 WP14 守卫规则。

对应产品需求见 [Phase 2 产品需求：Cloud-only Guides 上 Git](../prd/cloud-only-guides.md)；后续目录上 Git 见 [13 Git 目录（`toc/`）、飞书退役与纯 Git 发布](./13-git-toc-and-pure-git-fetch.md)，按特性发布升级见 [14 按特性发布](./14-feature-based-release.md)。

**参与方**：zdoc `cloud-docs` 编译与导入工具、zdoc `shared-docs` 与 `localized-docs`（前置路径收口与扩展）、zdoc Fetch 混源路由（过渡期）。

**状态**：已完成跨阶段源码核验与 P0/P1 加固（2026-12-08）。

---

## 1. 生产准入、仓库布局与前置收口

### 1.1 生产准入硬约束

1. **分支与所有权（零二进制图片入库）**：`config/guides/` 与 `cloud-docs/` 均位于 `zdoc` `master`（不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内；`config/` 下仅 `config/generated` 归 `dev`）。**`master` 与已合入的 PR 历史严禁保留文档图片二进制文件**；写作期临时图片由 PR Bot 自动上传图床并在合入前从分支历史剥离。所有发布态 MDX 与凭据由发布流水线原子写入 `dev`，禁止人工手改 `dev`。
2. **`CODEOWNERS` 与分支保护**：`config/guides/**` 与 `cloud-docs/guides/**` 统一由文档团队 `@zilliztech/techcomms` 审校批准；`master` 分支保护必过检查新增 `cloud-docs-validate`（与 `shared-docs-validate`、`localized-docs-validate` 并列，内含零图片入库硬门禁）。所有新增路径同步登记至 `scripts/docs-workflow/test-matrix.json`，PR 须通过 `pnpm test:for-change` 返回的全部测试集合。
3. **核心纯度**：`packages/docs-tooling/src/cloud-docs/core/` 不依赖 `lark/`、网络或宿主文件系统；飞书路由与对象存储上传只经过 `adapters/`，确保 Phase 3 删掉 `lark/` 时零牵连。

### 1.2 `master` 目录结构与 `CD-WP0` 前置共享资产收口

同一部 Guides 手册按语种只维护唯一 1 份 `Variables.json`、产品名规则（英文）与按需创建的公共 `fragments/`，统一提升至 `config/guides/{en,zh-CN}/`；**仓库不设长期入库的图片目录**（写作期 `assets/` 仅作本地临时暂存，提 PR 后由 Bot 自动上云并剥离）：

```text
zdoc (master)
├── .vscode/settings.json                   # 预置 VS Code / Cursor 原生 Cmd+V 贴图至临时 assets/ 目录（不入 .gitignore）
├── config/guides/                          # 新增（CD-WP0 收口）：Guides 手册级唯一共享资产
│   ├── en/
│   │   ├── Variables.json                  # 英文 Guides 唯一变量表（shared-docs 与 cloud-docs 共用）
│   │   ├── product-names.yaml              # 英文 Guides 唯一产品名检查规则与 allowlist
│   │   └── fragments/                      # 英文 Guides 跨来源公共复用片段（按需创建，由 @zilliz/mdtomd 展开）
│   └── zh-CN/
│       ├── Variables.json                  # 中文 Guides 唯一变量表（共源 / Cloud-only / zh_only 共用）
│       └── fragments/                      # 中文 Guides 公共复用片段（按需创建；暂无 product-names.yaml，沿用 config/translation/zh-CN-common.json）
├── shared-docs/guides/                     # 已有（Phase 1）：Milvus 上游共源专属配置留守于此（pages/、source.yaml、links.yaml、presentation/cloud-sdk-tabs.yaml）
├── cloud-docs/guides/                      # 新增（Phase 2）：Cloud-only 英文源稿（纯文本，零二进制图片入库）
│   └── pages/<page-id>/
│       ├── page.yaml                       # 页面编译属性（对齐 shared-docs 方言：publish、metadata、legacy_feishu）
│       └── source.md                       # pre-md2md 英文源稿（图片均为 S3 不可变 HTTPS URL；支持变量、片段、<UI>、<include>/<exclude>、过渡期 <NextChannel>）
└── localized-docs/zh-CN/guides/            # 复用并扩展：全部中文 Guides 页面（纯文本，零二进制图片入库）
    └── pages/<page-id>/
        ├── page.yaml                       # 翻译页绑定 en_source，zh_only 只需版本与模式（提案见 §2.2）
        ├── source.md                       # pre-md2md 中文源稿（zh_only 同样直接存于此，换图由 PR Bot 自动上传阿里云 OSS）
        └── .baseline.json                  # 增量页由首译 PR 创建，zh_only 禁止存在
```

```text
packages/docs-tooling/src/
├── cloud-docs/
│   ├── core/                               # page.yaml 校验、projectCurrentNext 轻量双路投影、zdoc 站内路由/锚点索引与图床 URL 校验、迁前迁后 diff
│   ├── adapters/                           # 调 @zilliz/mdtomd、shared-docs/core/site、shared-docs/core/merge、统一 image-upload（复用 sharedImageUploader + 阿里云 OSS）
│   └── commands/                           # check / build / import-feishu / image-upload
├── localized-docs/                         # 扩展：读取 config/guides/zh-CN/、publish/BYOC 过滤、adapters/en-reader 兼容 cloud-pages/、mode: zh_only、bilingual_sync
└── lark/                                   # 过渡期：sharedPageRouting 识别 git:cloud-docs（按 page_url 绑定、防双源重名、page.yaml publish 接管表格 targets）、WP14 守卫扩展
```

**`CD-WP0` 前置迁移与历史凭据兼容规则**：
- **明确搬迁边界**：仅把共用资产 `shared-docs/guides/{Variables.json,product-names.yaml}` 迁入 `config/guides/en/`、把 `localized-docs/zh-CN/guides/Variables.json` 迁入 `config/guides/zh-CN/`（`fragments/` 为按需创建的空位目录）；**上游共源专属的 `source.yaml`、`links.yaml`、`presentation/cloud-sdk-tabs.yaml` 留守 `shared-docs/guides/`**；SDK Reference 的 `shared-docs/{node,rust}/Variables.json` 属不同手册，维持独立。
- 更新 `shared-docs`（`update-inputs.ts`、`promotion.ts`、`batch-collection-contract.ts`、`sharedPageRenderIdentity.js`）与 `localized-docs`（`fs-reader.ts`、`fetch-build.ts`、`routing.ts`、`receipt.ts`）读取新路径。
- **向下兼容**：恢复、校验器与 `scripts/docs-workflow/guides-shared-regeneration.js` 读取旧 `dev` 历史 receipt 中的 `inputs.zdoc.files` 清单时，允许旧路径映射到 `config/guides/{en,zh-CN}/...`（避免历史保留产物回放失效）；新生成的 receipt 一律记录规范路径 `config/guides/{en,zh-CN}/...`。

---

## 2. 数据契约

### 2.1 `cloud-docs/guides/pages/<page-id>/page.yaml`

完全对齐 `shared-docs/core/config.ts` 既有方言（`page_id` 即目录名、页面标题取自 `source.md` H1，不重复手填 `slug`/`title`；`metadata.beta` 沿用现有字符串枚举；禁止写入 `feishu_record_id`）。**`page.yaml` 的 `publish` 正式上线后接管飞书多维表格的 `targets` 列**（过渡期不再遵循表格里的 `targets`，飞书表格仅保留侧边栏目录结构与整页 `current / next` 通道；Phase 3 起整页通道统一归 `toc/`）：

```yaml
schema_version: 1
publish:
  - manual: guides                          # 对应产品过滤目标 zilliz.saas
    path: tutorials/management/access-control/privilege-reference/platform-privileges
  - manual: guides-byoc                     # 对应产品过滤目标 zilliz.paas（仅双手册页填写）
    path: tutorials/management/access-control/privilege-reference/platform-privileges
metadata:
  beta: "FALSE"                             # 可选：沿用 zdoc 既有 beta 标签枚举（无标签省略或填 "FALSE"）
legacy_feishu:                              # 仅存量迁移页保留，Phase 3 彻底退役后清理
  doc_token: "doxcnXXXXXXXX"
  migrated_from_dev_sha: "084d70306..."
```

- **`publish[].path` 变更保护**：`packages/docs-tooling/src/translation/targets.ts` 将日文 `ja-JP` 译文绑定到 `content/en/{guides,byoc}/<path>.md` 的相对路径。修改既有页面的 `publish[].path` 虽然不改变扁平 URL（`/docs/<page-id>`），仍会导致日文映射错位与整篇重译，因此 `cloud-docs-validate` 在 PR 检测到已有页面的 `publish[].path` 变更时须输出强告警并要求专项确认（同步核对日文路径）。
- **`custom_edit_url`**：参照 `localized-docs/adapters/handoff/fetch-build.ts` 模式，英文 `cloud-docs` 产物 front matter 的 `custom_edit_url` 统一指向 `https://github.com/zilliztech/zdoc/edit/master/cloud-docs/guides/pages/<page-id>/source.md`。

### 2.2 `localized-docs/zh-CN/guides/pages/<page-id>/page.yaml` 扩展（补齐 Phase 3 单一真相源）

> **中文页默认值提案，待上线。** Phase 2 曾计划在导出 Git 导航前批量补齐 `publish`。本次保留迁移基线中的 367 份中文 `page.yaml` 和 641 条输出路径，英文页配置规则不变。

1. **可选的 `publish` 与 `metadata.beta`**。显式 `publish` 指定完整的中文输出手册与编译路径，适用于自定义路径或发布到 `guides-byoc`。`metadata.beta` 控制 beta 标签。
2. **`mode` 新增 `zh_only`**：枚举扩展为 `incremental | manual | paused | zh_only`。
3. **`en_source` 扩展支持 `cloud_page` 与 `guides-byoc`**：当 `mode !== 'zh_only'` 时必填，`shared_page` 与 `cloud_page` 二选一互斥；`en_source.manual` 默认为 `'guides'`（可省略，兼容已有显式填写 `manual: guides`），同时放开允许 `'guides-byoc'` 以支持仅发往 BYOC 的英文页面；`mode === 'zh_only'` 时**禁止填写 `en_source`**。
4. **新增可选布尔 `bilingual_sync`**：默认省略即 `false`（中英文各自独立发版），仅双语卡点同发页显式写 `bilingual_sync: true`。代码层继续向后兼容读取既有 `sync_policy: independent | bilingual_sync`；若两者同时出现且语义冲突，报 `CONFIG_FIELD_INVALID`。

**新建翻译页**。用 `shared_page` 或 `cloud_page` 绑定英文页。省略 `sync_policy` 和 `bilingual_sync` 时按 `independent` 独立发版。`en_source.manual` 只选择英文输入。省略 `publish` 时仅继承英文 `guides` 的路径。英文页没有 `guides` 输出时须显式配置中文 `publish`，并用 `en_source.manual` 选取有效的英文手册。

```yaml
schema_version: 1
mode: incremental
en_source:
  cloud_page: schema-best-practices
```

**新建中国站原创页**。同目录提交 `source.md`。省略 `publish` 时，默认生成 `content/zh-CN/guides/tutorials/<page-id>.md`。在 `toc/zh-CN/guides/` 按页面 ID 安排导航，目录层级与编译路径无关。

```yaml
schema_version: 1
mode: zh_only
```

**显式指定双手册输出**。以下示例取自 `prometheus-monitoring`，省略了默认值。

```yaml
schema_version: 1
mode: incremental
en_source:
  cloud_page: prometheus-monitoring
publish:
  - manual: guides
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
  - manual: guides-byoc
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
```

**存量兼容和路径变更**

- `packages/docs-tooling/src/localized-docs/core/legacy-publish.ts` 记录了 124 篇原本就双发的共享译页。名单内的页面在 `en_source.shared_page` 与页面 ID 相同、且未写 `publish` 时，默认仍发往两本手册。`multi-tenancy` 继续使用 `tutorials/product-architecture/best-practices/multi-tenancy`。新双发页需显式列出两个目标。
- 移除 `publish` 后，工具按当前默认规则重新计算输出。已发布页面继续用原 `page_url` 查找凭据。复用缓存前还要核对手册和实际文件路径。目标变化时，发布流程会清理被替换的旧文件。
- Git 导航中的 `targets` 只能收窄发布范围。切回飞书时，快照记录解析后的中文发布目标，即使表格仍勾选两本手册，新单发页也只输出一本。对于缺少英文 Git 配置文件的旧式独立飞书快照，未指定 `publish` 的译页沿用原记录路径。Git 读取失败会报错。

**各模式的行为**

| `mode` | `en_source` 约束 | 英文输入来源（`adapters/en-reader.ts`） | `.baseline.json` | 08:00 翻译调度 |
|---|---|---|---|---|
| `incremental` | 必填，`shared_page` 与 `cloud_page` 二选一 | 按 `en_source.manual` 读 `shared-pages/` 或 `cloud-pages/` 凭据的 `outputs[<manual>]` | 首译 PR 生成，之后必需 | 无正文和基线时起草首译 PR，之后按段增量起草 PR |
| `manual` | 必填：`shared_page` 或 `cloud_page` 二选一 | 同上 | 必需 | 跳过自动改稿；按 `notify_on_en_change` 提醒英文变动 |
| `paused` | 必填，保留原英文绑定，填写 `pause_reason` | 同上 | 已有正文时必需，首译前可与正文一同省略 | 暂停自动翻译，恢复后继续 |
| `zh_only` | **禁止存在** | 无 | **禁止存在** | 自动跳过；人工 PR 维护 + `localized-docs-validate` 校验 |

> **Phase 2 实现记录**。`packages/docs-tooling/src/localized-docs/adapters/en-reader.ts` 最初只支持 `shared-receipt`。加入 `cloud-receipt` 后，工具也能从 `generated/en/manifests/cloud-pages/guides/<cloud_page>.json` 读取 `en_source.manual` 对应的英文输出。

### 2.3 发布凭据（`dev:generated/en/manifests/cloud-pages/guides/<page-id>.json`）

与 `shared-pages/` 对称，供发布保护、缓存失效判定、无产物恢复与中文 `adapters/en-reader.ts` 消费：

```json
{
  "schema_version": 1,
  "page_id": "platform-privileges",
  "master_sha": "abc123...",
  "dev_commit": "def456...",
  "channel": null,
  "source_sha256": "45ef...7890",
  "shared_config_sha256": "1122...3344",
  "outputs": [
    {
      "manual": "guides",
      "path": "content/en/guides/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "sha256": "aa11...bb22",
      "channels": { "current_sha256": "cc33...dd44", "next_sha256": "ee55...ff66" }
    },
    {
      "manual": "guides-byoc",
      "path": "content/en/byoc/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "sha256": "7788...9900",
      "channels": { "current_sha256": "1234...5678", "next_sha256": "9abc...def0" }
    }
  ],
  "legacy_feishu_doc_token": "doxcnXXXXXXXX"
}
```

---

## 3. 双手册产品过滤、双通道投影编译与站内校验链

### 3.1 复用既有产品过滤与壳子校验（零新造标签）

通用产品名与链接差异优先使用 `config/guides/<site>/Variables.json`（`{{var.*}}`）；段落级 SaaS/BYOC 差异**直接复用 `packages/docs-tooling/src/shared-docs/core/transforms/filter.ts` 已实现的产品过滤语法**（`guides` → `zilliz.saas`，`guides-byoc` → `zilliz.paas`），并同步接入中文 `localized-docs/core/assemble.ts`（取代旧机械后缀改写）：

- 仅支持 `zdoc` 既有的独立行标签 `<include target="saas|paas">` 与 `<exclude target="saas|paas">`；代码块内行级差异同步复用既有 `codeVariantFilter.js`（`# include-next-line saas|paas`）。
- `cloud-docs` 与 `localized-docs` 均将 `source.md` 全部行标记为 Cloud-authored（非上游 `source` 行），使 `filterContent` 直接生效，未闭合/错配标签继续复用错误码 `TRANSFORM_CONTENT_MARKUP`。
- `cloud-docs` 的 `source.md` 复用 `localized-docs/core/assemble.ts` 的 `validateSourceShell` 最小壳子规则（仅允许可选作者 front matter `title` / `description` / `keywords`，禁止机器导航键与手写 `import`，组件导入复用 `shared-docs/core/site/components.ts` 自动注入）。
- **Phase 2 过渡期待发差异**：直接沿用既有的 `<NextChannel action="include|exclude">` 及代码块通道指令（复用 `validateChannelTags` 校验），但编译期须先拆双通道再跑 `site`/`links`（见 §3.2），避免单路重复标题锚点冲突。

### 3.2 双通道投影编译顺序（解决标题锚点去重并无缝衔接 Phase 4）

> **为什么 Phase 2 就必须先拆双通道再合并？** 核对 `shared-docs/core/site/index.ts` 可知，站点适配用单篇共享的 `used = new Set<string>()` 生成标题锚点；若在未拆通道的单路文本上保留 `<NextChannel>` 运行 `site`/`links`，新旧两段同名标题（如 `## Prerequisites`）会把第二处错误改名为 `{#prerequisites-1}` 并导致锚点校验误报。

因此，从 Phase 2 `CD-WP1` 起即采用与 Phase 4 完全同构的双路编译流水线：

1. **前置校验**：校验 `page.yaml`、`validateSourceShell` 与 `validateChannelTags`。
2. **轻量双路投影（`projectCurrentNext`）**：将 `source.md` 中的 `<NextChannel>` 与 `# current/next-channel-*` 代码指令投影为纯净的 `current_raw.md` 与 `next_raw.md`（**到 Phase 4 时仅需将此一步替换为 `features/project.ts`，下游全链路零重构**）。
3. **分手册 × 分通道独立编译**：对 `page.yaml` `publish` 中的每个目标手册（`guides` → `zilliz.saas`、`guides-byoc` → `zilliz.paas`）及每个通道（`current` / `next`）：
   - 执行 `filter.ts` + `codeVariantFilter.js`；
   - 调用 `@zilliz/mdtomd` 展开 `config/guides/en/` 的变量与片段；
   - 执行 `shared-docs/core/site` 站点适配、`product-names` 产品名检查，以及 **`zdoc` 站内路由/锚点与图床 URL 合规校验**（见 §3.3）。
4. **两版合并与凭据输出**：对每个目标手册调用既有 `shared-docs/core/merge` 对齐 `current` 与 `next` 产出标准 `<NextChannel>` MDX（注入 `custom_edit_url`），计算 `current_sha256` / `next_sha256` 并写出 `cloud-pages/<page-id>.json`。

### 3.3 `zdoc` 站内互链与零图片入库机制（PR Bot 自动上云剥离 + CI 硬门禁）

核对 `shared-docs` 源码可知：`links/map.ts` 只接受 `milvus-docs` 风格的 `.md` 链接（会将 Cloud 现网无后缀相对链接 `./cluster-privileges` 报 `LINK_UNKNOWN_FORM`、将 `/docs/...` 报 `LINK_ROOT_PATH`），且 `adapters/links-input.ts` 只读取外部 `milvus-docs` Git commit。同时，为避免高频 UI 截图（含后续 Agent 自动批量截图）导致 `zdoc` 仓库持续膨胀，**Phase 2 采用“零图片入库 + PR Bot 按需自动上云剥离（方案 B2）”架构**：

- **站内互链/锚点校验**：复用 `shared-docs/core/links/{references.ts,anchors.ts}`，新建 `zdoc` 站内路由校验器支持无后缀相对路径（`./cluster-privileges`）、`/docs/...` 与 `#anchor` 实测校验。
- **写作期零摩擦贴图**：仓库 `.vscode/settings.json` 预置原生 `markdown.copyFiles.destination`，TW 在 VS Code / Cursor 里直接 **`Cmd+V` 贴图至临时 `assets/` 目录**（不加入 `.gitignore`，否则无法随 PR 推送；支持单图或多图并正常本地预览），照常提至 `zilliztech/zdoc` 同仓分支 PR。
- **PR Bot 自动上云与单 commit 剥离（`.github/workflows/cloud-docs-image-offload.yml`，受信任执行隔离）**：
  1. **精准触发与安全隔离（防 PR 密钥投毒）**：采用两阶段隔离（`pull_request` 无 Secrets 阶段仅提取变更本地图片与元数据打包为只读 artifact → `workflow_run` 在受信任的 `master` 默认分支上下文运行 `master` 工具链执行上传与写回），绝不在持有图床 Secrets 与写仓 Token 的 job 中执行 PR 分支代码或 `pnpm install`；**纯文字审校修改在首阶段 0 秒跳过、永不触发写回、永不改写历史**。
  2. **按站点分流上传（复用统一 `docs-tooling image upload` 模块）**：
     - 英文 `cloud-docs/`（及 `config/guides/en/fragments/`）引用的本地图片 → 调用既有 `sharedImageUploader.js` 条件上传至 AWS S3 **`IMAGE_BED_URL/shared/<sha256>.<ext>`**（SHA-256 去重与回读校验，不可覆盖）；
     - 中文 `localized-docs/`（及 `config/guides/zh-CN/fragments/`）新增/替换的本地 UI 截图 → 条件上传至阿里云 OSS **`ZH_CN_IMAGE_BED_URL/shared/<sha256>.<ext>`**（复用 `OSS_ACCESS_KEY_*` 与 `packages/docs-tooling/providers/aliyun-oss-validator.mjs` 契约）；
     - 同步暴露 `pnpm docs-tooling image upload <files...> --site <en|zh-CN> [--json]` 供后续自动截图 Agent Skill 复用。
  3. **改写、删图与 `--force-with-lease` 单 commit 重写**：
     - 将 PR 中所有 `source.md` 引用的本地图片（Markdown `![]()` 与 HTML `<img>`）原地替换为返回的不可变 HTTPS 绝对 URL，并将 PR 中的本地图片文件全部 `git rm`（若存在未被引用的孤立图片文件则显式报错提示清理）；
     - 基于 `merge-base` 将 PR 分支整理为 **1 个不含任何二进制图片的干净 commit**，使用**必配的专用 Bot App / PAT Token**（`CLOUD_DOCS_IMAGE_BOT_TOKEN`，确保原生触发 `pull_request: synchronize` 并让 `Site validation gate`、`cloud-docs-validate`、`localized-docs-validate` 同步重跑覆盖旧检查）执行原子 **`git push --force-with-lease="refs/heads/<branch>:<expected_sha>"`** 推回 PR 分支（遇作者并发推送自动安全中止，绝不覆盖新提交）；
     - 若 PR 来自个人 Fork 仓库（安全策略下无 Secrets 与写回权限），不强行执行，由门禁直接报错并指引切换至同仓分支或预贴图床 URL（`CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED`）。
  4. **PR 自动评论反馈**：重写完成后自动在 PR 评论区贴出本次上云的图片预览清单，并附复制即用的同步提示（`git pull --rebase`）及多 commit 已被整理为单 commit 的提示。
- **合并硬门禁（`cloud-docs-validate` & `localized-docs-validate`）**：
  - 严禁 PR 最终文件树包含任何图片二进制文件，且严禁 `source.md` 残留本地相对图片路径（`CLOUD_LOCAL_IMAGE_FORBIDDEN`）；
  - 校验 `source.md` 中所有图片 URL 均属于受信任图床白名单域名（英文 S3 / 中文 OSS，`CLOUD_UNTRUSTED_IMAGE_URL`）；
  - 对 PR 新增或修改的图片 URL 执行轻量 `HEAD` 检查，确认 `200 OK` 且 `Content-Type` 为图片（`CLOUD_IMAGE_UNREACHABLE`）。
  - **架构副收益**：图片在 PR 合入前即全部转为不可变 HTTPS URL，**Phase 2 编译期与 Phase 3 纯 Git 增量发布不再需要扫描本地图片或执行图床上传**。

---

## 4. 存量导出 CLI、双图床策略与过渡期混源路由

### 4.1 飞书存量导出 CLI（`cloud-docs import-feishu`）

直接读取 `origin/dev` 已认证快照（`guides-uat-last-success.json`）与现网 `content/en/{guides,byoc}/` MDX：
1. **剥壳还原**：剥离发布态导航 front matter（并剥离末尾 ` | Cloud` / ` | BYOC` 站点后缀防二次拼接）与自动组件 `import`，输出纯净 `source.md` 与对齐 `shared-docs` 方言的 `page.yaml`（记录 `publish` 与原 `doc_token`）；现网由 `larkDocWriter.js` 按 H2 自动拆分的 `faqs` 容器记录在 Phase 2 须**整组原子导出与切流**（一次拆为全部独立 `page-id` 子页，同时将飞书表格原 `faqs` 转为 `Placement Type = section` 并在其下挂接对应独立 `canonical` 记录）。
2. **SaaS / BYOC 自动比对**：逐段比对双目标页面的现网 MDX；仅产品名/变量不同的自动归一化为 `{{var.*}}`，存在实质段落差异的自动包裹 `<include target="saas">` / `<include target="paas">` 候选并在导入报告标红交人工复核，禁止静默以 SaaS 覆盖 BYOC。
3. **飞书互链自动改写**：依据快照 `doc_token → slug` 映射表，批量将正文残留的 `feishu.cn` 链接改写为规范站内链接；无法解析的链接显式阻塞（`IMPORT_UNRESOLVED_FEISHU_LINK`），不生成断链。
4. **存量 `<NextChannel>` 原样保留**：Phase 2 迁入期原样保留既有 `<NextChannel>` 并经双通道投影校验，确保迁前迁后 0 漂移且不强行绑定 Phase 4 改造。
5. **存量图片零搬迁 + 新增图片零入库**：
   - **历史存量图**：英文与中文现网稳定图床 URL 保持原样并记录校验清单，不做批量重搬。
   - **新增/替换图**：统一走 §3.3 的 PR Bot 自动上云剥离机制（英文传 AWS S3 `shared/<sha256>.<ext>`，中文换 UI 图传阿里云 OSS `shared/<sha256>.<ext>`），合入 `master` 时源码中仅保留不可变 HTTPS URL，仓库 0 图片残留。
6. **零回归 Diff 门禁**：每个迁移 PR 自动比对 `cloud-docs build` 产出与 `origin/dev` 现网 MDX（正文文本、标题锚点集合、`<NextChannel>` 边界、SaaS/BYOC 双输出、图片 URL），确认 0 意外漂移才允许合入。

### 4.2 过渡期混源路由（按 `page_url` 绑定、防双源重名）与 WP14 守卫

在 Phase 3 退役飞书多维表格之前：
- 扩展 `packages/docs-tooling/src/lark/sharedPageRouting.js` 识别指向 `master/cloud-docs/guides/pages/<page-id>` 的 `Docs` URL 为 `kind: 'cloud-page'`；同时对 `cloud-docs` 采用与中文 `localizedPageRouting.js` 一致的 **`page_url` 身份绑定**（不再绑定易漂移的飞书 `record_id`），且**已切流页面以 `page.yaml` 的 `publish` 接管飞书表格的 `targets` 列**（表格仅保留目录结构与 `current / next` 通道）；
- 若某 `page_url` / `slug` 同时命中 Git `cloud-docs` 与未切流的飞书记录，路由层 fail-closed 阻断（`CLOUD_FEISHU_DUPLICATE`），杜绝静默双源并存；
- `generated/en/manifests/cloud-pages/guides/active.json` 保留原 `feishu_doc_token` 与锚点映射，确保尚未迁移的飞书页指向已迁移页不断链；
- 将 WP14 飞书所有权守卫同步扩展覆盖 `cloud-page`，拦截切换后飞书旧稿误改或误删。

---

## 5. 异常矩阵与错误码

| 错误码 | 触发环节 | 说明与处理方式 |
|---|---|---|
| `SOURCE_SHELL_FORBIDDEN` | PR 校验 / 构建 | 复用既有错误码：`source.md` 包含机器导航 front matter 或手写 `import` |
| `TRANSFORM_CONTENT_MARKUP` | PR 校验 / 构建 | 复用既有错误码：`<include>` / `<exclude>` 标签未闭合、错配或目标写法不合法 |
| `CHANNEL_TAG_INVALID` | PR 校验 / 构建 | 复用既有通道标签校验：过渡期 `<NextChannel>` 未闭合、属性非法或非法嵌套 |
| `CLOUD_LOCAL_IMAGE_FORBIDDEN` | PR 校验 / 构建 | PR 文件树残留图片二进制文件，或 `source.md` 残留未上云的本地相对图片路径（等待 Bot 剥离完成或切同仓分支重提） |
| `CLOUD_UNTRUSTED_IMAGE_URL` | PR 校验 / 构建 | `source.md` 中的图片链接不属于官方 S3/OSS 图床白名单域名或非 HTTPS |
| `CLOUD_IMAGE_UNREACHABLE` | PR 校验 | PR 新增或改动的图片 URL `HEAD` 校验未返回 `200 OK` 或 `Content-Type` 非图片 |
| `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED` | PR Bot / 校验 | 来自个人 Fork 仓库的 PR 携带本地图片无法获取 Secrets 回写，需改用 `zilliztech/zdoc` 同仓分支提 PR 或先贴图床 URL |
| `LOCALIZED_PUBLISH_SOURCE_MISSING` | 中文校验、TOC 或发布 | 译页省略 `publish`，英文配置无法提供唯一有效的 `guides` 路径。核对 `en_source` 和英文发布配置。英文仅发 BYOC 时，指定 `en_source.manual: guides-byoc` 并显式声明中文 `publish`。 |
| `ZH_ONLY_PAGE_HAS_BASELINE` | 中文 PR 校验 | `mode: zh_only` 的中文原生页非法存在 `.baseline.json` |
| `CONFIG_FIELD_INVALID` | EN / ZH PR 校验 | 复用既有错误码：`mode: zh_only` 非法填写 `en_source`、`en_source` 同时填 `shared_page` 与 `cloud_page`，或 `bilingual_sync` 与旧 `sync_policy` 语义冲突 |
| `CLOUD_FEISHU_DUPLICATE` | Fetch 混源路由 | 同 `page_url` / `slug` 同时存在 Git `cloud-docs` 与飞书源记录，fail-closed 阻断 |
| `IMPORT_UNRESOLVED_FEISHU_LINK` | 存量导出 CLI | 飞书正文存在无法映射到已知 `slug` 的内部 `feishu.cn` 链接，需人工指定目标后重跑 |
| `PUBLISH_IMAGE_UPLOAD_FAILED` | PR Bot 上传 | 英文 S3 或中文 OSS 新增图片条件上传 / SHA-256 回读校验失败，中止改写并保留作者原 PR 状态以便重试 |
| `SHARED_CONFIG_LEGACY_DRIFT` | `CD-WP0` 校验 | 历史路径与 `config/guides/` 出现重复定义导致冲突，仅允许保留 `config/guides/` 唯一源 |

---

## 6. 试点通过条件明细

| 试点场景 | 通过条件 |
|---|---|
| **1. `CD-WP0` 手册共享资产收口** | `config/guides/{en,zh-CN}/` 上线后，既有共源英文与中文页在只读 Fetch 中 0 漂移，旧 `dev` 历史凭据与 `guides-shared-regeneration.js` 可正常回放恢复 |
| **2. 普通双手册页与含 `<NextChannel>` 同名标题页迁入** | 迁前/迁后 SaaS 与 BYOC 正文、标题锚点（双通道各自无 `{#...-1}` 误重名）、`custom_edit_url`、图片 URL 0 意外漂移 |
| **3. 存在实质 SaaS/BYOC 差异与无后缀相对链接页面** | 导入 CLI 自动识别差异并生成 `<include target="saas\|paas">` 候选；`zdoc` 站内互链校验器正确放行规范相对链接与 `/docs/...` 并精准拦截断链 |
| **4. 飞书互链改写与 `faqs` 拆页导出** | 已知 `doc_token` 自动改写为规范站内链接；不可解析链接报 `IMPORT_UNRESOLVED_FEISHU_LINK`；`faqs` 拆为独立 `page-id` 页面零漂移 |
| **5. 中文 `en_source.cloud_page`、BYOC 输出与增量翻译** | 英文 Cloud-only 页面写入 `dev` 后，`adapters/en-reader.ts` 按 `manual` 正确读取 `cloud-pages/` 凭据，08:00 调度按段生成滚动 PR；中文支持 `publish` 与 `content/zh-CN/byoc/` 输出，旧 `sync_policy` 兼容无回归 |
| **6. 中文 `mode: zh_only` 原生页与 PR Bot 零图片入库闭环** | 原生中文页（如 `aliyun-marketplace`）无 `en_source`/`.baseline.json` 通过校验且 08:00 调度自动跳过；EN（S3）与 ZH（阿里云 OSS）带本地图 PR 经 `cloud-docs-image-offload` 自动上传、改写绝对 URL、删图并 `--force-with-lease` 重写为单 commit，随后自动触发校验变绿；纯文字修改 PR 不触发 Bot；`CLOUD_LOCAL_IMAGE_FORBIDDEN` / `CLOUD_UNTRUSTED_IMAGE_URL` 拦截生效 |
| **7. 真实保留产物隔离回放、双源冲突拦截与 WP14 守卫** | 隔离 bare remote 回放覆盖冷热缓存、`page_url` 混源路由、`CLOUD_FEISHU_DUPLICATE` 阻断、旧飞书互链解析、切流回退与飞书侧误改拦截全绿 |
| **8. 中文页默认值与历史兼容（待上线）** | 对照迁移基线验证冷启动、带旧快照启动及飞书回退。124 篇历史双发页保留 248 个输出，新页默认只发 SaaS。撤销自定义路径或只改英文 `page.yaml` 路径时，相应中文页更新，未变化的页面继续复用。 |

在 `zdoc` 中运行 `pnpm test:replay:pure-git-publish` 和 `pnpm test:replay:localized-pages` 检查发布流程。全量路径和侧栏还需用真实保留的中文 Fetch 检查点在隔离仓库中核对。

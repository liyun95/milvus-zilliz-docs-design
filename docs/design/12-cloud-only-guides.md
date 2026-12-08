# 12 Cloud-only 文档源码、共享资产收口与全量迁移

本篇定义 Phase 2 的技术实现与验收契约：手册级共享资产收口（`config/guides/{en,zh-CN}/`）、Cloud-only 英文源码目录（`cloud-docs/guides/`）、SaaS/BYOC 双手册产品过滤（复用 `zdoc` 既有 `<include>/<exclude>`）、中文 `localized-docs` 扩展（`en_source.cloud_page`、`mode: zh_only`、可选 `bilingual_sync` 与阿里云 OSS 图片上传），以及飞书存量页自动化导出、零回归比对、按 `page_url` 绑定的过渡期混源路由与 WP14 守卫规则。

对应产品需求见 [Phase 2 产品需求：Cloud-only Guides 上 Git](../prd/cloud-only-guides.md)；后续目录上 Git 见 [13 Git 目录（`toc/`）、飞书退役与纯 Git 发布](./13-git-toc-and-pure-git-fetch.md)，按特性发布升级见 [14 按特性发布](./14-feature-based-release.md)。

**参与方**：zdoc `cloud-docs` 编译与导入工具、zdoc `shared-docs` 与 `localized-docs`（前置路径收口与扩展）、zdoc Fetch 混源路由（过渡期）。

**状态**：核心架构已对齐（2026-12-08）。

---

## 1. 生产准入、仓库布局与前置收口

### 1.1 生产准入硬约束

1. **分支与所有权**：`assets/guides/`、`config/guides/` 与 `cloud-docs/` 均位于 `zdoc` `master`（不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内；`config/` 下仅 `config/generated` 归 `dev`）。所有发布态 MDX 与凭据由发布流水线原子写入 `dev`，禁止人工手改 `dev`。
2. **`CODEOWNERS` 与分支保护**：`assets/guides/**`、`config/guides/**` 与 `cloud-docs/guides/**` 统一由文档团队 `@zilliztech/techcomms` 审校批准；`master` 分支保护必过检查新增 `cloud-docs-validate`（与 `shared-docs-validate`、`localized-docs-validate` 并列）。所有新增路径同步登记至 `scripts/docs-workflow/test-matrix.json`，PR 须通过 `pnpm test:for-change` 返回的全部测试集合。
3. **核心纯度**：`packages/docs-tooling/src/cloud-docs/core/` 不依赖 `lark/`、网络或宿主文件系统；飞书路由与对象存储上传只经过 `adapters/`，确保 Phase 3 删掉 `lark/` 时零牵连。

### 1.2 `master` 目录结构与 `CD-WP0` 前置共享资产收口

同一部 Guides 手册按语种只维护唯一 1 份 `Variables.json`、产品名规则（英文）与按需创建的公共 `fragments/`，统一提升至 `config/guides/{en,zh-CN}/`：

```text
zdoc (master)
├── assets/guides/                          # 新增（Phase 2）：Guides 统一源码图库（英文/中文/共用图放一处）
│   ├── common/                             # 跨页共用架构图/流程图（中英共用一份，编译时各自上传对应图床）
│   └── <page-id>/                          # 按页归档图片（如 billing.png；中文 UI 截图按文件名加 .zh-CN 后缀）
├── config/guides/                          # 新增（CD-WP0 收口）：Guides 手册级唯一共享资产
│   ├── en/
│   │   ├── Variables.json                  # 英文 Guides 唯一变量表（shared-docs 与 cloud-docs 共用）
│   │   ├── product-names.yaml              # 英文 Guides 唯一产品名检查规则与 allowlist
│   │   └── fragments/                      # 英文 Guides 跨来源公共复用片段（按需创建，由 @zilliz/mdtomd 展开）
│   └── zh-CN/
│       ├── Variables.json                  # 中文 Guides 唯一变量表（共源 / Cloud-only / zh_only 共用）
│       └── fragments/                      # 中文 Guides 公共复用片段（按需创建；暂无 product-names.yaml，沿用 config/translation/zh-CN-common.json）
├── shared-docs/guides/                     # 已有（Phase 1）：Milvus 共源英文配方（pages/、source.yaml、links.yaml）
├── cloud-docs/guides/                      # 新增（Phase 2）：Cloud-only 英文源稿（不自建 Variables.json 或 assets/）
│   └── pages/<page-id>/
│       ├── page.yaml                       # 页面编译属性（对齐 shared-docs 方言：publish、metadata、legacy_feishu）
│       └── source.md                       # pre-md2md 英文源稿（支持变量、片段、<UI>、<include>/<exclude>、过渡期沿用 <NextChannel>）
└── localized-docs/zh-CN/guides/            # 复用并扩展：全部中文 Guides 页面（不自建 Variables.json 或 assets/）
    └── pages/<page-id>/
        ├── page.yaml                       # mode: incremental | manual | paused | zh_only；en_source 支持 shared_page | cloud_page；可选 bilingual_sync
        ├── source.md                       # pre-md2md 中文源稿
        └── .baseline.json                  # 有 en_source 时必需；mode: zh_only 时禁止存在
```

```text
packages/docs-tooling/src/
├── cloud-docs/
│   ├── core/                               # page.yaml 校验、复用 filter.ts 与 validateSourceShell/validateChannelTags、链接/锚点、迁前迁后 diff
│   ├── adapters/                           # 调 @zilliz/mdtomd、shared-docs/core/site、沿用 sharedImageUploader
│   └── commands/                           # check / build / import-feishu
├── localized-docs/                         # 扩展：读取 config/guides/zh-CN/、adapters/en-reader 兼容 cloud-pages/、mode: zh_only、bilingual_sync、OSS 上传适配器
└── lark/                                   # 过渡期：sharedPageRouting 识别 git:cloud-docs（升级按 page_url 绑定）、WP14 守卫扩展
```

**`CD-WP0` 前置迁移与历史凭据兼容规则**：
- 将既有 `shared-docs/guides/{Variables.json,product-names.yaml}` 迁入 `config/guides/en/`，将 `localized-docs/zh-CN/guides/Variables.json` 迁入 `config/guides/zh-CN/`（`config/guides/{en,zh-CN}/fragments/` 均为按需创建的空位目录，现网 `localized-docs/zh-CN/guides/` 并无存量 `fragments/`；SDK Reference 的 `shared-docs/{node,rust}/Variables.json` 属不同手册，维持独立）。
- 更新 `shared-docs`（`update-inputs.ts`、`promotion.ts`、`batch-collection-contract.ts`、`sharedPageRenderIdentity.js`）与 `localized-docs`（`fs-reader.ts`、`fetch-build.ts`、`routing.ts`、`receipt.ts`）读取新路径。
- **向下兼容**：恢复与校验器读取旧 `dev` 历史 receipt 时，允许旧路径映射到 `config/guides/{en,zh-CN}/...`（避免历史保留产物回放失效）；新生成的 receipt 一律记录规范路径 `config/guides/{en,zh-CN}/...`。

---

## 2. 数据契约

### 2.1 `cloud-docs/guides/pages/<page-id>/page.yaml`

完全对齐 `shared-docs/core/config.ts` 既有方言（`page_id` 即目录名、页面标题取自 `source.md` H1，不重复手填 `slug`/`title`；`metadata.beta` 沿用现有字符串枚举；禁止写入 `feishu_record_id`）。**`page.yaml` 只负责页面编译属性，不写侧边栏顺序，也不写整页级 `channel`/`feature`/`retired_by`**（整页可见性在过渡期归飞书表格，在 Phase 3 起统一归 `toc/`）：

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

### 2.2 `localized-docs/zh-CN/guides/pages/<page-id>/page.yaml` 扩展

保留 `schema_version: 1` 与既有字段结构，做最小化、零破坏扩展（不改动已有 95 篇 Phase 1 配置文件）：

1. **`mode` 新增 `zh_only`**：枚举由 `incremental | manual | paused` 扩展为 `incremental | manual | paused | zh_only`。
2. **`en_source` 扩展支持 `cloud_page`**：当 `mode !== 'zh_only'` 时必填，二选一指定 `shared_page: <id>` 或 `cloud_page: <id>`（互斥，不得同时填写）；当 `mode === 'zh_only'` 时**禁止填写 `en_source`**。
3. **新增可选布尔 `bilingual_sync`（替代手写 `sync_policy: independent`）**：默认省略即 `false`（中英文各自独立发版），仅双语卡点同发页显式写 `bilingual_sync: true`。代码层继续向后兼容读取已有 95 篇中的 `sync_policy: independent | bilingual_sync`；若同一文件同时填写 `bilingual_sync` 与 `sync_policy` 且语义冲突，报 `CONFIG_FIELD_INVALID`。

三种典型配置示例：

```yaml
# 1) Cloud-only 英译中常规页（默认增量翻译 + 中英文独立发版）
schema_version: 1
mode: incremental
en_source:
  manual: guides
  cloud_page: billing-overview

# 2) 需要中英文同发的页面（显式开启 bilingual_sync）
schema_version: 1
mode: incremental
en_source:
  manual: guides
  cloud_page: new-pricing-plan
bilingual_sync: true

# 3) 15 篇中国站独有原生中文页（无英文源、禁止 .baseline.json）
schema_version: 1
mode: zh_only
```

完整行为矩阵：

| `mode` | `en_source` 约束 | 英文输入来源（`adapters/en-reader.ts`） | `.baseline.json` | 08:00 翻译调度 |
|---|---|---|---|---|
| `incremental` | 必填：`shared_page` 或 `cloud_page` 二选一 | `dev:content/en/guides/...`（分别读 `shared-pages/` 或 `cloud-pages/` 凭据） | 必需 | 扫描英文变化并按段增量起草 PR |
| `manual` | 必填：`shared_page` 或 `cloud_page` 二选一 | 同上 | 必需 | 跳过自动改稿；按 `notify_on_en_change` 提醒英文变动 |
| `paused` | 必填：`shared_page` 或 `cloud_page` 二选一（须填 `pause_reason`） | 同上 | 必需 | 跳过调度直至解除暂停 |
| `zh_only` | **禁止存在** | 无 | **禁止存在** | 自动跳过；人工 PR 维护 + `localized-docs-validate` 校验 |

> **实现要点**：`packages/docs-tooling/src/localized-docs/adapters/en-reader.ts` 当前硬编码调用 `sharedReceiptPath`（`generated/en/manifests/shared-pages/guides/<page>.json`，`provenanceMode: 'shared-receipt'`）；`CD-WP4` 须扩展该适配器新增 `provenanceMode: 'cloud-receipt'`，当 `en_source.cloud_page` 存在时改读 `generated/en/manifests/cloud-pages/guides/<cloud_page>.json`，保持上游消费接口完全同构。

### 2.3 发布凭据（`dev:generated/en/manifests/cloud-pages/guides/<page-id>.json`）

与 `shared-pages/` 对称，供发布保护、缓存失效判定、无产物恢复与中文 `adapters/en-reader.ts` 消费：

```json
{
  "schema_version": 1,
  "page_id": "platform-privileges",
  "master_sha": "abc123...",
  "source_sha256": "45ef...7890",
  "shared_config_sha256": "1122...3344",
  "outputs": {
    "guides": {
      "output_path": "content/en/guides/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "file_sha256": "aa11...bb22",
      "channels": { "current_sha256": "cc33...dd44", "next_sha256": "ee55...ff66" }
    },
    "guides-byoc": {
      "output_path": "content/en/byoc/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "file_sha256": "7788...9900",
      "channels": { "current_sha256": "1234...5678", "next_sha256": "9abc...def0" }
    }
  },
  "legacy_feishu_doc_token": "doxcnXXXXXXXX"
}
```

---

## 3. 双手册产品过滤（复用既有 `<include>/<exclude>`）与编译链

### 3.1 复用既有产品过滤与通道校验（零新造标签）

通用产品名与链接差异优先使用 `config/guides/<site>/Variables.json`（`{{var.*}}`）；段落级 SaaS/BYOC 差异**直接复用 `packages/docs-tooling/src/shared-docs/core/transforms/filter.ts` 已实现的产品过滤语法**（`guides` 对应目标 `zilliz.saas`，`guides-byoc` 对应目标 `zilliz.paas`）：

```mdx
<include target="saas">
Manage billing in the **Billing** tab of the Zilliz Cloud console.
</include>

<include target="paas">
Billing is managed through your cloud provider marketplace subscription.
</include>
```

- 仅支持 `zdoc` 既有的独立行标签 `<include target="saas|paas">` 与 `<exclude target="saas|paas">`；代码块内行级差异同步复用既有 `codeVariantFilter.js`（`# include-next-line saas|paas`）。
- 注意 `filter.ts` 按 `target.split('.').includes(token)` 匹配，BYOC 手册的目标标识是 **`paas`**（而非 `byoc`）。`cloud-docs` 将 `source.md` 全部行标记为 Cloud-authored（非上游 `source` 行），使 `filterContent` 直接生效，未闭合/错配标签继续复用错误码 `TRANSFORM_CONTENT_MARKUP`。
- `cloud-docs` 的 `source.md` 复用 `localized-docs/core/assemble.ts` 的 `validateSourceShell` 最小壳子规则（仅允许可选作者 front matter `title` / `description` / `keywords`，禁止机器导航键与手写 `import`，组件导入复用 `shared-docs/core/site/components.ts` 自动注入）。
- **Phase 2 过渡期待发差异**：直接沿用既有的 `<NextChannel action="include|exclude">`（复用 `localized-docs/core/assemble.ts` 的 `validateChannelTags` 做配对与嵌套校验），不引入新语法、不阻塞飞书退役；待 Phase 4 上线按特性发布后，通过一次性迁移 CLI 升级为 `<Feature>` 并开启禁用原始 `<NextChannel>` 门禁（见[设计 14](./14-feature-based-release.md)）。

### 3.2 编译顺序

1. 校验 `page.yaml`、`validateSourceShell`（壳子合规）与 `validateChannelTags`（`<NextChannel>` 配对合法）；
2. 针对 `page.yaml` 的 `publish` 列表中声明的每个目标手册（`guides` → `zilliz.saas`、`guides-byoc` → `zilliz.paas`），调用 `shared-docs/core/transforms/filter.ts`（及 `codeVariantFilter.js`）完成产品过滤，并调用 `@zilliz/mdtomd` 展开 `config/guides/en/` 的变量与片段；
3. 复用 `shared-docs/core/site`、`links`、`product-names` 执行站点适配、断链、标题锚点、产品名与图片资产校验；
4. 计算双通道内容摘要（`current_sha256` / `next_sha256`），写出产物与 `cloud-pages/<page-id>.json` 凭据。

> Phase 4 接入按特性发布时，仅需在步骤 2 前插入 `features/project.ts` 投影出 `current` / `next` 并交给既有 `shared-docs/core/merge`，无需重构编译链主干。

---

## 4. 存量导出 CLI、双图床策略与过渡期混源路由

### 4.1 飞书存量导出 CLI（`cloud-docs import-feishu`）

直接读取 `origin/dev` 已认证快照（`guides-uat-last-success.json`）与现网 `content/en/{guides,byoc}/` MDX：
1. **剥壳还原**：剥离发布态导航 front matter 与自动组件 `import`，输出纯净 `source.md` 与对齐 `shared-docs` 方言的 `page.yaml`（记录 `publish` 与原 `doc_token`）。
2. **SaaS / BYOC 自动比对**：逐段比对双目标页面的现网 MDX；仅产品名/变量不同的自动归一化为 `{{var.*}}`，存在实质段落差异的自动包裹 `<include target="saas">` / `<include target="paas">` 候选并在导入报告标红交人工复核，禁止静默以 SaaS 覆盖 BYOC。
3. **飞书互链自动改写**：依据快照 `doc_token → slug` 映射表，批量将正文残留的 `feishu.cn` 链接改写为规范站内链接；无法解析的链接显式阻塞（`IMPORT_UNRESOLVED_FEISHU_LINK`），不生成断链。
4. **存量 `<NextChannel>` 原样保留**：Phase 2 迁入期原样保留既有 `<NextChannel>` 并经 `validateChannelTags` 校验，确保迁前迁后 0 漂移且不强行绑定 Phase 4 改造。
5. **存量图片零搬迁 + 统一图库 `assets/guides/` 双图床条件上传**：
   - **历史存量图**：英文与中文现网稳定图床 URL 保持原样并记录校验清单，不做批量重搬。
   - **统一图库存放与命名**：全部新增/替换的 Guides 源码图片统一放入顶层 `assets/guides/`（按 `common/` 或 `<page-id>/` 归档，不拆分 `cloud-docs/assets/` 与 `localized-docs/assets/`）。中英共用流程图/架构图只存 1 份，中英文 `source.md` 引用同一路径；中文界面截图需要本地化替换时，在同目录按文件名加 `.zh-CN` 后缀区分（如 `billing.png` 与 `billing.zh-CN.png`）。
   - **英文编译上传（AWS S3）**：英文编译引用 `assets/guides/` 图片时，直接复用 `packages/docs-tooling/src/lark/sharedImageUploader.js`（`If-None-Match: *` + SHA-256 回读校验）上传至 AWS S3 既有 **`shared/<sha256>.<ext>`** 前缀，与 `shared-docs` 共享内容去重及既定公开读/防过期策略，无需新增 S3 前缀权限验证。
   - **中文编译上传（阿里云 OSS）**：中文编译引用 `assets/guides/` 图片（包括复用英文架构图与 `.zh-CN` 本地化截图）时，在 `CD-WP4` 通过面向阿里云 OSS（`ZH_CN_IMAGE_BED_URL` / `OSS_*`）的条件上传适配器自动完成内容寻址上传（SHA-256 哈希键 + 存在性跳过 + 回读校验），确保国内访问直连且仓库零重复二进制。
6. **零回归 Diff 门禁**：每个迁移 PR 自动比对 `cloud-docs build` 产出与 `origin/dev` 现网 MDX（正文文本、标题锚点集合、`<NextChannel>` 边界、SaaS/BYOC 双输出、图片 URL），确认 0 意外漂移才允许合入。

### 4.2 过渡期混源路由（按 `page_url` 绑定）与 WP14 守卫

在 Phase 3 退役飞书多维表格之前：
- 扩展 `packages/docs-tooling/src/lark/sharedPageRouting.js` 识别指向 `master/cloud-docs/guides/pages/<page-id>` 的 `Docs` URL 为 `kind: 'cloud-page'`；同时对 `cloud-docs` 采用与中文 `localizedPageRouting.js` 一致的 **`page_url` 身份绑定**（不再绑定易漂移的飞书 `record_id`，避免表格拖拽移动行时路由失效）；
- `generated/en/manifests/cloud-pages/guides/active.json` 保留原 `feishu_doc_token` 与锚点映射，确保尚未迁移的飞书页指向已迁移页不断链；
- 将 WP14 飞书所有权守卫同步扩展覆盖 `cloud-page`，拦截切换后飞书旧稿误改或误删。

---

## 5. 异常矩阵与错误码

| 错误码 | 触发环节 | 说明与处理方式 |
|---|---|---|
| `SOURCE_SHELL_FORBIDDEN` | PR 校验 / 构建 | 复用既有错误码：`source.md` 包含机器导航 front matter 或手写 `import` |
| `TRANSFORM_CONTENT_MARKUP` | PR 校验 / 构建 | 复用既有错误码：`<include>` / `<exclude>` 标签未闭合、错配或目标写法不合法 |
| `CHANNEL_TAG_INVALID` | PR 校验 / 构建 | 复用既有通道标签校验：过渡期 `<NextChannel>` 未闭合、属性非法或非法嵌套 |
| `ZH_ONLY_PAGE_HAS_BASELINE` | 中文 PR 校验 | `mode: zh_only` 的中文原生页非法存在 `.baseline.json` |
| `CONFIG_FIELD_INVALID` | EN / ZH PR 校验 | 复用既有错误码：`mode: zh_only` 非法填写 `en_source`、`en_source` 同时填 `shared_page` 与 `cloud_page`，或 `bilingual_sync` 与旧 `sync_policy` 语义冲突 |
| `IMPORT_UNRESOLVED_FEISHU_LINK` | 存量导出 CLI | 飞书正文存在无法映射到已知 `slug` 的内部 `feishu.cn` 链接，需人工指定目标后重跑 |
| `PUBLISH_IMAGE_UPLOAD_FAILED` | 发布上传 | 英文 S3 或中文 OSS 新增图片条件上传 / SHA-256 回读校验失败，阻断本次发布并保留 `dev` 基线 |
| `SHARED_CONFIG_LEGACY_DRIFT` | `CD-WP0` 校验 | 历史路径与 `config/guides/` 出现重复定义导致冲突，仅允许保留 `config/guides/` 唯一源 |

---

## 6. 试点通过条件明细

| 试点场景 | 通过条件 |
|---|---|
| **1. `CD-WP0` 手册共享资产收口** | `config/guides/{en,zh-CN}/` 上线后，既有 95 篇英文与中文共享页在只读 Fetch 中 0 漂移，旧 `dev` 历史凭据可正常回放与恢复 |
| **2. 普通双手册页迁入与零回归对比** | 迁前/迁后 SaaS 与 BYOC 正文、标题锚点、图片 URL 0 意外漂移；单份 `source.md` 正确输出 `guides` 与 `guides-byoc` 双手册 |
| **3. 存在实质 SaaS/BYOC 差异的页面** | 导入 CLI 自动识别差异并生成 `<include target="saas">` / `<include target="paas">` 候选；编译后两本手册各自精准呈现对应说明 |
| **4. 飞书互链改写与未解析拦截** | 已知 `doc_token` 自动改写为规范站内链接；构造不可解析链接时导出 CLI 明确报 `IMPORT_UNRESOLVED_FEISHU_LINK` |
| **5. 中文 `en_source.cloud_page` 接入增量翻译** | 英文 Cloud-only 页面写入 `dev` 后，`adapters/en-reader.ts` 正确读取 `cloud-pages/` 凭据，08:00 调度按段生成滚动 PR，复用代码块三档保护与 `<UI>`；旧 `sync_policy` 兼容无回归 |
| **6. 中文 `mode: zh_only` 原生页与 OSS 换图** | 1 篇 ZH-only 原生页（如 `aliyun-marketplace`）无 `en_source` 与 `.baseline.json` 通过 `localized-docs-validate`、本地新增截图经 OSS 适配器条件上传并发布至 `dev`，08:00 调度自动跳过 |
| **7. 真实保留产物隔离回放与 WP14 守卫** | 隔离 bare remote 回放覆盖冷热缓存、`page_url` 混源路由、旧飞书互链解析、切流失败回退与飞书侧误改拦截全绿 |

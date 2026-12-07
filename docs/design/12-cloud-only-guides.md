# 12 Cloud-only 文档源码、共享资产收口与全量迁移

本篇定义 Phase 2a 的技术实现与验收契约：手册级共享资产收口（`config/guides/{en,zh-CN}/`）、Cloud-only 英文源码目录（`cloud-docs/guides/`）、SaaS/BYOC 双手册投影（`<Target>`）、中文 `localized-docs` 扩展（`cloud-page` 与 `native`），以及飞书存量页自动化导出、零回归比对、混源路由与 WP14 守卫规则。

对应产品需求见 [Phase 2a 产品需求：Cloud-only Guides 上 Git](../prd/cloud-only-guides.md)；全局特性标签、发版与清理契约见 [13 全局按特性发布](./13-feature-based-release.md)。

**参与方**：zdoc `cloud-docs` 编译与导入工具、zdoc `shared-docs` 与 `localized-docs`（前置路径收口）、zdoc Fetch 混源路由（过渡期）。

**状态**：待评审对齐（2026-12-07）。

---

## 1. 生产准入、仓库布局与前置收口

### 1.1 生产准入硬约束

1. **分支与所有权**：`config/guides/` 与 `cloud-docs/` 均位于 `zdoc` `master`（不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内；`config/` 下仅 `config/generated` 归 `dev`）。所有发布态 MDX 与凭据由发布流水线原子写入 `dev`，禁止人工手改 `dev`。
2. **`CODEOWNERS` 与分支保护**：`config/guides/**` 与 `cloud-docs/guides/**` 统一由文档团队 `@zilliztech/techcomms` 审校批准；`master` 分支保护必过检查新增 `cloud-docs-validate`（与 `shared-docs-validate`、`localized-docs-validate` 并列）。所有新增路径同步登记至 `scripts/docs-workflow/test-matrix.json`，PR 须通过 `pnpm test:for-change` 返回的全部测试集合。
3. **核心纯度**：`packages/docs-tooling/src/cloud-docs/core/` 不依赖 `lark/`、网络或宿主文件系统；飞书路由与对象存储上传只经过 `adapters/`，确保 Phase 3 删掉 `lark/` 时零牵连。

### 1.2 `master` 目录结构与 `CD-WP0` 前置共享资产收口

同一部 Guides 手册按语种只维护唯一 1 份 `Variables.json`、`product-names.yaml` 与公共 `fragments/`，统一提升至 `config/guides/{en,zh-CN}/`：

```text
zdoc (master)
├── config/guides/                          # 新增（CD-WP0 收口）：Guides 手册级唯一共享资产
│   ├── en/
│   │   ├── Variables.json                  # 英文 Guides 唯一变量表（shared-docs 与 cloud-docs 共用）
│   │   ├── product-names.yaml              # 英文 Guides 唯一产品名检查规则与 allowlist
│   │   └── fragments/                      # 英文 Guides 跨来源公共复用片段（由 @zilliz/mdtomd 展开）
│   └── zh-CN/
│       ├── Variables.json                  # 中文 Guides 唯一变量表（共源 / Cloud-only / native 共用）
│       └── fragments/                      # 中文 Guides 公共复用片段
├── shared-docs/guides/                     # 已有（Phase 1）：Milvus 共源英文配方（pages/、source.yaml、links.yaml）
├── cloud-docs/guides/                      # 新增（Phase 2a）：Cloud-only 英文源稿（不自建 Variables.json）
│   ├── assets/                             # 新增或替换的源码图片（内容寻址上传至图床 cloud/ 前缀）
│   └── pages/<page-id>/
│       ├── page.yaml                       # 页面元数据（身份、slug、targets、beta、旧飞书桥接）
│       └── source.md                       # pre-md2md 英文源稿（支持变量、片段、<UI>、<Target>、特性标签）
└── localized-docs/zh-CN/guides/            # 复用并扩展：全部中文 Guides 页面（不自建 Variables.json）
    └── pages/<page-id>/
        ├── page.yaml                       # source_kind: shared-page | cloud-page | native
        ├── source.md                       # pre-md2md 中文源稿
        └── .baseline.json                  # shared-page / cloud-page 必需；native 禁止存在
```

```text
packages/docs-tooling/src/
├── cloud-docs/
│   ├── core/                               # page.yaml 校验、<Target> 投影、链接/锚点、迁前迁后 diff
│   ├── adapters/                           # 调 features/ 投影、@zilliz/mdtomd、shared-docs/core/merge、图片条件上传
│   └── commands/                           # check / build / import-feishu
├── localized-docs/                         # 扩展：读取 config/guides/zh-CN/，支持 cloud-page 与 native
└── lark/                                   # 过渡期：sharedPageRouting 识别 git:cloud-docs，WP14 守卫扩展
```

**`CD-WP0` 前置迁移与历史凭据兼容规则**：
- 将既有 `shared-docs/guides/{Variables.json,product-names.yaml}` 迁入 `config/guides/en/`，将 `localized-docs/zh-CN/guides/{Variables.json,fragments/}` 迁入 `config/guides/zh-CN/`（SDK Reference 的 `shared-docs/{node,rust}/Variables.json` 属不同手册，维持独立）。
- 更新 `shared-docs`（`update-inputs.ts`、`promotion.ts`、`batch-collection-contract.ts`、`sharedPageRenderIdentity.js`）与 `localized-docs`（`fs-reader.ts`、`fetch-build.ts`、`routing.ts`、`receipt.ts`）读取新路径。
- **向下兼容**：恢复与校验器读取旧 `dev` 历史 receipt 时，允许旧路径映射到 `config/guides/{en,zh-CN}/...`（避免历史保留产物回放失效）；新生成的 receipt 一律记录规范路径 `config/guides/{en,zh-CN}/...`。

---

## 2. 数据契约

### 2.1 `cloud-docs/guides/pages/<page-id>/page.yaml`

```yaml
schema_version: 1
page_id: platform-privileges                # 小写连字符，与目录名一致
slug: platform-privileges
title: Platform Privileges
targets:
  - saas
  - byoc
beta: null                                  # 沿用 zdoc 既有 beta 标签枚举
feature: null                               # 可选：整页级特性 ID（见设计 13 与 Phase 3 catalog）
retired_by: null                            # 可选：整页级下线特性 ID
legacy_feishu:                              # 仅存量迁移页保留，Phase 3 彻底退役后清理
  doc_token: "doxcnXXXXXXXX"
  migrated_from_dev_sha: "084d70306..."
```

### 2.2 `localized-docs/zh-CN/guides/pages/<page-id>/page.yaml` 扩展

| `source_kind` | 适用页面 | 英文输入来源 | `.baseline.json` | 08:00 翻译调度 |
|---|---|---|---|---|
| `shared-page` | Milvus 共源中文（Phase 1） | `dev:content/en/guides/...`（manifest：`shared-pages/`） | 必需 | 扫描并增量起草 |
| `cloud-page` | **Cloud-only 英译中（新增）** | `dev:content/en/guides/...`（manifest：`cloud-pages/`） | 必需 | 扫描并增量起草（完全复用 `ZH-WP2`） |
| `native` | **15 篇 ZH-only 原生中文（新增）** | 无（`en_source: null`） | **禁止存在** | 跳过（人工 PR 维护 + `localized-docs-validate` 校验） |

### 2.3 发布凭据（`dev:generated/en/manifests/cloud-pages/guides/<page-id>.json`）

与 `shared-pages/` 对称，供发布保护、缓存失效判定、无产物恢复与中文翻译消费：

```json
{
  "schema_version": 1,
  "page_id": "platform-privileges",
  "master_sha": "abc123...",
  "active_features": { "current": [], "next": ["service-account"] },
  "source_sha256": "45ef...7890",
  "shared_config_sha256": "1122...3344",
  "targets": {
    "saas": {
      "output_path": "content/en/guides/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "file_sha256": "aa11...bb22",
      "channels": { "current_sha256": "cc33...dd44", "next_sha256": "ee55...ff66" }
    },
    "byoc": {
      "output_path": "content/en/byoc/tutorials/management/access-control/privilege-reference/platform-privileges.md",
      "file_sha256": "7788...9900",
      "channels": { "current_sha256": "1234...5678", "next_sha256": "9abc...def0" }
    }
  },
  "legacy_feishu_doc_token": "doxcnXXXXXXXX"
}
```

---

## 3. `<Target>` 双手册投影与编译链

### 3.1 `<Target>` 语法规则

通用产品名与链接差异优先使用 `config/guides/<site>/Variables.json`（`{{var.*}}`）；段落级 SaaS/BYOC 差异使用 `<Target>` 标签：

```mdx
<Target include="saas">
Manage billing in the **Billing** tab of the Zilliz Cloud console.
</Target>

<Target include="byoc">
Billing is managed through your cloud provider marketplace subscription.
</Target>
```

- 仅允许 `include="saas"` 或 `include="byoc"`，禁止嵌套（`TARGET_NESTING_FORBIDDEN`）。
- 与 [设计 13](./13-feature-based-release.md) 的特性标签组合时遵守固定外内序：**特性标签在外、`<Target>` 在内**（先按特性投影出 `current`/`next`，再按手册投影出 `saas`/`byoc`）。
- `cloud-docs` 的 `source.md` 中禁止手写 `<NextChannel>` 标签（`CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`）。

### 3.2 编译顺序（与设计 13 特性投影衔接）

1. 调用 `features/project.ts`（见[设计 13](./13-feature-based-release.md)）将 `source.md` 投影为纯净的 `current_raw.md` 与 `next_raw.md`；
2. 针对 `page.yaml` 中声明的每个目标手册（`saas` / `byoc`），执行 `<Target>` 投影并调用 `@zilliz/mdtomd` 展开 `config/guides/en/` 的变量与片段；
3. 复用 `shared-docs/core/site`、`links`、`product-names` 执行站点适配、断链、标题锚点、产品名与图片资产校验；
4. 复用 `shared-docs/core/merge` 对齐 `current` 与 `next` 产出标准 `<NextChannel>` MDX；
5. 写出产物与 `cloud-pages/<page-id>.json` 凭据。

---

## 4. 存量导出 CLI、图片策略与过渡期混源路由

### 4.1 飞书存量导出 CLI（`cloud-docs import-feishu`）

直接读取 `origin/dev` 已认证快照（`guides-uat-last-success.json`）与现网 `content/en/{guides,byoc}/` MDX：
1. **剥壳还原**：剥离发布态导航 front matter 与自动组件 `import`，输出纯净 `source.md` 与 `page.yaml`（记录原 `doc_token`）。
2. **SaaS / BYOC 自动比对**：逐段比对双目标页面的现网 MDX；仅产品名/变量不同的自动归一化为 `{{var.*}}`，存在实质段落差异的自动包裹 `<Target include="saas/byoc">` 候选并在导入报告标红交人工复核，禁止静默以 SaaS 覆盖 BYOC。
3. **飞书互链自动改写**：依据快照 `doc_token → slug` 映射表，批量将正文残留的 `feishu.cn` 链接改写为规范站内链接；无法解析的链接显式阻塞（`IMPORT_UNRESOLVED_FEISHU_LINK`），不生成断链。
4. **存量 `<NextChannel>` 转换**：自动转为 `<FeatureReplace id="legacy-next">`（支持 `--feature-map` 直接归入具名特性如 `service-account`）。
5. **存量图片零搬迁**：现网稳定图床 URL 保持原样并记录校验清单；仅后续新增/替换图片放入 `cloud-docs/guides/assets/`，复用 `sharedImageUploader`（`If-None-Match: *` + SHA-256 回读校验）上传至 `cloud/` 前缀。
6. **零回归 Diff 门禁**：每个迁移 PR 自动比对 `cloud-docs build` 产出与 `origin/dev` 现网 MDX（正文文本、标题锚点集合、`<NextChannel>` 边界、SaaS/BYOC 双输出、图片 URL），确认 0 意外漂移才允许合入。

### 4.2 过渡期混源路由与 WP14 守卫

在 Phase 3 退役飞书多维表格之前：
- 扩展 `packages/docs-tooling/src/lark/sharedPageRouting.js` 识别指向 `master/cloud-docs/guides/pages/<page-id>` 的 `Docs` URL 为 `kind: 'cloud-page'`；
- `generated/en/manifests/cloud-pages/guides/active.json` 保留原 `feishu_doc_token` 与锚点映射，确保尚未迁移的飞书页指向已迁移页不断链；
- 将 WP14 飞书所有权守卫同步扩展覆盖 `cloud-page`，拦截切换后飞书旧稿误改或误删。

---

## 5. 异常矩阵与错误码

| 错误码 | 触发环节 | 说明与处理方式 |
|---|---|---|
| `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN` | PR 校验 / 构建 | `cloud-docs` 源码中出现手写 `<NextChannel>`，须改用[设计 13](./13-feature-based-release.md) 特性标签 |
| `TARGET_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Target>` 出现嵌套或置于特性标签外层 |
| `NATIVE_PAGE_HAS_BASELINE` | 中文 PR 校验 | `source_kind: native` 的中文原生页非法存在 `.baseline.json` |
| `IMPORT_UNRESOLVED_FEISHU_LINK` | 存量导出 CLI | 飞书正文存在无法映射到已知 `slug` 的内部 `feishu.cn` 链接，需人工指定目标后重跑 |
| `PUBLISH_IMAGE_UPLOAD_FAILED` | 发布上传 | 新增图片条件上传或 SHA-256 回读校验失败，阻断本次发布并保留 `dev` 基线 |
| `SHARED_CONFIG_LEGACY_DRIFT` | `CD-WP0` 校验 | 历史路径与 `config/guides/` 出现重复定义导致冲突，仅允许保留 `config/guides/` 唯一源 |

---

## 6. 试点通过条件明细

| 试点场景 | 通过条件 |
|---|---|
| **1. `CD-WP0` 手册共享资产收口** | `config/guides/{en,zh-CN}/` 上线后，既有 95 篇英文与中文共享页在只读 Fetch 中 0 漂移，旧 `dev` 历史凭据可正常回放与恢复 |
| **2. 普通双手册页迁入与零回归对比** | 迁前/迁后 SaaS 与 BYOC 正文、标题锚点、图片 URL 0 意外漂移；单份 `source.md` 正确输出双手册 |
| **3. 存在实质 SaaS/BYOC 差异的页面** | 导入 CLI 自动识别差异并生成 `<Target>` 候选；编译后两本手册各自精准呈现对应说明 |
| **4. 飞书互链改写与未解析拦截** | 已知 `doc_token` 自动改写为规范站内链接；构造不可解析链接时导出 CLI 明确报 `IMPORT_UNRESOLVED_FEISHU_LINK` |
| **5. 中文 `cloud-page` 接入增量翻译** | 英文 Cloud-only 页面写入 `dev` 后，08:00 调度正确发现变化并按段生成滚动 PR，复用代码块三档保护与 `<UI>` |
| **6. 中文 `native` 原生页全链路** | 1 篇 ZH-only 原生页（如 `aliyun-marketplace`）无 `.baseline.json` 通过 `localized-docs-validate` 并正常发布至 `dev`，08:00 调度自动跳过 |
| **7. 真实保留产物隔离回放与 WP14 守卫** | 隔离 bare remote 回放覆盖冷热缓存、旧飞书互链解析、切流失败回退与飞书侧误改拦截全绿 |

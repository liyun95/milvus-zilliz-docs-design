# 12 Cloud-only 文档源码、V1 Feature Flags 与全量迁移

本篇定义 Phase 2 的完整技术实现与验收契约：Cloud-only 英文源码目录（`cloud-docs/guides/`）、SaaS/BYOC 双手册投影、JSX 风格 V1 Feature Flags（含表格整行替换、Hotfix 过期提醒、一键清理 CLI 与中文翻译联动）、中文 `localized-docs` 扩展（`cloud-page` 与 `native`），以及存量页自动化导出、零回归比对与分波次切流规则。

对应产品需求见 [Phase 2 产品需求（评审对齐稿）](../prd/cloud-only-guides.md)；前置调研依据见 `research/cloud-authoring-and-release-boundaries-2026-11-09.md` 与 `research/cloud-pending-content-authoring-options-2026-11-09.md`。

**参与方**：zdoc `cloud-docs` 与 `features/` 内核、zdoc `localized-docs` 增量翻译管线、zdoc Fetch 混源路由（过渡期）。

**状态**：待评审对齐（2026-12-07）。

---

## 1. 生产准入、仓库布局与权限边界

### 1.1 生产准入硬约束

1. **分支与所有权**：`config/guides/`、`cloud-docs/`、`releases/` 全部位于 `zdoc` `master`（均不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内；`config/` 下仅 `config/generated` 归 `dev`）；所有发布态 MDX 与凭据仍由发布流水线原子写入 `dev`，严禁人工手改 `dev`。
2. **分级 `CODEOWNERS` 审批**：
   - `cloud-docs/guides/**` 与 `config/guides/**`：由文档团队 `@zilliztech/techcomms` 审校批准即可合入；
   - `releases/features.yaml`：涉及特性上线（`next → current`）与退场（`retired`），收口至**文档负责人**（或指定发布审批组）强审，避免普通内容 PR 误把未发特性推进 Prod。
3. **分支保护与测试矩阵**：`master` 分支保护必过检查新增 `cloud-docs-validate`（与 `shared-docs-validate`、`localized-docs-validate` 并列）；所有新增代码与工作流路径同步登记至 `scripts/docs-workflow/test-matrix.json`，PR 合入前须全绿通过 `pnpm test:for-change` 返回的测试集合。
4. **核心纯度**：`packages/docs-tooling/src/features/` 与 `cloud-docs/core/` 严禁依赖 `lark/`、网络或宿主文件系统；飞书路由与对象存储上传只经过 `adapters/`，确保 Phase 3 删掉 `lark/` 时零牵连。

### 1.2 `master` 数据目录与 `packages/docs-tooling` 模块布局

> **手册级共享资产单一真相源（已拍板）**：同一部 Guides 手册按语种只维护唯一 1 份 `Variables.json`、公共 `fragments/` 与产品名规则，统一提升至 `config/guides/{en,zh-CN}/`，供 `shared-docs`、`cloud-docs` 与 `localized-docs` 共同消费，不再在各来源目录下各自维护重复变量文件。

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
├── releases/
│   └── features.yaml                       # 全局特性注册表（next | current | retired + depends_on）
├── shared-docs/guides/                     # 已有（Phase 1）：Milvus 共源英文配方（pages/、source.yaml、links.yaml）
├── cloud-docs/guides/                      # 新增（Phase 2）：Cloud-only 英文源稿（不自建 Variables.json）
│   ├── assets/                             # 新增/修改的源码图片（内容寻址上传至图床 cloud/ 前缀）
│   └── pages/<page-id>/
│       ├── page.yaml                       # 页面元数据（身份、slug、targets、beta、旧飞书桥接）
│       └── source.md                       # pre-md2md 英文源稿（支持变量、片段、<UI>、<Target>、Feature）
└── localized-docs/zh-CN/guides/            # 复用并扩展：全部中文 Guides 页面（不自建 Variables.json）
    └── pages/<page-id>/
        ├── page.yaml                       # source_kind: shared-page | cloud-page | native
        ├── source.md                       # pre-md2md 中文源稿（同样支持 V1 Feature Flags）
        └── .baseline.json                  # shared-page / cloud-page 必需；native 禁止存在
```

**前置迁移兼容规则（`CD-WP0`）**：
- 将既有 `shared-docs/guides/{Variables.json,product-names.yaml}` 迁入 `config/guides/en/`，将既有 `localized-docs/zh-CN/guides/{Variables.json,fragments/}` 迁入 `config/guides/zh-CN/`（SDK Reference 的 `shared-docs/{node,rust}/Variables.json` 属不同手册，维持各自独立）；
- 更新 `shared-docs`（`update-inputs.ts`、`promotion.ts`、`batch-collection-contract.ts`、`sharedPageRenderIdentity.js`）与 `localized-docs`（`fs-reader.ts`、`fetch-build.ts`、`routing.ts`、`receipt.ts`）读取新路径；
- **历史凭据向下兼容**：恢复与校验器读取旧 `dev` 历史 receipt 时，允许旧路径与新路径映射对照（避免历史保留产物回放或恢复失效）；新生成的 receipt 一律记录规范路径 `config/guides/{en,zh-CN}/...`。

```text
packages/docs-tooling/src/
├── features/                               # 公共纯内核（供 cloud-docs、localized-docs 与 Phase 3 catalog 复用）
│   ├── schema.ts                           # features.yaml 校验与 DAG 依赖拓扑检查
│   ├── parser.ts                           # JSX 特性标签解析（块级、替换级、表格行级）
│   ├── project.ts                          # 按激活集合投影为纯净 current.md / next.md
│   ├── hotfix.ts                           # <Current> 基线修改检测与待发特性过期提醒
│   └── cleanup.ts                          # cleanup-feature 源码折叠与输出等价校验
├── cloud-docs/
│   ├── core/                               # page.yaml 校验、<Target> 投影、链接/锚点、迁前迁后 diff
│   ├── adapters/                           # @zilliz/mdtomd、shared-docs/core/merge、图片条件上传
│   └── commands/                           # check / build / import-feishu / cleanup-feature
├── localized-docs/                         # 扩展：source_kind: cloud-page & native，接入 features/ 与静默快进
└── lark/                                   # 过渡期：sharedPageRouting 识别 git:cloud-docs，WP14 守卫扩展
```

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
feature: null                               # 可选：整页级待发特性 ID（Phase 3 直接驱动目录 NEXT）
retired_by: null                            # 可选：整页级下线特性 ID（驱动 RETIRE-IN-NEXT）
legacy_feishu:                              # 仅存量迁移页保留，Phase 3 彻底退役后统一清理
  doc_token: "doxcnXXXXXXXX"
  migrated_from_dev_sha: "084d70306..."
```

### 2.2 `releases/features.yaml`

```yaml
schema_version: 1
features:
  legacy-next:
    stage: next                             # next | current | retired
    owner: "@zilliztech/techcomms"
    summary: "存量飞书 <NextChannel> 过渡占位特性（按需逐步拆分为具名特性）"
    depends_on: []

  service-account:
    stage: next
    owner: "@zilliztech/techcomms"
    summary: "Service Account 替代 Custom API Key（覆盖 RBAC 与 IAM 多篇页面）"
    depends_on: []
    sites: [en, zh-CN]                      # 可选，默认 [en, zh-CN]；不适用中文站可仅列 [en]

  custom-retention:
    stage: next
    owner: "@zilliztech/techcomms"
    summary: "支持自定义备份保留周期"
    depends_on: [service-account]
```

**状态机与合法性不变量**：
- `next`：仅在 `next`（UAT）激活，`current`（Prod）不启用。
- `current`：在 `current` 与 `next` 同时激活（即发版上线）；仓内源码尚未清理旧文案时不阻断发布，CI 在报告中列出待清理特性清单。
- `retired`：要求仓内所有 `cloud-docs/`、`localized-docs/`、`catalog/` 已 **0 引用**该特性 ID，否则校验拦截（防止僵尸标签堆积）。
- **依赖序检查**：若 `B.depends_on` 含 `A`，严禁 `B.stage == current` 而 `A.stage == next`（`FEATURE_DEPENDENCY_ORDER_INVALID`）；严禁依赖环（`FEATURE_DEPENDENCY_CYCLE`）。

### 2.3 `localized-docs/zh-CN/guides/pages/<page-id>/page.yaml` 扩展

| `source_kind` | 适用页面 | 英文输入来源 | `.baseline.json` | 08:00 翻译调度 |
|---|---|---|---|---|
| `shared-page` | Milvus 共源中文（Phase 1） | `dev:content/en/guides/...`（manifest：`shared-pages/`） | 必需 | 扫描并增量起草 |
| `cloud-page` | **Cloud-only 英译中（新增）** | `dev:content/en/guides/...`（manifest：`cloud-pages/`） | 必需 | 扫描并增量起草（完全复用 `ZH-WP2`） |
| `native` | **15 篇 ZH-only 原生中文（新增）** | 无（`en_source: null`） | **禁止存在** | 跳过（人工 PR 维护 + `localized-docs-validate` 校验） |

### 2.4 发布凭据（`dev:generated/en/manifests/cloud-pages/guides/<page-id>.json`）

与 `shared-pages/` 对称，供发布保护、缓存失效判定、无产物恢复与中文翻译消费：

```json
{
  "schema_version": 1,
  "page_id": "platform-privileges",
  "master_sha": "abc123...",
  "features_yaml_sha256": "89ab...01cd",
  "active_features": { "current": [], "next": ["service-account"] },
  "source_sha256": "45ef...7890",
  "variables_sha256": "1122...3344",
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

## 3. `<Target>` 投影与 JSX 风格 V1 Feature Flags 语法

### 3.1 SaaS / BYOC 双手册差异（`<Target>`）

通用产品名/控制台词差异优先使用 `Variables.json`（`{{var.*}}`）；段落级差异使用 `<Target>` 标签：

```mdx
<Target include="saas">
Manage billing in the **Billing** tab of the Zilliz Cloud console.
</Target>

<Target include="byoc">
Billing is managed through your cloud provider marketplace subscription.
</Target>
```

- 仅允许 `include="saas"` 或 `include="byoc"`，禁止嵌套；支持与 `<Feature>` 组合时遵守固定外内序：**特性标签在外、`<Target>` 在内**（先按特性投影出 `current`/`next`，再按手册投影出 `saas`/`byoc`）。

### 3.2 V1 Feature Flags 四种受限 JSX 形式

所有特性标签在 **pre-`md2md` 阶段**解析并完全消解，绝不进入最终 MDX：

1. **特性新增**：
   ```mdx
   <Feature id="service-account">
   An organization service account can be assigned roles in selected projects.
   </Feature>
   ```
2. **特性移除**：
   ```mdx
   <Feature id="service-account" action="remove">
   Custom API keys are managed at the organization level.
   </Feature>
   ```
3. **特性替换（新旧对照，最常用）**：
   ```mdx
   <FeatureReplace id="service-account">
     <Current>
     IAM resources control identities, credentials, and roles used by the Zilliz Cloud platform.
     </Current>
     <Next>
     IAM resources control the identities, credentials, and roles used by the Zilliz Cloud platform. These include users, groups, service accounts, API keys, and role assignments.
     </Next>
   </FeatureReplace>
   ```
4. **同段多特性线性演进（须存在显式 `depends_on` 链）**：
   ```mdx
   <FeatureReplace id="service-account">
     <Current>版本 O（线上基线）</Current>
     <Next>版本 OA（service-account）</Next>
     <Next id="custom-retention">版本 OAB（custom-retention，依赖 service-account）</Next>
   </FeatureReplace>
   ```

### 3.3 表格整行替换（实测 `platform-privileges.md` 第 100–101 行对照）

- **现状（飞书/手写 `<NextChannel>`，11 列贴 11 次标签）**：
  ```markdown
  | <NextChannel action="exclude">`custom_api_key`</NextChannel> | <NextChannel action="exclude">Credential</NextChannel> | ...（重复 11 列）
  | <NextChannel action="include">`service_account`<br/></NextChannel> | <NextChannel action="include">Credential<br/></NextChannel> | ...（重复 11 列）
  ```
- **改造后（V1 Feature Flags 整行包裹，投影先于 Markdown 表格解析）**：
  ```markdown
  | Resource | Display category | Available privileges | Object-level grant | Org Owner |
  | --- | --- | --- | --- | --- |
  | `group` | Identity | view, create, modify, delete | No | `*` |
  <FeatureReplace id="service-account">
  <Current>
  | `custom_api_key` | Credential | view, create, modify, delete | No | `*` |
  </Current>
  <Next>
  | `service_account` | Credential | view, create, modify, delete | No | `*` |
  </Next>
  </FeatureReplace>
  | `org_role` | Role | view, grant | No | `*` |
  ```
- 投影引擎产出两张各自合法的完整 GFM 表格（`current.md` 与 `next.md`），再由 `shared-docs/core/merge/` 自动合成标准双通道 MDX——作者无需再与逐单元格 JSX 标签搏斗。

---

## 4. 编译流水线、Hotfix 检测、清理 CLI 与中文联动

### 4.1 确定性编译顺序（6 步不可颠倒）

1. **校验注册表**：解析 `releases/features.yaml`，验证 DAG 无环与依赖阶段合法，算出本站点（`en` / `zh-CN`）的 `current` 与 `next` 激活特性集；
2. **特性投影**：解析 `source.md` 特性标签（跳过 fenced code blocks 与行内 code spans），按 `current` 与 `next` 分别投影为纯净 `current_raw.md` 与 `next_raw.md`；
3. **手册投影与 `md2md`**：针对 `page.yaml` 声明的每个目标手册（`saas` / `byoc`），执行 `<Target>` 投影并调用 `@zilliz/mdtomd` 展开变量与片段；
4. **站点适配与检查**：复用 `shared-docs/core/site`、`links`、`product-names` 检查断链、标题锚点、产品名违禁词与图片资产；
5. **两版合并**：复用 `shared-docs/core/merge` 对齐 `current` 与 `next` 产出唯一标准 `<NextChannel>` MDX；
6. **写出凭据**：产出 `cloud-pages/<page-id>.json`（含 `current_sha256` 与 `next_sha256` 供下游中文翻译比对）。

### 4.2 线上 Hotfix 过期提醒

当 PR 修改了某个 `<FeatureReplace>` 的 `<Current>` 内容（与 PR `base` 相比 SHA-256 变化），而对应 `<Next>` 特性仍为 `stage: next` 且本 PR 未同步改动 `<Next>` 时：
- `cloud-docs-validate` 在 PR Summary 与检查注解中**逐块列出受影响的待发特性**（文件路径、行号、特性 ID）；
- 策略为「**非阻断提醒 + PR 核对项**」：不因无关待发特性卡死线上急修，但审校人能一眼看到是否需要同步修正 `<Next>`，杜绝特性上线后把修好的 bug 覆写回来。

### 4.3 一键清理 CLI（`cleanup-feature`）

特性在 Prod 部署验收稳定后运行 `pnpm docs-tooling cloud-docs cleanup-feature <feature-id>`（同时扫描 `cloud-docs/` 与 `localized-docs/`）：
- 展开 `<Feature id="X">` 保留正文并去壳；删除 `<Feature id="X" action="remove">`；将 `<FeatureReplace id="X">` 的 `<Next>` 提升为基准（若有依赖后继 `Y`，则自动把 `<Next>` 升为新的 `<Current>` 并保留 `<Next id="Y">`）；
- 若全仓已 0 引用，将 `features.yaml` 中 `X` 标为 `stage: retired`；
- **强门禁**：清理 PR 的 CI 分别构建 `base` 与 `head` 的全量受影响页面（SaaS/BYOC × `current`/`next`），要求 **100% 字节等价**，任何漂移报 `CLEANUP_OUTPUT_DRIFT` 直接拦截。

### 4.4 与中文翻译管线（`localized-docs`）的联动规则（`FF-WP3`）

1. **正常文案改动**：英文改 `<Current>` 或 `<Next>` 正文 → `dev` 英文成品变化 → `translate-zh-guides.yml` 照常按段起草中文增量 PR，保留特性块边界。
2. **仅改 `features.yaml`（`next → current`）且文案未变**：`ZH-WP2` 对比 `.baseline.json` 中 `channels.current_sha256` 与 `channels.next_sha256`；若“新 `current` == 旧 `next` 且新 `next` == 旧 `next`”（纯通道提升），且中文 `source.md` 已同步随 `features.yaml` 升入 `current`，则**静默快进 `.baseline.json`，不开无意义的翻译 PR**。
3. **执行 `cleanup-feature` 折叠英文旧文**：清理前后 `dev` 英文成品字节 100% 等价，中文侧 **0 触发、0 噪音**。
4. **中文暂不适用某特性**：`features.yaml` 中该特性仅列 `sites: [en]`，中文编译投影自动忽略该特性，不误入中国站。

---

## 5. 真实页面端到端走读（以 `platform-privileges` 为例）

以下完整展示 `platform-privileges` 从迁入 Git 到并行 Hotfix、单行发版与事后清理的全生命周期：

### ① 迁入后的源目录（`master:cloud-docs/guides/pages/platform-privileges/`）
- `page.yaml`：登记 `slug: platform-privileges`、`targets: [saas, byoc]`、`legacy_feishu.doc_token`。
- `source.md`：原 41 处 `<NextChannel>` 精简为 6 处结构化 `<FeatureReplace id="service-account">`（含 1 处表格整行替换），阅读与 Diff 清晰度大幅提升。

### ② 审校人在 PR 中看到的 `cloud-docs-validate` 报告样例

```markdown
## Cloud-docs Validation Summary
- **Changed pages**: `platform-privileges` (targets: `saas`, `byoc`)
- **Active features referenced**: `service-account` (`stage: next`)
- **Build & Checks**:
  - SaaS (`current` / `next`): PASS (0 broken links, 0 product-name violations, 18 anchors verified)
  - BYOC (`current` / `next`): PASS (0 broken links, 0 product-name violations, 18 anchors verified)
- **Hotfix Drift Alerts (1)**:
  - ⚠️ `cloud-docs/guides/pages/platform-privileges/source.md:62` — `<Current>` baseline edited while `service-account` (`stage: next`) was untouched. Confirm whether `<Next>` needs the same fix before merging.
```

### ③ 发版（1 行配置 PR）与事后清理（自动等价证明）
- **发版日**：文档负责人提 PR 把 `releases/features.yaml` 中 `service-account.stage` 从 `next` 改为 `current` → 一次涵盖 `platform-privileges`、`access-control-overview`、`identity-management-overview`、`manage-platform-roles` 4 篇英文及对应中文同步升入 Prod；同期另一特性 `custom-retention` 保持 `next` 纹丝不动。
- **Prod 稳定后**：运行 `pnpm docs-tooling cloud-docs cleanup-feature service-account` 自动提交清理 PR；CI 校验 4 篇 × 2 手册 × 2 通道共 16 份产出 **0 字节差异**，合入后中文翻译管线 0 噪音触发。

---

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 检测方式 | 预期行为与恢复路径 |
|---|---|---|
| **两个独立特性改到同一段落** | `features/parser.ts` 检查同一 `<FeatureReplace>` 内 `<Next>` 间是否存在线性 `depends_on` 链 | CI 直接 fail-closed 报 `FEATURE_CONFLICT_UNORDERED`，要求作者拆分区域或显式合写结果，禁止静默覆盖 |
| **误把未满足依赖的特性 B 先升 `current`** | `features/schema.ts` 校验依赖拓扑 | CI 报 `FEATURE_DEPENDENCY_ORDER_INVALID` 拦截合入，提示必须先将前置特性 A 升 `current` |
| **并发 PR：A 正在改 `source.md` 的 `<Feature id="X">`，同时负责人合入了 `cleanup-feature X`** | Git 合并冲突 + CI 校验 `X.stage == retired` | A 的 PR 在 rebase 后因引用已 `retired` 特性触发 `FEATURE_RETIRED_STILL_REFERENCED`，提醒作者直接基于新基准正文提交 |
| **Prod 部署后因产品故障回滚历史镜像，需暂缓已升 `current` 的特性 X** | 运维按部署契约回滚镜像；文档负责人评估是否回退 `features.yaml` | **若尚未跑 `cleanup-feature`**：直接提 PR 将 `features.yaml` 中 X 改回 `next` 即可恢复原状；**若已跑完清理 PR**：通过 `git revert` 该清理 PR + 切回 `next` 恢复，严禁手改残缺标签 |
| **中文侧某页落后英文，英文已升特性 X 至 `current` 但中文尚未译完 `<Next>`** | 中文 `.baseline.json` 对比发现 `new_current != old_zh_next` | 不会错误静默快进，正常触发中文增量翻译 PR 补齐该段译文 |
| **存量导入时发现不可解析的飞书内部链接** | `cloud-docs import-feishu` 校验 `doc_token` 映射表 | 导入 CLI 在报告中显式列为阻塞项（`IMPORT_UNRESOLVED_FEISHU_LINK`），不生成残缺链接；需人工确认目标 slug 或外链后重跑 |
| **存量导入时发现同一 slug 的 SaaS 与 BYOC 存在大段实质差异** | `cloud-docs import-feishu` 逐段对比双手册现网 MDX | 自动包裹 `<Target include="saas/byoc">` 候选并在报告标红交人工复核，禁止静默以 SaaS 覆盖 BYOC |
| **新增图片条件上传失败（图床故障/SHA 校验不匹配）** | 复用 `sharedImageUploader` 既有机检 | 报 `PUBLISH_IMAGE_UPLOAD_FAILED` 阻断本次发布，保留 `dev` 上一稳定基线 |

### 6.2 统一错误码目录（并入既有错误体系）

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `FEATURE_UNKNOWN_ID` | PR 校验 / 构建 | `source.md` 或 `page.yaml` 引用了未在 `releases/features.yaml` 登记的特性 ID |
| `FEATURE_RETIRED_STILL_REFERENCED` | PR 校验 / 构建 | 特性已标为 `retired` 但仓内仍有文件引用 |
| `FEATURE_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Feature>` / `<FeatureReplace>` 内出现非法嵌套 |
| `FEATURE_CONFLICT_UNORDERED` | PR 校验 / 构建 | 同一替换块中存在无线性 `depends_on` 关系的多个 `<Next>` 分支 |
| `FEATURE_DEPENDENCY_ORDER_INVALID` | PR 校验 / 构建 | 子特性已 `current` 但前置依赖特性仍为 `next` |
| `FEATURE_DEPENDENCY_CYCLE` | PR 校验 / 构建 | `releases/features.yaml` 中存在循环依赖 |
| `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN` | PR 校验 / 构建 | `cloud-docs` 源码中出现手写 `<NextChannel>` 标签 |
| `TARGET_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Target>` 出现嵌套或置于特性标签外层 |
| `CLEANUP_OUTPUT_DRIFT` | 清理 PR 校验 | `cleanup-feature` 折叠源码前后，任意手册/通道输出未达到 100% 字节等价 |
| `NATIVE_PAGE_HAS_BASELINE` | 中文 PR 校验 | `source_kind: native` 的中文原生页非法存在 `.baseline.json` |
| `IMPORT_UNRESOLVED_FEISHU_LINK` | 存量导出 CLI | 飞书正文存在无法映射到已知 `slug` 的内部 `feishu.cn` 链接 |

---

## 7. 存量导入 CLI、混源路由与 WP14 守卫

1. **存量导出 CLI（`cloud-docs import-feishu`）**：
   - 从 `origin/dev` 已认证快照（`guides-uat-last-success.json`）与现网 `content/en/{guides,byoc}/` 导出，剥离导航壳子与自动 `import`，自动归一化 SaaS/BYOC 变量差异与 `<Target>`，自动改写飞书互链，并将存量 `<NextChannel>`（含表格行对）转为 `<FeatureReplace id="legacy-next">`（支持 `--feature-map` 直接归入具名特性）。
   - **存量图片零搬迁**：历史稳定图床 URL 保持原样并记录校验清单；仅后续新增/改图放入 `cloud-docs/guides/assets/` 走 `sharedImageUploader`（`If-None-Match: *` + SHA-256 核验）。
   - **零回归 Diff 门禁**：每个迁移 PR 自动输出迁前/迁后对比报告（正文、标题锚点、双手册产出、`<NextChannel>` 边界、图片 URL），确认 0 漂移才合入。
2. **过渡期混源路由与 WP14 守卫**：
   - 扩展 `packages/docs-tooling/src/lark/sharedPageRouting.js` 识别 `master/cloud-docs/guides/pages/<page-id>` 为 `kind: 'cloud-page'`；
   - `generated/en/manifests/cloud-pages/guides/active.json` 保留原 `feishu_doc_token` 与锚点表，护航剩余飞书页互链；
   - WP14 飞书所有权守卫同步覆盖 `cloud-page`，拦截切换后飞书旧文档误改或误删。

---

## 8. 试点通过条件明细与待拍板细项

### 8.1 Wave 0 试点 8 类通过条件明细

| 试点场景 | 通过条件 |
|---|---|
| **1. 普通双手册页迁入与等价比对** | 迁前/迁后 SaaS 与 BYOC 成品正文、标题锚点、图片 URL 0 意外漂移；单份 `source.md` 成功输出双手册 |
| **2. 复杂多标签表格页（`platform-privileges`）** | 原 41 处 `<NextChannel>`（含 11 列逐单元格标签）转为 6 处 `<FeatureReplace>` 后，双通道渲染结果与现网语义 100% 一致 |
| **3. 同页多特性（A/B 独立段 + 依赖链 + 冲突拦截）** | 不同段独立发 A 留 B 通过；同段 `B depends_on A` 按序通过；无依赖同段冲突与倒序发 B 均被 CI 精准拦截 |
| **4. 线上 Hotfix 与过期提醒** | 修改 `<Current>` 后 Prod 立即生效且不泄露 `next`；CI 准确标出同区域未同步修改的 `<Next>` 特性行号 |
| **5. 单行发版与 `cleanup-feature` 字节等价清理** | 改 `features.yaml` 一行即跨页升入 `current`；跑清理 CLI 自动折叠旧文并证明 16 份产出 0 字节差异 |
| **6. 中文 `cloud-page` 增量翻译与通道防噪音** | 英文文案改动正常触发 08:00 滚动 PR；英文仅升 `features.yaml` 或执行 `cleanup-feature` 时，中文侧 0 噪音重译 |
| **7. 中文 `native` 原生页全链路** | 1 篇 ZH-only 原生页（如 `aliyun-marketplace`）在无 `.baseline.json` 下通过 `localized-docs-validate` 并正常发布至 `dev` |
| **8. 真实保留产物隔离回放与 WP14 守卫** | 隔离 bare remote 回放覆盖冷热缓存、旧飞书互链解析、切流失败回退与飞书侧误改拦截全绿 |

### 8.2 评审待拍板细项（Open Decisions）

| 待定细项 | 可选方案与取舍 | 推荐方向 |
|---|---|---|
| **1. `releases/features.yaml` 审批权限** | A. 独立 `CODEOWNERS` 收口至文档负责人；B. 与普通文档共用 `@zilliztech/techcomms` | 推荐 **A**（发版权限与日常写作权限分离，防误推 Prod） |
| **2. Hotfix 提醒的门禁强度** | A. 非阻断强提示 + PR 勾选确认（不卡急修）；B. 未显式标记忽略则 CI 失败阻断 | 推荐 **A**（线上急修时效优先，配合人工审校兜底） |
| **3. 存量 25 篇 `<NextChannel>` 的特性归类** | A. 导出默认归 `legacy-next`，对已知大特性（如 `service-account`）通过 `--feature-map` 顺手具名；B. 强制全部考证具名后才允许迁移 | 推荐 **A**（零阻塞推进迁移，同时第一时间解决最大痛点） |

> **已拍板结论（2026-12-07）**：Guides `Variables.json`、`product-names.yaml` 与公共 `fragments/` 统一收口至手册级目录 `config/guides/{en,zh-CN}/`（前置 `CD-WP0` 完成迁址与历史凭据兼容），彻底消除 `shared-docs` 与 `cloud-docs` 各自维护变量的命名债与漂移风险。

# 13 Git 目录（`toc/`）、飞书退役与纯 Git 发布

本篇说明中英文 Guides 的目录结构、历史迁移和 Git 发布流程。第 4 节记录目录迁移时的验收目标，第 5–6 节描述当前发布与故障处理，第 7 节列出仍需逐项取证的验收场景。

对应产品需求见 [Phase 3 产品需求：Git 目录（`toc/`）、飞书多维表格退役与纯 Git 自动发布](../prd/git-toc-and-feishu-retirement.md)；前置依赖见 [12 Cloud-only 文档源码](./12-cloud-only-guides.md)，后续按特性发布扩展见 [14 按特性发布](./14-feature-based-release.md)。

**参与方**：zdoc 目录编译与校验工具、`shared-docs/adapters/`、zdoc 发布工作流、`sync-master-tooling-to-dev.yml`、`packages/site-config`。

**2026-12-21**　Git 目录和自动发布已有[运行证据](../implementation/tasks/TOC-WP4-single-push-router-and-incremental-publish.md)。旧工作流与凭证清理见 [WP5](../implementation/tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)。

---

## 1. 生产准入、仓库布局与权限边界

### 1.1 生产准入硬约束

1. **目录所有权与权限**：`toc/{en,zh-CN}/guides/**` 位于 `zdoc` `master`（不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内），通过 `CODEOWNERS` 由 `@zilliztech/techcomms` 审批；涉及顶层分区增删（`index.yaml`）或整页通道切换建议由文档负责人复核。
2. **共享发布队列**。`sync-master-tooling-to-dev.yml` 负责受保护的 master 推送、定时同步和指定版本的手动同步，与 Fetch、发布型 Translation 共用 `docs-production-dev` 和 `queue: max`。可复用子流程不得再次获取同一队列。
3. **与 SDK Reference 严格解耦**：清理飞书 Guides 依赖时，保留 `config/lark-docs.config.ts` 中 `python`/`java`/`go`/`cpp` 的最小 Lark Drive 路径，Guides 独立在**零飞书 API 凭证**下完成构建与发布。

### 1.2 `master:toc/` 分表式 YAML 目录布局

英文（原 9 张表）与中文（原 8 张表）各自维护独立目录树（类比 `milvus-docs` 的 `menuStructure`），按顶层分区拆文件以避免多人改目录合并冲突，并显式承接独立的 `releasesSidebar`（替代原 `guides.legacy.ts` / `zh-CN/guides.ts` 中的 `transformReleaseNotes` 硬编码抽离）：

```text
zdoc (master)
└── toc/
    ├── en/guides/
    │   ├── index.yaml              # 顶层分区顺序、侧边栏根配置与独立 releasesSidebar 声明
    │   ├── get-started.yaml        # Get Started
    │   ├── development.yaml        # Development
    │   ├── management.yaml         # Management
    │   ├── deployment.yaml         # Deployment
    │   ├── tools.yaml              # Tools
    │   ├── architecture.yaml       # Architecture
    │   ├── ai-models.yaml          # AI Models
    │   ├── solution.yaml           # Solution
    │   ├── client-libraries.yaml   # Client Libraries
    │   └── releases.yaml           # 独立发版说明侧边栏（原 transformReleaseNotes / releaseNotesSidebar）
    └── zh-CN/guides/
        ├── index.yaml              # 中文分区顺序与独立 releasesSidebar 声明（收编 guides-layout.ts）
        ├── get-started.yaml
        ├── development.yaml
        ├── management.yaml
        ├── tools.yaml
        ├── architecture.yaml
        ├── ai-models.yaml
        ├── solution.yaml
        ├── client-libraries.yaml
        └── releases.yaml
```

---

## 2. `toc/` YAML Schema 与历史补丁收编

### 2.1 `index.yaml`（一级分区控制与安全改名）

`index.yaml` 只负责**一级分区**的顺序、显示名（`group`）与对应子文件名（`file`），以及独立输出 `releasesSidebar` 的入口；站点（`en`/`zh-CN`）与手册（`guides`）由目录路径 `toc/<site>/guides/index.yaml` 唯一确定，无需在文件头重复声明（`schema_version` 缺省为 `1`）。二级及以下子模块全部写在各分区 YAML 内部的 `group` + `pages` 嵌套结构中。

- **自由改名、零断链**：一级分区改名只需改 `group`；若同时重命名子文件（如 `development.yaml` → `build-and-query.yaml`），在同一 PR 同步更新 `index.yaml` 的 `file` 即可。`toc/` 文件名纯属源码组织，不影响扁平网址 `/docs/<page-id>` 或 `page.yaml` 的 `publish[].path`；存量一级分区由迁移脚本自动保留可选稳定 `key`，改名或改文件名不破坏既有日文侧边栏翻译。
- **严格一一对应**：`toc-validate` 校验 `index.yaml` 引用的全部 `file` 必须存在，且同目录下不存在未被 `index.yaml` 引用的游离 YAML 文件（`TOC_INDEX_FILE_MISMATCH`）。

```yaml
# toc/en/guides/index.yaml
sections:
  - { group: Get Started,      file: get-started.yaml }
  - { group: Development,      file: development.yaml }
  - { group: Management,       file: management.yaml }
  - { group: Deployment,       file: deployment.yaml }
  - { group: Tools,            file: tools.yaml }
  - { group: Architecture,     file: architecture.yaml }
  - { group: AI Models,        file: ai-models.yaml }
  - { group: Solution,         file: solution.yaml }
  - { group: Client Libraries, file: client-libraries.yaml }
extra_sidebars:
  releasesSidebar:
    file: releases.yaml             # 显式输出独立 releasesSidebar（替代 transformReleaseNotes）
```

### 2.2 分区节点契约（简写优先、零 `type:` 样板的 3 形态设计）

遵循 Mintlify / Redocly / Docusaurus 业界最佳实践，分区文件**不引入 `type: canonical | section | ref | link` 枚举样板**，按字段形状自然区分 **3 种直观形态**（`pages` 顶层列表，`schema_version` 缺省为 `1`），覆盖现网 `guidesBaseRecordSemantics.js` 与 Docusaurus 侧边栏的全部能力。目录目标统一使用 **`saas`**（对应 `guides`）与 **`paas`**（对应 `guides-byoc`），严守**单一真相源**原则：

1. **页面节点（字符串简写 或 `{ page: <page-id>, ... }`）**：正文页在侧边栏的唯一归属位（全站每篇正文至多出现 1 次，CI 拦重复）。
   - **简写（占现网 95%+）**。直接写 `<page-id>` 字符串（如 `- platform-privileges`）。标题取自页面 `title`，手册取自解析后的发布目标，`beta` 取自 `metadata.beta`。中文页省略 `publish` 的规则见[设计 12 §2.2](./12-cloud-only-guides.md)。侧边栏按 `docId` 绑定，重排目录**无需挪动文件**，不影响 URL 与日文翻译路径追踪。
   - **展开写法（仅带特殊选项时）**。写为 `{ page: <page-id>, ... }`，可选字段包括 `label`（覆写侧边栏标题，承接原 `sidebarLables.json`）、`targets: [saas]` 或 `[paas]`（收窄手册，CI 要求其为解析后发布目标的子集，`TOC_TARGET_EXCEEDS_PAGE`）、`status: hidden`（已登记但暂不产出路由，**不使用 `draft`** 以避免与飞书 `PUBLISHABLE_PROGRESS` 历史语义撞车）、`channel: current | next | retire-in-next`（默认 `current` 可省；Phase 4 扩展支持与 `channel` 互斥的 `feature` / `retired_by`，见[设计 14](./14-feature-based-release.md)）。
2. **分组节点（`group` + `pages`）**：可折叠的二级/三级导航目录（支持继续嵌套）。
   - 保留现网必需的可选属性：`index`（点击分类本身跳转的概览 `<page-id>`，对应 Docusaurus `link: { type: 'doc' }`）、`icon`（对应原 `sidebar-overrides` 的 `customProps.icon`）、`collapsed`（布尔折叠态）、`targets`、`channel`（功能绑定仅限单个页面）。
   - **日文侧边栏稳定 `key`（存量自动保留、新建可省略）**：现网 `scripts/docs-workflow/generate-ja-sidebar-labels.js` 按 `item.key ?? item.label` 查 `config/translation/ja-JP-sidebar-labels.json`，而现网分类 `key` 全量为 `category:tutorials/<section>/<subsection>`。存量导出工具自动为已有分类写出稳定 **`key`** 字段（修改 `group` 名称不改 `key`，避免既有 80+ 条日文侧边栏标签失配）；作者日常**新建**分组时无需手写 `key`（缺省由分组路径 slug 自动派生）。
3. **链接节点（`label` + `link`）**：跨目录快捷入口、站内锚点跳转或跨手册/外链（可出现任意次，不占正文唯一归属位），可选 `targets`、`channel`（功能绑定仅限单个页面）。
   - **智能目标解析**：`link` 不以 `/` 或 `https://` 开头时（如 `database` 或 `filtered-search#iterative-filtering`），识别为**站内页面/锚点快捷入口**——编译时按手册自动拼接 `/docs/<page>` 或 `/docs/byoc/<page>`（加 `#anchor`），PR 门禁强校验目标页与锚点实测存在（`TOC_LINK_TARGET_UNRESOLVED`）；以 `/` 或 `https://` 开头时（如 `/reference/python`、`/docs/changelogs` 或外部 URL），识别为**跨手册或外链**原样输出。

```yaml
# toc/en/guides/management.yaml
pages:
  # 1. 页面节点：95% 直接写一行 page-id；有特殊选项时展开为 { page, ... }
  - delete-entities
  # - { page: delete-entities, label: Delete Entities, targets: [saas], status: hidden, channel: next }

  # 2. 分组节点：group + pages（存量分类由导出脚本自动保留可选 key / icon / collapsed）
  - group: Access Control
    key: category:tutorials/management/access-control   # 存量自动保留，日常新建分组可省略
    # index: access-control-overview                    # 可选：点分组标题打开的概览页
    # icon: shield                                      # 可选：原 sidebar-overrides customProps.icon
    # collapsed: true                                   # 可选：默认折叠态
    pages:
      - access-control-overview
      - platform-privileges
      - { page: service-accounts-v2,    channel: next }
      - { page: custom-api-keys-legacy, channel: retire-in-next }

  # 3. 链接节点：不以 / 或 https:// 开头 → 站内页/锚点快捷入口（BYOC 自动换路径并校验存在）；否则 → 跨手册/外链
  - { label: Database in Serving Clusters, link: database }
  - { label: Iterative Filtering,          link: filtered-search#iterative-filtering }
  - { label: Python,                       link: /reference/python }
```

### 2.3 历史补丁收编、`shared-docs/adapters/` 迁改与契约清理映射

| 既有历史文件 / 模块 | 原职责 | Phase 3 收编与迁改方式 |
|---|---|---|
| `sidebar-overrides/en/guides.json` & `guides-byoc.json` | 事后覆写英文侧边栏顺序、icon、collapsed、hideCategoriesDeep、inject（`/docs/changelogs`） | `toc export-feishu` 一次性折叠进 `toc/en/guides/*.yaml`。先验证旧目录回退与导出依赖，再按 dev 所有权清理 |
| `packages/docs-tooling/src/lark/meta/sidebarLables.json` | 7 篇英文文档的硬编码侧边栏标题覆写 | 导出时折叠为对应页面节点的 `{ page, label }` 覆写。待 WP5 证实无消费者后再清理 |
| `packages/site-config/src/sidebars/zh-CN/guides-layout.ts` 及 `guides.legacy.ts` / `zh-CN/guides.ts` 中的 `transformReleaseNotes` | 中文“工具”插槽补丁与中英文 `releasesSidebar` 抽离补丁 | 分别收编进 `toc/zh-CN/guides/index.yaml`、`tools.yaml` 与 `releases.yaml`。待双手册行为等价后再移除补丁 |
| `packages/docs-tooling/src/shared-docs/adapters/`（`build-page.ts`、`promotion.ts`、`updates/batch-collection-contract.ts`）与 `shared-docs-promote-guides.yml` | 历史实现依赖 `guides-uat-last-success.json`、`active.json` 与飞书 `record_id` / `tableId` 获取 `release_channel` 并核验 WP13 UAT 证据 | **`TOC-WP3`/`TOC-WP5` 显式改造**：将 Guides 控制面数据源从飞书快照/`record_id` 切换为 Git `toc/` + `shared-pages/` 发布凭据（按 `page_id` 验签，不改 `shared-docs/core/` 与 `lock.yaml` 语义） |
| `deploy/contracts/master-tooling-sync.json` | 定义 `devOwnedPaths` 和精确例外 | 保留 Reference 依赖的父目录。核对消费者和替代路径后，按 WP5 对账 Guides 专属文件。不得在 master 手删 dev 发布状态 |

### 2.4 PR 门禁（`toc-validate`）

- **通道路由约束**：有效通道为 `retire-in-next` 的页面禁止包含块级 `<NextChannel>`（含 `<Feature>` 或通道代码指令的页面也受此限制），否则报 `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`。
- **全局完整性检查**：
  1. 来源唯一性：每个页面节点引用的 `page` 在对应站点合法源目录中有且仅有 1 个所有者（英文：`shared-docs` XOR `cloud-docs`；中文：`localized-docs`），且全站 `toc/` 至多出现 1 个页面归属位（跨目录复用一律走 `link` 快捷入口）。
  2. 页面节点显式声明的 `targets` 必须是该页解析后发布目标的子集（`TOC_TARGET_EXCEEDS_PAGE`）。
  3. 孤儿页与死引用：目录指向不存在的 `page` 报 `TOC_PAGE_NOT_FOUND`；源目录存在但未挂目录（且未显式标 `unlisted: true`，`retired_by` 旧页仍保留目录挂载）报 `TOC_ORPHAN_PAGE`。
  4. 路由唯一与站内链接锚点：同站点同手册同有效通道下禁止重复 `slug`；所有站内 `link`（`<page-id>` 或 `<page-id>#<anchor>`）的目标页与锚点须实测存在（`TOC_LINK_TARGET_UNRESOLVED`）。
  5. **索引与文件一一对应**：`index.yaml` 列出的 `file` 与同目录分区 YAML 文件严格一一对应（`TOC_INDEX_FILE_MISMATCH`）。
  6. **EN↔ZH 交叉巡检与日文标签提示（非阻断报告）**：英文目录增删页面时输出中文目录状态对照表；新增分组或修改英文 `group` 显示名时提醒核对 `config/translation/ja-JP-sidebar-labels.json`。

---

## 3. 真实复杂变更端到端走读（页面拆分 + 目录调整 + 301 顺序）

假设需要将旧页 `manage-api-keys` 拆分为 `manage-personal-api-keys` 与 `manage-service-accounts`，并在 `AI Models` 分区下增加一条站内快捷链接指向新页的 `#create-key` 锚点：

1. **阶段 A（预演 PR，1 次原子提交）**：
   - 新增两篇 `cloud-docs/guides/pages/{manage-personal-api-keys,manage-service-accounts}/`；
   - 在 `toc/en/guides/management.yaml` 挂入两篇新页并标 `channel: next`，同时给旧页 `manage-api-keys` 标 `channel: retire-in-next`；
   - 在 `toc/en/guides/ai-models.yaml` 增加 `{ label: Create Key, link: manage-service-accounts#create-key, channel: next }`。
   - **验收**。核对发布收据及实际部署的候选。在 UAT 的 `next` 视图检查新页和快捷入口、旧页隐藏及直接路由。在 `current` 检查旧页仍可访问、新页仍被屏蔽。保留阶段 A 的证据后再推进阶段 B，避免排队合批跳过预演。
2. **阶段 B（发版 PR，1 次原子提交切换）**：
   - 文档负责人提 1 个 PR 在 `toc/` 中将两篇新页恢复为简写一行、去掉快捷链接上的 `channel: next`，同时移除旧页条目与源目录。
   - **验收**。验证新候选的两份视图、旧页移除、快捷链接、日文产物和翻译缓存。若采用 [Feature 绑定](./14-feature-based-release.md)，单独评审声明转正，保留退役页源稿和绑定至清理，快捷链接另行管理。
3. **阶段 C（301 跳转 PR，严守既有先后顺序）**：
   - 待阶段 B 的 `dev` 产物在 Prod 部署完成后，再提 PR 在 `deploy/{en,zh-CN}/nginx.conf` 添加 `location = /docs/manage-api-keys { return 301 /docs/manage-personal-api-keys; }`（切勿早于阶段 B 部署，避免把线上访问者重定向到尚未放开的 `NEXT` 404 页面）。

---

## 4. Shadow Mode 影子比对协议

以下是历史目录迁移的验收方法。`GUIDES_TOC_SOURCE=git` 下旧比对会跳过，无法用切流后的绿色运行补证。发布器的 `GUIDES_PUBLISH_MODE=shadow` 见 第 5.2 节。

1. **导出基线**。例如 `pnpm docs-tooling toc export-feishu --site en --dev-root <dev-checkout> --out <empty-dir>`。中文用 `zh-CN`。从已生成的侧栏与页面清单导出到隔离目录。旧覆写需显式选择 `--include-legacy-overrides`。保留已有中文页的 `publish` 和 `metadata.beta`。
2. **旁路比对 6 项规范化产物**（在 Fetch 组装阶段执行，只读告警不阻断发布）：
   - `guides.sidebar.js`、`guides-byoc.sidebar.js` 与 `releasesSidebar` 的规范化节点树（层级、顺序、`key`、`label`、`icon`、`collapsed`、`link`/`docId`/`href`、`customProps.channel`）；
   - SaaS 与 BYOC 有效发布页面集合（slug 集合与目标归属）；
   - `release-channel-routes.txt`（全部 `NEXT` 路由）与 `release-channel-retired-routes.txt`（全部 `RETIRE-IN-NEXT` 路由）；
   - 所有站内快捷 `link` 节点的解析后 URL（SaaS/BYOC）与锚点；
   - 页面节点与源目录（`shared-docs` / `cloud-docs` / `localized-docs`）的绑定映射；
   - 日文侧边栏标签翻译映射（核对 `config/translation/ja-JP-sidebar-labels.json` 对 `toc/en/guides/` 全部 `key` 的覆盖与构建一致性）。
3. **达标门槛**：连续 **3–5 天**真实生产 Fetch 的 `toc-shadow-diff.json` 差异数为 **0**（期间至少覆盖 1 次真实目录调整或通道切换）。

---

## 5. 工具同步与 Git Guides 自动发布

### 5.1 发布基线与影响范围

[生产发布器](https://github.com/zilliztech/zdoc/blob/4c86a012d8/scripts/docs-workflow/pure-git-guides-publish.js#L348-L375)读取同步后 dev 上的 `generated/guides-publish-state.json`。Schema v1 用全局 `last_published_master_sha` 计算至选定 master 的差异，`sites` 记录各站结果。校验两条分支历史和元数据。文件缺失触发首次双站重建，状态无效或历史分叉时停止。生产路径不使用 `merge-base` 推断已发布版本。

| 改动路径 | 受影响编译范围 | 持锁执行耗时预算（不含排队） |
|---|---|---:|
| `cloud-docs/guides/pages/<id>/**` 或 `shared-docs/guides/pages/<id>/**`（非结构性正文改动） | 优先按受影响页面规划英文 SaaS/BYOC，证据不足时扩大范围并重新校验（`cloud-docs` 图片已在 PR 阶段上云；`shared-docs` 按真实 receipt 预检决定是否拉取上游并校验/条件上传 S3） | **单站热路径目标 ≤ 10 min**（共享上游重建 15–30 min） |
| `localized-docs/zh-CN/guides/pages/<id>/**`（非结构性正文改动） | 仅重编对应 `<id>` 的中文 SaaS/BYOC + 代码语言规范化 + 真实 OSS validator（图片已在 PR 阶段上传阿里云 OSS） | **单站热路径目标 ≤ 10 min**（双站并行/串行 10–15 min） |
| `toc/{en,zh-CN}/guides/*.yaml` | 重算对应站点双侧边栏（含 `releasesSidebar`）、通道路由清单、刷新 `localization-inputs.inventory.json` 及受 `channel`/`targets` 变化的页面 front matter（涉及跨站 `canonicalEnglishTools` 时触发双站验证；增删页目录等结构性变更先走 `sync_tooling`） | **单站目标 ≤ 10 min / 双站 10–15 min** |
| `config/guides/<site>/**` 或 `packages/docs-tooling/**` 编译内核改动 | 重编对应站点的受影响组全量 Guides 页面（按规划器识别的路径和站点决定范围） | **15–30 min** |

> 以上为持锁执行耗时参考预算，正式 SLA 以灰度实测 P50/P95 为准（详见 [TOC-WP4 任务卡](../implementation/tasks/TOC-WP4-single-push-router-and-incremental-publish.md)）。

**中文译页的路径依赖**。英文页和译页的 ID 可以不同。离线纯 Git 增量发布在英文页面的 `page.yaml` 变更后，会重新核对中文发布凭据。继承路径变化的译页随之更新，输入和目标都未变化的页面复用原产物。

> Phase 4 试点中，`releases/features/*.yaml` 变更会触发中英文全量处理。按引用缩小范围仍需通过 [FF-WP1](../implementation/tasks/FF-WP1-feature-release-pilot.md) 的对照验收。

### 5.2 同步、发布与部署边界

[同步工作流](https://github.com/zilliztech/zdoc/blob/4c86a012d8/.github/workflows/sync-master-tooling-to-dev.yml)用一个 `sync` 作业执行以下步骤。实际运行和恢复以 [zdoc 操作手册](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback)为准。

1. **选择版本。** 自动模式下，push 和定时任务进入队列后选择当前 master，允许纳入排队期间合入的提交。手动指定 `tooling_sha` 只做精确同步。发生控制器变化时需新运行。
2. **同步源稿与工具。** 需要同步时，按所有权契约组成候选、重新生成派生产物、验证精确提交、通过 PR 合入 dev 并核对双亲。无需同步时也要确认 dev 没有变化。`guides-only`、`tooling-only`、`mixed` 和 `noop` 属于后续规划结果。
3. **确认发布方。** `GUIDES_PUBLISH_MODE` 默认为 `fetch`。`shadow` 保留 Fetch 的 Guides 写权并验证 Git 候选，工具同步仍可写入 dev。`git` 让同步工作流发布 Guides，Fetch 对 dev 的 `all` 发布仅覆盖 Reference。后两种模式均要求 `GUIDES_TOC_SOURCE=git`。
4. **生成和验证。** 需要发布时，在同步后的 dev 基线上计算第 5.1 节的差异。核对本地化输入清单、受影响站点侧栏、正文及路由。英文构建包括日文。检查链接报告并保留独立英文检查点 `docs(guides): publish fetched content`。中英文生成提交一次快进推送，工具同步与产物发布可分别成功或失败。
5. **核实交付。** 将 `publication.json` 关联至正确的运行、尝试次数、目标提交和站点提交。仅状态更新不能证明正文已交付。日文派发、中文翻译、Jenkins UAT 与生产部署分别核验。旧方案与待验证目标见 [WP4](../implementation/tasks/TOC-WP4-single-push-router-and-incremental-publish.md)。

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 触发条件 | 预期行为与恢复路径 |
|---|---|---|
| **同步成功后发布验证失败** | 生成或站点验证在推送前失败 | dev 可能已有同步合并提交。核对上次成功水位，通过受审 PR 修复，下次 push 或定时同步重算未发布范围 |
| **Shadow Mode 出现非零 Diff** | 有人在飞书表格改了顺序/标题但未同步更新 `toc/`（或导出规则遗漏边界） | 旁路报告精准指出差异节点与字段（含 `key`/`icon`/`releasesSidebar`），不阻断现网发布；补齐导出脚本或同步 YAML 后重测连续 3–5 天 0-diff |
| **发布器需要回退** | Git 发布异常，已确认远端状态 | 先排空生产队列，由发布负责人恢复 `GUIDES_PUBLISH_MODE=fetch`，保持 Git TOC。验证正常 Fetch 提交和两站 UAT，回切前对账并重做 shadow |
| **`RETIRE-IN-NEXT` 节点仍含块级通道差异** | 作者同时给即将下线的旧页加了 `<NextChannel>` 修改 | `toc-validate` 在 PR 阶段报 `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL` 直接拦截 |
| **`REMOTE_STATE_UNKNOWN`** | 推送超时或远端结果不明 | 停止继续写入，核实远端祖先、候选和收据。禁止强推、重置或盲目重试。不得假设已有跨运行自动熔断 |
| **切流后有人误尝试编辑只读 Bitable** | 飞书权限已降为只读归档 | 编辑被飞书权限层拦截，不再产生双写分叉 |

### 6.2 统一错误码目录

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `TOC_INDEX_FILE_MISMATCH` | PR 校验 / 构建 | `index.yaml` 引用的分区文件不存在，或目录下存在未被 `index.yaml` 引用的游离 YAML 文件 |
| `TOC_PAGE_NOT_FOUND` | PR 校验 / 构建 | 页面节点引用的 `page` 在对应站点合法源目录中不存在 |
| `TOC_PAGE_AMBIGUOUS_OWNER` | PR 校验 / 构建 | 同一个 `page` 同时存在于 `shared-docs` 与 `cloud-docs` |
| `TOC_TARGET_EXCEEDS_PAGE` | PR 校验 / 构建 | 页面节点显式声明的 `targets` 超出该页解析后的发布手册集合 |
| `TOC_ORPHAN_PAGE` | PR 校验 / 构建 | 源目录存在页面但未在 `toc/` 挂入且未声明 `unlisted: true`（`retired_by` 旧页保留挂载用于归属检查） |
| `TOC_DUPLICATE_SLUG` | PR 校验 / 构建 | 同站点同手册同有效通道下出现重复 `slug`（含同一页面在 `toc/` 重复挂作页面归属位） |
| `TOC_LINK_TARGET_UNRESOLVED` | PR 校验 / 构建 | 站内快捷 `link` 指向的目标 `<page-id>` 或 `#anchor` 不存在 |
| `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL` | PR 校验 / 构建 | 有效通道为 `retire-in-next` 的页面包含 `<NextChannel>`、`<Feature>` 或通道代码指令 |
| `TOC_SHADOW_DIFF_NONZERO` | Shadow Mode 旁路 | Git `toc/` 与 Bitable 生成产物存在结构、`key`、路由或日文标签差异 |

---

## 7. 退役验收场景与治理决策

下表列出目标。逐项结论见[实施计划](../implementation/git-toc-and-feishu-retirement.md)，不能据此推断所有场景都已验收。

### 7.1 Phase 3 6 类核心验收场景

| 验收场景 | 通过条件 |
|---|---|
| **1. Shadow Mode 连续 0-diff** | EN 与 ZH 两站连续 3–5 天真实生产 Fetch 的 6 项规范化对比结果全部为 0 差异（含双侧边栏、`releasesSidebar`、分类 `key`、站内/跨手册 `link`、通道路由清单与 `ja-JP` 标签映射） |
| **2. 单 PR 新增页面与挂目录** | 同一 PR 提交正文与 `toc/` 节点，孤儿页/目标越界/重名 slug/断链静态拦截生效，合入后自动编译并同步刷新 `localization-inputs.inventory.json` 写入 `dev` |
| **3. 原子页面拆分、侧边栏重构与模块改名** | 预演期 UAT/Prod 双视图严格隔离；单 PR 原子放开新页并移除旧页；重命名分区 `group`/文件不改 `key` 不挪磁盘文件、不丢 `ja-JP` 标签 |
| **4. 单一入口分流、并发合批与 `ja-JP` 触发** | 连续合入多个文档 PR 在锁内消费最新 `origin/master` HEAD 实现合批压缩（单站热路径持锁执行目标 ≤ 10 分钟，双站/重建分级设预算，排队与执行耗时分开统计）；混合 PR、结构性增删与纯 Nginx/工具 PR 分流无竞态；英文检查点与纯删页对账正确衔接 `ja-JP` 翻译与 `publish-translation.yml` |
| **5. 零飞书凭证全站发布、`shared-docs` 适配与隔离回放** | 移除 Guides 工作流全部飞书凭证后，通过 `shared-docs-promote-guides`（无飞书快照/`record_id`）、全站构建、隔离 bare remote 回放与真实发布 |
| **6. 跨系统零回归** | `ja-JP` 翻译输入清单、`zh-CN` 08:00 增量翻译、`shared-guides-update` 上游更新与 SDK Reference（`python`/`java`/`go`/`cpp`）均零回归 |

### 7.2 已确认治理决策（Locked Decisions）

| 决策项 | 已确认方案 | 落地要点 |
|---|---|---|
| **1. 合并自动发布是否加延迟防抖** | **方案 A：不加人工等待，走串行队列自动合批** | 不额外防抖，进入共享队列后的等待时间单列。取得执行权后可合批 |
| **2. 源目录中未挂目录的页面处理** | **方案 A：目录显式登记 + 禁静默孤儿文件** | 暂不产出路由的页面在 `toc/` 标记 `status: hidden`；仅极少数落地页例外允许 `unlisted: true` |
| **3. 切流后的飞书 Bitable 保留窗** | **方案 A：只读归档保留 1–2 周回退窗** | 切流后收回 Bitable 写权限并保留 1–2 周可配置回退开关，观察和回退验证通过后评估 WP5 清理 |
| **4. 日文侧边栏标签翻译衔接** | **稳定 `key` + 纳入 `TOC-WP2` Shadow Mode 同步校验** | 分类显式保留 `category:tutorials/...` 稳定 `key`（改 `label` 不改 `key`），全量核验 `ja-JP-sidebar-labels.json` |

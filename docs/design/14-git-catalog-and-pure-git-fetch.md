# 14 Git 目录、飞书退役与纯 Git 发布

本篇定义 Phase 3 的完整技术实现与验收契约：EN/ZH 独立声明式目录树（`catalog/{en,zh-CN}/guides/`）Schema 与历史补丁收编、Shadow Mode 影子比对协议、飞书 Guides 多维表格四步零停机退役流程，以及纯 Git 增量自动发布与 `master → dev` 融合架构。

对应产品需求见 [Phase 3 产品需求：Git 目录管理、飞书多维表格退役与纯 Git 自动发布](../prd/git-catalog-and-feishu-retirement.md)；前置依赖见 [12 Cloud-only 文档源码](./12-cloud-only-guides.md) 与 [13 全局按特性发布](./13-feature-based-release.md)。

**参与方**：zdoc 目录编译与校验工具、zdoc Fetch / 发布工作流、`sync-master-tooling-to-dev.yml`、`packages/site-config`。

**状态**：核心决策已确认（2026-12-07）。

---

## 1. 生产准入、仓库布局与权限边界

### 1.1 生产准入硬约束

1. **目录所有权与权限**：`catalog/{en,zh-CN}/guides/**` 位于 `zdoc` `master`（不在 `deploy/contracts/master-tooling-sync.json` 的 `devOwnedPaths` 内），通过 `CODEOWNERS` 由 `@zilliztech/techcomms` 审批；涉及顶层分区增删（`index.yaml`）或整页通道切换建议由文档负责人复核。
2. **串行队列铁律**：纯 Git 自动发布与既有 `sync-master-tooling-to-dev.yml`、`fetch-docs.yml`、`publish-translation.yml` 继续共用唯一生产写锁 `concurrency: { group: docs-production-dev, queue: max }`，可复用子工作流严禁重复申请该锁；遇 `REMOTE_STATE_UNKNOWN` 一律安全停机核实，禁止强推或盲目重试。
3. **与 SDK Reference 严格解耦**：清理飞书 Guides 依赖时，保留 `config/lark-docs.config.ts` 中 `python`/`java`/`go`/`cpp` 的最小 Lark Drive 路径，Guides 独立在**零飞书 API 凭证**下完成构建与发布。

### 1.2 `master:catalog/` 分表式 YAML 目录布局

英文（原 9 张表 / 512 条导航记录）与中文（原 8 张表 / 436 条导航记录）各自维护独立目录树，按顶层分区拆文件以避免多人改目录合并冲突：

```text
zdoc (master)
└── catalog/
    ├── en/guides/
    │   ├── index.yaml              # 顶层分区顺序与侧边栏根配置
    │   ├── get-started.yaml        # Get Started
    │   ├── development.yaml        # Development
    │   ├── management.yaml         # Management
    │   ├── deployment.yaml         # Deployment
    │   ├── tools.yaml              # Tools
    │   ├── architecture.yaml       # Architecture
    │   ├── ai-models.yaml          # AI Models
    │   ├── solution.yaml           # Solution
    │   └── client-libraries.yaml   # Client Libraries
    └── zh-CN/guides/
        ├── index.yaml              # 中文 8 个分区顺序（收编原 guides-layout.ts 的 Tools 插槽逻辑）
        ├── get-started.yaml        # 从这里开始
        ├── development.yaml        # 开发指南
        ├── management.yaml         # 运维指南
        ├── tools.yaml              # 工具
        ├── architecture.yaml       # 产品架构
        ├── ai-models.yaml          # AI 模型
        ├── solution.yaml           # 解决方案
        └── client-libraries.yaml   # 客户端参考
```

---

## 2. Catalog YAML Schema 与历史补丁收编

### 2.1 `index.yaml`

```yaml
schema_version: 1
site: en                            # en | zh-CN
manual: guides
sections:
  - { file: get-started.yaml,      id: get-started,      label: Get Started }
  - { file: development.yaml,      id: development,      label: Development }
  - { file: management.yaml,       id: management,       label: Management }
  - { file: deployment.yaml,       id: deployment,       label: Deployment }
  - { file: tools.yaml,            id: tools,            label: Tools }
  - { file: architecture.yaml,     id: architecture,     label: Architecture }
  - { file: ai-models.yaml,        id: ai-models,        label: AI Models }
  - { file: solution.yaml,         id: solution,         label: Solution }
  - { file: client-libraries.yaml, id: client-libraries, label: Client Libraries }
```

### 2.2 分区节点契约（100% 覆写 `guidesBaseRecordSemantics.js` 4 类节点）

与 `zdoc` 全仓目标命名保持一致：产品过滤与目录目标统一使用 **`saas`**（对应 `guides`）与 **`paas`**（对应 `guides-byoc`），不使用 `byoc` 作为目标枚举值。同时确立**单一真相源**原则，消除目录与 `page.yaml` 的双写漂移：

- **`canonical` 节点**：默认发布手册与 `beta` 标签**直接继承页面 `page.yaml`**（`publish` 与 `metadata.beta`），不在 `catalog/` 重复填写 `beta`；仅当需要收窄某导航入口所属手册时，可选填 `targets: [saas]` 或 `targets: [paas]`（CI 强校验必须为 `page.yaml` `publish` 集合的子集，违反报 `CATALOG_TARGET_EXCEEDS_PAGE`）。
- **`section` / `ref` / `link` 节点**：无 `page.yaml`，默认归属双手册 `[saas, paas]`，仅单手册可见时显式声明 `targets`。
- **隐藏态命名**：暂不产出路由的已登记条目使用 `status: hidden`（默认 `publish` 可省略；**不使用 `draft`**，避免与飞书 `guidesBaseRecordSemantics.js` 中 `PUBLISHABLE_PROGRESS` 将 `draft` 视为可发布的历史语义撞车）。

```yaml
schema_version: 1
items:
  # 1. canonical：正文页（按 page 自动解析到 shared-docs / cloud-docs / localized-docs，不再填 GitHub URL）
  - type: canonical
    page: delete-entities
    label: Delete Entities                  # 可选：缺省取页面 title
    # targets: [saas]                       # 可选：缺省继承 page.yaml publish；仅需收窄入口时显式指定（saas | paas）
    # status: hidden                        # 可选：publish（默认，可省）| hidden（已登记但暂不产出路由）
    # channel: current                      # 可选显式通道：current | next | retire-in-next（与 feature/retired_by 互斥）
    # feature: service-account              # 可选：绑定 releases/features/<id>.yaml，自动推导 next/current
    # retired_by: service-account           # 可选：绑定特性 ID，特性为 next 时输出 retire-in-next，升 current 后移除

  # 2. section：导航分组目录（支持嵌套 items；targets 缺省为 [saas, paas]）
  - type: section
    id: access-control
    label: Access Control
    items:
      - { type: canonical, page: access-control-overview }
      - { type: canonical, page: platform-privileges }
      - { type: canonical, page: service-accounts-v2,    feature: service-account }
      - { type: canonical, page: custom-api-keys-legacy, retired_by: service-account }

  # 3. ref：站内跨目录/锚点引用（PR 阶段强校验目标页与锚点存在）
  - type: ref
    ref_page: filtered-search
    anchor: iterative-filtering             # 可选
    label: Iterative Filtering

  # 4. link：外链或跨手册入口
  - type: link
    label: Python
    href: /reference/python/python
    targets: [saas, paas]                   # 可选，默认 [saas, paas]
```

### 2.3 历史补丁收编与契约清理映射

| 既有历史文件 | 原职责 | Phase 3 收编与清理方式 |
|---|---|---|
| `sidebar-overrides/en/guides.json` & `guides-byoc.json` | 事后覆写英文飞书侧边栏顺序、label 或隐藏项（现网位于 `master-tooling-sync.json` 的 `devOwnedPaths`） | `catalog export-feishu` 导出时一次性折叠进 `catalog/en/guides/*.yaml`；Step 4 删除文件并更新 `deploy/contracts/master-tooling-sync.json` |
| `packages/docs-tooling/src/lark/meta/sidebarLables.json` | 7 篇英文文档的硬编码侧边栏标题覆写 | 导出时折叠为对应 `canonical` 节点的 `label`；Step 4 清理删除 |
| `packages/site-config/src/sidebars/zh-CN/guides-layout.ts` | 删除中文飞书侧边栏里的薄壳“工具”槽位并在第 4 位硬插 Tools 片段 | 在 `catalog/zh-CN/guides/index.yaml` 与 `tools.yaml` 直接声明最终结构；Step 4 移除硬编码补丁 |
| `deploy/contracts/master-tooling-sync.json` | 声明 `devOwnedPaths`（含 `sidebar-overrides/en` 与 `lark/meta/{assembly,reports,snapshots}`） | Step 4 同步收窄/移除已退役的 Guides 覆盖与飞书快照路径，保持 `master`/`dev` 所有权契约与实际文件一致 |

### 2.4 通道推导与 PR 门禁（`catalog-validate`）

- **通道互斥**：同一节点禁止同时手写 `channel` 与 `feature`/`retired_by`（`CATALOG_CHANNEL_AMBIGUOUS`）。
- **特性联动推导**（读取 `releases/features/<id>.yaml`）：
  - `feature: X`：`X.stage == next` → 有效通道 `next`；`X.stage == current` → `current`。
  - `retired_by: X`：`X.stage == next` → 有效通道 `retire-in-next`；`X.stage == current` → 自动从站点与导航移除（并在校验日志提醒运行 `cleanup-feature` 清理该节点）。
  - 有效通道为 `retire-in-next` 的页面禁止包含 `<Feature>` 或 `<NextChannel>` 块级通道差异（`RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`）。
- **全局完整性检查**：
  1. 来源唯一性：每个 `canonical.page` 在对应站点合法源目录中有且仅有 1 个所有者（英文：`shared-docs` XOR `cloud-docs`；中文：`localized-docs`）。
  2. 目标子集校验：`canonical.targets` 若显式声明，必须是该页 `page.yaml` `publish` 集合的子集（`CATALOG_TARGET_EXCEEDS_PAGE`）。
  3. 孤儿页与死引用：目录指向不存在的 `page` 报 `CATALOG_PAGE_NOT_FOUND`；源目录存在但未挂目录（且未显式标 `unlisted: true`）报 `CATALOG_ORPHAN_PAGE`。
  4. 路由唯一与 `ref` 锚点：同站点同手册同有效通道下禁止重复 `slug`；所有 `ref` 的目标页与 `#anchor` 须实测存在。
  5. **EN↔ZH 交叉巡检（非阻断报告）**：英文目录增删页面时，在 PR Summary 输出中文目录状态对照表（已挂目录 / 仅英文 / 待中文登记）。

---

## 3. 真实复杂变更端到端走读（页面拆分 + 目录调整 + 301 顺序）

假设需要将旧页 `manage-api-keys` 拆分为 `manage-personal-api-keys` 与 `manage-service-accounts`，并在 `AI Models` 分区下增加一条 `ref` 指向新页的 `#create-key` 锚点：

1. **阶段 A（预演 PR，1 次原子提交）**：
   - 新增两篇 `cloud-docs/guides/pages/{manage-personal-api-keys,manage-service-accounts}/`；
   - 在 `catalog/en/guides/management.yaml` 挂入两篇新页并绑定 `feature: service-account`，同时给旧页 `manage-api-keys` 加上 `retired_by: service-account`；
   - 在 `catalog/en/guides/ai-models.yaml` 增加 `type: ref, ref_page: manage-service-accounts, anchor: create-key, feature: service-account`。
   - **效果**：合入后数分钟内自动发布到 `dev`：UAT（`next`）完整呈现拆分后的新目录与新 `ref` 入口、隐藏旧页；Prod（`current`）100% 保持原样，且新页面自动进入 `release-channel-routes.txt` 屏蔽。
2. **阶段 B（发版 PR，1 行配置原子切换）**：
   - 文档负责人在 `releases/features/service-account.yaml` 将 `stage` 改为 `current`。
   - **效果**：单次纯 Git 增量发布同步删除旧页路由并放开两篇新页与 `ref` 入口，彻底根除飞书时代“改两步中间撞 Fetch 产生坏站”的历史事故。
3. **阶段 C（301 跳转 PR，严守既有先后顺序）**：
   - 待阶段 B 的 `dev` 产物在 Prod 部署完成后，再提 PR 在 `deploy/{en,zh-CN}/nginx.conf` 添加 `location = /docs/manage-api-keys { return 301 /docs/manage-personal-api-keys; }`（切勿早于阶段 B 部署，避免把线上访问者重定向到尚未放开的 `NEXT` 404 页面）。
4. **阶段 D（事后清理 PR）**：
   - 运行 `pnpm docs-tooling features cleanup service-account` 折叠正文与目录中的旧 `retired_by` 条目、删除 `releases/features/service-account.yaml` 并校验输出 100% 等价。

---

## 4. Shadow Mode 影子比对协议

在 Phase 2 Wave 2 期间即可启动 Shadow Mode 提前排雷：

1. **导出基线**：`pnpm docs-tooling catalog export-feishu --site <en|zh-CN>` 从 `origin/dev` Bitable 快照 + 英文 `sidebar-overrides/en/guides*.json` + `lark/meta/sidebarLables.json` + 中文 `guides-layout.ts` 生成初始 `catalog/` YAML。
2. **旁路比对 6 项规范化产物**（在 Fetch 组装阶段执行，只读告警不阻断发布）：
   - `guides.sidebar.js` 与 `guides-byoc.sidebar.js` 的规范化节点树（层级、顺序、label、docId / href、`customProps.channel`）；
   - SaaS 与 BYOC 有效发布页面集合（slug 集合与目标归属）；
   - `release-channel-routes.txt`（全部 `NEXT` 路由）与 `release-channel-retired-routes.txt`（全部 `RETIRE-IN-NEXT` 路由）；
   - 所有 `ref` 节点的解析后 URL 与锚点；
   - `canonical` 页面与源目录（`shared-docs` / `cloud-docs` / `localized-docs`）的绑定映射；
   - 日文侧边栏标签翻译映射（核对 `config/translation/ja-JP-sidebar-labels.json` 对 `catalog/en/guides/` 全部标签的覆盖与构建一致性）。
3. **达标门槛**：连续 **3–5 天**真实生产 Fetch 的 `catalog-shadow-diff.json` 差异数为 **0**（期间至少覆盖 1 次真实目录调整或通道切换）。

---

## 5. 纯 Git 增量自动发布与 `master → dev` 融合架构

### 5.1 依赖图驱动的精准增量计算

以 `dev` 上记录的 `last_published_master_sha` 与当前最新 `origin/master` HEAD 做 `git diff --name-only`，按受影响面最小化重编（取代现网需人工传入飞书 URL 的 `fetch-guides-requested.yml` 与全量表分片 `_render-guides-table.yml`）：

| 改动路径 | 受影响编译范围 | 预计耗时 |
|---|---|---:|
| `cloud-docs/guides/pages/<id>/**` 或 `shared-docs/guides/pages/<id>/**` | 仅重编对应 `<id>` 的英文 SaaS/BYOC + 增量图片上传 + 增量链接校验 | **3–5 min** |
| `localized-docs/zh-CN/guides/pages/<id>/**` | 仅重编对应 `<id>` 的中文 SaaS/BYOC + 增量 OSS 图片上传 + 校验 | **3–5 min** |
| `catalog/{en,zh-CN}/guides/*.yaml` | 重算对应站点双侧边栏、通道路由清单及受 `channel`/`targets` 变化的页面 front matter | **4–6 min** |
| `releases/features/*.yaml` | 扫描引用了阶段变化特性 ID 的全部 EN/ZH 页面与目录节点，仅重编受影响集合 | **4–8 min** |
| `config/guides/<site>/**`（`Variables.json` / `fragments/` / `product-names.yaml`）或编译工具代码 | 重编对应站点的受影响组全量 Guides 页面（安全兜底） | **8–12 min** |

### 5.2 并发合批与 `sync-master-tooling-to-dev.yml` 路径分流

消除 Phase 1/2 的“先 `sync` 同步源码、再等 `fetch` 编译”两段冗余：

| `master` 合入 PR 改动类型 | 触发流程 | 动作 |
|---|---|---|
| **仅文档/目录/特性/手册变量**（`config/guides/`、`shared-docs/`、`cloud-docs/`、`localized-docs/`、`catalog/`、`releases/`） | 纯 Git 增量发布工作流（`docs-production-dev` 串行锁） | 一次拉取最新 `origin/master` HEAD（并发合批）→ 增量编译 `content/` + `generated/` + 合并 `master` SHA → 站点校验 → 原子写入 `dev` |
| **仅工具/前端/配置**（未动上述文档源） | 既有 `sync-master-tooling-to-dev.yml` | 照常走工具同步与站点验证 PR 合入 `dev` |
| **混合改动（工具 + 文档）** | 融合路径（按安全兜底重编受影响组） | 合并工具提交的同时重编受影响文档并验证站点，一次原子写入 `dev` |

- **并发合批机制（已确认：方案 A，不加延迟防抖）**：排队等待 `docs-production-dev` 锁的任务在真正获取锁启动时，统一解析**当前最新 `origin/master` HEAD** 而非事件触发时的旧 SHA；5 分钟内连合 5 个 PR 最多执行 2 次发布（第 1 个零等待立即跑，后 4 个自动合批为 1 次）。
- **低频兜底与退役清单**：保留每日 1 次定时巡检（校验 `master` 源与 `dev` 发布凭据一致性，并继续触发未迁离 Lark Drive 的 SDK Reference）；Step 3 稳定后退役 `_render-guides-table.yml` 与 `fetch-guides-requested.yml`；`shared-guides-update.yml` 与 `translate-zh-guides.yml` 产出的 PR 合入 `master` 后自动享受数分钟内上 UAT 的快速发布。

---

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 触发条件 | 预期行为与恢复路径 |
|---|---|---|
| **并发合批期间某次发布失败** | 连合 PR #1/#2/#3，合批构建时 PR #2 引入编译或站点错误 | 本次发布原子中止，`dev` 停在上一稳定 SHA 并保留 `last_published_master_sha`；修复 PR #4 合入后，下一次发布自动覆盖 `#1..#4` 全部增量 diff 一次性恢复 |
| **Shadow Mode 出现非零 Diff** | 有人在飞书表格改了顺序/标题但未同步更新 `catalog/`（或导出规则遗漏边界） | 旁路报告精准指出差异节点与字段，不阻断现网发布；补齐导出脚本或同步 YAML 后重测连续 3–5 天 0-diff |
| **切流 Step 2 后突发严重异常需紧急回退** | 切至 `GUIDES_CATALOG_SOURCE=git` 后 1–2 周过渡窗内出现未预见故障 | 若确认 `dev` 需回退，先查清无在途写任务，将变量切回 `feishu` 并解冻只读 Bitable（切回前须补齐过渡窗内的目录增量）；超 2 周并进入 Step 4 后统一用 Git `revert` 回滚 |
| **`RETIRE-IN-NEXT` 节点仍含块级通道差异** | 作者同时给即将下线的旧页加了 `<Feature>` 或 `<NextChannel>` 修改 | `catalog-validate` 在 PR 阶段报 `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL` 直接拦截 |
| **写入 `dev` 时出现 `REMOTE_STATE_UNKNOWN`** | Git push 超时或网络中断导致远端状态未知 | 遵循既定安全铁律：立即安全停机告警，严禁强推、重置或盲目重试，人工核实远端后再恢复 |
| **切流后有人误尝试编辑只读 Bitable** | 飞书权限已降为只读归档 | 编辑被飞书权限层拦截，不再产生双写分叉 |

### 6.2 统一错误码目录

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `CATALOG_PAGE_NOT_FOUND` | PR 校验 / 构建 | `canonical` 节点引用的 `page` 在对应站点合法源目录中不存在 |
| `CATALOG_PAGE_AMBIGUOUS_OWNER` | PR 校验 / 构建 | 同一个 `page` 同时存在于 `shared-docs` 与 `cloud-docs` |
| `CATALOG_TARGET_EXCEEDS_PAGE` | PR 校验 / 构建 | `canonical` 节点显式声明的 `targets` 超出其 `page.yaml` 的 `publish` 手册集合 |
| `CATALOG_ORPHAN_PAGE` | PR 校验 / 构建 | 源目录存在页面但未在 `catalog/` 挂入且未声明 `unlisted: true` |
| `CATALOG_DUPLICATE_SLUG` | PR 校验 / 构建 | 同站点同手册同有效通道下出现重复 `slug` |
| `CATALOG_CHANNEL_AMBIGUOUS` | PR 校验 / 构建 | 同一节点同时手写 `channel` 与 `feature`/`retired_by` |
| `CATALOG_REF_TARGET_UNRESOLVED` | PR 校验 / 构建 | `ref` 节点指向的目标 `ref_page` 或 `#anchor` 不存在 |
| `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL` | PR 校验 / 构建 | 有效通道为 `retire-in-next` 的页面包含 `<Feature>` 或 `<NextChannel>` 块 |
| `CATALOG_SHADOW_DIFF_NONZERO` | Shadow Mode 旁路 | Git Catalog 与 Bitable 生成产物存在结构、路由或日文标签差异 |

---

## 7. 四步退役验收场景与已确认治理决策

### 7.1 Phase 3 6 类核心验收场景

| 验收场景 | 通过条件 |
|---|---|
| **1. Shadow Mode 连续 0-diff** | EN 与 ZH 两站连续 3–5 天真实生产 Fetch 的 6 项规范化对比结果全部为 0 差异（含双侧边栏、所有 `ref`/`link`、通道路由清单与 `ja-JP` 侧边栏标签映射） |
| **2. 单 PR 新增页面与挂目录** | 同一 PR 提交正文与 `catalog/` 节点，孤儿页/目标越界/重名 slug/断链静态拦截生效，合入后自动编译并写入 `dev` |
| **3. 原子页面拆分 + `releases/features/<id>.yaml` 上线** | 预演期 UAT/Prod 双视图严格隔离；特性 YAML 单行切 `current` 一次完成新页放开与旧页移除，无中间坏态 |
| **4. 并发合批与耗时达标** | 连续合入 3–5 个文档 PR，自动合批为 ≤ 2 次执行，单次典型增量发布写入 `dev` 耗时 ≤ 10 分钟；模拟中间 PR 失败后由修复 PR 完整自愈 |
| **5. 零飞书凭证全站发布与隔离回放** | 移除 Guides 工作流全部 `APP_ID`/`APP_SECRET`/`SPACE_ID` 后，通过全站构建、隔离 bare remote 回放与真实发布 |
| **6. 跨系统零回归** | `ja-JP` 翻译输入清单、`zh-CN` 08:00 增量翻译、`shared-guides-update` 上游更新与 SDK Reference（`python`/`java`/`go`/`cpp`）均零回归 |

### 7.2 已确认治理决策（Locked Decisions）

| 决策项 | 已确认方案 | 落地要点 |
|---|---|---|
| **1. 合并自动发布是否加延迟防抖** | **方案 A：不加人工等待，走串行队列自动合批** | 首 PR 零等待启动，排队期间新合入的 PR 自动合批消费最新 `origin/master` HEAD |
| **2. 源目录中未挂目录的页面处理** | **方案 A：目录显式登记 + 禁静默孤儿文件** | 暂不产出路由的页面在 `catalog/` 标记 `status: hidden` 或走 `feature`；仅极少数落地页例外允许 `unlisted: true` |
| **3. 切流后的飞书 Bitable 保留窗** | **方案 A：只读归档保留 1–2 周回退窗** | 切流后收回 Bitable 写权限并保留 1–2 周可配置回退开关，稳定后进入 Step 4 清理 |
| **4. 日文侧边栏标签翻译衔接** | **纳入 `CAT-WP2` Shadow Mode 同步校验** | 同步核验 `config/translation/ja-JP-sidebar-labels.json` 与 `catalog/en/guides/` 全部标签映射完整性 |

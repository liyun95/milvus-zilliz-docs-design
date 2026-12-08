# 14 按特性发布（Feature-based Release）

本篇定义 Phase 4 的技术实现与验收契约：在 Phase 2（Cloud-only 上 Git）与 Phase 3（`toc/` 上 Git 与纯 Git 自动发布）均已完备的底座上，一次性交付完整版按特性发布能力——涵盖特性注册目录（`releases/features/<feature-id>.yaml`）、唯一外层 JSX 标签 `<Feature>` 与表格整行替换、投影引擎、线上 Hotfix 哈希检测、`cleanup-feature` 字节等价清理 CLI、存量 `<NextChannel>` 一键转换 CLI，以及与 `toc/` 和 `localized-docs`（恪守[设计 11](./11-zh-cn-translation-pipeline.md) 边界）的联动规则。

对应产品需求见 [Phase 4 产品需求：按特性发布](../prd/feature-based-release.md)；前置依赖见 [12 Cloud-only 文档源码](./12-cloud-only-guides.md) 与 [13 Git 目录（`toc/`）与纯 Git 发布](./13-git-toc-and-pure-git-fetch.md)。

**参与方**：zdoc 公共特性内核（`packages/docs-tooling/src/features/`）、`cloud-docs`、`localized-docs`、`toc/`、纯 Git 增量发布依赖图。

**状态**：已完成跨阶段源码核验与 P0/P1 加固（2026-12-08）。

---

## 1. 架构定位、解耦边界与模块布局

### 1.1 单一真相源与 `shared-docs` 解耦边界（路线 1 + 选项 A）

`releases/features/` 位于 `zdoc` `master` 顶层（不在 `devOwnedPaths` 内），专注管理 **Zilliz Cloud 自身可控的正文与 `toc/` 整页可见性**，与 `shared-docs` 上游 Milvus 版本线严格解耦：

| 作用对象 | 控制方式 | 实现接入点 |
|---|---|---|
| `cloud-docs/guides/pages/*/source.md` | **段落级 `<Feature>` + 表格整行** | 直接将 Phase 2 的 `projectCurrentNext` 替换为 `features/project.ts` 投影出 `current` / `next`，下游 `filter.ts` → `md2md` → `site` → `merge` 零重构复用 |
| `localized-docs/zh-CN/guides/`（`mode: incremental` 英译中） | **消费 `dev` 英文成品 + 自动拆壳** | 恪守设计 11 不变量（不读 `master` 英文源稿、不强求手写 `<Feature>`）；单特性复用既有 `localized-docs/core/handoff/promote.ts`，同页多特性（发 A 留 B）增强 `diff.ts` 复用已有中文 `next` 译文防重译 |
| `localized-docs/zh-CN/guides/`（`mode: zh_only` 与 `bilingual_sync: true`） | **段落级 `<Feature>` + 表格整行** | 编译前调用 `features/project.ts`（按 `sites` 过滤中国站适用性），装配后由 `FF-WP3` 接入 `shared-docs/core/merge`（`mergeMarkdown`）合并双路，清理时由 `cleanup-feature` 统一折叠 |
| `toc/{en,zh-CN}/guides/*.yaml` | **整页级 `feature` / `retired_by`** | 任意页面（含 `cloud-docs` 与新增 `shared-docs` 页）均可在 `toc/` 绑定特性 ID（与手写 `channel` 互斥），随特性状态原子控制整页 `next` / `current` / `retire-in-next` |
| `shared-docs/guides/pages/*/`（`lock.yaml` 与 `cloud-*.md`） | **Phase 4 不侵入、原样沿用** | 上游 Milvus 版本滞后（如 3.0.6 → 3.0.7）继续纯粹走 `lock.yaml` + WP13 Promote（Phase 3 已将其适配层脱离飞书快照）；Phase 4 不改动 `shared-docs` 核心编译、`lock.yaml` 与 `cloud-*.md` |

### 1.2 分级审批权限（已确认：方案 A）

- **新增 `stage: next` 特性文件**：由文档团队 `@zilliztech/techcomms` 审批合入（不卡日常开发立项）；
- **变更 `stage: next → current`、或删除特性文件**：由**文档负责人**（独立 `CODEOWNERS` 或工作流权限门禁）审批，防止普通内容 PR 误把未上线特性推进 Prod。

### 1.3 代码模块布局

```text
packages/docs-tooling/src/features/         # 纯计算公共内核（零 lark/ 与网络依赖）
├── schema.ts                               # 解析 releases/features/*.yaml，校验 DAG 无环与依赖阶段
├── parser.ts                               # 解析唯一外层标签 <Feature>（含 <Current>/<Next> 与表格整行/同表冲突校验）
├── project.ts                              # 按站点激活集合投影为纯净 current.md / next.md
├── hotfix.ts                               # 按 section anchor + <Next> 相似度配对对比 base/head SHA-256，输出待发提醒
├── migrate.ts                              # features migrate-legacy-next：存量 <NextChannel> 零漂移转换 CLI
└── cleanup.ts                              # features cleanup：源码与 toc/ 折叠、depends_on 重绑定、删特性 YAML 与字节等价验证
```

---

## 2. 特性清单契约：`releases/features/<feature-id>.yaml`

采用**一特性一文件**，只保存当前活跃在途（`next` 或刚 `current` 尚未跑清理）的特性；清理完成后直接删除对应文件，无需维护特性与版本号映射，无需冗余 `owner` 字段（作者追溯交由 Git 历史），也不耦合 `shared-docs` 的 `lock.yaml`。

```yaml
# releases/features/service-account.yaml
schema_version: 1
id: service-account                                        # 必填：须与文件名（去 .yaml）严格一致，小写连字符
stage: next                                                # 必填：next（仅 UAT）| current（UAT 与 Prod 一致，待清理）
summary: "Replace Custom API Key with Service Account"     # 必填：英文简述，用于 PR 报告与发布记录

# 以下字段均为按需可选（不需要时省略）：
depends_on: []                                             # 可选：同段/同表前置依赖的特性 ID 列表
sites: [en, zh-CN]                                         # 可选：默认全站 [en, zh-CN]；单站特性可仅列 [en] 或 [zh-CN]
```

**合法性不变量**：
- **文件名与 `id` 一致**：`releases/features/<id>.yaml` 的文件名必须与文件内 `id` 完全一致（`FEATURE_ID_FILENAME_MISMATCH`）。
- **依赖无环且阶段合法**：`depends_on` 构成严格 DAG（`FEATURE_DEPENDENCY_CYCLE`）；若 `B.depends_on` 含 `A`，禁止 `B.stage == current` 而 `A.stage == next`（`FEATURE_DEPENDENCY_ORDER_INVALID`）。
- **无死引用**：一旦 `<id>.yaml` 被删除（撤回或清理退场），全仓所有 `cloud-docs/`、`localized-docs/`、`toc/` 必须 **0 引用**该 `id`，否则报 `FEATURE_UNKNOWN_ID` 拦截。
- **`sites` 作用边界**：`sites: [en]` 仅约束 `master` 源码层的 `<Feature>` / `toc/` 校验与投影（绝不向 `dev` 编译态 MDX 的 `<NextChannel>` 注入特性属性），日常英译中管线仍照常消费 `dev` 英文成品。
- **存量过渡特性**：允许存在 `releases/features/legacy-next.yaml` 承接存量 `<NextChannel>` 转换时暂未归类的块，随日常发版逐步拆分清零后删除（已确认：方案 A）。

---

## 3. 唯一外层标签 `<Feature>` 语法与 `toc/` 整页绑定

### 3.1 四种受限正文形式（pre-`md2md` 投影消解）

所有特性标签在 **pre-`md2md` 阶段**解析并完全投影消解（跳过 fenced code blocks 与行内 code spans），绝不残留到最终 MDX。全站只使用**唯一外层标签 `<Feature id="...">`**，通过内部是否包含 `<Current>` / `<Next>` 子块区分单分支增删与双分支替换：

1. **特性新增**（直接写正文，不含 `<Current>` / `<Next>`）：
   ```mdx
   <Feature id="service-account">
   An organization service account can be assigned roles in selected projects.
   </Feature>
   ```
2. **特性移除**（`action="remove"`，禁止含 `<Current>` / `<Next>`）：
   ```mdx
   <Feature id="service-account" action="remove">
   Custom API keys are managed at the organization level.
   </Feature>
   ```
3. **特性替换（新旧对照）**（内含唯一 `<Current>` 与 `<Next>` 子块，禁止块外残留散落正文）：
   ```mdx
   <Feature id="service-account">
     <Current>
     IAM resources control identities, credentials, and roles used by the Zilliz Cloud platform.
     </Current>
     <Next>
     IAM resources control the identities, credentials, and roles used by the Zilliz Cloud platform. These include users, groups, service accounts, API keys, and role assignments.
     </Next>
   </Feature>
   ```
4. **同段/同表多特性线性演进（仅允许存在显式 `depends_on` 链，V1 限同一块内直接后继 ≤ 1 个）**：
   ```mdx
   <Feature id="service-account">
     <Current>版本 O（线上基线）</Current>
     <Next>版本 OA（service-account）</Next>
     <Next id="custom-retention">版本 OAB（custom-retention，须在 custom-retention.yaml 声明 depends_on: [service-account]）</Next>
   </Feature>
   ```

### 3.2 表格整行替换（实测 `platform-privileges.md` 第 100–101 行对照）

因为特性投影运行在 Markdown 表格解析之前，作者只需按**整行**包裹，投影引擎产出两张各自合法的完整 GFM 表格（`current.md` 与 `next.md`）；下游既有 `shared-docs/core/merge/segment.ts` 本身即以整张 `table` 为块级单元做比对与 `<NextChannel>` 包裹，**零改造复用**现有 `merge` 与 Docusaurus 运行时：

```mdx
| Resource | Display category | Available privileges | Object-level grant | Org Owner |
| --- | --- | --- | --- | --- |
| `group` | Identity | view, create, modify, delete | No | `*` |
<Feature id="service-account">
<Current>
| `custom_api_key` | Credential | view, create, modify, delete | No | `*` |
</Current>
<Next>
| `service_account` | Credential | view, create, modify, delete | No | `*` |
</Next>
</Feature>
| `org_role` | Role | view, grant | No | `*` |
```

> **同张表格并发约束**：由于 `merge/segment.ts` 与中文 `diff.ts` 均以**整张表格**作为单一块级单元，**同一张 GFM 表格内禁止出现无 `depends_on` 关系的两个并行 `<Feature>`**（即使包裹不同行也会在 `merge` 后合并成同一整表 `<NextChannel>`，发 A 留 B 时将导致双侧均变、破坏中文零重译假设）；同表多特性须声明线性 `depends_on` 链，否则报 `FEATURE_CONFLICT_UNORDERED` 拦截。

### 3.3 `toc/` 整页级特性绑定与推导规则

扩展 Phase 3 的 `toc/{en,zh-CN}/guides/*.yaml` 节点（`canonical` / `section` / `ref` / `link`），新增可选字段 `feature` 与 `retired_by`：

```yaml
- type: section
  id: access-control
  key: category:tutorials/management/access-control
  label: Access Control
  items:
    - { type: canonical, page: platform-privileges }
    - { type: canonical, page: service-accounts-v2,    feature: service-account }
    - { type: canonical, page: custom-api-keys-legacy, retired_by: service-account }
```

- **通道互斥**：同一节点禁止同时手写 `channel` 与 `feature`/`retired_by`（`TOC_CHANNEL_AMBIGUOUS`）。
- **推导规则与空档期豁免**（读取 `releases/features/<id>.yaml`）：
  - `feature: X`：`X.stage == next` → 有效通道 `next`；`X.stage == current` → `current`。
  - `retired_by: X`：`X.stage == next` → 有效通道 `retire-in-next`；`X.stage == current` → 自动从站点与导航移除；**在 `X` 升 `current` 至运行 `cleanup X` 的观察期空档内，`toc-validate` 对被 `retired_by: X` 指向的 `pages/<old>/` 源目录显式豁免 `TOC_ORPHAN_PAGE`**，确保单行发版 PR 顺畅合入不被孤儿校验误拦。
  - 有效通道为 `retire-in-next` 的页面禁止包含 `<Feature>` 块级差异（`RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`）。

### 3.4 静态校验红线（Fail-Closed）

- **禁止手写原始通道标记**：存量转换完成后，`cloud-docs` 的 `source.md` 禁止手写 `<NextChannel>` 及代码块原始 `# next-channel-*` / `# current-channel-*` 通道指令（`CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`）。
- **禁止嵌套**：`<Feature>` 内禁止嵌套另一个 `<Feature>`（`FEATURE_NESTING_FORBIDDEN`）。
- **子块结构严格互斥**：`<Feature action="remove">` 内禁止出现 `<Current>`/`<Next>`；非 `remove` 的 `<Feature>` 若包含 `<Current>` 或 `<Next>`，则必须成对完整且禁止在子块外混写散落正文（`FEATURE_TAG_INVALID`）。
- **禁止无依赖分叉（含同表并发）**：同一 `<Feature>` 替换块内多个 `<Next>` 分支、或同一张 GFM 表格内的多个 `<Feature>` 必须构成严格线性 `depends_on` 链（`FEATURE_CONFLICT_UNORDERED`）。
- **与 Phase 2 产品过滤标签外内序固定**：`<Feature>` 必须位于 `<include target="saas|paas">` / `<exclude>` 外层，反序包裹报 `FEATURE_TAG_ORDER_INVALID`。
- **仅验证 2 个视图**：CI 只构建并验证当前 `current` 激活集合与 `next` 激活集合两份输出，不验证 $2^N$ 种理论组合。

---

## 4. 编译接入、Hotfix 检测、存量转换、清理 CLI 与中文联动

### 4.1 `cloud-docs` 与发布依赖图接入

1. `cloud-docs` 直接把 Phase 2 的 `projectCurrentNext` 替换为 `features/project.ts` 投影出 `current_raw.md` 与 `next_raw.md`，其余 `filter.ts` → `@zilliz/mdtomd` → `site`/`links` → `shared-docs/core/merge` 零重构沿用，并在凭据 `cloud-pages/<page-id>.json` 中记录 `active_features: { current, next }`。
2. Phase 3 纯 Git 增量发布的 `git diff` 依赖图纳入 `releases/features/*.yaml`：当某特性文件变更时，仅重编引用该特性 ID 的 EN/ZH 页面与受影响 `toc/` 侧边栏（预计 **4–8 min**）。

### 4.2 线上 Hotfix 哈希检测（已确认：方案 A，非阻断警告）

工具**不会**盲目把 `<Current>` 的修改自动合并到 `<Next>`：
- **急修落在 `<Feature>` 块外的普通正文**：编译时自然同时进入 `current`（Prod）与 `next`（UAT），自动双通道生效，不触发提醒。
- **急修落在某个未发特性的 `<Current>` 内部**：CI 的 `features/hotfix.ts` 对本次 PR 修改过的每篇 `source.md`，分别解析 PR `base` 与 `head` 中的所有替换块，按 **`(section anchor, 特性 id)` + `<Next>` 内容相似度**配对（避免文件前部增删同 `id` 块导致按序号错位），同时检查该块内所有未发 `<Next>` 与 `<Next id="...">` 分支；当以下 **3 个条件同时满足**时发出非阻断警告（GitHub Actions `::warning` 行内注解 + PR Summary）：
  1. 对应特性（或后继 `<Next id="...">` 特性）在 `releases/features/` 中仍处于 `stage: next`；
  2. `<Current>` 的 SHA-256 发生变化（修改了线上文案）；
  3. 对应未发 `<Next>` 分支的 SHA-256 未发生变化（待发文案未同步改动）。

### 4.3 存量 `<NextChannel>` 一次性转换 CLI（`features migrate-legacy-next`）

上线 Phase 4 时，运行 `pnpm docs-tooling features migrate-legacy-next [--feature-map ...]` 扫描 `cloud-docs/` 中仍在途的 `<NextChannel>` 页面：
- 自动转为 `<Feature id="legacy-next">`（支持 `--feature-map` 直接归入具名特性如 `service-account`），并自动创建对应 `releases/features/<id>.yaml`；
- 校验转换前后双手册 × 双通道产出 **100% 字节等价**；
- 存量清零后，在 `cloud-docs-validate` 正式启用 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`。

### 4.4 一键源码与 `toc/` 清理 CLI（`features cleanup`）

发版动作与清理严格解耦：
1. **发版**：文档负责人提 1 行 PR 将 `releases/features/<id>.yaml` 的 `stage` 从 `next` 改为 `current`，等待部署并验收 Prod（若涉及旧页 301 重定向，在 Prod 部署完成后按既定顺序提 Nginx PR）。
2. **清理**：运行 `pnpm docs-tooling features cleanup <id>`（扫描 `cloud-docs/`、`localized-docs/`、`toc/`）：
   - 展开新增型 `<Feature id="<id>">` 保留正文并去壳；删除移除型 `<Feature id="<id>" action="remove">`；
   - 替换型 `<Feature id="<id>">`：无后继时直接提升 `<Next>` 为基准并去壳；**若存在 `depends_on` 后继 `<Next id="B">`，必须将外层标签重绑定为 `<Feature id="B">`，把原 `<Next>` 升为新的 `<Current>` 并保留原 `<Next id="B">` 为 `<Next>`**（防止删除 `<id>.yaml` 后触发 `FEATURE_UNKNOWN_ID`）；
   - 在 `toc/` 中移除已上线节点的 `feature: <id>` 属性，删除已下线节点的 `retired_by: <id>` 条目及对应 `pages/<old>/` 源目录（合入后由纯 Git 发布同步淘汰 `dev` 上对应 `i18n/ja-JP/...` 及 `.translation-cache/ja-JP.json` 中的旧页条目）；
   - 自动 `git rm releases/features/<id>.yaml`（目录重新保持清爽）。
3. **字节等价门禁**：清理 PR 的 CI 分别构建 `base` 与 `head` 的全部受影响页面及侧边栏（SaaS/BYOC × `current`/`next`），要求 **100% 字节等价**，任何漂移报 `CLEANUP_OUTPUT_DRIFT` 拦截。

### 4.5 与中文翻译管线（`localized-docs`）的联动规则（`FF-WP3`）

严格恪守[设计 11](./11-zh-cn-translation-pipeline.md) 的核心不变量（08:00 英译中管线只消费 `dev` 同构英文成品，不读取 `master` 英文源稿），按中文页面类型分两条路径协同：

1. **日常英译中页（`mode: incremental`）**：
   - 不要求在中文 `source.md` 手写 `<Feature>`，继续由 08:00 翻译器基于 `dev` 英文成品读写标准 `<NextChannel>`。
   - **单特性发版（`a.yaml: next → current`）且无新文案**：复用既有 `packages/docs-tooling/src/localized-docs/core/handoff/promote.ts`，校验 `expectedEnNextSha === baselineEnNextSha` 后**零 LLM 调用自动拆壳并快进 `.baseline.json`**（同时继续完整保留 `<!-- localized-docs:authored-channel:<id> -->` 手工块）。
   - **同页多特性发版（发 A 留 B，位于不同段落/不同表格）**：`dev` 英文中 A 段进入 `shared`、B 段留在 `<NextChannel>`；`FF-WP3` 增强 `localized-docs/core/diff.ts`，识别到 A 段英文已匹配中文原 `next` 基线时，直接将中文已有 A 段译文提出 `<NextChannel>` 并保留 B 段，**避免重复调用 LLM 重译 A 段**；若中文尚未译完 A 段，则正常开出增量翻译 PR 补齐。
   - **英文执行 `cleanup-feature`**：清理前后 `dev` 英文成品 100% 字节等价，中文侧 **0 触发、0 噪音**。
2. **中国站原生中文页（`mode: zh_only`）与双语强同发页（`bilingual_sync: true`）**：
   - 由文档工程师直接在中文 `source.md` 使用 `<Feature id="...">`（`zh_only` 页对应特性 YAML 列 `sites: [zh-CN]`；仅英文特性列 `sites: [en]` 时中文自动忽略）；
   - `FF-WP3` 在 `localized-docs` 编译前调用 `features/project.ts` 投影出 `current`/`next`，经各自 `assemble.ts` 装配后**接入 `shared-docs/core/merge`（`mergeMarkdown`）合并为标准双通道 MDX**；事后由 `cleanup-feature` 统一折叠中英文源码。

---

## 5. 真实页面端到端走读（以 `platform-privileges` + 页面拆分为例）

1. **编写与挂目录**：`platform-privileges` 原 41 处 `<NextChannel>` 精简为 6 处 `<Feature id="service-account">`（含 1 处表格整行替换）；同期在 `toc/en/guides/management.yaml` 给新页 `service-accounts-v2` 挂 `feature: service-account`、给旧页 `custom-api-keys-legacy` 挂 `retired_by: service-account`，并在 `releases/features/service-account.yaml` 登记 `stage: next`。
2. **插队线上 Hotfix 时 PR 校验报告样例**：
   ```text
   ## Feature & Cloud-docs Validation Summary
   - **Changed pages**: `platform-privileges` (publish: `guides`, `guides-byoc`)
   - **Active features referenced**: `service-account` (`stage: next`)
   - **Build & Checks**: SaaS PASS · BYOC PASS (0 broken links, 18 anchors verified)
   - **Hotfix Drift Alerts (1)**:
     - ⚠️ `cloud-docs/guides/pages/platform-privileges/source.md:62` — `<Current>` baseline edited while `service-account` (`stage: next`) was untouched. Confirm whether `<Next>` needs the same fix before merging.
   ```
3. **单行发版**：文档负责人提 1 行 PR 把 `releases/features/service-account.yaml` 改为 `stage: current`（`custom-api-keys-legacy` 观察期内豁免 `TOC_ORPHAN_PAGE`），4 篇相关英文正文段落与 `toc/` 新旧页一次性原子升入 Prod，中文侧由既有 `handoff/promote` 零重译自动拆壳；同期另一文件 `releases/features/custom-retention.yaml` 保持 `next` 纹丝不动。
4. **一键清理**：Prod 验收稳定（且 301 重定向已生效）后运行 `pnpm docs-tooling features cleanup service-account`，自动折叠 4 篇旧文、清理 `toc/` 中的 `feature`/`retired_by` 与旧页源目录并删除 `service-account.yaml`；CI 证明全部受影响页面与侧边栏 **0 字节差异**，中文翻译 0 噪音触发。

---

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 检测方式 | 预期行为与恢复路径 |
|---|---|---|
| **两个独立特性改到同一段落或同一张表格** | `features/parser.ts` 检查 `<Next>` / 同表 `<Feature>` 间是否存在线性 `depends_on` 链 | CI 报 `FEATURE_CONFLICT_UNORDERED` 拦截，要求拆分区域或声明 `depends_on` |
| **未发前置依赖 A 而先发子特性 B** | `features/schema.ts` 校验依赖拓扑 | CI 报 `FEATURE_DEPENDENCY_ORDER_INVALID` 拦截，提示先发 A |
| **并发 PR：作者正在改 `<Feature id="X">`，同时合入了 `cleanup-feature X`** | Git 合并冲突 + `X.yaml` 已删除 | rebase 后触发 `FEATURE_UNKNOWN_ID`，提醒作者直接基于已上线的新基准正文提交 |
| **发版前临时撤回特性 C** | 作者删除对应 `<Feature>` 块、`toc/` 引用与 `releases/features/c.yaml` | CI 校验全仓 0 引用后直接合入，UAT 立即移除 C，A 与 B 不受任何影响 |
| **Prod 部署故障回滚历史镜像，需延后已升 `current` 的特性 X** | 运维按部署契约回滚镜像；负责人核对源码是否已清理 | **尚未清理**：提 1 行 PR 将 `x.yaml` 改回 `stage: next`；**已跑清理 PR**：先 `git revert` 该清理 PR（恢复 `x.yaml`、旧文与 `toc/` 绑定）再切回 `stage: next`，严禁手拼残缺标签 |
| **中文某页尚未译完特性 X，英文已升 `current`** | 中文 `.baseline.json` 对比发现 `new_current != old_zh_next` | 不触发静默拆壳，正常开出中文增量翻译 PR 补齐译文 |

### 6.2 统一错误码目录（含跨阶段复用错误码）

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN` | PR 校验 / 构建 | Phase 4 存量清零后，`cloud-docs` 源码中出现手写 `<NextChannel>` 或代码块原始 `# next-channel-*` / `# current-channel-*` 指令 |
| `FEATURE_ID_FILENAME_MISMATCH` | PR 校验 / 构建 | `releases/features/<name>.yaml` 文件名与文件内 `id` 字段不一致 |
| `FEATURE_UNKNOWN_ID` | PR 校验 / 构建 | 引用了不存在于 `releases/features/` 的特性 ID |
| `FEATURE_TAG_INVALID` | PR 校验 / 构建 | `<Feature>` 子块结构非法（如 `action="remove"` 含 `<Current>`/`<Next>`，或替换块内混写散落正文/缺少配对子块） |
| `FEATURE_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Feature>` 内出现非法嵌套 |
| `FEATURE_TAG_ORDER_INVALID` | PR 校验 / 构建 | `<include>`/`<exclude>` 包裹了 `<Feature>`，违反“特性标签在外、产品过滤在内”顺序 |
| `FEATURE_CONFLICT_UNORDERED` | PR 校验 / 构建 | 同一替换块中多个 `<Next>` 分支、或同一张 GFM 表格内多个 `<Feature>` 无线性 `depends_on` 关系 |
| `FEATURE_DEPENDENCY_ORDER_INVALID` | PR 校验 / 构建 | 子特性已 `current` 但前置依赖特性仍为 `next` |
| `FEATURE_DEPENDENCY_CYCLE` | PR 校验 / 构建 | 特性依赖图存在环路 |
| `TOC_CHANNEL_AMBIGUOUS` | PR 校验 / 构建 | 同一 `toc/` 节点同时手写 `channel` 与 `feature`/`retired_by` |
| `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL` | PR 校验 / 构建 | 沿用设计 13 错误码：有效通道为 `retire-in-next` 的页面包含 `<Feature>` 或 `<NextChannel>` 块 |
| `CLEANUP_OUTPUT_DRIFT` | 清理 PR 校验 | `cleanup-feature` 折叠源码与 `toc/` 前后，任意手册/通道输出未达到 100% 字节等价 |

---

## 7. 验收场景与已确认治理决策

### 7.1 6 类核心验收场景

| 验收场景 | 通过条件 |
|---|---|
| **1. 复杂表格页整行替换（`platform-privileges`）** | 原 41 处 `<NextChannel>` 精简为 6 处 `<Feature id="service-account">` 后，由既有 `merge` 整表包裹，双通道渲染结果与现网语义 100% 一致 |
| **2. 同页多特性（独立段 + 依赖链 + 冲突/同表/倒序/外内序拦截）** | 不同段独立发 A 留 B 通过；同段/同表 `B depends_on A` 按序通过；无依赖同段或同表冲突、嵌套、与 `<include>` 反序及倒序发 B 均被拦截 |
| **3. 线上 Hotfix 哈希检测与过期提醒** | 块外急修双通道自动生效；修改 `<Current>` 未同步改任意未发 `<Next>` / `<Next id="...">` 时 CI 按锚点相似度精准报行号与特性 ID 非阻断警告，Prod 立即生效且零泄露 `next` |
| **4. 段落 + `toc/` 整页单行发版、撤回与一键清理** | 改 1 行 `a.yaml` 跨多页正文与 `toc/` 新旧页原子上线（观察期豁免 `TOC_ORPHAN_PAGE`）；撤回 `c.yaml` 不影响 A/B；跑 `cleanup-feature a` 自动重绑定后继 `depends_on`、折叠源码、清理 `toc/` 与日文旧缓存并删 `a.yaml`，证明 0 字节漂移 |
| **5. 中文两类路径防噪音联动** | 日常英译中页在单特性/多特性发版与清理时 0 重复翻译、守住 `dev` 英文单向消费边界；`zh_only` 与 `bilingual_sync` 页直接使用 `<Feature>` 经 `mergeMarkdown` 双路编译并由 `cleanup-feature` 正常折叠 |
| **6. 存量转换门禁与 `shared-docs` 零回归** | `migrate-legacy-next` 零漂移清零存量并开启 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`；Phase 4 对 `shared-docs`（`lock.yaml` + WP13 Promote）零改动零回归 |

### 7.2 已确认治理决策（Locked Decisions）

| 决策项 | 已确认方案 | 落地要点 |
|---|---|---|
| **1. `releases/features/` 审批权限** | **方案 A：分级审批** | 新增 `stage: next` 走文档团队审批；`next → current` 或删除走文档负责人强审 |
| **2. Hotfix 提醒门禁强度** | **方案 A：非阻断警告 + 人工确认** | `::warning` 注解 + PR Summary 精准提醒，不阻断线上急修 |
| **3. 存量 `<NextChannel>` 归类** | **方案 A：默认 `legacy-next` + 大特性具名** | 一键转换 CLI 零漂移切换，已知大特性顺手具名归类 |
| **4. 与 `shared-docs` 的边界** | **路线 1 + 选项 A：完全解耦，Phase 4 不侵入内核** | `shared-docs` 保持 `lock.yaml` + WP13 Promote 不变；仅新增共源页在 `toc/` 可按需绑定 `feature` |

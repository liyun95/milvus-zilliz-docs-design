# 13 全局按特性发布（Feature Flags）

本篇定义 Phase 2b 的技术实现与验收契约：全局特性注册目录（`releases/features/<feature-id>.yaml`）、唯一外层 JSX 特性标签 `<Feature>` 与表格整行替换解析、投影引擎、线上 Hotfix 哈希检测、`cleanup-feature` 字节等价清理 CLI，以及与 `shared-docs`、`localized-docs`（恪守[设计 11](./11-zh-cn-translation-pipeline.md) 边界）和 Phase 3 `catalog/` 的全站联动规则。

对应产品需求见 [Phase 2b 产品需求：全局按特性发布](../prd/feature-based-release.md)；Cloud-only 源码与迁移见 [12 Cloud-only 文档源码、共享资产收口与全量迁移](./12-cloud-only-guides.md)。

**参与方**：zdoc 公共特性内核（`packages/docs-tooling/src/features/`）、`cloud-docs`、`shared-docs`、`localized-docs`、Phase 3 `catalog/`。

**状态**：核心决策已确认（2026-12-07）。

---

## 1. 架构定位、权限边界与模块布局

### 1.1 全局控制面定位与控制粒度

`releases/features/` 位于 `zdoc` `master` 顶层（不在 `devOwnedPaths` 内），是跨内容来源的全局特性发布控制面：

| 作用对象 | 控制方式 | 实现接入点 |
|---|---|---|
| `cloud-docs/guides/pages/*/source.md` | **段落级 `<Feature>` + 表格整行** | 编译前调用 `features/project.ts` 投影出 `current` / `next`，再执行 `<include>/<exclude>` 产品过滤与 `md2md` |
| `localized-docs/zh-CN/guides/`（`mode: incremental` 英译中） | **消费 `dev` 英文成品 + 自动拆壳** | 恪守设计 11 不变量（不读 `master` 英文源稿、不强求手写 `<Feature>`）；单特性复用既有 `localized-docs/core/handoff/promote.ts`，同页多特性（发 A 留 B）增强 `diff.ts` 复用已有中文 `next` 译文防重译 |
| `localized-docs/zh-CN/guides/`（`mode: zh_only` 与 `bilingual_sync: true`） | **段落级 `<Feature>` + 表格整行** | 编译前调用 `features/project.ts`（按 `sites` 过滤中国站适用性），清理时由 `cleanup-feature` 统一折叠 |
| `shared-docs/guides/pages/*/cloud-*.md` 与 `page.yaml` `transforms` | **段落级 `<Feature>` + 规则级 `feature`** | `cloud-*.md` 在 `planTransforms` 的 `isRecognizedContentTag` 校验前执行 `features/project.ts` 投影；`transforms` 规则除既有 `channel: current \| next` 外对称支持可选 `feature: <id>` |
| `shared-docs/guides/pages/*/lock.yaml` | **页面级编组触发 + 防漏守卫** | `shared-docs-promote-guides.yml` 支持与 `pages` 互斥的 `feature: <id>` 输入，走既有 WP13 UAT 证据链生成统一发版 PR；未 Promote 即手动改 `stage: current` 时报 `FEATURE_SHARED_PAGE_NOT_PROMOTED` |
| `catalog/{en,zh-CN}/guides/*.yaml`（Phase 3） | **整页级** | 节点绑定 `feature` / `retired_by`，随特性状态原子控制整页 `NEXT` / `RETIRE-IN-NEXT` |

> **物理边界**：不修改外部开源仓库 `milvus-docs` 原文，不切分单个上游 `milvus-docs` commit 内部混入的多个功能。

### 1.2 分级审批权限（已确认：方案 A）

- **新增 `stage: next` 特性文件**：由文档团队 `@zilliztech/techcomms` 审批合入（不卡日常开发立项）；
- **变更 `stage: next → current`、或删除特性文件**：由**文档负责人**（独立 `CODEOWNERS` 或工作流权限门禁）审批，防止普通内容 PR 误把未上线特性推进 Prod。

### 1.3 代码模块布局

```text
packages/docs-tooling/src/features/         # 纯计算公共内核（零 lark/ 与网络依赖）
├── schema.ts                               # 解析 releases/features/*.yaml，校验 DAG 无环、依赖阶段与 shared_pages 状态
├── parser.ts                               # 解析唯一外层标签 <Feature>（含 <Current>/<Next> 与表格整行）
├── project.ts                              # 按站点激活集合投影为纯净 current.md / next.md
├── hotfix.ts                               # 对比 PR base/head 的 <Current>/<Next> SHA-256，输出待发特性过期提醒
└── cleanup.ts                              # cleanup-feature 源码折叠、删除特性 YAML 与输出字节等价验证
```

---

## 2. 特性清单契约：`releases/features/<feature-id>.yaml`

采用**一特性一文件**，只保存当前活跃在途（`next` 或刚 `current` 尚未跑清理）的特性；清理完成后直接删除对应文件，无需维护特性与版本号映射，也无需冗余 `owner` 样板字段（作者追溯交由 Git 历史）。

```yaml
# releases/features/service-account.yaml
schema_version: 1
id: service-account                                        # 必填：须与文件名（去 .yaml）严格一致，小写连字符
stage: next                                                # 必填：next（仅 UAT）| current（UAT 与 Prod 一致，待清理）
summary: "Replace Custom API Key with Service Account"     # 必填：英文简述，用于 PR 报告与发布记录

# 以下字段均为按需可选（不需要时省略）：
depends_on: []                                             # 可选：同段前置依赖的特性 ID 列表
sites: [en, zh-CN]                                         # 可选：默认全站 [en, zh-CN]；单站特性可仅列 [en] 或 [zh-CN]
shared_pages: []                                           # 可选：需随本特性一并 Promote 的 shared-docs page-id 列表
```

**合法性不变量**：
- **文件名与 `id` 一致**：`releases/features/<id>.yaml` 的文件名必须与文件内 `id` 完全一致（`FEATURE_ID_FILENAME_MISMATCH`）。
- **依赖无环且阶段合法**：`depends_on` 构成严格 DAG（`FEATURE_DEPENDENCY_CYCLE`）；若 `B.depends_on` 含 `A`，禁止 `B.stage == current` 而 `A.stage == next`（`FEATURE_DEPENDENCY_ORDER_INVALID`）。
- **共源页一致性守卫**：若某特性声明了 `shared_pages` 且 `stage == current`，则清单中全部 `shared-docs/guides/pages/<page-id>/lock.yaml` 必须满足 `current == next`（已完成 Promote），否则报 `FEATURE_SHARED_PAGE_NOT_PROMOTED` 拦截。
- **无死引用**：一旦 `<id>.yaml` 被删除（撤回或清理退场），全仓所有 `cloud-docs/`、`localized-docs/`、`shared-docs/`、`catalog/` 必须 **0 引用**该 `id`，否则报 `FEATURE_UNKNOWN_ID` 拦截。
- **存量过渡特性**：允许存在 `releases/features/legacy-next.yaml` 承接存量飞书导入时暂未归类的 `<NextChannel>` 块，随日常维护逐步拆分清零后删除（已确认：方案 A）。

---

## 3. 唯一外层标签 `<Feature>` 语法与表格整行替换

所有特性标签在 **pre-`md2md` 阶段**解析并完全投影消解（跳过 fenced code blocks 与行内 code spans），绝不残留到最终 MDX。全站只使用**唯一外层标签 `<Feature id="...">`**，通过内部是否包含 `<Current>` / `<Next>` 子块区分单分支增删与双分支替换。

### 3.1 四种受限形式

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
4. **同段多特性线性演进（仅允许存在显式 `depends_on` 链）**：
   ```mdx
   <Feature id="service-account">
     <Current>版本 O（线上基线）</Current>
     <Next>版本 OA（service-account）</Next>
     <Next id="custom-retention">版本 OAB（custom-retention，须在 custom-retention.yaml 声明 depends_on: [service-account]）</Next>
   </Feature>
   ```

### 3.2 表格整行替换（实测 `platform-privileges.md` 第 100–101 行对照）

因为特性投影运行在 Markdown 表格解析之前，作者只需直接按**整行**包裹，投影引擎产出两张各自合法的完整 GFM 表格（`current.md` 与 `next.md`）；下游既有 `shared-docs/core/merge/segment.ts` 本身即以整张 `table` 为块级单元做比对与 `<NextChannel>` 包裹，**零改造复用**现有 `merge` 与 Docusaurus 运行时，彻底告别逐单元格贴 `<NextChannel>`：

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

### 3.3 静态校验红线（Fail-Closed）

- **禁止嵌套**：`<Feature>` 内禁止嵌套另一个 `<Feature>`（`FEATURE_NESTING_FORBIDDEN`）。
- **子块结构严格互斥**：`<Feature action="remove">` 内禁止出现 `<Current>`/`<Next>`；非 `remove` 的 `<Feature>` 若包含 `<Current>` 或 `<Next>`，则必须成对完整且禁止在子块外混写散落正文（`FEATURE_TAG_INVALID`）。
- **禁止无依赖分叉**：同一 `<Feature>` 替换块内多个 `<Next>` 分支必须构成严格线性 `depends_on` 链（`FEATURE_CONFLICT_UNORDERED`）。
- **与 Phase 2a 产品过滤标签外内序固定**：`<Feature>` 必须位于 `<include target="saas|paas">` / `<exclude>` 外层，反序包裹报 `FEATURE_TAG_ORDER_INVALID`。
- **仅验证 2 个视图**：CI 只构建并验证当前 `current` 激活集合与 `next` 激活集合两份输出，不验证 $2^N$ 种理论组合。

---

## 4. Hotfix 哈希检测、一键清理 CLI、中文与共源联动

### 4.1 线上 Hotfix 过期提醒（已确认：方案 A，非阻断警告）

工具**不会**盲目把 `<Current>` 的修改自动合并到 `<Next>`。急修分为两种路径：
- **急修落在 `<Feature>` 块外的普通正文**：编译时自然同时进入 `current`（Prod）与 `next`（UAT），自动双通道生效，不触发提醒。
- **急修落在某个未发特性的 `<Current>` 内部**：CI 的 `features/hotfix.ts` 对本次 PR 修改过的每篇 `source.md`，分别解析 PR `base` 与 `head` 中的所有替换块，按 `(文件路径, 特性 id, 块序号)` 配对并计算 `<Current>` 与 `<Next>` 的 SHA-256；当以下 **3 个条件同时满足**时发出非阻断警告（GitHub Actions `::warning` 行内注解 + PR Summary）：
  1. 对应特性在 `releases/features/<id>.yaml` 中仍处于 `stage: next`；
  2. `<Current>` 的 SHA-256 发生变化（修改了线上文案）；
  3. 同块内 `<Next>` 的 SHA-256 未发生变化（待发文案未同步改动）。

作者与审校人结合上下紧邻的 `<Current>` / `<Next>` 立即判定：需要同步则在同一笔 PR 中顺手改 `<Next>`（两哈希均变，警告自动消除）；若新特性不再适用旧文案则确认后直接合入，不卡死线上急修时效。

### 4.2 一键源码清理 CLI（`cleanup-feature`）

发版动作与源码清理严格解耦：
1. **发版**：文档负责人提 1 行 PR 将 `releases/features/<id>.yaml` 的 `stage` 从 `next` 改为 `current`（或经 `shared-docs-promote-guides` 生成统一发版 PR），等待部署并验收 Prod。
2. **清理**：运行 `pnpm docs-tooling features cleanup <id>`（全仓扫描 `cloud-docs/`、`localized-docs/`、`shared-docs/`、`catalog/`）：
   - 展开新增型 `<Feature id="<id>">` 保留正文并去壳；删除移除型 `<Feature id="<id>" action="remove">`；将替换型 `<Feature id="<id>">` 的 `<Next>` 提升为基准（若有依赖后继 `Y`，则自动把 `<Next>` 升为新的 `<Current>` 并保留 `<Next id="Y">`）；
   - 清理 `shared-docs` `page.yaml` 中引用该 `feature: <id>` 的 `transforms` 条件字段；
   - 自动 `git rm releases/features/<id>.yaml`（目录重新保持清爽）。
3. **字节等价门禁**：清理 PR 的 CI 分别构建 `base` 与 `head` 的全部受影响页面（SaaS/BYOC × `current`/`next`），要求 **100% 字节等价**，任何漂移报 `CLEANUP_OUTPUT_DRIFT` 拦截。

### 4.3 与中文翻译管线（`localized-docs`）的联动规则（`FF-WP3`）

严格恪守[设计 11](./11-zh-cn-translation-pipeline.md) 的核心不变量（08:00 英译中管线只消费 `dev` 同构英文成品，不读取 `master` 英文源稿），按中文页面类型分两条路径协同：

1. **95% 日常英译中页（`mode: incremental`）**：
   - 不要求在中文 `source.md` 手写 `<Feature>`，继续由 08:00 翻译器基于 `dev` 英文成品读写标准 `<NextChannel>`。
   - **单特性发版（`a.yaml: next → current`）且无新文案**：复用既有 `packages/docs-tooling/src/localized-docs/core/handoff/promote.ts`，校验 `expectedEnNextSha === baselineEnNextSha` 后**零 LLM 调用自动拆壳并快进 `.baseline.json`**（同时继续完整保留 `<!-- localized-docs:authored-channel:<id> -->` 手工块）。
   - **同页多特性发版（发 A 留 B）**：`dev` 英文中 A 段进入 `shared`、B 段留在 `<NextChannel>`；`FF-WP3` 增强 `localized-docs/core/diff.ts`，识别到 A 段英文已匹配中文原 `next` 基线时，直接将中文已有 A 段译文提出 `<NextChannel>` 并保留 B 段，**避免重复调用 LLM 重译 A 段**；若中文尚未译完 A 段，则正常开出增量翻译 PR 补齐。
   - **英文执行 `cleanup-feature`**：清理前后 `dev` 英文成品 100% 字节等价，中文侧 **0 触发、0 噪音**。
2. **15 篇原生中文页（`mode: zh_only`）与极少数双语强同发页（`bilingual_sync: true`）**：
   - 由文档工程师直接在中文 `source.md` 使用 `<Feature id="...">`（`zh_only` 页对应特性 YAML 列 `sites: [zh-CN]`；仅英文特性列 `sites: [en]` 时中文自动忽略）；
   - `localized-docs` 编译前先执行 `features/project.ts` 投影出 `current`/`next` 再进入既有 `assemble.ts` / `merge`；事后由 `cleanup-feature` 统一折叠中英文源码。

### 4.4 与 `shared-docs` 的联动规则

1. **Cloud 专属差异片段（`cloud-*.md`）**：在 `shared-docs/core/transforms/index.ts` 读取 `contentFiles` 之后、执行 `componentTag`（`isRecognizedContentTag`）校验**之前**，对当前 `channel`（`current` / `next`）运行 `features/project.ts` 投影，使 `<Feature>` 标签在校验前完全消解，不放宽 MDX 组件白名单。
2. **`page.yaml` 单条 `transform` 规则开关**：在 `shared-docs/core/transforms` 既有的可选 `channel: current | next` 字段之外，对称支持可选 `feature: <id>`（与 `channel` 互斥，由特性激活状态决定该条 `insert`/`replace`/`remove` 规则在 `current` / `next` 是否生效）。
3. **页面级 `lock.yaml` 编组 Promote（不绕过 WP13 UAT 证据链）**：
   - 扩展 `.github/workflows/shared-docs-promote-guides.yml`，新增 `feature` 输入并与 `pages` 设为**互斥输入**（保留既有 `jenkins_build` / `uat_build` UAT 证据必填校验）；
   - 当传入 `feature: <id>` 时，工作流读取 `releases/features/<id>.yaml` 的 `shared_pages`，逐页完成 WP13 UAT 证据核验后，生成 **1 个统一的发版 PR**，原子提交这批共源页的 `lock.yaml` 更新（`current ← next`）与 `releases/features/<id>.yaml`（`stage: current`）；
   - 若有人手动将含 `shared_pages` 的特性改为 `stage: current` 而未先 Promote 对应共源页，CI 直接报 `FEATURE_SHARED_PAGE_NOT_PROMOTED` 拦截。

---

## 5. 真实页面端到端走读（以 `platform-privileges` 为例）

1. **迁入与编写**：`platform-privileges` 原 41 处 `<NextChannel>` 精简为 6 处 `<Feature id="service-account">`（含 1 处表格整行替换），并在 `releases/features/service-account.yaml` 登记 `stage: next`。
2. **插队线上 Hotfix 时 PR 校验报告样例**：
   ```text
   ## Feature & Cloud-docs Validation Summary
   - **Changed pages**: `platform-privileges` (publish: `guides`, `guides-byoc`)
   - **Active features referenced**: `service-account` (`stage: next`)
   - **Build & Checks**: SaaS PASS · BYOC PASS (0 broken links, 18 anchors verified)
   - **Hotfix Drift Alerts (1)**:
     - ⚠️ `cloud-docs/guides/pages/platform-privileges/source.md:62` — `<Current>` baseline edited while `service-account` (`stage: next`) was untouched. Confirm whether `<Next>` needs the same fix before merging.
   ```
3. **单行发版**：文档负责人提 1 行 PR 把 `releases/features/service-account.yaml` 改为 `stage: current`，4 篇相关英文页一次性原子升入 Prod，中文侧由既有 `handoff/promote` 零重译自动拆壳；同期另一文件 `releases/features/custom-retention.yaml` 保持 `next` 纹丝不动。
4. **一键清理**：Prod 验收稳定后运行 `pnpm docs-tooling features cleanup service-account`，自动折叠 4 篇旧文并删除 `service-account.yaml`；CI 证明 4 篇 × 2 手册 × 2 通道共 16 份产出 **0 字节差异**，中文翻译 0 噪音触发。

---

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 检测方式 | 预期行为与恢复路径 |
|---|---|---|
| **两个独立特性改到同一段落** | `features/parser.ts` 检查 `<Next>` 间是否存在线性 `depends_on` 链 | CI 报 `FEATURE_CONFLICT_UNORDERED` 拦截，要求拆分区域或显式合写 |
| **未发前置依赖 A 而先发子特性 B** | `features/schema.ts` 校验依赖拓扑 | CI 报 `FEATURE_DEPENDENCY_ORDER_INVALID` 拦截，提示先发 A |
| **含 `shared_pages` 的特性被手动改 `current` 但共源页未 Promote** | `features/schema.ts` 核对对应 `lock.yaml` 的 `current === next` | CI 报 `FEATURE_SHARED_PAGE_NOT_PROMOTED` 拦截，提示走 `shared-docs-promote-guides` |
| **并发 PR：作者正在改 `<Feature id="X">`，同时合入了 `cleanup-feature X`** | Git 合并冲突 + `X.yaml` 已删除 | rebase 后触发 `FEATURE_UNKNOWN_ID`，提醒作者直接基于已上线的新基准正文提交 |
| **发版前临时撤回特性 C** | 作者删除对应特性块与 `releases/features/c.yaml` | CI 校验全仓 0 引用后直接合入，UAT 立即移除 C，A 与 B 不受任何影响 |
| **Prod 部署故障回滚历史镜像，需延后已升 `current` 的特性 X** | 运维按部署契约回滚镜像；负责人核对源码是否已清理 | **尚未清理**：提 1 行 PR 将 `x.yaml` 改回 `stage: next`；**已跑清理 PR**：先 `git revert` 该清理 PR（恢复 `x.yaml` 与旧文）再切回 `stage: next`，严禁手拼残缺标签 |
| **中文某页尚未译完特性 X，英文已升 `current`** | 中文 `.baseline.json` 对比发现 `new_current != old_zh_next` | 不触发静默拆壳，正常开出中文增量翻译 PR 补齐译文 |

### 6.2 统一错误码目录

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `FEATURE_ID_FILENAME_MISMATCH` | PR 校验 / 构建 | `releases/features/<name>.yaml` 文件名与文件内 `id` 字段不一致 |
| `FEATURE_UNKNOWN_ID` | PR 校验 / 构建 | 引用了不存在于 `releases/features/` 的特性 ID |
| `FEATURE_TAG_INVALID` | PR 校验 / 构建 | `<Feature>` 子块结构非法（如 `action="remove"` 含 `<Current>`/`<Next>`，或替换块内混写散落正文/缺少配对子块） |
| `FEATURE_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Feature>` 内出现非法嵌套 |
| `FEATURE_TAG_ORDER_INVALID` | PR 校验 / 构建 | `<include>`/`<exclude>` 包裹了 `<Feature>`，违反“特性标签在外、产品过滤在内”顺序 |
| `FEATURE_CONFLICT_UNORDERED` | PR 校验 / 构建 | 同一替换块中存在无线性 `depends_on` 关系的多个 `<Next>` 分支 |
| `FEATURE_DEPENDENCY_ORDER_INVALID` | PR 校验 / 构建 | 子特性已 `current` 但前置依赖特性仍为 `next` |
| `FEATURE_DEPENDENCY_CYCLE` | PR 校验 / 构建 | 特性依赖图存在环路 |
| `FEATURE_SHARED_PAGE_NOT_FOUND` | PR 校验 / 构建 | `shared_pages` 中列出了不存在于 `shared-docs/guides/pages/` 的页面 ID |
| `FEATURE_SHARED_PAGE_NOT_PROMOTED` | PR 校验 / 构建 | 特性已为 `current` 但其 `shared_pages` 中存在 `lock.yaml` 尚未 Promote（`current != next`）的页面 |
| `CLEANUP_OUTPUT_DRIFT` | 清理 PR 校验 | `cleanup-feature` 折叠源码前后，任意手册/通道输出未达到 100% 字节等价 |

---

## 7. 验收场景与已确认治理决策

### 7.1 6 类核心验收场景

| 验收场景 | 通过条件 |
|---|---|
| **1. 复杂表格页整行替换（`platform-privileges`）** | 原 41 处 `<NextChannel>` 精简为 6 处 `<Feature id="service-account">` 后，由既有 `merge` 整表包裹，双通道渲染结果与现网语义 100% 一致 |
| **2. 同页多特性（独立段 + 依赖链 + 冲突/倒序/外内序拦截）** | 不同段独立发 A 留 B 通过；同段 `B depends_on A` 按序通过；无依赖冲突、嵌套、与 `<include>` 反序及倒序发 B 均被拦截 |
| **3. 线上 Hotfix 哈希检测与过期提醒** | 块外急修双通道自动生效；修改 `<Current>` 未同步改 `<Next>` 时 CI 精准报行号与特性 ID 非阻断警告，Prod 立即生效且零泄露 `next` |
| **4. 单行发版、撤回与一键清理** | 改 1 行 `a.yaml` 跨多页原子上线；撤回 `c.yaml` 不影响 A/B；跑 `cleanup-feature a` 自动删 `a.yaml` 且证明 0 字节漂移 |
| **5. 中文两类路径防噪音联动** | 日常英译中页在单特性/多特性发版与清理时 0 重复翻译、守住 `dev` 英文单向消费边界；`zh_only` 与 `bilingual_sync` 页直接使用 `<Feature>` 并由 `cleanup-feature` 正常折叠 |
| **6. `shared-docs` 双层联动** | `cloud-*.md` `<Feature>` 与 `transforms` `feature` 开关正常投影；`shared-docs-promote-guides` 按 `feature` 走 WP13 UAT 证据链生成统一发版 PR；未 Promote 手动改 `current` 报 `FEATURE_SHARED_PAGE_NOT_PROMOTED` |

### 7.2 已确认治理决策（Locked Decisions）

| 决策项 | 已确认方案 | 落地要点 |
|---|---|---|
| **1. `releases/features/` 审批权限** | **方案 A：分级审批** | 新增 `stage: next` 走文档团队审批；`next → current` 或删除走文档负责人强审 |
| **2. Hotfix 提醒门禁强度** | **方案 A：非阻断警告 + 人工确认** | `::warning` 注解 + PR Summary 精准提醒，不阻断线上急修 |
| **3. 存量 25 篇 `<NextChannel>` 归类** | **方案 A：默认 `legacy-next` + 大特性具名** | 迁移默认归 `legacy-next`，已知大特性（如 `service-account`）顺手具名归类 |

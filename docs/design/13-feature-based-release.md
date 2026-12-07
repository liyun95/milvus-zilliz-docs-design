# 13 全局按特性发布（Feature Flags）

本篇定义 Phase 2b 的技术实现与验收契约：全局特性注册目录（`releases/features/<feature-id>.yaml`）、JSX 风格特性标签与表格整行替换解析、投影引擎、线上 Hotfix 过期检测、`cleanup-feature` 字节等价清理 CLI、以及与 `shared-docs`、`localized-docs` 和 Phase 3 `catalog/` 的全站联动规则。

对应产品需求见 [Phase 2b 产品需求：全局按特性发布](../prd/feature-based-release.md)；Cloud-only 源码与迁移见 [12 Cloud-only 文档源码、共享资产收口与全量迁移](./12-cloud-only-guides.md)。

**参与方**：zdoc 公共特性内核（`packages/docs-tooling/src/features/`）、`cloud-docs`、`shared-docs`、`localized-docs`、Phase 3 `catalog/`。

**状态**：待评审对齐（2026-12-07）。

---

## 1. 架构定位、权限边界与模块布局

### 1.1 全局控制面定位与控制粒度

`releases/features/` 位于 `zdoc` `master` 顶层（不在 `devOwnedPaths` 内），是跨内容来源的全局特性发布控制面：

| 作用对象 | 控制粒度 | 实现接入点 |
|---|---|---|
| `cloud-docs/guides/pages/*/source.md` | **段落级 + 表格整行** | 编译前调用 `features/project.ts` 投影出 `current` / `next` |
| `localized-docs/zh-CN/guides/pages/*/source.md` | **段落级 + 表格整行** | 编译前调用 `features/project.ts`（按 `sites` 过滤中国站适用性） |
| `shared-docs/guides/pages/*/cloud-*.md` | **段落级** | Cloud 差异片段在参与变换前调用 `features/project.ts` 投影，告别在差异片段手写 `<NextChannel>` |
| `shared-docs/guides/pages/*/lock.yaml` | **页面级编组** | `shared-docs-promote-guides` 支持 `--feature <id>` 读取特性文件中的 `shared_pages` 列表，按特性一键触发 `current ← next` 提升 |
| `catalog/{en,zh-CN}/guides/*.yaml`（Phase 3） | **整页级** | 节点绑定 `feature` / `retired_by`，随特性状态原子控制整页 `NEXT` / `RETIRE-IN-NEXT` |

> **物理边界**：不修改外部开源仓库 `milvus-docs` 原文，不切分单个上游 `milvus-docs` commit 内部混入的多个功能。

### 1.2 分级审批权限（推荐方案）

- **新增 `stage: next` 特性文件**：由文档团队 `@zilliztech/techcomms` 审批合入（不卡日常开发立项）；
- **变更 `stage: next → current`、或删除特性文件**：由**文档负责人**（独立 `CODEOWNERS` 或工作流权限门禁）审批，防止普通内容 PR 误把未上线特性推进 Prod。

### 1.3 代码模块布局

```text
packages/docs-tooling/src/features/         # 纯计算公共内核（零 lark/ 与网络依赖）
├── schema.ts                               # 解析 releases/features/*.yaml，校验 DAG 无环与依赖阶段
├── parser.ts                               # 解析 JSX 特性标签（<Feature> / <FeatureReplace> / 表格整行）
├── project.ts                              # 按站点激活集合投影为纯净 current.md / next.md
├── hotfix.ts                               # 对比 PR base/head 的 <Current> 摘要，输出待发特性过期提醒
└── cleanup.ts                              # cleanup-feature 源码折叠、删除特性 YAML 与输出字节等价验证
```

---

## 2. 特性清单契约：`releases/features/<feature-id>.yaml`

采用**一特性一文件**，只保存当前活跃在途（`next` 或刚 `current` 尚未跑清理）的特性；清理完成后直接删除对应文件，彻底避免多人合并冲突与僵尸记录堆积。

```yaml
# releases/features/service-account.yaml
schema_version: 1
id: service-account                         # 须与文件名（去 .yaml）严格一致，小写连字符
stage: next                                 # next | current
owner: "@zilliztech/techcomms"
summary: "Service Account 替代 Custom API Key（覆盖 RBAC 与 IAM 多篇页面）"
depends_on: []                              # 可选：前置依赖的特性 ID 列表
sites: [en, zh-CN]                          # 可选，默认 [en, zh-CN]；不适用中国站可仅列 [en]
shared_pages: []                            # 可选：随本特性一并 Promote 的 shared-docs page-id 列表
```

**合法性不变量**：
- **文件名与 `id` 一致**：`releases/features/<id>.yaml` 的文件名必须与文件内 `id` 完全一致（`FEATURE_ID_FILENAME_MISMATCH`）。
- **依赖无环且阶段合法**：`depends_on` 构成严格 DAG（`FEATURE_DEPENDENCY_CYCLE`）；若 `B.depends_on` 含 `A`，禁止 `B.stage == current` 而 `A.stage == next`（`FEATURE_DEPENDENCY_ORDER_INVALID`）。
- **无死引用**：一旦 `<id>.yaml` 被删除（撤回或清理退场），全仓所有 `cloud-docs/`、`localized-docs/`、`shared-docs/`、`catalog/` 必须 **0 引用**该 `id`，否则报 `FEATURE_UNKNOWN_ID` 拦截。
- **存量过渡特性**：允许存在 `releases/features/legacy-next.yaml` 承接存量飞书导入时暂未归类的 `<NextChannel>` 块，随日常维护逐步拆分清零后删除。

---

## 3. JSX 特性标签语法与表格整行替换

所有特性标签在 **pre-`md2md` 阶段**解析并完全投影消解（跳过 fenced code blocks 与行内 code spans），绝不残留到最终 MDX：

### 3.1 四种受限形式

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
3. **特性替换（新旧对照）**：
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
4. **同段多特性线性演进（仅允许存在显式 `depends_on` 链）**：
   ```mdx
   <FeatureReplace id="service-account">
     <Current>版本 O（线上基线）</Current>
     <Next>版本 OA（service-account）</Next>
     <Next id="custom-retention">版本 OAB（custom-retention，须在 custom-retention.yaml 声明 depends_on: [service-account]）</Next>
   </FeatureReplace>
   ```

### 3.2 表格整行替换（实测 `platform-privileges.md` 第 100–101 行对照）

因为特性投影运行在 Markdown 表格解析之前，作者只需直接按**整行**包裹，投影引擎会产出两张各自合法的完整 GFM 表格（`current.md` 与 `next.md`），再由既有两版合并器自动生成最终标准 `<NextChannel>` MDX：

```mdx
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

### 3.3 静态校验红线（Fail-Closed）

- 禁止嵌套：`<Feature>` / `<FeatureReplace>` 内禁止嵌套其他特性标签（`FEATURE_NESTING_FORBIDDEN`）。
- 禁止无依赖分叉：同一 `<FeatureReplace>` 内多个 `<Next>` 分支必须构成严格线性 `depends_on` 链（`FEATURE_CONFLICT_UNORDERED`）。
- 仅验证 2 个视图：CI 只构建并验证当前 `current` 激活集合与 `next` 激活集合两份输出，不验证 $2^N$ 种理论组合。

---

## 4. Hotfix 检测、一键清理 CLI、中文与共源联动

### 4.1 线上 Hotfix 过期提醒

当 PR 修改了某个 `<FeatureReplace>` 的 `<Current>` 内容（与 PR `base` 相比 SHA-256 变化），而对应 `<Next>` 特性仍处于 `stage: next` 且本 PR 未同步修改 `<Next>` 时：
- 校验工作流在 PR Summary 与检查注解中**逐块列出受影响的待发特性**（文件路径、行号、特性 ID）；
- 策略为「非阻断强提示 + PR 确认项」：保障线上急修时效不被无关特性阻塞，同时确保审校人显式核对是否需同步带入 `<Next>`。

### 4.2 一键源码清理 CLI（`cleanup-feature`）

发版动作与源码清理严格解耦：
1. **发版**：文档负责人提 1 行 PR 将 `releases/features/<id>.yaml` 的 `stage` 从 `next` 改为 `current`，等待部署并验收 Prod。
2. **清理**：运行 `pnpm docs-tooling features cleanup <id>`（全仓扫描 `cloud-docs/`、`localized-docs/`、`shared-docs/`、`catalog/`）：
   - 展开 `<Feature id="<id>">` 保留正文并去壳；删除 `<Feature id="<id>" action="remove">`；将 `<FeatureReplace id="<id>">` 的 `<Next>` 提升为基准（若有依赖后继 `Y`，则自动把 `<Next>` 升为新的 `<Current>` 并保留 `<Next id="Y">`）；
   - 自动 `git rm releases/features/<id>.yaml`（目录重新保持清爽）。
3. **字节等价门禁**：清理 PR 的 CI 分别构建 `base` 与 `head` 的全部受影响页面（SaaS/BYOC × `current`/`next`），要求 **100% 字节等价**，任何漂移报 `CLEANUP_OUTPUT_DRIFT` 拦截。

### 4.3 与中文翻译管线（`localized-docs`）的联动规则（`FF-WP3`）

1. **正常文案改动**：英文改 `<Current>` 或 `<Next>` 正文 → `dev` 英文成品变化 → 08:00 翻译调度正常按段起草中文滚动 PR。
2. **仅改 `releases/features/<id>.yaml`（`next → current`）且无新文案**：`ZH-WP2` 对比 `.baseline.json` 中 `channels.current_sha256` 与 `channels.next_sha256`；若“新 `current` == 旧 `next` 且新 `next` == 旧 `next`”，且中文 `source.md` 已同步随该特性升入 `current`，则**静默快进 `.baseline.json`，不开无意义的重译 PR**；若中文侧尚未译完该特性，则正常起草补齐。
3. **执行 `cleanup-feature` 折叠英文旧文**：清理前后 `dev` 英文成品 100% 字节等价，中文侧 **0 触发、0 噪音**。
4. **中文不适用某特性**：特性 YAML 仅列 `sites: [en]` 时，中文编译投影自动忽略该特性。

### 4.4 与 `shared-docs` 的联动规则

1. **Cloud 差异片段**：`shared-docs/guides/pages/*/cloud-*.md` 在进入变换引擎前执行一遍 `features/project.ts`（分别针对 `current` 与 `next` 通道），使共源页的 Cloud 专属片段也能按特性独立发版。
2. **页面级 `lock.yaml` 编组 Promote**：扩展 `shared-docs-promote-guides.yml`，允许输入 `feature: <id>`（与现有 `pages` 输入二选一）；工作流读取 `releases/features/<id>.yaml` 中的 `shared_pages`，复用既有 UAT 证据核验与 Promotion PR 生成逻辑，实现“同一特性下 `cloud-docs` 与 `shared-docs` 协同发版”。

---

## 5. 真实页面端到端走读（以 `platform-privileges` 为例）

1. **迁入与编写**：`platform-privileges` 原 41 处 `<NextChannel>` 精简为 6 处 `<FeatureReplace id="service-account">`（含 1 处表格整行替换），并在 `releases/features/service-account.yaml` 登记 `stage: next`。
2. **插队线上 Hotfix 时 PR 校验报告样例**：
   ```text
   ## Feature & Cloud-docs Validation Summary
   - **Changed pages**: `platform-privileges` (publish: `guides`, `guides-byoc`)
   - **Active features referenced**: `service-account` (`stage: next`)
   - **Build & Checks**: SaaS PASS · BYOC PASS (0 broken links, 18 anchors verified)
   - **Hotfix Drift Alerts (1)**:
     - ⚠️ `cloud-docs/guides/pages/platform-privileges/source.md:62` — `<Current>` baseline edited while `service-account` (`stage: next`) was untouched. Confirm whether `<Next>` needs the same fix before merging.
   ```
3. **单行发版**：文档负责人提 1 行 PR 把 `releases/features/service-account.yaml` 改为 `stage: current`，4 篇相关英文页及对应中文页一次性原子升入 Prod；同期另一文件 `releases/features/custom-retention.yaml` 保持 `next` 纹丝不动。
4. **一键清理**：Prod 验收稳定后运行 `pnpm docs-tooling features cleanup service-account`，自动折叠 4 篇旧文并删除 `service-account.yaml`；CI 证明 4 篇 × 2 手册 × 2 通道共 16 份产出 **0 字节差异**，中文翻译 0 噪音触发。

---

## 6. 异常、并发与回滚处理矩阵与错误码

### 6.1 异常、并发与回滚矩阵

| 场景 | 检测方式 | 预期行为与恢复路径 |
|---|---|---|
| **两个独立特性改到同一段落** | `features/parser.ts` 检查 `<Next>` 间是否存在线性 `depends_on` 链 | CI 报 `FEATURE_CONFLICT_UNORDERED` 拦截，要求拆分区域或显式合写 |
| **未发前置依赖 A 而先发子特性 B** | `features/schema.ts` 校验依赖拓扑 | CI 报 `FEATURE_DEPENDENCY_ORDER_INVALID` 拦截，提示先发 A |
| **并发 PR：作者正在改 `<Feature id="X">`，同时合入了 `cleanup-feature X`** | Git 合并冲突 + `X.yaml` 已删除 | rebase 后触发 `FEATURE_UNKNOWN_ID`，提醒作者直接基于已上线的新基准正文提交 |
| **发版前临时撤回特性 C** | 作者删除对应特性块与 `releases/features/c.yaml` | CI 校验全仓 0 引用后直接合入，UAT 立即移除 C，A 与 B 不受任何影响 |
| **Prod 部署故障回滚历史镜像，需延后已升 `current` 的特性 X** | 运维按部署契约回滚镜像；负责人核对源码是否已清理 | **尚未清理**：提 1 行 PR 将 `x.yaml` 改回 `stage: next`；**已跑清理 PR**：先 `git revert` 该清理 PR（恢复 `x.yaml` 与旧文）再切回 `stage: next`，严禁手拼残缺标签 |
| **中文某页尚未译完特性 X，英文已升 `current`** | 中文 `.baseline.json` 对比发现 `new_current != old_zh_next` | 不触发静默快进，正常开出中文增量翻译 PR 补齐译文 |

### 6.2 统一错误码目录

| 错误码 | 触发环节 | 说明 |
|---|---|---|
| `FEATURE_ID_FILENAME_MISMATCH` | PR 校验 / 构建 | `releases/features/<name>.yaml` 文件名与文件内 `id` 字段不一致 |
| `FEATURE_UNKNOWN_ID` | PR 校验 / 构建 | 引用了不存在于 `releases/features/` 的特性 ID |
| `FEATURE_NESTING_FORBIDDEN` | PR 校验 / 构建 | `<Feature>` / `<FeatureReplace>` 内出现非法嵌套 |
| `FEATURE_CONFLICT_UNORDERED` | PR 校验 / 构建 | 同一替换块中存在无线性 `depends_on` 关系的多个 `<Next>` 分支 |
| `FEATURE_DEPENDENCY_ORDER_INVALID` | PR 校验 / 构建 | 子特性已 `current` 但前置依赖特性仍为 `next` |
| `FEATURE_DEPENDENCY_CYCLE` | PR 校验 / 构建 | 特性依赖图存在环路 |
| `FEATURE_SHARED_PAGE_NOT_FOUND` | PR 校验 / 构建 | `shared_pages` 中列出了不存在于 `shared-docs/guides/pages/` 的页面 ID |
| `CLEANUP_OUTPUT_DRIFT` | 清理 PR 校验 | `cleanup-feature` 折叠源码前后，任意手册/通道输出未达到 100% 字节等价 |

---

## 7. 验收场景与评审待拍板细项

### 7.1 6 类核心验收场景

| 验收场景 | 通过条件 |
|---|---|
| **1. 复杂表格页整行替换（`platform-privileges`）** | 原 41 处 `<NextChannel>` 精简为 6 处 `<FeatureReplace>` 后，双通道渲染结果与现网语义 100% 一致 |
| **2. 同页多特性（独立段 + 依赖链 + 冲突/倒序拦截）** | 不同段独立发 A 留 B 通过；同段 `B depends_on A` 按序通过；无依赖冲突、嵌套与倒序发 B 均被拦截 |
| **3. 线上 Hotfix 与过期提醒** | 修改 `<Current>` 后 Prod 立即生效且不泄露 `next`；CI 精准列出同区域未同步修改的 `<Next>` 特性位置 |
| **4. 单行发版、撤回与一键清理** | 改 1 行 `a.yaml` 跨多页原子上线；撤回 `c.yaml` 不影响 A/B；跑 `cleanup-feature a` 自动删 `a.yaml` 且证明 0 字节漂移 |
| **5. 中文防噪音联动** | 英文仅切 `a.yaml` 为 `current` 或跑清理时，中文 0 噪音重译；中文滞后未译完时正常开出增量翻译 PR |
| **6. `shared-docs` 联动** | Cloud 差异片段特性标签正常投影；`shared-docs-promote-guides` 按 `--feature` 正确选中 `shared_pages` 发起 Promotion PR |

### 7.2 评审待拍板细项（Open Decisions）

| 待定细项 | 可选方案与取舍 | 推荐方向 |
|---|---|---|
| **1. `releases/features/` 审批权限** | A. 新增 `stage: next` 走团队审批，`next → current` 或删文件走文档负责人强审；B. 全部改动均走文档负责人审批 | 推荐 **A**（日常立项低摩擦，发版强把关） |
| **2. Hotfix 提醒的门禁强度** | A. 非阻断强提示 + PR 勾选确认；B. 未显式消除则 CI 失败阻断 | 推荐 **A**（优先保障线上急修时效） |
| **3. 存量 25 篇 `<NextChannel>` 归类策略** | A. 导出默认归 `legacy-next`，已知大特性（如 `service-account`）顺手具名；B. 全部考证具名后才迁移 | 推荐 **A**（零阻塞迁移并第一时间解决最大痛点） |

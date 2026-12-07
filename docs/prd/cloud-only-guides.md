# Phase 2 产品需求：Cloud-only Guides 上 Git 与 V1 Feature Flags（评审对齐稿）

**状态**：待评审对齐（2026-12-07） · **技术契约与验收明细**：[12 Cloud-only 文档源码、V1 Feature Flags 与全量迁移](../design/12-cloud-only-authoring-and-feature-flags.md) · **下游衔接**：[Phase 3：Git 目录管理与飞书多维表格退役](./git-catalog-and-feishu-retirement.md)

---

## 1. 为什么改与目标体验

Phase 1 已将与 Milvus 共源的 Guides（英文 `shared-docs` 与中文 `localized-docs`）迁入 Git 生产链；剩余可共源页面的核查与扩面迁移作为 Phase 1 收尾由独立工作流跟进。但 Zilliz Cloud 占比最高的 **Cloud-only Guides**（账号、RBAC 权限、计费、集群生命周期、VPC/PrivateLink、云商集成、Lake-Search、备份迁移及 15 篇中国站独有文档等）目前仍留在飞书文档维护，带来两类最突出的日常痛点：

1. **正文留在飞书，无法享受 Git 工程能力且阻塞飞书退役**：缺少版本对比、PR 审校、自动化断链/产品名校验与一键回滚，也导致飞书多维表格无法退出生产链。
2. **现行 `<NextChannel>` 双通道写法在日常维护中极其难用**：
   - **标签爆炸**：实测现网 `platform-privileges` 单页含 **41 处** `<NextChannel>` 标签（其中一行 11 列的数据表被迫在 11 个单元格里重复贴 11 次 `<NextChannel>`），同类 RBAC 改动还散落在 `access-control-overview`（15 处）、`identity-management-overview`（12 处）、`manage-platform-roles`（10 处）及对应中文页；
   - **多特性耦合无法独立发版**：同一篇文档并行开发功能 A（下周上线）和功能 B（下月上线）时，全部混在 `next` 一锅里，想只发 A 不发 B 只能人肉拆改；
   - **发版清理与线上急修易出错**：每次上线须跨多页手删几十处标签；线上做紧急修复（Hotfix）改 `current` 时，系统也不会提醒“待发内容可能继承了同一个错误”。

改造后，全部 Cloud-only 英文与中文正文迁入 `zdoc` `master`，并在迁移同期一次性引入 **V1 Feature Flags**（与现有 JSX 组件风格保持一致）。文档工程师或审校人打开一个 PR 时，应能直接回答三个问题：

1. **改动影响哪篇文档、哪些手册（SaaS / BYOC）？**
2. **每处改动属于线上基线（Prod 急修），还是归属哪个具名待发特性？**
3. **网站读者在 UAT 和 Prod 分别会看到什么，线上急修是否波及尚未发布的特性？**

**核心底线：** 作者不再手写 `<NextChannel>`；发版动作（改一行特性状态）与源码清理（事后自动折叠旧文案）严格解耦；线上急修绝不提前泄露未发特性，特性上线也绝不覆盖已合入的线上急修。

---

## 2. 范围与四条核心原则

### 2.1 本期做什么、不做什么

| 类别 | 范围说明 |
|---|---|
| **本期必做** | ① **手册级共享资产统一收口（`master:config/guides/{en,zh-CN}/`）**：将 `Variables.json`、`product-names.yaml` 与公共 `fragments/` 从来源目录提升至手册级公共目录，实现英文 Guides（`shared-docs` + `cloud-docs`）与中文 Guides 各自仅维护唯一 1 份，消除历史命名债；<br/>② **Cloud-only 英文源码托管（`master:cloud-docs/guides/`）**：单页 `page.yaml` + `source.md`，原生支持 `@zilliz/mdtomd` 变量、复用片段、`<UI>`、SaaS/BYOC 双手册投影与站内链接/锚点静态校验；<br/>③ **JSX 风格 V1 Feature Flags**：`releases/features.yaml` 注册表 + 块级/替换级/表格整行特性标签 + 线上 Hotfix 过期提醒 + 特性上线后一键清理 CLI（附字节等价证明）；<br/>④ **Cloud-only 中文全面接入 `localized-docs`**：英译中页直通现有 08:00 增量翻译与一轮人工审校；15 篇中国站独有中文页新增 `source_kind: native` 模式；<br/>⑤ **自动化存量导出、零回归比对与分波次切流**：从 `origin/dev` 飞书快照自动导出并比对迁前/迁后产物，复用飞书 Bitable `Docs` 换链与 WP14 防误改守卫平滑切流。 |
| **本期明确不做** | ① **不承担 Phase 1 共源核查与扩面迁移**（剩余可共源页的评估与 `shared-docs` 迁入作为 Phase 1 收尾单独推进，Cloud-only 最终精确页数以其裁决清单为准）；<br/>② **不在此阶段退役飞书多维表格导航**（目录迁 Git 与纯 Git 自动发布归属 [Phase 3](./git-catalog-and-feishu-retirement.md)）；<br/>③ **不支持复杂布尔表达式嵌套的 Feature Flags**（禁止 `A && !B || C` 与嵌套标签，同段仅允许显式线性依赖）；<br/>④ **不改造 Docusaurus 运行时与同镜像部署契约**（构建期仍输出标准 `<NextChannel>`，日文 `ja-JP` 与 SDK Reference 零改动）。 |

### 2.2 四条核心设计原则

1. **同一份源文件对照新旧，拒绝碎文件与复杂条件语言**：Cloud-only 默认在一份 `source.md` 中用受限 JSX 标签对照保留新旧段落（含表格整行替换），审完 PR 即可合入 `master`，不积压长寿命分支。
2. **输入按特性管理，输出复用既有双通道**：构建期先按 `releases/features.yaml` 分别投影出纯净的 `current.md` 与 `next.md`，再交由 `shared-docs` 既有两版合并器输出标准 `<NextChannel>` MDX，下游零改造成本。
3. **发版与源码大扫除解耦**：产品发版只需在 `releases/features.yaml` 改一行状态（`next → current`）即可跨多页原子上线；清理旧文案留在验收稳定后由 CLI 自动生成短期 PR，并由 CI 证明清理前后输出 100% 字节等价。
4. **存量零回归迁移与图片克制策略**：历史存量图片继续沿用现网稳定图床 URL（零搬迁风险），仅新增/修改图片走 Git 资产与内容寻址条件上传；过渡期保留 `active.json` 旧飞书 token 桥接，确保尚未迁移的飞书页指向已迁移页不断链。

---

## 3. 文档团队每天怎么工作

### 3.1 四类日常动作

1. **日常编写与双手册维护**：在 `master:cloud-docs/guides/pages/<page-id>/source.md` 编写英文正文，通用名称差异走 `{{var.*}}`，局部 SaaS/BYOC 差异用 `<Target include="saas|byoc">`；提交 PR 后 `cloud-docs-validate` 自动校验双手册编译、产品名、站内链接/锚点与图片，并生成 UAT/Prod 渲染检查报告。
2. **同页并行开发多特性 + 随时插队线上急修（Hotfix）**：
   - 新特性先在 `releases/features.yaml` 登记（`stage: next`），在涉及页面的段落或表格行包裹 JSX 特性标签，审完即合入 `master`（UAT 可见，Prod 不可见）；
   - 多个特性改动不同段落时天然独立；若改到同一段落且特性 B 基于 A，需显式声明 `depends_on: [A]`，无依赖冲突由 CI 直接拦截；
   - 线上发现错漏需紧急修复时，直接改基准段（`<Current>`）提 PR；CI 自动扫描并提示同区域受影响的待发特性供确认，急修合入后立刻进入 Prod，不泄露任何 `next` 特性。
3. **按特性单行发版 + 事后一键清理**：
   - 发版时由文档负责人提交轻量 PR，将 `releases/features.yaml` 中目标特性从 `next` 改为 `current`（其他未发特性仍留 `next`），跨多页的替换文案一次性升入 Prod；
   - Prod 验收稳定后运行 `cleanup-feature <id>` 自动折叠旧文案并核验字节等价。
4. **Cloud-only 中文翻译与原生中文页维护**：
   - **英译中页**：英文编译落入 `dev` 后，复用现有 08:00 `translate-zh-guides.yml` 增量起草与团队 `CODEOWNERS` 一轮人审；当英文仅因 `features.yaml` 通道提升或 `cleanup-feature` 折叠旧文、无实质新文案时，中文侧不触发噪音 PR；
   - **15 篇中文原生页（ZH-only）**：`page.yaml` 标为 `source_kind: native`（无英文基线、不进入自动翻译调度），由文档工程师直接提 PR 维护并走同一套 `localized-docs-validate` 校验。

### 3.2 发版与权责情形对照

| 情形 | 操作主体与动作 | 预期结果与护栏 |
|---|---|---|
| **线上紧急修正（Prod Hotfix）** | 文档工程师直接改基准段提 PR，审校合入 `master` | 立即进入 `current`；若同区域存在 `next` 特性，PR 自动提示复核但不阻断急修，绝不带出待发内容 |
| **只上线特性 A，保留特性 B** | 文档负责人（`CODEOWNERS`）提 PR 将 `features.yaml` 中 A 改为 `current`，B 保持 `next` | A 涉及的所有页面原子升入 Prod；B 继续仅在 UAT 可见；若 B 依赖 A 而误先发 B，CI 拦截 |
| **特性上线后清理旧文案** | 运行 `cleanup-feature A` 自动开清理 PR | 折叠旧文案、将 A 标为 `retired`；CI 强制证明清理前后 `current`/`next` 100% 字节等价，中文 0 重译 |
| **生产部署发生镜像回滚** | 运维按既有部署契约回滚历史镜像；若需延后特性 A，按回滚规程协调 `features.yaml` | 禁止未经核对直接随手把已清理的源码倒切回 `next`；详细协同见[技术设计 §6](../design/12-cloud-only-authoring-and-feature-flags.md#6-异常并发与回滚处理矩阵与错误码) |

---

## 4. 怎么接进现有系统

整体延续 `master` 存人工源码、`dev` 存自动编译产物的既有契约，**不改变上游 `milvus-docs`、下游 Docusaurus 运行时、Nginx 屏蔽与日文翻译链**：

```text
zdoc (master)                                            zdoc (dev，自动生成)
├── config/guides/{en,zh-CN}/       ─┐（全 Guides 唯一共享 Variables / product-names / fragments）
├── releases/features.yaml          ─┤
├── cloud-docs/guides/              ─┼─► 特性投影 + md2md + 两版合并 ─► content/en/{guides,byoc}/
├── shared-docs/guides/（已有）      ─┤                                  generated/en/manifests/cloud-pages/
│                                    │                                         │
│                                    │        （中文增量翻译统一消费 dev 英文）  ▼
└── localized-docs/zh-CN/guides/   ◄─┴── 扩展 cloud-page / native ──► content/zh-CN/{guides,byoc}/
```

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `shared-docs` 既有两版合并引擎（`core/merge/`）、站点适配/链接锚点/产品名检查、`sharedImageUploader`、`@zilliz/mdtomd`、Docusaurus `<NextChannel>` 运行时、Nginx 404 路由屏蔽、同镜像双环境部署与日文（`ja-JP`）翻译底座。 |
| **新增** | ① **手册级共享资产目录（`master:config/guides/{en,zh-CN}/`）**（统一存放全 Guides 唯一的 `Variables.json`、`product-names.yaml` 与公共 `fragments/`）；<br/>② **公共特性内核（`packages/docs-tooling/src/features/`）与 `releases/features.yaml`**（解析 JSX 特性标签、表格整行替换、依赖与冲突检查、Hotfix 提醒、`cleanup-feature` 清理 CLI）；<br/>③ **`cloud-docs/guides/` 源码目录与编译/导入 CLI**（含 `<Target>` 投影、存量飞书导出与迁前/迁后零回归 Diff 门禁）；<br/>④ **`cloud-docs-validate.yml` PR 必过检查与分级 `CODEOWNERS`**（`releases/features.yaml` 收口至文档负责人审批）。 |
| **扩展** | ① **`shared-docs` 与 `localized-docs` 路径收敛（前置小 PR）**：读取 `config/guides/{en,zh-CN}/` 下的单一 `Variables.json`、`product-names.yaml` 与 `fragments/`（向下兼容旧 `dev` 凭据读取）；<br/>② **`localized-docs`**：支持 `source_kind: cloud-page`（消费 `cloud-pages` manifest）与 `native`（15 篇原生中文页），并接入 `features/` 投影与纯通道提升静默快进；<br/>③ **过渡期 Fetch 混源路由与 WP14 守卫**：`sharedPageRouting.js` 识别 `git:cloud-docs` URL，`active.json` 保留旧飞书 token 桥接，WP14 守卫同步保护已切换的 Cloud-only 页面。 |
| **不动** | 不搬迁已结项的 `shared-docs/guides/pages/` 与 `localized-docs/zh-CN/guides/pages/` 页面目录；不改 `milvus-docs`、`md2md` 引擎本体与外部 Jenkins 接口；不触碰日文与 SDK Reference（`python`/`java`/`go`/`cpp`）既有流程。 |

---

## 5. 平滑迁移与推进路线

### 5.1 存量页怎么平滑迁入（零停机、零回归）
1. **自动化导入与等价检查**：运行 `cloud-docs import-feishu` 从 `origin/dev` 飞书快照导出 `page.yaml` + `source.md`，自动合并 SaaS/BYOC 变量差异、改写飞书内部互链、将存量 `<NextChannel>` 转为 `<FeatureReplace>`；PR 门禁把构建结果与现网 `origin/dev` MDX 逐项比对，确认正文、标题锚点、双手册产出、`<NextChannel>` 边界与图片 0 意外漂移后合入 `master`。
2. **换链激活与守卫接管**：沿用 Phase 1 已验证的切流方式，在飞书 Bitable 将该批记录 `Docs` 链接切至 `master/cloud-docs/guides/pages/<page-id>`，经只读 Fetch 预检与正式 Fetch 发布上线并由 WP14 锁定飞书旧稿；英文稳定 1 次 Fetch 后，用既有的 `ZH-WP3` 导入管线切流同批中文。

### 5.2 分波次推进节奏（与 Phase 1 收尾解耦并行）

| 阶段 | 迁移对象 | 推进方式与前置约束 |
|---|---|---|
| **Wave 0（试点）** | 精选 6–8 篇确定性 Cloud-only 样本（含 `platform-privileges` 多处标签、纯 SaaS、SaaS+BYOC 差异、整页 `NEXT`/`RETIRE-IN-NEXT`、含多图互链、1 篇 ZH-only 原生页） | 跑通 8 类试点验收场景（详见[技术设计 §8](../design/12-cloud-only-authoring-and-feature-flags.md#8-试点通过条件明细与待拍板细项)）与真实保留产物隔离回放 |
| **Wave 1（首批确定性池）** | Get Started、Deployment、Lake-Search 等纯 Cloud 新能力 + 15 篇 ZH-only 原生页 | 无共源争议，与 Phase 1 共源扩面收尾完全并行 |
| **Wave 2（高频运维与工具）** | Management 确定性云流程（RBAC、计费、集群管理、云商集成）+ Tools 确定性页 | 与 Phase 1 收尾并行；同步可启动 Phase 3 目录 Shadow Mode |
| **Wave 3（全量收尾）** | Phase 1 共源扩面裁决后确认归属 Cloud-only 的剩余页面 | 等 Phase 1 共源清零台账锁定后收尾，确保 0 误迁、实现 100% Guides 正文上 Git |

### 5.3 Phase 2 完成定义（DoD）
1. 全部确认归属 Cloud-only 的英文与中文 Guides（含 15 篇原生中文页）已迁入 `master` 并在 `dev` 激活，飞书 Guides 正文编辑权 100% 退役并受 WP14 守卫保护。
2. 至少完成 1 个真实跨页特性（如 `service-account`）的完整 V1 Feature Flags 闭环验证（并行 Hotfix → `features.yaml` 单行上线 → `cleanup-feature` 字节等价清理 → 中文翻译零噪音）。
3. 全站 URL、标题锚点、SaaS/BYOC 双产出、图片可访问性及日文输入清单均 0 回归。

---

相关文档：[Phase 2 技术设计与验收契约](../design/12-cloud-only-authoring-and-feature-flags.md) · [Phase 3：Git 目录与飞书退役](./git-catalog-and-feishu-retirement.md) · [Phase 2 & Phase 3 工程路线图](../implementation/cloud-only-and-catalog-roadmap.md)

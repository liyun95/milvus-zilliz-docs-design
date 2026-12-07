# Phase 2a 产品需求：Cloud-only Guides 上 Git

Phase 1 已完成与 `milvus-docs` 共源文档的迁移以及对应的中文翻译改造。本期 Phase 2a 聚焦将 Zilliz Cloud 独有（Cloud-only）的中英文文档迁入 Git，并将整部 Guides 手册的公共变量与检查规则统一收口。全局“按特性发布”能力在同期由 [Phase 2b：按特性发布](./feature-based-release.md) 交付，目录导航迁入 Git 与退役飞书多维表格归属 [Phase 3](./git-catalog-and-feishu-retirement.md)，详细技术契约见[技术设计 12](../design/12-cloud-only-guides.md)。

---

## 1. 为什么改与改造目标

### 1.1 现状

目前，Zilliz Cloud 独有文档（账号、权限、计费、集群管理、网络与云商集成、Lake-Search 以及 15 篇中国站独有文档等）仍留在飞书文档中编写，主要存在三个问题：

1. **缺少 Git 协作与质量护栏**：中英文 Cloud-only 正文无法走 PR 审校、版本对比和自动化断链检查，也无法与代码或目录变更协同评审。
2. **手册共享配置分散在来源目录下**：Phase 1 在 `shared-docs/guides/` 与 `localized-docs/zh-CN/guides/` 下各自维护了 `Variables.json`。如果 Cloud-only 再单独维护一份，同一部英文 Guides 手册就会出现多套变量与产品名规则，后续极易漂移。
3. **阻碍飞书多维表格退役**：只要还有正文留在飞书，发布流水线就必须维持飞书 API 抓取与表分片（耗时约 70 分钟），无法进入 Phase 3 的纯 Git 发布阶段。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 统一仓库布局与手册级共享配置** | 全 Guides 按语种只维护唯一 1 份变量表、产品名规则与公共片段（`config/guides/{en,zh-CN}/`），共源与 Cloud-only 共用，不留重复配置与历史命名债 | [第 2 节](#2-全局仓库布局与职责分工) |
| **2. 一份源稿输出 SaaS 与 BYOC 两本手册** | Cloud-only 英文在 `zdoc` `master` 维护单一 `source.md`，通过变量与轻量 `<Target>` 标签自动编出双手册，并天然衔接 [Phase 2b 按特性发布](./feature-based-release.md) | [第 3 节](#3-一篇-cloud-only-文档怎么写) |
| **3. 英文汇流、中文无缝承接** | Cloud-only 与共源英文在 `dev` 汇合为完全一致的英文成品，有对应英文的中文页直接接入 Phase 1 增量翻译流程，15 篇原生中文页通过 Git PR 直接维护 | [第 4 节](#4-怎样接入现有中英文工具链) |
| **4. 存量平滑迁移，零回归上线** | 飞书存量页经工具自动导出、逐页对比无误后分批切换，历史网址与图床图片不受影响，且与 Phase 1 共源扩面收尾并行推进 | [第 5 节](#5-存量页怎么平滑迁过来与推进路线) |

---

## 2. 全局仓库布局与职责分工

### 2.1 `zdoc master` 全局目录结构

所有人工维护的源稿与配置统一存放在 `zdoc` `master` 分支，编译生成的网站文件自动写入 `dev` 分支（严禁手改 `dev`）。Phase 2 落地后，Guides 相关顶层目录关系如下：

```text
zdoc (master)
├── config/guides/                  # [Phase 2a 新增] Guides 手册级唯一共享资产（每语种仅 1 份）
│   ├── en/                         #   英文唯一 Variables.json、product-names.yaml、公共 fragments/
│   └── zh-CN/                      #   中文唯一 Variables.json、公共 fragments/
├── releases/features/              # [Phase 2b 新增] 全局特性发布清单（一特性一文件，见 Phase 2b PRD）
├── shared-docs/guides/             # [Phase 1 已有 · 2a 迁出变量表] Milvus 共源英文配方（pages/、source.yaml、links.yaml）
├── cloud-docs/guides/              # [Phase 2a 新增] Cloud-only 英文源稿
│   ├── assets/                     #   新增或替换的源码图片（由工具自动上传图床）
│   └── pages/<page-id>/            #   按页隔离：page.yaml + source.md
└── localized-docs/zh-CN/guides/    # [Phase 1 已有 · 2a 迁出变量表并扩展] 全部中文源稿（共源译文 + Cloud-only 译文 + 原生中文）
    └── pages/<page-id>/            #   按页隔离：page.yaml + source.md（原生页无 .baseline.json）
```

基于这棵目录树，本期的目录调整遵循三条清晰边界：
- **公共资产上收**：把原本落在 `shared-docs/guides/` 和 `localized-docs/zh-CN/guides/` 的 `Variables.json`、`product-names.yaml` 与公共 `fragments/` 统一提升至 `config/guides/{en,zh-CN}/`，供所有来源共用。
- **页面源稿按来源隔离**：`shared-docs/guides/pages/` 与 `localized-docs/zh-CN/guides/pages/` 原地不动，新增平级目录 `cloud-docs/guides/pages/` 专门存放 Cloud-only 英文源稿。
- **特性发版全局独立**：特性开关不挂在 `cloud-docs/` 下，而是独立放在顶层 `releases/features/`，由 [Phase 2b](./feature-based-release.md) 统一定义。

### 2.2 角色与文件维护职责

| 目录 / 文件 | 谁来写 | 谁来审批 | 什么时候改 |
|---|---|---|---|
| `config/guides/{en,zh-CN}/` | 文档工程师 | 文档团队 `CODEOWNERS` | 新增公共变量、产品名放行项或跨页片段时（低频） |
| `cloud-docs/guides/pages/<page-id>/` | 文档工程师 | 文档团队 `CODEOWNERS` | 日常新增或修订 Cloud-only 英文文档时 |
| `cloud-docs/guides/assets/` | 文档工程师 | 文档团队 `CODEOWNERS` | 新增或换图时（历史存量图保留现网 URL，不重搬） |
| `localized-docs/zh-CN/guides/pages/<page-id>/`（英译中） | 08:00 翻译工具起草 / 文档工程师修订 | 文档团队 `CODEOWNERS` | 英文更新触发滚动 PR 时，或人工直接润色时 |
| `localized-docs/zh-CN/guides/pages/<page-id>/`（15 篇原生中文） | 文档工程师 | 文档团队 `CODEOWNERS` | 日常维护中国站独有文档时（无英文基线，不触发自动翻译） |
| `dev` 产物目录（`content/`、`generated/`） | 发布流水线自动生成 | CI 门禁自动校验 | 禁止人工手改；任何问题回到 `master` 对应源文件修改 |

---

## 3. 一篇 Cloud-only 文档怎么写

文档工程师只需维护 1 份 `source.md`，无需分别为 SaaS 和 BYOC 复制两份文件：

![一篇 Cloud-only 源稿的组成与控制来源：左侧为作者维护的唯一源稿 source.md，包含通用正文与手册变量、SaaS 与 BYOC 局部 Target 差异、以及对接 Phase 2b 的特性标记位；右侧分别对应 config/guides/en/Variables.json 统一替换、编译自动分流两本手册、以及由 releases/features/ 控制 Prod 与 UAT 展示。](../assets/cloud-only-page-anatomy.png)

图 1 · 一篇 Cloud-only 文档的组成：1 份源稿表达 3 类内容

- **通用正文与变量**：绝大多数共用说明只写一次，产品名、默认连接地址等通过 `{{var.*}}` 引用 `config/guides/en/Variables.json`。
- **SaaS / BYOC 局部差异**：只有两本手册文案确实不同时，用 `<Target include="saas">` 或 `<Target include="byoc">` 包裹对应段落，编译时自动分流至 `guides` 与 `byoc` 两本手册。
- **待发特性差异**：需要延迟上线或按特性控制的内容，直接使用 [Phase 2b](./feature-based-release.md) 定义的特性标签写在原位，编译后自动输出标准 `<NextChannel>` MDX，网站运行时无需改造。

> 详细 `page.yaml` 字段、`<Target>` 语法限制与 PR 校验规则见[技术设计 12 §2–§3](../design/12-cloud-only-guides.md#2-数据契约)。

---

## 4. 怎样接入现有中英文工具链

Phase 2a 复用 Phase 1 已验证的编译与翻译底座，关键在于让两路英文在 `dev` 汇合成同构产物，从而让中文翻译与下游发布零重复建设：

![Phase 2 目标工具链与全数据流：泳道一为英文生产，Phase 1 共源英文与 Phase 2 新增的 Cloud-only 英文共用 config/guides/en/，并在英文 Fetch 汇合输出完全同构的 dev 英文成品；泳道二为中文源码，英译中页统一消费 dev 英文走既有 08:00 增量翻译，15 篇原生中文页直接人工 PR 维护，共用 config/guides/zh-CN/；泳道三为双语发布，沿用既有 UAT/Prod 同镜像部署，飞书快照仅用于一次性导入。](../assets/cloud-only-source-map.png)

图 2 · Phase 2 目标工具链与全数据流

1. **英文生产汇流**：`shared-docs` 与 `cloud-docs` 共用 `config/guides/en/`，编译后都在 `dev:content/en/{guides,byoc}/` 输出完全一致的英文成品。
2. **中文两类页面统一收口**：
   - **有英文源的 Cloud-only 中文页**：直接复用 Phase 1 的 08:00 增量翻译、代码块三档保护、`<UI>` 标签与一轮人工审校门禁。
   - **15 篇中国站独有原生中文页**（如阿里云/腾讯云集成、按量与包年包月计费、SiliconFlow 等）：在 `page.yaml` 标记 `source_kind: native`（无英文基线、跳过自动翻译调度），由文档工程师直接提 PR 维护并走同一套 PR 校验与双手册编译。
3. **下游发布沿用**：英文、日文（`ja-JP`）与中文站的构建、Nginx 屏蔽路由与同镜像部署全部沿用；过渡期继续通过飞书表格的 `Docs` 链接完成混源路由，待 Phase 3 统一退役飞书多维表格。

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `shared-docs` 站点适配/断链/产品名检查、图片条件上传、`@zilliz/mdtomd`、08:00 中文增量翻译底座、Docusaurus 运行时、Nginx 屏蔽路由、同镜像部署及日文翻译链。 |
| **新增** | `config/guides/{en,zh-CN}/` 手册级共享目录、`cloud-docs/guides/` 源码目录与编译/校验工作流（`cloud-docs-validate`）、飞书存量自动导出与零回归 Diff CLI。 |
| **扩展** | 前置小重构将 `shared-docs` 与 `localized-docs` 的变量/规则路径收口至 `config/guides/`（兼容旧历史凭据）；`localized-docs` 新增 `cloud-page` 与 `native` 模式；过渡期 Fetch 混源路由识别 `cloud-docs` 并扩展飞书防误改守卫。 |
| **不动** | 不搬迁 `shared-docs/guides/pages/` 与 `localized-docs/zh-CN/guides/pages/` 页面目录；不改 `milvus-docs`、`md2md` 本体、外部 Jenkins 接口及 SDK Reference 既有流程。 |

---

## 5. 存量页怎么平滑迁过来与推进路线

### 5.1 零回归迁移机制

1. **自动导出与迁前/迁后对比**：导出 CLI 直接读取 `origin/dev` 飞书快照，自动剥离发布壳子、比对 SaaS/BYOC 差异、改写飞书内部互链，并将存量 `<NextChannel>` 直接转为 [Phase 2b](./feature-based-release.md) 特性标签（避免后期二次翻修）；历史图床图片保留原稳定 URL 不重搬。每个迁移 PR 必须通过迁前与迁后 MDX 零漂移比对才允许合入。
2. **换链激活与旧链接保护**：沿用 Phase 1 换链方式，在飞书表格将 `Docs` 指向 `cloud-docs` 页面目录，经只读预检与正式 Fetch 验收上线，并由飞书所有权守卫拦截旧稿误改；过渡期保留旧飞书链接映射，确保尚未迁移的飞书页指向已迁移页不断链。英文稳定 1 次 Fetch 后，用既有的中文导入工具切流同批中文。

### 5.2 分波次推进（与 Phase 1 共源扩面收尾并行）

| 波次 | 范围 | 前置约束与验收目标 |
|---|---|---|
| **前置收口** | `config/guides/{en,zh-CN}/` 迁址 + `cloud-docs` 编译/校验链合入 | 已有 95 篇 EN/ZH 零漂移回归通过 |
| **Wave 0（试点）** | 精选 6–8 篇确定性 Cloud-only 样本（覆盖双手册差异、多图互链、复杂表格页与 1 篇原生中文页） | 通过试点验收场景（详见[技术设计 12 §6](../design/12-cloud-only-guides.md#6-试点通过条件明细)）与真实保留产物隔离回放 |
| **Wave 1** | Get Started、Deployment、Lake-Search 等纯 Cloud 新能力 + 15 篇原生中文页 | 无共源争议，与 Phase 1 收尾并行推进 |
| **Wave 2** | Management 确定性云流程（RBAC、计费、集群管理、云商集成）+ Tools 确定性页 | 与 Phase 1 收尾并行；同步可提前启动 Phase 3 目录 Shadow Mode |
| **Wave 3（收尾）** | Phase 1 共源扩面裁决后确认归属 Cloud-only 的剩余页面 | 等 Phase 1 共源清零台账锁定后收尾，确保 0 误迁、100% Guides 正文上 Git |

### 5.3 完成定义（DoD）

1. Guides 手册级共享资产已收口至 `config/guides/{en,zh-CN}/`，全站英文与中文 Guides 各自仅维护唯一 1 份 `Variables.json`。
2. 全部确认归属 Cloud-only 的英文与中文 Guides（含 15 篇原生中文页）已完成迁仓与切流，飞书正文编辑权 100% 退役。
3. 全站 URL、标题锚点、SaaS/BYOC 双手册产出、图片可访问性与日文翻译输入清单 0 回归。

---

相关文档：[技术设计 12：Cloud-only Guides](../design/12-cloud-only-guides.md) · [Phase 2b：全局按特性发布](./feature-based-release.md) · [Phase 3：Git 目录与飞书退役](./git-catalog-and-feishu-retirement.md) · [工程实施计划](../implementation/cloud-only-and-catalog-roadmap.md)

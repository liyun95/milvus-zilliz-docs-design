# Phase 2 产品需求：Cloud-only Guides 上 Git 与按特性发布

Phase 1 已完成与 `milvus-docs` 共源文档的迁移以及对应的中文翻译改造。本期 Phase 2 聚焦两件事：将 Zilliz Cloud 独有（Cloud-only）的中英文文档迁入 Git，以及引入“按特性发布”取代现行的 `<NextChannel>` 双通道写法。目录导航迁入 Git 与退役飞书多维表格归属 [Phase 3](./git-catalog-and-feishu-retirement.md)，详细技术契约见[技术设计 12](../design/12-cloud-only-authoring-and-feature-flags.md)。

---

## 1. 为什么改：现状痛点与改造目标

### 1.1 现状：正文仍在飞书，且双通道机制缺乏特性级管理能力

目前，Zilliz Cloud 独有文档（账号、权限、计费、集群管理、网络与云商集成、Lake-Search 以及 15 篇中国站独有文档等）仍留在飞书文档中编写。对于尚未上线的新功能，作者需要在飞书正文里手工添加 `<NextChannel action="exclude">` 和 `<NextChannel action="include">` 标签（整页则在飞书表格中将 `Release Channel` 标为 `NEXT`），以此区分线上版本（`current` / Prod）与预发布版本（`next` / UAT）；发版时再由人工逐处删除旧文案与标签。

![Cloud-only 文档现状与维护痛点：正文仍留在飞书缺少 PR 审校与自动校验，表格单行 11 列需重复手工添加 11 次 NextChannel 标签；现有机制仅有 current 和 next 两个通道，不同待发特性共享同一个 next 通道，急修 H 缺乏自动联动提醒；发版时无法按特性单独发布或撤回，且正文未迁清导致飞书多维表格无法退役。](../assets/cloud-only-current-pain.png)

图 1 · 现状：Cloud-only 正文维护与双通道发版的核心局限

这套机制在日常协作中存在三个核心问题：

1. **仅有 `current` 与 `next` 两个通道，无法按功能特性做版本管理**：多个待发特性（例如特性 A 下周上线、特性 B 下月上线、特性 C 发版前临时取消）共享同一个 `next` 通道，系统无法识别每段内容归属哪个特性。发版时，团队无法单独发布特性 A 或临时撤回特性 C，往往只能在“提前泄露未上线内容”与“整体推迟文档发布”之间取舍。如果改由人工拆分，作者需要跨多篇文档逐处查找并手动删改标签（例如现网 `platform-privileges` 单页含 41 处 `<NextChannel>`，其中一张 11 列表格在一行内重复标记了 11 次），极易出现遗漏或误删。
2. **线上紧急修复（Hotfix）与待发内容缺乏联动，容易产生遗漏或覆盖**：当线上文档需要紧急修复，且改动正好落在已有 `<NextChannel>` 改写的段落时，编辑很容易陷入两难。如果只修改线上版本（`exclude`），UAT 预发布版本（`include`）仍保留旧错误，下次发版时刚修复的线上内容会被待发文案静默覆盖；如果同时去改 UAT 版本，待发内容中又混杂着其他尚未上线的特性改动，作者很难区分哪些属于旧文案遗留、哪些属于新特性要求，极易误改他人正在验收的文档，且流程中没有任何自动提醒。
3. **正文留在飞书，缺少工程护栏，也阻碍飞书多维表格退役**：Cloud-only 中英文正文无法走 PR 审校、版本对比与自动化断链校验；同时只要正文尚未完全迁出飞书，后续的目录迁 Git 与退役飞书多维表格就无法推进。

### 1.2 改造要满足的五条目标

针对上述问题，Phase 2 改造需要满足以下五条目标，下文按表中的顺序逐一展开：

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 正文迁入 Git，一处维护** | Cloud-only 中英文正文全部在 `zdoc` 中通过 Git PR 维护，具备版本历史、多人审校与自动校验；一篇源稿自动输出 SaaS 与 BYOC 两本手册，整部 Guides 按语言只维护一套公共变量 | [第 2 节](#2-一篇-cloud-only-文档由什么组成) |
| **2. 按特性发版，支持单发与撤回** | 每处待发改动都标明所属特性；发版时可只发布特性 A、将 B 留在 UAT，或在发版前安全撤回某个特性；上线后由工具自动清理旧文案，不再手工维护 `<NextChannel>` | [第 3 节](#3-怎样写待发特性与线上急修v1-feature-flags) |
| **3. 线上急修与待发内容互不干扰** | 线上问题可随时紧急修复并立即生效，不会提前带出未上线特性；若急修命中了含待发特性的段落，系统自动提醒复核，避免下次发版将修复内容覆盖 | [第 3 节](#3-怎样写待发特性与线上急修v1-feature-flags) |
| **4. 中文无缝承接，现有能力不丢** | 有对应英文的中文页直接接入 Phase 1 已跑通的增量翻译流程，中国站独有中文页同样通过 Git PR 维护；现有双通道预览、翻译、部署与回滚能力全部保留 | [第 4 节](#4-怎么接进现有工具链英文与中文全数据流) |
| **5. 存量平滑迁移，不影响线上业务** | 飞书存量页经工具自动导出、逐页对比无误后分批切换，既有网址与历史图片不受影响，且与 Phase 1 共源扩面收尾并行推进、互不阻塞 | [第 5 节](#5-存量页怎么平滑迁过来与推进路线) |

---

## 2. 一篇 Cloud-only 文档由什么组成

### 2.1 谁改哪个文件、多久改一次

所有人工维护的源稿与配置都放在 `zdoc` `master`，生成的网站页面落在 `dev`（**严禁手改 `dev`**）。

| 文件 | 位置（`zdoc master`） | 谁来写 / 谁审批 | 多久改一次 |
|---|---|---|---|
| **手册共享变量与规则** | `config/guides/en/` 与 `config/guides/zh-CN/`（`Variables.json`、`product-names.yaml`、`fragments/`） | 文档工程师写，团队 `CODEOWNERS` 审 | 很少（全 Guides 每语种**唯一 1 份**，共源与 Cloud-only 共用） |
| **特性发布开关表** | `releases/features.yaml` | 登记新特性由文档工程师提 PR；**切上线（`next → current`）由文档负责人审批** | 每个特性新建 / 发版 / 退场时 |
| **Cloud-only 英文页** | `cloud-docs/guides/pages/<page-id>/{page.yaml,source.md}` | 文档工程师写，团队 `CODEOWNERS` 审 | 日常 |
| **新增/修改的图片** | `cloud-docs/guides/assets/` | 文档工程师随 PR 提交，工具自动上传图床 | 新增或换图时（历史存量图保留现网 URL 不搬迁） |
| **中文源稿（英译中 + 原生）** | `localized-docs/zh-CN/guides/pages/<page-id>/{page.yaml,source.md}` | 英译中由工具 08:00 自动起草、文档工程师必审；15 篇原生中文由文档工程师直接写 PR | 日常 |

### 2.2 一份源稿怎样一次编出 4 个视图

文档工程师只需要维护 **1 份 `source.md`**，不用分别维护 SaaS / BYOC 两份文件，也不用手动拆成很多碎片段。以 `platform-privileges` 为例：

![一篇 Cloud-only 文档的组成与编译投影：左侧一份 source.md 包含通用正文与变量、SaaS/BYOC 差异 Target 标签、以及 FeatureReplace 特性替换块（含表格整行替换）；中间编译引擎读取 config/guides/en/ 与 releases/features.yaml，先投影出 current 和 next，再展开 Target 与变量，最后复用既有两版合并器生成标准 NextChannel MDX；右侧一次产出 SaaS Prod、SaaS UAT、BYOC Prod、BYOC UAT 四个视图。](../assets/cloud-only-page-anatomy.png)

图 2 · 一篇 Cloud-only 文档的组成：一份源稿一次编译产出 4 个视图

- **① 通用正文 + 手册变量**：例如 `{{var.product_name}}`，全英文 Guides 共用 `config/guides/en/Variables.json`，彻底消除 `shared-docs` 与 `cloud-docs` 各自维护变量的漂移风险。
- **② 双手册局部差异**：只有 SaaS 和 BYOC 文案不同时，才用 `<Target include="saas">` / `<Target include="byoc">` 包裹对应段落；其他共用正文只写一份。
- **③ 特性替换块**：待发改动直接写在上下文原位，用 JSX 特性标签包住新旧对照，打开这一份文件就能看懂线上和待发版本全部上下文。
- **输出层零改造**：编译流水线在最后一步**直接复用 Phase 1 已经验证的两版合并引擎**，自动输出 Docusaurus 既有的标准 `<NextChannel>` MDX，网站运行时、Nginx 屏蔽和同镜像部署一行都不用改。

> 详细目录结构、`page.yaml` 与 `features.yaml` 字段定义见[技术设计 12 §1–§2](../design/12-cloud-only-authoring-and-feature-flags.md#1-生产准入仓库布局与权限边界)。

---

## 3. 怎样写待发特性与线上急修（V1 Feature Flags）

### 3.1 直观对比：表格整行替换告别“11 列贴 11 次标签”

以现网 `platform-privileges.md` 第 100–101 行为例：

- **以前（手写 `<NextChannel>`，维护痛苦）**：
  ```markdown
  | <NextChannel action="exclude">`custom_api_key`</NextChannel> | <NextChannel action="exclude">Credential</NextChannel> | ...（整行 11 列重复贴 11 次）
  | <NextChannel action="include">`service_account`<br/></NextChannel> | <NextChannel action="include">Credential<br/></NextChannel> | ...（整行 11 列重复贴 11 次）
  ```
- **改造后（V1 Feature Flags，JSX 风格与 `<Admonition>`/`<UI>` 一致）**：
  ```markdown
  <FeatureReplace id="service-account">
  <Current>
  | `custom_api_key` | Credential | view, create, modify, delete | No | `*` |
  </Current>
  <Next>
  | `service_account` | Credential | view, create, modify, delete | No | `*` |
  </Next>
  </FeatureReplace>
  ```

除了替换（`<FeatureReplace>`），还支持仅新增（`<Feature id="...">`）与仅移除（`<Feature id="..." action="remove">`）。为防止语法失控，**V1 刻意保持克制**：禁止嵌套标签、禁止 `A && !B || C` 复杂布尔表达式；同一段落若被两个特性改动，只允许声明明确的先后依赖链，无依赖冲突由 CI 直接拦截交作者拆开。

### 3.2 同页并行特性 A/B + 线上急修 H + 按特性发版的全过程

![并行特性、线上急修与按特性发版流程：T0 为线上基线 O；T1 并行合入特性 A 与 B（均 next），Prod 保持 O 而 UAT 预览 A+B；T2 插队线上急修 H 修改基准段为 O'，CI 自动提醒复核未发特性且不阻断急修，Prod 立刻上线 O' 零泄露 A/B；T3 文档负责人改 features.yaml 一行将 A 升 current，Prod 跨多页原子上线 A 而 B 留在 UAT；T4 稳定后跑 cleanup-feature 自动折叠旧文并证明输出 100% 字节等价。](../assets/cloud-only-feature-flow.png)

图 3 · 同一篇文档的生命周期：并行特性、插队急修、单行发版与一键清理

每个时间点文档工程师的操作与网站变化如下：

| 时间点 | 谁做什么 | Prod（`current`）看到 | UAT（`next`）看到 |
|---|---|---|---|
| **T0 · 起始** | 正常已上线文档 | 线上基准 `O` | `O`（与 Prod 一致） |
| **T1 · 并行开发 A、B** | 文档工程师登记 `A: next`、`B: next`，在源稿加特性块，**审完 PR 立即合入 `master`**（不再挂长期分支） | 仍为 `O`（A、B 完全隐藏） | 同时预览 `O + A + B` |
| **T2 · 插队线上急修 H** | 线上发现错漏，文档工程师直接改 `<Current>` 为 `O'` 提 PR；**CI 自动在 PR 中标出受影响的未发特性 A/B 提醒确认**，但不卡死急修 | **立即生效 `O'`**，零泄露 A/B | `O' + A' + B`（急修同步带入待发版本） |
| **T3 · 只上线特性 A** | 文档负责人提 1 行 PR，把 `releases/features.yaml` 中 `A` 改为 `current`（`B` 保持 `next`） | **跨多页原子上线 `O' + A'`**，绝不误带出 B | `O' + A' + B`（B 继续留在 UAT） |
| **T4 · 事后一键清理** | Prod 验收稳定后，运行 `cleanup-feature A` 自动开清理 PR 折叠旧文与标签，将 `A` 标为 `retired` | `O' + A'`（**CI 证明 100% 字节等价**，中文 0 噪音重译） | `O' + A' + B`（100% 字节等价，源码恢复清爽） |

> **核心原则**：**发版动作（T3 改 1 行配置）与源码大扫除（T4 折叠旧文）彻底解耦。** 若线上镜像发生回滚，只要尚未清理即可把 `features.yaml` 切回 `next`；若已清理则先 `revert` 清理 PR 再切回，详细异常与回滚矩阵见[技术设计 12 §6](../design/12-cloud-only-authoring-and-feature-flags.md#6-异常并发与回滚处理矩阵与错误码)。

---

## 4. 怎么接进现有工具链（英文与中文全数据流）

Phase 2 最大的架构红利在于**两路英文合流，中文与下游发布几乎完全复用 Phase 1 底座**：

![Phase 2 目标工具链与全数据流：泳道一为英文生产，Phase 1 共源英文与 Phase 2 新增的 Cloud-only 英文在英文 Fetch 汇合输出完全同构的 dev 英文成品；泳道二为中文源码，英译中页统一消费 dev 英文走既有 08:00 增量翻译（通道提升静默快进、0 噪音），15 篇原生中文页直接人工 PR 维护，共同写入 localized-docs/zh-CN/guides/ 并共用 config/guides/zh-CN/；泳道三为双语发布，沿用既有 UAT/Prod 同镜像部署，飞书快照仅用于一次性导入。](../assets/cloud-only-source-map.png)

图 4 · Phase 2 目标工具链与全数据流（橙色虚线为本期新增与扩展范围）

图中按三条泳道读：
1. **泳道一（英文生产）**：Phase 1 的共源英文（`shared-docs`）与 Phase 2 新增的独有英文（`cloud-docs`）共用 `config/guides/en/`，在编译后**汇合为格式完全一致的 `dev` 英文成品**（SaaS + BYOC，含标准 `<NextChannel>`）。
2. **泳道二（中文源码）**：
   - **英译中页**：因为两路英文在 `dev` 上已经同构，既有 08:00 增量翻译调度无需关心上游是 Milvus 还是 Cloud-only，直接通吃全部英文；当英文仅因 `features.yaml` 切 `next → current` 或执行 `cleanup-feature`（无实质新文案）时，工具自动静默快进中文基线，不发无意义的重译 PR。
   - **15 篇中国站原生中文页（如阿里云/腾讯云/按量与包年包月计费/SiliconFlow）**：没有英文源，在 `page.yaml` 标为 `native` 模式，跳过自动翻译调度，由文档工程师直接提 PR 维护并走同一套 PR 校验与双手册编译。
3. **泳道三（双语站点发布）**：英文、日文（`ja-JP`）与中文站的构建、UAT/Prod 同镜像部署与 Nginx 屏蔽路由**100% 沿用**；过渡期继续沿用飞书 Bitable 的 `Docs` 换链路由（Phase 3 再彻底退役 Bitable）。

### 改造边界一览

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `shared-docs` 两版合并与站点适配/断链/产品名检查、图片条件上传、`@zilliz/mdtomd`、08:00 中文增量翻译底座、Docusaurus `<NextChannel>` 运行时、Nginx 屏蔽、UAT/Prod 同镜像部署及日文翻译链。 |
| **新增** | ① 手册级共享目录 `config/guides/{en,zh-CN}/`（每语种唯一 1 份 `Variables.json` / `product-names.yaml` / `fragments/`）；<br/>② 特性注册表 `releases/features.yaml` 与公共特性投影/Hotfix 提醒/一键清理引擎；<br/>③ `cloud-docs/guides/` 源码目录、`cloud-docs-validate` PR 必过检查、以及飞书存量导出与零回归 Diff CLI。 |
| **扩展** | ① 前置小重构：将 `shared-docs` 与 `localized-docs` 的变量/规则路径收口到 `config/guides/{en,zh-CN}/`（兼容旧历史凭据）；<br/>② `localized-docs` 支持 Cloud-only 英译中防噪音快进与 `native` 原生中文页；<br/>③ 过渡期 Fetch 混源路由识别 `cloud-docs` 并扩展飞书防误改守卫。 |
| **不动** | 不搬迁已结项的 `shared-docs/guides/pages/` 与 `localized-docs/zh-CN/guides/pages/` 页面目录；不改 `milvus-docs`、`md2md` 本体、外部 Jenkins 接口及 SDK Reference 既有流程。 |

> 完整数据契约、编译顺序、错误码与 `platform-privileges` 端到端 PR 走读见[技术设计 12 §2–§6](../design/12-cloud-only-authoring-and-feature-flags.md#2-数据契约)。

---

## 5. 存量页怎么平滑迁过来与推进路线

### 5.1 零回归存量迁移（复用 Phase 1 已验证的换链方式）
1. **自动导出 + 等价检查**：导出 CLI 直接读取 `origin/dev` 飞书快照，自动剥壳、对比 SaaS/BYOC 差异、改写飞书内部互链、把存量 `<NextChannel>` 转成 `<FeatureReplace>`；历史稳定图床图片**原样保留不重搬**，避免额外风控。每个迁移 PR 必须通过「迁前现网 MDX vs 迁后 Git 构建 MDX」零漂移对比后才合入 `master`。
2. **换链激活 + 防误改接管**：在飞书表格中把该批记录的 `Docs` 链接切到 `cloud-docs` 目录，经只读 Fetch 预检与正式 Fetch 验收上线，并由飞书所有权守卫拦截后续旧稿误改；过渡期保留旧飞书链接映射，确保未迁移页指向已迁移页不断链。英文稳定 1 次 Fetch 后，用既有的中文导入工具切流同批中文。

### 5.2 分波次推进（与 Phase 1 共源扩面收尾解耦并行）

| 波次 | 范围 | 前置约束与目标 |
|---|---|---|
| **前置收口** | `config/guides/{en,zh-CN}/` 迁址 + 特性与 `cloud-docs` 工具链合入 | 95 篇存量 EN/ZH 零漂移回归通过 |
| **Wave 0（试点）** | 6–8 篇确定性 Cloud-only 样本（含 `platform-privileges`、双手册差异页、整页 `NEXT`/`RETIRE-IN-NEXT`、1 篇原生中文页） | 跑通 8 类试点验收场景（详见[技术设计 12 §8.1](../design/12-cloud-only-authoring-and-feature-flags.md#81-wave-0-试点-8-类通过条件明细)）与真实保留产物隔离回放 |
| **Wave 1** | Get Started、Deployment、Lake-Search 等纯 Cloud 新能力 + 15 篇原生中文页 | 无共源争议，与 Phase 1 收尾完全并行 |
| **Wave 2** | Management 确定性云流程（RBAC、计费、集群管理、云商集成）+ Tools 确定性页 | 与 Phase 1 收尾并行；同步可提前启动 Phase 3 目录 Shadow Mode |
| **Wave 3（收尾）** | Phase 1 共源扩面裁决后确认归属 Cloud-only 的剩余页面 | 等 Phase 1 共源清零台账锁定后收尾，确保 0 误迁、100% Guides 正文上 Git |

### 5.3 完成定义（DoD）
1. 全部确认归属 Cloud-only 的英文与中文 Guides（含 15 篇原生中文页）已在 `master` 建仓并在 `dev` 激活，飞书正文编辑权 100% 退役。
2. 至少完成 1 个真实跨页特性（如 `service-account`）的完整闭环验证：并行 Hotfix → `features.yaml` 单行上线 → `cleanup-feature` 字节等价清理 → 中文翻译零噪音。
3. 全站 URL、标题锚点、SaaS/BYOC 双手册产出、图片可访问性与日文翻译输入清单 0 回归。

---

## 6. 留给评审会拍板的 3 件事

以下 3 项细则待评审会确认（推荐方向已在技术设计中落位，拍板后即可启动工程排期）：

| 议题 | 选项 | 推荐 |
|---|---|---|
| **1. `releases/features.yaml` 谁来审批** | A. 独立 `CODEOWNERS` 收口至文档负责人（写作与发版权限分离）；B. 与普通正文共用团队审批 | **推荐 A** |
| **2. Hotfix 过期提醒的门禁强度** | A. 非阻断强提示 + PR 勾选确认（优先保障线上急修时效）；B. 未显式消除则 CI 失败阻断 | **推荐 A** |
| **3. 存量 25 篇 `<NextChannel>` 归类策略** | A. 导出默认归 `legacy-next`，对已知大特性（如 `service-account`）直接具名；B. 强制全部考证具名后才允许迁移 | **推荐 A** |

---

相关文档：[技术设计 12（完整契约与验收明细）](../design/12-cloud-only-authoring-and-feature-flags.md) · [Phase 3：Git 目录与飞书退役](./git-catalog-and-feishu-retirement.md) · [工程实施计划](../implementation/cloud-only-and-catalog-roadmap.md)

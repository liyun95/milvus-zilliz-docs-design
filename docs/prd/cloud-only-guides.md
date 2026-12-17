# Phase 2 产品需求：Cloud-only Guides 上 Git

Phase 1 已完成与 `milvus-docs` 共源文档的迁移以及对应的中文翻译改造。本期 **Phase 2** 聚焦将 Zilliz Cloud 独有（Cloud-only）的中英文 Guides 正文迁入 Git。后续目录导航迁入 Git（`toc/`）与退役飞书多维表格归属 [Phase 3](./git-toc-and-feishu-retirement.md)，按特性发布升级归属 [Phase 4](./feature-based-release.md)，详细技术契约见[技术设计 12](../design/12-cloud-only-guides.md)。

---

## 1. 为什么改与改造目标

### 1.1 现状

目前，Zilliz Cloud 独有文档（账号、权限、计费、集群管理、网络与云商集成、Lake-Search 以及中国站独有文档等）仍留在飞书文档中编写，主要存在两个问题：

1. **缺少 Git 协作与质量护栏**：中英文 Cloud-only 正文无法走 PR 审校、版本对比和自动化断链检查，也无法与代码或目录变更协同评审。
2. **阻碍飞书多维表格退役**：只要还有正文留在飞书，发布流水线就必须维持飞书 API 抓取与表分片（耗时约 70 分钟），无法进入 Phase 3 的纯 Git 发布阶段。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 统一仓库布局与零图片入库** | Cloud-only 英文落入 `cloud-docs/guides/`，中文统一落入 `localized-docs/zh-CN/guides/`；写稿时可直接在编辑器 `Cmd+V` 贴图，提 PR 后由 Bot 自动上传 S3/OSS、替换绝对 URL 并剥离本地图片，确保 `master` 与 PR 历史零图片残留 | [第 2 节](#2-全局仓库布局与职责分工) |
| **2. 一份源稿输出 SaaS 与 BYOC 两本手册** | 每页只需 1 份简洁的 `page.yaml` 与 1 份 `source.md`，由 `page.yaml` 的 `publish` 接管飞书表格的 `targets` 列，通过变量与既有 `<include target="saas\|paas">` 标签自动编出双手册 | [第 3 节](#3-一篇-cloud-only-文档怎么写) |
| **3. 英文汇流、中文两类路径无缝承接** | Cloud-only 与共源英文在 `dev` 汇合为完全同构的英文成品；英译中页直接复用 Phase 1 增量翻译，中文站原生独有页（`mode: zh_only`）通过 Git PR 直接维护 | [第 4 节](#4-怎样接入现有中英文工具链) |
| **4. 存量平滑迁移，直奔退役飞书** | 飞书存量页经工具自动导出、逐页零漂移对比后分批切换；过渡期直接沿用既有 `<NextChannel>` 零新语法成本，最快完成全量正文上 Git 并解锁 Phase 3 | [第 5 节](#5-存量页怎么平滑迁过来与推进路线) |

---

## 2. 全局仓库布局与职责分工

### 2.1 `zdoc master` 目录结构

所有人工维护的源稿与配置统一存放在 `zdoc` `master` 分支，编译生成的网站文件自动写入 `dev` 分支（严禁手改 `dev`）。Phase 2 涉及的 Guides 顶层目录关系如下：

```text
zdoc (master)
├── config/guides/                  # [Phase 2 前置收口] Guides 手册级唯一共享配置（英文与中文各 1 份 Variables.json 等）
├── shared-docs/guides/             # [Phase 1 已有] Milvus 共源英文配方（pages/、source.yaml、links.yaml）
├── cloud-docs/guides/              # [Phase 2 新增] Cloud-only 英文源稿（纯文本，零二进制图片入库）
│   └── pages/<page-id>/            #   按页隔离：page.yaml + source.md
└── localized-docs/zh-CN/guides/    # [Phase 1 已有 · Phase 2 扩展] 全部中文源稿（共源译文 + Cloud-only 译文 + 原生中文）
    └── pages/<page-id>/            #   按页隔离：page.yaml + source.md（原生中文页 mode: zh_only，无 .baseline.json）
```

> **前置收口备注**：为避免 `cloud-docs` 复制出第二份 `Variables.json`，本期顺手将 Phase 1 原本放在 `shared-docs/guides/` 与 `localized-docs/zh-CN/guides/` 的共用变量表和英文产品名规则提升到 `config/guides/{en,zh-CN}/`（上游专属的 `source.yaml`/`links.yaml` 仍留在 `shared-docs/guides/`；中文继续沿用 `config/translation/zh-CN-common.json`，具体兼容细则见[技术设计 12 §1.2](../design/12-cloud-only-guides.md#12-master-目录结构与-cd-wp0-前置共享资产收口)）。

图片采用**“本地无感贴图 + PR Bot 自动上云剥离 + 零图片入库”**机制（避免高频截图导致 `zdoc` 仓库持续膨胀）：
- **写作体验接近飞书**：仓库预置 `.vscode/settings.json`，文档工程师在 VS Code / Cursor 里写 `source.md` 时直接 **`Cmd+V` 粘贴截图**（自动暂存至 `assets/` 并正常本地预览），1 张或 10 张图都照常提交到 `zilliztech/zdoc` 同仓分支提 PR（`assets/` 不放进 `.gitignore`，否则无法随 PR 传给 Bot）。
- **PR Bot 自动上传与历史清理**：PR 只要检测到本地图片，GitHub Action Bot 在 10–20 秒内自动完成 4 件事：① 英文图上传 AWS S3（`shared/<sha256>.<ext>`），中文换 UI 截图上传阿里云 OSS；② 将 `source.md` 中所有本地路径原地替换为不可变 HTTPS 绝对 URL；③ 删除 PR 里的本地图片文件；④ 通过 `--force-with-lease` 将 PR 重写为不含任何图片的干净提交，并在 PR 评论区贴出图片预览与同步提示（后续纯文字审校修改不再触发 Bot，不打断评审）。
- **合并硬门禁**：`cloud-docs-validate` 强制拦截任何含本地图片文件、本地相对图片路径或非官方图床 URL 的 PR 合入 `master`，保证 `master` 与 PR 历史均为 0 图片残留。

### 2.2 角色与文件维护职责

| 目录 / 文件 | 谁来写 | 谁来审批 | 什么时候改 |
|---|---|---|---|
| 临时截图（写作期 `assets/`） | 文档工程师本地暂存 / PR Bot 自动剥离 | CI 零入库门禁自动把关 | 新增或换图时随同仓 PR 提交，Bot 自动上传 S3/OSS 并删除（存量图片保留现网 URL 不重搬） |
| `config/guides/{en,zh-CN}/` | 文档工程师 | 文档团队 `CODEOWNERS` | 新增公共变量、产品名放行项或跨页片段时（低频） |
| `cloud-docs/guides/pages/<page-id>/` | 文档工程师 | 文档团队 `CODEOWNERS` | 日常新增或修订 Cloud-only 英文文档时 |
| `localized-docs/zh-CN/guides/pages/<page-id>/`（英译中） | 08:00 翻译工具起草 / 文档工程师修订 | 文档团队 `CODEOWNERS` | 英文更新触发滚动 PR 时，或人工直接润色时 |
| `localized-docs/zh-CN/guides/pages/<page-id>/`（原生中文） | 文档工程师 | 文档团队 `CODEOWNERS` | 日常维护中国站独有文档时（`mode: zh_only`，正文即同目录 `source.md`，无英文基线） |
| `dev` 产物目录（`content/`、`generated/`） | 发布流水线自动生成 | CI 门禁自动校验 | 禁止人工手改；任何问题回到 `master` 对应源文件修改 |

---

## 3. 一篇 Cloud-only 文档怎么写

每篇页面由同目录下的两个文件组成：**`page.yaml`（编译配置）+ `source.md`（唯一正文源稿）**，无需分别为 SaaS 和 BYOC 复制两份正文。

### 3.1 页面配置 `page.yaml` 长什么样

英文 Cloud-only 页面沿用 `shared-docs` 的配置风格，只需声明输出到哪几本手册及路径（标题写在 `source.md` 一级标题内，目录名即 `page_id`，无需重复手填）。**页面迁入 `cloud-docs` 后，以 `page.yaml` 的 `publish` 接管飞书多维表格里的 `targets` 列**；Phase 2 过渡期飞书表格只保留侧边栏目录结构与整页 `current / next` 通道控制：

```yaml
# cloud-docs/guides/pages/prometheus-monitoring/page.yaml
schema_version: 1
publish:
  - manual: guides
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
  - manual: guides-byoc
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
```

中文页面统一放在 `localized-docs/zh-CN/guides/pages/<page-id>/` 下。以下示例沿用 Phase 2 的显式输出配置，分别展示双手册发布和自定义编译路径。

> **待上线的中文建页规则**。新译页默认只继承英文 `guides` 的路径，中文原创页默认输出到 `guides` 下的 `tutorials/<page-id>`。两类新页均可省略 `publish`，目录位置由中文 TOC 决定。维护旧页时保留现有配置。最小示例见[技术设计 12 §2.2](../design/12-cloud-only-guides.md)。

```yaml
# 双手册译页（首译 PR 创建 source.md 和 .baseline.json）
# localized-docs/zh-CN/guides/pages/prometheus-monitoring/page.yaml
schema_version: 1
mode: incremental
en_source:
  manual: guides                  # 英文输入手册，默认 guides，可省略
  cloud_page: prometheus-monitoring
publish:
  - manual: guides
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
  - manual: guides-byoc
    path: tutorials/management/metrics-alerts/observability-integrations/prometheus-monitoring
```

```yaml
# 中国站原创页（同目录存放中文正文 source.md，无 en_source 与 .baseline.json）
# localized-docs/zh-CN/guides/pages/siliconflow/page.yaml
schema_version: 1
mode: zh_only
publish:
  - manual: guides
    path: tutorials/development/function/text-embedding-funcs/siliconflow
```

### 3.2 正文源稿 `source.md` 长什么样

大多数共用说明只写一次；产品名与默认连接地址用 `{{var.*}}` 引用 `config/guides/{en,zh-CN}/Variables.json`；只有 SaaS 与 BYOC 文案确实不同时，直接复用 `zdoc` 既有的 `<include target="saas">`、`<include target="paas">`（`paas` 对应 BYOC 手册）或 `<exclude>` 包裹局部段落，不新造标签：

```mdx
# Billing Overview

You can review invoices and usage metrics for {{var.product_name}} at any time.

![Billing console](https://zdoc-images.s3.us-west-2.amazonaws.com/shared/9f86d081...a4c2.png)

<include target="saas">
Manage payment methods and invoices in the **Billing** tab of the Zilliz Cloud console.
</include>

<include target="paas">
Billing is settled through your cloud provider marketplace subscription.
</include>
```

- **插图写法**：写作时在 VS Code / Cursor 里直接 `Cmd+V` 贴本地截图预览，提交同仓 PR 后由 Bot 自动上传 S3/OSS 并替换为上面的 HTTPS 绝对路径，无需手工填写或管理图床 URL；若使用自动截图 Agent，也可以直接调用统一上传命令写入绝对路径。
- **待发内容过渡方式**：Phase 2 专注完成全量正文迁仓，待发差异直接沿用既有的 `<NextChannel>`（编译期拆双通道校验锚点与链接后再合并输出，零新语法学习负担）；待 Phase 3 完成 `toc/` 上 Git 与飞书退役后，在 [Phase 4：按特性发布](./feature-based-release.md) 统一升级为覆盖段落级与整页级的 `<Feature>` 开关。

> 完整 `page.yaml` 字段枚举、`bilingual_sync` 开关、`<include>/<exclude>` 规则与 PR 校验见[技术设计 12 §2–§3](../design/12-cloud-only-guides.md#2-数据契约)。

---

## 4. 怎样接入现有中英文工具链

Phase 2 复用 Phase 1 已验证的编译与翻译底座，关键在于让两路英文在 `dev` 汇合成同构产物，从而让中文翻译与下游发布零重复建设：

![Phase 2 目标工具链与全数据流：泳道一为英文生产，Phase 1 共源英文与 Phase 2 新增的 Cloud-only 英文共用 config/guides/en/，经既有产品过滤与 md2md 编译后在英文 Fetch 汇合输出完全同构的 dev 英文成品；泳道二为中文源码，英译中页（共源与 Cloud-only）统一消费 dev 英文走既有 08:00 增量翻译，中文站原生独有页（mode: zh_only）直接人工 PR 维护，共用 config/guides/zh-CN/；泳道三为双语发布，沿用既有 UAT/Prod 同镜像部署，飞书快照仅用于一次性导入。](../assets/cloud-only-source-map.png)

图 1 · Phase 2 目标工具链与全数据流

1. **英文生产汇流**：`shared-docs` 与 `cloud-docs` 共用 `config/guides/en/`，编译后都在 `dev:content/en/{guides,byoc}/` 输出完全一致的英文成品。
2. **中文两类路径统一收口**：
   - **英译中增量翻译（共源 + Cloud-only）**：在 `page.yaml` 指向英文 `shared_page` 或 `cloud_page`，沿用 `mode: incremental`（默认中英文各自独立发版，仅极少数双语同发页显式声明 `bilingual_sync: true`，向后兼容已有配置中的 `sync_policy`），直接复用 Phase 1 的 08:00 增量翻译、代码块三档保护、`<UI>` 标签与一轮人工审校门禁。
   - **中国站原生独有页（`mode: zh_only`）**（如阿里云/腾讯云集成、按量与包年包月计费、SiliconFlow 等）：正文直接放在 `localized-docs/zh-CN/guides/pages/<page-id>/source.md`，在 `page.yaml` 标记 `mode: zh_only`（无 `en_source`、无 `.baseline.json`、自动跳过 08:00 翻译调度），由文档工程师直接提 PR 维护，校验通过后按发布目标编译。
3. **下游发布沿用**：英文、日文（`ja-JP`）与中文站的构建、Nginx 屏蔽路由与同镜像部署全部沿用；过渡期继续通过飞书表格的 `Docs` 链接完成混源路由，待 Phase 3 统一退役飞书多维表格。

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `shared-docs` 产品过滤（`<include>/<exclude>`）/站点适配/两版合并器/产品名检查、英文 `shared/` S3 图片条件上传、`@zilliz/mdtomd`、08:00 中文增量翻译底座、Docusaurus 运行时、Nginx 屏蔽路由、同镜像部署及日文翻译链。 |
| **新增** | `config/guides/{en,zh-CN}/` 手册级共享目录、`cloud-docs/guides/` 源码目录、`cloud-docs-image-offload` PR 自动上云剥离 Bot 与统一 `image upload` 模块、`zdoc` 站内互链/锚点校验与 `cloud-docs-validate` 门禁（含零图片入库校验）、飞书存量自动导出与零回归 Diff CLI。 |
| **扩展** | 前置收口将 `shared-docs` 与 `localized-docs` 的共用变量/规则路径迁至 `config/guides/`（兼容旧历史凭据）；`localized-docs` 扩展支持 `en_source.cloud_page`、`mode: zh_only`、`publish`/BYOC 过滤与可选 `bilingual_sync`；过渡期英文 `cloud-docs` 路由升级为按 `page_url` 绑定、防双源重名并扩展飞书防误改守卫。 |
| **不动** | 不搬迁 `shared-docs/guides/pages/` 与 `localized-docs/zh-CN/guides/pages/` 页面目录；不改 `milvus-docs`、`md2md` 本体、外部 Jenkins 接口及 SDK Reference 既有流程。 |

---

## 5. 存量页怎么平滑迁过来与推进路线

### 5.1 零回归迁移机制

1. **自动导出与迁前/迁后对比**：导出 CLI 直接读取 `origin/dev` 飞书快照，自动剥离发布壳子、比对 SaaS/BYOC 差异、改写飞书内部互链、按原样保留存量 `<NextChannel>` 与稳定图床 URL（不重搬存量图；现网按 H2 自动拆页的 `faqs` 同步拆分为独立页面）。每个迁移 PR 必须通过迁前与迁后 MDX 零漂移比对才允许合入。
2. **换链激活与旧链接保护**：沿用 Phase 1 换链方式，在飞书表格将 `Docs` 指向 `cloud-docs` 页面目录，经只读预检与正式 Fetch 验收上线，并由飞书所有权守卫拦截旧稿误改；过渡期保留旧飞书链接映射，确保尚未迁移的飞书页指向已迁移页不断链。英文稳定 1 次 Fetch 后，用既有的中文导入工具切流同批中文。

### 5.2 分波次推进（与 Phase 1 共源扩面收尾并行）

| 波次 | 范围 | 前置约束与验收目标 |
|---|---|---|
| **前置收口** | `config/guides/{en,zh-CN}/` 迁址 + `cloud-docs` 编译/校验链合入 | 已有共源 EN/ZH 页面零漂移回归通过 |
| **Wave 0（试点）** | 精选 6–8 篇确定性 Cloud-only 样本（覆盖双手册差异、多图互链、含 `<NextChannel>` 表格页与原生中文页） | 通过试点验收场景（详见[技术设计 12 §6](../design/12-cloud-only-guides.md#6-试点通过条件明细)）与真实保留产物隔离回放 |
| **Wave 1** | Get Started、Deployment、Lake-Search 等纯 Cloud 新能力 + 原生中文独有页 | 无共源争议，与 Phase 1 收尾并行推进 |
| **Wave 2** | Management 确定性云流程（RBAC、计费、集群管理、云商集成）+ Tools 确定性页 | 与 Phase 1 收尾并行；同步提前启动 Phase 3 `toc/` Shadow Mode |
| **Wave 3（收尾）** | Phase 1 共源扩面裁决后确认归属 Cloud-only 的剩余页面 | 等 Phase 1 共源清零台账锁定后收尾，确保 0 误迁、100% Guides 正文上 Git |

### 5.3 完成定义（DoD）

1. Guides 手册级共享资产已收口至 `config/guides/{en,zh-CN}/`，全站英文与中文 Guides 各自仅维护唯一 1 份 `Variables.json`，并上线 PR 图片自动上云剥离 Bot 与零图片入库硬门禁。
2. 全部确认归属 Cloud-only 的英文与中文 Guides（含中国站原生中文页）已完成迁仓与切流，飞书正文编辑权 100% 退役。
3. 全站 URL、标题锚点、SaaS/BYOC 双手册产出、图片可访问性与日文翻译输入清单 0 回归。

---

相关文档：[技术设计 12：Cloud-only Guides](../design/12-cloud-only-guides.md) · [Phase 3：Git 目录（`toc/`）与飞书退役](./git-toc-and-feishu-retirement.md) · [Phase 4：按特性发布](./feature-based-release.md) · [工程实施计划](../implementation/phase-2-to-4-roadmap.md)

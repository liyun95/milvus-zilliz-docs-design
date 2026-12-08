# Phase 3 产品需求：Git 目录（`toc/`）、飞书多维表格退役与纯 Git 自动发布

Phase 1 与 [Phase 2](./cloud-only-guides.md) 完成后，全部中英文 Guides 正文已迁入 Git。本期 **Phase 3** 将中英文 Guides 的侧边栏目录从飞书多维表格迁入 Git（`toc/` 目录，类比 `milvus-docs` 的 `menuStructure`），彻底退役飞书多维表格，并上线合并 PR 自动触发的快速发布。详细工程实现与契约见[技术设计 13](../design/13-git-toc-and-pure-git-fetch.md)。

---

## 1. 为什么改与改造目标

### 1.1 现状

虽然所有正文都已迁入 Git，但中英文官网的侧边栏导航和“整页是否上线”仍然管在两张飞书多维表格里，日常维护存在三个明显痛点：

1. **发布太慢、等待时间长**：文档 PR 合入 `master` 后，还要先走一轮同步，再等最长 8 小时的定时抓取，最后跑约 70 分钟才能写入 `dev` 分支（之后再由 Jenkins 部署到 UAT），改一个错别字也要等上数小时。
2. **改正文与改目录割裂，且容易改出坏页面**：正文在 Git 提 PR 审校，新增页面、调整侧边栏顺序却还要跑回飞书表格手工操作，既没有评审记录也没法一键回滚；如果一次要拆分旧页面（把新页放开上线 + 把旧页删掉），在表格里必须分两步手工改，中间万一撞上定时发布，网站就会短暂出现缺页或重复页。另外，部分侧边栏标题和顺序还散落在代码仓库的历史补丁里，改目录的人很难一眼看全。
3. **持续受限于飞书稳定性**：只要目录还留在飞书，每次全站发布都依赖飞书接口拉取，一旦遇到接口限流或凭证过期，全站文档发布就会被卡住。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 用 Git 管目录，清晰易查** | 中英文各自在 `toc/` 维护按大模块拆分的 YAML 目录文件，收拢所有历史侧边栏补丁；改模块名、调顺序都不挪动正文文件 | [第 2 节](#2-目录布局与职责分工) |
| **2. 正文与目录同一个 PR 搞定** | 新增页面、拆分旧页、调整侧边栏顺序全部在同一个 PR 里完成评审与一键回滚，告别去飞书表格二次录入 | [第 3 节](#3-一份-toc-目录怎么写) |
| **3. 合入即发布，几分钟写入 `dev`** | 文档或目录 PR 合入 `master` 后自动触发增量编译，只重编改动页面和侧边栏，典型 3–8 分钟即可写入 `dev`（随后走既有 Jenkins 部署至 UAT） | [第 4 节](#4-发布体验怎么变快) |
| **4. 先双跑核对，再零停机退役飞书** | 切换前先让 Git 目录与飞书表格同步试跑几天，确认两边生成的侧边栏和网址完全一致再切换，并保留短期只读回退窗 | [第 5 节](#5-怎么平滑退役飞书表格与验收标准) |

---

## 2. 目录布局与职责分工

### 2.1 `toc/` 目录结构

英文和中文 Guides 各自存在独有页面且顶层分组命名不同，因此各自维护一套目录树，按官网一级导航模块拆分为多个小 YAML 文件（避免多人同时改目录互相冲突）：

```text
zdoc (master)
└── toc/
    ├── en/guides/
    │   ├── index.yaml              # 英文一级导航模块顺序、名称与文件清单
    │   ├── get-started.yaml        # Get Started 分区下的所有页面与子分组
    │   ├── development.yaml        # Development 分区
    │   ├── management.yaml         # Management 分区
    │   ├── releases.yaml           # 独立发版说明侧边栏
    │   └── ...                     # 其余一级分区文件
    └── zh-CN/guides/
        ├── index.yaml              # 中文一级导航模块顺序、名称与文件清单
        ├── get-started.yaml
        ├── development.yaml
        ├── releases.yaml
        └── ...
```

这套目录有三条直观规则，日常维护零心智负担：
- **一级模块看 `index.yaml`，二级及以下看分区文件**：`index.yaml` 只控制官网最顶层的大模块顺序、显示名称和指向哪个子文件；二级、三级子菜单全部嵌套写在对应分区文件里。
- **模块改名、文件改名、调顺序都零风险**：一级模块想改显示名，改 `index.yaml` 里的 `label` 即可；想顺手改文件名，在同一 PR 同步重命名文件和 `index.yaml` 里的 `file:` 即可。因为对外网址是扁平的（`/docs/<page-id>`），文件名和侧边栏分组调整**既不会导致断链，也不需要挪动正文文件**，且分类保留稳定内部标识，不会破坏已有日文侧边栏翻译。
- **目录与页面配置各司其职**：页面“输出到哪几本手册（SaaS / BYOC）、带不带 Beta 标签”只写在页面自己的 `page.yaml`；`toc/` 只管“摆在侧边栏哪里、整页上不上线”，不重复填同一份配置。

### 2.2 角色与维护职责

| 文件 / 动作 | 谁来改 | 谁来审批 | 什么时候改 |
|---|---|---|---|
| `toc/{en,zh-CN}/guides/<分区>.yaml` | 文档工程师 | 文档团队 `CODEOWNERS` | 新增/删除页面入口、调整侧边栏顺序、控制整页先上 UAT 或准备下线时 |
| `toc/{en,zh-CN}/guides/index.yaml` | 文档工程师 / 文档负责人 | 文档负责人复核 | 增删或重排官网一级大模块时（低频） |
| 飞书 Guides 多维表格 | 切换后冻结为只读 | 仅应急回退时解冻 | 切换前作为权威源；切换后只读归档保留 1–2 周，满期后彻底退役 |

> **范围说明**：本期专注把 Guides 英文与中文目录迁入 Git 并退役两张 Guides 飞书多维表格；SDK Reference（`python`/`java`/`go`/`cpp`）继续独立运行，互不阻塞。

---

## 3. 一份 `toc/` 目录怎么写

日常改目录只需要看懂两类文件：**`index.yaml`（总目录清单）** 和 **分区文件（如 `management.yaml`）**。

### 3.1 总目录清单 `index.yaml` 长什么样

只需列出官网一级模块的先后顺序、显示名称，以及对应的子文件名：

```yaml
# toc/en/guides/index.yaml
schema_version: 1
site: en
manual: guides
sections:
  - { file: get-started.yaml,  id: get-started,  label: Get Started }
  - { file: development.yaml,  id: development,  label: Development }
  - { file: management.yaml,   id: management,   label: Management }
  - { file: tools.yaml,        id: tools,        label: Tools }
  # ... 其余一级模块
```

### 3.2 分区文件（如 `management.yaml`）长什么样

分区文件承接原飞书表格里的全部 4 类导航项：**正文页（`canonical`）**、**子分组（`section`）**、**站内锚点引用（`ref`）**、**外链或跨手册入口（`link`）**。

```yaml
# toc/en/guides/management.yaml
schema_version: 1
items:
  - type: section                                          # 二级子分组（支持继续嵌套）
    id: access-control
    label: Access Control
    items:
      - type: canonical                                    # 1. 普通已上线正文页（默认双手册、默认 current）
        page: platform-privileges

      - type: canonical                                    # 2. 仅 UAT 预览的新页（Prod 自动隐藏 404）
        page: service-accounts-v2
        channel: next

      - type: canonical                                    # 3. 准备下线的旧页（Prod 仍可见，UAT 已隐藏）
        page: custom-api-keys-legacy
        channel: retire-in-next

      - type: canonical                                    # 4. 仅在 SaaS 显示、或暂不公开的草稿登记
        page: billing-draft
        targets: [saas]                                    # 可选：需要收窄到单手册时才写（saas | paas）
        status: hidden                                     # 可选：已登记在目录，但暂不生成网页

  - type: ref                                              # 站内跨目录引用（PR 自动校验目标页与锚点存在）
    ref_page: filtered-search
    anchor: iterative-filtering
    label: Iterative Filtering

  - type: link                                             # 外链或跨手册跳转入口
    label: Python SDK
    href: /reference/python/python
```

> 完整字段说明（如发版说明独立侧边栏、分类图标 `icon`、默认折叠 `collapsed`、分类首页 `landing_page` 及导出时自动保留的日文翻译键）与 PR 静态校验规则见[技术设计 13 §2](../design/13-git-toc-and-pure-git-fetch.md#2-toc-yaml-schema-与历史补丁收编)。

### 3.3 高频操作前后对比

看懂上面两份文件后，日常改目录和改正文就合二为一了：

| 高频工作场景 | 以前（飞书多维表格） | 改造后（Git `toc/`） |
|---|---|---|
| **新增一页并挂目录** | 提正文 PR → 等合入 → 去飞书表格建行、贴链接、调顺序 → 等下一次 Fetch 写入 `dev` | **同一个 PR** 里写好正文并在对应分区 YAML 加一行；CI 自动拦截漏挂目录、重名网址或断链，合入数分钟即写入 `dev` |
| **拆分旧页为两篇新页** | 表格里建新行标 `NEXT`、旧行标 `RETIRE-IN-NEXT`；发版时手动分两步改表格，中间撞 Fetch 就会发坏 | 预演期单 PR 写好 `next` 与 `retire-in-next`；发版时**单 PR 一次提交放开新页并删掉旧页**，绝无中间坏态（Prod 上线后再提 301 跳转 PR） |
| **调整侧边栏顺序或改名** | 改飞书表格，还要翻代码里的历史补丁，没有评审记录 | 改分区 YAML 或 `index.yaml` 提 PR，PR 自动展示 SaaS / BYOC 双手册侧边栏变化，随时可一键回滚 |
| **英文加了新页怕中文漏挂** | 全靠人工口头同步 | 英文目录增删页面时，CI 在 PR 里自动列出中文目录对照清单提醒跟进 |

---

## 4. 发布体验怎么变快

飞书多维表格退役后，发布流水线不再需要等待定时窗口、也不再调用飞书接口做全量表分片抓取，而是改为**合入即发布的纯 Git 增量流水线**：

![发布链路对比：上方现状为 PR 合入 master 后先跑约 15 分钟 sync-master-tooling-to-dev、再等待最长 8 小时定时窗口、最后跑约 69 分钟 17+ 路飞书 API 抓取与表分片写入 dev；下方 Phase 3 为文档或目录 PR 合入 master 后自动触发纯 Git 增量发布，复用 docs-production-dev 串行锁与并发合批拉取最新 HEAD，按 git diff 精准重编改动页与双侧边栏，一次原子写入 dev，全程约 3 至 8 分钟且零飞书凭证，随后照常由 Jenkins 部署至 UAT/Prod。](../assets/phase3-pure-git-publish.png)

图 1 · 发布链路对比：飞书多维表格时代（现状）vs 纯 Git 自动增量发布（Phase 3）

从 PR 合入 `master` 到写入 `dev` 分支，耗时从“小时级”降到“分钟级”，核心来自三点变化：
1. **合入自动触发，消除两段等待**：文档或 `toc/` PR 合入 `master` 后直接触发增量编译并一次写入 `dev`，不再先跑一遍源码同步再去苦等定时 Fetch。
2. **只编改动部分，不重跑全站**：系统根据 Git 变更记录只重新编译改动的页面与侧边栏，未改动页面直接沿用现有产物，典型耗时 **3–8 分钟完成写入 `dev`**（写入 `dev` 后，UAT 与 Prod 站点继续沿用既有 Jenkins 镜像构建与部署流程，不改变外部 Jenkins 边界）。
3. **连续合入自动合批**：短时间内多人连续合入多个 PR 时，排队中的任务会自动合并消费最新代码，既保证首个 PR 零等待响应，又不会挤爆发布队列；如果某次构建失败，`dev` 保持原样，修复 PR 合入后自动补齐全部增量。

> 纯工具/前端/Nginx 配置改动仍走原有工具同步流程；每日低频定时任务保留用于一致性巡检和未迁离 Drive 的 SDK Reference 抓取。具体分流契约、日文翻译联动与 `shared-docs` 适配细节见[技术设计 13 §2.3 与 §5](../design/13-git-toc-and-pure-git-fetch.md#5-纯-git-增量自动发布与单一-push-master-分流架构)。

---

## 5. 怎么平滑退役飞书表格与验收标准

为了确保全站几百个页面和双语侧边栏切换“零事故”，我们绝不盲切，而是分四步平滑交接。其中最核心的安全网是第一步的**双跑比对（Shadow Mode）**：
- 在正式切换前，网站依然完全以飞书表格为准，线上零影响；
- 同时，后台用导出好的 Git `toc/` 同步试跑，自动比对两边生成的 SaaS/BYOC 侧边栏、发版说明菜单、站内跳转链接、UAT 屏蔽名单和日文侧边栏标签；
- 只有确认**连续 3–5 天真实发布的比对差异全部为 0**，才把权威源切到 Git，并将飞书表格设为只读归档保留 1–2 周应急回退窗，满期确认稳定后再彻底清理飞书相关代码与凭证。

![飞书 Guides 多维表格四步零停机退役路线与退出门槛：Step 1 导出与影子比对（可与 Phase 2 Wave 2 并行，退出门槛为连续 3 至 5 天 Shadow Diff 等于 0）；Step 2 切权威与只读归档（UAT/Prod 验收通过并收回 Bitable 写权限，保留 1 至 2 周可配置回退窗）；Step 3 上线纯 Git 自动增量发布（典型 PR 写入 dev 小于等于 10 分钟）；Step 4 零飞书凭证清理收官（移除 Guides 飞书 API 凭证与冗余代码，SDK Reference 零回归）。](../assets/phase3-retirement-roadmap.png)

图 2 · 飞书 Guides 多维表格四步零停机退役路线与退出门槛

### 5.1 完成定义（DoD）

1. 中英文 Guides 侧边栏与整页通道 100% 由 `master:toc/` 驱动，飞书 Guides 多维表格已只读归档，历史侧边栏硬编码补丁已全部清除。
2. 文档或目录 PR 合入 `master` 后自动触发增量发布写入 `dev`，典型耗时 ≤ 10 分钟，并发连合自动合批且单次失败可自愈。
3. 移除 Guides 全部飞书 API 凭证后，全站构建、UAT 屏蔽路由、中/日文翻译链及 SDK Reference 均零回归通过验收。

### 5.2 已确认的关键规则

| 议题 | 已确认方案 | 说明 |
|---|---|---|
| **1. 合入后是否人为延迟等待** | **不加人工延迟，走队列自动合批** | 首个 PR 零等待立即启动；排队期间新合入的 PR 自动合批消费最新代码 |
| **2. 暂不上线页面的登记方式** | **在 `toc/` 显式标 `status: hidden`，禁止遗漏孤儿页** | 所有页面在目录中可见可查，避免漏挂导航；仅极少数特殊落地页例外允许不挂目录 |
| **3. 切换后飞书表格保留多久** | **只读归档保留 1–2 周回退窗** | 零成本留一道兜底安全网，满期稳定后彻底清理飞书代码与凭证 |

---

相关文档：[技术设计 13：Git 目录（`toc/`）、飞书退役与纯 Git 发布](../design/13-git-toc-and-pure-git-fetch.md) · [Phase 2：Cloud-only Guides 上 Git](./cloud-only-guides.md) · [Phase 4：按特性发布](./feature-based-release.md) · [工程实施计划](../implementation/phase-2-to-4-roadmap.md)

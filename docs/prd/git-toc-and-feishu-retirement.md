# Phase 3 产品需求：Git 目录（`toc/`）、飞书多维表格退役与纯 Git 自动发布

Phase 1 与 [Phase 2](./cloud-only-guides.md) 完成后，全部中英文 Guides 正文已迁入 Git。本期 **Phase 3** 将中英文 Guides 的侧边栏目录从飞书多维表格迁入 Git（`toc/` 目录，类比 `milvus-docs` 的 `menuStructure`），彻底退役飞书多维表格，并上线合并 PR 自动触发的快速发布。详细工程实现与契约见[技术设计 13](../design/13-git-toc-and-pure-git-fetch.md)。

---

## 1. 为什么改与改造目标

截至 2026-12-21，Git 目录和自动发布已运行。飞书依赖清理与耗时目标仍待验收。

### 1.1 迁移前的情况

虽然所有正文都已迁入 Git，但中英文官网的侧边栏导航和“整页是否上线”仍然管在两张飞书多维表格里，日常维护存在三个明显痛点：

1. **发布太慢、等待时间长**：文档 PR 合入 `master` 后，还要先走一轮同步，再等最长 8 小时的定时抓取，最后跑约 70 分钟才能写入 `dev` 分支（之后再由 Jenkins 部署到 UAT），改一个错别字也要等上数小时。
2. **改正文与改目录割裂，且容易改出坏页面**：正文在 Git 提 PR 审校，新增页面、调整侧边栏顺序却还要跑回飞书表格手工操作，既没有评审记录也没法一键回滚；如果一次要拆分旧页面（把新页放开上线 + 把旧页删掉），在表格里必须分两步手工改，中间万一撞上定时发布，网站就会短暂出现缺页或重复页。另外，部分侧边栏标题和顺序还散落在代码仓库的历史补丁里，改目录的人很难一眼看全。
3. **持续受限于飞书稳定性**：只要目录还留在飞书，每次全站发布都依赖飞书接口拉取，一旦遇到接口限流或凭证过期，全站文档发布就会被卡住。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 用 Git 管目录，清晰易查** | 中英文各自在 `toc/` 维护按大模块拆分的 YAML 目录文件，收拢所有历史侧边栏补丁；改模块名、调顺序都不挪动正文文件 | [第 2 节](#2-目录布局与职责分工) |
| **2. 正文与目录同一个 PR 搞定** | 新增页面、拆分旧页、调整侧边栏顺序全部在同一个 PR 里完成评审与一键回滚，告别去飞书表格二次录入 | [第 3 节](#3-一份-toc-目录怎么写) |
| **3. 合入后自动发布** | 文档或目录 PR 合入 `master` 后自动同步并按影响范围编译。典型改动期望 3–8 分钟写入 `dev`，验收目标为 10 分钟以内。Jenkins 部署另计 | [第 4 节](#4-发布体验怎么变快) |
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
- **模块改名和重排**。一级模块改显示名只需改 `group`。重命名分区文件时，在同一 PR 更新 `index.yaml` 里的 `file`。这些操作不改变页面网址，也无需移动正文。英文目录改文件名、改子分组名或移动分组时，还要按[设计 13](../design/13-git-toc-and-pure-git-fetch.md)保留原翻译键或同步更新日文字典，核对日文侧栏。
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

只需按从上到下的顺序列出官网一级模块名称和对应的分区文件名（上下换一行就能调顺序）：

```yaml
# toc/en/guides/index.yaml
sections:
  - { group: Get Started,  file: get-started.yaml }
  - { group: Development,  file: development.yaml }
  - { group: Management,   file: management.yaml }
  - { group: Tools,        file: tools.yaml }
  # ... 其余一级模块
```

### 3.2 分区文件（如 `management.yaml`）长什么样

分区文件采用“**简写优先、零 `type:` 样板**”的写作大纲风格，作者只需记住 **3 个直白概念**：
- **页面**：95% 的普通已上线页面，**直接写一行 `<page-id>`**（标题自动读正文，SaaS/BYOC 与 Beta 标签继承 `page.yaml`）；只有需要单独控制 UAT 预览、下线、收窄手册或隐藏时，才展开写成 `{ page: ... }`。
- **分组（`group` + `pages`）**：可折叠的二级/三级子菜单，支持继续嵌套；如果点分组标题要直接打开概览页，加一行 `index: <page-id>` 即可。
- **链接（`label` + `link`）**：跨目录快捷入口（写 `<page-id>` 或 `<page-id>#<锚点>`，BYOC 自动换路径且 CI 自动查断链），或跨手册/外链（以 `/` 或 `https://` 开头）。

```yaml
# toc/en/guides/management.yaml
pages:
  - group: Access Control                                          # 二级子分组（支持继续嵌套）
    pages:
      - platform-privileges                                        # 1. 普通已上线页面：直接写一行 ID！
      - roles
      - { page: service-accounts-v2, channel: next }               # 2. 仅 UAT 预览的新页（Prod 自动隐藏 404）
      - { page: custom-api-keys-legacy, channel: retire-in-next }  # 3. 准备下线的旧页（Prod 仍可见，UAT 已隐藏）
      - { page: billing-draft, targets: [saas], status: hidden }   # 4. 收窄到单手册、或暂不公开的草稿登记

  - group: Best Practices
    index: schema-best-practices                                   # 可选：点分组名直接进入的概览页
    pages:
      - schema-design
      - { label: Database in Serving Clusters, link: database }    # 跨目录快捷入口（自动适配 SaaS / BYOC）
      - { label: Iterative Filtering, link: filtered-search#iterative-filtering }  # 站内锚点快捷入口
      - { label: Python SDK, link: /reference/python }             # 跨手册或外部链接
```

> 完整字段说明（如发版说明独立侧边栏、自定义标题 `label`、分类图标 `icon`、默认折叠 `collapsed` 及日文翻译键的派生规则）与 PR 静态校验规则见[技术设计 13 §2](../design/13-git-toc-and-pure-git-fetch.md#2-toc-yaml-schema-与历史补丁收编)。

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

下图记录迁移前的发布流程与最初的提速目标。图中的 3–8 分钟是预估值。实际验收按第 5.1 节计算，当前证据见[实施计划](../implementation/git-toc-and-feishu-retirement.md)。

![原方案将定时 Fetch 和合入后自动发布两条路径作对比，预估典型改动在 3 至 8 分钟内写入 dev。](../assets/phase3-pure-git-publish.png)

图 1 · 迁移前的发布流程与 Phase 3 目标

在 Git 自动发布模式下，文档和目录变更无需等待下一次定时 Fetch。

1. **同步并发布**。PR 合入 `master` 后触发同步工作流。先核验工具和源稿同步结果，再规划、校验并发布 Guides。同步 PR 合入和 Guides 产物写入是两次独立操作。
2. **按影响范围编译**。普通正文改动优先复用未变产物。证据不足时扩大重建范围。修改功能声明会触发中英文全量处理。Jenkins 继续负责 UAT 和生产部署。
3. **连续合入时合批**。工作流取得共享队列的执行权后选择版本，可包含排队期间合入的 PR。即使 Guides 校验失败，已合入的同步提交仍会保留。确认失败发生在推送前并修复后，后续运行从上次成功发布的版本重新计算。远端写入结果未知时先停写核实。

> 具体流程见[技术设计 13 §5](../design/13-git-toc-and-pure-git-fetch.md#5-工具同步与-git-guides-自动发布)。发布与回退操作见 [zdoc 手册](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback)。

---

## 5. 怎么平滑退役飞书表格与验收标准

下列四步是原迁移方案。Git 目录已切流，切流前连续 3–5 天的双站比对报告和表格只读归档记录仍待核实。第一步的**双跑比对（Shadow Mode）**要求如下。
- 在正式切换前，网站依然完全以飞书表格为准，线上零影响；
- 同时，后台用导出好的 Git `toc/` 同步试跑，自动比对两边生成的 SaaS/BYOC 侧边栏、发版说明菜单、站内跳转链接、UAT 屏蔽名单和日文侧边栏标签；
- 只有确认**连续 3–5 天真实发布的比对差异全部为 0**，才把权威源切到 Git，并将飞书表格设为只读归档保留 1–2 周应急回退窗，观察期结束后，按 [WP5](../implementation/tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) 验证回退路径和依赖迁移，再清理 Guides 专属代码与凭证。

![飞书 Guides 多维表格四步零停机退役路线与退出门槛：Step 1 导出与影子比对（可与 Phase 2 Wave 2 并行，退出门槛为连续 3 至 5 天 Shadow Diff 等于 0）；Step 2 切权威与只读归档（UAT/Prod 验收通过并收回 Bitable 写权限，保留 1 至 2 周可配置回退窗）；Step 3 上线纯 Git 自动增量发布（典型 PR 写入 dev 小于等于 10 分钟）；Step 4 零飞书凭证清理收官（移除 Guides 飞书 API 凭证与冗余代码，SDK Reference 零回归）。](../assets/phase3-retirement-roadmap.png)

图 2 · 飞书 Guides 多维表格四步零停机退役路线与退出门槛

### 5.1 完成定义（DoD）

1. 中英文 Guides 侧边栏与整页通道 100% 由 `master:toc/` 驱动，飞书 Guides 多维表格已只读归档，历史侧边栏硬编码补丁已全部清除。
2. 文档或目录 PR 合入 `master` 后自动触发增量发布写入 `dev`，典型耗时 ≤ 10 分钟，连续合入时自动合批，确认远端状态并排除故障后，后续运行能自动补发遗漏的改动。
3. 移除 Guides 全部飞书 API 凭证后，全站构建、UAT 屏蔽路由、中/日文翻译链及 SDK Reference 均零回归通过验收。

### 5.2 已确认的关键规则

| 议题 | 已确认方案 | 说明 |
|---|---|---|
| **1. 合入后是否人为延迟等待** | **不加人工延迟，走队列自动合批** | 合入后立即触发，实际执行需等待共享队列，可合批处理后续提交 |
| **2. 暂不上线页面的登记方式** | **在 `toc/` 显式标 `status: hidden`，禁止遗漏孤儿页** | 所有页面在目录中可见可查，避免漏挂导航；仅极少数特殊落地页例外允许不挂目录 |
| **3. 切换后飞书表格保留多久** | **只读归档保留 1–2 周回退窗** | 观察期满后逐项确认清理条件，保留 Fetch 回退及 Reference 所需依赖 |

---

相关文档：[技术设计 13：Git 目录（`toc/`）、飞书退役与纯 Git 发布](../design/13-git-toc-and-pure-git-fetch.md) · [Phase 2：Cloud-only Guides 上 Git](./cloud-only-guides.md) · [Phase 4：按特性发布](./feature-based-release.md) · [工程实施计划](../implementation/phase-2-to-4-roadmap.md)

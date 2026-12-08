# Phase 3 产品需求：Git 目录（`toc/`）、飞书多维表格退役与纯 Git 自动发布

Phase 1 与 [Phase 2](./cloud-only-guides.md) 完成后，全部中英文 Guides 正文已迁入 Git。本期 **Phase 3** 将 Guides 导航目录与整页通道控制面从飞书多维表格迁入 `zdoc` `master:toc/`（类比 `milvus-docs` 的 `menuStructure`），彻底退役飞书 Guides 多维表格并上线合并即触发的纯 Git 增量自动发布。待正文与 `toc/` 全量就绪后，按特性发布在 [Phase 4](./feature-based-release.md) 一步到位交付，详细技术契约见[技术设计 13](../design/13-git-toc-and-pure-git-fetch.md)。

---

## 1. 为什么改与改造目标

### 1.1 现状：正文已上 Git，控制面仍被飞书多维表格拖住

Phase 2 完成后，中英文 Guides 的导航目录与整页通道仍绑定在两张飞书多维表格上（英文 Base 9 张表 / 512 条导航记录；中文 Base 8 张表 / 436 条导航记录），留下四个结构性瓶颈：

1. **发布链路极慢且存在“两段式冗余”**：文档 PR 合入 `master` 后，先跑约 15 分钟 `sync-master-tooling-to-dev`（只同步源码不重编正文），再等待最长 8 小时的定时窗口，最后跑中位数约 69 分钟的 `fetch-docs.yml`（慢时达 110 分钟）才能在 UAT 看到改动。
2. **页面拆分与目录重构非原子**：拆分一页需在多维表格里手工完成“将新页翻为 `CURRENT`”与“删除旧页”两步独立编辑，中间一旦撞上定时 Fetch 就会发布出残缺或冲突的中间态。
3. **控制面割裂、缺少审校与回滚历史**：目录和通道一半靠多维表格、一半靠仓内 `sidebar-overrides/en/guides*.json`、`lark/meta/sidebarLables.json` 与中文 `guides-layout.ts` 硬编码补丁，改动无法与正文 PR 一起走评审和原子回滚。
4. **运维脆弱面广**：Fetch 仍强依赖飞书 API 凭证、限流重试、17+ 路表分片矩阵与大量 `lark/` 兼容代码。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 声明式 `toc/` 目录树与历史补丁清零** | 中英文各自维护按分区拆分的 `toc/{en,zh-CN}/guides/`，一次性收编现网 3 处侧边栏硬编码补丁，新增/调整目录与正文在同一 PR 评审并支持一键回滚 | [第 2 节](#2-目录布局单一真相源与核心原则) |
| **2. 单 PR 原子改目录与整页通道** | 新增页挂 `channel: next`、拆分旧页标 `channel: retire-in-next` 与正文同 PR 评审合入，发版切换在 Git 一次提交原子生效，告别表格两步操作撞车 | [第 3 节](#3-日常体验对比飞书时代-vs-git-时代) |
| **3. 纯 Git 自动增量发布（≤ 10 分钟）** | 文档 PR 合入 `master` 后自动触发增量编译（并发合批消费最新 HEAD），一次原子写入 `dev`，消除 `sync` + `fetch` 两遍跑，耗时从约 70 分钟降至 10 分钟内 | [第 4 节](#4-纯-git-自动增量发布与系统衔接) |
| **4. 四步零停机退役，零飞书凭证运行** | 先 Shadow Mode 连续多日 0 差异验真，再切权威并把飞书 Bitable 设为只读归档留 1–2 周回退窗，最后在零飞书 API 凭证下稳定发布 Guides | [第 5 节](#5-四步零停机退役路线与验收标准) |

---

## 2. 目录布局、单一真相源与核心原则

### 2.1 `master:toc/` 分区目录结构

`toc/` 在定位上对应 `milvus-docs` 的 `menuStructure`，并额外承接 Zilliz Cloud 的双手册投影（SaaS/BYOC）与整页可见性控制。英文与中文 Guides 客观存在各自的独有页面（EN-only 与 ZH-only）且顶层分组命名不同，因此各自维护独立目录树，按顶层分区拆为多个小 YAML 文件（避免单文件合并冲突）：

```text
zdoc (master)
└── toc/
    ├── en/guides/
    │   ├── index.yaml              # 英文 9 个顶层分区顺序与根配置
    │   ├── get-started.yaml        # 按分区拆分，收编 sidebar-overrides/en/guides*.json 与 sidebarLables.json
    │   ├── development.yaml
    │   ├── management.yaml
    │   └── ...                     # 共 9 个分区文件
    └── zh-CN/guides/
        ├── index.yaml              # 中文 8 个顶层分区顺序（收编 guides-layout.ts 的工具插槽补丁）
        ├── get-started.yaml
        ├── development.yaml
        └── ...                     # 共 8 个分区文件
```

为了彻底消灭 `page.yaml` 与 `toc/` 之间的重复字段与漂移风险，并保证模块重命名安全无痛，`toc/` 遵循三条清晰规则：
- **一级分区 vs 二级及以下子模块**：`index.yaml` 只控制**一级分区**的顺序、显示名称（`label`）及对应的子文件名（`file`）；**二级、三级乃至更深层模块**全部写在对应分区 YAML 文件内部的 `type: section` 嵌套结构中，与文件名无关。
- **一级模块改名与文件重命名零风险**：若一级模块改名（如将 `Development` 改为 `Build & Query`），仅改名称只需修改 `index.yaml` 中的 `label`；若同时想把 `development.yaml` 重命名为 `build-and-query.yaml`，在同一 PR 同步改文件名与 `index.yaml` 的 `file:` 即可。因为 `toc/` 文件名只用于源码分文件组织，**既不影响网站 URL（URL 扁平为 `/docs/<page-id>`），也不影响磁盘上的 `.md` 文件路径**；同时各分类保留稳定的内部 `key`，修改显示 `label` 不会导致既有的日文侧边栏翻译表失配，`toc-validate` 也会校验 `index.yaml` 与目录下 YAML 文件严格一一对应。
- **与 `page.yaml` 单一真相源分工**：`page.yaml` 只管编译属性（`publish` 与 `metadata.beta`）；`toc/` 只管导航结构、整页通道（`channel: current | next | retire-in-next`）与隐藏态（`status: hidden`，不沿用飞书旧字段 `draft`）。`canonical` 节点默认继承 `page.yaml` 的发布手册，不在 `toc/` 重复手写 `beta`；仅需收窄单手册入口时才选填 `targets: [saas]` 或 `[paas]`（CI 校验须为 `page.yaml` 子集）。调整侧边栏分组或顺序无需挪动任何文档文件，也不会打断日文翻译路径追踪。
- **面向 Phase 4 的自然扩展**：Phase 4 上线后，`toc/` 节点支持按需将手动 `channel` 升级为绑定 `releases/features/<id>.yaml` 的 `feature` / `retired_by`，实现跨正文段落与整页目录的统一按特性发布。

### 2.2 本期范围与四条核心原则

| 类别 | 范围说明 |
|---|---|
| **本期必做** | ① 建设 `master:toc/{en,zh-CN}/guides/` 声明式目录树与 `toc-validate` PR 门禁，并收编英文 `sidebar-overrides/en/guides*.json`、`lark/meta/sidebarLables.json` 及中文 `guides-layout.ts`；<br/>② 完整承接飞书表格 4 类节点（`canonical` / `section` / `ref` / `link`）与整页通道控制（`current` / `next` / `retire-in-next` / `status: hidden`）；<br/>③ 实施 Shadow Mode 旁路影子比对（含 `ja-JP` 侧边栏标签校验），连续 0 差异后再切权威源并冻结归档飞书 Bitable；<br/>④ 上线纯 Git 增量自动发布（含并发合批与 `sync-master-tooling-to-dev` 融合分流），退役表分片与手动抓取工作流，并在零飞书凭证下完成 Guides 构建与发布。 |
| **本期不做** | ① 不强行合并 EN/ZH 为单棵目录树（各自维护 + CI 非阻断交叉巡检）；<br/>② 不在本期引入 `releases/features/` 特性开关体系（留待 [Phase 4](./feature-based-release.md) 一次性交付段落级 + 整页级完整能力）；<br/>③ 不等待也不绑架 SDK Reference（`python`/`java`/`go`/`cpp`）迁离 Lark Drive（Guides Bitable 独立退役，保留 Drive 侧最小路径）；<br/>④ 不移除 `dev` 部署产物分支或改造外部 Jenkins（继续复用 `docs-production-dev` 串行队列与既有同镜像部署契约）。 |

四条核心原则：
1. **中英独立、按分区拆文件**：多人改不同分区零合并冲突，CI 在英文目录增删时自动输出中文对照巡检提示。
2. **先 Shadow 验真、再切权威、最后删代码**：绝不盲切；必须先连续多日 0-diff 验真，切流后保留 1–2 周只读回退窗，确认稳定再清理历史代码与凭证。
3. **合并即发布 + 并发合批**：合入 `master` 自动触发增量编译并一次写入 `dev`，短时间连合多个 PR 自动合批消费最新 `master` HEAD，兼顾速度与队列稳定。
4. **通知与生产彻底解耦**：飞书仅保留为可选的群通知卡片出口，生产编译链在零飞书 API 凭证环境下可独立完成构建与发布。

---

## 3. 日常体验对比（飞书时代 vs Git 时代）

| 高频工作场景 | 飞书多维表格时代（现状） | 纯 Git `toc/` 时代（Phase 3 后） |
|---|---|---|
| **新增一页并挂目录** | 开文档 PR → 等合入 → 去飞书表格建行、填 GitHub URL、调顺序、选 Targets → 等下一次 Fetch | **同一个 PR** 内提交 `source.md` + `toc/` 条目，CI 自动校验无孤儿页/无重名 slug，合入数分钟即上 UAT |
| **拆分旧页为两篇新页** | 飞书表格先建新行（`NEXT`）+ 改旧行（`RETIRE-IN-NEXT`），发版时手做“翻新页 + 删旧行”两步，中间撞 Fetch 即出坏站 | 预演期单 PR 在 `toc/` 挂新页（`channel: next`）与旧页（`channel: retire-in-next`）；发版时**单 PR 原子切新页为 `current` 并移除旧页**，彻底消灭中间坏态；部署后再提 Nginx 301 PR |
| **调整侧边栏顺序或分组** | 改表格 + 查 `sidebar-overrides` / `sidebarLables.json` / `guides-layout.ts` 补丁，无审校记录 | 改对应分区 YAML 提 PR，PR 门禁自动生成双手册（SaaS/BYOC）侧边栏预览与 diff，随时可回滚，不挪磁盘文件 |
| **文档合入到 UAT 可见** | `sync`（~15 min）+ 等定时（0–8 h）+ Fetch（~69 min） | **自动触发增量编译（~3–8 min）**，一次原子写入 `dev` |

---

## 4. 纯 Git 自动增量发布与系统衔接

![发布链路对比：上方现状为 PR 合入 master 后先跑约 15 分钟 sync-master-tooling-to-dev、再等待最长 8 小时定时窗口、最后跑约 69 分钟 17+ 路飞书 API 抓取与表分片；下方 Phase 3 为文档或目录 PR 合入 master 后自动触发纯 Git 增量发布，复用 docs-production-dev 串行锁与并发合批拉取最新 HEAD，按 git diff 精准重编改动页与双侧边栏，一次原子写入 dev，全程约 3 至 8 分钟且零飞书凭证。](../assets/phase3-pure-git-publish.png)

图 1 · 发布链路对比：飞书多维表格时代（现状）vs 纯 Git 自动增量发布（Phase 3）

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `docs-production-dev` 串行并发组、`dev` 发布产物契约、站点构建校验、Nginx 路由屏蔽与 301 规则、外部 Jenkins 同镜像部署、08:00 中文增量翻译调度、`shared-guides-update` 上游更新与日文翻译链。 |
| **新增** | ① `master:toc/{en,zh-CN}/guides/` 声明式目录树与 `toc-validate` PR 门禁（含孤儿页、目标子集、死引用、重名 slug、锚点及 EN↔ZH 交叉巡检）；<br/>② `toc export-feishu` 无损导出工具与 `toc shadow-compare` 影子比对器；<br/>③ 纯 Git 增量自动发布流水线（按 `git diff` 依赖图精准重编 + 并发合批）。 |
| **扩展** | 将 `push: master` 收口为单一路径分流入口（纯工具/前端/Nginx 改动走原同步流，文档/目录/图库改动走纯 Git 增量发布并同步刷新 `localization-inputs.inventory.json` 与英文检查点）；改造 `shared-docs/adapters/` 与 `shared-docs-promote-guides` 从飞书快照/`record_id` 切至 Git `toc/`；`fetch-docs.yml` 降级为每日低频一致性巡检与 SDK Reference 抓取；同步更新 `deploy/contracts/master-tooling-sync.json`。 |
| **下线** | 退役 EN/ZH Guides 飞书多维表格（只读归档）、`sidebar-overrides/en/guides*.json`、`lark/meta/sidebarLables.json`、`guides-layout.ts` 补丁、`_render-guides-table.yml`、`fetch-guides-requested.yml`、`active.json` 旧飞书 token 桥接及 Guides 对飞书 API 凭证的依赖。 |

---

## 5. 四步零停机退役路线与验收标准

![飞书 Guides 多维表格四步零停机退役路线与退出门槛：Step 1 导出与影子比对（可与 Phase 2 Wave 2 并行，退出门槛为连续 3 至 5 天 Shadow Diff 等于 0）；Step 2 切权威与只读归档（UAT/Prod 验收通过并收回 Bitable 写权限，保留 1 至 2 周可配置回退窗）；Step 3 上线纯 Git 自动增量发布（典型 PR 写入 dev 小于等于 10 分钟）；Step 4 零飞书凭证清理收官（移除 Guides 飞书 API 凭证与冗余代码，SDK Reference 零回归）。](../assets/phase3-retirement-roadmap.png)

图 2 · 飞书 Guides 多维表格四步零停机退役路线与退出门槛

### 5.1 完成定义（DoD）

1. EN/ZH Guides 目录 100% 由 `master:toc/` 驱动，飞书 Guides 多维表格已只读归档，历史侧边栏补丁（`sidebar-overrides/en/guides*.json`、`sidebarLables.json`、`guides-layout.ts`）已全部收编清除。
2. 文档 PR 合入 `master` 后自动触发增量编译并原子更新 `dev`，典型耗时 ≤ 10 分钟，并发连合多个 PR 自动合批且单次失败可自愈。
3. 零飞书 API 凭证环境下，Guides 全站校验、`release-channel` 屏蔽路由、日文输入清单与中文增量翻译全链路通过隔离回放与生产验收，SDK Reference 零回归。

### 5.2 已确认的关键治理决策

| 议题 | 已确认方案 | 说明 |
|---|---|---|
| **1. 自动发布是否加延迟防抖** | **不加人工延迟，走串行队列自动合批（方案 A）** | 首个 PR 零等待响应最快；短时间连合多个 PR 在 `docs-production-dev` 队列里自动合批消费最新 `master` HEAD |
| **2. 未挂目录页面的治理规则** | **目录显式登记 + 禁静默孤儿文件（方案 A）** | 暂不产出路由的页面标记 `status: hidden`；仅极少数落地页例外允许标 `unlisted: true` |
| **3. 切流后的飞书表格保留窗** | **只读归档保留 1–2 周回退窗（方案 A）** | 成本为零，为首次全站控制面切换保留兜底安全网，满期后进入 Step 4 永久退役 |
| **4. 日文侧边栏标签翻译衔接** | **纳入 Step 1 Shadow Mode 同步校验** | 在 `TOC-WP2` 同步核验 `config/translation/ja-JP-sidebar-labels.json` 与 `toc/en/guides/` 的标签映射完整性 |

---

相关文档：[技术设计 13：Git 目录（`toc/`）、飞书退役与纯 Git 发布](../design/13-git-toc-and-pure-git-fetch.md) · [Phase 2：Cloud-only Guides 上 Git](./cloud-only-guides.md) · [Phase 4：按特性发布](./feature-based-release.md) · [工程实施计划](../implementation/phase-2-to-4-roadmap.md)

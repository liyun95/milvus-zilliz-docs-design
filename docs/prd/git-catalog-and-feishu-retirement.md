# Phase 3 产品需求：Git 目录管理、飞书多维表格退役与纯 Git 自动发布（评审对齐稿）

**状态**：待评审对齐（2026-12-07） · **技术契约与验收明细**：[14 Git 目录、飞书退役与纯 Git 发布](../design/14-git-catalog-and-pure-git-fetch.md) · **上游前置**：[Phase 2a：Cloud-only Guides 上 Git](./cloud-only-guides.md) / [Phase 2b：全局按特性发布](./feature-based-release.md)

---

## 1. 为什么改与目标体验

Phase 1 与 Phase 2 完成后，全部英文与中文 Guides 正文均已迁入 Git，但生产链仍绑定在两张飞书多维表格（英文 Base 9 张表 / 512 条导航记录；中文 Base 8 张表 / 436 条导航记录）上。继续保留飞书多维表格做目录与发布控制面，会留下四个结构性瓶颈：

1. **发布极慢且存在“两段式冗余”**：文档 PR 合入 `master` 后，先跑十几分钟 `sync-master-tooling-to-dev`（只同步源码不重编正文），再最长等 8 小时等定时 `fetch-docs.yml`（中位数 ~69 分钟、慢时 110 分钟）才能在 UAT 看到改动；
2. **页面拆分与目录重构非原子**：拆分一页需在多维表格里手做“把新页翻 `CURRENT` + 删旧页”两步独立编辑，中间一旦撞上定时 Fetch 就会发布出残缺或冲突的中间态；
3. **控制面割裂、无审校与回滚历史**：目录和通道一半靠多维表格、一半靠仓内 `sidebar-overrides/` 与 `guides-layout.ts` 硬编码补丁，改动无法与正文 PR 一起走 Review 和原子回滚；
4. **运维脆弱面广**：Fetch 仍强依赖飞书 API 凭证、限流重试、17+ 路表分片矩阵与大量 `lark/` 兼容代码。

改造后，Guides 目录与发布控制面 100% 迁入 `master:catalog/`，飞书多维表格只读归档退出生产链，文档 PR 合入 `master` 后**自动触发纯 Git 增量发布**，数分钟内一次原子写入 `dev`（UAT 可见）。

---

## 2. 范围与四条核心原则

### 2.1 本期做什么、不做什么

| 类别 | 范围说明 |
|---|---|
| **本期必做** | ① **声明式目录树（`master:catalog/{en,zh-CN}/guides/`）**：完整承接飞书 Bitable 4 类节点语义（`canonical` / `section` / `ref` / `link`）、SaaS/BYOC 目标分发、通道控制，并一次性收编 `sidebar-overrides/{en,zh-CN}/guides*.json` 与 `guides-layout.ts` 补丁；<br/>② **与 Phase 2b `releases/features/` 打通**：整页级新增（`NEXT`）与整页级下线（`RETIRE-IN-NEXT`）支持直接绑定特性 ID，实现跨页正文 + 目录入口原子发版；<br/>③ **Shadow Mode 影子比对与零停机切流**：旁路全量比对连续 0-diff 后再切权威源并冻结归档飞书 Bitable；<br/>④ **纯 Git 增量自动发布与 `master → dev` 融合**：合入 `master` 自动触发（带并发合批），剥离飞书拉取与表分片，将单次发布耗时从 ~70 分钟级降至 10 分钟内，并清理 Guides 侧 Lark 代码与凭证。 |
| **本期明确不做** | ① **不合并 EN/ZH 为单棵目录树**（两站客观存在 81 篇 EN-only 与 15 篇 ZH-only 且分组命名不同，各自维护 + CI 交叉巡检）；<br/>② **不等待或绑架 SDK Reference（`python`/`java`/`go`/`cpp`）迁离 Lark Drive**（Guides Bitable 独立彻底退役，保留 Drive 侧最小路径）；<br/>③ **不移除 `dev` 部署产物分支或改造外部 Jenkins**（继续复用 `docs-production-dev` 串行队列与既有同镜像部署契约）。 |

### 2.2 四条核心设计原则

1. **中英目录独立、按分区拆文件**：`catalog/en/guides/` 与 `catalog/zh-CN/guides/` 按原顶层分区拆分为多个小 YAML（如 `get-started.yaml`、`development.yaml`、`management.yaml`），避免 500 行单文件冲突，由 CI 提供跨语种新增/下线巡检提示。
2. **先 Shadow 比对、再切权威、最后删代码**：绝不“盲切”目录权威源；必须先与 Bitable 双跑影子比对连续多日 0 差异，切流后保留短期只读回退窗，确认稳定再清理历史代码与凭证。
3. **合并即发布 + 并发合批**：文档 PR 合入 `master` 后自动触发增量编译并一次完成 `master → dev` 同步，短时间连合多个 PR 自动合批消费最新 `master` HEAD，既快又不打爆串行队列。
4. **单向通知与生产依赖彻底解耦**：飞书仅作为可选的群通知卡片出口保留，生产编译链在**零飞书 API 凭证**环境下可完整构建与发布。

---

## 3. 日常体验对比（飞书时代 vs Git 时代）

| 高频工作场景 | 飞书多维表格时代（现状） | 纯 Git 目录时代（Phase 3 后） |
|---|---|---|
| **新增一页并挂目录** | 开文档 PR → 等合入 → 去飞书表格建行、填 GitHub URL、调 Order、选 Targets → 等下一次 Fetch | **同一个 PR** 内提交 `source.md` + `catalog/` YAML 条目，CI 自动校验无孤儿页/无重名 slug，合入数分钟即上 UAT |
| **拆分旧页为两篇新页** | 飞书表格里先建新行（`NEXT`）+ 改旧行（`RETIRE-IN-NEXT`），发版时手做“翻新页 + 删旧行”两步，中间撞 Fetch 即出坏站 | 预演期单 PR 绑定 `feature` / `retired_by`；发版时改 `releases/features/<id>.yaml` 一行**原子切换**；再按序提 Nginx 301 PR |
| **调整侧边栏顺序或分组** | 改表格 + 查 `sidebar-overrides/` 或 `guides-layout.ts` 补丁，无评审记录 | 改对应分区 YAML 提 PR，PR 门禁自动生成双手册（SaaS/BYOC）侧边栏预览与 diff，随时可回滚 |
| **文档合入到 UAT 可见** | `sync`（~15 min）+ 等定时（0–8 h）+ Fetch（~69 min） | **自动触发增量编译（~3–8 min）**，一次原子写入 `dev` |

---

## 4. 怎么接进现有系统

```text
文档 PR 合入 master（shared-docs / cloud-docs / localized-docs / catalog / releases）
  │
  ▼
纯 Git 增量发布工作流（复用 docs-production-dev 串行锁 + 并发合批消费最新 master HEAD）
  ├─ 1. git diff <last_published_master_sha>..HEAD 精准定位受影响页面与侧边栏
  ├─ 2. 增量编译受影响 EN/ZH 页面（未改动页面直接复用 dev 基线）+ 增量图片条件上传
  ├─ 3. 由 catalog/{en,zh-CN}/guides/ 生成 SaaS/BYOC 侧边栏与通道屏蔽清单
  └─ 4. 站点校验通过后，一次性合并 master 提交与最新产物原子写入 dev（消除 sync+fetch 两遍跑）
```

| 改造分类 | 涉及范围 |
|---|---|
| **沿用** | `docs-production-dev` 串行并发组、`dev` 发布产物契约、站点构建校验、Nginx 路由屏蔽与 301 规则、外部 Jenkins 同镜像部署、08:00 中文增量翻译调度、`shared-guides-update` 上游更新与日文翻译链。 |
| **新增** | ① **`master:catalog/{en,zh-CN}/guides/` 声明式目录树**与 `catalog-validate` PR 门禁（含孤儿页/死引用/重名 slug/锚点/EN↔ZH 交叉巡检）；<br/>② **`catalog export-feishu` 导出工具与 `catalog shadow-compare` 影子比对器**；<br/>③ **纯 Git 增量自动发布流水线**（按 `git diff` 依赖图增量重编 + 并发合批）。 |
| **扩展** | `sync-master-tooling-to-dev.yml` 与发布流路径分流：纯工具改动继续走工具同步，文档改动走融合增量发布一次落 `dev`；`fetch-docs.yml` 定时任务降级为每日低频一致性巡检与 SDK Reference 抓取。 |
| **下线** | 退役 EN/ZH Guides 飞书多维表格（只读归档）、`sidebar-overrides/{en,zh-CN}/guides*.json`、`guides-layout.ts` 补丁、`_render-guides-table.yml` 飞书表分片、`active.json` 旧飞书 token 桥接及 Guides 对飞书 API 凭证的依赖。 |

---

## 5. 四步零停机退役路线与验收定义

| 步骤 | 核心动作 | 退出门槛（Gate） |
|---|---|---|
| **Step 1：目录导出与 Shadow Mode**（可与 Phase 2 Wave 2 并行启动） | 无损导出 EN/ZH 两站 `catalog/`；Fetch 仍以 Bitable 为权威，旁路跑 `catalog shadow-compare` 输出差异报告 | 连续 **3–5 天**真实生产 Fetch 的 **Shadow Diff = 0**（覆盖双侧边栏、所有 `ref`/`link`、`NEXT`/`RETIRE-IN-NEXT`） |
| **Step 2：权威切流与 Bitable 只读归档** | Phase 2 全量正文上 Git 且 Shadow Diff = 0 后，切 `GUIDES_CATALOG_SOURCE=git`；只读预检 + 正式发布写 `dev` 并完成 UAT/Prod 验收 | 飞书 EN/ZH Guides Bitable 撤回写权限设为**只读归档**；保留 1–2 周可配置回退开关 |
| **Step 3：纯 Git 自动增量发布上线** | 上线 `master` 合并自动触发 + 并发合批 + 融合 `sync-master-tooling-to-dev` 边界；剥离飞书拉取与表分片 | 典型文档 PR 合入到写入 `dev` **≤ 10 分钟**；并发合批、失败回退与中/日文翻译回归全绿 |
| **Step 4：历史桥接与 Lark Guides 清理** | 全仓扫描 0 残留 `feishu.cn` 站内互链后，下线旧飞书 token 桥接、Guides 飞书 API 凭证与冗余 `lark/` Guides 代码 | Guides 在**零飞书 API 凭证**下通过全站构建、隔离回放与生产发布；SDK Reference 零回归 |

### Phase 3 完成定义（DoD）
1. EN/ZH Guides 目录 100% 由 `master:catalog/` 驱动，飞书 Guides 多维表格已只读归档，历史 `sidebar-overrides` 与 `guides-layout.ts` 补丁已收编清除。
2. 文档 PR 合入 `master` 后自动触发增量编译并原子更新 `dev`，典型耗时 ≤ 10 分钟（并发连合自动合批）。
3. 零飞书 API 凭证环境下，Guides 全站校验、`release-channel` 屏蔽路由、日文输入清单与中文增量翻译全链路通过验收（详见[技术设计 §7](../design/14-git-catalog-and-pure-git-fetch.md#7-四步退役验收场景与待拍板细项)）。

---

相关文档：[Phase 3 技术设计与验收契约](../design/14-git-catalog-and-pure-git-fetch.md) · [Phase 2a：Cloud-only 上 Git](./cloud-only-guides.md) · [Phase 2b：全局按特性发布](./feature-based-release.md) · [Phase 2 & Phase 3 工程路线图](../implementation/cloud-only-and-catalog-roadmap.md)

# Phase 4 产品需求：按特性发布（Feature-based Release）

[Phase 2](./cloud-only-guides.md) 与 [Phase 3](./git-toc-and-feishu-retirement.md) 完成后，全部中英文 Guides 正文与 `toc/` 导航目录均已运行在纯 Git 流水线上。本期 **Phase 4** 在这套完整底座上一步到位交付“按特性发布”能力，同时覆盖 Cloud 正文段落级与 `toc/` 整页级上下线，取代手工维护 `<NextChannel>` 与零散的 `channel: next`，且与 `shared-docs` 的 Milvus 上游版本线保持清晰解耦。详细技术契约见[技术设计 14](../design/14-feature-based-release.md)。

---

## 1. 为什么改：现状局限与改造目标

### 1.1 现状：正文与 `toc/` 已上 Git，但双通道仍缺乏特性级管理能力

在 Phase 3 结束后，Zilliz Cloud 文档对外仅维护一套当前产品版本，线上（Prod）与预发布（UAT）分别通过 `current` 和 `next` 两个通道控制。Cloud-only 正文中的待发差异仍靠作者手工编写 `<NextChannel action="exclude">` 和 `<NextChannel action="include">`，整页上下线则在 `toc/` 里分散标记 `channel: next` 或 `channel: retire-in-next`，发版时再人工逐处删改。

![Phase 4 前局限：正文与 toc/ 已上 Git，但仍需手工维护 NextChannel 标签（platform-privileges 单页 41 处标签、表格单行 11 列重复标记 11 次）并在 toc/ 手填 channel: next；仅有 current 和 next 两个通道，特性 A、B、C 共享同一个 next 通道无法区分归属，急修 H 缺乏自动联动提醒；发版时无法跨正文与目录按特性单独发布或撤回，面临提前泄露或整体延期两难。](../assets/cloud-only-current-pain.png)

图 1 · Phase 4 前局限：双通道机制在日常发版与急修中的核心问题

这套做法存在三个根本问题：

1. **仅有 `current` 与 `next` 两个通道，无法按功能特性独立发版或撤回**：多个待发特性（例如特性 A 下周上线、特性 B 下月上线、特性 C 发版前临时取消）共享同一个 `next` 通道，系统无法识别每段内容和每条 `toc/` 入口归属哪个特性。发版时团队往往只能在“提前泄露未上线内容”与“整体推迟文档发布”之间取舍；若改由人工逐页剥离标签（例如 `platform-privileges` 单页曾含 41 处 `<NextChannel>`，一张 11 列表格在一行内重复标记了 11 次），极易遗漏或误删。
2. **线上紧急修复（Hotfix）与待发内容缺乏防漏联动**：当线上急修正好落在已有 `<NextChannel>` 改写的段落时，只改线上段容易漏改待发段，下次发版会被待发文案静默覆盖；去改待发段又混杂着其他尚未上线的特性改动，且流程中没有任何自动提醒。
3. **跨页正文与 `toc/` 目录入口缺少统一发版开关**：一个 Cloud 特性往往同时改动多篇 Cloud-only 正文、新增若干篇新页并下线旧页；缺少一张特性清单将它们绑到同一个开关上原子切换。

### 1.2 改造目标

| 目标 | 改完后是什么体验 | 详见 |
|---|---|---|
| **1. 边界干净：与 `shared-docs` 版本线解耦** | `shared-docs` 上游 Milvus 滞后（如 3.0.6 → 3.0.7）继续纯粹走 `lock.yaml` + WP13 Promote，零侵入；`releases/features/` 专注管理 Cloud 自身正文与 `toc/` 整页上下线 | [第 2 节](#2-适用范围与-shared-docs-的清晰边界) |
| **2. 特性清单极简、零冲突、自清理** | 采用“一特性一文件”（`releases/features/<id>.yaml`），必填仅 3 行，不按版本号建文件；多人并行登记零冲突，上线清理完即删除文件，永不堆积僵尸配置 | [第 3 节](#3-特性清单怎么维护一特性一文件) |
| **3. 唯一标签 `<Feature>`，支持表格整行替换** | 沿用现有 JSX 组件风格，全站只记一个外层标签 `<Feature id="...">`，在同一份源稿里对照编写新旧段落与表格整行，告别逐单元格贴 `<NextChannel>` | [第 4 节](#4-作者怎么写特性差异) |
| **4. 段落与 `toc/` 整页原子联动，急修防覆盖** | 改 1 行特性 YAML 即可跨多篇正文与 `toc/` 新旧页原子上线特性 A（同时保留 B）；支持安全撤回 C、线上急修哈希检测防漏改，以及一键字节等价清理 | [第 5 节](#5-核心发布场景与生命周期) |

---

## 2. 适用范围与 `shared-docs` 的清晰边界

为了保持发布模型简单直观、避免把两套本质不同的机制强揉在一起，Phase 4 明确划分**三层单一真相源**，并与 Phase 1 `shared-docs` 严格解耦：

| 作用对象 | 所在位置 | 控制方式 | 说明 |
|---|---|---|---|
| **Cloud-only 英文正文** | `cloud-docs/guides/` | **段落级 `<Feature>`**（含表格整行） | 全面取代 `<NextChannel>`，支持同页多特性并行、独立挑发、撤回与急修提醒 |
| **日常英译中正文（~95%）** | `localized-docs/zh-CN/guides/`（`mode: incremental`） | **消费 `dev` 英文成品 + 自动拆壳** | 恪守设计 11 边界，不要求在英译中 `source.md` 手写 `<Feature>`；英文按特性发布后，中文走既有 08:00 调度与 `handoff/promote` 自动拆壳并复用已译段落，零重复翻译 |
| **原生中文与双语强同发页** | `localized-docs/zh-CN/guides/`（`mode: zh_only` 或 `bilingual_sync: true`） | **段落级 `<Feature>`** | 中国站原生中文页与极少数双语同发页直接使用 `<Feature>` 标签，与英文共享同一套编译与 `cleanup-feature` 清理能力 |
| **任意整页新增与下线** | `toc/{en,zh-CN}/guides/*.yaml` | **整页级 `feature` / `retired_by`** | 无论页面来自 `cloud-docs` 还是 `shared-docs`，均可在 `toc/` 绑定特性 ID（与手写 `channel` 互斥），改 1 行特性状态跨正文与目录原子上线/下线 |
| **Milvus 上游老页版本推进** | `shared-docs/guides/pages/*/lock.yaml` | **完全沿用 `lock.yaml` + WP13 Promote** | 不进 `releases/features/`，Phase 4 特性发布不改动 `shared-docs` 核心编译与 `lock.yaml` 语义，零回归风险 |

### 速查：Milvus 3.0.7 上游更新（Cloud 线上 3.0.6）要不要写特性 YAML？

- **纯共源老页更新**（如 3.0.7 更新了 `search.md`）：**不需要写特性 YAML**。照常走 `lock.yaml`（`current=3.0.6`, `next=3.0.7`）+ 既有 `shared-docs-promote-guides`。
- **3.0.7 新增独立共源新页**（因为 3.0.6 没有该页，其 `lock.yaml` 天生 `current == next`）：单页图省事直接在 `toc/` 写 `channel: next` 即可；若 3.0.7 一口气新增多篇共源新页（或附带了 Cloud-only 限额页改动）想一键同发，可建 1 份 `releases/features/milvus-3.0.7.yaml`，在 `toc/` 给这几篇新页挂 `feature: milvus-3.0.7`（并在相关 `cloud-docs` 段落写 `<Feature id="milvus-3.0.7">`），发版时只管目录与 Cloud 段落，互不干扰老页 `lock.yaml`。

> **V1 克制取舍**：`shared-docs` 共源页内偶发的 Cloud 差异（`page.yaml` `transforms` 与 `cloud-*.md`）现网已支持 `channel: current | next`，V1 不把 `<Feature>` 侵入 `shared-docs` 内核，确保既有 Phase 1 零改动、零回归风险；未来如有高频多特性并发编辑同一共源片段的需求，再按需复用同一套 `features/project.ts` 内核即可。

---

## 3. 特性清单怎么维护：一特性一文件

特性清单不按产品版本号建文件，也不需要维护“特性与版本号的映射表”，避免特性延期改期时反复搬运。全仓统一采用**一特性一文件**组织在 `zdoc master` 顶层目录 `releases/features/` 下：

```text
zdoc (master)
└── releases/
    └── features/
        ├── service-account.yaml        # 仅保留当前在途（未清理退场）的特性
        └── custom-retention.yaml
```

绝大多数已上线功能不留在 `releases/features/` 里（普通正文天生在 UAT 与 Prod 保持一致）。只有当前在途的特性才建文件，**必填仅 3 行**，可选仅 2 行：

```yaml
id: service-account
stage: next                                              # next（仅 UAT 可见）| current（UAT 与 Prod 一致，待清理）
summary: "Replace Custom API Key with Service Account"   # 英文简述，用于 PR 校验报告与发版记录

# 以下字段均为按需可选（不需要时省略）：
# depends_on: [base-feature-id]                          # 仅当本特性与前置特性改到同一段落、存在先后依赖时填写
# sites: [en]                                            # 默认全站 [en, zh-CN]；仅英文站或仅中文站时显式限定
```

### 4 步维护闭环（文件永不膨胀、多人并行零冲突）

1. **立项登记**：作者开始写新特性文档时，随首个文档 PR 新建 `releases/features/<id>.yaml`（`stage: next`）。一特性一文件，多人同时开新特性 100% 零合并冲突；作者归属直接由 Git 提交记录天然追溯，无需冗余 `owner` 字段。
2. **发版上线**：产品确认上线时，文档负责人提 1 行 PR 将该文件的 `stage` 从 `next` 改为 `current`。合入后，经 Phase 3 纯 Git 增量发布，数分钟内跨全部相关正文段落与 `toc/` 新旧页原子上线，此时 UAT 与 Prod 展示完全一致的新内容。
3. **发版前撤回**：若某特性在发版前取消，直接撤回对应 `<Feature>` 块、`toc/` 引用并删除该 YAML 文件即可，完全不影响其他并行特性。
4. **上线稳定后清理即删**：Prod 验收稳定确认无需回滚后，运行清理 CLI 自动折叠全部相关正文的旧文案与标签、清理 `toc/` 中的特性绑定与已下线条目，并**直接删除 `releases/features/<id>.yaml`**（历史追溯留给 Git 提交与发布记录）。因此 `releases/features/` 目录永远只展示当前在途的活跃特性。

---

## 4. 作者怎么写特性差异

沿用仓库既有的 JSX 组件风格（与 `<Admonition>`、`<Tabs>`、`<UI>` 一致），全站只引入**唯一一个外层标签 `<Feature id="...">`**，作者在同一份源稿的上下文原位编写新旧对照，不再手写 `<NextChannel>`。

### 4.1 直观对比：表格整行替换告别“11 列贴 11 次标签”

以 `platform-privileges.md` 第 100–101 行为例：

- **以前（手写 `<NextChannel>`，维护成本极高）**：
  ```mdx
  | <NextChannel action="exclude">`custom_api_key`</NextChannel> | <NextChannel action="exclude">Credential</NextChannel> | ...（单行 11 列重复标记 11 次）
  | <NextChannel action="include">`service_account`<br/></NextChannel> | <NextChannel action="include">Credential<br/></NextChannel> | ...（单行 11 列重复标记 11 次）
  ```
- **改造后（唯一 `<Feature>` 标签整行包裹）**：
  ```mdx
  <Feature id="service-account">
  <Current>
  | `custom_api_key` | Credential | view, create, modify, delete | No | `*` |
  </Current>
  <Next>
  | `service_account` | Credential | view, create, modify, delete | No | `*` |
  </Next>
  </Feature>
  ```

### 4.2 三种用法与 V1 克制边界

通过内部是否包含 `<Current>` / `<Next>` 子块，同一个 `<Feature>` 标签覆盖全部三种写法：

- **仅新增**：`<Feature id="service-account">新段落</Feature>`
- **仅移除**：`<Feature id="service-account" action="remove">待移除旧段落</Feature>`
- **新旧替换**：`<Feature id="service-account"><Current>旧文</Current><Next>新文</Next></Feature>`

为保持可读性与编译确定性，**V1 明确四条克制边界**：
1. 禁止 `<Feature>` 嵌套，禁止 `A && !B || C` 复杂布尔表达式。
2. 同一段落（或同一张 Markdown 表格内）若同时涉及两个特性，只支持显式声明先后依赖（`depends_on`）的线性演进；两个无依赖特性改动同一段或同一张表时，CI 直接拦截并要求作者拆分区域或显式合写。
3. 与 [Phase 2](./cloud-only-guides.md) 的产品过滤标签（`<include target="saas|paas">` / `<exclude>`）组合时遵守固定顺序：**`<Feature>` 在外、`<include>/<exclude>` 在内**。
4. 所有 `<Feature>` 标签在编译期即投影消解，最终复用既有两版合并器输出标准 `<NextChannel>` MDX（表格由既有合并器整表包裹，无需逐单元格贴标签），**网站运行时、Nginx 屏蔽与同镜像部署零改造**。

---

## 5. 核心发布场景与生命周期

![并行特性、线上急修与按特性发版流程：T0 为线上基线 O；T1 并行合入特性 A 与 B（各自新建特性 YAML 均为 next），Prod 保持 O 而 UAT 预览 A+B；T2 插队线上急修 H 将线上改为 O' 并按需顺手将特性 A 同步改为 A'，漏改时 CI 对比哈希发出非阻断警告，Prod 立刻上线 O' 零泄露 A/B；T3 文档负责人改 features/a.yaml 一行将 A 升 current，Prod 跨多页正文与 toc/ 目录原子上线 A 而 B 留在 UAT；T4 稳定后跑 cleanup-feature 自动折叠旧文并删除 features/a.yaml，同时证明输出 100% 字节等价。](../assets/cloud-only-feature-flow.png)

图 2 · 同一篇文档的生命周期：并行特性、插队急修、单行发版与一键清理

| 场景 | 谁做什么 | Prod（`current`）效果 | UAT（`next`）效果 |
|---|---|---|---|
| **T0 · 起始基线** | 正常已上线文档 | 线上基准 `O` | `O`（与 Prod 一致） |
| **T1 · 并行开发 A、B** | 文档工程师各自新建 `a.yaml`、`b.yaml`（`stage: next`），在源稿加 `<Feature>` 块并在 `toc/` 绑定新旧页，**PR 审完即合入 `master`** | 保持 `O`（A、B 正文与新页完全隐藏） | 同时预览 `O + A + B` |
| **T2 · 插队线上急修 H** | 改普通正文时自动双通道生效（`O → O'`）；若命中特性 A 的 `<Current>`，作者将线上改为 `O'` 并按需把特性 A 的 `<Next>` 同步改为 `A'`（**漏改时 CI 对比哈希自动发非阻断警告**） | **立即生效 `O'`**，不泄露未发特性 | `O' + A' + B`（`A'` 即同步带入急修后的特性 A） |
| **T3 · 只上线特性 A** | 文档负责人改 `releases/features/a.yaml` 一行（`stage: current`）；`b.yaml` 保持 `next` | **跨多页正文与 `toc/` 新旧页原子上线 `O' + A'`**，不含 B | `O' + A' + B`（B 继续留在 UAT） |
| **发版前撤回特性 C** | 确认取消特性 C 后，提 PR 删除对应 `<Feature>` 块、`toc/` 引用与 `releases/features/c.yaml` | 无任何影响 | 仅撤下 C，A 与 B 不受干扰 |
| **T4 · 事后一键清理** | Prod 验收稳定后，运行 `cleanup-feature a` 自动折叠旧文案、清理 `toc/` 绑定并删除 `a.yaml`，**CI 证明清理前后输出 100% 字节等价** | `O' + A'`（零变化，中文 0 噪音重译） | `O' + A' + B`（零变化，源码恢复清爽） |

### 5.1 线上急修（Hotfix）如何确保 UAT 不被遗漏覆盖

急修分两种情况处理，工具**不会**盲目自动改写 `<Next>` 文案：
- **情况 A：急修落在 `<Feature>` 块外的普通正文（约 90% 的急修）**。作者直接修改普通正文提 PR，因为普通正文同时属于 `current` 与 `next`，编译后 Prod 与 UAT 自动同步生效，且不泄露任何未上线特性。
- **情况 B：急修正好落在某个未发特性的 `<Current>` 内部**。例如线上把限额错写成 `10`（实际为 `100`），而 `service-account` 正在把同一句里的 `custom API keys` 改为 `service accounts`：
  ```mdx
  <Feature id="service-account">
  <Current>
  You can create up to 10 custom API keys per organization.
  </Current>
  <Next>
  You can create up to 10 service accounts per organization.
  </Next>
  </Feature>
  ```
  因为 `<Current>` 与 `<Next>` 上下紧邻，作者改 `10 → 100` 时通常在同一笔 PR 里顺手同步改掉 `<Next>`（即图中 `A → A'`）；如果只改了 `<Current>` 而漏改 `<Next>`，CI 会对比 PR `base` 与 `head` 中该块 `<Current>` 和 `<Next>` 的内容哈希，检测到“特性仍为 `next`、`<Current>` 已变、`<Next>` 未动”即在 PR 中发非阻断警告点名提醒，由作者/审校人确认是否同步，既防止未来发版静默覆盖急修，也不阻塞线上急修合入。

### 5.2 与中文翻译的防噪音联动

- **英译中常规页（`mode: incremental`）**：继续只消费 `dev` 英文成品。英文将特性 A 从 `next` 升为 `current` 且无新文案变化时，单特性页面直接复用既有 `handoff/promote` 零 LLM 拆壳并快进基线，同页多特性（发 A 留 B）时复用中文已有 `next` 译文避免重复翻译；英文事后执行 `cleanup-feature` 时 `dev` 英文 100% 字节等价，中文侧 0 触发、0 噪音。
- **原生中文页（`mode: zh_only`）与双语强同发页（`bilingual_sync: true`）**：直接在中文 `source.md` 使用 `<Feature>` 标签，与英文共享同一套编译与 `cleanup-feature` 折叠能力。

### 5.3 从 Phase 2/3 平滑升级（存量 `<NextChannel>` 一次性切换）

Phase 4 引擎上线时，提供一键转换 CLI（`features migrate-legacy-next`），将届时 `cloud-docs/` 中仍在途的存量 `<NextChannel>` 自动转为 `<Feature id="legacy-next">`（已知大特性如 `service-account` 顺手具名归类），并校验转换前后输出 100% 字节等价；清零存量后，在 `cloud-docs-validate` 正式开启禁止手写 `<NextChannel>` 门禁。

> 详细编译流水线、生产镜像回滚协同、错误码目录与 `platform-privileges` 端到端走读见[技术设计 14](../design/14-feature-based-release.md)。

---

## 6. 验收标准与已确认决策

### 6.1 完成定义（DoD）

1. 完成至少 1 个真实跨页特性（如 `service-account`，同时涵盖 `cloud-docs` 复杂表格页与 `toc/` 新旧页拆分）的全生命周期闭环验证：并行特性登记 → 插队线上 Hotfix 哈希检测提醒 → 改 1 行 YAML 跨正文与目录原子上线 → `cleanup-feature` 自动折叠正文/清理 `toc/` 并删除特性 YAML（证明 100% 字节等价）→ 中文翻译零误触重译。
2. 存量仍在途的 `<NextChannel>` 完成零漂移转换并开启 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN` 门禁。
3. 异常拦截全通过：未注册 ID、嵌套标签、与 `<include>/<exclude>` 反序、无依赖同段冲突、未发前置依赖而倒序发子特性均被 CI 精准拦截；`shared-docs` 零改动零回归。

### 6.2 已确认的关键治理决策

| 议题 | 已确认方案 | 说明 |
|---|---|---|
| **1. `releases/features/` 的审批权限** | **分级审批（方案 A）** | 新增 `stage: next` 文件由文档团队审批（日常立项低摩擦）；修改 `stage: next → current` 或删除文件由文档负责人审批（正式发版强把关） |
| **2. Hotfix 过期提醒的门禁强度** | **非阻断警告 + 人工确认（方案 A）** | 优先保障线上急修时效，CI 精准定位行号与特性 ID 提醒，不因无关待发特性卡死线上急修 |
| **3. 存量 `<NextChannel>` 的特性归类** | **默认归 `legacy-next` + 大特性顺手具名（方案 A）** | 一键转换 CLI 零漂移切换，已知大特性直接具名，其余默认归 `legacy-next` 随日常发版自然清零 |
| **4. 与 `shared-docs` 的边界** | **清晰解耦，Phase 4 不侵入 `shared-docs` 内核（路线 1 + 选项 A）** | `shared-docs` 上游版本推进继续走 `lock.yaml` + WP13 Promote；仅新增共源页在 `toc/` 可按需绑定 `feature` 控制整页可见性 |

---

相关文档：[技术设计 14：按特性发布](../design/14-feature-based-release.md) · [Phase 2：Cloud-only Guides 上 Git](./cloud-only-guides.md) · [Phase 3：Git 目录（`toc/`）与飞书退役](./git-toc-and-feishu-retirement.md) · [工程实施计划](../implementation/phase-2-to-4-roadmap.md)

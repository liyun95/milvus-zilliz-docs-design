# Phase 2–4 工程实施计划与工作包拆解

**状态**：核心架构与治理决策已对齐（2026-12-08） · **产品需求**：[Phase 2 PRD](../prd/cloud-only-guides.md) / [Phase 3 PRD](../prd/git-toc-and-feishu-retirement.md) / [Phase 4 PRD](../prd/feature-based-release.md) · **技术契约**：[技术设计 12](../design/12-cloud-only-guides.md) / [技术设计 13](../design/13-git-toc-and-pure-git-fetch.md) / [技术设计 14](../design/14-feature-based-release.md)

沿用 Phase 1 与中文 Guides 已验证的 **Controller（拆包、接口锁定与审阅）+ 并行 Worker + 一卡一 PR** 协作模式；每张 PR 须满足 `pnpm test:for-change` 零矩阵缺口、分支保护检查全绿与真实保留产物隔离回放验收。

按**三段线性路线（路线甲）**分阶段交付，每阶段聚焦单一目标：先完成 Cloud-only 正文上 Git（Phase 2），再完成 `toc/` 目录上 Git 与飞书多维表格退役（Phase 3），最后在 100% 纯 Git 正文 + `toc/` 底座上一步到位交付完整版按特性发布（Phase 4，与 `shared-docs` 上游版本线保持清晰解耦）。

> **与 Phase 1 收尾的协作边界**：剩余可共源页面的核查与扩面迁移作为 Phase 1 收尾在独立工作流推进，不阻塞 Phase 2 工程研发与 Wave 0–2（优先切流确定性 Cloud-only 池）；仅 Wave 3 最终收尾等待 Phase 1 共源清单锁定即可。

---

## 1. Phase 2：Cloud-only Guides 上 Git（7 个工程 WP，含前置共享资产收口）

```text
CD-WP0 (config/guides/{en,zh-CN}/ 手册级共享资产收口 + 旧凭据兼容)
  │
  ▼
CD-WP1 (cloud-docs Schema + 复用 filter.ts / validateSourceShell / validateChannelTags + md2md 编译)
  ├───────────────────────────────┬───────────────────────────────┐
  ▼                               ▼                               ▼
CD-WP2 (PR 校验门禁 +         CD-WP3 (Fetch 混源路由 +        CD-WP4 (localized-docs 扩展：
 CODEOWNERS)                   page_url 绑定 + WP14 守卫)      cloud_page / zh_only + OSS 上传)
  └───────────────────────────────┴───────────────┬───────────────┘
                                                  ▼
                                    CD-WP5 (飞书存量导出 + 零回归 Diff CLI)
                                                  │
                                                  ▼
                                    CD-WP6 (真实保留产物隔离回放 + Wave 0 试点切流)
                                                  │
                                                  ▼
                         Wave 1 → Wave 2（确定性 Cloud-only 池）→ Wave 3（全量收尾）
```

| 编号 | 名称 | 核心交付范围 | 依赖 | 验收重点 |
|---|---|---|---|---|
| **CD-WP0** | 手册级共享资产收口 | 新建 `config/guides/{en,zh-CN}/` 统一承载 Guides 唯一 `Variables.json`、`product-names.yaml`（英文）与按需公共 `fragments/`；迁移 `shared-docs` 与 `localized-docs` 读取路径并保持旧 `dev` 凭据向下兼容 | 无 | `pnpm test:for-change` 全绿 + 只读 Fetch 验证 95 篇 EN/ZH 零漂移 |
| **CD-WP1** | `cloud-docs` 核心与编译 | `cloud-docs/guides/` Schema（对齐 `shared-docs` `publish`/`metadata` 方言，只管编译属性、不写 `feature`/`retired_by`）、统一顶层图库 `assets/guides/` 引用解析、复用 `validateSourceShell`、`validateChannelTags`（过渡期沿用 `<NextChannel>`）、`shared-docs/core/transforms/filter.ts`（`<include target="saas\|paas">` / `<exclude>`）与 `shared/` S3 上传、`@zilliz/mdtomd` 组装与 `check`/`build` CLI | CD-WP0 | 单源双手册产物与 `cloud-pages/<id>.json` 凭据格式达标 |
| **CD-WP2** | `cloud-docs` PR 门禁与权限 | `cloud-docs-validate.yml`（双手册检查、统一图库 `assets/guides/` 图片校验）、`master` 分支保护登记与 `CODEOWNERS`（`@zilliztech/techcomms`） | CD-WP1 | 必过检查拦截全部错误码，审批归属生效 |
| **CD-WP3** | Fetch 混源路由与 WP14 守卫 | 扩展 `sharedPageRouting.js` 识别 `git:cloud-docs` 并升级按 `page_url` 绑定（对齐中文 `localizedPageRouting.js`）、`active.json` 旧飞书 token 桥接、WP14 防误改守卫覆盖 `cloud-page` | CD-WP1 | 混源渲染、历史互链解析与飞书误改拦截全通过 |
| **CD-WP4** | `localized-docs` 扩展与中文 OSS 上传 | `page.yaml` 支持 `en_source.cloud_page`（扩展 `adapters/en-reader.ts` 读 `cloud-pages/` 凭据）、`mode: zh_only`（15 篇原生中文，禁 `en_source`/`.baseline.json`）、可选 `bilingual_sync`（向后兼容旧 `sync_policy`）；新增面向统一图库 `assets/guides/`（含共用图与 `.zh-CN` 本地化截图）的阿里云 OSS 条件上传适配器 | CD-WP1 | 英译中自动起草、原生中文 PR 校验、旧 95 篇兼容与 OSS 上传全通 |
| **CD-WP5** | 飞书存量导出与等价 Diff CLI | `cloud-docs import-feishu`（快照剥壳、SaaS/BYOC 差异提取为 `<include target="saas\|paas">`、飞书互链改写、原样保留存量 `<NextChannel>`、迁前迁后零回归 Diff） | CD-WP1 | 不可解析互链阻塞、大差异标红、0 漂移门禁生效 |
| **CD-WP6** | 隔离回放与 Wave 0 试点 | 真实保留产物隔离 bare remote 回放；6–8 篇样本页（含复杂表格页与 1 篇 `zh_only`）通过 7 类试点场景并完成切流 | 全部前置 WP | 7 类试点验收全绿，发布证据闭环 |

- **工程周期预估（并行模式）**：7 个 WP 约 **5–7 天**完成代码合入与 Wave 0 验收；随后进入 Wave 1–3 分波次迁移。

---

## 2. Phase 3：Git 目录（`toc/`）、飞书退役与纯 Git 自动发布（5 个工程 WP）

> **并行提速策略**：`TOC-WP1` 与 `TOC-WP2`（导出 `toc/` + Shadow Mode）可在 Phase 2 Wave 2 期间**提前启动**，等全量正文迁完时 Shadow Diff 已连续多日归零，直接无等待进入切流。

| 编号 | 名称 | 核心交付范围 | 依赖 | 退出门槛 |
|---|---|---|---|---|
| **TOC-WP1** | `toc/` Schema、校验与导出 CLI | `toc/{en,zh-CN}/guides/` Schema（4 类节点 + `saas`/`paas` 目标、继承 `page.yaml` 的 `publish`/`beta`、`status: hidden`、`channel` + 收编英文 `sidebar-overrides/en/guides*.json`、`lark/meta/sidebarLables.json` 与中文 `guides-layout.ts`）、`toc-validate`（含 EN↔ZH 交叉巡检）、`toc export-feishu` | CD-WP1 | EN/ZH 初始 `toc/` 导出完成，静态校验全绿 |
| **TOC-WP2** | Shadow Mode 影子比对 | 在 Fetch 组装阶段接入旁路 `toc shadow-compare`，比对 6 项规范化产物（含 `ja-JP` 侧边栏标签映射校验） | TOC-WP1 | 连续 **3–5 天**真实生产 Fetch 的 **Shadow Diff = 0** |
| **TOC-WP3** | 控制面权威切流与 Bitable 冻结 | 切换 `GUIDES_TOC_SOURCE=git` + 1–2 周只读回退开关；只读预检 + 正式发布验收；冻结 EN/ZH Guides Bitable 为只读归档 | TOC-WP2 + 全量正文上 Git | 生产站点 100% 由 Git `toc/` 驱动，Bitable 只读归档 |
| **TOC-WP4** | 纯 Git 增量自动发布与 `master→dev` 融合 | 基于 `git diff` 依赖图的精准增量编译；`master` 文档 PR 合入自动触发 + `docs-production-dev` 并发合批（无人工防抖延迟）；融合 `sync-master-tooling-to-dev.yml` 路径分流；退役 `_render-guides-table.yml` 与 `fetch-guides-requested.yml` | TOC-WP3 | 典型文档 PR 合入到写入 `dev` **≤ 10 分钟**；并发合批、失败自愈与中/日文翻译回归全绿 |
| **TOC-WP5** | 历史桥接与 Lark Guides 代码清理 | 全仓 0 残留 `feishu.cn` 互链验证；下线 `active.json` 飞书 token 桥接、Guides 飞书 API 凭证依赖、历史侧边栏补丁及 `lark/` Guides 专用代码；同步更新 `deploy/contracts/master-tooling-sync.json`（保留 SDK Reference Drive 最小路径） | TOC-WP4 | Guides 在**零飞书 API 凭证**下完成全站构建、隔离回放与生产发布 |

---

## 3. Phase 4：按特性发布（Feature-based Release，3 个轻量工程 WP）

经过与 `shared-docs` 的彻底解耦（不改动 `shared-docs` 内核与 `lock.yaml` Promote 链），Phase 4 在完备的纯 Git 正文 + `toc/` 底座上一步到位交付段落级 + 整页级按特性发布：

| 编号 | 名称 | 核心交付范围 | 依赖 | 退出门槛 |
|---|---|---|---|---|
| **FF-WP1** | Feature Flags 纯内核与 `cloud-docs`/`toc/` 接入 | `releases/features/<id>.yaml` Schema（必填 3 行 `id`/`stage`/`summary` + 可选 `depends_on`/`sites`）、唯一 `<Feature>` 标签解析（含 `<Current>`/`<Next>` 与表格整行替换）、投影引擎接入 `cloud-docs`（与既有 `shared-docs/core/merge` 衔接）、`toc/` 扩展 `feature`/`retired_by` 绑定（与 `channel` 互斥）、分级 `CODEOWNERS` 与纯 Git 发布依赖图纳入 `releases/features/` | TOC-WP4 | `platform-privileges` 表格整行替换、`toc/` 整页联动、冲突/嵌套/外内序/倒序全拦 |
| **FF-WP2** | Hotfix 检测、存量转换与一键清理 CLI | PR `base`/`head` `<Current>`/`<Next>` SHA-256 哈希对比非阻断警告；`features migrate-legacy-next` 存量零漂移转换并开启 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`；`features cleanup <id>` 自动折叠正文、清理 `toc/`、删除特性 YAML 与 100% 字节等价门禁 | FF-WP1 | Hotfix 不阻断急修；存量清零后禁原始 `<NextChannel>` 生效；清理 0 字节漂移 |
| **FF-WP3** | 中文两类路径防噪音联动 | 守住设计 11 `dev` 英文单向消费边界：日常英译中复用 `handoff/promote.ts` 并增强 `diff.ts` 支持同页多特性（发 A 留 B）复用已有译文零重译；`zh_only` 与 `bilingual_sync` 页直接支持 `<Feature>` 投影与 `cleanup-feature` 折叠 | FF-WP1 | 通道提升与清理 0 误触重译 PR；原生中文 `<Feature>` 全通；`shared-docs` 零回归 |

- **工程周期预估（并行模式）**：3 个 WP 约 **3–4 天**完成交付与全生命周期闭环验收。

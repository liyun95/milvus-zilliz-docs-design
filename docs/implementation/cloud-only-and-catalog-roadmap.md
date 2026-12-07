# Phase 2 & Phase 3 工程实施计划与工作包拆解（评审对齐稿）

**状态**：待评审对齐（2026-12-07） · **产品需求**：[Phase 2a PRD](../prd/cloud-only-guides.md) / [Phase 2b PRD](../prd/feature-based-release.md) / [Phase 3 PRD](../prd/git-catalog-and-feishu-retirement.md) · **技术契约**：[技术设计 12](../design/12-cloud-only-guides.md) / [技术设计 13](../design/13-feature-based-release.md) / [技术设计 14](../design/14-git-catalog-and-pure-git-fetch.md)

沿用 Phase 1 与中文 Guides 已验证的 **Controller（拆包、接口锁定与审阅）+ 并行 Worker + 一卡一 PR** 协作模式；每张 PR 须满足 `pnpm test:for-change` 零矩阵缺口、分支保护检查全绿与真实保留产物隔离回放验收。

> **与 Phase 1 收尾的协作边界**：剩余可共源页面的核查与扩面迁移作为 Phase 1 收尾在独立工作流推进，不阻塞 Phase 2 工程研发与 Wave 0–2（优先切流确定性 Cloud-only 池）；仅 Wave 3 最终收尾等待 Phase 1 共源清单锁定即可。

---

## 1. Phase 2：Cloud-only 上 Git + V1 Feature Flags（10 个工程 WP，含 1 个前置资产收口）

```text
前置底座（可并行）
  CD-WP0 (config/guides/{en,zh-CN}/ 手册级共享资产收口 + 旧凭据兼容) ──┐
  FF-WP1 (features.yaml + JSX 特性标签解析/投影/表格整行替换) ─────────┼─► CD-WP1 (cloud-docs Schema + 复用 filter.ts + md2md 编译)
                                                                       │
                                     ┌─────────────────────────────────┼──────────────────────────┐
                                     ▼                                 ▼                          ▼
                         CD-WP2 (PR 校验门禁 +              FF-WP2 (Hotfix 提醒 +      CD-WP4 (localized-docs 扩展：
                          分级 CODEOWNERS)                    cleanup-feature CLI)       cloud_page / zh_only + OSS 上传)
                                     │                                 │                          │
                                     ▼                                 └──────────────┬───────────┘
                         CD-WP3 (Fetch 混源路由 +                                     ▼
                          page_url 绑定 + WP14 守卫)                     FF-WP3 (中文翻译通道防噪音与联动)
                                     │                                                │
                                     └─────────────────────────┬──────────────────────┘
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
| **FF-WP1** | 全局 Feature Flags 纯内核（2b） | `releases/features/<id>.yaml` Schema（必填 3 行 + 可选依赖/站点/共源清单）、DAG/依赖与 `FEATURE_SHARED_PAGE_NOT_PROMOTED` 校验、唯一 `<Feature>` 标签解析（含 `<Current>`/`<Next>` 与表格整行替换）、投影输出并接入 `shared-docs/core/merge` 与 `shared-docs`（`cloud-*.md` + `transforms.feature`） | 无 | `platform-privileges` 表格整行替换、线性依赖、冲突/嵌套/外内序/倒序全拦 |
| **CD-WP1** | `cloud-docs` 核心与编译（2a） | `cloud-docs/guides/` Schema（对齐 `shared-docs` `publish`/`metadata` 方言，消费 `config/guides/en/`）、复用 `validateSourceShell`、`shared-docs/core/transforms/filter.ts`（`<include target="saas\|paas">` / `<exclude>`）与 `shared/` S3 图片上传、`@zilliz/mdtomd` 组装、站内链接/锚点/产品名检查与 `check`/`build` CLI | CD-WP0, FF-WP1 | 单源双手册产物与 `cloud-pages/<id>.json` 凭据格式达标 |
| **CD-WP2** | `cloud-docs` PR 门禁与权限（2a/2b） | `cloud-docs-validate.yml`（双手册/双通道报告、图片校验）、`master` 分支保护登记与分级 `CODEOWNERS`（`releases/features/` 发版独立审批） | CD-WP1 | 必过检查拦截全部错误码，审批归属隔离生效 |
| **FF-WP2** | Hotfix 检测、清理 CLI 与共源编组（2b） | PR `base`/`head` `<Current>`/`<Next>` SHA-256 哈希对比非阻断警告；`features cleanup <id>` 源码折叠 + 删除特性 YAML + 100% 字节等价门禁；`shared-docs-promote-guides.yml` 扩展与 `pages` 互斥的 `feature` 输入（保留 WP13 UAT 证据链生成统一发版 PR） | FF-WP1, CD-WP1 | Hotfix 不阻断急修；清理 0 字节漂移；共源按 `feature` 走 UAT 证据链编组通过 |
| **CD-WP3** | Fetch 混源路由与 WP14 守卫 | 扩展 `sharedPageRouting.js` 识别 `git:cloud-docs` 并升级按 `page_url` 绑定（对齐中文 `localizedPageRouting.js`）、`active.json` 旧飞书 token 桥接、WP14 防误改守卫覆盖 `cloud-page` | CD-WP1 | 混源渲染、历史互链解析与飞书误改拦截全通过 |
| **CD-WP4** | `localized-docs` 扩展与中文 OSS 上传 | `page.yaml` 支持 `en_source.cloud_page`（扩展 `adapters/en-reader.ts` 读 `cloud-pages/` 凭据）、`mode: zh_only`（15 篇原生中文，禁 `en_source`/`.baseline.json`）、可选 `bilingual_sync`（向后兼容旧 `sync_policy`）；新增中文源码图片阿里云 OSS 条件上传适配器 | CD-WP1 | 英译中自动起草、原生中文 PR 校验、旧 95 篇兼容与 OSS 上传全通 |
| **FF-WP3** | 中文两类路径与 Feature Flags 联动 | 守住设计 11 `dev` 英文单向消费边界：日常英译中复用 `handoff/promote.ts` 并增强 `diff.ts` 支持同页多特性（发 A 留 B）复用已有译文零重译；`zh_only` 与 `bilingual_sync` 页直接支持 `<Feature>` 投影与 `cleanup-feature` 折叠 | FF-WP1, CD-WP4 | 通道提升与清理 0 误触重译 PR；原生中文 `<Feature>` 全通；未译完页面正常起草 |
| **CD-WP5** | 飞书存量导出与等价 Diff CLI | `cloud-docs import-feishu`（快照剥壳、SaaS/BYOC 差异提取为 `<include target="saas\|paas">`、飞书互链改写、`<NextChannel>` 转 `<Feature id="legacy-next">`、迁前迁后零回归 Diff） | CD-WP1, FF-WP1 | 不可解析互链阻塞、大差异标红、0 漂移门禁生效 |
| **CD-WP6** | 隔离回放与 Wave 0 试点 | 真实保留产物隔离 bare remote 回放；6–8 篇样本页（含 `platform-privileges` 与 1 篇 `zh_only`）通过全部试点验收场景并完成切流 | 全部前置 WP | 试点验收场景全绿，发布证据闭环 |

- **工程周期预估（并行模式）**：10 个 WP（含 0.5–1 WP 的前置 `CD-WP0`）约 **8–11 天**完成代码合入与 Wave 0 验收；随后进入 Wave 1–3 分波次迁移。

---

## 2. Phase 3：Git 目录、飞书退役与纯 Git 自动发布（5 个工程 WP）

> **并行提速策略**：`CAT-WP1` 与 `CAT-WP2`（导出目录 + Shadow Mode）可在 Phase 2 Wave 2 期间**提前启动**，等全量正文迁完时 Shadow Diff 已连续多日归零，直接无等待进入切流。

| 编号 | 名称 | 核心交付范围 | 依赖 | 退出门槛 |
|---|---|---|---|---|
| **CAT-WP1** | Catalog Schema、校验与导出 CLI | `catalog/{en,zh-CN}/guides/` Schema（4 类节点 + `saas`/`paas` 目标、继承 `page.yaml` 的 `publish`/`beta`、`status: hidden`、`feature`/`retired_by` + 收编英文 `sidebar-overrides/en/guides*.json`、`lark/meta/sidebarLables.json` 与中文 `guides-layout.ts`）、`catalog-validate`（含 EN↔ZH 交叉巡检）、`catalog export-feishu` | FF-WP1 | EN/ZH 初始目录导出完成，静态校验全绿 |
| **CAT-WP2** | Shadow Mode 影子比对 | 在 Fetch 组装阶段接入旁路 `catalog shadow-compare`，比对 6 项规范化产物（含 `ja-JP` 侧边栏标签映射校验） | CAT-WP1 | 连续 **3–5 天**真实生产 Fetch 的 **Shadow Diff = 0** |
| **CAT-WP3** | 控制面权威切流与 Bitable 冻结 | 切换 `GUIDES_CATALOG_SOURCE=git` + 1–2 周只读回退开关；只读预检 + 正式发布验收；冻结 EN/ZH Guides Bitable 为只读归档 | CAT-WP2 + 全量正文上 Git | 生产站点 100% 由 Git Catalog 驱动，Bitable 只读归档 |
| **CAT-WP4** | 纯 Git 增量自动发布与 `master→dev` 融合 | 基于 `git diff` 依赖图的精准增量编译；`master` 文档 PR 合入自动触发 + `docs-production-dev` 并发合批（无人工防抖延迟）；融合 `sync-master-tooling-to-dev.yml` 路径分流；退役 `_render-guides-table.yml` 与 `fetch-guides-requested.yml` | CAT-WP3 | 典型文档 PR 合入到写入 `dev` **≤ 10 分钟**；并发合批、失败自愈与中/日文翻译回归全绿 |
| **CAT-WP5** | 历史桥接与 Lark Guides 代码清理 | 全仓 0 残留 `feishu.cn` 互链验证；下线 `active.json` 飞书 token 桥接、Guides 飞书 API 凭证依赖、历史侧边栏补丁及 `lark/` Guides 专用代码；同步更新 `deploy/contracts/master-tooling-sync.json`（保留 SDK Reference Drive 最小路径） | CAT-WP4 | Guides 在**零飞书 API 凭证**下完成全站构建、隔离回放与生产发布 |

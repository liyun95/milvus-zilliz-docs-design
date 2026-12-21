# TOC-WP1 `toc/` Schema、静态校验器、侧边栏编译器与飞书基线导出 CLI

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 3 · 波次 1（核心底座）　**依赖**：`CD-WP1`、`CD-WP4`　**状态**：✅ 已完成上线（PR [`#2319`](https://github.com/zilliztech/zdoc/pull/2319) `origin/master@f6aa9e33f`；切流后经 PR [`#2386`](https://github.com/zilliztech/zdoc/pull/2386) & [`#2387`](https://github.com/zilliztech/zdoc/pull/2387) 完成 Writer 体验瘦身：全仓 `toc/` 显式 `key:` 清零 `220→0`、`extra_sidebars` 简写、`toc pr-diff` 防误发 Prod 提醒与 `ja-JP` 标签对齐）

## 目标

在 `packages/docs-tooling/src/toc/` 建立中英文 Guides 声明式 Git 目录树（`toc/{en,zh-CN}/guides/`）的纯核心引擎、适配器与 CLI（`toc validate`、`toc build`、`toc export-feishu`），接入 `site-validation.yml` Vitest 门禁与 `.github/workflows/toc-validate.yml` PR 校验工作流。本工作包**零生产影响**（不改变现有 Fetch 行为），完成后即可支持一键从现网 `origin/dev` 导出与实产 100% 等价的 EN/ZH 初始 `toc/` YAML，为 `TOC-WP2` Shadow Mode 影子比对做好全部底座准备。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 3 技术设计 | [13 §1–§2、§6.2](../../design/13-git-toc-and-pure-git-fetch.md) | `toc/` 目录布局、3 形态极简 Schema、8 个静态错误码与历史补丁映射 |
| Phase 3 实施计划校准表 | [git-toc-and-feishu-retirement.md §1](../git-toc-and-feishu-retirement.md) | 现网 6 项源码核验校准（`sidebar-overrides` 死代码、`ja-JP` 22 条 `ref:`/`link:` 键、EN BYOC `Deployment` 首位顺序、ZH `product-architecture`/`solutions` 键） |
| 现网侧边栏生成器与键规则 | `zdoc:packages/docs-tooling/src/lark/larkDocWriter.js`、`guidesBaseRecordSemantics.js`、`guidesTableSlugs.js` | 确认 `category:` / `doc:` / `link:` / `ref:` 键派生规则、`customProps.channel` / `navOnly` 与多目标输出结构 |
| 现网运行时侧边栏转换 | `zdoc:packages/site-config/src/sidebars/runtime.ts`、`en/guides.legacy.ts`、`en/byoc.legacy.ts`、`zh-CN/guides.ts`、`zh-CN/guides-layout.ts`、`zh-CN/byoc.ts` | 确认 `toDocusaurusSidebar` 空分类裁剪、`transformReleaseNotes` / `releasesSidebar` 与中文 `tools.sidebar` 拼接逻辑 |
| 日文侧边栏翻译词典 | `zdoc:scripts/docs-workflow/generate-ja-sidebar-labels.js`、`config/translation/ja-JP-sidebar-labels.json` | 确认 129 条 `category:` / `ref:` / `link:` 键的精确查表逻辑 |
| CLI 注册与纯核心边界 | `zdoc:packages/docs-tooling/src/cli-main.ts`、`cloud-docs/testing/core-boundary.test.ts`、`shared-docs/core/yaml.ts`、`shared-docs/core/links/anchors.ts` | 沿用现有子命令懒加载、YAML 解析、锚点算法与纯核心边界测试范式 |
| PR CI 门禁与矩阵 | `zdoc:.github/workflows/site-validation.yml`、`deploy/contracts/path-filters.json`、`scripts/validate-workflow-policy.js`、`scripts/docs-workflow/test-matrix.json` | 接入 `toc_tests` Vitest 门禁、`toc-validate.yml` 与代码-测试矩阵零缺口 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `packages/docs-tooling/src/toc/core/**`（新增：types、schema、validate、compile、channel-routes、export-feishu、ja-labels） | `packages/docs-tooling/src/lark/**`（只读复用/解析，不改 Fetch 运行时逻辑） |
| `packages/docs-tooling/src/toc/adapters/**`（新增：fs-reader、page-inventory、dev-sidebar-reader、site-anchors、ja-dictionary） | `packages/docs-tooling/src/shared-docs/**`、`cloud-docs/**`、`localized-docs/**`（只读复用） |
| `packages/docs-tooling/src/toc/commands/**`（新增：validate、build、export-feishu） | `packages/site-config/**`（运行时切流归属 `TOC-WP3`） |
| `packages/docs-tooling/src/toc/testing/**`（新增：`core-boundary.test.ts`、合成 fixtures 与全套 Vitest 单测） | `.github/workflows/fetch-docs.yml`、`_assemble-guides.yml`、`sync-master-tooling-to-dev.yml`（归属 `TOC-WP2`–`TOC-WP4`） |
| `packages/docs-tooling/src/cli-main.ts`（注册 `toc` 子命令） | `devOwnedPaths`（不手改 `content/`、`generated/`、`i18n/`、`sidebar-overrides/`） |
| `.github/workflows/toc-validate.yml`（新增无 `paths` 过滤的轻量 PR 校验工作流） | `toc/{en,zh-CN}/guides/**` 生产数据提交可留待 `TOC-WP2` 或独立内容 PR（本卡可用真实 `origin/dev` 在测试/临时目录实测 0-diff 导出） |
| `.github/workflows/site-validation.yml`、`deploy/contracts/path-filters.json`、`scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **`toc/<site>/guides/index.yaml` Schema（`core/schema.ts`）**：
   - `schema_version`：可选，缺省 `1`（仅允许 `1`）。
   - `sections`：必填非空数组，每项 `{ group: string, file: string, key?: string, targets?: ('saas' | 'paas')[], collapsed?: boolean, icon?: string, index?: string }`：
     - `file` 为单层安全文件名（`*.yaml`，禁止路径穿越、斜杠或等于 `index.yaml`）；
     - 同一 `index.yaml` 内 `file` 不得重复；
     - **`key` 可选**：存量一级分区由导出工具写出 `category:tutorials/<section-slug>`（例如 EN `category:tutorials/get-started`、ZH `category:tutorials/product-architecture`、`category:tutorials/solutions`），日常新建可省略（自动由 `file` stem 派生 `category:tutorials/<stem>`）。
   - `extra_sidebars`：可选对象，当前支持 `releasesSidebar: { file: string, key?: string, label?: string, targets?: ('saas' | 'paas')[] }`，其 `file` 亦纳入同目录文件一一对应校验（`TOC_INDEX_FILE_MISMATCH`）。

2. **分区文件 `<section>.yaml` 3 形态节点契约（`core/schema.ts`）**：
   - 顶层必填 `pages` 数组（允许 `schema_version?: 1`）。
   - 节点按字段形状自然区分 3 种形态，**禁止 `type:` 样板字段**：
     1. **页面节点**：字符串 `<page-id>` 简写，或 `{ page: string, label?: string, targets?: ('saas' | 'paas')[], status?: 'hidden', channel?: 'current' | 'next' | 'retire-in-next', key?: string, nav_only?: boolean }`；
        - 禁止使用 `status: draft`（明确报错提示改用 `status: hidden`）；
        - 禁止在节点上重复写 `beta`（`beta` 归页面 `page.yaml` 单一真相源）；
        - 兼容 [Phase 4](../../design/14-feature-based-release.md) 已支持的单页 `feature` / `retired_by` 绑定。同一节点不得混用 `channel` 或 `nav_only: true`，分组和链接不接受绑定。
     2. **分组节点**：`{ group: string, pages: TocNode[], key?: string, index?: string, icon?: string, collapsed?: boolean, targets?: ('saas' | 'paas')[], channel?: 'current' | 'next' | 'retire-in-next' }`；
        - `index` 引用一个 `<page-id>`，作为该分类标题点击跳转的概览页（Docusaurus `link: { type: 'doc', id }`），**算作该页面的唯一归属位**（不得同时在别处重复挂为页面节点）。
     3. **链接节点**：`{ label: string, link: string, key?: string, targets?: ('saas' | 'paas')[], channel?: 'current' | 'next' | 'retire-in-next' }`；
        - **必须支持可选 `key`**（存量导出保留 `ref:tutorials/...` 与 `link:tutorials/...`，100% 保护 `ja-JP-sidebar-labels.json` 的 22 条既有链接翻译）；
        - `link` 不以 `/` 或 `https://` / `http://` 开头时，识别为**站内页面/锚点快捷入口**（`<page-id>` 或 `<page-id>#<anchor>`），编译时 SaaS 渲染为 `/docs/<page-id>[#<anchor>]`，BYOC 渲染为 `/docs/byoc/<page-id>[#<anchor>]`；以 `/` 或 `https://` / `http://` 开头时原样输出。

3. **静态校验引擎（`core/validate.ts` — 覆盖全部 8 个统一错误码）**：
   - `TOC_INDEX_FILE_MISMATCH`：`index.yaml`（含 `extra_sidebars`）引用的文件缺失，或目录中存在未被 `index.yaml` 引用的游离 `.yaml` 文件。
   - `TOC_PAGE_NOT_FOUND`：页面节点或 `group.index` 引用的 `page` 在对应站点源目录（EN：`shared-docs` ∪ `cloud-docs`；ZH：`localized-docs`）中不存在。
   - `TOC_PAGE_AMBIGUOUS_OWNER`：EN 站点中同一 `page` 同时存在于 `shared-docs` 与 `cloud-docs`。
   - `TOC_TARGET_EXCEEDS_PAGE`：节点显式（或继承父分组）收窄后的 `targets` 包含该页面 `page.yaml` `publish` 未声明的手册（`saas` ↔ `guides`，`paas` ↔ `guides-byoc`）。
   - `TOC_ORPHAN_PAGE`：源目录存在页面但未在 `toc/`（含 `extra_sidebars` 与 `status: hidden` 节点）挂入，且 `page.yaml` 未显式豁免 `unlisted: true`。
   - `TOC_DUPLICATE_SLUG`：同一 `<page-id>` 在 `toc/` 被多次挂作页面归属位（或同站点同手册同有效通道下出现重复有效路由 slug；允许同 slug 下 1 条 `retire-in-next` 与 1 条 `next` 合法配对）。
   - `TOC_LINK_TARGET_UNRESOLVED`：站内快捷 `link`（`<page-id>` 或 `<page-id>#<anchor>`）的目标页面在该链接的有效手册下不存在，或 `#<anchor>` 不在目标页面已解析锚点集合中。
   - `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`：有效通道为 `retire-in-next` 的页面正文包含块级 `<NextChannel>` 标签或 `# current-channel-*` / `# next-channel-*` 代码块通道指令。
   - **非阻断提示报告（warnings）**：
     - EN 校验时若提供 ZH `toc/`，输出 EN↔ZH 差异提示；
     - 校验 `config/translation/ja-JP-sidebar-labels.json` 覆盖率，报告缺失 `ja-JP` 标签的新增 EN `group`/`link` 键（不阻断 PR）。

4. **纯编译引擎（`core/compile.ts` & `core/channel-routes.ts`）**：
   - 输入：已解析的 `toc/` 文档 + 站点页面元数据表（`pageId → { owner, publish, title, defaultLabel, hasNextChannel }`）。
   - 输出确定性产物：
     - `guidesSidebar`（SaaS 树，自动裁剪空 `category`——无 `items` 且无 `link`）
     - `guidesByocSidebar`（BYOC 树，自动裁剪空 `category`）
     - `releasesSidebar`（来自 `extra_sidebars.releasesSidebar`）
     - `pageBindings`（每个 `<page-id>` 在各手册的有效 `docId`、有效 `channel: 'current' | 'next' | 'retire-in-next'`、`navOnly`、是否 `hidden`）
     - `expectedChannelRoutes`（推导预期的 `nextRoutes` 与 `retiredRoutes`，供 `TOC-WP2` Shadow Mode 与 Docusaurus `release-channel-routes` 插件结果比对）。
   - 输出的侧边栏节点格式严格对齐 `generated/{en,zh-CN}/sidebars/guides*.sidebar.js` 的 3 形态（`category` / `doc` / `link`）与 8 键（`type`, `label`, `key`, `items`, `id`, `link`, `href`, `customProps`），兼容现有 `packages/site-config/src/sidebars/runtime.ts`。

5. **飞书基线导出器（`core/export-feishu.ts` + `commands/export-feishu.ts`）**：
   - 命令：`pnpm docs-tooling toc export-feishu --site <en|zh-CN> --dev-root <dir> --out <dir> [--include-legacy-overrides] [--json]`
   - 默认模式（**现网实产 0-diff 模式**）：读取 `--dev-root` 中已生成的 `generated/<site>/sidebars/guides.sidebar.js`、`guides-byoc.sidebar.js`（及 `zh-CN` 的 `tools.sidebar.js`）与 `guides-uat-last-success.json` / `guides-zh-CN-uat-last-success.json` 快照，反演生成极简可读的 `toc/<site>/guides/{index.yaml,<section>.yaml,releases.yaml}`：
     - 95%+ 常规页面自动折叠为单行 `<page-id>` 简写（仅在 `label` 不同于正文标题、`targets` 窄于页面 `publish`、`channel !== 'current'` 或 `key` 非默认派生值时展开为对象）；
     - 自动将 EN `Get Started > Release notes` / ZH `从这里开始 > 版本说明书` 子树抽离到 `releases.yaml`，并在 `get-started.yaml` 对应位置保留 `{ label: ..., link: /docs/changelogs, targets: [saas] }`；
     - 自动将 `Deployment`（`targets: [paas]`）置于 EN `index.yaml` 首位，确保单份 `index.yaml` 同时精确编译出 EN SaaS 与 EN BYOC 顺序；
     - 自动保留全部既有 `category:`、`ref:`、`link:` 稳定 `key`（含 129 条 `ja-JP-sidebar-labels.json` 键）；
     - 严禁覆盖非空目录或跟随符号链接（先写临时目录再原子落盘）。

6. **CLI 命令与 PR 门禁**：
   - `pnpm docs-tooling toc validate --site <en|zh-CN|all> [--toc-root toc] [--dev-root <dir>] [--check-orphans] [--ja-labels config/translation/ja-JP-sidebar-labels.json] [--json]`
   - `pnpm docs-tooling toc build --site <en|zh-CN> [--toc-root toc] --out <dir> [--dev-root <dir>] [--json]`
   - `pnpm docs-tooling toc export-feishu --site <en|zh-CN> --dev-root <dir> --out <dir> [--json]`
   - `.github/workflows/toc-validate.yml`：无 `paths` 过滤（遇无关 PR 快速跳过输出绿灯，符合 `validate-workflow-policy.js` 规则）；当 `toc/**` 或 `packages/docs-tooling/src/toc/**` 变更时运行 `toc validate`。
   - `site-validation.yml` 与 `deploy/contracts/path-filters.json` 接入 `toc_tests`（`pnpm exec vitest run packages/docs-tooling/src/toc --pool=forks --isolate --maxWorkers=1`），并在 `site_validation` 汇总门禁中校验。

## 原始验收清单

以下记录当时提出的验收条件，空框表示本卡未逐项附上验收证据。当前交付状态和证据缺口见[实施计划](../git-toc-and-feishu-retirement.md)。

- [ ] `packages/docs-tooling/src/toc/testing/core-boundary.test.ts` 锁定 `toc/core/**` 零引入 `node:fs`、`node:child_process`、网络、`lark/`、`adapters/`、`commands/`。
- [ ] 全套 Vitest 单测覆盖：
  - `index.yaml` 与 3 形态分区 YAML Schema 解析、拒绝 `type:` 样板、拒绝 `status: draft`、拒绝 `beta`；
  - 全部 8 个错误码（`TOC_INDEX_FILE_MISMATCH`、`TOC_PAGE_NOT_FOUND`、`TOC_PAGE_AMBIGUOUS_OWNER`、`TOC_TARGET_EXCEEDS_PAGE`、`TOC_ORPHAN_PAGE`、`TOC_DUPLICATE_SLUG`、`TOC_LINK_TARGET_UNRESOLVED`、`RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`）的正/反例；
  - EN `Deployment` 首位（`targets: [paas]`）+ `Solution` 末位（`targets: [saas]`）单份 `index.yaml` 双手册编译顺序正确、空分类自动裁剪、`releasesSidebar` 独立输出、同 slug `next` + `retire-in-next` 配对 `navOnly` 与渠道路由推导；
  - 站内快捷 `link` 自动按手册拼接 `/docs/` vs `/docs/byoc/`，且 `link.key`（`ref:` / `link:`）与 `group.key`（`category:`）在编译产物中完整保留并通过 `ja-JP` 129 条词典查表覆盖检查；
  - `toc export-feishu` 往返测试：在临时目录基于真实 `origin/dev` 归档快照运行 EN 与 ZH 导出，再用 `toc build` 重编译，与现网 post-`transformReleaseNotes` 双手册侧边栏（含 `releasesSidebar`）实测对比 **0 结构/顺序/键/链接差异**！
- [ ] 本地命令全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/toc --pool=forks --isolate --maxWorkers=1`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，并跑完返回的全部命令）
  - `pnpm test:workflow-matrix`、`pnpm test:workflow-policy`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`（确认不引入任何新错误）、`git diff --check`。

## 不做

- 不修改 `_assemble-guides.yml` 或 `fetch-docs.yml`（Shadow Mode 接入归属 `TOC-WP2`）。
- 不修改 `packages/site-config/**` 或 `shared-docs/adapters/**`（切流归属 `TOC-WP3`）。
- 不修改 `sync-master-tooling-to-dev.yml`（单一 `push: master` 分流归属 `TOC-WP4`）。
- 不删除 `sidebar-overrides/`、`sidebarLables.json` 或 Lark Guides 代码（清理归属 `TOC-WP5`）。

## 已知的坑

1. **macOS `/var` 符号链接**：临时目录路径统一 `realpath`，防止安全路径守卫误拒。
2. **部分克隆（`blob:none`）安全**：测试读取 `origin/dev` 时优先使用合成 fixtures；实网验证用 `git archive origin/dev -- <exact-paths>`，严禁全量扫描对象。
3. **历史过渡期的未迁移页面**：在 Phase 2 Wave 4 收尾前，`toc validate` 须支持 `--dev-root` 回退解析尚未迁入 `cloud-docs`/`localized-docs` 的现网页面（用于 Shadow Mode 过渡期校验），全量迁完后默认严格仅认 Git 源目录。
4. **中文 `tools.sidebar.js` 拆合**：现网 `generate-guides-sidebars.js` 将中文 `工具` 拆入 `tools.sidebar.js` 后再由 `zh-CN/guides.ts` 插回第 5 位；导出器须将 `guides.sidebar.js` 与 `tools.sidebar.js` 合并还原完整 8 分区顺序，避免漏掉 `tools.yaml`！

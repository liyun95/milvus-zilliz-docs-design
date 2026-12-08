# CD-WP6 真实保留产物隔离回放套件（`test:replay:cloud-pages`）与 Wave 0 试点切流验收

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 3（端到端回放验收与试点上线）　**依赖**：[CD-WP0](./CD-WP0-shared-guides-config-consolidation.md)、[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)、[CD-WP2](./CD-WP2-pr-image-offload-bot-and-validate.md)、[CD-WP3](./CD-WP3-mixed-source-fetch-routing-and-guard.md)、[CD-WP4](./CD-WP4-localized-docs-cloud-and-zh-only.md)、[CD-WP5](./CD-WP5-feishu-import-and-equivalence-diff-cli.md)　**状态**：待启动（Phase 2 收官包）

## 目标

为 Phase 2 建立并接入正式的隔离回放套件 `pnpm test:replay:cloud-pages`（使用真实保留检查点 + 本地临时 bare remote，零触碰真实 `origin/dev`），端到端验证设计 12 §6 的全部 7 类试点验收场景；随后使用 `CD-WP5` 导入工具迁入 6–8 篇高代表性 Wave 0 样本页（覆盖普通双手册页、含 `<NextChannel>` 同名标题页、实质 SaaS/BYOC 差异页、`platform-privileges` 复杂表格页、`faqs` 拆页、无后缀相对互链页，以及 1 篇 `zh_only` 原生中文页），完成 `publish=false` 只读预检、零翻译正式切流发布、`pnpm build:en` / `pnpm build:zh-CN` 构建验证与 UAT 验收证据闭环。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 技术设计 | [12 §6 试点通过条件明细](../../design/12-cloud-only-guides.md#6-试点通过条件明细) | 逐条核对 7 类试点验收场景，确保零遗漏 |
| `zdoc` 仓库安全与回放契约 | `zdoc:AGENTS.md`（Publication workflow safety & Replay harness selection） | 严格遵守隔离 bare remote 回放、保留证据根目录、`replay-harness-contract.test.js`、`runbook/replay-harnesses.md` 与 `jiti` 检查 |
| 现有共享页与中文页回放套件 | `zdoc:scripts/docs-workflow/{replay-shared-pages,replay-localized-pages}.js` 及 `.test.js`、`zdoc:scripts/docs-workflow/replay-harness-contract.test.js` | 复刻保留检查点预检、隔离 bare remote 构建与断言规范 |
| `zdoc` 回放文档与测试矩阵 | `zdoc:README.md`、`zdoc:runbook/replay-harnesses.md`、`zdoc:scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | 按 `AGENTS.md` 要求同步登记新回放入口 |

## 范围

> **拆分建议（避免单 PR 过大）**：可将本卡按「**PR-A（工程回放套件）** + **PR-B（Wave 0 样本页内容建仓 PR）**」两张小 PR 顺序交付：PR-A 合入 `master` 并同步至 `dev` 后，再提 PR-B 演练真实 `cloud-docs-image-offload` / `cloud-docs-validate` / `localized-docs-validate` 全套 PR 门禁与 Wave 0 切流。

| 可以改 | 不能改 |
|---|---|
| `scripts/docs-workflow/replay-cloud-pages.js` 与 `scripts/docs-workflow/replay-cloud-pages.test.js`（新增回放套件） | 真实 `origin` / `dev` 分支（回放严禁指向真实远端；切流仅通过正式受控 Fetch 工作流写入 `dev`） |
| `package.json`（新增 `test:replay:cloud-pages` 并按规范接入 `test:replay`） | `translate-codex.yml` / `publish-translation.yml`（严禁为补验证证据触发付费翻译） |
| `scripts/docs-workflow/replay-harness-contract.test.js`（登记 `test:replay:cloud-pages`） | `devOwnedPaths` |
| `scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`AGENTS.md`、`README.md`、`runbook/replay-harnesses.md`（`replay-harness-contract.test.js` 强校验 `AGENTS.md` 与 `README.md` 同步登记新回放命令） | |
| （Wave 0 内容建仓 PR）`cloud-docs/guides/pages/<wave0-en-pages>/{page.yaml,source.md}` 与 `localized-docs/zh-CN/guides/pages/<wave0-zh-pages>/{page.yaml,source.md}`（纯文本，零图片入库） | |

## 接口与行为约定

1. **隔离回放套件（`scripts/docs-workflow/replay-cloud-pages.test.js` + `pnpm test:replay:cloud-pages`）**：
   - 使用真实保留的 Guides 检查点归档 + 本地临时 bare Git remote（严禁写真实 `origin`），完整断言以下 8 组场景：
     1. **`CD-WP0` 共享资产收口与历史凭据兼容**：历史旧路径 `shared-pages/` 凭据与新 `config/guides/{en,zh-CN}/` 规范路径共存回放 0 漂移；
     2. **冷/热缓存与 Git 源码变更失效**：飞书表格记录未变、仅更新 `master:cloud-docs/guides/pages/<id>/source.md` 或 `config/guides/en/Variables.json` 时准确命中重生成；
     3. **`page_url` 绑定与 `page.yaml` `publish` 接管**：调整飞书目录导致 `record_id` 变化但 `page_url` 不变时零断链；`page.yaml` `publish` 声明双手册时接管飞书表格 `targets` 列产出 `guides` + `byoc`；
     4. **双源冲突拦截（`CLOUD_FEISHU_DUPLICATE`）**：同一 `page_url` / `slug` 同时命中 Git `cloud-docs` 与未切流飞书记录时 fail-closed 阻断；
     5. **WP14 飞书守卫与单页故障回退**：已激活 `cloud-page` 在飞书改回飞书链接报 `OWNERSHIP_REVERTED`；飞书写入企图覆写 `cloud-page` 输出路径报 `OWNERSHIP_WRITE_DENIED`；单页故障回退保留上次已验证 `dev` 产物不影响同批兄弟页；
     6. **旧飞书互链桥接**：尚未迁移的飞书页引用已迁移 `cloud-page` 的旧 `feishu_doc_token` + 锚点时，经 `cloud-pages/guides/active.json` 正确解析为站内链接；
     7. **中文 `en_source.cloud_page`、BYOC 输出与 `mode: zh_only`**：英文 `cloud-page` 落盘 `dev` 后，中文 `adapters/en-reader.ts` 按 `manual` 读取 `cloud-pages/` 凭据生成增量草稿；`zh_only` 页面跳过 08:00 调度并经 `localized-docs` 正常发布至 `content/zh-CN/guides/`（双手册页同步发布至 `content/zh-CN/byoc/`）；
     8. **双站隔离边界**：验证 `cloud-docs` 发布不越界触碰 `content/zh-CN/`、`i18n/ja-JP/` 或 `reference/`。
2. **PR Bot 零图片入库端到端演练（Wave 0 实测）**：
   - 在 Wave 0 试点分支实测完整方案 B2 闭环：
     - 用例 A（英文带本地图）：在 `cloud-docs/guides/pages/<pilot>/assets/` 粘贴测试截图并提 PR → `cloud-docs-image-offload` 自动上传 AWS S3 `shared/<sha256>.<ext>`、改写 `source.md`、删图、`--force-with-lease` 重写为单 commit、评论预览与 `git pull --rebase` 提示 → `cloud-docs-validate` 自动变绿，且 PR 最终文件树 0 图片二进制；
     - 用例 B（中文换 UI 图）：在 `localized-docs/zh-CN/guides/pages/<zh-pilot>/assets/` 放入本地图并提 PR → 自动上传阿里云 OSS `shared/<sha256>.<ext>` 并单 commit 剥离 → `localized-docs-validate` 变绿；
     - 用例 C（纯文字修改）：再提 1 个纯文字修改 commit → `cloud-docs-image-offload` 0 秒跳过、不改写提交历史；
     - 用例 D（负向门禁）：演练非法外部域名 / 残留本地图片路径 → 精准拦截报 `CLOUD_UNTRUSTED_IMAGE_URL` / `CLOUD_LOCAL_IMAGE_FORBIDDEN`。
3. **Wave 0 样本页清单（6–8 篇，全部在确定性 Cloud-only 池内，不依赖 Phase 1 收尾）**：
   - 开工前先执行 `git fetch origin dev` 读取最新 `origin/dev:packages/docs-tooling/src/lark/meta/snapshots/guides-uat-last-success.json` 核定具体可用 slug（注：勿以 `origin/master` 历史占位快照为准），覆盖以下形态：
     1. 普通双手册页（SaaS + BYOC 仅变量差异）；
     2. 含 `<NextChannel>` 且双通道存在同名标题（如 `## Prerequisites`）的页面；
     3. 存在实质 SaaS / BYOC 段落差异的页面（验证 `<include target="saas|paas">`）；
     4. 复杂表格页（在 `origin/dev` 快照核验 `platform-privileges` 或同等复杂权限/配额表格页，同时为 Phase 4 表格整行特性发布打好底稿）；
     5. 含无后缀相对链接（`./...`）与飞书旧互链（含 `obj_token`/`#<block_id>`）改写的页面；
     6. 1 篇中国站原生 `mode: zh_only` 页面（如 `aliyun-marketplace`）+ 1 篇 `en_source.cloud_page` 增量翻译中文页；
     7. **`faqs` 整组原子拆页验证**：因现网 `faqs`（`recvm1ciybqkvR`）为单条容器记录且被 `validate-guides-source-contract.js` 整组校验，**严禁只切其中 1 篇子页**；可在隔离回放套件中验证完整 `faqs` 整组拆页切流，并在 Wave 0 或 Wave 1 首批按“原 `faqs` 转为 `Placement Type = section` + 挂接全部独立 `canonical` FAQ 子页”原子切流。
4. **切流发布与全站构建验证顺序**：
   - Wave 0 PR 合入 `master` 并经 master-to-dev 同步后，在飞书多维表格将对应样本页 `Docs` 链接切换为 `https://github.com/zilliztech/zdoc/tree/master/cloud-docs/guides/pages/<page-id>`（中文页切至 `localized-docs/zh-CN/guides/pages/<page-id>`）；
   - 先跑只读 Fetch（`group=guides, publish=false, run_translations=false`）核验产物 0 意外漂移；
   - 再跑正式零翻译 Fetch（`group=guides, publish=true, run_translations=false`）发布至 `dev`；
   - 在切流后的检查点确认 `test -e apps/docs/node_modules/jiti` 后运行 `pnpm build:en` 与 `pnpm build:zh-CN` 全绿，并由推动者完成 UAT 验收。

## 完成的定义

- [ ] `pnpm test:replay:cloud-pages` 新增并接入 `pnpm test:replay` 与 `replay-harness-contract.test.js`，`AGENTS.md` / `README.md` / `runbook/replay-harnesses.md` / `test-matrix.json` 同步更新。
- [ ] 运行并全绿（保留真实回放输出根目录并在 PR 报告记录精确命令、保留产物身份与结果计数）：
  - `pnpm test:replay:cloud-pages`
  - `pnpm test:replay:all`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`
  - `test -e apps/docs/node_modules/jiti && pnpm build:en && pnpm build:zh-CN`
- [ ] 设计 12 §6 全部 **7 类试点场景**均产出可核验的实跑证据（PR 链接、Actions Run ID、`dev` commit SHA 与 UAT 验收记录）。
- [ ] `master` 分支保护已确认登记 `cloud-docs-validate` 必过检查，`.github/CODEOWNERS` 审批归属已按实际权限核验生效（`@zilliztech/techcomms` 已具备 Write 权限或试点期暂保持 `@liyun95`），且 `CLOUD_DOCS_IMAGE_BOT_TOKEN` 已就位。

## 不做

- 不开启付费 Translation 任务来补验证证据（遵循 `zdoc/AGENTS.md` 安全规范）。
- 不在本卡内推进 Wave 1–3 全量百余篇迁移（Wave 0 验收通过后另行按模块分批推进）。
- 不提前启动 Phase 3 `toc/` 权威切流或修改飞书 Bitable 只读状态。

## 已知的坑

- **独立 worktree 跑全站构建前的 `jiti` 检查**：按 `zdoc/AGENTS.md`，在隔离 checkout 或临时 worktree 跑 `pnpm build:zh-CN` / `pnpm build:en` 前，务必先执行 `test -e apps/docs/node_modules/jiti`（缺失则在当前 checkout 跑 `pnpm install --frozen-lockfile`），切勿误诊为内容错误。
- **`build:en` 会连带校验 `ja-JP` provenance**：新增或移动英文页面路径时，`build:en` 可能在 `ja-JP` 输入清单校验阶段提示未跟踪变化；Wave 0 迁移已有页面时保持 `publish[].path` 与现网 100% 一致即可避免触发无谓的 `ja-JP` 路径变更。
- **回放超时与 CI 分层**：按 `zdoc/AGENTS.md` 的 Replay harness selection 原则，将 `test:replay:cloud-pages` 保持为快速、确定性的 hermetic + 保留检查点回放（纳入 PR 门禁 `pnpm test:replay`），确保不拖慢常规 PR 检查；若需更重的端到端翻译回放，沿用 scheduled `test:replay:translation`。

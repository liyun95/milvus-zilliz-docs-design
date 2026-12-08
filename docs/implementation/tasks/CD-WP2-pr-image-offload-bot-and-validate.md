# CD-WP2 PR 图片自动上云剥离 Bot（方案 B2）、校验门禁与权限治理

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2a（工作流、自动化与门禁 · 可与 CD-WP3/CD-WP5 并行）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)　**状态**：待启动

## 目标

落地 Phase 2 的**零图片入库（方案 B2）完整作者体验与强制门禁**：提交 `.vscode/settings.json` 预置 VS Code / Cursor 原生 `Cmd+V` 贴图至临时 `assets/` 目录；新增**两阶段受信任隔离的** PR 图片上云剥离流水线（`.github/workflows/cloud-docs-image-offload-prepare.yml` 无 Secrets 打包阶段 + `.github/workflows/cloud-docs-image-offload.yml` `workflow_run` 受信任 `master` 上下文上传 S3/OSS、改写 URL、删图、`--force-with-lease` 单 commit 重写、PR 评论与原生重触必过检查）；新增 `.github/workflows/cloud-docs-validate.yml` 必过 PR 检查工作流（无 `paths` 过滤、含零图片入库硬门禁、双通道预览与 `publish[].path` 变更强提示）；更新 `.github/CODEOWNERS` 与 `scripts/validate-workflow-policy.js` 策略守卫（含对 `TOP_LEVEL_DIRECT_PUSH_JOBS` 与 `containsForcePush` 的精准窄化放行）。

## 要读的

| 文档 / 源码 | 位置 | 读它为了什么 |
|---|---|---|
| Phase 2 产品需求与技术设计 | [PRD §3.2、§3.4](../../prd/cloud-only-guides.md)、[设计 12 §1.1、§3.3、§5](../../design/12-cloud-only-guides.md#33-zdoc-站内互链与零图片入库机制pr-bot-自动上云剥离--ci-硬门禁) | 方案 B2 完整行为、Fork 报错、Bot 跳过规则、零入库错误码 |
| 现有 PR 校验与写回工作流范式 | `zdoc:.github/workflows/localized-docs-validate.yml`、`zdoc:.github/workflows/shared-docs-validate.yml`、`zdoc:.github/workflows/shared-docs-lock.yml` | 复刻无 `paths` 过滤 + 快速 `detect-changes`、不可变 SHA、写回后重触发 `validate` 与失败分级范式 |
| 工作流策略守卫 | `zdoc:scripts/validate-workflow-policy.js` 与 `scripts/validate-workflow-policy.test.js` | 确认必过检查不能带 `paths` 过滤、绝不持有 `docs-production-dev` 锁等硬策略 |
| `CD-WP1` 已落地命令 | `zdoc:packages/docs-tooling/src/cloud-docs/commands/{check,image-upload}.ts`、`core/images.ts` | 复用 `cloud-docs check`、`image upload` 与零图片校验逻辑 |

## 范围

| 可以改 | 不能改 |
|---|---|
| `.vscode/settings.json`（新增：原生 `markdown.copyFiles.destination` 配置） | `.gitignore`（**严禁把 `assets/` 加入 `.gitignore`**，否则本地图无法随 PR 推给 Bot） |
| `packages/docs-tooling/src/cloud-docs/core/image-offload.ts`（新增：纯逻辑——识别本地图片引用、路径安全解析、Markdown `![]()` 与 HTML `<img>` 原地替换为绝对 URL、生成 PR 评论 Markdown） | `packages/docs-tooling/src/lark/**` |
| `packages/docs-tooling/src/cloud-docs/adapters/detect-changes.cjs`（新增：快速变更检测，含是否携带本地图片的判断） | `.github/workflows/fetch-docs.yml`、`translate-codex.yml`、`publish-translation.yml`、`shared-docs-*.yml` |
| `packages/docs-tooling/src/cloud-docs/commands/{pr-check,offload-images}.ts`（新增） | `.github/workflows/localized-docs-validate.yml`（中文校验接入留给 `CD-WP4`） |
| `packages/docs-tooling/src/cloud-docs/testing/{image-offload,offload-images,pr-check,detect-changes}.test.ts`（新增） | `devOwnedPaths` |
| `packages/docs-tooling/src/cli-main.ts`（注册 `cloud-docs pr-check` 与 `cloud-docs offload-images`） | |
| `.github/workflows/cloud-docs-image-offload-prepare.yml` 与 `.github/workflows/cloud-docs-image-offload.yml`（新增：两阶段受信任隔离的 PR Bot） | |
| `.github/workflows/cloud-docs-validate.yml`（新增） | |
| `.github/CODEOWNERS`（补充 `/cloud-docs/guides/` 与 `/config/guides/` 归属：先核验 `@zilliztech/techcomms` 在仓内具备 Write 权限，否则试点期暂沿用 `@liyun95`） | |
| `scripts/validate-workflow-policy.{js,test.js}`（含 `TOP_LEVEL_DIRECT_PUSH_JOBS` 与 `containsForcePush` 对 `cloud-docs-image-offload.yml` 的窄化放行）、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **VS Code / Cursor 零摩擦贴图配置（`.vscode/settings.json`）**：
   - 预置原生配置（无需安装任何第三方插件）：
     ```json
     {
       "markdown.copyFiles.destination": {
         "cloud-docs/guides/pages/**": "assets/${fileName}",
         "localized-docs/zh-CN/guides/pages/**": "assets/${fileName}",
         "config/guides/en/fragments/**": "assets/${fileName}",
         "config/guides/zh-CN/fragments/**": "assets/${fileName}"
       }
     }
     ```
   - 确认临时 `assets/` **不在** `.gitignore` 中，作者本地可直接预览并 `git add` + 提同仓分支 PR。
2. **本地图片上云改写核心与 CLI（`core/image-offload.ts`、`commands/offload-images.ts`）**：
   - `pnpm docs-tooling cloud-docs offload-images --base <sha> --head <sha> [--site-map auto] [--dry-run] [--summary-out <file>]`
   - 作用域路由：
     - `cloud-docs/guides/**` 与 `config/guides/en/fragments/**` 下引用的本地图片 → 经 `CD-WP1` `image upload --site en` 上传至 AWS S3 (`IMAGE_BED_URL/shared/<sha256>.<ext>`)；
     - `localized-docs/zh-CN/guides/**` 与 `config/guides/zh-CN/fragments/**` 下引用的本地图片 → 经 `CD-WP1` `image upload --site zh-CN` 上传至阿里云 OSS (`ZH_CN_IMAGE_BED_URL/shared/<sha256>.<ext>`)；
   - 安全与原子性：
     - 拒绝符号链接与仓库边界外路径穿越；
     - 精准替换 Markdown `![]()`（保留 alt text 与可选 title）与 HTML `<img src="...">`（忽略代码块与行内反引号）；
     - **孤立未引用图片处理**：扫描 PR 变更树内所有图片二进制文件，若存在未在任何 `source.md`/fragment 中引用的孤立图片文件，显式报错列出文件清单（拒绝悄悄漏删导致后续 `CLOUD_LOCAL_IMAGE_FORBIDDEN` 卡死）；
     - 全部图片上传并 SHA-256 回读成功后，才原地改写 `source.md`/fragment 并删除对应本地图片文件（以及变成空的 `assets/` 目录）；**任一图片上传失败（`PUBLISH_IMAGE_UPLOAD_FAILED`）立即中止，不提交、不改写分支**；
     - 产出 PR 评论摘要 Markdown（包含本次每张图片的原文件名、目标图床 URL、Markdown 图片缩略预览、复制即用的本地同步命令 `git fetch origin && git rebase origin/<branch>`，以及**醒目提示：本 PR 已基于 `merge-base` 整理为单 commit，若此前有多轮 Review 需重新对照整张 PR diff**）。
3. **两阶段受信任隔离 PR Bot 工作流（防 PR 密钥投毒 + 严守 Workflow Policy）**：
   - **阶段 A（`.github/workflows/cloud-docs-image-offload-prepare.yml`，无 Secrets）**：
     - 触发：`pull_request`（`branches: [master]`，`types: [opened, synchronize, reopened]`）；`permissions: { contents: read }`；**零 Secrets 注入、绝不安装依赖、绝不执行 PR 分支代码**；
     - 检出不可变 `github.event.pull_request.head.sha` 后，仅用内联无依赖只读 Node 脚本检测 `merge-base..HEAD` 在 `cloud-docs/guides/**`、`localized-docs/zh-CN/guides/**`、`config/guides/{en,zh-CN}/fragments/**` 下是否携带本地图片文件或本地图片引用：
       - **纯文字修改 / 无本地图片** → 直接退出 0（不上传 artifact，不触发阶段 B，永不改写历史）；
       - **Fork PR 携带本地图片**（`head.repo.full_name != github.repository`）→ 输出 `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED` 快速失败；
       - **同仓分支 PR 携带本地图片** → 输出仅含纯数据的只读元数据 artifact（`pr_number`、`head_ref`、`head_sha`、`base_sha`、`changed_image_paths`），绝不打包任何可执行脚本。
   - **阶段 B（`.github/workflows/cloud-docs-image-offload.yml`，受信任 `master` 上下文）**：
     - 触发：`workflow_run`（`workflows: ['cloud-docs-image-offload-prepare']`，`types: [completed]`，`branches: [master]`）；独立并发组 `cloud-docs-image-offload-${{ github.event.workflow_run.id }}`（绝不持有 `docs-production-dev` 锁）；
     - **受信任工具链隔离**：在工作目录检出**受信任的 `master` 默认分支**并运行 `master` 锁定的 `pnpm install --frozen-lockfile`（绝不在持有图床 Secrets 或写仓 Token 的环境运行 PR 分支的 `package.json` 或 `offload-images.ts`！）；从阶段 A 下载纯数据元数据后，校验目标 PR 仍处于 `open`、确为同仓非受保护分支（正则校验且硬拒 `master`/`dev`）且远端 `refs/heads/<branch>` 仍严格等于 `head_sha`；
     - 将 PR 内容作为**纯数据工作树**检出到隔离临时目录（不执行其内任何脚本），用受信任 `master` 工具链执行 `offload-images` 上传英文 S3 / 中文 OSS、改写纯文本并删除本地图片，复刻 `shared-docs-lock.yml` 的 staged-paths 白名单自检（仅允许改写预期 `.md` 与删除本地图片）；
     - 以 `comparison_base=$(git merge-base "$BASE_SHA" "$SOURCE_SHA")` 为父提交（`git reset --soft "$comparison_base"` + `git commit`）整理为 **1 个零二进制图片的干净 commit**；
     - **必配专用 Bot Token（取消 `github.token` 伪兜底）**：要求配置 `secrets.CLOUD_DOCS_IMAGE_BOT_TOKEN`（GitHub App / 专用 Bot Token）；若未配置则 fail-fast 报错提示管理员配置（或指引作者本地运行 `docs-tooling image upload` 贴 URL），**绝不使用 `github.token` + `workflow_dispatch` 伪回退**（因 `Site validation gate` 的 `workflow_dispatch` 无法满足 PR 必过检查，且事件名不同的并发组无法取消旧失败运行）；
     - 用 `CLOUD_DOCS_IMAGE_BOT_TOKEN` 执行原子 CAS 推送 `git push --force-with-lease="refs/heads/$PR_HEAD_BRANCH:$SOURCE_SHA"`（并发推送自动中止绝不覆盖作者新提交），原生触发 `pull_request: synchronize` 让 `Site validation gate`、`cloud-docs-validate`、`localized-docs-validate` 同步重跑并自动取消旧 commit 的失败运行；随后用 `gh pr comment` 贴出图片预览、`git pull --rebase` 与单 commit 整理说明。
4. **必过 PR 校验工作流（`.github/workflows/cloud-docs-validate.yml`）与 `cloud-docs pr-check`**：
   - 触发：`pull_request`（`branches: [master]`，`types: [opened, synchronize, reopened, ready_for_review]`，**严禁配置 `paths:` 过滤**，确保分支保护必过检查永远不会卡在 Expected）+ `workflow_dispatch`（`pr_number`、`source_sha`、`base_sha`、`request_id`，与 `localized-docs-validate.yml` 对齐）；
   - `permissions: { contents: read }`；独立并发组 `cloud-docs-validate-${{ github.event.pull_request.number || inputs.pr_number }}-${{ github.event_name }}`；稳定 job 名 `cloud-docs-validate`；
   - 快速 `detect-changes.cjs`：仅当 `cloud-docs/guides/**` 或 `config/guides/en/**` 有变更时安装依赖并运行 `pnpm docs-tooling cloud-docs pr-check --base <base> --head <head> --root cloud-docs/guides --preview-out "$RUNNER_TEMP/cloud-docs-preview"`，否则零安装直接成功退出；
   - `cloud-docs pr-check` 串联执行：
     1. 零图片入库硬门禁（变更树零图片二进制 + `source.md` 零本地图片路径 → `CLOUD_LOCAL_IMAGE_FORBIDDEN`；全部图片 URL 命中白名单域名 → `CLOUD_UNTRUSTED_IMAGE_URL`；PR 新增/修改图片 URL `HEAD` 检查返回 `200 OK` 且 `image/*` → `CLOUD_IMAGE_UNREACHABLE`；Fork 携带本地图片额外标明 `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED`）；
     2. `cloud-docs check`（Schema、壳子、双手册产品过滤、双路投影编译、`md2md`、产品名、站内互链/锚点、MDX 校验）；
     3. `publish[].path` 变更检测：若变更了已有页面的 `publish[].path`，在 `$GITHUB_STEP_SUMMARY` 输出醒目警告（提示核对 `ja-JP` 译文路径）；
     4. 输出只读双手册 × 双通道预览产物 artifact（`retention-days: 14`）。
5. **权限与策略守卫**：
   - `.github/CODEOWNERS` 追加 `/cloud-docs/guides/` 与 `/config/guides/`（先核验 `@zilliztech/techcomms` 具备仓内 Write 权限，否则试点期暂沿用 `@liyun95`，避免 GitHub 解析 `Unknown owner` 导致保护失效）；
   - `scripts/validate-workflow-policy.js` 同步更新：
     - 将 `cloud-docs-image-offload.yml` 显式加入 `TOP_LEVEL_DIRECT_PUSH_JOBS`；
     - 在 `containsForcePush` 仅对 `cloud-docs-image-offload.yml` 窄化放行带精确预期 SHA 的 `--force-with-lease="refs/heads/$PR_HEAD_BRANCH:$SOURCE_SHA"`（同时硬断言前置校验禁止推往 `master`/`dev` 且不允许裸 `--force`/`-f`）；
     - 新增对 `cloud-docs-image-offload-prepare.yml`（无 Secrets、只读权限、不跑 `pnpm install`）、`cloud-docs-image-offload.yml`（`workflow_run` 受信任 `master` 检出、独立并发、不持 `docs-production-dev`、仅同仓写回、staged-paths 自检、使用 `CLOUD_DOCS_IMAGE_BOT_TOKEN`）及 `cloud-docs-validate.yml`（无 `paths` 过滤、只读权限、不可变 SHA、稳定 job 名、不持 `docs-production-dev`）的策略校验与变异测试。

## 完成的定义

- [ ] Vitest 单测覆盖：
  - `image-offload.test.ts`：Markdown `![]()`（含 title/空格/特殊字符）、HTML `<img>` 精准替换，忽略代码块/行内代码；EN 走 S3、ZH 走 OSS；上传失败不写盘不删图；路径穿越/符号链接拦截；PR 评论预览与 `git pull --rebase` 文案生成；
  - `pr-check.test.ts`：拦截 `CLOUD_LOCAL_IMAGE_FORBIDDEN`、`CLOUD_UNTRUSTED_IMAGE_URL`、`CLOUD_IMAGE_UNREACHABLE`、`CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED`；验证 `publish[].path` 变更告警；验证纯文字合法 PR 全绿并产出双通道预览；
  - `detect-changes.test.ts`：纯文字修改 `has_local_images=false`、新增本地图 `has_local_images=true`、修改 `config/guides/en/Variables.json` 触发 `cloud-docs-validate`。
- [ ] `scripts/validate-workflow-policy.test.js` 变异测试全绿（破坏任一权限/锁/无 `paths` 过滤/原子推送断言均被拦住）。
- [ ] 运行并全绿：
  - `pnpm exec vitest run packages/docs-tooling/src/cloud-docs --pool=forks --isolate --maxWorkers=1`
  - `pnpm test:for-change -- --base origin/master --head HEAD`（0 未映射路径，跑完返回全部命令）
  - `pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck`、`git diff --check`。

## 不做

- 不在本 PR 中自动修改线上 GitHub Branch Protection 配置（合并后由仓库管理员登记 `cloud-docs-validate` 必过检查，并在 PR 说明里给出操作清单）。
- 不修改 `localized-docs-validate.yml`（中文零图片门禁接入归属 `CD-WP4`）。
- 不改动 Fetch 或 `lark/` 路由（归属 `CD-WP3`）。

## 已知的坑

- **必过检查工作流严禁加 `on.pull_request.paths`**：`scripts/validate-workflow-policy.js` 与 GitHub Branch Protection 均要求必过检查对所有 `master` PR 汇报状态；必须用 `detect-changes.cjs` 在 job 内秒级短路跳过。
- **严禁在 `pull_request` job 内混放 PR 代码与图床 Secrets**：切勿把 `offload-images` 塞回 `pull_request` 事件的同一个 job，否则任何同仓 PR 改 `package.json`（`postinstall`）即可在合并前窃取 AWS/OSS Secrets；必须坚持「无 Secrets 收集阶段 → `workflow_run` 受信任 `master` 执行阶段」两阶段隔离。
- **严禁用 `github.token` + `workflow_dispatch` 充当 Bot Token 回退**：`site-validation.yml` 的 `Site validation gate` 不认 `workflow_dispatch` 且不同 `event_name` 并发组无法取消旧失败运行；必须要求配置 `CLOUD_DOCS_IMAGE_BOT_TOKEN` 原生触发 `pull_request: synchronize`。
- **防止无限循环触发与多 commit squash 提示**：Bot 重写后 PR 中已 0 本地图片，新触发的 `cloud-docs-image-offload-prepare.yml` 在 0 秒内判定 `has_local_images=false` 并退出不产出 artifact；同时在 PR 评论醒目提醒多 commit 已被整理为单 commit。
- **空 `assets/` 目录清理**：`git rm` 删光 `assets/` 下的图片后，Git 自动移除空目录，但在本地工作区清理阶段须同步检查并移除空目录残留，避免影响 `pr-check` 扫描。

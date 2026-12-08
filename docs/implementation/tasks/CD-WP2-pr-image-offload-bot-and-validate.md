# CD-WP2 PR 图片自动上云剥离 Bot（方案 B2）、校验门禁与权限治理

**仓库**：[zdoc](https://github.com/zilliztech/zdoc)　**阶段**：Phase 2 · 波次 2（工作流、自动化与门禁 · 可与 CD-WP3/CD-WP5 并行）　**依赖**：[CD-WP1](./CD-WP1-cloud-docs-core-and-image-upload.md)　**状态**：待启动

## 目标

落地 Phase 2 的**零图片入库（方案 B2）完整作者体验与强制门禁**：提交 `.vscode/settings.json` 预置 VS Code / Cursor 原生 `Cmd+V` 贴图至临时 `assets/` 目录；新增 `.github/workflows/cloud-docs-image-offload.yml` PR Bot（仅当 PR 携带本地图片时触发：按 EN/ZH 分流上传至 S3/OSS、原地改写 `source.md` 为不可变 HTTPS URL、删图、`--force-with-lease` 单 commit 重写分支、自动评论图片预览与 `git pull --rebase` 提示，并触发必过校验）；新增 `.github/workflows/cloud-docs-validate.yml` 必过 PR 检查工作流（无 `paths` 过滤、含零图片入库硬门禁、双通道预览与 `publish[].path` 变更强提示）；更新 `.github/CODEOWNERS` 与 `scripts/validate-workflow-policy.js` 策略守卫。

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
| `.github/workflows/cloud-docs-image-offload.yml`（新增） | |
| `.github/workflows/cloud-docs-validate.yml`（新增） | |
| `.github/CODEOWNERS`（补充 `/cloud-docs/guides/` 与 `/config/guides/` 团队归属） | |
| `scripts/validate-workflow-policy.{js,test.js}`、`scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md` | |

## 接口与行为约定

1. **VS Code / Cursor 零摩擦贴图配置（`.vscode/settings.json`）**：
   - 预置原生配置（无需安装任何第三方插件）：
     ```json
     {
       "markdown.copyFiles.destination": {
         "cloud-docs/guides/pages/**": "assets/${fileName}",
         "localized-docs/zh-CN/guides/pages/**": "assets/${fileName}"
       }
     }
     ```
   - 确认临时 `assets/` **不在** `.gitignore` 中，作者本地可直接预览并 `git add` + 提同仓分支 PR。
2. **本地图片上云改写核心与 CLI（`core/image-offload.ts`、`commands/offload-images.ts`）**：
   - `pnpm docs-tooling cloud-docs offload-images --base <sha> --head <sha> [--site-map auto] [--dry-run] [--summary-out <file>]`
   - 作用域路由：
     - `cloud-docs/guides/**` 下 `source.md` 引用的本地图片 → 经 `CD-WP1` `image upload --site en` 上传至 AWS S3 (`IMAGE_BED_URL/shared/<sha256>.<ext>`)；
     - `localized-docs/zh-CN/guides/**` 下 `source.md` 引用的本地图片 → 经 `CD-WP1` `image upload --site zh-CN` 上传至阿里云 OSS (`ZH_CN_IMAGE_BED_URL/shared/<sha256>.<ext>`)；
   - 安全与原子性：
     - 拒绝符号链接与仓库边界外路径穿越；
     - 精准替换 Markdown `![]()`（保留 alt text 与可选 title）与 HTML `<img src="...">`（忽略代码块与行内反引号）；
     - 全部图片上传并 SHA-256 回读成功后，才原地改写 `source.md` 并删除对应本地图片文件（以及变成空的 `assets/` 目录）；**任一图片上传失败（`PUBLISH_IMAGE_UPLOAD_FAILED`）立即中止，不提交、不改写分支**；
     - 产出 PR 评论摘要 Markdown（包含本次每张图片的原文件名、目标图床 URL、Markdown 图片缩略预览，以及复制即用的本地同步命令 `git fetch origin && git rebase origin/<branch>`）。
3. **PR Bot 工作流（`.github/workflows/cloud-docs-image-offload.yml`）**：
   - 触发：`pull_request`（`branches: [master]`，`types: [opened, synchronize, reopened]`）；**绝不持有 `docs-production-dev` 锁**，使用独立并发组 `cloud-docs-image-offload-${{ github.event.pull_request.number }}`（`cancel-in-progress: false` 避免并发重写打架）；
   - **快速前置判断（零无谓安装）**：检出不可变 `github.event.pull_request.head.sha` 后，先用无依赖 Node 脚本检查 `merge-base..HEAD` 在 `cloud-docs/guides/**` 与 `localized-docs/zh-CN/guides/**` 下是否新增/修改了本地图片文件或存在本地图片引用：
     - **纯文字修改 / 无本地图片** → 直接退出 0，打印跳过摘要，**不安装依赖、不触发上传、永不改写提交历史**；
   - **Fork PR 明确拦截**：当 `github.event.pull_request.head.repo.full_name != github.repository` 且检测到本地图片时，输出清晰错误 `CLOUD_FORK_IMAGE_OFFLOAD_UNSUPPORTED` 并快速失败（指引作者改用同仓分支或预贴图床 URL）；
   - **上传、单 commit 剥离与原子 `--force-with-lease` 写回**：
     - 注入英文 S3（`vars.IMAGE_BED_URL`/`vars.AWS_BUCKET`/`vars.AWS_REGION`/`secrets.AWS_ACCESS_KEY_ID`/`secrets.AWS_SECRET_ACCESS_KEY`）与中文 OSS（`vars.ZH_CN_IMAGE_BED_URL`/`vars.OSS_REGION`/`vars.OSS_BUCKET`/`vars.OSS_ENDPOINT`/`secrets.OSS_ACCESS_KEY_ID`/`secrets.OSS_ACCESS_KEY_SECRET`）；
     - 执行 `pnpm docs-tooling cloud-docs offload-images` 后，确保变更仅涉及预期 `source.md` 改写与本地图片删除（复刻 `shared-docs-lock.yml` 的 staged-paths 白名单自检）；
     - 以 `comparison_base=$(git merge-base "$BASE_SHA" "$SOURCE_SHA")` 为父提交（`git reset --soft "$comparison_base"` + `git commit`），把本 PR 整理为 **1 个零二进制图片的干净 commit**（保留清晰 commit message，附原 PR 标题与已上云图片数）；
     - 使用原子 CAS 推送 `git push --force-with-lease="refs/heads/$PR_HEAD_BRANCH:$SOURCE_SHA"`（使用专用 Bot Token `secrets.CLOUD_DOCS_IMAGE_BOT_TOKEN || github.token`）；若作者恰好在此期间推了新提交，`--force-with-lease` 自动拒绝，绝不覆盖作者新代码；
     - **必过检查重触发保证**：
       - 若配置了专用 Bot App / PAT Token（`secrets.CLOUD_DOCS_IMAGE_BOT_TOKEN`），推送原生触发 `pull_request: synchronize`，自动重跑所有必过检查；
       - 若回退使用 `github.token`，仿照 `shared-docs-lock.yml` 显式调用 `gh workflow run cloud-docs-validate.yml`（及命中中文改动时 `localized-docs-validate.yml`）传入精确 `source_sha`/`base_sha`/`pr_number`/`request_id`；
     - 使用 `gh pr comment` 自动贴出图片预览清单与 `git pull --rebase` 同步提示。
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
   - `.github/CODEOWNERS` 追加 `/cloud-docs/guides/ @zilliztech/techcomms` 与 `/config/guides/ @zilliztech/techcomms`（保留既有条目不动）；
   - `scripts/validate-workflow-policy.js` 新增对 `cloud-docs-validate.yml`（无 `paths` 过滤、只读权限、不可变 SHA、稳定 job 名、不持 `docs-production-dev`）与 `cloud-docs-image-offload.yml`（独立并发、不持 `docs-production-dev`、仅同仓写回、`--force-with-lease` 原子校验、仅修改允许路径）的策略校验与变异测试。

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
- **GitHub `GITHUB_TOKEN` 推送不触发 `pull_request` 事件**：必须设计好双保险——优先使用 `secrets.CLOUD_DOCS_IMAGE_BOT_TOKEN`（GitHub App / Bot PAT，原生触发 `synchronize`），无该 secret 时自动通过 `gh workflow run ... -f source_sha=...` 精确回触发 `cloud-docs-validate.yml` / `localized-docs-validate.yml`（与 `shared-docs-lock.yml` 一致）。
- **防止无限循环触发**：Bot 重写后 PR 中已 0 本地图片，新触发的 `cloud-docs-image-offload.yml` 在 `detect-changes` 阶段立即判定 `has_local_images=false` 并 0 秒退出，且工作流同样可额外守卫 `github.actor != 'github-actions[bot]'`（但不妨碍作者在 Bot 跑完后继续补图再触发）。
- **空 `assets/` 目录清理**：`git rm` 删光 `assets/` 下的图片后，Git 自动移除空目录，但在本地工作区清理阶段须同步检查并移除空目录残留，避免影响 `pr-check` 扫描。

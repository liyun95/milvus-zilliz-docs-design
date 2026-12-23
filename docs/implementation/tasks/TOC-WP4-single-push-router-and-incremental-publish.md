# TOC-WP4 · Git Guides 自动发布与验证

**2026-12-21**　[WP4a 离线内核 #2343](https://github.com/zilliztech/zdoc/pull/2343) 和 [WP4b 自动发布 #2440](https://github.com/zilliztech/zdoc/pull/2440) 已合入。中英文 Guides 已有写入 `dev` 的发布收据。旧系统清理归 [WP5](./TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)，仍待验收。

[Phase 3 实施计划](../git-toc-and-feishu-retirement.md) · [设计 13](../../design/13-git-toc-and-pure-git-fetch.md) · [zdoc 操作手册](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback)

## 12 月 22 日复核

[#2614](https://github.com/zilliztech/zdoc/pull/2614) 缩小了只改发布 CLI 的重建范围。[#2629](https://github.com/zilliztech/zdoc/pull/2629) 接入按证据复用 Shared 页面和队列内的提前退出。[同步 PR #2630](https://github.com/zilliztech/zdoc/pull/2630) 合入后，[运行 51078112630](https://github.com/zilliztech/zdoc/actions/runs/51078112630) 写入了[两站发布结果](https://github.com/zilliztech/zdoc/blob/4b4243bd32763875a7860cdad3716cb74b4217e2/generated/guides-publish-state.json)。从 master 合并至该任务结束为 41 分 56 秒。这次变更包含构建工具，首次按新收据全量生成，不能用于判断日常文档更新的 10 分钟目标。

- **重复任务。** [工作流](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/.github/workflows/sync-master-tooling-to-dev.yml#L112-L121)仍与其他写入者共用队列。在锁内重新选定 master，确认已同步、dev 未移动且水位匹配后，才跳过依赖安装、发布和归档。历史高峰的 20 个重复任务在隔离回放中均可提前退出。12 月 23 日（北京时间）的[定时同步](https://github.com/zilliztech/zdoc/actions/runs/51134489188)执行了提前退出，未生成归档。总计 20 分 07 秒，其中从任务创建到首个作业开始为 19 分 53 秒，作业运行 13 秒，结束上报 1 秒。观察到等待状态，作业在[定时 Fetch](https://github.com/zilliztech/zdoc/actions/runs/51132797530)结束 8 秒后开始。开始前的耗时含调度开销，不能全部算作持锁时间。提前退出节省作业执行时间，仍须排队。
- **第二次观察。** 同日 08:34（北京时间）的[定时同步](https://github.com/zilliztech/zdoc/actions/runs/51209540020)使用同一份 master 和相同的工作流。两次的步骤状态逐一相同，作业均执行 13 秒。这次启动前等待 6 秒，作业完成到任务结束不足 1 秒，总计 19 秒。两次总耗时差 19 分 48 秒，其中 19 分 47 秒来自启动前等待。两次均未发布 Guides，不能用这组数字估计有内容变更时的增量构建收益。
- **复用。** 已观察到中文按页复用。仍须用符合条件的英文发布验证 Shared 复用、回退与产物等价，分开记录生成和验证时间。
- **修复前的凭证选择。** [Shared 自动查找](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/packages/docs-tooling/src/shared-docs/adapters/updates/git-publisher.js#L9)的最近 20 次查询可能被无写入任务占满。复核 45 个历史窗口，36 个含在途任务，9 个能选出候选，工具改动前后结果一致。峰值窗口中 20 次无写入任务将[较近的同步发布](https://github.com/zilliztech/zdoc/actions/runs/50948492321)挤至第 21 位，查找工具选出[更早的 Fetch](https://github.com/zilliztech/zdoc/actions/runs/50273260237)。这只反映候选选择。Shared 的核验仍需认证对应发布和部署记录。英文 Feature 显式传入运行编号，不采用该查找机制。缺少可认证的发布时暂停，不能把无写入成功当作新凭证。

## 12 月 23 日复核

### 混合发布的实际复用

12 月 23 日的 [#2632](https://github.com/zilliztech/zdoc/pull/2632) 涉及正文、翻译和配置。[发布状态](https://github.com/zilliztech/zdoc/blob/d49e82cec5b20a083670754a06c37f01121eab1d/generated/guides-publish-state.json)显示中文重建 24 页，复用 343 页。英文全量重建 295 个 Cloud 和 134 个 Shared 页面。下表取工作流创建到结束的时间。分项计时来自作业步骤及 `guides-timing`，其中生成与校验均已含在 Guides 步骤内。

| 指标 | [上一轮 51078112630](https://github.com/zilliztech/zdoc/actions/runs/51078112630) | [本轮 51219780045](https://github.com/zilliztech/zdoc/actions/runs/51219780045) |
| --- | ---: | ---: |
| 工作流总用时 | 41 分 53 秒 | 38 分 18 秒 |
| 同步候选站点验证 | 9 分 11 秒 | 9 分 09 秒 |
| Guides 步骤 | 30 分 20 秒 | 27 分 01 秒 |
| 中文准备与生成 | 414.5 秒 | 231.8 秒 |
| 中文站验证构建 | 237.0 秒 | 248.4 秒 |

工作流缩短 215 秒，其中 Guides 缩短 199 秒。中文准备与生成缩短约 183 秒，中文站验证构建增加约 11 秒。两次发布的内容和运行环境不同，无法把全部差值归因于缓存。两站断链和锚点报告逐条一致。两轮均不含 Jenkins 部署时间。

### 同步成功后，如何确认 Guides 也已处理

12 月 23 日，[第一次同步](https://github.com/zilliztech/zdoc/actions/runs/51223275860)已经把 [#2636](https://github.com/zilliztech/zdoc/pull/2636) 合到 `dev`，随后在 [Guides 专项测试](https://github.com/zilliztech/zdoc/blob/9f4bb30308cc3cb8d8533c23c8308a7b66df449f/.github/workflows/sync-master-tooling-to-dev.yml#L326-L343)中断。[第二次同步](https://github.com/zilliztech/zdoc/actions/runs/51224180915)也停在同一步。两次都只通过 21/22 项，均未进入 Guides 发布。检查 `master` 是否已进入 `dev` 只能说明工具已同步。

[同步控制器](https://github.com/zilliztech/zdoc/blob/9f4bb30308cc3cb8d8533c23c8308a7b66df449f/scripts/docs-workflow/master-tooling-sync.js#L11-L13)加载了新模块 `sync-derived-paths.js`，测试创建的独立目录缺少该文件。[#2637](https://github.com/zilliztech/zdoc/pull/2637)补齐副本，[#2638](https://github.com/zilliztech/zdoc/pull/2638)随后扩展了[测试选择规则](https://github.com/zilliztech/zdoc/blob/9f4bb30308cc3cb8d8533c23c8308a7b66df449f/scripts/docs-workflow/test-matrix.json#L1239-L1249)。两次合并后清单里只保留一份模块。

[修复后的自动同步](https://github.com/zilliztech/zdoc/actions/runs/51229303314)在取得队列后选择 `9f4bb30308`，一次覆盖 #2637 和 #2638。[候选站点检查](https://github.com/zilliztech/zdoc/actions/runs/51233205014)通过后，[#2639](https://github.com/zilliztech/zdoc/pull/2639) 自动合入 `dev`。合并结果与通过检查的候选树一致。两条测试相关路径各增加一行，10 份自动生成的派生清单只更新了时间和工具提交号。

从 #2637 合并到 #2639 合并用了 32 分 27 秒。首个同步作业启动前等待 23 分 37 秒，候选站点验证步骤用了 7 分 33 秒。合入后的专项测试 22 项全部通过。随后[另一次同步](https://github.com/zilliztech/zdoc/actions/runs/51229773185)确认工具已同步，没有再开 PR。该作业执行 37 秒，同样通过 22 项测试。

两次 Guides 步骤都成功，计时日志仅有读取基线和规划。基于[原发布状态](https://github.com/zilliztech/zdoc/blob/8c83d80adff12bb9b947745a88a8b21125365f0b/generated/guides-publish-state.json)与实际的 29 个变更路径，本地复核得到 `tooling-only`。两次均无新 Guides 发布收据，不能据此申请英文 UAT。此例包含两次工具变更，不计入日常稿件发布的耗时样本。

[修复与反例](../phase-3-4-acceptance-2026-12-23.md#两处校验修复)已覆盖缺少模块的副本和第 21 条发布记录。[#2654](https://github.com/zilliztech/zdoc/pull/2654) 在合入前执行相同的专项测试。[#2655](https://github.com/zilliztech/zdoc/pull/2655) 为 Shared 增加有上限的查找。两者均保留来源核对和发布阶段的检查。

## 两次可复核的发布

| 证据 | 合批与混合改动 | 仅 Guides 改动 |
| --- | --- | --- |
| 工作流 | [50777550441](https://github.com/zilliztech/zdoc/actions/runs/50777550441) | [50793281695](https://github.com/zilliztech/zdoc/actions/runs/50793281695) |
| 触发提交 → 锁内选定的 master | `2a668c8a5f97` → `f79dc4991936` | `ab5830d7ba56` → `ab5830d7ba56` |
| 同步后的 dev 基线 | [09fda6d2a4e3](https://github.com/zilliztech/zdoc/pull/2572) | `5cdc8bfc93f0` |
| 英文提交 | `38a57a958769` | `f5c8b579a0d9` |
| 中文提交与最终状态 | [9158180bfc18](https://github.com/zilliztech/zdoc/blob/9158180bfc18c804b96ad098f8c4b64a69c61fc6/generated/guides-publish-state.json) | [50123a692c2d](https://github.com/zilliztech/zdoc/blob/50123a692c2d6b39adebec35e475ad08fc1fe4a5/generated/guides-publish-state.json) |

两份 `publication.json` 均记录 `mode: git`、`toc_source: git` 和 `status: published`。第一轮在等待期间纳入了下一次合并。第二轮的发布状态记录英文全量、中文增量。`guides-only` 说明发布规划器观察到的变更类型，不能据此跳过同步验证。收据只能证明对应提交写入了 `dev`。翻译完成、Jenkins UAT 和生产部署需要各自的证据。

## 当前执行契约

下文以 [zdoc 4c86a012d8](https://github.com/zilliztech/zdoc/tree/4c86a012d8e43c60afbfc103d1d280ccdd55ec13) 为代码基线。执行时先查当前受审版本和操作手册。

### 选择目录和发布方

`GUIDES_TOC_SOURCE` 选择导航来源。`GUIDES_PUBLISH_MODE` 独立决定谁能写 Guides。自动构建模式 `shadow` 和 `git` 都要求 Git TOC。非法模式应停止。

| 发布模式 | [Fetch](https://github.com/zilliztech/zdoc/blob/4c86a012d8/.github/workflows/fetch-docs.yml) | [同步工作流](https://github.com/zilliztech/zdoc/blob/4c86a012d8/.github/workflows/sync-master-tooling-to-dev.yml)的 push 或定时运行 |
| --- | --- | --- |
| 未设置或 `fetch` | 处理 Guides 和 Reference | 只做经验证的同步 |
| `shadow` | 保留 Guides 发布权 | 同步后验证 Git 候选，不发布 Guides、不上传图片。工具同步 PR 仍可能真实合入 |
| `git` | 向 dev 发布 `all` 时仅选 Reference。显式、混合或点选 Guides 写入 dev 均拒绝 | 同步后验证并发布 Guides |

手动派发 `tooling_sha` 只同步指定版本，可能写入 dev。需要完全隔离时使用本地裸仓。历史 Fetch 诊断同时指定 `publish=false` 和 `media_upload_mode=skip`。WP2 的目录影子比对与这里的发布影子模式分别验证目录迁移和发布结果。

### 从触发到收据

1. **选版本。** 单一 `sync` 作业与 Fetch、发布型 Translation 共用 `docs-production-dev` 队列，`queue: max`。push 或定时自动发布取得队列后解析 master，验证触发提交属于目标历史。控制器变化需要新运行。不要重跑旧的写任务。
2. **先同步。** 需要同步时组成候选、刷新派生产物、验证精确提交并通过 PR 合入 dev。[控制器](https://github.com/zilliztech/zdoc/blob/4c86a012d8/scripts/docs-workflow/master-tooling-sync-guides.js)检查合并父提交为原 dev 和候选，且选定的 master 已进入 dev。无需同步时核对 dev 未变化。
3. **再规划。** [发布器](https://github.com/zilliztech/zdoc/blob/4c86a012d8/scripts/docs-workflow/pure-git-guides-publish.js)的 `productionDiffBase` 读取 dev 的 `generated/guides-publish-state.json`，使用 `schema_version: 1` 和全局 `last_published_master_sha`。校验 master 与 dev 两条历史和状态元数据。缺文件触发首次双站重建，损坏或分叉则停止。禁止手改水位或用 `merge-base` 推断发布成功。
4. **校验实际候选。** 从 dev 恢复产物，按[影响范围](https://github.com/zilliztech/zdoc/blob/4c86a012d8/packages/docs-tooling/src/toc/core/incremental-plan.ts)处理正文、目录和本地化清单。声明变化触发双站全量。对受影响站点校验清单、侧栏及构建，英文含日文、revision inventory 和真实快照回放。另查链接报告。
5. **确认写入。** 英文与中文产物分别提交，一次快进推送。核对 `guides-git-publication-<run_id>-<run_attempt>` 的来源、摘要、`head_sha`、`master_sha`、`dev_baseline_sha`、`result_sha` 和站点提交的祖先关系。英文证据要求 `en_commit_sha` 非空。跳过、无变更、影子结果或仅更新水位均不能证明英文交付。

### 失败处理与回退

| 观察到的结果 | 操作 |
| --- | --- |
| 同步已合入，发布前验证失败 | 保留同步结果。核对 dev、上次发布水位和失败阶段。通过受审 PR 修复，下一次 push 或定时运行从已发布版本重新计算 |
| `REMOTE_STATE_UNKNOWN` | 停止继续写入。人工核对候选、远端 dev 历史和收据后再恢复。禁止强推、重置或盲目重试。不能假设其他排队运行会被自动阻断 |
| 推送成功但收据缺失 | 先核对已落地的提交，在取得可验证的证据前停止提升。不要重复发布来补凭证 |
| 需要退回 Fetch | 由发布负责人确认无旧写任务在途并排空队列，恢复 `GUIDES_PUBLISH_MODE=fetch`，保持 `GUIDES_TOC_SOURCE=git`。核对下一次正常 Fetch 的实际提交及两站 UAT。恢复自动发布前对账回退期变更并重做 shadow 比较 |

## 旧方案复审与待验收项

[12 月 17 日提案全文](https://github.com/liyun95/milvus-zilliz-docs-design/blob/fd1c987d11d43f368a6f2b00b32c1a26575ffd7a/docs/implementation/tasks/TOC-WP4-single-push-router-and-incremental-publish.md)保留了最初的实验、接口草案和验收案例。`PURE_GIT_AUTO_PUBLISH`、手动 `dry_run` 输入、三作业 DAG、`planDualHorizonRoute`、按站点 Schema v2 和跨运行自动熔断都不属于本次核验的生产接口。

| 原提案编号 | 已采用的做法 | 尚需验证或单独设计 |
| --- | --- | --- |
| P0-1、2，P1-1 | 先验证同步，再按 v1 发布状态计算差异。Git 模式限制 Fetch 的 Guides 写入 | 隔离回放缺失、损坏、历史分叉、回退期修改后又还原的情形。评估逐站摘要对账的收益 |
| P0-3、4、5，P1-3、4、6 | 从 dev 恢复基线，按发布证据决定是否准备上游。中文使用 OSS 校验与代码规则回填。生产图床来源显式校验 | 比较真实保留产物的源快照、组装结果和发布摘要。覆盖已删除文件、图片缺失、上游不可用、缺历史对象及工作区依赖不全 |
| P0-6、8，P1-7、8、9、10，P2-1 | 同步候选与发布候选分别校验。生产验证命令由控制器固定。详细报告通过 artifact 交付 | 回放跨站导航、结构性增删、退役中间态、清单漂移与构建失败。验收退出码、最小权限和输出大小。暂不假定自动合批能保留每个中间状态 |
| P0-7，P1-2、5、12 | 单作业串行、精确同步合并核验和队列内合批 | 按设计 13 §5.1 逐 PR 验收合入 master 到写入 dev 的 10 分钟目标，分列排队和执行耗时。工作流变化必须覆盖策略、权限和并发测试 |
| P1-11、13，P2-2 | 英文使用独立线性检查点。远端未知时本轮停止 | 用长历史、纯删除、收据上传失败、后续排队任务和恢复演练验证翻译容量、对账与停写边界。不得仅凭发布收据认定翻译完成 |

### 下一轮工程的验收顺序

勾选只记录[本轮两处修复](../phase-3-4-acceptance-2026-12-23.md#第三阶段)的工程核验。[耗时记录](../phase-3-4-acceptance-2026-12-23.md#合入后多久写入-dev)分开计算了站点验证与最后写入。后续优化须在各自候选上重跑。

[双功能隔离对照](../feature-rollout-rehearsal-2026-12-23.md)已覆盖相同输入下的三轮产物比较。后续在不写入生产的 CI 作业中分别取英文段落转正、整页导航变化、仅译文变化三个样本。每个样本记录规划原因、缓存来源和拒绝原因，逐项核对内容、目录、收据归属及两站校验。仍按原规则验证生产候选。任何证据缺失或不匹配都不能用作放行依据。

- [x] 先记录输入版本、队列耗时、站点范围和上次已发布水位。对实际改动运行 `pnpm test:for-change -- --base origin/master --head HEAD`，执行选中命令的并集。
- [x] 在隔离环境运行 `pnpm test:replay:git-toc`、`pnpm test:replay:pure-git-publish` 和工作流策略测试。覆盖 Fetch、翻译或恢复时扩展至对应完整回放。真实保留产物先预检，使用独立裸仓，保留证据目录。
- [ ] 发布负责人分别记录发布、回退、站点验收和翻译结果。先完成 [WP5](./TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md) 的依赖审计，再决定哪些旧路径可以移除。[Feature 试点](../feature-release-pilot.md)仅通过英文 UAT，未发生产。Shared Promote 仍独立验收。

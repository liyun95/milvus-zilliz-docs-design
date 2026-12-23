# TOC-WP5 · Guides 历史依赖与飞书凭证清理

**待验收。** 依赖 [WP4](./TOC-WP4-single-push-router-and-incremental-publish.md) 的稳定运行、可恢复性和消费方迁移。原计划保留 1–2 周观察窗。时间届满后仍需逐项确认退出条件。此任务不阻塞已经开始的 [Phase 4 英文试点](../feature-release-pilot.md)。

[设计 13](../../design/13-git-toc-and-pure-git-fetch.md) · [实施计划](../git-toc-and-feishu-retirement.md) · [发布与回退手册](https://github.com/zilliztech/zdoc/blob/master/README.md#git-guides-publication-and-rollback)

## 12 月 23 日核查结果

[隔离验收](../feature-rollout-rehearsal-2026-12-23.md)在 master `34f171baac` 和 dev `4b4243bd32` 复核了既有依赖。空环境构建和三个离线回放套件通过。上游 Geometry 链接、Fetch 回退调用、历史权限归档与恢复核对尚未完成。下面各项按整体退出条件记录，不凭一次构建勾选清理完成。

[跟进结果](../phase-3-4-acceptance-2026-12-23.md#飞书依赖何时能退役)补查了日文手册。Milvus 已有[上游修复 PR](https://github.com/milvus-io/milvus-docs/pull/3953)。隔离构建已核对三种语言的 Guides 目录和全部待发整页。退役只覆盖隔离样本。待上游合入并更新 Shared 锁定版本，再核对英文两本手册、日文派生结果与既有中文。

- **历史链接。** 134 条 Shared Guides 记录中，131 条能对应 262 个历史别名，另 3 条为 Git 独有。2,048 个提交的有界检查仅能覆盖 38 条，另外 93 条在更深的历史中可达。隔离裸仓验证恢复 19 个快照对象，其中 17 个历史快照，全部别名可复原，损坏归档被拒绝。尚未验证旧系统实际权限恢复。清理前要保留可查找的归档，不能只看最近一段历史。
- **回退。** 在隔离环境按 `git → fetch → shadow → git` 检查写入路径，保留 Git TOC 和 14 个 Reference 单元。影子运行不产生发布凭证，旧基线、未知状态和不合规重跑均被阻止。未切换线上开关。
- **日文 Guides。** [调度](https://github.com/zilliztech/zdoc/actions/runs/51058819236)记录 7 个待处理文件，[翻译任务](https://github.com/zilliztech/zdoc/actions/runs/51060106846)与[发布任务](https://github.com/zilliztech/zdoc/actions/runs/51062148926)分别认证。核对了 5 个进度版本、唯一队列单元、7 个日文文件及缓存、对账提交和后续祖先关系。[下一轮调度](https://github.com/zilliztech/zdoc/actions/runs/51070558522)显示该来源待处理文件为 0。这条链路跟随 Git Guides 更新，与同日的 Reference 抓取分开。
- **跨手册快照。** 对 16 个历史提交的 8 类记录逐一复核，128 次校验中 80 次通过。另 48 次在加固前后都因历史数据问题被拒绝，涉及 Java、Python 缺失 `source_file` 和 Node 重复标识。候选修复新增拒绝手册不匹配的 Shared 记录。保留历史失败样本，禁止据此放宽恢复校验。
- **Reference 待审清单。** [第一次 Fetch](https://github.com/zilliztech/zdoc/actions/runs/51030630459) 和[第二次 Fetch](https://github.com/zilliztech/zdoc/actions/runs/51132797530) 各有 14 个发布单元。按[原工作流](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/.github/workflows/fetch-docs.yml#L685-L721)检出工具提交后，两次的 12 份计划和 3 份待审报告均与归档逐字节相同。每次的 1,348 个清理候选中，1,217 个只在工具提交里出现，目标提交中没有对应文件。
- **审批影响。** 仅将工作区切到同次发布的最终目标提交，其余输入和策略保持相同，每次清单均降到 131 个候选。原先 195 个待审项中，138 个在目标中不存在，57 个仍存在且审批结果随清单变化。复现历史证据时要同时固定工作区和目标提交。再从工具提交出发，用[翻译准备步骤](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/.github/workflows/_prepare-translation-batches.yml#L59-L96)中的脚本还原四个目标目录并逐一比对。两次共 24 份计划均与目标提交对照逐字节一致。这个实验只核对目标目录和计划生成。两批受影响的 57 项是同一组中文 Java v2 旧路径。去掉文件名的 `v2-` 前缀后，51 项有唯一的同名文件但 slug 不同，另 6 项未找到同名文件。由发布负责人评审清单来源、旧链接和审批阈值。本次未批准、应用或删除任何一项。

按[第二次 Fetch 的中文 Java 侧栏](https://github.com/zilliztech/zdoc/blob/5f37c7a54a817bd5ff0aa36594ed2b1ee7e35e14/generated/zh-CN/sidebars/java.sidebar.js)限定范围，6 项改名稿均能按一级标题找到唯一候选。其余 51 项按文件名和一级标题交叉核对。57 对中有 55 对的首个 Java 或未标语言的代码块相同。优先评审 `ConnectConfig` 和 `Highlighter`。前者的候选首块增加 `enableZstdCompression`，后者的旧稿没有匹配的代码块。仅 3 对提取出的全部代码块相同。保留逐项内容审核和审批，不能按标题、示例或跳转直接批准删除。

隔离中文站的 57 个新路径均有 HTML 且标题匹配。旧地址由 [Java 的 Nginx 规则](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/deploy/zh-CN/nginx.conf#L3201-L3210)处理。12 月 23 日 10:02 至 10:05（北京时间），对 57 个旧入口分别发出 HTTPS HEAD。全部返回 301，路径与预期一致，`Location` 均指向 HTTP。再对两个优先项用 GET 抽查，结果一致。独立通过 HTTPS 读取 57 个新地址，全部返回 200，标题和规范链接匹配。未跟随 HTTP 跳转。交由网关维护人复核协议和站内跳转。

### 恢复演练覆盖范围

1. 从[保留的 Fetch 归档](https://github.com/zilliztech/zdoc/actions/runs/51030630459)还原 10 个英文和 4 个中文检查点。按真实父提交顺序应用、暂存并校验归属，逐次比较整棵 Git 文件树，14 次一致。从原发布提交 `43d604f9f1` 独立运行对账，两个清单及最终文件树与 `2588b7ee50` 一致。精确恢复后，英文修订清单、本地化清单、两站 Reference 和两站侧栏共 6 项检查全部通过。
2. 从上面的日文批次还原候选，7 个日文文件和 1 份缓存与 `bde41acfa4` 一致。从该真实提交单独对账，仅更新本地化输入清单，整棵文件树与 `a5d876f92b` 一致。两个对账任务均仅写入各自的本地裸仓。
3. 另在独立的本机裸仓中回放完整事务。首轮因可用空间不足中止，Reference 再次尝试时触及内存上限。在确认本机目标分支未变、重新核验归档后，14 个检查点按原次序完成，包含 4 次中文站构建。每个检查点的文件树与历史一致。日文批次另行通过 7 项校验，本机发布与对账后两棵文件树均与历史一致。
4. 完整 Reference 事务的对账已提交到本机裸仓。首次比较最终文件树时发现差异。英文清单 1 处和中文清单 143 处 `sourceCommit` 指向本机生成的最后一个检查点，原清单指向历史检查点。两个末次检查点的文件树一致，对账后的文件树哈希不同。逐字段核实提交与父子关系，双向比较确认没有其他字节差异。对本机实际结果精确还原并重跑 6 项检查，全部通过。演练未操作线上分支或请求翻译，历史权限恢复与清理审批仍须单独完成。

## 先核查依赖

以下是 [zdoc 4c86a012d8](https://github.com/zilliztech/zdoc/tree/4c86a012d8e43c60afbfc103d1d280ccdd55ec13) 的检查范围。实施前重新核查受审版本、真实 dev 基线、工作流调用和恢复演练。

| 范围 | 风险 | 允许清理的条件 |
| --- | --- | --- |
| `_fetch-guides-sources.yml`、`_render-guides-table.yml` | [fetch-docs.yml](https://github.com/zilliztech/zdoc/blob/4c86a012d8/.github/workflows/fetch-docs.yml) 仍在两站调用。`fetch-guides-requested.yml` 与 `_fetch-guides-requested-sources.yml` 已不在这版工作流目录 | 先迁移全部调用方，验证 Git 正常发布、Fetch 回退和只读诊断，更新工作流策略与回放合同后再移除无引用文件 |
| 历史侧栏覆写、`sidebarLables.json`、`guides-layout.ts`、`transformReleaseNotes` 和 `insertToolsSidebarFragment` | 旧目录分支、导出器、回放、日文映射或其他手册可能仍使用 | 分项记录调用图与替代路径。比较两站 SaaS、BYOC、Tools、Release Notes、路由及日文标签 |
| `guides-uat-last-success.json`、`guides-zh-CN-uat-last-success.json`、`active.json` 和产物凭据 | 真实快照回放、Shared、Cloud 和中文发布校验仍需历史证据 | 替代读取路径须通过历史产物与恢复回放，保留旧记录可追溯性。不可按文件名批量删除 |
| `GUIDES_TOC_SOURCE=feishu` 与旧表格 | 旧目录回退和发布方回退是两项独立变更 | 归档只读权限记录、目录差异和恢复方案。证明保留 Git TOC 的 Fetch 回退路径可用后，再评审旧目录分支 |
| Reference 与共享基础设施 | SDK 仍可能使用 Lark Drive、快照和覆写目录 | 保留 `config/lark-docs.config.ts` 中仍在用的配置、共享依赖以及 `devOwnedPaths` 父目录。此卡不迁移 SDK 或修改 Shared 核心 |

## 验收顺序

1. **链接审计。** 在 `cloud-docs/`、`shared-docs/`、`localized-docs/`、`toc/` 与 dev 的 `content/{en,zh-CN}/{guides,byoc}` 中检查读者可见的链接和图片。列出未改写的内部飞书或 Lark 地址，逐条修复并重扫。公开帮助页和历史来源元数据单列。验收要求可发布内容中内部文档互链为零。
2. **凭证隔离。** 用空环境启动隔离验证，仅允许必要的工具链路径、临时目录和非敏感构建参数。使用干净的临时 HOME，不继承 `APP_ID`、`APP_SECRET`、`FEISHU_*`、`LARK_*` 或其他飞书凭证。预置锁定依赖和真实保留输入，阻断并记录对飞书 API 的请求。仅保存变量名和请求计数。验收同时要求凭证注入和 API 调用为零。
3. **所有权。** 对照 [master-tooling-sync.json](https://github.com/zilliztech/zdoc/blob/4c86a012d8/deploy/contracts/master-tooling-sync.json) 和测试矩阵区分工具、dev 发布状态和派生文件。工具和策略经 master PR 同步。dev 专属文件只能经受控发布或修复流程对账，派生文件在精确候选上重新生成。禁止在 master 直接删除 dev 专属快照或侧栏。
4. **隔离回放。** 预检归档，使用本地裸仓和固定提交，保留原始证据。确认 `test -e apps/docs/node_modules/jiti`，运行 `pnpm test:replay:git-toc`、`pnpm test:replay:cloud-pages`、`pnpm test:replay:pure-git-publish` 和 `pnpm test:replay:all`。另做真实保留产物回放，核对本地化输入清单、发布凭据和完整链接报告。禁止向真实 dev 写入或为补证启动付费翻译。
5. **发布决策。** 每项清理独立提审，附涉及的调用方、变更前后对照、失败恢复方法和负责人。变更前运行 `pnpm test:for-change -- <paths>`，交付前运行 `pnpm test:for-change -- --base origin/master --head HEAD` 并执行选中测试。任一依赖未迁离、证据缺失或远端状态未知时保留原路径。

## 完成条件

- [ ] 链接、工作流权限和零飞书凭证审计通过。策略测试覆盖所有仍能进入 Guides 的工作流及共享调用方，保留 Reference 所需权限。
- [ ] `pnpm check:localization-input-inventory`、`pnpm build:en`（含日文）和 `pnpm build:zh-CN` 在隔离基线通过。检查两站目录、直达链接、待发和退役路由以及已绑定功能的页面。
- [ ] 覆盖 SDK Reference、REST、CLI、Shared Promote、日文派发与中文增量翻译。运行 `pnpm test:rest-publication-contract`、`pnpm test:workflow-policy`、`pnpm test:workflow-matrix`、`pnpm test:typescript-runtime-boundary`、`pnpm typecheck` 和 `git diff --check`。
- [ ] 记录回放输入、结果、环境、归档权限与恢复验收。真实 UAT、翻译及生产证据分别核查，不将本地构建视为线上验收。

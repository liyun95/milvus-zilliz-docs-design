# Cloud 分批发布的实施与验收

**2026-12-28 · 待评审**　[需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](../design/14d-cloud-release-batches.md) · [单特性试点](feature-based-release.md) · [上游实施规划 #2892](https://github.com/zilliztech/zdoc/pull/2892)

首批目标是让多个作者共同完成一次 Cloud 指南和 REST 文档发布，逐项说明谁确认了什么、哪些内容仍在预览、哪些已在 `dev` 验证。以下用例尚未在新流程上执行。原有单特性试点的证据只覆盖各自的验证范围。

参见 [12 月 28 日工程设计评审](cloud-release-design-review-2026-12-28.md)，其中记录了共享开关和 REST 下载的试算结果，以及合入前范围检查和作者确认的验收建议。

## 现有证据能说明什么

核对基线为 [zdoc 7e2958c6e](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99)。[规划稿 b6711e53d](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md)只描述拟议工作流，不能用它证明脚本、命令或页面已经可用。

| 已有依据 | 可以复用的事实 | 仍需验证 |
| --- | --- | --- |
| [#2557](https://github.com/zilliztech/zdoc/pull/2557)、[#2562](https://github.com/zilliztech/zdoc/pull/2562) 和[试点记录](feature-release-pilot.md) | 同一特性可以控制两篇英文指南，正文仍受产品范围约束 | 共用开关的两篇只能一起提升。验证单独选择时能够指出联动，保持两篇原状 |
| [12 月 23 日隔离演练](feature-rollout-rehearsal-2026-12-23.md)和[验收边界](phase-3-4-acceptance-2026-12-23.md#第四阶段) | 已有转正、撤回与页面核对的样本 | 真实发布窗口、最新候选的预览和生产部署分别留证。隔离演练不能代替生产证据 |
| [单功能工具](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/runbook/feature-release.md#L1-L42) | 只读试点限定单个英文声明及每页一个新增块，负责人审核绑定最新提交 | 扩展到多来源时须重新核对权限和全部影响 |
| [评论执行器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/cloud-only-upstream-adjudicate.yml#L4-L26) | 现有流程监听新建评论，已有身份与来源检查 | 普通作者编辑机器人评论的权限、实际操作人、连续勾选及刷新冲突 |
| [REST 通道规则](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/CUSTOM_ATTRIBUTES.md#L425-L490)和 [camPolicy 样本](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/31-storage-integration-v2.json#L1754-L1769) | 既有操作、参数和属性可以带通道标记 | 必填关系、示例与各语言最终页面必须同时核对，不能只搜生成文件中的字段名 |

## 实施顺序与验证记录

按[原稿工作包](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L641-L658)衔接。P1 可以独立开展。P2 定稿前统一特性与单元规则。P3 开放写入前验证确认权限、变更冲突和临时页面。首次开放 REST 提升前还须验证下载文件按当前版过滤，其他手册仍按来源逐项接入。

| 顺序 | 要走通的场景 | 通过条件及需保存的证据 |
| --- | --- | --- |
| 1 · 只读盘点 | 扫描全部来源，区分未排期、未分组、无可见变化和无法计算 | 保存输入提交、逐项差异和未知原因。作者可以认领一部分，拒绝错误归组。认领前后两版内容相同 |
| 2 · 交互验证 | 两位普通作者分别操作个人评论。取消 1 项后确认 4 项，再明确暂缓剩余项 | 首次结果为 4 已确认、1 待确认。暂缓无需理由，之后不再催办。越权编辑、旧选择、事件重投和机器人刷新都不能误记决定 |
| 3a · 写作与多人确认 | 先按特性确认，再批量确认剩余内容。写作 PR 中补充两篇独立指南 | AI 汇总影响，作者也可手动填写。未合入时只提醒。作者明确确认且实际合入内容匹配后，已确认数从 4 增至 6，原提升 PR 仍为 4 篇 |
| 3b · 确认范围变化 | 分别润色措辞、把待发新参数的默认值从 100 改为 200、在确认后追加提交改变适用产品 | 润色沿用原确认。后两项只需相关作者重新确认，AI 建议和已过期的确认均不能放行。含义不明时请责任人核实 |
| 4a · 独立内容分批发布 | 使用下方 Studio 样本和 [REST 一致性用例](#rest-一致性验收)，验证独立页面、接口和字段 | 只有已确认且选中的目标改变当前版。预览版页面保持不变。保留未选项、依赖、各语言页面和下载文件的核验结果 |
| 4b · 共用开关保护 | 用指令尝试只选 #2562 的两篇指南中的一篇，同时选中一个无依赖且已确认的 REST 字段 | 清单列出两篇联动，试算不改特性声明或正文，不生成 `unit`。负责人排除两篇共用的单元后，字段可继续发布。两篇均确认并选中时再验证整体提升 |
| 5a · 直接合入 | 接续 3a，两篇新增指南依赖已满足，不影响原候选。另合入一次无关修改 | 仅提示有新增可发布内容，保留原预览和有效审批。无需处理新增项即可合入 4 篇。另 2 篇为“已确认、未发布”，可补发或随下一批发布 |
| 5b · 主动刷新 | 从 3a 的同一状态另行演练，负责人选择手动刷新 | 2 篇新增指南默认选中。保留两篇则本批 6 篇，取消一篇则 5 篇。再次刷新不选回已排除或暂缓项。清单自动更新不修改原 PR |
| 5c · 页面变化 | 打开一篇指南和一个 REST 页面的受限预览。连续合入两份影响本批页面的润色 PR | 原作者确认仍有效，旧预览过期且不可合入。负责人在原 PR 一次刷新，检查新页面后重新审批。保存新旧预览对应的范围及提交，验证旧链接失效 |
| 5d · 合入前变化 | 最终检查通过后，分别新增共用开关的页面、撤回已选项确认、使依赖失效。保持提升 PR 提交不变 | 每种情况都阻止旧候选合入。列出受影响内容，补齐确认和依赖或排除整个单元，刷新并重新审批。保存重新检查和实际拦截的证据 |
| 6 · 补发 | 对同一遗漏分别演练随版、单人独立补发和多人补发 | 单人只有 PR，多人使用补发 Issue。原批次不重复提升。关闭草稿释放占用，失败恢复关联原操作 |
| 7 · 正式试用 | 一次真实的 Cloud 发版，包含指南与 REST。合入后追踪到 `dev` | 保存确认回执、提升 PR、合入提交、产物收据、可见结果和遗留项。一次失败不能被计作完成。线上状态另行记录 |
| 8 · 版本清理 | 同一版本分两批，另有一项暂缓 | 确认正式上线并满足恢复条件后只开一份清理 PR。两版各自与清理前一致，暂缓项和历史仍可查 |

### Studio 和 REST 的演练预期

[Studio 目录](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/toc/en/guides/data-processing.yaml)与[接口片段](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json)可用于核对 8 个独立页面和 2 个 REST 操作。暂缓 4 个 Notebook 页面时，先检查其余页面的链接和实际产品依赖。如依赖已满足，预期本批 6 项，特性共 10 项。若 2 个接口尚待核实，进度为本批 4/6、特性 4/10。恢复通过后才是 6/6 和 6/10。

英文指南可以先发，独立中文指南未完成时须留下待办。每个 REST 绑定的适用语言共用一次发布决定，全部输出通过才计一次完成。

### REST 一致性验收

按 [14D 的 REST 发布规则](../design/14d-cloud-release-batches.md#rest-发布规则)验收。前两项使用真实样本，其余使用隔离测试数据。以下均为预期结果，[评审中的本地试算](cloud-release-design-review-2026-12-28.md#3-页面上仍待发的-rest-内容下载文件里是否也待发)只记录改造前的表现。

| 场景 | 通过条件 |
| --- | --- |
| 两个 Studio 接口只发布一个 | 提升前两个接口只在预览版页面可见。提升后当前版页面和下载文件只新增选中的接口，预览版页面仍显示两个 |
| 单独发布响应字段 [`camPolicy`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/31-storage-integration-v2.json#L1754-L1769) | 提升前当前版页面、响应示例和下载文件均不展示该字段。提升后字段在当前版可见，其他待发项不变。核对英文、中文和日文结果 |
| 新接口 10 个参数，暂缓其中 2 个 | 两项各有独立标记且所有依赖满足时，当前版页面及下载文件有 8 个参数，预览版页面仍有 10 个。再去掉独立标记或引入共享定义冲突，验证系统保留接口原状、指出原因，其他独立项仍能发布 |
| 已有接口新增请求参数和请求体字段 | 分别选择其中一项，检查参数表、请求体、必填列表、请求与响应示例和下载文件。无未选字段、失效引用或指向隐藏字段的必填规则。预览版页面仍有两项 |
| 研发示例经作者修改，再次从上游刷新 | 从当前版示例过滤待发的 `dictionaryId`，保留作者调整的集合名和字段名。预览版保留该参数。再模拟双方修改同一处或删去参数会改变示例含义，验证写作 PR 提示核实，作者分别维护的两版示例各自通过验证 |
| 同一参数的取值上限从 100 改为 200 | 若产品已支持 200，纠错后两版均显示 200。若新行为尚未上线，则保留 100 并列为待办，不提前更改当前版或引入双版本替换 |
| 某一语言页面或一个下载路径验证失败 | 对应绑定不得标为已在 `dev` 验证。列出失败位置和运行记录，修复并重新核验后再计入完成数 |

从当前版和预览版页面分别检查下载入口的版本说明，解析下载的 JSON。按[静态下载生成器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/build/generate-openapi-static-assets.mjs#L29-L56)核对两个站点的四个输出路径，含日文文件的两个路径。各语言的下载内容须与该语言当前版一致。留存候选提交、合入提交、对应的 `dev` 提交、页面对照、示例核验结果和下载文件摘要。只验证页面或只核对清单不能算完成。

## 哪些证据可以写入维护手册

[Writers’ Toolkit](https://liyun95.github.io/zilliz-writers-toolkit/workflows/feature-based-releases/)面向实际执行任务的作者。以下是工程交付后的更新位置。保留现有单特性和共享指南的可用路径，避免把拟议的复选框、指令或声明字段作为当前操作发布。

| 手册入口 | 验收后补充的作者任务 | 发布说明之前应链接的证据 |
| --- | --- | --- |
| [按特性发布](https://liyun95.github.io/zilliz-writers-toolkit/workflows/feature-based-releases/) | 找到个人清单、按特性或个人确认、识别共用开关、暂缓独立单元、核对最新预览 | 已合入的实现 PR、普通作者走读和部分提升样本 |
| [页面发布与退役](https://liyun95.github.io/zilliz-writers-toolkit/workflows/release-channels/) | 判断是否沿用独立目录通道，如何认领旧内容 | 旧标记兼容测试、迁移前后两种视图对照和恢复记录 |
| [REST 参考](https://liyun95.github.io/zilliz-writers-toolkit/workflows/rest-reference/) | 选择接口或字段、核对复杂示例、识别当前版下载文件 | 权威片段、各语言实际页面、示例核验和下载文件对照 |
| [发布状态](https://liyun95.github.io/zilliz-writers-toolkit/workflows/release-status/) | 区分等待同步、验证失败、已验证和已上线，查找补发结果 | 提升 PR、合入 SHA、对应的 `dev` 产物和部署核对入口 |
| [共享指南提升](https://liyun95.github.io/zilliz-writers-toolkit/workflows/promote-shared-guides/) | 解释版本锁与 Cloud 版本的关系 | 继续引用现有 UAT 流程。接入新入口后再补充实际样本 |

### 每次验收如何留证

为每次走读单独保存下列记录。补充新记录时保留历史结果，避免后续实现覆盖当时的适用边界。

| 记录项 | 需要填写的内容 |
| --- | --- |
| 作者任务 | 日期、参与角色、手册、语言、产品范围和要解决的问题 |
| 对应实现 | 已合入的 zdoc PR、固定提交、功能开关和可用环境 |
| 实际观察 | 操作前后读者看到什么，附清单、评审结论、运行记录和收据。区分本地演练、`dev` 产物、UAT 和生产 |
| 边界和恢复 | 哪些情形未验证，失败时如何恢复，是否已演练 |
| 手册交接 | 受影响的文章、维护说明 PR、走读人及核对日期。未达到使用条件的内容继续留在设计记录 |

公开记录使用固定版本链接。内部预览和用户数据留在受限记录，凭据不得入库。手册改动需核对导航、示例、页面链接、Markdown 和 AI 导出，并按 [Toolkit 仓库的检查流程](https://github.com/liyun95/zilliz-writers-toolkit/blob/833278bc944beefe4a6c0c364b63db665166890b/README.md#check-a-change-before-merging)验证。若作者操作改变，在同一交付中核对 zdoc 的作者技能和运维手册。

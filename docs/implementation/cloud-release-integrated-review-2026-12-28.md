# Cloud 分批发布整体复审

**2026-12-28 · 六项产品规则已确认，工程验证待完成**　[需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](../design/14d-cloud-release-batches.md) · [验收用例](cloud-release-batches.md#实施顺序与验证记录) · [前一轮工程评审](cloud-release-design-review-2026-12-28.md) · [上游规划 #2892](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L641-L658)

**本轮设计复审已完成，可以开始拆分工程任务。** 写作检查、通过 AI 发起合入、独立内容的影响判断、补发、进度展示和合入后核验均已有明确规则。下文的局部试算只验证现有代码的部分行为，新流程的验收场景仍待执行。

按[字典功能的例子](../prd/feature-based-release.md#按-cloud-版本分批发布)走一遍。控制台延期，指南作者和接口作者分别确认可发布的部分，负责人汇总。只要有独立开关，先发指南和 REST 参数就说得通。若两段指南共用开关，两段都留在预览版。第一阶段无需给正文逐段编号。真正需要补齐的是从写作到补发，系统凭什么认出同一项内容、沿用哪次决定。

## 一、首次开放写入前要解决的两个风险

### 1. 已经在两版都可见的新增项会漏过清单

[14D 的 REST 规则](../design/14d-cloud-release-batches.md#rest-发布规则)要求新增项默认进预览版。[原稿的实施顺序](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L646-L654)先用已有标记做提升，再做写作检查和 REST 暂存。[手动写作](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L291-L298)还允许先提示。这样即使清单扫描完全正确，也发现不了已经直接进入两版的新增项。

本地复用了[上游刷新测试的 `pageSize` 样例](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/upstreamDiff/applier.test.js#L741-L760)。[写入函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/upstreamDiff/applier.js#L498-L526)生成的参数没有 `x-next-channel`，在已开放的接口上，[页面判断函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-ui/src/shared/components/RestSpecs/utils.js#L316-L321)对两版都返回可见。这是测试数据复现的遗漏路径，不能据此认定线上已有误发。

**评审决定**　第一阶段采用[部分强制检查](../design/14d-cloud-release-batches.md#写作-pr-的发布范围检查)。新增 Cloud 指南页面、REST 接口、参数或字段时，预览限制必须生效，或者作者明确确认是补录已上线的功能。否则写作 PR 不得合入。共享字段等[无法安全加标记的情况](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/refGen.js#L237-L265)交给作者处理。对已有指南的正文和代码示例只做风险提示，评审人仍需留意遗漏。既有存量无需一次性补标。

**M2 实施安排**　以上拦截规则在对应手册启用强制检查后生效。Cloud 指南和 REST 先分别在真实写作 PR 中只做提示，再按[写作检查验收](cloud-release-batches.md#m2-写作检查验收)结果逐类启用。

**补测**　在开放对应来源的提升写入前，执行[用例 3c 和 3d](cloud-release-batches.md#实施顺序与验证记录)。REST 启用强制检查后，同一份 PR 同时遗漏参数和正文标记时，应能分别看到阻止合入的原因和正文提示。补好参数标记后，当前版页面的参数表和下载定义均不出现该参数。

### 2. 审批通过后作者撤回，如何拦截合入

[14D 已要求合入前复核](../design/14d-cloud-release-batches.md#合入前如何核对)。设提升 PR 已通过检查，作者随后在 AI 里撤回一个参数。撤回只更新 `promotion-state`，提升 PR 的提交和 `master` 都没变。[现有审批工作流](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/write-review-approval.yml#L25-L44)监听 PR、评审和手动派发。[原稿的审批规则](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L626)也没有说明怎样让这次撤回及时阻止人工合入。通知负责人和刷新 Issue 都不能提供这个保证。

**评审决定**　发布负责人完成审批后，通过 AI 明确发起合入。机器人核实负责人权限、最新决定、候选和仓库强制审核后执行。GitHub 继续用于作者确认和 PR 审批。审批本身不会触发合入，负责人无需另点合入按钮。撤回先保存时拦截旧候选，合入先完成时转入更正流程，结果不明时先查证。

**补测**　按 [M5 分步验收](cloud-release-batches.md#m5-分步验收)，先在人工合入后验证自动跟踪。开放机器人合入前，在隔离仓库执行[用例 5d 至 5g](cloud-release-batches.md#实施顺序与验证记录)，验证撤回与合入的先后顺序、请求重投及其他合入路径。若仍能绕过复核，机器人对提升 PR 保持只读，继续跟踪人工合入的结果。这个能力尚未验证。

## 二、清单和确认记录定稿前要统一的规则

### 3. 同一特性中新加两篇指南，不应卡住原来的四篇

[用例 5a 和 5b](cloud-release-batches.md#实施顺序与验证记录)允许原批发四篇，也允许手动刷新为六篇。[原稿扫描](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L358-L367)遇到源文件不同步会暂停整个分组，[刷新规则](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L494-L500)遇到分组所涉文件变化会停止。即使两篇完全独立，写入同一分组文件就可能让两条路径都走不通。反过来，[只核对目录条目](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L449-L451)也会漏掉条目没变、正文却变了的情形。

**评审决定**　[先定位内容，再核对实际发布结果](../design/14d-cloud-release-batches.md#如何判断改动是否影响本批)。从已选目标展开共用开关和依赖。用[同一对最新的 `master` 和 `dev`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/README.md#L229-L233)分别生成提升前后的结果，比较页面、导航、示例及下载影响。能证明原四篇不受影响时保留原评审，新增两篇单列。若会带出新内容或改变已评审的结果，刷新预览并重新审批。证据不足时先暂停合入，说明需要核实的内容。

**局部试算**　在同一篇指南中新增排序说明。使用独立开关时，提升分页开关后，当前版只出现分页说明。让两段共用分页开关后，两段同时出现。在同一接口新增独立的 `sortBy` 后，只解除 `pageSize` 的预览限制，当前版参数列表仍只有 `pageSize`。三组指南和两组参数样例中，每组的预览版在提升前后均一致。

**补测**　执行[用例 5h 至 5j](cloud-release-batches.md#实施顺序与验证记录)，覆盖同一文件里的独立改动、共用开关、仅示例或下载变化，以及同组独立内容尚未同步。另测只改正文、目录条目不变时，系统能否识别实际页面变化。

### 4. 两篇没赶上本批，补发时还要不要再确认

**评审决定**　[确认记录](../design/14d-cloud-release-batches.md#发布记录存在哪里)按批次保存，是否可以沿用取决于内容所属的 Cloud 版本。例如六篇指南中有两篇没赶上第一批，隔一周仍属同一版本就可以沿用有效确认。若改到下一版，即使只隔一天也要重新确认。

| 情况 | 如何处理 |
| --- | --- |
| 同版补发，责任人、产品含义、适用范围和依赖均未变化 | 新批次引用原回执。负责人重新选择范围、核对新预览并完成审批 |
| 跨版本，或以上条件变化 | 保留原记录供参考，只请受影响的作者重新确认 |
| 功能已上线，内容仍在 `next`，无法确定所属版本 | 独立补发，不要求追溯版本。作者确认仅对本次补发生效 |
| 功能已上线，文档从未写过 | 通过普通写作 PR 直接补充，沿用正常审核流程 |
| 曾被明确排除、暂缓或撤回 | 不自动选回。负责人恢复选择不能代替作者恢复确认。沿用后又发生撤回时，正在使用该回执的候选也要复核 |

**补测**　接续用例 5a，分别做同版补发、跨版补发、补发预览后撤回。检查原批仍只计四篇，未发的两篇有去向，原作者能查到确认被哪一批采用。

### 5. 一个接口先发八个参数，另两个要能继续找到

[原稿把已提升单元移入历史](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L143-L149)。[14D 的例子](../design/14d-cloud-release-batches.md#rest-发布规则)允许一个接口先发八个参数，两个已有独立标记的参数留在预览版。如果归档时连同接口下面的绑定一起移走，下一批会丢掉这两个参数的归属。若按参数个数直接算发布单元，又会让人误以为十个参数都能单选。

**评审决定**　作者在 Issue 中按特性查看指南和接口，展开后可查看具体参数、责任人、暂缓原因（如有）和关联 PR。发布单元用于内部执行和跟踪。用下面的例子区分本批核验结果和特性剩余工作。

| 批次 | 本批核验结果 | 特性进度 | 创建集群接口 |
| --- | --- | --- | --- |
| 第一批放开接口 | 本批所选内容已在 `dev` 验证 | 部分发布 | 当前版可见 8 个参数，另 2 个暂缓 |
| 第二批补发两个参数 | 两个参数已在 `dev` 验证 | 全部已在 `dev` 验证 | 当前版可见全部 10 个参数 |

分组保留归属、责任人、计划和依赖。分组中的历史条目引用批次，发布决定与逐项核验结果统一从状态分支读取。只归档已完成的目标。若只有接口开关，清单应直接说明不能拆分，第一阶段不自动添加嵌套标记。

**补测**　第一批后从源码和批次记录重建清单，验证剩余两个参数仍可找到。第二批验证其中一种语言下载失败时不计完成，恢复后只补记一次。

## 三、合入后要区分未发布和证据不足

### 6. 同步时已经有更新，怎样核实上一批

[原稿](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L628-L637)要求 `dev` 页面与提升合入时的页面一致。[现有同步流程](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/sync-master-tooling-to-dev.yml#L49-L81)在启用 Git 指南的自动路径上可能取到更新的 `master`。例如提升合入后，作者又润色同一页，首次同步就可能包含两次修改。只比较整页会报不一致，仅凭提交已包含又不能证明参数、示例或下载正确。

**评审决定**　以合入时选中的内容为准，逐项核对 `dev` 产物。若同步时已包含后续提交，系统先分析差异对本批的影响。

| 同步时看到的结果 | 如何处理 |
| --- | --- |
| 参数描述经过润色，仍能证明参数行为、依赖和所有适用输出符合预期 | 自动记为“已在 `dev` 验证”，保留核验依据 |
| 后续修改删除了参数、改变了默认值，或证据不足以解释差异 | 仅将受影响的内容标为“待核实”，向发布负责人展示预期、实际差异和关联提交 |
| 同步任务或产物验证明确失败 | 记录失败及运行链接，恢复后在原批次重新核验 |

其他独立项继续核验。待核实或失败的项保留在原批次，避免重复提升。正式上线由负责人另行确认。

**补测**　分别模拟合入后润色、字段被撤回、同步失败后恢复，以及合入成功但机器人未收到回执。PR 关闭时，只有查明它未经合入才直接释放所选项。已合入且未核实的目标不能再被补发选中。

## 四、本轮核查范围

- 设计仓库基线 `ac5fd80`，上游[规划稿 b6711e53d](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L141-L149)，代码 [master 7e2958c6e](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99)。原稿 P1 只指只读清单，Cloud 首次试用还包含写作、确认、受限页面预览、负责人通过 AI 发起合入和 `dev` 验证。
- 第 3 项试算读取固定代码 `7e2958c6e`，复用本地依赖，在内存中构造样例。通过 [`projectFeatures`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/project.ts#L69-L107) 比较只有分页、分页和排序分别受控、两段共用开关三种正文。用 [`validateNextChannelUsage`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/refGen.js#L248-L294) 和 `isVisibleInChannel` 核对排序参数加入前后的参数列表。未验证完整渲染、下载、合入或审批复用。[现有单特性试点](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/runbook/feature-release.md#L1-L9)仍有每页一个新增块等限制。
- 对比 [dev 359083a37](https://github.com/zilliztech/zdoc/tree/359083a3756cf604f45dd425759b72169231d233) 与 [dev 517bb12d8](https://github.com/zilliztech/zdoc/tree/517bb12d81b35763860b1e37080118195fc21398)，19 个变化文件都在产物清单目录。英、中、日三份 `rest-derivation.json` 各自去掉 [`generatedAt`](https://github.com/zilliztech/zdoc/blob/517bb12d81b35763860b1e37080118195fc21398/generated/en/manifests/rest-derivation.json#L46) 后前后相同。仅凭分支提交或生成时间变化不能判定页面变化。
- 在独立检出的代码中复用本机 zdoc 主工作区已安装的依赖。除第 1 项的样例外，在内存构造一个只用于 Zilliz 的接口和十个可选查询参数。使用 `RefGen.prototype.validateSpec` 校验定义，按接口和参数两层调用 `isVisibleInChannel`。依次解除接口和两个参数的标记，当前版与预览版的可见参数数量分别为 `0/10`、`8/10`、`10/10`。这里只验证标记能表达三种状态，未运行新清单或渲染页面。
- 以下六份现有测试共 73 项通过。未在 GitHub 上执行真实的撤回拦截、多人确认或补发，未运行完整站点构建、部署或生产发版。前一轮发现的[下载过滤与评论权限问题](cloud-release-design-review-2026-12-28.md)仍需在试用前验证。

```sh
node --test packages/docs-tooling/src/reference/rest/upstreamDiff/applier.test.js \
  packages/docs-tooling/src/reference/rest/refGen.next-channel.test.js \
  packages/docs-tooling/src/reference/rest/specBundle.test.js \
  scripts/build/generate-openapi-static-assets.test.mjs \
  scripts/docs-workflow/write-review-approval.test.js \
  scripts/docs-workflow/dispatch-pr-validation.test.js
```

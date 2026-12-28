# Cloud 分批发布整体复审

**2026-12-28 · 评审建议，待确认**　[需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](../design/14d-cloud-release-batches.md) · [验收用例](cloud-release-batches.md#实施顺序与验证记录) · [前一轮工程评审](cloud-release-design-review-2026-12-28.md) · [上游规划 #2892](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L641-L658)

**可以开始做只读清单。首次试用前还要解决两类风险。** 一类会让未获确认的内容进入当前版，另一类会让已确认的内容在换批或同步时漏掉、重复发布或长期显示未完成。下文给出修订建议，原有产品决定保持不变。

按[字典功能的例子](../prd/feature-based-release.md#按-cloud-版本分批发布)走一遍。控制台延期，指南作者和接口作者分别确认可发布的部分，负责人汇总。只要有独立开关，先发指南和 REST 参数就说得通。若两段指南共用开关，两段都留在预览版。第一阶段无需给正文逐段编号。真正需要补齐的是从写作到补发，系统凭什么认出同一项内容、沿用哪次决定。

## 一、首次开放写入前要解决的两个风险

### 1. 已经在两版都可见的新增项会漏过清单

[14D 的 REST 规则](../design/14d-cloud-release-batches.md#rest-发布规则)要求新增项默认进预览版。[原稿的实施顺序](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L646-L654)先用已有标记做提升，再做写作检查和 REST 暂存。[手动写作](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L291-L298)还允许先提示。这样即使清单扫描完全正确，也发现不了已经直接进入两版的新增项。

本地复用了[上游刷新测试的 `pageSize` 样例](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/upstreamDiff/applier.test.js#L741-L760)。[写入函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/upstreamDiff/applier.js#L498-L526)生成的参数没有 `x-next-channel`，在已开放的接口上，[页面判断函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-ui/src/shared/components/RestSpecs/utils.js#L316-L321)对两版都返回可见。这是测试数据复现的遗漏路径，不能据此认定线上已有误发。

**建议**　在首批支持的来源开放写入前，写作 PR 先检查可识别的新增页面、接口和字段。人工修改、AI 修改和上游同步执行同样的检查。新增能力应有有效的预览限制，补录或纠错可以明确说明直接更新的理由。共享字段等[无法安全加标记的情况](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/refGen.js#L237-L265)交给作者处理。普通文字润色仍按原流程走，既有存量无需一次性补标。

**补测**　同一参数分别从手写和上游刷新进入。无标记且没有直接更新依据时，在写作 PR 指出具体位置。有预览标记时，当前版页面及下载均不出现该参数。补录已上线参数时保留直接更新依据。

### 2. 检查通过后撤回，仍缺少真正阻止合入的办法

[14D 已要求合入前复核](../design/14d-cloud-release-batches.md#合入前如何核对)。设提升 PR 已通过检查，作者随后在 AI 里撤回一个参数。撤回只更新 `promotion-state`，提升 PR 的提交和 `master` 都没变。[现有审批工作流](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/write-review-approval.yml#L25-L44)监听 PR、评审和手动派发。[原稿的审批规则](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L626)也没有说明怎样让这次撤回及时阻止人工合入。通知负责人和刷新 Issue 都不能提供这个保证。

**建议**　保留负责人手动发起合入及仓库的强制审核。让最终核对与合入使用一个受控入口，按顺序处理影响同一发布目标的撤回和合入。先保存的撤回必须拦住旧候选。若合入先完成，告知作者实际结果，转入更正流程。结果不明时先查实际合入记录，不能对作者显示“已撤回”。只在最后一步协调操作，无需提前截稿。

**补测**　在隔离仓库执行[用例 5d](cloud-release-batches.md#实施顺序与验证记录)。保持 PR 提交不变，分别通过 GitHub 和 AI 撤回，故意延迟通知，并尝试从普通合入入口绕过检查。若仍可合入，先保留只读模式。这个能力尚未验证。

## 二、清单和确认记录定稿前要统一的规则

### 3. 同一特性中新加两篇指南，不应卡住原来的四篇

[用例 5a 和 5b](cloud-release-batches.md#实施顺序与验证记录)允许原批发四篇，也允许手动刷新为六篇。[原稿扫描](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L358-L367)遇到源文件不同步会暂停整个分组，[刷新规则](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L494-L500)遇到分组所涉文件变化会停止。即使两篇完全独立，写入同一分组文件就可能让两条路径都走不通。反过来，[只核对目录条目](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L449-L451)也会漏掉条目没变、正文却变了的情形。

**建议**　特性用于汇总。复核范围由选中的开关、受它控制的全部内容和实际依赖决定。用[同一对最新的 `master` 和 `dev`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/README.md#L229-L233)分别生成提升前后的结果，比较页面、导航、示例及下载影响。基线变化触发重算。能证明原四篇不受影响时保留原评审，新增两篇单列。手动刷新时以最新基线重新试算，遇到人工修改或冲突就停下说明。

**补测**　把两篇独立指南加到同一分组，其中一篇尚未同步。原四篇仍可发布，只有满足条件的新项可选。再把其中一篇改为与原四篇共用开关，旧预览必须失效。最后只改原文、保持目录不变，确认预览能识别实际页面变化。

### 4. 两篇没赶上本批，补发时还要不要再确认

[需求](../prd/feature-based-release.md#发布前仍有人修改文档怎么办)保留“已确认、未发布”。[确认记录](../design/14d-cloud-release-batches.md#发布记录存在哪里)按批次保存，[补发](../design/14d-cloud-release-batches.md#5-补发验证与恢复)使用新编号。目前没有约定下一批可以沿用哪一次确认，也没有说明原作者后来撤回时，补发 PR 怎样得知。

**建议先请团队确认一条业务规则。** 作者确认的范围可以在同一 Cloud 版本内沿用，负责人每次另选本批要发的内容。新批次引用原回执，核实最新决定，不代替作者再生成一条确认。旧批次实际发布范围保持不变。

| 下一次处理 | 建议默认行为 |
| --- | --- |
| 同一版本补发，原两篇仅因未刷新而遗漏，责任人、产品含义、适用范围和依赖均未变化 | 沿用有效确认，仍须由负责人选入新批、核对新预览并完成审批 |
| 换版本、无法核对原版本，或责任人、产品含义、适用范围、依赖发生变化 | 带入原记录供参考，只请受影响的作者重新确认。单人补发可直接在 PR 完成 |
| 曾被明确排除、暂缓或撤回 | 不自动选回。负责人恢复选择不能代替作者恢复确认。沿用后又发生撤回时，正在使用该回执的候选也要复核 |

**补测**　接续用例 5a，分别做同版补发、跨版补发、补发预览后撤回。检查原批仍只计四篇，未发的两篇有去向，原作者能查到确认被哪一批采用。

### 5. 一个接口先发八个参数，另两个要能继续找到

[原稿把已提升单元移入历史](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L143-L149)。[14D 的例子](../design/14d-cloud-release-batches.md#rest-发布规则)允许一个接口先发八个参数，两个已有独立标记的参数留在预览版。如果归档时连同接口下面的绑定一起移走，下一批会丢掉这两个参数的归属。若按参数个数直接算发布单元，又会让人误以为十个参数都能单选。

**建议**　首次选入时就列出实际能控制的目标。假设只有一个接口开关、两个独立的参数开关，且没有其他内容，按以下方式显示。参数依赖所属接口，不能先于接口发布。

| 已在 `dev` 核实的结果 | 本批完成 | 特性累计完成 | 当前版可见参数 | 仍待处理 |
| --- | --- | --- | --- | --- |
| 第一批放开接口，保留两个独立标记 | 1/1 | 1/3 | 8/10 | 两个参数保留原归属、责任人及暂缓记录 |
| 第二批只放开这两个参数 | 2/2 | 3/3 | 10/10 | 无。第一批仍为 1/1 |

分组保留归属、责任人、计划和依赖。分组中的历史条目引用批次，发布决定与逐项核验结果统一从状态分支读取。只归档已完成的目标。若只有接口开关，清单应直接说明不能拆分，第一阶段不自动添加嵌套标记。

**补测**　第一批后从源码和批次记录重建清单，验证剩余两个参数仍可找到。第二批验证其中一种语言下载失败时不计完成，恢复后只补记一次。

## 三、合入后要区分未发布和证据不足

### 6. 同步时已经有更新，怎样核实上一批

[原稿](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L628-L637)要求 `dev` 页面与提升合入时的页面一致。[现有同步流程](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/sync-master-tooling-to-dev.yml#L49-L81)在启用 Git 指南的自动路径上可能取到更新的 `master`。例如提升合入后，作者又润色同一页，首次同步就可能包含两次修改。只比较整页会报不一致，仅凭提交已包含又不能证明参数、示例或下载正确。

**建议**　保留合入时的预期结果，优先找对应的同步产物。只有较新产物时，逐项核对提交关系、实际可见内容和后续差异。能证明本批目标和依赖仍然符合预期才计入完成，保留差异依据。无法解释的差异标为“待核实”，关联原批次，禁止重复提升。正式上线仍由负责人另行确认。

**补测**　分别模拟合入后润色、字段被撤回、同步失败后恢复，以及合入成功但机器人未收到回执。PR 关闭时，只有查明它未经合入才直接释放所选项。已合入且未核实的目标不能再被补发选中。

## 四、本轮核查范围

- 设计仓库基线 `ac5fd80`，上游[规划稿 b6711e53d](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L141-L149)，代码 [master 7e2958c6e](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99)。原稿 P1 只指只读清单，Cloud 首次试用还包含写作、确认、受限页面预览、人工合入和 `dev` 验证。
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

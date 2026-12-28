# Cloud 分批发布工程设计评审

**2026-12-28 · 正文拆分范围、合入前复核和 REST 发布规则已确认，工程实现待验证**　[产品需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](../design/14d-cloud-release-batches.md) · [实施与验收](cloud-release-batches.md) · [上游规划 #2892](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md)

**建议先做只读清单，暂缓开放自动写入。** 沿用 #2892 的扫描、试算、隔离生成补丁、人工合入和逐项核对 `dev` 的流程。14D 增加按 Cloud 版本组织批次、各作者独立确认和特性内例外。合入前要能证明两件事。

1. 发布负责人选定的每一项都有相应作者的有效确认。负责人可以少发，不能代替作者扩大范围。
2. 实际合入带来的当前版变化与选定的范围、最新预览完全一致，预览版保持原样。

以下是对 14D 和 #2892 的修改建议。#2892 目前只包含规划文档。文中的试算针对现有代码，未验证新工作流，也不代表团队已通过评审。

**已确认的范围**　第一阶段支持按已有开关分批发布。共用同一开关的正文只能整体处理。下文关于新增 `unit`、单元依赖与回执的分析留作后续设计参考，不列入首批交付。

## 一、开放写入前要验证什么

### 1. 取消一项后，剩余内容能否独立发布

**风险**　[原稿 §4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L151-L166)把原生特性视为一个开关，[§8.1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L551-L555)准备复用只改顶层 `stage` 的逻辑。14D 已提出例外单元，但还需要定义依赖、目录和发布回执怎样理解“部分发布”。

用 [#2562](https://github.com/zilliztech/zdoc/pull/2562) 的[限制页](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/external-collection-limits/source.md#L34-L42)和[操作页](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/use-collection-from-a-dedicated-cluster-as-data-source/source.md#L133-L137)试算。只把同一份[声明](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/releases/features/external-collection-structarray-projection.yaml#L1-L4)改为 `current`，两篇英文原文的当前版都变了，预览版都不变。当前[声明校验](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/schema.ts#L9-L18)拒绝 14D 的 `units`，[正文解析器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/parser.ts#L49-L64)也拒绝 `unit`。如果只在清单中取消勾选限制页，改顶层状态仍会发布这两段正文。

**建议把“归属”和“能否单独切换”分开处理。**

- 特性只有一个业务定义。原生声明存在时，分组只补充计划、负责人和外部绑定。已有独立开关的页面和 REST 参数沿用原开关。日常维护无需建特性。
- 从真实开关反查全部受影响的段落、目录挂载、语言和产品。作者可以逐项表达意图。若一个开关同时控制选中项和未选项，先列明联动范围，禁止直接写入。负责人排除整个单元后，可继续发布无关内容。普通段落无需编号。

**后续如需拆分正文，再评估以下改动。**

- 顶层 `current`、控制台单元 `next` 时，依赖控制台的内容必须继续等待。反过来，顶层 `next`、API 单元 `current` 时，明确只依赖 API 的内容可以继续。建议对指向部分发布特性的旧依赖，无法确定具体目标时只阻止相关项，提示补充依赖。目录开关仍按原声明生效，不能随正文例外自动开放整个页面。
- [依赖校验](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/schema.ts#L42-L56)、[正文投影](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/project.ts#L17-L25)、[生成回执](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/cloud-docs/core/compile.ts#L678-L699)、[缓存复用](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/cloud-docs/adapters/handoff/feature-cache.ts#L67-L84)和[发布核验](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/adapters/github.ts#L37-L54)都读取顶层状态。建议由同一处解析每个目标的实际可见性，向下游提供相同结果。保留[单特性试点限制](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/adapters/release.ts#L42-L52)。新路径遇到单元时禁用依赖顶层阶段的快捷判断，直至其结果与全量计算一致。

**后续拆分验收**　先证明拆分本身使两版分别保持原样，再证明提升只改变选中的当前版内容。覆盖两种发布顺序、同页两段、共用目录开关、缓存命中与重建。特性首次部分发布后再写待发内容，若意外继承 `current`，写作 PR 必须明确提示并阻止误发。

### 2. 审批之后，实际合入的范围还会不会变

**风险**　[原稿 §7.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L492-L500)固定最初的 `master` 基线，[§9](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L626)要求审批最新 PR 提交。仍有两种变化可以不动这个提交。

1. 草稿只改特性声明。另一份写作 PR 在 `master` 新增第三篇引用该特性的页面。试算中，同一个开关会连带改变新增正文。只复查原文件列表会漏掉它。
2. 作者在批次 Issue 撤回确认。原补丁、预览和 PR 提交都还在，审批依据已经变化。

现有[审批工作流](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/write-review-approval.yml#L25-L44)不使用传入的基线做审批判断。[补派脚本](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/docs-workflow/dispatch-pr-validation.js#L97-L145)按 PR 提交查找已有运行。模拟只换基线、相同提交已有三项运行，默认三项均返回 `run-exists`。原稿已计划扩展分支识别与审批规则，仍需增加范围失效检查。

**评审决定**　按[14D 的刷新规则](../design/14d-cloud-release-batches.md#什么时候需要刷新提升-pr)区分清单更新与本次 PR 的实际变化。AI 在写作 PR 中分析影响，相关作者确认新增范围和产品含义变化。独立新增项符合条件后在手动刷新时默认选中，保留此前排除和暂缓决定。原发布结果不变时，负责人可以直接合入，新增项留待补发或下批。文案润色沿用作者确认，但页面结果变化后仍需刷新并重新审批。

**工程要求**　保存候选对应的基线、PR 提交、批次修订、有效确认、全部受影响目标和两版输出摘要。最终检查按最新基线试算，核对范围、依赖、确认和页面。仅用 PR 提交判断会漏掉共用开关联动和撤回，仅用批次修订号判断则会阻塞无关变更。

**验收**　最终检查通过之后再注入上述两种变化，旧候选必须无法合入。负责人可在原 PR 上手动刷新，复核新预览并重新审批，不覆盖人工提交。需要实际验证仓库的强制检查能拦住失效到重新检查之间的合入窗口。仅给 Issue 加“已过期”提示不能通过验收。

### 3. 页面上仍待发的 REST 内容，下载文件里是否也待发

**风险**　[原稿 §5.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L300-L307)已指出下载文件的问题，但[实施顺序](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L645-L651)在 P3 开放现有 REST 标记的提升，到 P5 才改下载输出。这样即使只沿用现有标记，也无法保证各个读者入口的发布范围一致。

| 真实样本 | 核验结果 |
| --- | --- |
| [响应字段 `camPolicy`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/31-storage-integration-v2.json#L1754-L1769) | `dev` 英、中、日三份 MDX 均保留 `include`。对字段调用[可见性函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-ui/src/shared/components/RestSpecs/utils.js#L310-L321)，当前版隐藏、预览版显示 |
| [Studio 两个接口](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json#L22-L27)和上述字段 | 用 [静态下载生成器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/build/generate-openapi-static-assets.mjs#L29-L56)在内存中生成两个站点的 4 个输出路径，覆盖 3 种语言。每份 JSON 都有两个待发接口和该字段，字段的[通道标记已被移除](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/specBundle.js#L48-L80) |

**评审决定**　按[14D 的 REST 发布规则](../design/14d-cloud-release-batches.md#rest-发布规则)，首次开放 REST 提升前先完成当前版下载过滤。两个版本的页面均标明只下载当前版。请求和响应示例默认自动过滤，保留作者修改，复杂情况交给作者核实。各语言共同验证。已有参数纠错可以直接更新，同名参数的双版本替换推迟。

新接口默认整体提升。少数参数延期时，只有已有独立标记且依赖、示例和多语言检查均通过，才允许部分提升。[原稿 §5.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L292-L298)对已暂存接口内部的变更不再嵌套标记，因此不能假定每个新参数都可独立切换。试算无法证明安全时，保留该接口原状并提示作者。

**验收**　按 [REST 一致性用例](cloud-release-batches.md#rest-一致性验收)分别验证接口、字段、复杂示例和各语言下载文件。预览版页面的内容保持不变，下载文件跟随当前版更新。本次只核验了本地生成及字段判断，未访问线上下载文件。

### 4. 如何证明是哪位作者确认了哪几项

**风险**　[原稿 §7.1–7.2](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L453-L479)按新建评论执行指令，重复操作会替换同一分组的范围。14D 要求多人分别勾选、重复排除累积生效。[现有执行器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/cloud-only-upstream-adjudicate.yml#L77-L83)读取评论作者，[身份检查](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/docs-workflow/shared-docs-adjudicate-proposals.js#L181-L201)拒绝机器人。编辑机器人评论时，创建人和实际编辑者可能不同。只读取最后一次编辑后的文本，也无法判断先前的选择是否得到授权。

**建议**　分开保存作者决定与发布负责人的本批选择。每笔确认记录批次、实际操作者、本人负责的目标、确认依据、操作前的修订号、动作、时间和事件标识。由受信任的流程保存可追溯记录，用它重建 Issue、PR 和 AI 所见的状态。评论只展示结果或发起请求。并发更新必须检查前一修订，拒绝过期覆盖。单人直接补发也使用同样的记录。

首轮建议试验由机器人在受保护的 Git 分支追加确认记录。每位作者的选择独立修订，候选引用确定的记录提交。另一位作者先提交时，重读后只重放未冲突的个人操作。若分支权限、并发写入或历史恢复无法验证，暂停依赖这些记录的写入。记录只含标识和摘要，预览正文另行限制访问。

**验收**　两位普通作者同时操作。甲选 4/5，乙不能替甲勾回第 5 项。甲提交后该项仍待确认，明确暂缓才停止提醒。连续两次排除不能把前一项选回来。重投同一事件只生效一次。机器人刷新、其他人先改选项再由本人提交、旧修订迟到均不得扩大确认范围。若不能证明编辑身份或还原修改过程，保留 GitHub 清单和本人新建评论确认，暂不开启勾选提交。

## 二、真实发版清单应当显示什么

### Studio 选了 6 项，哪些可以继续

[8 个目录页](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/toc/en/guides/data-processing.yaml#L1-L11)加上 [GET](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json#L22-L27) 和 [POST](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json#L398-L403) 两个操作。暂缓 4 篇 Notebook 指南后，先向相关作者确认延期的是文档还是产品功能。[快速入门](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/quick-start-to-zilliz-studio/source.md#L22-L30)需要打开 Notebook，[Gallery](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/zilliz-studio-gallery/source.md#L60-L74)要求创建或插入 Notebook。即使没有指向待发页面的坏链接，读者也可能无法完成操作。

- 只是四篇指南未完成，功能已确认可用，其他六项依赖和验证都通过，才可以显示本批 6/6、特性 6/10。
- 如果功能也延期，请作者核对上述两篇，保留无关项继续发布。[原稿 §7.7](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L517-L535)已有语法和人工处理限制。建议再要求任何自动隐藏的句子都列入作者确认的变更范围，禁止悄悄删去当前版有效步骤。

### 同一特性，两篇英文指南，七份实际输出

从固定 `dev` 的[英文回执](https://github.com/zilliztech/zdoc/blob/359083a3756cf604f45dd425759b72169231d233/generated/en/manifests/cloud-pages/guides/external-collection-limits.json#L1-L34)和[中文回执](https://github.com/zilliztech/zdoc/blob/359083a3756cf604f45dd425759b72169231d233/generated/zh-CN/manifests/localized-pages/guides/external-collection-limits.json)读取路径，核对 7 份文件摘要后分别投影。下表只描述 StructArray 段落，不代表页面整体可用性或生产部署状态。

| 页面 | 英文 SaaS | 英文 BYOC | 中文 SaaS | 中文 BYOC |
| --- | --- | --- | --- | --- |
| 限制页 | 仅预览版 | 两版均无 | 仅预览版 | [仅预览版](https://github.com/zilliztech/zdoc/blob/359083a3756cf604f45dd425759b72169231d233/content/zh-CN/byoc/tutorials/development/collection/external-collection/external-collection-limits.md#L39-L43) |
| 操作页 | 仅预览版 | 仅预览版 | [两版都有](https://github.com/zilliztech/zdoc/blob/359083a3756cf604f45dd425759b72169231d233/content/zh-CN/guides/tutorials/development/collection/external-collection/use-collection-from-a-dedicated-cluster-as-data-source.md#L136-L140) | 该页回执没有此输出 |

[本次全局发布记录](https://github.com/zilliztech/zdoc/blob/359083a3756cf604f45dd425759b72169231d233/generated/guides-publish-state.json#L1-L18)已指向 `7e2958c6e`，英文站本轮未发布，两篇英文页面回执仍指向 `9b33a567e`。允许复用仍有效的旧产物，但要逐项核对来源、目标和输出。只有全局提交号前进，不能证明某篇文档完成了提升。中文操作页延续原稿 P0 的独立核实，限制页还需确认产品适用范围。保留原文，不按英文状态自动改写中文。

## 三、建议怎样调整 #2892

**让所有入口共用一次发布试算。** 清单、GitHub 指令、AI 和草稿 PR 都调用同一个模块。输入是固定的源码与产物版本、批次修订、有效确认和本批选择。输出是会真正变化的目标、意外联动、阻塞原因、两版差异及候选补丁。各来源负责解释自己的开关和产物。写入流程只接受已核验的试算结果，不再从评论正文推算一次发布范围。

| 阶段 | 可沿用的设计或实现 | 需要补充的决定 |
| --- | --- | --- |
| [P1 只读清单](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L358-L390) | 固定两个提交、分来源扫描、比较当前版与预览版、长期总览 | 按 Cloud 版本组织。分开展示归属、作者决定、本批选择、写入能力和 `dev` 证据。未知及受阻项可见，不阻塞无关内容。同步验证普通作者交互和受限页面预览 |
| [P2 分组](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L141-L166) | 复用原生特性标识、独立目录开关和 OpenAPI 标记 | 确定每项的负责人、计划版本、共享开关、具体依赖和例外规则。一次认领不改通道。只能整体切换时显示原因，不能让用户以为已单独排除 |
| [P3 首批写入](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L492-L509) | 隔离试算、路径限制、机器人草稿、人工合入和写入开关 | 先接通可独立验证的 Cloud 指南。REST 在下载过滤验证后接入。共用开关只允许整体选择，验收时覆盖误选一部分的情况。草稿提供受影响页面的受限预览，完整站点仍可留在 P9。常规批次与补发共用确认及占用记录 |
| [合入与跟踪](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L637) | 保留已有强制审核及 `master` 到 `dev` 的发布路径 | 发布负责人可按仓库规则审批本人发起的机器人 PR。确认、预览、审批各有依据。以合入时的目标快照逐项追踪。失败先恢复原批次。正式上线由负责人另行确认，每个版本集中清理一次 |

**评审决定**　正文拆分场景较少，第一阶段沿用原稿 §4 的整体开关。保留 14D 关于独立单元分批发布的设计。用[验收用例 4a 和 4b](cloud-release-batches.md#实施顺序与验证记录)分别验证独立发布和共用开关保护。

建议在 #2892 的原章节吸收核准的结论，保留原讨论。14D 记录产品决策和例外，[验收表](cloud-release-batches.md#实施顺序与验证记录)记录真实发版结果，维护手册在对应能力可用后更新。

## 四、验证范围和复查方法

- 设计仓库基线为 `f22186b`。上游规划为 [b6711e53d](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md)，代码为 [master 7e2958c6e](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99)，产物为 [dev 359083a37](https://github.com/zilliztech/zdoc/tree/359083a3756cf604f45dd425759b72169231d233)。复查时固定这三份 zdoc 输入。
- 指南试算使用固定代码的 `parseFeatureCatalog` 和 `projectFeatures`。在内存中切换顶层阶段，比较两篇正文，再单独尝试 `units` 和 `unit`。用相同特性标识新增一段模拟第三篇。读取两种语言回执中的 `outputs`，逐个核对文件摘要，再用 `projectCurrentNext` 比较两版。Node 加载依赖时复用了本机 zdoc 主工作区已安装的 `js-yaml`、`markdown-it` 和 `zod`。
- REST 试算使用 `buildOpenApiStaticAssets({site})`，分别传入 `en` 和 `zh-CN`。检查所有输出的 `paths` 及 `POST /v2/storageIntegrations/authorizationMaterials` 的响应字段。另从三种语言的 `dev` 页面读取内嵌定义，单独执行 `isVisibleInChannel` 判断。这一步没有渲染浏览器页面。
- 审批试算调用 `isGatedCandidate` 与 `decideWorkflows`，使用模拟的提升分支和标签、相同提交、不同基线及已有运行记录。当前规则尚未覆盖新分支。没有派发工作流或改动仓库设置。
- 以下现有测试在独立的 `master` 检出中通过，共 35 项。它们未覆盖拟议的批次流程、评论编辑权限、实际合入拦截、受限预览、正式发版或生产环境。

```sh
node --test scripts/build/generate-openapi-static-assets.test.mjs \
  packages/docs-tooling/src/reference/rest/specBundle.test.js \
  scripts/docs-workflow/dispatch-pr-validation.test.js \
  scripts/docs-workflow/write-review-approval.test.js
```

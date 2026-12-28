# Cloud 分批发布与 zdoc #2892 规划对照

**2026-12-28 · 设计对照**　[上游 PR #2892](https://github.com/zilliztech/zdoc/pull/2892) · [产品需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [设计 14D](../design/14d-cloud-release-batches.md) · [六项复审决定](cloud-release-integrated-review-2026-12-28.md) · [实施与验收](cloud-release-batches.md#实施顺序与验证记录)

**建议以 #2892 为底稿，继续维护一份 zdoc 实施计划。** 原稿已经给出跨手册发现差异、按特性选择内容、生成补丁、评审 PR 和跟踪到 `dev` 的流程。14D 补充了按版本组织的协作流程。发布负责人按 Cloud 版本建批次，多位作者分别确认自己的内容，负责人汇总后决定本次实际发布的范围。

例如，同一个特性有六篇指南，四篇进入草稿，另两篇随后才确认。[原稿 §7.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L492-L500) 已经规定新增内容不自动进入 PR。14D 进一步规定，若新增两篇独立且不改变原结果，负责人可以先发四篇。同版本补发另两篇时可以沿用有效的作者确认，换版本则重新确认。这要求分别记录特性归属、作者决定和每批实际选择。

## 用 Studio 核对分组和验收场景

逐项对照[原稿 §4.1 的示例配置](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L114-L149)、[§10.1 验收场景](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L660-L671)、[英文目录](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/toc/en/guides/data-processing.yaml#L1-L11)和两个 REST 操作（[GET](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json#L22-L26)、[POST](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/42-studio-access.json#L398-L402)），仓库中有 8 个页面和 2 个接口。示例只列出 6 个页面和 2 个接口。它说明了配置格式。若直接把它用作验收数据，会遇到以下问题。

| 原稿中的绑定 | 直接按示例执行的结果 | 建议怎样修改样例 |
| --- | --- | --- |
| `basic` 将概览、快速入门、核心概念组成一个不可拆单元 | 无法执行 §10.1 的“只提升概览，暂缓快速入门”。两页必须同选，无法单独测试链接处理 | 让已有独立目录开关的页面分别可选。确实需要一起发布的内容才显式组合 |
| `studio-access` 将两个接口组合为一个单元 | 无法执行 14D 的“两个接口只发布一个” | 分别绑定两个操作，以各自的通道标记试算，再检查依赖 |
| `notebooks` 只列了两篇 | `configure-notebook-compute` 和 `manage-notebook-versions` 未在样例中归组。排除该单元只会排除两篇 | 补全四篇的归属。把“本批暂缓四篇”记在批次中，保留原特性关联 |

**还要分清延期的是文档还是产品能力。** [概览里的两处链接](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/what-is-zilliz-studio/source.md#L10-L113)指向快速入门。[快速入门](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/quick-start-to-zilliz-studio/source.md#L22-L28)与 [Gallery](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/cloud-docs/guides/pages/zilliz-studio-gallery/source.md#L3-L10) 中的操作都需要 Notebook。若只暂缓四篇文档，其他四篇指南和两个接口在确认及依赖检查通过后可以先发。若 Notebook 功能也未上线，隐藏链接仍可能让读者无法操作。此时要请作者复核受影响的指南，不能预设一定可以发六项。详见[演练预期](cloud-release-batches.md#studio-和-rest-的演练预期)。

## 按发布流程对照

### 写作和归属

| 原稿已有设计 | Cloud 首批试用的处理 | 对照依据 |
| --- | --- | --- |
| [§4.1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L141-L166) 原生声明与同名分组合并。可选单元由工具自动划分，也能显式组合 | **沿用并补全。** 特性描述和依赖只定义一次。同一个特性可关联多名作者、多份写作 PR。已有 `releases/features` 声明时，分组用 `extend` 补充其他来源。没有原生声明时可用 `standalone`。另记作者、来源 PR、计划版本和例外 | [归属与权威来源](../design/14d-cloud-release-batches.md#2-归属可见性和发布决定分别存在哪里) |
| [§4.2–4.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L168-L220) 用指纹定位段落，建议未分组项凭临时标识一次提升一项 | **修改。** 临时标识供定位，指纹用来发现变化。AI 给出归属建议，作者核实后再纳入批次。认领不改变通道，也不等于同意发布。普通纠错不强制创建特性 | [存量内容和补发](../prd/feature-based-release.md#存量内容和补发) |
| [§5.1–5.2](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L222-L238) 新页优先绑定原生特性，先提醒再强制检查 | **修改并提前。** 可独立发的页面优先用 `channel: next` 并另记归属。共用同一个 `stage` 的内容仍须一起发，正文无需新增 `unit`。允许先写后整理。对应手册启用强制检查后，新增页面、接口、参数和字段在合入前须有有效预览限制或作者对已上线功能的补录确认。普通正文只提示 | [写作检查](../design/14d-cloud-release-batches.md#写作-pr-的发布范围检查) · 用例 3a–3d、4b |
| [§5.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L249-L313) 新增接口和参数默认预览，支持已有参数的 `replace`、描述分段、示例投影和下载过滤 | **拆开交付。** 先用已有标记。延期字段已有独立标记、依赖满足且各语言输出一致时才可拆。纠错更新共用定义，尚未上线的行为变化先保留现状。手写、AI 和上游同步采用相同检查，保留作者对示例的修订。两个视图的下载均只提供 `current`。延后同名参数替换，先沿用现有共享字段限制 | [REST 规则](../design/14d-cloud-release-batches.md#rest-发布规则) · [一致性验收](cloud-release-batches.md#rest-一致性验收) |

### 清单和多人确认

[原稿 §6](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L347-L451) 已经区分实际可见变化、只有版本变化和无法可靠计算的差异，并提供可直接阅读的差异报告。保留原稿提出的固定 Issue 作为长期总览，允许手动刷新。建议在 §6 与 §7 之间补入批次确认流程。

1. **建批次。** 总览按 Cloud 版本、特性、文档组织。发布负责人创建批次，按计划版本带入候选，作者核对和补漏。同一版本可以有多个批次。Milvus 版本及需求表只作参考。
2. **分人确认。** 每人只确认自己的内容。常规批次和多人补发用 Issue 和个人评论。默认通过 AI 操作，也能在 GitHub 直接确认。勾选只改变选择，明确提交才生效，未选的待确认项保持原状。暂缓、撤回和恢复是独立决定。普通操作更新原评论，关键变化才主动提醒负责人，催办由负责人发起。
3. **保存决定。** [原稿的报告分支](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L407-L415)用于展示差异，[清单快照](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L449-L451)用于复核。14D 拟另用受保护的 [`promotion-state` 分支](../design/14d-cloud-release-batches.md#发布记录存在哪里)保存作者回执、负责人选择和发布证据。清单可从记录重建。原稿在提升 PR 中把单元移入 `history`，建议改为引用批次。是否在 `dev` 验证通过，读取该批次的逐项证据。
4. **限定权限。** [§7.2](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L470-L479) 的指令入口只接受白名单用户在指定总览或提升 PR 下新建的评论，需扩展到批次 Issue。作者确认还要核对本人身份、责任范围和看到的修订。机器人写入时保留实际发起人。若无法核验复选框编辑者，保留本人新建评论的入口。详见[确认与通知验收](cloud-release-batches.md#确认记录与通知验收)。

### 选择范围和评审草稿

| 原稿已有设计 | Cloud 首批试用的处理 | 对照依据 |
| --- | --- | --- |
| [§7.1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L455-L468) 可选中、排除、试算或移除分组，对同一分组再次执行选择命令会替换原范围 | **修改。** 默认选入本批作者已确认且依赖满足的可发布单元。连续排除从当前选择扣减，不恢复此前排除或暂缓的项。共用开关要求相关作者全部同意。负责人可缩小范围，不能替作者确认 | [选择与刷新](../design/14d-cloud-release-batches.md#什么时候需要刷新提升-pr) · 用例 5a、5b |
| [§6.2](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L358-L367) 分组内源码未同步就暂停整组。[§6.6](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L449-L451) 和 [§7.3–7.4](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L481-L500) 依赖指纹、原始基线及文件变化 | **修改。** 先查已选内容、共用开关和依赖，再用最新的同一对 `master`、`dev` 分别试算提升前后。无关项单列。范围或输出变化时刷新并重新审批，原范围内的润色仍可沿用作者确认。无法证明独立时指出缺口并暂停合入 | [影响判断](../design/14d-cloud-release-batches.md#如何判断改动是否影响本批) · 用例 5c、5h–5j |
| [§7.4–7.6](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L492-L515) 一次只开一份提升 PR，固定选择，检查依赖，准备与写入分离 | **沿用。** 保留 `/promote` 的试算、选择、排除能力。`/promote refresh` 在原稿中刷新清单，刷新草稿由负责人另行发起。新增项只提示。缺少依赖不自动扩大范围。多个批次可以准备，待合入的提升 PR 仍只有一份 | [批次与补发](../design/14d-cloud-release-batches.md#5-补发验证与恢复) · 用例 4a、5a、5b、6a |
| [§7.7](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L517-L535) 符合条件时自动隐藏含未发布链接的句子，无法处理时交给作者 | **收紧。** 同时核对完整语义、产品依赖、已有标记和渲染结果。自动处理必须在评审范围内，不能隐藏当前版原本有效的内容。无法证明安全时保留原文，交给作者处理 | [Studio 实例](cloud-release-design-review-2026-12-28.md#studio-选了-6-项哪些可以继续) |
| [§6.5](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L407-L447) 与 [§7.8](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L537-L545) 提供逐行差异和小节对照，完整站点留到 P9 | **提前页面预览。** 清单先看 `current` 与 `next` 的差异。草稿对比提升前后的 `current`，可直接打开本批受影响页面的受限预览。选择、提交、页面结果和审批对应同一次评审 | [用例 5c、5d](cloud-release-batches.md#实施顺序与验证记录) |

**截图要求以最新规划文件为准。** PR 回复对应的[较早提交](https://github.com/zilliztech/zdoc/blob/dfcbf04c2936e936eb1bb995a6710e2f218dee97/.claude/plans/2026-12-28-channel-promotion-workflow.md#L518-L519)提出 P3 生成截图。[最新提交](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L539-L545)已明确取消截图。可在浏览器里阅读报告和打开真实渲染的页面是两种能力。14D 需要后者用于首批评审，完整站点仍可后置。

### 合入、核验和补发

- **沿用[各来源的扫描、试算和验证接口](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L547-L553)。** [§8.8](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L608-L614) 要求同一基线的 `next` 在提升前后保持一致，`current` 只出现已选变化，未选内容保留。分组文件或父节点的指纹变化只触发复核。逐项确认未选内容保持原状，并核实作者的确认仍有效。独立的预览内容可以比上次评审多，只要不会改变本批范围、依赖和发布结果。
- **改变最后一步。** [§9](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L626) 由白名单用户审批后人工合入。14D 保留 GitHub 审批、强制审核及分支保护。发布负责人明确请 AI 合入，机器人核验身份、提交、范围、撤回、依赖和预览后执行。审批通过本身不触发合入。无法阻止绕过复核时仅开放只读能力。见[用例 5d–5g](cloud-release-batches.md#实施顺序与验证记录)。
- **保留终点，调整完成条件。** [§9.1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L628-L637) 已要求追踪到 `dev`，包括失败恢复。若同步时已经包含后续润色，按目标、提交关系和实际产物逐项确认。不能解释的差异交负责人核实，失败或待核实的项留在原批次。清单按指南、接口和参数展示，分别说明本批完成情况与特性剩余工作。见[核验规则](../design/14d-cloud-release-batches.md#合入后如何判定完成)及用例 7a、7b。
- **补充跨批次规则。** 同一 Cloud 版本可沿用有效的作者确认，跨版本重新确认。无明确版本时允许独立补发，确认只对本次生效。单人用 PR，多人用 Issue。功能已上线且文档从未写过时走普通写作 PR。自动跟踪到 `dev` 为止，正式上线另行确认，按版本集中清理。见[补发规则](../design/14d-cloud-release-batches.md#补发时复用哪次确认)及用例 6a、6b、8。

## 原稿各阶段如何衔接

**Cloud 第一阶段的验收目标是走通一次真实发版。** [原稿 P1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L641-L658) 只交付只读清单，到 P3 仍需补齐写作检查、受限页面预览和 REST 一致性验证。下面沿用原编号，便于回到 #2892 对照。

| 原稿阶段 | 建议处理 | 首次试用的边界 |
| --- | --- | --- |
| P0 前置处理 | 单独核实 | [中文 StructArray 段落](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/localized-docs/zh-CN/guides/pages/use-collection-from-a-dedicated-cluster-as-data-source/source.md#L121)按实际产品范围单查。原稿提到的 `current-promotion` 工作树另行核实，不将本地改动纳入批次 |
| P1 只读清单 | 保留，扩展展示 | 扫描所有来源，区分未分组、未排期、未同步、无可见变化、证据不足及暂不支持写入。按 Cloud 版本汇总，保留详细差异 |
| P2 分组 | 扩展 | 统一特性定义、已有开关、绑定和依赖。增加批次、作者、选择、确认与记录。存量可分批认领 |
| P3 执行与审批 | 调整 | M3 在作者确认前提供[只读试算和依赖检查](../design/14d-cloud-release-batches.md#m3-勾选后如何试算发布范围)。M4 复用试算规则生成草稿，写入仅限可独立验证的 Cloud 指南和 REST 内容。首次允许人工合入自动草稿前须验证[撤回拦截](cloud-release-batches.md#m4-回放与对照验收)。先跟踪人工合入后的结果，再按 [M5 分步验收](cloud-release-batches.md#m5-分步验收)开放通过 AI 发起合入 |
| P4 写作默认值 | 提前必需部分 | 沿用先提醒再强制的顺序。Cloud 指南和 REST 分别在真实 PR 中试运行，通过[写作检查验收](cloud-release-batches.md#m2-写作检查验收)后独立启用强制检查，再开放对应来源的提升写入。正文提示，普通维护不增加审批 |
| P5 REST 暂存 | 独立修复下载缺陷，分阶段验收 | M2 核对新增内容在页面和下载中的可见性。M4 按所选范围验证必填关系、各语言页面、示例和下载。复杂替换及描述分段后续评估 |
| P6 CLI、Terraform、Cloud SDK | 先盘点 | 原稿 P3 里的 CLI 代码指令写入也后置。按来源分别验证生成器和分段处理 |
| P7 共享指南和中文 | 保留独立验证要求 | 共享指南保留 UAT 要求。独立中文指南可晚于英文，中文按块自动提升后续接入 |
| P8 SDK 手册 | 先盘点 | 整本、分页及分段提升按来源逐步开放，首批列出差异和不能写入的原因 |
| P9 预览站点 | 提前受影响页面 | 草稿阶段须能受控预览本批涉及的页面。全站浏览、托管扩展后续评估 |

## 回写原稿时要同步修改的地方

**先改 [§1](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L7-L28) 和 [§3 流程图](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L77-L97)。** 保留发现差异、依赖检查、生成补丁和 `master` 到 `dev` 的同步路径。在总览与草稿之间加上“建批次 → 作者逐项确认 → 负责人选定本批范围”。M5.1 沿用审批后人工合入，M5.2 通过验收后改为“审批后由负责人明确请 AI 合入，机器人复核后执行”。仍不自动部署，不直接修改 `dev` 产物。

**再改 [§10.1 验收场景](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L660-L671)。** 保留八个场景的业务意图。将链接用例的通过条件改为验证当前版没有失效链接、没有误删有效内容，无法安全处理时能明确阻止。更新选择后，同时复查报告和受限页面预览。补入[现有验收表](cloud-release-batches.md#实施顺序与验证记录)里的多人确认、误选保护、撤回、同文件独立改动、补发与失败恢复场景。

**最后同步 [§11 决定与建议](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L673-L694)。** 原稿已确认的 REST 同名参数替换和各手册分段提升，建议标明属于后续能力。下表对应原稿末尾的九条建议。

| 原稿建议编号 | 对照结论 |
| --- | --- |
| 1 分组位置、2 未分组内容 | 采用独立分组目录，明确与原生声明的继承关系。临时标识只用于定位。已上线功能缺文档走日常补写 |
| 3 UAT、9 中文跟随 | 沿用共享指南的既有 UAT 规则。独立中英文指南分开确认，未发语言留待办。同一 OpenAPI 定义生成的各语言输出必须一起核验 |
| 4 发起人审批、5 撤回 | 允许具备资格的负责人审批本人发起的机器人 PR，保留强制独立审核。区分作者合入前撤回确认、负责人调整候选、合入后更正。前两者首批支持，合入后不新增自动回退命令 |
| 6 写作检查、8 其他手册的默认暂存 | 首批先提示，再按手册对可准确识别的新增页面、接口、参数及字段启用强制检查。其他手册的默认暂存策略随各来源接入再评估 |
| 7 清单更新频率 | 原稿建议在每个工作日的北京时间 09:30 扫描。14D 要求确认和撤回生效后及时更新批次、合入前重新核对。定时扫描频率可另定，不能用上一次扫描代替最终检查 |

## 对照依据与限制

- 对照基线为设计仓库 `f3947f2` 与 [#2892 规划稿 `b6711e53d`](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md)。GitHub 补丁只新增一份 694 行的规划稿，已与本地同一提交逐字节核对。文中的执行器、配置和分支均按拟议设计解读。
- [原稿 §2](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L30-L75) 基于其撰写时的仓库状态。此次用 [master `7e2958c6e`](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99) 解析 Studio 的目录、接口片段和原稿示例，核对归属与链接。此前的[工程复审](cloud-release-integrated-review-2026-12-28.md#四本轮核查范围)另有 [dev `517bb12d8`](https://github.com/zilliztech/zdoc/tree/517bb12d81b35763860b1e37080118195fc21398) 产物证据。未把原稿中的全库数量当成最新盘点。
- 仍需实测身份核验、评论编辑权限、受限预览、合入拦截及各语言的页面与下载一致性。本文未在 GitHub 执行发布操作。维护手册只在相应能力验收后更新。

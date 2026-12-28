# 14D 按 Cloud 版本分批发布指南和 REST 文档

**设计提案 · 2026-12-28**　[产品需求](../prd/feature-based-release.md#按-cloud-版本分批发布) · [现有单特性设计](14-feature-based-release.md) · [实施与验收](../implementation/cloud-release-batches.md)

作者按特性组织写作，发布负责人按 Cloud 版本组织发布。一个特性可以跨批次，一次发布可以选择多个特性。沿用 `current` 和 `next` 两个读者视图。本文中的发布单元例外、批次 Issue 和勾选流程尚未实现。现阶段作者仍按 [zdoc 操作手册](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/runbook/release-channel-gating.md#releasing-one-feature-in-git-managed-guides)操作。

## 1. 本次扩展与原设计的关系

[上游 #2892](https://github.com/zilliztech/zdoc/pull/2892) 的[规划稿 b6711e53d](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md)给出了跨手册的扫描、分组、选择、补丁、验证和合入流程。建议在该稿基础上维护一份 zdoc 工程实施计划，本仓库保留产品决策、与现有实现的差异及验收证据。发生分歧时，当前操作以已合入的代码、测试和对应版本的操作手册为准。

| 原稿中的设计 | Cloud 首批试用的取舍 |
| --- | --- |
| [§4 分组和发布单元](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L99-L166)把一个原生特性视为一个整体 | 保留默认整体切换。引入少量需要例外的正文时，必须同时修改声明、解析、投影和回执。仅增加分组无法拆开一个共用开关 |
| [§5 新页和写作检查](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L222-L238) | 独立页面优先沿用目录的预览通道，另记归属。只有确定同步发布的页面才共用特性开关。写作 PR 同时给出两版实际影响 |
| [§6 定期清单和差异报告](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L347-L451) | 复用扫描及快照。总览按 Cloud 版本组织，批次 Issue 负责多人确认。未归属内容先核实，临时标识只用于定位 |
| [§7 指令和提升 PR](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L453-L509) | 保留指令、鉴权和隔离写入。增补个人选择、勾选事件和批次权限。重复排除从当前选择扣减，不恢复之前的排除。已合入的相关改动由负责人手动刷新 |
| [§7.7 链接保护](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L517-L536) | 先核对实际渲染和已用语法。不能安全隐藏时指出缺失目标，不能自动扩大发布或隐藏原本有效的正文 |
| [§7.8 报告](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L537-L545)与[§10 阶段安排](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L641-L658) | 最新稿 P3 提供小节对照、不生成截图，可浏览站点留到 P9。这里建议把受影响页面的临时预览提前到首批草稿评审。预览托管和访问权限待验证 |
| [§8 适配器与 §9 验证](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L547-L637) | 沿用扫描、试算、验证三步。先盘点全部来源，先开放 Cloud 指南与 REST 的安全写入。合入后逐项验证到 `dev`，环境部署沿用现有审批 |

[14A](14a-english-guides-uat.md) 的部署核验、[14B](14b-feature-lifecycle-audit.md) 的只读盘点和 [14C](14c-feature-localization.md) 的中文审校继续有效。新流程只消费这些证据。共享指南沿用独立的版本锁和 UAT 要求。Milvus 版本不决定 Cloud 的发布日期。

## 2. 归属、可见性和发布决定分别存在哪里

| 信息 | 保存方式 | 约束 |
| --- | --- | --- |
| 特性定义 | 复用 `releases/features/<id>.yaml`。没有原生声明的独立内容可先用 `config/promotion/groups/<id>.yaml` 登记 | 标识、说明和特性级依赖只定义一次。分组的 `standalone` 模式可独立定义，`extend` 模式只补充信息。首次引入原生声明时在同一 PR 转换模式 |
| 内容归属 | 按站点、手册、页面、段落或接口字段记录绑定、作者、来源 PR 和计划版本例外 | 绑定默认继承特性计划，允许明确未排期。一个目标不能被重复认领。PR 号和原文指纹都不能单独充当内容标识 |
| 可见性 | 正文声明、目录、版本锁和 OpenAPI 各自保留权威状态 | 分组引用这些目标，不复制通道值。独立切换的目标自动成为发布单元。显式组合用于必须一起变更的多处内容 |
| 本次选择 | 批次编号、计划快照、选中和排除的目标、责任人、依赖及修订号 | Issue 和 PR 展示同一份选择。单人补发仅关联 PR。保存可核验的操作回执，失去依据时停止写入 |
| 历史 | 保留合入时的目标快照、提升 PR、合入提交和每项发布证据 | 分开记录源码决定、产物验证和人工确认的上线范围。一个批次完成不代表特性全部完成 |

正文的普通维护沿用两版共用文字。新特性先进入预览。独立目录页面沿用 `channel: next`，已有 `feature` 和 `retired_by` 按声明切换。同一目录项不能同时使用这些开关。REST 只修改权威 OpenAPI 片段，按方法、端点、参数位置、请求或响应分支和字段路径定位。共享定义必须列出全部使用方。不得手改生成页。

## 3. 一个特性只暂缓一部分

<details>
<summary>示例：字典功能先发布 API 说明，稍后再发布控制台步骤</summary>

写作时两处都只写特性标识。发版前产品经理确认控制台延期，工具才为这段正文分配 `u001`。以下为拟议语法，现有编译器不接受，示例用中文简写英文指南正文。

```md
<Feature id="dictionary">
通过 API 创建字典。
</Feature>

<Feature id="dictionary" unit="u001">
在控制台创建字典。
</Feature>
```

同一个候选 PR 将声明调整为以下状态。

```yaml
id: dictionary
summary: 字典功能
sites: [en]
stage: current
units:
  u001:
    stage: next
```

提升后当前版只新增 API 说明，预览版保留两段。控制台就绪后只需重新确认该单元。若控制台先发，则只给提前发布的段落分配标识，顶层仍为 `next`。

</details>

没有 `unit` 时读取顶层 `stage`。指定单元后始终读取该单元的显式状态。未声明、重复或缺失状态必须报错。特性已为 `current` 时，后来新增的待发内容应显式指向 `next` 单元。单元标识在特性内唯一，移动正文时保留。不要给每段文字预先编号。

先用原状态证明拆分前后两个视图各自等价，再在同一个候选中应用选定的变化。发现同一开关联动未选内容时，先拆分并验证，不能安全拆分则保留原状态。首批只处理同一处内容的一个待发版本。已有后继链保持原样。

<details>
<summary>为什么需要改编译器</summary>

[现有声明](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/schema.ts#L9-L18)只提供顶层阶段，[正文解析](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/parser.ts#L48-L64)只识别已有属性，[投影](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/project.ts#L17-L25)据特性阶段选择新旧正文。例如 [#2562](https://github.com/zilliztech/zdoc/pull/2562) 中的两个页面共用一个特性。只在清单里取消一处，无法阻止顶层变化同时影响两个页面。相反，已经有独立开关的页面或 REST 参数，无需再加正文标识。

</details>

## 4. 选择、确认和评审

1. **发现。** 固定 `master` 与 `dev` 提交。查看同一批产物中两版的实际可见差异，区分只有版本变化、等待同步和证据不足。清单保留目录可见性、语言和产品范围。未分组内容按稳定目标查找原文、提交和 PR。AI 给出建议及依据，作者确认后通过配置评审建立归属，原有通道不变。
2. **选择。** 作者确认时比较同一基线下提升前后的当前版文本。允许逐特性或按个人汇总。勾选只调整选择，明确提交后才生效。暂缓、等待验证和已完成的项不自动入选。对不可拆分的多人单元，所有相关作者都同意才纳入。
3. **复核。** 写作 PR 中的新增范围可由责任人明确确认。合入时核对批次、作者、目标和实际差异，不匹配或已撤回时不沿用。原范围内润色不撤销作者决定。新增页面、字段、适用产品或产品含义变化只复核受影响的部分。提升 PR 合入后固定该批范围，之后合入的写作 PR 留待下批处理。
4. **预览。** 草稿 PR 展示选定内容带来的真实页面变化。后续相关提交影响候选时，清单更新并标记预览过期，负责人手动刷新同一份 PR。不得覆盖人工改写的候选。只提醒尚未合入的写作 PR，不把它当作已满足的依赖。
5. **审核。** 复查候选、实际输出、依赖以及最新提交的审批。作者范围确认和 PR 审批分开。允许有资格的发布负责人审批本人发起的机器人 PR，保留强制独立审核、分支保护和人工合入。现有单特性试点仍按[原有审核条件](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/runbook/feature-release.md#L31-L42)执行。

### GitHub 和 AI 如何共用决定

机器人按批次和作者维护个人评论。GitHub 操作、评论指令和 AI 都要核验真实操作者、待确认范围和选择修订。AI 可辅助拆分、解释差异和代拟操作，不能扩大权限。提醒由发布负责人手动发起，仅汇总仍有待确认项的作者。

复选框是待验证的交互方案。拟将选项与提交动作分区，监听评论编辑，只接受登记过的个人评论及对应作者的操作。机器人刷新不能覆盖未提交的勾选。按事件标识过滤重投，再按操作与修订去重。同一评论可能多次编辑，不能仅按评论 ID 丢弃后续事件。冲突、越权、状态过期或回执丢失时停止相关写入，重新核实。无法可靠识别编辑者时保留只读清单与已鉴权的指令入口。

## 5. 补发、验证与恢复

按展开依赖后需要确认的作者人数决定是否建补发 Issue。同一项不得同时出现在两个待合入候选。已纳入常规批次时先显式调整、通知负责人并作废受影响的预览。若补发途中涉及其他作者，转入多人确认。首批沿用上游规划一次只开放一份提升 PR 的约束。等待中的补发保留原请求，不自动并入其他批次。

| 风险 | 应有行为 |
| --- | --- |
| 只选择参数，所属接口尚未开放 | 指出缺少的操作及必填、示例和语言影响。请求补齐确认或暂缓，不自动扩大到整个接口 |
| 选中页链接到未发布页面 | 校验目录、路由和完整句子。[现有解析器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/project.ts#L75-L85)拒绝混用两类通道标记。不能证明安全时停止，提示人工处理 |
| 关闭未合入的提升 PR | 释放候选占用，恢复待办，保留原确认及暂缓记录 |
| 已合入但同步失败 | 标为等待、失败或待核实，保留运行链接。先恢复并核验原批次，避免重复提升 |

验收时 `next` 保持不变，`current` 只出现已确认的变化。检查每个绑定的提交关系、回执和实际输出。分别显示本批进度和特性总进度。一次选 6 项并验证通过，若另 4 项暂缓，则本批 6/6、特性 6/10。合入后新增的变更不重写历史。

自动跟踪止于 `dev`。正式上线后由负责人核实实际范围，再按 Cloud 版本汇总清理临时标记。建议独立补发并入下一次清理。保留暂缓项和依赖，只有确认不再引用且满足[迁移和恢复条件](14b-feature-lifecycle-audit.md#迁移清单和恢复)后才归档。清理前后的两种视图分别等价，保留操作历史。

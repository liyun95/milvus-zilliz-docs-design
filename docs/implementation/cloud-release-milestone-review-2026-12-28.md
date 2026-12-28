# Cloud 分批发布工程划分复审

**2026-12-28 · 三项设计决定已确认，待工程验证**　[实施与验收](cloud-release-batches.md#工程里程碑) · [设计 14D](../design/14d-cloud-release-batches.md) · [与 #2892 的对照](cloud-release-plan-comparison-2892.md)

**保留 M1 到 M5 的顺序，详见[按 PR 拆分的任务](tasks/cloud-release-batches.md)。** M3 在作者确认前提供只读试算。现有下载缺陷由 [zdoc #2914](https://github.com/zilliztech/zdoc/pull/2914) 单独修复，M2 开始检查 REST 下载。M4 首次允许人工合入系统生成的 PR 前，先验证撤回能阻止旧 PR 合入。

## 三处需要提前的工作

### 1. 在作者确认前算清本批实际变化

[M1](cloud-release-batches.md#m1-只读清单验收) 展示全部 `current` 和 `next` 差异。[M3 的作者确认](../design/14d-cloud-release-batches.md#4-选择确认和评审)需要看到只提升所选内容后，读者能看到什么。两种结果在部分发布时不同。

以同一接口的两个独立待发参数为例。本次只选择 `pageSize`，暂缓 `sortBy`。

| 核对时间 | 应看到什么 |
| --- | --- |
| M1 盘点 | 两个参数都只在 `next` 可见 |
| M3 作者确认 | 当前版预计只新增 `pageSize`。若实际共用开关，明确提示无法单发 |
| M4 草稿评审 | 两个页面链接展示同一基线下的当前版。页面、示例和下载文件都应符合已确认范围 |
| M5.1 合入后 | 用实际合入提交和 `dev` 产物核对 `pageSize`，保留 `sortBy` 的暂缓记录 |

**已确认**　M3 提供[只读试算和文本对照](../design/14d-cloud-release-batches.md#m3-勾选后如何试算发布范围)。作者调整选择后，系统指出未满足的依赖、共用开关和可能误带的内容。负责人汇总时再次试算，其他独立项可继续。M4 复用同一套规则生成补丁和页面。见 [M3 验收场景](cloud-release-batches.md#m3-真实发版协作验收)。

### 2. 在 REST 写作检查通过前核对下载文件

[REST 写作检查](../design/14d-cloud-release-batches.md#rest-发布规则)需要判断新增参数是否只在预览版可见。只看页面可能遗漏已进入公开下载文件的待发内容。

本次用固定提交的[静态下载生成器](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/build/generate-openapi-static-assets.mjs#L29-L56)重新生成英文、中文和日文的四个本地输出。四份 JSON 都包含两个标记为 `include` 的 Studio 操作和响应字段 [`camPolicy`](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/meta/openapi/31-storage-integration-v2.json#L1754-L1769)。[生成逻辑](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/rest/specBundle.js#L48-L80)清除了通道标记，仍保留这些内容。这个结果与[前次工程评审](cloud-release-design-review-2026-12-28.md#3-页面上仍待发的-rest-内容下载文件里是否也待发)一致。

**已确认**　现有下载缺陷单独修复和发布。[M2](cloud-release-batches.md#m2-写作检查验收)核对写作改动后的页面和下载。M3 将不一致的项单列，其他独立内容继续。M4 验证本批实际选中范围在各语言页面、示例和下载中一致。

**12 月 28 日生产核对。** [英文](https://docs.zilliz.com/openapi/zilliz-v2.json)、[中文](https://docs.zilliz.com.cn/openapi/zilliz-v2.json)、[日文](https://docs.zilliz.com/ja-JP/openapi/zilliz-v2-ja-JP.json)和[日文备用路径](https://docs.zilliz.com/openapi/zilliz-v2-ja-JP.json)均包含上述三项。三种语言的两个 Studio 页面均返回 404，授权材料页未展示 `camPolicy`。用 [`e42bf8cbc`](https://github.com/zilliztech/zdoc/tree/e42bf8cbc5a89bf6f913e0322506efc1ecb8bf69) 的输入和生成器可逐字节复现四份下载。独立修复在相同输入下仅移除这两项操作、它们独占的分类和该字段。上线后仍需复查四个地址。

### 3. 首份可合入的自动草稿就要处理撤回

[M4 和 M5.1](cloud-release-batches.md#m4-回放与对照验收)允许人工合入自动草稿。假设审批后作者撤回了一个参数，只有批次记录变更，PR 提交仍相同。旧审批不足以证明发布范围仍然有效。

用 [#2892 拟用的分支和标签](https://github.com/zilliztech/zdoc/blob/b6711e53d23c286f08fd3b403105bee2f555e019/.claude/plans/2026-12-28-channel-promotion-workflow.md#L616-L624)离线调用现有[审核分类函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/scripts/docs-workflow/write-review-approval.js#L124-L132)，无评审时返回 `not-required`，共享文档对照样例返回 `pending`。这只说明该检查尚未覆盖新类型。[现有触发条件](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/.github/workflows/write-review-approval.yml#L25-L44)也不直接监听批次记录的变更。

**已确认**　M3 由负责人在合入前核对最新清单。M4 起，若撤回影响已选范围，系统[自动阻止原 PR 合入](../design/14d-cloud-release-batches.md#作者撤回确认后如何处理)，保留原补丁和其他仍有效的作者确认。负责人决定等待重新确认或排除受影响的内容，再刷新预览、重新审批。若[实际拦截未通过验收](cloud-release-batches.md#m4-回放与对照验收)，自动草稿只供隔离对照。M5.1 延续这项规则，M5.2 再开放机器人执行合入。

## 让每一步能单独验收

| 阶段 | 交付边界 | 可复核的验收结果 |
| --- | --- | --- |
| M1 | 全来源盘点，逐类列明能否计算实际差异、能否独立提升。缺少证据时保留原因 | 固定两次扫描的输入，核对来源覆盖、重复项和遗漏项。未支持的来源不能静默消失 |
| M2 | 分开验收特性归属和各手册写作检查。明确作者、计划版本及例外由哪份记录维护 | 同一特性跨两份 PR 仍只有一个定义。改期后重建清单，候选版本正确，两版正文不变 |
| M3 | [通知验收](cloud-release-batches.md#确认记录与通知验收)先验证撤回已记录、旧选择失效和负责人能查到。单人补发只用样例验证记录隔离 | 关闭通知后仍能从最新清单看出撤回。实际阻止自动草稿合入在 M4 验证，完整补发在 M5.3 验证 |
| M4 | 回放和对照时使用相同基线，单列下载生成器等工具变化。验证人工合入时的撤回拦截 | 能重建选定范围并解释差异。审批后撤回、PR 提交不变且通知失败时，旧 PR 仍无法合入 |
| M5.1 | 从 M3 起保存合入后的同步回执、对应 `dev` 提交与可用产物依据，供跟踪功能回放 | 分别列出已选却漏合入、未选却合入、已合入待同步及已验证的内容。未核实项不重复提升 |
| M5.2 | 保留负责人明确发起和最终复核。若仍能绕过复核，继续使用已验证的人工流程 | 按[用例 5d 至 5g](cloud-release-batches.md#实施顺序与验证记录)实测，再走通请求到 `dev` 验证的完整记录 |
| M5.3 | 同版补发沿用有效确认，跨版重新确认。正式上线范围由负责人核实 | 新批次不改写原批次结果。清理后两种视图各自保持不变，暂缓项可追溯 |

## 核对范围

评审基于设计仓库 `382072b` 和 zdoc [`7e2958c6e`](https://github.com/zilliztech/zdoc/tree/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99)。第 2 项另附生产只读核对记录。评审未触发真实发布，也未验证 GitHub 实际分支保护。

- 清点 [Cloud SDK](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/cloud-sdk/meta/fragment-inventory.json#L1-L12) 和 [Terraform](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/reference/terraform/meta/fragment-inventory.json#L1-L12) 清单所引用的片段，分别有 512 和 52 个带 `nextChannel: include`。另有 40 份共享指南版本锁的两版提交不同。这些数量用于检查覆盖面，不能直接计为本次待发布项。
- 两参数示例只调用了[页面可见性函数](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-ui/src/shared/components/RestSpecs/utils.js#L316-L321)，验证当前版从零个变为一个，预览版始终有两个。完整渲染和下载仍须单独验收。
- 现有[特性声明格式](https://github.com/zilliztech/zdoc/blob/7e2958c6ef5c560b01e2cf9287d79ad55ce08a99/packages/docs-tooling/src/features/schema.ts#L11-L18)严格限定字段。建议沿用 [14D 的关联配置](../design/14d-cloud-release-batches.md#2-归属可见性和发布决定分别存在哪里)保存计划与作者信息，批次保留执行时的快照，避免新增第二份特性定义。

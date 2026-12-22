# 2026-12-23 文档功能发布隔离验收

[工程计划](feature-based-release.md) · [部署对接](tasks/FF-WP1-jenkins-acceptance.md) · [急修与迁移](tasks/FF-WP2-feature-lifecycle.md) · [中文审校](tasks/FF-WP3-feature-localization.md) · [历史依赖](tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)

**结论**　工程候选可供评审。A 可单独转正和撤回，B 可继续预览。仍需第二位作者走读、确认中文可见范围，并由内部发布方提供当前英文 UAT 身份。保留 Next Channel 的运行时和单页目录能力。暂不批量迁移、清理声明或删除旧发布依赖。

本次只在本地评估候选工具。以下发布记录来自已经结束的 GitHub 运行。此次没有触发 Jenkins、申请生产发布、创建凭证或发起付费翻译。

## 可复核的输入

| 对象 | 身份与核对方法 |
| --- | --- |
| 发布 | [同步任务 51078112630](https://github.com/zilliztech/zdoc/actions/runs/51078112630)，第 1 次运行。[master 34f171baac](https://github.com/zilliztech/zdoc/tree/34f171baac54e6662afed7cddb8c27211685a9f5) 对应 [dev 4b4243bd32](https://github.com/zilliztech/zdoc/blob/4b4243bd32763875a7860cdad3716cb74b4217e2/generated/guides-publish-state.json) |
| 归档 | 发布收据 `17559441127` 与两站检查 `17558998190`。预检文件清单、大小、SHA-256、工作流身份和提交祖先关系。英文中间提交 `641cd7bc79`，部署目标为最终提交 `4b4243bd32` |
| 页面 | 使用独立本地裸仓和固定提交，校验两篇英文指南、两本手册的四个文件摘要。完整构建来自上述干净的 dev 提交。候选源码、对照提交与登记目录分别隔离 |
| 历史迁移 | [变更前](https://github.com/zilliztech/zdoc/tree/b376de9f1feac50b4e81d8659372cd0aa5db064b) 和[变更后](https://github.com/zilliztech/zdoc/tree/d72acf57d835780a962b6efb7223baa56c1905ea)的两份英文源稿。固定其他输入、编译器及导航，比较两种写法 |

## 英文 UAT 与第二位作者验收

A 为 `external-collection-structarray-projection`，适用位置为 SaaS 限制页及两本手册的数据源页。BYOC 限制页必须不出现该段。B 为已有的 `knn-search` 单页。仅在本地将 B 的整页预览临时改为同义的功能绑定。KNN 没有在真实仓库转为 Feature。

| 操作 | A 正式视图命中数 | A 预览视图命中数 | B 和导航 |
| --- | --- | --- | --- |
| 两项待发 | 0 | 3 | B 仅 SaaS 预览 |
| 只将 A 转正 | 3 | 3 | B 仍仅 SaaS 预览 |
| 撤回 A | 0 | 3 | B 仍仅 SaaS 预览 |

- 实际调用单功能补丁、比较工具、英文编译和目录工具。两次阶段变更各改一份声明，都要求负责人复核。24 个 A 的标记判断符合预期。429 页的导航映射一致，B 的产物不变，撤回后 5 份英文输出恢复原始字节。转正后两视图与原预览的 10 份 GFM/MDX 编译结果相同。
- 实测拒绝依赖未满足时先发 B、B 已转正后先撤 A、循环依赖、缺少依赖以及在英文页引用仅声明中文的功能。涉及目录的自动变更要求人工评审。新旧页切换和同页多功能另有[自动化测试样例](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/scripts/docs-workflow/replay-pure-git-publish.test.js#L2146-L2268)，实际入口与网关重定向仍需联调。
- 从真实收据申请**本地登记**。相同英文最终提交第一次登记成功，重复申请返回 `already-reserved`。用本地构建、两个独立入口和模拟的构建身份检查 **待发版本**，4 页 × 2 视图全部符合预期。错误页面和只剩标题的页面均报错，错误文案和历史构建保留暂停状态。转正、撤回只做编译级对照。
- 观察交回原核验器。未提供可信部署记录时返回 `no-trusted-uat-evidence`。另用模拟记录验证 9 种情况，即使符合预期也只进入 `manual-confirmation-required`。旧预览 UAT、页面检查和模拟记录均不能证明这次发布已在 UAT 运行。

第二位作者用[走读清单](tasks/FF-WP1-jenkins-acceptance.md)独立重做三轮。另请发布方在真实英文 UAT 证明当前提交、镜像和部署序号，确认两个视图指向同一候选，并测试回滚后旧证据失效。首个生产窗口另行授权。

## 作者工具和中文边界

- 英文 Cloud 清单覆盖 295 页，其中 2 页有 Feature，未检出有效的旧正文标签或代码行指令。`knn-search` 和 `google-antigravity-plugin` 是两个独立的整页 `next` 绑定。扫描没有覆盖 Shared 源稿或中文正文的旧语法。
- 历史两版各 294 页。旧版识别到 2 页 `NextChannel`，新版识别到对应的 2 页 Feature。4 份手册输出中 3 份字节相同，BYOC 限制页相差一个空行。8 份投影的非空正文、锚点、链接和 GFM/MDX 编译输出一致。按字节完全相同的验收要求，这个差异仍须记录。
- 在隔离副本中模拟 A 转正后去掉包装和声明，5 份手册输出逐字节相同。没有在仓库清理任何声明。首次生产和恢复演练仍是清理前置条件。
- 取已审英文基线 `e56783bb94` 和发布文件，实际中文引擎跳过两页，50 个块未变。两页的人为编辑样本均识别到偏离基线。KNN 初次翻译计划有 59 个新增块，中文站未生成入口。转正、撤回和等价清理均为离线比较，未产生候选译文。
- 本地中文 6 个视图中，数据源页 SaaS 正式视图已有相关段落，限制页 BYOC 预览也有。公开站的[中文数据源页](https://docs.zilliz.com.cn/docs/use-collection-from-a-dedicated-cluster-as-data-source)和[英文对应页](https://docs.zilliz.com/docs/use-collection-from-a-dedicated-cluster-as-data-source)在核对时也存在正式视图差异。中文内容在[原有变更](https://github.com/zilliztech/zdoc/pull/2300)中已存在。请产品和中文负责人确认是否有意按站点分开，见[设计 14C](../design/14c-feature-localization.md)。

## Phase 3 发布依赖

1. 无飞书凭证、临时 HOME、外部网络受限。通过本地化清单、双站修订清单和完整构建，英文含日文约 218 秒，中文约 152 秒。构建进程的 Node 网络跟踪中未观察到飞书域名连接。候选的 Git TOC、Cloud Pages、纯 Git 发布隔离回放分别通过 8、8、22 项。这里只覆盖已执行路径。
2. 两站预览路由清单各有 556、555 条，全部找到 HTML，其中 Guides 路由分别为 3、2 条。两份退役清单为空。使用仓库的链接报告工具复核，构建结束后已写出的 3 个 OpenAPI 静态资源按现行规则处理。英文含日文有 5 条断链、23 条锚点告警，中文有 24 条断链。逐条匹配保留报告，试点页未出现在告警中。
3. 扫描 master 的 2,308 个输入文件和 dev 的 1,377 个英中 Guides / BYOC 文件。除公开帮助链接外，有两个输出仍含同一个内部文档链接。[SaaS](https://docs.zilliz.com/docs/use-geometry-field) 和 [BYOC](https://docs.zilliz.com/docs/byoc/use-geometry-field) 的 Geometry 页面均可复现。应在[上游源稿](https://github.com/milvus-io/milvus-docs/blob/075798d44de8af3468357917c2b1c28f05fc1404/site/en/userGuide/schema/geometry-field.md)改为相对链接 `mmap.md`。对发布固定版本和上游跟踪版本应用临时补丁，两本手册、两个视图共 8 项目标检查通过。待上游评审、重新发布和复扫。保留发布产物原状。
4. 静态核查 60 份工作流。普通 Git 同步未直接引用飞书应用凭证。[Fetch](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/.github/workflows/fetch-docs.yml#L317-L423) 两站仍调用历史的抓取和渲染工作流，抓取入口仍传递应用凭证。渲染入口没有直接接收这对凭证。旧侧栏、快照和 Reference 仍有消费者。继续保留旧依赖和回退路径，直至[退出条件](tasks/TOC-WP5-lark-guides-cleanup-and-zero-credential-replay.md)满足。
5. 将候选路径交给实际增量规划器，UAT 工具单独变更只同步工具。加入急修工具白名单涉及规划器自身，首次合入整批会触发两站全量。后续只改两个急修 CLI 模块走 `tooling-only`。判断复用收益仍须另采一批符合条件的真实变更，不能用首次全量数据代替。

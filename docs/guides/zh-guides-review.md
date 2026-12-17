# 中文 Guides 翻译审校与维护指南（Localized Guides）

本指南面向**中文文档维护者与翻译审校人**，说明已迁入 Git 的中文 Cloud Guides 页面如何进行日常 PR 审校、在线改稿、暂缓处理与手工维护。

> **适用范围**为 `zilliztech/zdoc` 的 `localized-docs/zh-CN/guides/pages/<页面ID>/`。首批 95 篇核心开发指南曾通过飞书多维表格的 `Docs` 列切流。纯 Git 导航由 `toc/zh-CN/guides/` 维护。第 5 节的简写方案仍待上线。

---

## 1. 日常工作流：每天怎么运转？

![中文 Guides 日常审校流](../assets/zh-guides-daily-review-flow.png)

核心节奏非常简单：
1. **工作日北京时间 `08:00` 自动扫描**：`translate zh guides` 工作流自动对比每页“上次已审英文基线”和 `dev` 上最新英文 Guides：
   - 英文没实质变化 → 跳过，不打扰；
   - 存量页英文有增量改动 → 只翻译变动小节，**未涉及段落逐字保留**，按页开出/更新一个滚动 PR（`translate/zh-guides-<页面ID>`）；
   - 新接入且尚未有中文稿的页面 → 自动起草首译 PR（如实战首译案例 [`#1826`](https://github.com/zilliztech/zdoc/pull/1826)）。
   - *(急需立刻翻译单页时，也可在 GitHub Actions 手动运行 [translate zh guides](https://github.com/zilliztech/zdoc/actions/workflows/translate-zh-guides.yml)，填写 `page` 并把 `dry_run` 设为 `false`。)*
2. **你只需要审 PR → 决定合入或暂缓**：所有自动译稿都必须经人工审阅合入 `master`，绝不自动上线。
3. **发布**。PR 合入 `master` 后，常规 Fetch 按页面的发布目标和导航状态生成 `dev` 产物。标记为 `hidden` 的页面暂不开放路由。

> **当前通知设置**：团队过渡期间，仓库已通过 `FEISHU_NOTIFICATIONS_DISABLED=true` 暂关每日飞书群提醒卡片，目前直接在 GitHub Pull Requests 列表查看 `translate/zh-guides-*` 即可；后续团队全面铺开时再一键开启群日报。

---

## 2. 审阅一个中文翻译 PR 的标准步骤

打开任意 `translate/zh-guides-<页面ID>` PR，按 4 步走即可：

### 第一步：看 PR 描述里的审校摘要
PR 正文顶部会直接列出：
- **类型**：`增量更新` 或 `新页首译`；
- **英文 Diff 链接**：一键对照这次英文到底改了哪几行；
- **通道差异**：本次变动是否仅影响 UAT（`<NextChannel>`），还是同时影响 Prod；
- **自动检查结果**：未涉及段落逐字保留、术语契约与代码块保护、MDX/双通道校验、以及**待确认项数量**（不为 0 时重点核对每一条）。

### 第二步：核对译文，需要改动时直接在网页上改
- 在 PR 页面点 **Files changed**，只需看 `localized-docs/zh-CN/guides/pages/<页面ID>/source.md` 的变更（`.baseline.json` 由工具自动维护，**无需手改**）。
- 如果发现某句译文不够地道或术语要调整：**不需要拉到本地敲 Git 命令**，直接在 GitHub 的 `Files changed` 右上角点 `...` → **Edit file** 修改并提交到当前 PR 分支即可。
- 如果审校中途英文又更新了，下次定时任务会在原 PR 上追加新变化，并保留你已经改过的译文。

### 第三步：放行 CI 检查（Bot PR 实操提醒）
- 因为翻译 PR 是由 `github-actions[bot]` 创建的，在 PR 刚打开时，GitHub 默认会把 `pull_request` 触发的检查置为 **等待审批（`action_required`）**，页面可能暂时显示 `BLOCKED`。
- **处理方法**：你确认译文没问题后，在 PR 里提交 **Approve**（或在 Actions 提示处点 **Approve and run**），`localized-docs-validate`、`shared-docs-validate` 和 `site validation` 会自动跑绿，状态随即变为 `CLEAN`。

### 第四步：Squash and merge
- 所有必需检查（`localized-docs-validate`、`shared-docs-validate`）全绿后，点击 **Squash and merge** 合入 `master` 即可。只有合入 `master` 才会推进本页的已审英文基线。

---

## 3. 遇到“暂时不能发”或“中英文差异很大”怎么办？

系统给文档维护者留了 **3 档灵活开关**，完全不会阻塞其他页面：

| 场景 | 怎么做 | 系统行为 |
| --- | --- | --- |
| **短期等待**（等产品确认 / 等几天～2 周发版） | 保留当前 PR 不合入，给 PR 贴上 **`deferred`** 标签并在评论写明原因 | 英文无新变化不再重复打扰；英文再变时会同步刷新 PR 并标出累计变化 |
| **长期暂缓**（如海外已上，中国站 1 个月以上暂不上） | 关闭当前 PR，并在本页 `page.yaml` 中改 `mode: paused`（填写 `pause_reason`） | 不再自动开僵尸 PR，英文基线安全停在旧版不丢账；等中国站就绪再改回 `mode: incremental` |
| **整页手工维护**（如地域/合规差异极大，不适合自动翻译） | 在本页 `page.yaml` 中改 `mode: manual` | 工具绝不自动改写正文；英文变动时只发出变更提醒并附英文 Diff，由维护者直接手写 PR |

暂停翻译时，保留原有的英文绑定和发布配置，改为 `mode: paused`，填写 `pause_reason`，按需补充 `follow_up`。

> **注意**：`page.yaml` 中不要填写已废弃的 `owner` 或 `feishu_record_id` 字段（审校归属统一由 `.github/CODEOWNERS` 管理），否则 CI 会直接报错拦截。

---

## 4. 直接手改中文页 & 写法注意事项

**人永远是最高编辑权威**：你随时可以直接对 `localized-docs/zh-CN/guides/pages/<页面ID>/source.md` 提 PR 润色、修错别字或补充中国站独有说明：
- 手改内容沿用当前 `.baseline.json` 基线，**不会**在下一次自动增量翻译时被覆盖。
- 写作与审校时留意 3 个语法边界（CI `localized-docs-validate` 会自动检查）：
  1. **保留 `<NextChannel>` 双通道标签**：UAT 与 Prod 有差异的小节由 `<NextChannel>` 包裹，修改译文时保持标签成对闭合，不要误删。
  2. **代码块与锚点不要破坏**：多语言代码块（`Tabs` / fenced code）与标题锚点 `{#...}` 保持与英文一致，避免断链。
  3. **中文共享变量**：涉及中国站专用域名、产品名或地域默认值时优先复用 `config/guides/zh-CN/Variables.json`。

---

## 5. 新接入一页中文 Guides（纯 Git 提案，待上线）

在 `localized-docs/zh-CN/guides/pages/<页面ID>/` 新建 `page.yaml`。导航统一在 `toc/zh-CN/guides/` 按页面 ID 登记。

**翻译英文页**。共享页用下例。翻译 Cloud-only 页时把最后一行换为 `cloud_page: schema-best-practices`，保持两空格缩进。

```yaml
schema_version: 1
mode: incremental
en_source:
  shared_page: fmindex-index-type
```

1. 暂无译稿时，在同一 PR 的导航文件中添加 `- { page: <页面ID>, status: hidden }`。
2. 英文产物就绪后，等待翻译任务创建包含 `source.md` 和 `.baseline.json` 的首译 PR，审校后合入 `master`。
3. 准备发布时，从导航条目移除 `status: hidden`。只在 UAT 开放时保留 `channel: next`。

**中国站原创页**。在同一 PR 中提交以下配置、同目录的中文 `source.md` 和导航条目。不要添加 `en_source` 或 `.baseline.json`。默认编译到 `content/zh-CN/guides/tutorials/<页面ID>.md`。

```yaml
schema_version: 1
mode: zh_only
```

**何时需要额外配置**。新译页默认读取英文 `guides`、独立发版，并且只继承 `guides` 输出路径。若英文页仅有 BYOC 输出，应在 `en_source` 下写 `manual: guides-byoc` 并显式指定中文 `publish`。自定义中文路径或发布到 BYOC 也需显式填写 `publish`。

**维护已有页面**。保留原配置。删除 `publish` 会重新应用默认规则，可能改变文件路径或发布手册。部分未写 `publish` 的历史共享译页继续双发，详见[设计 12 §2.2](../design/12-cloud-only-guides.md)。

> 飞书过渡期曾通过 `Docs` 列和 `Release Channel` 登记新页。历史步骤见[设计 11 §6.2](../design/11-zh-cn-translation-pipeline.md)。

---

## 延伸阅读

- 完整中文翻译方案与设计背景：[中文 Guides 翻译方案（对齐稿）](../prd/zh-cn-guides.md)
- 异常与并发处理矩阵：[技术设计 11 · 中文翻译流水线](../design/11-zh-cn-translation-pipeline.md)
- 英文共享页维护方法：[英文共享页日常维护指南](./en-shared-guides.md)

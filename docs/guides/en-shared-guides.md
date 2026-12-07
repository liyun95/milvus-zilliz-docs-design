# 英文共享页日常维护指南（Shared Guides）

本指南面向**英文文档维护者**，说明已接入 Git 共享机制的 Cloud Guides 页面在日常写作、审阅上游更新与发版升版时的标准操作。

> **适用范围**：已在 `zilliztech/zdoc` `master` 的 `shared-docs/guides/pages/<页面ID>/` 建档、且飞书多维表格 `Docs` 列已切到 GitHub 链接的页面（当前首批 95 篇核心开发指南已上线，其余与 Milvus 同源的页面持续迁移中）。
> 未切流的存量页面仍按原飞书流程维护。

---

## 1. 一张图看懂“改哪里”

已切流的英文共享页遵循**“同源内容写一份，Cloud 差异单独配”**：

![共享页文件关系图](../assets/file-relationships.png)

| 你想改什么 | 去哪里改 | 会发生什么 |
| --- | --- | --- |
| **Milvus 与 Cloud 通用的正文、步骤、通用代码** | [`milvus-io/milvus-docs`](https://github.com/milvus-io/milvus-docs) 对应源文件 | 合入后，Cloud 每日定时任务会自动给 `zdoc` 开上游更新 PR（不会偷偷直接上线） |
| **Cloud 专属差异**（替换/补充/删除段落、Cloud CLI 示例、参数差异） | [`zilliztech/zdoc`](https://github.com/zilliztech/zdoc) `master` 分支 `shared-docs/guides/pages/<页面ID>/`（`page.yaml` 及同目录 Cloud 片段文件） | 提 PR 过 `shared-docs-validate` 后合入 `master`，下次 Fetch 发布生效 |
| **共享变量 / 链接映射 / 产品名规则** | `zdoc` `master` 分支 `shared-docs/guides/` 下的 `Variables.json`、`links.yaml`、`product-names.yaml` | 同上，按常规 PR 校验后合入 |
| **目录结构、排序、发布通道（`CURRENT` / `NEXT`）** | 飞书英文 Guides 多维表格 | Fetch 读取表格目录与通道，决定页面出现在导航的哪个位置以及发往 Prod 还是 UAT |
| **`lock.yaml`（上游版本锁定文件）** | **不要手改**（只由工作流自动写入） | 接入新页时由 `shared docs lock` 自动生成；上游更新与升版由对应自动化 PR 更新 |

> **重要提醒**：页面一旦切到 Git，**不要再去原飞书文档里修改正文**。飞书侧的改动不会生效，且系统已开启归属防护（`OWNERSHIP_WRITE_DENIED`），会拦截飞书回写。

### 线上真实范例参考

- **仅变量替换（整篇复用）**：[`delete-entities`](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/delete-entities)（仅 `page.yaml` + `lock.yaml`）
- **补充 Cloud CLI 示例**：[`filtered-search`](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/filtered-search)（`page.yaml` + `cloud-*-cli.md`）
- **替换与补充 Cloud 专属段落**：[`manage-collections`](https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/manage-collections)（`page.yaml` + `cloud-*.md`）

---

## 2. 四种日常操作

### 操作 A：审阅上游更新 PR（`shared-update/*`）

当 `milvus-docs` 有更新时，`zdoc` 的 `Shared Guides upstream update` 工作流会按日自动扫描并开出更新 PR（也可在 GitHub Actions 手动指定 `page` 和 `source_sha` 触发）。

审阅时重点看 4 件事：
1. **看 PR 摘要**：确认涉及哪些页面、上游变更了哪些内容，以及是否有“被 Cloud 替换掉的命名块发生变更”的提醒。
2. **看 CI 检查**：确认 `shared-docs-validate` 与相关校验全绿。如果上游把一个被 `transforms` 引用的命名块删了或改名了，CI 会红灯拦截，同时旧版本仍保持可发布。
3. **按需调整 Cloud 差异**：若上游新内容导致 Cloud 专属段需要同步调整，可直接在该 PR 分支上补充修改对应的 `cloud-*.md` 或 `page.yaml`。
4. **合入效果**：合入到 `master` 后，**只推进 UAT（`next` 通道）版本，不会立刻改动 Prod（`current` 通道）**，可安心先在 UAT 验收。

### 操作 B：发版升版（UAT → Prod）

当某批页面在 UAT（`next`）验收通过、准备随发版同步到 Prod（`current`）时：

![页面生命周期与双通道升版](../assets/page-lifecycle.png)

1. 打开 `zdoc` 的 GitHub Actions → 选择 **[Shared Guides promote](https://github.com/zilliztech/zdoc/actions/workflows/shared-docs-promote-guides.yml)** → 点击 **Run workflow**（分支选 `master`）。
2. 填写参数：
   - `jenkins_build`（或 `uat_build`）：本次通过验收的英文 UAT 构建编号；
   - `pages`：填 `all-eligible`（批量提升全部可升版页）或逗号分隔的页面 ID；
   - 建议先勾 `dry_run: true` 预览待升版清单，确认无误后再以 `dry_run: false` 正式生成 **Promotion PR**。
3. 审阅自动生成的 Promotion PR（确认 `lock.yaml` 中的 `current` 推进到已验收的 `next` 版本）并合入 `master`。
4. 下次常规 Fetch 发布后，Prod 与 UAT 即保持一致。

### 操作 C：新接入一页共享页

1. **在 `milvus-docs` 标好边界**（如该页有 Cloud 差异段）：按约定添加命名块注释（语法见[共享页写法速查](../prd/authoring-spec.md)）。
2. **在 `zdoc` `master` 新建目录**：创建 `shared-docs/guides/pages/<页面ID>/page.yaml` 与所需 Cloud 片段文件，在同仓库分支提 PR（**不要从 fork 提 PR**，否则 `shared docs lock` 无法自动写 `lock.yaml`）。
3. **等待自动锁版与校验**：PR 打开后，`shared docs lock` 会自动补上初始 `lock.yaml`，`shared-docs-validate` 会校验链接、变量、产品名和编译结果。
4. **合入并切飞书链接**：
   - PR 合入 `master` 后，**先确认当前没有正在运行的 `fetch lark docs`**；
   - 把飞书多维表格中该页的 `Docs` 列改为 `https://github.com/zilliztech/zdoc/tree/master/shared-docs/guides/pages/<页面ID>`；
   - 先跑一次只读 Fetch 验证（`publish=false, run_translations=false`），全绿后再走正式 Fetch 激活。

### 操作 D：下线不再维护的页面

1. 先在飞书多维表格把该页的 `Release Channel` 改为 `RETIRE-IN-NEXT` 并跑一次正式 Fetch（让系统记录退役前置状态）。
2. 确认无误后删除飞书表格中的该条记录，再跑正式 Fetch 清理线上产物（未先经过 `RETIRE-IN-NEXT` 直接删行会被系统判定为误删并拦截，报错 `OWNERSHIP_REVERTED`）。
3. 系统会自动关闭该页仍开着的上游更新 PR，并在后续 PR 校验中以 `RETIRE_DIR_LEFTOVER` 提醒你删除 `master` 上对应的页面目录。

---

## 3. 常见报错自助排查

| 现象 / 报错关键字 | 原因 | 怎么处理 |
| --- | --- | --- |
| `LOCK_FORK_PR` | 接入共享页的 PR 来自 fork 仓库，自动锁版无法回写分支 | 改用 `zilliztech/zdoc` 仓库内分支重新提 PR |
| `OWNERSHIP_WRITE_DENIED` | 飞书侧试图写入已被 Git 接管的页面路径 | 不要在飞书修改已切流页面，直接去 Git 提 PR |
| `OWNERSHIP_DUPLICATE_PATH` | 飞书表里同时存在两条指向同一输出路径/Slug 的记录（一条飞书、一条共享页） | 清理重复行，保证每页在多维表格中唯一归属 |
| `OWNERSHIP_REVERTED` | 已激活页在飞书里被改回飞书链接、取消发布状态，或未经 `RETIRE-IN-NEXT` 直接删行 | 恢复表格中的 GitHub 链接与状态；若真要下线请先走 `RETIRE-IN-NEXT` |
| 命名块找不到 / 产品名漏替换 / 断链 | 上游修改了块名、正文遗漏变量或 `links.yaml` 缺映射 | 按 CI 报错提示定位对应行号；详细规则查[共享页写法速查](../prd/authoring-spec.md) |
| 飞书刚改完 `Docs` 列就触发 Fetch 失败 | 在 Fetch 运行过程中修改了表格链接，触发漂移保护 | 避开定时 Fetch（北京时间 `02:00 / 10:00 / 18:00`）或等当前 Fetch 结束后重跑 |

---

## 延伸阅读

- 完整字段、命名块、`transforms` 语法与报错目录：[共享页写法速查](../prd/authoring-spec.md)
- 完整业务场景与验收规则：[Phase 1 产品需求](../prd/shared-guides.md)
- 工具侧 Fetch / 恢复 / 排障运维：[`zdoc/README.md`](https://github.com/zilliztech/zdoc/blob/master/README.md)

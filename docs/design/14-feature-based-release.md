# 14 按特性发布（Feature-based Release）

**决策记录 · 2026-12-21**　[产品需求](../prd/feature-based-release.md) · [实施计划](../implementation/feature-based-release.md) · [英文试点](../implementation/feature-release-pilot.md)

对照 [zdoc 基线](https://github.com/zilliztech/zdoc/tree/c6a0fb1b7c6c854aba580800796661e4e9123cac) 和[操作手册](https://github.com/zilliztech/zdoc/blob/master/runbook/release-channel-gating.md#releasing-one-feature-in-git-managed-guides)。下文第 1–5 节描述试点契约，第 6 节区分已验证能力和后续约束。

## 1. 分层与语法决策

```text
master    releases/features/<id>.yaml
          ├── cloud-docs 英文段落 → current / next 正文 → 产品过滤与编译
          └── toc 中英文单页     → 有效通道或隐藏状态 → 导航与路由
dev       验证过的同步候选 → Git Guides 发布 → publication.json
Jenkins   站点构建 → 环境验收 → 经审批部署指定镜像
```

- **内容归属**。新英文 Cloud 变更优先用 `<Feature>` 引用业务 ID。一个 ID 可以跨页，普通改字无需标记。选择独立的源稿语法可以同时表达新增、移除、替换和依赖。保留编译后已有的 `<NextChannel>` 契约，不引入 `<NextChannel feature="…">` 第二种作者语法。
- **视图生成**。[Cloud 编译器](https://github.com/zilliztech/zdoc/blob/master/packages/docs-tooling/src/cloud-docs/core/compile.ts)调用 `projectFeatures`。功能块在产品过滤和 Markdown 编译前消解。已有纯通道页继续走 `projectCurrentNext`。生成物沿用双通道合并和运行时。功能 ID 不用作浏览器开关。
- **所有权**。`master` 管声明、源稿和目录。同步验证后由发布流程写入 `dev` 产物。Shared 的 `lock.yaml` 和 WP13 保持独立。中文增量翻译消费已发布英文，所有中文源稿均拒绝原始功能块。中英文目录可各自引用声明。
- **部署**。站点与通道分别核验。`next` 通常用于 UAT，`current` 用于生产。两种内容可在同一镜像中，通道不能作为保密措施。修改声明后须重新构建，不能直接以旧预览镜像替代新候选。

## 2. 声明与依赖

[声明校验](https://github.com/zilliztech/zdoc/blob/master/packages/docs-tooling/src/features/schema.ts)按文件加载严格结构。以下示例位于 `releases/features/service-account.yaml`。

```yaml
id: service-account
summary: Replace custom API keys with service accounts
stage: next
sites: [en]
depends_on: []
```

必填 `id`、非空 `summary` 和 `stage`。文件名须与 ID 一致，ID 匹配 `^[a-z0-9]+(?:-[a-z0-9]+)*$`。可选 `schema_version` 仅支持 `1`。`sites` 默认包含 `en` 和 `zh-CN`，限制源稿及目录引用，不能用来跳过站点构建或阻止翻译。`depends_on` 默认为空列表。

依赖必须存在、无环且不重复。若 B 依赖 A，B 进入 `current` 前 A 必须已进入 `current`。撤回 A 前同样要检查已转正的 B。未声明或越站引用触发 `FEATURE_UNKNOWN_ID`，循环和逆序分别触发 `FEATURE_DEPENDENCY_CYCLE` 和 `FEATURE_DEPENDENCY_ORDER_INVALID`。

## 3. 正文与目录投影

[解析器和投影实现](https://github.com/zilliztech/zdoc/tree/master/packages/docs-tooling/src/features)处理英文 `cloud-docs/guides/pages/<page-id>/source.md`。`<Feature>` 无需 import。若功能在首个 H1 之前或内部开始，提供固定目录标签或元数据标题，否则侧栏可能显示页面 ID。

| 块类型 | 功能待发时的 current | next 以及功能转正后的 current |
| --- | --- | --- |
| 新增 | 空 | 新正文 |
| 移除 | 原文 | 空 |
| 替换 | `<Current>` | `<Next>` |
| 有直接后继的替换 | 按顺序选择已转正的最后一版，无则用原文 | 后继版本 |

### 3.1 正文示例

1. **新增**，直接写正文。
   ```mdx
   <Feature id="service-account">
   An organization service account can be assigned roles in selected projects.
   </Feature>
   ```
2. **移除**，用 `action="remove"` 包住旧文。
   ```mdx
   <Feature id="service-account" action="remove">
   Custom API keys are managed at the organization level.
   </Feature>
   ```
3. **替换**，用 `<Current>` 和 `<Next>` 表示新旧两版。
   ```mdx
   <Feature id="service-account">
     <Current>
     IAM resources control identities, credentials, and roles used by the Zilliz Cloud platform.
     </Current>
     <Next>
     IAM resources control the identities, credentials, and roles used by the Zilliz Cloud platform. These include users, groups, service accounts, API keys, and role assignments.
     </Next>
   </Feature>
   ```
4. **分两次更新同一段落**，在 `custom-retention.yaml` 中声明 `depends_on: [service-account]`。
   ```mdx
   <Feature id="service-account">
     <Current>版本 O（线上基线）</Current>
     <Next>版本 OA（service-account）</Next>
     <Next id="custom-retention">版本 OAB（custom-retention）</Next>
   </Feature>
   ```

### 3.2 表格整行替换

投影后两份表格必须各自合法。标签与行之间不留空行。

```mdx
| Resource | Display category | Available privileges | Object-level grant | Org Owner |
| --- | --- | --- | --- | --- |
| `group` | Identity | view, create, modify, delete | No | `*` |
<Feature id="service-account">
<Current>
| `custom_api_key` | Credential | view, create, modify, delete | No | `*` |
</Current>
<Next>
| `service_account` | Credential | view, create, modify, delete | No | `*` |
</Next>
</Feature>
| `org_role` | Role | view, grant | No | `*` |
```

同一段落、标题或表格内的不同功能须有先后关系，否则触发 `FEATURE_CONFLICT_UNORDERED`。真正独立的变更应拆成不同段落或表格。替换块仅允许一个直接后继。

### 3.3 单页目录绑定

仅在 `toc/{en,zh-CN}/guides/*.yaml` 的 `page` 项使用。示例需先登记两个独立页面。

```yaml
- group: Access Control
  pages:
    - platform-privileges
    - { page: service-accounts-v2,    feature: service-account }
    - { page: custom-api-keys-legacy, retired_by: service-account }
```

| 绑定 | stage 为 next | stage 为 current |
| --- | --- | --- |
| `feature` | `next` | `current` |
| `retired_by` | `retire-in-next` | `status: hidden`，保留源文件及挂载用于归属校验 |

[目录解析](https://github.com/zilliztech/zdoc/blob/master/packages/docs-tooling/src/toc/core/schema.ts)要求 `channel`、`feature`、`retired_by` 三选一或都省略。绑定不得与 `nav_only: true` 组合，也不能写在分组或链接上。同站点同一页面的所有挂载和手册必须使用相同绑定，不得搭配相反通道的挂载或快捷入口。检查父级限制、目标手册和直达 URL。待发的 `retired_by` 会将旧页解析为 `retire-in-next`。先处理旧页中的功能块、通道标签和通道代码指令，否则会触发 `RETIRE_IN_NEXT_WITH_NEXT_CHANNEL`。预览期间保留正式视图的旧文和原路由，实际移除后再提重定向变更。

### 3.4 校验与兼容

- 同页混用功能块与 `<NextChannel>` 或有效通道代码指令触发 `CLOUD_SOURCE_RAW_NEXT_CHANNEL_FORBIDDEN`。未迁移的旧页仍受支持。
- 禁止嵌套功能块。产品过滤器置于功能块内部。移除块不能有子分支，替换块必须成对且不得混入散落正文。
- 每次只验证候选的两个实际视图。测试另覆盖独立功能、直接后继、同表冲突及错误顺序。详见[功能测试](https://github.com/zilliztech/zdoc/tree/master/packages/docs-tooling/src/features/testing)。

## 4. 影响报告与构建范围

```bash
pnpm docs-tooling features report
pnpm docs-tooling features report --promote external-collection-structarray-projection
```

[报告](https://github.com/zilliztech/zdoc/blob/master/packages/docs-tooling/src/features/report.ts)读取工作区。第二条仅在内存中修改指定阶段并重验依赖。`features[].body` 和 `navigation` 列出引用，`changedCurrentBodies` 列出模拟前后正式正文投影变化的英文源文件。目录引用列表不能代替路由差异，报告也不涵盖翻译、链接、渲染或实际部署。

[发布规划器](https://github.com/zilliztech/zdoc/blob/master/packages/docs-tooling/src/toc/core/incremental-plan.ts#L252-L263)对声明变更采用中英文全量处理。影响报告不可直接作为增量构建清单。仅英文声明也需核查两站目录、翻译与手册输出。

## 5. 提升、撤回和证据

1. 作者以 `stage: next` 登记预览，经正常评审后跟进同步、发布收据、站点提交和 UAT 页面。
2. 转正时另提只改目标声明的 PR。文档负责人需审核转正、撤回和删除。CODEOWNERS 只能路由评审，分阶段强制审批尚未自动执行。
3. 校验 `publication.json` 中发布状态、站点提交与 `result_sha`，确认包含预期变更。记录新候选的提交和各站镜像摘要。核查新 `current` 包含 A、不含待发 B，`next` 仍包含两者。经 Jenkins 审批后按站部署已验收的同一摘要，并核查线上结果。
4. 延期可保持 `next`。撤回已转正的功能需先处理依赖，经评审改回 `next` 后重建重验。彻底取消还要恢复旧文、解除引用并检查目录。紧急恢复由发布负责人按运维流程恢复有成功生产发布记录的同站镜像，再协调源码状态。

## 6. 演进约束

[设计 14D](14d-cloud-release-batches.md)讨论多个作者按 Cloud 版本汇总、同一特性分批发布及 REST 联动。第一阶段沿用现有声明，共用开关的正文一起发布。按段落拆分的 `unit` 仅为后续备选方案。

[原始完整设计](https://github.com/liyun95/milvus-zilliz-docs-design/blob/54f3964fbd6b302eca6bfe432c8b3048ba497ae1/docs/design/14-feature-based-release.md)保留早期算法设想。[单功能工具](https://github.com/zilliztech/zdoc/blob/34f171baac54e6662afed7cddb8c27211685a9f5/runbook/feature-release.md)现已支持拟定阶段变更、差异比较、检查负责人批准、模拟 UAT 请求和核对部署及页面记录。它不触发部署。[设计 14A](14a-english-guides-uat.md)说明后续内部任务如何接入。以下能力按[实施计划](../implementation/feature-based-release.md)分别交付。

- 转正和撤回已完成[隔离 CI 对照](https://github.com/liyun95/zdoc/actions/runs/50974001481)。生产中的声明变更仍保守处理两站，Shared 页面按收据单独判定能否复用。自动验收限已授权环境。
- [急修提醒与迁移清单](14b-feature-lifecycle-audit.md)只提示待发分支可能遗漏的修改，并协助作者分类。迁移和清理需独立评审、可恢复并证明输出等价。暂不批量归类旧标签。
- 中文原生投影和译文复用优化须先证明翻译边界和手册兼容性。英文旧语法的弃用需单独决策，保留双通道运行时。

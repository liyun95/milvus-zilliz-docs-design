# StructArray 子字段投影 · 英文文档 UAT 复盘

2026-12-21，上海时间。试点把两篇英文指南中已有的预览段落改由[同一个声明](https://github.com/zilliztech/zdoc/blob/ecbd72cda69b3ff9d5411b4848aeeee4eede0585/releases/features/external-collection-structarray-projection.yaml)控制，保留产品过滤。验收范围为文档展示，止于英文 UAT。没有发布生产，也没有验证业务后端。

## 版本与页面

[内容 PR #2562](https://github.com/zilliztech/zdoc/pull/2562) → [同步 PR #2564](https://github.com/zilliztech/zdoc/pull/2564) → [发布任务](https://github.com/zilliztech/zdoc/actions/runs/50758878059) → [发布记录 3ca3f6d36](https://github.com/zilliztech/zdoc/blob/3ca3f6d3642477760f5e03091a88bd93b7da8425/generated/guides-publish-state.json) → 英文 UAT。源提交为 `ecbd72cda`，声明为 `stage: next`、`sites: [en]`。

| 英文页面 | SaaS 预览 | BYOC 预览 |
| --- | --- | --- |
| `external-collection-limits` | 目标段落出现 1 次 | 目标段落不可见 |
| `use-collection-from-a-dedicated-cluster-as-data-source` | 出现 1 次 | 出现 1 次 |

核对句首 `If the source collection has StructArray fields`。两个页面均为现有页面，没有新增目录绑定。四项均符合预期。复核时另查正式视图，避免产品过滤或通道条件失效。

## 关键路径

从 16:13:29 创建 PR 到 17:21:53 英文部署步骤结束为 **68 分 24 秒**，到 17:22:02 Jenkins 任务结束为 **68 分 33 秒**。页面验收在此后进行。并发步骤按墙钟时间计一次。

| 区间 | 耗时 |
| --- | ---: |
| 创建 PR 到合并 | 5 分 34 秒 |
| 同步排队、准备与精确候选验证 | 10 分 15 秒 |
| 生成、验证和发布 Git Guides | 35 分 44 秒 |
| 归档与收尾 | 7 秒 |
| 核验收据并触发 Jenkins | 1 分 20 秒 |
| Jenkins 构建与英文 UAT 任务 | 15 分 33 秒 |

Guides 发布占约 52%。声明只覆盖英文，实际仍处理英文 Shared 134 篇、Cloud 294 篇和中文 367 篇，共 795 篇。单次样本只能用作后续对照。

## 可复核的结果

在包含试点声明且阶段仍为 `next` 的 zdoc 版本运行以下只读模拟。

```bash
pnpm docs-tooling features report --promote external-collection-structarray-projection
```

`changedCurrentBodies` 应列出上述两篇英文源稿，`navigation` 为空。模拟不写文件。首次真实转正需要另建候选，验证新正式视图、待发功能和各站镜像。下一步按 [FF-WP1](tasks/FF-WP1-feature-release-pilot.md) 分别验证选择性发布、增量收益与部署版本核验。

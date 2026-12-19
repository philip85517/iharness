---
name: iharness-workflow
description: Match or switch the active workflow preset (software-dev, data-analysis, strategy-research) based on task nature and project context, or inspect stage gates.
---

# `/iharness-workflow` — 智能工作流路由与门禁查看

遵循 `.iharness/common/commands/workflow.md` 与 `.iharness/common/protocols/workflow-and-router.schema.md` 执行：

1. 读取 `.iharness/project/workflow/router.md` 及 `.iharness/common/library/workflow-presets/*.md`；
2. 结合当前项目背景与用户本次任务描述，判断最匹配的 Workflow Preset：
   - 若与默认工作流一致，直接列出当前 Stage 顺序、产物路径与退出门禁；
   - 若任务跨领域（如开发项目中要做数据分析或战略选型），先向用户一句话确认切换，再拷贝对应 Preset 至 `.iharness/project/workflow/active/`。
3. 如用户要新增或裁剪工作流阶段/门禁，在 `.iharness/project/workflow/active/` 中完成定制，稳定后可通过 `/iharness-promote` 提升至 `Common`。

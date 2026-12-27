---
name: ih-wf
description: Auto-route or switch workflow presets (software-dev, data-analysis, strategy-research), inspect stage gates, or run project engineering ops via ih ops.
---

# `/ih-wf` — 工作流智能路由、门禁与工程动作

遵循 `.iharness/common/protocols/workflow-and-router.schema.md`：

1. **任务级静默路由**：读取 `.iharness/project/workflow/router.md` 与预设库，直接按任务性质匹配最合适 Workflow（无需每次打断求确认），仅在 Pulse 头部标出 `auto-routed: <preset>`。
2. **查看与裁剪**：列出当前 Stage、产物自然路径与可判定退出门禁；若需定制，修改 `.iharness/project/workflow/active/<preset>.md`。
3. **统一工程高频动作**：通过 `ih ops <install|preview|build|test|deploy|db_backup>` 调用 `project-ops.yaml` 中登记的命令（标记 `require_confirm: true` 的高危动作须经用户确认后加 `--confirm`）。

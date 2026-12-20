---
name: iharness-init
description: Initialize iHarness in the current or target project, deploy Common and Project templates, interactively configure project goals, route the default workflow preset, and register chat slash commands. Use when setting up iHarness in a new project.
---

# `/iharness-init` — 向导式项目初始化

当用户在聊天框输入 `/iharness-init` 或要求接入 iHarness 框架时执行：

1. **确定目标项目目录与 CLI**：
   - 优先使用当前项目中的 `.iharness/common/commands/bin/iharness`；
   - 若项目尚未初始化，则使用全局主库 `/Users/zhoulin/Documents/iharness/common/commands/bin/iharness`。
   - 详细引导规程见 `/Users/zhoulin/Documents/iharness/common/commands/init.md`。
2. **交互式采集项目信息**（如用户未在消息中提供）：
   - 项目名称、一句话核心目标（Goal）、主要任务类型（`software-dev` / `data-analysis` / `strategy-research`）、以及需要注册聊天命令的终端环境（默认 `antigravity,codex,deepseek`，可选 `claude,cursor` 或 `all`）。
3. **执行初始化与命令注册**：
   ```bash
   /Users/zhoulin/Documents/iharness/common/commands/bin/iharness init <project-root> \
     --name "<ProjectName>" \
     --goal "<Goal>" \
     --preset "<PresetID>" \
     --targets "<antigravity,codex,deepseek,...>"
   ```
4. **引导完善 Project Context 并就绪验证**：
   - 引导用户补充 `.iharness/project/context/project.md` 中的范围边界、成功标准与 `glossary-and-constraints.md`；
   - 展示实例化后的 `.iharness/project/workflow/active/<preset>.md` 阶段与门禁，询问是否需要微调；
   - 确认就绪后询问是否创建第一张 Ticket（`/iharness-ticket`）。

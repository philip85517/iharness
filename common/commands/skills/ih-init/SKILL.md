---
name: ih-init
description: Initialize iHarness in the current or target project, deploy Common and Project templates, configure goals and project-ops, route default workflow, and register /ih-* slash commands.
---

# `/ih-init` — 向导式项目初始化

当用户输入 `/ih-init` 或请求接入 iHarness 时执行（若尚未安装全局插件，先参考 `BOOTSTRAP.md` 完成拉取）：

1. **定位 CLI**：优先 `.iharness/common/commands/bin/ih`，未初始化项目回退 `~/Documents/iharness/common/commands/bin/ih`（或先 `git clone https://github.com/philip85517/iharness.git ~/Documents/iharness`）。
2. **采集必要信息**（如未提供）：项目名称、一句话目标、`default_workflow`（`software-dev` / `data-analysis` / `strategy-research`）、目标端（默认 `antigravity,codex,deepseek`）。
3. **执行部署与注册**：
   ```bash
   ih init <project-root> --name "<Name>" --goal "<Goal>" --preset "<Preset>" --targets "antigravity,codex,deepseek"
   ```
4. **引导配置**：
   - 完善 `.iharness/project/context/project.md` 范围与验收标准；
   - 按需填写 `.iharness/project/context/project-ops.yaml`（`preview` / `build` / `test` / `deploy` / `db_backup`）；
   - 询问是否用 `/ih-ticket` 创建第一张任务单。

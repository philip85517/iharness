# iHarness 冷启动引导提示词 (`BOOTSTRAP.md`)

> **适用场景**：当你打开一台新电脑、新建一个空白项目、或使用尚未挂载全局 Plugin 的对话终端（Antigravity / Codex / DeepSeek Harness / Claude Code / Cursor），在运行 `/ih-init` 之前，把下面这段引导提示词直接发给当前 Agent，让它自动完成所有前置拉取、环境检查与插件/命令注册。

---

## 一键复制发给 Agent 的引导提示词

```text
请帮我为当前工作区完成 iHarness 的前置安装、环境检查与初始化引导（遵循 BOOTSTRAP 流程）：

1. 检查本地环境：确认 python3 (>=3.10) 与 git 可用。
2. 定位或拉取 iHarness 上游工程源：
   - 若本机已存在 `~/Documents/iharness`（或你指定的上游路径），执行 `git pull` 更新至最新；
   - 若不存在，请将其克隆到 `~/Documents/iharness`：
     `git clone https://github.com/philip85517/iharness.git ~/Documents/iharness`
3. 安装/挂载当前终端的全局或工作区命令入口：
   - 确认 CLI `~/Documents/iharness/common/commands/bin/ih`（及 `iharness`）可执行；
   - 若当前环境为 Antigravity 且尚未挂载全局插件，提示或协助将 `~/.gemini/config/plugins/iharness` 软链接至 `~/Documents/iharness`。
4. 启动交互式项目初始化（对应 `/ih-init`）：
   - 先用一句话问清我的：项目名称、一句话核心目标、主要任务类型（software-dev / data-analysis / strategy-research）以及需要注册斜杠命令的终端；
   - 运行 `ih init <当前项目目录> --from ~/Documents/iharness --targets antigravity,codex,deepseek` 完成底座部署与 `/ih-*` 命令注册；
   - 最后引导我补齐 `project.md` 边界和 `project-ops.yaml` 高频工程命令（如 preview / build / deploy / db_backup），并建立第一张 Ticket。
```

---

## 上游仓库与核心文档入口
- **远端 Git 地址**：https://github.com/philip85517/iharness.git
- **Common 规范源**：`common/`（行为准则、协议、CLI、Workflow Presets）
- **Project 初始模板**：`common/library/project-template/`
- **设计输入、决策与审核文档**：`docs/`

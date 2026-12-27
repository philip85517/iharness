# 统一命令注册表 (`/ih-*` & `ih` CLI) — Draft v0.2

为降低高频输入负担并兼容 Antigravity、Codex、DeepSeek Harness (`dsh`)、Claude Code 与 Cursor 的聊天框 `/` 自动补全，所有命令统一采用短前缀 **`/ih-<action>`**（底层零依赖 CLI 为 `common/commands/bin/ih` / `iharness`）。

| 聊天框短命令 | 核心用途 | 底层 CLI 对应 |
| :--- | :--- | :--- |
| **`/ih-init`** | 部署 Common+Project、引导填写目标与 `project-ops`、注册各端 `/ih-*` 命令（冷启动见 `BOOTSTRAP.md`） | `ih init [--from <git-url>] [--self-host] --targets ...` |
| **`/ih-ticket`** | 建单、串联 `prev/next`、留存原文 `INP-xxx`、**零 Token 加载/检索/冷压缩**、Worktree 管理 | `ih ticket new` / `input add` / `load` / `search` / `compact` / `wt` |
| **`/ih-wf`** | 任务级静默路由匹配、查看 Stage 门禁、调用项目高频工程命令（编译/预览/部署/DB备份） | `ih ops <install\|preview\|build\|test\|deploy\|db_backup>` |
| **`/ih-status`** | 跨本地全量 Worktree 扫描、刷新索引与看板、**Bad Case 阈值提醒**、输出含前情提示的 Pulse 卡 | `ih status` / `ih retro list` |
| **`/ih-review`** | 输出表格/图文 **Decision Card**、留存评审批注、Promote 正式文档并更新 `artifacts.yaml` | *(遵循 `input-and-review-lifecycle.md`)* |
| **`/ih-close`** | 门禁验收、记录 Bad Case（如触发熔断/多轮返工）、原地关单、刷新索引 | `ih close` / `ih retro add` |
| **`/ih-promote`** | 执行 Diff-Gate 区分 Common/Project 变更、辅助 Cherry-pick 上推或回滚 | `ih promote-diff` |
| *(端侧适配)* | 刷新 Antigravity / Codex / DeepSeek Harness / Claude Code / Cursor 聊天框注册 | `ih register --targets all` |

> **自举提示**：在 iHarness 上游主仓自身内部直接运行 `./common/commands/bin/ih`（初始化自身使用 `--self-host`）。

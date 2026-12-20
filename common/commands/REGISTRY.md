# 统一命令注册表 (`/iharness-*`) — Draft v0.1

为了兼容 Antigravity、Codex、Claude Code 与 Cursor 的聊天框 `/` 斜杠菜单补全（避免空格与冒号解析差异），所有核心工作流命令统一命名为 **`/iharness-<action>`**（同时提供零依赖 CLI：`common/commands/bin/iharness`）。

| 聊天框命令 | 核心用途 | 触发时机 | 底层 CLI / 真源对应 |
| :--- | :--- | :--- | :--- |
| **`/iharness-init`** | **第一入口**：部署 Common+Project、引导填写目标、路由预设并向各 App 注册聊天命令 | 新项目接入 iHarness 时第一步 | `iharness init --targets ...` |
| **`/iharness-ticket`** | 新建任务单（时间+Hash ID）、串联前后 `prev/next`、追加原始输入 `INP-xxx` | 开启新任务或接收新需求碎片时 | `iharness ticket new` / `input add` |
| **`/iharness-workflow`** | 根据任务性质做智能路由、查看当前 Stage 门禁、切换或新增 Workflow Preset | 切换任务类型或新增领域工作流时 | *(读 `router.md` + `presets/`)* |
| **`/iharness-status`** | 跨本地全量 Worktree 实时扫描，刷新索引与 `dashboard.md`，输出三问 Pulse（Goal/Progress/Gap） | 随时查进度、防走偏检查、换班接手时 | `iharness status` |
| **`/iharness-review`** | 整理碎片输入生成带 `[src: INP]` 引用的图文草稿、记录批注、并确认 Promote 进正式文档 | 阶段设计评审 / PRD / 架构确认时 | *(遵循 `input-and-review-lifecycle.md`)* |
| **`/iharness-close`** | 一键关单：生成关单摘要与 `tags`、校验产出台账、改状态为 `closed`、刷新索引与看板 | 任务验收通过、准备合并分支时 | `iharness close` |
| **`/iharness-promote`** | 对 `.iharness/` 执行 Diff-Gate，识别 `Common` vs `Project` 变动，辅助 Cherry-pick 上推或回滚 | Worktree 实验成功准备合并/推送时 | `iharness promote-diff` |
| *(CLI 独立适配命令)* | 单独刷新或扩展各 App 聊天框斜杠命令注册（Antigravity / Codex / DeepSeek Harness / Claude / Cursor） | 需要新增端侧适配时 | `iharness register --targets all` |

> **自举提示**：在 iHarness 上游主仓自身内部可直接运行 `common/commands/bin/iharness`（初始化主仓自身时使用 `init . --self-host`）。

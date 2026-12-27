# InfraHarnessFramework (iHarness) — Draft v0.2

> **状态**：v0.2 审阅修订版（已采纳并落地 23 条内联评审意见）  
> **冷启动引导**：首次在全新环境接入见 [BOOTSTRAP.md](./BOOTSTRAP.md)  
> **上游理念入口**：Google Drive `InfraHarnessFramework / Harness 框架原则与提示词`  
> **远端工程源（Git Origin）**：https://github.com/philip85517/iharness.git

## 1. 整体架构：上游分离，下游单点部署，验证后 Promote

```text
上游规范源（https://github.com/philip85517/iharness.git）      下游项目（单点部署与本地迭代）
├── common/ (全局 Common 仓)                 ──ih init──▶   <project>/.iharness/common/
└── common/library/project-template/ (模板)  ──ih init──▶   <project>/.iharness/project/
                                                                   │
                                     在独立 git worktree (`ih wt`) 中试错与迭代
                                                                   │
                                     Merge/Push 前触发 Diff-Gate ◀──┘
                                       ├── 失败 → ih wt drop（零污染丢弃）
                                       └── 有效 → Cherry-pick Promote 回上游仓
```

## 2. 目录导航

- `BOOTSTRAP.md`：`init` 之前用于引导任意新终端 Agent 自动检查、拉取与装配的提示词
- `common/`：跨项目长期复用的通用规范、协议、CLI/Skills 与预设库
  - `constitution/`：`AGENTS.md`、分层边界与 Git 追踪规则、模型预设档位、门禁/熔断与 Bad Case 自迭代
  - `protocols/`：ID/分片/冷压缩与零 Token 检索（`ih load`/`search`/`compact`）、Pulse & Decision Card、输入溯源、多 Worktree 协同、Workflow & 静默路由
  - `evolution/`：Worktree 即实验沙盒、Diff-Gate、Cherry-pick Promote 与回滚规程
  - `commands/`：统一 `/ih-*` 短命令表、Skills 真源（`skills/ih-*`）与零依赖 CLI（`commands/bin/ih` / `iharness`）
  - `library/`：`workflow-presets/`（`software-dev`、`data-analysis`、`strategy-research`）、通用 `skills/`、`project-template/`（含 `project-ops.yaml`）
- `docs/`：项目输入原文、架构决策与审核汇总（中英文双语）
  - 输入原文：[中文](./docs/inputs/2026-12-19-founding-inputs.zh.md) / [English](./docs/inputs/2026-12-19-founding-inputs.en.md) / [Google Doc 快照](./docs/inputs/gdoc-harness-principles-raw.zh.md)
  - 决策讨论：[中文](./docs/discussions/2026-12-19-v0.1-design-decisions.zh.md) / [English](./docs/discussions/2026-12-19-v0.1-design-decisions.en.md)
  - 评审总包（v0.2）：[中文](./docs/reviews/2026-12-20-p0-review-pack.zh.md) / [English](./docs/reviews/2026-12-20-p0-review-pack.en.md)
- **多端 Plugin + Workspace Skill 兼容封装**：
  - 仓库根内置 `plugin.json`、`.claude-plugin/plugin.json`、`rules/AGENTS.md`、`skills/ih-*`、`AGENTS.md`、`.agents/`、`.claude/`、`.cursor/`，开箱兼容 **Antigravity、Codex、DeepSeek Harness (`dsh`)、Claude Code、Cursor**。

## 3. 快速体验（`ih` CLI）

```bash
# 1. 从远端或本地初始化目标项目并注册 /ih-* 短命令
./common/commands/bin/ih init /path/to/your-project \
  --from https://github.com/philip85517/iharness.git \
  --name "DemoProject" --goal "验证 iHarness v0.2 闭环" --preset software-dev

# 2. 创建 Worktree 与 Ticket、零 Token 加载/检索、工程动作与关单
./common/commands/bin/ih wt new feat/demo --title "示例任务"
./common/commands/bin/ih load <ticket-id>
./common/commands/bin/ih search "关键词" --scope all
./common/commands/bin/ih ops list
./common/commands/bin/ih status
```

# InfraHarnessFramework (iHarness) — Draft v0.1

> **状态**：P0 骨架与核心规范草案（待逐项 Review 确认）  
> **上游理念入口**：Google Drive `InfraHarnessFramework / Harness 框架原则与提示词`  
> **本地运行态真源（SSOT）**：`/Users/zhoulin/Documents/iharness`  
> **远端工程源（Git Origin）**：https://github.com/philip85517/iharness.git

## 1. 整体架构：上游分离，下游单点部署，验证后 Promote

```text
上游规范源（长期维护）                      下游具体项目（单点部署与本地迭代）
├── common/ (独立全局 Common 仓)    ──copy──▶  <target-project>/.iharness/common/
└── project-template/ (Project 模板) ─copy──▶  <target-project>/.iharness/project/
                                                    │
                    在独立 git worktree 中做真实任务试错与局部规则调整
                                                    │
                    Merge/Push 前触发 Diff-Gate ◀────┘
                      ├── 失败/无效 → git worktree remove（零污染丢弃）
                      └── 有效规则  → cherry-pick / promote 回 common 或 project 仓
```

## 2. 目录导航

- `common/`：跨项目长期复用的通用规范、协议、命令与预设库
  - `constitution/`：通用行为准则（`AGENTS.md`）、分层边界、任务与模型分级、门禁与防走偏熔断
  - `protocols/`：ID/分片/链表规范、Pulse 监控与 Dashboard 协议、输入溯源与评审生命周期、多 Worktree 协同、Workflow & Router 契约
  - `evolution/`：Worktree 即实验沙盒、Diff-Gate、Cherry-pick Promote 与回滚规程
  - `commands/`：统一 `/iharness-*` 命令契约、Skill 真源（`skills/`）与零依赖 CLI 驱动（`commands/bin/iharness`）
  - `library/`：可不断扩展的 `workflow-presets/`、通用 `skills/`、`project-template/`
- `common/commands/bin/iharness`：可执行的本地核心 CLI（支持 `init`、`register`、`ticket`、`input`、`status`、`close`、`promote-diff`）
- `docs/`：项目初始输入原文、架构决策与待审核总包（中英文双语）
  - 输入原文：[中文](./docs/inputs/2026-12-19-founding-inputs.zh.md) / [English](./docs/inputs/2026-12-19-founding-inputs.en.md) / [Google Doc 快照](./docs/inputs/gdoc-harness-principles-raw.zh.md)
  - 决策讨论：[中文](./docs/discussions/2026-12-19-v0.1-design-decisions.zh.md) / [English](./docs/discussions/2026-12-19-v0.1-design-decisions.en.md)
  - 待审核总包（P0）：[中文](./docs/reviews/2026-12-20-p0-review-pack.zh.md) / [English](./docs/reviews/2026-12-20-p0-review-pack.en.md)
- **多端 Plugin + Workspace Skill 兼容封装**：
  - 仓库根已内置 `plugin.json`、`.claude-plugin/plugin.json`、`rules/AGENTS.md`、`skills/`、`AGENTS.md`、`.agents/`、`.claude/`、`.cursor/`，开箱兼容 **Antigravity、Codex、DeepSeek Harness (`dsh`)、Claude Code、Cursor**。

## 3. 快速体验 P0 闭环

```bash
# 1. 初始化一个目标项目（拷贝 Common + Project 模板并引导配置）
/Users/zhoulin/Documents/iharness/common/commands/bin/iharness init /path/to/your-project \
  --name "DemoProject" \
  --goal "验证 iHarness 核心闭环" \
  --preset software-dev

# 2. 在目标项目中创建 Ticket、记录原始输入、查看跨 Worktree 态势、关单
cd /path/to/your-project
/Users/zhoulin/Documents/iharness/common/commands/bin/iharness ticket new "实现用户登录" --workflow software-dev
/Users/zhoulin/Documents/iharness/common/commands/bin/iharness status
```

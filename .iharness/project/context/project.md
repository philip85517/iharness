---
project_name: iHarness
goal: "构建持续自进化、可感知、可控的跨端 AI Harness 框架（P0 Review → 基准验证 → V1.0）"
common_version: 0.1
template_version: 0.1
default_workflow: software-dev
gdoc_url: "https://docs.google.com/document/d/1nodxhXA2M2pQpB4beqpgRIDtmxK-oNIbIjjeQM-jknc"
upstream_repo: "https://github.com/philip85517/iharness.git"
upstream_common_dir: /Users/zhoulin/Documents/iharness/common
created_at: "2026-12-20T12:02:00+08:00"
---

# 项目概览与成功标准 (`project.md`)

> 本仓库自身以 `--self-host` 模式运行 iHarness，直接复用根目录 `common/`，不复制冗余副本。

## 1. 核心目标（Goal）
- 构建可跨项目复用、跨主流 AI 编码终端（Antigravity、Codex、DeepSeek Harness、Claude Code、Cursor）兼容、过程可感知（Pulse 三问）且支持 Worktree 试错与 Cherry-pick Promote 的 AI Engineering Harness 框架。

## 2. 范围边界（Scope）
- **V1 要做什么**：
  - P0 核心规范体系、零依赖 Python CLI（`common/commands/bin/iharness`）、3 套可路由 Workflow Presets；
  - 跨多端聊天框命令注册与 Plugin/Workspace Skill 标准封装；
  - 完成 P0 逐项 Review 修订，并基于 2~3 个真实历史基准任务完成第 5 步 A/B 效果验证后定版 V1.0。
- **明确不做什么（Out of Scope）**：
  - V1 不引入重型外部数据库或后台 Daemon 服务，保持 Git-native + 零依赖 CLI；
  - 不在项目间自动强同步修改，坚持验证后显式 Cherry-pick Promote。

## 3. 成功标准（Success Criteria）
- **可感知**：任意时刻通过 `/iharness-status` 一眼看清所有活跃 Worktree 的 `Goal / Progress / Gap`；
- **防膨胀与零冲突**：多 Worktree 并发建单/追加输入合并不撞车，单分片受控且冷热分离；
- **效果可验证**：第 5 步对比基准任务时，人工返工次数、走偏次数与上下文成本较基线明显改善。

## 4. 外部真源与参考索引
- 上游 Google Doc：[Harness 框架原则与提示词](https://docs.google.com/document/d/1nodxhXA2M2pQpB4beqpgRIDtmxK-oNIbIjjeQM-jknc)（Folder: `18BSY4DhueODRTNqBVlCeVSPN-neE6CkG`）
- 远端 Git 仓库：https://github.com/philip85517/iharness.git
- 当前待审核总包：[docs/reviews/2026-12-20-p0-review-pack.zh.md](../../docs/reviews/2026-12-20-p0-review-pack.zh.md)

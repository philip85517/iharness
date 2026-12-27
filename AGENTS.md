<!-- iharness:start -->
# iHarness Upstream Engineering Context

本仓库是 **iHarness (InfraHarnessFramework)** 的上游主仓，同时以标准 **Plugin + Workspace Skills** 形态兼容 Antigravity、Codex、DeepSeek Harness (`dsh`)、Claude Code 与 Cursor。

## 核心入口
- **冷启动引导（`init` 前使用）**：`BOOTSTRAP.md`
- **通用行为准则（v0.2 含 Pulse / Decision Card / 10轮-3次熔断 / Bad Case 复盘）**：`common/constitution/AGENTS.md`
- **分层加载与 Git 追踪边界**：`common/constitution/layering-and-boundaries.md`
- **门禁、熔断与 Bad Case 自迭代**：`common/constitution/checkpoints-and-drift.md`
- **待审核草案与评审记录**：`docs/reviews/2026-12-20-p0-review-pack.zh.md`（[English](./docs/reviews/2026-12-20-p0-review-pack.en.md)）
- **可用短斜杠命令 Skills**：`/ih-init`、`/ih-ticket`、`/ih-wf`、`/ih-status`、`/ih-review`、`/ih-close`、`/ih-promote`
<!-- iharness:end -->

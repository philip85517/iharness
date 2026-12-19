---
name: iharness-status
description: Scan all local git worktrees and iHarness tickets, rebuild the derived TSV index and dashboard, and report a plain-language Goal/Progress/Gap Pulse check.
---

# `/iharness-status` — 跨 Worktree 态势感知与防走偏检查

遵循 `.iharness/common/commands/status.md` 与 `.iharness/common/protocols/pulse-and-dashboard.md` 执行：

1. 运行 CLI 扫描本地全量 Git Worktree 并刷新派生索引与驾驶舱：
   ```bash
   .iharness/common/commands/bin/iharness status --project-root .
   ```
2. 读取最新 `.iharness/project/workspace/runtime/dashboard.md` 及活跃 `ticket.md` 的 `Current Pulse`（**禁止全量读取历史冷 JSONL 分片**）。
3. 用**通俗人话**（禁止工具流水账）向用户输出 Pulse 汇报：
   - 先报 **🚨 需人工拍板 / 阻塞 / 偏离警告**；
   - 再逐个活跃任务汇报：**目标锚点 (Goal)**、**近期实质进展 (Progress)**、**未闭合 Gap 与走偏自检 (Gap)**、以及 **下一步 (Next)**。

# `/harness:status` — 跨 Worktree 态势感知与防走偏检查

## 1. 触发场景
- 用户想知道“Agent 现在在干嘛、进展到哪、有没有跑偏、和目标还有什么 Gap”；
- 新开会话接手（Shift-Change）前快速恢复全局上下文；
- 多 Worktree 并行时统筹全局进度。

## 2. 执行动作
1. 运行 CLI 扫描本地全量 `git worktree` 与所有 Ticket：
   ```bash
   iharness status
   ```
2. CLI 自动更新 `runtime/tickets.index.tsv`、`runtime/worktrees.md` 与 `runtime/dashboard.md`。
3. Agent 基于最新 `ticket.md`（不加载冷历史 JSONL），向用户输出**通俗人话版 Pulse 汇报**：
   - 先报 **🚨 需人工拍板 / 阻塞 / 偏离警告**；
   - 再报每个活跃任务的 **Goal（目标） / Progress（近期实质成果） / Gap（未闭合差距） / Next（下一步）**。

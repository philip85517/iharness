# Pulse 监控卡与 Dashboard 聚合协议 (Draft v0.1)

## 1. `ticket.md` 中的 Pulse 快照规范

每个活跃 `ticket.md` 顶部正文区固定维护一份 **Current Pulse**（原地覆盖更新，保持 ≤30 行）：

```markdown
## Current Pulse
- **Updated**: 2026-12-19T20:15:00+08:00 (Turn 4)
- **Goal**: <一句话目标锚点>
- **Stage**: <Workflow · Stage X/Y · 当前门禁>
- **Progress**:
  - <结果1（含产物路径或验证结果）>
  - <结果2>
- **Gap & Drift**:
  - 对齐度: 正常 | 轻微偏离 | 需纠偏
  - 未闭合 Gap: <距当前门禁还缺什么 / 未验证假设>
  - 需人工决策: 无 | <具体待拍板项>
- **Next**: <下一步动作>
```

## 2. 跨 Worktree 聚合驾驶舱（`runtime/dashboard.md`）

为解决多 Worktree 并发时互相看不见的问题，Dashboard 由 CLI 工具扫描生成，**不作为人工或并发分支提交物**：

1. 执行 `git worktree list --porcelain` 获取本机所有活跃 Worktree 路径；
2. 逐一扫描各 Worktree 下 `.iharness/project/workspace/tickets/*/ticket.md`（若同一 Ticket 在多个分支存在，优先取最新 `Updated` 或当前 Worktree 版本并标注分支来源）；
3. 输出 `runtime/dashboard.md`，固定分三区展示：
   - **🚨 需人工介入 / 阻塞 / 偏离警告**（`Needs Human != 无` 或 `status == blocked` 或 `对齐度 != 正常`）
   - **🔄 进行中任务（In Progress）**：展示 `Ticket ID | Worktree | Stage | Goal | Latest Progress | Gap`
   - **✅ 最近已关闭（Recently Closed）**：展示近 10 条关单摘要与耗时/Outcome 指标。

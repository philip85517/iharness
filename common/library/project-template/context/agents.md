# 本项目 Agent 角色与并发配额配置

- max_parallel_worktrees: 3
- default_drift_turn_limit: 5
- default_retry_limit: 2

## 推荐角色分工
- **Coordinator（主控）**：负责路由、拆分 Ticket、维护 `ticket.md` Pulse 与关单收口。
- **Worker（执行）**：在独立 Worktree 或角色草稿区工作，按当前 Stage 门禁交付结果。
- **Alignment Reviewer（防走偏审计）**：关键节点仅基于 `原始 Goal + Input` vs `产物 Diff` 做只读核验。

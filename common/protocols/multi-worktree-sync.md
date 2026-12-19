# 多 Worktree 协同与单 Worktree 并发防踩踏协议 (Draft v0.1)

## 1. 跨 Worktree 并行铁律

1. **一任务一 Worktree**：并行开发多个独立任务时，使用独立分支与独立 Worktree；每个 Worktree 仅修改自己对应的 `tickets/<ticket-id>/` 目录与业务代码。
2. **共享实时感知**：通过 `iharness status` 扫描本地全部 Worktree 的 `ticket.md`，在任何分支都能看到全局进展与其它 Worktree 的阻塞状态，无需提前 merge。
3. **未追踪环境文件处理**：新建 Worktree 时，若项目存在 `.env` 等本地依赖配置，由项目初始化钩子按需安全链接或提示，不把敏感凭证写入 `.iharness/`。

## 2. 单 Worktree 内多 Agent 并发防踩踏

当同一 Worktree 内同时派发多个子 Agent（如架构师 + 安全审计 + 评审员）协同处理同一个 Ticket 时：
- **只读共享，写操作分片隔离**：
  - 子 Agent **禁止**直接并发覆写同一个 `ticket.md` 或同一个 `drafts/<topic>.md`；
  - 子 Agent 的分析与批注写入带自身角色名的文件：`drafts/<topic>-<role>.md` 或 `inputs/cmt-<role>-<ts>.md`；
- **主控单点收口**：由主控 Agent 汇总各子 Agent 的结论与 Gap，统一更新 `drafts/<topic>.md` 与 `ticket.md` 的 `Current Pulse`。

# 运行态派生视图区 (`runtime/`)

> **重要**：本目录属于本地派生缓存，已在 `.gitignore` 中忽略，**严禁跨分支手动合并**。

运行 `iharness status` 时会自动从本地所有活跃 Worktree 与主干 `tickets/` 秒级重建：
- `tickets.index.tsv`：单行轻量全量检索索引
- `worktrees.md`：活跃 Worktree 与 Ticket 绑定表
- `dashboard.md`：聚合态势驾驶舱（需人工介入 / 进行中 Pulse / 最近关闭）

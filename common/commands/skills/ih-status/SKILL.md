---
name: ih-status
description: Scan all local git worktrees, rebuild TSV index and dashboard, check unresolved Bad Cases, and report a concise Pulse check with Recap/Goal/Progress/Gap.
---

# `/ih-status` — 全局态势、防走偏 Pulse 与 Bad Case 提醒

1. 运行代码级扫描刷新索引与驾驶舱：
   ```bash
   ih status --project-root .
   ```
2. 读取 `.iharness/project/workspace/runtime/dashboard.md`（若需查单任务细节，使用 `ih load <id>`，禁读冷分片）。
3. 用**少套话、表格/短句优先**的人话输出汇报：
   - 先报 **🚨 阻塞 / 待拍板 Decision Card / Bad Case 达阈值提醒**；
   - 再报各活跃任务的 **前情提示 (Recap) / 目标 (Goal) / 进展 (Progress) / Gap 自检 / 下一步**。

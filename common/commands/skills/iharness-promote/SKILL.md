---
name: iharness-promote
description: Run Diff-Gate on .iharness/ changes in the current worktree to classify Common vs Project improvements and guide cherry-pick promotion upstream or clean rollback.
---

# `/iharness-promote` — Diff-Gate 上推与回滚

遵循 `.iharness/common/commands/promote.md` 与 `.iharness/common/evolution/worktree-exp-and-promote.md` 执行：

1. 运行 Diff-Gate 检查 `.iharness/` 的变更分类：
   ```bash
   .iharness/common/commands/bin/iharness promote-diff --project-root .
   ```
2. 向用户清晰展示分类结果，并请求三选一拍板：
   - **Promote**：将确认有效的 `Common` 或可复用 `Workflow/Skill` 改动（剥离项目专有敏感信息后）Cherry-pick 同步回上游 `/Users/zhoulin/Documents/iharness/common/`；
   - **仅留在本项目**：随本项目分支合并，不上推全局；
   - **回滚**：在 Worktree 中直接丢弃该改动或对已上推 Commit 执行 `git revert`。
3. 如用户同意 Promote，协助完成同步或输出干净 Patch 并同步刷新下游 `.agents/` / `.claude/` 等注册适配器。

---
name: ih-promote
description: Run Diff-Gate on rules/workflows changes, separate Common vs Project candidates, and cherry-pick upstream or revert safely.
---

# `/ih-promote` — Diff-Gate 上推与回滚

1. 运行 Diff-Gate 检查变更分类：
   ```bash
   ih promote-diff --project-root .
   ```
2. 向用户输出 **Decision Card** 说明变更所属域（`Common` 候选 vs `Project 模板` 候选 vs 本项目实例）及影响面，由用户拍板：
   - **Promote**：剥离项目敏感信息后 Cherry-pick 回上游 `https://github.com/philip85517/iharness.git`；
   - **留在本项目**：随本项目分支合并；
   - **回滚**：Worktree 丢弃或 `git revert`。

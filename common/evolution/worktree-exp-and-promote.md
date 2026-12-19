# Worktree 试错、Diff-Gate、Promote 与回滚规程 (Draft v0.1)

## 1. 核心理念：Worktree 即实验沙盒

不单独维护容易上下文污染的“静态实验记录区”。每一次在独立 `git worktree` 中完成的真实任务，本身就是对当前 Harness 规则的一次实战检验。

## 2. 候选规则灰度流程

1. **派生与微调**：在项目新拉出的 `worktree` 中，直接修改 `.iharness/common/` 或 `.iharness/project/` 里的某条规则、Prompt 或 Workflow 门禁，随后正常执行真实任务。
2. **直接评估结果**：
   - **效果差 / 徒增复杂度**：直接丢弃该 Worktree（`git worktree remove`），或仅保留业务代码、丢弃 `.iharness/` 变更，主干零污染。
   - **效果明显改善**：进入 Merge/Push 前的 **Diff-Gate**。

## 3. Diff-Gate 与 Cherry-pick Promote

在任务完成、准备合并或推送前，执行 `iharness promote-diff`（等价于对 `.iharness/` 执行差异审计）：

1. **变更分类识别**：
   - 落在 `.iharness/common/` 下的变更 → 候选提升至 **独立全局 Common 仓**（`/Users/zhoulin/Documents/iharness/common/`）；
   - 落在 `.iharness/project/workflow/` 或 `local-skills/` 等可复用结构的变更 → 候选提升至 **Project 模板仓**（`/Users/zhoulin/Documents/iharness/common/library/project-template/`）或沉淀为新 `workflow-preset`。
2. **人工拍板三选一**：
   - **Promote**：以独立干净 Commit / Patch 形式 cherry-pick 到上游 `Common` 或 `ProjectTemplate` 仓并记录版本变更；
   - **仅保留在本项目**：随本项目分支合入，不上推全局；
   - **回滚**：`git checkout` 还原 `.iharness/` 改动。

## 4. 一键回滚原则

所有 Promote 进上游 `Common` 或 `ProjectTemplate` 的变更均要求**单次变更职责单一、独立提交**；一旦在新项目验证中发现退化，直接 `git revert <commit>` 即可安全回滚至上一稳定版本。

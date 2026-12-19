# `/harness:promote` & 回滚 — Diff-Gate 上推与回退规范

## 1. 识别变更范围（Diff-Gate）
在 Worktree 准备 Merge / Push 前运行：
```bash
iharness promote-diff
```
自动检查 `.iharness/common/` 与 `.iharness/project/` 相对上游基准或主干的变更文件清单，并按影响域分组报告：
- **Common 域变更**（通用准则、协议、命令、通用 Preset/Skill）→ 建议 cherry-pick 回独立全局 `Common` 仓；
- **Project 模板可复用变更**（通用工作流优化、目录改进）→ 建议 cherry-pick 回 `project-template/`；
- **仅当前项目实例变更**（`context/`、`tickets/`、`registry/`）→ 直接留在本项目，无需上推。

## 2. 人工确认后执行 Promote 或回滚
- **确认 Promote**：将选定的 `.iharness/common/...` 变更生成干净补丁/独立提交，应用到 `/Users/zhoulin/Documents/iharness/common/`（或对应的全局 Common 仓）并注明来源项目与 Ticket ID；
- **局部实验失败回滚**：若仍在 Worktree 中，直接 `git worktree remove` 丢弃；若已合入上游，对该单次 Promote Commit 执行 `git revert <commit>`。

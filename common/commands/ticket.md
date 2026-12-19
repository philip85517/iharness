# `/harness:ticket` — 任务建单、串联与输入留存规范

## 1. 创建新任务 Ticket
当开始新任务或需要派生独立 Worktree 子任务时执行：
```bash
iharness ticket new "<任务标题>" \
  --workflow <preset-id> \
  --goal "<一句话明确目标>" \
  --tags "<tag1,tag2>" \
  [--prev <prev-ticket-id>] \
  [--parent <parent-ticket-id>]
```
- **自动完成**：生成 `T-YYMMDD-HHMM-<hash>-<slug>` 目录与 `ticket.md`（含初始 Pulse 卡）、初始化 `inputs/` / `drafts/` / `trace/`、双向挂载 `--prev` 的 `next_id` 链表、刷新派生索引。

## 2. 追加原始输入与批注（防丢失溯源）
每当用户在对话或评审中给出关键需求、约束或批注时，留存原话：
```bash
iharness input add <ticket-id> --source chat --text "<用户原文>"
```
- 自动按 `INP-001`, `INP-002` 递增编号写入分片 `inputs/inputs-NNN.jsonl`（达到 50 条或 32KB 自动滚入下一分片）。

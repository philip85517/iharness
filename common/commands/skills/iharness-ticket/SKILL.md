---
name: iharness-ticket
description: Create a new iHarness task ticket with a collision-free sortable ID, link prev/parent ticket chains, or append verbatim user inputs/comments into bounded JSONL shards.
---

# `/iharness-ticket` — 任务建单、串联与输入留存

遵循 `.iharness/common/commands/ticket.md` 与 `.iharness/common/protocols/ticket-and-id.md` 执行：

1. **新建任务 Ticket**（先检查 `.iharness/project/workflow/router.md` 做任务级路由确认）：
   ```bash
   .iharness/common/commands/bin/iharness ticket new "<任务标题>" \
     --workflow <preset-id> \
     --goal "<一句话明确目标>" \
     --tags "<tag1,tag2>" \
     [--prev <prev-ticket-id>] \
     [--parent <parent-ticket-id>]
   ```
2. **留存用户原话与评审批注**（防丢失溯源）：
   ```bash
   .iharness/common/commands/bin/iharness input add <ticket-id> \
     --source <chat|gdoc|review> \
     --text "<用户原文>"
   ```
3. 完成后向用户返回新建的 `Ticket ID`、所绑定的 Workflow 与当前 Stage 门禁。

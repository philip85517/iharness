---
name: iharness-close
description: Run closing gate checks on an iHarness ticket, compact its outcome into a dense summary in-place without moving directories, and refresh the local TSV index and dashboard.
---

# `/iharness-close` — 一键关单与知识收口

遵循 `.iharness/common/commands/close.md` 执行：

1. **关单前门禁检查**：
   - 确认当前 Stage 交付物已通过验收或用户豁免；
   - 确认正式产出已写回项目自然目录并登记进 `.iharness/project/workspace/registry/artifacts.yaml`；
   - 若 `.iharness/` 有规则或工作流改动，提示用户是否需要运行 `/iharness-promote`。
2. **执行原子关单**：
   ```bash
   .iharness/common/commands/bin/iharness close <ticket-id> \
     --summary "<5行以内高密度结论：完成了什么、关键决策、遗留项>" \
     --tags "<补充检索关键词>" \
     --outcome <completed|dropped|superseded>
   ```
3. 向用户确认关单完成，展示精简关单摘要与更新后的全局活跃任务数。

---
name: ih-ticket
description: Create a collision-free sortable iHarness ticket, chain prev/parent pointers, append verbatim user inputs, or load/search/compact tickets with zero token bloat.
---

# `/ih-ticket` — 建单、输入留存与零 Token 检索加载

遵循 `.iharness/common/protocols/ticket-and-id.md`（在自举主仓使用 `./common/commands/bin/ih`，下游项目使用 `.iharness/common/commands/bin/ih`）：

1. **建单 / 串联**：`ih ticket new "<标题>" --goal "<目标>" --tags "a,b" [--prev <id>] [--parent <id>]`
2. **留存原文**：`ih input add <id> --source <chat|gdoc|review> --text "<原话>"`
3. **零 Token 加载与检索**（严禁全量读取冷 JSONL）：
   - 加载热上下文：`ih load <id> --tail 5`
   - 全库批量检索：`ih search "<关键词>" [--tag ...] [--since YYMMDD] [--scope hot|cold|all]`
   - 冷分片压缩归档：`ih compact [--older-than 30]`
4. **Worktree 协同**：`ih wt new <branch> --title "<子任务>" [--copy-env]` / `ih wt commit -m "..."` / `ih wt merge`。

---
name: ih-close
description: Run closing gate checks on a ticket, record a retrospective Bad Case if needed, compact outcome into ticket.md in-place, and refresh index/dashboard.
---

# `/ih-close` — 一键关单与 Bad Case 复盘收口

1. **关单门禁检查**：核验当前 Stage 产物可判定证据、`registry/artifacts.yaml` 登记状态，以及 `.iharness/` 变更是否需 `/ih-promote`。
2. **执行原子关单**（固定路径不搬家）：
   ```bash
   ih close <ticket-id> --summary "<5行以内高密度结论>" --tags "<tags>" --outcome <completed|dropped|superseded>
   ```
3. **Bad Case 捕获**：若本次迭代触发过熔断、`retries >= 3` 或执行Gap较大，补充执行 `ih retro add <ticket-id> --gap "..." --cause "..."` 沉淀复盘样本。

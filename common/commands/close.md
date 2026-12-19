# `/harness:close` — 一键关单与知识收口规范

## 1. 关单前门禁检查
准备关闭某个 Ticket（或合并 Worktree）前，确认：
1. 当前 Stage 的所有交付验收项已完成或已获用户确认豁免；
2. 正式产出文档已写回项目自然目录，并在 `.iharness/project/workspace/registry/artifacts.yaml` 完成登记；
3. 若 `.iharness/` 存在修改，已提示是否执行 `/harness:promote`。

## 2. 执行原子关单
```bash
iharness close <ticket-id> \
  --summary "<5行以内高密度结论：完成了什么、关键决策、遗留项>" \
  --tags "<补充检索关键词>" \
  --outcome completed
```
- **固定路径不搬家**：只更新 `ticket.md` 状态为 `closed` 并写入关单摘要，目录保持原位不断链；
- **冷热分离生效**：后续会话默认仅检索 `runtime/tickets.index.tsv` 与 `ticket.md` 摘要，不再加载该 Ticket 的历史分片正文。

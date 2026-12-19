---
name: iharness-review
description: Distill fragmented user inputs into structured visual drafts with [src: INP-xxx] traceability, record review comments verbatim, and promote approved drafts into formal project docs and artifacts.yaml.
---

# `/iharness-review` — 草稿整理、图文评审与正式归档

遵循 `.iharness/common/protocols/input-and-review-lifecycle.md` 执行：

1. **草稿整理**：从对应 Ticket 的 `inputs/` 读取原文，提炼为结构化草稿写入 `tickets/<id>/drafts/<topic>.md`（关键结论必须附 `[src: INP-xxx]` 溯源，方案对比优先用表格与 Mermaid 图）。
2. **评审与批注留存**：接收用户批注后，先用 `iharness input add <id> --source review --text "..."` 原文留存，再更新草稿并说明修改对比。
3. **过门禁 Promote 正式文档**：经用户确认后，按当前 Workflow 的 `artifacts_map` 将定稿写入项目自然目录（如 `docs/spec/`、`reports/`），保留 `Sources` 溯源脚注，并同步更新 `.iharness/project/workspace/registry/artifacts.yaml`。

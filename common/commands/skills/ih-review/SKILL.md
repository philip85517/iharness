---
name: ih-review
description: Present visual/tabular Decision Cards, record review comments verbatim, distill drafts with [src: INP-xxx] traceability, and promote approved docs to artifacts.yaml.
---

# `/ih-review` — 图文/表格评审、Decision Card 与正式归档

遵循 `.iharness/common/protocols/input-and-review-lifecycle.md`：

1. **草稿与 Decision Card**：从 `inputs/` 提炼结构化草稿写入 `drafts/<topic>.md`（附 `[src: INP-xxx]`）；需要拍板时给出标准 **Decision Card（前情背景 + 对比表 + 影响面 + 推荐项）**。
2. **保留批注原文**：收到用户评审意见后，先运行 `ih input add <id> --source review --text "<原文>"`，再权衡更新草稿。
3. **过门禁归档**：确认后按 `artifacts_map` 写入项目自然目录，文末附溯源，并登记进 `.iharness/project/workspace/registry/artifacts.yaml`。

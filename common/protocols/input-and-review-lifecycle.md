# 三层输入留存、图文评审与文档生命周期协议 (Draft v0.1)

## 1. 三层输入溯源漏斗（Capture → Digest → Promote）

1. **第一层：原始输入不可篡改库（`inputs/inputs-NNN.jsonl`）**
   - 用户的碎片聊天输入、文档/图片批注（Comment）按原话逐条追加，字段：`id (INP-001)`, `ts`, `source (chat|gdoc|review)`, `author`, `text`, `refs`。
   - 绝不重写、绝不删改历史原文。
2. **第二层：工作草稿与结构化摘要（`drafts/<topic>.md`）**
   - 模型将碎片提炼为结构化观点/方案，并在关键结论后附行内溯源：`[src: INP-001, CMT-003]`。
   - **图文并茂评审**：视觉/架构类方案优先输出带结构图（Mermaid / 引用图片）的对比表；每轮反馈保留版本快照（如 `v1`, `v2`）或用 Git diff 清晰展示修改对比。
3. **第三层：Promote 进正式文档（带溯源脚注）**
   - 过门禁确认后，正文写回项目正式目录（如 `docs/prd/`、`docs/spec/`），文末附 `## Sources & Traceability` 列出关联 `Ticket ID` 与关键 `INP-` 索引。

## 2. 正式文档存放、改版与合并策略

| 知识类型 | 示例 | 物理位置 | 演进方式 | 何时收口 |
| :--- | :--- | :--- | :--- | :--- |
| **当前真相（Living Truth）** | PRD、架构、SPEC、最终报告、代码 | 项目自然目录（由 Workflow `artifacts_map` 指定） | **原地改版** + Git 历史 + 顶部简要 Changelog | Stage Gate / PR Merge 时由草稿 Promote 写入 |
| **历史记录（Append-Only）** | 原始输入、批注、讨论纪要、ADR、Trace | `.iharness/project/workspace/`（`tickets/` 与 `registry/adr/`） | **只追加**，不改写过去结论 | 随事件即时追加，关单即冻结 |
| **资产总账（Registry）** | 跨 Workflow 文档总索引 | `.iharness/project/workspace/registry/artifacts.yaml` | 每次正式文档发布/改版原地更新对应条目状态 | Stage Gate / `/harness:close` 时校验更新 |

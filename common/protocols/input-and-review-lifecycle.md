# 三层输入留存、图文评审与文档生命周期协议 (Draft v0.2)

## 1. 三层输入溯源漏斗（Capture → Digest → Promote）

1. **第一层：原始输入不可篡改库（`inputs/inputs-NNN.jsonl`，进 Git）**
   - 用户的碎片聊天输入、文档/图片批注按原话追加，字段：`id (INP-001/CMT-001)`, `ts`, `source (chat|gdoc|review)`, `author`, `text`。绝不删改历史原文。
2. **第二层：工作草稿与结构化摘要（`drafts/<topic>.md`，定稿进 Git）**
   - 提炼结构化观点并在关键结论后附行内溯源：`[src: INP-001, CMT-003]`。
   - **视觉/表格优先**：能用文字一句话讲清不啰嗦；选项或字段多时优先表格；复杂链路附 Mermaid 图或截图，每轮保留版本对比。
3. **第三层：Promote 进正式文档（带溯源脚注）**
   - 过门禁确认后写回项目自然目录（`docs/prd/`、`docs/spec/`、`reports/` 等），文末附 `## Sources & Traceability` 索引关联 `Ticket ID` 与 `INP-` ID。

## 2. Git 追踪与演进策略总表

| 知识类型 | 物理位置 | Git 追踪 | 演进方式 | 收口时机 |
| :--- | :--- | :--- | :--- | :--- |
| **活文档（Living Truth）** | 项目自然目录（`docs/`、`src/`、`reports/`） | **✅ 进 Git** | 原地改版 + Git 历史 + Changelog | Stage Gate / PR Merge |
| **输入原话与决断记录** | `tickets/*/inputs/`、`ticket.md`、`registry/adr/`、`retrospectives/` | **✅ 进 Git** | 只追加（超期可用 `ih compact` 压缩） | 即时追加，关单冻结 |
| **过程流水与派生视图** | `tickets/*/trace/`、`workspace/runtime/` | **❌ 不进 Git** | 本地覆盖/滚动分片 | `runtime/` 随时重建；`trace` 关单折叠摘要进 `ticket.md` |

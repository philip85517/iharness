# Ticket、ID 编码、冷热分片与零 Token 检索协议 (Draft v0.2)

## 1. 零碰撞且保序的 ID 体系

### 1.1 全局独立实体（Ticket / Handoff / ADR / Retro）
格式：`[前缀]-[YYMMDD]-[HHMM]-[4位base36随机Hash]-[短slug]`
- **Ticket**：`T-261219-2005-k8m2-login-api`
- **Retrospective (Bad Case)**：`R-261227-1310-m4x2-gate-gap`
- **设计目的**：时间前缀保证全局天然按时间前后排序；4 位后缀保证并发 Worktree 合并零撞名。

### 1.2 单 Ticket 内部有序条目
- 原始输入：`INP-001`, `INP-002` / 批注：`CMT-001`, `CMT-002`
- 分片文件：`inputs-001.jsonl` ...、`trace-001.jsonl` ...

---

## 2. Ticket 目录结构与 Git 追踪边界

每个任务对应 `project/workspace/tickets/<ticket-id>/`：
```text
<ticket-id>/
├── ticket.md          # [进Git] 权威元数据 + 链表指针 + Current Pulse + 关单总结
├── inputs/            # [进Git] 分片原文（inputs-001.jsonl ...）或冷归档包
├── drafts/            # [进Git] 中间草稿与角色评审文件
└── trace/             # [不进Git] 本地过程轨迹分片（trace-001.jsonl ...）与 handoff.md
```
> **路径不变原则**：Ticket 关闭时 **严禁移动目录位置**，仅更新 `ticket.md` 头部 `status: closed`，确保所有引用不断链。

---

## 3. 代码级零 Token 检索与加载工具（严禁模型自己扫冷分片）

为避免模型直接读取大文件消耗上下文窗口，所有检索与加载动作统一收口为代码级 CLI：

1. **`ih load <ticket-id> [--tail 5]`（最小热上下文加载）**：
   - 进程外用代码拼接返回：`project.md` 约束摘要 + `ticket.md` 全文 + 最新 `inputs/trace` 分片的末尾 N 条（不返回已归档冷分片）。
2. **`ih search <query> [--tag ...] [--workflow ...] [--since YYMMDD] [--scope hot|cold|all]`（零 Token 批量检索）**：
   - 先用代码按时间/模块/标签过滤 `runtime/tickets.index.tsv`；
   - 再对命中 Ticket 的 `ticket.md`、明文 `inputs/*.jsonl` 及已压缩 `archive.jsonl.gz` 做正文正则匹配；
   - **仅把命中的 `Ticket ID + 文件 + 行号 + 上下文片段` 返回给模型**，不消耗模型上下文去遍历历史库。

---

## 4. 热区/冷区管理与历史分片压缩归档（`ih compact`）

- **单分片硬上限**：任意 `inputs-*.jsonl` 或 `trace-*.jsonl` 达到 **50 条或 32 KB** 自动滚入下一分片。
- **热区（Hot）**：所有活跃 Ticket + 近 **30 天** 内关闭的 Ticket（保持明文分片，随时直查）。
- **冷区（Cold Archive）**：已关闭且超过阈值（如 `30 天`）或分片过多的 Ticket，运行 `ih compact [--older-than 30] [--ticket-id ...]`：
  - 将多片 `inputs-*.jsonl` 合并压缩为单个 `inputs/archive.jsonl.gz`（并清理本地冗余 `trace/` 分片）；
  - **原地保留明文 `ticket.md` 关单摘要**（让 `rg` 与 `ih search` 仍可毫秒级命中），同时支持 `ih search --scope cold` 透视检索 `.jsonl.gz` 原文，大幅降低目录 page 数并提升性能。

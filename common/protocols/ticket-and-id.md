# Ticket、ID 编码、分片防膨胀与检索协议 (Draft v0.1)

## 1. 零碰撞且保序的 ID 体系

### 1.1 全局独立实体（Ticket / Handoff / ADR）
格式：`[前缀]-[YYMMDD]-[HHMM]-[4位base36随机Hash]-[短slug]`
- **Ticket**：`T-261219-2005-k8m2-login-api`
- **Handoff**：`H-261219-2130-r7n1`
- **ADR**：`ADR-261219-2040-p3x9-auth-jwt`
- **设计目的**：时间前缀保证全局天然按时间前后排序；4 位后缀保证并发 Worktree 合并零撞名。

### 1.2 单 Ticket 内部有序条目（作用域递增序号）
在 `tickets/<ticket-id>/` 内部（单一 Worktree 推进），采用固定宽度递增序号：
- 原始输入：`INP-001`, `INP-002`, ...（或批注 `CMT-001`, `CMT-002`）
- 轨迹分片：`trace-001.jsonl`, `trace-002.jsonl`, ...
- 输入分片：`inputs-001.jsonl`, `inputs-002.jsonl`, ...

---

## 2. Ticket 目录结构与固定路径原则

每个任务对应 `project/workspace/tickets/<ticket-id>/`：
```text
<ticket-id>/
├── ticket.md          # 权威真源：YAML元数据 + 链表指针 + Current Pulse + 关单总结
├── inputs/            # 分片原文（inputs-001.jsonl ...）
├── drafts/            # 中间草稿与角色评审文件（<topic>.md / <topic>-<role>.md）
└── trace/             # 轻量执行轨迹分片（trace-001.jsonl ...）与可选 handoff.md
```
> **路径不变原则**：Ticket 关闭时 **严禁移动目录位置**（不 `mv open/ closed/`），仅更新 `ticket.md` 头部 `status: closed`，确保所有文档、Commit 与台账中的引用永远不死链。

---

## 3. 串联链表与元数据规范（`ticket.md` Frontmatter）

```yaml
---
id: T-261219-2005-k8m2-login-api
title: 实现用户登录接口与鉴权
status: in_progress        # open | in_progress | blocked | closed | dropped
workflow: software-dev
stage: 2/4-design
worktree: feat/login-api
tags: [auth, api, login]
prev_id: T-261219-1810-a1b2
next_id: null
parent_id: null
blocked_by: []
artifacts: [docs/spec/auth.md]
sources: [INP-001, CMT-002]
created_at: 2026-12-19T20:05:00+08:00
closed_at: null
turns: 6
retries: 0
human_interventions: 1
outcome: pending
---
```
- **O(1) 前后跳转**：沿 `prev_id` / `next_id` / `parent_id` 直接跳至关联任务，不扫全库。

---

## 4. 反膨胀分片与冷热分层

1. **分片硬上限**：任意 `inputs-*.jsonl` 或 `trace-*.jsonl` 达到 **50 条记录或 32 KB** 时自动滚入下一分片（`-002.jsonl`），并在每片首条元记录中写入 `prev_shard` 与 `next_shard`。
2. **冷热分离**：
   - **Hot 层**（日常必读）：`ticket.md`（限 ≤100 行，含 `Current Pulse` 与关单摘要）及最新分片尾部。
   - **Cold 层**（按需点读）：历史分片原文与全量轨迹——仅在溯源或排错时按 `file + ID/line` 精准读取。
3. **派生检索索引（零冲突）**：
   - 汇总索引 `project/workspace/runtime/tickets.index.tsv`（每 Ticket 仅 1 行：`id\tstatus\tworkflow\tupdated\ttags\ttitle\tpath`）属于**本地派生缓存（被 `.gitignore` 忽略）**，由 `iharness status` / `close` 自动重建，彻底消灭跨分支索引合并冲突。

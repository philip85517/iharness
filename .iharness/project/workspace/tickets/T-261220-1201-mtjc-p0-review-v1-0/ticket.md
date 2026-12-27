---
id: T-261220-1201-mtjc-p0-review-v1-0
title: P0规范Review定稿与V1.0基准对比测试
status: in_progress
workflow: software-dev
stage: 3-v0.2-implemented
worktree: main
tags: [p0, review, benchmark, v0.2, v1.0]
prev_id: null
next_id: null
parent_id: null
blocked_by: []
artifacts: [docs/reviews/2026-12-20-p0-review-pack.zh.md, docs/reviews/2026-12-20-p0-review-pack.en.md, BOOTSTRAP.md, common/commands/bin/iharness]
sources: [INP-001, CMT-002, CMT-003, CMT-004, CMT-005, CMT-006, CMT-007, CMT-008, CMT-009, CMT-010, CMT-011, CMT-012, CMT-013, CMT-014, CMT-015, CMT-016, CMT-017, CMT-018, CMT-019, CMT-020, CMT-021, CMT-022, CMT-023, CMT-024]
created_at: "2026-12-20T12:01:39+08:00"
updated_at: "2026-12-27T13:22:00+08:00"
closed_at: null
turns: 2
retries: 0
human_interventions: 1
outcome: pending
---

# P0规范Review定稿与V1.0基准对比测试

## Current Pulse
- **Updated**: 2026-12-27T13:22:00+08:00 (Turn 2 · software-dev)
- **Recap (前情提示)**: 你逐条批注了 23 条评审意见并确认了 5 项工程权衡结论（10轮/3次同错、代理指标、Git边界、`/ih-*` 短命令、`ih wt`/`ih ops`）。
- **Goal**: 完成 v0.2 全部规范与工具升级，并基于 1~2 个真实基准任务验证效果后发布 V1.0
- **Stage**: software-dev · Stage 3/4 (实现与自测 · Auto Gate)
- **Progress**:
  - 已完成 v0.2 全套规范升级、`BOOTSTRAP.md`、`/ih-*` 跨端封装与 `ih` CLI（`load/search/compact/wt/ops/retro`）
  - 已将 23 条评审批注全部原文归档至 `inputs-001.jsonl` 并更新双语 Review Pack
- **Gap & Drift**: 对齐度=正常 ｜ 距门禁还差=选定 1~2 个历史基准任务完成第 5 步对照实测 ｜ 需决策=提供基准任务即可开测 V1.0
- **Next**: 跑通全量 CLI 自动化测试并推送至 `origin/main`，随后进入第 5 步基准对照测试

## Closing Summary
*(任务关闭时自动写入高密度结论与经验沉淀)*

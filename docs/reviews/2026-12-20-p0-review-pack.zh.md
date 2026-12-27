# iHarness P0 评审总包与 v0.2 修订记录（中文版）

> **状态**：`Revised to v0.2`（已逐条甄别并落地 23 条内联评审批注；下一步进入第 5 步真实基准任务对照验证）  
> **English Version**：[2026-12-20-p0-review-pack.en.md](./2026-12-20-p0-review-pack.en.md)  
> **上游输入**：[2026-12-19-founding-inputs.zh.md](../inputs/2026-12-19-founding-inputs.zh.md) ｜ **决策记录**：[2026-12-19-v0.1-design-decisions.zh.md](../discussions/2026-12-19-v0.1-design-decisions.zh.md)

---

## 一、v0.1 → v0.2 评审批注甄别与落地汇总（共 23 条）

| 批注主题 | 结论 | 已落地的具体改进与文件 |
| :--- | :--- | :--- |
| **拍板卡 + 精简 Pulse + 前情提示** | ✅ 采纳 | 新增 **Decision Card**（前情/对比表/影响面/推荐项）；Pulse 加入 `Recap`（≤80字）、去机器套话、改“卫生→管理”：[AGENTS.md](../../common/constitution/AGENTS.md)、[pulse-and-dashboard.md](../../common/protocols/pulse-and-dashboard.md) |
| **不过度查错 & 门禁可判定标准** | ✅ 采纳 | 明确 3 条可判定标准（范围锚定/次数封顶/最小充分证据）：[AGENTS.md](../../common/constitution/AGENTS.md) |
| **熔断阈值（`10轮/5次`）** | ⚖️ 调整采纳 | 定为 **`10 轮无推进` + `同一报错连续 3 次（同阶段累计返工 5 次）`**，兼顾探索空间与防死循环：[checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) |
| **门禁效率与 Bad Case 自迭代** | ⚖️ 拆半采纳 | 门禁前采集代理指标（轮次/工具数/耗时/读取字节，可选真实 Token）；新增 `ih retro` 沉淀 Bad Case，满 `5 条` 触发批量 Root Cause 迭代：[checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) |
| **模型档位组合 + 子 Agent 精确范围** | ✅ 采纳 | 新增 `quality-first` / `balanced` / `token-saver` 3 套预设组合；强制限定参考文件路径+行号范围：[task-and-model-routing.md](../../common/constitution/task-and-model-routing.md) |
| **跨机器 Git 真源 & Git 追踪边界** | ⚖️ 调整采纳 | 接入远端 `github.com/philip85517/iharness.git`（支持 `ih init --from`）；明确 `inputs/`+`ticket.md`+`retrospectives/` 进 Git，普通 `trace/` 与 `runtime/` 不进 Git：[layering-and-boundaries.md](../../common/constitution/layering-and-boundaries.md) |
| **零 Token 检索/加载与冷压缩** | ✅ 采纳 | CLI 实现 `ih load`、`ih search --scope hot\|cold\|all` 与 `ih compact`（超期分片压入 `archive.jsonl.gz`，明文 `ticket.md` 原地秒搜）：[ticket-and-id.md](../../common/protocols/ticket-and-id.md)、[ih](../../common/commands/bin/ih) |
| **路由切换不强制打断** | ✅ 采纳 | 任务级路由改为静默自动匹配（Pulse 显式标注 `auto-routed`），以历史顺畅度反调：[workflow-and-router.schema.md](../../common/protocols/workflow-and-router.schema.md) |
| **短前缀 + `init` 前引导 + CLI 扩展** | ⚖️ 调整采纳 | 短前缀定为 **`/ih-*`** + CLI 别名 `ih`；新增 [BOOTSTRAP.md](../../BOOTSTRAP.md)；新增 `ih wt new/commit/merge/drop`；工程高频动作通过 `ih ops` 映射至各项目 [project-ops.yaml](../../common/library/project-template/context/project-ops.yaml)（高危动作需 `--confirm`） |

---

## 二、当前资产总览（v0.2）

1. **冷启动与引导**：[BOOTSTRAP.md](../../BOOTSTRAP.md)、[REGISTRY.md](../../common/commands/REGISTRY.md)
2. **Common 规范**：`common/constitution/`（4 份）、`common/protocols/`（5 份）、`common/evolution/`（1 份）
3. **短命令 Skills 与 CLI**：`common/commands/skills/ih-*`（7 个）、`common/commands/bin/ih`（含 `init --from/--self-host`, `load`, `search`, `compact`, `wt`, `ops`, `retro`, `register`, `status`, `close`, `promote-diff`）
4. **Workflow Presets & Project 模板**：`software-dev`、`data-analysis`、`strategy-research` + `project-template/`

---

## 三、待推进的下一步（Step 5 基准对照验证）

请在你的日常项目中挑选 **1~2 个历史基准任务**（或新建独立 Worktree 测试任务），通过 `BOOTSTRAP.md` / `/ih-init` 接入 v0.2 后跑通完整闭环，评估成功率、人工介入次数与防走偏体验，随后正式定版 **V1.0**。

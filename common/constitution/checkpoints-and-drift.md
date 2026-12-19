# 验收门禁与防走偏熔断总则 (Draft v0.1)

## 1. 分级门禁体系（Checkpoint）

不同 Workflow 的具体 Stage 与验收项由各自 Preset 定义，但所有门禁统一分为三类决策级别：

- **Auto Gate（自动检查）**：测试通过、Lint/格式校验、产物路径与 `artifacts.yaml` 登记一致性检查——不达标直接打回当前 Stage。
- **Review Gate（人机评审）**：方案对比、PRD/架构定稿、图文批注确认——必须输出可读方案并等待用户确认后推进。
- **Merge/Promote Gate（关单与上推门禁）**：Worktree 合入主干前触发，检查：
  1. 关单总结与 `tags` 已写入 `ticket.md`；
  2. 正式产出已同步进 `registry/artifacts.yaml`；
  3. 对 `.iharness/` 执行 `git diff`，若有规则改动，弹出是否 Promote 至上游的选择。

## 2. 防走偏熔断机制（Anti-Drift Circuit Breakers）

出现以下任一信号时，Agent **必须暂停执行**，输出完整 Pulse 状态卡（重点标注 Gap）等待用户纠偏：

1. **空转阈值**：连续 **5 轮** 工具调用未触及当前 Stage 的预期交付物或核心验证目标；
2. **重复卡死**：同一失败报错或同一路径连续重试 **2 次** 仍无推进；
3. **范围蔓延（Scope Creep）**：发现需要修改超出当前 Ticket 边界的公共模块、或原定前提假设被推翻；
4. **规则冲突**：任务执行与 `Project/context` 约束或 `Common/constitution` 发生冲突。

## 3. 去惯性独立对齐检查（Fresh-Eyes Alignment Check）

当长任务进入核心交付前（或用户觉得“可能跑偏了”时），发起一次轻量独立只读审查：
- **输入仅包含**：`Ticket 原始 Goal` + `关联原始 Input 原文摘录` + `当前实际改动 Diff / 产物摘要`（**刻意剥离冗长的中间对话历史**，消除自我合理化惯性）；
- **输出仅回答**：是否存在漏做的硬需求、是否做了多余的无关改动、当前最危险的 1~3 个 Gap 是什么。

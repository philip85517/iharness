# 验收门禁、防走偏熔断与失败自迭代总则 (Draft v0.2)

## 1. 分级门禁体系（Checkpoint）与可观测指标

不同 Workflow 的具体 Stage 与验收项由各自 Preset 定义，所有门禁统一分为三类决策级别：

- **Auto Gate（自动检查）**：测试通过、Lint/类型校验、产物路径与 `artifacts.yaml` 一致性——必须有可判定命令退出码或断言结果，不达标直接打回当前 Stage。
- **Review Gate（人机评审）**：方案对比、PRD/架构定稿、图文批注确认——必须输出带 **Decision Card** 的可读方案并等待用户确认后推进。
- **Merge/Promote Gate（关单与上推门禁）**：Worktree 合入主干前触发，校验关单摘要、`artifacts.yaml` 登记与 `ih promote-diff` 审计。

### 门禁效率指标采集
由于多数宿主 App 不向外部 CLI 暴露精确 API 计费账单，每次过门禁优先采集 **100% 跨平台可得的代理指标**（若宿主环境透传真实 `tokens` 再作为可选字段补录）：
- `turns`（本 Stage 轮次）、`tool_calls`（工具调用次数）、`elapsed_sec`（耗时）、`retries`（返工次数）、`files_read_bytes`（读取上下文体积）。

---

## 2. 防走偏熔断机制（Anti-Drift Circuit Breakers）

出现以下任一信号时，Agent **必须暂停执行**，输出完整 Pulse 状态卡（重点标注 Gap）等待用户纠偏：

1. **空转阈值**：连续 **`10 轮`** 工具调用未触及当前 Stage 的预期交付物或核心验证目标；
2. **重复卡死**：**同一原因报错连续失败 `3 次`**（或同一阶段累计返工 **`5 次`**）仍无实质推进；
3. **范围蔓延（Scope Creep）**：发现需要修改超出当前 Ticket 边界的公共模块、或原定前提假设被推翻；
4. **规则冲突**：任务执行与 `Project/context` 约束或 `Common/constitution` 发生冲突。

---

## 3. Bad Case 沉淀与批量 Root Cause 自迭代闭环

1. **自动捕获**：触发上述熔断、Review Gate 重大打回、或关单时 `retries >= 3` / 人工标为不顺利时，调用 `ih retro add` 记录一条轻量 **Retrospective Case**（存入 `.iharness/project/workspace/retrospectives/`，仅存：`Ticket ID`、`目标 vs 实际结果`、`关键对话摘要与分片指针`、`核心 Gap`、`疑似根因`）。
2. **阈值触发批量复盘**：当待复盘 Case 积累达到 **`5 条`**（`ih status` 自动提示），由独立检查 Agent 批量读取这些 Case 做横向 **Root Cause 聚类分析**，输出《门禁与 Workflow 改进建议（Decision Card）》。
3. **人工确认后自迭代**：经你拍板后更新对应 `workflow-preset` 或门禁规则，并将该批 Case 标记为 `resolved`，实现框架越用越顺的自进化闭环。

---

## 4. 去惯性独立对齐检查（Fresh-Eyes Alignment Check）

当长任务进入核心交付前（或用户觉得“可能跑偏了”时），发起一次轻量独立只读审查：
- **输入仅包含**：`Ticket 原始 Goal` + `关联原始 Input 原文摘录` + `当前实际改动 Diff / 产物摘要`（**刻意剥离冗长的中间对话历史**，消除自我合理化惯性）；
- **输出仅回答**：是否存在漏做的硬需求、是否做了多余的无关改动、当前最危险的 1~3 个 Gap 是什么。

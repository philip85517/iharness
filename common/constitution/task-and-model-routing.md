# 任务拆解与模型分级策略 (Draft v0.2)

## 1. 任务拆解原则（Granularity）

- **Ticket 粒度**：以“可在单个 Worktree / 1~2 个聚焦会话内闭环交付、独立验收”为标准；大目标拆为父 Ticket（`parent_id`）+ 多个可串联/并行的子 Ticket（`prev_id`/`next_id`）。
- **工作树隔离**：涉及并行修改文件、实验不同技术方案、或验证候选 Harness 规则时，必须派生独立 `git worktree` 与独立子 Ticket（使用 `ih wt new`）。

---

## 2. 预算与模型档位预设组合（Preset Profiles）

根据当前任务预算与 Token 消耗节奏，可在 **3 套预设档位组合** 之间快速切换（默认 `balanced`；具体厂家模型 ID 与思考档位在 `Project/context/agents.md` 中按需覆盖）：

| 预设组合 | 核心决策 / 架构 / Alignment 审计 | 标准编码 / PRD / 分析报告 | 检索 / 摘要 / 索引整理 | 适用时机 |
| :--- | :--- | :--- | :--- | :--- |
| **`quality-first`（高配冲刺）** | 旗舰高思考（如 Gemini Pro High / GPT-5 High / DeepSeek Reasoner） | 旗舰中/高档 | 均衡/轻量档 | 关键攻坚、复杂重构、容错率低任务 |
| **`balanced`（日常均衡·默认）** | 旗舰高/中思考 | 主力均衡档（如 Gemini Flash/Standard / Codex Standard / DeepSeek Chat） | 轻量快速档 | 绝大多数日常开发与分析任务 |
| **`token-saver`（省 Token 续航）** | 仅终审与架构拍板用旗舰中档 | 轻量/中低思考档 | 轻量快速档 + `ih load/search` 代码优先 | 冲 Token 预算受限、批量常规改动 |

---

## 3. 子 Agent 派发与上下文范围约束

- **任务书自包含 + 精确范围切片**：派发子 Agent 时一次性给足 `Ticket Goal + 约束 + 预期输出格式 + 落盘路径`，**参考资料必须精确到“文件路径 + 行号区间或章节名 + 关注点”**，严禁甩整个目录或大文件让子 Agent 全量反复读取。
- **只带结果回传**：子 Agent 完成后仅向主控回报结论、产物路径与 Gap 列表，不把中间海量探索过程塞回主上下文。
- **不盲目开多 Agent**：单一文件、简单修改或高度强依赖串行任务由单 Agent 完成，不为了并行而拆碎。

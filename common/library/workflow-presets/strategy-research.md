---
id: strategy-research
name: 战略规划与深度调研工作流
version: 0.1
when_to_use:
  - 技术选型、产品路线图、竞品/行业调研、架构演进规划、顶层方案决策
  - 关键词: [战略, 规划, 调研, 选型, 路线图, 竞品, 对比, 评估, 决策, 方案]
artifacts_map:
  brief: docs/strategy/
  research: docs/research/
  adr: .iharness/project/workspace/registry/adr/
---

# 战略规划与深度调研工作流 (`strategy-research`)

## 阶段与门禁（Stages & Gates）

| 阶段 | 核心目标 | 输入 | 预期产出与落盘路径 | 推荐模型/Skill | 退出门禁（Gate） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 问题界定与评估维度** | 定义要回答的核心决策问题、约束边界、与选型评估权重 | 用户背景输入 (`inputs/`) | `drafts/<topic>-brief.md` | 旗舰模型 | **Review Gate**：用户确认评估维度与约束无遗漏 |
| **2. 多源广域调研** | 收集外部资料/标杆方案/内部现状，严格区分“实证事实”与“推断” | 评估维度 | `docs/research/<topic>-notes.md`（所有来源带链接/引用） | 快速模型并行检索 + 主力整理 | **Auto Gate**：关键事实均有独立来源锚定，无孤证盲下结论 |
| **3. 多方案博弈与对比** | 提出 2~3 套可行备选方案，对比优劣、成本、风险与可逆性 | 调研笔记 | `drafts/<topic>-options.md`（含对比矩阵/流程图） | 旗舰模型 + 独立红队质疑 | **Review Gate**：用户审阅并批注选择最终倾向方案 |
| **4. 决策定稿与 ADR 沉淀** | 输出正式规划备忘录并追加不可变 ADR 决策记录、刷新台账 | 用户确认选项 | `docs/strategy/<topic>.md` + `registry/adr/ADR-xxx.md` | `/harness:close` | **Merge/Promote Gate**：决策理由与前置假设完整留痕 |

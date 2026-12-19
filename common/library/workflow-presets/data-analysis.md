---
id: data-analysis
name: 数据分析与归因工作流
version: 0.1
when_to_use:
  - 指标口径梳理、漏斗/留存/归因分析、实验评估、SQL/Notebook 探索与分析报告产出
  - 关键词: [数据, 分析, 指标, 留存, 漏斗, 实验, AB, SQL, 归因, 报表, 诊断]
artifacts_map:
  metric_def: docs/metrics/
  queries: analysis/queries/
  notebooks: analysis/notebooks/
  reports: reports/
---

# 数据分析工作流 (`data-analysis`)

## 阶段与门禁（Stages & Gates）

| 阶段 | 核心目标 | 输入 | 预期产出与落盘路径 | 推荐模型/Skill | 退出门禁（Gate） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 问题与口径定义** | 明确分析问题、业务假设、时间窗口、分子分母统计口径 | 用户需求 (`inputs/`)、历史口径文档 | `drafts/<topic>-metric-def.md` → 确认后写 `docs/metrics/` | 主力模型 | **Review Gate**：用户确认分析问题与数据口径零歧义（防止“算错数”） |
| **2. 数据探索与取数** | 编写查询脚本、检查样本量、缺失值、异常值与数据源可信度 | 确认后的口径、数据源 | `analysis/queries/`、`analysis/notebooks/` + 初步数据摘要 | 快速/主力模型 | **Auto/Self Gate**：数据完整性检查通过（无静默空表/极端脏数据未解释） |
| **3. 交叉验证与归因** | 对比多维度切片、排除混杂因素、验证核心假设（含反证尝试） | 探索结果 | `drafts/<topic>-findings.md`（附图表与溯源） | 旗舰模型 + 独立反证视角 | **Review Gate**：关键结论均有交叉口径支撑，未证实假设显式标出 Gap |
| **4. 报告交付与归档** | 输出图文并茂结论报告与可执行建议、更新台账与关单 | 验证结论 | `reports/<topic>.md` + 更新 `registry/artifacts.yaml` | 主力模型 + `/harness:close` | **Merge/Promote Gate**：结论可复现（附脚本/口径路径）+ 关单 |

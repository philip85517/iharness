# Workflow Preset 与智能路由 Schema (Draft v0.2)

## 1. Workflow Preset 标准结构

每份 Preset（放在 `common/library/workflow-presets/<name>.md`，实例化后拷贝进 `project/workflow/active/<name>.md`）必须具备：

1. **YAML Frontmatter（机器可读路由元信息）**：
   - `id`、`name`、`when_to_use`（触发场景与关键词）、`artifacts_map`（产物自然路径映射）。
2. **阶段与可判定门禁表（Stages & Gates）**：
   - 每个 Stage 明确定义：`阶段目标`、`输入`、`预期产物与路径`、`推荐模型档位`、`可判定退出门禁（Auto/Review/Merge Gate）`。

## 2. 两级智能路由机制（自动匹配 + 历史顺畅度反馈调节）

1. **项目级路由（`/ih-init` 时由大方向选定）**：
   - 结合项目背景选定 `default_workflow` 并实例化进 `project/workflow/active/`。
2. **任务级静默路由（不强制打断确认）**：
   - 接到新任务时，Agent 读取 `project/workflow/router.md` 与任务描述：
     - 若任务性质明显跨领域（例如研发项目中需要做留存分析或技术选型调研），**允许直接自动切换至匹配 Preset 并立即推进**，仅在 Pulse 头部显式标注 `auto-routed: <preset-id>`（不再每次停下来求确认打断节奏）。
   - **顺畅度反馈调优**：关单时统计该 Workflow 下的 `retries / gate_rejections / Bad Case`；若某类任务路由后频繁返工，通过 `ih retro` 复盘调整 `router.md` 触发特征。
3. **动态扩展**：项目内验证稳定的新流程，经 `/ih-promote` 提升进 `common/library/workflow-presets/`。

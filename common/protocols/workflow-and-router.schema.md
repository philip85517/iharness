# Workflow Preset 与智能路由 Schema (Draft v0.1)

## 1. Workflow Preset 标准结构

每份 Preset（放在 `common/library/workflow-presets/<name>.md`，实例化后拷贝进 `project/workflow/active/<name>.md`）必须具备：

1. **YAML Frontmatter（机器可读路由元信息）**：
   - `id`：预设唯一标识（如 `software-dev`、`data-analysis`、`strategy-research`）
   - `name`：中文显示名
   - `when_to_use`：触发路由的场景描述与关键词列表（供两级 Router 匹配）
   - `artifacts_map`：各阶段产物的项目自然路径映射（如 `prd: docs/prd/`）
2. **正文阶段表（Stages & Stage Gates）**：
   - 每个 Stage 必须明确定义：`阶段目标`、`输入`、`预期产物与路径`、`推荐 Skill/模型`、`退出门禁（Auto Gate / Review Gate）`、`防走偏检查点`。

## 2. 两级智能路由机制（Two-Level Routing）

1. **项目级路由（`/harness:init` 时触发）**：
   - 读取项目目标与背景，从 `workflow-presets/` 中匹配 1 个主 Workflow（及可选辅助 Workflow），拷贝实例化进 `project/workflow/active/` 并写入 `project/workflow/router.md`。
2. **任务级路由（每次新建 Ticket 或开始任务时触发）**：
   - 读取 `project/workflow/router.md` + `任务描述`：
     - 若任务性质与项目主 Workflow 一致 → 直接沿用；
     - 若任务性质跨领域（例如研发项目中需要做一次留存数据分析或季度技术战略规划）→ Router 自动推荐更匹配的 Preset（如 `data-analysis` / `strategy-research`），提示用户一句话确认或直接覆写。
3. **动态扩展**：任何新沉淀的项目工作流，均可在项目内验证稳定后通过 `/harness:promote` 提升进 `common/library/workflow-presets/`。

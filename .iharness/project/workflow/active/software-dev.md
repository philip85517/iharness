---
id: software-dev
name: 软件研发工作流 (SPEC + TDD)
version: 0.1
when_to_use:
  - 构建新功能、架构重构、接口开发、工程脚本或 Bug 修复
  - 关键词: [开发, 代码, 接口, API, 重构, Bug, SPEC, 测试, 工程]
artifacts_map:
  prd: docs/prd/
  arch: docs/arch/
  spec: docs/spec/
  code: src/
  tests: tests/
---

# 软件研发工作流 (`software-dev`)

## 阶段与门禁（Stages & Gates）

| 阶段 | 核心目标 | 输入 | 预期产出与落盘路径 | 推荐模型/Skill | 退出门禁（Gate） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 需求与 SPEC** | 对齐目标、范围、边界条件与验收标准 | 用户原始输入 (`inputs/`)、项目背景 | `drafts/<topic>-spec.md` → 确认后写 `docs/spec/<topic>.md` | 主力/旗舰模型 + `/harness:review` | **Review Gate**：用户确认 SPEC 无歧义，不留关键待定项 |
| **2. 架构与拆解** | 明确模块划分、数据结构、接口契约与子任务拆解 | 已确认 SPEC、`docs/arch/` | 图文方案草稿 → `docs/arch/` + 子 Ticket（如需并行 Worktree） | 旗舰模型 | **Review Gate**：关键方案对比确认 + 依赖关系清晰 |
| **3. 实现与自测** | 在独立 Worktree 按 SPEC/TDD 增量编码与测试 | SPEC、架构方案 | `src/` 代码 + `tests/` 测试用例 | 主力均衡模型 | **Auto Gate**：全部单测/类型检查/Lint 实跑通过 |
| **4. 验收与归档** | 防走偏对齐检查、更新台账、关单与 Diff-Gate | Git Diff、测试结果 | 更新 `registry/artifacts.yaml`、`ticket.md` 关单摘要 | 独立只读 Alignment 检查 | **Merge/Promote Gate**：`/harness:close` + `/harness:promote` |

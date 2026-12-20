---
default_workflow: software-dev
allow_dynamic_task_routing: true
---

# 项目工作流路由表 (`router.md`)

## 1. 路由规则

每次新建任务或开启 Ticket 时，按以下优先级决定采用哪条工作流：

1. **项目默认主工作流**：由 `default_workflow` 指定（在 `/harness:init` 时结合项目背景选定，并已实例化在 `workflow/active/` 中）。
2. **任务级动态路由**（当 `allow_dynamic_task_routing: true`）：
   - 匹配 `common/library/workflow-presets/*.md` 中的 `when_to_use` 特征；
   - 若某任务性质与默认工作流明显不同（如开发项目中临时需要“数据分析”或“技术选型战略调研”），Agent 需**一句话向用户确认**后切换至对应预设，并按需实例化进 `workflow/active/`。

## 2. 本项目已挂载的工作流清单
- `software-dev` → `workflow/active/software-dev.md`（可根据项目需要增删或覆盖阶段门禁）

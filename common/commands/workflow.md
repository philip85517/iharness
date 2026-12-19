# `/harness:workflow` — 智能工作流路由与 Preset 管理规范

## 1. 任务级智能路由（Task-Level Routing）
每次接到新任务（尚未建单或刚建单）时，Agent 执行路由判断：
1. 读取 `.iharness/project/workflow/router.md` 与任务描述；
2. 匹配最贴合任务性质的 Preset（如 `software-dev` vs `data-analysis` vs `strategy-research`）；
3. 若匹配结果与项目默认主流程不同，**先一句话向用户确认路由切换**（“本次任务偏向数据分析，建议走 `data-analysis` 流程的口径确认→探索→交叉验证门禁，确认吗？”），同时加载对应阶段与产物映射。

## 2. 项目内扩展新 Preset
若当前项目出现全新任务范式：
1. 参考 `common/protocols/workflow-and-router.schema.md` 在 `.iharness/project/workflow/active/<new-name>.md` 起草；
2. 在实际任务中验证顺畅后，可通过 `/harness:promote` 提升进 `common/library/workflow-presets/` 供所有项目复用。

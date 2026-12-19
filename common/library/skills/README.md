# Common 通用 Skills 沉淀库

本目录用于存放**跨项目验证有效、可长期复用**的通用 Skill 与 Prompt 模板（避免同一类技能在各项目 `local-skills/` 中碎片化重复）。

## 准入规则（Promotion Criteria）

1. 某项 Skill 至少在一个具体项目的 `local-skills/` 中完成真实任务验证；
2. 剥离该项目特有的敏感路径、业务硬编码与私密上下文；
3. 遵循标准 `SKILL.md` 结构（包含清晰的触发条件、输入输出、步骤与防错边界）；
4. 经 `/harness:promote` 门禁确认后移入本目录并更新索引。

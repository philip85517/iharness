# iHarness v0.1 P0 待审核文档总包（中文版）

> **状态**：`Pending Review`（草稿 v0.1，待逐模块确认后升版为 V0.2 → 第 5 步实战对比 → V1.0）  
> **English Version**：[2026-12-20-p0-review-pack.en.md](./2026-12-20-p0-review-pack.en.md)  
> **上游输入**：[2026-12-19-founding-inputs.zh.md](../inputs/2026-12-19-founding-inputs.zh.md) ｜ **决策记录**：[2026-12-19-v0.1-design-decisions.zh.md](../discussions/2026-12-19-v0.1-design-decisions.zh.md)

---

## 一、待审核文件全量清单（共 5 组）

### 1. Common 通用准则（`common/constitution/`）
| 文档 | 核心内容与默认阈值 | 待你审核确认的焦点 | 状态 |
| :--- | :--- | :--- | :--- |
| [AGENTS.md](../../common/constitution/AGENTS.md) | 中文汇报、禁工具流水账、强制 Pulse 三问、同一路径连续失败 `2 次` 止损、禁止全量读冷 JSONL | 汇报风格与“不过度查错”红线是否合适？ | `Pending` |
| [layering-and-boundaries.md](../../common/constitution/layering-and-boundaries.md) | 加载链 `Common → Project → Ticket Pulse`；允许覆写流程/路径/门禁，禁止破坏输入留存与防冲突红线 | Common 与 Project 的边界红线是否完整？ | `Pending` |
| [task-and-model-routing.md](../../common/constitution/task-and-model-routing.md) | Ticket 按 `1~2 会话/单 Worktree` 拆解；高/中/轻三档模型分工；子 Agent 只回传结论与产物路径 | 模型分级策略是否需要增加硬性成本提示？ | `Pending` |
| [checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) | Auto / Review / Merge 三级门禁；**连续 5 轮未推进或 2 次卡死熔断**；去惯性独立对齐检查 | `5 轮 / 2 次` 熔断阈值偏松还是偏紧？ | `Pending` |

### 2. Common 协议契约与进化闭环（`common/protocols/` & `evolution/`）
| 文档 | 核心内容与默认阈值 | 待你审核确认的焦点 | 状态 |
| :--- | :--- | :--- | :--- |
| [ticket-and-id.md](../../common/protocols/ticket-and-id.md) | `T-YYMMDD-HHMM-<4位Hash>-<slug>` 全局 ID + 局域 `INP-001`；分片上限 **50 条或 32KB**；关单不搬目录；`runtime/tickets.index.tsv` 本地重建 | 50 条/32KB 分片阈值与字段设计是否满足检索与零冲突？ | `Pending` |
| [pulse-and-dashboard.md](../../common/protocols/pulse-and-dashboard.md) | 4 段式 Pulse（Goal / Progress / Gap / Next，限 ≤30 行）；`git worktree list` 跨分支实时聚合 Dashboard | 卡片信息密度是否一眼能看懂有无走偏？ | `Pending` |
| [input-and-review-lifecycle.md](../../common/protocols/input-and-review-lifecycle.md) | 3 层漏斗（原文 → 带 `[src: INP]` 草稿 → 正式文档文末溯源）；活文档原地改版、日志/ADR 只追加；Stage Gate 收口 | 活文档 vs 追加日志的切分是否符合你习惯？ | `Pending` |
| [multi-worktree-sync.md](../../common/protocols/multi-worktree-sync.md) | 跨 Worktree 一任务一目录；同分支多子 Agent 写角色后缀草稿由主控合并 | 并发防踩踏机制是否足够清晰？ | `Pending` |
| [workflow-and-router.schema.md](../../common/protocols/workflow-and-router.schema.md) | Preset 结构（Frontmatter + 阶段门禁表）与两级路由（`init` 项目路由 + 任务动态路由） | 是否需要强制指定路由切换需人类确认？ | `Pending` |
| [worktree-exp-and-promote.md](../../common/evolution/worktree-exp-and-promote.md) | 取消独立 `experiments/`，Worktree 即实验沙盒；Merge 前 `promote-diff` 触发 Diff-Gate；支持单 Commit 回滚 | Cherry-pick Promote 流程是否符合日常操作习惯？ | `Pending` |

### 3. 统一命令与跨端 Skill 封装（`common/commands/` & 仓库根目录封装）
| 资产 | 核心内容 | 待你审核确认的焦点 | 状态 |
| :--- | :--- | :--- | :--- |
| [REGISTRY.md](../../common/commands/REGISTRY.md) | 7 个统一命令：`/iharness-init`、`-ticket`、`-workflow`、`-status`、`-review`、`-close`、`-promote` | 命令命名改为连字符 `/iharness-*` 以便跨端补全是否接受？ | `Pending` |
| [init.md](../../common/commands/init.md) 与其他命令规范 | `init.md`、`ticket.md`、`workflow.md`、`status.md`、`close.md`、`promote.md` | `/iharness-init` 交互式引导步骤是否足够简明？ | `Pending` |
| [skills/](../../common/commands/skills/) & 根级 Plugin/Adapter | 7 个标准 `SKILL.md` 真源 + 根级 `plugin.json` / `.claude-plugin/plugin.json` / `.agents/` / `AGENTS.md` / `.claude/` / `.cursor/` | 跨 Antigravity、Codex、DeepSeek Harness (`dsh`)、Claude Code、Cursor 的打包形态是否满意？ | `Pending` |
| [iharness CLI](../../common/commands/bin/iharness) | 零依赖 Python 3 CLI（`init`、`register`、`ticket`、`input`、`status`、`close`、`promote-diff`） | CLI 命令参数与输出信息是否顺手？ | `Pending` |

### 4. 首批 Workflow Presets（`common/library/workflow-presets/`）
| Preset | 阶段流转与门禁 | 产物路径映射（`artifacts_map`） | 待你审核确认的焦点 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| [software-dev.md](../../common/library/workflow-presets/software-dev.md) | 1. 需求与 SPEC (Review) → 2. 架构与拆解 (Review) → 3. 实现与自测 (Auto) → 4. 验收与归档 (Merge/Promote) | `docs/prd/`、`docs/arch/`、`docs/spec/`、`src/`、`tests/` | 4 个阶段拆分与路径映射是否贴合日常研发？ | `Pending` |
| [data-analysis.md](../../common/library/workflow-presets/data-analysis.md) | 1. 问题与口径定义 (Review) → 2. 探索与取数 (Auto) → 3. 交叉验证与归因 (Review) → 4. 报告交付 (Merge) | `docs/metrics/`、`analysis/queries/`、`analysis/notebooks/`、`reports/` | “先确认口径再取数”与“反证验证”门禁是否合适？ | `Pending` |
| [strategy-research.md](../../common/library/workflow-presets/strategy-research.md) | 1. 问题界定 (Review) → 2. 多源调研 (Auto) → 3. 多方案博弈 (Review) → 4. 定稿与 ADR (Merge) | `docs/strategy/`、`docs/research/`、`registry/adr/` | 调研“无孤证”门禁与红队质疑环节是否合适？ | `Pending` |

### 5. Project 部署模板（`common/library/project-template/`）
- [context/project.md](../../common/library/project-template/context/project.md)、[context/glossary-and-constraints.md](../../common/library/project-template/context/glossary-and-constraints.md)、[context/agents.md](../../common/library/project-template/context/agents.md)（默认最大并行 `3` Worktree）
- [workflow/router.md](../../common/library/project-template/workflow/router.md)
- [workspace/registry/artifacts.yaml](../../common/library/project-template/workspace/registry/artifacts.yaml)、`.gitignore.snippet`

---

## 二、审核批注区（Review Comments — 欢迎直接在此批注并提交）

> 可直接在下方表格填写你的修改意见，或告诉我编号（如“第 1.4 条熔断改 3 轮”），我将按 `input-and-review-lifecycle` 保留原文并迭代升级。

| 编号 / 文件 | 审核结论（通过 / 修改 / 驳回） | 你的具体批注或修改要求 |
| :--- | :--- | :--- |
| `1. constitution` | *待填写* | |
| `2. protocols & evolution` | *待填写* | |
| `3. commands & multi-app plugin` | *待填写* | |
| `4. workflow-presets` | *待填写* | |
| `5. project-template` | *待填写* | |

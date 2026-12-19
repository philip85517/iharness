# iHarness 项目初始输入汇总（中文版）

> **来源**：Google Drive 原始规格文档 + 项目启动至 P0 阶段用户全量原始输入  
> **英文版**：[2026-12-19-founding-inputs.en.md](./2026-12-19-founding-inputs.en.md)  
> **上游 Google Doc 原文快照**：[gdoc-harness-principles-raw.zh.md](./gdoc-harness-principles-raw.zh.md)

---

## 输入索引（按时间顺序留存，只追加不改写）

### `INP-001`（2026-11-10 ~ 2026-12-05 · Google Drive）
- **来源**：Google Drive `InfraHarnessFramework` / 《Harness 框架原则与提示词》（Doc ID: `1nodxhXA2M2pQpB4beqpgRIDtmxK-oNIbIjjeQM-jknc`）
- **核心诉求摘要**（全文见 [gdoc-harness-principles-raw.zh.md](./gdoc-harness-principles-raw.zh.md)）：
  - 构建能持续自进化、可感知、可控的 Harness 框架，显著提升复杂任务执行成功率与效率。
  - 以 Google Doc 为 SPEC 与规则迭代入口；整体拆分为 `Common`（抽象工作流程、目录组织、SKILL/插件约束、图文评审与分版本批注、原始输入留存、版本管理、checkpoint 验收与防过度查错、`Agent.md`、任务拆解与模型分级）与 `Project`（项目背景、约束、术语、历史参考、配置索引、handoff、并行 Agent 规范）。
  - 支持通用规范与项目规范在独立 `worktree` 试验、评估、合入主基线及回滚。
  - 提供简短稳定的 `/xxx:yyy` 统一命令降低操作成本。
  - 采用 **Top-Down（Head-First）层序遍历** 与人机协作逐步定义框架：第 0 步初始化边界 → 第 1 步逐层拆解 → 第 2 步全局树检查 → 第 3 步 6 大场景审查 → 第 4 步调研并逐个撰写草稿由人确认 → 第 5 步历史任务对照验证 → 第 6 步定版 V1.0 并命名。

### `INP-002`（2026-12-19 · 仓库结构与演进原则）
- **原文要点**：
  1. 目前落在 `/Users/zhoulin/Documents/iharness` 下；`Common` 与 `Project` 采用**独立全局 Common 仓 + 每个项目具体的 Project 空间**。项目部署时将两部分拷贝到项目同一位置部署生效；需要提升时，将本地确认有效的改动 cherry-pick 到 `Common` 或 `Project` 提交发布，避免每个项目都直接提交 merge 造成污染。
  2. 基本原则：长期跨项目通用的规范、内容与工作习惯存放在 `Common`；属于项目通用型规范（包括工作流程、文档位置等）放进 `Project`，更多具体项目内容在 `Project` 中实例化完成。
  3. 确认 Google Doc 作为高层理念/SPEC 入口、Git 作为运行态真源；采用“第 0–3 步完整推演 + 第 4 步 P0 核心闭环优先 + 工具链对齐 + 准备基准测试任务”策略。

### `INP-003`（2026-12-19 · 初始化入口与 Workflow Preset 路由）
- **原文要点**：
  1. 命令是第一步要 Setup 的内容；从用户视角来说，第一步应当是执行 `init` 初始化操作，引导用户按 Harness 流程填写项目目标，并初始化和调整 Project Instance 内容。
  2. 不同 Workflow 应有不同的 Stage 和不同的门禁（数据分析、项目开发、战略任务等各自不同），因此 Workflow 需要可扩展的 **Preset 模板库**，同时具备**智能路由**，可根据项目背景或当前任务性质自动路由到最合适的 Workflow。

### `INP-004`（2026-12-19 · 取消静态实验区、轨迹存放、输入溯源与文档放置）
- **原文要点**：
  1. 质疑单独设置 `workspace/experiments/` 的必要性：应该是拉出 `worktree` 时预置不同上下文，跑出结果；不好直接丢弃 `worktree`，好则整体 push 前通过 `git diff` 确认是否 Promote Harness 变更（因为单次实验模型上下文会交叉污染，难以孤立判断）。
  2. 询问 `worktree` 的轮次、轨迹、执行任务总结应放在哪里。
  3. 要求用户的 Comment 与聊天输入同时保留原文和总结；最终 Promote 成正式文档时，需要能够引用和总结历史碎片 Prompt 输入。
  4. 询问不同 Workflow 的各类文档（SPEC、讨论、PRD、架构、代码实现等）如何系统化放置与追踪，如何处理改版与追加、分散存储与定期 Merge。

### `INP-005`（2026-12-19 · 防 JSONL 膨胀、防冲突编号与快速检索关单）
- **原文要点**：
  - `.jsonl` 不断追加会导致文件过大，既影响模型检索上下文，也导致性能极差。
  - 任务编号、会话、Handoff 命名极其关键：纯顺序编号在多 Worktree 合并时极易发生 Collision；纯 Hash 又丢失先后顺序，而 Worktree 内任务通常是顺序增加的。
  - 需要前置设计：高效前后检索、关键词检索、任务 Ticket 快速关闭、索引与串联机制。

### `INP-006`（2026-12-19 · 过程可感知与防走偏监控）
- **原文要点**：
  - 日常工作中需要随时关注 Agent 是否走偏；Agent 中间输出常常难以直接看懂；尤其想知道“当前目标是什么、最近工作的 Progress 是什么、是否存在 Gap”。

### `INP-007`（2026-12-19 · 跨 App 聊天框斜杠命令整合）
- **原文要点**：
  - 调研 `init` 之后，能否在 Codex、Antigravity 等编码环境中直接使用类似 `iharness: status` 的命令，并设计一个可整合到各个 App 聊天框中注册本工程命令的模块。

### `INP-008`（2026-12-19 · 远端工程源与双语沉淀）
- **原文要点**：
  - 设置远端工程源为 `https://github.com/philip85517/iharness.git`；提交至远端，并将本项目目录下的讨论与输入内容以中英文两个版本初始化作为项目输入。

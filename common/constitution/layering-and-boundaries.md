# 分层加载与边界规范 (Draft v0.2)

## 1. 两层空间职责边界

| 维度 | `Common`（全局通用仓） | `Project`（项目模板 + 项目实例空间） |
| :--- | :--- | :--- |
| **定位** | 跨项目复用的工作习惯、元协议、CLI/Skill、通用 Preset 与 Project 初始模板 | 项目级流程定制、文档位置映射、工程动作绑定、项目上下文与运行态记忆 |
| **上游位置** | 远端：`https://github.com/philip85517/iharness.git` 的 `common/`（文档见 `docs/`） | 初始模板位于上述仓库 `common/library/project-template/` |
| **部署与迭代** | 经 `ih init`（支持本地或 `--from <git-url>`）拷贝至 `<project>/.iharness/common/` | 拷贝模板至 `<project>/.iharness/project/` 并经 `init` 实例化；有效改动经 `ih promote-diff` 审校后 Cherry-pick 回上游仓 |

---

## 2. `.iharness/project/` 的 Git 追踪边界

为了兼顾**跨机器可追溯**与**业务仓 Git 历史洁净**，严格划分如下：

| 类别 | 具体路径 | 是否进 Git | 理由 |
| :--- | :--- | :--- | :--- |
| **项目配置与流程** | `context/`、`workflow/`、`local-skills/` | **✅ 进 Git** | 项目目标、约束、路由与工程操作契约需跨人/跨机器共享 |
| **正式台账与复盘** | `workspace/registry/`、`workspace/retrospectives/` | **✅ 进 Git** | 正式产物索引、ADR 决策与 Bad Case 根因沉淀属长期知识 |
| **任务摘要与原话** | `workspace/tickets/*/ticket.md`、`inputs/`、定稿 `drafts/` | **✅ 进 Git** | 保留 Pulse/关单结论与用户需求原文溯源（分片受控且支持冷压缩） |
| **过程流水与派生缓存** | `workspace/runtime/`、`workspace/tickets/*/trace/*.jsonl` | **❌ 不进 Git**（`.gitignore` 忽略） | `runtime/` 可秒级本地重建；高频底层 tool trace 仅本地保留，精华在关单时折叠进 `ticket.md` |

---

## 3. 加载优先级与覆盖红线

加载顺序：**`Common/constitution` → `Common/protocols` → `Project/context` → `Project/workflow` → `Ticket/Current Pulse`**。

1. **允许项目特化（Override Allowed）**：
   - 工作流 Stage 增减、文档落盘路径（`artifacts_map`）、具体门禁检查项、模型档位映射、`project-ops.yaml` 工程命令、项目术语与配额。
2. **禁止覆盖红线（Non-Overridable）**：
   - 原始输入不篡改原则（`inputs/` 只追加）；
   - 跨分支合并零冲突存储约定（`tickets/<id>/` 隔离 + `runtime/` 派生）；
   - Pulse 卡强制包含 **Recap + Gap 与走偏自检**，拍板项强制附 **Decision Card**；
   - `.iharness/` 改动必须经 **Diff-Gate** 确认后才能 Promote 回上游仓。

---

## 4. 上游 Google Doc 与 Git 真源关系

- **Google Doc（《Harness 框架原则与提示词》）**：高层理念、SPEC 讨论、重大改版评审入口。
- **Git 仓库（`https://github.com/philip85517/iharness.git` 及下游项目）**：Agent 执行态唯一真源（SSOT），支持跨机器克隆、部署与版本回溯。

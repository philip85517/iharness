# 分层加载与边界规范 (Draft v0.1)

## 1. 两层空间职责边界

| 维度 | `Common`（全局通用仓） | `Project`（项目模板 + 项目实例空间） |
| :--- | :--- | :--- |
| **定位** | 跨项目复用的工作习惯、元协议、命令驱动、通用 Preset 与 Skill | 项目级流程定制、文档位置映射、项目背景约束、运行态记忆 |
| **变更频率** | 低频、需经真实项目 Worktree 验证后 Promote 合入 | 高频（随任务推进持续更新 `workspace/`，按需裁剪 `workflow/`） |
| **部署形态** | 拷贝至 `<project>/.iharness/common/` | 拷贝模板至 `<project>/.iharness/project/` 并经 `init` 实例化 |

## 2. 加载优先级与覆盖规则

加载顺序：**`Common/constitution` → `Common/protocols` → `Project/context` → `Project/workflow` → `Ticket/Current Pulse`**。

1. **允许项目特化（Override Allowed）**：
   - 工作流 Stage 增减、文档落盘路径（`artifacts_map`）、具体 Stage 门禁检查项、项目专属术语与角色配额。
2. **禁止覆盖红线（Non-Overridable）**：
   - 原始输入不篡改原则（`inputs/` 只追加）；
   - 跨分支合并零冲突存储约定（`tickets/<id>/` 隔离 + `runtime/` 派生）；
   - Pulse 卡强制包含 **Gap 与走偏自检**；
   - `.iharness/` 改动必须经 **Diff-Gate** 确认后才能 Promote 回上游 `Common` 或 `Project` 模板。

## 3. 上游 Google Doc 与本地 Git 真源关系

- **Google Doc（《Harness 框架原则与提示词》）**：高层理念、SPEC 讨论、重大改版评审入口。
- **Git 仓库（`/Users/zhoulin/Documents/iharness` 及下游项目）**：Agent 执行态唯一真源（SSOT）。重大原则变更后，同步更新双方版本锚点。

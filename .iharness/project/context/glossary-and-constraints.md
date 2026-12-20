# 关键术语与项目约束

## 1. 核心术语表（Glossary）
| 术语 | 本项目严格定义 |
| :--- | :--- |
| **Common** | 跨项目通用的长期工作准则、协议、命令、Preset 库与项目模板（位于根 `common/`）。 |
| **Project** | 项目级工作流路由、背景上下文、运行态 Ticket 与产出台账（位于 `.iharness/project/`）。 |
| **Pulse** | 四段式防走偏监控快照（目标锚点 / 人话进展 / Gap 与走偏自检 / 下一步）。 |
| **Ticket** | 以 `T-YYMMDD-HHMM-<hash>-<slug>` 命名的任务全生命周期单元，路径固定不搬家。 |
| **Diff-Gate & Promote** | 合并或推送前对规则目录执行 `git diff` 审计，将验证有效的局部改动 Cherry-pick 回上游。 |

## 2. 硬性技术与工程约束（Constraints）
- **零外部依赖 CLI**：`common/commands/bin/iharness` 必须仅使用 Python 3 标准库，保证任意环境开箱即用。
- **自举不冗余**：本仓采用 `--self-host` 模式，禁止在 `.iharness/common/` 下拷贝第二份 `common/`。
- **双语关键文档**：面向项目输入、核心架构决策与 Review 汇总包均需同步维护中文与英文版本。

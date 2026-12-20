# `/iharness-init` — 向导式项目初始化规范 (P0 第一入口)

## 1. 设计目标

从用户视角出发，`/iharness-init` 是接入 iHarness 的**第一步**。它不仅是目录部署，更是一个**交互式引导向导**，同时完成**各编码工具聊天框命令注册**。

## 2. 执行步骤（Agent 必须按序引导）

### Step 1：拷贝部署框架底座并注册聊天框命令
运行 CLI 将上游 `common/` 与 `project-template/` 物化到 `<project-root>/.iharness/`，并自动写入目标端适配文件（默认 `antigravity,codex,deepseek`，可用 `--targets all` 同步支持 `claude,cursor`）：
```bash
iharness init <project-root> \
  --name "<ProjectName>" \
  --goal "<InitialGoal>" \
  --preset "<PresetID>" \
  --targets "antigravity,codex,deepseek"
```
同时确保 `.iharness/.gitignore` 忽略派生缓存目录 `project/workspace/runtime/`。

### Step 2：引导填写 Project Context（交互问答，一次只聚焦必要项）
引导用户确认或补充 `.iharness/project/context/project.md` 与 `glossary-and-constraints.md`：
1. **核心目标（Goal）**：本项目到底要解决什么问题？
2. **范围与成功标准（Scope & Success Criteria）**：V1 做什么、明确不做什么、怎样算成功？
3. **关键约束与术语**：技术栈限制、外部依赖、专属业务名词、绑定的 Google Doc / Git 远端。

### Step 3：智能路由与初始化 Project Workflow
1. 根据项目背景，从 `common/library/workflow-presets/` 中推荐最匹配的 **主 Workflow Preset**（如 `software-dev` / `data-analysis` / `strategy-research`）及可选辅助 Workflow；
2. 展示该 Workflow 的 **阶段（Stages）、产出目录映射（`artifacts_map`）与门禁（Gates）**，询问用户是否需要裁剪或修改路径；
3. 确认后实例化写入 `.iharness/project/workflow/active/` 与 `router.md`。

### Step 4：就绪检查与第一张 Ticket
1. 运行 `iharness status` 验证 `runtime/dashboard.md` 与 `tickets.index.tsv` 正常生成；
2. 询问用户：“是否现在就创建第一张任务 Ticket（`/harness:ticket`）开始推进？”

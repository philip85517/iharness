# `/ih-init` — 向导式项目初始化规范 (v0.2)

## 1. 冷启动前置（尚未安装/初始化前）
若当前终端尚未挂载 `ih` 插件或处于全新环境，先通过根目录 [BOOTSTRAP.md](../../BOOTSTRAP.md) 中的引导提示词让 Agent 完成环境检查与上游仓库拉取（`https://github.com/philip85517/iharness.git`）。

## 2. 执行步骤（Agent 按序引导）

### Step 1：拷贝部署底座并注册 `/ih-*` 命令
```bash
ih init <project-root> \
  --name "<ProjectName>" \
  --goal "<Goal>" \
  --preset "<PresetID>" \
  --targets "antigravity,codex,deepseek"
```
*支持 `--from <git-url-or-local-path>` 跨机器拉取上游；在 iHarness 主仓自身使用 `--self-host`。*

### Step 2：引导填写 Project Context 与高频工程动作
1. 完善 `.iharness/project/context/project.md`（目标、范围、可判定成功标准）与 `glossary-and-constraints.md`；
2. 结合项目技术栈（如网页项目），引导配置 `.iharness/project/context/project-ops.yaml` 中的 `install` / `preview` / `build` / `test` / `deploy` / `db_backup`（高危项保持 `require_confirm: true`）。

### Step 3：确定默认 Workflow 与第一张 Ticket
1. 根据项目大方向选定 `default_workflow` 并实例化进 `workflow/active/`（任务级切换采用静默路由+Pulse 标注，无需频繁打断）；
2. 运行 `ih status` 验证就绪，询问是否创建第一张 Ticket（`/ih-ticket`）。

# Pulse 监控卡、Decision Card 与 Dashboard 聚合协议 (Draft v0.2)

## 1. 精简 Pulse 快照规范（少机器套话 + 极简前情提示）

每个活跃 `ticket.md` 顶部维护一份 **Current Pulse**（原地覆盖更新，**严格控制在 25~30 行内**，多要点优先用表格）：

```markdown
## Current Pulse
- **Updated**: 2026-12-27T13:20:00+08:00 (Turn 4 · auto-routed: software-dev)
- **Recap (前情提示)**: <1~2句（≤80字）交代上次你拍板了什么、为什么走到当前这一步>
- **Goal**: <一句话目标锚点>
- **Stage**: <Workflow · Stage X/Y · 退出门禁>
- **Progress**: <2~3条实打实的结果 + 产物路径/命令证据，禁流水账>
- **Gap & Drift**: 对齐度=`正常|轻微偏离|需纠偏` ｜ 距门禁还差=<具体缺口> ｜ 需决策=`无|<待拍板问题>`
- **Next**: <下一轮具体动作>
```

---

## 2. 待拍板决策卡规范（Decision Card）

当需要用户拍板时，**禁止只抛干瘪的 A/B 选项**，必须随 Pulse 输出标准 Decision Card：

1. **前情与历史约束**：1~2 句说明此事由哪轮讨论引发、此前已定下的约束是什么；
2. **方案对比表**：用表格对比各方案的 `做法 / 优点 / 代价或风险`；
3. **决策影响面**：选 A 或 B 后会改动哪些模块/规则、是否可逆；
4. **推荐结论与理由**：明确给出建议选项及一句话依据。

---

## 3. 跨 Worktree 聚合驾驶舱（`runtime/dashboard.md`）

1. 执行 `git worktree list --porcelain` 扫描本机所有活跃 Worktree 路径；
2. 汇总各 Worktree 下 `tickets/*/ticket.md`（按最新 `Updated` 去重）；
3. 输出 `runtime/dashboard.md`（三区：**🚨 需人工介入 / 阻塞 / 待复盘 Bad Case 提醒** → **🔄 进行中（Recap / Goal / Progress / Gap）** → **✅ 最近已关闭**）。

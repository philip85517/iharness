# 本项目 Agent 角色、模型档位与并发配额配置

- active_profile: balanced   # quality-first | balanced | token-saver
- max_parallel_worktrees: 3
- drift_idle_turn_limit: 10
- drift_same_error_retry_limit: 3
- drift_stage_rework_limit: 5

## 模型档位映射示例（可按实际可用模型覆盖）
- **High (旗舰推理)**：Gemini Pro (High) / GPT-5 (High) / DeepSeek Reasoner
- **Standard (主力均衡)**：Gemini Flash / Codex Standard / DeepSeek Chat
- **Fast (轻量检索)**：Gemini Flash-Lite / Mini / Fast

## 推荐角色分工
- **Coordinator（主控）**：路由、拆 Ticket、维护 Pulse 与 Decision Card、关单收口。
- **Worker（执行）**：在独立 Worktree 或角色草稿区工作，按可判定门禁交付结果。
- **Alignment Reviewer（防走偏审计）**：关键节点仅基于 `原始 Goal + Input` vs `产物 Diff` 做只读核验。

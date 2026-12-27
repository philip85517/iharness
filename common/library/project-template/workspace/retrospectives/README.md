# Bad Case 沉淀与批量 Root Cause 复盘区 (`retrospectives/`)

当任务触发熔断、Gate 重大打回或实际结果与预期 Gap 较大时，运行 `ih retro add <ticket-id> --gap "..." --cause "..."` 将摘要级 Case 沉淀至此（进 Git 追踪）。

当待复盘 Case 达到 **5 条** 时，`ih status` 会提醒开展一次横向 Root Cause 批量分析，输出改进建议经确认后迭代对应 Workflow Preset 或门禁规范。

# iHarness P0 Review Pack & v0.2 Revision Summary (English)

> **Status**: `Revised to v0.2` (All 23 inline review comments evaluated and integrated; ready for Step 5 benchmark validation before V1.0)  
> **Chinese Version**: [2026-12-20-p0-review-pack.zh.md](./2026-12-20-p0-review-pack.zh.md)  
> **Founding Inputs**: [2026-12-19-founding-inputs.en.md](../inputs/2026-12-19-founding-inputs.en.md) ｜ **Design Decisions**: [2026-12-19-v0.1-design-decisions.en.md](../discussions/2026-12-19-v0.1-design-decisions.en.md)

---

## 1. v0.1 → v0.2 Inline Review Resolution Summary (23 Comments)

| Review Topic | Verdict | Integrated Changes & Files |
| :--- | :--- | :--- |
| **Decision Card + Concise Pulse + Recap** | ✅ Adopted | Added **Decision Card** (context / comparison table / impact / recommendation); added ≤80-char `Recap` in Pulse, trimmed boilerplate: [AGENTS.md](../../common/constitution/AGENTS.md), [pulse-and-dashboard.md](../../common/protocols/pulse-and-dashboard.md) |
| **Measurable Acceptance & Anti-Over-Checking** | ✅ Adopted | Codified 3 decidable rules (scope lock / retry cap / minimal sufficient evidence): [AGENTS.md](../../common/constitution/AGENTS.md) |
| **Circuit-Breaker Thresholds (`10 / 5`)** | ⚖️ Tuned | Set to **`10` idle turns + `3` consecutive identical errors (`5` total stage reworks)** to preserve exploration without burning tokens on identical failures: [checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) |
| **Gate Efficiency & Bad Case Loop** | ⚖️ Split | Capture cross-platform proxy metrics (`turns`, `tool_calls`, `elapsed_sec`, `retries`, `files_read_bytes`; optional `tokens`); added `ih retro` Bad Case capture with batch Root Cause review at `5` cases: [checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) |
| **Model Presets & Subagent Scoping** | ✅ Adopted | Added `quality-first` / `balanced` / `token-saver` profiles; enforced file + line-range scoping for subagent references: [task-and-model-routing.md](../../common/constitution/task-and-model-routing.md) |
| **Cross-Machine Git Source & Tracking Scope** | ⚖️ Tuned | Bound upstream to `github.com/philip85517/iharness.git` (`ih init --from`); tracked `inputs/`, `ticket.md`, `retrospectives/` in Git while gitignoring noisy `trace/` & derived `runtime/`: [layering-and-boundaries.md](../../common/constitution/layering-and-boundaries.md) |
| **Zero-Token Search/Load & Cold Compaction** | ✅ Adopted | Implemented `ih load`, `ih search --scope hot\|cold\|all`, and `ih compact` (compressing old shards to `archive.jsonl.gz` while keeping `ticket.md` searchable): [ticket-and-id.md](../../common/protocols/ticket-and-id.md), [ih](../../common/commands/bin/ih) |
| **Non-Blocking Task Routing** | ✅ Adopted | Task-level routing switches silently (annotated `auto-routed` in Pulse) and tunes via closed-ticket smoothness: [workflow-and-router.schema.md](../../common/protocols/workflow-and-router.schema.md) |
| **Short Prefix + Pre-Init Prompt + CLI Ops** | ⚖️ Tuned | Shortened commands to **`/ih-*`** + `ih` CLI alias; added [BOOTSTRAP.md](../../BOOTSTRAP.md); added `ih wt new/commit/merge/drop`; routed project-specific engineering commands via `ih ops` -> [project-ops.yaml](../../common/library/project-template/context/project-ops.yaml) (high-risk ops require `--confirm`) |

---

## 2. Next Step (Step 5 Benchmark Validation)

Select 1–2 representative benchmark tasks, onboard via `BOOTSTRAP.md` / `/ih-init`, measure rework, drift frequency, and human burden, then finalize **V1.0**.

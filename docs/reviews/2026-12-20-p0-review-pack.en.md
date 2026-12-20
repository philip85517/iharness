# iHarness v0.1 P0 Review Pack (English)

> **Status**: `Pending Review` (Draft v0.1 — awaiting module-by-module sign-off before Step 5 benchmark validation and V1.0 release)  
> **Chinese Version**: [2026-12-20-p0-review-pack.zh.md](./2026-12-20-p0-review-pack.zh.md)  
> **Founding Inputs**: [2026-12-19-founding-inputs.en.md](../inputs/2026-12-19-founding-inputs.en.md) ｜ **Design Decisions**: [2026-12-19-v0.1-design-decisions.en.md](../discussions/2026-12-19-v0.1-design-decisions.en.md)

---

## 1. Pending-Review Inventory (5 Groups)

### 1. Common Constitution (`common/constitution/`)
| Document | Core Rules & Default Thresholds | Review Questions to Confirm | Status |
| :--- | :--- | :--- | :--- |
| [AGENTS.md](../../common/constitution/AGENTS.md) | Plain-language progress (no raw tool logs), mandatory 3-question Pulse check, stop after `2` consecutive failures on same path, never full-read cold JSONL | Are communication style & anti-over-checking rules well-calibrated? | `Pending` |
| [layering-and-boundaries.md](../../common/constitution/layering-and-boundaries.md) | Precedence `Common → Project → Ticket Pulse`; overrides allowed for workflows/paths/gates, forbidden on append-only inputs & conflict-free ticket layout | Are the non-overridable boundaries complete? | `Pending` |
| [task-and-model-routing.md](../../common/constitution/task-and-model-routing.md) | Ticket scoped to `1–2 sessions / 1 worktree`; 3-tier model guidance; sub-agents return conclusions & paths only | Should model tiering include explicit cost/budget prompts? | `Pending` |
| [checkpoints-and-drift.md](../../common/constitution/checkpoints-and-drift.md) | Auto / Review / Merge gates; **circuit breaker at 5 idle turns or 2 failed retries**; fresh-eyes alignment check | Is `5 turns / 2 retries` too loose or too strict? | `Pending` |

### 2. Common Protocols & Evolution (`common/protocols/` & `evolution/`)
| Document | Core Design & Default Thresholds | Review Questions to Confirm | Status |
| :--- | :--- | :--- | :--- |
| [ticket-and-id.md](../../common/protocols/ticket-and-id.md) | `T-YYMMDD-HHMM-<4char-hash>-<slug>` + scoped `INP-001`; rolling shard limit **50 entries or 32KB**; fixed ticket path on close; derived `tickets.index.tsv` | Do the 50-entry / 32KB shard limits and frontmatter fields fit your retrieval needs? | `Pending` |
| [pulse-and-dashboard.md](../../common/protocols/pulse-and-dashboard.md) | 4-part Pulse (`Goal / Progress / Gap / Next`, ≤30 lines); cross-worktree aggregation via `git worktree list` | Does the Pulse card surface drift clearly at a glance? | `Pending` |
| [input-and-review-lifecycle.md](../../common/protocols/input-and-review-lifecycle.md) | 3-tier funnel (verbatim `inputs/` → `[src: INP]` `drafts/` → living doc with sources); living docs revise in-place, logs/ADRs append-only | Does the revise vs. append split match your expectations? | `Pending` |
| [multi-worktree-sync.md](../../common/protocols/multi-worktree-sync.md) | One ticket per worktree; same-worktree sub-agents write role-suffixed drafts merged by Coordinator | Is same-worktree concurrency guard sufficient? | `Pending` |
| [workflow-and-router.schema.md](../../common/protocols/workflow-and-router.schema.md) | Preset schema (frontmatter + stage gates) and two-level routing (`init` default + per-task dynamic switch) | Should cross-domain task routing always require explicit 1-line user confirmation? | `Pending` |
| [worktree-exp-and-promote.md](../../common/evolution/worktree-exp-and-promote.md) | No `experiments/` folder — worktree is the sandbox; pre-merge `promote-diff` Diff-Gate; single-commit `git revert` rollback | Does the cherry-pick Promote workflow match your release habit? | `Pending` |

### 3. Unified Commands & Cross-App Plugin/Skill Packaging
| Asset | Scope | Review Questions to Confirm | Status |
| :--- | :--- | :--- | :--- |
| [REGISTRY.md](../../common/commands/REGISTRY.md) | 7 commands: `/iharness-init`, `-ticket`, `-workflow`, `-status`, `-review`, `-close`, `-promote` | Is the hyphenated `/iharness-*` naming acceptable for cross-app autocomplete? | `Pending` |
| Command Specs (`common/commands/*.md`) | `init.md`, `ticket.md`, `workflow.md`, `status.md`, `close.md`, `promote.md` | Is `/iharness-init` onboarding concise and guided enough? | `Pending` |
| [skills/](../../common/commands/skills/) & Root Plugin Packaging | 7 canonical `SKILL.md` bundles + root `plugin.json`, `.claude-plugin/plugin.json`, `AGENTS.md`, `.agents/`, `.claude/`, `.cursor/` | Does the packaging cleanly cover Antigravity, Codex, DeepSeek Harness (`dsh`), Claude Code, and Cursor? | `Pending` |
| [iharness CLI](../../common/commands/bin/iharness) | Zero-dependency Python 3 CLI (`init`, `register`, `ticket`, `input`, `status`, `close`, `promote-diff`) | Are CLI flags and terminal outputs clean and ergonomic? | `Pending` |

### 4. Initial Workflow Presets (`common/library/workflow-presets/`)
| Preset | Stages & Gates | Natural Artifact Paths (`artifacts_map`) | Review Questions to Confirm | Status |
| :--- | :--- | :--- | :--- | :--- |
| [software-dev.md](../../common/library/workflow-presets/software-dev.md) | 1. SPEC (Review) → 2. Arch & Breakdown (Review) → 3. Impl & Tests (Auto) → 4. Verify & Archive (Merge/Promote) | `docs/prd/`, `docs/arch/`, `docs/spec/`, `src/`, `tests/` | Do the 4 stages and default paths fit your coding workflow? | `Pending` |
| [data-analysis.md](../../common/library/workflow-presets/data-analysis.md) | 1. Metric Def (Review) → 2. Exploration (Auto) → 3. Cross-Validation & Attribution (Review) → 4. Report (Merge) | `docs/metrics/`, `analysis/queries/`, `analysis/notebooks/`, `reports/` | Are the metric-signoff and counter-evidence gates right? | `Pending` |
| [strategy-research.md](../../common/library/workflow-presets/strategy-research.md) | 1. Framing (Review) → 2. Multi-Source Research (Auto) → 3. Options Debate (Review) → 4. Memo & ADR (Merge) | `docs/strategy/`, `docs/research/`, `registry/adr/` | Are source-citation and red-team challenge steps sufficient? | `Pending` |

### 5. Project Template (`common/library/project-template/`)
- [context/project.md](../../common/library/project-template/context/project.md), [context/glossary-and-constraints.md](../../common/library/project-template/context/glossary-and-constraints.md), [context/agents.md](../../common/library/project-template/context/agents.md) (default `max_parallel_worktrees: 3`)
- [workflow/router.md](../../common/library/project-template/workflow/router.md)
- [workspace/registry/artifacts.yaml](../../common/library/project-template/workspace/registry/artifacts.yaml), `.gitignore.snippet`

---

## 2. Review Comments

| Section / File | Decision (`Approve / Revise / Reject`) | Comments / Requested Changes |
| :--- | :--- | :--- |
| `1. constitution` | *TBD* | |
| `2. protocols & evolution` | *TBD* | |
| `3. commands & multi-app plugin` | *TBD* | |
| `4. workflow-presets` | *TBD* | |
| `5. project-template` | *TBD* | |

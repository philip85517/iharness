# iHarness Project Founding Inputs (English)

> **Source**: Google Drive founding specification + verbatim user inputs from project kickoff through P0  
> **Chinese Version**: [2026-12-19-founding-inputs.zh.md](./2026-12-19-founding-inputs.zh.md)  
> **Raw Google Doc Snapshot (ZH)**: [gdoc-harness-principles-raw.zh.md](./gdoc-harness-principles-raw.zh.md)

---

## Input Log (Chronological & Append-Only)

### `INP-001` (2026-11-10 ~ 2026-12-05 · Google Drive)
- **Source**: Google Drive `InfraHarnessFramework / Harness 框架原则与提示词` (Doc ID: `1nodxhXA2M2pQpB4beqpgRIDtmxK-oNIbIjjeQM-jknc`)
- **Core Requirements Summary**:
  - Build a continuously self-evolving, observable, and controllable Harness framework that significantly improves success rate and efficiency on complex tasks.
  - Use Google Docs as the iterative SPEC & discussion entry point; split the framework into `Common` (abstract workflows, directory structure, SKILL/plugin rules, visual + annotated review with raw input preservation, draft-to-Git versioning, acceptance checkpoints & anti-over-checking, `AGENTS.md` conventions, task decomposition & model tiering) and `Project` (project background, constraints, glossary, historical references, config index, handoff, parallel agent rules).
  - Support testing candidate Common and Project rules inside isolated `worktree` environments, evaluating results, merging/promoting winners, and rolling back regressions.
  - Provide concise, memorable unified commands (`/xxx:yyy` style) for daily workflows.
  - Design the framework collaboratively using a **Top-Down (Head-First) level-order traversal**: Step 0 boundary initialization → Step 1 recursive zone decomposition → Step 2 full-tree consistency audit → Step 3 6-scenario stress review → Step 4 research & user-reviewed drafts → Step 5 A/B validation on past tasks → Step 6 V1.0 release & naming.

### `INP-002` (2026-12-19 · Repository Topology & Layering Principles)
- **Key Points**:
  1. Anchor initial development at `/Users/zhoulin/Documents/iharness`. Use an **independent global Common repository + per-project Project space**. During deployment into a target project, both are copied into a single project location to take effect; verified improvements are selectively cherry-picked (promoted) back upstream to `Common` or `Project` to prevent cross-project merge noise.
  2. Core layering rule: long-term cross-project rules and working habits live in `Common`; project-generic conventions (workflows, document paths, etc.) and concrete project instances live in `Project`.
  3. Confirmed Google Docs as the high-level SPEC/review entry and Git as the runtime SSOT; adopted the P0 Walking Skeleton priority after completing Steps 0–3.

### `INP-003` (2026-12-19 · Setup-First `init` & Workflow Preset Routing)
- **Key Points**:
  1. Commands must be set up first. From the user's perspective, `init` is the very first step—actively guiding the user through the Harness flow to fill in project goals and initialize/tune the Project instance.
  2. Different task types (data analysis, software development, strategy, etc.) require different stages and stage gates. `workflow` should provide an extensible **Preset library** plus an **intelligent router** that routes tasks based on project context and task nature.

### `INP-004` (2026-12-19 · Removing Static Experiments, Trace Placement, Traceability & Artifact Placement)
- **Key Points**:
  1. Questioned the need for `workspace/experiments/`: the `worktree` itself is the experiment (preset context, execute, discard worktree if poor, or confirm Harness promotion via `git diff` before push), avoiding cross-session context contamination.
  2. Asked where worktree turns, execution traces, and task summaries should live.
  3. Required preserving both verbatim text and summaries for user comments and chat fragments, enabling formal promoted documents to cite and summarize historical prompt fragments.
  4. Asked how heterogeneous workflow artifacts (SPEC, discussions, PRD, architecture, code) should be systematically placed, tracked, revised vs. appended, and consolidated.

### `INP-005` (2026-12-19 · Anti-Bloat JSONL, Collision-Free Ordered IDs & Fast Ticket Closing)
- **Key Points**:
  - Unbounded `.jsonl` appending causes huge files that degrade model retrieval context and system performance.
  - Sequential IDs collide when parallel worktrees merge, whereas pure hashes lose chronological ordering (critical within a worktree).
  - Required upfront design for fast before/after navigation, keyword search, fast ticket closing, indexing, and chaining.

### `INP-006` (2026-12-19 · Observability & Anti-Drift Monitoring)
- **Key Points**:
  - Needed a clear way to detect whether an Agent is drifting off-track without deciphering verbose intermediate tool logs—specifically surfacing **Goal**, **Recent Progress**, and **Gaps**.

### `INP-007` (2026-12-19 · Cross-App Chat Slash Command Integration)
- **Key Points**:
  - Requested feasibility research and a unified adapter module so projects initialized with `iharness` automatically register slash commands inside coding apps such as Antigravity and Codex.

### `INP-008` (2026-12-19 · Remote Origin & Bilingual Project Records)
- **Key Points**:
  - Set remote origin to `https://github.com/philip85517/iharness.git`, commit and push to remote, and initialize bilingual (Chinese + English) input and discussion records inside the Git repository.

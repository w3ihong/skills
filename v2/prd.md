# Agent Task Workflow — Loop, Validation, and Skill Revisions

## Objective

Make the existing `ramble → triage → prd → implan → implementation` workflow a documented
loop that runs autonomously with only three human checkpoints: C1 (clarify requirements
after triage, before PRD), C2 (review high-level implan before implementation), C3 (review
the post-implementation verification report). Add an independent post-implementation
validation step and support PM-provided PRDs as the entry point.

## Background

The workspace's four skills (`triage`, `task-planning`, `plan-evaluation`,
`task-implementation`) define each stage but no orchestration, no persisted evaluation
output, no independent post-implementation audit, and no human gate. A PM may hand over a
PRD instead of a raw ramble. The owner reviewed the design and confirmed the loop flow and
the new validation role before implementation (see `ramble.md`).

## Scope

### In Scope

- New `task-orchestrator` skill: drives a task through the pipeline, tracks artifact state,
  and pauses at gates C1/C2/C3 with recorded sign-off files.
- New `implementation-validation` skill: post-implementation audit producing
  `verification.md`, checking conventions, spec compliance, side effects, and tech debt.
- Patches to the four existing skills to wire in gates, artifact persistence (`eval.md`),
  decision/loop-back tables, and resolve the `task-implementation` step 2/7 overlap.
- PM-PRD entry support: treat the PM PRD as `ramble.md`, normalize during planning, and
  produce a `PRD Reconciliation` section.
- Path convention: canonical task artifact location is `docs/task/<task-name>/`.
- Document the loop in the workspace `AGENTS.md`.

### Out of Scope

- Migrating existing `tasks/<task-name>/` folders to `docs/task/`.
- Changing the artifact schemas of `ramble.md`, `triage.md`, `prd.md`, `implan.md`,
  `subplan_*.md`.
- Any production code changes in the FastAPI/Next.js repos.
- Persisting plan-evaluation or verification findings anywhere other than the task folder.

## Functional Requirements

### FR1 — Orchestrator

- FR1.1 The orchestrator skill determines a task's current state from which artifacts exist
  (`ramble.md`, `triage.md`, `prd.md`, `implan.md`, `eval.md`, `verification.md`, gate files).
- FR1.2 It dispatches to the correct stage skill (triage / task-planning / plan-evaluation /
  task-implementation / implementation-validation) based on state.
- FR1.3 It pauses and asks the human at gate C1 (post-triage), C2 (post-eval/PASS), and
  C3 (post-validation), recording answers to `${task-dir}/gate_*.md` files.
- FR1.4 It supports an `init` stage: scaffold an empty task folder, then accept either raw
  intent (write `ramble.md`) or a PM PRD (copy as `ramble.md`, mark as PM-provided).

### FR2 — Implementation validation

- FR2.1 Runs after implementation and independently re-runs the pipeline checks
  (lint, tests, build) relevant to the repo.
- FR2.2 Checks spec compliance: trace each FR / NFR / acceptance criterion / Definition-of-Done
  item to concrete evidence (`file:line`); flag missing or mis-implemented requirements.
- FR2.3 Checks repository conventions (naming, layers/CRUD-only DB access, response envelope,
  import ordering, design tokens, component patterns, supabase client usage).
- FR2.4 Checks for side effects: changes outside the planned files, regression risk, unexpected
  DDL/migrations, changed behavior not required by the plan.
- FR2.5 Checks for tech debt: scope creep, introduced TODOs/FIXMEs, dead code, avoidable
  duplication, undocumented deviations (must be logged as explicit debt).
- FR2.6 Writes `docs/task/<task-name>/verification.md` with status PASS / PASS WITH ISSUES / FAIL,
  severity-ranked findings, evidence references, and a recommendation.

### FR3 — Plan evaluation persistence

- FR3.1 `plan-evaluation` writes `docs/task/<task-name>/eval.md` containing the overall status
  and prioritized findings.
- FR3.2 It includes a decision table: BLOCKED → rewind to planning; PASS WITH CHANGES → apply
  changes then re-evaluate (or proceed with human approval); PASS → hand off to gate C2.

### FR4 — PM-PRD entry

- FR4.1 A PM-supplied PRD is copied as `ramble.md` and flagged as PM-provided.
- FR4.2 Triage validates it against the repository as it would any ramble (do not accept
  blindly; reconcile with repo evidence).
- FR4.3 Planning normalizes the PM PRD into `prd.md` (fills gaps, marks conflicts) instead of
  authoring from scratch, and records a `PRD Reconciliation` section capturing what was
  accepted/modified/rejected and why.

### FR5 — Implementation handoff clarifications

- FR5.1 `task-implementation` step 2 is narrowed to plan executability and prerequisite
  validation only (no full plan-quality review).
- FR5.2 `task-implementation` step 7 runs the literal verification (acceptance criteria +
  tests/lint/build) and then hands off to `implementation-validation` for the independent audit.

## Non-Functional Requirements

- NFR1 Skills remain minimalistic and consistent with existing skill-doc style.
- NFR2 Targeted edits only; no whole-file reformats of existing skills.
- NFR3 All skill frontmatter valid: `name` matches folder, `description` present and in third
  person, front-loading trigger keywords.
- NFR4 New skills self-contained; no new dependencies.
- NFR5 The loop favors autonomy: between gates, no human input is required.
- NFR6 Human gates are explicit stops with a persisted record; the orchestrator never guesses
  a human decision.

## Assumptions

- A1 Skills auto-discover from `.opencode/skills/<name>/SKILL.md`; no config registration
  needed, but a restart is required for new skills to surface.
- A2 Opencode config is not hot-reloaded; the user must restart after skill changes.
- A3 `plan-evaluation` and `verification` statuses are the machine-parseable signal the
  orchestrator branches on.

## Constraints

- Do not break the four existing skills' core responsibilities.
- Do not invent repository conventions.
- Keep `docs/task/` as the canonical path; do not migrate legacy `tasks/`.
- Do not add comments or prose beyond what each skill needs.

## Risks

- R1 New skills silently not surfaced due to bad frontmatter → mitigate with frontmatter
  validation during this implementation.
- R2 Gate files drift from actual human decisions → gates must be written immediately after
  the human answers, by the model, with the human's words.
- R3 Orchestrator overreach (auto-deciding statuses) → orchestrator only branches on explicit
  status values in `eval.md` / `verification.md`; ambiguous status → ask.

## Success Criteria

- SC1 `task-orchestrator` and `implementation-validation` exist as valid skills.
- SC2 All four existing skills patched to wire in gates, `eval.md`, decisions, and handoffs.
- SC3 `AGENTS.md` documents the loop and when to trigger the orchestrator.
- SC4 This task itself produces `eval.md` (gate C2 equivalent) validating the plan.
- SC5 No existing skill file corrupted; frontmatter of all six skills validates.
- SC6 The PM-PRD path is documented in `task-planning` and `task-orchestrator`.

## Open Questions

- None blocking. Q1/Q2 from triage resolved as noted there.
# Task Triage — Agent workflow loop, validation skill, and skill revisions

Date: 2026-09-28
Scope: `docs/task/agent-workflow-loop/ramble.md` + the four skills in `.opencode/skills/`
(`triage`, `task-planning`, `plan-evaluation`, `task-implementation`) + workspace `AGENTS.md`.

## Problem

The current workflow (`ramble → triage → planning/prd/implan → plan-evaluation →
implementation`) has no loop, no independent post-implementation validation, no formal
human gates, and no defined behavior for a PM-supplied PRD. Findings are summarized from
owner discussion and confirmed by reading each skill and the usage examples in `tasks/`.

## Expected Behaviour

- An orchestrator drives a task through the pipeline, pausing only at three gates where the
  human must be asked: C1 (clarify after triage, before PRD), C2 (review high-level implan
  before implementation), C3 (review verification report).
- A new independent `implementation-validation` skill audits the finished work against
  conventions, the spec, side effects, and tech debt, producing `verification.md`.
- A PM-provided PRD enters as `ramble.md`, is validated by triage, and normalized
  (not re-authored) during planning.
- Path convention is `docs/task/<task-name>/` for all task artifacts.
- The four existing skills keep their core responsibilities but are patched to remove
  overlaps and wire in the gates/generated artifacts.

## Current Behaviour

- `triage` produces `triage.md` but nothing forces its `Required Decisions` / `Open Questions`
  to be resolved before planning.
- `task-planning` produces `prd.md` + `implan.md` + `subplan_*.md` but has no behavior for an
  already-authored PRD (the PM case) and no reconciliation artifact.
- `plan-evaluation` returns PASS / PASS WITH CHANGES / BLOCKED but persists **no output file**
  and defines no loop-back action for the non-PASS statuses.
- `task-implementation` step 2 re-evaluates plan quality (overlaps `plan-evaluation`) and
  step 7 self-validates (no independent convention / spec / side-effect / tech-debt audit).
- Task completion is reported in chat only; nothing persists a close-out artifact.
- Skills consistently reference `docs/task/<task-name>/`; real tasks currently sit in
  `tasks/<task-name>/` (legacy, per owner, leave in place).

## Root Cause / Capability Gap

- There is no orchestrator/state machine that decides "what runs next and what statuses
  mean" — each skill is a single stage with no input/output contract beyond its artifact.
- There is no independent post-implementation quality gate; the only post-checks are the
  implementer's own, which is exactly the gap the owner wants closed.
- Human involvement points are implicit; nothing blocks on the owner's two desired
  checkpoints (C1, C2) or the verification review (C3).

## Affected Areas

- `.opencode/skills/triage/SKILL.md` (add gate C1 handoff)
- `.opencode/skills/task-planning/SKILL.md` (PM-PRD fork + reconciliation)
- `.opencode/skills/plan-evaluation/SKILL.md` (persist `eval.md`, decision table)
- `.opencode/skills/task-implementation/SKILL.md` (narrow step 2/7, hand off to validation)
- New `.opencode/skills/implementation-validation/SKILL.md`
- New `.opencode/skills/task-orchestrator/SKILL.md`
- `AGENTS.md` (document the loop and skill names so the main agent knows when to trigger)
- New task folder `docs/task/agent-workflow-loop/` (these artifacts)

## Downstream Effects

- Skills are auto-discovered from `.opencode/skills/<name>/SKILL.md`; new skills become
  available after an opencode restart (config is not hot-reloaded).
- Existing usage of the four skills continues to work; patches only add gate/handoff
  language and artifact persistence, they do not change artifact schemas.
- Plan-evaluation now writes `eval.md`; tasks that were moved through eval in chat before
  are unaffected.
- The orchestrator skill changes what a human brand-new session should invoke when starting
  a task; the workflow section in `AGENTS.md` documents this.

## Risks

- **R1 Scope creep in skill edits.** Risk = bloating the minimalistic skill docs. Mitigation:
  targeted edits, one concern per patch.
- **R2 Gate mechanics are advisory.** Skills cannot hard-block execution; they instruct the
  model to stop and ask. Mitigation: encode "stop and ask, record answer to gate file" as a
  hard instruction in each gate.
- **R3 New skills not surfaced.** A missing/invalid `description` silently hides a skill.
  Mitigation: validate frontmatter (`name` matches folder, description present, third person).

## Required Decisions

- **D1 Task location for this work:** `docs/task/agent-workflow-loop/` (matches the preferred
  convention). Confirmed by owner.
- **D2 Orchestrator as a skill vs. config:** a skill (`.opencode/skills/task-orchestrator/`)
  is preferred over config because the loop is a workflow the model must follow, not a
  startup-time option.
- **D3 Eval status behavior:** BLOCKED → rewind to planning; PASS WITH CHANGES → apply
  required changes then re-eval (or proceed with human approval); PASS → proceed to gate C2.
- **D4 Verification status behavior:** FAIL → patch loop (re-implement) or rewind to planning;
  PASS WITH ISSUES → fix now or log as tech debt then proceed; PASS → gate C3 close.
- **D5 PM-PRD entry:** ramble.md = copy/link of PM PRD; triage validates; planning normalizes
  into prd.md and writes a `PRD Reconciliation` section for C1.

## Recommended Direction

1. Build `task-orchestrator` as a skill that determines task state from artifacts and
   dispatches to stages, printing the loop flow and pausing at C1/C2/C3 with gate files.
2. Build `implementation-validation` as the post-hoc mirror of `plan-evaluation`, outputting
   `verification.md`.
3. Patch the four skills with minimal, targeted edits to codify the contracts above.
4. Document the loop in `AGENTS.md`.
5. Dogfood: run planning, evaluation, and validation for this very task.

## Open Questions

- Q1 Should the orchestrator also create the task folder / ramble template when none exists?
  (Resolved: yes, a `init` stage that scaffolds `ramble.md` from user input or accepts a PM PRD.)
- Q2 Severity → gate mapping for PASS WITH ISSUES in verification. (Resolved: implementer-level
  severity drives fix-now-vs-log; owner reviews at C3.)
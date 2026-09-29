# Implementation Plan — Agent workflow loop, validation skill, skill revisions

## Overview

Build a `task-orchestrator` skill that drives tasks through the existing pipeline with three
human gates (C1/C2/C3), add an independent `implementation-validation` skill producing
`verification.md`, persist `eval.md` from `plan-evaluation`, support PM-supplied PRDs, and
patch three existing skills to remove overlaps and define contracts. Task artifacts live at
`docs/task/<task-name>/`.

## Implementation Strategy

- **Skills-first, config-second**: create the two new skills and patch the existing four via
  targeted edits. No `opencode.json` change (auto-discovery). Document in `AGENTS.md`.
- **Gate contract**: gates are "stop, ask the human, record the answer to
  `<task-dir>/gate_*.md`". The orchestrator only branches on explicit statuses parsed from
  `eval.md` / `verification.md`.
- **Overlap resolution**: `task-implementation` drops plan-quality review (step 2) to
  executability/prereqs only, and its step 7 becomes literal pipeline checks only, handing
  the independent audit to `implementation-validation`.

## Project Structure

```
docs/task/agent-workflow-loop/          ← this task
  ramble.md, triage.md, prd.md, implan.md (this file), eval.md (post-gate)
.opencode/skills/
  task-orchestrator/SKILL.md            ← NEW loop controller
  implementation-validation/SKILL.md    ← NEW post-implementation audit
  triage/SKILL.md                       ← PATCH gate C1 handoff
  task-planning/SKILL.md                ← PATCH PM-PRD fork + reconciliation
  plan-evaluation/SKILL.md              ← PATCH persist eval.md + decision table
  task-implementation/SKILL.md          ← PATCH narrow step2/7, handoff
AGENTS.md                               ← PATCH document loop + skill triggers
```

## Shared Conventions

- Skill frontmatter: `name` (lowercase-hyphen) matches folder, `description` third person,
  front-loaded triggers, optional `compatibility: opencode`.
- Paths: `docs/task/<task-name>/<artifact>.md`.
- Keep edits minimal and consistent with the existing terse, sectioned style.

## Execution Phases

### Phase 1 — Implementation-Validation skill (NEW)

Objectives: independent post-implementation audit that mirrors `plan-evaluation` post-hoc.

Steps:
1. Create `.opencode/skills/implementation-validation/SKILL.md` with sections: Purpose,
   When to Use, When NOT to Use, Inputs (implan.md, prd.md, triage.md, ramble.md, eval.md,
   the final diff/repo state), Preconditions, Workflow (1. Spec compliance trace; 2.
   Convention audit; 3. Side-effect scan; 4. Tech-debt scan; 5. Re-run pipeline checks
   independently; 6. Produce findings), Decision Rules, Outputs (`verification.md` with
   status PASS / PASS WITH ISSUES / FAIL, severity-ranked findings, evidence refs,
   recommendation), Severity, Constraints, Edge Cases, Failure Handling.
2. Include explicit cross-ref that it must NOT trust the implementer's self-check and must
   re-run lint/tests/build itself.

Deliverables: `/Users/.../.opencode/skills/implementation-validation/SKILL.md`

### Phase 2 — Task-Orchestrator skill (NEW)

Objectives: loop controller; state machine over task artifacts; dispatch to stage skills;
pause at C1/C2/C3 with gate files.

Steps:
1. Create `.opencode/skills/task-orchestrator/SKILL.md`. Core content:
   - The canonical loop diagram (ramble → triage → C1 → planning → eval → C2 → implementation
     → validation → C3 → close), including the PM-PRD entry fork.
   - **State detection**: given a task name, list artifacts in `docs/task/<task-name>/` and
     derive stage (missing ramble → init; ramble only → triage; triage exists but
     `gate_requirements.md` absent → C1; triage resolved → planning; implan without
     `eval.md` → plan-evaluation; eval PASS but `gate_implan.md` absent → C2; approved →
     implementation; implementation done but no `verification.md` → validation; verification
     present but `gate_verification.md` absent or not accepted → C3; verified → close).
   - **Dispatch table**: stage → which skill to load/run.
   - **Decision table**: eval BLOCKED → planning; eval PASS WITH CHANGES → apply changes +
     re-eval or proceed with human approval; verification FAIL → patch loop (re-implement) or
     rewind to planning; PASS WITH ISSUES → fix-now or log debt; PASS → C3 close.
   - **Gate mechanics**: for each gate, stop and ask the user with a `question` prompt, then
     write `gate_<name>.md` containing the decision + user answers verbatim.
   - **init stage**: scaffold folder; accept raw intent → write `ramble.md`, or PM PRD →
     copy as `ramble.md` with a `> Source: PM-provided PRD` marker.
2. Frontmatter description: third person, triggers on "start a task", "new task", "kick off",
   "which stage", "task loop", "orchestrate".

Deliverables: `/Users/.../.opencode/skills/task-orchestrator/SKILL.md`

### Phase 3 — Patch triage for gate C1

Steps:
1. Add to Workflow section (after "6. Produce Triage Output"): a step "7. Hand Off to Gate C1"
   — if `Required Decisions` / `Open Questions` exist, stop and present them to the human,
   write answers to `gate_requirements.md`, update the triage sections to record resolutions.
2. Update Outputs section to list the optional `gate_requirements.md`.
3. Add to Constraints: "Do not silently resolve `Required Decisions` on the human's behalf."

### Phase 4 — Patch task-planning for PM-PRD fork + reconciliation

Steps:
1. Add under Inputs/Preconditions: detect PM-provided ramble (marker `> Source: PM-provided PRD`
   or a PRD-shaped doc). Triage reconciliation applies.
2. In Workflow step 2 ("Define Requirements"): add the PM-PRD branch — normalize the provided
   PRD into `prd.md` (fill gaps from triage, mark conflicts, prune solution-bias) rather than
   authoring from scratch; include a `## PRD Reconciliation` section (accepted / modified /
   rejected + why).
3. In Planning Rules: gate C1 must be satisfied (requirements resolved) before generating
   artifacts.

### Phase 5 — Patch plan-evaluation to persist eval.md + decision table

Steps:
1. Add Outputs subsection: write `docs/task/<task-name>/eval.md` containing Overall Status
   (machine-readable `Status: PASS` etc.), Findings, Convention/Requirement Deviations,
   Required Plan Changes, Implementation Handoff.
2. Add "Decision Rules" entry: status loop-back table (BLOCKED → rewind to task-planning;
   PASS WITH CHANGES → apply required changes then re-run evaluation unless the human approves
   proceeding; PASS → hand off to gate C2).
3. Note orchestrator consumes `eval.md` status to dispatch.

### Phase 6 — Patch task-implementation (narrow step 2/7, handoff)

Steps:
1. Rewrite step 2 "Review the plan" to: verify executability and prerequisites only; full
   plan-quality review is `plan-evaluation`'s job (already completed).
2. Rewrite step 7 "Validate" to: implementer runs the literal pipeline checks (acceptance
   criteria, tests, lint, formatting, no obvious regressions); the independent convention /
   spec / side-effect / tech-debt audit is the responsibility of `implementation-validation`,
   which runs next and writes `verification.md`.
3. Add step 9 "Hand off": report to the orchestrator / initiate `implementation-validation`.

### Phase 7 — Document loop in AGENTS.md

Steps:
1. Add a "## Task Workflow (Loop)" section to `/Users/oomadmin/Desktop/projects/chatbot/AGENTS.md`:
   the canonical flow, the three gate names, the two new skills, the `docs/task/<task-name>/`
   convention, and when to trigger `task-orchestrator`.

### Phase 8 — Eval gate + implementation self-check

Steps:
1. Run a plan-evaluation pass for this task and write `docs/task/agent-workflow-loop/eval.md`.
2. Verify all six skill frontmatters and that patches were applied (read resulting files).
3. Report completion; remind to restart opencode (config not hot-reloaded).

## Integration Checkpoints

- **CP1 after Phase 2**: both new skills exist with valid frontmatter; folder names match
  `name` fields.
- **CP2 after Phase 6**: no skill file left in a broken state; each retains its core purpose.
- **CP3 after Phase 7**: `AGENTS.md` renders the loop clearly and references the skills by name.

## Testing Strategy

- Frontmatter validation: `name` == folder, `description` present, third person.
- Read-back each edited skill to confirm targeted patches and no truncation.
- Confirm skill discoonfig: no `opencode.json` change required; note restart in completion.

## Definition of Done

- Both new skills written; four existing skills patched per phases 3-6.
- `AGENTS.md` updated.
- `eval.md` present for this task.
- All six skills' frontmatter valid; read-back confirms edits landed intact.
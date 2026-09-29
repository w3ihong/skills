# Agent Task Workflow — Loop, Validation Skill, and Skill Revisions

The workspace has a 4-skill agent workflow: `ramble → triage → prd → implan`, with an
optional `plan-evaluation` gate before implementation. Review the workflow for gaps,
overlaps, clarity, and optimization opportunities, then **encode the solution as a
loop with minimal human involvement**.

## Owner's requested loop (agreed)

```
Inbox (new task / PM PRD)
  → ramble.md (or PM PRD copy)
  → TRIAGE → triage.md + Required Decisions
  → GATE C1: human clarifies requirements/decisions after triage, before PRD
  → PLANNING → prd.md (+reconciliation if PM PRD) + implan.md + subplan_*
  → PLAN-EVALUATION → eval.md (PASS / PASS WITH CHANGES / BLOCKED)
  → GATE C2: human reviews high-level implan (+ eval report) before implementation
  → IMPLEMENTATION
  → POST-IMPLEMENTATION VALIDATION (NEW) → verification.md (PASS / PASS WITH ISSUES / FAIL)
  → GATE C3: human reviews verification report → accept / rewind
```

## Requirements from the owner

1. **Build a loop around the workflow.** The owner should only be involved at:
   - clarifying requirements after triage + ramble, before the PRD is created (GATE C1), and
   - reviewing the high-level `implan.md` before implementation (GATE C2).
   Everything else should be autonomous. GATE C3 (review verification report) is implied.

2. **Add an after-implementation validation step** that checks:
   - repository conventions,
   - whether the final product follows the specs,
   - no side effects / no tech debt.
   This must be an independent step, not the implementer self-validating.

3. **Support a PM-provided "PRD" as the entry point.** If a PM provides a PRD, it can be
   treated as `ramble.md` (intent source). Triage must still validate it against the repo,
   and planning should normalize it into `prd.md` rather than authoring from scratch.

4. **Path convention: `docs/task/<task-name>/`** is the canonical location for task
   artifacts (the existing task folders under `tasks/` predate this; do not migrate them).

## Constraints

- Preserve the existing minimalistic style of the skill docs.
- Do not break the four existing skills' core responsibilities.
- Keep changes targeted; do not refactor files wholesale.
- The new validation skill is the mirror of `plan-evaluation` but post-hoc.
- A loop orchestrator skill should drive state, but human gates must pause and ask the user.
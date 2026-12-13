---
name: task-orchestrator
description: Drives a task through the core workflow loop from a ramble to implementation. Determines task state from the task folder's artifacts, dispatches to the right stage skill. Use when starting or resuming a task ("start a task", "new task", "orchestrate").
---

# Task Orchestrator

## Purpose

Drive a task through the entire workflow loop, running each stage automatically and pausing
only at the three human gates. The orchestrator is the controller: it figures out where a
task is in the loop from its artifacts, invokes the correct stage skill, and enforces the
gates.

```
docs/task/<task-name>/          ← all task artifacts (ramble, triage,
                                   prd/implan, subplan_*, eval, verification)
```

The loop is:

```
Inbox (user intent or PM-provided PRD)
  → INIT (scaffold task folder + ramble.md)
  → TRIAGE (skill: task-triage)            → triage.md
  → GATE C1 (clarify requirements; record in triage.md)
  → PLANNING (skill: task-planning)         → prd.md (+PRD Reconciliation, complex tasks) + implan.md + subplan_*
                                             (simple tasks: implan.md only)
  → PLAN-EVALUATION (skill: plan-evaluation) → eval.md  (PASS | PASS WITH CHANGES | BLOCKED)
  → GATE C2 (review implan; stamp implan + Gate Log, no gate file)
  → IMPLEMENTATION (skill: task-implementation)
  → IMPLEMENTATION-VALIDATION (skill: implementation-validation) → verification.md (PASS | PASS WITH ISSUES | FAIL)
  → GATE C3 (review verification report; record in verification.md + archive note, no gate file)
  → CLOSE (task accepted; move to .complete)
```

The human is involved at exactly three points:

- **C1**: clarify requirements / resolve `C1 Gate Items` after
  triage, before planning. Recorded in place in `triage.md` (`Lean:` line +
  `## Gate Log` entry).
- **C2**: review the `implan.md` (+ `eval.md` verdict: Status + BLOCKERs + required
  changes only) before implementation. Approval = stamp in `implan.md` footer +
  Gate Log line; rejection = new Gate Log entry, then re-plan.
- **C3**: review the `verification.md` scorecard (Completeness / Correctness /
  Coherence) + CRITICAL findings + evidence before the task is accepted and closed.

Everything else runs autonomously.

## When to Use

Use when:

- Starting a new task ("start a task", "new task", "kick off", "orchestrate").
- Resuming an existing task and needing to know which stage is next.
- Task state is ambiguous and must be derived from artifacts.
- A PM has supplied a PRD to feed into the workflow.

## When NOT to Use

Do not use when:

- The task is trivial and only ramble → implementation is warranted without gates.
- Investigating or planning a single stage in isolation.

## Inputs

- A task name (folder under `docs/task/`).
- The current contents of `docs/task/<task-name>/`.
- The user's input (raw intent or a PM-provided PRD) on init.

## Workflow

## 1. Determine Task State

List the artifacts in `docs/task/<task-name>/` and derive the current stage:

| Artifacts present                                        | State                                  |
| -------------------------------------------------------- | -------------------------------------- |
| no `ramble.md`                                           | INIT (scaffold)                        |
| `ramble.md` only                                         | TRIAGE                                 |
| `triage.md`, C1 items not `[CONFIRMED]`                  | GATE C1 (pending)                      |
| C1 items `[CONFIRMED]` (marker RESOLVED), no `prd.md`/`implan.md` | PLANNING                         |
| `implan.md`, no `eval.md`                                | PLAN-EVALUATION                        |
| `eval.md` PASS, no G2 stamp                             | GATE C2 (pending)                      |
| G2 approved (stamp + Gate Log)                           | IMPLEMENTATION                         |
| implementation reported done, no `verification.md`       | IMPLEMENTATION-VALIDATION              |
| `verification.md`, not accepted                          | GATE C3 (pending)                      |
| G3 accepted (verification footer + archive note)         | CLOSE                                  |

Dispatch according to the table below. If the state is ambiguous (e.g., status values
missing or contradictory), ask the human rather than guessing.

## 2. Dispatch Table

| Stage                   | Action                                                            |
| ----------------------- | ----------------------------------------------------------------- |
| INIT                    | Scaffold `docs/task/<task-name>/`, write `ramble.md` raw (never cleaned) |
| TRIAGE                  | Load and follow the `task-triage` skill                            |
| GATE C1                 | Run the C1 gate (see Gate Mechanics; record in triage.md, no file) |
| PLANNING                | Load and follow the `task-planning` skill                          |
| PLAN-EVALUATION         | Load and follow the `plan-evaluation` skill → writes `eval.md`     |
| GATE C2                 | Run the C2 gate (see Gate Mechanics; stamp implan + Gate Log)      |
| IMPLEMENTATION          | Load and follow the `task-implementation` skill                    |
| IMPLEMENTATION-VALIDATION | Load and follow the `implementation-validation` skill             |
| GATE C3                 | Run the C3 gate (see Gate Mechanics; record in verification.md)    |
| CLOSE                   | Finalize: update docs if needed, move task to completed state      |

## 3. Init

- Create `docs/task/<task-name>/`.
- If the user provided raw intent: write `ramble.md` from their words. Do not clean it up. Do not restructure. Raw inbox stays raw.
- If the user provided a **PM-provided PRD**: paste it as-is into `ramble.md` and add a marker line
  `> Source: PM-provided PRD`. Triage will validate it; planning will normalize it.
- Detect the **lane** at INIT (ask if ambiguous) and record it in `ramble.md` header:

| Lane | When | Path |
|------|------|------|
| A — trivial fast-track | undisputed, <3 files, no migration/arch decision | ramble (raw) → triage (light) → C1 (light) → `implan.md` only → eval runs (no eval gate) → G2 light → implement → self-check → C3 (light) |
| B — standard | default; anything else | full loop (`implan.md` or prd/implan/subplans) + `reuse-recon` inline between PLANNING and PLAN-EVALUATION; frontend work also runs `design-token-recon` before implementation; implementation consults `frontend-ui` for UI tasks |
| C — prod-bug | live/prod defect or data loss | triage (reproduce-first) → C1 → planning → eval → C2 → implement (red→green) → `implementation-validation` prod-bug branch → C3 with recovery preview gate |

Lane choice is revisited at C1 if triage evidence contradicts it.

## 3b. Recon-need test (per task, not per history)

Evaluate at INIT, revisit at C1 from triage evidence. Recon runs when **any** holds:

- the plan touches code not read this session;
- 2+ candidate exemplars exist for a capability (divergence must be recorded);
- the task adds DB tables, endpoints, RLS policies, or views;
- frontend work touches surfaces not read this session.

Otherwise recon is skipped (Lane A path). When needed, dispatch `reuse-recon` inline between PLANNING and
PLAN-EVALUATION (format canonical in `reuse-recon`). When skipped, record one line
in the `ramble.md` header (`Recon: skipped - <reason>`) so the skip is auditable.

## 4. Decision Tables

After `PLAN-EVALUATION` reads `eval.md`:

| eval.md status       | Orchestrator action                                                       |
| -------------------- | ------------------------------------------------------------------------- |
| `BLOCKED`            | Rewind to PLANNING (apply required changes, re-plan) then re-evaluate.     |
| `PASS WITH CHANGES`  | Apply the required plan changes, re-run PLAN-EVALUATION; or proceed if the human approves the deviations at C2. |
| `PASS`               | Proceed to GATE C2.                                                        |

After `IMPLEMENTATION-VALIDATION` reads `verification.md`:

| verification.md status | Orchestrator action                                                |
| ---------------------- | ------------------------------------------------------------------ |
| `FAIL`                 | Patch loop: re-run IMPLEMENTATION on the failing items; or rewind to PLANNING if the plan itself is at fault. |
| `PASS WITH ISSUES`     | Fix the recommended items now (re-implement) or log them as accepted tech debt; then proceed to GATE C3. |
| `PASS`                 | Proceed to GATE C3.                                                  |

When lowest effort suffices and the status is ambiguous, ask the human.

## 5. Gate Mechanics

A gate is a **hard stop to ask the human**, never a guess. There are no
standalone gate files. Each C1 gate item uses 2 lines: line 1 is `Problem:`,
line 2 is `Lean:` (the human's decision replaces line 2 in place:
`Lean: <original> → Decision: <verbatim>`). Item tags: `[UNRESOLVED]` /
`[PROPOSED: <lean>]` → `[CONFIRMED]`; types: `REQUIRED` / `ARCH` /
`UNCERTAINTY`. Every gate event appends one `## Gate Log` bullet in
`triage.md`.

### GATE C1 — Clarify requirements (after triage, before planning)

1. Verify against code first. NEVER ask what the repo can answer.
2. Present a concise summary of `triage.md`: problem, root cause / gap, affected areas,
   downstream effects, risks.
3. Present every `C1 Gate Items` entry as a 2-line item (`Problem:` +
   `Lean:` per item; tight rounds: 2–4 scoped questions, highest risk first).
4. Ask the human to confirm or resolve each (use your platform's
   structured-question feature when available, otherwise a plain list).
5. Record the answers in `triage.md`: flip each entry to `[CONFIRMED]` with
   line 2 `Lean: <original> → Decision: <verbatim>`, flip the
   `<!-- C1: ... -->` marker to RESOLVED when all REQUIRED/ARCH items are
   confirmed, and append a `## Gate Log` entry (verbatim enough to act on).
   Create no other file.
6. Only then proceed to PLANNING. Planning re-reads `triage.md`, so re-plans
   can never wipe G1 history.

### GATE C2 — Review implan (before implementation)

1. Present `implan.md` (short by template cap) plus the `eval.md`
   verdict line only: Status + BLOCKERs + required plan changes. MEDIUM / LOW
   findings are collapsed or linked, not pasted. Subplans are linked, never
   pasted, unless the human asks for one.
2. Ask the human to approve implementation or request changes.
3. If changes requested: append a new `## Gate Log` entry in `triage.md`
   (what to change + why), rewind to PLANNING, apply them, re-run PLAN-EVALUATION, and return
   to C2.
4. If approved: add a pointer stamp in `implan.md` footer (`Approved <date>`)
   plus one `Gate Log` line in `triage.md`, then proceed to IMPLEMENTATION.

### GATE C3 — Review verification report (before close)

1. Present `verification.md` scorecard (Completeness / Correctness / Coherence),
   CRITICAL findings only, plus verification evidence (commands + output).
   WARNING / SUGGESTION findings stay in the file, not the gate.
2. Lane C only: present the recovery preview (idempotent script + `--dry-run`
   counts + reversible boundary) and require explicit human approval before
   anything touches prod. Never auto-run recovery.
3. Ask the human to accept the task, request fixes, or log debt.
3. If fixes requested: rewind to IMPLEMENTATION (or PLANNING if the plan is at fault;
   record the reason as a new `triage.md` Gate Log entry).
4. If accepted: record the decision in the `verification.md` footer, then
   CLOSE the task (move to `.complete` / record as done + archive note).

## Decision Rules

- **Autonomy between gates**: never ask the human for input between C1, C2, and C3 unless the
  task state is genuinely ambiguous.
- **Explicit statuses only**: branch only on machine-readable status lines in `eval.md` and
  `verification.md`. Ambiguous → ask.
- **Minimal loop**: prefer the smallest rewind that resolves an issue (patch → re-implement →
  re-plan, not full restart).
- **Guardrail**: never resolve a human decision yourself. Record the outcome in place
  (`triage.md` item lines + `Gate Log`, `implan.md` footer, or `verification.md`
  footer), then proceed only on the recorded outcome.

## Principles

- Repository evidence over assumption. Distinguish inference from established facts (`file:line`, table/query, observed output).
- Do not treat `ramble.md` intent or proposed solution as verified truth.
- Do not invent conventions, requirements, or behavior. Mark gaps as UNCERTAINTY.
- Do not silently redesign or expand scope. Document deviations as debt.
- Scope discipline: only the task + credible downstream effects. No unrelated audits.

## Outputs

- The task proceeds through its stages; `C1 Gate Items` lines plus the
  `triage.md` Gate Log record G1/G2 human decisions, `verification.md`
  footer + archive note records G3.
- Stage skills produce their own artifacts (`triage.md`, `prd.md` when complex,
  `implan.md`, `subplan_*.md`, `eval.md`, `verification.md`).
- Cross-cutting decisions live in `implan.md`
  `## Decisions` / `## Risks → Mitigations` / `## Migration + Rollback`
  plus the owning subplan (or the implan section when implan-only).
- Lane B writes per-task `Reuse:` lines per `reuse-recon` (canonical format there); `reuse_recon.md` only on divergence /
  correction / new code. Frontend work writes a token-recon report section inside it.
- External findings (provider docs, vendor constraints) persist via the
  `research-log` skill to `docs/task/<task-name>/research/` + `INDEX.md`
  instead of living only in chat.

## Constraints

- Do not perform triage, planning, evaluation, implementation, or validation yourself;
  load and follow the respective stage skill.
- Do not fabricate gate decisions or statuses.
- Do not skip gates. (Lane A skips design — there is none — and the eval gate only; G1/G2-light/G3 stay.)
- Do not write production code as part of orchestration.

## Edge Cases

### PM-Provided PRD

Init copies the PRD as `ramble.md` with the PM-provided marker; TRIAGE validates it against
the repo; PLANNING normalizes it into `prd.md` and records a `PRD Reconciliation`.

### Trivial Task

If triage or the human determines the task is trivial (undisputed, no repo investigation
needed), skip heavy gates: produce `implan.md` directly and validate minimally.

### No Code Change Required

If triage concludes no implementation is needed, close the task with a note instead of
forcing PLANNING/IMPLEMENTATION. Record this in the task folder.

### Mid-Loop Resume

Re-derive state from artifacts on every orchestration invocation; never assume prior state.

### Conflicting Artifacts

If the artifacts contradict each other (e.g., `eval.md` PASS but no G2 stamp recorded
in `triage.md` Gate Log),
stop and ask the human how to proceed.

## Failure Handling

If a stage skill reports inability to complete (blocked triage, BLOCKED eval, broken plan):

1. Identify exactly what is missing and why it blocks a decision. Do not fabricate.
2. Follow the appropriate decision table to rewind or patch.
3. Ask the human when a decision is required to proceed. Record limitation and continue only if safe; otherwise use conservative status (BLOCKED / FAIL, never PASS on missing evidence).

If the task folder is missing or unreadable, identify what is missing and ask for the task
name or correct path before proceeding.
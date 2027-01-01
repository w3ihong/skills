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
Inbox (user intent)
  → INIT (scaffold task folder + ramble.md)
  → TRIAGE (skill: task-triage)            → triage.md
  → GATE C1 (clarify requirements; record in triage.md)
  → PLANNING (skill: task-planning)         → prd.md (complex tasks only) + implan.md + subplan_*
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

## When NOT to Use

Do not use when:

- The task is trivial and only ramble → implementation is warranted without gates.
- Investigating or planning a single stage in isolation.

## Delegation

Stages that are independent, read-heavy, or need a fresh pair of eyes run in a
**fresh agent context**. Gates, single-writer work, and anything that needs the
human stay in the parent thread.

This is capability-based, not harness-specific: when the runtime can hand work
to a fresh agent, delegate; when it cannot, run the stage inline and mark the
result `DEGRADED: single-context` so the run is never silently single-threaded.

| Stage | Mode |
| ----- | ---- |
| PLAN-EVALUATION | Required: fresh isolated agent, never the planning thread |
| IMPLEMENTATION-VALIDATION | Required: fresh isolated agent, blind to all task docs |
| TRIAGE | Fresh agent by default; fan out layer lookups |
| REUSE-RECON | Fresh agent by default; fan out independent repos/layers |
| External research lookups | Fresh lookup agents per question when useful; findings persist via `research-log` |
| PLANNING, IMPLEMENTATION | Parent thread by default (single writer); a controller may delegate to one fresh agent, never fan out |
| Gates C1–C3, INIT, CLOSE, orchestrator decisions | Never delegated |

Delegation contract:

- **Packet only.** Pass the stage's packet: artifact paths, repo convention file
  path, output path, and the stage skill (by ID or file path, whichever the
  runtime supports). No conversation history, no task narrative, no prior stage
  reasoning.
- **Artifact on disk is the return.** The fresh agent writes its artifact
  (`triage.md`, `eval.md`, `verification.md`, `reuse_recon.md` / `Reuse:` lines)
  and returns one line: status + artifact path. The parent reads the artifact,
  not the return prose.
- **Wait and retry.** Wait for the agent to finish; on an empty or incomplete
  return, retry once with the same packet.
- **Bounded fan-out.** Independent units may run as parallel fresh agents, up to
  four at a time; one writer per artifact.
- **Humans stay in the parent.** A fresh agent never asks the human; if it hits a
  blocker it returns it to the parent, which asks the human.

## Inputs

- A task name (folder under `docs/task/`).
- The current contents of `docs/task/<task-name>/`.
- The user's input (raw intent) on init.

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
| TRIAGE                  | Delegate to a fresh `task-triage` agent (see Delegation)           |
| GATE C1                 | Run the C1 gate (see Gate Mechanics; record in triage.md, no file) |
| PLANNING                | Load and follow the `task-planning` skill (parent thread by default; see Delegation) |
| PLAN-EVALUATION         | Delegate to a fresh `plan-evaluation` agent (see Delegation) → writes `eval.md` |
| GATE C2                 | Run the C2 gate (see Gate Mechanics; stamp implan + Gate Log)      |
| IMPLEMENTATION          | Load and follow the `task-implementation` skill (parent thread by default; see Delegation) |
| IMPLEMENTATION-VALIDATION | Delegate to a fresh isolated `implementation-validation` agent (see Delegation) → writes `verification.md` |
| GATE C3                 | Run the C3 gate (see Gate Mechanics; record in verification.md)    |
| CLOSE                   | Finalize: update docs if needed, move task to completed state      |

## 3. Init — scaffold the task and pick a lane

Create `docs/task/<task-name>/` and write `ramble.md` from the user's words verbatim — never clean it up. Raw inbox stays raw.

Pick a lane (ask if ambiguous; revisit at C1 if triage evidence contradicts it):

- **A — trivial fast-track** (<3 files, undisputed, no migration/arch decision): light triage + light gates, `implan.md` only, then implement + self-check.
- **B — standard (default):** full loop with `reuse-recon` inline; frontend adds reuse-recon Phase 2b and `frontend-ui`.
- **C — prod-bug** (live defect/data loss): reproduce-first triage, red→green fix, validation prod branch, C3 recovery preview.

No code change → close with a note. Record lane (+ `Recon: skipped - <reason>`) in the `ramble.md` header. Mid-loop resume: re-derive state from artifacts; conflicts → ask.

## 3b. Recon-need test

Recon runs when any holds: touches unread code; 2+ exemplars diverge; adds tables/endpoints/RLS/views; frontend touches unread surfaces. Else skip with header line. Needed → delegate `reuse-recon` to a fresh agent (see Delegation) between PLANNING and PLAN-EVALUATION; fan out independent repos/layers.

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

Planning coverage rewind: if planning's coverage check finds plan areas
`triage.md` never audited → rewind to TRIAGE (scoped re-pass over the delta,
update `triage.md`), then re-plan.

When lowest effort suffices and the status is ambiguous, ask the human.

## 5. Gate Mechanics

A gate is a **hard stop to ask the human**, never a guess. There are no
standalone gate files. Each C1 gate item uses 2 lines: line 1 is `Problem:`,
line 2 is `Lean:` (the human's decision replaces line 2 in place:
`Lean: <original> → Decision: <verbatim>`). Item tags: `[UNRESOLVED]` /
`[PROPOSED: <lean>]` → `[CONFIRMED]`; types: `REQUIRED` / `ARCH` /
`UNCERTAINTY`. Every gate event appends one `## Gate Log` bullet in
`triage.md`.

**Explain again on "wait, what?"**: if the human says a gate summary didn't
land, stop pushing forward. Explain that point again from the top — a little
context first, plain words, the repo's own vocabulary. No jargon dump.

### GATE C1 — Clarify requirements (after triage, before planning)

1. Verify against code first. NEVER ask what the repo can answer. Delegate
   larger fact lookups to a fresh lookup agent with no prior context.
2. Present a concise summary of `triage.md`: problem, root cause / gap, affected areas,
   downstream effects, risks.
3. Present the **ready** `C1 Gate Items` — those whose prerequisites are already
   settled — as 2-line items (`Problem:` + `Lean:` per item, highest risk
   first, typically 2–4). Word each so "yes" confirms its `Lean`. Items that
   depend on an open item wait for a later round.
4. Ask the human to confirm or resolve each ready item (use your platform's
   structured-question feature when available, otherwise a plain list).
5. Record the answers in `triage.md`: flip each entry to `[CONFIRMED]` with
   line 2 `Lean: <original> → Decision: <verbatim>`, and append a `## Gate Log`
   entry (verbatim enough to act on). After each round, find which items are
   ready now and ask those next. Repeat steps 3–5 until every C1 item is
   confirmed — every branch visited, every fact looked up, nothing silently
   assumed. Then flip the `<!-- C1: ... -->` marker to RESOLVED and proceed.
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
   CRITICAL findings only, the Go-live list, plus verification evidence
   (commands + output). WARNING / SUGGESTION findings stay in the file, not
   the gate.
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
  correction / new code. Frontend token answers live in its Phase 2b section.
- External findings (provider docs, vendor constraints) persist via the
  `research-log` skill to `docs/task/<task-name>/research/` + `INDEX.md`
  instead of living only in chat.
- Delegated stages return their artifact path; when a stage ran inline
  because the runtime has no fresh-agent capability, the parent records
  `DEGRADED: single-context`.

## Constraints

- Do not perform a delegated stage's work in the parent when a fresh agent is
  available; hand it the stage's packet (see Delegation). For parent-run stages,
  load and follow the stage skill.
- Do not paste conversation history or your own reasoning into a stage packet.
- Do not let a fresh agent ask the human; it returns blockers to the parent.
- Do not fabricate gate decisions or statuses.
- Do not skip gates. (Lane A skips design — there is none — and the eval gate only; G1/G2-light/G3 stay.)
- Do not write production code as part of orchestration.


## Failure Handling

If a stage skill reports inability to complete (blocked triage, BLOCKED eval, broken plan):

1. Identify exactly what is missing and why it blocks a decision. Do not fabricate.
2. Follow the appropriate decision table to rewind or patch.
3. Ask the human when a decision is required to proceed. Record limitation and continue only if safe; otherwise use conservative status (BLOCKED / FAIL, never PASS on missing evidence).

If the task folder is missing or unreadable, identify what is missing and ask for the task
name or correct path before proceeding.
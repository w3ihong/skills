---
name: task-orchestrator
description: Drives a task through the main workflow loop: ramble → triage → G1 → propose (proposal + spec deltas + design + tasks) → eval (machine-only) → G2 → implement → validation → G3 → close (sync specs + archive). Derives state from artifacts, dispatches stage skills, pauses for human input only at G1/G2/G3. Use when starting or resuming a task ("start a task", "new task", "orchestrate").
---

# Task Orchestrator

## Purpose

Move a task through the full loop. Derive state from artifacts. Dispatch the right
stage skill. Stop for human input only at G1, G2, G3.

```
openspec/changes/<name>/          ← task folder: native bundle + workflow artifacts
```

The loop:

```
ramble.md (raw intent, never cleaned)
  → TRIAGE (skill: task-triage)            → triage.md
  → G1 spec clarification
  → PROPOSE                                → proposal.md + specs/<cap>/spec.md deltas
                                            + design.md (conditional) + tasks.md
     (reuse-recon runs inline between specs and tasks:
      Reuse: lines in tasks.md; standalone reuse_recon.md only
      on divergence / correction / new code)
  → EVAL machine-only                      → eval.md (full file written,
                                             human sees Status + BLOCKERs only)
  → G2 plan check
  → IMPLEMENT (reads tasks.md + design.md + specs)
  → VALIDATION                             → verification.md
                                             (Completeness / Correctness / Coherence,
                                              CRITICAL only surfaced)
  → G3
  → CLOSE = merge deltas into openspec/specs/<cap>/spec.md
          + archive folder to openspec/changes/archive/YYYY-MM-DD-<name>/
          (CLI `openspec archive` when present, exact manual merge otherwise)
```

Human stops:

- **G1**: clarify spec. Resolve REQUIRED + ARCH items in `triage.md` G1 Gate Items.
- **G2**: check the plan. Approve or request changes before implementation.
- **G3**: accept the work. Review scorecard + CRITICAL findings before close.

Everything else runs on its own.

## When to Use

Use when:

- Starting a new task ("start a task", "new task", "kick off", "orchestrate").
- Resuming a task and needing to know what comes next.
- Task state is unclear and must be derived from artifacts.

## When NOT to Use

Do not use when:

- The stage is known and a stage skill should run directly.
- Doing one stage in isolation (triage only, eval only, etc.).

## Inputs

- Task name (change folder under `openspec/changes/`).
- Current contents of `openspec/changes/<name>/`.
- User intent on init (raw text, pasted PRD, bug report — all go into `ramble.md` as-is).

## Workflow

### 1. Init

- Create `openspec/changes/<kebab-name>/`. The change folder is the task
  folder: native bundle (proposal, tasks, design, specs deltas) plus workflow
  artifacts (ramble, triage, eval, verification) live together.
- Write `.openspec.yaml` so native tooling recognizes the change:
  `schema: spec-driven` plus `goal:` and `created: YYYY-MM-DD`. No OpenSpec
  install needed — this is just a file.
- Write `ramble.md` from the user's words. Do not clean it up. Do not restructure.
  Raw inbox stays raw.
- If input is a PM-provided PRD, paste it as-is and add one marker line:
  `> Source: PM-provided PRD`.
- Pick the lane at INIT (ask if unclear). Record it in the `ramble.md` header.
  Revisit at G1 if triage evidence contradicts it.

| Lane | When | Path |
|------|------|------|
| A — trivial | Undisputed, <3 files, no migration, no arch decision | triage (light) → G1 (light) → proposal + tasks (no design.md) → eval runs but no eval gate → G2 light → implement → validation → G3 |
| B — standard | Default, anything else | Full loop |
| C — prod-bug | Live/prod defect or data loss | Reproduce first. Red → green → red-on-revert. Recovery preview at G3. Never run recovery on prod |

### 2. Derive State From Artifacts

List the folder contents. State comes from what exists, not from memory.

| Artifacts present | State |
|-------------------|-------|
| No `ramble.md` | INIT |
| `ramble.md` only | TRIAGE |
| `triage.md` with `<!-- G1: PENDING -->` | G1 (pending) |
| `triage.md` with `<!-- G1: RESOLVED -->`, no `proposal.md` | PROPOSE |
| `proposal.md` present, `tasks.md` missing or `eval.md` missing | PROPOSE / EVAL |
| `tasks.md` + `eval.md`, implementation not started | G2 (pending) |
| Implementation in progress, no `verification.md` | IMPLEMENT / VALIDATION |
| `verification.md`, not archived | G3 (pending) |
| Archived under `openspec/changes/archive/` | Done |

If artifacts contradict each other, stop and ask the human. Do not guess.

### 3. Dispatch

| Stage | Action |
|-------|--------|
| INIT | Scaffold `openspec/changes/<name>/` + `.openspec.yaml`, write `ramble.md` raw (orchestrator-owned, no skill) |
| TRIAGE | Load and follow `task-triage` → `triage.md` |
| G1 | Run G1 gate below (orchestrator-owned) |
| PROPOSE | Load and follow `task-planning` → `proposal.md` + `specs/<cap>/spec.md` deltas + `design.md` (conditional) + `tasks.md`, with `reuse-recon` inline |
| EVAL | Load and follow `plan-evaluation` → full `eval.md` (machine-only; human sees Status + BLOCKERs) |
| G2 | Run G2 gate below (orchestrator-owned) |
| IMPLEMENT | Load and follow `task-implementation` → implement from `tasks.md` + `design.md` + specs |
| VALIDATION | Load and follow `implementation-validation` → `verification.md` (Completeness / Correctness / Coherence, CRITICAL only surfaced) |
| G3 | Run G3 gate below (orchestrator-owned) |
| CLOSE | Merge deltas to `openspec/specs/<cap>/spec.md` + archive (orchestrator-owned, no skill) |

Dispatch, don't execute. Every stage with a named skill runs through that skill.

### 4. PROPOSE Stage

Order matters:

1. `proposal.md` — Why / What / decisions.
2. `specs/<cap>/spec.md` deltas — spec requirements touched by this task.
3. `design.md` — only when the task needs it (new architecture, cross-cutting
   change, 2+ viable approaches, migration, new capability). Lane A skips it.
   Small undisputed tasks skip it.
4. Reuse-recon inline — between specs and tasks. Each task in `tasks.md` gets a
   `Reuse:` line naming the exemplar it mirrors. Write standalone
   `reuse_recon.md` only on divergence (exemplars disagree), correction (plan
   pointed at the wrong exemplar), or genuinely new code (nothing to mirror).
5. `tasks.md` — ordered steps the implementer follows.

`research-log` stays: any external fetch (provider docs, vendor constraints,
third-party API probes) is persisted to `research/` + `INDEX.md`, not left in chat.

### 5. EVAL (Machine-Only)

- Always write the full `eval.md`.
- The human never reads the full file at the gate. G2 shows the verdict line
  only: Status + BLOCKERs if any. MEDIUM / LOW findings are collapsed or linked,
  not pasted.
- Lane A: eval still runs, but there is no eval gate. Its verdict feeds G2 light.

Eval outcomes:

| eval.md status | Action |
|----------------|--------|
| BLOCKED | Rewind to PROPOSE. Fix. Re-evaluate. |
| PASS WITH CHANGES | Apply required changes, re-run eval. Or take deviations to G2 for human call. |
| PASS | Go to G2. |

### 6. Validation Outcomes

| verification.md status | Action |
|------------------------|--------|
| FAIL | Patch loop: re-run IMPLEMENT on failing items. Rewind to PROPOSE if the plan is at fault. |
| PASS WITH ISSUES | Fix now (re-implement) or log as accepted tech debt. Then G3. |
| PASS | Go to G3. |

Minimal rewind only: patch → re-implement → re-plan. Never restart the loop.

### 7. Gates

A gate is a hard stop. Never guess a human answer. Never fabricate a decision.
Never resolve a human decision yourself — record it where it belongs, verbatim.

#### Asking rules (canonical — all gates, and triage shaping)

Shape `G1 Gate Items` and every gate round by these. Do not restate them
elsewhere; point here.

- Verify against code first. Never ask the human what the repo, docs, or
  provider pages can answer. A verifiable fact is never asked.
- An unverified value/name/threshold is an open question, not an assumption.
  Never hallucinate it, never fill it in yourself.
- No obvious or inferable questions. If the answer follows directly from the
  ramble, the repo, or a prior answer, do not ask.
- Rounds of 2–4 tightly-scoped questions, highest risk first. No one-at-a-time
  dribble, no 20-question walls. No fixed max round count — keep going until
  the gate is resolvable. Resolve dependencies in order (A before dependent B).

No standalone gate files. There is no `gate_requirements.md`,
`gate_implan.md`, or `gate_verification.md`. Decisions live where they belong:

- G1 answers → edited in place in `triage.md` `G1 Gate Items` line 2
  (`Lean: <original> → Decision: <verbatim human answer>`), status flipped to
  `[CONFIRMED]`, `<!-- G1: ... -->` marker flipped to RESOLVED. Never copied
  into `proposal.md`.
- Still-open items → referenced from `proposal.md` `## Open Questions` as
  `triage.md D-numbers` (e.g. `D2 still open: ...`), not duplicated.
- G2 / G3 outcomes → recorded in `proposal.md` / `verification.md` or the
  archive note, not in separate files.

#### G1 — Spec Clarification (after triage, before propose)

1. Apply the Asking rules above — no exceptions.
2. Only two categories go to the human: REQUIRED (blocks a sound proposal)
   and ARCH (needs an explicit choice). UNCERTAINTY goes to the human only if
   it blocks planning; otherwise note the accepted gap. Implementation detail
   never goes to the human here.
3. Present the `triage.md` `G1 Gate Items` list (Problem + Lean per item).
   Record each answer in place on line 2, preserving history
   (`Lean: <original> → Decision: <verbatim>`), flip the item to
   `[CONFIRMED]`, and flip `<!-- G1: PENDING -->` to `<!-- G1: RESOLVED -->`
   when all REQUIRED/ARCH items are confirmed. Still-open items stay
   `[UNRESOLVED]` / `[PROPOSED]` in `triage.md` and are referenced by D-number
   from `proposal.md`, never duplicated.
4. Then proceed to PROPOSE.

#### G2 — Plan Check (after eval, before implement)

All plan files are still written (proposal, spec deltas, design if needed,
tasks, eval). Only what the human sees changes: a single brief, not the files.

Show, in this order:

- Proposal Why / What — a few lines, not pages.
- Task titles only from `tasks.md` (no full steps, no Reuse lines).
- Eval verdict — Status + BLOCKERs if any.

Specs and `design.md` are appendices: collapsed/linked by default, surfaced
only when eval reports BLOCKED / PASS WITH CHANGES, when `reuse-recon`
flagged divergence / correction / new code, or when the human asks to drill
in. Same for MEDIUM / LOW eval findings — linked, not pasted.

Ask: approve or request changes. Changes → rewind to PROPOSE, fix, re-eval,
return to G2. Approval → IMPLEMENT.

Lane A: G2 light (short confirm, eval verdict one line).
Lane C: normal G2 plus confirm the reproduce script and red state exist before
implementation starts.

#### G3 — Accept (after validation, before close)

Show:

- Scorecard: Completeness / Correctness / Coherence.
- CRITICAL findings only.
- Verification evidence: commands run and their output.

Ask: accept, request fixes, or log debt. Fixes → rewind to IMPLEMENT (or PROPOSE
if the plan is at fault). Accepted → CLOSE.

Lane C only: show the recovery preview (idempotent script + `--dry-run` counts +
reversible boundary). Require explicit human approval. Never auto-run recovery.
Never run recovery on prod.

### 8. CLOSE

1. If the `openspec` CLI is installed, run `openspec archive <name> -y`
   (G3 acceptance covers the confirmation). Otherwise merge manually with
   identical semantics: ADDED requirements append to
   `openspec/specs/<cap>/spec.md`; MODIFIED replace the matching requirement
   block by name; REMOVED delete it (Reason/Migration stay in the archived
   delta); RENAMED apply the FROM:/TO: rename. A new capability gets a new
   spec file. A change with `skip_specs: true` archives without touching specs.
2. The whole change folder moves to
   `openspec/changes/archive/YYYY-MM-DD-<name>/`. Nothing is deleted; the
   archived delta is the history.
3. Record the outcome (accepted / debt logged / follow-ups) in the archive note.
4. First archive under these skills is the D4 verification: confirm the CLI
   tolerated the workflow artifacts (`ramble.md`, `triage.md`, `eval.md`,
   `verification.md`). If it objects, split workflow files out of the change
   folder and record the correction in PROJECT-ADAPTER.md.

## Decision Rules

- Autonomy between gates: do not ask the human unless state is ambiguous or a
  gate requires it.
- Explicit statuses only: branch on machine-readable status lines in `eval.md`
  and `verification.md`. Ambiguous → ask.
- Minimal rewind: patch → re-implement → re-plan.
- Guardrail: never resolve a human decision yourself. Record it in `triage.md`
  `G1 Gate Items` line 2 verbatim, then proceed.

## Outputs

- `ramble.md` (raw, never cleaned), `triage.md` (with `G1 Gate Items`, decisions
  recorded in place), `proposal.md` (with `## Decisions` referencing triage D-numbers +
  `## Open Questions`), `specs/<cap>/spec.md` deltas,
  `design.md` (conditional), `tasks.md` (with `Reuse:` lines),
  `reuse_recon.md` (only on divergence / correction / new code),
  `eval.md` (full, machine-only), `verification.md`
  (Completeness / Correctness / Coherence), `research/` + `INDEX.md`.
- No `gate_requirements.md` / `gate_implan.md` / `gate_verification.md`.
- Durable specs: `openspec/specs/<cap>/spec.md`. Archive:
  `openspec/changes/archive/YYYY-MM-DD-<name>/`.

## Constraints

- Dispatch, don't execute: never perform a stage with a named skill yourself;
  load and follow that skill. Gate and CLOSE steps are orchestrator-owned.
- Do not fabricate decisions or statuses.
- Do not skip gates. (Lane A skips design + eval gate only; G1/G2-light/G3 stay.)
- Do not write production code as part of orchestration.
- Do not clean up `ramble.md`.

## Edge Cases

- No code change needed: triage says so → close with a note, archive. Do not
  force PROPOSE / IMPLEMENT.
- Mid-loop resume: re-derive state from artifacts every run. Never assume.
- Legacy layout: in-flight tasks under `docs/task/` stay there; finish them under the old layout. New tasks always start under `openspec/changes/`.
- Conflicting artifacts: stop, ask the human.
- Trivial task: Lane A path. Skip `design.md`, skip eval gate, G2 light.
- Prod bug with no repro: Lane C stays blocked until a reproduce script shows
  red. No repro → no implement.

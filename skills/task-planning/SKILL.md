---
name: task-planning
description: Converts a triaged task into native OpenSpec planning artifacts required for implementation
---

# Purpose

Turn triaged intent into native OpenSpec planning artifacts. No code. No eval.

Draft in this order: proposal → specs → design (only if needed) → reuse-recon binding → tasks. Stop after artifacts.

---

# When to Use

Use after `task-triage` when implementation is needed:

- New features
- Bug fixes
- Refactors
- Infrastructure work
- Database changes
- API changes
- UI work

Run before implementation.

---

# When NOT to Use

Do not use when:

- Triage is missing or incomplete.
- Triage has unresolved questions/decisions
- No implementation is required.
- The task is trivial enough to implement directly.

---

# Inputs

Required:

```
openspec/changes/<name>/ramble.md
openspec/changes/<name>/triage.md
```

The change folder is the task folder: native bundle (proposal, tasks,
design, specs deltas) plus workflow artifacts (ramble, triage, eval,
verification) live together under `openspec/changes/<name>/`.

Plus resolved G1 answers already recorded in place in `triage.md` `G1 Gate Items`
line 2 (`Lean: <original> → Decision: <verbatim>`). Reference them by D-number
in proposal.md `## Decisions`. Do not copy unanswered items, do not restate
unanswered decisions.

`triage.md` is ground truth, including its in-place G1 decisions. G1 answers are
final unless they contradict triage findings — then flag it in proposal.md
`## Decisions` (e.g. `D2 conflicts with Findings: ...`), do not silently
override triage.

Do not redo investigation from triage unless a fact needed for specs or tasks is genuinely missing.

---

# PM-Provided PRD Fork

If `ramble.md` carries `> Source: PM-provided PRD` (or equivalent PRD-shaped input), treat it as raw intent:

1. Validate via triage. Do not accept blindly.
2. Normalize into proposal.md + specs — do not author from scratch, do not keep a separate prd.md.
3. Append a `## PRD Reconciliation` table to proposal.md:

```markdown
## PRD Reconciliation

| Item | Adopted As | Why |
|------|------------|-----|
| ...  | accepted / modified / rejected | reason grounded in triage |
```

---

# Preconditions

1. Confirm task dir exists.
2. Read `ramble.md`.
3. Read `triage.md`.
4. Confirm G1 resolved: `triage.md` carries `<!-- G1: RESOLVED -->` (or no
   REQUIRED/ARCH items remain unconfirmed).

---

# Workflow

## 1. Draft proposal.md

One file: `openspec/changes/<name>/proposal.md`.

```markdown
# Proposal — <task-name>

## Why

1–2 sentences. Problem + value. Nothing else.

## What Changes

- Bullets, one change each.
- Mark breaking changes: `- **BREAKING:** ...`

## Capabilities

The contract between proposal and specs: every capability listed here needs
a matching delta at `specs/<capability-path>/spec.md`, and every delta needs
a listed capability. Research first: `openspec list --specs` for the
inventory (or read `openspec/specs/` directly when the CLI is absent), then
read any related spec in full before deciding what is covered.

### New Capabilities

- `<capability-path>`: <brief description of what this capability covers>
- Name a durable system behavior (e.g. `user-auth`), not the work in this
  change (e.g. `add-login-endpoint`). Kebab-case; follow the project's
  existing spec organization.

### Modified Capabilities

- `<existing-capability-path>`: <what requirement is changing>
- Only when REQUIREMENTS change (not implementation). Use the exact existing
  path under `openspec/specs/`. Leave empty if none.

## Impact

Affected services, APIs, data model, UI, deps. Short bullets.

## Decisions

References to `triage.md` G1 Gate Items, one bullet each. No paraphrase, no
duplication of the verbatim text — point at the canonical record:

- `D1 [CONFIRMED]: see triage.md D1`
- `D2 [CONFIRMED]: see triage.md D2`

If a G1 answer conflicts with triage findings, flag it here
(`D2 conflicts with Findings: ...`). Still-open items do NOT go here.

## Open Questions

Still-open items only, referenced by D-number (e.g. `D3 still open
([PROPOSED: ...]): blocks X`). Drop anything G1 resolved. If none, write `None`.
```

Keep it short. No implementation steps here.

## 2. Draft specs/<capability-path>/spec.md deltas

One spec file per capability from proposal.md: `openspec/changes/<name>/specs/<capability-path>/spec.md`.

Each spec holds deltas only. Title it `# Spec Delta`. For a new capability,
open with a `## Purpose` section (1–2 sentences, 50+ characters); delete it
for an existing capability. Group requirements under op headers (each `##`):

- `## ADDED Requirements` — new capabilities
- `## MODIFIED Requirements` — changed behavior; MUST include the full updated content
- `## REMOVED Requirements` — deprecated features; MUST include **Reason** and **Migration**
- `## RENAMED Requirements` — name changes only, `FROM:`/`TO:` format

Rules:

- Each requirement: `### Requirement: <name>` followed by its text (SHALL or MUST, never should/may).
- Each requirement has at least one scenario:

```markdown
#### Scenario: <name>

- **WHEN** <condition>
- **THEN** <expected outcome>
```

`####` is exactly 4 hashes. `openspec validate` rejects ADDED requirements without a scenario.
- ADDED description <= 500 chars (warning; `--strict` fails it). One behavior per requirement; move examples into scenarios, split the rest into separate `### Requirement:` blocks.
- MODIFIED: keep the existing requirement block whole — never split, trim, or rewrite it to meet the length; paste the full updated block.
- REMOVED: **Reason** + **Migration** (what replaces it, or `None`).
- RENAMED: name change only, `FROM:`/`TO:` format.
- A change with no spec-level behavior at all writes no delta and sets `skip_specs: true` in `.openspec.yaml` instead (`validate` rejects a zero-delta change without it).

Example:

```markdown
# Spec Delta

## Purpose

Login attempt throttling for user accounts.

## ADDED Requirements

### Requirement: Login throttling

The system SHALL lock an account for 5 minutes after 5 failed logins.

#### Scenario: Locked out after 5 failures

- **WHEN** 5 failed logins occur within 10 minutes
- **THEN** the 6th attempt is rejected with a lockout error
```

No code. No file lists. Behavior only.

## 3. Draft design.md — CONDITIONAL ONLY

Create `openspec/changes/<name>/design.md` only if at least one is true:

- Cross-cutting or multi-service change.
- New dependency.
- Data-model or RLS change.
- Security, perf, or migration complexity.
- Genuine ambiguity between approaches.

Else skip design.md and draft tasks anyway.

If created, use this shape:

```markdown
# Design — <task-name>

## Context

## Goals / Non-Goals

## Decisions

<X> over <Y> — reason in one line. Repeat per decision.

## Risks → Mitigations

- Risk → mitigation. One line each.

## Migration + Rollback

Steps to migrate, steps to revert. `None` if not applicable.

## Open Questions

Deferrable-only. Anything blocking tasks must be resolved first, not listed here.
```

## 4. Run reuse-recon binding

After proposal + specs (+ design if created), bind every capability to existing code by structural signature, not keyword grep. Follow `.opencode/skills/reuse-recon/SKILL.md`.

Per task this produces one line:

```
Reuse: mirror path:line (shape, conf high|med|low). Rules: ...
```

Append `NEW CODE` when no exemplar exists, or `PLAN CORRECTION` when ground truth contradicts the plan. These flags go into tasks.md, not into specs.

## 5. Draft tasks.md

One file: `openspec/changes/<name>/tasks.md`.

- Group with `##` numbered groups (`## 1 Backend`, `## 2 Frontend`, ...).
- Order groups and tasks by dependency. Backend contract before logic before UI.
- Each task is one line: `- [ ] X.Y <description> + verify: <test / command / observable>`
- Keep tasks small. One checkable outcome each.
- Each task states its verify: exact test, command, or observable behavior.
- The group that makes a change owns its tests + docs. No final test-only group.
- Per-task Reuse line from step 4 under each task:

```
Reuse: mirror path:line (shape, conf high|med|low). Rules: ...
```

Add `NEW CODE` or `PLAN CORRECTION: ...` flags where they apply.

Before finalizing, run a **hidden-task pass** over every obvious change. Probe: signature change → every call site; new enum/status → every match/if/parser/serializer branch; new wire format → producer AND parser (+ LLM examples / prompt params); new DB field → migration + response model + FE type/hook/render branch; new flag → both branches; new endpoint behaviour → auth/errors/audit; hardcoded value now varying → parametrize with old default; rename → honesty of name; tests/fixtures/seed; docs/ledger/stubs. Tag every task `[obvious]` or `[hidden]`; zero `[hidden]` tasks means the checklist was not run.

Example:

```markdown
# Tasks — <task-name>

## 1 Backend [depends on: none]

- [ ] 1.1 Add login throttle to auth service [obvious] + verify: `pytest tests/test_throttle.py`
  Reuse: mirror `src/auth/throttle.py:40` (rate-limit helper, conf high). Rules: reuse existing error shape.
- [ ] 1.2 Audit log for lockouts [hidden] + verify: lockout row appears in audit table
  Reuse: mirror `src/audit/log.py:12` (audit writer, conf med). Rules: write via audit helper, no direct insert.
```

## 6. Stop

Stop after proposal.md + specs + design.md (if needed) + tasks.md exist. Do not evaluate. Do not implement. `plan-evaluation` owns the gate that follows.

---

# Planning Rules

- Reference G1 answers from `triage.md` by D-number in proposal.md Decisions; never duplicate the verbatim text.
- Every significant triage finding that needs work appears in specs or tasks.
- Do not contradict triage without documenting why.
- Do not invent requirements or scope.
- Prefer deep modules (much functionality, small stable testable interface). Test through public interfaces, not internals.

---

# Constraints

- Do not write production code.
- Do not redo triage investigation unless a needed fact is missing.
- Do not evaluate the plan; that is `plan-evaluation`.
- Do not silently redesign architecture.
- Do not leave implementation-critical decisions unresolved.

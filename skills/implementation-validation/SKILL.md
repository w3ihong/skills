---
name: implementation-validation
description: Validates completed implementation work after task-implementation. Verifies the final product follows the plan and specs (prd.md/implan.md), complies with repository conventions, and introduces no side effects or tech debt. Writes verification.md. Use after implementation and before a task is closed or reviewed.
---

# Implementation Validation

## Purpose

Independently validate completed implementation work before a task is accepted,
closed, or handed to a human reviewer at the end of the task loop.

The skill is an independent quality gate that runs **after implementation**:

**Implementation → Implementation Validation → Gate C3 (human review) → Close**

It audits what was actually produced against:

- the plan and specs (`implan.md`, `prd.md`, `triage.md`, `ramble.md`)
- repository conventions
- the absence of side effects and regressions
- the absence of avoidable technical debt

It validates the implemented work; it does not implement, plan, or evaluate plans.

This skill is the post-hoc mirror of `plan-evaluation`. Where `plan-evaluation` checks a
plan before execution, this skill checks the executed result.

## When to Use

Use when:

- Implementation of a task has been completed (all `implan.md` phases executed).
- A task is about to be closed, marked done, or handed to a human for the C3 review.
- The work involves meaningful features, refactors, migrations, or cross-cutting changes.

Use even when the implementer reported success — do not trust the self-check.

## When NOT to Use

Do not use when:

- No implementation has happened.
- No `implan.md` / `prd.md` exists to validate against.
- The task failed during implementation and is being rewound to planning (validate the
  plan change instead).
- The task is trivial and the implementer already verified it against the acceptance
  criteria with no meaningful risk.

## Inputs

### Required

- `docs/task/<task-name>/implan.md` — the implementation specification
- `docs/task/<task-name>/prd.md` (when present) or the requirements embedded in `implan.md`
- `docs/task/<task-name>/triage.md` and `ramble.md` for context and intent
- `docs/task/<task-name>/eval.md` for the plan-evaluation status and known deviations
- The current state of the repository: the actual diff/files changed by implementation

### Repository Context

- The repo's convention docs (see `PROJECT-ADAPTER.md`: convention file,
  style guide, architecture notes)
- Coding conventions and design tokens named in the project adapter
- Existing implementations and patterns for reuse comparison
- Lint/test/build/typecheck setup named in the project adapter

Prefer repository evidence over assumptions.

## Preconditions

1. Confirm implementation happened and the task state reflects "implemented".
2. Identify the repo(s) affected and the final diff introduced by the task.
3. Discover applicable instructions and documentation.
4. Understand the intended outcome from `prd.md`/`implan.md`.

Distinguish explicit requirements and acceptance criteria from inferred conventions.

## Workflow

### 1. Validate Spec Compliance

Trace every requirement to concrete evidence:

- Each functional requirement in `prd.md` → implemented behavior or code reference (`file:line`).
- Each non-functional requirement → where it is satisfied.
- Each `Acceptance Criteria` / `Definition of Done` item from `implan.md` / `subplan_*.md`
  → passing test, verified behavior, or explicit note.
- Each execution phase and subplan → its requested `Files to Create` / `Files to Modify`.

Flag:

- missing or unimplemented requirements
- requirements implemented differently from the spec without justification
- implemented behavior that is not required by the spec (scope creep)

### 2. Validate Repository Conventions

Audit the produced code against repo conventions (concrete rules come from
the project adapter — discover them there first, never assume):

- Naming (file / class / function / constant conventions per repo)
- Layer separation (e.g. API → service → data-access; do not mix) and the
  repo's data-access rule (e.g. CRUD-only, repository pattern, direct ORM)
- Response envelope / error shape for API responses
- Import grouping and ordering
- Design tokens: no hardcoded colors, sizes, or arbitrary values where
  tokens exist
- Component patterns (client/server markers, memoization, prop-type
  conventions) and reuse of existing components
- Data-client usage (server/client/admin rules per repo, auth-token handling)
- Error handling, logging, and type annotations

Use the repo's authoritative convention sources first (convention file,
style guide — see `PROJECT-ADAPTER.md`).

Code-smell heuristics (flag with `file:line` + before/after sketch):
over-abstraction (single-implementation abstraction → plain function), deep
inheritance (>2 levels → composition/injection), large functions (>50 lines /
>3 nesting / ≥5 params → extract verb-phrase helpers + thin orchestrator),
tight coupling (in-method instantiation, deep chains, circular imports →
constructor injection at composition root + fakes for tests), missing
`__all__` / leaky exports, Manager/God functions, hidden dependencies.
Allow pragmatic exceptions; prefer 3 high-impact findings over nit walls.

Do not flag a difference merely because it differs. Flag it when it violates an explicit
rule, creates unnecessary inconsistency, or bypasses an established abstraction without
justification.

### 3. Scan for Side Effects

Look for unintended effects of the change:

- edits outside the planned `Files to Create` / `Files to Modify`
- changed existing behavior that the plan did not require
- unexpected DDL, migrations, or schema changes beyond the plan
- new dependencies, env vars, or config that the plan did not mention
- breaking changes to APIs, contracts, or data used by other parts of the system
- background/async paths, external integrations, or auth boundaries affected
- ordering issues (e.g., deletes/updates that can violate foreign keys or
  retention chains)

Focus on credible side effects, not hypothetical possibilities. For each, state why it is
relevant.

### 4. Scan for Technical Debt

Look for avoidable tech debt introduced by the implementation:

- scope creep or speculative generality
- new `TODO`/`FIXME`/`XXX` markers or commented-out code
- dead code (unused functions, components, files, routes)
- duplication that should reuse an existing component/function/utility/type
- bypassing established abstractions or patterns
- hard-coded values where config/tokens exist
- undocumented deviations from the plan or conventions

A meaningful deviation is acceptable when intentional and documented. If not documented,
it becomes tech debt that must be logged.

### 4b. Production-bug branch (when Lane C / prod defect)

- Name the silent path: `except: return None/[]/pass`, log-without-trace,
  falsy-means-failed, wrong health check, silent flag bypass, retry hiding
  failure, unshipped client errors, succeeding deploy with failed start.
  The swallowing line is often more important than the trigger.
- Size blast radius from the source of truth (DB/rows, not logs); separate
  broken vs dormant; confirm internal vs customer with the human; onset =
  first row stopped, not detection time.
- Recovery rules: fix is smallest backwards-compatible diff; recovery script
  must be idempotent (upsert / `WHERE NOT EXISTS` / conditional writes —
  e.g. Postgres `ON CONFLICT DO NOTHING`; `--dry-run` + preview counts,
  checkpoints, reversible boundary). Draft it,
  never run it on prod — escalate to the human. Doing nothing can be valid;
  log the decision.
- Maker != checker: you did not write the fix; re-verify red→green→red-on-revert
  yourself.

### 5. Re-run Pipeline Checks Independently

Do not trust the implementer's report. Re-run the relevant verification for the repo,
using the exact commands named in the project adapter (never invent them):

- Backend: test suite (targeted or full) + linter on changed files
- Frontend: lint + typecheck + build (changed files or full)
- Manual/UI features: verify the acceptance criteria by inspection of the actual behavior

Record the results as evidence.

### 6. Produce Findings

For each meaningful finding, provide:

- Severity
- Category (spec / convention / side effect / tech debt / verification)
- Relevant spec or plan item
- Problem
- Why it matters
- Evidence reference (`file:line`, failing command output)
- Recommended remediation

Recommendations must be actionable:

> Remove the unused `refactored_page.tsx` dead route or mark it intentionally retained.

over:

> Clean up the frontend.

### 7. Determine Status

Return exactly one:

**PASS**
No meaningful unresolved issues. Spec met, conventions followed, no material side effects,
no avoidable tech debt.

**PASS WITH ISSUES**
The implementation meets the spec, but verification found issues that should be fixed now
or explicitly accepted/logged as tech debt.

**FAIL**
The implementation does not meet the spec, breaks existing behavior, violates conventions
materially, or introduces significant side effects or tech debt.

Minor or cosmetic issues must not automatically cause a FAIL.

## Decision Rules

### Spec Overrides Convention

When an explicit requirement conflicts with a convention, the requirement wins, but the
deviation must be documented.

### Independent, Not Trusting

Re-run checks yourself. A passing self-check by the implementer is not evidence.

### Evidence Over Assertion

Every finding needs concrete evidence (`file:line`, command output, test result).

### Scope Discipline

Only validate the task's change and its credible impacts. Do not audit unrelated code.

### Technical Debt Must Be Explicit

Undocumented deviations are debt. Either remediate or log them in `verification.md`.

### Do Not Silently Redesign

If a better implementation exists, present it as a recommendation, not a rewrite.

## Outputs

Write:

```
docs/task/<task-name>/verification.md
```

Begin with exactly:

```markdown
Status: PASS
```

(one of `PASS` / `PASS WITH ISSUES` / `FAIL`). Then:

- **Scorecard:** Completeness / Correctness / Coherence, one line each (met / gaps).
- **Findings:** each with severity (**CRITICAL** / **WARNING** / **SUGGESTION**),
  category (spec / convention / side effect / debt / verification), spec item,
  problem, why it matters, evidence (`file:line`, command output), remediation.
- **Side effects** and **tech debt** sections (or "none").
- **Verification evidence:** commands run + results.
- **Recommendation:** fix now / accept as debt / rewind to planning / proceed to G3.

Human at G3 sees the scorecard plus CRITICAL findings only. The rest stays in the file.

Containing (legacy shape, kept for reference — the list above is authoritative):

### Overall Status

A machine-readable line: `Status: PASS` / `Status: PASS WITH ISSUES` / `Status: FAIL`

### Findings

A prioritized list of actionable issues with severity and evidence.

### Convention / Spec Deviations

For noteworthy deviations:

- Existing rule or requirement
- Actual implementation
- Reason (if documented)
- Impact
- Tech-debt status (remediated / logged / accepted)

### Side Effects Detected

Concrete unintended changes with evidence and whether they are harmful.

### Verification Evidence

The commands run and their results (tests / lint / typecheck / build).

### Recommendation

- Fix now (list items) / accept and log as tech debt / rewind to planning / proceed to Gate C3.

### Implementation Handoff

Explicitly state whether the work is suitable to proceed to Gate C3 (human review) or
whether remediation is required first.

## Severity

Finding-level tags (task-level `Status:` stays `PASS / PASS WITH ISSUES / FAIL`
so the orchestrator decision tables do not change):

**CRITICAL** — Spec not met, breaks existing functionality, or introduces a data/security issue.
**WARNING** — Strongly recommended before close; may block acceptance.
**SUGGESTION** — Meaningful issue or tech debt, minor consistency point, or tradeoff note.

## Constraints

- Do not implement, fix, or refactor code.
- Do not modify specs or plans unless explicitly instructed.
- Do not invent repository conventions.
- Do not trust the implementer's self-reports; re-verify.
- Do not audit unrelated parts of the repository.
- Do not require blind adherence to existing patterns without impact analysis.
- Do not turn the audit into a full architecture review.
- Do not leave known blockers unresolved or unreported.

## Edge Cases

### No Diff Evidence Available

Note that diff/repo state could not be inspected; base findings on the current repo state
and mark uncertainty.

### Documentation Conflicts With Code

Identify the conflict and flag it when it materially affects specification compliance.

### Implementer Skipped Plan Steps

Flag missing phases; treat skipped `Acceptance Criteria` as WARNING or CRITICAL depending on impact.

### Large Task

Prioritize by spec compliance and side effects first; conventions second; optional debt last.

### Intentional Technical Debt

Allow reasonable compromises when documented. Require the debt and its future consequence
to be logged in `verification.md`.

### Plan Could Not Be Fully Completed

Validate what was completed against the reduced scope and clearly record the remaining work.
Do not force a PASS.

## Failure Handling

If key inputs are missing (no `implan.md`, no repo access):

1. Identify exactly what is missing.
2. Explain why it affects validation.
3. Do not guess or fabricate evidence.
4. Produce `verification.md` with the limitation noted and a conservative status
   (FAIL or PASS WITH ISSUES, not PASS).

If the final diff cannot be established reliably, note it and validate against the current
repo state as best as possible, marking uncertainty explicitly.
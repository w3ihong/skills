---
name: implementation-validation
description: Independently validates completed implementation work against specs and repo conventions. Writes verification.md. Use after task-implementation, before close.
---

# Implementation Validation

## Purpose

Independently audit what was actually built, after implementation and before the task closes.

Gate position: **Implementation → Implementation Validation → Gate G3 (human review) → Close**.

Audit the real diff against the specs. Do not trust the implementer's self-check. Do not write or fix code.

## Inputs

- `openspec/changes/<name>/specs/<cap>/spec.md` — acceptance criteria (source of truth)
- `openspec/changes/<name>/tasks.md` — what was supposed to be done, checkbox state
- `openspec/changes/<name>/design.md` — intended look/behaviour (if present)
- `openspec/changes/<name>/triage.md` — problem, root cause, scope
- `openspec/changes/<name>/eval.md` — plan-evaluation status and known deviations
- The actual diff / changed files

## Workflow

1. **Spec compliance.** Trace each requirement in `specs/*/spec.md` to concrete evidence (`file:line`, passing test, verified behaviour). Trace each `tasks.md` item to its change. Flag missing work, behaviour that differs from spec without justification, and scope creep.
2. **Conventions.** Check the diff against `PROJECT-ADAPTER.md` (naming, layering, data-access rule, response envelope, imports, tokens, component patterns, client usage, errors/logging/types). Cite `file:line` plus a short before/after sketch. Prefer 3 high-impact findings over nit walls. Different is only a finding when it breaks a rule or adds real risk.
3. **Side effects.** Look for edits outside planned files, changed behaviour the plan did not ask for, unexpected DDL/migrations, new deps/env/config, broken contracts, auth or async paths affected, ordering hazards (FK/retention). Report only credible effects, with why each matters.
4. **Tech debt.** Flag scope creep, new `TODO`/`FIXME`, dead code, duplication, bypassed abstractions, hard-coded values where tokens/config exist, undocumented deviations. Intentional debt is fine if logged.
5. **Re-run checks yourself.** Use the exact commands in `PROJECT-ADAPTER.md` (never invent them): backend tests + lint on changed files; frontend lint + typecheck + build; manual/UI features by inspecting actual behaviour. Record commands and results.
6. **Lane-C prod-bug branch** (only for production defects): name the silent path (`except: return None/[]/pass`, log-without-trace, falsy-means-failed, wrong health check, silent flag bypass, retry hiding failure, unshipped client errors, green deploy with failed start). Size blast radius from the DB (rows affected, broken vs dormant, internal vs customer with human confirm; onset = first row stopped). Draft an idempotent recovery (upsert / `WHERE NOT EXISTS` / `ON CONFLICT DO NOTHING`, `--dry-run` + preview counts, checkpoints, reversible boundary) but never run it on prod — escalate. Maker≠checker: re-verify red→green→red-on-revert yourself.
7. **Status.** Exactly one: `PASS` (spec met, no material side effects or debt), `PASS WITH ISSUES` (spec met but fix-now items or logged debt remain), `FAIL` (spec not met, behaviour broken, material violation, or serious side effect/debt). Cosmetic issues never fail.

## Report shape (verification.md)

Write `openspec/changes/<name>/verification.md`:

```markdown
Status: PASS
```

(one of `PASS`, `PASS WITH ISSUES`, `FAIL`). Then:

- **Scorecard:** Completeness / Correctness / Coherence, one line each (met / gaps).
- **Findings:** each with severity (**CRITICAL** / **WARNING** / **SUGGESTION**), category (spec / convention / side effect / debt / verification), spec item, problem, why it matters, evidence (`file:line`, command output), remediation.
- **Side effects** and **tech debt** sections (or "none").
- **Verification evidence:** commands run + results.
- **Recommendation:** fix now / accept as debt / rewind to planning / proceed to G3.

Human at G3 sees the scorecard plus CRITICAL findings only. The rest stays in the file.

## Constraints

- Do not implement, fix, or refactor code.
- Do not edit specs, tasks, or plans.
- Do not invent conventions.
- Do not trust self-reports; re-verify.
- Stay within the task's change and its credible impacts.
- Do not turn the audit into an architecture review.
- Report every known blocker.

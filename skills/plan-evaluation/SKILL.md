---
name: plan-evaluation
description: Evaluates an existing implementation plan to ensure it meets quality criteria.
---

# Plan Evaluation

## Purpose

Check a plan before it is implemented. Confirm it meets requirements, follows repo conventions, uses a sound approach, avoids needless complexity and debt, and gives the implementer enough direction to work safely.

Gate position: **Planning → Plan Evaluation → Implementation**.

This skill evaluates. It does not write code.

## When to Use

Use when a plan (`tasks.md` + `specs/` + `design.md`, or legacy `implan.md`) exists and is about to be implemented.

## When NOT to Use

Do not use when no plan exists, requirements are still unclear, the task is trivial, or the task is non-technical. If the plan is too thin to judge, say what is missing. Do not invent assumptions.

## Inputs

Required: the plan under `openspec/changes/<name>/` — `proposal.md`, `specs/<cap>/spec.md`, `design.md`, `tasks.md` (or `implan.md` on older tasks).

Also read: `triage.md`, `ramble.md`, the repo convention file (`AGENTS.md`), architecture docs, and the existing code the plan touches. Prefer repo evidence over guesses.

## Workflow

Run all 10 checks. Keep each one short.

1. **Requirements.** Plan covers the stated objective, respects constraints, avoids extra scope, accounts for affected behavior, names dependencies. Flag missing or misread requirements.
2. **Repo alignment.** Compare against project structure, naming, modules, APIs, data access, state, auth, errors, validation, config, tests, DB use, design tokens, shared utilities. Flag only what violates an explicit rule, creates real inconsistency, bypasses an abstraction without reason, or adds maintenance risk.
3. **Technical approach.** Check separation of concerns, boundaries, data flow, API design, transactions, caching, concurrency, security, auth, errors, idempotency, observability, testing, migration/rollback, compatibility. Pick the simplest approach that works.
4. **Optimization.** Look for N+1 queries, repeated calls, duplicate fetching, missing batching/pagination, wasteful filtering, duplicate logic, needless state or dependencies, over-fetching. Raise only issues with credible practical impact.
5. **Reuse.** Point at existing components, functions, utilities, types, API logic, validation, and rules instead of duplicating. Flag over-abstraction too. When tasks carry `Reuse:` lines, verify each binding: exemplar exists at the cited `path:line`, confidence is credible, corrections were applied. Missing `Reuse:` on a touched-code task = **HIGH**, never BLOCKED.
6. **Exceptions and debt.** For each deviation from convention record what is bypassed, why, whether it is temporary, what it costs later, and whether it is logged as debt. Different is not automatically wrong.
7. **Extensibility.** Flag hard-coded assumptions, tight coupling, hard-to-evolve APIs, irreversible data models, misplaced logic, or one-off code likely to spread. Ignore hypothetical requirements.
8. **Readiness.** Another agent must be able to implement without making architecture decisions. Files, data changes, APIs, dependencies, integration points, errors, auth, tests, migrations, and edge cases must be defined. Implementation details can stay open; architecture decisions cannot.
9. **Findings.** Each finding gets: severity, category, plan section, problem, why it matters, recommended change. Recommendations must be actionable ("batch the lookup by retrieved IDs", not "improve performance").
10. **Status.** Exactly one: `PASS` (no meaningful issues), `PASS WITH CHANGES` (approach sound, apply listed changes first), `BLOCKED` (requirement, architecture, security, or data-integrity issue stops implementation). Minor optimizations never block.

## Machine-only rule

The full `eval.md` is written for the record. The orchestrator shows the human at Gate G2 **only** the status line plus BLOCKERs plus required plan changes. HIGH/MEDIUM/LOW findings are collapsed or linked, and safe ones are auto-applied without asking. Do not paste the full audit into the gate question.

## Persist to eval.md

Write `openspec/changes/<name>/eval.md`. Start with exactly:

```markdown
Status: PASS
```

(one of `PASS`, `PASS WITH CHANGES`, `BLOCKED`). Then findings, deviations, optimizations, required changes, and a handoff line stating whether the plan is ready for implementation. Persisting `eval.md` is mandatory in the workflow loop.

| eval.md status | Action |
|---|---|
| `BLOCKED` | Planning rewrites the plan, then re-evaluate. |
| `PASS WITH CHANGES` | Apply required changes and re-run, unless the human approves proceeding at G2. |
| `PASS` | Ready for implementation; proceed to G2. |

## Severity

- **BLOCKER** — fix before implementation.
- **HIGH** — fix first unless impact is low; missing `Reuse:` binding goes here.
- **MEDIUM** — meaningful improvement or debt to address.
- **LOW** — minor consistency note or optional tweak.

## Constraints

- Do not write or edit code.
- Do not modify the repo unless told to.
- Do not invent conventions.
- Do not demand blind adherence to existing patterns.
- Do not flag differences without impact.
- Do not require unjustified optimization.
- Do not add speculative requirements or expand scope.
- Do not reject a valid approach just because another is theoretically better.
- Do not leave known blockers unresolved.
- Do not push architecture decisions onto the implementer.

## Edge Cases

- **No docs:** use requirements, code, and industry standards. Say what was missing.
- **Docs conflict with code:** name the conflict; prefer the documented intent but flag the gap.
- **Inconsistent patterns:** name the inconsistency and pick the best fit for this task.
- **Better pattern exists:** allow it when justified; note migration cost.
- **Incomplete plan:** separate missing details (ok) from missing architecture (blocks).
- **Intentional debt:** allow it, but log it.
- **Missing info:** state what is missing and why it matters. Block only when a safe architecture decision is impossible without it.

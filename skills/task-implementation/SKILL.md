---
name: task-implementation
description: Executes an existing implementation plan by making code changes described in tasks.md and specs.
---

# Task Implementation

## Purpose

Implement the plan. No redesign, no scope changes.

Read `tasks.md` + `design.md` (if present) + `specs/<cap>/spec.md` + `PROJECT-ADAPTER.md`, then execute task by task.

## When to Use

Use when `openspec/changes/<name>/tasks.md` (or legacy `implan.md`) exists. If no plan exists, run task-planning first.

## Inputs

Read before touching code:

- `openspec/changes/<name>/tasks.md` — the task list; source of truth for what to do and in what order
- `openspec/changes/<name>/design.md` — how it should look/behave (if present)
- `openspec/changes/<name>/specs/<cap>/spec.md` — acceptance criteria per capability
- `PROJECT-ADAPTER.md` — repo conventions and exact verify commands
- Supporting files in the task folder (diagrams, refs)

Do not redesign specs. If a spec is wrong or unimplementable, stop and send it back to planning. Never silently reinterpret acceptance criteria.

## Progress record

Checkboxes in `tasks.md` are the progress record: `- [ ]` means pending, `- [x]` means done.

- On a fresh session, resume at the first unchecked box. Do not restart finished work.
- Mark a box `- [x]` only after its verify step passes.
- If a step is bigger than expected, split it into smaller commits but keep the checkbox mapping intact.

## Workflow

1. **Locate the task** at `openspec/changes/<name>/`.
2. **Read** the inputs above. Check executability only: steps clear, files exist, dependencies present, migrations applied. Plan quality is plan-evaluation's job (see `eval.md`). Do not redo it.
3. **Stop conditions.** Stop and ask when: prerequisites are missing, a step is ambiguous or unsound, a test fails with no obvious fix, the plan contradicts repo conventions, or behavior appears that the plan does not cover. Do not guess past blockers.
4. **Execute in order.** Mark the current task in progress, make the change, keep it consistent with conventions, preserve existing behavior, avoid unrelated refactors. For UI tasks: follow the task's `Reuse:` lines for what to mirror; general shaping follows the frontend guide.
5. **Verify per task** using the oracle below. Then check the box and move on.
6. **Self-check** at the end: acceptance criteria met, tests pass, lint clean, formatting right, no obvious regressions.
7. **Hand off to validation.** The independent audit (`implementation-validation` → `verification.md`) runs after this self-check. Do not skip it.

## Verify oracle (per task type)

| Type | Done when |
|------|-----------|
| New feature | each new behaviour has a test that fails if the code is removed |
| Production bug | a reproduction test fails before the fix and passes after; revert → red again |
| Small frontend change | static checks pass (typecheck + lint per adapter); before/after screenshot ready for human check |
| Same change across many files | existing tests stay green; for auth/org-scoping sweeps, a contract test proves org-A cannot read org-B at every swept endpoint |
| Test backfill | coverage goes up; each new test fails if the covered code is mutated |

Rules:

- Vertical slices only (`test1→impl1, test2→impl2…`). Never write all tests then all code.
- Test behaviour through public interfaces, not internals.
- Test ratchet: never delete or weaken a passing test to go green.
- Bugs get the smallest backwards-compatible fix (accept old/new shapes). No adjacent refactors in a bug fix.
- Never merge on behalf of the human.
- Staging only. Never write to prod (prod DB/DDL/product call → escalate).

## Report

Summarize: files changed, work completed, deviations from plan, remaining work. If incomplete, say why. Do not rewrite `tasks.md` beyond checkbox updates unless asked.

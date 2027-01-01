---
name: task-implementation
description: Executes an existing implementation plan by making code changes described in implan.md.
---

# Purpose

Implement an existing implementation plan.

This skill assumes planning has already been completed.

It should not redesign the feature or significantly change scope.

---

# When to use

Use when `docs/task/<task-name>/implan.md` exists. Else run Task Planning skill first.

---

## Role and Delegation

Runs in one writer thread. By default that is the parent thread; a controller
may delegate it to a single fresh implementation agent (whole plan, or one agent
per execution phase). Never fan out implementation agents over overlapping
files. Packet: `implan.md`, the owning `subplan_*.md` paths, repo convention
file path, execution-phase range, and the `frontend-ui` skill for UI tasks.

The agent updates `implan.md` checkboxes and returns `NEEDS_HUMAN: <question or
blocker>` on a stop condition instead of asking the human; the parent handles
the question and re-dispatches.

---

# Workflow

## 1. Locate the task

Locate `docs/task/<task-name>/`.

---

## 2. Review the plan and supporting material

- Read `implan.md` + supporting files + repo convention file (e.g. `AGENTS.md`).
- Check executability/prerequisites only (clear steps, blockers, deps, migrations).
- Plan-quality review is `plan-evaluation` (`eval.md`) — do not redo.
- Follow the repo's established conventions as stated in the convention file.

---

## 3. Validate prerequisites

Before making changes, verify:

- prerequisite work is complete
- dependencies exist
- referenced files are present
- required migrations have been applied
- no blocking issues exist

---

## 4. Stop conditions

Stop and ask for clarification when:

- prerequisites are not met
- a step in the plan is ambiguous or cannot be followed as written or unsound
- a test fails and the fix is not obvious
- the plan contradicts established project conventions
- you encounter unexpected behavior the plan does not address

Do not guess or improvise around blockers.

---

## 5. Convert the plan to todos

The checkboxes in `implan.md` Execution phases are the progress record:
`- [ ]` means pending, `- [x]` means done. Check a box only after its
verify step passes. A phase box means its whole subplan is done.

On a fresh session, retrieve enough context and resume at the first unchecked box in phase order.

## 6. Execute

For each todo item:

- mark it in_progress
- make the required code changes
- keep changes consistent with project conventions
- for UI tasks: load the `frontend-ui` skill and follow it alongside the subplan's `Reuse:` lines (recon output takes precedence on what to mirror; `frontend-ui` governs how to shape new code)
- preserve existing functionality
- avoid unrelated refactors
- run verification steps from the plan
- mark it completed

If a step is larger than expected, split it into smaller logical commits
while preserving the overall plan.

## 6b. Execution discipline (verify oracle per task type)

Detect the task type from `implan.md` and satisfy its oracle:

| Type | Done when (oracle) |
|------|--------------------|
| New feature | each new behaviour has a test that fails if the code is removed |
| Production bug | a reproduction test fails before the fix and passes after; revert → red again |
| Small frontend change | static checks pass (typecheck + lint per repo convention file); before/after screenshot ready for human check |
| Same change across many files | existing tests stay green; for auth/org-scoping sweeps, a contract test proves org-A cannot read org-B at every swept endpoint |
| Test backfill | coverage goes up; each new test fails if the covered code is mutated |

Rules: vertical slices only (`test1→impl1, test2→impl2…`), never horizontal
(all-tests-then-all-code). Test behaviour through public interfaces, not
internals. Test ratchet: never delete or weaken a passing test to go green.
Smallest backwards-compatible fix for bugs (accept old/new shapes); no
adjacent refactors in a bug fix. Never merge on behalf of the human; never
write to prod (staging only — escalate on any prod DB/DDL/product call).

---

## 7. Validate

Run the literal verification for the work performed:

- acceptance criteria are satisfied
- tests pass (when available)
- linting succeeds
- formatting is correct
- no obvious regressions were introduced

This is the implementer's self-check. The **independent** audit — spec compliance against `prd.md`/`implan.md`.

---

## 8. Report completion

Summarize:

- files changed
- work completed
- deviations from the original plan
- remaining work (if any)

If the plan could not be fully completed, clearly explain why.

Do not rewrite implan.md except to check its boxes as work completes, unless requested.

---

## 9. Hand off to validation

Hand off to `implementation-validation` for independent audit (`verification.md`).
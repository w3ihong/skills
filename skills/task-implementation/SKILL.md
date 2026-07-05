---
name: task-implementation
description: Executes an existing implementation plan by making code changes described in implan.md.
compatibility: opencode
---

# Purpose

Implement an existing implementation plan.

This skill assumes planning has already been completed.

It should not redesign the feature or significantly change scope.

---

# When to use

Use this skill whenever:

docs/task/<task-name>/implan.md

already exists.

If it does not exist, use the Task Planning skill first.

---

# Workflow

## 1. Locate the task

Locate:

docs/task/<task-name>/

---

## 2. Review the plan and supporting material

Read the following before executing:

- docs/task/<task-name>/implan.md — the implementation specification
- supporting files in the same directory (diagrams, wireframes, references)
- AGENTS.md, APP/AGENTS.md, docs/high-level/ — for project conventions

Evaluate the plan critically:

- are steps clear and actionable?
- are there gaps, contradictions, or missing edge cases?
- do acceptance criteria seem sufficient?
- are all prerequisites met? (completed work, existing dependencies,
  present files, applied migrations)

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

Convert each phase or major step in implan.md into a todowrite item with
status "pending".

## 6. Execute

For each todo item:

- mark it in_progress
- make the required code changes
- keep changes consistent with project conventions
- preserve existing functionality
- avoid unrelated refactors
- run verification steps from the plan
- mark it completed

If a step is larger than expected, split it into smaller logical commits
while preserving the overall plan.

---

## 7. Validate

Verify that:

- acceptance criteria are satisfied
- tests pass (when available)
- linting succeeds
- formatting is correct
- no obvious regressions were introduced

---

## 8. Report completion

Summarize:

- files changed
- work completed
- deviations from the original plan
- remaining work (if any)

If the plan could not be fully completed, clearly explain why.

Do not rewrite implan.md unless requested.
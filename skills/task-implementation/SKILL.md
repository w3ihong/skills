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

## 2. Read implementation plan

Read:

docs/task/<task-name>/implan.md

Treat it as the implementation specification.

---

## 3. Review supporting material

Review any relevant files inside the task directory, including:

- diagrams
- wireframes
- screenshots
- research
- API examples

Also consult:

- AGENTS.md
- APP/AGENTS.md
- docs/high-level/

for project conventions.

---

## 4. Validate prerequisites

Before making changes, verify:

- prerequisite work is complete
- dependencies exist
- referenced files are present
- required migrations have been applied
- no blocking issues exist

Stop and inform the user if prerequisites are missing.

---

## 5. Execute the implementation

Implement the plan incrementally.

For each implementation step:

- make the required code changes
- keep changes consistent with project conventions
- preserve existing functionality
- avoid unrelated refactors

If a step is larger than expected, split it into smaller logical commits while preserving the overall plan.

---

## 6. Validate

Verify that:

- acceptance criteria are satisfied
- tests pass (when available)
- linting succeeds
- formatting is correct
- no obvious regressions were introduced

---

## 7. Report completion

Summarize:

- files changed
- work completed
- deviations from the original plan
- remaining work (if any)

If the plan could not be fully completed, clearly explain why.

Do not rewrite implan.md unless requested.
---
name: task-planning
description: Converts a task idea into a complete implementation plan before any code is written.
compatibility: opencode
---

# What I do

Transform a rough task description into a complete implementation plan.

This skill gathers missing requirements, resolves ambiguity, identifies edge cases, and produces a deterministic implementation plan (`implan.md`) that can later be executed by the implementation skill.

This skill does **not** write production code.

---

# When to use

Use this skill whenever a new task begins, including:

- New features
- Bug fixes
- Refactors
- Infrastructure work
- Database changes
- API changes
- UI work

Run this before implementation starts.

---

# Workflow

## 1. Locate the task

Locate the task directory:

docs/task/<task-name>/

---

## 2. Read ramble.md

Read:

docs/task/<task-name>/ramble.md

Treat this as the source of truth describing the problem.

The document may contain:

- Context
- Goals
- Constraints
- Notes
- Ideas
- Open questions

Do not assume it is complete.

---

## 3. Identify missing information

Analyze the task for missing information including:

- unclear requirements
- hidden assumptions
- dependencies
- architecture decisions
- edge cases
- failure scenarios
- migration requirements
- testing requirements
- rollout concerns
- acceptance criteria

---

## 4. Ask clarification questions

Iteratively ask focused questions until the implementation can be planned confidently.

Do not proceed while significant ambiguity remains.

If multiple implementation approaches exist, present the tradeoffs and have the user choose.

---

## 5. Produce implan.md

Generate:

docs/task/<task-name>/implan.md

Structure:

# Task

## Objective

## Background

## Assumptions

## Prerequisites

## Architecture

## Implementation Steps

## Files to Create

## Files to Modify

## Data Model Changes

## API Changes

## Testing Strategy

## Risks

## Edge Cases

## Acceptance Criteria

## Future Improvements

Implementation steps should be explicit enough that another agent can execute them without further planning.

---

## 6. Stop

Once implan.md has been generated, stop.

Do not begin implementation.
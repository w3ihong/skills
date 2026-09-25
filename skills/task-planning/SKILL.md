---
name: task-planning
description: Converts a triaged task into the requirements and implementation planning artifacts required for implementation.
compatibility: opencode
---

# Purpose

Transform a task and its triage findings into a complete set of planning artifacts before implementation begins.

Depending on the task, generate either:

- a single `implan.md` for self-contained work, or
- a `prd.md`, master `implan.md`, and one or more `subplan_*.md` files for multi-domain implementations.

This skill converts established requirements and technical findings into an implementation plan.

It does not perform task investigation, plan evaluation, or implementation.

---

# When to Use

Use after `task-triage` when a task requires implementation planning, including:

- New features
- Bug fixes
- Refactors
- Infrastructure work
- Database changes
- API changes
- UI work

Run this skill before implementation.

---

# When NOT to Use

Do not use when:

- The task has not been sufficiently triaged.
- Requirements or architectural decisions are still unresolved.
- No implementation is required.
- The task is trivial enough to implement directly.

If triage identifies unresolved decisions that prevent planning, resolve them before generating the planning artifacts.

---

# Inputs

Required:

```

docs/task/<task-name>/ramble.md
docs/task/<task-name>/triage.md

````

`ramble.md` provides the original task intent.

`triage.md` provides the established problem, findings, affected areas, downstream effects, and relevant decisions.

Use both sources when constructing the plan.

---

# Preconditions

Before planning:

1. Confirm the task directory exists.
2. Read `ramble.md`.
3. Read `triage.md`.
4. Understand the intended outcome and constraints.
5. Confirm that implementation-critical decisions identified during triage are resolved.

Do not repeat repository investigation already performed by triage unless information required to construct the plan is genuinely missing.

---

# Workflow

## 1. Establish Planning Context

Combine:

- user intent from `ramble.md`
- verified findings from `triage.md`
- resolved decisions and constraints

Distinguish:

- requirements
- technical findings
- assumptions
- decisions
- implementation details

Do not treat unverified assumptions as requirements.

---

## 2. Define Requirements

Determine what the implementation must accomplish.

For multi-domain or product-level work, create `prd.md`.

The PRD should formalize:

- objective
- background
- scope
- functional requirements
- non-functional requirements
- assumptions
- constraints
- risks
- success criteria
- remaining open questions

Do not add requirements that are unsupported by the task or triage findings.

For small, self-contained work where a PRD adds little value, capture the necessary requirements directly in `implan.md`.

---

## 3. Define Implementation Strategy

Determine the appropriate implementation structure from the established requirements and affected areas.

Decide:

- whether the work requires multiple implementation areas
- which areas should be separated into subplans
- dependencies between areas
- implementation order
- integration points
- testing boundaries

Prefer the smallest decomposition that keeps each subplan independently understandable and executable.

Do not create subplans merely to divide files arbitrarily.

---

## 4. Generate Planning Artifacts

Generate the required artifacts using the formats defined below.

Ensure that:

- every relevant triage finding is accounted for
- downstream effects identified during triage are represented where they require implementation work
- dependencies are reflected in execution order
- unresolved implementation-critical decisions are not silently assumed

Do not add detailed implementation decisions that are unnecessary for planning.

---

## 5. Stop

Once the planning artifacts are complete, stop.

Do not evaluate the plan or begin implementation.

`plan-evaluation` is responsible for the quality gate that follows.

---

# Planning Artifact Specifications

## prd.md

Purpose:

Defines **what** is being built or changed.

It should formalize the requirements established from `ramble.md` and `triage.md`.

It must not contain detailed implementation steps.

Structure:

```markdown
# Project

## Objective

## Background

## Scope

### In Scope

### Out of Scope

## Functional Requirements

## Non-Functional Requirements

## Assumptions

## Constraints

## Risks

## Success Criteria

## Open Questions
```

---

## implan.md

Purpose:

Acts as the master implementation plan.

Coordinates the implementation without duplicating the detailed steps contained in subplans.

Structure:

```markdown
# Implementation Plan

## Overview

## Implementation Strategy

## Project Structure

## Shared Conventions

## Execution Phases

### Phase 1

Objectives

Subplans

Dependencies

Deliverables

### Phase 2

...

## Integration Checkpoints

## Testing Strategy

## Definition of Done
```

The plan should explicitly account for important affected areas and dependencies discovered during triage.

Execution phases must define implementation order.

Every subplan must appear in exactly one execution phase.

---

## subplan_<area>.md

Purpose:

Defines everything required to implement one independent implementation area.

Use descriptive filenames.

Examples:

* `subplan_backend.md`
* `subplan_frontend.md`
* `subplan_database.md`
* `subplan_auth.md`

Structure:

```markdown
# <Implementation Area>

## Goal

## Scope

## Dependencies

## Files to Create

## Files to Modify

## Implementation Steps

### Consumes
What this subplan expects from earlier subplans:
- `function_name(param: Type) -> ReturnType` — from `subplan_backend.md`

### Produces
What this subplan exposes to later subplans:
- `function_name(param: Type) -> ReturnType` — exact signature callers use

## Error Handling

## Testing

## Acceptance Criteria
```

Implementation steps must be explicit, ordered, and sufficient for another agent to execute without making unresolved architectural decisions.

---

# Planning Rules

- Use `ramble.md` for user intent and `triage.md` for established findings.
- Do not contradict verified triage findings without documenting the reason.
- Every significant triage finding that affects implementation must be reflected in the appropriate planning artifact.
- Do not silently introduce requirements, scope, or architectural decisions unsupported by the task or triage.
- Resolve implementation-critical decisions before finalizing the plan.
- Prefer the smallest decomposition that provides clear ownership and execution boundaries.
- Keep each artifact at its defined level of abstraction.
- Produce only the artifacts necessary for the task's complexity.

---

# Constraints

* Do not write production code.
* Do not perform full task investigation.
* Do not redo root-cause analysis unless required information is missing.
* Do not evaluate the plan against industry standards or repository conventions; that is the responsibility of `plan-evaluation`.
* Do not silently redesign the architecture.
* Do not invent requirements.
* Do not create unnecessary subplans.
* Do not leave implementation-critical architectural decisions unresolved.
* Do not begin implementation.


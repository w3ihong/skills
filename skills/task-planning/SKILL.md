---
name: task-planning
description: Converts a triaged task into the requirements and implementation planning artifacts required for implementation.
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

Use after triage, before implementation. 

# When NOT to Use

Do not use when:

- The task has not been sufficiently triaged.
- Requirements or architectural decisions are still unresolved.
- No implementation is required.
- The task is trivial enough to implement directly.

---

# Inputs

Required:

```
docs/task/<task-name>/ramble.md
docs/task/<task-name>/triage.md
```

`ramble.md` provides the original task intent.

`triage.md` provides the established problem, findings, affected areas, downstream effects, and relevant decisions.

Use both sources when constructing the plan.

## Role and Delegation

Runs in the parent thread by default (single writer). A controller may delegate
it to one fresh agent — never fan out planning — with the packet: `ramble.md`,
`triage.md` (including confirmed C1 answers and Gate Log), repo convention file
path, and the output paths.

A fresh planner does not ask the human: on a blocker or coverage rewind, stop
and return `REWIND: TRIAGE` or `NEEDS_HUMAN: <question>` to the parent.

---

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

Lane A (trivial: undisputed, <3 files, no migration, no arch decision): `implan.md`
only, no subplan files. Its Execution phases are the checklist.

Repeat triage/repository if information required to construct the plan is genuinely missing.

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

Run a **hidden-task pass** over every obvious change before finalizing subplans:
- signature change → every call site; new enum/status → every branch; new wire format → producer + parser
- new DB field → migration + model + FE type/render; new flag → both branches; new endpoint → auth/errors/audit
- hardcoded value now varying → parametrize; rename/tests/fixtures/docs included
- Tag every step `[obvious]`/`[hidden]`; zero `[hidden]` = checklist not run. Example: new status `refunded` → match in `charge.py:42` + serializer + FE badge.

Run a **PRD coverage check** once requirements are drafted: list the affected
areas the plan introduces and compare them by capability/component identity
against the areas `triage.md` audited. Match → proceed. Mismatch → rewind to
TRIAGE for a scoped re-pass over the delta only (update `triage.md`), then
re-plan. Compare affected areas only; constraints/risks ride with their area.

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

Structure (where applicable):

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

Note: this structure is used by `prd.md` only; the `implan.md` and `subplan_*.md`
structures are unchanged.

---

## implan.md

Purpose:

Single G2 review doc and task checklist. Reading it alone gives a
high-level implementation idea: core flow reused, approach taken, data
model introduced. Detail lives in subplans. Keep it to 1–2 pages (soft
cap); large data models are summarized with a link to the owning subplan
section.

Structure (where applicable):

```markdown
# Implementation Plan

## Overview

## Reused flow

## Approach

## Data model

## Decisions

<system-wide choices: `X over Y — reason`, one line each. G1/G2 context lives
in triage.md `C1 Gate Items` + Gate Log; this section holds only what the implementer needs.>

## Risks → Mitigations

## Migration + Rollback

<steps to migrate, steps to revert. `None` if not applicable.>

## Execution phases

- [ ] 1.1 One-line summary → subplan_<area>.md §<n> (or implan § when implan-only)
- [ ] 1.2 ...

## Testing

## Done
```

Checklist rules: every item is one line referencing its subplan section. When implan-only, lists the task directly. The implementer checks
a box only after its verify passes; a phase box means its whole subplan is
done. A fresh session resumes at the first unchecked box in phase order.

The plan should explicitly account for important affected areas and dependencies
discovered during triage.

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

Decisions / Risks / Migration + Rollback live in `implan.md` only (system-wide); subplans hold area Detail.

Implementation steps must be explicit, ordered, and sufficient for another agent to execute without making unresolved architectural decisions.

Progress is recorded in `implan.md`. Subplans carry no checkboxes.

Each step uses the task shape: `### <Phase><n>. <Imperative> [obvious|hidden]`
+ Why (1–2 sentences) + Files (`path:line`, real only) + Do (concrete
symbols/branches, no hand-waving) + Reuse (DRY: existing fn/pattern to copy)
+ Avoid (YAGNI: what NOT to build) + Test (exact command / observable) +
Commit (conventional-commits style by default, e.g. `type(scope): msg` —
swappable per repo). Order for a green build (backend contract →
logic → editing → frontend); put a thin end-to-end tracer slice early when
it de-risks the design. Reuse lines: every step carries one
(`Reuse: mirror path:line (shape, conf high|med|low). Rules: ...`); standalone
`reuse_recon.md` exists only on divergence / correction / genuinely new code.

---

# Planning Rules

- Use `ramble.md` for user intent and `triage.md` (its `C1 Gate Items` + Gate Log) for established findings.
- Resolve implementation-critical decisions (Gate C1, recorded in `triage.md` `C1 Gate Items` + Gate Log) before
  generating planning artifacts; Do not restate unanswered decisions.
- Do not contradict verified triage findings without documenting the reason.
- Every significant triage finding that affects implementation must be reflected in the appropriate planning artifact.
- After drafting requirements, run the PRD coverage check (§4): plan areas vs triage-audited areas; on delta, scoped re-triage then re-plan.
- Do not silently introduce requirements, scope, or architectural decisions unsupported by the task or triage.
- Resolve implementation-critical decisions before finalizing the plan.
- Prefer the smallest decomposition that provides clear ownership and execution boundaries.
- Keep each artifact at its defined level of abstraction.
- Produce only the artifacts necessary for the task's complexity.
- Prefer deep modules (much functionality, small stable testable interface)
  over shallow ones; record which modules get tests and test external
  behaviour through public interfaces, not internals.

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


---
name: plan-evaluation
description: Evaluates an existing implementation plan to ensure it meets quality criteria.
---

# Plan Evaluation

## Purpose

Evaluate an existing implementation plan before execution to ensure it:

* Satisfies the requirements.
* Aligns with repository conventions, PRDs, the repo's convention file (e.g. `AGENTS.md`), development guides, and architecture.
* Uses sound industry-standard approaches.
* Avoids unnecessary complexity, duplication, performance problems, and technical debt.
* Gives the implementation agent enough direction to execute safely.

The skill is a **quality gate between planning and implementation**:

**Planning → Plan Evaluation → Implementation**

It evaluates the plan; it does not implement it.

## When to Use

Use when:
* An implementation plan already exists.
* The plan is about to be handed to an implementation agent.

## When NOT to Use

Do not use when:

* No implementation plan exists.
* Requirements are still too unclear to evaluate.
* The task is trivial and formal evaluation adds no value.
* The task is non-technical.

If the plan is too incomplete to evaluate, identify what is missing rather than inventing assumptions.

## Inputs

Required: existing plan (`implan.md` + `subplan_*.md` / `prd.md`). Repo context: convention file (`AGENTS.md`), arch docs, existing patterns.

## Role and Delegation

Run as a fresh isolated agent whenever the runtime can hand work to one; never
run this evaluation in the thread that wrote the plan. If no fresh-agent
capability exists, run inline and open `eval.md` with `DEGRADED: single-context`.

Packet: paths to `implan.md`, `subplan_*.md`, `prd.md` (when present),
`triage.md`, the repo convention file (`AGENTS.md`), and the `eval.md` output
path. No planner conversation, reasoning, or summary — judge the plan as written
against the repository.

Ask the human nothing. Write `eval.md` and return one line: `Status:` value +
artifact path.

## Workflow

### 1. Validate Requirements

Check that the plan:

* Addresses the stated objective.
* Covers explicit requirements.
* Respects important constraints.
* Avoids unnecessary scope.
* Accounts for affected existing behavior.
* Identifies important dependencies and prerequisites.

Flag missing or incorrectly interpreted requirements.

### 2. Validate Repository Alignment

Compare the plan against established patterns for:

* Project structure
* Naming
* Components/modules
* APIs
* Data access
* State management
* Authentication/authorization
* Error handling
* Validation
* Configuration
* Testing
* Database usage
* Design-system conventions
* Reusable utilities/components

Do not flag a difference merely because it differs.

Flag it when it:

* Violates an explicit rule.
* Creates unnecessary inconsistency.
* Bypasses an established abstraction without justification.
* Creates meaningful maintenance risk.

### 3. Validate Technical Approach

Evaluate:

* Separation of concerns
* Abstraction boundaries
* Data flow
* API design
* Database access
* Transactions
* Caching
* Concurrency
* Scalability
* Security
* Authorization
* Error/failure handling
* Idempotency
* Observability
* Testing
* Migration/rollback
* Backward compatibility

Prefer the simplest approach that adequately satisfies the requirements.

### 4. Check Optimization Opportunities

Look specifically for:

* N+1 queries
* Repeated API/database calls
* Duplicate data fetching
* Missing batching or pagination
* Inefficient filtering/sorting
* Unnecessary computation
* Missing indexes where justified
* Excessive client/server round trips
* Duplicate business logic
* Duplicate validation
* Duplicate components/functions
* Unnecessary state
* Unnecessary dependencies
* Overly broad data fetching

Only raise performance concerns when they have a credible practical impact.

### 5. Check Reuse and Abstraction

Identify opportunities to reuse existing:

* Components
* Functions
* Utilities
* Types
* API logic
* Validation
* Business rules

Recommend abstraction when the behavior represents a stable shared responsibility or duplication creates meaningful maintenance risk.

Also flag **over-abstraction**. Do not create abstractions merely because something might be reused eventually.

When subplans carry `Reuse:` lines (canonical format in `reuse-recon`), verify each binding exists at cited `path:line` with credible confidence. Missing binding on recon-needed task = HIGH, not BLOCKED.

### 6. Evaluate Exceptions and Technical Debt

A plan does **not** need to follow existing conventions blindly.

For meaningful deviations, determine:

* What convention is being bypassed.
* Why the deviation is justified.
* Whether it is temporary or intentional.
* Potential maintenance/extensibility consequences.
* Whether it should be documented as technical debt.

A deviation should not be rejected merely for being different.

### 7. Check Extensibility

Look for credible future constraints caused by:

* Hard-coded assumptions
* Tight coupling
* Difficult-to-evolve APIs
* Irreversible data models
* Inappropriate placement of business logic
* One-off implementations likely to expand
* Expensive future migrations

Do not optimize for purely hypothetical requirements.

### 8. Check Implementation Readiness

Determine whether another agent can implement the plan without making significant architectural decisions itself.

Check that important details are defined for:

* Files/modules
* Data-model changes
* APIs
* Dependencies
* Integration points
* Error behavior
* Authorization
* Testing
* Migrations
* Important edge cases

Distinguish between:

* **Implementation details** the implementation agent can reasonably decide.
* **Architectural decisions** that must be resolved before implementation.

Only the latter should block the plan.

### 9. Produce Findings

For each meaningful finding, provide:

* Severity
* Category
* Relevant plan section
* Problem
* Why it matters
* Recommended change

Recommendations must be actionable.

Prefer:

> Replace the per-item lookup with a batched query using the retrieved IDs.

over:

> Improve database performance.

### 10. Determine Status

Return exactly one:

**PASS**
No meaningful unresolved issues.

**PASS WITH CHANGES**
The approach is sound, but the plan should be updated with identified improvements or documentation.

**BLOCKED**
A significant requirement, architectural, security, data-integrity, or other implementation-blocking issue remains unresolved.

Minor optimization opportunities must not automatically cause a block.

## Decision Rules

### Requirements Override Conventions

When an explicit requirement conflicts with an existing convention, follow the requirement and document the meaningful deviation.

### Existing Code Is Evidence, Not Authority

Do not blindly reproduce an existing pattern.

If the existing approach appears outdated, inefficient, or inappropriate:

1. Identify the pattern.
2. Explain the problem.
3. Recommend a better approach.
4. Note the consistency tradeoff.

### Prefer Minimal Sufficient Architecture

Do not recommend additional infrastructure, abstractions, caching, or complexity without a concrete benefit.

### Do Not Prematurely Optimize

Only require optimization when justified by expected:

* Volume
* Frequency
* Complexity
* Performance impact
* Architectural context

### Reuse by Responsibility

Similar-looking code does not automatically require a shared abstraction.

Reuse when behavior represents the same stable responsibility.

### Technical Debt Must Be Explicit

A meaningful deviation becomes technical debt when it creates future costs such as:

* Difficult migration
* Duplication
* Tight coupling
* Restricted extensibility
* Operational burden
* Risk of inconsistent behavior

Intentional technical debt should be documented rather than silently introduced.

### Do Not Silently Redesign

If the existing plan is valid but an alternative architecture may be better, present it as a recommendation rather than silently replacing the plan.

### Multiple Valid Approaches

When several approaches are reasonable, compare them against:

* Requirements
* Repository architecture
* Complexity
* Maintainability
* Performance
* Security
* Extensibility

Recommend one when the evidence supports it.

## Outputs

The evaluation should contain:

### Overall Status

`PASS`, `PASS WITH CHANGES`, or `BLOCKED`.

### Findings

A prioritized list of actionable issues.

### Convention/Requirement Deviations

For noteworthy deviations:

* Existing rule/pattern
* Planned deviation
* Reason
* Impact
* Technical-debt status

### Optimization Opportunities

Concrete improvements involving:

* Queries/data access
* API calls
* Reuse
* Components/functions
* State
* Caching
* Performance
* Architecture

### Required Plan Changes

A concise list of changes required before implementation.

### Implementation Handoff

If passing, explicitly state that the plan is suitable for implementation.

If changes are required, clearly identify what must be resolved first.

## Persist to eval.md

Write the evaluation to:

```
docs/task/<task-name>/eval.md
```

Begin the file with a machine-readable status line the orchestrator can parse:

```markdown
Status: PASS
```

(one of `PASS`, `PASS WITH CHANGES`, `BLOCKED`)

The body contains the Results from above (findings, deviations, optimizations, required
changes, handoff statement). The orchestrator (`task-orchestrator`) reads this status to
decide the next step.

## Machine-only rule

Always write the full `eval.md` for the record. The human at Gate C2 sees
only the verdict line: Status + BLOCKERs (if any) + required plan changes.
HIGH / MEDIUM / LOW findings are collapsed or linked, and safe ones are
auto-applied without asking. Do not paste the full audit into the gate.
Lane A: eval still runs, but there is no eval gate; its verdict feeds G2 light.

## Status Decision Table

| eval.md status       | Resulting action                                             |
| -------------------- | ------------------------------------------------------------ |
| `BLOCKED`            | Plan must be rewritten by `task-planning`, then re-evaluated. |
| `PASS WITH CHANGES`  | Apply the required plan changes and re-run evaluation, unless the human approves proceeding at Gate C2. |
| `PASS` | Plan is suitable for implementation; proceed to G2 (human review of `implan.md` + Status + BLOCKERs; subplans linked, not pasted). |

Persisting `eval.md` is mandatory whenever this skill is run as part of the workflow loop,
so later stages and the human review have a durable record.

## Severity

Use four levels:

**BLOCKER** — Must be resolved before implementation.

**HIGH** — Strongly recommended before implementation; may become a blocker depending on impact.

**MEDIUM** — Meaningful improvement or technical debt that should generally be addressed.

**LOW / INFORMATIONAL** — Minor consistency issue, optional optimization, or noteworthy tradeoff.

## Constraints

- Do not implement code
- Do not leave blockers unresolved
- Do not push architectural decisions to implementation.

## Edge Cases

### No Project Documentation

Use explicit requirements, existing code, and industry standards. Do not fabricate conventions.

### Documentation Conflicts With Code

Identify the conflict. Prefer explicitly documented/current intended behavior, but flag discrepancies when they materially affect implementation.

### Inconsistent Existing Patterns

Do not arbitrarily choose one. Identify the inconsistency and recommend the most appropriate approach for the current task.

### Better Pattern Than Existing Code

Allow the plan to introduce an improved pattern when justified. Flag the architectural transition if it creates meaningful inconsistency or migration considerations.

### Incomplete Plan

Separate missing implementation details from missing architectural decisions. Only unresolved architectural decisions should normally block implementation.

### Intentional Technical Debt

Allow reasonable compromises, but require meaningful debt and future consequences to be documented.

### Negligible Optimization

Do not require an optimization whose practical benefit is unlikely to justify its complexity.

## Failure Handling

If important information is unavailable:

1. Identify exactly what is missing.
2. Explain why it affects the evaluation.
3. Do not guess.
4. Block only when the missing information prevents a safe architectural decision.
5. Otherwise record the limitation and continue.

If repository instructions cannot be accessed, continue with available evidence and explicitly note that repository-specific validation was limited.

If the plan contains contradictory requirements or implementation decisions, flag the contradiction and require clarification when it affects behavior or architecture.
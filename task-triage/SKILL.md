---
name: task-triage
description: Investigates a task to establish the actual problem, root cause, affected areas, and downstream impact before planning.
---

# Purpose

Investigate a task before implementation planning begins.

Determine:

- what is actually being requested or reported
- how the existing system behaves
- the root cause or capability gap
- what parts of the system are affected
- what downstream effects the change may have
- what important decisions or uncertainties must be resolved before planning

This skill produces the factual and technical context required by the planning skill.

This skill does not produce an implementation plan or write production code.

---

# When to Use

Use when a new implementation task requires investigation before planning, including:

- Bug reports
- Feature requests
- Refactors
- API or database changes
- Infrastructure changes
- Cross-cutting changes
- Tasks where the proposed solution may not address the underlying problem

For trivial, fully understood changes, triage may be skipped.

---

# Inputs

Required:

- `docs/task/<task-name>/ramble.md`

Repository context should be inspected as needed to understand the task.

---

# Preconditions

1. Locate the task directory.
2. Read `ramble.md`.
3. Identify the requested outcome, reported symptoms, constraints, and proposed solutions.
4. Distinguish user-reported facts from assumptions or proposed solutions.

Do not treat the proposed solution in `ramble.md` as necessarily correct.

---

# Workflow

## 1. Understand the Task

Determine:

- intended outcome
- reported problem or capability gap
- expected behaviour
- current behaviour, where applicable
- relevant constraints

For ambiguous requirements, identify what must be clarified.

---

## 2. Investigate the Repository

Inspect relevant existing code, documentation, and configuration to establish how the affected functionality currently works.

Look for:

- existing implementations
- related modules and services
- callers and consumers
- relevant APIs and data models
- authentication/authorization boundaries
- relevant tests
- applicable architecture or project documentation

Prefer repository evidence over assumptions.

Do not investigate unrelated parts of the repository.

### Layer trace (end-to-end, mandatory for features)

Trace the task through every applicable layer; mark each as audited, N/A
(with reason), or NOT audited (with reason — this is a declared blind spot,
not a silent gap):

DB/schema/migrations, services, workers/queue, external integrations,
scheduler, HTTP API, FE fetcher, FE components/pages, FE state/flags,
config/per-tenant, infra/deploy, observability.

A backend-only audit is not sufficient for a full-stack task.

### Evidence rules

- Every behavioural claim cites `file:line`, a table/query, or observed output.
- Read code before quoting behaviour; never infer timing/state/async from
  structure alone.
- When DB state is involved, check both staging and prod state; say which
  env each finding came from.
- If unreproducible or unisolated, say so explicitly.

### Scope of damage

Record what breaks if the task is built naively (what regresses, what data
shape drifts, which consumers break) — one short section in `triage.md`.

### Provider-constraint branch

When the task depends on a third-party provider (Meta, Stripe, Twilio,
OpenAI/Anthropic, AWS, Apple, etc.): use official docs first, cross-check
load-bearing claims against a second official page, date every citation
`(retrieved YYYY-MM-DD)`, and flag honest gaps
(`Not documented as of <date>; needs provider support ticket`) instead of
guessing. Persist findings via the `research-log` skill.

---

## 3. Establish the Cause or Gap

For bugs:

- identify the observable failure
- trace it to its root cause where possible
- distinguish root causes from contributing factors
- determine whether the reported solution would actually address the cause

For features/refactors:

- identify what already exists
- identify the specific capability or architectural gap
- determine why the existing implementation is insufficient

If the task is incorrectly diagnosed, document the corrected understanding.

---

## 4. Analyze Impact

Trace the relevant change or failure through the system.

Identify meaningful:

- affected components
- dependencies
- callers and consumers
- data/API relationships
- authentication or authorization implications
- background or asynchronous processes
- external integrations
- existing behaviour that could be affected

Focus on **credible downstream effects**, not hypothetical possibilities.

For each significant downstream effect, state why it is relevant.

---

## 5. Identify Decisions and Uncertainty

Record everything that must be resolved before planning into a single list:
`C1 Gate Items`. Do not split across separate Required Decisions / Open
Questions / Recommended Direction — one item, two lines.

Per-item format (two lines under each header):

```markdown
### D1 [REQUIRED] [PROPOSED: <lean>]
Problem: <what is unknown or must be decided — 1-2 lines>
Lean: <recommended direction — 1 line>
```

Types:

- `REQUIRED` — blocks a sound plan, must be resolved at C1.
- `ARCH` — needs an explicit architectural choice at C1.
- `UNCERTAINTY` — investigation could not establish the answer; human input or accepted gap needed.

Implementation detail never goes here — decide it during planning or
implementation.

Statuses:

- `[UNRESOLVED]` — no lean yet. Line 2 is exactly `Lean: [UNRESOLVED]`.
- `[PROPOSED: <lean>]` — triage lean, unconfirmed. Line 2 is `Lean: <lean>`.
- `[CONFIRMED]` — human answered at C1. The orchestrator edits line 2 in
  place, preserving history: `Lean: <original lean> → Decision: <verbatim human answer>`.

Do not make architectural decisions that belong to the planning stage unless necessary to explain the diagnosis.

### Question discipline (Gate C1 input quality)

- Verify against code before asking — never ask the human what the repo can answer.
- Ask in rounds of 2–4 tightly-scoped questions (highest-risk first);
  no one-at-a-time dribble, no 20-question walls. Resolve dependencies in
  order (A before dependent B).
- Never hallucinate: an unverified value/name/threshold is an open item with
  `Lean: [UNRESOLVED]`.
- Proposed defaults stay tagged `[PROPOSED: <lean>]` until the human confirms
  them at Gate C1.
- One item covers problem + lean together. No duplicate entries across
  sections.

---

## 6. Produce Triage Output

Create:
```
docs/task/<task-name>/triage.md
```

Use the following structure:

```markdown
# Task Triage

<!-- C1: PENDING — flip to RESOLVED when all REQUIRED/ARCH items are CONFIRMED -->

## Problem

## Expected Behaviour

## Current Behaviour

## Findings

## Root Cause / Capability Gap

## Affected Areas

## Downstream Effects

## Risks

## Recommended Direction

Short overall direction (2–3 lines max) when the evidence supports one.
Must not become an implementation plan.

## C1 Gate Items

### D1 [REQUIRED] [PROPOSED: <lean>]
Problem: <what blocks planning>
Lean: <recommended direction> or [UNRESOLVED]

## Gate Log

- <date> G<n>: <decision / rejection + reason, verbatim enough to act on>
```

Only include sections that are relevant, but preserve the overall structure.

`C1 Gate Items` is the single canonical list of what the human must resolve
at Gate C1. Each item is two lines: `Problem:` then `Lean:` (pre-C1) or
`Lean: <original> → Decision: <verbatim answer>` (post-C1).

`## Gate Log` (just below the items) is the durable audit: one bullet per
gate event (G1 resolutions, G2 rejections, G3 outcome pointer). G1 answers
live in the item lines; the log points at them.

---

## 7. Hand Off to Gate C1

If `triage.md` contains any `C1 Gate Items` not marked `[CONFIRMED]`, STOP.

- Do not resolve human-facing decisions yourself.
- Do not create any gate file. There is no standalone
  `gate_requirements.md`.
- The orchestrator presents the `C1 Gate Items` list to the human (Problem +
  Lean per item).
- Answers resolved at Gate C1 are recorded in place in `triage.md` line 2
  (`Lean: <original> → Decision: <verbatim>`), status flipped to
  `[CONFIRMED]`, and the `<!-- C1: ... -->` marker flipped to RESOLVED when
  done.
- G2 rejections later append new `## Gate Log` entries the same way (what to
  change + why); the G3 outcome is recorded in the `verification.md` footer
  + archive note, with a pointer bullet here.

This gate is enforced by the orchestrator but must be honored even when the
skill is run directly: stop after `triage.md`.

---

# Decision Rules

### Do Not Blindly Accept the Ramble

Treat `ramble.md` as the user's description of the task, not as verified technical truth.

Challenge incorrect assumptions when repository evidence contradicts them.

### Evidence Over Assumption

Base findings on:

1. Repository evidence
2. Explicit task requirements
3. Observable behaviour
4. Reasonable technical inference

Clearly distinguish inference from established facts.

### Root Cause Before Solution

Do not recommend implementation changes until the underlying problem or capability gap is understood sufficiently.

### Follow the Impact

When identifying downstream effects, trace actual dependencies and consumers rather than listing generic risks.

### Existing Functionality First

If functionality already exists, identify it before suggesting new functionality.

### Scope Discipline

Investigate only areas relevant to the task or its credible downstream effects.

Do not perform broad architectural analysis that belongs to plan evaluation.

### Uncertainty Must Be Explicit

If the cause or impact cannot be established, say so.

Do not invent certainty to complete the triage.

---

# Outputs

The primary and only output is:

```
docs/task/<task-name>/triage.md
```

It must provide enough factual and technical context for the planning skill to determine:

* what needs to change
* why it needs to change
* what areas are affected
* what constraints or decisions the plan must account for

It must not contain detailed implementation steps, subplans, or production code.

Do not create `prd.md`, `implan.md`, `subplan_*.md`, or `gate_*.md`.
Gate C1 answers are recorded in place in `triage.md` `C1 Gate Items` line 2
by the orchestrator.

---

# Constraints

* Do not write production code.
* Do not create implementation plans.
* Do not create `prd.md`, `implan.md`, `subplan_*.md`, or `gate_*.md`.
* Do not silently redesign the system.
* Do not treat the user's proposed solution as authoritative.
* Do not invent repository conventions or requirements.
* Do not investigate unrelated code.
* Do not turn speculative downstream effects into requirements.
* Do not duplicate the responsibilities of plan evaluation.
* Do not silently resolve `C1 Gate Items` on the human's behalf; stop after `triage.md` and leave them for Gate C1.

---

# Edge Cases

### Root Cause Cannot Be Determined

Document the evidence gathered, what remains unknown, and what information is required to proceed.

### Multiple Plausible Causes

Document each credible cause and the evidence for or against it. Identify what must be established before planning.

### Proposed Solution Is Incorrect

State the actual problem and explain why the proposed solution does not address it. Provide a better general direction where the evidence supports one.

### Existing Implementation Is Partial

Identify what can be reused and what capability is missing.

### No Downstream Effects Found

State that no meaningful downstream effects were identified rather than inventing risks.

### Task Is Already Fully Understood

Perform only enough repository inspection to verify the understanding, then produce the triage output without unnecessary investigation.

---

# Failure Handling

If the repository or required files cannot be accessed:

1. Identify what could not be inspected.
2. Do not fabricate findings.
3. Produce only findings supported by available evidence.
4. Mark the resulting uncertainty as a `C1 Gate Items` entry with `Lean: [UNRESOLVED]`.

If the task cannot be understood sufficiently to identify the problem or capability gap, stop and request the specific clarification required.

If investigation reveals that no code change is required, document that conclusion rather than forcing an implementation path.

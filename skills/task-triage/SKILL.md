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

Use for bug / feature / refactor / API / DB / infra / cross-cutting investigation before planning. Skip for trivial, fully understood changes.

---

# Inputs

Required: `docs/task/<task-name>/ramble.md`.

or 

User stated goal if called directly

---

## Role and Delegation

Run as a fresh agent whenever the runtime can hand work to one. The parent
stays out of triage and keeps Gate C1. If no fresh-agent capability exists,
run inline and note `DEGRADED: single-context` at the top of `triage.md`.

Packet: `ramble.md` path, task folder path, repo convention file path
(`AGENTS.md`), and the `triage.md` output path. No prior conversation or
orchestrator reasoning.

The layer trace (§2) may fan out to parallel fresh lookup agents, up to four at
a time, one per layer or evidence area (DB/migrations, services, API, frontend,
config/infra, provider docs). Merge their findings into `triage.md`; this stage
is its single writer.

Ask the human nothing. Stop after `triage.md` and leave `C1 Gate Items` for the
parent to present. Write `triage.md` and return one line: open C1 item count +
artifact path.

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

### Layer trace + evidence + scope + provider

Trace every applicable layer (DB/migrations, services, workers, integrations, scheduler, API, FE fetcher/components/state, config, infra, observability) — mark audited / N/A / NOT audited with reason.
Every claim cites `file:line`/query/output; read before quoting; note staging vs prod; say if unreproducible. Record naive-build damage (regressions, drift, consumers).

Provider dependancy: official docs first, 2nd-page cross-check, dated citations, honest gaps via `research-log`. Example: `auth.py:42` audited, FE state NOT audited (no session access).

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
- `UNCERTAINTY` — investigation could not establish the answer; human input, a third-party questionnaire, or an accepted gap needed.

Implementation detail never goes here — decide it during planning or
implementation.

Statuses:

- `[UNRESOLVED]` — no lean yet. Line 2 is exactly `Lean: [UNRESOLVED]`.
- `[PROPOSED: <lean>]` — triage lean, unconfirmed. Line 2 is `Lean: <lean>`.
- `[CONFIRMED]` — human answered at C1. The orchestrator edits line 2 in
  place, preserving history: `Lean: <original lean> → Decision: <verbatim human answer>`.

Do not make architectural decisions that belong to the planning stage unless necessary to explain the diagnosis.

### Question rounds (Gate C1 input quality)

`C1 Gate Items` form a decision tree: a decision that depends on another sits
below it. Ask only items whose prerequisites are already settled (the **ready**
items); everything else waits for a later round.

- Verify against code before asking — never ask the human what the repo can
  answer. Facts are the agent's job: delegate larger lookups to a fresh lookup
  agent with no prior context.
- Ask all ready items in one round, highest-risk first, kept tight (typically
  2–4). No one-at-a-time dribble, no 20-question walls. A question whose answer
  depends on an open item waits for a later round, not this one.
- Word each item so "yes" confirms its `Lean`. Keep the 2-line item format
  (`Problem:` + `Lean:`).
- After the human answers a round, record it and find which items are ready now.
  Ask them next. Stop when every C1 item is `[CONFIRMED]`: every branch visited,
  every fact looked up, nothing silently assumed.
- Never hallucinate: an unverified value/name/threshold is an open item with
  `Lean: [UNRESOLVED]`.
- Proposed defaults stay tagged `[PROPOSED: <lean>]` until the human confirms
  them at Gate C1.
- One item covers problem + lean together. No duplicate entries across
  sections.

### Questionnaire (UNCERTAINTY held by someone else)

When an `UNCERTAINTY` answer lives with a third party (client, vendor, domain
owner), do not ask the human to guess. Write
`docs/task/<task-name>/questionnaire-<slug>.md` and point the item's `Problem:`
line at it. Structure:

- Header: Purpose (the decision riding on it), From / To / How answers will be
  used.
- Context: one paragraph orienting a recipient who wasn't in the room.
- How to answer: deadline, rough effort; partial and "I don't know" answers
  welcome.
- Questions grouped by theme, most-important-first. One idea per question,
  never compound, with an answer stub directly beneath and a one-line "why
  this matters" only where the question could be misread.
- Closing catch-all: anything we didn't ask that we should know?

At Gate C1 the item is presented as "send this questionnaire", not a question
for the human to answer now.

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
- The orchestrator presents the ready `C1 Gate Items` to the human
  (Problem + Lean per item), round by round until every item is confirmed.
- Answers resolved at Gate C1 are recorded in place in `triage.md` line 2
  (`Lean: <original> → Decision: <verbatim>`), status flipped to
  `[CONFIRMED]`, and the `<!-- C1: ... -->` marker flipped to RESOLVED when
  all REQUIRED/ARCH items are confirmed.
- G2 rejections later append new `## Gate Log` entries the same way (what to
  change + why); the G3 outcome is recorded in the `verification.md` footer
  + archive note, with a pointer bullet here.

This gate is enforced by the orchestrator but must be honored even when the
skill is run directly: stop after `triage.md`.

---

# Decision Rules

### Principles

- Repository evidence over assumption. Distinguish inference from established facts (`file:line`, table/query, observed output).
- Do not treat `ramble.md` intent or proposed solution as verified truth.
- Do not invent conventions, requirements, or behavior. Mark gaps as UNCERTAINTY.
- Do not silently redesign or expand scope. Document deviations as debt.
- Scope discipline: only the task + credible downstream effects. No unrelated audits.


### Do Not Blindly Accept the Ramble

Treat `ramble.md` as description, not verified truth. Challenge when repo evidence contradicts.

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

If cause/impact unknown, say so. Do not invent certainty to complete the triage. Record uncertainties under `C1 Gate Items` with `Lean: [UNRESOLVED]`.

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

* Do not write production code or implementation plans. Do not create `prd.md`, `implan.md`, `subplan_*.md`, or gate files.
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

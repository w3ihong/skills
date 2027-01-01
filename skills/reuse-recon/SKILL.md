---
name: reuse-recon
description: Binds an implementation plan to ground-truth existing code before implementation. Finds the exemplar each task should mirror by structural signature, flags genuinely new code, and injects per-task Reuse blocks. Runs between planning and plan-evaluation in the standard lane. Writes reuse_recon.md.
---

# Reuse Recon

## Purpose

Between plan and code: bind every plan task to the existing code it should
reuse or mirror, by capability signature — not keyword grep. Prevents drift
(a second auth path, a parallel component, a raw client call that forgets
the token).

Position in the loop: **PLANNING → REUSE-RECON → PLAN-EVALUATION →
IMPLEMENTATION**. The orchestrator runs it in Lane B (standard); Lane A
skips it; Lane C runs a scoped pass only over the bug area.

## When to Use

Use when:

- `implan.md` + `subplan_*.md` exist and implementation has not started.
- The plan touches unfamiliar code or spans repos.
- A reviewer asks "what already exists for X".

Do not use when:

- The task is Lane A trivial (understood, <3 files).
- The question is upstream feasibility ("can we build X") — that is triage.
- Implementation is already done — that is validation.

## Inputs

- `docs/task/<task-name>/implan.md` and `subplan_*.md` (PLAN mode), or a
  feature description (FEATURE mode).
- Which repos are in play. Name repos/layers NOT searched explicitly —
  they are assumed gaps.

## Role and Delegation

Run as a fresh agent whenever the runtime can hand work to one. If no
fresh-agent capability exists, run inline and mark the result
`DEGRADED: single-context` (in `reuse_recon.md` when written, otherwise in the
stage's return line).

Packet: `implan.md` + `subplan_*.md` paths (or the feature description in
FEATURE mode), repos in play and repos NOT searched, repo convention file path,
and the output path(s).

Independent repos, layers, or capability groups may fan out to parallel fresh
agents, up to four at a time; they return findings and this stage merges them.
This stage is the single writer for `reuse_recon.md` and the additive `Reuse:`
lines in subplans.

Return one line: clean / N findings + artifact path (or "subplan `Reuse:` lines
only").

## Workflow

### Phase 0 — Anchor bootstrap (per repo)

Resolve the project spine first; anchor every later search to it. Adapt the
anchor list to your stack — typical anchors:

identity/auth mechanism (dependency, middleware, guard), data-model base +
model location, enum source-of-truth module (and how enums are expressed in
the DB), migration system + state/ledger, row-access/tenancy convention
(e.g. RLS policies, tenant filters), UI component directory + class/variant
utility, API clients (user-authenticated vs service-to-service). Record with
`file:line`. Emit as the doc's "Project spine" header.

### Phase 1 — Capability decomposition

Break the plan/feature into typed capabilities (role in the system), tagged
by task:

- DB: table, enum, migration, RLS policy, view, index.
- Backend: model, CRUD class, authed endpoint, service fn, worker/queue,
  prompt assembly, logging.
- Frontend: fetcher, TS type, UI primitive, render slot, API-client call,
  optimistic update.
- Cross-cutting: auth/identity, org/tenant scoping, error shape.

### Phase 2 — Signature-driven discovery

Search by structural signature anchored to Phase 0, never by name alone.
Starter catalog (example — derive your own rows from your Phase 0 anchors; the
rule ("signature, not keyword") holds on any stack):

| Capability | Example signature (adapt to your stack) |
|---|---|
| authed endpoint | route guarded by the auth dependency / middleware |
| data model | class extending the data-model base + table name |
| data-access class | class taking a DB session/connection in its constructor |
| service fn | function in services layer taking `db` + domain args |
| UI primitive | component in component dir with variants |
| authed client call | user-auth client import + request call |
| server→backend proxy | service-to-service client import |
| migration | files under migrations dir + ledger row |
| enum source | string-enum in the enum module |
| row-access policy | row-level-security policy / tenancy filter |

Grep locates; **Read confirms**. Distinguish exemplar (mirror this) from
consumer (merely uses it).

### Phase 2b — Frontend token pass (merged frontend recon)

For UI tasks, answer before JSX: color tokens (theme/config/CSS vars, actual names, no hex), typography tokens, reusable components (structural search, shared UI dir), breakpoints (exact names + px, unknown prefixes no-op), sibling patterns (≥3 nearest shells: rounding/shadow/padding), smells NOT to copy (linter-disables, `any`-casts, hardcoded values, dead markup). Delegate scans over 500 files to a fresh lookup agent; demand exact names + import paths. Emit as frontend section of `reuse_recon.md` (or 3-line `Reuse:` summary when clean): `Tokens / Typography / Components / Utilities / Breakpoints / Sibling / Smells`. Then: every color a token, every component reused/matching, every breakpoint from config.

### Phase 3 — Ground-truth confirmation

Read the top candidate(s) yourself. Ask: does this actually do what the
task needs, or only look like it? Assign confidence high/med/low. Reject
consumers masquerading as exemplars.

### Phase 4 — Divergence (neutral)

Multiple confirmed implementations → list ALL with distinguishing facts
(location, prevalence, recency). No recommendation; the developer decides.

### Phase 5 — Binding

Per capability/task:

- Rules it must satisfy (enum-not-magic-string, RLS-on-new-tables,
  SQL-not-Python-loops, design tokens, naming, pre-merge sweep).
- `🆕 NEW CODE — no exemplar, extra design care` when nothing exists.
- `⚠ PLAN CORRECTION` when ground truth contradicts a plan assumption.

### Phase 6 — Output

(a) `docs/task/<task-name>/reuse_recon.md`:

```markdown
# Reuse Recon — <task>

Repos searched: <list> · NOT searched: <list>

## Project spine

| Anchor | Where | Notes |
|---|---|---|
| ... | path:line | ... |

## Capabilities → exemplars

### <capability> — needed by <subplan/task>
- `path:line` — <shape>. confidence: high|med|low. prevalence: <n, dirs>
- Mirror this for: <what the new code copies>
- Rules: <rule>
- Flags: 🆕 NEW CODE | ⚠ PLAN CORRECTION: …

## No-exemplar capabilities (new code)

## Plan corrections
```

(b) PLAN mode only: inject one additive line per task in the subplans:

```
- **Reuse:** mirror `path:line` (<shape>, confidence high). Rules: <rule>. <🆕/⚠ if any>
```

### Phase 6b — What persists (context forward, file only if non-trivial)

The `Reuse:` line injection into the subplans is the primary output and always
happens: it carries the required context into plan-evaluation and implementation.
The standalone `reuse_recon.md` file persists only when findings are non-trivial:
a non-empty divergence catalog, any plan-correction flag, or any new-code flag.
A clean scan ("mirrors X, confidence high, no issues") stays as `Reuse:` lines
only, no file. Budget: about 400 words max per report, one line per capability.

## Constraints

- Never bind on a grep line not opened and read.
- Never collapse a divergence into a single pick.
- Never silently skip a no-match capability — flag it.
- Finds and binds only; writes no feature code (only `reuse_recon.md`
  and the additive `Reuse:` lines).

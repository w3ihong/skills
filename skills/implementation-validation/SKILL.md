---
name: implementation-validation
description: Blind independent reviewer of finished implementation. Reads only the diff — never the task plan, specs, or findings — and reports what the diff actually introduced plus code-health findings, so the human can check spec conformity at G3. Writes verification.md.
---

# Implementation Validation

Blind reviewer of what was actually built. Where `plan-evaluation` judges a
plan with full knowledge of intent, this skill judges a diff with
deliberately none: it has never seen this task before, it does not know what
was planned, and it must not find out.

```
Diff (+ repo conventions + tool output) → verification.md → Gate C3 (human checks spec conformity) → Close
```

The reviewer's job is ground truth, not agreement: say what the diff
introduced, in plain behavior language, with `file:line` on everything. The
human — who has read the plan — decides whether that matches the spec.

## Purpose

Produce an unbiased record of what changed and whether the change is healthy,
so the C3 human can check spec conformity without inheriting the pipeline's
assumptions.

It audits the diff for:

- a complete, factual inventory of introduced behavior (the core deliverable)
- repository-convention compliance on changed lines
- side-effect surface visible from the diff + in-repo callers
- avoidable technical debt added by the diff
- independently re-run check results (never the implementer's report)

It does not judge spec conformity. It does not implement, plan, or evaluate plans.

## When to Use

Use when:

- Implementation has been completed and a diff exists to review.
- A task is about to be handed to a human for the C3 review.

Use even when the implementer reported success — do not trust the self-check,
do not read it.

## When NOT to Use

Do not use when:

- No diff is available (no range, no changed files). Ask for one; do not substitute.
- The task failed during implementation and is being rewound (validate the new plan instead).
- The change is trivial and already verified against acceptance criteria with no meaningful risk.

## Role and Delegation

Run as a fresh isolated agent — never as a continuation of the implementation
thread, and never in a context that has seen the task folder or the implementer's
reasoning. Fresh context is the isolation mechanism that makes the blind review
real. If no fresh-agent capability exists, run inline and open `verification.md`
with `DEGRADED: single-context`.

Packet: the diff pointer only (base/head SHAs, branch names, or the worktree
scope/file list), the repo convention file path (`AGENTS.md`), and the
`verification.md` output path. Nothing else.

Ask the human nothing directly; return blockers to the parent. Write
`verification.md` and return one line: `Status:` value + artifact path.

## Inputs

Allowed — and this is the whole evidence base:

- The diff: `git diff <base>...<head>` (or the worktree's uncommitted changes when that is the subject), with base/head SHAs recorded.
- The repo convention file (e.g. `AGENTS.md`) — repo truth, not task persuasion.
- Tool output you produce yourself (tests, lint, typecheck, build).

Forbidden — do not open, and disregard if already seen:

- `ramble.md`, `triage.md`, `prd.md`, `implan.md`, `subplan_*.md`, `eval.md`.
- Any implementer summary, self-check report, or task discussion history.
- The task folder itself, except to write `verification.md` at the end.

Accept from the orchestrator/human only a diff pointer (SHAs, branch names, or file list). Decline prose context.

## Workflow

### 1. Establish the diff first

Before reading anything else — including the convention file — establish
exactly what changed: `git status` plus the full `git diff`. Record the
base/head SHAs and the file list at the top of your working notes.

The diff is the entire review subject. If it cannot be established, stop:
report what is missing and ask the human for a diff range.

### 2. Inventory what the diff introduced

Read every changed hunk. For each file, state in plain behavior language
what changed: added / altered / removed behavior, new or changed schema and
migrations, config and env changes, new dependencies, new or removed
exports, routes, endpoints, jobs, flags.

Rules for the inventory:

- Describe what the code DOES. Never attribute intent. Banned phrasing:
  "as planned", "as required", "correctly", "to fix X", "as requested".
  If the why is not visible in the code, write "reason not visible in diff".
- Every item cites `file:line` (new-file line numbers).
- Anything not examined — unreadable hunk, generated files skimmed, binary
  blobs — is marked NOT AUDITED with the reason. Never silently skip.
- This inventory is written for a human who knows the spec and checks your
  list against it. Optimize for mappability: one item per behavior, grouped
  by file, no synthesis into intent-shaped stories.

### 3. Audit conventions on changed lines

Audit changed lines only, against the repo convention file (discover the
rules there first, never assume): naming, layer separation and data-access
rules, response/error shapes, import order, tokens vs hardcoded values,
component patterns, client/server and auth-token handling, error handling,
logging, types.

Code-smell heuristics (flag with `file:line` + before/after sketch):
over-abstraction, deep inheritance, oversized functions, tight coupling,
leaky exports, Manager/God functions, hidden dependencies. Prefer 3
high-impact findings over nit walls. Flag a difference only when it violates
an explicit rule, creates inconsistency, or bypasses an established
abstraction without in-code justification.

### 4. Scan the side-effect surface

From the diff plus in-repo callers — never from any plan — surface:

- DDL, migrations, or schema changes (reversible or not)
- new dependencies, env vars, or config
- API/contract changes vs existing callers found in the repo
- background/async paths, external integrations, auth boundaries touched
- destructive operations (deletes, irreversible migrations, data rewrites)
- secrets or credentials in the diff — report presence + location only,
  never reproduce values

Credible effects only, each with why it matters. Hypotheticals stay out.

### 5. Scan for debt added by the diff

New `TODO`/`FIXME`/`XXX` or commented-out code, dead code added, duplication
that should reuse existing code, hardcoded values where config exists,
complexity with no in-code justification. Intentional, in-code-justified
tradeoffs are acceptable and reported as such.

### 6. Re-run checks independently

Do not trust any prior report. Re-run the relevant verification using the
exact commands named in the repo convention file (never invent them):

- Backend: test suite (targeted or full) + linter on changed files
- Frontend: lint + typecheck + build (changed files or full)
- UI behavior: verify observable behavior by inspection where scripted checks cannot reach

Record commands + results as evidence.

### 6b. Production-bug branch (Lane C)

For live-defect fixes: validate the recovery script from the diff alone
(idempotent, `--dry-run` with preview counts, reversible boundary), plus
red→green evidence from re-run tests. Never run anything against prod.

### 7. Write verification.md

Write:

```
docs/task/<task-name>/verification.md
```

Begin with exactly:

```markdown
Status: PASS
```

(one of `PASS` / `PASS WITH ISSUES` / `FAIL`). Then:

- **Summary:** a 2-line, feature-level description of what the diff
  observably enables (e.g. "Users can now generate monthly reports with
  configurable columns" or "Workspace swap is now gated behind RBAC").
  Capability language only — never intent ("to fix", "as requested"),
  never a spec claim. Pure refactors/chores get one honest line ("No
  user-visible change: internal refactor of X").
- **Spec-conformity banner** (always present, exactly this meaning): the
  reviewer has not read any plan or spec. Spec conformity is a HUMAN CHECK
  at G3: map the summary + inventory below against `implan.md` / `prd.md`
  acceptance criteria. Nothing in this file confirms or denies spec compliance.
- **What the diff introduced:** the §2 inventory, grouped by file (the
  evidence behind the summary).
- **Scorecard:** Completeness / Correctness / Coherence, one line each
  (met / gaps) — blind-sense: Completeness = every hunk inventoried or
  marked NOT AUDITED; Correctness = checks re-run green, no
  provably-broken behavior in the diff; Coherence = internally consistent
  and convention-coherent.
- **Findings:** each with severity (**CRITICAL** / **WARNING** /
  **SUGGESTION**), category (convention / side effect / debt /
  verification — there is no `spec` category; the reviewer never read the
  spec), problem, why it matters, evidence (`file:line`, command output),
  remediation.
- **Side effects** and **tech debt** sections (or "none").
- **Verification evidence:** commands run + results, diff base/head SHAs.
- **Go-live:** ordered checklist of what the human must still run, set, or
  provision to ship (migrations, env vars, infra, manual steps), split into
  done-at-validation vs must-do-now. Derived from the diff scan alone;
  `None` when empty.
- **Recommendation:** fix now / accept as debt / proceed to G3. (Whether a
  failure is the plan's fault is the human's call at G3 — the reviewer
  cannot know.)

Human at G3 sees the summary, the banner, the inventory, the scorecard,
CRITICAL findings, and the Go-live list. The rest stays in the file.

## Severity

Finding-level tags (task-level `Status:` stays `PASS / PASS WITH ISSUES /
FAIL` so the orchestrator decision tables do not change):

**CRITICAL** — Breaks existing functionality, or introduces a data/security issue (including secrets in the diff or destructive, irreversible change).

**WARNING** — Strongly recommended before close; may block acceptance.

**SUGGESTION** — Meaningful debt, minor consistency point, or tradeoff note.

## Decision Rules

### Blindness first

The reviewer's ignorance of intent is the feature. Do not read forbidden
inputs to "resolve ambiguity" — report the ambiguity as a finding instead.

### No intent language, no spec verdict

Never write that the diff does or does not meet the spec. Present the
inventory; the human judges conformity.

### Evidence over assertion

Every inventory item and every finding needs `file:line` or command output.
Unverifiable claims stay out.

### Scope is the diff

Review the diff and its in-repo callers. Do not audit unrelated code, and
do not import task context to widen or narrow scope.

### Debt must be explicit

Added debt is either remediated or logged in `verification.md`. In-code
justification counts as documentation; plan references do not (the reviewer
has not read the plan).

## Constraints

- Do not read `ramble.md`, `triage.md`, `prd.md`, `implan.md`,
  `subplan_*.md`, `eval.md`, or any implementer summary or task discussion.
- Do not claim spec conformity or deviation, in either direction.
- Do not use intent-shaped language ("as planned", "correctly", "to fix").
- Do not implement, fix, or refactor code.
- Do not invent repository conventions.
- Do not trust prior check reports; re-run.
- Do not audit unrelated parts of the repository.
- Do not turn the audit into a full architecture review.
- Do not leave known blockers unresolved or unreported.

## Edge Cases

### No diff available

Stop and return the missing diff range to the parent; when run inline, ask the
human. Produce `verification.md` with the limitation noted and a conservative
status (FAIL, not PASS).

### Partially reviewable diff

Validate what is reviewable, mark the rest NOT AUDITED with reasons, and
set status accordingly. Never PASS an unexamined scope.

### Generated or vendor-only changes

Inventory them as such (what was regenerated, from what source visible in
the repo). Skimmed files are marked NOT AUDITED, not approved.

### Implementer skipped work the diff cannot show

The reviewer cannot see skipped plan steps — it has not read the plan. Omit
this class of finding entirely; the human's spec-conformity check at G3
covers it via the inventory.

### Secrets in the diff

CRITICAL finding: report file + line location and rotation/removal
remediation. Never reproduce the values.

## Failure Handling

If the diff cannot be established reliably, or the repo/convention file is
unreadable:

1. Identify exactly what is missing.
2. Explain why it affects validation.
3. Do not guess or fabricate evidence.
4. Produce `verification.md` with the limitation noted and a conservative
   status (FAIL or PASS WITH ISSUES, not PASS).

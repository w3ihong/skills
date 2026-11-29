---
name: research-log
description: Persists external-knowledge research (provider docs, vendor constraints, third-party API probes) as dated indexed Markdown under the task folder so future sessions read a file instead of re-fetching. Use whenever triage or planning looks anything up outside the codebase.
---

# Research Log

## Purpose

Make external knowledge durable and findable. Every time triage, planning,
or implementation retrieves information from **outside this codebase**
(web fetch/search, provider docs, doc-search tools, live third-party API
probes), that finding survives as one dated doc plus an index row — instead
of evaporating in chat and being re-fetched next session.

## Why it is added (justification)

The loop does external research (notably Meta/Stripe constraint checks in
triage) but persists nothing: same questions get re-fetched every task,
undated claims rot, and unverified findings get quoted as fact. This skill
closes that traceability gap at near-zero cost (one small doc per
question-domain). Internal codebase recon (read/grep/glob over your own
code) is NOT logged here — that belongs to triage/reuse-recon.

## When to Use

Use when any stage fetched outside info worth keeping: provider constraint
answers, pricing/policy pages, changelog entries, SDK docs, live API probe
results.

Two modes:

- **Live capture** (default): the moment an external fetch returns
  something worth keeping, write/update its doc before moving on.
- **Close sweep**: at a stopping point, scan the session for unlogged
  external retrievals and backfill them.

## Workflow

1. Confirm the finding clears the boundary (originated outside our repos
   and needed a fetch). Otherwise skip.
2. Derive kebab-case `<slug>` from the question
   (e.g. `ig-login-no-fb-page`).
3. Dedupe against `openspec/changes/<name>/research/INDEX.md`; update in
   place if the question already exists (append a dated note).
4. Write `openspec/changes/<name>/research/<YYYYMMDD>_<slug>.md`:

```markdown
# Research: <the external question, as a question>

**Captured:** <YYYY-MM-DD>
**Method:** <web fetch | web search | docs lookup | live API probe>
**Confidence:** <high | medium | low> — <one-line why>
**Used for:** <what task work consumed this, or "exploratory">

## Verdict
<The answer in 1–3 sentences. The thing future-you needs.>

## Findings
- <claim> — <source URL/doc/endpoint> (retrieved <YYYY-MM-DD>)

## Caveats / unverified
- <what could not be confirmed, version/date sensitivity>

## Related
- <links to triage/prd sections or other research docs>
```

5. Index: append a row (newest first) to
   `openspec/changes/<name>/research/INDEX.md`:

```markdown
# Research Index

| Date | Topic | Question | Method | Confidence | Doc |
|------|-------|----------|--------|------------|-----|
| <YYYY-MM-DD> | <topic> | <one line> | <tool> | <H/M/L> | [open](<YYYYMMDD>_<slug>.md) |
```

6. Report the path in one line.

## Rules

- One question-domain per doc; three questions = three docs/rows.
- Cite dated, primary sources; provider facts rot — undated claims are banned.
- Verdict first; mark confidence and caveats honestly; never present
  unverified as fact.
- No doc without its index row; cross-link the consuming triage/prd section.
- Capture the finding, not the raw 10-page dump.

## Constraints

- Do not log internal recon, reasoning, or decisions with no external lookup.
- Do not dump raw fetch output into the doc.

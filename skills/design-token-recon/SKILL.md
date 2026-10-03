---
name: design-token-recon
description: Scans for existing design tokens, reusable components, and breakpoints before any UI code is written so changes reuse them instead of inventing parallels. Runs inside the standard lane before frontend implementation. Produces a short recon report consumed by reuse-recon and implementation.
---

# Design Token Recon

## Purpose

Prevent frontend drift: hardcoded hex next to tokens, duplicate components,
breakpoints that silently no-op, sibling cards with mismatched shapes.
Answer six questions **before writing JSX** so implementation is
deterministic.

## Why it is added (justification)

Token/component drift is a repeat `verification.md` failure that costs a
full implement→validate cycle each time. A 10-minute pre-implementation
scan (delegable to an Explore agent, ~400-word budget) is strictly cheaper
than a failed validation loop. This is the frontend half of `reuse-recon`
(Lane B frontend path + `reuse-recon` Phase 5 rule binding).

## When to Use

Use when the task adds or changes UI in a codebase not touched this
session, or when asked to match existing design / use tokens / follow
patterns. Runs after planning (or inside `reuse-recon` for frontend
capabilities), before implementation.

Do not use for pure logic changes, explicitly throwaway prototypes, or
codebases with no design system.

## The six recon questions

Delegate to an Explore agent for codebases over ~500 files; demand exact
names and import paths, not descriptions.

1. **Color tokens?** Read the theme definition — e.g. `tailwind.config.*`,
   `globals.css`, `tokens.*`, CSS variables, or your framework's equivalent
   (examples: `bg-brand/10`-style opacity modifiers). List actual names
   (semantic, surface). Found palette = only palette. No hex.
2. **Typography tokens?** (`text-body`, `text-caption`, … — size +
   line-height + weight together.) Using raw `text-[15px]` when a token
   exists is drift.
3. **Reusable components?** Search by structure, not just name
   (ref-forwarding, primitive re-exports, `ui/` or component dir — e.g.
   Radix wrappers). Someone's `Modal.tsx` is
   the `Dialog` sought. Extend a wrapper in one small edit rather than
   reaching past it into the primitive.
4. **Breakpoints?** Exact config names + pixel values. Unknown prefixes
   silently no-op in most utility-CSS setups — verify before use.
5. **Sibling patterns?** Read ≥3 nearest surfaces. Match card shell
   (rounding/shadow/padding) — a new card with different rounding next to
   existing ones reads as a bug.
6. **Smells NOT to copy?** Inline linter-disables, `any`-casts in error
   handling, hardcoded hex, dead commented JSX, string-joined class names
   where a class-composition helper exists, unshaped rest-spread props.
   List up front;
   "this file does X, I won't perpetuate it" is valid.

Record this repo's concrete answers in the project adapter (token files,
component conventions, data-client rules) so implementation and validation
enforce the same rules this recon discovers.

## Output

Short report, written into `reuse_recon.md` (frontend section) or atop the
frontend subplan when standalone:

```
Tokens available:    <names> (opacity modifiers confirmed/not)
Typography:          <names>
Components:          <Name at path, …; no <X> wrapper exists>
Utilities:           <cn helper path>
Breakpoints:         <name px, …>
Sibling pattern:     <shell + padding>
Smells to avoid:     <list>
```

Then write the JSX: every color a token, every component reused or matching
an existing pattern, every breakpoint prefix from the config.

Persist the report only when findings are non-trivial (missing wrapper, unknown
breakpoint, sibling mismatch, smells to avoid). A clean scan stays as a 3-line
summary in the frontend subplan's `Reuse:` block. Budget: about 400 words max.

## Anti-patterns

- JSX first, scan after (bakes in hardcoded values).
- Guessing token names (unknown classes/tokens fail silently in most setups).
- Semantic-only component search (misses structural equivalents).
- Copying a file's smells wholesale; skipping the sibling check.

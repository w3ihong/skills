---
name: frontend-ui
description: Implements frontend UI while maximizing component reuse and maintaining consistency with the project's design system.
compatibility: opencode
-----------------------

# Purpose

Implement pages and UI components that are reusable, maintainable, and visually consistent with the project's design system.

---

# When to use

Use this skill whenever implementing or modifying frontend UI, including:

* pages
* layouts
* reusable components
* forms
* dialogs
* tables
* dashboards
* navigation
* interactive UI

---

# Workflow

## 1. Understand the requirements

Review the implementation plan and identify:

* required UI
* user interactions
* responsive behavior
* accessibility requirements

---

## 2. Consume recon first, then search for existing components

Read the subplan's `Reuse:` lines (and the `reuse_recon.md` frontend section when it
exists) before scanning: they already name the exemplar components, tokens, and
breakpoints to mirror. Only scan for what recon did not cover.

When scanning, inspect (paths relative to `APP/resource-share-next/`):

```text
components/
components/ui/
```

Look for existing components that satisfy or partially satisfy the requirement.

If a suitable component exists, reuse it.

If a similar component exists, determine whether extending it improves the component library without introducing unnecessary complexity.

If extending the component is not beneficial, create a new reusable component instead.

---

## 3. Review the design system

Before implementing new UI, review:

```text
docs/design/design-system.html
```

Match the established visual language, including layout, spacing, typography, component composition, interaction patterns, and responsive behavior.

---

## 4. Use the project's design tokens

Use the design tokens defined in (resolve exact files via `PROJECT-ADAPTER.md`):

```text
APP/resource-share-next/app/globals.css
APP/resource-share-next/tailwind.config.ts
```

Always prefer existing tokens for colors, typography, spacing, borders, border radius, shadows, transitions, and other shared styling values.

Only introduce a new design token when an appropriate one does not already exist and the value is expected to be reused.

---

## 5. Build reusable components

When a new component is required:

* create it under `components/` inside `APP/resource-share-next/` (primitives in `components/ui/`)
* keep it focused on a single responsibility
* expose configuration through props (`variant`, `size`, `className`, etc.) instead of creating multiple similar components
* keep business logic outside reusable UI components whenever practical

---

## 6. Compose the page

Assemble pages by importing reusable components rather than duplicating markup.

Page-level files should primarily compose components and coordinate behavior.

---

## 7. Validate

Before completing the task, verify:

* reusable components were used where appropriate
* new components follow the design system
* design tokens were used wherever applicable
* the UI is responsive and accessible
* no unnecessary duplicate components were introduced

---

# Decision Rules

Choose the implementation approach in the following order:

1. Reuse an existing component.
2. Extend an existing component if it improves reusability.
3. Create a new reusable component.
4. Inline page-specific UI only when it is clearly not reusable.

---

# Constraints

* Do not duplicate existing reusable components.
* Do not extend shared components unless the change benefits future consumers.
* Keep reusable components generic and composable.
* Keep page files focused on composition rather than presentation.

---

# References

* `docs/design/design-system.html`
* Token files, component dirs, and verify commands: `PROJECT-ADAPTER.md` (source of truth for exact paths)
* `AGENTS.md`
* `APP/AGENTS.md`

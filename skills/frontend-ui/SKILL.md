---

name: frontend-ui
description: Implements new UI while maximizing component reuse and maintaining consistency with the project's design system.
compatibility: opencode
-----------------------

# Purpose

Implement new UI, pages, and components while preserving a consistent component architecture and visual language.

Prioritize reuse before creating new components, and ensure all newly created UI follows the project's design system.

---

# When to use

Use this skill whenever implementing:

* new pages
* new UI sections
* reusable components
* dialogs
* cards
* forms
* tables
* dashboards
* navigation
* layouts
* interactive UI elements

This skill should be used alongside an implementation plan (`implan.md`) when the task involves frontend work.

---

# Workflow

## 1. Understand the UI requirements

Review the implementation plan and identify:

* the required UI
* expected interactions
* required states
* responsive behavior
* accessibility requirements

Do not begin implementation until the UI requirements are understood.

---

## 2. Search for reusable components

Inspect:

```
app/components/
```

Look for components that already provide similar functionality or visual structure.

Consider:

* identical components
* partial matches
* layout primitives
* shared form controls
* shared display components
* existing composition patterns

Avoid creating duplicate components.

---

## 3. Determine whether an existing component should be extended

If a similar component exists, determine whether it can be safely generalized.

Only extend an existing component if doing so:

* keeps the API simple
* does not introduce unnecessary complexity
* benefits future reuse
* does not break existing consumers

Do **not** force reuse.

If adapting the existing component would make it significantly more complicated, create a new component instead.

---

## 4. Consult the design system

Before creating new UI, review:

```
docs/design/design-system.html
```

Use it as the visual source of truth for:

* spacing
* typography
* color usage
* border radius
* shadows
* layout rhythm
* component composition
* interaction patterns
* hover states
* animations
* responsive behavior

Match the established design language rather than inventing new styles.

---

## 5. Create new reusable components

If no suitable component exists:

* create a new reusable component under the appropriate directory in:

```
app/components/
```

Keep components:

* focused
* reusable
* composable
* configurable through props

Avoid embedding business logic that belongs elsewhere.

---

## 6. Compose the page

Import reusable components into the page or feature.

Prefer composition over duplication.

Page-level files should primarily orchestrate components rather than contain large amounts of presentation markup.

---

## 7. Validate consistency

Before finishing, verify that:

* existing components were reused where appropriate
* no unnecessary duplicate components were introduced
* styling matches the design system
* responsive behavior is consistent
* accessibility has been considered
* the component API is simple and reusable

---

# Decision Rules

When multiple implementation approaches exist:

1. Reuse an existing component.
2. Extend an existing reusable component.
3. Create a new reusable component.
4. Only implement page-specific UI inline if it is clearly not reusable.

Never sacrifice maintainability simply to maximize reuse.

---

# Constraints

* Do not duplicate existing reusable components.
* Do not modify shared components unless the change benefits all consumers.
* Do not introduce inconsistent styling.
* Keep page files focused on composition.
* Prefer reusable primitives over one-off implementations.
* Follow the established design system for all visual decisions.

---

# References

* `docs/design/design-system.html`
* `APP/components/`
* `AGENTS.md`
* `APP/AGENTS.md`

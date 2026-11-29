---
name: product-design
description: Creates, evolves, and maintains a distinctive product design system through creative exploration, visual prototyping, iterative critique, and codification into an AI-readable design.md.
---

# Product Design

## Purpose

Establish, evolve, and maintain a distinctive visual language for a software product. The skill covers product understanding, creative exploration, visual prototyping, critique, iteration, and codification into an authoritative `design.md` / `DESIGN.md` that another coding agent can execute without rediscovering the design direction. It must balance usability, distinctiveness, brand identity, technical feasibility, consistency, accessibility, maintainability, and implementation quality.

## When to Use

Use when:

* Creating a visual direction for a new product.
* Evolving an existing product's visual language.
* Establishing or substantially revising a project's design system.
* A feature exposes a genuine gap or contradiction in the existing design system.
* Creating representative visual prototypes to evaluate competing design directions.
* Codifying validated visual decisions into `design.md` / `DESIGN.md`.

## When NOT to Use

Do not use when:

* Implementing a UI change that clearly fits the existing design system → use the project's implementation skill.
* Changing only content, copy, or data without visual-system implications → use the relevant content/data skill.
* Fixing an isolated visual bug that does not require a design decision → use the implementation/debugging skill.
* Performing purely technical component refactoring without changing visual behavior → use the implementation skill.
* The requested change requires no new visual pattern and existing `design.md` already specifies the behavior → reuse the existing system rather than restarting exploration.

## Inputs

### Required

* Access to the project when modifying an existing product.
* The requested design outcome or problem.
* Existing `design.md` / `DESIGN.md`, if present.

### Optional

* Product description and goals.
* Target users and user problems.
* Existing UI/screenshots.
* Existing components and tokens.
* CSS/design system.
* Reference websites, products, brands, imagery, or typography.
* Desired emotional qualities.
* Technical stack and component libraries.
* Accessibility, responsive, brand, or business constraints.

### Human stops

The skill is **interactive**, not fully autonomous.

At each convergence gate:

1. Present the current understanding and concrete design alternatives.
2. Ask focused questions about preference, rejection, trade-offs, or desired changes.
3. Persist the verbatim answer in the active exploration artifact:

   * `.agent/design/<task-name>/exploration.md`
4. Continue only after the answer is recorded.

No human stop is required for mechanical validation, implementation consistency checks, or documentation updates when no design decision remains unresolved.

## Preconditions

* The project can be inspected when implementation is required.
* Existing design-system artifacts are readable.
* Representative UI can be rendered when visual validation is required.
* The implementation environment supports isolated experimentation when multiple directions are being explored.

### Task types

| Task type          | Done when                                                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| New design         | A validated visual direction has been implemented, critiqued, and codified into `design.md` / `DESIGN.md`.                                    |
| Design evolution   | Existing design decisions have been evaluated, required changes implemented, and the authoritative design system updated.                     |
| Design maintenance | The requested UI follows the authoritative design system, or a documented system gap has been resolved.                                       |
| Design exploration | Multiple materially different directions have been rendered and the user has selected or rejected them sufficiently to establish a direction. |

### Evidence rule

* Factual claims about the project must reference `file:line`, command output, or observed rendered behavior.
* Visual judgments must identify the observed UI element or screenshot evidence.
* Inferences must be labelled `Inference`.
* Unverified design decisions remain `[PROPOSED]` until validated.
* Never present an inferred token, convention, or visual rule as existing project behavior.

## Workflow

### 1. Determine operating mode

**Trigger:** The skill is invoked.

**Action:** Inspect the project and existing design artifacts. Classify the task as `NEW`, `EVOLUTION`, or `MAINTENANCE`.

**Done-signal:** The mode and supporting evidence are recorded in `.agent/design/<task-name>/exploration.md`.

**Next-on-failure:** If the project cannot be inspected, stop and request the missing project context.

---

### 2. Establish product context

**Trigger:** Operating mode is known.

**Action:** Determine the product's purpose, users, primary tasks, desired emotional qualities, differentiation, useful/undesired conventions, and technical constraints. Ask only questions whose answers materially affect design decisions.

**Done-signal:** A `Current Understanding` section exists with unresolved questions explicitly listed.

**Next-on-failure:** Ask the smallest set of blocking questions and wait at the convergence gate.

---

### 3. Inspect the existing design system

**Trigger:** An existing `design.md`, tokens, component system, or established UI exists.

**Action:** Identify reusable components, tokens, layout rules, typography, visual patterns, and contradictions between documentation and implementation.

**Done-signal:** Existing rules that constrain the requested work are listed with evidence.

**Next-on-failure:** Mark undocumented or contradictory behavior `[PROPOSED]` rather than silently treating it as authoritative.

---

### 4. Generate design territories

**Trigger:** Mode is `NEW`, or `EVOLUTION` requires a genuine new direction.

**Action:** Create multiple substantially different directions. Vary composition, visual metaphor, information density, typography, layout philosophy, surface treatment, interaction, imagery, motion, and emotional character. Do not create variants differing only by color, radius, or font.

**Done-signal:** Each direction contains concept, visual language, rationale, and risks.

**Next-on-failure:** If directions are visually superficial, regenerate them before presenting them.

---

### 5. Introduce creative variation

**Trigger:** Exploration risks converging on predictable patterns.

**Action:** Optionally introduce an external creative seed such as an unusual object, conceptual phrase, unrelated domain, visual reference, or random constraint. Use it to generate ideas, not as mandatory design rationale.

**Done-signal:** At least one resulting idea materially differs from the initial/default design vocabulary.

**Next-on-failure:** Discard the seed if it produces arbitrary or incoherent design decisions.

---

### 6. Implement representative variants

**Trigger:** Multiple design territories require visual comparison.

**Action:** Build isolated representative UI in the actual project. Implement enough of each direction to evaluate hierarchy, composition, typography, color, components, density, imagery, interaction, responsiveness, and personality.

**Done-signal:** Each candidate can be rendered and compared without silently altering production UI.

**Next-on-failure:** Reduce the prototype scope rather than implementing the whole product.

---

### 7. Converge with the user

**Trigger:** Rendered variants are available.

**Action:** Present the variants and ask focused questions that reveal preferences and rejection criteria. Convert feedback into explicit design principles. Do not mechanically combine every preferred element.

**Done-signal:** The selected direction and explicit rejected patterns are recorded in the exploration artifact.

**Next-on-failure:** If feedback conflicts, present the trade-off and ask the user to choose rather than resolving subjective conflicts silently.

---

### 8. Define the design language

**Trigger:** A direction has been selected.

**Action:** Specify the core visual concept, emotional character, hierarchy, composition, typography, color philosophy, shape language, surface language, density, imagery, iconography, motion, interaction personality, and signature elements.

**Done-signal:** The direction is expressed as concrete design rules rather than adjectives such as "modern", "clean", or "premium".

**Next-on-failure:** Identify which decisions remain `[PROPOSED]` and return to the convergence gate.

---

### 9. Implement and independently critique

**Trigger:** The design language is defined.

**Action:** Render the implementation, inspect the rendered result, identify the highest-impact weaknesses, implement only meaningful improvements, and render again.

Evaluate:

1. Composition
2. Hierarchy
3. Distinctiveness
4. Consistency
5. Typography
6. Color
7. Spacing
8. Components
9. Density
10. Imagery
11. Interaction states
12. Responsiveness
13. Accessibility
14. Unnecessary elements
15. Generic/AI-generated patterns

When an independent critic is available, provide the rendered UI and relevant references without exposing implementation rationale or previous critiques.

**Done-signal:** Major weaknesses are resolved and the rendered UI is coherent across representative screens.

**Next-on-failure:** Fix the highest-impact issue and render again. Stop if remaining differences are primarily subjective micro-adjustments.

---

### 10. Perform subtraction pass

**Trigger:** The design passes the primary visual critique.

**Action:** For each major visual element, determine whether it communicates information, improves hierarchy/usability, reinforces identity, or is stronger than its absence. Remove elements that fail these tests.

**Done-signal:** Decorative gradients, glows, redundant containers, badges, icons, borders, shadows, labels, and other non-functional decoration have either a documented purpose or been removed.

**Next-on-failure:** If removal harms hierarchy or usability, restore the element and document its purpose.

---

### 11. Codify the authoritative design system

**Trigger:** The visual direction is validated.

**Action:** Create or update the project's existing `design.md` / `DESIGN.md`. Never create a competing design-system document.

Encode actionable rules covering, where relevant:

* Visual theme and atmosphere
* Semantic color roles and states
* Typography
* Layout and spacing
* Shape language
* Elevation and surfaces
* Component styling and states
* Imagery and iconography
* Motion and interaction
* Responsive behavior
* Accessibility
* Do/Don't rules
* AI anti-patterns
* Agent implementation guidance

Use concrete values where validated. Do not invent exact values merely for completeness.

**Done-signal:** The authoritative design document contains the rules needed to reproduce the validated visual language.

**Next-on-failure:** Mark unresolved decisions `[PROPOSED]` and return to the relevant design gate.

---

### 12. Validate reproducibility

**Trigger:** `design.md` / `DESIGN.md` has been updated.

**Action:** Select representative UI or a small new component and determine whether an independent agent could implement it using only the project, design system, component system, and task requirements.

**Done-signal:** No important visual decision requires rediscovering the original exploration.

**Next-on-failure:** Add only the missing actionable rule, then repeat validation.

---

### 13. Record final state

**Trigger:** Reproducibility validation passes.

**Action:** Record the final design direction, key decisions, new rules, validation evidence, and remaining `[PROPOSED]` decisions.

**Done-signal:** `.agent/design/<task-name>/exploration.md` and the authoritative `design.md` / `DESIGN.md` agree.

**Next-on-failure:** Resolve the contradiction before declaring completion.

## Decision Rules

### High uncertainty

Use:

* `[CONFIRMED]` — directly supported by existing implementation, user decision, or validated observation.
* `[PROPOSED]` — design decision awaiting validation.
* `[INFERENCE]` — conclusion derived from available evidence.

Maintain an **Open Questions** ledger in `.agent/design/<task-name>/exploration.md`.

The user resolves subjective product/design decisions. The agent resolves implementation details when they do not alter the visual direction.

### Multiple valid approaches

Present the alternatives neutrally with their distinguishing trade-offs. The user chooses when the difference is subjective or product-specific.

### Conflicts

Use this precedence:

1. Explicit user requirement
2. Existing authoritative design system
3. Existing product/component conventions
4. Accessibility/usability requirements
5. Technical implementation constraints
6. Design convention

Document deviations from higher-precedence rules.

### Missing information

Stop and ask when the missing information changes the visual direction, user experience, or authoritative design-system rule.

Use safe defaults only for implementation details that do not materially affect those decisions.

### Existing design system

Treat `design.md` / `DESIGN.md` as authoritative. Reuse existing patterns before creating new ones. Restart creative exploration only when the requested work exposes a genuine system gap or contradiction.

## Outputs

### Primary artifact

One authoritative design-system file:

```text
/design.md
```

or:

```text
/DESIGN.md
```

using the project's established convention.

### Exploration artifact

```text
.agent/design/<task-name>/exploration.md
```

This contains the operating mode, current understanding, open questions, design directions, user decisions, rejected patterns, iteration record, and unresolved `[PROPOSED]` decisions.

### Machine-readable completion contract

The final response and exploration artifact must contain:

```text
Status: COMPLETE | BLOCKED | NEEDS_USER_DECISION
Mode: NEW | EVOLUTION | MAINTENANCE
DesignSystem: <absolute-or-project-relative-path>
Exploration: <absolute-or-project-relative-path>
Validated: true | false
OpenQuestions: <integer>
```

A downstream skill consumes:

* `Status`
* `Mode`
* `DesignSystem`
* `Validated`
* `OpenQuestions`

The implementation skill must treat `DesignSystem` as the authoritative visual contract.

### Exploration output

Use:

```markdown
## Current Understanding
...

## Open Design Questions
...

## Design Directions

### Direction A — <name>
**Concept:** ...
**Visual language:** ...
**Why it could work:** ...
**Risks:** ...

### Direction B — <name>
...

## Recommended Exploration
...
```

### Iteration output

Use:

```markdown
## Iteration <N>

### Critique
- ...

### Changes
- ...

### Remaining Issues
- ...

### Decision
continue | polish | stop
```

## Constraints

1. Do not finalize a visual direction before understanding the product sufficiently.
2. Do not create superficial design variants or copy reference products/brands.
3. Reuse existing components and tokens before introducing new visual patterns.
4. Do not add decorative elements without a documented design or functional purpose.
5. Do not claim visual quality without inspecting rendered UI.
6. Do not allow prototypes or generated assets to silently become production dependencies.
7. Never expose or commit credentials or secrets while generating or integrating assets.

## Edge Cases and Failure Handling

### Failure-mode catalog

| Failure                 | Detection signature                                                                                                                        | Response                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Generic AI aesthetic    | UI relies on familiar gradients, rounded cards, excessive glow, generic dashboards, or decorative blobs without product-specific rationale | Return to territory exploration or subtraction pass.                                      |
| Superficial variants    | Directions differ only by colors, fonts, radius, or light/dark mode                                                                        | Regenerate using composition, metaphor, density, interaction, and typography differences. |
| Premature convergence   | Only one viable direction exists before user evaluation                                                                                    | Generate materially different alternatives.                                               |
| Incoherent combination  | Preferred elements from multiple directions conflict visually                                                                              | Present the conflict and ask the user to select the stronger system.                      |
| Design-system drift     | Implementation and `design.md` specify different behavior                                                                                  | Identify the contradiction and update either implementation or design system explicitly.  |
| Decorative accumulation | New iterations continually add effects/components without improving hierarchy or usability                                                 | Run subtraction pass and remove unsupported elements.                                     |
| False polish            | Agent claims completion without rendered inspection                                                                                        | Render and critique before completion.                                                    |
| Non-reproducible system | Another agent cannot reproduce important visual decisions from `design.md`                                                                 | Add the missing actionable rules and repeat reproducibility validation.                   |

### Unable to complete

If completion is blocked:

1. Stop rather than inventing a design decision.
2. Record the blocking condition in `exploration.md`.
3. Set `Status: BLOCKED` or `Status: NEEDS_USER_DECISION`.
4. Preserve the current exploration and prototype state.
5. State the exact information, access, or decision required to continue.

Never silently promote an unvalidated exploration into the authoritative design system.

## Worked Example

### Input

A new SaaS application has no `design.md`. The user says:

> "I want the dashboard to feel technical and trustworthy, but not like another generic AI SaaS dashboard."

### Expected output excerpt

```markdown
Status: NEEDS_USER_DECISION
Mode: NEW
DesignSystem: /design.md
Exploration: .agent/design/dashboard/exploration.md
Validated: false
OpenQuestions: 2

## Design Directions

### Direction A — Instrument Panel
**Concept:** Industrial monitoring systems.
**Visual language:** Dense information hierarchy, restrained surfaces,
technical typography, strong alignment, minimal decoration.
**Why it could work:** Communicates precision and operational trust.
**Risks:** Could become overly utilitarian.

### Direction B — Technical Editorial
**Concept:** Scientific/editorial publishing systems.
**Visual language:** Strong typographic hierarchy, asymmetric composition,
generous whitespace, structured data presentation.
**Why it could work:** Creates a distinctive technical identity without
defaulting to an AI-dashboard aesthetic.
**Risks:** May reduce perceived information density.

## Open Design Questions

1. Should the dashboard prioritize operational density or editorial clarity?
2. Which existing product convention must remain recognizable?
```

After the user selects a direction and the prototype is iterated, the skill produces `/design.md` containing executable tokens, layout rules, component states, responsive behavior, accessibility requirements, and explicit Do/Don't rules.

## Version

`v1` — 2026-10-05

Future edits must increment the version and add a one-line changelog describing the behavioral change.

## Design Improvements

* **Converted phases into deterministic Trigger → Action → Done-signal → Next-on-failure steps** — prevents the skill from becoming advisory prose.
* **Added explicit operating modes** — prevents unnecessary design exploration when maintaining an established system.
* **Added human-stop gates and persistence** — makes user taste and rejection decisions durable rather than ephemeral conversation state.
* **Added `[CONFIRMED]` / `[PROPOSED]` / `[INFERENCE]` evidence states** — prevents the agent from presenting assumptions as established design rules.
* **Added machine-readable completion status** — allows a downstream implementation skill to consume the result reliably.
* **Separated exploration artifacts from the authoritative design system** — prevents unfinished experiments from contaminating `design.md`.
* **Added a reproducibility validation stage** — tests whether the design system actually works as an agent-facing contract.
* **Added a failure-mode catalog** — targets the specific ways AI-assisted design workflows tend to fail silently.
* **Added explicit maintenance behavior** — lets subsequent invocations evolve the system instead of repeatedly redesigning it.
* **Collapsed repeated visual-quality guidance into decision rules and evaluation gates** — reduces prompt size without removing the quality bar.
* **Made subtraction a formal workflow stage** — preserves the source's emphasis on intentionality rather than equating quality with visual complexity.
* **Kept `design.md` as the binding implementation contract** — preserves the original goal that another coding agent can reproduce the visual language without rediscovering the exploration.

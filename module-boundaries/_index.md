# Module Boundaries

For engineers who already know the moves — extract a hook, pull out a service, split a component — and now have to decide *when* those moves are worth making. Every boundary you draw costs an import-graph edge, a layer of indirection between you and the logic, a name that has to stay true, and two halves that can now drift apart. That cost is certain and paid immediately; the benefit — easier testing, clearer ownership, less merge conflict — is probable and conditional. "It's cleaner" is not a reason. This guide is judgment, not line-count rules: no lesson here says "split at 300 lines." It trains you to read a specific piece of code and argue, concretely, whether the split pays for itself — and it treats reversing a boundary, merging two files back together, as a legitimate, ordinary engineering move, not an admission of failure. The two poles throughout are Ben's own codebase: a service layer that got the shape right, and a 1,678-line screen that didn't — both correct responses to the pressures that produced them.

## Start here

- [Rubric](./rubric.md) — how to score a proposed or existing boundary before you commit to it.
- [Concepts](./concepts.md) — the core vocabulary (cost, seam, cohesion, drift) defined precisely.
- [High-level lesson](./high-level-lesson.md) — the one-page version of the whole argument.
- [Dictionary](./dictionary.md) — terms used across the ladder, quick lookup.
- [Tools](./tools.md) — commands and techniques (git log bucketing, import graphs, mock counting) used in the lessons.
- [Debug](./debug.md) — what a boundary going wrong actually looks like at runtime, and how to trace it back.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [A Boundary Is Not Free](./lessons/L01-cost-of-a-boundary.md) | Beginner | Name the permanent costs of any split before evaluating its benefits. |
| [Naming Is the Test](./lessons/L02-naming-is-the-test.md) | Novice | Use "can I name this precisely" as a pass/fail check for a proposed module. |
| [One Reason to Change](./lessons/L03-one-reason-to-change.md) | Novice | Classify commits by *why*, not *what*, to find real vs. fictional boundaries. |
| [The Four Shapes](./lessons/L04-four-shapes.md) | Intermediate | Sort any piece of logic into hook, component, screen, or service using two questions. |
| [Colocation](./lessons/L05-colocation.md) | Intermediate | Choose feature folders over layer folders, and know the exceptions. |
| [Extract for a Seam](./lessons/L06-extract-for-a-seam.md) | Intermediate | Justify an extraction by the test it enables, not by taste. |
| [Premature Abstraction](./lessons/L07-premature-abstraction.md) | Advanced | Apply the rule of three and tell shared knowledge from coincidental similarity. |
| [The God Component](./lessons/L08-god-component.md) | Advanced | Graph state against effects to find real seams inside an overgrown file. |
| [Boundaries Under Change](./lessons/L09-boundaries-under-change.md) | Expert | Recognize erosion symptoms and merge a stale boundary back without guilt. |
| [Designing for a Team](./lessons/L10-designing-for-a-team.md) | Master | Decide which boundary decisions are load-bearing enough to enforce or document. |

## Companion guides

- [Frontend Architecture Tradeoffs](../frontend-architecture-tradeoffs/_index.md) — the broader tradeoff space this guide's judgment calls live inside.
- [React](../react/_index.md) — the component and hook model these boundaries are drawn within.
- [React Native](../react-native/_index.md) — the platform where Ben's screen and service examples originate.
- [TypeScript](../typescript/_index.md) — the type system that makes some boundaries cheap and others expensive.
- [Code Review](../code-review/_index.md) — how to raise a boundary concern in review without bikeshedding.
- [Reading Codebases](../reading-codebases/_index.md) — finding existing boundaries and judging whether they still make sense.
- [Testing Strategy](../testing-strategy/_index.md) — the seams a good boundary creates, and what to test at each layer.
- [Domain-Driven Design](../domain-driven-design/_index.md) — a heavier-weight vocabulary for boundaries at a larger scale.
- [Design Docs & ADRs](../design-docs-adrs/_index.md) — writing down a boundary decision so it survives the person who made it.
- [Monorepos](../monorepos/_index.md) — module boundaries once they cross package lines.

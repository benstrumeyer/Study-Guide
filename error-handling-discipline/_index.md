---
title: "Error Handling as a Discipline"
type: index
tags: [resilience, error-handling, reliability, observability]
---

# Error Handling as a Discipline

Most engineers write try/catch blocks; few practice error handling as a discipline — classifying failures correctly, designing stable error contracts, deciding who owns each catch block, and containing blast radius when things go wrong anyway. This guide ladders from naming a single failure at the exact line it occurred, through boundary translation and fail-closed defaults, up to authoring a company-wide error handling standard tied to the incident feedback loop.

## Map

- [Rubric](./rubric.md) — rate yourself 1-10 across the dimensions that separate a novice from an architect
- [Concepts](./concepts.md) — the route up, rung by rung
- [Dictionary](./dictionary.md) — every term used in this guide, defined

## Lessons

1. [Naming the Beast: A Taxonomy of Errors](./lessons/L01-taxonomy-of-errors.md)
2. [The Decision at the Failure Site](./lessons/L02-decision-at-failure-site.md)
3. [Designing the Error Envelope](./lessons/L03-error-envelope-design.md)
4. [Propagate or Handle: The Rule for Every Catch Block](./lessons/L04-propagate-or-handle.md)
5. [Boundaries Are Where Errors Change Shape](./lessons/L05-boundary-translation.md)
6. [Choosing the Safe Default: Fail-Closed vs Fail-Open](./lessons/L06-fail-closed-vs-fail-open.md)
7. [No Error Dies Silently](./lessons/L07-no-error-dies-silently.md)
8. [Containing the Blast Radius](./lessons/L08-containing-blast-radius.md)
9. [Partial Failure in a Distributed World](./lessons/L09-partial-failure-distributed.md)
10. [The Architect: An Error Handling Standard for the Org](./lessons/L10-architect-org-standard.md)

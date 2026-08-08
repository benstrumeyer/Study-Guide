# Choosing a Frontend Framework: React vs Vue vs Angular

By 2026 React, Vue and Angular all reached automatic update tracking by different routes, so performance no longer decides — hiring pool, governance at team scale, ramp-up cost and the codebase you already have do.

## Thesis

For most of the last decade, framework debates were fought on performance benchmarks — virtual DOM diffing versus fine-grained reactivity, bundle size versus runtime speed. That argument is over. React's compiler, Vue's reactivity system, and Angular's signals all converged on automatic, fine-grained update tracking, and the remaining performance gaps between them are invisible outside of synthetic benchmarks. What's left to decide a real framework choice is not technical superiority but organizational fit: which framework you can actually hire for in your market, how much governance and consistency it enforces (or fails to enforce) as a team scales past a handful of engineers, how long it takes a new hire to become productive, and — often decisively — what your codebase already is and what it would cost to leave. This guide teaches how to read those constraints honestly and defend a decision on them, rather than relitigating a performance debate that no longer exists.

## Rungs

| Lesson | Title | Tier |
|---|---|---|
| L01 | The Convergence Reality: Why Performance Stopped Deciding | Foundation |
| L02 | Reading the Real Constraints Before Naming a Framework | Foundation |
| L03 | The Three Architectures, Compared Honestly | Foundation |
| L04 | Hiring Pool as an Architecture Decision | Core |
| L05 | Degrees of Freedom: Governance and Consistency at Team Scale | Core |
| L06 | Ramp-Up, the Learning Curve, and Time to Productive | Core |
| L07 | Ecosystem, Meta-Frameworks, and the Long Tail | Core |
| L08 | Migration and the Codebase You Already Have | Advanced |
| L09 | The Bakeoff, the Decision Record, and Defending It | Advanced |
| L10 | Staff-Level Judgement: When the Framework Is Not the Question | Advanced |

## Guide materials

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)
- [Tools](./tools.md)
- [Debug](./debug.md)

## Lessons

- [L01 - The Convergence Reality: Why Performance Stopped Deciding](./lessons/L01-convergence-reality.md)
- [L02 - Reading the Real Constraints Before Naming a Framework](./lessons/L02-reading-the-real-constraints.md)
- [L03 - The Three Architectures, Compared Honestly](./lessons/L03-three-architectures-honestly.md)
- [L04 - Hiring Pool as an Architecture Decision](./lessons/L04-hiring-pool-as-architecture.md)
- [L05 - Degrees of Freedom: Governance and Consistency at Team Scale](./lessons/L05-degrees-of-freedom-and-governance.md)
- [L06 - Ramp-Up, the Learning Curve, and Time to Productive](./lessons/L06-ramp-up-and-learning-curve.md)
- [L07 - Ecosystem, Meta-Frameworks, and the Long Tail](./lessons/L07-ecosystem-and-meta-frameworks.md)
- [L08 - Migration and the Codebase You Already Have](./lessons/L08-migration-and-inherited-codebase.md)
- [L09 - The Bakeoff, the Decision Record, and Defending It](./lessons/L09-decision-record-and-defense.md)
- [L10 - Staff-Level Judgement: When the Framework Is Not the Question](./lessons/L10-staff-level-judgement.md)

## Companion guides

This guide is the **decision** guide — it teaches how to choose between frameworks. These companion guides teach the frameworks themselves:

- [React](../react/_index.md)
- [Vue](../vue/_index.md)
- [Angular](../angular/_index.md)
- [Frontend Architecture Tradeoffs](../frontend-architecture-tradeoffs/_index.md)
- [Frontend Fundamentals](../frontend-fundamentals/_index.md)

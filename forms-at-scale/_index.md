# Forms at Scale

> The most-built frontend artifact done right.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Controlled Input](./lessons/L01-controlled-inputs.md) | A field's on-screen value is a projection of state: value in, onChange out, controlled vs uncontrolled. |
| 2 | [Field State Beyond the Value](./lessons/L02-field-state-dirty-touched.md) | Track dirty (changed from initial), touched (visited and left), and focused — the metadata that drives errors and autosave. |
| 3 | [Validation and the Timing of Errors](./lessons/L03-validation-timing-errors.md) | Attach validity rules and, harder, decide when to show them — validate late then eagerly, always re-check on submit, place errors by their field. |
| 4 | [Schema-Driven Validation](./lessons/L04-schema-driven-validation.md) | Lift scattered rules into one declarative schema (Zod/Yup/Valibot) and derive both validation and types from a single source via a resolver. |
| 5 | [The Trust Boundary](./lessons/L05-mirrored-client-server-validation.md) | Client validation is UX, server validation is truth — share the schema across the wire and map structured 422 errors back onto fields. |
| 6 | [Async and Dependent Fields](./lessons/L06-async-dependent-fields.md) | Server-backed validation (debounce, cancel, ignore stale) plus cross-field, conditional, and derived fields kept in the model, not the markup. |
| 7 | [Accessible Errors and Focus](./lessons/L07-accessible-errors-focus.md) | Labels, aria-invalid, aria-describedby, live-region announcements, and focus-to-first-error so keyboard and screen-reader users can operate the form. |
| 8 | [Never Lose the User's Work](./lessons/L08-never-lose-user-work.md) | Wire dirty state into debounced local + server autosave, draft recovery, and navigation guards — knowing what never to persist and how to reconcile stale drafts. |
| 9 | [Wizards, Files, and the Submission Lifecycle](./lessons/L09-wizards-files-submission.md) | A long form as a resumable multi-step wizard over one model, uploads as their own sub-transaction, and idempotent, double-submit-proof, recoverable submission. |
| 10 | [Forms at Scale](./lessons/L10-forms-at-scale-architecture.md) | Keep a 40-field form fast with field-level subscriptions and uncontrolled models, then compose schema, validation, persistence, a11y, and submission into one defensible architecture. |

# Optimistic UI & Undo

> Making apps feel instant and forgiving.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Latency Gap](./lessons/L01-the-latency-gap.md) | Between a user's action and the server's confirmation lies a gap in time, and waiting on the round-trip is a design choice — not a law — that welds felt speed to the slowest network. |
| 2 | [The Optimistic Update](./lessons/L02-the-optimistic-update.md) | Update the local UI to the expected result immediately and fire the request in the background, betting on the near-certain success that makes most mutations safe to show before they're confirmed. |
| 3 | [Rollback on Failure](./lessons/L03-rollback-on-failure.md) | Snapshot state before mutating so a failed background request can revert the UI to the truth and tell the user plainly — because the silent optimistic failure that keeps showing a success that never happened is the cardinal sin. |
| 4 | [The Mutation Lifecycle: Optimistic → Settle → Reconcile](./lessons/L04-the-mutation-lifecycle.md) | Model every mutation as optimistic (apply the guess, mark pending) → settle (server responds) → reconcile (swap the guess for the server's authoritative IDs, timestamps, and normalized values), never letting a guessed value harden into permanent state. |
| 5 | [Undo Over Confirm](./lessons/L05-undo-over-confirm.md) | Replace 'Are you sure?' with act-now-plus-a-toast-with-Undo, which is both faster (the common case pays no interruption tax) and safer (it protects the window after the action, where regret actually arrives). |
| 6 | [Destructive Actions & Grace Windows](./lessons/L06-destructive-actions-and-grace-windows.md) | Ship delete and other destructive actions with an undo window by deferring the irreversible server commit until the window closes, and reserve confirm dialogs for the truly irreversible, high-blast-radius, others-affecting exceptions. |
| 7 | [Idempotency & Duplicate Mutations](./lessons/L07-idempotency-and-duplicate-mutations.md) | Optimism, retries, double-taps, and offline replay make duplicates inevitable, so thread an idempotency key through every send and re-send to make non-idempotent operations like create-charge safe to repeat. |
| 8 | [Conflict Handling When the Server Disagrees](./lessons/L08-conflict-handling.md) | When the server disagrees because your update was based on a stale read, detect it with versions/etags and choose deliberately among last-write-wins, merge, and prompt-the-user — rebasing the user's intent onto new truth rather than silently clobbering or discarding work. |
| 9 | [Offline Queueing and the Durable Mutation Queue](./lessons/L09-offline-queueing.md) | Capture mutations into a durable, ordered queue that survives reload and replays on reconnect, composing temp-ID remapping, idempotency, and deferred conflict/rollback surfacing for the messy reality of intermittent connectivity. |
| 10 | [The Mutation Architecture and the Trust Contract](./lessons/L10-mutation-architecture-and-trust.md) | Compose optimism, lifecycle, rollback, undo, idempotency, conflict handling, and offline queueing into one mutation path with a per-action policy layer, all governed by a trust contract: never lie, never silently lose work, never double-charge. |

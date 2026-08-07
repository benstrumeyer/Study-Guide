# The Mutation Lifecycle: Optimistic → Settle → Reconcile
> Every mutation is a three-act play — apply the guess, wait for the verdict, then swap the guess for the truth — and the bug hides in the act most teams skip: reconcile.

**Tier:** 4/10 - The Mutation Lifecycle | **Lesson handle:** `the-mutation-lifecycle`

## Intuition

You've already learned two halves of this story. Lesson 2 said: don't wait for the server, show the expected result now. Lesson 3 said: if the server says no, put the UI back the way it was and tell the user. Both of those are about the edges of a mutation — its start and its failure exit.

This lesson is about the middle and the *other* exit: what happens when the server says yes.

It's tempting to think success is the easy case. You showed the optimistic result, the server confirmed it, so... nothing to do? Ship it. That instinct is where a specific, recurring bug is born: the client's guess quietly becomes the permanent record, and it is never replaced by what the server actually decided. The comment you posted keeps the temporary ID `temp-8231` forever. The "2 minutes ago" timestamp you stamped locally never updates to the server's authoritative clock. The blog post's slug, which the server rewrote to dedupe against an existing one, still shows your original guess in the URL bar until the next hard refresh.

None of these are rollback bugs — the mutation *succeeded*. They're reconciliation bugs: the guess got left in place instead of being swapped for the truth. The mutation lifecycle is the discipline that closes this gap by naming three distinct states — optimistic, settle, reconcile — and insisting that a mutation isn't "done" until the third one runs.

## What's actually happening

Think of a mutation not as a single event ("save the comment") but as a small state machine with a beginning, a waiting period, and two different endings depending on what data comes back.

**State 1 — Optimistic.** The instant the user acts, you compute the expected result and apply it to local state. Critically, you also mark it *pending* — some flag, however implemented, that says "this is a guess, not yet confirmed." This is the part that makes lesson 2's speed possible, but the pending marker is what makes lessons 3 and 4 possible. You cannot roll back or reconcile a mutation you can't distinguish from confirmed state.

**State 2 — Settle.** The request that fired in the background eventually gets an answer from the server: success or failure. "Settle" is not a UI change by itself — it's the moment truth arrives. What you do with that truth is where the mutation lifecycle forks.

**State 3a — Reconcile (on success).** This is the state most implementations shortchange. The server's response isn't just a thumbs-up; it's a payload of *authoritative values* — the real database ID, the real `created_at` timestamp normalized to server time, the real slug after dedup logic ran, computed fields like `commentCount` or `totalPrice` that only the server can calculate correctly. Reconciling means replacing every optimistic guess in local state with these authoritative values, field by field. The pending flag comes off. The temp ID is swapped for the real one, and — this matters — anything else in the client that referenced the temp ID (a cache key, a list a component is watching, an in-flight second mutation targeting "this" item) gets remapped too.

**State 3b — Rollback (on failure).** This is lesson 3's territory: revert to the pre-mutation snapshot, surface the failure. It's included here only to show it's the sibling exit off the same fork, not a separate system.

Here's the state machine as a whole:

```mermaid
stateDiagram-v2
    [*] --> Optimistic: user acts
    Optimistic --> Optimistic: apply guess to local state\nmark pending, keep snapshot
    Optimistic --> Settling: request sent
    Settling --> Reconciled: server responds 2xx
    Settling --> RolledBack: server responds error / timeout
    Reconciled --> [*]: guess replaced with\nauthoritative server values
    RolledBack --> [*]: local state reverted\nto pre-mutation snapshot
```

**Every mutation ends in exactly one of two states — reconciled or rolled back — never left "still optimistic."**

The reason this needs its own lesson, distinct from lessons 2 and 3, is that "optimistic update with rollback on failure" is a two-state mental model, and two states are not enough. Teams that only model "showing a guess" and "reverting a guess" reliably build the success path as an afterthought — usually just clearing the pending flag and leaving the guessed values in place, because the guess *looked* right when you tested it locally against a mock server that echoed back exactly what you sent. Then it ships against a real server that normalizes phone numbers, assigns real IDs, computes derived totals, or rewrites slugs — and the UI keeps showing the guess forever, silently drifting from what the database actually holds.

> **Common misconception:** "The mutation succeeded, so the optimistic value was correct — no further work needed." The mutation succeeding tells you the *operation* worked. It tells you nothing about whether your *guessed values* matched what the server actually stored. IDs, timestamps, computed fields, and anything touched by server-side normalization are guesses until reconciled, even on a 200 OK.

A concrete version of this: a task app where creating a task assigns it `id: temp-${crypto.randomUUID()}` optimistically. The create succeeds. If reconcile doesn't run, that task lives under its temp ID in the client's cache forever. Now the user tries to edit it — the edit mutation sends `PATCH /tasks/temp-a1b2c3`, which 404s, because the server never heard of that ID; it created `task_9284`. The bug report says "editing sometimes fails," and it takes real digging to trace it back to a reconcile step that was silently skipped three screens ago.

## The workflow (copy this)

1. **Define the pending marker before you write any mutation code.** Decide how "this record is optimistic" is represented — a `status: 'pending'` field, a `pendingIds: Set<string>` alongside your data, whatever fits your state layer. Every optimistic record must be identifiable as such, distinct from confirmed records, for the entire life of the mutation.

2. **On optimistic apply, snapshot + guess + mark pending, in that order.** Snapshot lets rollback work (lesson 3). The guess is your best-effort local computation of the result. Pending is the flag from step 1. Do all three atomically as one state update — don't apply the guess in one render and mark it pending in the next.

3. **Choose a temp-ID scheme up front if the mutation creates a new entity.** Use an obviously-fake, collision-proof prefix (`temp-${uuid()}`), never a real-looking ID and never a counter that could collide with a server ID. This temp ID is what reconcile will hunt for and replace.

4. **Send the request carrying enough context to reconcile later.** At minimum, the temp ID (if creating) must travel with the request or be trivially correlatable to the response, so that when the response comes back you know *which* optimistic record it settles.

5. **On success (settle → reconcile): merge, don't just unmark.**
   - Take every authoritative field the server returned and overwrite the corresponding optimistic field.
   - If a temp ID was used, replace it with the real ID everywhere it appears — the record itself, any lists/indices keyed by it, any other in-flight mutations that reference it.
   - Clear the pending flag last, after the swap, so there's never a render frame where the flag says "confirmed" but the data is still the guess.

6. **On failure (settle → rollback):** apply lesson 3 — restore the snapshot, surface the failure. Don't half-reconcile a failed mutation.

7. **Treat reconcile as mandatory even when the guess and the server value look identical.** Skipping it "because it's probably fine" is exactly how the temp-ID bug above happens — it's fine until the one time it isn't, and by then reconcile isn't in the code path to catch it.

## Produce the artifact

Take the create-comment optimistic update from lesson 2 (or your own equivalent optimistic mutation) and rewrite its success handler to do a real reconcile instead of just clearing a loading flag. Concretely, produce a short before/after pair:

- **Before:** the current success handler — likely just `comment.pending = false` or similar.
- **After:** a handler that (a) receives the server's response payload containing the real `id`, `createdAt`, and any normalized fields (e.g. `body` after profanity filtering or markdown normalization), (b) finds the optimistic record by its temp ID, (c) overwrites every field the server is authoritative on, (d) remaps the temp ID to the real ID in any place it's referenced (a `commentsByParentId` index, an "editing" draft keyed by ID, etc.), and (e) clears pending only after the swap.

Write a one-paragraph note alongside it identifying every field in your data model that the client *cannot* be trusted to guess correctly (IDs, timestamps, server-computed totals, anything normalized) versus fields the client's guess is basically guaranteed to match (e.g., the raw text the user typed, if the server doesn't transform it). That list is your reconcile checklist — anything on the "can't be trusted" side must be present in your success handler's overwrite step, or it's a latent bug.

## Pitfalls

- **Reconcile that only clears the flag.** The single most common version of this bug: `onSuccess: () => { record.pending = false }` and nothing else. It compiles, it looks done, tests pass because the mock server echoes the request back unchanged. It breaks the first time the server normalizes or assigns anything.
- **Forgetting to remap temp IDs.** The record itself gets its real ID, but a sibling data structure — a selection set, a URL param, a second in-flight mutation queued against the temp ID — doesn't get updated, and now two parts of the client disagree about what this record is called.
- **Reconciling before rollback logic has a chance to run, or vice versa** — racing two settle handlers for the same optimistic record (e.g., a slow first request and a fast retry) so that a late failure rolls back a mutation that already reconciled successfully, or a late success reconciles into state that was already rolled back. Correlate settle events to a specific mutation attempt, not just to "the record," so a stale response can't clobber a newer state.
- **Partial reconcile.** Overwriting the ID but leaving the optimistic timestamp, or vice versa. If the server response is authoritative on a field, take all of it, not a subset chosen for convenience.
- **Treating settle as synchronous with the response arriving.** If your state layer batches or the response handler does async work (e.g., another fetch) before applying reconcile, a rollback or a second mutation can slip in between "response received" and "state updated," landing on stale data. Do the reconcile state update as close to response-receipt as possible.
- **No reconcile step for mutations that don't create anything (updates/deletes).** It's easy to think reconcile is "only for creates, because that's the only time IDs are fake." But an update mutation can still have a server-computed field (an `updatedAt`, a recalculated `total`) that needs the same overwrite-the-guess treatment.

## Terms used

- **Optimistic state** — local data representing the guessed result of a mutation, applied before server confirmation.
- **Pending marker** — a flag distinguishing optimistic (unconfirmed) records from confirmed ones.
- **Settle** — the moment a mutation's request receives a definitive response (success or failure) from the server.
- **Reconcile** — the step of overwriting optimistic/guessed field values with the server's authoritative values after a successful settle.
- **Temp ID** — a client-generated placeholder identifier assigned to an optimistically-created record, to be replaced by the server's real ID during reconcile.
- **Authoritative value** — any field the server computes, normalizes, or assigns, which the client's optimistic guess cannot be trusted to match exactly.
- **Snapshot** — the pre-mutation copy of state, kept so rollback (lesson 3) can restore it on failure.

## Going deeper

- Look at how your data-fetching library (React Query, SWR, Apollo Client, RTK Query, or similar) names this concept — most have an explicit "onSuccess" or "update" callback distinct from the optimistic mutate step specifically because they expect you to reconcile there, not just toggle a loading state.
- Read your own API responses for create/update endpoints and note which fields are guaranteed to be present and authoritative versus which fields you're expected to already know client-side. That list is effectively your API's implicit reconcile contract, whether or not it's documented as one.
- The next lesson (Undo Over Confirm) builds directly on top of a mutation that reconciles correctly — an undo affordance is only trustworthy if the state it's undoing is the real, reconciled state, not a stale guess.

## Check yourself

<details><summary>Questions</summary>

1. Why is "clear the pending flag" not sufficient as a success handler, even when the mutation clearly succeeded?
2. Name three kinds of fields a server response is likely to be authoritative on, which the client's optimistic guess should not be trusted to have gotten right.
3. What's the difference between "settle" and "reconcile" — why are they two separate concepts rather than one?
4. If a mutation creates a new entity with a temp ID, what has to happen to that temp ID during reconcile, beyond updating the record itself?
5. Why must every mutation end in exactly one of "reconciled" or "rolled back," never left indefinitely "still optimistic"?

</summary>

<details><summary>Answers</summary>

1. Because success tells you the operation completed, not that your guessed values (ID, timestamp, computed fields, normalized text) match what the server actually stored. Clearing the flag without overwriting those fields leaves permanent, silently-wrong guesses in the client's state.
2. Server-assigned IDs, server timestamps (createdAt/updatedAt), and server-computed or normalized fields (totals, slugs, filtered/normalized text) — anything the server, not the client, is the source of truth for.
3. Settle is the moment the response arrives (a fact about timing); reconcile is the state-update work you do in response to a successful settle (overwriting guesses with truth). They're separate because settle can also lead to rollback instead of reconcile — settle is the fork point, reconcile is one branch.
4. Every other place in client state that references the temp ID — indices, in-flight secondary mutations, selection state, URL params — must be remapped to the real ID, or the client ends up with inconsistent references to the same record.
5. A mutation stuck "still optimistic" indefinitely means the UI is showing a guess the user can't distinguish from confirmed truth, with no snapshot-based safety net and no authoritative data — exactly the silent-lie failure mode lesson 3 named as the cardinal sin, just arrived at through a different gap.

</details>
</details>

## TL;DR

- Model every mutation as a three-state machine: **optimistic** (apply guess, mark pending) → **settle** (server responds) → **reconcile** (success) or **rollback** (failure).
- "Settle" is just the moment truth arrives — it forks into reconcile or rollback, it isn't itself a UI update.
- Reconcile means overwriting every optimistic/guessed field with the server's authoritative value — not just clearing a pending flag.
- IDs, timestamps, and server-computed/normalized fields are guesses until reconciled, even on a 200 OK.
- If a mutation created an entity with a temp ID, reconcile must remap that temp ID everywhere it's referenced, not just on the record itself.
- Correlate settle responses to a specific mutation attempt so a stale response can't clobber newer state.
- Skipping reconcile "because the guess is probably right" is how silent data drift ships — it works until the server normalizes, dedupes, or computes something you didn't anticipate.
- A mutation is only "done" once it lands in reconciled or rolled-back state — never left indefinitely optimistic.

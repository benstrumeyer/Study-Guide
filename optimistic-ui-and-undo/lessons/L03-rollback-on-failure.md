# Rollback on Failure
> Snapshot the truth before you guess, so when the guess is wrong you can put the truth back — loudly.

**Tier:** 3/10 - Rollback on Failure | **Lesson handle:** `rollback-on-failure`

## Intuition

You lend a friend your umbrella on the promise they'll return it tomorrow. That's the optimistic update from Lesson 2 — you act on the expected outcome before it's confirmed. Rollback is what happens if they don't show up: you need to remember you lent it out, notice it didn't come back, and go get an umbrella from somewhere else. What you must never do is keep telling yourself you have an umbrella when you don't, and walk into the rain.

That's the whole lesson. Optimistic UI is a bet. Every bet needs two things a casino would never skip: a record of what the table looked like before you placed it, and a plan for what happens when you lose. Most tutorials show you the win case — click, update, done. This lesson is about the loss case, because the loss case is where trust is made or destroyed.

The single failure mode this lesson exists to prevent: the UI keeps showing a success that never happened. Not "the request failed and nothing happened" — that's merely annoying. The dangerous version is the request failed and the UI *still shows the optimistic result*, because nobody wired up the part that undoes it. The user believes their message sent, their item is in the cart, their payment went through — and none of it is true. They act on that false belief. That's the cardinal sin this lesson is named to stop.

## What's actually happening

Break "rollback" into three separate obligations, because conflating them is where implementations go wrong:

**1. Snapshot — capture recoverable state before you touch anything.**

You can't revert to "the truth" unless you captured what the truth was. This has to happen *before* the optimistic mutation is applied, not after, and it has to capture enough to reconstruct the prior state exactly — not an approximation of it. If you optimistically remove item #7 from a list, the snapshot isn't "there were 8 items" — it's the actual item #7, at its actual index, with its actual fields, so it can go back exactly where it came from.

The snapshot is local and synchronous. It doesn't touch the network. It's just: read current state, keep a copy, then mutate.

**2. Detect — know unambiguously that the mutation failed.**

This sounds trivial but has real edges. A failure isn't just an HTTP 500. It's also: the request timed out and you genuinely don't know what happened server-side (see the note on ambiguous failures below), the response came back malformed, the server returned 200 but with a validation error in the body, or the client went offline mid-request. Your rollback logic needs a clear signal — "this mutation did not succeed" — and that signal has to be reliable, because rolling back a mutation that actually *did* succeed server-side creates a worse lie than the one you're trying to prevent.

**3. Revert and inform — restore the snapshot, and tell the user.**

Restoring state without informing the user is only half the job. If the cart silently goes back to 3 items with no explanation, the user thinks the app glitched, tries again, maybe gives up. The revert has to be paired with a visible, plain-language explanation: what didn't work, ideally why, and — where sensible — a retry path. Silence at this step is almost as bad as not rolling back at all, because it leaves the user confused about what's real.

> **Common misconception:** "Rollback" means catching the error and hiding the optimistic change. That's necessary but not sufficient. A rollback that reverts state but says nothing just trades one confusing lie (fake success) for one confusing silence (unexplained disappearance). The user still doesn't know what's true. Both halves — revert *and* tell — are the deliverable.

### The ambiguous-failure trap

Not every failure is clean. If a network request times out, you don't actually know whether the server received it, processed it, and the response got lost on the way back — or whether it never arrived at all. Treating a timeout as an automatic "revert now" can itself produce a lie in the other direction: you show the user their action failed and it reverted, while the server quietly completed it. Now the client and server disagree about reality, just inverted from the optimistic-failure case.

There's no silver bullet inside this lesson for that — it's the seed of idempotency (Lesson 7) and conflict handling (Lesson 8). What matters here is naming the trap: rollback logic that treats "no response" identically to "explicit failure response" is making an assumption, and that assumption should be a deliberate choice, not an accident of how the error handler was written. A defensible baseline for this lesson: treat explicit failure responses (4xx/5xx with a clear body) as safe to roll back immediately, and treat true ambiguity (timeouts, dropped connections) as needing either a status check against the server or a more cautious "pending, unresolved" UI state rather than a silent, confident rollback.

## The workflow (copy this)

```mermaid
sequenceDiagram
    actor U as User
    participant UI as UI State
    participant S as Snapshot Store
    participant Net as Network/Server

    U->>UI: Trigger mutation (e.g. delete item)
    UI->>S: Save snapshot of current state
    UI->>UI: Apply optimistic update
    UI-->>U: Show new state immediately
    UI->>Net: Send request in background

    alt Request succeeds
        Net-->>UI: 200 OK (authoritative result)
        UI->>S: Discard snapshot
        UI->>UI: Reconcile with server truth
    else Request fails
        Net-->>UI: Error / timeout
        UI->>S: Read snapshot
        UI->>UI: Revert to snapshot
        UI-->>U: Show error message + retry option
    end
```
**Takeaway: the snapshot is written before the optimistic change and only discarded after success — failure has a defined path back.**

Concretely, per mutation:

1. **Snapshot first.** Before mutating any local state, copy exactly what you're about to change — the object, its position, its relationships — into a place the rollback handler can reach. Keep it scoped to one mutation; don't share a single global snapshot across concurrent mutations or they'll clobber each other.
2. **Apply the optimistic update.** Same as Lesson 2 — mutate local state, mark it pending if your UI distinguishes pending from confirmed.
3. **Fire the request.** Background, non-blocking.
4. **On success:** discard the snapshot (it's no longer needed) and reconcile local state with whatever the server actually returned — this is where Lesson 4's lifecycle takes over.
5. **On failure:** restore the snapshot exactly, remove any "pending" markers, and surface a clear, specific message — what failed, and what the user can do about it (retry, or accept the revert).
6. **On ambiguous failure:** decide deliberately (see above) rather than defaulting to "treat like success" or "treat like failure" without thinking about which is safer for this specific action.

## Produce the artifact

Design (don't just imagine) the rollback path for one destructive-ish mutation in a project you know — archiving an email, removing a cart item, editing a comment. Write down, concretely:

1. **The snapshot shape.** What exact fields/state do you capture, and at what point in the code does the capture happen relative to the optimistic mutation? Be specific enough that someone else could implement it from your notes.
2. **The failure signal.** What server responses count as "definitely failed" vs. "ambiguous" for this specific mutation? (Hint: a delete that returns 404 on retry is ambiguous — did it already succeed?)
3. **The revert.** Write the one or two sentences the user sees when rollback happens. Not "Something went wrong" — name the action and, if you have it, the reason ("Couldn't remove **Q3 Report** from your cart — you're offline. Try again?").
4. **The escape hatch.** After a failed rollback is shown, what can the user actually do — retry, dismiss, contact support? A revert with no next step just relocates the frustration.

Ten minutes, plain text or a short table. The goal is to notice, before you code anything, whether your mental model actually has an answer for "what does the user see when this specific request fails" — most don't, until forced to write it down.

## Pitfalls

- **No snapshot at all — "rollback" by refetching.** Some implementations skip the snapshot and just re-fetch from the server on failure. This works but is slower (another round trip, defeating some of the speed win) and can itself fail (now you have two failures to handle). A local snapshot is instant and doesn't depend on the network being healthy.
- **Snapshotting after the mutation.** If you copy state *after* applying the optimistic change, you've copied the wrong thing. The snapshot must be taken from the pristine, pre-mutation state.
- **Reverting silently.** Covered above, worth repeating as its own line-item pitfall because it's the single most common shortcut: the code path exists, it correctly restores state, and nobody wired up a toast or message. From the user's perspective this is nearly indistinguishable from not rolling back at all — the fear "it might revert without me knowing" is realized either way.
- **Treating every failure as retryable, or none as retryable.** A validation error (you tried to set a negative quantity) isn't fixed by retrying the same request. A transient network error usually is. Blanket "just hit retry" buttons on non-retryable failures train users to distrust the retry button.
- **Global or shared snapshots under concurrency.** If a user fires two optimistic mutations in quick succession (delete item A, then edit item B) and both write into one shared "previous state" variable, a failure in the second can revert the first mutation's effects too. Scope snapshots per mutation, not per screen.
- **Rolling back on ambiguous failures without deciding to.** As covered above — a timeout isn't automatically a failure. Silently defaulting to "revert" on every non-200 response, including ones where you genuinely don't know the outcome, can make the UI lie in the opposite direction from the cardinal sin: showing failure when the mutation actually succeeded.
- **Losing the user's *further* changes when reverting.** If the user edited a comment optimistically, then made a second edit before the first request failed, a naive rollback might blow away the second edit too, reverting all the way to the pre-mutation snapshot instead of the last-known-good intermediate state. Know which one your revert target actually is.

## Terms used

- **Snapshot** — a captured copy of state taken immediately before an optimistic mutation is applied, used to restore that state if the mutation fails.
- **Rollback** — the act of reverting local state to a snapshot after a mutation fails, undoing the optimistic guess.
- **Ambiguous failure** — a failure signal (typically a timeout or dropped connection) where the client cannot determine whether the server actually processed the request.
- **Pending state** — a marker on optimistically-applied data indicating it hasn't yet been confirmed by the server; typically cleared on success and removed (along with the data) on rollback.
- **Reconcile** — replacing optimistic/guessed values with the server's authoritative response after success (the subject of Lesson 4; mentioned here for contrast with rollback, its failure-path counterpart).

## Going deeper

- Read how a mature client library documents its rollback/error-handling contract for mutations — for example, TanStack Query's mutation docs cover `onMutate` (where you'd snapshot), `onError` (where you'd roll back using the value returned from `onMutate`), and `onSettled`. Seeing a real API shaped around exactly these three obligations is a good way to confirm the mental model in this lesson maps onto real tools, not just theory.
- Look at how your own framework or state library distinguishes "definite failure" from "ambiguous/timeout" in its network layer — most fetch wrappers conflate them into one rejected promise by default, and it's worth knowing whether yours does before you write rollback logic that assumes otherwise.

## Check yourself

<details>
<summary>1. Why must the snapshot be taken before the optimistic mutation, not after?</summary>

Because the point of the snapshot is to preserve the pristine, pre-mutation state so it can be restored exactly if the request fails. If you capture state after the mutation has already been applied, you've captured the guessed value, not the truth — rolling back to it does nothing.
</details>

<details>
<summary>2. What's wrong with a rollback implementation that restores state correctly but shows no message to the user?</summary>

Restoring silently leaves the user without an explanation for why something they just saw (the optimistic result) has disappeared. It replaces the "fake success" lie with a different confusion — the user doesn't know what happened or what's true now. Rollback isn't complete until the user is told, plainly, what failed.
</details>

<details>
<summary>3. Why can't every network failure be treated the same way for rollback purposes?</summary>

Some failures are unambiguous (an explicit 4xx/5xx response) and safe to roll back immediately. Others are ambiguous (timeouts, dropped connections) where you don't actually know if the server processed the request. Automatically rolling back on ambiguous failures risks showing the user a failure for a mutation that actually succeeded server-side — inverting the same trust problem this lesson exists to prevent.
</details>

<details>
<summary>4. A user deletes item A, then quickly edits item B, both optimistically. The delete of item A fails. What should NOT happen, and why?</summary>

The rollback for item A's failed delete should not affect item B's edit. If snapshots are shared/global rather than scoped per-mutation, restoring item A's prior state could inadvertently revert or corrupt item B's unrelated optimistic change. Snapshots need to be scoped to the specific mutation that produced them.
</details>

## TL;DR

- Optimistic updates are bets; rollback is what happens when the bet loses — it's not optional, it's the other half of Lesson 2.
- **Snapshot before you mutate.** Capture exact pre-mutation state, scoped per mutation, before applying the optimistic change.
- **Detect failure unambiguously.** Explicit error responses are safe to roll back on; timeouts and dropped connections are ambiguous and deserve a deliberate policy, not a default.
- **Revert AND inform — both, always.** A silent revert is nearly as bad as no revert: the user needs a plain explanation of what didn't work.
- The cardinal sin this lesson prevents: a UI that keeps showing a success that never happened. Silence or missing rollback logic is how that sin actually ships.
- Don't conflate rollback with reconciliation (Lesson 4) — rollback is the failure path, reconciliation is the success path; they diverge at the same fork.
- Give the user a next step after a rollback (retry, dismiss) — a revert with no path forward just relocates the frustration.

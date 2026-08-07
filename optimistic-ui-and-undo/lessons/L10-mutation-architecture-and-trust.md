# The Mutation Architecture and the Trust Contract
> Every mutation in your app should walk the same road — optimism, lifecycle, rollback, undo, idempotency, conflict handling, offline queueing — because a mutation path that only sometimes has these properties is a mutation path users can only sometimes trust.

**Tier:** 10/10 - The Mutation Architecture | **Lesson handle:** `mutation-architecture-and-trust`

## Intuition

You've spent nine lessons building parts. An optimistic apply. A snapshot-and-rollback. A three-state lifecycle. A toast with Undo instead of a confirm dialog. An idempotency key. A conflict resolver. A durable offline queue. Each one, in isolation, is a good idea you could bolt onto a single mutation this afternoon.

The trap is treating them as a checklist you consult per-feature. "Does the delete button need undo? Sure, add a toast." "Does the checkout need idempotency? Sure, add a key." Feature by feature, ad hoc, whatever the ticket asked for. Six months later you have a codebase where some mutations roll back on failure and some don't, some are safe to retry and some will double-charge a customer, some survive a dropped connection and some silently vanish. Users can't tell which is which — and neither, really, can you, because nobody wrote down the rule.

The fix is to stop thinking about individual mutations and start thinking about *the mutation path* — one pipeline every mutation in the app flows through, with a small **policy** attached to each mutation type that says how much of the pipeline applies to it. A "toggle notification setting" and a "charge a credit card" both go through the same pipe. They just carry different policies. The pipe guarantees the *shape* of correctness; the policy tunes the *degree*.

Underneath the pipe sits something less technical and more important: a **trust contract**. Three sentences the user never reads but constantly feels the truth of. *Never lie about what happened. Never silently lose what they did. Never charge them twice.* Every mechanism in this ladder — from lesson 2's optimistic apply to lesson 9's durable queue — exists to serve one of those three sentences. The architecture is just the trust contract, compiled.

## What's actually happening

Think of the previous nine lessons as layers, each answering a different question a mutation asks on its way from "user clicked something" to "server and client agree on the truth":

| Layer | Question it answers | Lesson |
|---|---|---|
| Optimistic apply | What do we show *right now*, before the server responds? | 2 |
| Lifecycle (optimistic→settle→reconcile) | How does the guess get replaced by the authoritative answer? | 4 |
| Rollback | What happens to the UI if the guess was wrong? | 3 |
| Undo | How does the user get to change their mind, cheaply? | 5 |
| Grace window | How do we make destructive actions reversible without extra client trickery? | 6 |
| Idempotency key | What stops a retry, a double-tap, or a replay from happening twice? | 7 |
| Conflict handling | What do we do when the server's truth has moved since we last read it? | 8 |
| Offline queue | What happens when there's no network at all? | 9 |

None of these is optional in the abstract — every mutation touches "what do we show now" and "what if it fails." But not every mutation needs the full weight of every layer, and that's exactly where a checklist-brained implementation goes wrong: it either applies everything everywhere (expensive, and confusing when a settings toggle asks the user to confirm an idempotency key exists) or it applies things inconsistently by feature-team whim (dangerous, because the *user* can't see which mutations are safe).

The architectural move is to make the degree of each layer a declared **policy per mutation type**, evaluated once, not decided ad hoc by whichever engineer touches that code path next. A policy is small — five or six fields — and it's the thing a new mutation must define before it's allowed to ship:

- **Optimism**: apply immediately, or wait for the server? (Almost always: apply immediately. Exception: mutations whose optimistic guess would be actively misleading, e.g. server-computed pricing.)
- **Rollback strategy**: snapshot-and-revert, or reconcile-only? (Lesson 3 vs. lesson 4 — most mutations need both: revert on hard failure, reconcile on success.)
- **Undo window**: none, a toast-duration undo, or a confirm dialog? (Lesson 5 & 6 — confirm dialogs are the exception, reserved for irreversible, others-affecting, high-blast-radius actions.)
- **Idempotency requirement**: none (naturally idempotent, like "set status to archived"), or a key (required for anything with a side effect that isn't idempotent by nature, like "charge $40" or "send email").
- **Conflict strategy**: last-write-wins, merge, or prompt-the-user? (Lesson 8 — depends on whether losing the losing write is acceptable.)
- **Offline behavior**: queue it, or block it? (Lesson 9 — payments and other mutations with real-world side effects outside your system often shouldn't be queued blind; a stale card charge for stale cart contents is a customer service problem you don't want.)

This is the entire trick. You are not building six independent systems. You are building **one pipeline with six configuration points**, and every mutation type declares its coordinates in that six-dimensional space before it's allowed into the app. "Delete a note" and "charge a card" both pass through apply → settle → reconcile. They just answer the policy questions differently — and *that difference is visible and auditable*, not buried in whichever engineer wrote that particular button handler.

> **Common misconception:** "The architecture means every mutation needs undo, idempotency keys, conflict resolution, and offline queueing." No — the architecture means every mutation *declares* where it sits on each axis, and most axes have a cheap default (no confirm, no explicit key needed, last-write-wins, queue it) that most mutations just inherit. The expensive layers (prompt-the-user conflicts, blocking-until-online) are the exception path, reserved for mutations whose policy genuinely calls for them — payments, anything touching money or safety, anything where losing a concurrent edit is unacceptable.

Here's the shape of a single mutation moving through the pipe, with policy checks at each fork:

```mermaid
flowchart TD
    A[User action] --> B{Policy: optimistic?}
    B -->|yes| C[Apply optimistic update<br/>+ snapshot for rollback]
    B -->|no| D[Show pending state, no apply]
    C --> E{Policy: destructive +<br/>grace window?}
    D --> F
    E -->|yes| G[Start undo-window timer<br/>defer server commit]
    E -->|no| F[Attach idempotency key<br/>per policy]
    G --> H{Undo clicked?}
    H -->|yes| I[Cancel timer, revert,<br/>no request sent]
    H -->|no, window expires| F
    F --> J{Online?}
    J -->|no| K[Enqueue in durable queue<br/>per policy: queue or block]
    J -->|yes| L[Send request]
    K -.->|reconnect, replay in order| L
    L --> M{Server response}
    M -->|success| N[Reconcile: swap guess<br/>for authoritative values]
    M -->|failure, hard| O[Rollback to snapshot,<br/>tell user plainly]
    M -->|failure, conflict| P{Policy: conflict strategy}
    P -->|last-write-wins| N
    P -->|merge| Q[Apply merge, reconcile]
    P -->|prompt| R[Surface diff,<br/>let user choose]
```

**One pipe, six policy forks — every mutation walks the same road, but the road's width is set by what that mutation is.**

Notice what the diagram is really showing: rollback (lesson 3), the lifecycle (lesson 4), undo/grace windows (lessons 5–6), idempotency (lesson 7), conflicts (lesson 8), and offline queueing (lesson 9) aren't six separate systems bolted together — they're six forks in one flow, each gated by a policy lookup. The forks are cheap to evaluate. What's expensive, and what you're actually protecting against, is a codebase where one team's "delete" goes through rollback and another team's doesn't, because nobody wrote the fork down.

### The trust contract underneath

Policies answer *how*. The trust contract answers *why* — it's the invariant that every policy, however it's tuned, must never violate:

1. **Never lie.** The UI must not keep showing a state the server has rejected. This is lesson 3's whole argument, generalized: whatever the optimistic guess was, once the server disagrees, the screen has to catch up — via rollback, reconciliation, or a conflict prompt, but it has to catch up. A confirm dialog can't buy you out of this; neither can an undo window past its close.
2. **Never silently lose work.** A mutation that gets queued (lesson 9), that hits a conflict (lesson 8), or that fails outright (lesson 3) must surface that fact somewhere the user can see it — a toast, a sync-status indicator, a retry affordance. "The request vanished and nobody was told" is the failure mode every layer in this ladder exists to prevent. Silent loss is worse than a visible error, because a visible error can be fixed and a silent loss can't even be noticed.
3. **Never double-charge.** Anything with a real-world, non-idempotent side effect — money moved, email sent, inventory decremented — must be safe to retry, because in a system with optimism, retries, offline replay, and double-taps, *it will be retried*. This is lesson 7's idempotency key, elevated from "nice defensive habit" to "non-negotiable policy field" for any mutation whose side effect can't be undone by re-running it.

These three sentences are the acceptance test for the whole architecture. A new mutation type doesn't need to reinvent rollback or conflict handling from scratch — it inherits the pipe. But it does need someone to check its policy against all three sentences before it ships, because policy is where violations sneak in ("we skipped idempotency because this endpoint felt simple" is how double-charges happen).

## The workflow (copy this)

1. **Inventory every mutation type in the app.** Not every button — every distinct *kind* of write: create-note, delete-note, update-profile, charge-card, send-invite, archive-thread, etc. This list is your policy table's rows.
2. **For each mutation type, answer the six policy questions** (optimism, rollback strategy, undo window vs. confirm, idempotency requirement, conflict strategy, offline behavior). Write it down — literally, a table in code or docs, not tribal knowledge.
   - Default posture, absent a specific reason to deviate: optimistic yes, rollback-and-reconcile yes, undo-not-confirm, idempotency key on any non-idempotent side effect, last-write-wins unless losing data matters, queue-when-offline unless the side effect is externally consequential (money, irreversible real-world action).
3. **Build the pipe once**, as a single mutation-dispatch function or hook that every mutation type calls through, parameterized by that mutation's policy. Don't let individual features hand-roll their own apply/rollback/reconcile logic — that's exactly how policies drift out of sync with reality.
4. **Wire the trust-contract checks as tests, not vibes.** For every mutation type: (a) force a hard failure and assert the UI reverts and the user is told; (b) force offline-then-reconnect and assert nothing is lost and order is preserved; (c) for any mutation with a non-idempotent side effect, fire it twice with the same key and assert the effect happened once.
5. **Review new mutation types against the policy table before merge**, the same way you'd review a new API endpoint against auth requirements. "What's this mutation's idempotency policy?" should be as automatic a question as "what's its auth requirement?"
6. **Keep the policy table visible and current.** It's living documentation of what your app promises, mutation by mutation — treat a mismatch between the table and the code as a bug.

## Produce the artifact

Build the policy table for a small app — pick 5 mutation types you'd realistically have (e.g., for a notes app: create-note, delete-note, rename-note, share-note, upgrade-to-paid). For each, fill in the six columns:

| Mutation | Optimistic? | Rollback strategy | Undo/Confirm | Idempotency key? | Conflict strategy | Offline? |
|---|---|---|---|---|---|---|
| create-note | | | | | | |
| delete-note | | | | | | |
| rename-note | | | | | | |
| share-note | | | | | | |
| upgrade-to-paid | | | | | | |

Then, for `upgrade-to-paid` specifically, write two or three sentences justifying each column — this is the one row where the "default posture" from the workflow above should *not* apply uniformly (it's non-idempotent, its offline behavior probably shouldn't be silent queueing, and its conflict strategy needs thought if the user has multiple sessions open). If you can articulate why the payment row differs from the notes rows, you've internalized what this lesson is actually teaching: the architecture isn't "add all the mechanisms everywhere," it's "know which mechanism each mutation actually needs, and never skip the ones the trust contract requires."

## Pitfalls

- **Treating this as six independent features to schedule separately.** If "undo" ships this sprint and "idempotency" ships next quarter, you have months where destructive actions are undoable but duplicate-safe mutations aren't — meanwhile users experience the app as one thing, not six.
- **No policy table, just tribal knowledge.** "Oh, the payments team always adds idempotency keys, they know to do that." Knowledge that lives in one team's habits isn't policy — it's a single point of failure for the trust contract the moment that team's composition changes.
- **Applying every layer to every mutation "to be safe."** A confirm-dialog-plus-idempotency-key-plus-conflict-prompt on a checkbox toggle isn't safety, it's friction that teaches users to distrust the app's judgment about what's actually risky. Calibrated policy, not maximal policy, is the goal.
- **Building the pipe, then bypassing it under deadline pressure.** "This one mutation is special, we'll just write it directly against the API" is how the policy table stops being true. The trust contract has to be enforced by making the pipe the *only* path to a server write, not by hoping every engineer remembers to use it.
- **Forgetting the offline queue interacts with idempotency.** A queued-and-replayed mutation is a retry by definition (lesson 9's whole premise), so any mutation with `offline: queue` in its policy *must* also have an idempotency key if its side effect is non-idempotent — these two policy fields aren't independent, they compose.
- **Testing the happy path per-layer but never the composition.** Rollback tests pass, idempotency tests pass, offline tests pass — but nobody tested "go offline, make a duplicate-prone mutation twice, then reconnect" together. The trust contract breaks at the seams between layers as often as inside any one layer.

## Terms used

- **Mutation policy** — the declared configuration (optimism, rollback, undo/confirm, idempotency, conflict strategy, offline behavior) that a specific mutation type carries through the shared pipeline.
- **Trust contract** — the three invariants every mutation must uphold regardless of policy: never lie, never silently lose work, never double-charge.
- **Mutation pipe / pipeline** — the single, shared code path every mutation flows through, parameterized by policy rather than reimplemented per feature.
- **Blast radius** — how much damage a mutation does and to whom (self only, vs. shared/others-affecting) — the deciding factor in lesson 6 for when a confirm dialog is still warranted over undo.
- **Composition (of layers)** — the interaction between two policy dimensions, such as offline queueing requiring idempotency for non-idempotent effects; bugs live disproportionately at these seams.

## Going deeper

- Revisit lesson 6's confirm-vs-undo decision rule and lesson 8's three conflict strategies — both are exactly the kind of "policy dimension with a small decision table" this lesson asks you to formalize for every axis, not just those two.
- If your team uses a query/mutation library with built-in optimistic update and retry support, read its docs for how it exposes retry/dedup semantics — many frameworks give you pieces of this pipe (mutation status, rollback hooks) but leave the *policy table itself* — deciding which mutations get which behavior — as your job, not the library's.
- Look at how payment providers document idempotency keys in their API references — it's a well-worn, publicly documented instance of exactly the idempotency policy dimension from lesson 7, worth reading once so "non-idempotent side effect" stops being abstract.

## Check yourself

1. Why is a "policy per mutation type" better than either (a) applying every mechanism to every mutation or (b) letting each feature team decide independently?
2. A teammate says "we don't need an idempotency key on this mutation, it's optimistic, so retries won't matter." What's wrong with that reasoning?
3. Name the three sentences of the trust contract, and for each, name one mechanism from this ladder that exists specifically to uphold it.
4. Why does offline queueing (lesson 9) make idempotency (lesson 7) more urgent rather than less?
5. For a mutation with `offline: block` in its policy (rather than `queue`), what kind of mutation is that likely to be, and why would blind offline queueing be worse than blocking for it?

<details>
<summary>Answers</summary>

1. Applying every mechanism everywhere is expensive and adds friction to low-risk actions (confirm dialogs on checkboxes train users to ignore them); letting each team decide independently means the trust contract is only accidentally upheld, and different mutations behave inconsistently in ways users notice but can't explain. A shared pipe with per-type policy gets calibrated behavior *and* a single enforced, auditable source of truth.
2. Optimism and idempotency solve different problems. Optimism is about what the *UI shows* before the server responds. Idempotency is about what happens if the *same request reaches the server more than once* — from a manual retry, an automatic retry after a timeout, offline replay, or a double-tap. A mutation can be optimistic and still hit the server twice; without an idempotency key, a non-idempotent effect (charge, send, decrement) happens twice.
3. Never lie (mechanisms: rollback on failure [lesson 3], reconciliation [lesson 4], conflict prompts [lesson 8] — anything that keeps the UI truthful once the server's answer is known). Never silently lose work (mechanisms: durable offline queue [lesson 9], visible failure/undo-expired notifications, conflict surfacing rather than silent overwrite [lesson 8]). Never double-charge (mechanism: idempotency keys [lesson 7], especially combined with offline replay).
4. Offline queueing means a mutation may be captured, held, and replayed later — potentially after the original request already reached the server just before the connection dropped (the response was lost, not the request). Replay is structurally a retry, so any mutation eligible for offline queueing needs the same duplicate-safety an online retry would need — the queue doesn't create a new risk, it just makes an existing retry risk more likely to occur.
5. Likely a mutation with an externally consequential, hard-to-reverse side effect tied to real-world state that may have changed — the canonical example is a payment against a cart or price that could be stale by the time connectivity returns. Blind offline queueing would silently commit the user to something based on conditions they can no longer see or reconsider (violates "never lie" — the UI showed them one price/cart, the server acts on a possibly different reality later); blocking forces the mutation to happen with current, confirmed information instead.

</details>

## TL;DR

- The nine prior lessons aren't independent features — they're forks in one shared mutation pipeline, and every mutation type walks the same pipe.
- Each mutation type declares a **policy**: optimism, rollback strategy, undo-vs-confirm, idempotency requirement, conflict strategy, offline behavior — six small decisions, not six systems to rebuild per feature.
- Most mutations inherit cheap defaults (optimistic, rollback-and-reconcile, undo not confirm, last-write-wins, queue-when-offline); the expensive layers (confirm dialogs, prompt-on-conflict, block-when-offline, mandatory idempotency keys) are reserved for mutations whose policy genuinely needs them.
- Underneath every policy sits the **trust contract**: never lie, never silently lose work, never double-charge — the acceptance test for whether a mutation's chosen policy is actually correct.
- Offline queueing and idempotency compose: anything eligible for queued replay needs duplicate-safety, because replay is a retry.
- Build the pipe once; make it the *only* path to a server write, so policy can't quietly drift from what the code actually does.
- Review new mutation types against the policy table the way you'd review a new endpoint against an auth model — it's a checklist that belongs in code review, not folklore.
- Test the seams, not just the layers: offline + duplicate-prone + reconnect, together, is where bugs actually hide.
- The whole ladder, from "the latency gap" to here, is really one argument: users forgive a UI that's fast and occasionally wrong-for-a-second, as long as it's never dishonest, never careless with their work, and never careless with their money.

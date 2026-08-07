# Offline Queueing and the Durable Mutation Queue
> When the network disappears mid-session, don't freeze the app or lose the user's work — capture every mutation into a durable, ordered queue that survives reload and replays automatically when the connection comes back.

**Tier:** 9/10 - Offline Queueing | **Lesson handle:** `offline-queueing`

## Intuition

Picture a field technician filling out inspection forms on a tablet in a basement with no signal. They check boxes, add notes, mark items complete — dozens of small mutations, one after another. If your app treats "no network" as an error state, every one of those actions fails, the technician sees a wall of red toasts, and by the time they climb back upstairs to a signal they've lost track of what actually saved. That's not a UI bug, it's a trust failure: the app made promises about capturing their work that the network couldn't keep.

Now picture the same technician using a good offline-aware app. Every checkbox and note is applied to the screen instantly (you already know this move — it's the optimistic update from Lesson 2). Nothing turns red. A small, calm indicator says "3 changes pending — will sync when back online." When the elevator opens and a bar of signal appears, the pending changes quietly send themselves in the order they happened. No user action required. No re-entering anything.

The trick isn't "detect offline and disable the form." It's **decoupling the moment a mutation happens from the moment it's sent**. Everything you've learned in this ladder — optimistic apply, lifecycle, rollback, idempotency, conflict handling — already assumes some gap between "user acted" and "server confirmed." Offline queueing just stretches that gap from milliseconds to potentially hours, and adds one new requirement: the gap itself must survive a page reload, an app kill, or a phone restart. The queue has to be *durable*, not just in-memory.

## What's actually happening

An offline mutation queue is a small piece of infrastructure sitting between "user takes an action" and "request hits the server." Its job is narrow and mechanical:

1. **Capture** — every mutation, whether online or offline, first becomes a queue entry: an ordered, persisted record of intent (endpoint, payload, idempotency key, client timestamp, and any temp IDs it created or references).
2. **Persist** — the queue lives in durable client storage (IndexedDB, SQLite, a mobile app's local database — not a plain in-memory array) so a reload or crash doesn't erase pending work.
3. **Apply optimistically** — the UI updates immediately from the queue entry, exactly as in Lesson 2, regardless of whether the network is currently up.
4. **Drain in order, on connectivity** — when the client detects it's online (or already was), it walks the queue front-to-back and sends each entry, honoring dependencies between them.
5. **Reconcile and remap** — as each entry settles, the reconciliation step from Lesson 4 fires: temp IDs get swapped for real ones, and any *later* queued entries that referenced that temp ID get rewritten before they're sent.
6. **Surface exceptions later** — conflicts (Lesson 8) or hard failures (Lesson 3) that would normally interrupt the user immediately can't, because the user is offline and possibly not even looking at the screen. They get queued as *notifications to resolve when connectivity and attention both return*.

The queue is best thought of as a table, not a variable:

| Field | Purpose |
|---|---|
| `queueId` | Local, monotonically ordered — defines replay order |
| `idempotencyKey` | Threaded through to the server so retries and replays are safe (Lesson 7) |
| `endpoint` / `payload` | What to send when it's this entry's turn |
| `tempRefs` | Any temp IDs inside the payload that must be remapped before sending |
| `status` | `pending` → `sending` → `settled` \| `failed` \| `conflict` |
| `createdAt` | Client timestamp, for user-facing ordering and for tie-breaking on the server |

Three things make this genuinely harder than plain optimistic UI, and it's worth naming them up front because they're where implementations go wrong:

**Ordering and dependency.** If a user creates a new list, then adds three items to it, all four mutations happen offline. The "add item" mutations reference the list by its client-generated temp ID. When the queue drains, "create list" must go first and settle *before* the "add item" entries fire — otherwise you're sending item-creates that reference a list ID the server has never heard of. This is temp-ID remapping (touched on in Lesson 4) but now it's load-bearing: a queue that fans requests out in parallel instead of respecting dependency order will corrupt data or 404 constantly.

**Staleness compounds.** A queue entry captured five minutes into an offline session was based on server state that's now five minutes stale by the time it finally sends — and if the session was offline for an hour, that gap is an hour, during which someone else may have changed the same record. Every drained entry is a candidate for conflict handling (Lesson 8). You cannot skip conflict detection just because the queue makes replay convenient — the queue actually makes conflicts more likely, not less.

**Idempotency is not optional, it's structural.** A user might background the app mid-drain, the process might get killed after the request left the device but before the response arrived, or a flaky connection might cause the client to retry a send it wasn't sure went through. Every queue entry must carry an idempotency key from the moment it's captured (not generated fresh at send time) so that "did this actually happen or not" always has one correct, replay-safe answer.

```mermaid
stateDiagram-v2
    [*] --> Captured: user acts (online or offline)
    Captured --> Persisted: written to durable queue
    Persisted --> Applied: optimistic UI update
    Applied --> Queued: waiting for connectivity
    Queued --> Sending: online + entry's turn (deps settled)
    Sending --> Settled: server confirms
    Sending --> Conflict: server rejects (stale version)
    Sending --> Failed: server rejects (hard error)
    Sending --> Queued: network drops mid-send, requeue
    Settled --> Reconciled: swap temp IDs, remap dependents
    Conflict --> NeedsResolution: surfaced when user next attentive
    Failed --> NeedsResolution: surfaced when user next attentive
    Reconciled --> [*]
    NeedsResolution --> [*]
```
**Takeaway: a queued mutation has more places to end up than an online one — "settled" is one exit among several, and "needs resolution" is a first-class state, not an error path.**

> **Common misconception:** "Offline support" means caching data so reads work without a network. That's a real and useful thing, but it's a different problem (read-side caching) from what this lesson covers. Offline *queueing* is about writes — capturing mutations you can't send yet without losing or corrupting them. A read cache with no mutation queue still leaves your app helpless the moment the user tries to change anything offline.

> **Common misconception #2:** "We'll just retry failed requests when we come back online." Retry-on-reconnect without a persisted, ordered queue silently drops anything that happened while the tab was closed, the app was killed, or memory was cleared. Durability — surviving a full process restart — is the entire point that separates a queue from a retry loop.

## The workflow (copy this)

1. **Define what "mutation" means in your domain, precisely.** Not every state change needs to go through the queue — only ones that must eventually reach the server. Enumerate them (create item, update field, delete item, reorder, etc.) rather than routing everything through one generic bucket; different mutation types have different dependency and conflict rules.
2. **Design the queue entry shape first**, before any queueing code. At minimum: id, idempotency key, ordering key, endpoint/operation, payload, temp-ID references, status, created-at. Get this schema reviewed the way you'd review a data model — it's the contract every other piece leans on.
3. **Persist to durable storage on capture, synchronously with the optimistic apply.** The optimistic UI update and the queue write should be atomic from the user's perspective — if the write to disk fails, the optimistic update shouldn't have happened either.
4. **Build the drain loop as sequential-by-dependency, not simply sequential-by-time**, unless your domain genuinely has no cross-entry dependencies (some domains don't — independent "mark as read" toggles across different items can safely go in parallel). Where dependencies exist, model them explicitly (e.g., "entry B depends on entry A's server ID") rather than relying on array order alone.
5. **Wire idempotency keys in at capture time**, generated once, stored with the entry, and reused on every send attempt of that entry — including retries after a mid-send network drop.
6. **On each settle, run the reconciliation pass**: replace temp IDs with real ones in the settled entry's result, then scan remaining queued entries for references to that temp ID and rewrite them before they're sent.
7. **Route conflicts and hard failures to a "needs resolution" surface**, not a toast that fires while the user is asleep with the laptop closed. Show it prominently the next time the user is actively in the app — a resolution center, a banner, a badge — using the same undo/reconcile patterns from Lessons 3, 5, and 8.
8. **Show honest, low-anxiety pending-state UI**: a count of pending changes and a "will sync" indicator beats silence, and it beats an alarming error state for something that isn't actually an error yet.
9. **Test the failure modes directly**: kill the process mid-queue, reload during a drain, go offline mid-send, send the same entry twice on purpose. If these aren't reproducible in a test harness, you don't actually know your queue is durable — you're hoping.

## Produce the artifact

Design (don't fully implement) the durable mutation queue for a note-taking app where a user can be offline for an extended stretch, create new notes, edit existing notes, and delete notes, all while offline.

Produce:
1. **The queue entry schema** — every field, with a one-line reason for each.
2. **A worked trace** of one realistic offline session: user creates note A (offline), edits note A's title (offline), creates note B referencing... nothing (independent), deletes note A last (offline), then reconnects. Write out the queue's contents at capture time and the exact drain order, including how the "edit A" and "delete A" entries get their temp ID remapped or how the queue short-circuits them once it notices A was deleted before ever reaching the server.
3. **One conflict scenario**: while offline, the user edited note C's title; meanwhile a collaborator (online) also edited note C's title, and it settled on the server before the queue drains. Decide and justify what happens using the framework from Lesson 8 (last-write-wins / merge / prompt) — don't invent a new default here, choose deliberately.
4. **The pending-state UI sketch** (can be a rough wireframe description) showing what the user sees while 4 mutations are queued and what changes the instant the drain completes.

This is a design exercise, not a coding exercise — the point is to prove you can reason through dependency ordering, temp-ID remapping, and conflict surfacing on paper before any of it hits a codebase.

## Pitfalls

- **In-memory-only "queues."** An array in a JS module or a React state variable is not a queue for this purpose — a refresh empties it and the user's offline work vanishes with no trace it ever existed.
- **Parallel draining with cross-entry dependencies.** Firing all pending requests at once because "it's faster" breaks the moment entry B needs entry A's server-assigned ID. Speed matters less than correctness here — most drains happen in the background anyway.
- **Regenerating idempotency keys at send time instead of capture time.** If the key changes between the first send attempt and a retry, you've defeated the entire purpose — the server can no longer tell a retry from a new request.
- **Silently dropping entries that fail permanently** (e.g., validation errors that will never succeed no matter how many times you retry). These need a visible resolution path, not an infinite retry loop and not silent deletion — both hide the fact that intended work never happened.
- **Deleting an entity that has pending un-sent mutations queued against it**, and not detecting that the later "edit" or later mutations are now moot. Handle this at drain time: if a "delete" entry for the same entity precedes a mutation, that later mutation can often be dropped entirely rather than sent and then immediately undone.
- **Treating "back online" as instantaneous and reliable.** Flaky connections flap between online and offline rapidly; a naive `navigator.onLine` listener firing a full drain on every flicker can hammer the server or duplicate in-flight requests. Debounce reconnect detection and make the drain loop resumable, not restart-from-scratch.
- **No cap or backpressure on queue growth.** A pathological case — a user offline for days, generating hundreds of mutations — needs a sane UI story (a count, not an unreadable list) and, in extreme cases, a policy for what happens if local storage fills up.
- **Forgetting the queue itself needs migration handling.** If you ship a new payload shape for a mutation type, old queued entries from a previous app version may still be sitting on a user's device in the old shape. A durable queue outlives your deploys.

## Terms used

- **Durable queue** — a persisted, ordered list of pending mutations that survives reload, app restart, or process kill, as opposed to an in-memory buffer that doesn't.
- **Drain** — the act of walking the queue and sending its entries to the server, typically triggered by regaining connectivity.
- **Temp-ID remapping** — replacing a client-generated placeholder ID with the server's authoritative ID once a create mutation settles, and propagating that change into any dependent queued entries.
- **Dependency ordering** — the constraint that some queued mutations cannot be sent until another queued mutation they reference has settled.
- **Backpressure** — a policy for what happens when the queue grows faster than it can safely drain or store (e.g., capping size, warning the user, or refusing new mutations past a threshold).
- **Resolution surface** — the UI space (banner, badge, dedicated screen) where conflicts and hard failures from queued mutations are shown to the user once they're next attentive, rather than interrupting them mid-offline-session.

## Going deeper

- Compare this lesson's queue to the general **event sourcing** pattern (an append-only, ordered log of intents) — the queue is a client-local, ephemeral cousin of that idea: it exists only until each entry settles, then it's pruned, whereas an event-sourced system keeps the log forever as the source of truth.
- Look at how sync engines for local-first software (the kind built around CRDTs or operational transforms) handle exactly this problem at a much deeper level — merging concurrent offline edit histories rather than just replaying a linear queue. That's a heavier architecture than most apps need, but it's the natural next step once "one queue, one drain order" stops being sufficient (e.g., true multi-device concurrent editing).
- Revisit Lesson 7 (Idempotency) and Lesson 8 (Conflict Handling) side by side with this lesson — offline queueing doesn't introduce new concepts, it's the scenario where skipping either of those two stops being a minor risk and starts being close to guaranteed data loss or duplication.

## Check yourself

<details><summary>Answers</summary>

1. **Why is an in-memory array insufficient as an offline mutation queue, even if it correctly holds mutations while the tab is open?**
   Because it doesn't survive a reload, app kill, or crash — and offline sessions are exactly the scenario where those are likely (low battery, app backgrounded, browser tab discarded). A queue that isn't durable across process restarts isn't actually solving the offline problem, only the "briefly slow network" problem.

2. **A user offline creates a new project, then adds two tasks to it. Why can't the queue send all three requests in parallel the instant connectivity returns?**
   The two "add task" mutations reference the project by its client-generated temp ID, which doesn't exist on the server until the "create project" mutation settles and returns the real ID. Sending them in parallel risks the task-creates arriving with an ID the server has never seen. The create-project entry must settle first, and its temp ID must be remapped into the two task-create payloads before they're sent.

3. **Why must the idempotency key for a queued mutation be generated at capture time rather than at send time?**
   Because a single queue entry may be sent more than once (a network drop mid-request, an ambiguous response, a retry after a crash). If the key were regenerated per send attempt, the server would see each attempt as a brand-new request and could process the same intended mutation multiple times — exactly the duplication idempotency exists to prevent.

4. **The user was offline for an hour and edited a record; someone else edited the same record online during that hour and it already settled server-side by the time the queue drains. Is this a bug in the queue?**
   No — it's an ordinary conflict, the same shape as Lesson 8 describes, just made more likely because the offline gap widened the staleness window. The queue's job is to detect it (via version/etag mismatch) and route it to conflict handling, not to prevent it from ever occurring or to silently overwrite one edit with the other.

5. **What should happen to a queued "edit note title" entry if a queued "delete note" entry for the same note precedes it in the queue?**
   At drain time, the queue should recognize the note is being deleted and drop (not send) the now-moot edit, rather than sending an edit for a record about to be deleted, or sending it after the delete and creating a confusing partial state. This is a case where inspecting entry relationships at drain time — not just sending everything blindly in order — prevents wasted or nonsensical requests.

</details>

## TL;DR

- Offline queueing decouples *when a mutation happens* from *when it's sent*, stretching the optimistic-update gap from milliseconds to potentially hours.
- The queue must be **durable** (survives reload/crash/kill), not just in-memory — that durability is the entire point.
- Every queue entry needs: ordering key, idempotency key (generated at capture, reused on retries), payload, temp-ID references, and status.
- Drain in **dependency order**, not blind parallel — a mutation referencing another queued mutation's not-yet-real ID must wait for it to settle and remap.
- Reconciliation (Lesson 4) and idempotency (Lesson 7) aren't optional extras here — they're structurally required, because retries and out-of-order settlement are the normal case, not the edge case.
- Conflicts (Lesson 8) become more likely, not less, the longer a session is offline — route them to a resolution surface the user sees when next attentive, don't silently resolve or silently drop them.
- Later queued entries can become moot (e.g., an edit queued before a delete of the same record) — check entry relationships at drain time rather than sending everything blindly.
- Show honest, low-anxiety pending-state UI ("3 changes pending — will sync") instead of either silence or alarming error states.
- Test durability directly: kill the process mid-drain, reload mid-queue, double-send on purpose — don't assume it works, prove it.

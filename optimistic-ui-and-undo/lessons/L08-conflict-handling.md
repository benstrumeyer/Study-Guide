# Conflict Handling When the Server Disagrees
> Detect stale writes with versions or etags, then choose deliberately among last-write-wins, merge, and prompt-the-user — never silently clobber or discard intent.

**Tier:** 8/10 - Conflict Handling | **Lesson handle:** `conflict-handling`

## Intuition

Rollback (lesson 3) handles the case where the server rejects your mutation outright — validation failed, permission denied, the network died mid-flight. That's a clean failure. The server said no, and no means no.

Conflict is a different animal. The server doesn't reject your mutation — it *processes* it, successfully, against a version of the world that no longer exists. You told it "set the task's status to Done" based on a task you read three minutes ago. In those three minutes, a teammate renamed the task, reassigned it, and moved it to a different project. Your mutation was perfectly valid. It was just aimed at a stale target.

This is the read-modify-write race, and it is completely ordinary in any app with more than one writer — multiple tabs, multiple devices, multiple teammates, or just a slow optimistic mutation sitting in flight while a background sync quietly updates the same record. The gap between when you *read* the data to build your mutation and when the server *applies* it is real time, and real time is exactly where other people live.

The naive failure mode is silent overwrite: last write wins by default, no questions asked, no one notified. Sometimes that's fine. Often it's how you lose a paragraph someone else just wrote, or resurrect a field someone just deleted, or reassign a ticket back to the wrong person. The fix isn't "prevent conflicts" — with optimistic UI and concurrent users, you can't. The fix is to *detect* them cheaply and *resolve* them on purpose instead of by accident.

## What's actually happening

A conflict has three ingredients: a versioned resource, a stale read, and a write that assumes the read is still true.

**Versioning is what makes conflicts detectable.** Every mutable resource needs some monotonically-advancing marker — a version integer, an updated-at timestamp with sufficient precision, or an HTTP `ETag`. When you fetch the resource, you capture its current version alongside the data. When you write, you send that version back: "apply this change, but only if the resource is still at version 7." The server compares the version you sent against the version it actually holds. Match: your write applies cleanly, and the server bumps the version. Mismatch: your write is rejected, but — critically — not the same way a validation failure is rejected. It comes back with a distinct signal, usually HTTP `409 Conflict` or `412 Precondition Failed`, carrying the current server state so you have something to reconcile against.

**Without versioning, conflicts are invisible.** If your write endpoint just does an unconditional `UPDATE task SET status = 'done' WHERE id = 42`, it will happily succeed even though task 42 has moved on without you. You won't get an error. You'll get a *wrong* success — the update lands, but it silently reverts or ignores whatever the other writer did in between. This is the single most important thing to internalize: unversioned writes don't fail loudly on conflict, they succeed quietly and wrongly. Detection is not optional plumbing, it's the whole mechanism.

**Once you can detect a conflict, you have to decide what to do with it — and this is a genuine design decision, not a default you inherit from your database.** There are three broad strategies:

**Last-write-wins (LWW).** The most recent write simply overwrites, and you don't try to be clever about it. This sounds naive, but it's the *correct* choice for a large class of mutations: toggling a boolean, incrementing a like count, setting a single scalar field where "whoever touched it last" is a reasonable business rule. The trap is applying LWW to things that aren't scalar — free text, ordered lists, multi-field objects — where "last write" means silently discarding someone's paragraph or someone's list reordering because your write happened to land a beat later.

**Merge.** For structured or field-level data, you can often merge non-overlapping changes automatically. If your stale read had `{title: "old", status: "todo"}` and you only touched `status`, while the server's newer version only had `title` changed, you can apply your `status` change on top of the server's `title` change with no true collision — the two edits touch different fields. This is field-level merge, and it's tractable when mutations are already expressed as sparse patches (change only what changed) rather than whole-object overwrites. It gets much harder — approaching CRDT/OT territory — when the same field was touched by both sides, or the data is unstructured text both parties edited. Know the boundary: patch-based field merges are a reasonable thing to build yourself; real-time collaborative text merging is not something to improvise, it's a research problem with existing solved libraries.

**Prompt the user.** When the collision is genuine — both sides changed the same field, or the change is high-stakes enough that silent resolution (in either direction) is unacceptable — surface it. Show the user what they intended, what actually happened on the server, and let them choose: keep mine, take theirs, or manually reconcile. This is the most expensive option in engineering and interruption cost, so reserve it for conflicts that are both *frequent enough to matter* and *ambiguous enough that software shouldn't guess.*

The strategy is a per-field, per-mutation-type decision, not a global app setting. A single "edit task" form might use LWW for the assignee field, merge for tags, and a prompt for the description if both sides changed it.

```mermaid
flowchart TD
    A[Mutation sent with version N] --> B{Server: current version == N?}
    B -->|Yes| C[Apply write, bump to version N+1]
    B -->|No, conflict| D{What kind of field/data?}
    D -->|Independent scalar field| E[Last-write-wins: apply anyway]
    D -->|Structured, non-overlapping edits| F[Merge: combine both patches]
    D -->|Same field touched, or high stakes| G[Prompt user: mine / theirs / manual]
    G --> H[User decides, re-send with fresh version]
```
**Take-away: detection is one gate — the version check — but resolution branches three ways depending on what actually collided, not on a single global rule.**

**The trust-contract stakes here are the same ones threaded through the whole guide: never silently lose work, never lie about what happened.** LWW silently discards the loser's intent — that's an acceptable loss *only* when the loser's intent genuinely doesn't matter (a "last viewed" timestamp) or was already communicated to them via a different UI signal. Prompting is the tool for when discarding either side's work would be a lie of omission. And whichever strategy you pick, resolving a conflict is still a mutation — it needs its own idempotency key, its own optimistic-then-reconcile lifecycle, and its own rollback path if it fails. Conflict handling isn't a separate system bolted onto lessons 2-4; it's a decision point that happens right where "settle" would normally become "reconcile," except the server said "reconcile against *this*, not what you expected."

## The workflow (copy this)

1. **Fetch with a version.** Every GET that will later back a mutation returns a version marker alongside the data — `version`, `updatedAt` (with real precision), or an `ETag` header. Store it with the record, not as a global "last fetched" timestamp.
2. **Send the version with the write.** The mutation payload includes the version you read (`{ ..., ifVersion: 7 }`), or you send it as a header (`If-Match: "etag-value"`). Optimistically apply the change locally exactly as lesson 2 describes — the version check doesn't block the UI update, it just travels alongside it.
3. **Server compares and branches.** If the incoming version matches current state, apply and bump the version — a normal settle. If it doesn't match, return `409`/`412` with the server's current authoritative state attached, not just a bare error code.
4. **Client inspects the conflict payload and classifies it.** Diff what you intended to change against what the server's current state actually holds. Ask: did the other write touch the same field(s) I'm touching?
5. **Route by strategy, decided per field/mutation type in advance** — not improvised at conflict time:
   - Disjoint fields touched → merge the patches, re-send with the new version, done silently.
   - Same field, low-stakes → apply LWW, optionally toast a soft notice ("Bob also edited this — your change was kept/dropped").
   - Same field, high-stakes or ambiguous → surface a resolution UI: show both versions, let the user pick or hand-merge.
6. **Re-send the resolved mutation with the fresh version and a fresh idempotency key** (lesson 7) — this is a new mutation, not a retry of the old one, since its content may differ.
7. **Reconcile the UI to the final, server-confirmed state**, exactly as lesson 4 describes, once the resolution mutation settles.

## Produce the artifact

Model a shared task-editing conflict end to end — assignee (scalar, LWW-safe) and description (text, needs prompt-on-overlap).

```typescript
type Task = { id: string; version: number; assignee: string; description: string };

// 1. Read captures the version.
const local: Task = await fetchTask(id); // { id, version: 7, assignee: "alex", description: "..." }

// 2. User reassigns the task. Optimistic apply + versioned send.
const patch = { assignee: "jordan" };
applyOptimistically(id, patch);
const result = await sendMutation({
  taskId: id,
  ifVersion: local.version,
  patch,
  idempotencyKey: newIdempotencyKey(),
});

// 3/4. Server branches on version match.
if (result.status === "conflict") {
  const serverTask: Task = result.currentState; // version 9, someone else also edited

  // 5. Classify: did the conflicting write touch the field we touched?
  const theirsChangedAssignee = serverTask.assignee !== local.assignee;

  if (!theirsChangedAssignee) {
    // Disjoint change (they touched description, not assignee) — merge silently.
    await sendMutation({
      taskId: id,
      ifVersion: serverTask.version,
      patch: { assignee: "jordan" },
      idempotencyKey: newIdempotencyKey(),
    });
  } else {
    // Same field touched by both — this is genuinely ambiguous. Prompt.
    showConflictDialog({
      field: "assignee",
      yours: "jordan",
      theirs: serverTask.assignee,
      onResolve: async (choice) => {
        await sendMutation({
          taskId: id,
          ifVersion: serverTask.version,
          patch: { assignee: choice }, // "jordan", serverTask.assignee, or a third value they typed
          idempotencyKey: newIdempotencyKey(),
        });
      },
    });
  }
} else {
  // 7. Clean settle — reconcile as usual.
  reconcile(id, result.serverState);
}
```

The load-bearing details: `ifVersion` travels with every write: the conflict payload carries the *full current server state*, not just "409, go refetch yourself"; and the resolution — whichever branch — is sent as a brand-new mutation with a fresh idempotency key and the *server's* version, not the stale one that just failed.

## Pitfalls

- **Unconditional writes ("last request to the DB wins" by accident).** If your endpoint doesn't check a version at all, you don't have last-write-wins as a deliberate choice — you have silent data loss as an emergent property of network timing. Always version, even if your chosen resolution strategy for a given field ends up *being* LWW. The difference between "we decided LWW is fine here" and "we never checked" is the difference between a design decision and a bug.
- **Treating every conflict as prompt-worthy.** If you pop a modal for every 409, you've turned a routine race condition (which happens constantly in any multi-tab or multi-device app) into a constant interruption. Most fields, most of the time, should resolve silently via LWW or merge. Reserve prompts for genuine same-field, high-stakes collisions.
- **Conflating a conflict with a rollback.** A 409 is not the same failure as a validation error or a dropped connection (lesson 3). Don't route conflict responses through your generic rollback-and-toast-error path — that discards the user's intent entirely when merge or a quick re-send would have preserved it.
- **Retrying the exact same stale mutation.** On conflict, re-sending the identical payload with the identical stale version will just conflict again forever. The resolution must fetch or receive the new version and re-send *against* it.
- **Whole-object overwrite patches.** If your mutation always sends the entire object rather than a sparse patch of only what changed, you can't tell whether a given field's difference from the server's version was an intentional edit or just "same value it always was." Sparse patches are what make field-level merge possible at all — this is a reason to prefer them even when everything's going right.
- **Conflict UI that hides the "theirs" state.** A resolution dialog that only shows "your version" and a generic "someone else changed this" loses the exact information the user needs to decide. Show both values side by side.
- **Forgetting the resolution mutation needs its own idempotency key.** It's tempting to reuse the original key since it's "the same user intent" — but the payload has changed (different version, possibly different value), and reusing the old key against idempotency infrastructure keyed by payload hash can cause the resolution to be silently deduped away as "already processed."

> **Common misconception:** "Optimistic concurrency control (version checking) is the same thing as pessimistic locking, just implemented differently." It isn't. Locking prevents the second writer from writing at all until the first releases — it trades throughput and complexity for guaranteed non-conflict. Version checking lets both writers proceed freely and only detects the collision *after the fact*, at write time. You're not preventing the race, you're racing on purpose and catching it at the finish line. That's why it composes so well with optimistic UI: both are built on the same bet that most concurrent operations don't actually collide, so don't pay a locking tax on the common case.

## Terms used

- **Optimistic concurrency control (OCC):** detecting conflicting writes via a version check at write time, instead of preventing concurrent access with a lock.
- **Version marker:** the value used to detect staleness — an incrementing integer, a precise `updatedAt` timestamp, or an HTTP `ETag`.
- **`409 Conflict` / `412 Precondition Failed`:** HTTP status codes conventionally used to signal a version mismatch, distinct from `4xx` validation failures.
- **Stale read:** a read whose data (and version) no longer matches the server's current state by the time a mutation based on it arrives.
- **Last-write-wins (LWW):** conflict resolution by unconditionally applying the most recent write, discarding whichever write lost the race.
- **Field-level merge:** combining two conflicting patches by keeping each one's changes to the fields the other didn't touch.
- **CRDT (Conflict-free Replicated Data Type) / OT (Operational Transform):** established techniques for automatically merging concurrent edits to the same shared structure (notably collaborative text) without data loss — worth reaching for an existing library rather than reinventing when you're merging the same field, not just disjoint ones.
- **Sparse patch:** a mutation payload containing only the fields that changed, as opposed to sending the whole object back.

## Going deeper

- Read up on **HTTP conditional requests** (`If-Match`, `ETag`) — this is the standardized, transport-level version of the version-check pattern, and reusing it means less custom protocol to invent.
- Look at how collaborative editors (the category of tool, not any specific product) describe their conflict resolution approach in their public engineering writing — CRDTs and OT are the two dominant families for same-field concurrent text edits, and understanding *why* both exist (and their tradeoffs) will tell you when your problem is simple enough for field-level merge versus when you actually need one of these.
- Study your database or backend framework's built-in support for optimistic locking (many ORMs have a `version` column convention baked in) before building version-checking from scratch — it's a well-trodden path.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why doesn't an unversioned write "fail" when it hits a conflict — what does it do instead?**
   It succeeds, applying the write against whatever the server currently holds, silently discarding or ignoring whatever change happened in between. No error, no signal — just a wrong-but-successful outcome.

2. **A user toggles a "watching" boolean on an issue while a teammate does the same a second later. Which resolution strategy fits, and why is prompting the user overkill here?**
   Last-write-wins. It's a low-stakes scalar field where "whoever touched it last" is a defensible outcome, and interrupting either user to ask "keep yours or theirs?" over a boolean toggle is a worse experience than just picking one.

3. **Two users edit the same task: one changes the assignee, the other changes the description. Should this conflict resolve automatically, and how?**
   Yes — via field-level merge. The two edits touch disjoint fields, so both patches can be applied on top of the current server state with no ambiguity about intent, and no need to interrupt anyone.

4. **What critical piece of information must a conflict response (409/412) carry that a plain error response doesn't need to?**
   The server's current authoritative state for the resource — without it, the client has no way to diff its intended change against what actually happened, and can't decide between merge, LWW, or prompting.

5. **Why can't you just retry a conflicting mutation with the same payload and version until it succeeds?**
   The version you're sending is already known to be stale — resending it unchanged will conflict again indefinitely. Resolution requires fetching or receiving the current version and re-sending the mutation (with a fresh idempotency key) against that new version.

</details>

## TL;DR

- A conflict is a mutation that *succeeds* against a version of the world that no longer exists — different failure mode from rollback's outright rejection.
- Detection requires a version marker (integer, precise timestamp, or `ETag`) sent with every write and checked server-side; without it, conflicts resolve silently and wrongly by default.
- On mismatch, the server returns a distinct signal (`409`/`412`) carrying its current authoritative state — not just a bare error.
- Resolution is a deliberate, per-field decision among three strategies: last-write-wins (independent scalars), merge (disjoint structured edits), or prompt-the-user (same-field or high-stakes collisions).
- Prompting is expensive — reserve it for genuinely ambiguous, same-field, high-stakes collisions, not every routine race.
- Sparse patches (only changed fields) are what make field-level merge tractable at all.
- The resolution is itself a new mutation: fresh idempotency key, the server's fresh version, then reconcile as usual.
- Same-field concurrent text edits are a solved-elsewhere problem (CRDT/OT) — don't improvise that merge by hand.
- The governing rule is the trust contract from the top of the ladder: never silently discard the loser's intent when it actually mattered.

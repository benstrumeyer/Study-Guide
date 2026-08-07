# Optimistic UI & Undo: Debugging at Staff Level

> How the seam between click and confirmation breaks — and the ordered moves that corner a lie on the screen before it becomes a lost order or a double charge.

Debugging this domain is unlike debugging a function, because the bug rarely lives in one place. The symptom is always the same shape — *the screen and the server disagree* — but the cause is spread across three phases, two stores of truth, and a network you don't control. A staff engineer's edge here is not cleverness; it's a *sequence*. You resist the urge to read code and instead locate which phase lied, on which side of the client/server split, before you form a single hypothesis. This page is that discipline: the failure taxonomy specific to optimism and undo, the first-fifteen-minutes triage order and why that order, how to bisect a gap you can't see, the nightmare bugs and how each one is cornered, the false trails that waste afternoons, and when a staff engineer stops root-causing and stabilizes instead.

---

## How this layer fails

The failure modes here are specific, and naming them precisely is half the fix:

- **The silent optimistic failure** — the cardinal sin. The request failed; the UI kept showing success. The user built on a falsehood — believed the message sent, the file saved — and discovers the truth much later, in a worse context. This is the failure that destroys trust, because it teaches the user your checkmarks mean nothing.
- **The un-reconciled guess (hardened value)** — the request *succeeded*, but you never swapped your placeholder for the server's authoritative truth. A temp ID leaks into a later request or a URL; a guessed timestamp sorts a row wrong; a guessed count drifts from the server's. The bet was won and the app is *still* subtly lying.
- **The visible reconcile (flicker/jump)** — the swap happens, but it happens *on screen*: the value flashes the guess, then snaps to truth. Not a lie, but a tell that the machinery is showing through.
- **The lost rollback** — you snapshotted the wrong state, or snapshotted after mutating, so the revert restores something that isn't the pre-action truth. Failure is handled, but handled to the wrong place.
- **The duplicate** — a retry, double-tap, or partial-flush replay produced two effects where the user intended one: two comments, two charges, a counter bumped twice. The signature of missing or defeated idempotency.
- **The silent clobber / silent discard** — a conflict the server should have caught went through as last-write-wins by accident, silently eating someone else's edit; or the user's own change was silently thrown away on conflict. Both destroy work while telling no one.
- **The grace-window misfire** — the irreversible commit fires early (before the undo window closed), late (the user retried into a limbo state), or on the wrong trigger (navigate-away committed something Undo should have caught).
- **The stranded queue mutation** — an offline mutation that failed or conflicted on replay *after the user moved on*, with no live interaction to surface into, so it sits failed and invisible.

Notice the through-line: almost none of these are crashes. They are *disagreements* that the app fails to notice, resolve, or confess. That is why they survive testing on a fast network and why they demand a phase-locating discipline rather than a stack trace.

---

## The triage sequence — the first fifteen minutes

The order matters because each step cuts the search space for the next. Rushing to code skips the cuts.

**First: reproduce with the gap widened.** Turn on network throttling before you do anything else. On a fast connection most of these bugs are invisible — the latency gap is too small to see the pending state, the flicker, or the race. Widening the gap is what makes the failure *observable*, and an observable failure is 80% cornered. If you can't reproduce even throttled, suspect a conflict or a lost-response condition and move to fault injection.

**Second: locate the phase — optimistic, settle, or reconcile.** Open the Network tab and ask one question: did the request go out, and what did it return? Three branches, three different bugs:
- *No request, but the screen changed* → the bug is in the **optimistic** phase or the send. The UI is a lie because nothing was ever dispatched.
- *Request returned an error, screen still shows success* → **silent optimistic failure**. Your rollback never fired. This is the cardinal sin and it jumps the queue on severity.
- *Request returned success, screen still shows the guess* → **reconcile** bug. The truth arrived; you didn't absorb it.

You do this second, before reading any component code, because it eliminates two-thirds of the codebase in thirty seconds. A reconcile bug and a rollback bug live in completely different code; the Network tab tells you which before you've formed a theory.

**Third: confirm which store holds the wrong value.** Open the state inspector. The Network tab told you what the server *said*; the inspector tells you what the client *believes*. If the server sent truth and the client still holds the guess, the defect is between them — a reconcile that no-op'd. If the client already holds truth but the screen shows the guess, the defect is downstream in rendering, not in the mutation at all. This step decides whether you're debugging the mutation layer or the view layer, and those are different afternoons.

Only after these three cuts — gap widened, phase located, store confirmed — do you read code. By then you're reading *one* file, not searching the whole flow.

---

## Localizing the fault — bisection in a domain you can't step through

You can't set a breakpoint on "the network was slow." So you bisect along the axes this domain actually has:

- **Bisect the lifecycle.** The three phases are a natural three-way cut. Force the mutation and observe: does it apply optimistically (phase 1 fine), does it settle (phase 2 fine), does it reconcile to truth (phase 3)? The first phase that misbehaves is your fault's home. This turns "the mutation is broken" into "the reconcile is broken," a 3x cut for free.
- **Bisect the client/server split.** The Network tab is the membrane. Everything the server returned correctly but the client shows wrong is a *client* bug; everything the client sent correctly but the server processed wrong is a *server* bug. One glance at request-out versus response-in versus screen-state assigns the whole bug to one side.
- **Bisect by forcing the failure instead of waiting for it.** For rollback, conflict, and duplicate bugs, don't wait for the flaky condition — inject it. Force *this* request to fail and watch whether rollback fires; force a stale version and watch whether the conflict is detected; replay a committed mutation and watch whether the key dedups. Injection converts a probabilistic bug into a deterministic one, which is the whole game.
- **Bisect the queue by draining one mutation at a time.** For offline corruption, stop the queue and replay entries singly. The entry whose replay produces the wrong server state — or references an ID that doesn't exist yet — is your ordering-or-remapping fault. Draining in bulk hides which intent broke; draining singly names it.
- **Bisect time.** For grace-window and timestamp bugs, shrink or lengthen the window deliberately and watch the commit trigger move. If the commit fires on navigate-away regardless of window length, your trigger is wrong, not your duration.

---

## The hard bugs

**The lost-response duplicate (the phantom retry).** The server received the request, did the work, and then its response died on the way back. The client, hearing nothing, retries — and now there are two charges. This is a heisenbug of the worst kind: everything worked, and *because* it worked you got a duplicate. You corner it not by reproducing the network glitch but by *proving the key path*. Inject a lost-response condition, replay the operation, and read the idempotency-key trace: same key on both attempts means the server should have deduped, so your bug is a too-short dedup window or a dedup that isn't consulted; different keys means the client regenerated the key per attempt, defeating the whole mechanism. You never chase the network — you make the retry deterministic and interrogate the key.

**The stale-read conflict that clobbers.** Two clients loaded the same document; both edited; the second write silently overwrote the first because no version check guarded it. The victim never knows their work vanished, and neither does your error log — nothing *failed*. This is the hardest bug to even *detect*, because there's no exception, no red, no ticket until someone notices their paragraph is gone. You corner it by adding the detection you lacked: version/etag on the read, rejection on the write when the version moved, and then telemetry on the conflict rate. The fix isn't the merge strategy; the fix is making the conflict *visible* at all, after which choosing last-write-wins vs merge vs prompt is a design decision instead of an accident.

**The temp-ID leak.** You invented a temporary ID for an optimistic create; before the server assigned the real one, something *used* the temp ID — a follow-up edit, a navigation, a second mutation that references the first. On a fast network the reconcile lands before anything reads the temp ID and the bug hides; under latency or offline replay, the reference fires against an ID the server never knew. You corner it by widening the gap (throttle or offline) so the window between guess and reconcile is long enough for the leak to happen every time, then tracing which reader consumed the temp ID before reconcile. This is fundamentally a *race between the reconcile and the next reader*, and slowing the reconcile down is how you make the race reliably lose.

**The grace-window commit that escapes.** The user hit delete, the window opened, and then they navigated away / closed the tab / hit delete on a second item — and the irreversible commit fired when it shouldn't have, or failed to fire when it should. These live at the edges of the window's lifecycle, exactly the moments normal testing doesn't cover because the tester waits politely for the toast. You corner it by persistently logging every commit trigger with its cause, then deliberately interrupting the window every way a user can — navigate, close, re-delete, background the tab — and reading which trigger fired. The bug is almost always an implicit commit-on-teardown you didn't know you had.

**The stranded offline failure.** A mutation queued an hour ago fails or conflicts on replay, but the user left that screen long ago and there's no live interaction to roll back into — so it fails into the void. You corner it by treating *failed-on-replay* as a distinct, first-class state in the queue inspector, separate from healthy-pending, and asserting that reaching it triggers app-wide surfacing (a persistent indicator, not a transient toast the user already missed). The bug is usually that failed and pending were the same state, so the failure was indistinguishable from "still waiting."

---

## False trails

- **"It's a network problem."** The network is the *trigger*, almost never the *bug*. Slow and flaky networks are the normal operating condition you were supposed to design for; blaming them is blaming gravity. The bug is that your handling of a slow/flaky network is wrong. Chasing the network wastes the afternoon you should spend on your rollback or dedup path.
- **"The server sent the wrong data."** Frequently it sent the *right* data and the client failed to reconcile. Before you file a backend ticket, confirm in the state inspector that the client actually holds what the Network tab shows the server sent. Nine times in ten the response was correct and the swap was the bug.
- **The flicker looks like a rendering bug.** A value that flashes then corrects reads like a render glitch, sending people into the view layer. It's usually a *reconcile* showing through — the guess and the truth genuinely differ and the swap is visible. The fix is in the mutation layer (make the guess truer, or make the swap seamless), not in rendering.
- **"The duplicate is a double-click bug."** Debouncing the button treats a symptom and misses the deeper duplicate sources — the lost-response retry and the offline partial-flush replay — that no amount of client debounce can stop. If you "fix" a duplicate purely on the client, you've fixed the one source that's visible and left the two that hit hardest under bad networks.
- **"Undo is broken — it didn't revert."** Often Undo worked and the *reconcile* re-applied server state that hadn't caught up, or a second mutation superseded the window. Check whether the commit had already fired before Undo was pressed; the window may have closed on a trigger you didn't count.
- **Can't reproduce, so it's not real.** You can't reproduce it because you're on a fast, clean connection and the user was on a train. Non-reproducibility on localhost is the *expected* state for this domain's worst bugs — it's a signal to throttle and inject, not a verdict that the bug is imaginary.

---

## When to stop debugging

The distinguishing staff judgment here is knowing that some of these bugs are *actively harming users while you root-cause*, and root-causing is the wrong first move. The rule: **if the bug is producing irreversible or trust-destroying effects at any rate — duplicate charges, silently clobbered work, deletes that escaped their grace window — you mitigate first and diagnose second.** A double-charge bug is not a puzzle to savor; every minute of investigation is another user charged twice.

Mitigation-first, concretely: disable the optimism for the affected action and fall back to the honest-but-slower wait-then-confirm path, so the app stops lying while you work; or widen the dedup window / tighten the idempotency check to stop duplicates at the cost of some latency; or pause the queue drain so stranded failures stop compounding. Each trades speed or polish for *honesty*, which is the correct trade under an active trust breach — a slow, honest app beats a fast, lying one every time, and that's doubly true mid-incident.

Preserve evidence *while* you stabilize. The trap is that rolling back the feature also erases the conditions that caused the bug. Before you flip the action back to safe-mode, capture the idempotency-key traces of the affected operations, snapshot the queue state of affected users, and pull the request logs around the incident window — because once you disable optimism, the duplicates stop *and so does your ability to reproduce them*. Stabilize the user's experience, but photograph the crime scene on the way out, so the root cause you find tomorrow is the one that actually happened, not a reconstruction.

And the last piece of judgment: after you've mitigated, resist declaring victory. The mitigation stopped the *bleeding*; it did not fix the reconcile bug, the missing version check, or the regenerated key. Those still ship the next time someone writes an ordinary mutation — which is exactly why the durable fix belongs in the shared mutation path, not in a one-off patch on the button that happened to page you.

---

## See also

- [Tools — the instrument panel](./tools.md) — the kit these moves reach for.
- [Concepts — the route up](./concepts.md) — the 10-rung ladder whose failures this page diagnoses.
- [Rollback on Failure](./lessons/L03-rollback-on-failure.md) — the silent-failure cardinal sin in depth.
- [Idempotency & Duplicate Mutations](./lessons/L07-idempotency-and-duplicate-mutations.md) — the duplicate bugs' root and cure.
- [Conflict Handling](./lessons/L08-conflict-handling.md) — detecting and resolving the stale-read clobber.
- [Resilience & Failure Handling](../resilience-failure-handling/_index.md) — the broader failure-mode discipline optimism sits inside.
- [Debugging](../debugging/_index.md) — the general systematic-debugging practice these domain-specific moves specialize.

---
title: "Optimistic UI & Undo — High-Level Lesson (Standalone Mini-Course)"
tags: [optimistic-ui, undo, mutations, rollback, offline, conflict-resolution, ux, study-guide, high-level-lesson]
---

# Optimistic UI & Undo — Making Apps Feel Instant and Forgiving

*A standalone mini-course. Read it top to bottom, or jump to any Part and ask questions about it — each Part carries enough context to stand alone. Say "quiz me on Part N" any time, or "walk me through the worked example again."*

## How to use this with a voice assistant

This file is built for bidirectional Q&A. Each of the ten Parts covers one rung: a Handle, a prose explanation of the mechanism, one worked example, and self-quiz questions with reasoning spelled out so you can check your own answer. The Parts build on each other but each restates enough of what came before that you can drop in cold.

The whole course is one story: an app has two clocks — how fast it *feels* and how fast the network actually *is* — and every pattern here decouples the first from the second without ever letting the interface tell the user something false. Optimism buys speed. Rollback, the lifecycle, undo, idempotency, conflict handling, and offline queueing keep that speed from costing trust. Part 10 ties all of it into one architecture and a three-line contract: never lie, never silently lose work, never double-charge. Keep that contract in mind through every earlier Part — it's the test every pattern here has to pass.

---

## Part 1 — The Latency Gap

**Handle:** Between a user's action and the server's confirmation lies a gap in time, and waiting on the round-trip is a design choice — not a law — that welds felt speed to the slowest network.

### The mechanism

Every action inside a networked app opens a small, unavoidable interval. The user taps a button; a request travels to your server, gets processed, and travels back — tens of milliseconds on a great connection, seconds on a bad one, longer still on a flaky mobile network or in a train tunnel. That interval is the **latency gap**, and it exists for every mutation your app performs whether you design for it or not. The entire subject of this course is one question: what does the user see *during* that gap?

The default, unconsidered answer is to show nothing new until the server replies: disable the control, spin a spinner, redraw only once the round-trip completes. This is safe in a narrow sense — the screen never shows anything unconfirmed — but it's expensive, because it welds the app's *felt* speed directly to the *actual* speed of whatever network the user happens to be on right now. A user on solid wifi and a user on a spotty train connection experience the identical button as two different products, even though your server answered in the same handful of milliseconds either way.

The insight that unlocks everything else: this waiting is a *choice*, not a law of networked apps, and the choice you're making by default is conflating *acknowledging* an action with *completing* it. Acknowledgment is instant and entirely within your control. Completion genuinely depends on the network and can legitimately take as long as it takes. The client's screen and the server's database are two separate stores of truth — they don't have to move in lockstep. For most mutations, you can acknowledge instantly while completion finishes quietly in the background. This isn't a claim that waiting is always wrong — a payment authorization genuinely should wait, because the user's whole reason for acting is to learn the true outcome. It's a claim that you should know the difference between a wait you're imposing out of habit and one the situation actually demands.

### Worked example

A note-taking app renames a note. Naive: disable the input, spinner, PATCH request, redraw only on 200 — barely noticeable on wifi, a visible stall on a bad connection, every single rename. Apply the split: what needs *acknowledging* instantly is the new title being "the" title now — nothing about that requires server confirmation. What needs to *complete* in the background is the actual persistence and the chance to learn something went wrong (permission revoked, the note deleted elsewhere, a validation rule the client doesn't enforce). So: update the visible title the instant the user submits, and let the PATCH run unnoticed unless it fails. You haven't yet decided how to handle failure — that's Parts 2 and 3 — but you've made the single highest-leverage decision in the course: stop letting a background network call gate a foreground redraw for something overwhelmingly likely to succeed.

### Self-quiz

1. **A colleague says "we can't make this instant, the request has to hit the database first." What's the flaw?** — It collapses *acknowledging* into *completing*. The database write genuinely must happen, but showing the expected result doesn't require having already confirmed it. Separate "what the user needs to see now" from "what the server needs to finish doing."

2. **Why does disable-spinner-wait make felt speed depend on the worst network condition rather than the typical one?** — Because the screen literally cannot change until the round-trip completes, so wait time is a direct, unbuffered readout of that specific round-trip's latency — congestion and dead zones pass straight through to the user with nothing absorbing them.

3. **Give a legitimate case where waiting for the real round-trip is correct, and say what makes it different from a "like" button.** — Authorizing a payment: the action's entire value is knowing the true outcome, and a wrong optimistic guess carries real cost. Unlike a like, the guess isn't near-certain to be right and the failure cost is high — exactly the judgment call Part 2 introduces.

---

## Part 2 — The Optimistic Update

**Handle:** Update the local UI to the expected result immediately and fire the request in the background, betting on the near-certain success that makes most mutations safe to show before they're confirmed.

### The mechanism

The fastest feedback is to not wait at all: apply the *expected result* to local UI the instant the user acts, and send the real request in the background where they never watch it. This is the **optimistic update**. Like a post — fill the heart, bump the count, now. Toggle a setting — flip it, now. Add to a list — it's in the list, now. The interface redraws at the speed of the device, not the round-trip.

"Optimistic" names the mechanism precisely: you're betting the request will succeed, and showing the result before you've won the bet. This is reasonable because the classic candidates — likes, toggles, reordering, adding to a list — succeed an overwhelming fraction of the time; they're simple, low-stakes, rarely rejected by a business rule the client couldn't already anticipate. When the odds are that lopsided, showing the likely outcome and correcting the rare miss beats making everyone wait to guard against a failure that will hit almost nobody.

Be honest about scope: at this rung you're only designing the case where the bet *pays off*. You haven't yet designed the losing case — that's Part 3, and skipping it is how "optimistic UI" gets a bad reputation. An optimistic update with no failure plan isn't a simplified version of the pattern; it's half of it, missing the half that protects the user from being shown something false.

One more distinction: the optimistic value is a *guess standing in for* the truth, not the truth arriving early. That framing matters because Part 4 depends on it — once the server responds, its answer is authoritative and your guess gets replaced, not trusted forever.

### Worked example

A "star this repository" button. Naive: tap, disable, spinner, wait for the POST, then fill the star and bump the count. Optimistic: the instant the tap registers, fill the star and increment the count — both computable purely from local information (current count + 1). Fire the POST in the background; the star is already gold before the user's finger leaves the screen.

What makes this a clean fit: the result is client-computable, the action is low-stakes if briefly wrong, and the failure rate is genuinely low. Contrast "submit a bid in an auction" — not client-computable (you don't know if you'll be outbid or if a minimum-increment rule applies), a much worse fit for blind optimism.

### Self-quiz

1. **What makes an action a good candidate for a plain optimistic update?** — A cheaply client-computable expected result, low stakes if briefly wrong, and a high real-world success rate. Poor candidates need server-side computation the client can't replicate (pricing, hidden permission rules) or carry real cost if the guess is wrong.

2. **An "add to cart" button updates the count immediately with no failure-handling code path. Is this a complete optimistic update?** — No — only the happy-path half. It's not safe to ship as-is; it needs the failure handling Part 3 covers, or the cart the user sees can silently diverge from what the server actually has.

3. **Why does "the optimistic value is a guess, not the truth" matter even when the guess is almost always right?** — It keeps the value provisional rather than something later code treats as final — preventing bugs like a temp ID or guessed count hardening into permanent state, and setting up the reconciliation step in Part 4.

---

## Part 3 — Rollback on Failure

**Handle:** Snapshot state before mutating so a failed background request can revert the UI to the truth and tell the user plainly — because the silent optimistic failure that keeps showing a success that never happened is the cardinal sin.

### The mechanism

An optimistic update is a bet; rollback is what you do when it loses. Requests fail for real reasons — dropped network, a server-side validation rule, a permission check that only the server can run, the item being deleted by someone else moments ago. When that happens, the optimistic value on screen has quietly become a lie: the UI asserts something happened that didn't.

Rollback has three distinct obligations, and conflating them is where real implementations go wrong.

**Snapshot, before you touch anything.** You can't revert to the truth unless you captured it, and capture has to happen *before* the optimistic mutation, not after. It must be exact — removing item 7 from a list means snapshotting item 7 itself, at its exact index, with its exact fields, not a vague "there were 8 items." The capture is local and synchronous: read state, keep a copy, then mutate.

**Detect failure unambiguously.** A failure isn't only an explicit error — it's also a timeout where you genuinely don't know what the server did, a malformed response, a 200 hiding a validation error, or going offline mid-request. Rolling back a mutation that actually *did* succeed creates a worse lie in the opposite direction, so the detection signal has to be reliable.

**Revert and inform, both.** Restoring state silently is only half done. A cart count that quietly drops back with no explanation teaches the user the app glitches, not that one specific thing failed and is recoverable. Pair the revert with a plain message: what didn't work, ideally why, and a retry path where sensible.

The failure mode this rung exists to prevent above all others: the *silent* one, where the interface just keeps showing success after the request failed. The user believes their message sent, their file saved — and finds out otherwise later, in a worse context, having already acted on the false belief. That destroys trust more thoroughly than a slow-but-honest app ever could, because it teaches the user your checkmarks mean nothing.

One genuine wrinkle: not every failure is clean. A timeout doesn't tell you whether the server processed the request and only the *response* got lost, or whether it never arrived. Auto-reverting on every timeout risks the mirror-image lie — showing failure for something that actually succeeded. There's no full fix within this rung alone; it's the seed of idempotency (Part 7) and conflict handling (Part 8). The ask here is to decide *deliberately*: treat explicit failures as safe to roll back immediately, and treat genuine ambiguity as needing a status check or a cautious "unresolved" state rather than a confident, silent revert.

### Worked example

"Archive an email" — swipe, it disappears immediately. The snapshot, taken before removal, captures the email's full data and its exact list position, so rollback restores it exactly where it was. If the request comes back with an explicit 403 (access revoked mid-session), rollback restores the email, clears any "archiving…" marker, and shows: "Couldn't archive this email — you no longer have access," with no retry button, since retrying a permission failure won't help. If the request times out instead, the client doesn't confidently revert — it checks the server's actual state, or shows a distinct "sync pending" state rather than snapping back on a guess it can't back up.

### Self-quiz

1. **Why must the snapshot be captured before the optimistic mutation, not after?** — The point of a snapshot is preserving the pristine pre-mutation state. Capturing after the change means you've only captured the guess — reverting "to" it does nothing, since it's the same guess you're trying to undo.

2. **What's wrong with a rollback that restores state correctly but shows no message?** — It trades a false success for an unexplained disappearance. The user still doesn't know what's true — they're likely to conclude the app is glitchy rather than that one nameable thing failed and is recoverable.

3. **Why can't a timeout be treated the same as an explicit error for rollback?** — An explicit error is unambiguous. A timeout only tells you a response wasn't received — the server may have processed it fine. Auto-reverting on every timeout risks showing failure for a mutation that actually succeeded — the same trust problem, inverted.

---

## Part 4 — The Mutation Lifecycle: Optimistic → Settle → Reconcile

**Handle:** Model every mutation as optimistic (apply the guess, mark pending) → settle (server responds) → reconcile (swap the guess for the server's authoritative IDs, timestamps, and normalized values), never letting a guessed value harden into permanent state.

### The mechanism

Parts 2 and 3 gave you the two halves of one mutation: apply a guess, be ready to take it back. This rung supplies the frame containing both, plus a third phase people skip: every mutation moves through **optimistic → settle → reconcile**.

In the *optimistic* phase you apply your best guess and mark it **pending** — a first-class UI state meaning "shown, not yet confirmed," not cosmetic. Treating it as first-class is what makes rollback and reconciliation implementable cleanly, and gives you somewhere to hang a visual cue (dimmed row, sync icon) without blocking interaction.

In the *settle* phase the server responds and the pending mutation resolves to success or failure. Failure routes into Part 3. Success routes into the phase most mental models quietly skip.

In the *reconcile* phase you replace your guess with the server's authoritative version — and the discipline here is recognizing these are often *not identical*, even on success. Why would they differ? Your guess was a client-computable stand-in, and the server frequently knows things the client didn't: it assigns the real ID once your temp ID was just a placeholder; it stamps a canonical timestamp that may differ from your "now"; it trims, normalizes, filters, or defaults fields your raw guess never touched.

The deep discipline: never let a guessed value **harden** into permanent state. A temp ID leaking into a URL, an assumed timestamp that sorts wrong against server-confirmed items, a guessed count that silently drifts from the real one — all the same failure: a placeholder that never got swapped. Hold every optimistic value loosely; treat reconcile as the moment the guess's job ends and the truth's begins.

### Worked example

Posting a comment. **Optimistic:** no comment ID exists yet, so mint a temp ID (`temp-a1b2c3`), render the comment immediately keyed by it, show the user's text and a "just now" timestamp, mark pending. **Settle:** the POST succeeds, returning a real ID (`comment-88291`), a server-stamped `created_at`, and possibly filtered text. **Reconcile:** swap the temp ID everywhere it was used — as the list key, in edit/delete targets, in any like-count reference — swap "just now" for the real timestamp so it sorts correctly against other users' comments, swap in normalized text, drop the pending marker. If reconcile only clears the pending flag and leaves the temp ID wired in, that's the hardened-guess failure: the first delete attempt targets an ID that doesn't exist.

### Self-quiz

1. **Why might a successful response differ from your optimistic guess?** — The guess was a client-computable stand-in, not the literal truth. The server assigns real IDs, stamps canonical timestamps, and may normalize or default fields the guess never anticipated. Success means the operation worked, not that the guessed representation was exact.

2. **What breaks if a temp ID is never swapped for the real one during reconcile?** — Anything referencing that resource later — edit, delete, a deep link — targets an ID the server never assigned, because the real ID never propagated into places the temp ID was already wired into. The mutation appears to succeed while later operations on it silently fail.

3. **Why does treating "pending" as first-class state matter?** — It gives a clean hook for rollback (you know exactly what's still provisional and needs a stored snapshot) and reconciliation (you know exactly what still needs swapping). Without it, provisional and true data become indistinguishable — how hardened guesses happen.

---

## Part 5 — Undo Over Confirm

**Handle:** Replace "Are you sure?" with act-now-plus-a-toast-with-Undo, which is both faster (the common case pays no interruption tax) and safer (it protects the window after the action, where regret actually arrives).

### The mechanism

The instinctive response to a possibly-mistaken action is to ask first: "Are you sure? [Cancel] [OK]." It feels responsible. It's usually the wrong design. A confirm dialog taxes *every invocation* of an action to guard against the *rare* case the user didn't mean it — and since users overwhelmingly do mean it, you've imposed friction on the common case, trained users to click through on reflex, and made the guard stop protecting anyone while the friction never goes away.

**Undo over confirm** inverts this. Perform the action immediately, no interruption, and pair it with a brief way to reverse it: "Deleted. [Undo]," lingering a few seconds. The common case flies through at full speed; the rare case is fully recoverable with one tap, right when the mistake is noticed.

This isn't a safety-versus-speed tradeoff — undo is *both*, structurally. A confirm dialog protects exactly one instant, the moment before the click, and that protection is spent the second the user clicks OK. Undo protects the *window after*, which is where regret actually shows up — the user sees the thing vanish and *that's* when "wait, no" happens, not the split second before clicking. Confirm defends a moment that mostly doesn't produce real hesitation; undo defends the one that does.

The shape is the **toast-and-undo** pattern: act now, surface a dismissable notice carrying Undo, treat the action as final only when the window closes or something supersedes it. This rung is the thesis of the whole course — prefer undo to "are you sure?" — and the next rung applies it to the actions that scare people most.

### Worked example

A task app's "delete task," currently a confirm dialog. Converted: clicking trash deletes immediately, no modal — the task disappears — and a toast reads "Task deleted. [Undo]" for about five seconds. Tapping Undo restores the task to its exact prior position (leaning on Part 3's snapshot discipline). If the toast times out, the deletion is final. Compare the cost to a user deleting tasks all day: the confirm version taxes every single deletion with a modal and click that stops even being read after a dozen uses; the undo version costs nothing on the common path and gives a one-tap, five-second recovery on the rare misclick — more protective of the actual moment of noticing, because that moment is after the click.

### Self-quiz

1. **Why does a confirm dialog's protection expire the instant the user clicks OK?** — It only intervenes at one point in time, before the action executes. Once clicked through, nothing about the dialog helps a user who realizes their mistake a second later — and that later moment is when regret typically actually surfaces.

2. **Why aren't "undo is safer" and "undo is faster" in tension?** — They come from different structural features: speed from removing interruption on the common case, safety from providing a recovery window at the moment regret happens, which confirm never covered anyway. Solving for different moments means gaining one doesn't cost the other.

3. **"Users will get used to the toast and stop reading it too — no better than confirm long-term." What's the flaw?** — The toast isn't what protects — the *window of reversibility* does, regardless of whether the user consciously registers the notification. A habituated confirm dialog actually loses its function, since clicking through commits the action for good; a habituated toast only reduces visibility, not the underlying safety net.

---

## Part 6 — Destructive Actions & Grace Windows

**Handle:** Ship delete and other destructive actions with an undo window by deferring the irreversible server commit until the window closes, and reserve confirm dialogs for the truly irreversible, high-blast-radius, others-affecting exceptions.

### The mechanism

Undo is easy to believe in for a like, terrifying for *delete* — which is why this gets its own rung. The trick: **you don't actually perform the irreversible part at the moment the user clicks.** Hit delete, and you *hide* the item and start a **grace window** — the real, unrecoverable server commit is *deferred*. Hitting Undo during the window just cancels the pending commit and un-hides the item; nothing irreversible ever happened. Only when the window elapses (or the user finalizes it early, e.g. by navigating away) does the real delete fire.

A close cousin: the **soft-delete** — commit immediately but reversibly (mark deleted, keep the row), with a Trash/Recycle Bin serving as a longer-lived undo window measured in days. Both share the principle: separate the user's *gesture* from the *irreversible commit*, and put a recovery window between them.

The real work is in the window's details: how long it stays open — long enough to catch regret, short enough to not leave the system in limbo; what the user sees while it's open — gone, greyed, or "deleting…"; and critically, the edges — tab close, navigation away, a second delete overlapping the first window. Does the pending commit fire on tab-close, get cancelled, or resume next visit? These aren't details to leave undefined; a grace window with unspecified edges isn't trustworthy.

The mature half is knowing the *exceptions* — where confirm, or typed-confirmation, still earns its place. Four properties decide it, and the more that apply, the stronger the case for confirm: **irreversibility** (truly no path back), **blast radius** (one person's data or many people's), **rarity** (constant action where a tax compounds, or rare enough a small tax barely registers), and **effect on others** (only the acting user, or shared state others depend on). Deleting your own draft is a near-perfect undo candidate. Wiping a shared production database is a near-perfect confirm-and-type candidate. The default posture is "prefer undo" — the mature engineer can name an exception and defend it on these four properties.

### Worked example

A file-storage app's delete: clicking removes the file from view immediately and starts a five-second deferred-commit window; a toast reads "File deleted. [Undo]." No server request has fired yet. Tapping Undo cancels the scheduled task and restores the file — nothing to reconcile, no rollback machinery needed. If five seconds elapse, the DELETE fires. Edge case, made explicit: closing the tab mid-window is treated as a commit point (the delete fires via `beforeunload`), rather than silently cancelling or leaving it in limbo.

Contrast "permanently delete workspace" in the same app — shared, teammates' files inside. This keeps a typed-confirmation dialog. Run it through the four properties: irreversible, high blast radius, rare, affects others directly — every property points toward confirm, making it the rung's canonical exception rather than a contradiction.

### Self-quiz

1. **What structural trick lets undo work safely for a genuinely irreversible operation?** — Don't perform the irreversible part at the moment of the gesture at all — hide locally and defer the real commit until the window closes. Since the irreversible effect hasn't happened during the window, undo only cancels a scheduled action and restores local visibility.

2. **Name the four properties pushing an action toward keeping confirm.** — Irreversibility, blast radius, rarity, and effect on others. More of them present raises the cost of a mistake and lowers the ongoing friction cost of confirm (since the action is rare) — flipping the calculation that favors undo for common, low-stakes, self-contained actions.

3. **A grace window defers commit for five seconds but never specifies tab-close behavior. Why is that a real gap?** — It leaves the outcome dependent on incidental behavior rather than a deliberate choice — the commit might silently never fire, or fire unexpectedly, or leave the item in limbo. A trustworthy window has an explicit, chosen answer for every edge, not an accidental one.

---

## Part 7 — Idempotency & Duplicate Mutations

**Handle:** Optimism, retries, double-taps, and offline replay make duplicates inevitable, so thread an idempotency key through every send and re-send to make non-idempotent operations like create-charge safe to repeat.

### The mechanism

Committing to optimism, automatic retries, and offline replay guarantees some mutations reach the server more than once — not carelessness, but a structural consequence of the same conditions that made optimism worthwhile. A user double-taps "place order" because the first tap didn't feel responsive. Retry logic resends a request whose response timed out, even though the server may have fully processed the original — the client can't tell "never arrived" from "arrived, response lost." An offline queue replays a batch that partially went through before the connection died.

For many operations a duplicate is harmless. For consequential ones it's a disaster: two charges, two comments, a double-incremented counter. **Idempotency** — performing an operation N times produces the same end state as once — is the correctness foundation the rest of this course's optimism and offline behavior silently depends on.

Some operations are naturally idempotent: "set status to archived" or "delete row 42" are safe to retry. The dangerous ones are *creates* and *relative* changes — "create a charge," "post a comment," "increment by one" — where each execution produces a new effect.

The tool is the **idempotency key**: a unique token the *client* generates once, at intent-formation time — not per network attempt — attached unchanged to the original request and every retry. The server checks: seen this key, fully processed? Return the stored result. Never seen it? Do the work, store the result under the key. The insight people get backwards: keys don't dedupe *identical-looking payloads* — two deliberately separate $50 charges are supposed to both succeed. They dedupe *the same intent expressed more than once because delivery is unreliable*.

The most common real-world failure: regenerating the key on every retry instead of once at creation time. If the retry function mints a fresh UUID each call, the server sees every attempt as brand new and the protection is silently inert despite technically "having" idempotency keys. The key must be born once, alongside the mutation object — the same moment you snapshot for rollback and mark pending — and threaded unchanged through every attempt for the mutation's lifetime.

Server-side, the key indexes a small idempotency store. A race worth knowing: two near-simultaneous requests with the same key (a genuine double-tap, or two tabs) can both pass a naive existence check before either has written its record. A real database-level unique constraint, with the insert as the atomic gate, closes this; an application-level `if` does not.

### Worked example

"Place order" in checkout. The client mints a UUID the instant the user taps — the idempotency key, stored alongside the order mutation, next to the snapshot and pending marker — sent as an `Idempotency-Key` header. The request times out; the client retries with the *same* stored key. Server-side: if a completed row already exists for that key (the first attempt actually succeeded, the response was just lost), the server skips reprocessing and returns the *original* order's real ID — one order, not two. If no row exists, it processes for real, guarded by a unique constraint so a near-simultaneous duplicate can't slip through the check-then-act gap.

### Self-quiz

1. **Why can't the client just avoid retries and sidestep the problem?** — It can't distinguish "never arrived" from "arrived, processed, response lost" — both look identical as a timeout. Refusing to retry risks abandoning a legitimate action; retrying risks duplicating a completed one. Retries are the only viable option, which is exactly why the server-side safety net is mandatory.

2. **What's wrong with generating a fresh key on every retry, and why does it slip past review?** — It defeats the mechanism — the server can't recognize a repeat if every attempt carries a new key, so each is processed as new. It slips past review because the code technically "has" idempotency keys; only close inspection of *when* the key is generated reveals the flaw.

3. **Why is a database unique constraint necessary even with key-lookup checking?** — A naive check-then-act flow has a window where two near-simultaneous requests with the same key can both pass the lookup before either commits its record, running the operation twice despite the key. A unique constraint makes the insert itself the atomic gate — the second insert simply fails.

---

## Part 8 — Conflict Handling When the Server Disagrees

**Handle:** When the server disagrees because your update was based on a stale read, detect it with versions/etags and choose deliberately among last-write-wins, merge, and prompt-the-user — rebasing the user's intent onto new truth rather than silently clobbering or discarding work.

### The mechanism

Part 3 covered the server saying flatly *no*. This rung covers something subtler: the server saying *"not from where you were standing."* A **conflict** is when your mutation is based on data that's no longer current — someone else edited the document since you loaded it, the item you're reordering was deleted, your optimistic increment assumed a count that's since moved. The request isn't malformed — the danger is applying it *blindly*, silently overwriting work that happened after you last looked.

Detecting this requires the server to know what version your mutation was based on — **optimistic concurrency**: send the version/etag/`updated_at` you read; the server rejects the write if the current version has moved past it, handing back a conflict instead of clobbering.

Once detected, three strategies, chosen deliberately:

**Last-write-wins** — the incoming write overwrites whatever's there. Fine when losing the other side is cheap or fields don't overlap; catastrophic for genuine collaborative editing, where it silently eats work.

**Merge** — combines both changes when they touch different parts of the data. Powerful when the data model supports it; can produce nonsense if applied naively to two edits of the *same* field.

**Prompt-the-user** — surfaces the collision honestly: "this changed while you were editing; keep yours, take theirs, or merge?" Right when the machine genuinely can't know which version is correct.

The unifying mental model is **rebasing**: take the user's *intent*, not their stale bytes, and re-apply it on top of the new server truth — the way a good version-control rebase replays commits onto an updated branch. The unforgivable outcomes, regardless of strategy: silently overwriting someone else's edit, or silently discarding the user's — both destroy work while telling no one, the same trust violation as Part 3's silent failure, arriving from a different direction.

### Worked example

A shared document editor. User A loads the doc at version 5. User B changes the title and saves, pushing to version 6. User A, still on version 5, edits the *body* and saves with `version: 5` — a conflict, detected via optimistic concurrency. Since title and body are separate fields and each user touched only one, this is a clean **merge**: combine B's new title with A's new body into version 7, nobody's work lost. Now suppose both edited the *body*. No clean field-level merge exists — this is **prompt-the-user**: surface both versions to whoever saves second and let them choose, because guessing in either direction destroys real work.

### Self-quiz

1. **What distinguishes a conflict from a plain failure, and why does that matter for detection?** — A failure means the request itself was rejected. A conflict means the request could technically succeed but was computed from stale data, so applying it would silently overwrite intervening changes. Detecting it requires comparing the version the write was based on against the current version — optimistic concurrency — not just validating the payload's shape.

2. **Why is last-write-wins reasonable for some resources but dangerous for others?** — Reasonable when fields don't meaningfully overlap or losing the earlier write is cheap. Dangerous under real concurrent collaborative editing, where distinct valuable work can land on the same field and get silently erased. The deciding factor is the real likelihood and cost of collision.

3. **What does "rebasing the user's intent" mean, versus reapplying the raw request?** — Understanding what the user was trying to accomplish and re-expressing that against current server state, rather than pasting stale bytes over new data. A raw reapply can carry stale assumptions (a shifted index, an outdated sibling field) that no longer make sense; rebasing asks what they wanted, not what bytes they sent.

---

## Part 9 — Offline Queueing and the Durable Mutation Queue

**Handle:** Capture mutations into a durable, ordered queue that survives reload and replays on reconnect, composing temp-ID remapping, idempotency, and deferred conflict/rollback surfacing for the messy reality of intermittent connectivity.

### The mechanism

Everything so far assumed the request goes out roughly *now*. Offline breaks that, forcing every earlier rung to grow up. With no connection, an optimistic update has nowhere to send its request — so you **enqueue** it into a **durable queue**: persisted so it survives reloads and crashes, not just held in memory where a refresh would wipe it. On reconnect, you drain the queue, settling and reconciling each mutation as if it just happened — except it may be hours old, and the server's world may have moved.

Think of the queue as a **log of intents** — an ordered record of what the user wanted, waiting to be reconciled with a server it currently can't reach. This is where every earlier rung's hard parts converge.

**Ordering and dependencies:** create a note offline, then edit it — the edit references an ID the server hasn't assigned yet. The queue must preserve order and perform **temp-ID remapping**: once the create settles and the server returns the real ID, every later queued entry referencing the temp ID gets rewritten before it's sent.

**Idempotency** (Part 7) becomes non-optional. A queue that partially drains and loses connectivity again — ordinary on a flaky connection — will replay some mutations the server already processed on the next reconnect. Without a key, replay duplicates real effects.

**Rollback and conflict** (Parts 3, 8) get harder because failure now surfaces *after the user has moved on* — there's no live interaction context to roll back into. This forces **deferred surfacing**: an app-wide sense of what's pending, synced, or **failed and needs attention**, shown somewhere the user will actually see it rather than silently dropped.

The framing to keep: design for **intermittent, unreliable connectivity as the normal case**, not a rare degraded mode. It's the rung where a fast, forgiving app either proves it was built on solid foundations, or reveals which earlier shortcuts were taken.

### Worked example

A notes app: create, edit, delete notes offline. The queue is an ordered, persisted list of mutation records — type, target (real or temp ID), payload, idempotency key, status (queued/sending/synced/failed).

Offline: create a note (`{type: create, tempId: temp-1, key: uuid-a}`), edit its title (`{type: edit, targetId: temp-1, key: uuid-b}`), delete an older note with a real ID (`{type: delete, targetId: note-42, key: uuid-c}`). On reconnect the queue drains in order: the create settles, returns `note-91`, and the queue immediately remaps every remaining `temp-1` reference to it before continuing; the edit then sends against the correct ID. If connectivity drops again right after the create settles, resuming later doesn't re-send it (status already `synced`); if it somehow were re-sent, the idempotency key prevents a duplicate note. If the edit later fails on replay as a conflict (another device also changed the title), it can't route back into a live editing UI — it surfaces instead in a persistent "sync issues" list the next time the app opens.

### Self-quiz

1. **Why does a create-then-edit sequence need both strict ordering and temp-ID remapping?** — The edit references an item with no real ID until the create settles. Without ordering, the edit might be attempted first; without remapping, it keeps referencing the abandoned temp ID after settlement. Either gap targets an ID the server doesn't recognize.

2. **Why does idempotency shift from important to non-negotiable in offline queueing?** — Partial drains followed by reconnection are a routine, expected occurrence under intermittent connectivity, not a rare edge case — so replay-caused duplicates become the normal risk, not the occasional one, and every queued mutation needs the safety net reliably, not just the ones someone remembered.

3. **A queued mutation fails on replay two hours after the user moved to a different screen. Why doesn't Part 3's rollback approach apply, and what does deferred surfacing do instead?** — Part 3 assumes a live interaction context to revert into. Two hours later that context is gone. Deferred surfacing maintains an app-wide, persistent record of pending/synced/failed mutations the user can discover later, so the failure is still honestly reported even without the original screen.

---

## Part 10 — The Mutation Architecture and the Trust Contract

**Handle:** Compose optimism, lifecycle, rollback, undo, idempotency, conflict handling, and offline queueing into one mutation path with a per-action policy layer, all governed by a trust contract: never lie, never silently lose work, never double-charge.

### The mechanism

At production scale, the enemy is **inconsistency**. Without a system, every feature invents its own optimism (some instant, some spinner-blocked, arbitrarily), its own rollback (some clean, some silently absent), its own undo, its own idempotency and offline behavior (usually none, until a duplicate-charge incident forces a one-off fix). The user's experience of forgiveness becomes a lottery, because the answer to "is this safe to take back" changes screen to screen.

A **mutation architecture** answers this the way a design system answers visual drift: one shared path every mutation flows through, providing optimism, the pending/settle/reconcile lifecycle, rollback, undo windows, idempotency-key generation, conflict detection, and offline queueing as **defaults you get automatically** — not rewards for remembering nine rungs. Correct behavior becomes what you get from writing an ordinary mutation; a feature has to visibly **opt out**, not silently fail to opt in.

Two things sit on top of the plumbing. The **policy layer** decides, per action, which treatment applies — instant-optimistic for cheap and reversible; undo-windowed for destructive-but-recoverable; confirm-first for the truly irreversible, high-blast-radius exceptions Part 6 named; queue-and-sync for anything offline-capable — driven by the action's actual properties (irreversibility, blast radius, rarity, effect on others) rather than whoever built the button.

The **trust contract** is three promises, kept short so every tradeoff in the course can be checked against them: **never make the app lie** (no silent optimistic failures, no hardened guesses); **never silently lose the user's work** (visible rollback, surfaced conflicts, a genuinely durable queue); **never double-charge** (idempotency is load-bearing everywhere duplication is realistic, not bolted onto payments alone as an afterthought).

Someone who's internalized this course can audit any product against every rung — where it's needlessly slow (missing optimism where it's a clean fit), quietly dishonest (a silent failure, a clobbered edit), structurally dangerous (no idempotency on a payment path, no durable queue despite mobile usage patterns), or needlessly naggy (confirm where undo belongs) — and lead a team toward a system where correctness is cheap to get and expensive to skip, defending each tradeoff in the language this course built: trust, felt speed, cost of lost work.

### Worked example

A compact spec for a project-management tool with tasks, comments, and attachments. **Shared path:** every mutation flows through `createMutation(type, payload)`, which snapshots pre-mutation state (Part 3), assigns a pending marker and persistent idempotency key at creation (Parts 4, 7), and routes into the durable queue if offline (Part 9); on settle it always reconciles against the server's actual response (Part 4), and on conflict it always routes to a shared conflict-resolution UI (Part 8).

**Policy layer:** liking a comment or reordering tasks → instant-optimistic; deleting a task or archiving a project → undo-windowed, five-second deferred commit; permanently deleting a shared workspace → confirm-first, typed confirmation (the Part 6 exception, named with its reasoning: high blast radius, affects others, irreversible); any mobile mutation → routed through the offline queue regardless of current connectivity, because mobile usage guarantees intermittent connection.

**Trust contract**, three lines: never show a result the server hasn't produced without a visible way back if it's wrong; never let work vanish without restoring it or saying plainly it's gone and why; never let a retry or reconnect turn one payment or send into two. Auditing this app finds the attachment-upload flow has no idempotency key — a flaky mobile upload that times out and auto-retries can silently create two copies, a direct violation of the third line — and the fix is structural: route uploads through the same shared `createMutation` path everything else already uses.

### Self-quiz

1. **Why make correct behavior the automatic default rather than something each engineer opts into?** — Relying on every engineer to independently remember and apply nine patterns every time guarantees inconsistency at scale. A shared path that provides these by default means a feature has to visibly opt out to skip them — a much smaller, more reviewable failure surface than silently forgetting to opt in.

2. **What does the policy layer decide, and what four properties drive it?** — Which treatment — instant-optimistic, undo-windowed, confirm-first, or queue-and-sync — applies to an action, driven by irreversibility, blast radius, rarity, and effect on others (Part 6's four properties), applied systematically rather than renegotiated per feature.

3. **State the trust contract, and explain what "never double-charge" really stands in for beyond payments.** — Never show something false without a way back; never let work vanish without telling the user; never let unreliable delivery turn one action into two. "Never double-charge" stands in for any operation with a costly, hard-to-reverse side effect duplicate delivery could multiply — a duplicate notification, a duplicate shipping label, a duplicate provisioned resource — anywhere idempotency stands between a retry and a real duplicate consequence.

---

## Closing synthesis

Ten rungs, one throughline: an app has a felt speed and a real speed, and this course is about managing the gap between them without letting the interface assert something untrue. Part 1 named the gap. Part 2 filled it with a confident guess. Part 3 made the guess safe with a way back. Part 4 named the guess-and-correct cycle and its missing third phase. Parts 5 and 6 applied "act now, stay reversible" to the actions that scare people most, delete included. Parts 7 through 9 handled the same action arriving twice, two truths disagreeing, and no network to send anything over at all. Part 10 folded all of it into one path and one three-line promise. If you remember nothing else: never lie, never silently lose work, never double-charge — every pattern here exists to keep one of those three.

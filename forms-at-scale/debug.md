# Forms at Scale: Debugging at Staff Level

> How forms actually break — a taxonomy, a triage order, and the cornering moves for the nightmare bugs — organized around the two promises: don't let bad data through, don't lose the user's work.

Forms break in a distinctive way: the UI keeps *looking* fine while the truth underneath rots. A field renders clean but is silently invalid; a draft "saves" but never flushes; a submit succeeds twice. So form debugging is less about crashes and more about **finding the gap between what the screen shows and what's actually true** — between the pixels and the [state](./concepts.md), between the client's "looks fine" and the server's "is fine." This page is the staff-level playbook for closing that gap fast.

---

## How this layer fails

Forms have their own failure taxonomy. Name the family and you've narrowed the hunt before you open a file.

- **Broken state loops.** The [controlled-input](./lessons/L01-controlled-inputs.md) circuit is severed — `value` bound but `onChange` dropped (field goes read-only), or state updated but the input reads from somewhere else (screen won't update). The classic symptom is "I can't type in this box."
- **Stale metadata.** `dirty`, `touched`, and initial values drift out of sync with reality: a `reset` that doesn't carry new initial values so everything reads dirty forever; a field that never registers as touched so its error never shows. This poisons everything keyed off the journey — errors ([Rung 3](./lessons/L03-validation-timing-errors.md)) and autosave ([Rung 8](./lessons/L08-never-lose-user-work.md)).
- **Timing failures.** The rule is right but fires at the wrong moment — the [premature-error](./lessons/L03-validation-timing-errors.md) that scolds mid-typing, or the opposite: an untouched-but-invalid field that slips through because nothing re-validated it on submit.
- **Trust-boundary drift.** Client and server disagree about "valid" because their rules diverged, or the server's structured **422** never gets [mapped back](./lessons/L05-mirrored-client-server-validation.md) onto the field that earned it, so a server-only failure vanishes or lands on the wrong input.
- **Async disorder.** [Debounce/cancel/race](./lessons/L06-async-dependent-fields.md) failures: a request per keystroke, a stale earlier response landing after a newer one and clobbering the answer, a validation resolving against a value the user already changed.
- **Dependency rot.** [Cross-field, conditional, and derived](./lessons/L06-async-dependent-fields.md) logic smeared across event handlers: a conditional field unmounts but leaves a stale error blocking submit; confirm-password doesn't re-check when password changes; a derived dropdown keeps a value that's no longer valid.
- **Accessibility failures.** Errors painted but not [announced or associated](./lessons/L07-accessible-errors-focus.md); focus that goes nowhere on failed submit. Invisible to sighted testing, total blockers for others.
- **Persistence failures.** Drafts that don't flush before a crash, don't restore on return, [reconcile](./lessons/L08-never-lose-user-work.md) wrong against a changed server copy, or persist what they never should (passwords, raw bytes).
- **Submission-lifecycle failures.** [Double-submit](./lessons/L09-wizards-files-submission.md) creating two records, a stuck `isSubmitting` that disables the button forever, a whole-form server rejection that loses every field the user typed.
- **Performance failures.** The [Rung 10](./lessons/L10-forms-at-scale-architecture.md) re-render storm — every field re-rendering on every keystroke — degrading to laggy typing and, worse, dropped focus.

---

## The triage sequence

The first fifteen minutes have an order, and the order exists because each step *cheaply eliminates a whole branch* of the taxonomy above.

**First: reproduce and classify by promise.** Is this a *bad-data-got-through* bug or a *work-got-lost* bug? That single fork routes you to opposite halves of the system — validation/trust-boundary/submission vs metadata/persistence — and stops you debugging autosave when the problem is validation. Nail the exact repro steps too, because half of form bugs are timing- or order-dependent and a vague repro will waste the whole session.

**Second: read the model, not the pixels.** Open the [form devtools](./tools.md) and look at what the form *believes* — values, `dirty`, `touched`, `errors`, `isSubmitting`. This is second because it instantly tells you which side of the pixel/state gap you're on. If the model is already wrong, the bug is upstream in state or validation and the UI is just a faithful mirror of it. If the model is right but the screen is wrong, the bug is in rendering. You cannot know which half to search until you've read the model, so you read it before anything else.

**Third: isolate the rule from the wiring.** If validity is in question, feed the exact value straight to the [schema](./lessons/L04-schema-driven-validation.md) in isolation. Rule wrong → fix the rule (and it's fixed on both sides of the boundary at once). Rule right → the bug is *timing* or *mapping*, and you never look at the rule again. This is third because it's the cheapest possible way to cut the validation-shaped half of the taxonomy in two.

**Fourth, only if it involves the network:** open the network panel and read the actual request and the actual response. This comes after the local checks because the local checks are faster and often make the trip unnecessary — but for trust-boundary and async bugs, the wire is the ground truth nothing else can give you.

The through-line: each step is ordered to *disprove* the largest remaining branch for the least effort. Read the model before the pixels; check the rule before the wiring; check local before remote.

---

## Localizing the fault

The search space in a form is two-dimensional: *which field* and *which layer* (render → state → validation → schema → network → server). Cut on whichever axis is cheaper.

- **Bisect on fields.** For "submit is blocked and I don't know why," don't inspect forty fields by eye — read `errors` in the devtools, which names the offending field(s) directly, *including the ones the user can't see* (an unmounted conditional field or a hidden wizard step holding a stale error is the single most common invisible blocker). The model knows which field failed; let it tell you instead of hunting.
- **Bisect on layers with the schema cut.** The schema-in-isolation test is the sharpest divider you have: it splits "the rule is wrong" (everything at and below the schema) from "the rule is right, the *form around it* is wrong" (everything above) in one call. Almost every validation bug lives cleanly on one side of that line.
- **Bisect the timeline for async.** For a race, the network waterfall shows request order *and* completion order together — the bug is precisely where those two orders disagree. Throttle the network to force the slow-response case to reproduce on command instead of once in a hundred tries.
- **Bisect the persistence round-trip.** For "my draft is gone," the store inspector answers a binary that halves the problem: draft *absent* → the write/flush path failed (autosave debounced past the crash); draft *present but not loaded* → the read/hydration path failed. Never debug both ends at once when the inspector tells you which end broke.
- **Bisect steps in a wizard.** For a [multi-step](./lessons/L09-wizards-files-submission.md) bug, confirm the failure is in the step model versus a single step by checking whether the one coherent form model holds the right values across the boundary — most wizard bugs are a step owning state it shouldn't, and reading the shared model localizes it instantly.

---

## The hard bugs

**The stale-response race (the async heisenbug).** You type into a username field; two availability requests go out; the slower *earlier* one resolves *last* and overwrites the correct answer, so "taken" flashes on a name that's free. It's a heisenbug because it needs a specific latency ordering that almost never reproduces locally. Corner it by making the rare case common: throttle the network hard and type fast, and watch the waterfall for a completion order that inverts the request order. The fix is always one of three — cancel the stale request (AbortController), or tag each request and *ignore* any response that isn't for the current value, or debounce enough that only the last request survives. The bug's real lesson is that [async validation is a tiny distributed system](./concepts.md) and you must never trust a response's *arrival* to imply it answers the *current* question.

**The autosave-that-didn't-survive-the-crash.** Autosave exists precisely to survive a crash, yet the debounce that makes it cheap is also what kills it — the user closes the tab inside the debounce window and the pending write never flushes. It's a nightmare because in testing it always "works" (you save, wait, and *then* look). Corner it by testing the adversarial timeline directly: edit, then kill the tab *mid-debounce*, and confirm the draft is in the store. Staff engineers flush on the way out — persist on `beforeunload`/`visibilitychange`, not only on the timer — so the exit itself forces a save.

**The double-submit double-record (prod-only).** The user hits submit, the network hiccups, they click again — or a retry fires — and two records are created. It's prod-only because it needs real network latency and a real impatient human; on localhost the response is instant and the second click never happens. Corner it from the [submission lifecycle](./lessons/L09-wizards-files-submission.md): an `isSubmitting` state that disables the button the instant the first submit fires closes the human-double-click window, and an **idempotency key** on the request closes the network-retry window on the server. You need *both* — the button guard alone can't stop a network-level retry. Look for it in telemetry as duplicate records with near-identical timestamps.

**The lost-work-on-server-reject.** Everyone builds the happy path; almost no one builds the recovery when the server rejects the *whole* submission after the user hit submit. The form clears, or navigates, and twenty minutes of typing is gone. It's insidious because it only fires on the rejection path nobody exercises. Corner it by deliberately forcing a whole-form server rejection and confirming every field survives, the reason surfaces inline, and nothing resets. The [trust boundary](./lessons/L05-mirrored-client-server-validation.md) work is only half done until the server's "no" paints back onto the form *without costing the user their data*.

**The focus-stealing re-render (the a11y × perf bug).** On the big form, every keystroke re-renders every field ([Rung 10](./lessons/L10-forms-at-scale-architecture.md)), and if a field remounts mid-render it can *steal focus* — the cursor jumps, or an in-progress screen-reader announcement is cut off. It sits at the intersection of performance and [accessibility](./lessons/L07-accessible-errors-focus.md), so a perf-only or a11y-only investigation each miss half of it. Corner it with the Profiler's highlight-updates: watch focus die exactly when the tree lights up. The fix — render isolation via field-level subscriptions — resolves the lag *and* the focus theft at once, because they were the same bug.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"I can't type in the field" looks like a broken event handler** but is usually the [controlled loop](./lessons/L01-controlled-inputs.md) severed — `value` bound with no `onChange` writing back. Read the model: value never changing on keystroke confirms it's the loop, not the handler logic.
- **"The error won't go away" looks like a broken validation rule** but is usually [stale metadata or a stuck error object](./lessons/L03-validation-timing-errors.md) — often on a field the user can't see (an unmounted conditional field or hidden step that kept its error). The schema-in-isolation test exonerates the rule and redirects you to the state.
- **"The server is rejecting valid data" looks like a server bug** but is often the client sending a subtly different shape than the schema expects — a number coerced to a string, a trimmed-vs-untrimmed value, a field the form dropped. Read the *actual request body* on the wire before you blame the backend.
- **"Autosave is broken" looks like a persistence-write bug** but is just as often a *read/hydration* bug — the draft is sitting right there in the store; recovery just isn't loading it. The store inspector settles which end in one look, and people waste hours on the wrong end by assuming.
- **"The form is slow" looks like a heavy validation or a slow network** but is usually the [re-render storm](./lessons/L10-forms-at-scale-architecture.md). Profile before you optimize anything — the Profiler will tell you whether you even have the problem you assumed, and most "slow form" hunches are wrong about the cause.
- **"Submit does nothing" looks like a dead handler** but is often a *silent client-side validation block* on an off-screen field — submit ran, found an invalid hidden field, and refused, with no visible error because that field never scrolled into view. Read `errors` and `isValid`; the model knows even when the screen doesn't.

---

## When to stop debugging

Root-causing is a luxury a live form doesn't always afford. The staff judgment is knowing when the *bug* stops being the priority and the *bleeding* becomes it.

**Mitigate first when data integrity or lost work is actively in play.** A form letting bad data through (a broken [trust boundary](./lessons/L05-mirrored-client-server-validation.md)) or losing user work (a broken [autosave](./lessons/L08-never-lose-user-work.md)) is corrupting truth or destroying effort *with every submission while you investigate*. That's a stop-the-bleed situation: roll back to the last good version or disable the affected path *first*, root-cause after. The cost of an extra hour of the bug is unbounded — you cannot un-lose a user's work, and bad rows in the database outlive the fix.

**Rollback-first when the blast radius is wide and the cause is unclear.** If a form regression is hitting a meaningful slice of users and you can't name the cause in the first fifteen minutes, revert to the known-good build and reproduce in a safe environment. A reproducible bug in staging is worth ten unreproducible minutes in prod, and rollback buys you the reproducibility for free.

**Preserve evidence while you stabilize** — this is the part that separates a clean recovery from one that erases its own trail. Before you roll back or disable a path, *capture*: snapshot the failing request/response pair from the network panel, export the telemetry slice showing the failure distribution and reasons, and save a repro (the exact values and steps). Forms are heavy with timing- and order-dependent bugs whose evidence evaporates the instant you deploy the fix — the stale-response race and the double-submit both vanish under a rollback and are murder to reconstruct later. Stabilize the users *and* keep the artifacts, so the calm root-cause afterward has something real to work from instead of a memory of a symptom.

The staff move is holding both promises even while triaging: stop the bad data, protect the unsaved work, then find out why — in that order.

## See also

- [Tools](./tools.md) — the instruments this playbook puts to work
- [The route up (concepts)](./concepts.md) — the 10 rungs whose failure modes this catalogs
- [Accessibility](../accessibility/_index.md) — deeper on the announce/focus failures of the a11y × perf bug
- [Optimistic UI and undo](../optimistic-ui-and-undo/_index.md) — recovery patterns behind lost-work-on-reject
- [File uploads and media](../file-uploads-and-media/_index.md) — the upload sub-transaction that fails on its own terms

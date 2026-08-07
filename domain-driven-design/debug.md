# Domain-Driven Design: Debugging at Staff Level

> When a DDD architecture goes wrong the compiler stays green — the failure is in the *model*, and diagnosing it means reading the smells the code emits, bisecting the boundaries, and knowing when to stop redrawing and stabilize.

"Debugging" here is not stepping through a stack trace. The bugs of this domain are *modeling defects*: boundaries drawn in the wrong place, a language that has decayed, an aggregate that's too big, a seam that leaks. They don't crash — they show up as friction, as cross-team breakage, as a single business change rippling through five modules that were never designed to flex together. The staff skill is treating that friction as a symptom with a diagnosable cause, running an ordered triage instead of thrashing, and having the judgment to mitigate a bad boundary rather than root-cause it under fire.

---

## How this layer fails

The characteristic failure modes of a DDD system, each specific to this discipline:

- **The canonical-model collision.** Two parts of the business share a word — "customer," "order," "account" — and someone built one unified model to serve them all. Now every team is coupled to every other team's changes through the god-object, and the symptom is chronic: a change for Sales keeps breaking Billing for reasons neither team can see. This is the single most common DDD failure and the one Rung 5 is built to prevent.

- **The giant aggregate.** A root pulled in everything that "relates" — customer, orders, line items, payments, shipments — so every write locks half the database and serializes unrelated work. It surfaces as contention, deadlocks, and transactions that grow unboundedly slow as the data grows.

- **The anemic core.** The core domain — the thing the company competes on — was built as a data-bag with all its logic spilled into service classes, while a generic subdomain got lovingly hand-crafted aggregates. The business rule lives nowhere you can point to, so every change to it is archaeology across a dozen services.

- **Language decay.** The ubiquitous language drifted from the code. The expert says "policy," the column says `coverage_record`, the API says `planItem`, and every seam between those names is a place defects breed and onboarding stalls. It's slow-onset and invisible until you go looking.

- **The fake boundary / distributed folder structure.** A service or micro-frontend split landed somewhere that was *not* a real context seam. It now pays the full operational tax — network calls, separate deploys, partial failure — while keeping every bit of the original coupling, because the things that change together are still forced to change together, only now across a network.

- **Event-driven theater.** A queue was placed between two things that are still synchronously dependent. It bought no real isolation, added latency, and made every bug harder to trace, because the "decoupling" was cosmetic.

- **The eventual-consistency leak.** A window that was supposed to be invisible became observable — a user sees a stale total, an event arrived twice and double-charged, an order references a customer that isn't there yet. The consistency trade of Rung 4 and Rung 7 was made correctly but its edge cases weren't handled.

---

## The triage sequence

The first fifteen minutes. Order matters, and each step is chosen to rule out the cheapest, most common cause before the expensive, rare one.

**First — listen for the language, not the stack trace.** Before touching architecture, ask what word is at the center of the pain. Nine times out of ten a chronic cross-team break traces to one overloaded term, and you can hear it in how the two teams describe the same bug differently. You look here first because it's the most common root cause *and* the cheapest to confirm — one conversation, no code. If two teams use different words for the thing that keeps breaking, you've likely found a context boundary hiding as a shared model.

**Second — locate the change that broke, and count how many modules it touched.** DDD's whole promise is that one business change is one code change. So measure the actual blast radius of the change that caused the pain: did "we now bill annually" touch one place or seven? A wide blast radius is the signature of a boundary in the wrong place. You do this second because it's still cheap (git history, not redesign) and it converts a vague "things feel coupled" into a number you can act on.

**Third — check whether the invariant even has a home.** Now ask: the rule that got violated or got hard to change — which aggregate owns it? If the answer is "it's enforced in three service methods" or "nowhere, really," you've found either an anemic core or a missing aggregate. This is third because it requires reading code, which is more expensive than the first two moves, and because the first two often already point you here.

The logic of the order: language is cheapest and most-often-wrong, so it's first; blast radius is a fast measurement that localizes the fault; invariant ownership is the deeper structural read you do once the first two have aimed you. You climb the cost curve deliberately, never opening with the expensive step.

---

## Localizing the fault

How you cut the search space in half in *this* domain, where the "code" is a set of boundaries:

- **Bisect by the word.** Take the term at the center of the pain and list every place it's defined — every glossary, every schema, every API field. If it has one honest meaning everywhere, the boundary is fine and the bug is elsewhere; if it has two, you've halved the problem to "these two contexts are fused." The word is your fastest bisection axis because linguistic friction maps directly onto context seams.

- **Bisect by change coupling.** For the change that hurt, split the touched modules into two halves and ask which half *had* to change together for a real business reason and which half changed only because of an accidental dependency. The accidental half is your fault region. This is the DDD analogue of `git bisect`: you're not bisecting commits, you're bisecting the coupling graph.

- **Bisect the aggregate by its invariants.** When a write is too slow or too contended, list every rule the aggregate currently enforces. Each rule that could tolerate eventual consistency with the rest is a cut line — everything on the far side of that line is a separate aggregate. You keep cutting until each aggregate protects exactly one invariant.

- **Bisect the seam by direction.** At a painful integration edge, ask "who controls this contract?" and "who's forced to absorb the other's changes?" The answer partitions the fix: if you're downstream and helpless, the fault region is your missing anti-corruption layer; if you're upstream and breaking people, the fault region is your unpublished, unversioned contract.

---

## The hard bugs

The classic nightmares of this domain and how a staff engineer corners each.

**The slow-boil canonical model.** There's no single moment it broke — the god-object accreted over two years and now every team is coupled through it, but no one change looks wrong. It's the DDD equivalent of a memory leak: invisible per-event, fatal in aggregate. You corner it by measuring *change coupling over time* — pull the history and show that a rising fraction of Sales changes force Billing changes. That trend line is the smoking gun the point-in-time view hides. The fix is to split the shared concept into per-context models and translate at the seam, extracting the most volatile context first.

**The heisenbug boundary that only fails during change.** The architecture works perfectly in steady state and only reveals its wrong boundary when the business tries to flex — a new pricing model, a new market. In calm times the fake boundary and the real boundary are indistinguishable. You can't reproduce it by staring at the running system; you corner it by *rehearsing a plausible future change on paper* — "if we added annual billing, what would we touch?" — and watching the blast radius. Staff engineers stress-test boundaries against hypothetical changes precisely because the defect is invisible until change arrives.

**The prod-only consistency leak.** Everything is correct in the test environment where events arrive once, in order, instantly — and wrong in production where an event arrives twice, out of order, or after a delay long enough for a user to notice. The double-charge, the phantom reference, the stale total. You corner it at the seam, not the symptom: verify the handler is genuinely idempotent under duplicate delivery, check whether ordering is actually assumed anywhere, and trace whether a dual-write is silently dropping events. The outbox pattern is usually both the diagnosis and the cure.

**The dual-write data-loss ghost.** Occasionally, an event that should have been published wasn't — the database commit succeeded and the publish failed, or vice versa — so two contexts silently disagree about reality and no error was ever logged. It's the hardest because the evidence is *absence*: a message that doesn't exist. You corner it by reconciliation, not by tracing — compare the two contexts' state and hunt for the divergence, then confirm the write path lacks the transactional outbox that would have made state-change and event-emission atomic.

**The over-modeled generic subdomain.** Not a runtime bug but a chronic drag: someone built a rich, invariant-heavy model for something that should have been bought or scripted, and now every trivial change to notifications or file storage costs a day. You corner it with the spend map — classify the subdomain honestly as generic, and the over-investment becomes visible as a line item you can delete.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"We just need one canonical schema and this stops."** The most seductive and most wrong. The chronic cross-team breakage *feels* like fragmentation begging to be unified, but unifying is what caused it. The tell that you're on this false trail: the proposed fix makes more teams depend on one model, not fewer. The real cure is more models, not one.

- **"Add a queue and they'll be decoupled."** A synchronous dependency that hurts looks like it wants a message bus. But if the two things are still logically synchronous, the queue is theater — it adds latency and debugging pain and decouples nothing. The tell: after the queue, one side still can't proceed until the other actually finishes.

- **"The core domain is fine, look how clean the code is."** People point at the beautifully modeled generic subdomain as evidence of health while the actual core rots as an anemic bag. Cleanliness in the wrong place is a false signal; ask *where* the rigor landed, not whether rigor exists.

- **"It's a performance problem, we need better hardware / caching."** A giant aggregate presents as slow writes and lock contention, which looks like an infrastructure problem. Throwing hardware at it buys a little time and hides the real cause — a boundary that forces unrelated work into one transaction. The tell: the contention tracks a *specific* write path, not general load.

- **"The boundaries are wrong, let's re-architect."** The opposite failure: blaming the model when the real issue is a decayed language or a missing ACL that could be fixed in place. Not every seam pain is a boundary pain; sometimes the boundary is right and only the translation at the edge is missing.

---

## When to stop debugging

The staff judgment is knowing that a wrong boundary is not an incident you root-cause in real time — it's a structural condition you *stabilize first and redraw deliberately later*. You stop root-causing and start mitigating when the cost of the current bleeding exceeds the cost of a temporary shim.

**Mitigate-first, redraw-later.** When a canonical-model collision is actively breaking a shipping deadline, you do not redraw three contexts under fire. You reach for the cheapest stabilizer: an anti-corruption layer that lets the hurting team translate the alien model at their edge and stop absorbing upstream churn *today*, buying the weeks you need to do the real split calmly. The ACL is explicitly a "pay now to stay free later" move (Rung 6), and it doubles as an incident stabilizer — it isolates the pain without committing you to a rushed redesign.

**Rollback-first for a bad split.** If a service or micro-frontend was carved off a fake boundary and is now generating cross-network breakage, the staff instinct is not to keep patching the seam — it's to recognize that the boundary was drawn wrong and that the honest move may be to collapse it back into one module, get the coupling co-located again, and *then* find the real seam before re-splitting. Distributed folder structure is not fixed by more distribution.

**Preserving evidence while you stabilize.** The trap is that mitigating erases the diagnosis. Before you install the ACL or roll back the split, capture what the failure *was*: the change-coupling numbers that proved the fusion, the specific term that carried two meanings, the blast radius of the change that broke. Write it into the context map and the glossary as a dated finding, because the redraw you do next month must be aimed by *this* evidence, and a shim that hides the symptom will also hide the data you needed. Stabilize the bleeding, but never let the stabilization delete the autopsy.

The line to hold: root-causing a model is worth it when the boundary is close to right and the fix is a language repair or a missing ACL; stabilizing-first is correct when the boundary is fundamentally wrong, because redrawing contexts is a deliberate, evidence-driven act and never a firefight.

---

## See also

- [Tools](./tools.md) — the instruments you diagnose with.
- [Concepts ladder](./concepts.md) — the ten rungs whose failures this playbook triages.
- [L06: context mapping](./lessons/L06-context-mapping.md) — the anti-corruption layer as both cure and stabilizer.
- [Event-driven architecture](../event-driven-architecture/_index.md) — deeper on idempotency, ordering, and the outbox pattern.
- [Microservices](../microservices/_index.md) — the fake-boundary split and how to avoid it.
- [Staff-level thinking](../staff-level-thinking/_index.md) — the mitigate-first, preserve-evidence judgment applied broadly.

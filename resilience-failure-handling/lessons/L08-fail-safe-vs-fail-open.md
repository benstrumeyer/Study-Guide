# L08 — Fail Safe vs Fail Open, and Designing the Degraded Path

## Intuition

Every resilience mechanism you've built so far — timeouts, retries, circuit breakers, bulkheads, load shedding — has the same shape: something detects trouble and refuses to proceed normally. A timeout gives up waiting. A breaker stops calling. A bulkhead runs out of room. A shedder rejects the request at the door.

And then what?

That's the question this lesson answers. "Refuse to proceed normally" is not a complete behavior — it's half of one. The other half is: what happens to the request instead? Does the user see an error? Do they see a stale cached answer? Does the system let them through without the check that would normally gate them? Does it block them entirely, even though the block itself might be wrong?

That fallback is not automatic and it is not neutral. Somebody decides it, whether they mean to or not. If nobody decides it on purpose, the default is whatever the code happens to do when an exception unwinds the stack — which is usually the worst possible choice, arrived at by accident. A `try/catch` that swallows an error and returns `true` just fail-opened a permission check. A null check that defaults to `[]` just fail-closed a product listing. Neither of those was a decision. Both of those were incidents waiting to be filed.

```ts
// BAD — the fallback is an accident of exception handling, not a decision
try {
  const score = await fraudService.check(order);
  return score.allow;
} catch {
  return true; // silently fails open; nobody chose this, nobody sees it fire
}

// GOOD — the fallback is a named, testable, instrumented code path
try {
  const score = await fraudService.check(order);
  return score.allow;
} catch (err) {
  return degradedFraudCheck(order, err);
}

function degradedFraudCheck(order: Order, err: Error): boolean {
  metrics.increment('checkout.fraud_check.degraded_fallback_total');
  if (order.totalCents >= 50000) return false; // fail safe above the cap
  queueForManualReview(order, err); // compensating control, 24h SLA
  return true; // fail open, capped and compensated, not silent
}
```

The fail-safe/fail-open question is a two-axis problem people collapse into one axis out of habit:

1. **Which way do you fail?** Toward denial/restriction (fail safe / fail closed) or toward permission/pass-through (fail open)?
2. **How loud is it?** Does the user/operator know degradation happened (loud), or does the system quietly serve a worse experience and hope nobody notices (silent)?

Getting axis 1 wrong on a security or money control is how breaches and losses happen. Getting axis 2 wrong is how you end up debugging "why did revenue dip 3% last Tuesday" three weeks later, because the degraded path fired silently and nobody wrote it down anywhere a human would see it.

The senior-engineer move here is not "always fail safe" or "always fail open" — both absolutist answers are wrong for different rows of the same system. The move is: build a table, one row per dependency, and force yourself to write the answer down before it happens in production instead of during it.

## What's actually happening

Every dependency call in your system has an implicit contract: "call me, and I'll answer, unless I can't — in which case here's what you get instead." Most code never writes the "unless I can't" clause explicitly. It just does whatever the language's error-propagation mechanism happens to do, which is usually to throw, and then whatever the nearest catch block happens to do, which is usually improvised on the spot by whoever wrote it, under time pressure, possibly at 2am.

Fail-safe vs fail-open is about making that clause explicit and correct. Two independent decisions live inside it:

**Decision 1 — direction of failure.** When the dependency backing a check is unavailable, do you:
- **Fail safe / fail closed**: default to the more restrictive outcome. Deny access, block the transaction, refuse the write, don't ship the order.
- **Fail open**: default to the more permissive outcome. Allow access, let the transaction through, accept the write, ship the order.

This is a tradeoff between two costs that are almost never symmetric: the cost of a false denial (you blocked something that should have gone through — usually availability/revenue/user-trust cost) versus the cost of a false permission (you let through something that should have been blocked — usually security/compliance/financial-loss cost). The right answer depends entirely on which cost is worse for that specific dependency, and it's often *different* on the same system for different features. Auth fails closed. A recommendation engine fails open. Same app.

**Decision 2 — visibility of the degradation.** Independent of which way you failed, does anyone find out?
- **Loud degradation**: the user sees a banner ("results may be incomplete"), the caller gets a `Degraded: true` flag in the response, an alert fires, a metric increments. Someone can act on it.
- **Silent degradation**: the system serves the fallback and nothing distinguishes it from the happy path. Cheaper to build, invisible to notice, and the reason "fail open" quietly becomes "fail open forever and nobody remembers this code path exists."

Silent-fail-open is the most dangerous quadrant in the whole 2x2, because it combines "we let it through" with "no one will ever ask why." It's how a rate limiter that fails open during a Redis outage becomes an unthrottled API for six hours, discovered only in the postmortem. Silent-fail-safe is less dangerous but still bad — a search index outage that silently returns zero results looks like "we have nothing" instead of "we're degraded," and users churn without ever filing the ticket that would tell you why.

Here's the four-quadrant map, because "fail-safe vs fail-open" alone hides half the decision:

| | **Loud** | **Silent** |
|---|---|---|
| **Fail safe (deny/restrict)** | Best default for security/money-sensitive paths. User told "can't verify right now, try again" or "temporarily unavailable." | Acceptable for low-stakes internal checks where a denial is self-evidently a system issue (e.g., an internal feature flag service down → feature just doesn't render, no explanation needed). |
| **Fail open (allow through)** | Acceptable when the availability cost of denial clearly outweighs the risk, AND you compensate — log it, alert on it, reconcile later. | The dangerous quadrant. Only ever acceptable for genuinely low-stakes, non-reversible-harm paths (e.g., a "related products" widget that just doesn't personalize). Never acceptable for auth, payments, or anything that grants capability. |

A concrete way to see why this isn't one decision but a table with many rows: take a single checkout flow.

- **Auth/session service down** → fail safe, loud. Deny the request, show "please sign in again," log at WARN. Letting an unauthenticated request through to checkout is a straight security hole.
- **Fraud-scoring service down** → this is the interesting one, and real companies genuinely disagree. Fail safe (block the order) protects against fraud loss but blocks 100% of legitimate orders during the outage — often a worse revenue hit than the fraud you're preventing. Fail open (let it through, unscored) trades a bounded, historically-known fraud rate for zero blocked legitimate revenue, *provided* you compensate: flag every order placed during the outage for after-the-fact review, and cap exposure with a dollar-amount ceiling (e.g., orders over $500 still block; under $500 fail open). This is a written business decision, not an engineering guess — it has to be signed off by whoever owns fraud-loss budget, because the engineer doesn't have the authority or the data to pick the number alone.
- **Inventory service down** → fail safe by default (don't oversell — refunding and apologizing costs more in trust than a "sorry, temporarily can't confirm stock" message), but loud, with a specific message rather than a generic error, and ideally a soft version: "we'll confirm availability and email you" rather than a hard block, if the business will accept eventual confirmation.
- **Recommendations/"you might also like" service down** → fail open, silent (or nearly — a debug flag, not a user-facing banner). Just don't render the widget. Nobody's safety or money is at stake; a banner would just be noise.
- **Tax-calculation service down** → fail safe, loud. Do not guess a tax rate and charge it — under-charging is a compliance liability, over-charging is a customer-trust liability, and neither is recoverable cleanly after the fact. Block checkout with a clear message instead.
- **Shipping-rate service down** → arguable middle case: fail open with a conservative flat-rate fallback (loud to the *ops team*, not necessarily to the customer) is common, because blocking checkout over a shipping quote is a worse outcome than eating a possibly-wrong shipping cost on a small percentage of orders. This only works if finance has agreed the flat-rate fallback's worst-case cost is acceptable.

Six dependencies, one checkout flow, and the "right" call bounces between fail-safe and fail-open depending on what's actually at risk on that specific row. That's the whole lesson in miniature: there is no house style of "we fail safe" or "we fail open" — there's a table, and someone has to fill it in deliberately, dependency by dependency, and write down *why*.

## The workflow

1. **Enumerate every external dependency in the feature.** Not just the obvious ones (payment gateway) — the quiet ones too (feature-flag service, config service, cache, rate limiter, fraud service, geo-IP lookup, third-party analytics beacon). If a call can fail and the code currently has a `catch` block around it, it's a row.

2. **For each dependency, ask: what does the code currently do on failure?** Read the actual catch block. Don't guess — go look. This step alone surfaces the accidental defaults: the swallowed exception that returns `true`, the empty-array fallback nobody chose on purpose. Write down what happens *today*, even if it's wrong. You need the baseline before you can say what should change.

3. **Classify the stakes of that dependency along two questions:**
   - What's the cost of a false denial here (blocking something that should have gone through)?
   - What's the cost of a false permission here (letting through something that should have been blocked)?
   
   If the false-permission cost involves money leaving the building, an unauthorized action, or a compliance violation — that's a security/money-sensitive row, and it needs a named owner's sign-off, not just an engineer's judgment call.

4. **Pick fail-safe or fail-open for that row, and write the one-sentence justification.** The justification is the artifact of this lesson — "we fail open here because X costs more than Y, and we cap exposure by Z" is a sentence a security reviewer or a finance stakeholder can actually evaluate and veto. "We fail open here" with no justification is not a decision, it's a guess with confidence.

5. **Pick loud or silent independently.** Default bias: loud unless you have a specific reason silence is fine (truly cosmetic feature, zero downstream consequence, high noise-to-signal ratio if you alert on it). When in doubt, make it loud but rate-limited (alert once per incident, not once per request).

6. **Implement the fallback as an explicit code path, not an accident of exception handling.** This usually means a named function (`degradedFraudCheck()`, not a bare `catch {}`) so the fallback behavior is discoverable by someone reading the code six months later, and testable in isolation.

7. **Instrument the fallback.** Every time a degraded path fires, increment a metric (`checkout.fraud_check.degraded_fallback_total`) and, for loud rows, emit a log line with enough context to reconstruct what happened. If you can't see how often your fallback fires, you can't know if "temporary degraded mode" quietly became "permanent unmonitored mode" — see L09 for closing this loop with drills that force the path to fire on purpose.

8. **Review the table with whoever owns risk for the security/money rows**, not just engineering. This is the step people skip, and it's the step that turns "the engineer's best guess" into an accountable, revisitable organizational decision. Put a review date on the row — dependencies' risk profiles change as the business changes (a fraud-scoring service that was "advisory only" at $2M/year GMV might need re-evaluating at $200M/year GMV).

## Produce the artifact

Below is a fail-safe/fail-open decision table for a single feature — **checkout** — covering every dependency the flow touches, its degraded-path behavior, and a written justification on the security/money-sensitive rows. This is the exact shape to reproduce for whatever feature you're hardening.

| # | Dependency | Fails as | Direction | Visibility | Degraded-path behavior | Justification (required on security/$ rows) |
|---|---|---|---|---|---|---|
| 1 | Auth/session service | Timeout / 5xx | **Fail safe** | Loud | Deny request, return 401, redirect to re-login. No checkout proceeds unauthenticated. | An unauthenticated checkout is a straight capability leak — anyone could complete an order as anyone. False-denial cost (an already-logged-in user has to log in again) is a minor annoyance; false-permission cost (unauthenticated purchases) is unbounded. Fail safe is not a close call. |
| 2 | Fraud-scoring service | Timeout / circuit open | **Fail open, capped** | Loud (ops-facing) | Orders **under $500**: proceed unscored, tag `fraud_check: skipped`, queue for manual post-hoc review within 24h. Orders **$500+**: fail safe, block with "please try again shortly." | Blocking 100% of orders during a fraud-service outage costs more in lost legitimate revenue than the historical fraud rate on sub-$500 orders costs in losses — Finance/Risk signed off on the $500 cap and the 24h reconciliation SLA. Above the cap, the exposure per order is high enough that blocking is cheaper than the risk. Reviewed quarterly against actual fraud-loss data. |
| 3 | Inventory/stock service | Timeout | **Fail safe** | Loud | Block "Place Order" button, show "Confirming availability — this may take a moment," retry with backoff (see L04); if still down after budget, show "temporarily unable to confirm stock, please try again." | Overselling triggers refunds, apology emails, and repeat-customer trust loss that costs more than a delayed or occasionally-blocked order. Also a customer-trust/brand-risk row even though no security boundary is crossed — the false-denial cost here is still lower than the false-permission cost. |
| 4 | Tax-calculation service | Timeout / 5xx | **Fail safe** | Loud | Block checkout entirely: "unable to calculate tax right now." No estimated/default tax rate is ever charged. | Under- or over-charging tax is a compliance and refund liability with no clean after-the-fact fix — you can't "silently reconcile" a wrong tax charge across every US jurisdiction. The false-denial cost (delayed checkout) is fully recoverable; the false-permission cost (wrong tax charged at scale) is not. |
| 5 | Payment gateway (charge authorization) | Timeout / 5xx | **Fail safe** | Loud | Do not charge. Show "payment could not be processed, please try again." Idempotency key (L03) ensures a retried charge can't double-bill. | This is the clearest fail-safe row in the table — a false permission here means charging (or double-charging) a customer without a confirmed authorization. No cap, no partial fail-open variant is acceptable. |
| 6 | Shipping-rate service | Timeout | **Fail open, flat-rate fallback** | Loud (ops-facing only) | Serve a conservative flat rate ($9.99 standard) instead of the live quote; tag order `shipping_rate: fallback` for later cost reconciliation. | Blocking checkout over a shipping quote is a worse business outcome than eating an occasionally-wrong shipping margin on a small percentage of orders — Finance approved the flat-rate ceiling as bounded, recoverable exposure (unlike fraud or tax, a wrong shipping charge is a small, capped dollar delta per order). |
| 7 | Recommendation ("you might also like") service | Timeout | **Fail open** | Silent (debug-log only) | Simply don't render the widget. Page loads normally without it. | Zero security/financial stakes — the false-permission cost of "showing checkout without recommendations" is nothing. Loud visibility here would just be alert noise; a debug counter is enough to notice if it's *always* down. |
| 8 | Cache layer (product/price cache) | Connection refused | **Fail open (to origin), safe on stale data** | Silent for cache miss; **loud** if origin is *also* down | Cache miss → read through to origin DB/service. If origin also down → fail safe on the read: block checkout rather than serve a possibly-stale price (a stale price is a money-accuracy problem, same family as tax). | Falling through to the source of truth on a cache miss is normal, silent, and safe. But if there's no source of truth left to check, guessing a price from stale data risks charging the wrong amount — same justification family as row 5, applied to price integrity rather than authorization. |
| 9 | Feature-flag/config service | Timeout | **Fail safe to last-known-good config**, not to a hardcoded default | Loud if using stale config past a staleness threshold (e.g., >10 min old) | Serve the last successfully-fetched flag values from local cache. If cache itself is empty (cold start, no prior fetch), fail safe to the most conservative flags (all experiments off, checkout in its simplest known-working mode). | A flag service outage shouldn't silently flip experimental checkout variants on for everyone, nor should it silently disable safety flags (e.g., a "require CVV re-entry" flag defaulting to off because the flag service is down would be a fail-open security regression hiding inside a config problem). |

**How to read this table as the deliverable**: rows 1, 4, 5 are unambiguous fail-safe with no negotiation — security/compliance/payment integrity, full stop. Row 2 is the one that required an actual negotiated business decision (the $500 cap didn't come from an engineer's intuition — it came from Risk pricing the tradeoff). Rows 6 and 8 show that "fail open" is fine when the exposure is small and bounded, and that the same dependency can need *different* answers depending on which sub-case fires (cache miss vs. cache-and-origin-both-down). Row 9 shows the subtlety that a "fail open" default (serve nothing/serve defaults) can accidentally fail open on a security-relevant flag buried inside an unrelated config system — this is exactly the kind of row that gets missed if you don't force yourself to walk every dependency instead of just the "obvious" ones.

## Pitfalls

- **Treating it as one system-wide policy instead of a per-dependency decision.** "We fail open" or "we fail safe" as a blanket engineering value is a category error — it's answering a question that has to be answered per-row, weighing that row's specific false-denial and false-permission costs.

- **Letting the exception-handling mechanism make the decision by accident.** A bare `catch (e) { return true }` or `catch (e) { return [] }` is a fail-open or fail-safe decision nobody actually made. Grep your codebase for empty or near-empty catch blocks around security- and money-relevant calls; you will find undocumented policy hiding there.

- **Silent fail-open on anything that grants capability.** The single most dangerous pattern in this lesson: a permission check, a rate limiter, or a fraud gate that fails open *and* fails silently. It looks fine in every dashboard because nothing errors — it just quietly stops protecting anything. This is the pattern behind a disproportionate share of real "how did this get through" incidents.

- **Confusing "degraded" with "broken."** A well-designed degraded path is a *feature*, not a bug — it's the system doing exactly what it was designed to do under stress. Don't page someone at 3am for a properly-functioning fail-open fallback on the recommendations widget. Do page someone for a fail-safe payment block that's been open for ten minutes, because that's blocking revenue and needs a human.

- **No expiry or reconciliation on fail-open compensating actions.** If you fail open with "queue for manual review," that queue needs an owner and an SLA, or "reviewed within 24h" quietly becomes "reviewed never." A fail-open decision without its compensating control is just an unguarded fail-open decision with extra steps.

- **Picking the fallback based on what's easy to code instead of what's right for the business.** Returning an empty list is often the path of least resistance regardless of whether "empty" means "no results" (fine) or "no permissions" (very much not fine). The right fallback value is a business decision disguised as a coding convenience; don't let the convenience win.

- **Forgetting that "fail safe" has a UX cost too, and someone owns that cost.** Blocking is not free — it's a conscious trade of availability for safety, and the team that owns conversion/revenue needs to be in the room when you pick "block" as the default, the same way Risk needs to be in the room when you pick "allow."

- **No review cadence.** The right answer for row 2 above at $2M GMV/year is not the right answer at $200M GMV/year — the dollar cap on fail-open fraud exposure needs a revisit date, not a "set once, forget forever" status.

## Terms used

- **Fail safe / fail closed** — on failure, default to the more restrictive outcome (deny, block, refuse).
- **Fail open** — on failure, default to the more permissive outcome (allow, proceed, accept).
- **Graceful degradation** — the system continues operating in a reduced but defined capacity rather than failing entirely when a dependency is unavailable.
- **Degraded path** — the specific, designed code path that executes instead of the happy path when a fallback condition triggers.
- **Loud degradation** — the fallback is visible: logged, alerted, flagged in the response, or shown to the user.
- **Silent degradation** — the fallback is invisible: nothing distinguishes degraded behavior from normal behavior to any observer.
- **False denial** — the cost incurred when a fail-safe default blocks something that should have been allowed.
- **False permission** — the cost incurred when a fail-open default allows something that should have been blocked.
- **Compensating control** — an action paired with a fail-open decision that bounds or reconciles its risk after the fact (e.g., post-hoc fraud review, cost reconciliation).
- **Bounded exposure** — a fail-open fallback capped by a limit (dollar amount, request count, time window) so the worst case is known and acceptable in advance.

## Going deeper

- This lesson is downstream of everything before it in this guide: a circuit breaker (L05) or a load shedder (L07) opening is the *trigger*; this lesson is about the *fallback* that fires once it does. Neither mechanism is complete without a designed answer to "and then what."
- The next lesson, L09, is how you prove these tables are true in production rather than aspirational in a markdown file — chaos engineering and game days that force each row to fire on purpose so you can watch the fallback and the instrumentation actually work.
- L10 covers how this stops being one engineer's judgment call and becomes an organizational default — a design-review gate that requires this table before a feature ships, with a named tradeoff owner for the security/money rows.
- Related corpus guides: `../threat-modeling/_index.md` for reasoning about the false-permission side of this table as an attacker would; `../slos-and-alerting/_index.md` for how "degraded path fired" becomes a metric with a sensible alert threshold instead of noise; `../incident-response/_index.md` for what happens when a fail-safe default itself becomes the incident (e.g., a payment gateway blip that fail-safes correctly but for so long it becomes its own outage).

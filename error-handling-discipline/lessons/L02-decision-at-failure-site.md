# L02 — The Decision at the Failure Site

**One-line:** At the exact line where something goes wrong, decide whether to continue degraded, retry, or halt — stop treating every catch block as the same choice.

## Intuition

Picture a checkout flow. Inventory check fails. Payment gateway times out. The audit-log write throws. The confirmation email fails to send. Four errors, four `catch` blocks — and in most codebases, all four get treated the same way: log it, maybe rethrow, move on. That sameness is the bug.

Those four failures are not the same event wearing different clothes. One of them (payment gateway timeout) could mean the customer gets charged twice if you retry carelessly. One of them (email failure) means literally nothing to the business outcome — the order still happened. One of them (inventory service unreachable) is probably transient and worth one more try. One of them (audit log write failed) means you can still ship the order, but you now owe someone a page because compliance data is missing.

Four errors. Four different right answers. The skill this lesson teaches is not "how do I catch an error" — you already know how to write `try/catch`. The skill is: **at the instant you're standing at the failure site, with full knowledge of what just broke and what state the system is in, which of a small number of legitimate responses do you pick, and can you defend that choice in one sentence?**

Get this wrong in one direction and you retry a non-idempotent charge into a double billing incident. Get it wrong in the other direction and you crash a whole request-handling process because a single user typed a malformed email address. Both are "the code did something with an error." Only one of them was the right call.

## What's actually happening

Every `catch` block, every `if (err)` branch, every `.orElse()` — these are not just syntax for "handle the error." Each one is a **policy decision made once, by whoever wrote that line, and then executed identically every single time that code path runs.** The decision gets baked in and forgotten. Nobody re-derives it at 3 a.m. during an incident; the code just does what it was told, forever, regardless of whether the original author's judgment was sound.

That decision resolves to one of four outcomes. Not two (which is where most engineers stop):

| Decision | Meaning | Unit of retreat |
|---|---|---|
| **Continue** | Proceed as if the failure didn't happen. The failed step was optional to the outcome. | none — outcome unaffected |
| **Degrade** | Proceed, but with a reduced guarantee, a fallback value, or a flagged-incomplete result. | the guarantee, not the operation |
| **Retry** | Attempt the same operation again, bounded, because the failure looks transient and the operation is safe to repeat. | the attempt |
| **Halt** | Stop the current unit of work (return an error to the caller) or stop the process entirely (crash/restart), because continuing would be worse than stopping. | the request, or the process |

"Recoverable vs. fatal" is the coarse first cut people reach for, and it's useful — but it collapses too much. An error can be *recoverable* (the system can keep running) and still deserve **halt** for this one request, because the request's precondition is now false (bad input, expired auth). An error can be *fatal to this attempt* and still deserve **retry**, because the fault was transient (a TCP reset) and the operation is idempotent. The real axis isn't "can we survive" — it's "what does the evidence at this exact site tell us about what happens if we keep going."

Two more frames sit underneath every one of these decisions:

**Fail-fast vs. fail-safe.** Fail-fast says: the moment you detect an invariant violation or an inconsistent state, stop immediately and surface it loudly, because *any* further work done on top of bad state compounds the damage and makes root-causing harder. Fail-safe says: keep the system available by degrading gracefully, because for this particular failure, partial service beats no service, and the cost of stopping is higher than the cost of degrading. Neither is "more correct" — they're a tradeoff you pick per failure site based on what the failure actually threatens. A null pointer from a bug in your own code, mid-transaction, with state already half-written? Fail-fast — halt before you write more garbage. A recommendation service timing out while rendering a product page? Fail-safe — show the page without recommendations.

**The cost of misjudging severity is asymmetric, and it's asymmetric in both directions.**

- **Treating a fatal error as recoverable** (retrying, continuing, or degrading past something you shouldn't have): you get double-charged customers, corrupted downstream state, a poison message that gets redelivered until it takes the queue down with it, or a security check that got "handled" into a silent bypass. This is the scarier failure mode because it doesn't announce itself — the system looks healthy while it quietly corrupts data or money.
- **Treating a recoverable error as fatal** (halting when you didn't need to): you get a service that falls over because one user submitted a malformed date, a process that crash-loops on the first flaky DNS lookup, alert fatigue from pages that fire on completely benign, self-healing blips, and a team that starts ignoring alerts because most of them are noise. This is the more common failure mode in junior code — over-eager `throw` and process-level crashes for things that were never going to threaten correctness.

Both directions have a name in this house style: **misjudging severity at the failure site.** The rest of this lesson is a repeatable procedure for not doing that.

This is not a hypothetical cost. Knight Capital's 2012 trading incident is the canonical example: a stale flag on one of eight production servers caused a dead code path to activate during a deploy. The system detected abnormal order behavior but the failure site's decision was, in effect, "continue" — keep sending orders — rather than "halt." Forty-five minutes and $440 million later, the firm was insolvent. Nobody set out to build a system that bankrupts itself in under an hour; the outcome was the accumulated result of failure-site decisions that were never explicitly made, just defaulted into. The lesson generalizes past finance: any system where "keep going" is silently the default answer at every error site is one bad assumption away from doing a lot of damage very quickly, because computers execute wrong decisions exactly as fast and exactly as tirelessly as right ones.

Two axes make the decision at each site sharper than "how bad does this feel":

| Axis | Question | Pushes toward |
|---|---|---|
| **Reversible vs. irreversible** | If this decision turns out wrong, can it be undone (rollback, compensating transaction, retry-safe) or is it permanent (money sent, email delivered, record deleted)? | Irreversible → halt or degrade, never blind retry |
| **Contained vs. uncontained blast radius** | Does the damage stay inside this request, or can it leak into shared state, other tenants, or the process itself? | Uncontained → halt the process, not just the unit |

Cross these two axes and most ambiguous cases resolve quickly: reversible + contained is where retry and continue live comfortably; irreversible + uncontained is where you halt without debate, even if the immediate symptom looks minor.

## The workflow

Run this sequence at *every* error site — not once per codebase, once per site, because the right answer depends on what that specific operation touches.

1. **Classify the error first.** Is this an *expected* domain condition (invalid input, resource not found, insufficient funds — see [[L01-taxonomy-of-errors]]) or an *unexpected* fault (null deref, assertion failure, out-of-memory)? Expected errors are candidates for continue/degrade/retry. Unexpected faults are default-halt until proven otherwise — you don't know what else broke.

2. **Ask: is my state still trustworthy after this?** If the failure happened mid-mutation and you can't tell whether a write landed (partial DB commit, torn file write, ambiguous ack from a downstream service), the answer is usually **halt.** Continuing to operate on state you can no longer reason about is how one error becomes three.

3. **Ask: is the operation idempotent, and does the failure look transient?** Network blip, 503, connection reset, lock contention — these often resolve on their own. If retrying twice produces the same *result* as retrying once (idempotent), **retry** with a bounded count and backoff. If the operation is not idempotent (charge a card, send an email, decrement stock) do not blind-retry; either make it idempotent first (idempotency key, dedupe token) or fall through to halt/degrade instead.

4. **Ask: can the caller still get a correct outcome if I skip this step entirely?** If the step was auxiliary to the actual contract (telemetry ping, non-critical cache warm, best-effort notification), **continue** — log it, move on, don't let it affect the primary outcome.

5. **Ask: can I produce a result that's still correct, just less complete, and can I say so honestly?** If yes — cached-but-stale data, a fallback provider, a partial result explicitly marked incomplete — **degrade.** The key discipline here is that degrade must be *labeled*, not silent (an unlabeled degrade is just continue wearing a disguise, and it will bite someone downstream who assumed full fidelity).

6. **If none of the above hold and the damage is contained to this one request:** **halt the unit of work** — return an error to the caller, roll back what you can, leave the process running.

7. **If the damage is not contained — you don't know the blast radius, or continuing risks corrupting shared/global state:** **halt the process.** Crash, let a supervisor (systemd, Kubernetes, a process manager) restart you into known-good state. This is the "let it crash" philosophy from Erlang/OTP applied deliberately, not as a crutch for lazy error handling.

8. **Write the decision down at the site.** A one-line comment or a structured log field (`decision: "retry", reason: "transient network, idempotent GET"`) turns an implicit, forgettable choice into an explicit, reviewable one. This is the artifact for this lesson, and it should become habitual for every error path you write from here on.

```mermaid
flowchart TD
    A["Classify the error<br/>(L01: expected vs unexpected)"] --> B{"Unexpected fault,<br/>blast radius unknown?"}
    B -->|"Yes"| Halt2["HALT the process"]
    B -->|"No"| C{"Is state still<br/>trustworthy after this?"}
    C -->|"No, torn write"| Halt1["HALT the unit"]
    C -->|"Yes"| D{"Idempotent and<br/>looks transient?"}
    D -->|"Yes"| Retry["RETRY (bounded, backoff)"]
    D -->|"No"| E{"Caller still correct<br/>if step is skipped?"}
    E -->|"Yes, auxiliary"| Continue["CONTINUE"]
    E -->|"No"| F{"Can produce a labeled,<br/>less-complete result?"}
    F -->|"Yes"| Degrade["DEGRADE (labeled)"]
    F -->|"No, damage contained"| Halt1
```
*The failure-site decision procedure: four legitimate destinations — continue, degrade, retry, halt — never a fifth.*

Notice what this procedure is *not*: it is not "wrap everything in try/catch and log." Logging is orthogonal to the decision (see [[L07-no-error-dies-silently]] for the observability half of this). The decision is about what the *control flow* does next, not whether you wrote a log line.

## Produce the artifact

Take one real function from your own codebase — pick one with at least three distinct error-producing calls (a network call, a DB write, and something optional like a notification or cache update is an ideal shape). For every `catch`, every early-return-on-error, and every place you swallow or translate an error, add an inline decision tag:

```
// DECISION: <continue | degrade | retry | halt> — <one sentence why>
```

Then append a short table underneath summarizing all of them. Below is a worked example — an order-submission function with four error paths, each landing on a different decision, so you can see all four justified side by side.

```ts
async function submitOrder(order: OrderRequest): Promise<OrderResult> {
  // 1. Validate input — programmer/domain contract violation if this fails.
  const validation = validateOrder(order);
  if (!validation.ok) {
    // DECISION: HALT (unit) — invalid input is an expected domain error,
    // but there is no correct order to submit; nothing downstream should run.
    return { status: 400, error: validation.error };
  }

  // 2. Reserve inventory — network call to an idempotent read+reserve endpoint.
  let reservation;
  try {
    reservation = await inventoryClient.reserve(order.items, {
      idempotencyKey: order.id,
    });
  } catch (err) {
    if (isTransient(err) && attempt < MAX_RETRIES) {
      // DECISION: RETRY (bounded, backoff) — reserve() is idempotent via
      // idempotencyKey, and transient network errors are the dominant
      // failure mode for this call; retrying is strictly cheaper than
      // failing a valid order over a momentary blip.
      return submitOrder(order); // (illustrative — real code increments attempt + backoff)
    }
    // DECISION: HALT (unit) — inventory state is unknown after retries
    // are exhausted; proceeding to charge the customer without a
    // confirmed reservation risks selling stock that isn't there.
    throw new OrderFailedError('inventory unavailable', { cause: err });
  }

  // 3. Charge payment — NOT safe to blind-retry (risk of double charge).
  let charge;
  try {
    charge = await paymentGateway.charge(order.total, {
      idempotencyKey: order.id, // same key => gateway dedupes retries itself
    });
  } catch (err) {
    if (err.code === 'GATEWAY_TIMEOUT') {
      // DECISION: RETRY (once, same idempotency key) — the gateway
      // contractually dedupes on idempotencyKey, so a single retry is
      // safe even though a raw charge() call would not be.
      charge = await paymentGateway.charge(order.total, {
        idempotencyKey: order.id,
      });
    } else {
      // DECISION: HALT (unit) — declined card, fraud hold, or unknown
      // gateway error must stop the order; the inventory reservation
      // is released via compensating action, not silently left dangling.
      await inventoryClient.release(reservation.id);
      throw new OrderFailedError('payment failed', { cause: err });
    }
  }

  // 4. Write audit record — required for compliance, but the order is
  //    already real (money moved). Failing here should not un-charge
  //    the customer.
  try {
    await auditLog.write({ orderId: order.id, charge, reservation });
  } catch (err) {
    // DECISION: DEGRADE — the order stands; write to a fallback durable
    // queue for later replay and flag the order as "audit-pending" so
    // compliance can reconcile it. Returning success but labeling the
    // gap, not pretending nothing happened.
    await auditFallbackQueue.push({ orderId: order.id, charge, reservation });
    order.flags.push('audit-pending');
  }

  // 5. Send confirmation email — pure notification, no correctness impact.
  try {
    await emailClient.sendConfirmation(order.customerEmail, charge);
  } catch (err) {
    // DECISION: CONTINUE — the order succeeded regardless of whether the
    // email sends; log for visibility and move on. Retrying here just
    // delays the response for zero benefit to order correctness.
    logger.warn('confirmation email failed', { orderId: order.id, err });
  }

  return { status: 200, orderId: order.id, charge };
}
```

**Decision summary table (the artifact's required companion):**

| Error path | Decision | One-sentence justification |
|---|---|---|
| Input validation failure | Halt (unit) | No valid order exists to act on; nothing downstream is safe to run. |
| Inventory reserve — transient | Retry (bounded) | Call is idempotent via key; transient faults dominate this failure class. |
| Inventory reserve — exhausted | Halt (unit) | Unknown reservation state; proceeding risks overselling stock. |
| Payment charge — gateway timeout | Retry (once, idempotent) | Gateway dedupes on idempotency key, so a retry cannot double-charge. |
| Payment charge — declined/other | Halt (unit) + compensate | Order cannot proceed; must release the inventory hold to avoid a stuck reservation. |
| Audit log write | Degrade | Order is already real; queue for replay and label the order, don't fail it. |
| Confirmation email | Continue | Zero correctness impact; log and move on. |

If your own function has an error path that doesn't fit cleanly into one of the four decisions, that's a signal you haven't finished classifying it yet — go back to step 1 of the workflow.

## Pitfalls

Every one of these has the same shape: the decision at the failure site was made by default, by habit, or by copy-paste — never actually re-derived against the specific operation's idempotency, blast radius, and reversibility.

- **The Optimistic Catch.** A single `try` block wraps five unrelated calls (network, parsing, DB write, cache) and one `catch` treats all five failures identically. Different failures inside the same block almost always deserve different decisions — split the try blocks along decision boundaries, not along "looks tidy" boundaries.
- **Retry storms on non-idempotent operations.** Retrying a charge, an email send, or a non-idempotent POST without a dedupe key is how you get double billing and duplicate notifications. Idempotency is a *precondition* for retry, not an afterthought — see [[L09-partial-failure-distributed]].
- **Unbounded or unbacked-off retry.** A `while (true) { try again }` loop with no cap and no delay turns one slow dependency into a self-inflicted denial-of-service against that dependency (and often against yourself, via connection pool exhaustion).
- **Halting too eagerly on expected domain errors.** Crashing the process — or failing an entire batch job — because one record in a thousand had a malformed field is fail-fast applied to the wrong scope. The malformed record deserves a halt at the *record* level, not the *process* level.
- **Degrading without labeling it.** Returning stale cache data or a partial result and calling it success, with no flag telling the caller the guarantee was reduced, is a silent continue wearing degrade's name. Anyone downstream who assumes full fidelity gets burned later, and it's much harder to trace back to this decision.
- **Confusing "caught" with "handled."** A `catch (err) { throw err; }` or a catch that logs and rethrows the exact same error hasn't made a decision at all — it's decoration. If you're not changing the error, adding context, or altering control flow, don't catch it; let it propagate (see [[L04-propagate-or-handle]]).
- **Copy-pasting a catch block into a new context without re-deriving the decision.** The `continue`-on-email-failure pattern is correct for a confirmation email. Pasted verbatim onto a "send the password reset link" call, it silently strands a user who can never recover their account. The decision was never re-evaluated for the new blast radius.
- **Ignoring blast radius when picking continue vs. degrade vs. halt.** The decision at the failure site is incomplete without asking who else is affected if you're wrong — see [[L08-containing-blast-radius]] for the structural half of this question (bulkheads, circuit breakers, timeout budgets) that this lesson assumes exists underneath it.
- **Treating "it hasn't failed in production yet" as evidence the decision is correct.** A decision to retry a non-idempotent call, or to continue past a partial write, can look fine for months if the transient-failure rate is low — right up until a dependency has a bad day and every latent double-charge or corrupted record surfaces at once. Absence of symptoms is not the same as a correct decision.

## Terms used

- **Recoverable error** — a failure after which the system (or this unit of work) can continue operating correctly, possibly with a different plan.
- **Fatal error** — a failure after which continuing is more dangerous than stopping, because state, safety, or correctness can no longer be guaranteed.
- **Fail-fast** — stop immediately at the first sign of an invariant violation, to prevent bad state from propagating and to make the fault easier to diagnose.
- **Fail-safe (fail-open in availability terms, fail-closed in security terms)** — keep operating in a reduced but still-correct mode rather than stopping outright, because partial availability beats none.
- **Blast radius** — the scope of what's affected if a decision at this failure site turns out to be wrong (one request? one user? the whole process? a shared resource other tenants depend on?).
- **Idempotency** — a property of an operation where performing it N times has the same effect as performing it once; the precondition that makes retry safe.
- **Poison message** — a message/job that fails every time it's processed (not transiently), and will be redelivered forever unless something halts the retry loop and routes it aside.
- **Backoff** — increasing the delay between retry attempts (often exponential, often with jitter) so retries don't pile up into a thundering herd against an already-struggling dependency.
- **Degrade (mode)** — proceeding with a reduced, explicitly labeled guarantee rather than the full one, as distinct from silently continuing as if nothing changed.
- **Halt (unit vs. process)** — stopping just the current request/job (return an error, roll back, keep serving other traffic) versus stopping the entire process (crash and rely on a supervisor to restart into known-good state).

## Going deeper

- [[L01-taxonomy-of-errors]] — this lesson assumes you can already tell an expected domain error from an unexpected fault; that classification is step 1 of the workflow above.
- [[L03-error-envelope-design]] — once you've decided *what* to do, the envelope carries *why* forward to whoever handles it next.
- [[L04-propagate-or-handle]] — the sibling question to this one: if the decision is "not my call," who owns the catch block?
- [[L05-boundary-translation]] — the decision often changes shape at a boundary; an internal retry can become an external 503 without exposing the retry.
- [[L06-fail-closed-vs-fail-open]] — the security-flavored specialization of fail-fast vs. fail-safe: when uncertain, which default protects the system?
- [[L07-no-error-dies-silently]] — the observability discipline that must accompany every decision made here, especially degrade and continue.
- [[L08-containing-blast-radius]] — the structural mechanisms (bulkheads, circuit breakers, timeout budgets) that make "halt the unit, not the process" actually safe to choose.
- [[L09-partial-failure-distributed]] — retry and idempotency, generalized to sagas, dead-letter queues, and poison messages across service boundaries.
- [[L10-architect-org-standard]] — how one team's failure-site judgment becomes a written, enforced standard everyone else can follow without re-deriving it from scratch.
- `../sre-reliability-engineering/_index.md` — fail-fast/fail-safe is the same tradeoff SRE makes at the system level via error budgets: how much degraded service is acceptable before you stop the bleeding.
- `../incident-response/_index.md` — nearly every postmortem you'll ever read has a line that says "we retried a non-idempotent call" or "we didn't halt when we should have" — this lesson is the preventative version of that sentence.
- `../slos-and-alerting/_index.md` — halting too eagerly on recoverable errors is one of the biggest sources of alert fatigue; the decision made here directly shapes what your on-call gets paged for.
- `../engineering-safely/_index.md` — the broader discipline of designing systems where the cost of a wrong guess at a failure site is bounded and recoverable by construction.
- `../distributed-systems/_index.md` — retry-with-idempotency and partial failure get much harder once the call crosses a network boundary you don't control; this lesson's workflow still applies, just with less certainty at each step.

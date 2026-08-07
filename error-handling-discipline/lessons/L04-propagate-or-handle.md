# L04 — Propagate or Handle: The Rule for Every Catch Block

## Intuition

Open almost any codebase and you'll find this shape, dozens or hundreds of times:

```javascript
try {
  return await chargeCard(order);
} catch (err) {
  console.error('chargeCard failed', err);
  throw err;
}
```

This code does nothing. It catches an error it cannot act on, prints a line that duplicates what a proper logger or the caller's own handler would already produce, and rethrows the exact same failure. It's ceremony — the programming equivalent of picking up a ringing phone, saying "hold on, let me get that for you," and handing the receiver to the person standing right next to you who was going to answer it anyway.

Multiply that by every layer in a five-layer call stack and you get **catch-log-rethrow spam**: the same error logged five times under five different messages, a stack trace that's been re-wrapped so many times the original cause is buried or gone, and an on-call engineer at 3am trying to figure out which of the five log lines is the *real* error and which four are echoes.

The fix is one question, asked at every catch block you're tempted to write:

> **Can this exact frame do something the caller can't?**

If yes — you have unique context here (you know the retry budget, you know the fallback value, you know how to translate this into a domain-meaningful response) — then **handle** it: catch, act, and stop the exception's journey. If no — you're just a pipe between the thing that failed and the thing that knows what to do about it — then **propagate**: don't catch at all, or if you must touch it (to add context), rethrow a *wrapped* error that preserves the original cause and let it keep climbing.

This lesson is the discipline that ends catch-and-ignore (silently swallowing failures — L07's territory) and catch-log-rethrow (silently *diluting* them) in one move. It's also where **error laundering** gets defined and named: the specific failure mode where propagation strips or replaces the original cause, so by the time an error reaches someone who could diagnose it, the evidence is gone.

## What's actually happening

### Two verbs, one exception

Every catch block is a fork in the road with exactly two honest destinations:

- **Handle** — you fully resolve the error at this frame. Execution continues normally past this point. The caller never knows a failure happened (or knows via a domain-meaningful return value, not an exception). This is a real decision, backed by real capability: you have a fallback, a retry loop, a default value, or you can translate the failure into a state the rest of the system understands.
- **Propagate** — you do not resolve it here. You either don't catch it at all (best — let it climb the stack untouched), or you catch it briefly to attach context and then rethrow, preserving the ability of someone higher up (or outside the process entirely) to see what actually happened.

There is no honest third option. "Catch, log, rethrow the *same* object" *looks* like a third option but it's actually propagation wearing a costume — the error still climbs, but now with a side effect (a log line) that's usually redundant, and a lie: it implies at this call site "we did something about this," when the log statement did nothing the exception mechanism wasn't already going to do at the frame that actually handles it.

### The ownership question, not the "how" question

The critical reframe: **the decision to catch is a decision about who owns the response to this failure, not a decision about who happened to be nearest the code that threw.** Most catch-log-rethrow code exists because someone reflexively wrapped a call in try/catch — a habit borrowed from languages/eras where unhandled exceptions crashed the process ungracefully, or from linters that flag "unhandled promise rejection" and get satisfied by *any* catch block, empty or not.

Ownership lives at whichever frame has the context to make a decision that changes behavior:

| Frame | Has context to... | Owns it? |
|---|---|---|
| The DB driver's retry wrapper | Decide "transient network error, worth one retry" | Yes — handle |
| The repository layer | Decide "no rows found is not an error, it's `null`" | Yes — handle |
| The service layer calling three repositories | Decide "if inventory check fails, does order creation fail too?" | Sometimes — depends on whether it can define a fallback |
| The HTTP controller | Decide "map this domain exception to a 404 vs 500" | Yes — handle (this is boundary translation, L05, a *specific case* of handling) |
| A random helper function three calls deep that just formats a string | Nothing — it has no idea why the string was needed or what a sane fallback is | No — propagate |

Read down that table and notice: "propagate" isn't a lesser choice or a cop-out. It's *correct* for any frame that lacks the two things handling requires — (1) enough context to know what the right recovery behavior is, and (2) the authority to decide that recovery behavior on behalf of the caller. A generic utility function has neither. An HTTP boundary has both. Most frames in between have neither, and should get out of the way.

### The catch-log-rethrow anti-pattern, dissected

Here's why it feels productive and why it's actually harmful:

```java
// Layer 3: OrderService.placeOrder()
try {
    paymentGateway.charge(order.total());
} catch (PaymentException e) {
    log.error("Payment failed for order " + order.id(), e);
    throw e;  // rethrow same exception
}

// Layer 2: OrderController.create()
try {
    orderService.placeOrder(order);
} catch (PaymentException e) {
    log.error("Order placement failed", e);
    throw e;  // rethrow same exception again
}

// Layer 1: global exception handler
catch (Exception e) {
    log.error("Unhandled exception", e);
    return 500;
}
```

Three log statements. Three log entries in your aggregator for **one** failure. An on-call engineer searching logs for "order 4471" now gets three hits with three different surrounding context lines, has to manually correlate them by timestamp, and has learned nothing that the *single* log statement at Layer 1 — the actual owner, the place that decides "500, and here's the trace" — wouldn't have told them alone.

Worse, it's not free: it's work. Someone wrote that code, a reviewer approved it, and every future reader has to read three near-identical blocks and manually verify none of them do anything different (are they actually identical? did someone silently change the log level, or swallow a specific subtype, in layer 2 six months ago and nobody caught it because the tests only assert on layer 1's behavior?). Catch-log-rethrow isn't neutral ceremony. It's a maintenance tax with zero corresponding benefit, and it actively degrades the signal-to-noise ratio of your logs — which matters enormously once you're paged at 3am (L07 makes this the load-bearing argument for *why* observability has to be structural rather than habitual, but the seed of the argument is right here: noise crowds out signal).

### Error laundering: the cost that's easy to miss

The more dangerous cousin of catch-log-rethrow-the-same-object is **catching and rethrowing a *different*, poorer object** — losing the original cause in translation. This is error laundering, and it's insidious because the code often looks *more* careful, not less:

```python
# Layer 3: deep in a payment library wrapper
def charge_card(token, amount):
    try:
        return stripe.Charge.create(amount=amount, source=token)
    except stripe.error.CardError as e:
        raise PaymentFailedError("Card was declined")  # original `e` is gone

# Layer 2: order service
def place_order(order):
    try:
        charge_card(order.token, order.total)
    except PaymentFailedError:
        raise OrderError("Could not complete order")  # PaymentFailedError is gone too
```

By the time `OrderError` reaches a log line, you know an order failed. You do not know *why*. Was it a declined card, a network timeout to Stripe, a malformed token, a currency mismatch? All of that information existed at Layer 3 for a few nanoseconds and was thrown away on purpose, by code that looks disciplined because it's translating between abstraction levels — which is a legitimate thing to do (see L05, boundary translation) but was done here *without preserving the cause chain*, which is not.

The fix is nearly free in every modern language — wrap, don't replace:

```python
# Python 3: `raise ... from e` preserves the chain
except stripe.error.CardError as e:
    raise PaymentFailedError("Card was declined") from e

except PaymentFailedError as e:
    raise OrderError("Could not complete order") from e
```

```javascript
// JS/TS: pass the original as `cause` (ES2022+)
} catch (err) {
  throw new OrderError('Could not complete order', { cause: err });
}
```

```java
// Java: constructor overload that takes the original throwable
} catch (PaymentException e) {
    throw new OrderException("Could not complete order", e);
}
```

```go
// Go: %w verb wraps, preserving errors.Is/errors.As unwrapping
if err != nil {
    return fmt.Errorf("place order: %w", err)
}
```

Every mainstream language built after roughly 2015 has a first-class mechanism for this. There is essentially never a good reason to `raise NewError("...")` from inside a catch block without chaining the original — doing so is a strict, avoidable loss of information, and it costs literally one keyword or one constructor argument to avoid.

### The three legitimate reasons to catch

To make "should I catch here?" concrete, here are the only categories of catch block that survive the "can this frame do something?" test:

1. **You have a real fallback.** `catch (CacheMissError) { return computeFromSource(); }` — the frame has a concrete alternative and execution continues meaningfully.
2. **You're translating across a boundary.** Domain exception → HTTP status code, internal error → sanitized user-facing message, checked exception → unchecked, language-specific error → wire-format error envelope (L03). This is handling, because the frame is making a real decision about what the *next* layer (which speaks a different contract) should see. Full treatment in L05.
3. **You're adding context before continuing propagation.** You genuinely know something the exception doesn't — "this failed while processing batch item #47 of 200" — and you wrap (not replace) the original error with that context, then let the wrapped error keep climbing. This is propagation with value added, not handling, and it's the one case where "catch and rethrow" is legitimate — as long as the original cause survives the wrap.

Everything else — catching to log without adding context, catching because a linter demanded a catch block, catching "just in case," catching and converting to a same-shaped exception with a slightly different message — fails the test and should be deleted.

## The workflow

A repeatable procedure for auditing (or writing) any catch block:

1. **Find every `catch` (or `.catch()`, or `except`, or `rescue`) in the code path you're reviewing.** Don't skip ones that look trivial — trivial-looking catches are exactly where the anti-pattern hides.
2. **At each one, ask: does this frame have a fallback, a retry decision, or a translation to perform?** If you can point to the concrete alternative behavior ("return cached value," "map to 404," "retry with backoff"), it's a handle. If the honest answer is "no, I just want to know it happened," that's not a reason to catch — that's a reason for propagation plus centralized logging (L07) at the boundary that owns observability.
3. **If it's a handle: write the recovery, and stop there.** Don't rethrow after handling — if you rethrow, you didn't actually handle it, you just delayed propagation with extra steps.
4. **If it's a propagate: delete the catch block entirely, if possible.** Uncaught exceptions already propagate. A catch block that does nothing but rethrow the identical object is strictly worse than no catch block — it's more code, more indentation, more chances for a future edit to "helpfully" add a swallow.
5. **If it's a propagate but you need to add context (reason 3 above): wrap, don't replace.** Use your language's cause-chaining mechanism. Verify (by test, not by eye) that the original error type/message is still reachable from the wrapped error — `err.cause`, `Throwable#getCause()`, `errors.Unwrap()`, `e.__cause__`.
6. **Check the boundary you're about to cross.** If the next layer out is a process/API/module boundary (not just another internal function call), that's a signal you may be at reason 2 — a legitimate translation point, not a pass-through. Move to L05's playbook for that specific case.
7. **Verify against the call stack, not the function in isolation.** A single catch block can look reasonable on its own and still be redundant once you see it's the third identical catch-log-rethrow in the chain. This is why the artifact for this lesson is a whole-stack diagram, not a single function annotation (that was L02's artifact) — the propagate/handle decision only makes sense in the context of *who else* is on the stack.

## Produce the artifact

**A call-stack diagram of a real multi-layer request path, each layer marked `PROPAGATE` or `HANDLE`, with one-sentence reasoning per layer.**

Pick a real request path from a codebase you have access to — ideally one that's at least four layers deep (HTTP handler → service → repository/client → external call) so the exercise has teeth. For each layer, walking top to bottom (caller to callee) or bottom to top (where the error actually originates, climbing up) — bottom-up is usually more natural since that's the direction the exception actually travels — mark the verdict and the one-line reasoning.

Worked example — a checkout request path:

```
[External] Stripe API
      |
      | throws: stripe.error.CardError ("insufficient_funds")
      v
┌─────────────────────────────────────────────────────────────────┐
│ Layer 4: PaymentClient.charge()                                  │
│ VERDICT: HANDLE (partial)                                        │
│ Reasoning: knows the Stripe SDK's error taxonomy; translates      │
│ vendor-specific CardError into our internal PaymentDeclinedError  │
│ (a boundary translation, L05), wrapping the original as `cause`.  │
│ Does NOT swallow — rethrows the translated, wrapped error.        │
└─────────────────────────────────────────────────────────────────┘
      |
      | throws: PaymentDeclinedError (cause: CardError)
      v
┌─────────────────────────────────────────────────────────────────┐
│ Layer 3: OrderService.placeOrder()                                │
│ VERDICT: PROPAGATE                                                │
│ Reasoning: no fallback exists for a declined card at this layer — │
│ it can't silently substitute a different payment method or retry  │
│ (retrying a decline without new card info is pointless, see L09   │
│ on retry/idempotency). No catch block here; let it climb.         │
└─────────────────────────────────────────────────────────────────┘
      |
      | (same PaymentDeclinedError, untouched)
      v
┌─────────────────────────────────────────────────────────────────┐
│ Layer 2: OrderController.create()                                 │
│ VERDICT: HANDLE                                                   │
│ Reasoning: HTTP boundary. Owns the decision "PaymentDeclinedError  │
│ maps to 402 Payment Required, with a body shaped by our error      │
│ envelope (L03)." This is the frame with both context (knows this  │
│ is an HTTP response) and authority (owns the response contract).  │
│ Execution stops here — no further propagation upward.             │
└─────────────────────────────────────────────────────────────────┘
      |
      | (for comparison: a DIFFERENT error type on the same path)
      v
┌─────────────────────────────────────────────────────────────────┐
│ Layer 4 (alt path): PaymentClient.charge() hits a network timeout │
│ VERDICT: HANDLE                                                   │
│ Reasoning: this layer owns the retry policy — it knows Stripe      │
│ timeouts are often transient and the charge call is idempotent    │
│ (idempotency key attached, see L09). Retries twice with backoff.  │
│ Only propagates (as PaymentUnavailableError) after retries exhaust.│
└─────────────────────────────────────────────────────────────────┘
```

Reproduce this shape for your own stack: boxes top-to-bottom or bottom-to-top for each layer the error actually crosses, one verdict, one sentence of reasoning that names *specifically* what context or authority that layer has (or lacks). If two layers in your real diagram both say `PROPAGATE` in a row with no `HANDLE` in between and no boundary crossed, that's not a finding to write down quietly — that's a catch-log-rethrow instance you just found in production code. Circle it.

A stronger version of this artifact includes a second pass: for every `HANDLE` box, note whether it's reason 1 (fallback), reason 2 (boundary translation), or reason 3 (context-add-and-continue). If you can't classify a `HANDLE` into one of those three, it probably isn't a real handle — go back to step 2 of the workflow.

## Pitfalls

- **Catch-log-rethrow spam.** The headline anti-pattern of this lesson: catching, logging, and rethrowing the *same* exception at every layer, producing N duplicate log entries for one failure and adding zero recovery behavior. Delete these catch blocks; let the exception propagate to wherever centralized logging (L07) actually lives.
- **Error laundering.** Catching an error and raising a *different*, unrelated error without chaining the original as the cause. The moment you do this, you've permanently destroyed the ability to answer "why did this actually fail?" — no amount of log searching downstream recovers information that was never written down. Always wrap, never replace-and-drop.
- **Catching broader than you can handle.** `catch (Exception e)` (or bare `except:` in Python, or `.catch(err => ...)` with no type check) when you only actually know how to handle one specific failure mode. This silently absorbs *every other* kind of failure too — including bugs, out-of-memory errors, and programming mistakes that should have crashed loudly — and treats them all as if they were the one case you understood. Catch the narrowest type that matches your actual recovery logic.
- **Confusing "I caught it" with "I handled it."** A catch block's existence is not evidence of handling. The test is behavioral: did execution continue with a real, intentional alternative path? If the catch block's only content is a log call and a rethrow, nothing was handled — the catch block is theater.
- **Handling too early, out of habit.** The inverse mistake: swallowing an error at a low layer because "well, *something* should deal with it," when that layer has no actual fallback — it just returns `null` or a default value with no comment explaining why that's safe, silently hiding a failure from every caller above it. This is functionally identical to catch-and-ignore (L07's core anti-pattern) even though it technically "handled" something. Handling requires a real, deliberate, defensible recovery — not a default value invented under pressure to make a catch block compile.
- **Losing the stack trace even without losing the message.** Some languages/frameworks let you construct a new exception with the old message baked in as a string (`new Error(e.message)`) — this preserves the words but not the type, the original stack trace, or any structured data (error codes, HTTP status, field-level metadata) the original object carried. This is laundering even when it doesn't feel like it, because a human glancing at the log might not notice the type changed. Prefer structural chaining (`cause`) over string concatenation.
- **Rethrowing inside a `finally` block, unintentionally swallowing the original.** In several languages, throwing (or even just `return`ing) from a `finally` block silently discards whatever exception was in flight from the `try`/`catch`. This is a language-level trap, not a design choice, and it's worth grepping for explicitly (`finally` blocks that also `throw` or `return`) during review.
- **Treating "propagate" as "do nothing, ship it."** Propagation is a decision, not an absence of one. It should be *legible* — a reader should be able to tell, from the code or from this lesson's diagram artifact, that a given frame deliberately declined to handle rather than simply forgot to. In languages with checked exceptions or explicit `Result`/`Either` return types, this is enforced by the type system; in languages that don't enforce it, a comment or a linter rule can do the same job.

## Terms used

- **Propagation** — letting an error continue climbing the call stack, unhandled at the current frame, because this frame lacks the context or authority to resolve it.
- **Handling** — resolving an error at the current frame: applying a fallback, retrying, or translating it into a different form, such that execution proceeds with a deliberate, defensible outcome rather than continued failure.
- **Catch-log-rethrow (anti-pattern)** — catching an exception, logging it, and rethrowing the identical object, at one or more layers that have no actual recovery behavior to offer — producing duplicate log noise with no corresponding benefit.
- **Error laundering** — catching an error and raising a different error without preserving the original as a chained cause, permanently destroying the diagnostic trail between the true root cause and what a human eventually sees.
- **Cause chaining** — the language-level mechanism (`cause` in JS/TS, `raise ... from e` in Python, exception constructor arguments in Java, `%w`/`errors.Unwrap` in Go) for wrapping a new error around an original one while keeping the original inspectable.
- **Ownership (of a catch block)** — the frame that has both sufficient context (knows what failed and why it matters here) and sufficient authority (can decide what happens next on behalf of the caller) to resolve a given failure. Ownership, not proximity to the throw site, determines where a catch block belongs.
- **Boundary translation** — the specific, legitimate case of handling where a frame converts an internal error into the contract expected by an external caller (HTTP status, wire-format envelope). Treated in full in L05; introduced here as one of the three legitimate reasons to catch.
- **Swallowing** — catching an error and not propagating it, not logging it, and not acting on it — the error simply vanishes. The core anti-pattern of L07, and the failure mode "handling too early, out of habit" collapses into if the invented fallback isn't defensible.

## Going deeper

- Re-read L02 (the decision at the failure site) side by side with this lesson: L02 is about the *recovery* decision (continue / degrade / retry / halt) made at a single point of failure; L04 is about the *ownership* decision (which frame in the stack gets to make that L02 decision, and what every other frame should do instead — get out of the way). They're complementary lenses on the same failure, not competing ones.
- L03's error envelope is what makes propagation cheap and safe in practice — a well-designed envelope with a stable cause chain is precisely what survives being rethrown five layers without losing information; a bare string error is what makes laundering almost inevitable, because there's nothing structured to preserve.
- Once you're comfortable with propagate-vs-handle for synchronous, single-process call stacks, L05 extends the "handle" side specifically for the case where the boundary is also a *contract* boundary (a public API, a different team's service) — the translation gets stricter, because now you're also deciding what's safe to expose.
- For the asynchronous/distributed version of this same question — propagation across a queue, a saga step, or a dead-letter path, where there is no call stack to climb — see L09; the ownership question survives the transport change, but "propagate" often means "route to a dead-letter queue for a human or a compensating job," not "rethrow."
- Cross-cutting: `../code-review/_index.md` is a natural place to make "flag catch-log-rethrow and error laundering" an explicit review checklist item — this lesson's workflow (step-by-step audit procedure) is written to be directly reusable as a PR review pass. `../opentelemetry/_index.md` and `../sentry/_index.md` cover the tooling side of what a *correctly* propagated-and-eventually-handled error should produce once it reaches the frame that logs it — structured spans and grouped error events instead of five scattered log lines.

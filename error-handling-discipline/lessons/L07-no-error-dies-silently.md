# L07 — No Error Dies Silently

## Intuition

Picture a smoke detector with a dead battery. The fire doesn't care whether the detector is armed — it burns exactly the same either way. The only thing the dead battery changes is *when you find out*: not at the first wisp of smoke, but when the neighbors call 911. Silent errors work the same way. The bug doesn't get less real because nobody logged it — a payment still failed, a webhook still didn't fire, a row still didn't get written. What silence changes is who discovers it and how expensive that discovery is. Best case, an alert fires and an engineer fixes it in ten minutes. Worst case, a customer discovers it three weeks later when their invoice is wrong, and now it's a support ticket, a trust problem, and a forensic reconstruction project instead of a log line.

This lesson is not about how to *handle* an error correctly (that was L02 and L04) — it's about the much narrower, much more mechanical guarantee that sits underneath all of that: **every single error, no matter how it's handled, leaves a trace.** Handling can be wrong. Retries can be wrong. Fallbacks can be wrong. Those are judgment calls, and reasonable engineers disagree about them. But an error that produces *zero signal anywhere* — no log, no metric, no trace, no dead-letter entry — is never a judgment call. It's a structural hole in the system's nervous system, and the fix isn't "try harder to remember to log things." The fix is to make forgetting impossible.

## What's actually happening

There's a useful split between two failure modes that both look like "the app is broken" but require completely different fixes:

1. **The error was handled wrong** — the domain logic swallowed it, retried it a hundred times, or returned a default that masked a real problem. This is a *design* bug (covered in L02/L04).
2. **The error was never observed at all** — it happened, the catch block ran, and then the information about it evaporated. This is an *instrumentation gap*, and it's what this lesson is about.

The second category is more dangerous because it's invisible by definition — you can't grep your logs for something that was never logged. Teams discover these gaps only in one of three ways: a customer complains, a downstream reconciliation job finds a mismatch, or (worst case) someone reads the code during an unrelated task and notices a bare `catch {}`.

**The empty-catch-block anti-pattern.** This is the canonical shape of a silently dying error:

```java
try {
    inventoryService.reserve(orderId, sku, qty);
} catch (Exception e) {
    // TODO: handle this later
}
```

Nobody writes this intending it to be permanent. It's written under deadline pressure as a way to make a red test green, or to stop a stack trace from crashing a request handler, with every intention of coming back to it. Nobody comes back to it. Six months later this is the reason a customer's order silently didn't reserve inventory and shipped a phantom item. The catch block isn't the bug — swallowing `Exception` broadly *and* emitting nothing is the bug. Two separate mistakes stacked on top of each other: over-broad catching (a topic for another lesson) and zero observability (this lesson).

There's a whole family of near-miss variants that are just as bad as the literal empty block, because they all share the same defining property — the failure produces no signal a human or a monitoring system will ever act on:

| Pattern | Why it's still silent |
|---|---|
| `catch (e) {}` | Nothing at all happens. |
| `catch (e) { console.log(e) }` | Goes to a console nobody tails in production. |
| `catch (e) { logger.debug(e) }` | Logged at a level that's filtered out in prod. |
| `catch (e) { return null; }` | Caller can't distinguish "no data" from "fetch blew up." |
| `catch (e) { return defaultValue; }` | Masks the failure as a legitimate business outcome. |
| `catch (e) { /* retry indefinitely */ }` with no cap and no counter | Failure becomes an infinite, invisible CPU/queue leak. |
| `.catch(() => {})` on a promise | Same as the empty block, just async. |
| Error thrown inside a `finally` that shadows the original error | Original error's stack trace disappears entirely. |
| Fire-and-forget async call (`someAsyncFn()` with no `await`, no `.catch`) | Unhandled rejection, often not even routed to the global handler in older runtimes. |
| Error caught, logged, but with no `traceId`/`correlationId`/`context` — an orphan log line | Technically "logged," but functionally unsearchable and can't be tied to the request, user, or job that caused it. So it survives in the log store but never surfaces to a human. This is silent failure with the volume turned to zero instead of the mic unplugged. |

That last row matters as much as an outright missing log line. A log statement that can't be correlated to anything is barely more useful than no log statement — nobody can build an alert on it, nobody can find "all failures for user X," and it just adds noise that trains engineers to stop reading logs. **Observability isn't "did we call a logging function," it's "can a human or a machine act on what we captured."**

**Error observability as a structural guarantee, not a habit.** The word "structural" is doing real work here. A habit is something a disciplined engineer does most of the time. A structural guarantee is something the system enforces even when the engineer is tired, new, rushed, or wrong. You get from habit to structure through three mechanisms, in ascending order of strength:

- **Convention** — a style guide says "always log in catch blocks." Weakest. Depends entirely on humans remembering and reviewers catching violations.
- **Lint/static analysis** — a rule that flags empty catch blocks, unused caught exceptions, or unawaited promises at commit time. Stronger — catches the mistake before it ships, but only for shapes the rule anticipates (a catch block that logs but drops the `cause` chain, or catches too broad a type, will slip through).
- **Wrapper/framework enforcement** — the *only* way to catch an error is through a helper that forces you to supply a log statement and a metric name as part of the API. Strongest — it doesn't just catch bad code at review time, it makes the bad shape impossible to write in the first place.

The third tier is where mature systems converge, and it's the center of gravity for this lesson's artifact.

**Dead-letter/quarantine as the fallback surface.** Not every error can be "handled" at the point where it's caught — sometimes the right answer is "I don't know what to do with this message, so I'm going to put it somewhere safe and stop trying," rather than lose it or retry it forever. A dead-letter queue (DLQ) is the async-messaging expression of "no error dies silently": instead of a message vanishing after N failed processing attempts, it gets moved to a quarantine location where it's inert, inspectable, and — critically — *counted*. A poison message that's dead-lettered is not a resolved error, but it is an **observed** one: someone will see the DLQ depth metric rise, get paged, and go look. Compare that to a consumer that catches the processing exception, acks the message anyway, and moves on — the message is gone, the data is gone, and there is no queue depth, no metric, no anything to page on. Same underlying failure (a message the consumer can't process), radically different observability outcome.

The general principle DLQs teach: **every code path needs a designated place errors go when they can't be resolved in-line.** For a request handler, that's a structured error response plus a log line. For a background job, that's a job-failure table or a DLQ. For a batch import, that's a per-row quarantine file. For an event consumer, that's a DLQ topic. If you can't answer "where does this failure go if nothing else works," you have a gap, full stop.

## The workflow

1. **Inventory every catch site and every async failure boundary.** Grep for `catch`, `.catch(`, `except`, `rescue`, `recover`, and unawaited async calls. This is not optional busywork — you cannot instrument what you haven't found. Include: try/catch blocks, promise `.catch()`/`.then(null, ...)`, global unhandled-rejection/uncaught-exception handlers, message queue consumer error callbacks, cron/scheduled-job failure paths, and webhook delivery failure paths.
2. **Classify each site by what currently happens on error.** Use the table above as your checklist: swallowed, logged-but-unsearchable, logged-but-wrong-level, returns-a-sentinel, retries-forever, or actually-fine (logged with context + metric + appropriate severity). Anything that isn't "actually-fine" goes on the remediation list.
3. **Pick the minimum instrumentation contract every catch site must satisfy**, and write it down as a checklist (this becomes the artifact). At minimum: (a) a structured log line with the error, its cause chain, and correlation context; (b) a counter/metric increment, tagged with error type and origin, so volume is visible without reading logs; (c) a decision about whether this error also needs to become a user-visible response, a retry, or a dead-letter entry.
4. **Build (or find) the wrapper that makes the contract cheap to satisfy correctly.** If satisfying the checklist requires four lines of boilerplate at every one of 200 call sites, it will be done inconsistently and will rot. A single `handleError(err, { op, metric, context })` helper — or a decorator, or middleware — collapses that to one line and makes the "did you log AND count it" question answerable by grep for the helper's usage instead of by re-reading every catch block by hand.
5. **Wire the metric into an alert, and the log into a query you can run in under a minute.** A metric nobody looks at is a diary entry, not observability. Minimum bar: an alert fires (or a dashboard panel visibly moves) when the error-rate metric crosses a threshold, and there's a saved log query that answers "show me the last 50 occurrences with context" without ad hoc log-scraping.
6. **Instrument one real path end-to-end and verify the signal actually appears** — this is the artifact's proof requirement, not a nice-to-have. Trigger the failure, confirm the log line has correlation context, confirm the metric increments, confirm the dashboard/alert reflects it. If you can't point at a dashboard panel or a log query and say "there it is," you have not closed the loop — you've only added code that you *believe* does something.
7. **Add the lint rule (or code-review checklist item) that prevents regression.** Even a simple ESLint `no-empty` + a custom rule for unawaited promises catches a meaningful fraction of new silent failures before merge. This doesn't replace the wrapper from step 4 — it's the safety net under it, catching the cases where someone bypasses the wrapper entirely.

## Produce the artifact

**Part A — the error-observability checklist.** This is meant to be pasted into a PR template, a code-review checklist, or a team wiki page — short enough to actually get used.

```markdown
### Error Observability Checklist — every catch site / failure boundary must satisfy:

- [ ] No bare `catch {}` / `.catch(() => {})` / silently-discarded Result-error path.
- [ ] The original error (and its `cause` chain, if wrapped) is captured — not just
      a hand-written message that loses the stack trace.
- [ ] A structured log call fires, at a level that survives production filtering
      (warn or error — never debug/trace for anything actionable).
- [ ] The log includes correlation context: requestId/traceId, userId or tenantId
      if applicable, and the operation name. An error log with no correlation ID
      is a dead end for whoever reads it later.
- [ ] A metric/counter increments on every catch, tagged with at minimum
      {operation, error_type}. Volume must be visible without reading logs.
- [ ] There is an explicit answer to "then what": rethrow, return a typed error,
      retry (bounded, with a cap), or dead-letter. "Swallow and continue silently"
      is never a valid answer to this question.
- [ ] If this is a background job / queue consumer / scheduled task: a
      dead-letter or failure-table destination exists for the case where
      retries are exhausted. Verify the DLQ/failure-table actually has a
      depth or count metric someone is alerted on — a DLQ nobody watches is
      just a slower silent failure.
- [ ] Unhandled promise rejections and uncaught exceptions at the process level
      are wired to the same logging/metrics pipeline (not left to the default
      runtime behavior of a silent crash or a console dump).
- [ ] The metric has a corresponding alert threshold, or is on a dashboard
      someone actually looks at on a cadence (not just "it exists somewhere").
```

**Part B — one real code path instrumented, with proof.** Below is a Node/TypeScript example instrumenting an order-inventory-reservation call (the same shape as the anti-pattern shown earlier), using a shared error-handling wrapper so the contract in the checklist is enforced by the type system, not by memory.

```typescript
// errorReporting.ts — the enforcement wrapper
import { logger } from './logger';
import { metrics } from './metrics';

interface ErrorContext {
  op: string;                 // operation name, used as metric tag
  correlationId: string;      // request/trace id — never omit
  extra?: Record<string, unknown>;
}

export function reportError(err: unknown, ctx: ErrorContext): void {
  const error = err instanceof Error ? err : new Error(String(err));

  logger.error({
    msg: `error in ${ctx.op}`,
    correlationId: ctx.correlationId,
    op: ctx.op,
    errorName: error.name,
    errorMessage: error.message,
    stack: error.stack,
    cause: (error as any).cause,      // preserve chain if wrapped
    ...ctx.extra,
  });

  metrics.increment('errors_total', {
    op: ctx.op,
    error_type: error.name,
  });
}
```

```typescript
// orderService.ts — the instrumented real path
import { reportError } from './errorReporting';
import { deadLetterQueue } from './deadLetterQueue';

export async function reserveInventoryForOrder(
  orderId: string,
  sku: string,
  qty: number,
  correlationId: string,
): Promise<void> {
  try {
    await inventoryService.reserve(orderId, sku, qty);
  } catch (err) {
    reportError(err, {
      op: 'inventory.reserve',
      correlationId,
      extra: { orderId, sku, qty },
    });

    // Explicit "then what": one retry for transient errors, else quarantine.
    if (isTransient(err)) {
      try {
        await inventoryService.reserve(orderId, sku, qty);
        return;
      } catch (retryErr) {
        reportError(retryErr, {
          op: 'inventory.reserve.retry',
          correlationId,
          extra: { orderId, sku, qty },
        });
      }
    }

    await deadLetterQueue.push({
      type: 'inventory-reservation-failed',
      orderId, sku, qty, correlationId,
      failedAt: new Date().toISOString(),
    });

    // Caller (the order pipeline) still needs to know this order is stuck —
    // rethrow a typed error rather than returning silently.
    throw new InventoryReservationFailedError(orderId, sku);
  }
}
```

```typescript
// process-level safety net — catches anything that bypasses the wrapper
process.on('unhandledRejection', (reason) => {
  reportError(reason, { op: 'process.unhandledRejection', correlationId: 'n/a' });
});
process.on('uncaughtException', (err) => {
  reportError(err, { op: 'process.uncaughtException', correlationId: 'n/a' });
});
```

**Verification against a dashboard/log query (the proof step):**

- Trigger the failure locally by pointing `inventoryService` at a SKU that doesn't exist, or by stubbing it to throw.
- Confirm the log store shows the structured entry:
  `logQuery: op:"inventory.reserve" AND correlationId:"<test-id>"` → returns one hit with full stack + `cause`.
- Confirm the metric moved: `errors_total{op="inventory.reserve"}` incremented by 1 in the metrics backend (Prometheus query: `increase(errors_total{op="inventory.reserve"}[5m])`).
- Confirm the dead-letter entry landed: query the DLQ table/topic for `type: "inventory-reservation-failed"` and see the row with the matching `orderId`.
- Confirm the alert rule (`errors_total{op="inventory.reserve"} rate > 0 over 5m` → page or Slack) actually fires in a staging/test firing, not just that the YAML parses.

If any one of those four checks doesn't produce a hit, the instrumentation isn't done — it's aspirational code that *looks* like observability but doesn't deliver it. This is the same trap as the empty catch block, just one layer more sophisticated: code that appears to handle the observability requirement without actually closing the loop to a human.

## Pitfalls

- **Logging without correlation context.** A log line with an error message and a stack trace but no request/trace ID is nearly as useless as no log line — nobody can connect it to the user report, the trace, or the other 40 log lines from the same request. This is the single most common "we thought we had observability but didn't" gap.
- **Catching too broadly and reporting too narrowly.** `catch (Exception e) { reportError(e, ...) }` reports *that something* went wrong but throws away the distinction between "the database is down" and "the input was malformed" — two errors that need completely different responses and completely different alert routing. Catch narrow, or at minimum branch on error type before deciding what to log/alert as.
- **The metric exists but nobody set a threshold on it.** Emitting `errors_total` is necessary but not sufficient — if there's no alert rule and no dashboard anyone checks, you've built a smoke detector and left the battery out of the box.
- **Retry loops that "handle" the error by trying forever, invisibly.** An unbounded retry with no attempt counter and no metric is a silent failure wearing a costume — from the outside the system looks "resilient," but it's actually stuck, consuming resources, and delaying the moment a human finds out by however long the retry loop runs.
- **DLQ with no consumer.** Standing up a dead-letter queue satisfies the letter of "don't lose the message" but not the spirit of "no error dies silently" if nobody reads the DLQ, nobody alerts on its depth, and messages just accumulate until someone notices disk usage climbing six months later.
- **Swallowing at a library boundary and re-throwing a generic error that drops the `cause`.** Common in wrapper/adapter code: `catch (e) { throw new Error('operation failed') }` — technically not silent (it does throw), but it destroys the original stack trace and error type, so whoever catches it upstream has strictly less information than the original failure carried. Always attach `{ cause: e }` (or your language's equivalent) when re-wrapping.
- **Treating "we log errors" as done, without an actual demonstrated path from catch block to dashboard.** This is the artifact's whole reason for existing — the gap between "the code calls a logger" and "an on-call engineer will actually see this within their alert SLA" is where most silent-failure incidents actually live. Verify the whole chain, not just the first link.
- **Sampling that drops error-level events.** High-volume systems sometimes sample logs/traces to control cost, and a default sampling rate applied uniformly can silently sample away rare error events precisely because they're rare. Error/warn-level log lines and their associated traces should generally be sampled at or near 100%, independent of whatever sampling policy applies to normal request volume.
- **Testing the happy path of the error handler, not the failure signal.** A unit test that asserts `reportError` was called with the right arguments is good, but it doesn't prove the metric actually reaches Prometheus or the log actually reaches the aggregator in production config — infra wiring (exporters, log shippers, network policy) fails in ways unit tests can't see. The verification step in this lesson's artifact exists specifically to catch that gap.

## Terms used

- **Empty-catch-block anti-pattern** — a catch/rescue block that either does nothing or does something (a low-level log, a silent return) that produces no actionable signal; the canonical shape of a silently dying error.
- **Error observability** — the property that every error, once it occurs, is discoverable through logs, metrics, or traces without requiring someone to already know it happened.
- **Structured logging** — log output emitted as key/value fields (not free-text strings) so it's machine-searchable and filterable by field (`op`, `correlationId`, `errorType`) rather than by string-matching a message.
- **Correlation ID / trace ID** — an identifier attached to a request or job at its origin and threaded through every downstream log line and service call, so all signals from one logical operation can be found together.
- **Cause chain** — the linked sequence of an error and whatever lower-level error it was wrapping (`error.cause` in JS, chained exceptions in Python/Java); preserving it means upstream handlers don't lose the original diagnostic information when an error is re-thrown as a different type.
- **Dead-letter queue (DLQ)** — a quarantine destination for messages/jobs that failed processing after exhausting retries; keeps the failed unit of work inspectable and countable instead of discarding it.
- **Poison message** — a message that will fail processing no matter how many times it's retried (e.g., malformed payload), the specific case a DLQ is designed to catch so it doesn't loop forever.
- **Fire-and-forget** — an async call invoked without awaiting its result or attaching a rejection handler; a common source of unhandled-rejection silent failures.
- **Unhandled rejection / uncaught exception** — the runtime-level events fired when a promise rejects with no `.catch()` or an exception escapes all catch blocks; the last line of defense before the process crashes or (worse) silently continues in a bad state.
- **Sentinel value** — a return value (`null`, `-1`, empty array) used to signal "nothing here," which becomes dangerous when it's indistinguishable from "an error occurred and I'm hiding it."

## Going deeper

- [[../sentry/_index.md]] — error-tracking platforms exist specifically to make this lesson's guarantee cheap: automatic capture, grouping, and alerting on uncaught exceptions and reported errors.
- [[../opentelemetry/_index.md]] — structured traces and the `cause`/span-event model for propagating error context across service boundaries, which is what makes correlation IDs actually useful in a distributed system.
- [[../slos-and-alerting/_index.md]] — how to turn an error-rate metric into an alert threshold that pages the right person without drowning the team in noise.
- [[../message-queues/_index.md]] — dead-letter queue mechanics in depth: retry policies, backoff, and how consumers should be built so poison messages get quarantined instead of looping forever.
- [[../incident-response/_index.md]] — what happens after the alert fires; this lesson stops at "the signal reaches a human," incident response picks up from there.
- Sibling lessons: [[./L04-propagate-or-handle.md]] covers who should own the catch block in the first place; [[./L06-fail-closed-vs-fail-open.md]] covers the decision this lesson's example makes when choosing retry-then-dead-letter over silent continuation; [[./L08-containing-blast-radius.md]] covers what to do once you can see the errors — how to stop one failure from taking down everything around it; [[./L09-partial-failure-distributed.md]] goes deeper on sagas and poison-message handling in distributed workflows; [[./L10-architect-org-standard.md]] is where this checklist becomes an enforced org-wide standard instead of one team's good habit.

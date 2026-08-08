# L01 — Naming the Beast: A Taxonomy of Errors

## Intuition

An ER triage nurse doesn't treat every patient in the order they walked in. The first move isn't treatment — it's classification. How bad is this, and does it need me right now? A sprained ankle and a chest pain case both "hurt," but they don't get the same response, the same room, or the same urgency. Get the triage wrong and you either waste the trauma bay on a sprain or let a heart attack sit in the waiting room.

Error handling has the same first move, and most codebases skip it. A developer sees a `try/catch`, wraps it around something, logs `console.error(e)`, and moves on — without ever asking *what kind of thing did I just catch?* That single skipped question is where most bad error handling is born: retries on things that can't be retried, silent swallowing of things that needed to page someone, 500s returned for conditions that were entirely expected and should have been a clean 400.

This lesson gives you the triage step. Every failure you'll ever encounter can be placed on two independent axes:

1. **Expected vs. unexpected** — did your system's design already account for this condition, or is it a surprise?
2. **Recoverable vs. fatal** — can the current unit of work continue in a way that preserves correctness, or must something stop?

Cross these two axes and you get a 2×2 grid with four distinct quadrants, and each quadrant demands a fundamentally different response. Nothing else in this guide — envelope design (L03), the propagate-or-handle rule (L04), fail-closed defaults (L06), circuit breakers (L08) — makes sense until you can look at a failure and correctly name which quadrant it lives in. This lesson is the naming exercise. Everything downstream is what you do once you know the name.

## What's actually happening

### Four words that get used interchangeably but shouldn't

Engineers routinely say "error" when they mean "exception," or "exception" when they mean "bug," and the sloppiness isn't harmless — it hides which layer of the system you're actually talking about. Pin down four terms:

| Term | What it actually means | Example |
|---|---|---|
| **Fault** | The underlying defect or adverse condition that *could* cause incorrect behavior. A fault doesn't have to manifest as anything visible. | A disk that has filled to 100% capacity. A race condition that exists in the code but hasn't been hit yet. |
| **Error** | The deviation in program state caused by a fault — the moment execution diverges from the intended path. This is the generic umbrella term; everything below is a *kind* of error. | The `write()` syscall returns `ENOSPC` because the disk is full. |
| **Exception** | One specific *mechanism* some languages use to signal and propagate an error: non-local control flow via `throw`/`catch` (or `raise`/`except`, or `panic`/`recover`). Not every error is an exception. | JavaScript throws `Error: ENOSPC` up the call stack. Go instead returns `err != nil` as an ordinary value — same underlying error, no exception mechanism involved at all. |
| **Failure** | The *observable* end result, from the perspective of some external party (a user, a caller, an SLO), that the system did not do what it was supposed to do. A fault or error only becomes a failure if it isn't contained before it reaches an observer. | The user's file upload fails and they see "Something went wrong." |

The chain runs `fault → error → (possibly) failure`, and the entire discipline of error handling is the set of techniques for breaking that chain before it reaches "failure." A fault-tolerant system is explicitly one that absorbs faults and errors without ever producing an observable failure — that's not a tautology, it's the design goal.

```mermaid
flowchart TD
    F["Fault<br/>(disk full, race condition)"] --> E["Error<br/>(deviated program state)"]
    E --> X["Exception<br/>(throw/catch propagation)"]
    X --> Q{"Contained before<br/>reaching an observer?"}
    Q -->|"Yes"| C["Absorbed<br/>(fault-tolerant system)"]
    Q -->|"No"| Fail["Failure<br/>(observable to user/caller/SLO)"]
```
*The fault → error → (possibly) failure chain — error handling is the discipline of breaking it before "Failure."*

The chain isn't limited to environmental faults like a full disk. A malicious input is a fault too: an attacker's SQL injection payload (fault) causes the database driver to execute an unintended statement (error), which exposes another customer's data (failure) if nothing caught it in between. This is exactly why error-handling discipline and security engineering share so much vocabulary and machinery — a validation boundary that turns an unexpected input into a well-formed 400 is doing double duty as both an error-handling boundary and an attack-surface boundary. See the `owasp-top-10` and `threat-modeling` corpus guides for the security-first framing of the same chain.

**Why the exception/error distinction matters in practice:** if you've mostly worked in Java, C#, Python, or JavaScript, "error" and "exception" have probably fused into one concept in your head. That fusion breaks the instant you touch Go (`if err != nil`), Rust (`Result<T, E>`), or C (`errno` + return codes), where errors are ordinary values with no automatic propagation — nothing unwinds the stack for you, and forgetting to check `err` doesn't crash anything, it just silently continues with a zero value. Conversely, some codebases misuse *exceptions* for ordinary control flow (throwing to break out of nested loops, or to signal "not found" in a lookup) — that's a case where the mechanism is an exception but the thing it's carrying isn't really an "error" at all. Keep the vocabulary separate: **exception is a delivery mechanism, error is the payload.** You classify the payload, not the delivery truck.

### The two axes

**Expected vs. unexpected** is about *knowledge* — did the system's design already model this condition as something that can happen?

- *Expected* errors are part of your domain contract. Invalid input, insufficient funds, a duplicate key, a rate limit hit, a resource not found — your team already knows these happen and (should have) designed a path for them. They belong in your API contract or type signature, not in a stack trace.
- *Unexpected* errors are conditions nobody modeled: a null dereference, an out-of-memory kill, a third-party API returning malformed JSON when its docs promised a schema, a network partition mid-transaction, a race condition nobody knew existed. These are bugs or infrastructure faults, not domain outcomes.

**Recoverable vs. fatal** is about *consequence* — can the current unit of work keep going in a way that still preserves correctness, or must something stop?

- *Recoverable* means the operation can complete via a fallback, a retry, a degraded path, or a clean early return — and downstream state stays consistent either way.
- *Fatal* means continuing would either be impossible or would produce silently wrong results — better to stop loudly than proceed on a lie.

A critical nuance, previewed here and made explicit in L02: **recoverable/fatal is not an intrinsic property of the error — it's a decision made at the specific point where the failure is detected**, based on what that code has enough context to know. A `ConnectionResetError` is recoverable if you're one of five retries in a resilient batch job; the *exact same exception type* is fatal if it happens mid-way through a non-idempotent funds transfer with no compensating transaction available. Don't classify by error type alone — classify by error type *plus where and when it happened*.

Also distinguish **scope of fatal**: fatal to *this one request* (return a 500, the process lives on and serves the next request fine) versus fatal to *the whole process* (an invariant is now known to be false — e.g., a corrupted in-memory cache — and continuing to serve any request risks silent data corruption, so the process should crash and let the orchestrator restart it clean). Conflating these two is one of the most common and most damaging classification errors; see Pitfalls.

### How different languages try to enforce this — and where enforcement breaks down

Java's checked exceptions were a genuine attempt to make "expected" a *compiler-verified* property: if a method signature declares `throws IOException`, the caller is forced to acknowledge it. In practice this attempt mostly failed as a taxonomy tool, because developers routinely wrap checked exceptions in `RuntimeException` just to get the compiler to stop complaining, which quietly moves a genuinely expected condition into the "unexpected" bucket at the type level — the exact classification error this lesson is trying to prevent, now baked into the type system. Go went the opposite direction: every fallible call returns `(T, error)` as an ordinary value, so there's no automatic propagation and no compiler enforcement at all — the discipline of checking `err != nil` on every call is entirely a team-culture problem, not a language guarantee (`golint`/`errcheck` exist precisely because the language won't stop you from ignoring it). Rust's `Result<T, E>` sits in between: `#[must_use]` means the compiler warns on an unhandled `Result`, giving you Go's value semantics with closer to Java's checked-exception enforcement. Python and JavaScript exceptions are unchecked by default — nothing in the signature tells you a function can throw, so "is this expected?" is a documentation and convention question, not something any tool can verify for you. **The takeaway:** no language mechanism reliably tells you which quadrant an error is in. The classification in this lesson is a design activity you do explicitly, not something you can outsource to the type checker, regardless of which language you're in.

```go
// Go: errors are ordinary values, not exceptions — nothing forces the check.
data, err := db.Query(ctx, "SELECT * FROM orders WHERE id = $1", id)
if err != nil {
    return nil, fmt.Errorf("query orders: %w", err) // %w preserves the chain
}
```

```rust
// Rust: Result<T, E> is #[must_use] — ignoring it is a compiler warning,
// not silence, and `?` propagates an Err without an exception mechanism.
fn charge_card(token: &str, amount: u64) -> Result<Receipt, PaymentError> {
    let resp = gateway::charge(token, amount)?;
    Ok(resp.into())
}
```

### The 2×2 grid

Cross the two axes and every failure lands in exactly one of four quadrants:

| | **Recoverable** | **Fatal** |
|---|---|---|
| **Expected** | **Domain error.** Validation failure, insufficient inventory, duplicate email on signup. Handle locally, return a typed result to the caller. This is not exceptional — it's a normal branch of your business logic. | **Documented shutdown condition.** Required config missing at boot, license expired, database migration required before serving traffic. Fail closed, exit cleanly, log exactly why. |
| **Unexpected** | **Transient fault.** Connection reset, request timeout, DNS hiccup, a dependency briefly returning 503. Retry with backoff (see L09), but still surface it to observability — "recovered" doesn't mean "invisible." | **Bug or corruption.** A violated invariant, a null where the type system promised non-null, an out-of-memory kill, a stack overflow from unbounded recursion. Crash loudly, page a human, do not attempt to be clever about "handling" it. |

Notice something important: the *expected* column is where your domain logic lives — these are outcomes you designed, and they should never generate a stack trace or an on-call page. The *unexpected* column is where your resilience and observability engineering lives — these are surprises, and the only two acceptable responses are "recover it quietly but log it" or "die loudly and page someone." There is no acceptable third response of "catch it, log a vague message, and continue as if nothing happened" — that's the swallowed error anti-pattern this whole guide (especially L07) is built to eliminate.

## The workflow

Use this sequence every time you're staring at a failure — in code you're writing, in a stack trace, or in a production log:

1. **Find the point of detection.** Where in the code, or where in the log line, did the divergence from the happy path first become observable? This is often *not* where the fault originated (a null value created three functions ago might not blow up until it's dereferenced here).
2. **Ask: did we already write a contract for this condition?** Check the function's type signature, the API spec, the domain model. If a case for it exists (even a generic "4xx" bucket) → expected. If nothing in the design anticipated it → unexpected.
3. **Ask: can the current operation still complete correctly, or must it be abandoned?** Be explicit about scope — is this fatal to the single request/operation, or fatal to the whole process? (Re-read the scope nuance above; this is the step people rush and get wrong.)
4. **Name the vocabulary layer.** At this specific point in the stack, is what you're looking at a fault (root condition), an error (deviated state), an exception (a specific propagation mechanism carrying that error), or a failure (already visible to an external party)? Different log lines about the "same incident" are often different vocabulary layers of one causal chain.
5. **Place it in the quadrant** (domain error / shutdown condition / transient fault / bug-corruption) and write one sentence justifying *why*, referencing what you checked in steps 2 and 3.
6. **Look for repeats.** As you classify multiple failures, shapes repeat — "missing required field" domain errors, "upstream timeout" transient faults. Repeated shapes are candidates for a shared, typed error taxonomy in code, which is exactly what L03 (error envelope design) formalizes.

Quick reference for what each quadrant typically looks like once you've classified it:

| Quadrant | Typical response pattern | Owned by |
|---|---|---|
| Expected + Recoverable | Return a typed error/result to the immediate caller; no logging noise, no page. | The function that detects it. |
| Expected + Fatal | Fail closed with a clear message; stop before doing damage (often at startup or a pre-condition check). | The boundary that owns the precondition (e.g., config loader, request middleware). |
| Unexpected + Recoverable | Retry with backoff *if and only if* idempotent; log at warning level even on eventual success. | A resilience layer (client wrapper, queue consumer), not ad hoc at every call site. |
| Unexpected + Fatal | Let it crash (process) or return 5xx (request); log at error level with full context; page if it's process-scoped. | The outermost boundary / process supervisor — never suppressed at the point of detection. |

### Worked example

Say you're looking at a checkout service. Three failures, walked through the workflow:

**Failure A — `ValidationError: quantity must be > 0`, thrown from `validateCartItem()`, caught in the route handler, returned as HTTP 400.**
- Detection point: input validation, before any state changes.
- Contract check: yes — `validateCartItem` is documented to reject non-positive quantities. Expected.
- Continuation check: the request can complete correctly by rejecting it — that *is* the correct behavior. Recoverable.
- Vocabulary: this is an *error* delivered via an *exception* (a `throw`) — never reaches "failure" because it's caught and turned into a well-formed 400 before any external party sees a system malfunction.
- Quadrant: **Domain error.**

```typescript
function validateCartItem(item: CartItem): void {
  if (item.quantity <= 0) {
    throw new ValidationError("quantity must be > 0", { field: "quantity" });
  }
}
// route handler
try {
  validateCartItem(item);
} catch (e) {
  if (e instanceof ValidationError) {
    return res.status(400).json({ code: e.code, message: e.message });
  }
  throw e; // not ours to handle — see L04
}
```

**Failure B — `TypeError: Cannot read properties of undefined (reading 'price')` inside `calculateTotal()`, from a production stack trace, no retry, request 500'd.**
- Detection point: mid-computation, `item.price` is undefined.
- Contract check: nothing in the type signature or design docs anticipated an item without a price — this is a bug (either a bad upstream join or a schema drift). Unexpected.
- Continuation check: `calculateTotal` cannot produce a correct total from bad data — silently defaulting price to 0 would be *worse* than failing (it would undercharge a customer). Fatal to this request.
- Vocabulary: fault = missing price field upstream; error = `undefined.price` access; exception = the thrown `TypeError`; failure = the 500 the customer saw.
- Quadrant: **Bug/corruption**, scoped to the single request (process itself is fine, other requests are unaffected — but this needs a bug ticket, not a retry).

**Failure C — `ECONNRESET` from the payment gateway HTTP client, retried twice with exponential backoff, third attempt succeeds, logged as a warning.**
- Detection point: HTTP client layer.
- Contract check: nothing in the domain model anticipated this specific reset, but your resilience layer *generically* anticipates "network calls can fail transiently." Unexpected at the domain level, but architecturally anticipated.
- Continuation check: the payment call is idempotent (idempotency key attached — see L09), so retrying is safe and the operation completes correctly on attempt three. Recoverable.
- Vocabulary: fault = a dropped TCP connection somewhere between you and the gateway; error = the `ECONNRESET`; it never became a failure because it was contained before the customer noticed anything but a slightly slower checkout.
- Quadrant: **Transient fault.**

Notice all three needed the *same six-step process* but landed in three different quadrants, and each quadrant implies a completely different downstream design (typed response vs. bug ticket vs. retry-with-idempotency). That's the entire point of this lesson.

**A fourth example, to show the "documented shutdown condition" quadrant** — the one people forget exists because it's rare in application code and common in infrastructure/startup code:

**Failure D — service fails to boot with `FATAL: DATABASE_URL is not set`, process exits with code 1, deployment marked failed.**
- Detection point: startup configuration loading, before any traffic is accepted.
- Contract check: yes — the service's config schema documents `DATABASE_URL` as required. Expected (the *absence* of required config is itself a modeled case, even though the specific deployment mistake wasn't).
- Continuation check: there is no correct way to serve a single request without a database connection; nothing downstream can compensate. Fatal — but *process*-fatal at boot time, not mid-traffic, which is the least damaging time for a process to die.
- Vocabulary: fault = a missing environment variable in the deploy config; error = the config loader's validation failing; this never becomes a "failure" a user experiences, because it's caught before the process ever accepts traffic.
- Quadrant: **Documented shutdown condition.** This is the one place where "fatal" is actually the *good* outcome — a service that started anyway with no database and returned 500s to every request for an hour before someone noticed is strictly worse than a deploy that failed loudly and immediately. Fail fast and fail loud is safer than fail slow and fail quiet (formalized in L06).

## Produce the artifact

**Build a taxonomy worksheet: classify 10 real failures pulled from an existing codebase or a production log.**

Where to hunt for candidates:
- Grep your codebase for `catch`, `except`, `rescue`, or `if err != nil` blocks — especially ones with a comment like `// shouldn't happen` (that comment is itself a classification claim worth checking).
- Search error tracking (Sentry, Rollbar) or log aggregation (CloudWatch, Datadog, OpenTelemetry traces) for the last 2–4 weeks of distinct error signatures — see the corpus guides on `sentry` and `opentelemetry` for where these usually live.
- Check any dead-letter queue or retry-exhausted log if you run message queues.
- Look at your API's 4xx vs 5xx split in access logs — 4xx clusters are usually domain errors, 5xx clusters are usually bugs or unhandled transient faults.

If you're struggling to find diverse examples, use this cheat sheet of where each quadrant typically hides in a normal service:

| Layer | Domain error (expected/recoverable) | Transient fault (unexpected/recoverable) | Bug/corruption (unexpected/fatal) | Shutdown condition (expected/fatal) |
|---|---|---|---|---|
| Web/API | 400 on bad request body, 404 on unknown ID | 502/504 from an upstream proxy hiccup | Unhandled `null`/`undefined` reaching a response serializer | Missing required auth secret at boot |
| Background worker | Job explicitly marked "skip, not eligible" | Redis connection drop mid-job, retried | Job handler throws on a shape it never validated | Worker refuses to start against an unmigrated schema version |
| Database layer | Unique-constraint violation on a duplicate insert | Connection pool exhausted momentarily under burst load | Query returns rows violating an app-level invariant (e.g., negative balance) | Migration required before the app is allowed to connect |
| Third-party integration | Vendor API returns a documented "insufficient funds" error code | Vendor API times out once, succeeds on retry | Vendor API silently changes its response schema and nothing validates it | API key rejected/expired at startup health check |
| Message queue | Message intentionally nacked because it's a known duplicate | Broker briefly unreachable, consumer reconnects | Message repeatedly fails processing and becomes a poison message | Consumer refuses to start without a required topic/queue configured |

For each of the 10, fill in this table:

| # | One-line description | Source (file:line or log excerpt) | Vocabulary layer | Expected/Unexpected | Recoverable/Fatal | Quadrant | Justification (1 sentence) |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| ... | | | | | | | |
| 10 | | | | | | | |

Fully worked model rows (reuse the checkout examples above as a template for the level of specificity expected):

| # | One-line description | Source | Vocabulary layer | Expected/Unexpected | Recoverable/Fatal | Quadrant | Justification |
|---|---|---|---|---|---|---|---|
| 1 | Cart quantity ≤ 0 rejected at input validation | `cart.ts:42`, `validateCartItem` | Error (via exception) | Expected | Recoverable | Domain error | Contract already documents non-positive quantity as invalid input, and rejecting it is the correct outcome, not a malfunction. |
| 2 | `undefined.price` crash in total calculation | Sentry issue #4021, `pricing.ts:88` | Fault→error→exception→failure (full chain, customer saw a 500) | Unexpected | Fatal (request-scoped) | Bug/corruption | Nothing in the schema or code anticipated a priceless line item, and computing a total from it would silently produce a wrong charge, so failing loudly is correct. |
| 3 | Payment gateway `ECONNRESET`, succeeded on retry 3 | Datadog trace, `payment-client.ts:15` | Error (never became a failure) | Unexpected (domain) / anticipated (infra layer) | Recoverable | Transient fault | The call carries an idempotency key so a retry cannot double-charge, and the customer experienced only a brief delay, not an error. |

Requirements for your 10:
- **Cover all four quadrants at least once.** If your codebase seems to have zero fatal/unexpected examples, that's a genuinely good sign (means nothing's crashed the process lately) — construct one hypothetically from a plausible bug and label the row "hypothetical."
- Don't cherry-pick 10 validation errors because they're easy to find — that defeats the exercise. A worksheet with 8 domain errors and 2 transient faults hasn't actually exercised the taxonomy.
- The justification column is graded on whether it references what you *checked* (a contract, a type signature, an idempotency guarantee) — not just a restatement of the label ("it's fatal because it's bad" is not a justification).

## Pitfalls

- **The exception-as-vocabulary trap.** Treating "exception" as a synonym for "error" works fine until you touch a language where errors are values, not control flow (Go, Rust, Zig, C). Teams that carry this conflation into a Go codebase end up writing `if err != nil { return err }` everywhere out of habit without ever asking whether that specific error needed different handling — the mechanical uniformity of "always propagate" quietly erases the classification step this lesson is about.
- **The catch-all catch block.** `catch (e) { logger.error(e); return null; }` treats a validation failure exactly the same as a segfault-equivalent. If you didn't bother to model the expected cases as distinct types, *everything* gets bucketed as "unexpected," which either causes alert fatigue (every validation failure pages someone) or, worse, causes real bugs to get the same shrug treatment as routine domain errors and go unnoticed. Fix: catch by type, not by `catch(e)` blanket.
- **Retrying the unretryable.** Mislabeling a fatal error as recoverable and blindly retrying — e.g., retrying a non-idempotent write after a timeout where you can't tell if the first attempt actually committed. This is how double-charges and duplicate emails happen. Recoverability depends on idempotency guarantees that must already exist *before* you decide something is safe to retry (full treatment in L09).
- **Confusing severity with recoverability.** A scary-looking stack trace with 40 frames isn't automatically fatal, and a quiet `return null` isn't automatically safe. Severity (how loud/alarming it looks, whether it should page someone) is a monitoring and alerting concern — see the `slos-and-alerting` guide. Recoverability (can execution continue correctly) is a control-flow concern decided at the failure site. These are orthogonal; don't let a scary log format drive a classification decision it has no actual bearing on.
- **Conflating request-fatal with process-fatal.** Two opposite mistakes here, both common: (a) killing the entire process because one request hit a bad state that only affects that request — now you've taken down healthy traffic to punish one bad row; (b) swallowing a genuine invariant violation (corrupted shared cache, connection pool in an inconsistent state) and continuing to serve *other* requests against poisoned shared state, silently corrupting more data with every request that follows. Always ask "fatal to what, exactly?" as its own explicit sub-step (step 3 in the workflow).
- **Treating the worksheet as a one-time exercise.** The value isn't the artifact sitting in a folder — it's the classification reflex becoming automatic enough that you do it silently during code review (`code-review` guide) and while writing design docs (`design-docs-adrs` guide), catching a mislabeled catch block before it ships instead of after it pages someone at 2am.
- **Classifying by error type alone, ignoring where it happened.** As shown in the "What's actually happening" section, the same `ConnectionResetError` can be a transient fault in one call site and a fatal condition in another, depending on idempotency and context available at that specific point. Building a static lookup table of "exception class → quadrant" and applying it uniformly everywhere is a shortcut that will misclassify real cases; the failure site always gets the final say (L02 covers this in full).
- **Assuming the compiler or language runtime already did the classification for you.** As covered above, checked exceptions, `Result` types, and linters can *hint* at expected-vs-unexpected, but none of them know your domain's recoverability rules. Treat static analysis as a helpful nudge, not a substitute for the human judgment this lesson is teaching.

## Terms used

- **Fault** — an underlying defect or adverse condition that could cause incorrect behavior; doesn't have to manifest visibly.
- **Error** — the deviation in program state caused by a fault; the generic umbrella term.
- **Exception** — a specific language mechanism (`throw`/`catch`) for signaling and propagating an error via non-local control flow; not all errors are exceptions.
- **Failure** — the observable end result, from an external party's perspective, that the system did not do what it was supposed to.
- **Expected error** — a condition the domain model already accounts for; part of the contract.
- **Unexpected error** — a bug or infrastructure fault not modeled by the design.
- **Recoverable** — the current operation can continue and still produce a correct result.
- **Fatal** — continuing is either impossible or would produce silently wrong results; scope can be request-level or process-level.
- **Domain error** — the expected+recoverable quadrant; a normal branch of business logic, not a malfunction.
- **Invariant** — a property a system guarantees is always true; its violation is the textbook trigger for a fatal/unexpected classification.
- **Idempotency** — the property that repeating an operation produces the same effect as doing it once; a prerequisite for safely calling something "recoverable" via retry (see L09).
- **Blast radius** — how far a failure's damage spreads before it's contained; introduced here, formalized in L08.
- **Poison message** — a message that repeatedly fails processing and would loop forever without a dead-letter mechanism; introduced here, formalized in L09.

## Going deeper

**Continue the ladder:**
- L02 [The Decision at the Failure Site](./L02-decision-at-failure-site.md) — now that you can name a failure's quadrant, learn *who* at the failure site actually gets to decide recoverable-vs-fatal, and why that decision can't be deferred to a caller who lacks the context.
- L03 [Designing the Error Envelope](./L03-error-envelope-design.md) — turn the repeated shapes you noticed in the worksheet into a real typed structure: code, message, cause chain, metadata.
- L04 [Propagate or Handle: The Rule for Every Catch Block](./L04-propagate-or-handle.md) — the catch-all-catch-block pitfall above gets its full fix here.
- L05 [Boundaries Are Where Errors Change Shape](./L05-boundary-translation.md) — internal fault vocabulary vs. the external contract you expose.
- L06 [Choosing the Safe Default: Fail-Closed vs Fail-Open](./L06-fail-closed-vs-fail-open.md) — what to do with "documented shutdown condition" and "bug/corruption" quadrants under uncertainty.
- L07 [No Error Dies Silently](./L07-no-error-dies-silently.md) — the structural fix for the catch-all trap.
- L08 [Containing the Blast Radius](./L08-containing-blast-radius.md) — bulkheads and circuit breakers, once you can already tell transient fault from bug.
- L09 [Partial Failure in a Distributed World](./L09-partial-failure-distributed.md) — retries, idempotency, sagas, dead-letter queues — the "retrying the unretryable" pitfall gets its full treatment.
- L10 [The Architect: An Error Handling Standard for the Org](./L10-architect-org-standard.md) — codifying this taxonomy as a standard everyone applies the same way.

**Related corpus guides:**
- `../engineering-safely/_index.md` and `../systems-thinking/_index.md` — the broader engineering-judgment context this taxonomy sits inside.
- `../domain-driven-design/_index.md` — where "expected/domain error" as a first-class modeled concept comes from.
- `../sentry/_index.md` and `../opentelemetry/_index.md` — the tools you'll likely pull your 10 worksheet failures from.
- `../slos-and-alerting/_index.md` and `../sre-reliability-engineering/_index.md` — how failure (the observable end of the chain) connects to what gets measured and paged.
- `../owasp-top-10/_index.md` and `../threat-modeling/_index.md` — faults deliberately induced by an attacker are still faults; the same taxonomy applies to adversarial conditions.
- `../code-review/_index.md` and `../design-docs-adrs/_index.md` — where this classification reflex should show up as a habit, not just a one-time worksheet.

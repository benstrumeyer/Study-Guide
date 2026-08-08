Error Handling Discipline. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/high-level-lesson.md)
5. [Taxonomy Of Errors](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L01-taxonomy-of-errors.md)
6. [Decision At Failure Site](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L02-decision-at-failure-site.md)
7. [Error Envelope Design](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L03-error-envelope-design.md)
8. [Propagate Or Handle](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L04-propagate-or-handle.md)
9. [Boundary Translation](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L05-boundary-translation.md)
10. [Fail Closed Vs Fail Open](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L06-fail-closed-vs-fail-open.md)
11. [No Error Dies Silently](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L07-no-error-dies-silently.md)
12. [Containing Blast Radius](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L08-containing-blast-radius.md)
13. [Partial Failure Distributed](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L09-partial-failure-distributed.md)
14. [Architect Org Standard](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/lessons/L10-architect-org-standard.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/error-handling-discipline/_design.md)


Part 1. Index.

Error Handling as a Discipline.

Most engineers write try/catch blocks; few practice error handling as a discipline, classifying failures correctly, designing stable error contracts, deciding who owns each catch block, and containing blast radius when things go wrong anyway. This guide ladders from naming a single failure at the exact line it occurred, through boundary translation and fail closed defaults, up to authoring a company wide error handling standard tied to the incident feedback loop.

Map.
Rubric, rate yourself 1 10 across the dimensions that separate a novice from an architect
Concepts, the route up, rung by rung
Dictionary, every term used in this guide, defined

Lessons.
Naming the Beast: A Taxonomy of Errors
The Decision at the Failure Site
Designing the Error Envelope
Propagate or Handle: The Rule for Every Catch Block
Boundaries Are Where Errors Change Shape
Choosing the Safe Default: Fail Closed vs Fail Open
No Error Dies Silently
Containing the Blast Radius
Partial Failure in a Distributed World
The Architect: An Error Handling Standard for the Org


Part 2. Rubric.

Error Handling as a Discipline, Rubric.

Rate yourself 1 10 on each dimension independently, most engineers are uneven across rows. The columns are level anchors, not exact scores; pick the score inside the band that best matches your evidence.


Part 3. Concepts.

Error Handling as a Discipline, Concepts (the route up).
error taxonomy, Start by learning to name what actually happened: an error, exception, fault, and failure are related but distinct concepts, and the vocabulary you use shapes the decisions you make next.
expected vs unexpected, Split every failure into expected (domain) errors your code anticipated, invalid input, insufficient funds, versus unexpected errors (bugs, faults) nothing anticipated; they deserve fundamentally different handling.
recoverable vs fatal, At the exact failure site, decide whether the system can continue degraded, retry, or must halt, this is a deliberate judgment call, not a default catch all response.
error envelope, Give every error a stable, structured shape (code, message, cause chain, metadata) instead of a bare string, so callers can branch on it programmatically instead of parsing text.
propagation vs handling, Ask, at every catch block, whether this exact frame can actually do something about the failure, if not, let it propagate instead of catching, logging, and rethrowing out of habit.
boundary translation, Recognize that internal errors are not external errors: design an explicit translation layer at every module, API, and process boundary so internals never leak.
fail closed vs fail open, When an error handler itself doesn't know what happened, choose the safe default deliberately, fail closed (lock) is usually right on security adjacent paths, fail open (leak) rarely is.
no swallowed errors, Build the structural guarantee, not just the habit, that every error gets logged, counted, or surfaced somewhere, an empty catch block should be impossible to ship unnoticed.
blast radius containment, Apply timeouts, circuit breakers, and bulkheads so one failing dependency degrades a feature instead of taking down the whole system.
retry and idempotency, Once you retry anything, you need idempotency, design writes so a retried operation never duplicates or corrupts a side effect.
distributed partial failure, Across network calls and queues, "it failed" isn't binary, design for partial failure with sagas, dead letter queues, and poison message handling instead of assuming atomic transactions.
org level standard and feedback loop, Finish by turning the previous eleven rungs into a company wide standard, and close the loop so every incident feeds back into the taxonomy, envelope, or policy.


Part 4. High Level Lesson.

Error Handling as a Discipline.

Error handling is usually treated as syntax, a block you wrap around risky code and move on. This guide treats it as a discipline: a sequence of deliberate decisions, made explicitly at ten distinct altitudes, from "what just happened at this one line of code" all the way up to "what standard does our whole engineering org enforce." After level 10 you'll be able to: name any failure precisely, decide correctly what to do about it at the exact point it happens, design a structured error contract, know who in a call stack should catch versus let fly, translate errors safely across boundaries, choose safe defaults under uncertainty, guarantee no failure ever disappears unnoticed, contain a failing dependency before it cascades, design for partial failure across networks and queues, and author an org wide standard that makes all of the above a property of the system rather than of any one careful engineer.

The levels build strictly: L1 teaches you to name a failure. L2 teaches the decision at the exact site it's detected. L3 gives that decision a stable shape to travel in. L4 decides who in the call stack is allowed to catch it. L5 handles the special case where the catch is also a trust boundary. L6 is what to do when even the catch block doesn't know what happened. L7 is the structural guarantee sitting under all of the above, nothing disappears. L8, L9 scale everything up to failing dependencies and distributed workflows. L10 turns individual judgment into an enforced organizational standard.

How to use this lesson.

Read it top to bottom once, in order, each level assumes the previous one. Then use it as a spoken format reference: ask to go deeper on any level, request a worked example replayed in a different language or domain, or ask to be quizzed against the rubric style descriptions of what "good" looks like at each level.

The 10 Level Map.

Level 1, Taxonomy of Errors.

Capability: Classify any failure as expected/unexpected, recoverable/fatal, within seconds, reflexively, the codebase's own structure should reflect the taxonomy.

Concepts in this level's cluster: error taxonomy; expected vs unexpected; recoverable vs fatal.

Teaching.

Before you can handle a failure correctly you have to name it correctly, and most engineers skip this step entirely, they see a, wrap it, and move on without asking what kind of thing did I just catch. That skipped question is where most bad error handling is born.

Four words get used interchangeably but shouldn't. A fault is the underlying defect or adverse condition that could cause incorrect behavior, a full disk, a race condition that hasn't been hit yet, and doesn't have to manifest visibly. An error is the deviation in program state caused by a fault; it's the generic umbrella term. An exception is one specific mechanism some languages use to signal and propagate an error via non local control flow (throw/catch), not every error is an exception (Go returns as an ordinary value; no exception mechanism is involved at all). A failure is the observable end result, from an external party's perspective, that the system didn't do what it was supposed to. The chain runs, and the entire discipline of error handling is the set of techniques for breaking that chain before it reaches "failure." Keep exception and error separate: exception is a delivery mechanism, error is the payload, you classify the payload, not the delivery truck. This distinction is invisible if you've only worked in Java/C /Python/JS, where the two concepts have fused; it snaps back into focus the moment you touch Go, Rust, or C (errno).

No language mechanism reliably classifies this for you. Java's checked exceptions tried to make "expected" a compiler verified property, but developers routinely wrap checked exceptions in RuntimeException just to silence the compiler, quietly moving a genuinely expected condition into the "unexpected" bucket. Go's return gives zero compiler enforcement; Rust's sits in between. Treat static analysis as a helpful nudge, never a substitute for the judgment this level teaches.

Two independent axes classify every failure. Expected vs. unexpected is about knowledge: did the design already model this condition? Invalid input, insufficient funds, a duplicate key, these are domain errors, part of the contract. A null dereference, an OOM kill, a network partition mid transaction, nobody modeled these; they're bugs or infrastructure faults. Recoverable vs. fatal is about consequence: can the current unit of work continue and still be correct, or must something stop? Critically, this is not an intrinsic property of the error type, it's a decision made at the specific failure site, based on the context available there. A ConnectionResetError is recoverable five retries into a resilient batch job; the identical exception is fatal mid way through a non idempotent funds transfer with no compensation available. Classify by type plus where and when, never by type alone. Also distinguish scope of fatal: fatal to this one request (500, process lives on) versus fatal to the whole process (an invariant is now false, e.g. a corrupted shared cache, and continuing risks silent corruption, so the process should crash and let a supervisor restart it clean). Conflating these two scopes is one of the most damaging classification errors people make.

Cross the two axes and you get a 2 no 2 grid, and each quadrant demands a fundamentally different response:
Expected + Recoverable = domain error. Validation failure, insufficient inventory. Not exceptional, a normal branch of business logic. Handle locally, return a typed result.
Expected + Fatal = documented shutdown condition. Missing required config at boot, expired license. Fail closed, exit cleanly, log exactly why, this is the one quadrant where "fatal" is the good outcome: a service that boots anyway with no database and 500s every request for an hour is strictly worse than a deploy that fails loudly and immediately.
Unexpected + Recoverable = transient fault. Connection reset, DNS hiccup. Retry with backoff, but still surface it to observability, "recovered" doesn't mean "invisible."
Unexpected + Fatal = bug or corruption. A violated invariant, a null where the type system promised non null. Crash loudly, page a human, don't try to be clever about "handling" it.

The workflow to run at every failure site: find the point of detection (often not where the fault originated); ask whether a contract already exists for this condition; ask whether the operation can still complete correctly, explicitly naming the scope (request vs. process); name the vocabulary layer (fault/error/exception/failure); place it in the quadrant with a one sentence justification referencing what you actually checked; and watch for repeated shapes, they're candidates for a shared typed taxonomy (L3's job).

Common pitfalls: treating "exception" as a synonym for "error" (breaks the moment you touch Go/Rust); the catch all that bins a validation failure and a segfault equivalent identically, causing either alert fatigue or letting real bugs slide by unnoticed; retrying the unretryable, mislabeling a fatal error as recoverable and blind retrying a non idempotent write; confusing severity (how alarming it looks, a monitoring concern) with recoverability (can execution continue correctly, a control flow concern, decided at the failure site); and conflating request fatal with process fatal in both directions (crashing the whole process over one bad record, or swallowing a real invariant violation and continuing to corrupt shared state).

Prove it: Build a taxonomy worksheet, classify 10 real failures pulled from your own codebase or production logs (grep for catch/except/, especially ones commented "shouldn't happen"; check Sentry/Datadog issues; check 4xx vs 5xx clusters). For each: one line description, source, vocabulary layer, expected/unexpected, recoverable/fatal, quadrant, and a one sentence justification that references what you actually checked (a contract, a type signature, an idempotency guarantee), not a restatement of the label. Cover all four quadrants at least once; construct a hypothetical if your codebase genuinely has no fatal/unexpected examples.

Level 2, The Decision at the Failure Site.

Capability: At the exact failure site, decide whether the system continues degraded, retries, or halts, a deliberate judgment call, not a default catch all response.

Concepts in this level's cluster: recoverable vs fatal decision (site specific application), and the four legitimate outcomes of any catch block.

Teaching.

Every catch, every, every is a policy decision made once, by whoever wrote that line, executed identically forever afterward, nobody re derives it at 3am during an incident; the code just does what it was told. That decision resolves to one of exactly four outcomes, not two:
Continue, proceed as if the failure didn't happen; the step was optional. (Unit of retreat: none.)
Degrade, proceed with a reduced, explicitly labeled guarantee, a fallback value, stale cache, a flagged incomplete result. (Retreat: the guarantee, not the operation.) An unlabeled degrade is just continue wearing a disguise, and it will bite someone downstream who assumed full fidelity.
Retry, attempt again, bounded, because the fault looks transient and the operation is idempotent. (Retreat: the attempt.)
Halt, stop the current unit of work (return an error) or stop the process (crash/restart), because continuing is worse than stopping. (Retreat: the request, or the process.)

"Recoverable vs. fatal" is too coarse on its own, it collapses cases that need different answers. An error can be recoverable (the system survives) yet still deserve halt for this one request because the request's precondition is now false. An error can be fatal to this attempt and still deserve retry, because the fault was transient and the operation is idempotent. The real question isn't "can we survive", it's "what does the evidence at this exact site tell us about what happens if we keep going."

Two frames sit underneath every decision. Fail fast vs. fail safe: fail fast says stop immediately at any invariant violation because further work on bad state compounds damage; fail safe says degrade gracefully because partial service beats none. Neither is universally correct, pick per failure site based on what's threatened. A null pointer mid transaction with state half written: fail fast. A recommendations service timing out on a product page: fail safe.

The cost of misjudging severity is asymmetric in both directions. Treating a fatal error as recoverable (retrying/continuing/degrading past something you shouldn't) gets you double charged customers, corrupted state, a poison message that takes the queue down with it, scarier because it doesn't announce itself, the system looks healthy while quietly corrupting data. Treating a recoverable error as fatal (halting unnecessarily) gets you a service that falls over on one malformed date, crash loops on flaky DNS, and trains the team to ignore alerts because most are noise. Knight Capital's 2012 incident is the canonical real world example: a stale flag caused a dead code path to activate during deploy; the failure site's decision was effectively "continue" instead of "halt." Forty five minutes and $440 million later the firm was insolvent, the accumulated result of failure site decisions that were never explicitly made, just defaulted into.

Two axes sharpen ambiguous cases: reversible vs. irreversible (if wrong, can it be undone? irreversible pushes toward halt or degrade, never blind retry) and contained vs. uncontained blast radius (does damage stay inside this request, or leak into shared state / other tenants / the process? uncontained pushes toward halting the process, not just the unit).

The workflow at every error site: classify first (expected/unexpected, from L1); ask if your state is still trustworthy (if a mutation is ambiguous, partial commit, torn write, usually halt); ask if it's idempotent and looks transient (if so, bounded retry with backoff; if not, don't blind retry, make it idempotent first or fall to halt/degrade); ask if the caller still gets a correct outcome if you skip this step entirely (continue if yes, auxiliary steps like telemetry); ask if you can produce a correct but less complete result and say so honestly (degrade, labeled); otherwise halt the unit if damage is contained, or halt the process if it's not (the "let it crash" philosophy from Erlang/OTP, applied deliberately); and write the decision down at the site  so it's reviewable, not just remembered.

Pitfalls: the "optimistic catch", one try wrapping five unrelated calls, one catch treating all five identically (split try blocks along decision boundaries, not tidiness); retry storms on non idempotent operations; unbounded/unbacked off retry loops that DoS the dependency (and yourself, via pool exhaustion); halting too eagerly on expected domain errors (crashing a whole batch job over one malformed record, should halt at the record level, not the process level); degrading without labeling it; confusing "caught" with "handled" ( is decoration, not a decision, see L4); copy pasting a catch block into a new context without re deriving the decision (continue on email failure is fine; pasted onto "send the password reset link" it silently strands a user); and treating "hasn't failed yet in production" as evidence the decision was correct, a bad decision can look fine for months until the dependency has a bad day.

Prove it: Take one real function with at least three distinct error producing calls (network, DB write, plus something optional like a notification). Tag every catch/early return with an inline, then append a summary table. If any path doesn't fit one of the four decisions cleanly, you haven't finished classifying it, go back to L1.

Level 3, Designing the Error Envelope.

Capability: Give every error a stable, structured shape so callers branch on it programmatically instead of parsing text, has designed a real envelope callers actually branch on.

Concepts in this level's cluster: error envelope (code, message, cause chain, metadata).

Teaching.

An error, once it leaves the function that detected it, has two audiences with conflicting needs. Humans (on call at 3am, a support agent) need free text explanation that can be reworded release to release. Programs (retry middleware, a UI error boundary, an alerting rule) need a small, stable vocabulary of categories to branch on. Beginner error handling conflates these into one field, the message, forcing everyone downstream to parse prose for structure that was never actually encoded. The envelope's job is to split them into their own fields.

Four load bearing pieces, plus two production grade additions:
Code, a stable, namespaced identifier from a closed (or append only) vocabulary. This is what callers branch on; treat it like a public API, because it is one. Never, that breaks the instant wording changes.
Message, human readable, instance specific, free to reword. Never used for control flow.
Cause chain, the error that caused this error, preserved rather than discarded. Every modern language has a first class mechanism: Error.cause in JS/TS, wrapping in Go, source in Rust, chained exceptions in Java/Python.
Metadata, structured, typed, code specific context (which field failed, which order ID, how many retries).
Correlation/trace ID, joins this error to the distributed trace and log line sharing its request.
Retryable flag and HTTP status mapping, the two most common questions a caller asks of an error, both answerable by inspecting the envelope rather than re deriving them per consumer.

The envelope itself needs a version field, not because you'll rewrite it often, but because the one time you need a breaking change, existing consumers you don't control must not silently break.

Designing this for a real service is a small design process, not "invent a TypeScript interface." Inventory failure modes, not error sites, walk every boundary (validation, DB, cache, each downstream call, queue, auth) and list categories; you'll find far fewer categories than throw sites, which is the point. Design the code taxonomy before the schema: namespace by domain (ORDERS.PAYMENT.CARD DECLINED), coarse enough that callers can reasonably switch over the ones they care about, fine enough that two errors needing genuinely different handling never share a code (don't lump "card declined", not retryable, with "gateway timed out", retryable, under one generic code). Implement cause chaining in the code, not just the schema, a cause field is decorative if nothing ever populates it, which depends on L4's propagate vs handle discipline. Version the envelope explicitly, and wire code/traceId/cause into observability at construction time, not re derived later by a human squinting at a log line.

A concrete worked shape: an ErrorEnvelope with v (schema version), code (closed union type), message, httpStatus, retryable boolean, traceId, timestamp, metadata, and an optional recursive cause. A validation error populates with. A wrapped upstream timeout populates with the cause chain traced all the way down to the raw ECONNRESET. An authorization failure deliberately carries sparse metadata, no user ID, no internal role names, no stack trace, because what crosses to an external caller is deliberately thinner than what's logged internally against the same traceId (this is boundary translation, L5, already at work).

Pitfalls: using the message field as the de facto code (fix is always "add/use a code," never "make the message more parseable"); free text or unnamespaced codes that collide across services; renaming or repurposing a shipped code (codes are a public contract the moment one consumer branches on them, deprecate, dual emit, then remove); swallowing the cause chain at a boundary (destroys the only evidence of what actually broke); metadata that's actually PII or secrets (a full card number "for debugging" now flows into every log sink with whatever retention policy that sink has); one giant INTERNAL ERROR code for everything unexpected (fine as a fallback, a red flag if it's 80% of your traffic, the taxonomy step was skipped); no retryable field forcing every caller to hardcode retry logic that drifts out of sync; no version field so a breaking change ships silently; and reinventing the envelope per service with no shared library, which pushes boundary translation work (L5) onto every hop instead of once.

Prove it: Design a versioned error envelope for a real service you own: a closed/namespaced code union, the six plus field shape (code, message, cause, metadata, traceId, retryable, httpStatus, version), and three populated example instances, one domain validation error, one wrapped upstream failure with a multi level cause chain, one authorization failure with deliberately sparse metadata. Document the code vocabulary as you would any API contract.

Level 4, Propagate or Handle: The Rule for Every Catch Block.

Capability: Never write a catch block without a clear reason it belongs at that frame, has removed unnecessary catch blocks from a real codebase and can articulate the propagation rule to others.

Concepts in this level's cluster: propagation vs handling.

Teaching.

Open almost any codebase and you'll find dozens of times. This code does nothing: it catches an error it cannot act on, prints a redundant line, and rethrows the identical failure. Multiply across a five layer stack and you get catch log rethrow spam: the same error logged five times under five messages, an on call engineer at 3am trying to figure out which of the five lines is real.

The fix is one question at every catch block: can this exact frame do something the caller can't? If yes, you have unique context (retry budget, fallback value, a translation to perform), handle: catch, act, stop the exception's journey. If no, you're a pipe between the failure and whoever knows what to do about it, propagate: don't catch at all, or if you must add context, rethrow a wrapped error preserving the cause and let it keep climbing.

There is no honest third option. "Catch, log, rethrow the same object" looks like a third option but is propagation wearing a costume, the error still climbs, but with a usually redundant side effect and a lie: it implies "we did something," when the log statement did nothing the frame that actually handles it wasn't already going to do.

The critical reframe: the decision to catch is about who owns the response, not who happened to be nearest the throw. Ownership lives at whichever frame has both (1) enough context to know the right recovery behavior and (2) the authority to decide it on the caller's behalf. A generic string formatting helper three calls deep has neither. An HTTP controller mapping a domain exception to a status code has both. Most frames in between have neither and should get out of the way, "propagate" isn't a lesser choice, it's correct for any frame lacking those two things.

The more dangerous cousin of catch log rethrow is error laundering: catching and rethrowing a different, poorer object without preserving the original as cause. throws away the fact that it might have been a network timeout, a malformed token, a currency mismatch, all that information existed for a few nanoseconds and was discarded on purpose by code that looks careful because translating abstraction levels is legitimate (that's L5's boundary translation) but was done here without preserving the chain. The fix is nearly free in every modern language: in Python, in JS, a constructor overload taking the original throwable in Java, in Go. There is essentially never a good reason to raise a fresh error from inside a catch without chaining the original.

Three legitimate reasons to catch, and nothing else survives the "can this frame do something" test: (1) you have a real fallback; (2) you're translating across a boundary, domain exception becomes HTTP status, this is handling because you're making a real decision about what the next contract speaking layer should see (full treatment in L5); (3) you're adding context before continuing propagation, you genuinely know something the exception doesn't ("failed while processing batch item number 47 of 200"), and you wrap (not replace) the original before letting it climb.

The workflow for auditing any catch block: find every catch in the path (don't skip trivial looking ones, that's exactly where the anti pattern hides); ask if this frame has a fallback, retry decision, or translation to perform; if it's a handle, write the recovery and stop, don't rethrow after handling, that means you didn't actually handle it; if it's a propagate, delete the catch block entirely if possible, an uncaught exception already propagates, and a do nothing catch is strictly worse than no catch (more code, more chances someone "helpfully" adds a swallow later); if you need to add context, wrap using your language's cause chaining mechanism and verify (by test, not by eye) the original is still reachable; and verify against the whole call stack, not the function in isolation, a single catch can look reasonable alone and still be the third identical catch log rethrow in the chain.

Pitfalls: catch log rethrow spam (delete these, let propagation reach wherever centralized logging, L7, actually lives); error laundering (permanently destroys the ability to answer "why did this actually fail," no log searching downstream recovers information never written down); catching broader than you can handle ( or bare silently absorbs every other kind of failure too, including bugs and OOM errors that should have crashed loudly, catch the narrowest type matching your actual recovery logic); confusing "I caught it" with "I handled it" (the test is behavioral, did execution continue with a real, intentional alternative?); handling too early out of habit (returning null/a default with no comment explaining why that's safe is functionally identical to catch and ignore, L7's core anti pattern, even though technically "handled"); losing the stack trace even without losing the message ( preserves words but not type, stack, or structured data, this is laundering even when it doesn't feel like it); rethrowing inside a finally block, which in several languages silently discards whatever exception was in flight from the try (a language level trap worth grepping for explicitly); and treating "propagate" as "do nothing, ship it", propagation is a decision, not an absence of one, and it should be legible to a reader.

Prove it: Draw a call stack diagram of a real multi layer request path (ideally 4+ layers: HTTP handler becomes service becomes repository/client becomes external call). Mark each layer PROPAGATE or HANDLE with one sentence reasoning naming specifically what context or authority that layer has or lacks. If two adjacent layers both say PROPAGATE with no boundary crossed between them, that's not a finding to note quietly, that's a catch log rethrow instance in production. Circle it.

Level 5, Boundaries Are Where Errors Change Shape.

Capability: Never let internal error types leak across an API/trust/process boundary, has implemented a real boundary translation layer mapping domain errors to external contracts.

Concepts in this level's cluster: boundary translation.

Teaching.

A boundary is any seam where the error vocabulary changes: process/network boundaries (HTTP, gRPC, queue, webhook), module/package boundaries inside one process, third party boundaries (a DB driver, an SDK), presentation boundaries (CLI, UI). Internal errors are rich and specific, InsufficientFundsError, a raw, a TypeError from a null three layers deep. None of that is safe or stable enough to hand to a client, another team, or a queue consumer.

Errors cross a boundary in two directions, and both need a deliberate translation layer. Inbound translation (external becomes internal) converts a foreign exception type or driver specific code into your domain's vocabulary before business logic touches it, this is DDD's anti corruption layer: a Postgres becomes a DuplicateEmailError. Outbound translation (internal becomes external) converts your domain's rich exceptions into the boundary's contract, an HTTP status + body, a gRPC status, a queue ack/nack decision, a CLI exit code. Most teams under invest in this direction.

Why the shape actually has to change, not just get relabeled: internal errors are for your team, your logs, rich and specific, and can change every sprint as you refactor. External contracts are for a client or another company, must be small and stable, versioned like any API. Failure to translate is a bug on the inside and a security defect on the outside, an untranslated internal error leaking across a boundary reveals file paths, framework versions, sometimes query fragments (OWASP A05:2021, information disclosure), and it's simultaneously an API stability bug, because a client that pattern matched on your exception's breaks the moment you refactor, because you never gave them a contract, you gave them your internals by accident.

The fix is structural: translation happens in one place per boundary, as a dedicated layer driven by an explicit map, not scattered with ad hoc string sniffing at each call site. A boundary translator has three jobs minimum: look up the specific translation for known domain error types; redact/strip anything unsafe (stack traces, internal IDs, cause chains) from what crosses; and provide a fail closed default for anything not in the map, an unmapped exception must never fall through to something more specific than "internal error," because an unmapped 500 is safe and an unmapped 200 (or a leaked internal string) is not.

The workflow: inventory every boundary in the system; for each, decide the contract shape it actually needs (HTTP wants status + RFC 7807 problem+json body; gRPC wants a google.rpc.Status code, not an HTTP status shoehorned in; a queue consumer wants a retry decision, ack/nack/dead letter, not a status code at all; a CLI wants an exit code plus stderr, no stack trace unless ); build the translation map as a single explicit table, one file, one function, one source of truth per boundary; implement translation as infrastructure (middleware, an interceptor), never inline in a handler, domain code should know nothing about HTTP; decide per field what's preserved vs. redacted vs. logged only (cause chain and stack trace go to logs/tracing with a correlation ID, never the response body); default to fail closed for anything unmapped; write a contract test per boundary asserting the mapping holds and that the body never leaks stack traces, SQL, or file paths; and watch for boundary chains, in, if A's outbound client re wraps B's correctly translated 404 into a generic error before A's own boundary translates again, A's client gets a 500 for what was really a 404 two hops down. Translators in a chain need to recognize and re propagate an already well formed upstream contract, not blindly re wrap it.

A concrete worked shape for: domain errors (ValidationError, AccountNotFoundError, InsufficientFundsError, ConcurrentModificationError) know nothing about HTTP, no field anywhere says "404." A TRANSLATION MAP keyed by constructor maps each to, 400/404/422/409 respectively, with an explicit for anything not in the map. The middleware calls and logs full detail to observability only when it hits the fallback branch. The contract test's most important assertion isn't the happy path mapping, it's that an unmapped TypeError degrades to 500/INTERNAL ERROR and never leaks its message into the body.

Pitfalls: the leaky boundary, a raw driver exception or unhandled TypeError reaching the client with a stack trace still attached, usually because a framework's default error handler was left in place in production; string matching on instead of types ( breaks the moment someone rewords for readability); inconsistent mapping across endpoints because two engineers each wrote their own inline translation instead of sharing one map; losing the cause chain in translation (strip for the client, never for your own logs, log the full internal error server side with the correlation ID even as you sanitize the response); conflating faults and expected errors at the boundary, mapping every domain error to 500 "to be safe" throws away all the L1/L2 taxonomy work, a client who sent invalid input deserves a 400 they can act on; re wrapping across boundary chains and losing the original signal; no contract test on the map so it silently drifts (someone renames a domain error class during a refactor, the map's key goes stale, TypeScript won't catch a stale runtime Map key, and the mapped case quietly falls through to 500); treating boundary translation as HTTP only (a queue consumer trying to map a PoisonMessageError to an HTTP status is applying the wrong contract to the wrong boundary, see L9); and forgetting the inbound direction (teams remember to translate errors out to HTTP but forget to translate driver/SDK errors in, so a raw Postgres error code ends up handled, or mishandled, by business logic that has no business knowing what it means).

Prove it: Implement a real boundary translation layer for one endpoint with a naturally rich error surface (not found, validation, business rule violation, concurrency conflict all show up for free on something like a funds withdrawal endpoint). Domain errors that know nothing about the transport; a single translation map; middleware that calls it; and a contract test that proves both the happy path mappings and that an unmapped error fails closed to the generic 500 with nothing internal leaked.

Level 6, Choosing the Safe Default: Fail Closed vs Fail Open.

Capability: Pick safe defaults under uncertainty, especially on security adjacent paths, has identified and converted at least one fail open authorization/validation path to fail closed, with the tradeoff documented.

Concepts in this level's cluster: fail closed vs fail open.

Teaching.

Picture two elevators: one loses power and the doors stay shut (stuck, but you can't fall down the shaft); the other loses power and the doors pop open (you can escape, but so can anyone who wasn't supposed to be there). Fire doors are the mirror image, they unlock on power loss, because trapping people during a fire is worse than letting an unauthorized person through. Same failure, opposite defaults, because the asymmetry of harm is opposite.

Every gate in your system, "is this request allowed," "is this input valid," "did this payment clear", eventually hits a case where the guard itself fails: the auth service times out, the config fetch 500s, the schema validator throws instead of returning false. At that moment you're not choosing correct vs. incorrect, you're choosing a default under total uncertainty. Fail closed means the default is deny/block/reject. Fail open means the default is allow/pass/proceed. Most fail open bugs aren't chosen on purpose, they're the accidental shape of a written to keep the app from crashing, without anyone asking what the catch block implies about trust.

Three things have to be true for this to apply: there's a gate (a boolean ish allow/block decision); there's a failure mode where the gate can't determine the correct answer; and someone, developer, framework default, library, fills the gap, whether or not anyone decided on purpose. Uninitialized booleans default to false in most languages, which accidentally makes many hand rolled auth checks fail closed (lucky); a written to "not block the user during an outage" makes the same class of check fail open (usually unlucky). The danger isn't fail open or fail closed in isolation, it's unexamined defaults, because they get exercised precisely during incidents, when the system is already stressed and least equipped to absorb a bad guess.

A related vocabulary split from physical security: fail safe prioritizes safety of people/data over restriction (a fire door unlocking); fail secure (fail closed) prioritizes restriction over availability (a vault door staying locked). These are not always aligned, "safe" depends what you're protecting, which is why "always fail closed" as a blanket rule is itself a bug waiting to happen.

The asymmetry test is the whole decision: compare the cost of a false allow (unauthorized access, data leak, fraudulent transaction) against the cost of a false deny (a legitimate user blocked, a feature hidden temporarily). When false allow cost is unbounded/irreversible, fail closed. When false deny cost is unbounded/irreversible (someone can't call 911), fail open. When both are bounded and recoverable, it's a genuine tradeoff that should be made explicitly and written down, not left as an implementation accident. A default picking table for common gates: authentication and authorization default closed (a false allow is the root of almost every downstream access control failure); input validation and TLS verification default closed; payment capture defaults closed (irreversible movement of money); feature flag lookup defaults open, falling back to a safe baseline variant (the flag service being down shouldn't take the whole product down); a rate limiter is usually open unless it exists specifically to stop abuse of an expensive/dangerous action, in which case it flips closed; a circuit breaker on a non critical dependency defaults open (skip the call, degrade, the breaker exists to protect availability, not add a new outage); DNS/service discovery resolution failure defaults closed (don't route to an unresolved target); audit logging failing should be open for the user facing action, but the failure to log must itself be loud (L7).

Three named real failure modes worth knowing: "goto fail" (Apple, 2014), a duplicated in Apple's TLS stack caused signature verification to jump to its success exit even when a check had failed, silently passing verification for malformed certificate chains, fail open by accident, in code whose entire job was to fail closed; the lesson is that a validator's only acceptable default is deny, structurally impossible to bypass by a control flow mistake (write at the top, mutate only on explicit success, never accumulate "looks fine so far" and return it at the end). Misconfigured WAF "fail open" mode, a legitimate feature (don't take down all traffic when the rule engine hiccups) that teams flip on without reading the tradeoff, discovering mid incident that "the WAF was up" didn't mean "the WAF was filtering." DNS resolution failure treated as "no restriction", an egress filter with nothing to match against defaults to permitting the connection, turning a DNS outage into a way to route around an otherwise solid network policy.

The workflow: inventory the gates (grep for isAuthorized, canAccess, feature flag lookups, rate limits, circuit breakers, signature verification); for each, find the uncertain path (what happens in the catch, the timeout branch, the null case); classify the domain using the asymmetry test; make the default explicit in code, not implicit in control flow ( with a comment stating why, not "falls through the catch block"); instrument the default path (a triggered fail closed default should page, your system is degraded and users are being blocked; a triggered fail open default should be logged and counted, because it means your system briefly had no security guarantee at all); test the failure path on purpose (kill the dependency in staging, confirm the gate does what you decided, not what you assumed); and write the decision down so nobody "fixes" a deliberate fail closed default back to convenient fail open during an unrelated refactor.

Pitfalls: "always fail closed" as a blanket policy (the most common overcorrection, applied to a feature flag or non critical cache it turns every blip into a full outage; apply the asymmetry test per gate); the silent catch all default ( where the value was chosen to satisfy a type checker, not a security decision); fail closed with no alerting (a fail closed default firing unnoticed is a slow motion outage disguised as "working as designed"); confusing "caught the exception" with "handled the failure" (catching stops a crash, which feels like progress, but the risk was always what the catch decides on behalf of the user); different gates in the same request path disagreeing (authn fails closed, authz fails closed, rate limiting fails open, inconsistency creates a Swiss cheese model where an attacker only needs the one gate that leaks); retrying into a fail open path (a caller retrying with backoff might hit a different code path on the N th attempt that defaults open, laundering a denial into an allow through persistence); cached "last known good" used as a silent fail open (an unbounded age cache can serve a revoked permission from three days ago as valid during an outage that started after the revocation); and testing only the happy path (if your suite never kills the dependency behind a gate, the fail open/closed behavior is unverified regardless of what the code appears to say).

Prove it: Produce a decision memo plus a code diff converting a real fail open gate to fail closed. The memo names the asymmetry explicitly (false allow cost vs. false deny cost), states what's being given up (usually availability during the outage), and draws the boundary of the decision so it isn't over generalized to gates where fail open is actually correct.

Level 7, No Error Dies Silently.

Capability: Instrument every error path so nothing dies unlogged and uncounted, has built or enforced the structural guarantee (lint rule, framework hook, review checklist) that makes silent failure impossible.

Concepts in this level's cluster: no swallowed errors.

Teaching.

A smoke detector with a dead battery doesn't change whether the fire happens, it changes when you find out. Best case, an alert fires and an engineer fixes it in ten minutes. Worst case, a customer discovers it three weeks later, and now it's a support ticket and a forensic reconstruction instead of a log line. This lesson isn't about handling an error correctly (L2/L4), it's about the narrower, mechanical guarantee underneath: every single error, no matter how it's handled, leaves a trace. Handling can be wrong; that's a judgment call reasonable engineers disagree about. An error producing zero signal anywhere is never a judgment call, it's a structural hole, and the fix isn't "try harder to remember", it's making forgetting impossible.

There are two failure modes that both look like "the app is broken" but need different fixes. The error was handled wrong, swallowed by domain logic, retried a hundred times, masked by a default, that's a design bug (L2/L4's territory). Or the error was never observed at all, the catch block ran and the information evaporated, that's an instrumentation gap, this lesson's territory, and it's more dangerous because it's invisible by definition: you can't grep logs for something that was never logged. Teams discover these gaps only when a customer complains, a reconciliation job finds a mismatch, or someone stumbles on a bare during unrelated work.

The canonical shape is the empty catch block anti pattern, written under deadline pressure with every intention of coming back, and nobody ever does. But there's a whole family of near miss variants that are just as silent: logging to a console nobody tails in production; logging at debug level, filtered out in prod; (the caller can't distinguish "no data" from "fetch blew up"); (masks the failure as a legitimate business outcome); unbounded silent retry with no cap and no counter (an invisible CPU/queue leak); on a promise; a finally block that throws and shadows the original error; a fire and forget async call with no await and no; and, the subtlest one, an error caught and logged, but with no correlation/trace ID, an orphan log line that's technically "logged" but functionally unsearchable, tied to nothing. Observability isn't "did we call a logging function," it's "can a human or a machine act on what we captured."

Error observability has to be a structural guarantee, not a habit, and you get there through three mechanisms of ascending strength: convention (a style guide says "always log in catch blocks", weakest, depends entirely on humans remembering); lint/static analysis (a rule flagging empty catch blocks or unawaited promises, stronger, catches mistakes before they ship, but only shapes the rule anticipates); wrapper/framework enforcement (the only way to catch an error is through a helper that forces you to supply a log statement and a metric name as part of its API, strongest, makes the bad shape impossible to write in the first place). Mature systems converge on the third tier.

The general principle a dead letter queue teaches: every code path needs a designated place errors go when they can't be resolved in line. For a request handler that's a structured error response plus a log line; for a background job, a job failure table or DLQ; for an event consumer, a DLQ topic. A poison message that's dead lettered isn't resolved, but it's observed, someone sees the DLQ depth metric rise and goes to look. Compare a consumer that catches the processing exception, acks the message anyway, and moves on, the message is gone, the data is gone, and there's no metric, nothing to page on. Same underlying failure, radically different observability outcome. If you can't answer "where does this failure go if nothing else works," you have a gap, full stop.

The workflow: inventory every catch site and async failure boundary (try/catch, promise, global unhandled rejection handlers, queue consumer error callbacks, cron failure paths, webhook delivery failures); classify each by what currently happens on error; pick the minimum instrumentation contract every catch site must satisfy (structured log with cause chain and correlation context; a counter tagged with error type and origin; an explicit "then what", rethrow, typed error, bounded retry, or dead letter); build the wrapper that makes the contract cheap to satisfy correctly (if satisfying it needs four lines of boilerplate at 200 call sites, it'll be done inconsistently and rot, a single helper collapses that to one line); wire the metric into an actual alert and the log into a query runnable in under a minute (a metric nobody looks at is a diary entry, not observability); instrument one real path end to end and verify the signal actually appears, trigger the failure, confirm the log has correlation context, confirm the metric moved, confirm the dashboard/alert reflects it; and add a lint rule or review checklist item to prevent regression.

Pitfalls: logging without correlation context (a stack trace with no request/trace ID is nearly as useless as no log line, the single most common "we thought we had observability but didn't" gap); catching too broadly and reporting too narrowly (reporting "something went wrong" throws away the distinction between "the database is down" and "the input was malformed," two errors needing completely different alert routing); the metric exists but nobody set a threshold (a smoke detector with the battery left out of the box); retry loops that "handle" the error by trying forever, invisibly (looks resilient from the outside, but it's stuck, consuming resources, and delaying discovery); a DLQ with no consumer (satisfies "don't lose the message" but not "no error dies silently" if nobody reads it); swallowing at a library boundary and re throwing a generic error that drops the cause (technically not silent since it throws, but destroys the original stack trace and type, always attach when re wrapping); treating "we log errors" as done without a demonstrated path from catch block to dashboard (the gap between "the code calls a logger" and "an on call engineer will actually see this within their alert SLA" is where most silent failure incidents live); sampling that drops error level events (high volume systems that sample uniformly can silently sample away rare error events precisely because they're rare, error/warn level events should generally sample near 100%); and testing only the happy path of the error handler itself, not the full signal pipeline (a unit test asserting reportError was called with the right args doesn't prove the metric reaches Prometheus in production).

Prove it: Two parts. First, an error observability checklist short enough to paste into a PR template, no bare catch, cause chain captured, structured log at warn/error level with correlation context, a metric tagged operation, error type, an explicit "then what," a DLQ/failure table destination for background work, unhandled rejections wired to the same pipeline, an alert threshold that actually exists. Second, one real code path instrumented end to end with proof: trigger the failure, and confirm via an actual log query, an actual metric increment, an actual DLQ entry, and an actual firing alert rule, not just that the code looks like it should do these things.

Level 8, Containing the Blast Radius.

Capability: Apply timeouts, circuit breakers, and bulkheads by default on external calls, has written and implemented a real resilience spec for an external call.

Concepts in this level's cluster: blast radius containment (timeouts, circuit breakers, bulkheads).

Teaching.

A payment service calls a fraud scoring API, which has a bad afternoon, p99 latency goes from 80ms to 45 seconds. Nobody touched the payment service's own code, yet every checkout thread is now parked waiting on a socket read, the thread pool fills, health checks start timing out with no thread free to answer them, the load balancer marks the instance unhealthy, and traffic piles onto the remaining instances, which fill too. Twenty minutes later the whole payment service is down, not because payments are broken, but because fraud scoring is slow. A slow or broken call anywhere is contagious by default; the failure didn't spread because the dependency was important, it spread because nothing stopped it from spreading.

Everything up through L7 was about a single error at a single site. This level is about what happens when failures at that site become frequent or sustained, when the question shifts from "how do I handle this one error" to "how do I stop this class of errors from cascading through everything downstream." Three mechanics explain almost every cascading failure. Unbounded waiting turns a slow dependency into a stopped system: a call with no timeout holds a thread/connection/goroutine forever when the dependency hangs; enough of that and you run out of the resource, and now unrelated requests that don't even touch the slow dependency start failing too, because there's no capacity left. Retrying a struggling dependency makes it struggle more: a thousand callers each retrying 3 times turns one dead dependency into four times the load on a dependency that was already dead, and it now can't recover once it comes back up, because it's immediately buried again (the thundering herd). Shared resource pools turn one dependency's failure into every dependency's failure: if fraud check calls and inventory check calls draw from the same connection pool, fraud scoring going slow exhausts the pool and inventory checks start failing too, even though inventory has nothing wrong with it (the ship design term is bulkhead, physical partitions so one flooded compartment doesn't sink the hull).

These three compound in sequence in a typical postmortem: a slow dependency without a timeout holds threads; those threads are shared (bulkhead missing), so the pool exhausts; callers see failures and retry aggressively (backoff missing); the retries add load to an already struggling dependency and chew through the scarcer pool faster; nothing ever notices "this dependency is unhealthy, stop calling it" and backs off systemically (circuit breaker missing). Four missing controls, one outage, and the postmortem reads "the fraud API took down payments" when actually payments took down payments by having no containment around its own call to fraud.

The four tools: timeouts stop waiting, circuit breakers stop trying, bulkheads stop sharing, backoff stops hammering. A circuit breaker tracks failure rate over a rolling window and, once it crosses a threshold, trips open: stops calling the dependency for a cool down period and fails fast (or falls back) instead, then allows a small trickle of trial calls through in a half open state to test recovery before fully closing, a breaker with no half open state either stays permanently open (a manual outage nobody remembers to flip back) or flips straight from open to closed on the first success and gets instantly re tripped by a still flaky dependency.

The workflow for any external call: classify the call's criticality (critical path needs fast failure plus a fallback; optional/enhancing needs to be allowed to fail cheaply and get skipped); set a timeout budget derived from your own SLA, not a guess (distinguish connect timeout from read/request timeout, a hung TCP connection and a slow but alive server fail differently and both need bounds; never rely on library defaults, many HTTP clients default to no timeout at all); decide the retry policy after checking idempotency first (a GET is safe to retry; a without an idempotency key is not, retry small and bounded, 2 3 attempts, with exponential backoff plus jitter, only for retryable error classes like timeouts and 502/503/504, never for 4xx which will fail identically every time); add a circuit breaker in front of the call; isolate the resource pool, give this dependency its own connection pool or concurrency limiter, sized to what you can afford to lose entirely, never sharing a pool between unrelated dependencies; define the fallback/degraded behavior concretely (cached last known value, a neutral default, a manual review queue, skip and continue, this is where L6's fail closed/fail open judgment reappears, applied per dependency); and observe the containment itself, not just the underlying failure, emit metrics for timeout rate, retry count, breaker state transitions, bulkhead rejection count, because a breaker that's been open for six hours is itself an incident, even if nothing downstream is currently on fire.

A concrete worked spec, checkout becomes fraud scoring API: criticality is critical path but with a safe degraded mode; connect timeout 300ms, request timeout 800ms (derived from checkout's own 2.5s p99 budget divided across sequential steps); retry policy up to 2 retries with jittered exponential backoff, only on timeout/503/connection reset, never on 4xx; circuit breaker trips at 50% failure rate over a rolling 20 call window (minimum 10 calls before eligible), opens for 30s, half open allows 3 trial calls; bulkhead is a dedicated pool capped at 15 concurrent in flight calls, separate from inventory/shipping pools; the fallback on timeout or open breaker is to flag the order, let checkout complete, and enqueue for manual review, a deliberate fail open on this specific gate because a human reviewing one order is far cheaper than blocking all checkouts; and the whole thing emits timeout/retry/breaker state/bulkhead rejection metrics with an alert if the breaker is open more than 5 minutes, because an open breaker sitting quiet for hours means orders are silently skipping fraud review.

Pitfalls: setting timeouts on the one call you're currently working on while twenty other calls in the same codebase still use library defaults (no timeout), audit every outbound call, not just the one in front of you; retrying non idempotent operations (can double charge if the first attempt actually succeeded and only the response was lost); retry storms from synchronized backoff with no jitter (every client backs off exactly 200ms and they all retry at exactly the same moment); a circuit breaker with no half open state; shared thread/connection pools across unrelated dependencies (the single most common way bulkheads get skipped, everyone reaches for "the" default HTTP client instance); retrying inside a circuit breaker's open window because retry logic and breaker logic aren't coordinated, defeating the point of the breaker; a fallback chain that's actually another unhandled failure three calls deep (a cache miss path that isn't itself handled); treating containment as one size fits all (a payment gateway and an analytics ingestion endpoint should not share a timeout/retry/fallback policy, copy the process of deciding, not the specific numbers); and no alerting on the containment state itself (a breaker stuck open for hours silently degrades the feature it protects until someone manually notices the manual review queue has ten thousand items in it).

Prove it: Write a resilience spec (table: control, decision, rationale) for one real external call your system makes, then implement it, timeout budget, retry policy checked against idempotency, circuit breaker with a half open state, a dedicated bulkhead pool, and a named, concrete fallback that every failure path funnels into. Wire in the metrics that let you see the containment working, not just assume it.

Level 9, Partial Failure in a Distributed World.

Capability: Design for partial failure and compensations rather than assuming atomicity, has mapped every partial failure state of a real multi step workflow with its compensation or dead letter path, and ideally has shipped a saga in production.

Concepts in this level's cluster: retry and idempotency; distributed partial failure (sagas, dead letter queues, poison messages).

Teaching.

Every lesson before this one lived inside a single process: if step 3 throws, steps 1 and 2 are still valid state sitting in RAM, and you decide what to do with full information. Distributed systems throw that comfort away. The moment a workflow crosses a network call, a queue, or a second service, "it failed" stops being a boolean. A payment call can fail because the card was declined (you know this cleanly), because the request never arrived (you don't know this), or because the request arrived, the charge succeeded, and the response got lost on the way back (you very much don't know this, and retrying double charges someone). The single most dangerous sentence in distributed systems is "let's wrap it in a transaction", there is no database spanning your service, the payment processor, the shipping carrier's API, and a queue broker. ACID guarantees inside one process do not exist across process boundaries, and the failure site can't always even tell you whether the far side's state changed.

A network call can fail in four distinct ways, not one: the request never left (client side failure before the wire, safe to retry); the request never arrived (network partition, timeout before receipt, safe to retry); the request arrived and was processed but the response was lost (retrying without idempotency protection means doing the work again); the request arrived and is still being processed when your timeout fires (you genuinely don't know the outcome yet). From the caller's point of view, cases 2, 3, and 4 are indistinguishable, they all look like "the call timed out." You cannot fix this by trying harder to detect which case occurred; you fix it by designing every step so that retrying is always safe regardless of which case actually occurred. That's idempotency, and it's the load bearing property that makes retries possible at all.

Idempotency means calling an operation N times has the same effect as calling it once. is idempotent; is not, do it twice and someone's credited twice. The standard mechanism is an idempotency key: the caller generates a unique key per logical intent (not per HTTP request, per checkout attempt), and the server stores "I've seen this key, here's what I did" so a retry with the same key returns the cached result instead of redoing the work. Stripe requires an header on payment creation for exactly this reason.

Sagas give up atomicity on purpose: a sequence of local transactions, each with a matching compensating action that semantically undoes it if a later step fails. This is not a database rollback, you can't un charge a credit card by reversing a log entry, you have to issue a refund, a new, forward moving business operation, not a reversal, and it might itself fail, need retrying, or need a human. Two ways to coordinate: orchestration, a central coordinator explicitly calls each step and invokes the matching compensation on failure; easy to reason about, but the orchestrator itself can crash mid workflow and needs its own persisted progress. Choreography, each service reacts to the previous one's events and emits its own; scales better organizationally, but failure paths become implicit, requiring you to read five services' event handlers to reconstruct "what happens if payment fails." Neither is universally correct: orchestration suits workflows with a clear owner and bounded steps (checkout); choreography suits loosely coupled domains where many independent consumers react to the same event.

A poison message is one a consumer can never successfully process, malformed payload, a bug that null refs on this specific data shape, a reference to a deleted entity. Without a plan, poison messages either retry forever (burning resources, sometimes crash looping the consumer) or head of line block, sitting at the front of an ordered queue, stalling every message behind it. The fix is a dead letter queue: after N delivery attempts, move the message aside so the main queue keeps flowing. The DLQ needs an owner, an alert, and a runbook, or it's just L7's swallowed error problem wearing a queue costume.

The workflow: draw the workflow's steps as a chain, not a function call, listing which system owns each transition; for every step, ask if it's idempotent as written, and fix it before anything else if not (idempotency key, conditional write like, or a naturally idempotent operation); for every step, define the compensating action, write these down even for steps that "almost never fail," because almost never is where 3am incidents live; decide orchestration vs. choreography and who owns saga state, including where progress persists so a crashed orchestrator can resume rather than lose track; classify every failure as retryable or terminal, with a backoff schedule, max attempts, and what happens after max attempts (this is where DLQ handling plugs in); for every queue consumer, define the DLQ path explicitly, who's alerted, what's the triage runbook; and produce a failure mode map, every partial failure state the workflow can land in, with its compensation or dead letter path.

A worked failure mode map for covers: a timed out order write (retryable, idempotent by client generated order id); a timed out payment call (retryable only with an idempotency key, since the charge may or may not have gone through); a definitively declined payment (terminal, no compensation needed since nothing downstream happened yet); payment succeeded but inventory reservation fails, out of stock (terminal at this step; compensating action is RefundPayment, mark the order cancelled); payment and inventory both succeeded but fulfillment times out (retryable with an idempotency key, the carrier API returns the existing shipment if already created); all three prior steps succeeded but fulfillment terminally fails, e.g. carrier rejects the address (terminal; compensating actions in reverse order, release inventory, then refund payment); an event published in a choreographed saga that its consumer never receives (a detection problem, not a retry problem, needs a timeout watchdog that alerts and replays from the event log if no downstream confirmation arrives within an SLA); a malformed event that's a genuine poison message (after N attempts, DLQ, alert, manual inspection and replay); and, the two rows that separate a working design from a plausible looking one, the refund compensation itself failing (needs its own retry queue and, after exhaustion, a DLQ plus a page, because "money is stuck" is a real incident, not a shrug) and the orchestrator process crashing mid saga (needs persisted per step state so a restarted orchestrator resumes from the last completed step instead of losing track or blindly re running non idempotent steps). Almost every team designs the happy path compensations; almost none design what happens when the compensation itself fails or the coordinator dies mid flight, those two gaps are where real incidents live.

Pitfalls: treating a timeout as a definitive failure (it means "I don't know," not "it didn't happen", retrying a non idempotent operation after a timeout is how double charges happen; assume the far side might have succeeded until proven otherwise); writing compensations as database rollbacks instead of business operations (you can't ROLLBACK a charge that already hit a card, the compensation is a refund, a new auditable forward action); "our retries are rare so idempotency doesn't matter" (retries are the normal response to normal network jitter and pod restarts, idempotency defends against Tuesday, not a rare edge case); poison messages retried forever with no DLQ; a DLQ with no owner or alert (you've moved the swallowed error from app logs to a queue, which isn't the same as fixing it); assuming the saga orchestrator itself is infallible (if it persists nothing and crashes mid flight, the saga is stuck with no record of what completed); confusing "eventually consistent" with "eventually correct" (a choreographed saga where a consumer never receives an event sits inconsistent forever unless something is explicitly watching, timeout watchdogs, reconciliation jobs, event replay); testing only the happy path and the "fails immediately" path (the hard bugs live in the state where step 2 of 3 succeeded and step 3 timed out, chaos test by killing the process mid step); and ordering compensations wrong (they often must run in reverse order of the original steps, because later steps may depend on earlier ones still being "held", get this backwards and you release inventory back to the pool while a shipment is technically still pending against it).

Prove it: Build a failure mode map for one real multi step distributed workflow in your own system: the happy path chain annotated with what "done" means at each hop, then a table of every partial failure state (not every step, every state the world can actually be in), each row marked retryable or not, with its compensation or dead letter path. Explicitly include the two rows most teams skip: what happens when a compensation itself fails, and what happens when the thing coordinating the saga crashes mid flight. Attach a short DLQ runbook for any poison message row.

Level 10, The Architect: An Error Handling Standard for the Org.

Capability: Author and land a company wide error handling standard others adopt, with a review checklist in active use.

Concepts in this level's cluster: org level standard and feedback loop.

Teaching.

Nine levels ago you started with a single failure site: one function deciding whether to catch or throw. By L9 you were reasoning about sagas and dead letter queues spanning a dozen services. Somewhere in that climb, every team learned the same lessons independently and arrived at different answers, Team A wraps domain errors in, Team B throws typed exceptions the framework serializes, Team C has no typed errors at all, Team D's circuit breaker trips after 3 failures, Team E's after 50. When an incident touches four services, the on call engineer spends the first twenty minutes just learning which envelope shape and retry policy each one uses, before diagnosis even starts. This is the building code problem: a single contractor can build a sound house by instinct; a city full of contractors, each with their own instincts, produces a skyline where nobody can predict which buildings survive an earthquake. Individual competence does not compose across an organization without a shared, written, enforced standard.

Three specific failures happen at scale that never show up in a single service tutorial. Taxonomy drift: every team's L1 exercise produces a locally sound but globally incompatible taxonomy, Team A's "recoverable" is Team B's "fatal," and when A calls B and gets an error back, A has no principled way to know whether to retry, because B's classification was never shared. The fix is a shared vocabulary for the axes every taxonomy must answer, so translating between two teams' classifications is a lookup, not an investigation. Envelope incompatibility: by L3 each service has an envelope; at the org level, without one envelope (or a small explicitly versioned family), every consumer writes bespoke error parsing code, and a cross service error dashboard discovers error.code, errorCode, code, and err type are all in play for the same concept. Policy without teeth: a written standard that isn't in the review checklist, the linter, or referenced in postmortems is a wiki page nobody reads after week one, the org level job is wiring the standard into the three places engineers actually decide under pressure: the PR about to merge, the alert about to be silenced, the postmortem about to be filed.

This is also where error handling stops being a coding standards conversation and becomes a reliability conversation. Every fail open/fail closed choice (L6), every retry budget and circuit breaker threshold (L8), every DLQ policy (L9) directly spends or protects error budget, the amount of unreliability an SLO permits before it's breached. A standard tied to error budgets and postmortems is load bearing; one that isn't is aesthetic.

The workflow for rolling this out (it's a project, not a memo): audit before authoring, grep every repo for empty or log only catch blocks (candidate swallowed errors); sample 15 20 API error responses across services and diff their shapes (you'll find 4 6 distinct envelope dialects in any org past 10 services); pull the last 6 months of postmortems and tag each by root cause (swallowed error, retry storm, wrong fail open decision, boundary translation gap, other), this tells you which lessons are costing the business real incidents right now, your leverage for socialization. Draft the ADR, not a style guide, Architecture Decision Record shape (Context, Decision, Consequences), crucially falsifiable: a reviewer can point at a PR and say "this violates decision number 4," where a style guide invites debate. Scope it to exactly L1 L9's surfaces: taxonomy, envelope, propagation ownership, boundary translation, fail open/closed defaults, blast radius defaults, retry/idempotency rules, DLQ/poison message handling. Socialize against the audit, not against opinion, anchor every contested decision to your own incident history ("6 of our last 14 postmortems trace to fail open defaults with no review"); standards argued from principle lose to local preference, standards argued from your own incidents win. Encode it in tooling, not just text, a shared error envelope type/schema as an importable package, a lint rule flagging empty catch blocks, a service scaffold shipping with base error classes already wired to the envelope, a CI schema validator checking outbound API error responses against the canonical JSON Schema. Put it in the code review checklist, the same one reviewers already use, not a separate document to remember. Wire it to error budgets and postmortems, add one field to the incident template: "which standard decision was violated, and why", this makes violations feed back into the standard as amendments rather than blame, and makes th truncated

The artifact this level produces is a real ADR, scoped across all nine prior levels: a taxonomy section requiring every error be classified along kind/expectedness/disposition/retryability at the point it's raised, with domain errors using typed classes (never bare strings) and unexpected errors mandated to propagate to a top level handler, never silently downgraded; a single canonical envelope shape (code, message, kind, retryable, http status, trace id, cause chain, metadata) that every service boundary must emit, no per team variant; a propagation ownership rule that a catch block must either handle (translate, log with context, return/raise a new typed error appropriate to this layer) or simply not exist; a boundary translation table per boundary type (internal to internal keeps the full cause chain; internal to external strips it and allow lists codes; external vendor errors must be translated at the client adapter, never leaking vendor shapes past it); a fail open/fail closed table by dependency class (payments/auth/entitlement default closed, requiring written security sign off to override; recommendations/personalization default open, no override needed; feature flags default open to last known good); blast radius defaults (timeout = measured p99 of the dependency plus margin, never guessed; a standard circuit breaker threshold; a standard retry budget that never retries non idempotent calls without a key; one bulkhead per downstream dependency, never shared); and async/distributed rules (every consumer must have a DLQ, messages retry with the standard budget before landing there, poison messages must alert rather than silently accumulate, and sagas spanning more than two services must define compensating actions at design time, reviewed under the ADR).

Pitfalls: standard as shelfware, accepted, announced in Slack, never enforced, forgotten in six months (fix is tooling and checklist, not memory, anything a linter or reviewer can't check in under a minute won't be followed under deadline pressure); big bang migration with no shim (mandating instant adoption breaks every existing consumer simultaneously, ship a translation shim at the gateway layer for a deprecation window and let producers migrate on their own schedule); forcing the internal envelope onto external partners (a canonical internal envelope is not automatically your public API contract, external consumers need their own versioned, backward compatible contract, translated at that specific boundary per L5); no owner and no revision loop (an ADR with no named owner and no review date goes stale the first time the org adds a class of dependency the original document never anticipated); checklist theater (reviewers check the box without reading the diff, especially for tedious to verify items, automate those first); postmortems that don't cite the standard (if the incident template has no field asking which decision was violated, the feedback loop from incidents back into the standard never closes, and the same failure mode recurs in a different service six months later); one size fits all blast radius numbers copied to every dependency regardless of its actual latency profile (causes false positive trips on slow but fine dependencies, or lets a genuinely broken one keep taking traffic far too long); and treating this as a code style problem instead of a reliability problem (if rollout is owned by a styling team with no connection to SRE, error budget, and incident review processes, the standard stays cosmetic, it has to be co owned with whoever owns SLOs and postmortems).

Prove it: Author (or substantially adapt) a real ADR style error handling standard for your org or team, grounded in an actual audit of your own repos and postmortems, not invented from a whiteboard. It must cover all nine prior levels' surfaces, include a copy pasteable code review checklist, and name the mechanism by which postmortem findings feed back into future revisions of the document.

Glossary.

Fault, an underlying defect or adverse condition that could cause incorrect behavior; doesn't have to manifest visibly.
Error, the deviation in program state caused by a fault; the generic umbrella term.
Exception, a specific language mechanism (throw/catch) for signaling and propagating an error via non local control flow; not all errors are exceptions.
Failure, the observable end result, from an external party's perspective, that the system did not do what it was supposed to.
Expected error / domain error, a failure the business logic explicitly anticipates as a normal outcome of the domain; not a bug.
Unexpected error / fault, a failure nothing anticipated; a bug or an environment condition the system wasn't designed for.
Recoverable error, a failure the system can respond to by continuing, retrying, or falling back, without halting the operation entirely.
Fatal / unrecoverable error, a failure so severe or ambiguous that halting (the current operation, or the process) is the only safe response.
Error envelope, a stable, structured shape (code, message, cause chain, metadata) for representing an error so callers branch on it programmatically.
Error code vs. error message, the code is stable and machine branchable; the message is human readable and free to reword. Conflating them breaks the moment wording changes.
Cause chaining (wrapped/nested errors), wrapping a lower level error inside a higher level one while preserving the original as a "cause," so the full chain survives crossing layers.
Propagation, letting an error continue up the call stack unhandled at the current frame because that frame has no useful action to take.
Swallowed error (catch and ignore), an error caught and silently discarded, with no logging, metric, or rethrow.
Catch log rethrow anti pattern, catching an error at every layer just to log and immediately rethrow, producing duplicate log noise with no handling value.
Error laundering, catching an error and re throwing a new, unrelated error type without preserving the original cause.
Boundary translation, the explicit mapping of internal error types to external contracts at a module, API, or process boundary.
Fail closed, choosing, under uncertainty, to deny/reject by default; the safer posture on security adjacent paths.
Fail open, choosing, under uncertainty, to allow the operation to proceed by default; sometimes correct for availability critical, non security paths.
Blast radius, the scope of damage a single failure can cause; the thing timeouts, bulkheads, and circuit breakers exist to limit.
Bulkhead pattern, isolating resources (thread/connection pools, capacity) per dependency or tenant so one overwhelmed component can't exhaust shared resources.
Circuit breaker, a guard that stops sending requests to a repeatedly failing dependency, giving it time to recover.
Timeout budget, an explicit maximum time allotted to an operation, allocated across the layers involved.
Retry with backoff, reattempting a failed operation after an increasing delay (often with jitter) to recover from transient failures without hammering the dependency.
Idempotency, the property that performing an operation multiple times has the same effect as performing it once; essential for safe retries.
Dead letter queue (DLQ), a holding queue for messages that repeatedly fail processing, quarantined for inspection instead of blocking the main queue or being dropped.
Poison message, a message that will fail every retry attempt due to malformed data or a deterministic bug.
Saga / compensating transaction, a pattern for multi step distributed workflows where each step has a corresponding "undo" action, used since a true atomic transaction isn't available across services.
Partial failure, the state where some steps of a multi step or distributed operation succeeded and others failed, leaving an intermediate state that must be designed for.
Error budget, the allowed amount of unreliability (from an SLO) a system can spend before it's out of compliance.
Sentinel error, a specific, well known error value used as a comparable signal for a condition, letting callers check for it directly.
Exception vs. return value error handling, exceptions unwind the stack automatically and are easy to ignore by omission; return value/Result types force the caller to explicitly acknowledge the error at the call site.
Postmortem / incident review, a structured after the fact review identifying what failed, why existing error handling didn't catch or contain it, and what taxonomy/envelope/policy change should prevent recurrence.


Part 5. Taxonomy Of Errors.

L01, Naming the Beast: A Taxonomy of Errors.

Intuition.

An ER triage nurse doesn't treat every patient in the order they walked in. The first move isn't treatment, it's classification. How bad is this, and does it need me right now? A sprained ankle and a chest pain case both "hurt," but they don't get the same response, the same room, or the same urgency. Get the triage wrong and you either waste the trauma bay on a sprain or let a heart attack sit in the waiting room.

Error handling has the same first move, and most codebases skip it. A developer sees a, wraps it around something, logs, and moves on, without ever asking what kind of thing did I just catch? That single skipped question is where most bad error handling is born: retries on things that can't be retried, silent swallowing of things that needed to page someone, 500s returned for conditions that were entirely expected and should have been a clean 400.

This lesson gives you the triage step. Every failure you'll ever encounter can be placed on two independent axes:
Expected vs. unexpected, did your system's design already account for this condition, or is it a surprise?
Recoverable vs. fatal, can the current unit of work continue in a way that preserves correctness, or must something stop?

Cross these two axes and you get a 2 no 2 grid with four distinct quadrants, and each quadrant demands a fundamentally different response. Nothing else in this guide, envelope design (L03), the propagate or handle rule (L04), fail closed defaults (L06), circuit breakers (L08), makes sense until you can look at a failure and correctly name which quadrant it lives in. This lesson is the naming exercise. Everything downstream is what you do once you know the name.

What's actually happening.

Four words that get used interchangeably but shouldn't.

Engineers routinely say "error" when they mean "exception," or "exception" when they mean "bug," and the sloppiness isn't harmless, it hides which layer of the system you're actually talking about. Pin down four terms:

The chain runs, and the entire discipline of error handling is the set of techniques for breaking that chain before it reaches "failure." A fault tolerant system is explicitly one that absorbs faults and errors without ever producing an observable failure, that's not a tautology, it's the design goal.

The fault becomes error becomes (possibly) failure chain, error handling is the discipline of breaking it before "Failure."

The chain isn't limited to environmental faults like a full disk. A malicious input is a fault too: an attacker's SQL injection payload (fault) causes the database driver to execute an unintended statement (error), which exposes another customer's data (failure) if nothing caught it in between. This is exactly why error handling discipline and security engineering share so much vocabulary and machinery, a validation boundary that turns an unexpected input into a well formed 400 is doing double duty as both an error handling boundary and an attack surface boundary. See the and corpus guides for the security first framing of the same chain.

Why the exception/error distinction matters in practice: if you've mostly worked in Java, C, Python, or JavaScript, "error" and "exception" have probably fused into one concept in your head. That fusion breaks the instant you touch Go, Rust, or C (errno + return codes), where errors are ordinary values with no automatic propagation, nothing unwinds the stack for you, and forgetting to check err doesn't crash anything, it just silently continues with a zero value. Conversely, some codebases misuse exceptions for ordinary control flow (throwing to break out of nested loops, or to signal "not found" in a lookup), that's a case where the mechanism is an exception but the thing it's carrying isn't really an "error" at all. Keep the vocabulary separate: exception is a delivery mechanism, error is the payload. You classify the payload, not the delivery truck.

The two axes.

Expected vs. unexpected is about knowledge, did the system's design already model this condition as something that can happen?
Expected errors are part of your domain contract. Invalid input, insufficient funds, a duplicate key, a rate limit hit, a resource not found, your team already knows these happen and (should have) designed a path for them. They belong in your API contract or type signature, not in a stack trace.
Unexpected errors are conditions nobody modeled: a null dereference, an out of memory kill, a third party API returning malformed JSON when its docs promised a schema, a network partition mid transaction, a race condition nobody knew existed. These are bugs or infrastructure faults, not domain outcomes.

Recoverable vs. fatal is about consequence, can the current unit of work keep going in a way that still preserves correctness, or must something stop?
Recoverable means the operation can complete via a fallback, a retry, a degraded path, or a clean early return, and downstream state stays consistent either way.
Fatal means continuing would either be impossible or would produce silently wrong results, better to stop loudly than proceed on a lie.

A critical nuance, previewed here and made explicit in L02: recoverable/fatal is not an intrinsic property of the error, it's a decision made at the specific point where the failure is detected, based on what that code has enough context to know. A ConnectionResetError is recoverable if you're one of five retries in a resilient batch job; the exact same exception type is fatal if it happens mid way through a non idempotent funds transfer with no compensating transaction available. Don't classify by error type alone, classify by error type plus where and when it happened.

Also distinguish scope of fatal: fatal to this one request (return a 500, the process lives on and serves the next request fine) versus fatal to the whole process (an invariant is now known to be false, e.g., a corrupted in memory cache, and continuing to serve any request risks silent data corruption, so the process should crash and let the orchestrator restart it clean). Conflating these two is one of the most common and most damaging classification errors; see Pitfalls.

How different languages try to enforce this, and where enforcement breaks down.

Java's checked exceptions were a genuine attempt to make "expected" a compiler verified property: if a method signature declares, the caller is forced to acknowledge it. In practice this attempt mostly failed as a taxonomy tool, because developers routinely wrap checked exceptions in RuntimeException just to get the compiler to stop complaining, which quietly moves a genuinely expected condition into the "unexpected" bucket at the type level, the exact classification error this lesson is trying to prevent, now baked into the type system. Go went the opposite direction: every fallible call returns as an ordinary value, so there's no automatic propagation and no compiler enforcement at all, the discipline of checking on every call is entirely a team culture problem, not a language guarantee (golint/errcheck exist precisely because the language won't stop you from ignoring it). Rust's sits in between: means the compiler warns on an unhandled Result, giving you Go's value semantics with closer to Java's checked exception enforcement. Python and JavaScript exceptions are unchecked by default, nothing in the signature tells you a function can throw, so "is this expected?" is a documentation and convention question, not something any tool can verify for you. The takeaway: no language mechanism reliably tells you which quadrant an error is in. The classification in this lesson is a design activity you do explicitly, not something you can outsource to the type checker, regardless of which language you're in.

The 2 no 2 grid.

Cross the two axes and every failure lands in exactly one of four quadrants:

Notice something important: the expected column is where your domain logic lives, these are outcomes you designed, and they should never generate a stack trace or an on call page. The unexpected column is where your resilience and observability engineering lives, these are surprises, and the only two acceptable responses are "recover it quietly but log it" or "die loudly and page someone." There is no acceptable third response of "catch it, log a vague message, and continue as if nothing happened", that's the swallowed error anti pattern this whole guide (especially L07) is built to eliminate.

The workflow.

Use this sequence every time you're staring at a failure, in code you're writing, in a stack trace, or in a production log:
Find the point of detection. Where in the code, or where in the log line, did the divergence from the happy path first become observable? This is often not where the fault originated (a null value created three functions ago might not blow up until it's dereferenced here).
Ask: did we already write a contract for this condition? Check the function's type signature, the API spec, the domain model. If a case for it exists (even a generic "4xx" bucket) becomes expected. If nothing in the design anticipated it becomes unexpected.
Ask: can the current operation still complete correctly, or must it be abandoned? Be explicit about scope, is this fatal to the single request/operation, or fatal to the whole process? (Re read the scope nuance above; this is the step people rush and get wrong.)
Name the vocabulary layer. At this specific point in the stack, is what you're looking at a fault (root condition), an error (deviated state), an exception (a specific propagation mechanism carrying that error), or a failure (already visible to an external party)? Different log lines about the "same incident" are often different vocabulary layers of one causal chain.
Place it in the quadrant (domain error / shutdown condition / transient fault / bug corruption) and write one sentence justifying why, referencing what you checked in steps 2 and 3.
Look for repeats. As you classify multiple failures, shapes repeat, "missing required field" domain errors, "upstream timeout" transient faults. Repeated shapes are candidates for a shared, typed error taxonomy in code, which is exactly what L03 (error envelope design) formalizes.

Quick reference for what each quadrant typically looks like once you've classified it:

Worked example.

Say you're looking at a checkout service. Three failures, walked through the workflow:

Failure A, thrown from validateCartItem, caught in the route handler, returned as HTTP 400.
Detection point: input validation, before any state changes.
Contract check: yes, validateCartItem is documented to reject non positive quantities. Expected.
Continuation check: the request can complete correctly by rejecting it, that is the correct behavior. Recoverable.
Vocabulary: this is an error delivered via an exception (a throw), never reaches "failure" because it's caught and turned into a well formed 400 before any external party sees a system malfunction.
Quadrant: Domain error.

Failure B, inside calculateTotal, from a production stack trace, no retry, request 500'd.
Detection point: mid computation, item.price is undefined.
Contract check: nothing in the type signature or design docs anticipated an item without a price, this is a bug (either a bad upstream join or a schema drift). Unexpected.
Continuation check: calculateTotal cannot produce a correct total from bad data, silently defaulting price to 0 would be worse than failing (it would undercharge a customer). Fatal to this request.
Vocabulary: fault = missing price field upstream; error = undefined.price access; exception = the thrown TypeError; failure = the 500 the customer saw.
Quadrant: Bug/corruption, scoped to the single request (process itself is fine, other requests are unaffected, but this needs a bug ticket, not a retry).

Failure C, ECONNRESET from the payment gateway HTTP client, retried twice with exponential backoff, third attempt succeeds, logged as a warning.
Detection point: HTTP client layer.
Contract check: nothing in the domain model anticipated this specific reset, but your resilience layer generically anticipates "network calls can fail transiently." Unexpected at the domain level, but architecturally anticipated.
Continuation check: the payment call is idempotent (idempotency key attached, see L09), so retrying is safe and the operation completes correctly on attempt three. Recoverable.
Vocabulary: fault = a dropped TCP connection somewhere between you and the gateway; error = the ECONNRESET; it never became a failure because it was contained before the customer noticed anything but a slightly slower checkout.
Quadrant: Transient fault.

Notice all three needed the same six step process but landed in three different quadrants, and each quadrant implies a completely different downstream design (typed response vs. bug ticket vs. retry with idempotency). That's the entire point of this lesson.

A fourth example, to show the "documented shutdown condition" quadrant, the one people forget exists because it's rare in application code and common in infrastructure/startup code:

Failure D, service fails to boot with, process exits with code 1, deployment marked failed.
Detection point: startup configuration loading, before any traffic is accepted.
Contract check: yes, the service's config schema documents DATABASE URL as required. Expected (the absence of required config is itself a modeled case, even though the specific deployment mistake wasn't).
Continuation check: there is no correct way to serve a single request without a database connection; nothing downstream can compensate. Fatal, but process fatal at boot time, not mid traffic, which is the least damaging time for a process to die.
Vocabulary: fault = a missing environment variable in the deploy config; error = the config loader's validation failing; this never becomes a "failure" a user experiences, because it's caught before the process ever accepts traffic.
Quadrant: Documented shutdown condition. This is the one place where "fatal" is actually the good outcome, a service that started anyway with no database and returned 500s to every request for an hour before someone noticed is strictly worse than a deploy that failed loudly and immediately. Fail fast and fail loud is safer than fail slow and fail quiet (formalized in L06).

Produce the artifact.

Build a taxonomy worksheet: classify 10 real failures pulled from an existing codebase or a production log.

Where to hunt for candidates:
Grep your codebase for catch, except, rescue, or blocks, especially ones with a comment like (that comment is itself a classification claim worth checking).
Search error tracking (Sentry, Rollbar) or log aggregation (CloudWatch, Datadog, OpenTelemetry traces) for the last 2, 4 weeks of distinct error signatures, see the corpus guides on sentry and opentelemetry for where these usually live.
Check any dead letter queue or retry exhausted log if you run message queues.
Look at your API's 4xx vs 5xx split in access logs, 4xx clusters are usually domain errors, 5xx clusters are usually bugs or unhandled transient faults.

If you're struggling to find diverse examples, use this cheat sheet of where each quadrant typically hides in a normal service:

For each of the 10, fill in this table:

Fully worked model rows (reuse the checkout examples above as a template for the level of specificity expected):

Requirements for your 10:
Cover all four quadrants at least once. If your codebase seems to have zero fatal/unexpected examples, that's a genuinely good sign (means nothing's crashed the process lately), construct one hypothetically from a plausible bug and label the row "hypothetical."
Don't cherry pick 10 validation errors because they're easy to find, that defeats the exercise. A worksheet with 8 domain errors and 2 transient faults hasn't actually exercised the taxonomy.
The justification column is graded on whether it references what you checked (a contract, a type signature, an idempotency guarantee), not just a restatement of the label ("it's fatal because it's bad" is not a justification).

Pitfalls.
The exception as vocabulary trap. Treating "exception" as a synonym for "error" works fine until you touch a language where errors are values, not control flow (Go, Rust, Zig, C). Teams that carry this conflation into a Go codebase end up writing everywhere out of habit without ever asking whether that specific error needed different handling, the mechanical uniformity of "always propagate" quietly erases the classification step this lesson is about.
The catch all catch block. treats a validation failure exactly the same as a segfault equivalent. If you didn't bother to model the expected cases as distinct types, everything gets bucketed as "unexpected," which either causes alert fatigue (every validation failure pages someone) or, worse, causes real bugs to get the same shrug treatment as routine domain errors and go unnoticed. Fix: catch by type, not by blanket.
Retrying the unretryable. Mislabeling a fatal error as recoverable and blindly retrying, e.g., retrying a non idempotent write after a timeout where you can't tell if the first attempt actually committed. This is how double charges and duplicate emails happen. Recoverability depends on idempotency guarantees that must already exist before you decide something is safe to retry (full treatment in L09).
Confusing severity with recoverability. A scary looking stack trace with 40 frames isn't automatically fatal, and a quiet isn't automatically safe. Severity (how loud/alarming it looks, whether it should page someone) is a monitoring and alerting concern, see the guide. Recoverability (can execution continue correctly) is a control flow concern decided at the failure site. These are orthogonal; don't let a scary log format drive a classification decision it has no actual bearing on.
Conflating request fatal with process fatal. Two opposite mistakes here, both common: (a) killing the entire process because one request hit a bad state that only affects that request, now you've taken down healthy traffic to punish one bad row; (b) swallowing a genuine invariant violation (corrupted shared cache, connection pool in an inconsistent state) and continuing to serve other requests against poisoned shared state, silently corrupting more data with every request that follows. Always ask "fatal to what, exactly?" as its own explicit sub step (step 3 in the workflow).
Treating the worksheet as a one time exercise. The value isn't the artifact sitting in a folder, it's the classification reflex becoming automatic enough that you do it silently during code review ( guide) and while writing design docs ( guide), catching a mislabeled catch block before it ships instead of after it pages someone at 2am.
Classifying by error type alone, ignoring where it happened. As shown in the "What's actually happening" section, the same ConnectionResetError can be a transient fault in one call site and a fatal condition in another, depending on idempotency and context available at that specific point. Building a static lookup table of "exception class becomes quadrant" and applying it uniformly everywhere is a shortcut that will misclassify real cases; the failure site always gets the final say (L02 covers this in full).
Assuming the compiler or language runtime already did the classification for you. As covered above, checked exceptions, Result types, and linters can hint at expected vs unexpected, but none of them know your domain's recoverability rules. Treat static analysis as a helpful nudge, not a substitute for the human judgment this lesson is teaching.

Terms used.
Fault, an underlying defect or adverse condition that could cause incorrect behavior; doesn't have to manifest visibly.
Error, the deviation in program state caused by a fault; the generic umbrella term.
Exception, a specific language mechanism (throw/catch) for signaling and propagating an error via non local control flow; not all errors are exceptions.
Failure, the observable end result, from an external party's perspective, that the system did not do what it was supposed to.
Expected error, a condition the domain model already accounts for; part of the contract.
Unexpected error, a bug or infrastructure fault not modeled by the design.
Recoverable, the current operation can continue and still produce a correct result.
Fatal, continuing is either impossible or would produce silently wrong results; scope can be request level or process level.
Domain error, the expected+recoverable quadrant; a normal branch of business logic, not a malfunction.
Invariant, a property a system guarantees is always true; its violation is the textbook trigger for a fatal/unexpected classification.
Idempotency, the property that repeating an operation produces the same effect as doing it once; a prerequisite for safely calling something "recoverable" via retry (see L09).
Blast radius, how far a failure's damage spreads before it's contained; introduced here, formalized in L08.
Poison message, a message that repeatedly fails processing and would loop forever without a dead letter mechanism; introduced here, formalized in L09.

Going deeper.

Continue the ladder:
L02 The Decision at the Failure Site, now that you can name a failure's quadrant, learn who at the failure site actually gets to decide recoverable vs fatal, and why that decision can't be deferred to a caller who lacks the context.
L03 Designing the Error Envelope, turn the repeated shapes you noticed in the worksheet into a real typed structure: code, message, cause chain, metadata.
L04 Propagate or Handle: The Rule for Every Catch Block, the catch all catch block pitfall above gets its full fix here.
L05 Boundaries Are Where Errors Change Shape, internal fault vocabulary vs. the external contract you expose.
L06 Choosing the Safe Default: Fail Closed vs Fail Open, what to do with "documented shutdown condition" and "bug/corruption" quadrants under uncertainty.
L07 No Error Dies Silently, the structural fix for the catch all trap.
L08 Containing the Blast Radius, bulkheads and circuit breakers, once you can already tell transient fault from bug.
L09 Partial Failure in a Distributed World, retries, idempotency, sagas, dead letter queues, the "retrying the unretryable" pitfall gets its full treatment.
L10 The Architect: An Error Handling Standard for the Org, codifying this taxonomy as a standard everyone applies the same way.

Related corpus guides:
and, the broader engineering judgment context this taxonomy sits inside., where "expected/domain error" as a first class modeled concept comes from.
and, the tools you'll likely pull your 10 worksheet failures from.
and, how failure (the observable end of the chain) connects to what gets measured and paged.
and, faults deliberately induced by an attacker are still faults; the same taxonomy applies to adversarial conditions.
and, where this classification reflex should show up as a habit, not just a one time worksheet.


Part 6. Decision At Failure Site.

L02, The Decision at the Failure Site.

One line: At the exact line where something goes wrong, decide whether to continue degraded, retry, or halt, stop treating every catch block as the same choice.

Intuition.

Picture a checkout flow. Inventory check fails. Payment gateway times out. The audit log write throws. The confirmation email fails to send. Four errors, four catch blocks, and in most codebases, all four get treated the same way: log it, maybe rethrow, move on. That sameness is the bug.

Those four failures are not the same event wearing different clothes. One of them (payment gateway timeout) could mean the customer gets charged twice if you retry carelessly. One of them (email failure) means literally nothing to the business outcome, the order still happened. One of them (inventory service unreachable) is probably transient and worth one more try. One of them (audit log write failed) means you can still ship the order, but you now owe someone a page because compliance data is missing.

Four errors. Four different right answers. The skill this lesson teaches is not "how do I catch an error", you already know how to write. The skill is: at the instant you're standing at the failure site, with full knowledge of what just broke and what state the system is in, which of a small number of legitimate responses do you pick, and can you defend that choice in one sentence?

Get this wrong in one direction and you retry a non idempotent charge into a double billing incident. Get it wrong in the other direction and you crash a whole request handling process because a single user typed a malformed email address. Both are "the code did something with an error." Only one of them was the right call.

What's actually happening.

Every catch block, every branch, every, these are not just syntax for "handle the error." Each one is a policy decision made once, by whoever wrote that line, and then executed identically every single time that code path runs. The decision gets baked in and forgotten. Nobody re derives it at 3 a.m. during an incident; the code just does what it was told, forever, regardless of whether the original author's judgment was sound.

That decision resolves to one of four outcomes. Not two (which is where most engineers stop):

"Recoverable vs. fatal" is the coarse first cut people reach for, and it's useful, but it collapses too much. An error can be recoverable (the system can keep running) and still deserve halt for this one request, because the request's precondition is now false (bad input, expired auth). An error can be fatal to this attempt and still deserve retry, because the fault was transient (a TCP reset) and the operation is idempotent. The real axis isn't "can we survive", it's "what does the evidence at this exact site tell us about what happens if we keep going."

Two more frames sit underneath every one of these decisions:

Fail fast vs. fail safe. Fail fast says: the moment you detect an invariant violation or an inconsistent state, stop immediately and surface it loudly, because any further work done on top of bad state compounds the damage and makes root causing harder. Fail safe says: keep the system available by degrading gracefully, because for this particular failure, partial service beats no service, and the cost of stopping is higher than the cost of degrading. Neither is "more correct", they're a tradeoff you pick per failure site based on what the failure actually threatens. A null pointer from a bug in your own code, mid transaction, with state already half written? Fail fast, halt before you write more garbage. A recommendation service timing out while rendering a product page? Fail safe, show the page without recommendations.

The cost of misjudging severity is asymmetric, and it's asymmetric in both directions.
Treating a fatal error as recoverable (retrying, continuing, or degrading past something you shouldn't have): you get double charged customers, corrupted downstream state, a poison message that gets redelivered until it takes the queue down with it, or a security check that got "handled" into a silent bypass. This is the scarier failure mode because it doesn't announce itself, the system looks healthy while it quietly corrupts data or money.
Treating a recoverable error as fatal (halting when you didn't need to): you get a service that falls over because one user submitted a malformed date, a process that crash loops on the first flaky DNS lookup, alert fatigue from pages that fire on completely benign, self healing blips, and a team that starts ignoring alerts because most of them are noise. This is the more common failure mode in junior code, over eager throw and process level crashes for things that were never going to threaten correctness.

Both directions have a name in this house style: misjudging severity at the failure site. The rest of this lesson is a repeatable procedure for not doing that.

This is not a hypothetical cost. Knight Capital's 2012 trading incident is the canonical example: a stale flag on one of eight production servers caused a dead code path to activate during a deploy. The system detected abnormal order behavior but the failure site's decision was, in effect, "continue", keep sending orders, rather than "halt." Forty five minutes and $440 million later, the firm was insolvent. Nobody set out to build a system that bankrupts itself in under an hour; the outcome was the accumulated result of failure site decisions that were never explicitly made, just defaulted into. The lesson generalizes past finance: any system where "keep going" is silently the default answer at every error site is one bad assumption away from doing a lot of damage very quickly, because computers execute wrong decisions exactly as fast and exactly as tirelessly as right ones.

Two axes make the decision at each site sharper than "how bad does this feel":

Cross these two axes and most ambiguous cases resolve quickly: reversible + contained is where retry and continue live comfortably; irreversible + uncontained is where you halt without debate, even if the immediate symptom looks minor.

The workflow.

Run this sequence at every error site, not once per codebase, once per site, because the right answer depends on what that specific operation touches.
Classify the error first. Is this an expected domain condition (invalid input, resource not found, insufficient funds, see L01 taxonomy of errors ) or an unexpected fault (null deref, assertion failure, out of memory)? Expected errors are candidates for continue/degrade/retry. Unexpected faults are default halt until proven otherwise, you don't know what else broke.
Ask: is my state still trustworthy after this? If the failure happened mid mutation and you can't tell whether a write landed (partial DB commit, torn file write, ambiguous ack from a downstream service), the answer is usually halt. Continuing to operate on state you can no longer reason about is how one error becomes three.
Ask: is the operation idempotent, and does the failure look transient? Network blip, 503, connection reset, lock contention, these often resolve on their own. If retrying twice produces the same result as retrying once (idempotent), retry with a bounded count and backoff. If the operation is not idempotent (charge a card, send an email, decrement stock) do not blind retry; either make it idempotent first (idempotency key, dedupe token) or fall through to halt/degrade instead.
Ask: can the caller still get a correct outcome if I skip this step entirely? If the step was auxiliary to the actual contract (telemetry ping, non critical cache warm, best effort notification), continue, log it, move on, don't let it affect the primary outcome.
Ask: can I produce a result that's still correct, just less complete, and can I say so honestly? If yes, cached but stale data, a fallback provider, a partial result explicitly marked incomplete, degrade. The key discipline here is that degrade must be labeled, not silent (an unlabeled degrade is just continue wearing a disguise, and it will bite someone downstream who assumed full fidelity).
If none of the above hold and the damage is contained to this one request: halt the unit of work, return an error to the caller, roll back what you can, leave the process running.
If the damage is not contained, you don't know the blast radius, or continuing risks corrupting shared/global state: halt the process. Crash, let a supervisor (systemd, Kubernetes, a process manager) restart you into known good state. This is the "let it crash" philosophy from Erlang/OTP applied deliberately, not as a crutch for lazy error handling.
Write the decision down at the site. A one line comment or a structured log field  turns an implicit, forgettable choice into an explicit, reviewable one. This is the artifact for this lesson, and it should become habitual for every error path you write from here on.

The failure site decision procedure: four legitimate destinations, continue, degrade, retry, halt, never a fifth.

Notice what this procedure is not: it is not "wrap everything in try/catch and log." Logging is orthogonal to the decision (see L07 no error dies silently for the observability half of this). The decision is about what the control flow does next, not whether you wrote a log line.

Produce the artifact.

Take one real function from your own codebase, pick one with at least three distinct error producing calls (a network call, a DB write, and something optional like a notification or cache update is an ideal shape). For every catch, every early return on error, and every place you swallow or translate an error, add an inline decision tag:

Then append a short table underneath summarizing all of them. Below is a worked example, an order submission function with four error paths, each landing on a different decision, so you can see all four justified side by side.

Decision summary table (the artifact's required companion):

If your own function has an error path that doesn't fit cleanly into one of the four decisions, that's a signal you haven't finished classifying it yet, go back to step 1 of the workflow.

Pitfalls.

Every one of these has the same shape: the decision at the failure site was made by default, by habit, or by copy paste, never actually re derived against the specific operation's idempotency, blast radius, and reversibility.
The Optimistic Catch. A single try block wraps five unrelated calls (network, parsing, DB write, cache) and one catch treats all five failures identically. Different failures inside the same block almost always deserve different decisions, split the try blocks along decision boundaries, not along "looks tidy" boundaries.
Retry storms on non idempotent operations. Retrying a charge, an email send, or a non idempotent POST without a dedupe key is how you get double billing and duplicate notifications. Idempotency is a precondition for retry, not an afterthought, see L09 partial failure distributed.
Unbounded or unbacked off retry. A loop with no cap and no delay turns one slow dependency into a self inflicted denial of service against that dependency (and often against yourself, via connection pool exhaustion).
Halting too eagerly on expected domain errors. Crashing the process, or failing an entire batch job, because one record in a thousand had a malformed field is fail fast applied to the wrong scope. The malformed record deserves a halt at the record level, not the process level.
Degrading without labeling it. Returning stale cache data or a partial result and calling it success, with no flag telling the caller the guarantee was reduced, is a silent continue wearing degrade's name. Anyone downstream who assumes full fidelity gets burned later, and it's much harder to trace back to this decision.
Confusing "caught" with "handled." A or a catch that logs and rethrows the exact same error hasn't made a decision at all, it's decoration. If you're not changing the error, adding context, or altering control flow, don't catch it; let it propagate (see L04 propagate or handle ).
Copy pasting a catch block into a new context without re deriving the decision. The continue on email failure pattern is correct for a confirmation email. Pasted verbatim onto a "send the password reset link" call, it silently strands a user who can never recover their account. The decision was never re evaluated for the new blast radius.
Ignoring blast radius when picking continue vs. degrade vs. halt. The decision at the failure site is incomplete without asking who else is affected if you're wrong, see L08 containing blast radius for the structural half of this question (bulkheads, circuit breakers, timeout budgets) that this lesson assumes exists underneath it.
Treating "it hasn't failed in production yet" as evidence the decision is correct. A decision to retry a non idempotent call, or to continue past a partial write, can look fine for months if the transient failure rate is low, right up until a dependency has a bad day and every latent double charge or corrupted record surfaces at once. Absence of symptoms is not the same as a correct decision.

Terms used.
Recoverable error, a failure after which the system (or this unit of work) can continue operating correctly, possibly with a different plan.
Fatal error, a failure after which continuing is more dangerous than stopping, because state, safety, or correctness can no longer be guaranteed.
Fail fast, stop immediately at the first sign of an invariant violation, to prevent bad state from propagating and to make the fault easier to diagnose.
Fail safe (fail open in availability terms, fail closed in security terms), keep operating in a reduced but still correct mode rather than stopping outright, because partial availability beats none.
Blast radius, the scope of what's affected if a decision at this failure site turns out to be wrong (one request? one user? the whole process? a shared resource other tenants depend on?).
Idempotency, a property of an operation where performing it N times has the same effect as performing it once; the precondition that makes retry safe.
Poison message, a message/job that fails every time it's processed (not transiently), and will be redelivered forever unless something halts the retry loop and routes it aside.
Backoff, increasing the delay between retry attempts (often exponential, often with jitter) so retries don't pile up into a thundering herd against an already struggling dependency.
Degrade (mode), proceeding with a reduced, explicitly labeled guarantee rather than the full one, as distinct from silently continuing as if nothing changed.
Halt (unit vs. process), stopping just the current request/job (return an error, roll back, keep serving other traffic) versus stopping the entire process (crash and rely on a supervisor to restart into known good state).

Going deeper.
L01 taxonomy of errors, this lesson assumes you can already tell an expected domain error from an unexpected fault; that classification is step 1 of the workflow above.
L03 error envelope design, once you've decided what to do, the envelope carries why forward to whoever handles it next.
L04 propagate or handle, the sibling question to this one: if the decision is "not my call," who owns the catch block?
L05 boundary translation, the decision often changes shape at a boundary; an internal retry can become an external 503 without exposing the retry.
L06 fail closed vs fail open, the security flavored specialization of fail fast vs. fail safe: when uncertain, which default protects the system?
L07 no error dies silently, the observability discipline that must accompany every decision made here, especially degrade and continue.
L08 containing blast radius, the structural mechanisms (bulkheads, circuit breakers, timeout budgets) that make "halt the unit, not the process" actually safe to choose.
L09 partial failure distributed, retry and idempotency, generalized to sagas, dead letter queues, and poison messages across service boundaries.
L10 architect org standard, how one team's failure site judgment becomes a written, enforced standard everyone else can follow without re deriving it from scratch., fail fast/fail safe is the same tradeoff SRE makes at the system level via error budgets: how much degraded service is acceptable before you stop the bleeding., nearly every postmortem you'll ever read has a line that says "we retried a non idempotent call" or "we didn't halt when we should have", this lesson is the preventative version of that sentence., halting too eagerly on recoverable errors is one of the biggest sources of alert fatigue; the decision made here directly shapes what your on call gets paged for., the broader discipline of designing systems where the cost of a wrong guess at a failure site is bounded and recoverable by construction., retry with idempotency and partial failure get much harder once the call crosses a network boundary you don't control; this lesson's workflow still applies, just with less certainty at each step.


Part 7. Error Envelope Design.

L03, Designing the Error Envelope.

One line: Give every error a stable, structured shape, code, message, cause chain, metadata, so callers can act on it programmatically instead of parsing strings.

Intuition.

Think about what happens at a hospital intake desk versus a doctor scribbling a note on a napkin. The napkin might say "patient seems bad, something with the heart, maybe." It's true, it's even useful to the doctor who wrote it, and it is completely useless to the next three people in the chain, the nurse, the specialist, the insurance biller, because none of them can act on prose. The intake form, by contrast, has fields: chief complaint code, severity, allergies, insurer ID, referring physician. Every downstream party reads the same fields and knows exactly what to do with each one, without ever needing to parse the doctor's handwriting.

An error envelope is the intake form for a failure. The "napkin" version of error handling is. It's true, it's readable by a human staring at a log line, and it's useless to code. A caller who wants to say "if this was a card decline, show the user a retry button; if it was a timeout, retry automatically; if it was anything else, page on call" cannot safely do that by running on a message string. Messages get reworded by whoever's editing that code next Tuesday. Codes don't, or shouldn't.

The envelope is the contract: a small, boring, versioned shape that every error, no matter which layer of the system produced it, gets stuffed into before it crosses a boundary anyone else has to program against. Once you have that shape, "handle the error" stops being an act of string archaeology and becomes a switch statement on a field that was designed to be switched on.

This lesson is about designing that shape deliberately, instead of discovering it by accident three incidents from now.

What's actually happening.

An error, once it leaves the function where it was detected, has two audiences with conflicting needs:
Humans (on call engineer at 3am, a support agent reading a ticket) need a message that explains what happened in this specific instance, free text, can be verbose, can change wording between releases without breaking anything.
Programs (the calling service, a retry middleware, a UI error boundary, an alerting rule) need a stable, small vocabulary of categories they can branch on, a code that does not change wording, ever, without a deprecation process.

Most beginner error handling conflates these two audiences into one field, the message, and then everyone downstream is forced to parse prose to extract structure that was never actually encoded. The envelope's whole job is to split them apart and give each audience its own field.

The four load bearing pieces of every envelope:
Code, a stable, namespaced identifier from a closed (or append only) vocabulary. This is the thing callers branch on. It must never change meaning once shipped, and ideally never change spelling either. Treat it like a public API, because it is one.
Message, human readable, instance specific, free to change wording. This is for logs, support tickets, and stack traces, not for if statements.
Cause chain, the error that caused this error, preserved rather than discarded, so a TIMEOUT at the API boundary doesn't erase the ECONNRESET from the socket three layers down that explains why. Every language now has a first class way to do this (Error.cause in JS/TS, wrapping in Go, source in Rust's, chained exceptions in Java/Python).
Metadata, structured, typed, code specific context: which field failed validation, which order ID, which upstream service, how many retries were attempted. This is what turns "a validation error happened" into "the shipping.zip field failed validation on order ord 9f2 because it didn't match."

Two more fields separate a toy envelope from a production one:
A correlation/trace ID so this error can be joined against the distributed trace and the log line that shares its request. Without this, "reproduce the bug" means grepping logs by timestamp and hoping.
A retryable flag (or equivalent) and, ideally, an HTTP status mapping, because "can I safely retry this" and "what status code do I return at the edge" are two of the most common questions a caller asks of an error, and both should be answerable by inspecting the envelope, not by re deriving them from the code every time.

And the envelope itself needs a version field. Not because you'll rewrite it often, but because the one time you do need to add a required field or split a code into two, you need existing consumers, some of which you don't control, to not silently break.

The workflow.

Designing an envelope for a real service is not "invent a TypeScript interface and move on." It's a small design process:
Inventory the failure modes, not the error sites. Walk the service's boundaries, inbound request validation, database, cache, each downstream HTTP/gRPC call, message queue, auth, and list categories of things that go wrong at each: validation failure, not found, conflict, upstream timeout, upstream 5xx, upstream malformed response, rate limit, auth/forbidden, internal bug. You'll find this list is much shorter than the number of throw sites in the codebase, that's the point. Many call sites map to the same category.
Design the code taxonomy before you design the schema. Codes should be namespaced by domain and stable, e.g. ORDERS.PAYMENT.CARD DECLINED, ORDERS.INVENTORY.OUT OF STOCK, ORDERS.VALIDATION.INVALID FIELD, ORDERS.UPSTREAM.PAYMENT GATEWAY TIMEOUT. Two rules of thumb: codes should be coarse enough that a caller can reasonably write a switch over the ones they care about (don't emit a unique code per validation rule, use one VALIDATION.INVALID FIELD code with a field in metadata), and codes should be fine enough that two errors requiring genuinely different handling never share one (don't lump "card declined" and "gateway timed out" under one generic PAYMENT FAILED, one is retryable, one isn't).
Design the schema fields, per the four plus two list above. Decide what's required vs optional, and decide the wire format (JSON over HTTP, protobuf over gRPC, whatever your transport is).
Implement cause chaining in code, not just in the schema. A schema field named cause is decorative if nothing in the codebase ever populates it. This means: every catch that re throws a different error type must wrap, not replace (see L04 for the propagate vs handle decision this depends on).
Version the envelope explicitly. Put a literal (or schemaVersion) in the shape. Write down, even informally, what counts as a breaking change (renaming/removing a code, renaming/removing a required field, changing a field's type) versus additive (new optional metadata field, new code value).
Wire it into observability, don't bolt it on after. The envelope's code, traceId, and cause chain should flow into structured logs and the error tracking tool (see./sentry/ index.md ) and traces (see./opentelemetry/ index.md ) automatically at the point the envelope is constructed, not re derived later by a human squinting at a log line.
Document the code vocabulary for consumers the same way you'd document any API contract (see./api design/ index.md and./design docs adrs/ index.md ), a table of codes, what they mean, whether they're retryable, and what HTTP status they map to at the edge.

Produce the artifact.

Below is a versioned error envelope for a sample Orders API (checkout/order management service), expressed as a TypeScript type plus its JSON Schema wire contract, with three populated example instances covering a validation failure, a wrapped upstream timeout, and an authorization failure.

TypeScript envelope type.

JSON Schema (wire contract, e.g. for the HTTP error body).

Three populated example instances.

1. Domain validation error (expected, not retryable, 422):

2. Wrapped upstream timeout (expected at this layer, retryable, cause chain preserved down to the socket error, 504):

3. Authorization failure (expected, not retryable, 403, deliberately sparse metadata, no internal details leaked to caller):

Notice what's not in example 3: no user ID, no internal role names, no stack trace. That's boundary translation at work (see L05), the envelope crossing to an external caller is deliberately thinner than what gets logged internally against the same traceId.

Pitfalls.
Using the message field as the de facto code. If any code anywhere does, the envelope has failed at its one job. The fix is always "add or use a code," never "make the message more parseable."
Free text or unnamespaced codes. collides across every service that ever writes that string. Namespace by domain (ORDERS.VALIDATION.INVALID FIELD), not just by shape.
Renaming or repurposing a shipped code. Codes are a public contract the moment one external consumer branches on them. Treat renames like removing a field from a public API, deprecate, dual emit, then remove, with a version bump for anything breaking.
Swallowing the cause chain at a boundary. Catching a low level error and re throwing a clean domain error without attaching the original as cause destroys the only evidence of what actually broke. Six months later an on call engineer sees ORDERS.UPSTREAM.PAYMENT GATEWAY TIMEOUT and has no way to tell if it was DNS, TLS, or the gateway actually being down.
Metadata that's actually PII or secrets. Don't put a full credit card number, password, or unredacted auth token in metadata "because it's useful for debugging", it now flows into every log sink and error tracker with whatever retention and access policy those have, which is rarely the one your compliance team assumes. See./owasp top 10/ index.md and./threat modeling/ index.md.
One giant code, INTERNAL ERROR, for everything unexpected. That's fine as a fallback (see ORDERS.INTERNAL.UNEXPECTED above) but if 80% of your errors carry that code, the taxonomy step (workflow step 1) was skipped, not the schema step.
No retryable field, forcing every caller to hardcode "is this code retryable" logic themselves. That logic then drifts out of sync per consumer. Put the answer in the envelope once.
Confusing the envelope's httpStatus with the transport status everywhere. A message queue consumer or gRPC handler has no HTTP status to set, but still benefits from the same code/cause/metadata shape, don't let "we're not on HTTP" become an excuse to abandon the envelope; just map the code to whatever transport native failure signal applies (see./message queues/ index.md ).
No version field, then a breaking change ships silently. A consumer written against v1 that assumed metadata.field always exists on VALIDATION.INVALID FIELD breaks the day someone "cleans up" the schema without a version bump.
Reinventing the envelope per service with no shared library. In a microservices org, if each service hand rolls its own envelope shape, boundary translation (L05) has to happen at every single hop instead of once. Ship the envelope type as a shared package (see./microservices/ index.md and./backend architecture patterns/ index.md ).

Terms used.
Error envelope, the stable structured shape (code, message, cause, metadata, etc.) that every error is packaged into before crossing a boundary.
Error code, a stable, namespaced, machine branchable identifier for a category of failure; distinct from the human readable message.
Cause chain / wrapped error, the practice of attaching the lower level error that triggered this one (via cause, chained exceptions) instead of discarding it when translating error types.
Metadata, structured, code specific contextual fields (e.g. which field, which order ID) attached to an envelope instance.
Correlation ID / trace ID, an identifier shared across all logs, traces, and errors for a single request, used to reassemble the full story of a failure.
Retryable flag, a boolean (or richer retry policy field) telling a caller whether the same request can be safely retried as is.
Schema versioning, an explicit version field on the envelope shape itself, so breaking changes can be introduced without silently corrupting existing consumers.
Boundary translation, converting an internal error representation into the (often thinner, sanitized) shape exposed to an external caller; covered in depth in L05.
Closed vs append only vocabulary, a code list that either never changes (closed) or only ever grows (append only), as opposed to one that's freely renamed.

Going deeper.

Sibling lessons in this guide:
Where the code vocabulary comes from in the first place./L01 taxonomy of errors.md
What determines whether an error even reaches the point of being wrapped in an envelope, vs handled silently at the failure site./L02 decision at failure site.md
Who is responsible for reading a populated envelope once it exists./L04 propagate or handle.md
How the envelope's shape changes as it crosses a service boundary (this lesson's "not in example 3" note, expanded)./L05 boundary translation.md
How retryable and httpStatus feed the fail closed/fail open decision./L06 fail closed vs fail open.md
Why every envelope must actually reach a log/trace sink, not just exist in code./L07 no error dies silently.md
How envelopes carry the metadata that bulkheads and circuit breakers key off of./L08 containing blast radius.md
How the envelope shape has to survive queues and sagas, not just synchronous calls./L09 partial failure distributed.md
How one org standardizes this envelope shape across every service instead of each team inventing its own./L10 architect org standard.md

Existing corpus guides worth pulling in:
API contract design for how the envelope surfaces at a REST boundary./api design/ index.md and./rest/ index.md
Wiring code, traceId, and cause into traces./opentelemetry/ index.md
Wiring the envelope into error tracking/alerting./sentry/ index.md and./slos and alerting/ index.md
Not leaking sensitive data through metadata./owasp top 10/ index.md and./threat modeling/ index.md
Documenting the code vocabulary as a real contract./design docs adrs/ index.md
Reviewing that new throw/catch sites actually populate the envelope correctly./code review/ index.md
How the envelope shape needs to survive across service and process boundaries./microservices/ index.md and./distributed systems/ index.md
Domain modeling for deciding what counts as a distinct error code in the first place./domain driven design/ index.md
How this data feeds an incident timeline after the fact./incident response/ index.md


Part 8. Propagate Or Handle.

L04, Propagate or Handle: The Rule for Every Catch Block.

Intuition.

Open almost any codebase and you'll find this shape, dozens or hundreds of times:

This code does nothing. It catches an error it cannot act on, prints a line that duplicates what a proper logger or the caller's own handler would already produce, and rethrows the exact same failure. It's ceremony, the programming equivalent of picking up a ringing phone, saying "hold on, let me get that for you," and handing the receiver to the person standing right next to you who was going to answer it anyway.

Multiply that by every layer in a five layer call stack and you get catch log rethrow spam: the same error logged five times under five different messages, a stack trace that's been re wrapped so many times the original cause is buried or gone, and an on call engineer at 3am trying to figure out which of the five log lines is the real error and which four are echoes.

The fix is one question, asked at every catch block you're tempted to write:
Can this exact frame do something the caller can't?

If yes, you have unique context here (you know the retry budget, you know the fallback value, you know how to translate this into a domain meaningful response), then handle it: catch, act, and stop the exception's journey. If no, you're just a pipe between the thing that failed and the thing that knows what to do about it, then propagate: don't catch at all, or if you must touch it (to add context), rethrow a wrapped error that preserves the original cause and let it keep climbing.

This lesson is the discipline that ends catch and ignore (silently swallowing failures, L07's territory) and catch log rethrow (silently diluting them) in one move. It's also where error laundering gets defined and named: the specific failure mode where propagation strips or replaces the original cause, so by the time an error reaches someone who could diagnose it, the evidence is gone.

What's actually happening.

Two verbs, one exception.

Every catch block is a fork in the road with exactly two honest destinations:
Handle, you fully resolve the error at this frame. Execution continues normally past this point. The caller never knows a failure happened (or knows via a domain meaningful return value, not an exception). This is a real decision, backed by real capability: you have a fallback, a retry loop, a default value, or you can translate the failure into a state the rest of the system understands.
Propagate, you do not resolve it here. You either don't catch it at all (best, let it climb the stack untouched), or you catch it briefly to attach context and then rethrow, preserving the ability of someone higher up (or outside the process entirely) to see what actually happened.

There is no honest third option. "Catch, log, rethrow the same object" looks like a third option but it's actually propagation wearing a costume, the error still climbs, but now with a side effect (a log line) that's usually redundant, and a lie: it implies at this call site "we did something about this," when the log statement did nothing the exception mechanism wasn't already going to do at the frame that actually handles it.

The ownership question, not the "how" question.

The critical reframe: the decision to catch is a decision about who owns the response to this failure, not a decision about who happened to be nearest the code that threw. Most catch log rethrow code exists because someone reflexively wrapped a call in try/catch, a habit borrowed from languages/eras where unhandled exceptions crashed the process ungracefully, or from linters that flag "unhandled promise rejection" and get satisfied by any catch block, empty or not.

Ownership lives at whichever frame has the context to make a decision that changes behavior:

Read down that table and notice: "propagate" isn't a lesser choice or a cop out. It's correct for any frame that lacks the two things handling requires, (1) enough context to know what the right recovery behavior is, and (2) the authority to decide that recovery behavior on behalf of the caller. A generic utility function has neither. An HTTP boundary has both. Most frames in between have neither, and should get out of the way.

The catch log rethrow anti pattern, dissected.

Here's why it feels productive and why it's actually harmful:

Three log statements. Three log entries in your aggregator for one failure. An on call engineer searching logs for "order 4471" now gets three hits with three different surrounding context lines, has to manually correlate them by timestamp, and has learned nothing that the single log statement at Layer 1, the actual owner, the place that decides "500, and here's the trace", wouldn't have told them alone.

Worse, it's not free: it's work. Someone wrote that code, a reviewer approved it, and every future reader has to read three near identical blocks and manually verify none of them do anything different (are they actually identical? did someone silently change the log level, or swallow a specific subtype, in layer 2 six months ago and nobody caught it because the tests only assert on layer 1's behavior?). Catch log rethrow isn't neutral ceremony. It's a maintenance tax with zero corresponding benefit, and it actively degrades the signal to noise ratio of your logs, which matters enormously once you're paged at 3am (L07 makes this the load bearing argument for why observability has to be structural rather than habitual, but the seed of the argument is right here: noise crowds out signal).

Error laundering: the cost that's easy to miss.

The more dangerous cousin of catch log rethrow the same object is catching and rethrowing a different, poorer object, losing the original cause in translation. This is error laundering, and it's insidious because the code often looks more careful, not less:

By the time OrderError reaches a log line, you know an order failed. You do not know why. Was it a declined card, a network timeout to Stripe, a malformed token, a currency mismatch? All of that information existed at Layer 3 for a few nanoseconds and was thrown away on purpose, by code that looks disciplined because it's translating between abstraction levels, which is a legitimate thing to do (see L05, boundary translation) but was done here without preserving the cause chain, which is not.

The fix is nearly free in every modern language, wrap, don't replace:

Every mainstream language built after roughly 2015 has a first class mechanism for this. There is essentially never a good reason to from inside a catch block without chaining the original, doing so is a strict, avoidable loss of information, and it costs literally one keyword or one constructor argument to avoid.

The three legitimate reasons to catch.

To make "should I catch here?" concrete, here are the only categories of catch block that survive the "can this frame do something?" test:
You have a real fallback., the frame has a concrete alternative and execution continues meaningfully.
You're translating across a boundary. Domain exception becomes HTTP status code, internal error becomes sanitized user facing message, checked exception becomes unchecked, language specific error becomes wire format error envelope (L03). This is handling, because the frame is making a real decision about what the next layer (which speaks a different contract) should see. Full treatment in L05.
You're adding context before continuing propagation. You genuinely know something the exception doesn't, "this failed while processing batch item number 47 of 200", and you wrap (not replace) the original error with that context, then let the wrapped error keep climbing. This is propagation with value added, not handling, and it's the one case where "catch and rethrow" is legitimate, as long as the original cause survives the wrap.

Everything else, catching to log without adding context, catching because a linter demanded a catch block, catching "just in case," catching and converting to a same shaped exception with a slightly different message, fails the test and should be deleted.

The workflow.

A repeatable procedure for auditing (or writing) any catch block:
Find every catch (or, or except, or rescue) in the code path you're reviewing. Don't skip ones that look trivial, trivial looking catches are exactly where the anti pattern hides.
At each one, ask: does this frame have a fallback, a retry decision, or a translation to perform? If you can point to the concrete alternative behavior ("return cached value," "map to 404," "retry with backoff"), it's a handle. If the honest answer is "no, I just want to know it happened," that's not a reason to catch, that's a reason for propagation plus centralized logging (L07) at the boundary that owns observability.
If it's a handle: write the recovery, and stop there. Don't rethrow after handling, if you rethrow, you didn't actually handle it, you just delayed propagation with extra steps.
If it's a propagate: delete the catch block entirely, if possible. Uncaught exceptions already propagate. A catch block that does nothing but rethrow the identical object is strictly worse than no catch block, it's more code, more indentation, more chances for a future edit to "helpfully" add a swallow.
If it's a propagate but you need to add context (reason 3 above): wrap, don't replace. Use your language's cause chaining mechanism. Verify (by test, not by eye) that the original error type/message is still reachable from the wrapped error, err.cause, e. cause.
Check the boundary you're about to cross. If the next layer out is a process/API/module boundary (not just another internal function call), that's a signal you may be at reason 2, a legitimate translation point, not a pass through. Move to L05's playbook for that specific case.
Verify against the call stack, not the function in isolation. A single catch block can look reasonable on its own and still be redundant once you see it's the third identical catch log rethrow in the chain. This is why the artifact for this lesson is a whole stack diagram, not a single function annotation (that was L02's artifact), the propagate/handle decision only makes sense in the context of who else is on the stack.

Produce the artifact.

A call stack diagram of a real multi layer request path, each layer marked PROPAGATE or HANDLE, with one sentence reasoning per layer.

Pick a real request path from a codebase you have access to, ideally one that's at least four layers deep (HTTP handler becomes service becomes repository/client becomes external call) so the exercise has teeth. For each layer, walking top to bottom (caller to callee) or bottom to top (where the error actually originates, climbing up), bottom up is usually more natural since that's the direction the exception actually travels, mark the verdict and the one line reasoning.

Worked example, a checkout request path:

Reproduce this shape for your own stack: boxes top to bottom or bottom to top for each layer the error actually crosses, one verdict, one sentence of reasoning that names specifically what context or authority that layer has (or lacks). If two layers in your real diagram both say PROPAGATE in a row with no HANDLE in between and no boundary crossed, that's not a finding to write down quietly, that's a catch log rethrow instance you just found in production code. Circle it.

A stronger version of this artifact includes a second pass: for every HANDLE box, note whether it's reason 1 (fallback), reason 2 (boundary translation), or reason 3 (context add and continue). If you can't classify a HANDLE into one of those three, it probably isn't a real handle, go back to step 2 of the workflow.

Pitfalls.
Catch log rethrow spam. The headline anti pattern of this lesson: catching, logging, and rethrowing the same exception at every layer, producing N duplicate log entries for one failure and adding zero recovery behavior. Delete these catch blocks; let the exception propagate to wherever centralized logging (L07) actually lives.
Error laundering. Catching an error and raising a different, unrelated error without chaining the original as the cause. The moment you do this, you've permanently destroyed the ability to answer "why did this actually fail?", no amount of log searching downstream recovers information that was never written down. Always wrap, never replace and drop.
Catching broader than you can handle. (or bare in Python, or with no type check) when you only actually know how to handle one specific failure mode. This silently absorbs every other kind of failure too, including bugs, out of memory errors, and programming mistakes that should have crashed loudly, and treats them all as if they were the one case you understood. Catch the narrowest type that matches your actual recovery logic.
Confusing "I caught it" with "I handled it." A catch block's existence is not evidence of handling. The test is behavioral: did execution continue with a real, intentional alternative path? If the catch block's only content is a log call and a rethrow, nothing was handled, the catch block is theater.
Handling too early, out of habit. The inverse mistake: swallowing an error at a low layer because "well, something should deal with it," when that layer has no actual fallback, it just returns null or a default value with no comment explaining why that's safe, silently hiding a failure from every caller above it. This is functionally identical to catch and ignore (L07's core anti pattern) even though it technically "handled" something. Handling requires a real, deliberate, defensible recovery, not a default value invented under pressure to make a catch block compile.
Losing the stack trace even without losing the message. Some languages/frameworks let you construct a new exception with the old message baked in as a string, this preserves the words but not the type, the original stack trace, or any structured data (error codes, HTTP status, field level metadata) the original object carried. This is laundering even when it doesn't feel like it, because a human glancing at the log might not notice the type changed. Prefer structural chaining (cause) over string concatenation.
Rethrowing inside a finally block, unintentionally swallowing the original. In several languages, throwing (or even just returning) from a finally block silently discards whatever exception was in flight from the try/catch. This is a language level trap, not a design choice, and it's worth grepping for explicitly (finally blocks that also throw or return) during review.
Treating "propagate" as "do nothing, ship it." Propagation is a decision, not an absence of one. It should be legible, a reader should be able to tell, from the code or from this lesson's diagram artifact, that a given frame deliberately declined to handle rather than simply forgot to. In languages with checked exceptions or explicit Result/Either return types, this is enforced by the type system; in languages that don't enforce it, a comment or a linter rule can do the same job.

Terms used.
Propagation, letting an error continue climbing the call stack, unhandled at the current frame, because this frame lacks the context or authority to resolve it.
Handling, resolving an error at the current frame: applying a fallback, retrying, or translating it into a different form, such that execution proceeds with a deliberate, defensible outcome rather than continued failure.
Catch log rethrow (anti pattern), catching an exception, logging it, and rethrowing the identical object, at one or more layers that have no actual recovery behavior to offer, producing duplicate log noise with no corresponding benefit.
Error laundering, catching an error and raising a different error without preserving the original as a chained cause, permanently destroying the diagnostic trail between the true root cause and what a human eventually sees.
Cause chaining, the language level mechanism (cause in JS/TS, in Python, exception constructor arguments in Java, /errors.Unwrap in Go) for wrapping a new error around an original one while keeping the original inspectable.
Ownership (of a catch block), the frame that has both sufficient context (knows what failed and why it matters here) and sufficient authority (can decide what happens next on behalf of the caller) to resolve a given failure. Ownership, not proximity to the throw site, determines where a catch block belongs.
Boundary translation, the specific, legitimate case of handling where a frame converts an internal error into the contract expected by an external caller (HTTP status, wire format envelope). Treated in full in L05; introduced here as one of the three legitimate reasons to catch.
Swallowing, catching an error and not propagating it, not logging it, and not acting on it, the error simply vanishes. The core anti pattern of L07, and the failure mode "handling too early, out of habit" collapses into if the invented fallback isn't defensible.

Going deeper.
Re read L02 (the decision at the failure site) side by side with this lesson: L02 is about the recovery decision (continue / degrade / retry / halt) made at a single point of failure; L04 is about the ownership decision (which frame in the stack gets to make that L02 decision, and what every other frame should do instead, get out of the way). They're complementary lenses on the same failure, not competing ones.
L03's error envelope is what makes propagation cheap and safe in practice, a well designed envelope with a stable cause chain is precisely what survives being rethrown five layers without losing information; a bare string error is what makes laundering almost inevitable, because there's nothing structured to preserve.
Once you're comfortable with propagate vs handle for synchronous, single process call stacks, L05 extends the "handle" side specifically for the case where the boundary is also a contract boundary (a public API, a different team's service), the translation gets stricter, because now you're also deciding what's safe to expose.
For the asynchronous/distributed version of this same question, propagation across a queue, a saga step, or a dead letter path, where there is no call stack to climb, see L09; the ownership question survives the transport change, but "propagate" often means "route to a dead letter queue for a human or a compensating job," not "rethrow."
Cross cutting: is a natural place to make "flag catch log rethrow and error laundering" an explicit review checklist item, this lesson's workflow (step by step audit procedure) is written to be directly reusable as a PR review pass. and cover the tooling side of what a correctly propagated and eventually handled error should produce once it reaches the frame that logs it, structured spans and grouped error events instead of five scattered log lines.


Part 9. Boundary Translation.

L05, Boundaries Are Where Errors Change Shape.

Intuition.

Think about what happens at a border crossing. Inside the country, people speak the local language, use local currency, follow local customs, none of that is anyone outside's business. At the crossing itself, there's a checkpoint: passports get translated into a standard format, currency gets exchanged at a published rate, and nobody on the other side ever sees your internal ID card, just a stamped, standardized document. The checkpoint is deliberate infrastructure. It doesn't happen by accident, and if it's missing or sloppy, things leak that shouldn't, counterfeit currency gets through, or your home address ends up on a form it never should have touched.

Software has the same checkpoints, and most teams build them badly or not at all. Every module boundary, every service to service call, every API endpoint, every queue consumer is a border crossing. On the inside, your code throws rich, specific, implementation tied errors: InsufficientFundsError, StaleAggregateVersionError, a raw from the database driver, a TypeError from a null pointer three layers deep. None of that is the outside world's business, and none of it is safe or stable enough to hand to a client, a downstream service, or a queue consumer.

L01 taught you to name what kind of thing failed. L02 taught you who decides what to do about it. L03 taught you how to shape an error once you own it. L04 taught you who catches it and who lets it fly. This lesson is about the one place all of that internal discipline has to get re translated into a completely different vocabulary, because the moment an error crosses a boundary, it stops being your team's problem to describe in your terms and becomes a contract with someone who doesn't know or care about your internals.

If you skip this translation, you get one of two failure modes, both bad: you leak internals (stack traces, SQL fragments, class names, file paths) to people who shouldn't see them, or you flatten everything into a meaningless generic failure that erases information the caller genuinely needed. The discipline in this lesson is what keeps both from happening.

What's actually happening.

A boundary is any seam where the vocabulary changes. That includes:
Process/network boundaries, HTTP API, gRPC service, message queue, webhook.
Module/package boundaries inside one process, a domain layer handing control to an infrastructure adapter, or a library your team publishes for other teams to consume.
Third party boundaries, anything a database driver, an SDK, or an external HTTP client throws at you.
Presentation boundaries, a CLI, a UI, a scheduled job's exit code.

At every one of these, errors cross in two directions, and both need a deliberate translation layer:
Inbound translation (external becomes internal): untrusted input, a foreign exception type, a driver specific error code, gets converted into your domain's vocabulary before your business logic ever touches it. This is the anti corruption layer from Domain Driven Design: a Postgres becomes a DuplicateEmailError; a third party payment SDK's CardDeclinedException becomes your own PaymentDeclinedError. Your domain code should never know what database driver or vendor SDK you're using.
Outbound translation (internal becomes external): your domain's rich, specific exceptions get converted into the boundary's contract, an HTTP status + error body, a gRPC status code, a queue ack/nack decision, a CLI exit code. This is the direction most teams under invest in, and it's the focus of this lesson's artifact.

Every boundary translates in both directions, foreign errors coming in, domain errors going out.

Why the shape actually has to change, not just get relabeled:

That last row is the part people miss: an untranslated internal error leaking across a boundary isn't just ugly, it's a security bug (stack traces reveal file paths, framework versions, sometimes query fragments with table/column names an attacker can use) and an API stability bug (a client that pattern matched on your old exception's string breaks the next time you refactor, because you never gave them a contract, you gave them your internals by accident).

The fix is structural, not habitual: translation happens in one place per boundary, as a dedicated layer, driven by an explicit map, not scattered blocks with ad hoc string sniffing at each call site. A boundary translator is a function (or middleware, or interceptor) with one job: take whatever the inside threw, and return whatever the outside contract requires. It has three jobs at minimum:
Look up the specific translation for known domain error types.
Redact/strip anything unsafe (stack traces, internal identifiers, cause chains) from what crosses.
Provide a fail closed default for anything not in the map, an unmapped exception must never fall through to something more specific than "internal error," because an unmapped 500 is safe and an unmapped 200 (or worse, a leaked internal string) is not.

This is also why boundary translation has to be tested as a contract, not just eyeballed: the map is code, the map can silently drift when someone renames or removes a domain exception class, and a silently broken map turns a into a with zero visible diff in a code review that only touches the domain layer.

The workflow.
Inventory every boundary in the system. Draw it if you have to, HTTP API surface, gRPC surface, every queue consumer, every repository/DB adapter, every third party SDK call site, any package you publish for other teams. If a system diagram doesn't already mark these, that's itself a gap (see and ).
For each boundary, decide the contract shape it needs, because it is not the same shape everywhere:
HTTP becomes status code + structured error body (RFC 7807 is a good default).
gRPC becomes a google.rpc.Status code (INVALID ARGUMENT, NOT FOUND, FAILED PRECONDITION, INTERNAL.), not an HTTP status shoehorned in.
Queue consumer becomes not a status code at all, but a retry decision: ack (done), nack and retry (transient), or dead letter (poison, see and L09).
CLI becomes an exit code + stderr message, no stack trace unless.
Internal library boundary becomes your own typed error hierarchy, documented and versioned like any other API (see ).
Build the translation map as a single, explicit table, not inline conditionals. One file, one function, one source of truth per boundary. Example shape.
Implement translation as infrastructure, not business logic, an Express/Fastify error handling middleware, a gRPC interceptor, a queue consumer's outer wrapper, a repository adapter's catch block. Domain code throws domain errors and knows nothing about HTTP or gRPC (this is the hexagonal / ports and adapters shape: the domain is the hexagon's core, the boundary adapters are the edges, see ).
Decide, per field, what's preserved vs. redacted vs. logged only. The cause chain (L03) and stack trace go to your logs/tracing system with a correlation ID (see, ), never into the response body. The public message is a separate, deliberately written, user safe string.
Default to fail closed for anything unmapped. An exception type the map doesn't recognize is, by definition, one you haven't reasoned about yet, treat it like a fault (L01), return the boundary's generic failure code, and log it loudly. Never let an unmapped error "pass through" more informative than that.
Write a contract test per boundary that asserts the mapping holds: given domain error X, the boundary returns exactly status/code Y, and the body never contains stack traces, SQL, or internal file paths. Treat changes to the mapping table like changes to a public API, code review it as one.
Watch for boundary chains. In a call graph like, each hop is its own boundary. If B returns a translated, and A's outbound HTTP client re wraps that into a generic Error before A's own boundary translates again, you can lose the original signal and the client of A gets a for what was really a two hops down. Boundary translators need to know how to recognize and re propagate a well formed upstream error contract, not just wrap everything they didn't throw themselves.

Produce the artifact.

The endpoint, a funds withdrawal endpoint, because it has a naturally rich domain error surface: not found, invalid input, business rule violation, and concurrency conflict all show up for free.

Step 1, domain errors that know nothing about HTTP.

Note: no AccountNotFoundError field ever says "404." The domain doesn't know what a 404 is. That knowledge belongs entirely to the boundary.

Step 2, the translation map (the artifact's core).

Step 3, wire it as boundary infrastructure, not inline in the handler.

The route handler itself just calls the domain and lets errors propagate (L04's "propagate by default" rule), it never touches HTTP concerns:

Step 4, the test that proves the mapping holds.

That second test is the one that actually proves the discipline, not just the happy path: an error the map doesn't know about must degrade to the safe default, never to something more specific or more revealing.

Pitfalls.
The leaky boundary. A raw driver exception, SDK error, or unhandled TypeError reaches the client with a full stack trace, SQL fragment, or internal file path still attached. This is the single most common real world instance of OWASP's "improper error handling", see. It happens whenever a framework's default error handler is left in place in production instead of a boundary translator.
String matching on instead of using types. breaks silently the moment someone rewords the message for a log readability tweak. Translate on the error's type (or an explicit discriminant like the kind field above), never on its prose.
Inconsistent mapping across endpoints. The same InsufficientFundsError returns on one endpoint and on another because two different engineers each wrote their own inline translation instead of sharing one map. This is exactly why the map has to be a single reviewed artifact, not implicit per handler convention.
Losing the cause chain in translation. Converting InsufficientFundsError to a and discarding the original error object entirely means when this fires 40 times in prod, there's no correlation ID, no cause chain, nothing for on call to grep for. Log the full internal error server side (with correlation ID) even as you strip it from the response, translation should redact for the client, not for your own logs.
Conflating faults and expected errors at the boundary. Mapping every domain error to "to be safe" throws away the taxonomy work from L01/L02, a client that sent an invalid amount deserves a they can act on, not a that tells them to call support. The boundary is where that upstream decision either gets honored or destroyed.
Re wrapping across boundary chains and losing the original signal. Service A calls Service B; B's HTTP boundary correctly translates a domain error to a. If A's HTTP client wraps every non 2xx into a generic UpstreamError before A's own boundary translates again, A's client gets a for what was genuinely a two hops away. Boundary translators in a call chain need to recognize and re propagate an already well formed contract, not blindly re wrap it (see ).
No contract test on the map, so it silently drifts. Someone renames AccountNotFoundError to AccountMissingError during a refactor. The translation map still has the old class reference. The endpoint keeps compiling, TypeScript won't catch a Map key that's stale at runtime, but the mapped case now falls through to the default, and nobody notices until a client reports the wrong status code weeks later. The test in this lesson's artifact exists specifically to catch this.
Treating boundary translation as an HTTP only concern. A queue consumer that catches a PoisonMessageError and tries to map it to an HTTP status code is applying the wrong contract to the wrong boundary, a queue boundary needs a retry/ack/dead letter decision, not a status code (this is developed further in L09). An internally published library handing raw exception types to other teams, instead of a documented, stable error contract, is making the same mistake at a module boundary instead of a network one.
Forgetting the inbound direction. Teams remember to translate domain errors out to HTTP but forget to translate driver/SDK errors in, so a raw ends up thrown straight out of a repository method and handled (or mishandled) by business logic that has no business knowing what Postgres error codes mean. The anti corruption layer runs both ways.

Terms used.
Boundary, any seam in the system where the error vocabulary changes: a network hop, a module/package edge, a third party integration, a presentation layer.
Boundary translation, the deliberate conversion of an error from one side of a boundary's vocabulary to the other; implemented once, centrally, per boundary.
Anti corruption layer (DDD term), the inbound direction translation that converts a foreign system's errors/types into your domain's own vocabulary, so foreign implementation details never leak into your business logic.
Error contract, the stable, versioned, documented shape an error takes once it crosses a boundary (status code + body schema, gRPC status, retry decision), treated like an API, not like an implementation detail.
Transport error, the boundary specific representation of a failure (HTTP status/body, gRPC Status, queue nack) as opposed to the internal domain exception that caused it.
Ports and adapters / hexagonal architecture, an architectural shape where domain logic (the "hexagon") is isolated from the outside world by adapters at its edges; boundary translators live in the adapters, never in the domain core.
RFC 7807 Problem Details, a standard JSON shape (type, title, status, detail) for HTTP API error bodies; used here as the outbound contract format.
Fail closed default mapping, the rule that any error not explicitly recognized by the translation map degrades to the boundary's safest, least informative failure response, never to something more specific.
Cause chain, the linked trail from an external error back to its original internal trigger (see L03); preserved in logs/tracing even when stripped from the client facing response.
Contract test, a test that pins the boundary's behavior (which domain error maps to which external code, and that nothing unsafe leaks) so refactors can't silently break the mapping.

Going deeper.
Sibling lessons: L01 Naming the Beast: A Taxonomy of Errors L02 The Decision at the Failure Site L03 Designing the Error Envelope L04 Propagate or Handle: The Rule for Every Catch Block L06 Choosing the Safe Default: Fail Closed vs Fail Open L07 No Error Dies Silently L08 Containing the Blast Radius L09 Partial Failure in a Distributed World L10 The Architect: An Error Handling Standard for the Org
API contract design for the outbound shape itself: and.
Domain Driven Design's anti corruption layer, for the inbound direction of translation.
Layered/hexagonal structuring of where translators live.
Why leaky boundaries are a security defect, not just an aesthetic one: and.
Boundary translation across service hops and the re wrapping pitfall: and.
Queue/async boundaries needing retry semantics instead of status codes.
Making the translation map (and changes to it) reviewable as a real contract: and.
Tracing the correlation ID from a translated client error back to the full internal cause chain: and.


Part 10. Fail Closed Vs Fail Open.

L06, Choosing the Safe Default: Fail Closed vs Fail Open.

One line: When the error handler itself doesn't know what happened, the choice of default determines whether you leak or lock, pick deliberately.

Intuition.

Picture two elevators. One loses power and the doors stay shut until someone forces them open, you're stuck, but you can't fall down the shaft. The other loses power and the doors pop open, you can get out, but so can anyone who wasn't supposed to be in the shaft. Neither behavior is "correct" in the abstract. The building code picks one deliberately for each mechanism, because the two failures are not symmetric: a stuck elevator is an inconvenience, an open shaft is a death. Fire doors are the mirror image, they unlock on power loss, because trapping people behind a locked door during a fire is worse than letting an unauthorized person walk through. Same power failure, opposite defaults, because the asymmetry of harm is opposite.

Every error handler in your system that guards a decision, "is this request allowed," "is this input valid," "did this payment clear," "is this feature safe to show", eventually hits a case where the guard itself fails: the auth service times out, the config fetch 500s, the schema validator throws instead of returning false. At that moment you are not choosing between "correct" and "incorrect." You are choosing a default under total uncertainty. Fail closed means the default is "deny, block, reject." Fail open means the default is "allow, pass, proceed." Most fail open bugs are not written on purpose, they're the accidental shape of a that was written to keep the app from crashing, without anyone asking what the catch block implies about trust.

This lesson is about making that implication visible and choosing it on purpose, every time, instead of letting whichever branch was easier to write become the security posture of your system.

What's actually happening.

Fail open and fail closed are not properties of an error, they're properties of a decision site that has an error uncertain path. Three things have to be true for this lesson to apply:
There is a gate: a boolean ish decision that lets something through or stops it (authz, validation, a feature check, a payment capture, a rate limiter).
There is a failure mode where the gate cannot determine the correct answer, the dependency it needs (a token, a DB row, a downstream service, a signature) is unavailable or malformed.
Someone, a developer, a framework default, a library, has to pick what happens in that gap.

That third point is the crux: the gap is filled whether or not anyone decided it on purpose. Uninitialized booleans in most languages default to false, which quietly makes many hand rolled auth checks fail closed by accident (lucky), but a written to "not block the user during an outage" makes the same class of check fail open by accident (usually unlucky). The danger isn't fail open or fail closed in isolation. It's unexamined defaults, because they get exercised precisely during incidents, the moment your system is already stressed, degraded, and least equipped to absorb a bad guess.

There's a useful vocabulary split borrowed from physical security engineering that maps directly onto software:
Fail safe, on failure, prioritize safety of people/data over restriction. A fire door unlocking. A crash handler that lets a request through rather than corrupt a queue.
Fail secure (a.k.a. fail closed), on failure, prioritize restriction over availability. A bank vault door that stays locked on power loss.

These sound like synonyms for fail open/fail closed but they are not always aligned, "safe" depends on what you're protecting. For a fire exit, safe = open. For a vault, safe = closed. This is why "always fail closed" as a blanket rule is itself a bug waiting to happen (see Pitfalls): the right answer is domain specific, and the domain is defined by which failure mode does more damage.

The asymmetry test.

The entire decision reduces to comparing two costs:
Cost of a false allow (fail open was wrong): unauthorized access, data leak, fraudulent transaction, corrupted state, compliance violation.
Cost of a false deny (fail closed was wrong): a legitimate user blocked, a request retried and delayed, a feature hidden, revenue not captured for a few minutes.

When the false allow cost is unbounded or irreversible (data exfiltration, money transferred, an admin action taken), fail closed. When the false deny cost is unbounded or irreversible (a person can't call 911, a life safety system won't arm), fail open. When both costs are bounded and recoverable, you're in a genuine tradeoff and the decision should be made explicitly, written down, and revisited as traffic/threat model changes, not left as an implementation accident.

A default picking table.

These are common gate categories and the default that most production systems land on, with the reasoning made explicit so you can argue with it for your own domain instead of copying it blind:

The table is a starting point, not a policy. The point of doing the asymmetry test per gate is that two rows can look similar on the surface (both are "some external service is unreachable") and land on opposite defaults because what's being protected is different.

Named failure modes worth knowing.
"goto fail" (Apple, 2014). A duplicated line in Apple's SSL/TLS stack caused a signature verification function to jump to its "success" exit even when a check had failed, because an unreachable line below the duplicate goto never ran. The practical effect: for a specific class of malformed certificate chains, verification silently passed, fail open by accident, in code whose entire job was to fail closed. The lesson isn't "don't use goto" (though that didn't help); it's that a validation function's only acceptable default is deny, and that default needs to be structurally impossible to bypass by a control flow mistake, not just correct in the intended path. This is why security critical validators are often written with an explicit at the top, mutated only on explicit success, rather than accumulating "looks fine so far" and returning it at the end.
Misconfigured WAF/proxy "fail open" mode. Several major web application firewall and reverse proxy products ship a configuration flag, often named literally fail open, that lets traffic through unfiltered if the security engine can't evaluate a rule in time (engine crash, rule compile error, timeout). It exists for a legitimate reason, a WAF that takes down all traffic every time its rule engine hiccups is its own outage, but teams that flip it on without reading the tradeoff have, more than once, discovered mid incident that "the WAF was up" did not mean "the WAF was filtering."
DNS resolution failure treated as "no restriction." Some egress filtering setups only block traffic to hostnames matched against a blocklist; if DNS resolution fails or returns an unexpected answer, the filter has nothing to match against and defaults to permitting the connection. This turns a DNS outage or a crafted DNS response into a way to route around an otherwise solid network policy, a fail open bug one layer removed from the code that "looks like" the security control.

These aren't exotic, they're the same shape as the sample app bug above, at different layers of the stack. The pattern to notice: the bug is rarely "we chose fail open on purpose and regretted it." It's "the default fell out of how the code happened to be structured, and nobody looked."

The workflow.
Inventory the gates. Grep your codebase for the decision points that return a boolean shaped answer used to allow or block something: isAuthorized, canAccess, checkPermission, feature flag lookups, rate limit checks, circuit breakers, signature verification. These are candidates.
For each gate, find the uncertain path. Read the function to the bottom. Where does it call something that can fail independently of the answer being "yes" or "no", a network call, a cache lookup, a JWT parse, a DB query? What happens in the catch, the except, the timeout branch, the null/undefined case?
Classify the domain using the asymmetry test. Is a false allow catastrophic (authz, payment capture, admin actions, PII access) or a false deny catastrophic (emergency overrides, safety interlocks, health critical alerts)? Most business app gates land on "false allow is worse", default fail closed. A minority (mostly safety/availability systems) land the other way.
Make the default explicit in code, not implicit in control flow. Don't let "falls through the catch block" be the mechanism. Write the default as a named, visible line: or, with a comment stating why.
Instrument the default path. A triggered fail closed default should page or alert, it means your system is degraded and users are being blocked; someone needs to know now, not discover it in next week's metrics review. A triggered fail open default should be logged at minimum, ideally counted and alerted on a threshold, because it means your system briefly had no security guarantee at all.
Test the failure path on purpose. Kill the dependency in staging (or with a fault injection flag) and confirm the gate actually does what you decided, not what you assumed. This is the only way to catch the case where the "obvious" catch block silently does the opposite of the documented policy.
Write the decision down (see artifact below) so the next engineer who touches this code doesn't "fix" a deliberate fail closed default back into a convenient fail open one during an unrelated refactor.

Produce the artifact.

The artifact for this lesson is a short decision memo plus a code diff that converts a fail open gate into a fail closed one in a sample app, with the tradeoff written down next to the change.

Sample app: the bug.

A small internal admin API has middleware that checks a feature scoped permission by calling out to a permissions service. The permissions service is occasionally slow or briefly unavailable during deploys. The original author, trying to avoid taking down the whole admin panel during a blip, wrote this:

This reads as reasonable engineering ("don't let a dependency blip lock everyone out") but it silently converts every transient network hiccup into an authorization bypass for every scope, including and. An attacker who can induce latency or errors in the permissions service (a slowloris against it, a dependency they can also reach, or just waiting for its next deploy window) gets unauthenticated equivalent access to admin routes for the duration of the outage. This is a textbook fail open authorization bug, and it is invisible in the happy path test suite because the catch branch is never exercised by normal tests.

The diff (fail closed fix).

Two details matter beyond the flipped branch: the response is (service unavailable), not (forbidden), the caller should know this was an infrastructure failure, not a real denial, so their retry logic and error messaging can be honest instead of telling a legitimate admin "you don't have permission." And the metrics.increment on the fail closed path is not optional, see step 5 of the workflow. A fail closed default that fires silently just becomes an availability incident nobody notices until support tickets pile up.

The decision memo.

Notice the memo does three things a diff alone can't: it names the asymmetry explicitly, states what's being sacrificed (availability) rather than pretending the fix is free, and draws the boundary of the decision so nobody generalizes "fail closed" into places where it's wrong (the feature flag counterexample).

Pitfalls.
"Always fail closed" as a blanket policy. This is the most common overcorrection after someone gets burned by a fail open bug. Applied to a feature flag, a personalization lookup, or a non critical cache, it turns every transient blip into a full outage. Fail closed is for gates where a false allow is the worse outcome, not a universal law. Apply the asymmetry test per gate.
The silent catch all default. where defaultValue was chosen to make a type checker happy, not to encode a security decision. Language defaults (false, null, empty array) are not policy, they're accidents. Every catch block on a gate needs its default justified in a comment or it's a bug waiting to be found by an attacker before a teammate.
Fail closed with no alerting. A fail closed default that fires and nobody notices is just a slow motion outage disguised as "working as designed." If the dependency stays down for six hours, you want to know in minutes, not from a support ticket backlog. Pair every fail closed branch with a counter and an alert threshold.
Confusing "caught the exception" with "handled the failure." Wrapping the risky call in try/catch stops the process from crashing, which feels like progress, but crashing was never the risk, the risk was what the catch block decides on behalf of the user. Catching without deciding the default on purpose is L04's "handle vs propagate" question dodged, not answered.
Different gates in the same request path disagreeing. Authn fails open, authz fails closed, rate limiting fails open, inconsistency across the same request pipeline creates a Swiss cheese model where an attacker only needs to find the one gate that leaks. Audit the whole chain, not gate by gate in isolation.
Retrying into a fail open path. A caller that retries an idempotent looking check with an exponential backoff might, on the N th attempt, hit a different code path that defaults open, effectively laundering a denial into an allow through persistence. If retries exist, make sure every attempt hits the same default logic.
Cached "last known good" used as a silent fail open. Caching a permission decision to survive short outages is often the right resiliency move, but if the cache is unbounded in age, a revoked permission from three days ago can be served as valid during an outage that started after the revocation. Cache TTLs on security relevant decisions need to be short enough that "serve stale" doesn't become "serve wrong."
Testing only the happy path. If your test suite never kills the dependency behind a gate, the fail open/fail closed behavior is unverified in practice regardless of what the code appears to say. Chaos/fault injection coverage for gates is not optional polish, it's the only way to know the decision you wrote down is the decision that executes.

Terms used.
Fail closed (fail secure): on failure, default to denying/blocking, restriction wins over availability.
Fail open (fail safe, in the life safety sense): on failure, default to allowing/passing, availability or human safety wins over restriction.
Gate: any decision point that lets something through or stops it based on a check (authz, validation, rate limit, circuit breaker, feature flag).
Asymmetry test: comparing the cost of a false allow against the cost of a false deny to pick the safe default for a given gate.
Default deny: a security posture where access is denied unless explicitly granted, the general purpose ancestor of "fail closed," applied not just to error handling but to the entire authorization model.
Blast radius: how much damage a wrong decision (here, a wrong default) can cause before it's caught, see L08.
Stale serve / cache TTL risk: using a cached "last known good" answer as an implicit fail open path, where the risk scales with how old the cache is allowed to get.

Going deeper.

This lesson sits downstream of L02 (the decision at the failure site) and L04 (propagate or handle), fail open/fail closed is the specific content of the default you choose once you've decided a failure will be handled locally rather than propagated. It feeds directly into L07 (a fail open default that isn't instrumented is a silent failure by another name) and L08 (blast radius containment, a fail closed gate is itself a bulkhead).
Sibling lessons in this guide:
L01, Naming the Beast: A Taxonomy of Errors
L02, The Decision at the Failure Site
L03, Designing the Error Envelope
L04, Propagate or Handle: The Rule for Every Catch Block
L05, Boundaries Are Where Errors Change Shape
L07, No Error Dies Silently
L08, Containing the Blast Radius
L09, Partial Failure in a Distributed World
L10, The Architect: An Error Handling Standard for the Org
Existing corpus guides worth reading alongside this one, broken access control is consistently the top real world finding, and fail open authorization is one of its most common root causes., the asymmetry test in this lesson is a lightweight, per gate version of the same "what's the worst thing that happens" reasoning threat modeling formalizes at the system level., fail safe vs fail secure language originates in safety engineering; the physical world elevator/fire door analogy is not just a metaphor, it's the same discipline., a fail closed default triggering under load is exactly the kind of signal that should be a paging alert, not a log line discovered post incident., fail closed is a deliberate availability sacrifice for a security gain; SRE error budget thinking is the right lens for deciding how much of that sacrifice a given service can afford., the decision memo in this lesson is a miniature ADR; for gates with org wide blast radius, promote it to a full ADR so the decision survives personnel turnover.


Part 11. No Error Dies Silently.

L07, No Error Dies Silently.

Intuition.

Picture a smoke detector with a dead battery. The fire doesn't care whether the detector is armed, it burns exactly the same either way. The only thing the dead battery changes is when you find out: not at the first wisp of smoke, but when the neighbors call 911. Silent errors work the same way. The bug doesn't get less real because nobody logged it, a payment still failed, a webhook still didn't fire, a row still didn't get written. What silence changes is who discovers it and how expensive that discovery is. Best case, an alert fires and an engineer fixes it in ten minutes. Worst case, a customer discovers it three weeks later when their invoice is wrong, and now it's a support ticket, a trust problem, and a forensic reconstruction project instead of a log line.

This lesson is not about how to handle an error correctly (that was L02 and L04), it's about the much narrower, much more mechanical guarantee that sits underneath all of that: every single error, no matter how it's handled, leaves a trace. Handling can be wrong. Retries can be wrong. Fallbacks can be wrong. Those are judgment calls, and reasonable engineers disagree about them. But an error that produces zero signal anywhere, no log, no metric, no trace, no dead letter entry, is never a judgment call. It's a structural hole in the system's nervous system, and the fix isn't "try harder to remember to log things." The fix is to make forgetting impossible.

What's actually happening.

There's a useful split between two failure modes that both look like "the app is broken" but require completely different fixes:
The error was handled wrong, the domain logic swallowed it, retried it a hundred times, or returned a default that masked a real problem. This is a design bug (covered in L02/L04).
The error was never observed at all, it happened, the catch block ran, and then the information about it evaporated. This is an instrumentation gap, and it's what this lesson is about.

The second category is more dangerous because it's invisible by definition, you can't grep your logs for something that was never logged. Teams discover these gaps only in one of three ways: a customer complains, a downstream reconciliation job finds a mismatch, or (worst case) someone reads the code during an unrelated task and notices a bare.

The empty catch block anti pattern. This is the canonical shape of a silently dying error:

Nobody writes this intending it to be permanent. It's written under deadline pressure as a way to make a red test green, or to stop a stack trace from crashing a request handler, with every intention of coming back to it. Nobody comes back to it. Six months later this is the reason a customer's order silently didn't reserve inventory and shipped a phantom item. The catch block isn't the bug, swallowing Exception broadly and emitting nothing is the bug. Two separate mistakes stacked on top of each other: over broad catching (a topic for another lesson) and zero observability (this lesson).

There's a whole family of near miss variants that are just as bad as the literal empty block, because they all share the same defining property, the failure produces no signal a human or a monitoring system will ever act on:

That last row matters as much as an outright missing log line. A log statement that can't be correlated to anything is barely more useful than no log statement, nobody can build an alert on it, nobody can find "all failures for user X," and it just adds noise that trains engineers to stop reading logs. Observability isn't "did we call a logging function," it's "can a human or a machine act on what we captured."

Error observability as a structural guarantee, not a habit. The word "structural" is doing real work here. A habit is something a disciplined engineer does most of the time. A structural guarantee is something the system enforces even when the engineer is tired, new, rushed, or wrong. You get from habit to structure through three mechanisms, in ascending order of strength:
Convention, a style guide says "always log in catch blocks." Weakest. Depends entirely on humans remembering and reviewers catching violations.
Lint/static analysis, a rule that flags empty catch blocks, unused caught exceptions, or unawaited promises at commit time. Stronger, catches the mistake before it ships, but only for shapes the rule anticipates (a catch block that logs but drops the cause chain, or catches too broad a type, will slip through).
Wrapper/framework enforcement, the only way to catch an error is through a helper that forces you to supply a log statement and a metric name as part of the API. Strongest, it doesn't just catch bad code at review time, it makes the bad shape impossible to write in the first place.

The third tier is where mature systems converge, and it's the center of gravity for this lesson's artifact.

Dead letter/quarantine as the fallback surface. Not every error can be "handled" at the point where it's caught, sometimes the right answer is "I don't know what to do with this message, so I'm going to put it somewhere safe and stop trying," rather than lose it or retry it forever. A dead letter queue (DLQ) is the async messaging expression of "no error dies silently": instead of a message vanishing after N failed processing attempts, it gets moved to a quarantine location where it's inert, inspectable, and, critically, counted. A poison message that's dead lettered is not a resolved error, but it is an observed one: someone will see the DLQ depth metric rise, get paged, and go look. Compare that to a consumer that catches the processing exception, acks the message anyway, and moves on, the message is gone, the data is gone, and there is no queue depth, no metric, no anything to page on. Same underlying failure (a message the consumer can't process), radically different observability outcome.

The general principle DLQs teach: every code path needs a designated place errors go when they can't be resolved in line. For a request handler, that's a structured error response plus a log line. For a background job, that's a job failure table or a DLQ. For a batch import, that's a per row quarantine file. For an event consumer, that's a DLQ topic. If you can't answer "where does this failure go if nothing else works," you have a gap, full stop.

The workflow.
Inventory every catch site and every async failure boundary. Grep for catch, except, rescue, recover, and unawaited async calls. This is not optional busywork, you cannot instrument what you haven't found. Include: try/catch blocks, promise /, global unhandled rejection/uncaught exception handlers, message queue consumer error callbacks, cron/scheduled job failure paths, and webhook delivery failure paths.
Classify each site by what currently happens on error. Use the table above as your checklist: swallowed, logged but unsearchable, logged but wrong level, returns a sentinel, retries forever, or actually fine (logged with context + metric + appropriate severity). Anything that isn't "actually fine" goes on the remediation list.
Pick the minimum instrumentation contract every catch site must satisfy, and write it down as a checklist (this becomes the artifact). At minimum: (a) a structured log line with the error, its cause chain, and correlation context; (b) a counter/metric increment, tagged with error type and origin, so volume is visible without reading logs; (c) a decision about whether this error also needs to become a user visible response, a retry, or a dead letter entry.
Build (or find) the wrapper that makes the contract cheap to satisfy correctly. If satisfying the checklist requires four lines of boilerplate at every one of 200 call sites, it will be done inconsistently and will rot. A single helper, or a decorator, or middleware, collapses that to one line and makes the "did you log AND count it" question answerable by grep for the helper's usage instead of by re reading every catch block by hand.
Wire the metric into an alert, and the log into a query you can run in under a minute. A metric nobody looks at is a diary entry, not observability. Minimum bar: an alert fires (or a dashboard panel visibly moves) when the error rate metric crosses a threshold, and there's a saved log query that answers "show me the last 50 occurrences with context" without ad hoc log scraping.
Instrument one real path end to end and verify the signal actually appears, this is the artifact's proof requirement, not a nice to have. Trigger the failure, confirm the log line has correlation context, confirm the metric increments, confirm the dashboard/alert reflects it. If you can't point at a dashboard panel or a log query and say "there it is," you have not closed the loop, you've only added code that you believe does something.
Add the lint rule (or code review checklist item) that prevents regression. Even a simple ESLint + a custom rule for unawaited promises catches a meaningful fraction of new silent failures before merge. This doesn't replace the wrapper from step 4, it's the safety net under it, catching the cases where someone bypasses the wrapper entirely.

Produce the artifact.

Part A, the error observability checklist. This is meant to be pasted into a PR template, a code review checklist, or a team wiki page, short enough to actually get used.

Part B, one real code path instrumented, with proof. Below is a Node/TypeScript example instrumenting an order inventory reservation call (the same shape as the anti pattern shown earlier), using a shared error handling wrapper so the contract in the checklist is enforced by the type system, not by memory.

Verification against a dashboard/log query (the proof step):
Trigger the failure locally by pointing inventoryService at a SKU that doesn't exist, or by stubbing it to throw.
Confirm the log store shows the structured entry:
becomes returns one hit with full stack + cause.
Confirm the metric moved: incremented by 1 in the metrics backend (Prometheus query: ).
Confirm the dead letter entry landed: query the DLQ table/topic for and see the row with the matching orderId.
Confirm the alert rule ( becomes page or Slack) actually fires in a staging/test firing, not just that the YAML parses.

If any one of those four checks doesn't produce a hit, the instrumentation isn't done, it's aspirational code that looks like observability but doesn't deliver it. This is the same trap as the empty catch block, just one layer more sophisticated: code that appears to handle the observability requirement without actually closing the loop to a human.

Pitfalls.
Logging without correlation context. A log line with an error message and a stack trace but no request/trace ID is nearly as useless as no log line, nobody can connect it to the user report, the trace, or the other 40 log lines from the same request. This is the single most common "we thought we had observability but didn't" gap.
Catching too broadly and reporting too narrowly. reports that something went wrong but throws away the distinction between "the database is down" and "the input was malformed", two errors that need completely different responses and completely different alert routing. Catch narrow, or at minimum branch on error type before deciding what to log/alert as.
The metric exists but nobody set a threshold on it. Emitting errors total is necessary but not sufficient, if there's no alert rule and no dashboard anyone checks, you've built a smoke detector and left the battery out of the box.
Retry loops that "handle" the error by trying forever, invisibly. An unbounded retry with no attempt counter and no metric is a silent failure wearing a costume, from the outside the system looks "resilient," but it's actually stuck, consuming resources, and delaying the moment a human finds out by however long the retry loop runs.
DLQ with no consumer. Standing up a dead letter queue satisfies the letter of "don't lose the message" but not the spirit of "no error dies silently" if nobody reads the DLQ, nobody alerts on its depth, and messages just accumulate until someone notices disk usage climbing six months later.
Swallowing at a library boundary and re throwing a generic error that drops the cause. Common in wrapper/adapter code, technically not silent (it does throw), but it destroys the original stack trace and error type, so whoever catches it upstream has strictly less information than the original failure carried. Always attach (or your language's equivalent) when re wrapping.
Treating "we log errors" as done, without an actual demonstrated path from catch block to dashboard. This is the artifact's whole reason for existing, the gap between "the code calls a logger" and "an on call engineer will actually see this within their alert SLA" is where most silent failure incidents actually live. Verify the whole chain, not just the first link.
Sampling that drops error level events. High volume systems sometimes sample logs/traces to control cost, and a default sampling rate applied uniformly can silently sample away rare error events precisely because they're rare. Error/warn level log lines and their associated traces should generally be sampled at or near 100%, independent of whatever sampling policy applies to normal request volume.
Testing the happy path of the error handler, not the failure signal. A unit test that asserts reportError was called with the right arguments is good, but it doesn't prove the metric actually reaches Prometheus or the log actually reaches the aggregator in production config, infra wiring (exporters, log shippers, network policy) fails in ways unit tests can't see. The verification step in this lesson's artifact exists specifically to catch that gap.

Terms used.
Empty catch block anti pattern, a catch/rescue block that either does nothing or does something (a low level log, a silent return) that produces no actionable signal; the canonical shape of a silently dying error.
Error observability, the property that every error, once it occurs, is discoverable through logs, metrics, or traces without requiring someone to already know it happened.
Structured logging, log output emitted as key/value fields (not free text strings) so it's machine searchable and filterable by field (op, correlationId, errorType) rather than by string matching a message.
Correlation ID / trace ID, an identifier attached to a request or job at its origin and threaded through every downstream log line and service call, so all signals from one logical operation can be found together.
Cause chain, the linked sequence of an error and whatever lower level error it was wrapping (error.cause in JS, chained exceptions in Python/Java); preserving it means upstream handlers don't lose the original diagnostic information when an error is re thrown as a different type.
Dead letter queue (DLQ), a quarantine destination for messages/jobs that failed processing after exhausting retries; keeps the failed unit of work inspectable and countable instead of discarding it.
Poison message, a message that will fail processing no matter how many times it's retried (e.g., malformed payload), the specific case a DLQ is designed to catch so it doesn't loop forever.
Fire and forget, an async call invoked without awaiting its result or attaching a rejection handler; a common source of unhandled rejection silent failures.
Unhandled rejection / uncaught exception, the runtime level events fired when a promise rejects with no or an exception escapes all catch blocks; the last line of defense before the process crashes or (worse) silently continues in a bad state.
Sentinel value, a return value (null, empty array) used to signal "nothing here," which becomes dangerous when it's indistinguishable from "an error occurred and I'm hiding it."

Going deeper./sentry/ index.md, error tracking platforms exist specifically to make this lesson's guarantee cheap: automatic capture, grouping, and alerting on uncaught exceptions and reported errors./opentelemetry/ index.md, structured traces and the cause/span event model for propagating error context across service boundaries, which is what makes correlation IDs actually useful in a distributed system./slos and alerting/ index.md, how to turn an error rate metric into an alert threshold that pages the right person without drowning the team in noise./message queues/ index.md, dead letter queue mechanics in depth: retry policies, backoff, and how consumers should be built so poison messages get quarantined instead of looping forever./incident response/ index.md, what happens after the alert fires; this lesson stops at "the signal reaches a human," incident response picks up from there.
Sibling lessons./L04 propagate or handle.md covers who should own the catch block in the first place./L06 fail closed vs fail open.md covers the decision this lesson's example makes when choosing retry then dead letter over silent continuation./L08 containing blast radius.md covers what to do once you can see the errors, how to stop one failure from taking down everything around it./L09 partial failure distributed.md goes deeper on sagas and poison message handling in distributed workflows./L10 architect org standard.md is where this checklist becomes an enforced org wide standard instead of one team's good habit.


Part 12. Containing Blast Radius.

L08, Containing the Blast Radius.

Intuition.

A payment service calls a fraud scoring API before approving a checkout. The fraud API has a bad afternoon, its p99 latency goes from 80ms to 45 seconds. Nobody touched the payment service's code. Nobody touched its database. Its own logic is correct. And yet: every checkout thread is now parked waiting on a socket read, the thread pool fills up, health checks start timing out because there's no thread free to answer them, the load balancer marks the instance unhealthy, and traffic piles onto the remaining instances, which fill up too. Twenty minutes later the entire payment service is down, not because payments are broken, but because fraud scoring is slow.

This is the pattern behind almost every "one small dependency took down the whole platform" postmortem. The failure didn't spread because the dependency was important. It spread because nothing stopped it from spreading. A slow or broken call anywhere in a system is contagious by default, threads block, queues back up, retries pile on top of retries, and the outage climbs the call graph one blocked resource at a time.

Containing the blast radius means treating "this one dependency is having a bad day" as a certainty, not a possibility, and building structure so that when it happens, the damage stays local. A fraud scoring outage should mean "we skip the fraud check and flag the order for manual review", not "checkout is down." The four tools that do this are timeouts (stop waiting), circuit breakers (stop trying), bulkheads (stop sharing), and backoff (stop hammering). None of them are exotic. All of them are usually missing.

What's actually happening.

Every previous lesson in this guide has been about a single error at a single failure site: what it is, who owns it, how it's shaped, whether to fail closed or open, whether it's logged. This lesson is about what happens when failures at that site become frequent or sustained, when the question stops being "how do I handle this one error" and becomes "how do I stop this class of errors from cascading through everything downstream of it."

Three underlying mechanics explain almost every cascading failure:

1. Unbounded waiting turns a slow dependency into a stopped system. If a call has no timeout, a hung dependency doesn't just fail, it holds a thread, a connection, a goroutine, or an event loop tick forever. Do that enough times and you run out of the resource, and now unrelated requests that don't even touch the slow dependency fail too, because there's no capacity left to serve them. This is why timeouts are not a nicety for slow endpoints, they're a resource management primitive. Every blocking call needs an upper bound on how long it can hold a shared resource.

2. Retrying a dependency that's already struggling makes it struggle more. The instinctive fix for "the call failed" is "try again." Under transient blips this is correct. Under sustained failure it's the opposite of correct: a thousand callers each retrying 3 times turns one dead dependency into four times the load on a dependency that was already dead, which now also can't recover once it comes back up, because it's immediately buried again. This is the thundering herd. Circuit breakers exist specifically to stop this: after enough failures, stop calling entirely for a while, so the dependency gets room to recover and your own system stops wasting resources on calls that are going to fail anyway.

3. Shared resource pools turn one dependency's failure into every dependency's failure. If your fraud check calls and your inventory check calls and your shipping quote calls all draw from the same HTTP connection pool or the same thread pool, then fraud scoring going slow exhausts the pool and inventory checks start failing too, even though inventory has nothing wrong with it. Bulkheads (the term is from ship design, physical partitions so one flooded compartment doesn't sink the whole hull) mean giving each external dependency its own resource pool, so exhaustion is scoped to the thing that's actually broken.

These three mechanics compound. A slow dependency without a timeout holds threads; those threads are shared with other dependencies, so the pool exhausts (bulkhead missing); callers see failures and retry aggressively (backoff missing); the retries add more load to an already struggling dependency and also chew through the now scarcer thread pool faster; nothing ever notices "this dependency is unhealthy, stop calling it" and backs off systemically (circuit breaker missing). Four missing controls, one outage, and it looks, in the postmortem, like the fraud API "took down payments," when actually payments took down payments by having no containment around its call to fraud.

The workflow.

For any external call, a downstream service, a third party API, a database, a queue, walk this sequence and make an explicit decision at each step. Don't skip a step because "it probably won't happen"; that's the assumption that produces the outage.

1. Classify the call's criticality.
Is this dependency on the critical path (checkout can't complete without it) or is it enhancing/optional (recommendations, fraud scoring that has a manual review fallback, analytics)? This single classification drives almost every other decision below. Critical path calls need fast failure and a fallback; optional calls need to be allowed to fail cheaply and get skipped.

2. Set a timeout budget.
Every network call gets an explicit timeout. Don't use library defaults (many HTTP clients default to no timeout, which is the single most common root cause of this failure mode). Derive the number from your own SLA, not from a guess: if the calling endpoint has a 2 second p99 budget and this is one of three sequential dependency calls, this call gets a few hundred milliseconds, not "whatever feels safe." Distinguish connect timeout (can I even reach it) from read/request timeout (did it answer in time), a hung TCP connection and a slow but alive server fail differently and both need bounds.

3. Decide the retry policy, and check idempotency first.
Is the operation safe to retry? A is; a without an idempotency key is not, retrying it risks a double charge. If it's safe: retry a small, bounded number of times (2 3, not "until it works") with exponential backoff and jitter, and only for the error classes where retrying is rational (timeouts, 502/503/504, connection resets), never for 4xx client errors, which will fail identically every time. If it's not idempotent, don't retry blindly; require an idempotency key so retries become safe, or don't retry at all and surface the failure.

4. Add a circuit breaker in front of the call.
Track the failure rate over a rolling window. When it crosses a threshold, trip the breaker: stop calling the dependency for a cool down period and fail fast (or fall back) instead. Give it a half open state that lets a trickle of real traffic through to test recovery before fully closing again. This is the control that stops the thundering herd and gives a struggling dependency room to breathe.

Circuit breaker lifecycle, exactly one state at a time, with a half open probe before fully trusting recovery.

5. Isolate the resource pool (bulkhead).
Give this dependency its own connection pool, thread pool, or concurrency limit, sized to what you can afford to lose entirely. Never let a fraud scoring call and a database write share a pool. If you're on an async runtime, this can be a semaphore/concurrency limiter instead of a literal thread pool, the principle is "bound and separate," not "use threads."

6. Define the fallback / degraded behavior.
When the timeout fires or the breaker is open, what happens instead of the normal path? Cached last known value? A neutral default? A "manual review" queue? Skip the feature and continue? This has to be a concrete, named decision, not "the code will figure it out", because the code, absent a decision, will usually propagate the error to the user or hang. This is where L06's fail closed vs fail open decision reappears: containment defines the mechanism (timeout, breaker, bulkhead), but the safe default is still a domain judgment call made per dependency.

7. Observe the containment, not just the failure.
Emit metrics for timeout rate, retry count, breaker state transitions (closed becomes open becomes half open becomes closed), and bulkhead rejection count. A breaker that's been open for six hours is itself an incident, even if nothing downstream is currently on fire, silently degraded is still degraded (this is L07's "no error dies silently," applied to the containment layer itself, not just the individual error).

Produce the artifact.

The real call: checkout service becomes fraud scoring API, on the critical path but with an acceptable degraded mode (route to manual review instead of blocking the order).

Resilience spec.

Implementation (TypeScript, illustrative, using style backoff and a minimal breaker).

Note what each piece is doing: fetchWithTimeout enforces the timeout budget from the spec table; callWithRetry implements the bounded, jittered retry that only fires on retryable status codes; fraudBreaker short circuits calls once the dependency is clearly unhealthy, and its check happens before the bulkhead is even touched, so a tripped breaker doesn't also waste a concurrency slot; fraudCallBulkhead caps concurrent in flight calls so fraud API saturation can't starve other dependencies sharing the process; and degradeToManualReview is the one, explicit, named fallback that every failure path funnels into, there's no branch where the function just throws and lets checkout crash.

Pitfalls.

Setting timeouts, but leaving them at library defaults everywhere else. One well configured call surrounded by twenty other calls still using "no timeout" (the actual default in several popular HTTP clients) gives you a false sense of safety. Audit every outbound call, not just the one you're currently working on.

Retrying non idempotent operations. Retrying a because "the network blipped" can double charge a customer if the first attempt actually succeeded and only the response was lost. Idempotency keys (a client generated ID the server uses to dedupe) are what make retries safe for writes, without one, don't retry, surface the failure and let the caller decide.

Retry storms from synchronized backoff. If every client backs off for exactly 200ms with no jitter, they all retry at exactly the same moment, and the dependency gets hit with a synchronized wave instead of smoothed out load. Always add jitter.

A circuit breaker with no half open state, or one that never closes. A breaker that just stays open forever after tripping isn't containment, it's a permanent outage for that feature. And a breaker that flips straight from open to fully closed on the first successful probe can get re tripped instantly by a dependency that's still flaky. The half open trial and gradual recovery state is what makes a breaker self healing instead of a manual on/off switch someone has to remember to flip back.

Shared thread/connection pools across unrelated dependencies. This is the single most common way bulkheads get skipped, everyone reaches for "the" HTTP client instance with "the" default connection pool, and now three unrelated integrations can take each other down. If your framework makes per dependency pools annoying to configure, that's a signal worth fixing, not a reason to skip it.

Retrying inside a circuit breaker's open window. If retry logic and breaker logic aren't coordinated, you can end up retrying 3 times per call while the breaker is open, which defeats the point of the breaker (stop calling entirely) and adds latency to every failure. Check breaker state before entering the retry loop, not just around the outermost call.

Fallback behavior that's actually another unhandled failure. "On timeout, return cached data" is only a real fallback if the cache miss path is also handled. Chasing a fallback chain to its end and finding an unhandled null pointer three calls deep is a common way "resilient" code still crashes.

Treating containment as one size fits all. A payment gateway and an analytics ingestion endpoint should not have the same timeout, retry, or fallback policy. The spec table above is per dependency for a reason, copy the process of deciding, not the specific numbers, onto your next dependency.

No alerting on the containment state itself. A breaker stuck open for hours, or a bulkhead rejecting every call, is silently degrading the feature it protects. If nobody's watching breaker state and bulkhead rejected count, you'll discover the fraud API has been down since Tuesday when someone manually notices the manual review queue has ten thousand items in it.

Terms used.
Blast radius, the scope of a system that's affected when one component fails; containment work is explicitly about shrinking this scope.
Timeout budget, the maximum time a call is allowed to hold a resource, derived from the caller's own latency SLA rather than chosen arbitrarily.
Circuit breaker, a stateful guard (closed / open / half open) in front of a dependency that stops calling it once failures cross a threshold, and periodically tests recovery.
Bulkhead, resource isolation (a dedicated thread pool, connection pool, or concurrency limiter) that prevents one dependency's saturation from starving others.
Backoff (exponential), increasing the delay between retry attempts geometrically, so repeated failures don't hammer a struggling dependency at a constant rate.
Jitter, randomizing backoff delays to prevent synchronized retry storms across many concurrent callers.
Idempotency, a property of an operation where performing it multiple times has the same effect as performing it once; a precondition for safe retries on writes.
Thundering herd, the failure mode where many clients simultaneously retry against a struggling or recovering dependency, overwhelming it again.
Half open state, a circuit breaker state that allows a small number of trial calls through after the open cool down, to test whether the dependency has recovered before fully closing.
Fail fast, returning an error or fallback immediately (e.g., breaker open) instead of attempting a call that's very likely to fail or hang.
Degraded mode / graceful degradation, a defined, working fallback behavior a feature takes when a non critical dependency is unavailable, as opposed to failing the whole request.

Going deeper./distributed systems/ index.md, the broader theory of partial failure and network unreliability that makes containment necessary in the first place./microservices/ index.md, service to service call patterns where blast radius containment is most visible and most often skipped./sre reliability engineering/ index.md, SLOs, error budgets, and the operational discipline that decides how much containment a given dependency deserves./slos and alerting/ index.md, alerting on breaker state and bulkhead rejection rates as first class signals, not afterthoughts./incident response/ index.md, what happens when containment fails or wasn't in place; the postmortem process that turns a cascading outage into the next dependency's resilience spec./message queues/ index.md, how containment ideas extend to async/queued work, previewing L09's dead letter queues and poison messages./concurrency/ index.md, the thread pool and resource exhaustion mechanics underneath why unbounded blocking calls cascade./opentelemetry/ index.md, instrumenting timeout, retry, and breaker state metrics so containment is observable, not assumed.
Sibling lessons./L06 fail closed vs fail open.md for the safe default judgment call inside the fallback./L07 no error dies silently.md for why a silently open breaker is itself an unlogged failure./L09 partial failure distributed.md for what containment looks like once the call is async instead of synchronous.


Part 13. Partial Failure Distributed.

L09, Partial Failure in a Distributed World.

One line: Across network calls and queues, "it failed" isn't binary, design for partial failure, poison messages, and compensating actions instead of pretending transactions are atomic.

Intuition.

Every lesson before this one lived inside a single process. A function called another function, an error came back up the stack, you caught it or you didn't. That world has a comforting property: if the call stack unwinds, everything before it can be assumed to still be true. Memory is memory. If step 3 throws, steps 1 and 2 are still valid state sitting right there in RAM, and you can decide what to do about them with full information.

Distributed systems throw that comfort away. The moment a workflow crosses a network call, a queue, or a second service, "it failed" stops being a boolean. A payment call can fail because the card was declined (you know this, cleanly), or because the request never arrived (you don't know this), or because the request arrived, the charge succeeded, and the response got lost on the way back (you very much don't know this, and if you retry, you double charge someone). The single most dangerous sentence in distributed systems is "let's wrap it in a transaction." You can't. There is no database that spans your service, the payment processor, the shipping carrier's API, and a queue broker. The ACID guarantees you lean on inside one process do not exist across process boundaries, and the failure site can't even always tell you whether the far side's state changed.

So the job changes. Instead of asking "did this succeed or fail," you have to ask "what state is the world in right now, across every system involved, and what does it cost to reconcile that state if any one piece didn't finish?" That's what this lesson is about: sagas (multi step workflows with an undo path per step), poison messages (the one malformed request that can wedge an entire queue forever), and idempotency (the property that makes "just retry it" a safe answer instead of a dangerous one). These three ideas are really one idea wearing different hats: assume every step can fail independently of every other step, and design the compensation before you need it, not after an incident forces you to invent one at 2am.

What's actually happening.

The CAP adjacent truth nobody puts on the diagram. A distributed workflow, order placed becomes payment charged becomes inventory reserved becomes shipment created, is a sequence of independent state transitions, each owned by a different system, connected by network calls that can fail in four distinct ways, not one:
The request never left. Client side failure before the wire. Safe to retry, nothing happened on the far side.
The request never arrived. Network partition, DNS failure, timeout before the server received bytes. Safe to retry.
The request arrived and was processed, but the response was lost. The far side did the work. Retrying without idempotency protection means doing the work again.
The request arrived and is still being processed when your timeout fires. You genuinely do not know the outcome yet.

From the caller's point of view, cases 2, 3, and 4 are indistinguishable, they all look like "the call timed out." This is the core fact that the rest of this lesson exists to handle. You cannot fix it by trying harder to detect which case you're in; you fix it by designing every step so that the action of retrying is always safe regardless of which case actually occurred. That's idempotency, and it's not optional decoration, it's the load bearing property that makes retries possible at all.

Sagas: giving up atomicity on purpose. A saga is a sequence of local transactions, each with a matching compensating action that semantically undoes it if a later step fails. It's not a rollback in the database sense, you can't un charge a credit card by reversing a log entry, you have to issue a refund, which is a new, forward moving action, not a reversal. That distinction matters: compensations are business operations, not database operations. "Cancel the shipment" and "release the inventory reservation" and "refund the payment" are all new events, and they might themselves fail, need retrying, or need a human.

Two ways to coordinate a saga:
Orchestration, a central coordinator (an "order saga" service or workflow engine) calls each step in order and explicitly invokes the corresponding compensation if a later step fails. Easy to reason about, easy to see the whole workflow in one place, but the orchestrator is now a thing that itself can crash mid workflow (so it needs to persist its own progress).
Choreography, each service reacts to events from the previous one and emits its own event on completion or failure; there's no central brain. Scales better organizationally (no one team owns the god service) but the failure paths become implicit, you have to read five services' event handlers to reconstruct "what happens if payment fails," instead of reading one saga definition.

Neither is "correct", orchestration is usually right for workflows with a clear owner and a bounded number of steps (order checkout); choreography is usually right for loosely coupled domains where many independent consumers react to the same event (inventory, analytics, notifications all listening to OrderPlaced).

Poison messages: the one message that never dies. In a queue based system, a "poison message" is a message that a consumer can never successfully process, malformed payload, a bug that null refs on this specific shape of data, a reference to an entity that was deleted before the message was picked up. Without a plan, poison messages do one of two bad things: they get retried forever (burning CPU, spamming logs, sometimes taking down the consumer with them via crash loop), or the naive retry then requeue at the front logic head of line blocks, the poison message sits at the front of the queue, every message behind it waits, and your entire pipeline stalls on one bad record from three days ago. The fix is a dead letter queue (DLQ): after N delivery attempts, move the message to a separate queue/topic for inspection, and let the main queue keep flowing. The DLQ is not a graveyard, it needs an owner, an alert, and a runbook, or it's just where failures go to be silently ignored, which is L07's "swallowed error" problem wearing a queue costume.

Idempotency: what makes retry safe. An operation is idempotent if calling it N times has the same effect as calling it once. is idempotent. is not, do it twice and you've credited someone twice. The standard mechanism is an idempotency key: the caller generates a unique key per logical operation (not per HTTP request, per intent, e.g., "this exact checkout attempt"), and the server stores a record of "I've seen this key, here's what I did, here's the result" so that a retry with the same key returns the cached result instead of redoing the work. Stripe, for example, requires an header on payment creation for exactly this reason, you're allowed to retry a network failure without fear of double charging, as long as you reuse the key.

The workflow.

Use this sequence whenever you're designing (or retrofitting) a multi step process that crosses service or network boundaries.
Draw the steps as a chain, not a function call. List each state transition in the workflow and which system owns it. Order becomes Payment becomes Inventory becomes Fulfillment. Each arrow is a network hop, and each hop can independently fail.
For every step, ask: is this operation idempotent as written? If a retry after a timeout would double execute it (double charge, double ship, double decrement), it isn't. Fix it before anything else, add an idempotency key, use a conditional write, or make the operation naturally idempotent (SET, not ).
For every step, define the compensating action. What forward moving business operation semantically undoes this step if a later step fails? Payment charged, inventory failed to reserve becomes refund the payment. Inventory reserved, fulfillment failed to create the shipment becomes release the inventory hold. Write these down even for steps that "almost never fail", almost never is where 3am incidents live.
Decide orchestration vs. choreography for this workflow, and write down who owns the saga state. If orchestration, where does saga progress get persisted so a crashed orchestrator can resume instead of losing track mid flight? If choreography, which event is the source of truth for "this step happened," and can a consumer replay it safely?
Classify every failure at every step as retryable or terminal, and for retryable ones, define the retry policy: backoff schedule, max attempts, and what happens after max attempts is exhausted (this is where DLQ / poison message handling plugs in).
For every queue consumer, define the DLQ path explicitly. After N failed delivery attempts, where does the message go, who is alerted, and what's the runbook for triaging it (replay after fix / discard / manual resolution)?
Produce the failure mode map (the artifact), every partial failure state the workflow can land in, and the compensation or dead letter path for each one. This is the thing that turns "we'll figure it out if it happens" into "here's exactly what happens."

Produce the artifact.

The artifact: a failure mode map for one real multi step distributed workflow. Below is a worked example for. Build the same table for a workflow in your own system, the shape transfers directly.

Step 1, the happy path, annotated with what "done" means at each hop:

Compensating action for failure state F4, payment already succeeded, so undoing it means a refund, not a rollback.

Step 2, the failure mode map. Every row is a state the world can actually be in, not a step in the happy path.

Step 3, call out the two rows that separate a working design from a plausible looking one: F8 and F10. Almost every team designs the happy path compensations (F4, F6). Almost none design what happens when the compensation itself fails, or when the thing coordinating the whole saga dies mid flight. Those two gaps are where real incidents live, "we refunded twice" or "the order sat in payment processing for six days because the orchestrator pod restarted and nothing noticed." A failure mode map that only covers the forward path is half a map.

Step 4, attach the DLQ runbook for F9 as a short addendum: what the on call engineer actually does when they open the dead letter queue (inspect payload becomes classify: bug vs. bad data vs. stale reference becomes fix or discard becomes replay or manually close). Without this, the DLQ becomes exactly the kind of silent graveyard L07 warns about, errors that go somewhere instead of nowhere, but still get ignored.

Pitfalls.
Treating a timeout as a definitive failure. A timeout means "I don't know," not "it didn't happen." Retrying a non idempotent operation after a timeout is how double charges and duplicate shipments happen. Assume the far side might have succeeded until proven otherwise.
Writing compensations as database rollbacks instead of business operations. You can't ROLLBACK a charge that already hit a customer's card. The compensation for "charged the card" is "issue a refund", a new, auditable, forward moving action, not an attempt to pretend the charge never happened.
No idempotency key, "but our retries are rare so it's fine." Retries aren't rare in production, they're the normal response to normal network jitter, load balancer failover, and pod restarts. Idempotency isn't a defense against a rare edge case; it's a defense against Tuesday.
Poison messages retried forever with no DLQ. Without a max attempts then dead letter path, one malformed message either loops forever burning resources or blocks every message behind it in an ordered queue. Every consumer needs a DLQ path from day one, not added after the first incident.
A DLQ with no owner or alert. A dead letter queue nobody watches is a silent failure graveyard, you've moved the swallowed error from the app logs to a queue, which is not the same as fixing it. The DLQ needs: an alert on non empty, an owner, and a documented triage runbook.
Assuming the saga orchestrator itself is infallible. If the orchestrator persists nothing and crashes between steps, the saga is now stuck with no record of what completed. Persist saga progress at every step transition so a restarted orchestrator can resume, not restart from zero (which risks re running non idempotent steps) or abandon (which leaves the workflow half done forever).
Confusing "eventually consistent" with "eventually correct." A choreographed saga where a downstream consumer never receives an event will sit in an inconsistent state forever unless something is watching for it, there's no free lunch where the system self heals just because you used events. You need explicit reconciliation: timeout watchdogs, periodic consistency check jobs, or event replay from a durable log.
Testing only the happy path and the "and then it fails immediately" path. The hard bugs live in F5 style states, step 2 of 3 succeeded, step 3 timed out, and now you're retrying into ambiguity. Chaos test by killing the process or network mid step, not just before the first call.
Ordering compensations wrong. Compensations often have to run in reverse order of the original steps (undo fulfillment reservation before releasing inventory before refunding payment) because later steps may depend on earlier ones still being "held." Get the compensation order backwards and you can release inventory back to the pool while a shipment is still technically pending against it.

Terms used.
Saga, a sequence of local transactions across services, each with a defined compensating action, used in place of a distributed transaction that can't exist.
Compensating action, a forward moving business operation (refund, cancel, release) that semantically undoes an earlier saga step; not a database rollback.
Orchestration, a central coordinator explicitly sequences saga steps and invokes compensations.
Choreography, services react to each other's events with no central coordinator; the workflow emerges from independent event handlers.
Poison message, a queue message that a consumer can never successfully process, regardless of retry count, due to malformed data or a code path it always fails.
Dead letter queue (DLQ), a separate queue/topic that messages are moved to after exceeding max delivery attempts, so they stop blocking the main queue and can be triaged separately.
Idempotency, the property that performing an operation N times has the same effect as performing it once; the precondition for safe retries.
Idempotency key, a unique identifier per logical operation (client generated, tied to intent) that a server uses to detect and short circuit duplicate retries.
Partial failure, a state where some but not all steps of a multi step distributed workflow have completed, as opposed to the single process assumption that failure means "nothing after this point happened."
Head of line blocking, when a stuck message at the front of an ordered queue prevents all messages behind it from being processed.
Reconciliation, a background process that detects and corrects drift between systems that should agree but may have diverged due to lost events or partial failures.

Going deeper./distributed systems/ index.md, the underlying theory (partitions, consensus, consistency models) that makes partial failure inevitable rather than a bug to be engineered away./message queues/ index.md, queue semantics (at least once vs. exactly once delivery, visibility timeouts, ordering guarantees) that underpin the DLQ and poison message mechanics in this lesson./microservices/ index.md, service boundary design; where you draw the lines determines how many network hops a workflow crosses and therefore how many partial failure states it has./sre reliability engineering/ index.md and./incident response/ index.md, what happens when a saga does get stuck in production: detection, on call response, and postmortem practice for the F8/F10 style incidents in this lesson./slos and alerting/ index.md, how to instrument DLQ depth, saga stuck duration, and compensation failure rate as first class SLIs, not just app error rates./L08 containing blast radius.md, bulkheads, circuit breakers, and timeout budgets that decide when a step gives up and hands off to the compensation path described here./L07 no error dies silently.md, the same "no silent graveyard" principle applied to DLQs: a dead letter queue with no owner is a swallowed error wearing a different hat./L10 architect org standard.md, where saga patterns, idempotency key conventions, and DLQ runbooks graduate from one team's discipline into an org wide standard every service is expected to follow.


Part 14. Architect Org Standard.

L10, The Architect: An Error Handling Standard for the Org.

Intuition.

Nine lessons ago you started with a single failure site: one function deciding whether to catch or throw. By L09 you were reasoning about sagas and dead letter queues spanning a dozen services. Somewhere in that climb a quiet problem showed up: every team learned the same lessons independently, and independently arrived at different answers.

Team A wraps domain errors in. Team B throws typed exceptions and lets the framework serialize them. Team C has no typed errors at all, everything is a RuntimeException with a string message, including the ones that are perfectly recoverable. Team D's circuit breaker trips after 3 failures; Team E's trips after 50. When an incident touches four services, the on call engineer spends the first twenty minutes just learning which envelope shape, retry policy, and logging convention each one uses, before they can even start diagnosing.

This is the building code problem. A single contractor can build a structurally sound house by instinct and experience. A city full of contractors, each with their own instincts, produces a skyline where nobody can predict which buildings will survive an earthquake. Building codes exist not because individual engineers are incompetent, but because individual competence does not compose across an organization without a shared, written, enforced standard.

L10 is the lesson where you stop being a careful individual engineer and start being the architect who writes the code the whole city builds to. The deliverable isn't cleverness, it's a document boring enough that a new hire can follow it without you in the room, opinionated enough that it actually changes what people build, and connected enough to review, alerting, and incident process that violating it has a visible cost.

What's actually happening.

Every prior lesson made a local decision: at this failure site, use this taxonomy, choose this envelope, translate at this boundary, contain blast radius this way. Those decisions were correct in isolation. The org level problem is that "correct in isolation, times forty services owned by twelve teams" does not sum to "coherent system." Three specific failures happen at scale that never show up in a single service tutorial:

1. Taxonomy drift. Every team's L01 exercise produces a taxonomy that's locally sound but globally incompatible. Team A's "recoverable" is Team B's "fatal." When Team A's service calls Team B's service and gets back an error, Team A has no principled way to know whether to retry, because Team B's classification was never shared. The fix isn't forcing every team to use identical code, it's a shared vocabulary for the four axes every taxonomy must answer (error vs. fault, expected vs. unexpected, recoverable vs. fatal, retryable vs. not), so that translating between two teams' taxonomies is a lookup, not an investigation.

2. Envelope incompatibility. By L03 each service has an envelope. At the org level, if there isn't one envelope (or a small, explicitly versioned family of them), every consumer of every API has to write bespoke error parsing code, and every dashboard that aggregates errors across services either breaks or lies. The cost of envelope drift is invisible until someone tries to build a cross service error dashboard or a shared alerting rule and discovers that error.code, errorCode, code, and err type are all in play, meaning the same field, in the same company, in four different shapes.

3. Policy without teeth. A written standard that isn't in the review checklist, isn't in the linter, and isn't referenced in postmortems is a wiki page nobody reads after week one. The org level job is not just to write the standard, it's to wire it into the three places engineers actually make decisions under pressure: the PR they're about to merge, the alert they're about to silence, and the postmortem they're about to file.

This is also where error handling stops being a coding standards conversation and becomes a reliability conversation. Every fail open/fail closed choice (L06), every retry budget and circuit breaker threshold (L08), every DLQ policy (L09) is directly spending or protecting error budget. An SRE org running SLOs has already decided how much unreliability the business will tolerate this quarter. The error handling standard is the mechanism by which that budget gets enforced at the code level, it's the contract between "what SLOs promise" and "what the code actually does when something breaks." A standard that isn't tied to error budgets and postmortems is aesthetic. A standard that is becomes load bearing.

The workflow.

Rolling out an org wide error handling standard is itself a project, not a memo. Here's the sequence that actually produces adoption instead of a dead wiki page.

Step 1, Audit before you author.
Do not write the standard from a whiteboard. Instrument reality first:
Grep every repo for catch / except blocks with empty or log only bodies (candidate swallowed errors, L07).
Sample 15 20 API error responses across services and diff their shapes. You will find 4 6 distinct envelope dialects in any org past 10 services.
Pull the last 6 months of postmortems and tag each one: was the root cause (a) an error that was swallowed, (b) a retry storm, (c) a fail open decision that shouldn't have been, (d) a boundary translation gap, (e) something else entirely. This tag distribution tells you which lessons (L06, L07, L08 especially) are costing the business real incidents right now, which is your leverage for step 3.

Step 2, Draft the ADR, not a style guide.
Write it as an Architecture Decision Record (see ), not prose advice. An ADR has a fixed shape, Context, Decision, Consequences, and crucially it is falsifiable: a reviewer can point at a PR and say "this violates decision number 4." A style guide invites debate; an accepted ADR is a decision the org already made. Scope it to exactly the surfaces covered in L01 L09: taxonomy, envelope, propagation ownership, boundary translation, fail open/closed defaults, blast radius defaults, retry/idempotency rules, and DLQ/poison message handling for async paths.

Step 3, Socialize against the audit, not against opinion.
Bring the draft to a review with tech leads from every team that owns a service boundary. Anchor every contested decision to audit evidence from step 1 ("6 of our last 14 postmortems trace to fail open defaults with no review, decision number 6 makes fail closed the default for payment adjacent calls"). Standards that are argued from principle lose to local preference. Standards argued from your own incident history win, because nobody wants to be the team whose postmortem is cited in the next one.

Step 4, Encode it in tooling, not just text.
A standard enforced only by memory decays within two sprints. Turn as much of it as possible into things that fail the build or fail the PR automatically:
A shared error envelope type/schema (a package, not a paragraph) that services import.
A lint rule that flags empty catch blocks and catch and log only then swallow patterns.
A service template / scaffold that ships with the taxonomy's base error classes already wired to the envelope and to structured logging.
A schema validator in CI that checks outbound API error responses against the canonical envelope JSON Schema.

Step 5, Put it in the code review checklist.
Not a separate document to remember, the same checklist reviewers already use for every PR touching error paths (see ). Section below is copy pasteable.

Step 6, Wire it to error budgets and postmortems.
Every SLO has an error budget. Add one field to your incident/postmortem template: "Which Error Handling Standard decision (if any) was violated, and by whom, and why?" This does two things: it makes the standard a living document (violations discovered in postmortems become RFC amendments, not just blame), and it makes the standard matter to the business, because error budget burn is a number leadership already watches.

Step 7, Revisit on a cadence, not never.
Quarterly review: pull the postmortem tags from step 1 again. If a decision keeps getting violated, either the decision is wrong (amend it) or the tooling isn't enforcing it (fix step 4). A standard with no revision loop calcifies and gets quietly ignored by every team that outgrows it.

Produce the artifact.

Below is the ADR itself, the artifact this lesson exists to teach you to write. It's intentionally complete enough to hand to a real team on day one of rollout.

Adapt the tables to your own dependency inventory and measured latencies, the shape of the document is what makes it reusable, not the specific numbers above.

Pitfalls.

Standard as shelfware. The ADR gets accepted, announced in a Slack channel, and then never enforced. Six months later nobody remembers it exists. Fix: step 4 and step 5 above, tooling and checklist, not memory. If a decision can't be checked by a linter or a reviewer in under a minute, it will not be followed under deadline pressure.

Big bang migration with no shim. Mandating "every service adopts the new envelope by next sprint" breaks every existing consumer simultaneously. Ship a translation shim at the gateway/BFF layer that converts legacy envelopes to canonical ones for a deprecation window, and migrate producers on their own schedule.

Forcing the internal envelope onto external partners. A canonical internal envelope is not automatically your public API contract. External consumers (partners, third party integrators) need their own versioned, backward compatible public error contract, translate at that specific boundary (L05) rather than leaking internal code churn into contracts you don't fully control.

No owner, no revision loop. An ADR with no named owner and no review cadence goes stale the first time the org adds a new class of dependency (e.g., first async/event driven service in a previously all synchronous shop) that the original document didn't anticipate. Name an owner (a guild, not a person who'll leave) and put a review date in the header.

Checklist theater. Reviewers check the box without actually reading the diff for it, especially "no bare strings thrown," which is tedious to verify by eye. This is exactly the item to automate first (a lint rule), because it's the one humans skip under time pressure.

Postmortems that don't cite the standard. If your postmortem template doesn't have a field asking "which decision in ADR 014 was violated," the feedback loop from incidents back into the standard never closes, and the same failure mode recurs in a different service six months later.

One size fits all blast radius numbers. Copying the same timeout/retry budget numbers to every dependency regardless of its actual latency profile either causes false positive circuit trips (numbers too tight for a slow but fine dependency) or lets a genuinely broken dependency keep taking traffic far too long (numbers too loose). Defaults should be measured per dependency class, not copy pasted uniformly.

Treating this as a code style problem instead of a reliability problem. If the rollout is owned by a styling/linting team with no connection to SRE, error budget, and incident review processes, the standard stays cosmetic. It has to be co owned with whoever owns SLOs and postmortems, or Section 5/6 of the ADR above are just numbers nobody enforces when it actually matters.

Terms used.
ADR (Architecture Decision Record): A short, dated document capturing a specific decision, its context, and its consequences, accepted once, revised deliberately, not endlessly re litigated. See.
Error budget: The amount of unreliability an SLO permits before it's considered breached; every fail open choice and every retry spends from it. See.
SLO (Service Level Objective): The target reliability number (e.g., 99.9% success) that error budgets are measured against.
Postmortem: The written record of an incident's cause and remediation; the feedback mechanism that should reference this standard by decision number. See.
Blast radius: How far a single failure's impact spreads before something contains it, bounded by timeouts, bulkheads, and circuit breakers (L08).
Canonical envelope: The one shared error response shape every service boundary in the org emits, so consumers parse errors identically everywhere (L03).
Boundary translation: The deliberate re shaping of an error as it crosses from one trust/ownership domain into another, internal to external, vendor to internal, sync to async (L05).
Taxonomy: The shared vocabulary classifying errors by kind, expectedness, disposition, and retryability, so two teams' classifications are mutually intelligible (L01).
Fail open / fail closed: The safe default choice made at a failure site under uncertainty, proceed degraded, or refuse (L06).
DLQ (dead letter queue) / poison message: Where repeatedly failing async messages land instead of being silently dropped or retried forever (L09).
Bulkhead / circuit breaker: Isolation mechanisms, separate resource pools, and a switch that stops calling a failing dependency, that bound blast radius (L08).

Going deeper.

Sibling lessons in this guide:
L01 Naming the Beast: A Taxonomy of Errors
L02 The Decision at the Failure Site
L03 Designing the Error Envelope
L04 Propagate or Handle: The Rule for Every Catch Block
L05 Boundaries Are Where Errors Change Shape
L06 Choosing the Safe Default: Fail Closed vs Fail Open
L07 No Error Dies Silently
L08 Containing the Blast Radius
L09 Partial Failure in a Distributed World

Related corpus guides, how to write and ratify an ADR properly., folding standards into the PR process so they're enforced, not aspirational., the error budget mechanics this standard's fail open/closed decisions spend against., the broader discipline this standard is one artifact within., closing the loop from postmortem back into the standard., the wider safe systems mindset this lesson is a specific application of.
and, why boundary translation and blast radius matter more as service count grows., DLQ and poison message mechanics referenced in Section 7.
and, how the canonical envelope should surface in public API contracts.
and, why cause chain and internal detail must be stripped at external boundaries (information disclosure)., grounding the taxonomy's "expected/domain error" category in your actual domain model, not just HTTP status codes.
and, the observability plumbing that makes "no error dies silently" (L07) actually true in production, and that ties trace id in the envelope back to a real trace.
and, for the deeper mechanics behind why local optimal decisions don't compose into global optimal systems without an explicit standard.


Part 15. Debug.

Error Handling as a Discipline: Debugging at Staff Level.
Debugging this layer is not "find the exception." It's diagnosing the failures your error handling itself created or hid, the swallowed catch, the leaked boundary, the retry that became a storm, the partial write that left the system half committed. The bug is rarely where the stack trace points; often there is no stack trace at all.

Most debugging guides teach you to read a crash. This one teaches you the harder skill: debugging a system whose error handling is the problem. When error handling is done as a discipline, the characteristic bugs are not "the code threw", they're "the code caught, and then lied," "the code retried, and then duplicated," "the code failed halfway, and then pretended it hadn't." These failures don't crash loudly; they degrade quietly, and the evidence is often the absence of a signal rather than its presence. That inverts the usual debugging instinct, and this page is about that inversion.

How this layer fails.

Error handling has its own taxonomy of failure modes, distinct from the domain bugs the handlers were guarding against. Learn to name these on sight:
The silent swallow. An error occurred, a catch block ran, and no signal survived (L07). The symptom is nothing, a missing row, a wrong invoice discovered weeks later, a webhook that never fired. This is the defining failure of the discipline because it's invisible by construction: you cannot grep for what was never logged.
The masked failure. A catch block returned a sentinel, null, an empty array, a defaultValue, that the caller can't distinguish from a legitimate result. The failure is present in the data but absent from the errors, so it reads as a business outcome. "Why is this customer's cart empty?" turns out to be "the fetch blew up and we returned."
The boundary leak. An internal error escaped through a module, API, or process boundary without translation (L05), a database driver's exception surfacing in an HTTP response, an internal stack trace shipped to an external client. The symptom is a failure whose shape belongs to a layer the caller shouldn't even know exists.
The retry storm. A retry with no cap, no backoff, and no idempotency (the retry and idempotency rung) turns one transient blip into a self inflicted flood, the same failing call hammered thousands of times, saturating the very dependency that was briefly sick, and often duplicating the side effect on the attempts that partially succeeded.
The cascade. One slow or failing dependency, uncontained by timeout or circuit breaker (L08), exhausts a caller's thread pool or connection budget, which makes that service slow, which exhausts its callers, a total outage assembled from one degraded component. The symptom is "everything is down," which is the least useful symptom there is.
The partial failure. In a distributed workflow, "it failed" isn't binary (the distributed partial failure rung): step 3 of 5 succeeded, step 4 failed, and now the system is in a state no single service believes it's in, money moved but the order didn't, inventory reserved but payment didn't. The symptom is inconsistency between services, not an error in any one of them.
The wrong safe default. A handler that didn't know what happened chose fail open where it should have failed closed (L06), a permission check that errored and allowed access, a rate limiter that errored and let the request through. The symptom is a security or integrity incident with a clean error log, because the code "handled" it, just in the dangerous direction.
The lost cause chain. A wrapper caught an error and rethrew a generic, severing the original type and stack (L07 pitfall). The symptom is an upstream handler that receives strictly less information than the original failure carried, a real bug reduced to a shrug.

The triage sequence.

The first fifteen minutes have an order, and the order is not arbitrary. It's built to answer the most decision changing question first and to avoid the trap of reading noise before signal.
Blast radius before root cause. First look: is this one user, one operation, one tenant, or everything? Check the top level error rate metric and the SLO burn rate. This single fact reorders everything after it: a fleet wide fast burn means you're heading for rollback/mitigation (see "When to stop"), while a single user report means you have time to read logs carefully. You decide how much time you have before you spend any of it.
New or known. Second, open the error tracking platform sorted by new groups since the last release. A brand new error group timestamped to a deploy is a root cause handed to you for free, you can often skip the entire rest of this sequence and go straight to rollback. If it's a known group whose rate jumped, you're hunting a regression or a load change, not new code.
Correlate one real instance. Third, take a single failing correlation/trace ID and follow it end to end: the log line (does it even exist? its absence is itself a finding), then the trace (which span carries the error status, which hop timed out). One fully traced instance teaches you more than a hundred aggregate error lines, because it shows you the path, not just the volume.
Check the quarantine. Fourth, if any async work is involved, look at DLQ depth and read one dead lettered record. Rising DLQ depth is often the only honest signal for failures that already left the hot path, and an empty DLQ during vanishing work is the worse finding (a consumer acking what it can't process).

The why of this order: steps 1, 2 are cheap, high information, and decision changing, they tell you whether to mitigate or investigate, and often hand you the cause outright. Steps 3, 4 are where you spend real time, and you only earn the right to spend it once steps 1, 2 have told you that investigation (not immediate rollback) is the correct move. Reading logs first, the instinctive move, is exactly wrong during a cascade, where the logs are a self referential blizzard of downstream errors blaming each other.

Localizing the fault.

The core question of debugging is always "how do I cut the search space in half?" This domain has its own bisection strategies, because the search space is often time or topology, not lines of code.
Bisect on the deploy timeline. The single sharpest cut: "when did this start?" Tie error groups to release versions. If a group's first occurrence sits three minutes after release 1.4.2, you've bisected thousands of lines down to one diff without reading any of them. This is why release tagged error tracking earns its keep, it turns "somewhere in the codebase" into "in this deploy."
Bisect the call chain with the trace. For a cross service failure, the trace is the bisection. The error status propagates up the span tree; walk to the deepest span that carries it and you've isolated the originating hop, everything above it is just faithfully reporting a child's failure. The frame where an error's shape changes (an internal exception becoming an HTTP 500) is your boundary leak (L05) site, visible by eye.
Bisect signal presence against the pipeline. When the question is "why don't we see this error," walk the observability chain one stage at a time: does the catch site call the wrapper? does the wrapper's log reach the aggregator? does the counter reach the metrics backend? does the alert rule evaluate? The gap is at the first stage that goes dark, and it's frequently infra wiring (an exporter, a log shipper, a network policy), not application code, which is precisely the gap unit tests can't see.
Bisect the workflow by reconstructing state. For a partial failure, don't hunt for an exception, reconstruct the intended sequence of side effects and check each one's persistence: did the charge land? the order write? the inventory decrement? the confirmation? The step where reality diverges from the intended sequence is your failure point, and it's usually the boundary right after the last successful side effect, the place a saga's compensating action should have fired and didn't.
Bisect by containment boundary. When "everything is down," don't debug everything, use your bulkheads and circuit breakers as bisection lines. Which breakers are open? Which pools are exhausted? The first dependency to go unhealthy, chronologically, is the source; everything that failed after it is collateral. The breaker dashboard is a map of the blast radius, and the earliest open breaker is ground zero.

The hard bugs.

Every domain has its nightmare bugs, the ones that resist the standard sequence. Here are the classics of error handling and how a staff engineer corners each.
The Heisenbug that vanishes when observed. You add a log line to catch the silent failure and it stops happening, because the log call changed timing just enough to close a race, or because the very act of awaiting to log serialized two operations that were previously concurrent. Corner it by instrumenting without changing timing: emit to a counter (cheap, non blocking) rather than a synchronous log, capture into a ring buffer you inspect after the fact, or add the observation at a boundary that was already synchronous. Never let your probe alter the physics of the thing you're probing.
The prod only failure. The error handling works perfectly in every environment except production, because production has the real infra: the log shipper that's actually dropping error level events under load, the sampling policy that discards the rare failure because it's rare, the network policy silently eating the metric export. Corner it by trusting the verification discipline over the code review, inject a real fault in a prod identical staging environment and watch the whole chain fire (or fail to). The bug lives in the wiring between components, which only exists in real environments.
The retry storm resonance. A dependency blips for two seconds; every caller retries simultaneously; the synchronized retry wave keeps the dependency down; it comes up, everyone retries again, it goes down again, a self sustaining oscillation that outlives the original blip by hours. Corner it by looking at request timing distribution, not error count, a storm shows as a spiky, synchronized pattern, not steady load. The fix is in the retry policy (jitter, backoff, a cap, a circuit breaker), and the diagnosis is recognizing that the system is now failing itself, the original trigger long gone.
The idempotency double tap. A retry succeeded, twice. The first attempt actually completed the write but the response was lost, so the retry ran it again: two charges, two shipments, two rows. Corner it by searching for duplicated side effects keyed by the same logical operation ID, not for errors, because there is no error; both attempts "succeeded." This bug hides in the success logs. The tell is a duplicate where the business invariant says there should be exactly one, and the cause is always a non idempotent write behind a retry.
The clock skew expiry. An error handler that fails closed on "token expired" starts rejecting valid requests because one host's clock drifted, or a retry's backoff computes a negative delay across a leap second, or a DLQ's "retry after" timestamp is compared against a different timezone. Corner it by suspecting time whenever a failure correlates with a specific host or a specific wall clock moment rather than with input, and by comparing the timestamps across the machines involved rather than trusting any one of them.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves the hour you'd otherwise spend debugging the messenger.
The loudest stack trace is usually the victim, not the culprit. In a cascade, the service screaming most in the logs is typically the one furthest downstream, the one whose pool exhausted last. The actual source is the quiet dependency that went slow first and never threw a dramatic error at all. Chasing the loudest trace walks you away from ground zero.
A clean error dashboard means "we surfaced no errors," not "there were none." Error tracking platforms see reported exceptions; they are blind to swallowed ones (L07). A green board during a customer reported outage is a signal of a silent failure gap, not evidence of health. The absence of errors on the dashboard, paired with real user pain, is one of the strongest tells that something is being buried.
"It's the database" is the default scapegoat for a timeout. A slow response upstream gets blamed on the database because the database is where slow things live in everyone's mental model. Frequently the real cause is a missing timeout letting a different dependency hang, a connection pool exhausted by a retry storm, or a lock held by a partial failure transaction that never committed or rolled back. Verify which resource is actually saturated before accepting the database confession.
The error type you caught is not always the error that happened. An over broad that reports a generic message throws away the distinction between "malformed input" and "dependency down" (L07 pitfall). The reported error type points everyone at the wrong subsystem. Distrust a suspiciously generic error label; the real type was often lost at the catch, not at the source.
"The retry fixed it" hides the bug instead of solving it. When a bounded retry silently succeeds on the second attempt, the incident resolves itself and everyone moves on, but the underlying flakiness is still there, now masked by the retry, accumulating until the day both attempts fail together. A failure that "went away on retry" is a deferred incident, not a closed one.

When to stop debugging.

The hardest staff judgment in this discipline is knowing when to stop root causing and start stabilizing, because root cause is satisfying and downtime is expensive, and the two pull opposite directions.

Mitigate first when the blast radius is still growing. If step 1 of triage showed a fleet wide fast burn, the error budget draining in hours, not days, and the graph still climbing, you stop investigating and you stabilize now. The decision rule is blunt: the cost of continued impact exceeds the value of understanding it in this moment. Root cause keeps; a hemorrhaging SLO does not.

Prefer the reversible mitigation. The staff move is to reach for the safest lever that shrinks the blast radius: roll back the suspect deploy (especially when step 2 handed you a new error group tied to a release, that's a rollback you can justify in one sentence), open a circuit breaker to shed load off a drowning dependency, feature flag off the failing path, or fail closed on a security adjacent path where the safe default is to deny (L06). Each of these buys time without requiring you to first understand the bug, which is the entire point.

Preserve the evidence while you stabilize, this is the part people botch. Mitigating must not destroy the crime scene, because you still have to root cause it afterward. Before you roll back or restart, capture: snapshot the current metrics and the SLO burn graph, save the log query that shows the failing instances, export or note the trace IDs of a few representative failures, and, critically, drain the DLQ to a saved location rather than clearing it, because those quarantined messages are often the only surviving record of what actually failed. Restarting a process to clear a bad state wipes in memory evidence; a rollback erases the version that reproduced the bug. Grab what you need first, then pull the lever.

Resume root cause once the bleeding stops, and close the loop. After the SLO stops burning, root causing becomes a calm ticket instead of a frantic hunt, worked against the evidence you preserved. And the discipline's final rung (org level standard and feedback loop, L10) demands the loop actually close: the incident feeds back into the taxonomy (a new error type named), the envelope (a new field that would have made triage faster), the lint rules (a new bad shape blocked from merging), or the policy (a threshold tightened). A root cause that doesn't change the system is entertainment; a root cause that revises the standard is the discipline doing its job.

See also./tools.md, the instrument panel these debugging moves drive, and the setup that makes them possible before the incident./concepts.md, the rung by rung route up, from naming a single failure to authoring an org wide standard./lessons/L07 no error dies silently.md, the observability guarantee underneath every "why can't I see this failure" bug on this page./lessons/L08 containing blast radius.md, timeouts, circuit breakers, and bulkheads: the containment that turns a cascade into a degraded feature./lessons/L09 partial failure distributed.md, sagas, dead letter queues, and poison message handling for the partial failure bugs./incident response/ index.md, what happens once mitigation is underway: roles, comms, and the postmortem that closes the loop./debugging/ index.md, the general purpose systematic debugging discipline these domain specific moves specialize./slos and alerting/ index.md, turning an error rate metric into a burn rate alert that tells you when to stop debugging and start stabilizing.


Part 16. Tools.

Error Handling as a Discipline: Tools.
The instrument panel a staff engineer wires up before the incident, the tools that turn "something is failing" from a customer's tweet into a metric that moved, a trace that points, and a dead letter row you can read.

Error handling is not a tool you install; it is a discipline you practice with tools. But the discipline is invisible without instruments. A swallowed error (L07), a leaking boundary (L05), a retry storm (from the retry and idempotency rung), none of these announce themselves. You find them only if you built the nervous system that senses them ahead of time. This page is that nervous system, laid out as a panel: what each instrument is, how a staff engineer actually drives it, the one power move most people miss, and, just as important, the blind spot each one has, because a tool you trust past its edge is worse than no tool.

The toolbox at a glance.

Core tools, deeply.

Structured logging.

What it is. Log output emitted as key/value fields, op, correlationId, errorName, cause, instead of a free text sentence a human wrote under deadline pressure. The difference is not cosmetic: a structured line is a queryable record; a string is something you grep and pray.

How a staff engineer actually uses it. Not "add a log so we can see it." The tutorial move is. The staff move is to treat the log line as a contract: every error log carries the correlation ID threaded from the request origin, the operation name that doubles as a metric tag, and the full cause chain, never a hand written message that severs the stack trace. They log at a level that survives production filtering (warn/error), because a debug line for something actionable is functionally a silent failure with the mic still plugged in. And they log the decision, not just the fact: "reserve failed, dead lettering after 1 retry" tells the next reader what the code chose, which is half of debugging.

Power move. Make the log statement impossible to get wrong by hiding it behind a single helper (the enforcement wrapper from L07). Now "did we log it with context?" is answerable by grepping for one function name instead of re reading 200 catch blocks, and the correlation ID can't be forgotten because the type system demands it.

Blind spot. Logs tell you a story about one occurrence; they are terrible at volume and trend. You cannot look at a log stream and know "this is 3x yesterday." A log with no correlation ID is a dead end, and a log at the wrong sampling rate, error events sampled away because they're rare, is a lie of omission. Logging answers "what happened here," never "how bad is it overall." That is the metric's job.

Metrics / counters.

What it is. A numeric time series, incremented on every catch, that makes failure volume visible without reading a single log line.

How a staff engineer actually uses it. They tag the counter with dimensions they'll actually slice by: operation and error type at minimum, so "the database is down" and "the input was malformed" don't blur into one meaningless errors total that pages nobody usefully. The staff instinct is to count at the catch site, in the same wrapper that logs, so the two can never drift apart, a system where the log fires but the counter doesn't is a system that lies to its dashboard. Rates, not raw counts, drive alerts: "error rate crossed threshold over 5 minutes," because a raw count climbs forever and tells you nothing about now.

Power move. Emit the counter with enough dimensionality that a new alert can be built from data you're already collecting, without a code deploy. When an incident reveals you care about failures per tenant, the tag is already there and you carve the alert in the query layer that afternoon, instead of shipping instrumentation mid incident, which is the exact anti pattern the "setup that pays rent" section exists to prevent.

Blind spot. A counter tells you the volume moved; it cannot tell you why or for whom. It has no stack trace, no payload, no user. High cardinality (per user, per request tags) will melt your metrics backend, so the one thing you most want in the moment (which user, which request) is exactly what the metric refuses to hold. Metrics point; logs and traces explain.

Distributed tracing.

What it is. A trace stitches every hop of one logical operation, service to service, boundary to boundary, into a single timeline of spans, each with timing and its own error status. It is the tool built for the question "where did it break," which in a distributed system is usually the whole ballgame.

How a staff engineer actually uses it. They propagate context across boundaries so the correlationId in a log line and the traceId in the span are the same identifier, that linkage is what makes a log searchable from a trace and back. When a request fails three services deep, the staff move is to open the trace first and read it as a map: which span carries the error status, which hop ate 4 seconds before timing out, where a retry silently doubled the work. Tracing turns "service B says it's C's fault, C says it's B's" into a picture nobody can argue with.

Power move. Attach the error and its cause as a span event at the exact frame it occurred, so the trace shows not just that the operation failed but the precise boundary (L05) where an internal error should have been translated and wasn't. You catch leaking abstraction bugs by looking instead of reasoning.

Blind spot. Tracing is only as honest as its propagation. One service that drops the trace context, a thread boundary, a queue hop, a fire and forget call, and the trace goes dark exactly where you needed it, showing a clean parent with an invisible failing child. Sampling compounds this: trace one request in a thousand and the specific failing request is almost never the one you kept. Tracing shows you the path when the path is intact; it is blind at precisely the seams where paths most often break.

Error tracking platform (Sentry style).

What it is. A service that captures uncaught exceptions and reported errors across your whole fleet, groups them by fingerprint (this is the same bug happening 400,000 times, not 400,000 bugs), and alerts on new or regressed groups, with the stack, the release, and often the commit and author attached.

How a staff engineer actually uses it. Not as a nicer log viewer. They use the grouping to answer the only triage question that matters at scale: "is this new?" A brand new error group after a deploy is a smoking gun pointed at that release; a known group whose rate just 10x'd is a regression. They tie groups to releases so "this started at 14:02" maps to "the deploy at 14:00," collapsing root cause time. And they set the platform to alert on first occurrence of a new group, not on volume alone, so novel failures surface before they become common ones.

Power move. Wire the release version and source maps/symbols in, so a minified production stack resolves to the real function and line, and the platform can tell you which deploy introduced a group. "New error group, first seen 3 minutes after release 1.4.2, here's the diff" is the fastest root cause signal in the whole panel.

Blind spot. These platforms see thrown and reported errors. The silent failure, the bare, the swallowed promise, the sentinel null returned in place of an exception (L07), is invisible to them by definition, because nothing was ever reported. The platform's clean dashboard can read as "we're healthy" when it actually means "we're not catching the failures we hid from ourselves." It measures the errors you surfaced, never the ones you buried.

Dead letter queue / failure table.

What it is. The designated quarantine where a unit of async work goes when it has failed past its retry budget, inert, inspectable, countable, and ideally replayable. It is "no error dies silently" (L07) expressed for messaging: instead of a poison message vanishing after N attempts, it lands somewhere with a depth metric someone is paged on.

How a staff engineer actually uses it. They treat DLQ depth as a first class alerting signal, not a place messages go to be forgotten, a DLQ with no consumer and no depth alert is just a slower silent failure. The staff move is to make dead lettering a deliberate decision in the handler ("one retry for transient, else quarantine and rethrow a typed error so the caller knows the order is stuck"), and to build the replay path at the same time as the DLQ, because a quarantine you can't drain is a graveyard. Every code path gets an answer to "where does this failure go if nothing else works": request becomes error response + log; job becomes failure table; consumer becomes DLQ topic; batch becomes per row quarantine file.

Power move. Capture enough context in the dead lettered record (the original payload, the correlation ID, the failure reason, the timestamp) that replay is a one command operation after you fix the bug, so a poison message incident ends with "reprocessed 1,240 quarantined orders" instead of "manually reconstructed what we lost."

Blind spot. A DLQ tells you that work failed and what the work was; it does not tell you the failure was safe to retry. Replay a batch of dead lettered writes without idempotency (the retry and idempotency rung) and you double charge, double ship, double book. The DLQ preserves the message; it has no opinion about whether reprocessing it corrupts a side effect. That judgment lives in your write design, not in the queue.

Circuit breaker + timeout.

What it is. A timeout bounds how long you'll wait on a dependency; a circuit breaker watches the failure rate to that dependency and, past a threshold, stops calling it for a cooldown, failing fast instead of piling threads against a service that's already drowning. Together they are the primary instruments of blast radius containment (L08).

How a staff engineer actually uses it. They start from the observation that the default timeout is almost always "infinite," and infinite is how one slow dependency exhausts your thread pool and turns a degraded feature into a total outage. So they set timeouts deliberately, per dependency, tighter than the caller's own deadline. The breaker's value, in the staff view, is less about the failing dependency and more about protecting the caller: an open circuit sheds load off a sick service so it can recover, and gives your service a fast, predictable failure to fall back on instead of a slow, resource eating hang.

Power move. Pair the open circuit with an explicit fallback decision that's already been made, cached value, degraded response, fail closed lock on a security path (L06), so "the circuit opened" resolves to a designed behavior, not an unhandled exception cascading up. The breaker is only half the tool; the fallback is the other half.

Blind spot. A breaker only protects you from dependencies it wraps, and only trips on failure rates it can see. A dependency that returns slow but successful, or one that returns wrong data with a 200 status, sails straight through, the circuit stays closed while the damage is done. Breakers contain loud failures; they are blind to a dependency that's quietly lying.

Static analysis / lint.

What it is. Rules that run at commit or CI time and flag the shapes of bad error handling before they ship: empty catch blocks, unused caught exceptions, unawaited promises, floating rejections. The safety net under the enforcement wrapper.

How a staff engineer actually uses it. They know lint is the weakest but cheapest tier of the convention becomes lint becomes wrapper ladder (L07): it catches the shapes it anticipates and misses the ones it doesn't (a catch that logs but drops the cause, or catches too broad a type, slips through). So they don't ask lint to carry the whole guarantee, they use it as the regression net that catches the case where someone bypassed the wrapper entirely. The staff move is to add a rule the day an incident teaches you a new bad shape, so the same silent failure pattern can never be reintroduced by the next tired engineer.

Power move. Promote the rule from "warning" to "CI blocking" once the codebase is clean of it, a warning is a suggestion the team learns to scroll past; a blocking rule is a structural guarantee that a whole class of silent failure cannot merge.

Blind spot. Lint sees syntax, not semantics. It can prove a catch block isn't empty; it cannot prove the handling inside it is correct, that the error is logged with context, counted, and given an explicit "then what." A catch block that logs at debug and returns null passes every lint rule and is still a silent failure. Lint bounds the shape; it can't judge the substance.

Fault injection / chaos.

What it is. Deliberately making dependencies fail, throwing from a stubbed call, killing a connection, injecting latency, to test whether your error handling actually works rather than merely exists.

How a staff engineer actually uses it. They treat it as the answer to the deepest trap in this whole discipline: code that looks like it handles errors but was only ever run on the happy path. A unit test asserting reportError was called proves the code calls a function; it does not prove the metric reaches the backend or the log reaches the aggregator, infra wiring (exporters, shippers, network policy) fails in ways unit tests can't see. So the staff move is to trigger the real failure and watch the whole chain: point a call at a SKU that doesn't exist, confirm the log has correlation context, confirm the counter moved, confirm the DLQ row landed, confirm the alert would fire. If you can't point at a dashboard panel and say "there it is," the handling is aspirational.

Power move. Inject the failure in a staging environment wired identically to production and verify the alert actually pages, not just that its YAML parses, the difference between "we have an alert" and "an on call human will see this within SLA" is exactly where silent failure incidents live.

Blind spot. Chaos proves the failures you thought to inject. It cannot surface the failure mode you didn't imagine, the specific race, the specific partial failure interleaving, the poison payload no one predicted. It raises your floor; it does not find your unknown unknowns. Passing a chaos test means "the handlers I tested work," never "my error handling is complete."

Error budget / SLO.

What it is. A service level objective (say, 99.9% of requests succeed) implies an error budget, the 0.1% you're allowed to fail. Spend it faster than it refills and the discipline says: stop shipping features, pay down reliability. It is the org level dial (L10) that connects every rung below it to a business decision.

How a staff engineer actually uses it. As the objective, non emotional arbiter of the eternal "ship faster vs. break less" fight. The budget converts "the site feels flaky" into "we've burned 80% of this month's budget in nine days", a number that ends the argument. The staff move is to tie alerting to budget burn rate, not to raw error rate: a slow burn is a ticket, a fast burn is a page, and the same underlying metric drives both because the question is "will we blow the budget," not "did an error happen."

Power move. Feed every incident back into the budget and the taxonomy (the org level standard and feedback loop rung), so the SLO isn't a static number on a wiki but the closing of the loop that turns each failure into a revised policy, a new envelope field, or a tightened threshold.

Blind spot. An SLO measures the dimensions you chose to measure. A 99.99% availability budget can sit comfortably green while the service is corrupting data, leaking one tenant's records to another, or failing a critical path that happens to be low volume. The budget answers "are we reliable on the axis we defined," and is serenely blind to every failure mode off that axis.

Choosing under pressure.

The panel is only useful if you know which instrument to grab first when the pager goes off. Four common situations:
"Everything is slow / timing out" (the cascade). Circuit breaker and timeout dashboards first, you're looking for the one sick dependency whose latency is exhausting a pool upstream (L08). A trace of one slow request confirms which hop. Do not start in the logs; a cascade produces a blizzard of downstream error lines that all point at each other, and reading them first wastes the minutes that matter.
"A specific user reports a specific broken action." Structured logs, filtered by their correlation/trace ID, first, this is the one situation where a single story beats aggregate volume. One user, one operation, one ID threaded through: read the log line, follow it to the trace, find the frame. Metrics are the wrong tool here; the failure may be a handful of occurrences invisible in the aggregate.
"Error rate spiked right after a deploy." Error tracking platform first, sorted by new groups since the release. A brand new group timestamped to the deploy is your root cause and your commit, in one view. Roll back on the strength of that signal before you finish reading the stack, root causing can wait, the bleeding can't.
"Async work is silently not completing." Dead letter queue / failure table depth first, this is the failure that produces no live error because the message already gave up and left the hot path. If the DLQ is filling, read a quarantined record for the reason. If the DLQ is empty and work is still vanishing, you have the worse bug: a consumer acking messages it can't process (L07), and now you're hunting a true silent failure with no quarantine to read.

Setup that pays rent.

The staff move that separates this discipline from wishful thinking: the incident is not the time to add instrumentation. Everything below is configured before you need it, because every one of these becomes impossible or dishonest to add mid crisis.
The enforcement wrapper, before the first catch block. A single helper that logs with context and increments the counter in one call, so the observability contract is satisfied by using the API, not by remembering to. This is the load bearing setup; almost everything else assumes it exists.
Correlation IDs threaded at the origin, before anything downstream. Assign a request/job ID at the entry point and propagate it through every log line, span, and outbound call. Retrofitting correlation IDs during an incident is impossible, the IDs weren't captured, so the failures you most want to connect are already unlinkable.
Process level safety nets, before you trust your catch coverage. Wire unhandled rejection and uncaught exception handlers into the same logging/metrics pipeline, so the errors that bypass every catch block still leave a trace instead of a silent crash or a console dump.
Alert thresholds and a saved log query, before the metric matters. A counter nobody alerts on is a diary entry. Pre build the "error rate over threshold becomes page," the burn rate alert against the SLO, and the one minute "last 50 occurrences with context" query, so under pressure you run the tool instead of building it.
DLQ depth alerts and a replay path, before the poison message. Stand up the dead letter destination and its depth alert and the drain/replay command together. A DLQ added after messages started vanishing can't recover what already vanished, and a DLQ with no replay path just relocates the graveyard.
Error level events exempt from sampling, before cost optimization bites. Decide up front that error/warn logs and their traces sample at or near 100%, independent of whatever sampling controls normal volume, otherwise the rare failure gets sampled away because it's rare, exactly when you need it most.
The regression net, before the second occurrence. The lint rule for empty catches and floating promises, CI blocking, so a silent failure shape that caused one incident cannot merge its way back into a second.

See./concepts.md for the rung by rung route these tools serve, and./debug.md for how to drive the whole panel when something is actually on fire.


Part 17. Dictionary.

Error Handling as a Discipline, Dictionary.

Error taxonomy, A shared vocabulary and classification scheme for failures, distinguishing error, exception, fault, and failure as related but distinct concepts, so a team can talk about what went wrong precisely instead of lumping everything under "error."

Expected error / domain error, A failure the business logic explicitly anticipates as a normal outcome of the domain, such as insufficient funds or a duplicate email. It's not a bug, and the code should model it as a first class outcome rather than an exceptional one.

Unexpected error / fault, A failure the code did not anticipate, a null dereference, a dropped connection, a bug, indicating either a defect or an environment the system wasn't designed to handle.

Recoverable error, A failure the system can respond to by continuing (possibly degraded), retrying, or falling back, without halting the operation entirely.

Fatal / unrecoverable error, A failure so severe or ambiguous that the only safe response is to halt the current operation (or process) rather than attempt to continue in an unknown state.

Error envelope, A stable, structured shape for representing an error, typically a code, human readable message, cause chain, and metadata, so callers can inspect and branch on it programmatically instead of parsing free text strings.

Error code vs error message, The error code is a stable, machine readable identifier callers can branch on; the error message is a human readable string for logs and UI. Conflating them, branching on message text, breaks the moment the wording changes.

Cause chaining (wrapped/nested errors), The practice of wrapping a lower level error inside a higher level one while preserving the original as a "cause," so the full chain of what actually happened is never lost as an error crosses layers.

Propagation, Letting an error continue up the call stack unhandled at the current frame because that frame has no useful action to take on it, the deliberate alternative to catching everything everywhere.

Swallowed error (catch and ignore), An error caught and silently discarded, with no logging, metric, or rethrow. The failure disappears from observability entirely, and nobody finds out until downstream symptoms appear.

Catch log rethrow anti pattern, Catching an error at every layer just to log it and immediately rethrow, producing duplicate log noise without adding any handling value at that frame.

Error laundering, Catching an error and re throwing a new, unrelated error type without preserving the original cause, so the true root cause is lost by the time anyone investigates.

Boundary translation, The explicit mapping of internal error types to external contracts at a module, API, or process boundary, for example, mapping a domain exception to an HTTP status code, so internal implementation details never leak to callers.

Fail closed, Choosing, under uncertainty about what actually failed, to deny access or reject the operation by default. The safer posture on security adjacent paths, since the cost of a false denial is usually lower than the cost of a false grant.

Fail open, Choosing, under uncertainty, to allow the operation to proceed by default. Sometimes correct for availability critical, non security paths, but a common source of authorization bugs when applied to trust decisions.

Blast radius, The scope of damage a single failure can cause, how much of the system is affected when one dependency, service, or component fails, and the thing that timeouts, bulkheads, and circuit breakers exist to limit.

Bulkhead pattern, Isolating resources (thread pools, connection pools, capacity) per dependency or tenant so that one overwhelmed or failing component can't exhaust resources shared by the rest of the system.

Circuit breaker, A guard that stops sending requests to a dependency after it starts failing repeatedly, giving it time to recover and preventing the caller from wasting resources on calls likely to fail.

Timeout budget, An explicit maximum time allotted to an operation or call chain, allocated across the layers involved, so no single slow dependency can hold resources indefinitely or blow the caller's own deadline.

Retry with backoff, Reattempting a failed operation after a delay that increases between attempts (often with jitter), to recover from transient failures without hammering an already struggling dependency.

Idempotency, The property that performing an operation multiple times has the same effect as performing it once. Essential for retries to be safe, typically implemented with idempotency keys or naturally idempotent operations (e.g., "set to X" instead of "add X").

Dead letter queue (DLQ), A holding queue for messages that repeatedly fail processing, so they're quarantined for inspection instead of blocking the main queue or being silently dropped.

Poison message, A message that can never be processed successfully (due to malformed data or a deterministic bug) and will fail every retry. Recognizing and routing these to a DLQ prevents infinite retry loops.

Saga / compensating transaction, A pattern for multi step distributed workflows where each step has a corresponding "undo" action (the compensation), used to unwind partial progress when a later step fails, since a true atomic transaction isn't available across services.

Partial failure, The state where some steps of a multi step or distributed operation succeeded and others failed, leaving the system in an intermediate state that must be explicitly designed for rather than assumed away.

Error budget, The allowed amount of unreliability (derived from an SLO) a system can spend before it's considered out of compliance. Ties error handling and reliability work to a concrete, negotiated number rather than an abstract goal of "zero errors."

Sentinel error, A specific, well known error value or instance used as a comparable signal for a particular condition (e.g., a documented "not found" error), letting callers check for it directly instead of parsing messages or codes.

Exception vs return value error handling, Two competing strategies for signaling failure: exceptions unwind the stack automatically and are easy to ignore by omission, while return value/result types force the caller to explicitly acknowledge the error at the call site.

Postmortem / incident review, A structured after the fact review of an incident that identifies what failed, why existing error handling didn't catch or contain it, and what taxonomy, envelope, or policy change should prevent a recurrence.


Part 18. Design.

Design: Error Handling as a Discipline.

Cluster: resilience
Scope: Error taxonomies (expected vs unexpected, recoverable vs fatal), error contracts and envelopes, propagation vs handling boundaries, fail closed, blast radius, no swallowed errors.

Ladder (concepts ladder).
error taxonomy, error vs exception vs fault vs failure
expected vs unexpected, expected (domain) errors vs unexpected (bug/fault) errors
recoverable vs fatal, the decision made at the failure site
error envelope, error contracts and envelopes (code, message, cause chain, metadata)
propagation vs handling, who owns the catch block
boundary translation, internal errors vs external contracts
fail closed vs fail open, choosing the safe default under uncertainty
no swallowed errors, observability as a structural guarantee, not a habit
blast radius containment, bulkheads, circuit breakers, timeout budgets
retry and idempotency, retry semantics and idempotency
distributed partial failure, sagas, dead letter queues, poison messages
org level standard and feedback loop, org level error handling standards and the incident feedback loop

Lessons.

Rubric dimensions.
Taxonomy fluency, classifies any failure as expected/unexpected, recoverable/fatal within seconds
Error contract design, designs stable, versioned error envelopes callers can branch on programmatically
Propagation discipline, never writes a catch block without a clear reason it belongs at that frame
Boundary translation, never lets internal error types leak across an API/trust/process boundary
Fail closed judgment, picks safe defaults under uncertainty, especially on security adjacent paths
Zero tolerance for silent failure, instruments every error path so nothing dies unlogged and uncounted
Blast radius engineering, applies timeouts, circuit breakers, and bulkheads by default on external calls
Retry and idempotency correctness, retries never cause duplicate or inconsistent side effects
Distributed failure modeling, designs for partial failure and compensations rather than assuming atomicity
Incident to standard feedback loop, turns postmortems into taxonomy, envelope, or policy updates
Org level standardization, can author and land a company wide error handling standard others adopt
Error code hygiene, error codes and messages stay stable, documented, and are never silently repurposed

Existing guide crosslinks.

incident response, slos and alerting, sre reliability engineering, distributed systems, microservices, message queues, api design, rest, owasp top 10, threat modeling, design docs adrs, code review, backend architecture patterns, systems thinking, engineering safely, concurrency, opentelemetry, sentry, domain driven design

Missing concept guides flagged by design.

None flagged, this design's missing concept guides list is empty; the scope is covered by the existing guide crosslinks above.

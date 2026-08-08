# Reliability: Typed Errors, Retries and Idempotency

> Mule 4's typed error system, the propagate-versus-continue decision, try scopes, the two distinct retry mechanisms, and idempotency as a design property.

**Tier:** Advanced  ·  **Lesson handle:** Reading a flow's error-handling block and correctly predicting, for a given error, what the caller sees — success or failure — and whether a retry would help or would duplicate a side effect.

---

## Intuition

Picture a hospital emergency room with a triage nurse standing at the door. Every patient who walks in gets looked at, and the nurse makes one decision that determines everything downstream: is this person sent home with instructions, or admitted for treatment?

"Sent home" means the front desk marks the visit as resolved. Whatever billing, records, and follow-up systems exist downstream all record "this visit is closed, outcome: fine." The patient walks out believing they're fine, because that's what the system now says about them.

"Admitted" means the opposite. The chart stays open, the visit is flagged as ongoing, and everyone downstream — insurance, family, the patient's own primary doctor — is told the truth: this is not resolved.

Now imagine the nurse makes the wrong call on a patient having a heart attack, and sends them home with "you're fine, take some aspirin." That is not a minor error. It's the exact failure mode that makes triage decisions load-bearing rather than cosmetic. The nurse's judgment call *is* the record other people build downstream decisions on.

This is what an error handler does in a Mule flow. When something breaks — a downstream API times out, a database rejects a query, a payload fails validation — the handler makes exactly one binary decision: does the caller get told this failed, or does the caller get told this succeeded? There is no third option and no middle ground. Choose `on-error-propagate` and the visit stays open — the transaction rolls back, the error rethrows, and everyone downstream (the flow's caller, the HTTP client, the message queue) is told the truth: this failed. Choose `on-error-continue` and the visit is marked resolved — the flow proceeds as if nothing went wrong, using whatever payload the handler produced, and the caller sees success.

The reason this lesson exists is that engineers frequently reach for `on-error-continue` because it makes the error go away — the flow stops crashing, the logs go quiet, the HTTP call to the client returns 200 instead of 500 — without registering that "the error goes away" and "the problem is fixed" are not the same claim. A payment gateway call that times out, wrapped in `on-error-continue`, does not mean the payment succeeded. It means the flow *told the caller* it succeeded. The nurse sent the heart attack home.

---

## What's actually happening

### Errors are typed, not just messages

In Mule 4, every error that gets raised inside a flow carries a **type**, not just a free-text message. A type looks like `NAMESPACE:IDENTIFIER` — for example `HTTP:CONNECTIVITY`, `HTTP:TIMEOUT`, `DB:QUERY_EXECUTION`, `VALIDATION:INVALID_BOOLEAN`, or a custom type you define yourself. The namespace groups related errors from the same connector or module family; the identifier names the specific failure.

This matters because it turns error handling from string-matching into structured dispatch. Instead of catching "an exception" and inspecting its message text to guess what went wrong, a handler declares which error type or types it wants, and Mule routes the raised error to the first handler whose declared type matches.

Types are also organized into **type-groups** — a hierarchy where a broad type like `HTTP:CONNECTIVITY` sits above more specific sub-cases, so a handler can be written to catch the general category ("anything wrong reaching this HTTP endpoint") without enumerating every specific variant, or narrowed to catch one exact type when the response should differ by exact cause. A handler can match on:

- **Type** — an exact error type, e.g. `DB:QUERY_EXECUTION`.
- **Type-group** — a broader category that covers a family of related types, e.g. all of `HTTP:*`.
- **Expression** — a DataWeave boolean expression evaluated against the error, letting a handler match on something other than the type alone (for instance, only handle the error if a particular header or error property has a specific value).

The practical effect: you can write one handler for "the downstream system is unreachable" (a connectivity type-group) and a different, more specific handler for "the downstream system rejected my input as malformed" (a validation type), and route each to a genuinely different outcome, because they are genuinely different problems. A dead database and a bad request are not the same failure and should not share a response.

### The load-bearing choice: propagate versus continue

This is the decision every error handler in Mule 4 makes, and it is the single most consequential fact in this lesson.

**`on-error-propagate`** treats the owning scope (the `try` scope, or the whole flow if there's no `try`) as **failed**. Any transaction in progress is rolled back. The error is rethrown outward — to whatever called this flow, whether that's an HTTP client waiting on a response, a parent flow that invoked this one as a subflow, or a message source that will redeliver. The caller sees failure. If the flow was answering an HTTP request, the client typically gets a non-2xx response. If the flow was consuming a queue message, the message is not acknowledged as successfully processed.

**`on-error-continue`** treats the owning scope as having **completed successfully**. It does *not* roll back a transaction the way propagate does — from the framework's point of view, the scope finished, full stop. Execution resumes at the processor immediately after the scope, using whatever payload the handler itself constructs (commonly a fallback value, a logged-and-shaped error response, or a default). The caller sees success. If the flow was answering an HTTP request, the client gets whatever status and body the handler set up — by default this tends to be a normal success response, because nothing downstream knows an error was ever raised.

Put the two side by side and the asymmetry is exact: propagate says "the caller needs to know this failed," continue says "the caller does not need to know, and in fact will be told it succeeded." Choosing between them is not a matter of style. It is a decision about what a client, a queue, or an upstream system is allowed to believe happened.

This is where a flow can silently swallow a failed payment and return 200. Imagine a flow that charges a card, then updates an order record, then sends a confirmation email — three processors, one flow, one catch-all `on-error-continue` wrapped around the whole thing "just so errors don't crash the app." If the card charge itself throws (say the payment gateway times out), the continue handler catches it, the flow proceeds past the point of the charge, and if the handler's fallback payload happens to look like a normal success shape, the HTTP client that placed the order gets a 200 with an order confirmation — for a charge that never went through. Nobody lied on purpose. The handler just did exactly what `on-error-continue` is defined to do: treat the scope as having succeeded and move on.

The fix is not "never use `on-error-continue`." It's choosing deliberately, per error type, per processor. A failed *email send* after a successful charge is a legitimate candidate for continue — the order is real, the email can be retried out-of-band, and telling the customer "your order failed" over a dead SMTP connection would be worse than proceeding. A failed *charge* is very rarely a legitimate candidate for continue. Same handler shape, opposite correctness, depending entirely on which processor's failure you're catching.

### The try scope: bounding failure around what can actually fail

A single catch-all error handler at the bottom of a long flow has a structural problem: by the time an error reaches it, the handler only knows *that* something failed, not *which* something. A flow that validates a payload, writes to a database, and calls a downstream API has three fundamentally different failure modes — a bad request, a dead database, an unreachable API — and a bottom-of-flow handler sees them all the same way unless it does extra work to disambiguate.

The **try scope** fixes this by bounding failure detection around the specific processors that can fail, rather than the whole flow. A `try` wraps a subset of processors — just the database write, say — and its own error handler only ever sees errors raised by processors inside that boundary. This lets you write a handler that is specific to "this database write failed" without also having to guard against, or be confused by, a validation error that happened three processors earlier or an API timeout that happens three processors later.

The practical shape: wrap each processor (or tight group of processors) that has a distinct failure mode and a distinct correct response in its own `try` scope with its own handler. A validation failure inside a `try` around the input-shaping step gets a 400-shaped continue. A database failure inside a `try` around the write gets a propagate, because a half-written order is worse than a visibly failed request. A downstream API call that's safe to skip gets a `try` with a continue that substitutes a default value. Each `try` scope answers "if *this specific thing* fails, what should happen?" — which is a question a single flow-level handler cannot answer well, because it can't tell which thing failed without doing the try scope's job anyway.

This doesn't mean every flow needs a `try` around every processor — that's its own kind of overcomplication. It means: the moment two different processors in the same flow have two different correct failure responses, they need two different error-handling boundaries, and `try` is the tool that draws that boundary.

```mermaid
flowchart TD
    A["Processor raises a typed error<br/>e.g. HTTP:TIMEOUT, DB:QUERY_EXECUTION"] --> B{"Inside a try scope<br/>with a matching handler?"}
    B -->|yes| C["Try scope's own error handler<br/>matches by type, type-group, or expression"]
    B -->|no, falls through| D["Flow-level error handler<br/>(catch-all, sees every unmatched error)"]
    C --> E{"Handler is<br/>propagate or continue?"}
    D --> E
    E -->|"on-error-propagate"| F["Transaction rolled back<br/>error rethrown outward"]
    E -->|"on-error-continue"| G["Owning scope treated as succeeded<br/>execution resumes after scope<br/>using handler's payload"]
    F --> H["Caller observes FAILURE<br/>e.g. non-2xx response, message not acked"]
    G --> I["Caller observes SUCCESS<br/>e.g. 200 response, message acked"]

    style F fill:#f8d7da,stroke:#c0392b,color:#000
    style H fill:#f8d7da,stroke:#c0392b,color:#000
    style G fill:#d4edda,stroke:#27ae60,color:#000
    style I fill:#d4edda,stroke:#27ae60,color:#000
```

### Two retry mechanisms that are not interchangeable

Mule 4 has two things that both sound like "retry," and conflating them is a common and costly mistake.

**Until Successful** is an in-flow scope. It wraps a set of processors and re-executes *all of them* if any of them raises an error, up to a configured count, waiting a configured interval between attempts. Because it re-executes the enclosed processors themselves, it can retry anything you put inside it — including a business operation like "call this API and process the response," not just a connection attempt. This is the tool for "if this specific step fails, try the whole step again a few times before giving up."

**Reconnection strategies** are configuration on a connector, not a scope you place in a flow. They govern what the connector does when it cannot *establish or maintain connectivity* to whatever it talks to — a broken TCP connection, a database connection pool that can't get a session, an HTTP client that can't open a socket. A reconnection strategy retries the act of connecting. It does not retry your business logic, and critically, it does not re-issue a request that already made it out over an established connection. If a request was sent and the connection then dropped before a response came back, a reconnection strategy will get the connection back up — it will not know or care whether that in-flight request needs to be resent, and it will not resend it for you.

The distinction that actually matters in practice: reconnection strategies operate *below* the level of your business operation — they don't know what an "order" or a "charge" is, only that a socket is or isn't open. Until Successful operates *at* the level of your business operation, because you choose exactly which processors sit inside it. If a downstream API is flaky in a way where the connection is fine but individual requests intermittently fail, that's an Until Successful problem. If a downstream database occasionally drops the connection pool but requests that do get through are fine, that's a reconnection-strategy problem. Reaching for the wrong one either does nothing (a reconnection strategy will not re-send a failed business call) or retries more than you meant to (Until Successful re-running a multi-step scope where only the connection, not the logic, needed retrying).

Neither mechanism is idempotency. Both mechanisms make a request more likely to be attempted more than once. Whether attempting it more than once is *safe* is a separate design property, covered next.

```mermaid
flowchart TD
    A["A failure occurs"] --> B{"Transient or permanent?<br/>(would trying again plausibly work?)"}
    B -->|permanent| C["Do not retry.<br/>Propagate or continue<br/>based on caller impact only."]
    B -->|transient| D{"Is the failure at the<br/>connection level, or the<br/>request/business-logic level?"}
    D -->|"connection couldn't<br/>be established"| E["Reconnection strategy<br/>(connector-level config)"]
    D -->|"request itself failed<br/>or needs re-attempting"| F{"Safe to repeat the<br/>operation's side effect?"}
    F -->|"yes — naturally idempotent<br/>e.g. upsert, set-to-value"| G["Until Successful<br/>around the operation"]
    F -->|"no — has a side effect<br/>e.g. charge, send, append"| H["Design idempotency first:<br/>identity, store, retention<br/>THEN wrap in Until Successful"]

    style C fill:#fff3cd,stroke:#b8860b,color:#000
    style H fill:#f8d7da,stroke:#c0392b,color:#000
    style G fill:#d4edda,stroke:#27ae60,color:#000
    style E fill:#d4edda,stroke:#27ae60,color:#000
```

---

## The workflow (copy this)

Follow this sequence when building or reviewing the error-handling and retry design for a flow.

**1. Enumerate the failure modes, not just "errors."**

For each meaningfully distinct group of processors in the flow, ask: what can actually go wrong here, and is it the same kind of wrong as the processor before and after it? A payload-shape problem, a downstream timeout, and a downstream 4xx rejection are three different failure modes even if they all currently funnel into one try/catch. Write them down by type or type-group, not by vague description.

**2. For each failure mode, decide propagate or continue — and justify it out loud.**

For every distinct failure mode from step 1, answer explicitly: if this happens, should the caller be told the operation failed, or should the caller be told it succeeded? Write the answer as a sentence, not just a component choice — "if the charge fails, the caller must see a failure, because a fallback success response here means we've told someone we took their money when we didn't." If you can't write that sentence, you haven't decided yet, you've just picked whichever handler made the error stop showing up in your console.

**3. Draw the try-scope boundaries.**

Group processors so that each `try` scope contains only processors that share the same correct answer to step 2. If a database write should propagate but a subsequent optional notification should continue, they need separate `try` scopes — a shared one can't give them different outcomes.

**4. For each try scope, decide whether retrying helps, and pick the right mechanism.**

Ask: is this failure transient (worth retrying) or permanent (retrying just repeats the same failure)? A validation error is permanent — retrying a syntactically bad payload doesn't fix it. A downstream 503 or a connection timeout may be transient. If it's transient and the fix is "the connection needs re-establishing," that's a reconnection strategy on the connector. If it's transient and the fix is "the whole operation needs re-attempting," that's Until Successful around the operation.

**5. For anything that will be retried or redelivered, ask whether repeating it is safe.**

If a processor might execute more than once — because of Until Successful, because of message redelivery after a propagate, because a client retries a timed-out HTTP call on their own — does running it twice cause a second real-world effect? If yes, it is not safe to retry as-is, and you need an idempotency design before you turn retries on, not after.

**6. Design idempotency for anything that failed the safety check in step 5.**

Identify the operation's identity (see below), decide where that identity is remembered and for how long, and only then pick a mechanism. Do this deliberately — don't discover it in production when a customer reports two charges for one order.

The two sequences below show why step 6 is not optional once step 4 turns on a retry. First, a retried write against a downstream that has no notion of "already did this" — the retry duplicates the effect. Second, the same retried write, but the caller attaches an identity to the request and the receiving side remembers it — the retry is recognized and turned into a no-op.

```mermaid
sequenceDiagram
    participant C as Caller flow
    participant R as Until Successful scope
    participant D as Downstream write API<br/>(no idempotency support)

    C->>R: Submit "create order" request
    R->>D: POST /orders (attempt 1)
    D-->>R: order created, but response lost, timeout
    R->>R: attempt 1 treated as failed, retry
    R->>D: POST /orders (attempt 2, same payload)
    D-->>R: order created, response received
    R-->>C: success, order id returned

    Note over D: Two orders now exist.<br/>Attempt 1's write succeeded<br/>even though the caller never saw it.
```

```mermaid
sequenceDiagram
    participant C as Caller flow
    participant R as Until Successful scope
    participant D as Downstream write API<br/>(checks idempotency key)
    participant S as Dedup store

    C->>R: Submit "create order" request<br/>with idempotency key = order-id-99
    R->>D: POST /orders (attempt 1, key=order-id-99)
    D->>S: record key order-id-99, create order
    D-->>R: order created, but response lost, timeout
    R->>R: attempt 1 treated as failed, retry
    R->>D: POST /orders (attempt 2, same key=order-id-99)
    D->>S: check key order-id-99, already recorded
    D-->>R: return prior result, no new order created
    R-->>C: success, same order id returned

    Note over D,S: One order exists.<br/>Attempt 2 was recognized as a repeat<br/>and answered with the first result.
```

---

## Produce the artifact

For a flow with non-trivial failure handling, produce this table before implementing (or as a review checklist against an existing flow). One row per distinct failure mode identified in step 1 of the workflow above.

```
=== RELIABILITY DESIGN TABLE ===

Flow / operation: ___________________________________

| Failure mode          | Error type / type-group | Transient or   | Propagate or  | Caller sees | Retry mechanism      | Side effect if repeated? | Idempotency needed? |
|                        |                          | permanent?     | continue?     |             | (if any)             | (yes/no + what)          | (yes/no + how)      |
|------------------------|--------------------------|----------------|---------------|-------------|-----------------------|---------------------------|----------------------|
| e.g. card charge fails | HTTP:TIMEOUT             | transient      | propagate     | failure     | Until Successful (n=?)| yes — could double-charge | yes — see below      |
| e.g. bad payload       | VALIDATION:*             | permanent      | continue (400)| failure*    | none — retry won't fix| no                        | no                   |
| e.g. confirmation email| (custom / SMTP)          | transient      | continue      | success     | none in-band          | yes — duplicate email     | maybe — low stakes   |

* "continue" here still surfaces a 4xx to the HTTP caller because the handler builds a failure-shaped response — continue controls
  what the *flow* does, not what status code the handler chooses to construct.

--- FOR EACH ROW MARKED "IDEMPOTENCY NEEDED" ---

Operation:            ___________________________________
Identity (the key):   [natural ID from the request, e.g. order_id — or client-supplied idempotency key]
Where remembered:     [what store holds "this identity was already processed"]
How long remembered:  [retention window — must cover the realistic redelivery/retry window]
Behavior on repeat:   [what happens the second time — return prior result? no-op? reject?]
```

Filling this out forces the propagate/continue decision to be made once, deliberately, per failure mode — instead of once, accidentally, for the whole flow.

---

## Pitfalls

**Pitfall 1: One catch-all `on-error-continue` around the entire flow**

The whole flow — validation, database write, downstream call, response — sits inside a single `try` with a single `on-error-continue` "so nothing crashes." Every failure, regardless of cause or severity, gets the same treatment: swallowed, and the caller is told success.

The tell: a single error handler at the very top or bottom of the flow with no type matching, wrapping every processor.

Fix: Split into per-processor or per-group `try` scopes (workflow step 3) so each failure mode gets the handler its severity actually warrants.

**Pitfall 2: Choosing continue because propagate "looks like a bug" in logs or dashboards**

A propagate shows up as an error rate, a 5xx count, a redelivered message — visible, alarming, the kind of thing that triggers an alert. Continue makes all of that go quiet. It's tempting to switch to continue purely to make the operational picture look cleaner, without asking whether the caller's belief about the outcome is now false.

The tell: a handler was recently changed from propagate to continue, and the accompanying reasoning was about noise or alerting rather than about what the caller should be told.

Fix: The choice belongs to workflow step 2 — "should the caller be told this failed?" — and that answer doesn't change based on how the dashboards look. If the volume of legitimate propagates is a problem, fix the underlying failure rate, don't hide it from the caller.

**Pitfall 3: Using Until Successful to paper over a business-logic failure**

Until Successful re-executes its enclosed processors on any error, including permanent ones. Wrapped around a step that raises a validation error, it will retry the same syntactically invalid payload the configured number of times, fail every time, and only then surface the error — burning the interval delay for a failure retrying can never fix.

The tell: an Until Successful scope wraps a processor whose failure mode is permanent (bad input, missing required field, business-rule rejection) rather than transient (network blip, momentary unavailability).

Fix: Reserve Until Successful for failure modes established as transient in workflow step 4. Permanent failures should propagate or continue immediately, not retry.

**Pitfall 4: Assuming a reconnection strategy will re-send a failed request**

A connector is configured with an aggressive reconnection strategy, and the assumption on the team is "so if a call fails, it'll get retried." A request goes out, the connection drops before the response arrives, the reconnection strategy successfully re-establishes connectivity — and the original request is simply gone. Nothing re-sent it, because reconnection strategies retry connection establishment, not the business call.

The tell: no Until Successful (or equivalent) is present anywhere near the operation, and reliability is being attributed entirely to the connector's reconnection configuration.

Fix: If the *request itself*, not just the connection, needs to be re-attempted, that requires Until Successful (or an equivalent explicit retry of the operation) — a reconnection strategy alone does not provide it.

**Pitfall 5: Turning on retries without checking idempotency first**

Until Successful, or a client-side retry, or message redelivery after a propagate, is added to make a flaky downstream call more reliable — without first checking whether that call has a side effect that duplicates on a second attempt. A flaky payment call that occasionally times out gets wrapped in Until Successful with three attempts, and now a slow-but-successful first attempt plus a premature timeout produces two real charges.

The tell: a retry mechanism was added to increase reliability against a downstream that performs writes, charges, or sends — without a corresponding idempotency key design.

Fix: Workflow step 5 exists precisely for this — before turning on any retry against an operation with a real-world side effect, confirm repeating it is safe, and if it isn't, design the idempotency key and dedup mechanism first.

**Pitfall 6: A vague idempotency key that isn't actually the operation's identity**

A key is introduced to "make retries safe," but it's derived from something that changes between attempts — a timestamp, a value generated fresh inside the flow on each execution — so every retry looks like a new operation and the dedup mechanism never actually catches anything.

The tell: the "idempotency key" is computed inside the flow being retried, using a value like the current time, rather than being present on the incoming request or derived deterministically from stable fields of it.

Fix: The key must be a property of the operation itself — a natural identifier already on the request (an order ID), or a value the client supplies once and sends unchanged on every retry (a client-supplied idempotency key). If two attempts at "the same" operation don't produce the same key, the key isn't doing its job.

---

## Terms used

- **Typed error** — an error raised in Mule 4 carrying a structured type (`NAMESPACE:IDENTIFIER`, e.g. `HTTP:CONNECTIVITY`, `DB:QUERY_EXECUTION`) rather than only a free-text message, enabling handlers to match by type instead of parsing strings.

- **Type-group** — a hierarchical grouping of related error types (e.g. all `HTTP:*` connectivity-related types), allowing a handler to match broadly on a category or narrowly on one exact type.

- **`on-error-propagate`** — an error-handling behavior that rolls back any in-progress transaction and rethrows the error outward, so the owning scope or flow is considered failed and the caller observes failure.

- **`on-error-continue`** — an error-handling behavior that treats the owning scope as having completed successfully; execution resumes after the scope using the handler's payload, and the caller observes success.

- **Try scope** — a scope that bounds error detection and handling around a specific subset of processors, so a handler responds only to failures raised by processors inside that boundary rather than anywhere in the whole flow.

- **Until Successful** — an in-flow retry scope that re-executes its enclosed processors on error, up to a configured count with a configured interval between attempts; it can retry any operation placed inside it, including business logic.

- **Reconnection strategy** — connector-level configuration that retries establishment of connectivity to whatever the connector talks to; it does not re-issue a business request that already left over a connection that later dropped.

- **Transient failure** — a failure likely to succeed if the same operation is attempted again (a momentary timeout, a temporary unavailability), as opposed to a permanent failure that will fail identically on every retry (a validation error, a business-rule rejection).

- **Idempotency** — the design property that an operation, if performed more than once, produces the same real-world outcome as performing it once — the burden that at-least-once delivery and retries place on whoever receives the repeated request.

- **Idempotency key** — a stable identifier for one logical unit of work, derived from the operation's own identity (a natural ID already on the request, or a value the client supplies once and repeats unchanged on retry) rather than generated fresh on each attempt.

- **At-least-once delivery** — a delivery guarantee where a message or request may be delivered, and therefore processed, more than once; it is the reason idempotency is a design requirement rather than an edge case.

---

## Going deeper

**Read:**

- Mule's own documentation on error handlers and the try scope is the primary reference for exact matching syntax and available handler configuration — read it alongside this lesson rather than instead of it, since syntax details evolve and this lesson deliberately stays at the level of the underlying decision rather than exact configuration keys.
- Documentation on reconnection strategies for whichever connector you use most (HTTP, Database, or otherwise) — the general behavior described here (retries connectivity, not requests) is consistent, but exact configuration options vary by connector.
- General material on at-least-once versus exactly-once delivery semantics in messaging systems. Mule's retry and redelivery behavior is a specific instance of a very general distributed-systems problem, and understanding the general shape of it (a message queue, a webhook provider, an event bus — all of them can redeliver) makes the idempotency argument in this lesson feel inevitable rather than arbitrary.

**Practice:**

Take a flow you've built or reviewed recently that has more than one processor capable of failing. Fill out the Reliability Design Table from the "Produce the artifact" section above for it, row by row, before touching any configuration. Where you find a row that should be idempotent but currently isn't, write out — on paper, not in code yet — what the operation's identity is, where you'd remember it, and for how long. If you can't answer those three questions cleanly, that's the actual gap, not a missing retry annotation.

**Bridge to L08:**

This lesson treated reliability as a flow-internal concern: what happens when a processor fails, and how the flow itself responds. L08 moves the question outward — once a flow is reliable, who is allowed to call it at all, under what identity, at what rate, and how those constraints are enforced without touching the flow's own logic. Typed errors and try scopes govern what a flow does when something inside it breaks; policies govern what happens before a request ever reaches the flow's logic in the first place.

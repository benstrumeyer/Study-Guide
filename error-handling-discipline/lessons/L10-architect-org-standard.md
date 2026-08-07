# L10 — The Architect: An Error Handling Standard for the Org

## Intuition

Nine lessons ago you started with a single failure site: one function deciding whether to catch or throw. By L09 you were reasoning about sagas and dead-letter queues spanning a dozen services. Somewhere in that climb a quiet problem showed up: every team learned the same lessons independently, and independently arrived at *different* answers.

Team A wraps domain errors in `{ ok: false, error: {...} }`. Team B throws typed exceptions and lets the framework serialize them. Team C has no typed errors at all — everything is a `RuntimeException` with a string message, including the ones that are perfectly recoverable. Team D's circuit breaker trips after 3 failures; Team E's trips after 50. When an incident touches four services, the on-call engineer spends the first twenty minutes just learning which envelope shape, retry policy, and logging convention each one uses — before they can even start diagnosing.

This is the building-code problem. A single contractor can build a structurally sound house by instinct and experience. A city full of contractors, each with their own instincts, produces a skyline where nobody can predict which buildings will survive an earthquake. Building codes exist not because individual engineers are incompetent, but because *individual competence does not compose across an organization without a shared, written, enforced standard*.

L10 is the lesson where you stop being a careful individual engineer and start being the architect who writes the code the whole city builds to. The deliverable isn't cleverness — it's a document boring enough that a new hire can follow it without you in the room, opinionated enough that it actually changes what people build, and connected enough to review, alerting, and incident process that violating it has a visible cost.

## What's actually happening

Every prior lesson made a *local* decision: at this failure site, use this taxonomy, choose this envelope, translate at this boundary, contain blast radius this way. Those decisions were correct in isolation. The org-level problem is that "correct in isolation, times forty services owned by twelve teams" does not sum to "coherent system." Three specific failures happen at scale that never show up in a single-service tutorial:

**1. Taxonomy drift.** Every team's L01 exercise produces a taxonomy that's *locally* sound but *globally* incompatible. Team A's "recoverable" is Team B's "fatal." When Team A's service calls Team B's service and gets back an error, Team A has no principled way to know whether to retry, because Team B's classification was never shared. The fix isn't forcing every team to use identical code — it's a shared vocabulary for the four axes every taxonomy must answer (error vs. fault, expected vs. unexpected, recoverable vs. fatal, retryable vs. not), so that translating between two teams' taxonomies is a lookup, not an investigation.

**2. Envelope incompatibility.** By L03 each service has *an* envelope. At the org level, if there isn't *one* envelope (or a small, explicitly versioned family of them), every consumer of every API has to write bespoke error-parsing code, and every dashboard that aggregates errors across services either breaks or lies. The cost of envelope drift is invisible until someone tries to build a cross-service error dashboard or a shared alerting rule and discovers that `error.code`, `errorCode`, `code`, and `err_type` are all in play, meaning the same field, in the same company, in four different shapes.

**3. Policy without teeth.** A written standard that isn't in the review checklist, isn't in the linter, and isn't referenced in postmortems is a wiki page nobody reads after week one. The org-level job is not just to *write* the standard — it's to wire it into the three places engineers actually make decisions under pressure: the PR they're about to merge, the alert they're about to silence, and the postmortem they're about to file.

This is also where error handling stops being a coding-standards conversation and becomes a **reliability** conversation. Every fail-open/fail-closed choice (L06), every retry budget and circuit-breaker threshold (L08), every DLQ policy (L09) is *directly spending or protecting error budget*. An SRE org running SLOs has already decided how much unreliability the business will tolerate this quarter. The error handling standard is the mechanism by which that budget gets enforced at the code level — it's the contract between "what SLOs promise" and "what the code actually does when something breaks." A standard that isn't tied to error budgets and postmortems is aesthetic. A standard that is becomes load-bearing.

## The workflow

Rolling out an org-wide error handling standard is itself a project, not a memo. Here's the sequence that actually produces adoption instead of a dead wiki page.

**Step 1 — Audit before you author.**
Do not write the standard from a whiteboard. Instrument reality first:
- Grep every repo for `catch` / `except` blocks with empty or log-only bodies (candidate swallowed errors — L07).
- Sample 15-20 API error responses across services and diff their shapes. You will find 4-6 distinct envelope dialects in any org past ~10 services.
- Pull the last 6 months of postmortems and tag each one: was the root cause (a) an error that was swallowed, (b) a retry storm, (c) a fail-open decision that shouldn't have been, (d) a boundary translation gap, (e) something else entirely. This tag distribution tells you which lessons (L06, L07, L08 especially) are costing the business real incidents *right now*, which is your leverage for step 3.

**Step 2 — Draft the ADR, not a style guide.**
Write it as an Architecture Decision Record (see `design-docs-adrs`), not prose advice. An ADR has a fixed shape — Context, Decision, Consequences — and crucially it is *falsifiable*: a reviewer can point at a PR and say "this violates decision #4." A style guide invites debate; an accepted ADR is a decision the org already made. Scope it to exactly the surfaces covered in L01-L09: taxonomy, envelope, propagation ownership, boundary translation, fail-open/closed defaults, blast-radius defaults, retry/idempotency rules, and DLQ/poison-message handling for async paths.

**Step 3 — Socialize against the audit, not against opinion.**
Bring the draft to a review with tech leads from every team that owns a service boundary. Anchor every contested decision to audit evidence from step 1 ("6 of our last 14 postmortems trace to fail-open defaults with no review — decision #6 makes fail-closed the default for payment-adjacent calls"). Standards that are argued from principle lose to local preference. Standards argued from your own incident history win, because nobody wants to be the team whose postmortem is cited in the next one.

**Step 4 — Encode it in tooling, not just text.**
A standard enforced only by memory decays within two sprints. Turn as much of it as possible into things that fail the build or fail the PR automatically:
- A shared error-envelope type/schema (a package, not a paragraph) that services import.
- A lint rule that flags empty catch blocks and catch-and-log-only-then-swallow patterns.
- A service template / scaffold that ships with the taxonomy's base error classes already wired to the envelope and to structured logging.
- A schema validator in CI that checks outbound API error responses against the canonical envelope JSON Schema.

**Step 5 — Put it in the code review checklist.**
Not a separate document to remember — the *same* checklist reviewers already use for every PR touching error paths (see `code-review`). Section below is copy-pasteable.

**Step 6 — Wire it to error budgets and postmortems.**
Every SLO has an error budget. Add one field to your incident/postmortem template: "Which Error Handling Standard decision (if any) was violated, and by whom, and why?" This does two things: it makes the standard a living document (violations discovered in postmortems become RFC amendments, not just blame), and it makes the standard *matter to the business*, because error-budget burn is a number leadership already watches.

**Step 7 — Revisit on a cadence, not never.**
Quarterly review: pull the postmortem tags from step 1 again. If a decision keeps getting violated, either the decision is wrong (amend it) or the tooling isn't enforcing it (fix step 4). A standard with no revision loop calcifies and gets quietly ignored by every team that outgrows it.

## Produce the artifact

Below is the ADR itself — the artifact this lesson exists to teach you to write. It's intentionally complete enough to hand to a real team on day one of rollout.

```markdown
# ADR-014: Error Handling Standard

Status: Accepted
Date: 2026-07-01
Owners: Platform Architecture Guild
Supersedes: none
Review cadence: quarterly, next review 2026-10-01

## Context

Audit of 42 services across 12 teams (2026-Q2) found 6 distinct error
envelope shapes in production, 118 empty or log-only catch blocks, and
9 of the last 14 postmortems traced to one of: swallowed errors (4),
undocumented fail-open defaults (3), or retry storms without budgets
(2). Services cannot safely consume each other's errors without a
shared contract. This ADR establishes that contract.

## Decision

### 1. Taxonomy (see L01)

Every error MUST be classified along four axes at the point it is
first raised or caught:

| Axis           | Values                          | Who decides           |
|-----------------|----------------------------------|------------------------|
| Kind            | error \| exception \| fault      | the raiser             |
| Expectedness    | expected (domain) \| unexpected  | the raiser             |
| Disposition     | recoverable \| fatal              | the failure site (L02) |
| Retryability    | retryable \| not-retryable \| retryable-with-backoff | the raiser |

Domain/expected errors MUST use typed error classes, never bare
strings or generic exceptions. Unexpected errors (bugs, faults) MUST
propagate to a top-level boundary handler — they are NEVER caught and
silently downgraded to a domain error.

### 2. Canonical error envelope

All service boundaries (HTTP, gRPC, async message payloads) MUST
return errors in this shape. This is the ONE envelope for the org;
there is no per-team variant.

    {
      "error": {
        "code": "ORDER_ALREADY_SHIPPED",       // stable, machine-readable, namespaced
        "message": "Order 8831 cannot be cancelled after shipment.",
        "kind": "expected",                     // expected | unexpected | fault
        "retryable": false,
        "http_status": 409,
        "trace_id": "3f1a2b...",
        "cause_chain": [
          { "code": "SHIPMENT_LOCKED", "source": "fulfillment-svc" }
        ],
        "metadata": {
          "order_id": "8831",
          "shipped_at": "2026-06-30T14:02:00Z"
        }
      }
    }

Rules:
- `code` is namespaced per-domain, UPPER_SNAKE_CASE, stable across
  versions (breaking a `code` is a breaking API change).
- `cause_chain` preserves the original internal cause for
  observability; it is NEVER shown to end users, only to
  callers/logs/tracing (see boundary translation, below).
- `metadata` is structured and typed per `code` — no free-text
  dumping of internal state.
- Unexpected errors and faults return a generic `code` (e.g.
  `INTERNAL_ERROR`) with no internal detail leaked externally, full
  detail preserved in server-side logs keyed by `trace_id`.

### 3. Propagation ownership (see L04)

A `catch` block MUST do one of exactly two things:
  (a) handle — translate, log with context, and return/raise a new
      typed error appropriate to this layer, or
  (b) not exist — let it propagate un-caught.
A catch block that logs and continues without re-raising or returning
an error is a standard violation, full stop (see L07).

### 4. Boundary translation (see L05)

| Boundary                         | Rule                                                              |
|-----------------------------------|--------------------------------------------------------------------|
| Internal service -> internal service | Full canonical envelope, full cause_chain retained                |
| Internal -> external/public API   | Canonical envelope, cause_chain stripped, code allow-listed        |
| External vendor -> internal        | MUST be translated into our taxonomy at the client adapter; vendor error shapes never leak past the adapter |
| Internal -> async message          | Canonical envelope embedded in message metadata; poison-message rules apply (L09) |

### 5. Fail-open vs. fail-closed defaults (see L06)

| Dependency class                        | Default   | Override requires          |
|-------------------------------------------|-----------|------------------------------|
| Payments, auth, entitlement checks         | Fail-closed | Written sign-off from Security + Platform Guild |
| Recommendations, personalization, non-critical enrichment | Fail-open | None — document in service README |
| Feature flags / config                     | Fail-open to last-known-good cached value | None |

Silence is not a default. Every dependency call MUST have an explicit
fail-open/fail-closed annotation in code (`// FAIL_CLOSED: payment
authorization` or equivalent) so it is greppable and reviewable.

### 6. Blast radius defaults (see L08)

| Setting              | Default                              | Notes                              |
|------------------------|----------------------------------------|--------------------------------------|
| Per-call timeout        | p99 of dependency + 20%, capped at 3s  | Measured, not guessed                |
| Circuit breaker threshold | 5 failures / 10s rolling window       | Trips to open, half-open after 30s   |
| Retry budget             | Max 2 retries, exponential backoff + jitter, only for `retryable: true` | Never retry non-idempotent calls without an idempotency key |
| Bulkhead                | Separate connection pool per downstream dependency | No shared pool across unrelated dependencies |

### 7. Async / distributed partial failure (see L09)

- Every consumer MUST implement a dead-letter queue; there is no
  "just drop it" path.
- Messages MUST be retried with the standard retry budget (above)
  before landing in the DLQ.
- Poison messages (repeatedly failing, same payload) MUST alert,
  not just accumulate silently.
- Sagas spanning >2 services MUST define compensating actions for
  every step at design time, reviewed under this ADR.

## Code review checklist (attach to PR template)

- [ ] Every `catch`/`except` either re-raises, returns a typed error, or is deleted.
- [ ] No bare strings thrown; domain errors use typed classes from the taxonomy.
- [ ] Errors crossing a service boundary use the canonical envelope.
- [ ] `cause_chain` / internal detail is stripped before crossing into a public/external response.
- [ ] Every external dependency call has an explicit fail-open/fail-closed annotation.
- [ ] Timeouts, retry budgets, and circuit breakers are set (not left at library defaults) for new external calls.
- [ ] Retries on non-idempotent operations use an idempotency key.
- [ ] Async consumers have a DLQ and poison-message alerting wired.
- [ ] New error `code`s are namespaced and added to the shared registry (not ad hoc).

## Consequences

Positive: cross-service error dashboards become possible; on-call
engineers reason about unfamiliar services in minutes, not hours;
postmortems can cite a specific violated decision instead of "process
failure."

Negative: existing 42 services need a migration path (see rollout
plan, tracked separately); the canonical envelope adds ~200 bytes to
error responses; teams lose some local flexibility in envelope shape.

## Linkage to error budgets and SLOs

Fail-open decisions on payment-adjacent paths (Section 5) directly
consume error budget as defined in each service's SLO. Any fail-open
override request MUST include the error-budget impact estimate.
Postmortem template field 7 ("Standard decision violated, if any")
feeds this ADR's quarterly review.
```

Adapt the tables to your own dependency inventory and measured latencies — the *shape* of the document is what makes it reusable, not the specific numbers above.

## Pitfalls

**Standard as shelfware.** The ADR gets accepted, announced in a Slack channel, and then never enforced. Six months later nobody remembers it exists. Fix: step 4 and step 5 above — tooling and checklist, not memory. If a decision can't be checked by a linter or a reviewer in under a minute, it will not be followed under deadline pressure.

**Big-bang migration with no shim.** Mandating "every service adopts the new envelope by next sprint" breaks every existing consumer simultaneously. Ship a translation shim at the gateway/BFF layer that converts legacy envelopes to canonical ones for a deprecation window, and migrate producers on their own schedule.

**Forcing the internal envelope onto external partners.** A canonical *internal* envelope is not automatically your public API contract. External consumers (partners, third-party integrators) need their own versioned, backward-compatible public error contract — translate at that specific boundary (L05) rather than leaking internal `code` churn into contracts you don't fully control.

**No owner, no revision loop.** An ADR with no named owner and no review cadence goes stale the first time the org adds a new class of dependency (e.g., first async/event-driven service in a previously all-synchronous shop) that the original document didn't anticipate. Name an owner (a guild, not a person who'll leave) and put a review date in the header.

**Checklist theater.** Reviewers check the box without actually reading the diff for it — especially "no bare strings thrown," which is tedious to verify by eye. This is exactly the item to automate first (a lint rule), because it's the one humans skip under time pressure.

**Postmortems that don't cite the standard.** If your postmortem template doesn't have a field asking "which decision in ADR-014 was violated," the feedback loop from incidents back into the standard never closes, and the same failure mode recurs in a different service six months later.

**One-size-fits-all blast-radius numbers.** Copying the same timeout/retry-budget numbers to every dependency regardless of its actual latency profile either causes false-positive circuit trips (numbers too tight for a slow-but-fine dependency) or lets a genuinely broken dependency keep taking traffic far too long (numbers too loose). Defaults should be measured per dependency class, not copy-pasted uniformly.

**Treating this as a code-style problem instead of a reliability problem.** If the rollout is owned by a styling/linting team with no connection to SRE, error-budget, and incident-review processes, the standard stays cosmetic. It has to be co-owned with whoever owns SLOs and postmortems, or Section 5/6 of the ADR above are just numbers nobody enforces when it actually matters.

## Terms used

- **ADR (Architecture Decision Record):** A short, dated document capturing a specific decision, its context, and its consequences — accepted once, revised deliberately, not endlessly re-litigated. See `design-docs-adrs`.
- **Error budget:** The amount of unreliability an SLO permits before it's considered breached; every fail-open choice and every retry spends from it. See `slos-and-alerting`.
- **SLO (Service Level Objective):** The target reliability number (e.g., 99.9% success) that error budgets are measured against.
- **Postmortem:** The written record of an incident's cause and remediation; the feedback mechanism that should reference this standard by decision number. See `incident-response`.
- **Blast radius:** How far a single failure's impact spreads before something contains it — bounded by timeouts, bulkheads, and circuit breakers (L08).
- **Canonical envelope:** The one shared error-response shape every service boundary in the org emits, so consumers parse errors identically everywhere (L03).
- **Boundary translation:** The deliberate re-shaping of an error as it crosses from one trust/ownership domain into another — internal to external, vendor to internal, sync to async (L05).
- **Taxonomy:** The shared vocabulary classifying errors by kind, expectedness, disposition, and retryability, so two teams' classifications are mutually intelligible (L01).
- **Fail-open / fail-closed:** The safe-default choice made at a failure site under uncertainty — proceed degraded, or refuse (L06).
- **DLQ (dead-letter queue) / poison message:** Where repeatedly-failing async messages land instead of being silently dropped or retried forever (L09).
- **Bulkhead / circuit breaker:** Isolation mechanisms — separate resource pools, and a switch that stops calling a failing dependency — that bound blast radius (L08).

## Going deeper

Sibling lessons in this guide:
- [L01 Naming the Beast: A Taxonomy of Errors](./L01-taxonomy-of-errors.md)
- [L02 The Decision at the Failure Site](./L02-decision-at-failure-site.md)
- [L03 Designing the Error Envelope](./L03-error-envelope-design.md)
- [L04 Propagate or Handle: The Rule for Every Catch Block](./L04-propagate-or-handle.md)
- [L05 Boundaries Are Where Errors Change Shape](./L05-boundary-translation.md)
- [L06 Choosing the Safe Default: Fail-Closed vs Fail-Open](./L06-fail-closed-vs-fail-open.md)
- [L07 No Error Dies Silently](./L07-no-error-dies-silently.md)
- [L08 Containing the Blast Radius](./L08-containing-blast-radius.md)
- [L09 Partial Failure in a Distributed World](./L09-partial-failure-distributed.md)

Related corpus guides:
- `../design-docs-adrs/_index.md` — how to write and ratify an ADR properly.
- `../code-review/_index.md` — folding standards into the PR process so they're enforced, not aspirational.
- `../slos-and-alerting/_index.md` — the error-budget mechanics this standard's fail-open/closed decisions spend against.
- `../sre-reliability-engineering/_index.md` — the broader discipline this standard is one artifact within.
- `../incident-response/_index.md` — closing the loop from postmortem back into the standard.
- `../engineering-safely/_index.md` — the wider safe-systems mindset this lesson is a specific application of.
- `../distributed-systems/_index.md` and `../microservices/_index.md` — why boundary translation and blast radius matter more as service count grows.
- `../message-queues/_index.md` — DLQ and poison-message mechanics referenced in Section 7.
- `../api-design/_index.md` and `../rest/_index.md` — how the canonical envelope should surface in public API contracts.
- `../owasp-top-10/_index.md` and `../threat-modeling/_index.md` — why cause_chain and internal detail must be stripped at external boundaries (information disclosure).
- `../domain-driven-design/_index.md` — grounding the taxonomy's "expected/domain error" category in your actual domain model, not just HTTP status codes.
- `../opentelemetry/_index.md` and `../sentry/_index.md` — the observability plumbing that makes "no error dies silently" (L07) actually true in production, and that ties `trace_id` in the envelope back to a real trace.
- `../concurrency/_index.md` and `../systems-thinking/_index.md` — for the deeper mechanics behind why local-optimal decisions don't compose into global-optimal systems without an explicit standard.

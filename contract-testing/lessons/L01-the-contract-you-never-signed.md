# L01 — The Contract You Never Signed

## Intuition

You have never signed a contract with the `orders-api` team. Nobody sat down with `checkout-web`'s engineers and `orders-api`'s engineers in a room and negotiated terms. And yet a contract exists — a real one, enforceable in the sense that breaking it will page someone at 2am. It was formed the moment `checkout-web` sent its first `GET /v1/orders/{id}` request and parsed the response. From that instant on, whatever `checkout-web` reads out of that response — every field, every status code, every header, every assumption about ordering or timing — is a term of the deal, whether or not anyone wrote it down.

This is the single idea this whole guide is built on, so get it exactly right before moving anywhere else: **the contract is defined by what a real consumer depends on, not by what the provider intended to offer.** A provider team can publish a beautiful OpenAPI spec, mark half the fields "internal, do not use," and still be bound by a contract they never agreed to — because some consumer, somewhere, is depending on the field they marked internal. Provider intent is a wish. Consumer dependency is the contract.

The corollary is uncomfortable: you cannot know what your API's contract is by reading your own code or your own docs. You can only know it by reading the consumers. This is the opposite of how most engineers think about API design — provider-first, "here's what I built, here's the doc, go use it." Contract testing starts from the other end: "here's what is actually being used; that's the thing I'm not allowed to break."

Two services that talk to each other over a wire, a queue, or a shared database are married whether they filed paperwork or not. This lesson is about learning to see the marriage — to look at an integration point everyone treats as "just an HTTP call" and recognize it as a set of binding, if unwritten, promises.

Why does this matter at a staff level and not just as a testing technicality? Because the cost of missing an implicit contract doesn't show up where you're looking. It shows up as an incident three weeks after a "safe, fully-tested" deploy, traced back through a support ticket, a stack trace in a service nobody remembered depends on yours, and a git blame that lands on a PR titled "cleanup: remove unused-looking field." The fix at that point is a hotfix and a postmortem. The fix at *this* point — before the change ships — is one afternoon spent reading a consumer's code. Contract testing as a discipline exists because "read the consumer's code before you change the provider" doesn't scale past a handful of services and a handful of engineers who all sit near each other; everything from L02 onward is about preserving this lesson's habit of mind once that stops being true.

## What's actually happening

Every time service A calls service B, three things happen simultaneously, and only one of them is usually visible:

1. **A wire event happens.** A request goes out, a response comes back (or a message is published and, at some later point, consumed). This is the part everyone sees in logs and traces.
2. **A shape is exchanged.** JSON, protobuf, whatever — some structured data crosses the boundary. This is the part that shows up in an API spec, if one exists.
3. **An agreement is exercised.** The consumer's code does something specific with what it received: branches on a status code, reads a field into a variable, checks a header, assumes an array is non-empty, assumes a POST is safe to retry. This is the part that is almost never written down anywhere, and it's the actual contract.

Most teams think "the contract" is item 2 — the schema. It isn't. The schema is an *artifact that describes* part of the contract (more on that gap in L04). The contract itself is item 3: the specific, load-bearing ways a specific consumer's code depends on the provider's behavior. Two consumers hitting the identical endpoint can have *different* contracts with the same provider, because they depend on different subsets of the response. `checkout-web` might depend on `items[0]` being the primary SKU; a `warehouse-service` consumer of the same endpoint might not care about item order at all but depends on `total_cents` being an integer, not a float, because it feeds a ledger that cannot tolerate floating-point drift.

This reframes what "breaking" means. A change is breaking not by some abstract semver rule but *relative to a specific consumer's actual reliance*. Removing a field nobody reads is not breaking, even though it "changes the schema." Adding a new required field to a request body silently *is* breaking, even though it "only adds." Reordering an array that has never had a documented ordering guarantee can still be breaking, if a consumer built logic on the order that happened to hold in practice. Whether the provider *meant* for the order to be relied upon is irrelevant — Hyrum's Law: given enough users of an API, every observable behavior of the system will be depended on by somebody, whether or not it's part of the contract.

The gap between "what's in the written spec" and "what a consumer actually depends on" is where almost every production incident from an API change originates. It's rarely the documented, obvious contract that breaks. It's the undocumented header a consumer keys off for de-duplication, the `null` vs. omitted distinction nobody thought was meaningful, the status code that used to only ever be `404` and now can also be `410`. This lesson is about training yourself to go find that gap *before* it finds you — by reading the consumer's actual code, not the provider's stated intentions.

**Three ways to source the same inventory, in order of preference:**

| Method | What it captures | What it misses | When to use it |
|---|---|---|---|
| Static read of consumer source | Every field/status/header/behavior the code *could* exercise, including rare error branches | Nothing about frequency — a dead code path shows up with the same weight as a hot one | Default choice; what this lesson teaches |
| Runtime/log tracing of field access (log every key read off a response object in a staging run) | What the code *actually* touches during real traffic, weighted by how often | Rare branches (a once-a-quarter refund flow) may never fire during the observation window | Confirming a static read didn't miss a dynamically-constructed access (`body[someVar]`) |
| Captured production traffic (record real request/response pairs over a window) | The actual shapes flowing across the wire today, useful for spotting fields that are always empty or always the same value | Says nothing about which of those shapes the consumer's code depends on — traffic capture shows what *was sent*, not what was *read* | Sanity-checking whether a field flagged as "relied on" ever actually varies, or whether a "required" field is silently always present |

Static reading of the actual call site is the primary method for the artifact in this lesson because it's the only one of the three that tells you what the code *will* do on inputs it hasn't seen yet — which is exactly the question a breaking-change decision needs answered. The other two are useful correctness checks, not substitutes.

## The workflow

This is a repeatable process for surfacing the implicit contract at one real integration point. Do this once, by hand, before you touch any contract-testing tooling — the tooling in later lessons automates exactly this activity, and it will make no sense until you've done it manually and felt how much lives outside the spec.

1. **Pick one integration point, narrowly.** Not "the orders API" — one endpoint (or one topic), and one specific consumer of it. "`GET /v1/orders/{id}` as called by `checkout-web`" is a scope. "Everything `orders-api` exposes" is not a scope, it's a project.

2. **Find the written spec, if one exists.** Pull the OpenAPI/protobuf/GraphQL SDL definition, or the hand-written docs page. Read it once and note what it claims: field names, types, required/optional, enum values, status codes, described error semantics. This is your baseline — the *documented* contract.

3. **Go to the consumer's repository and find the actual call site.** Not a wrapper, not a mock, not a test fixture — the real code path that fires in production. grep for the endpoint path or the client method that calls it.

4. **Read outward from the call site and log every dependency you find.** Concretely, look for:
   - Every field the response is destructured into or accessed by key.
   - Every status code branched on, including the `else`/default branch (what happens on a code nobody anticipated?).
   - Every header read, including ones that look like internal plumbing (rate-limit counters, idempotency markers, feature-flag hints).
   - Behavioral assumptions: retry logic and what it assumes about idempotency/safety, timeout values and what they assume about provider latency, ordering assumptions on arrays, whether `null` and "field absent" are handled the same way or differently, whether an empty array and a missing array are handled the same way.
   - Anything parsed out of a string that "shouldn't" be structured data — error messages matched with a regex, IDs whose format is assumed (UUID vs. incrementing int), timestamps whose precision or timezone is assumed.

5. **Cross-reference every dependency against the written spec from step 2.** For each one, mark: fully documented, partially documented (e.g., field is documented but its "required-ness" as *actually relied on* isn't), or undocumented (nothing in the spec mentions it at all).

6. **Write the inventory.** Turn steps 4–5 into a structured document — the artifact for this lesson. This is not busywork; it's the thing that gets handed to the provider team, or turned into the first consumer-driven contract test in L05.

7. **Flag, don't fix.** The point of this lesson is inventory, not remediation. You are not yet deciding whether the undocumented dependencies are "allowed" — you're making them visible. Decisions about what's safe to change come in L02 once you have a taxonomy; decisions about formalizing this into an enforced spec come in L05–L06.

## Produce the artifact

The artifact is a **contract inventory document** for one real integration point, built entirely from reading consumer code — never from provider docs as the source of truth (docs are cross-referenced, not trusted). Below is a worked example end to end, followed by the reusable template.

**Scope:** `GET /v1/orders/{orderId}` as called by `checkout-web`.

**Step 2 — the written spec** (excerpt of what `orders-api`'s OpenAPI doc actually declares):

```yaml
/v1/orders/{orderId}:
  get:
    responses:
      '200':
        content:
          application/json:
            schema:
              type: object
              properties:
                id: { type: string }
                status: { type: string, enum: [pending, paid, shipped, cancelled] }
                total_cents: { type: integer }
                customer_id: { type: string }
                items:
                  type: array
                  items:
                    type: object
                    properties:
                      sku: { type: string }
                      qty: { type: integer }
                discount_cents: { type: integer, nullable: true }
              required: [id, status, total_cents, customer_id, items]
      '404':
        description: Order not found
```

**Step 3–4 — the actual consumer code** (`checkout-web/src/orders/orderSummary.ts`):

```ts
async function loadOrderSummary(orderId: string) {
  const res = await fetchWithRetry(`/v1/orders/${orderId}`, { retries: 3 });

  if (res.status === 404) return { kind: "not-found" };
  if (res.status === 409) return { kind: "conflict" }; // "someone else modified this order"
  if (!res.ok) return { kind: "unknown-error" };        // 402, 410, 500, etc. all land here

  const replayed = res.headers.get("Idempotency-Replayed") === "true";
  if (!replayed) analytics.track("order_summary_viewed"); // avoid double-counting on retries

  const body = await res.json();

  const primarySku = body.items[0].sku;      // assumes items is non-empty AND ordered
  const hasDiscount = body.discount_cents != null; // undefined -> no discount; explicit null -> CRASH below
  const discountLabel = hasDiscount ? formatCents(body.discount_cents) : null; // NaN if discount_cents is null

  const totalDollars = body.total_cents / 100;  // assumes integer cents, not a float

  return { kind: "ok", status: body.status, primarySku, discountLabel, totalDollars };
}
```

**Step 5–6 — the inventory**, cross-referenced against the spec above:

| # | Element | Type | What `checkout-web` actually relies on | Source (file:line) | In written spec? | Risk if this changes |
|---|---|---|---|---|---|---|
| 1 | `status` values | field / enum | Exact strings `pending/paid/shipped/cancelled`, used directly as UI state | orderSummary.ts:14 | Yes (enum documented) | New enum value falls into no matching UI branch — silent blank state |
| 2 | `total_cents` | field / type | Must be integer cents; divided by 100 for display | orderSummary.ts:17 | Yes (type: integer) | Provider switching to a float or to dollars silently corrupts every price shown |
| 3 | `items[0]` | field / **ordering** | First element treated as the "primary" item for upsell logic | orderSummary.ts:12 | **No** — array ordering is never asserted anywhere in the spec | Reordering items (e.g., to sort by SKU) silently changes which item is "primary" |
| 4 | `items` non-empty | behavior | Code assumes `items.length >= 1`; no empty-array guard | orderSummary.ts:12 | Partial — `items` is required, but emptiness isn't addressed | Empty-items order (e.g., fully-refunded order) throws at runtime |
| 5 | `discount_cents` null vs. absent | field / semantics | Absent → treated as "no discount." Explicit `null` → passes the `!= null` check incorrectly in one branch, `formatCents(null)` produces `NaN`, rendered to the UI | orderSummary.ts:15–16 | Partial — spec says `nullable: true` but doesn't say the *app* handles null differently from absent | Provider "helpfully" sending explicit `null` instead of omitting the field breaks the UI |
| 6 | HTTP `409` | status code | Mapped specifically to a "conflict" UX message | orderSummary.ts:10 | **No** — 409 isn't in the spec's response list at all | If provider stops sending 409 (e.g., switches conflict handling to a 200 with a flag), this UX path silently goes dead |
| 7 | Any non-200/404/409 status | status code / default branch | Everything else (402, 410, 429, 500…) collapses into one generic `"unknown-error"` | orderSummary.ts:11 | N/A by definition | A new, more specific status the provider adds (e.g., `410 Gone` for expired orders) gets no dedicated handling — user sees a generic error instead of "this order expired" |
| 8 | `Idempotency-Replayed` header | header | Read to suppress a duplicate analytics event on retry | orderSummary.ts:9 | **No — not in the spec at all.** Undiscovered by anyone who only reads the docs | Renaming or removing this header silently double-counts analytics events on every retried request |
| 9 | Retry safety | behavior | `fetchWithRetry` retries this `GET` up to 3× on 5xx, assuming the call is safe to repeat | orderSummary.ts:2 | Implicit — GET is conventionally idempotent, but nothing states the provider guarantees consistent reads under retry | If the provider's read path has any read-your-own-write inconsistency, retries can return stale data mid-transition |

**How to build this table for your own integration point:**

1. Columns are fixed: Element, Type (field / status code / header / behavior), what the consumer relies on (in your own words, not the spec's), exact source location, spec coverage (Yes / Partial / No), and risk if changed.
2. Every row must trace to a line of consumer code you actually read — not to a memory of "I think we use that field." If you can't point to the line, it doesn't go in the inventory yet.
3. Sort or flag the "No"/"Partial" rows separately — that's the deliverable's headline. A reviewer should be able to scan just those rows and see every place this consumer depends on something the provider has never promised.
4. Do this per-consumer. If three services call the same endpoint, you get three inventories (or three columns in one table) — they will not be identical, and the differences are exactly why "the contract" isn't singular per endpoint.
5. Timestamp it. This is a snapshot of consumer behavior on a specific date against a specific commit of the consumer's code — it goes stale the moment either side ships. (L05 and L08 cover how to stop re-doing this by hand.)

**Definition of done for the inventory.** Before you call it finished, check it against these:

- [ ] Every row cites a specific file and line in the consumer's repo — no row sourced from memory, from the provider's docs, or from "I'm pretty sure we use that."
- [ ] The default/catch-all branch (if one exists) has its own row — silence there is itself a dependency ("nothing outside my known set arrives"), not an absence of one.
- [ ] Every field access has been checked for how `null` is handled versus how an absent key is handled, even if they turn out to behave the same.
- [ ] Every array access has been checked for an ordering or non-emptiness assumption, even if none exists.
- [ ] Every header read (not just the ones that look meaningful) has a row, including anything that looks like internal plumbing.
- [ ] Retry, timeout, and idempotency assumptions are captured as behavior rows, not skipped because they're not "fields."
- [ ] Each row's "in written spec?" column has actually been checked against the spec text, not assumed.
- [ ] The inventory is scoped to one consumer — if a second consumer of the same endpoint exists, it gets its own pass, not a merged guess.

**Why "per consumer" isn't optional — a second, contrasting example.** Point 4 of the workflow above insists you scope the inventory to one consumer at a time. Here's why that's load-bearing and not just process hygiene. Take the same `GET /v1/orders/{orderId}` endpoint, but now inventory `warehouse-service`, a batch job that reconciles shipped orders against inventory counts overnight:

```python
def reconcile_order(order_id: str):
    resp = orders_client.get(f"/v1/orders/{order_id}")
    if resp.status_code == 404:
        mark_as_deleted_upstream(order_id)
        return
    resp.raise_for_status()  # anything else 4xx/5xx -> hard crash, job halts entirely

    body = resp.json()
    if body["status"] not in ("shipped", "cancelled"):
        return  # not yet actionable, skip silently

    ledger_amount = body["total_cents"] - body.get("discount_cents", 0)  # absent -> 0, via .get default
    reconcile_ledger(order_id, ledger_amount)
    # items[] and its ordering are never touched anywhere in this function
```

Two consumers of the identical endpoint, two different implicit contracts. `warehouse-service` doesn't care about `items` ordering at all — row 3 from the `checkout-web` table simply doesn't exist here. But it has a dependency `checkout-web` doesn't: any status code outside its known set is fatal to the whole batch job (`raise_for_status()` throws, unhandled, and the job halts), where `checkout-web`'s equivalent gap just shows a degraded UI to one user. And it correctly handles `discount_cents` being absent (via `.get(..., 0)`) in a way `checkout-web` does not — but nobody has verified it handles `discount_cents` being explicit `null`, which would silently subtract `None` from an int and crash Python at runtime just as surely as row 5 crashed the frontend, just via a different mechanism.

This is the entire point: a change that is perfectly safe for `checkout-web` (say, always sending `discount_cents: null` instead of omitting it when there's no discount) can be catastrophic for `warehouse-service`, and vice versa. There is no single "the contract for this endpoint" to check against — there is a contract per consumer, and a change is only non-breaking if it respects all of them.

## Pitfalls

**The docs-as-contract fallacy.** Trusting the OpenAPI spec as ground truth and skipping the consumer-code read entirely. Rows 3, 6, and 8 above don't exist in the spec. If you'd only read the docs, you would have shipped a "safe, documented, backward-compatible" change that broke three things.

**The provider-intent trap.** "That header is just internal debugging cruft, consumers shouldn't be relying on it" is a true statement about intent and an irrelevant one about reality. If row 8's header gets renamed in a "harmless internal cleanup" PR, `checkout-web` double-fires analytics events in production. Intent doesn't ship; behavior does.

**Null vs. absent, treated as the same thing.** JSON has two ways to say "no value" and most consumer code only correctly handles one of them. `nullable: true` in a schema tells you almost nothing about how the consumer actually branches on it — you have to read the branch.

**The unhandled-status-code black hole.** Any consumer with a catch-all "else" branch on HTTP status has an invisible contract: "no status code outside this known set will ever arrive." Every new status code the provider adds is a breaking change to that consumer, even though REST convention says adding a more specific status code is usually safe. It's only safe for consumers that were built to expect it.

**Sampling one consumer and calling it "the" contract.** There is no single contract for an endpoint — there's one implicit contract per consumer, and they can conflict (one consumer wants a field always present, another has no opinion, a third breaks if it's ever present). An inventory for `checkout-web` says nothing about `warehouse-service`'s reliance on the same endpoint. Don't generalize past what you actually read.

**Treating "not in the spec" as "not real."** The gut reaction to finding an undocumented dependency (row 3, ordering) is to say the consumer is "wrong" to rely on it. Maybe — that's a conversation to have — but until that conversation happens and something changes, it is a live, breakable dependency in production. The inventory's job is to make it visible, not to adjudicate whose fault it is.

**Confusing a snapshot with a system.** Doing this exercise once by hand for one endpoint is the right *first* move, but it does not scale and it does not stay accurate. The moment `checkout-web`'s code changes, this table is stale. That's the seam the rest of this guide exists to close — from a taxonomy for judging changes (L02), to automatically-generated, always-current versions of exactly this table sourced from real consumer test runs instead of a human reading code (L05), verified against the real provider in CI (L06).

**Reading a wrapper or SDK instead of the call site.** Many consumers don't call the provider directly — they go through a generated client, an internal SDK, or a thin HTTP wrapper library. Reading the wrapper's type definitions tells you what's *possible* to access, not what the calling code *actually* accesses. The inventory has to trace through to the real business-logic call site (`orderSummary.ts`, not the generated `OrdersApiClient`), or it will overcount dependencies that don't exist and miss ones hidden behind destructuring or spread operators a few layers up.

**Treating "we tested it manually and it looked fine" as equivalent to the inventory.** A manual smoke test exercises one code path with one set of inputs — it will not surface the default-branch dependency (row 7) or the null-vs-absent dependency (row 5) unless the tester happens to construct exactly the input that triggers them. The inventory is valuable precisely because it's built by reading every branch, not by observing one run.

## Terms used

- **Provider (producer)** — the service that exposes an API, publishes events, or otherwise offers behavior for others to depend on.
- **Consumer** — any service, client, or code path that calls a provider and depends on some part of its shape or behavior.
- **Implicit contract** — the full set of a consumer's actual dependencies on a provider's shape and behavior, whether or not any of it is written down.
- **Written spec** — the documented artifact (OpenAPI, protobuf, GraphQL SDL, hand-written docs) that describes some subset of the implicit contract from the provider's point of view.
- **Coverage gap** — a dependency a consumer actually has that the written spec does not mention at all, or mentions incompletely (e.g., a field's *type* is documented but a downstream assumption about its *ordering* or *nullability semantics* isn't).
- **Breaking change** (working definition for this lesson; full taxonomy in L02) — any change to a provider's shape or behavior that violates a dependency a real consumer's code has on it, regardless of whether the change looks "safe" against the written spec.
- **Hyrum's Law** — with enough consumers, every observable behavior of a system (documented or not) will eventually be depended upon by someone.
- **Default/catch-all branch** — the code path a consumer falls into when a response doesn't match any case it explicitly handles; a hidden contract in itself ("nothing outside my known set will ever arrive").
- **Null vs. absent** — the distinction between a JSON field being present with value `null` versus not appearing in the payload at all; frequently handled inconsistently by consumer code even when a schema treats both as "no value."
- **Contract inventory** — this lesson's artifact: a per-consumer, per-integration-point document listing every field, status code, header, and behavior the consumer's real code depends on, sourced from reading that code, cross-referenced against the written spec.
- **Call site** — the actual line(s) of consumer code that invoke the provider (directly or through a thin wrapper) and consume its response; the required source for an inventory, as opposed to a type definition, SDK signature, or the provider's own docs.
- **Tolerant reader** — a consumer implementation pattern (only reading the specific fields it needs, treating unknown fields/values as ignorable rather than fatal) that narrows the implicit contract on purpose; the opposite of what rows 3, 6, and 7 in the worked example show.

## Going deeper

Sibling lessons in this guide build directly on the inventory habit from this lesson:

- [L02 — Breaking vs. Non-Breaking: A Taxonomy for Change](./L02-breaking-vs-non-breaking-taxonomy.md) — turns the "risk if this changes" column above into a rigorous, reusable classification.
- [L03 — Compatibility Has Two Directions — And an Order to Deploy In](./L03-compatibility-two-directions-deploy-order.md) — what the inventory implies about deploy ordering between this provider and this consumer.
- [L04 — Schemas Are the Artifact, Not the Contract](./L04-schemas-are-the-artifact-not-the-contract.md) — a deeper look at exactly what the written spec in step 2 can and can't ever capture (rows 3, 6, 8 above are the "can't").
- [L05 — Consumer-Driven Contracts: Let the Consumer Write the Spec](./L05-consumer-driven-contracts.md) — automates this lesson's manual workflow: the inventory becomes a machine-checkable pact generated from consumer test code.
- [L06 — Provider Verification: Prove the Real Server Honors It](./L06-provider-verification.md) — closes the loop by running that generated pact against the real provider.
- [L07 — Where Contract Tests Live in the Test Topology](./L07-contract-tests-in-the-test-topology.md) — situates this inventory-driven check relative to unit, integration, and e2e tests.
- [L09 — Contracts Beyond Request/Response](./L09-contracts-beyond-request-response.md) — the same inventory exercise applied to an event/message boundary, where "the consumer" may not even be knowable in advance.
- [L10 — Architecting Contract Testing Across an Organization](./L10-org-wide-contract-governance.md) — what it looks like when every provider owns an inventory like this for every consumer, enforced by platform infrastructure instead of one engineer's afternoon.

Existing corpus guides worth cross-referencing:

- [../api-design/_index.md](../../api-design/_index.md) — designing the shape this lesson teaches you to read from the outside in.
- [../api-design-beyond-rest/_index.md](../../api-design-beyond-rest/_index.md) — the same implicit-contract problem shows up identically in GraphQL, gRPC, and RPC-style APIs.
- [../microservices/_index.md](../../microservices/_index.md) — why independently-deployed services produce this problem in the first place.
- [../distributed-systems/_index.md](../../distributed-systems/_index.md) — the deeper failure modes (partial failure, retries, idempotency) that showed up as "behavior" rows in the inventory above.
- [../testing-strategy/_index.md](../../testing-strategy/_index.md) and [../integration-e2e-testing/_index.md](../../integration-e2e-testing/_index.md) — where contract tests fit among other kinds of tests you already run.
- [../message-queues/_index.md](../../message-queues/_index.md) — background for L09's async version of this same exercise.
- [../domain-driven-design/_index.md](../../domain-driven-design/_index.md) — bounded contexts as the organizational reason implicit contracts form at team boundaries in the first place.

A concrete next step if you want to internalize this before reading L02: pick a real integration point in a codebase you have access to, and build the nine-row table above for it. You will almost certainly find at least one "No" in the spec-coverage column you didn't expect.

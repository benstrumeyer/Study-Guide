# API Design: Debugging at Staff Level

> Debugging an API is rarely about a crash — it's about a contract that lied. The bug is usually not "the code threw," it's "the response said one thing and did another," and the whole discipline is learning to read the gap between what the envelope claimed and what actually happened.

Most guides teach you to debug *code*. An API is different: the thing that breaks is the *contract* — the promise a caller built on — and the failure often shows up in a client you don't own, days after you shipped, with no stack trace anywhere. So API debugging leans less on the debugger and more on the wire: what did the request really carry, what did the response really say, and where did those two diverge from the promise. This playbook is the ordered set of moves a staff engineer makes to close that gap fast.

## How this layer fails

The characteristic failure modes here are specific to contracts, not to logic:

- **Status-code lies.** The response says `200` on a create (caller can't tell "created" from "here's data"), `200` on an error (caller never triggers its error path), or `500` on bad input (a client mistake masquerading as a server fault, so callers retry a request that will never succeed). The body and the status disagree.
- **Silent contract drift.** A field was renamed, removed, narrowed, or made newly-required, and the change shipped in place instead of behind a version boundary. Nothing errors on *your* side; a client crashes on `undefined` on *theirs*.
- **Duplicate side effects.** A POST succeeded but its response never reached the client (timeout, dropped connection); the client retried; without an idempotency key you now have two charges, two orders, two emails.
- **Pagination corruption.** Offset pagination under concurrent writes skips or doubles rows (the ghost-row bug) — no error, just a feed that's subtly wrong.
- **Fan-out explosions.** A GraphQL resolver or federated query plan issues one database call per nested item (N+1), fine on seed data and catastrophic on production volume.
- **Version translation bugs.** A v1 handler adapting old input into the canonical model mis-maps a split field (`name` → `firstName`/`lastName`), nulling data or writing the wrong shape into the shared store.
- **Quota misfires.** A fixed-window limiter lets a caller burst double the limit across a boundary; or the limiter fails *closed* when its store is down and takes the whole API offline.
- **Realtime delivery gaps.** An SSE/WebSocket client misses events during a reconnect it didn't replay; a webhook consumer is down and the producer's retries either give up or storm.
- **Async lifecycle rot.** An LRO job is stuck in `running` forever because its worker died, and clients poll it endlessly with no `failed` terminal state to release them.

Notice what's common: almost none of these throw. They're *semantic* failures — the contract behaves differently than it promised — which is exactly why they hide.

## The triage sequence — the first fifteen minutes

Work outside-in, from the observable envelope toward the code, because the envelope is where the contract lives and it's the cheapest thing to read.

1. **Read the status code family first.** It instantly partitions the problem. A `4xx` says "the client (allegedly) did something wrong" — suspect input, auth, versioning, or a mislabeled server fault. A `5xx` says "the server broke" — suspect a handler, a downstream dependency, or an unvalidated input that should have been a `4xx`. A `2xx` that's still "wrong" is the most dangerous case: the contract is lying, and you're hunting a semantic bug, not an exception. *Why first:* it costs one glance and eliminates whole categories.

2. **Reproduce the exact call by hand with `curl -i`, cutting the client out.** This splits "the contract is broken" from "the client is broken" — the single most important fork in API debugging. If curl reproduces the wrong envelope, the fault is server-side and you stay. If curl is clean, the bug is in the client, CORS, or serialization, and you switch to the Network panel. *Why second:* everything downstream depends on knowing which side of the wire owns the bug.

3. **Locate the request in the pipeline: gateway or service?** If the failing status could come from ingress (`422` style-lint, `429` quota, `401/403` auth), check the gateway logs — a request the service never saw was killed at the edge, and grepping the service logs will waste ten minutes finding nothing. *Why third:* once you know the fault is server-side, the next cut is *which* server layer, and ingress vs service is the biggest, cheapest split available.

4. **Only now open the handler.** By this point you know the failure class (status family), the responsible side (server vs client), and the layer (gateway vs service). You're opening code with a hypothesis, not spelunking.

The logic of the order is strictly cheapest-and-most-eliminating first: a glance at a status code, then one curl, then one log check, each halving the search space before you read a line of application code.

## Localizing the fault

Every bisection strategy here is about cutting the search space in half with a single decisive test:

- **Client vs contract:** replay the exact request with curl (or "Copy as cURL" from the Network panel). Clean curl → client bug; broken curl → contract bug. This is the master cut; make it first.
- **Gateway vs service:** hit the service directly, bypassing the gateway (from inside the network). Same failure → service owns it; failure disappears → the gateway rejected or reshaped the request.
- **Version A vs version B:** fire the identical logical request at `/v1` and `/v2` (or with each version header). If one shape is correct and the other isn't, the bug is in that version's translation layer, not the shared store.
- **Single item vs batch:** for a `207`/batch endpoint, submit each item alone. If every item passes solo but the batch fails, the bug is in the aggregation/partial-failure logic, not the per-item handler.
- **Deep vs shallow selection (GraphQL):** binary-search the query plan by pruning the selection set. Remove nested fields until the latency or error vanishes; the level where it disappears is the resolver doing the damage. This corners an N+1 to a specific edge.
- **One client vs all clients:** if only one caller is affected, suspect *their* scoping — a stale idempotency key, an old build sending a removed field, their own quota bucket — not a global contract break. If all clients broke at once, suspect a deploy: diff against the contract-test snapshot.

## The hard bugs

**The retry-storm duplicate (the lost-response bug).** A charge is created twice, but the logs show the client only "tried once" — because from the client's view the first response never arrived, so it retried, and both attempts succeeded server-side. This is a heisenbug of the *network*, not the code: it only manifests when a response is lost in flight, which you can't easily reproduce on a fast local network. Corner it by looking at the *result*, not the request count: is there an idempotency key on the operation, and did two distinct requests with the same key both do work? A staff engineer stops trying to reproduce the dropped packet and instead proves the idempotency contract directly — fire two identical keyed requests concurrently and confirm one is tagged replayed and the ledger moved once. If there's no key at all, you've found the bug: the operation was never retry-safe.

**The ghost-row pagination heisenbug.** A user reports "I saw the same item twice" or "an item vanished mid-scroll," and it's un-reproducible on demand — because it only happens when a row is inserted or deleted *while* someone is paging, and only under offset pagination where position is defined by arithmetic (`OFFSET k`) rather than content. Corner it by reproducing the *condition*, not the symptom: page with offset while inserting a row at the head between requests, and watch the boundary row skip or repeat. The fix is structural — cursor/keyset pagination anchored to real row values — not a patch to the offset math, which cannot be made correct under concurrent writes.

**The N+1 that only wakes up in prod.** A GraphQL or federated query is instant on seed data and grinds under load, because a resolver fires one database call per item at a nesting level and the cost is linear in a row count your test fixtures never reach. It hides because dev data is small. Corner it before prod by reading the *query plan* rather than the latency: a per-item fetch at a nesting level is the N+1 signature, visible on three rows. Under a live incident, prune the selection set to find the exploding level, then collapse it with a batching loader that coalesces the per-item calls into one batched query per tick.

**The clock-boundary quota burst.** A caller "exceeds" a limit that says it's holding, because a fixed-window counter resets on a sharp clock boundary — 100 requests in the last second of one window plus 100 in the first second of the next is 200 in two seconds, technically compliant. It's a *time* bug and looks like a limiter malfunction. Corner it by checking whether the window is fixed or trailing: if the burst always straddles a round clock second/minute, that's the boundary loophole, and the fix is a sliding window anchored to "now" rather than a fixed reset.

**The "works in curl, dies in the browser" CORS/expose-headers bug.** The server is provably correct under curl, yet the web client sees a `null` header or a blocked request — because the browser enforces CORS and header-exposure rules curl ignores. A custom header like `X-Total-Count` exists on the wire but is invisible to `fetch` unless the server lists it in `Access-Control-Expose-Headers`, and a real request can be blocked by a failed preflight the developer never notices. Corner it in the Network panel: look for the preflight `OPTIONS`, and check which response headers are actually exposed. The trap is that the server *is* right — the contract is complete but un-consumable by this client class.

## False trails

- **A `500` that's really a `400`.** An unvalidated bad input crashes deep in a handler and surfaces as a server error, sending you hunting a server bug when the real fix is edge validation that rejects the input as a client error up front. If a `5xx` correlates with a specific malformed payload, suspect a misclassified `4xx`.
- **"The API is slow" that's really the client's round-trips.** The server responds fast per call, but the client makes N sequential calls for related data (an under-fetching design) or polls an endpoint far too aggressively. The waterfall, not the server timing, tells the truth.
- **A CORS error in the console masking a real `5xx`.** The browser reports a CORS failure because the *error* response lacked CORS headers — but the underlying response was a `500`. Chasing the CORS config wastes the session; the actual bug is whatever made it `500`.
- **Intermittent `404`s after a successful write.** Looks like a routing or existence bug; is often a read-after-write hitting a replica that hasn't caught up (eventual consistency). The resource exists — you read the wrong copy.
- **`429`s blamed on the limiter.** The limiter is working perfectly; a client without backoff is hammering the endpoint and tripping it. The fix is client-side retry discipline (`Retry-After`, exponential backoff), not a looser limit.

The through-line: in this domain the *loudest* symptom (a `500`, a CORS banner, a slow page) is frequently a downstream echo of a quieter upstream cause (bad input, a missing header, chatty client design). Distrust the loud signal.

## When to stop debugging

Root cause is a luxury; a stable contract is the obligation. A staff engineer stops root-causing and stabilizes when the *contract is actively breaking clients* — not when the bug is fully understood. Concretely: mitigate first when a shipped breaking change is crashing live callers (a removed/renamed/narrowed field), when a duplicate-side-effect bug is producing real charges or orders, or when a limiter failing closed has taken the API down. In each case the correct move is to *restore the promise*, not to finish the investigation.

The mitigations, in rough order of reach-for: roll back the schema/version so the old contract returns; flip a feature flag to disable the new path; widen a narrowed type back to accept the old values; fail-open the non-critical dependency (quota) while keeping the critical one (validation) enforced. All of these buy back the contract in minutes, versus a root-cause fix that may take hours.

But you preserve evidence *while* you stabilize, because a rollback that destroys the reproduction leaves you blind to the next occurrence. Before rolling back: capture the offending request and response envelopes in full, the exact payload that triggered it, the trace/correlation ID (and the idempotency key and resolved version, if you logged them), and the schema-snapshot diff that shows what changed. Snapshot these first, mitigate second, root-cause third — with the evidence in hand and no customer bleeding. The discipline is that "make it stop" and "understand why" are separate phases, and a staff engineer never lets the second block the first.

## See also

- [Tools for this domain](./tools.md) — the instrument panel: curl, the Network panel, contract-test snapshots, trace IDs, and when to reach for each.
- [The full API Design course](./high-level-lesson.md) — the ten-level concept map this playbook debugs against (this guide has no separate `concepts.md`; the high-level lesson is its concepts spine).
- [Idempotency keys](./lessons/L04-idempotency-keys.md) — the mechanism behind the duplicate-side-effect and retry-storm bugs above.
- [Resource modeling & pagination](./lessons/L03-resource-modeling.md) — the offset-vs-cursor correctness gap behind the ghost-row heisenbug.
- [API design beyond REST](../api-design-beyond-rest/_index.md) — deeper on the gRPC/GraphQL/federation surfaces whose query-plan and N+1 failures appear here.
- [Rate limiting & quotas](../rate-limiting-and-quotas/_index.md) — the token-bucket and sliding-window internals behind the clock-boundary burst bug.
- [Webhooks](../webhooks/_index.md) — reliable outbound delivery, retries, and signature verification for the realtime-delivery failure mode.

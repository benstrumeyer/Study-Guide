# REST — Designing HTTP APIs: Debugging at Staff Level

> HTTP APIs fail in a small number of characteristic ways, and almost every one of them is diagnosable if you look at the layers in the right order. This is that order.

The good news about debugging HTTP is that the thing you're debugging is *text on a wire* — method, path, headers, status, body. The bad news is that between your application code and that wire sit a browser, a CORS policy, one or more caches, a load balancer, and a reverse proxy, each of which can silently rewrite the request or answer it before your code ever runs. Staff-level debugging in this domain is mostly about *disciplined layer isolation*: proving which of those layers the fault lives in, before you start reading application code. This page assumes the vocabulary in [./concepts.md](./concepts.md) and the instruments in [./tools.md](./tools.md).

---

## How this layer fails

The failure modes here are specific to HTTP APIs — not generic "the code is wrong." Learn to recognize them by shape:

- **The status code lies.** The single most common REST-specific failure: an endpoint returns `200 OK` with an error inside the body, or returns `404` for both "resource doesn't exist" and "you're not allowed to see it," or returns `500` for what is actually a `400` client mistake. Clients build retry logic, alerting, and caching on the status code — when it lies, everything downstream makes the wrong decision. A `200` with an error body means every cache and monitor thinks the call succeeded.

- **A layer answered before your code did.** A `304 Not Modified`, a `301/302` redirect, a `429` from the rate limiter, a `413` from the proxy's body-size limit, a cached `200` from the CDN — these can all come from the load balancer, CDN, or reverse proxy *without your application ever seeing the request*. Your app logs show nothing because your app never ran. This is why "the server is broken but there's no log line" is a classic REST symptom.

- **CORS rejection masquerading as a broken endpoint.** The frontend reports "the API call fails," but the actual failure is the browser's *preflight* `OPTIONS` request being rejected, or the response missing the `Access-Control-Allow-*` headers, so the browser blocks a response that actually arrived fine. The endpoint works perfectly from curl and fails only in the browser.

- **Content negotiation mismatch.** Client sends `Accept: application/json`, server can only produce something else and returns `406`, or worse, ignores the header and returns the wrong format with a `200`. Or the client `POST`s a body with the wrong (or missing) `Content-Type` and the server silently parses it as empty. The bug hides in a header, not the body.

- **The lost update.** Two clients read a resource, both modify it, both `PUT` it back — the second write silently overwrites the first with no error (rung 6 of [./concepts.md](./concepts.md)). There is no exception, no `500`, no log line; the data just quietly becomes wrong. Invisible without ETag/`If-Match` concurrency control in place.

- **The duplicate side effect.** A `POST` that charges a card or creates an order succeeds on the server, but the response is lost to a network blip, so the client retries and does it *twice*. Non-idempotent operations without idempotency keys turn every network hiccup into a data-integrity bug (rung 7).

- **Pagination drift and missing/duplicated rows.** Offset-based pagination over a collection that's being inserted into returns the same row on two pages, or skips one entirely, because the offsets shifted between requests. The bug only appears under concurrent writes and looks like "records randomly go missing."

- **Auth-boundary confusion.** `401` (who are you?) and `403` (I know who you are, you can't do this) get conflated; a resource-ownership check is missing so user A can read user B's data by guessing an ID (broken object-level authorization); an expired token reads as a generic failure. The security-relevant bugs of this domain almost all live at this boundary.

- **Serialization edge cases in the representation.** A large integer silently loses precision because it went through a floating-point path; a `null` field versus an *omitted* field breaks a client that distinguished them; a date in the wrong format or timezone. These are contract bugs — the wire format doesn't match what the consumer parses (rung 4).

---

## The triage sequence — the first 15 minutes

The order matters because each step is cheaper than the next and rules out an entire layer. Do not skip ahead to reading application code — that's the *last* resort here, not the first.

**1. Read the exact status line and headers, from ground truth.** Hit the endpoint with curl `-i` (or pull the failing request out of DevTools). The status code + headers tell you *which layer answered* before you read a single line of body. A `304`, `301`, `429`, `413`, or a `Via`/`X-Cache`/`Server` header pointing at a CDN means a cache, redirect, limiter, or proxy handled this — not your app. You've just located the layer. Reading the body first is the classic junior mistake: the body is the representation, the *contract* is in the status and headers.

**2. Establish where the response came from.** Compare curl from your shell against the failing client (browser/mobile). If curl succeeds and the client fails, the fault is in the client-specific layer — CORS, cache, cookies, an added header — and you've cut the problem in half without touching server code. If curl *also* fails, the fault is server-side and reproducible; carry the exact curl command forward as your unit of investigation.

**3. Check the server access log for this request.** Using the correlation/request ID (you set this up per [./tools.md](./tools.md), right?), find the request in the origin's access log. Two outcomes, both diagnostic: the request *is* there with a status — now you know your app ran and produced this, so it's an application/data bug — or it *isn't* there at all, which means a layer in front (LB, CDN, WAF, proxy) answered it and your app never saw it. This single check partitions "my code" from "the infrastructure in front of my code."

**4. Only now, follow it inward.** If and only if the log confirms your application handled the request, move to application logs, traces, and the data layer. By this point you've spent maybe ten minutes and eliminated three entire layers, so you're reading the *right* code instead of guessing.

The discipline is: **status/headers → client-vs-shell → server saw it or not → application code.** Each step is fast and each rules out a layer. Jumping straight to application code means you might spend an hour debugging code that never even ran.

---

## Localizing the fault — cutting the search space in half

Bisection in this domain isn't about `git bisect` (though that still applies to regressions) — it's about bisecting the *request path* and the *request itself*.

- **Bisect the network path with curl-from-different-vantage-points.** Run the same request from: your laptop, a shell *on* the origin box (bypassing LB/CDN entirely, e.g. against `localhost` on the app), and from a client behind the CDN. Where the behavior changes is where the fault lives. If it works against the origin directly but fails through the CDN, the CDN (cache config, header stripping) is your culprit. This is the highest-value cut in the whole domain: it isolates "infrastructure in front" from "application" in two commands.

- **Bisect the request by stripping headers.** Take the failing request and remove headers one at a time — `Authorization`, `Accept`, `If-None-Match`, `If-Match`, `Content-Type`, custom headers — until the behavior flips. The header whose presence/absence changes the outcome *is* the bug's neighborhood. A request that starts working when you drop `If-None-Match` is a caching/validator problem; one that changes with `Accept` is content negotiation.

- **Bisect by request rate.** If a bug only appears "sometimes," reproduce it under a controlled load generator and vary the rate. A failure that appears above N req/s is a rate-limit, connection-pool, or race condition — not a logic bug in the single-request path. Turning an intermittent bug into a rate-dependent one that appears reliably above a threshold is often 80% of solving it.

- **Bisect the data, not just the code.** For "works for most records, fails for one," the fault is usually a data edge case — a huge integer, a null where the client expects a value, a unicode field, a record with a broken foreign key — surfacing as a serialization or `500` error. Diff a working resource against the failing one field by field (jq helps) rather than assuming the code path differs.

- **For regressions, bisect the deploy.** If it worked yesterday, the search space is "what shipped." A spec diff between the last-known-good and current version, or a `git bisect` over the API handler, narrows it fast — but do step 3 above first to confirm it's even your application that changed behavior, not an infra or dependency change.

---

## The hard bugs

These are the nightmares — the ones that eat days. Each has a signature and a way to corner it.

**The lost update (silent data corruption under concurrency).** Two writers, last-write-wins, no error. The nightmare property is that there's *no failure signal* — you find out from a confused user, days later. Corner it by making it *loud*: introduce ETag/`If-Match` optimistic concurrency (rung 6) so a stale write returns `412 Precondition Failed` instead of silently winning. To confirm the diagnosis before fixing, reproduce with two curl requests: read the resource (capture the ETag), have a "second client" write it (bumping the ETag), then replay the first client's write and watch it clobber. Once you can reproduce the overwrite on demand, the `If-Match` fix is provable.

**The retry that double-charges (non-idempotent POST + network flake).** The server did the work, the response got lost, the client retried, the side effect happened twice. A heisenbug: it only occurs on the specific timing where the failure lands *after* processing but *before* the client sees the response. You can't reliably reproduce it by hand — so reproduce it deliberately with an intercepting proxy that drops the response *after* the server processed it, forcing the client's retry. The fix is idempotency keys (rung 7): the client sends a unique key per logical operation, the server dedupes on it. Corner future recurrences by logging idempotency-key hits so you can see dedup actually firing.

**The "works in curl, broken in the browser" ghost (CORS).** Endpoint is perfect from the shell, dead from the app. The fault is invisible to every server-side tool because the browser is enforcing a policy the server merely advertises. Corner it in DevTools: look for the `OPTIONS` preflight *before* the real request and check whether *it* was rejected, and inspect the actual response for the `Access-Control-Allow-Origin`/`-Methods`/`-Headers` the browser demands. The tell is that the network trace shows a response arriving that the browser then refuses to hand to JavaScript. Once you know it's the preflight or a missing allow-header, it's a server CORS-config fix, not an endpoint bug.

**The prod-only cache staleness.** A change deployed, the API returns updated data everywhere except for some users who see the old thing — because a copy is cached at the client, CDN, or reverse proxy, and you don't know which. The nightmare is that it's *environment-specific and layer-ambiguous*. Corner it with the vantage-point bisection: request directly against the origin (fresh?), then through the CDN (stale?), and read the cache-diagnostic headers (`Age`, `X-Cache`, `Via`) to see which layer is serving the old copy and how old it is. The `Age` header tells you how long that layer has held it. Now you know exactly which cache to purge and which `Cache-Control` directive was wrong.

**The clock/timezone corruption.** Timestamps come back an hour off, or "expires" logic misfires, or two services disagree about whether a token is expired. The bug hides because it's correct *most* of the time and only wrong across a DST boundary, a timezone edge, or between two machines with skewed clocks. Corner it by pinning everything to UTC/RFC-3339 on the wire (rung 4) and checking the actual bytes of the date field in the response, not the rendered local time your client shows you. For expiry/skew bugs across services, compare the two machines' clocks directly — a few seconds of skew breaks token-expiry checks.

---

## False trails

These symptoms reliably send people to the wrong cause. Recognize the misdirection:

- **"It works in curl, so the API is fine."** The domain's number-one false trail. curl is one request from your shell with none of a browser's CORS, cache, cookie, or added-header behavior. A curl success only proves the *endpoint* works for *that request* — it says nothing about the browser client that's actually failing. Always confirm against the real client.

- **A `500` that's actually a `400`.** A server error status makes everyone hunt for a server bug, but the trigger is frequently malformed client input the handler failed to validate — a bad `Content-Type`, an oversized body, an unparseable field. Check what the client *sent* before you go spelunking in server code; the fix may be input validation, not a logic bug.

- **`404` blamed on routing.** A `404` looks like "the route is wrong," but it's just as often an *authorization* choice (hiding a resource the caller can't access by returning `404` instead of `403`) or a resource that genuinely doesn't exist because a prior write failed silently. Don't assume the router is broken until you've confirmed the resource should exist and the caller should see it.

- **Blaming the database for latency that's really a fan-out.** "The API is slow" leads people straight to query optimization, but a REST endpoint that calls three downstream services is often slow because of *one hop*, not the DB. Without a trace you'll tune the wrong thing. Read the trace waterfall first; the slow span names the culprit.

- **"Intermittent, so it's flaky infrastructure."** Intermittent failures get written off as network flakiness, but in this domain they're frequently *load-dependent* — a rate limit, a connection-pool ceiling, or a race that only manifests under concurrency. Reproduce under controlled load before you blame the network; a failure that appears reliably above a request-rate threshold is a design bug, not bad luck.

- **The cache that "isn't the problem" because you cleared *your* cache.** Clearing the browser cache and still seeing stale data convinces people caching is ruled out — but the stale copy may live at the CDN or reverse proxy, layers your browser refresh never touches. Rule out *all three* cache layers by vantage-point, not just the client.

---

## When to stop debugging

Root-causing is a luxury of time you don't always have. The staff judgment is knowing when to stop understanding *why* and start stopping the *bleeding* — and how to do it without destroying the evidence you'll need later.

**Mitigate first when the impact is active and the fix is unknown.** If the API is returning errors to real users, or worse, silently corrupting data (a lost-update or double-charge bug), your first duty is to *stop the harm*, not to explain it. For a bad deploy, roll back — a regression that started with the last release is fastest killed by returning to the last known-good version, and you can root-cause the reverted diff at leisure. For a resource-exhaustion or abuse pattern, tighten the rate limit or shed load. For a stale-cache incident, purge the offending layer. The instinct to "just find the root cause first" is the wrong instinct when data integrity is actively degrading — every minute of investigation is more corrupted rows.

**Roll back rather than roll forward under uncertainty.** A forward fix is a *new* change with its own risk, written under incident pressure — the conditions least likely to produce a correct change. Reverting to a known-good state is almost always lower-risk than shipping a hot patch you haven't reviewed. Roll forward only when rollback is impossible (an irreversible migration) or clearly more dangerous.

**Preserve evidence while you stabilize — the mitigation must not erase the crime scene.** This is the part juniors miss. Before you purge that cache, capture a stale response (headers included) so you can still diagnose which layer held it and why. Before you roll back, snapshot the current logs, a failing trace, and a reproducing curl command — the rolled-back code won't reproduce the bug afterward. If data is being corrupted, capture examples of the corrupted records *and* preserve the request logs that caused them (this is where the correlation ID and structured logs earn their keep). The goal is to be able to fully root-cause *after* the incident is stable, from artifacts you deliberately saved, rather than re-triggering an outage to reproduce it.

**The decision rule:** if the harm is ongoing and the root cause isn't already in hand, stabilize now and investigate from preserved evidence. If the harm is contained (a non-critical endpoint, no data corruption, low volume) and you're close, it can be worth finishing the diagnosis — a real fix beats a rollback you'll have to un-do. The mistake is treating every incident as a puzzle to be solved live; the senior move is separating "stop the bleeding" from "understand the wound," and doing them in that order.

---

## See also

- [./tools.md](./tools.md) — the instruments each move above reaches for (curl, DevTools, proxies, traces, logs).
- [./concepts.md](./concepts.md) — the model behind the failures: validators, idempotency, status semantics, statelessness.
- [../how-the-web-works/_index.md](../how-the-web-works/_index.md) — the HTTP/TLS/DNS/CORS layers where many of these bugs actually live.
- [../incident-response/_index.md](../incident-response/_index.md) — the broader mitigate-first / preserve-evidence discipline this page applies to APIs.
- [../caching/_index.md](../caching/_index.md) — the multi-layer cache model behind the prod-only staleness nightmare.

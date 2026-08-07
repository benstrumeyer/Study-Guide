# Express — Node Web Framework: Debugging at Staff Level

> How Express services actually break, the order you look at things in the first fifteen minutes, and when a staff engineer stops root-causing and just stabilizes.

Express bugs are rarely *in* Express. The framework is a thin, well-worn layer over Node's `http` module (see [concepts.md](./concepts.md), Rung 4), so the framework itself is almost never the culprit — the bug lives in *how you composed* middleware, how you handled async errors, or in the single-threaded event loop underneath. Debugging Express well means resisting the reflex to distrust the framework and instead interrogating your own pipeline and runtime. This playbook is about that discipline: knowing the characteristic failure shapes of this layer so you recognize them on sight, and knowing the sequence that gets you from symptom to cause without thrashing.

---

## How this layer fails

Express has a small, recognizable catalogue of failure modes. Learn the shapes and half your triage is pattern-matching.

- **Middleware ordering faults.** A middleware registered after a route never runs for it; a body parser mounted below a handler leaves `req.body` undefined; an auth guard placed after the route it meant to protect leaks. Because order *is* the mechanism (concepts.md, Rung 3), almost every "this middleware isn't running" report is really "this middleware is in the wrong position."
- **The one-response invariant, violated.** "Cannot set headers after they are sent" — a handler responds twice, or a middleware responds *and* calls `next()` into a handler that responds again (concepts.md, Rung 4). This is a runtime error, not a compile-time one, so it hides until the specific path executes.
- **Swallowed async errors.** Express catches synchronous throws in a handler automatically, but a rejected promise in an `async` handler is *not* caught unless you forward it with `next(err)` (concepts.md, Rung 6). The symptom is a request that hangs until it times out, or an unhandled-rejection warning with no response ever sent.
- **The hung request.** A middleware neither ends the response nor calls `next()`. Control simply stops. The client waits forever; nothing throws. This is the quietest and most maddening Express failure because there is no error to grep for.
- **Event-loop blocking.** A synchronous CPU-heavy operation (a big JSON parse, sync crypto, a tight loop) stalls the single thread, so *every* concurrent request's latency spikes, not just the one doing the work (concepts.md, Rung 10). Looks like "the whole service got slow" with no obvious offending route.
- **Boundary/parsing faults.** A content-type mismatch means `express.json()` silently skips parsing and `req.body` is undefined (Rung 5); a payload exceeds the parser's size limit and is rejected; trust-proxy misconfiguration makes `req.ip` and protocol detection wrong behind a load balancer.
- **CORS and preflight failures.** Purely a browser-side enforcement (Rung 9). The request works from `curl` and fails from the browser with no server error, because the browser blocked it before or after your handler ran.

---

## The triage sequence — the first fifteen minutes

The order matters because each step either localizes the fault or rules out a whole family, cheaply, before the expensive steps.

**First: read the boundary, not the code.** What is the actual status code and response — and does the request even reach your service? Pull the access log (morgan) or hit the failing path with `curl`. You are answering one question: *is this a 4xx the server chose, a 5xx it threw, a hang with no response, or a request that never arrived?* Each points at a different family, and this reading is nearly free. Reading code first is the classic time-sink — you can spend twenty minutes in a handler that never ran.

**Second: establish where in the pipeline it died.** If the boundary says "wrong route matched" or "middleware didn't run," turn on the Express debug namespaces (`DEBUG=express:*`) and replay the one request (see [tools.md](./tools.md)). The layer-by-layer trace tells you whether the request reached your handler at all. This cleanly splits "framework routing/ordering problem" from "my handler's logic problem" — a split that decides everything you do next.

**Third: follow the request's own trail.** If control reached your code, pull the structured logs for that one request by its request id. Now you're reading *your* decisions — which branch, which auth outcome, where the log trail goes silent. The gap between the last log line and the failure is your search space.

Why this order: it moves from cheapest and most external (the boundary) to progressively more internal and expensive (framework trace, then your code trace). Each step shrinks the problem before you pay for the next. Jumping straight to a debugger skips two nearly-free filters that would have told you *where* to set the breakpoint.

---

## Localizing the fault — bisection in an Express service

The search space in an Express request is the middleware chain plus the call stack inside your handler. You cut it in half along those axes.

**Bisect the middleware stack by position.** For an ordering or hung-request bug, the fault is "somewhere in the chain." Move a `next()`-logging probe (or a throwaway middleware that logs "reached position N") to the midpoint of the registration order. If the request reaches it, the fault is downstream; if not, upstream. Two or three placements narrow a long chain to the exact offending layer without reading every middleware.

**Bisect happy-path vs error-path.** Many Express bugs live *only* on the non-200 paths. Reproduce the 200 first — if it's clean, you've halved the space to the error/auth/validation branches, which is where ordering and short-circuit bugs concentrate. supertest makes this cheap: write the 200 case and the failing case side by side (tools.md).

**Bisect framework vs runtime.** "Everything got slow" forks two ways: is one downstream call slow (a span in APM will show it), or is the event loop blocked (a flamegraph shows a wide synchronous bar)? Answer that fork *first* — it decides whether you're debugging a query or debugging CPU, and those investigations share nothing.

**Bisect by input shape.** For "fails on some requests," compare a passing and a failing request's raw bytes with `curl`. The delta — a missing content-type, an oversized body, an unexpected field — is frequently the whole bug (a parser skip or a validation gap), found without touching code.

**Bisect by git history.** If it worked yesterday, the boundary between "good" and "bad" is a commit range. Bisecting deploys or commits localizes a regression faster than reasoning about the diff, especially when the culprit is a middleware version bump or a reordered `app.use`.

---

## The hard bugs

**1. The hang with no error.** A middleware forgets to call `next()` and never responds. Nothing throws; the request sits until a timeout. *How you corner it:* it's a bisection problem, not a reading problem. Probe the midpoint of the middleware chain — the last position that logs "reached" is adjacent to the layer that swallowed control. The tell is a middleware with a conditional branch where one branch calls `next()` and the other silently falls through. Once you know the position, the bug is usually a missing `next()` in an `else` or after an early condition.

**2. "Headers already sent."** Two responses for one request. It's a heisenbug in feel because it only fires when a specific branch executes twice — often a middleware that responds on an error condition *and* calls `next()`, or a handler that responds inside a callback and again after it. *How you corner it:* the stack trace points at the *second* write, which is the victim, not the cause. Work backwards to find the *first* responder on that path. Guard clauses that check the finished/sent state before writing (concepts.md, Rung 4) both fix it and reveal it. The durable fix is the discipline of `return`-ing after every response.

**3. The swallowed async rejection.** An `async` handler rejects; Express doesn't catch it; the request hangs or the process logs an unhandled rejection with no response sent (concepts.md, Rung 6). *How you corner it:* the symptom (a hang) points at the wrong family — you'll waste time looking for a missing `next()` when the real issue is a promise that rejected into the void. The tell is an `async` handler without a `try/catch` that forwards to `next(err)`, or a missing async-wrapper. Grep for `async` route handlers and check each has error forwarding; the centralized error handler will start catching them once they're forwarded.

**4. The event-loop staller.** One route does heavy synchronous work and *every* request's p99 degrades, not just that route's. *How you corner it:* the misleading part is that the slow requests aren't the ones doing the work — they're innocent requests queued behind the blocker. APM shows broad latency with no single slow span; the flamegraph is definitive — a wide synchronous bar deep in the stack (JSON, crypto, a sort) is the blocker (tools.md). Reproduce under load, capture the flame, and the offending call is the widest bar that shouldn't be there.

**5. The works-in-`curl`-fails-in-browser CORS bug.** No server error, a green `curl`, and a broken frontend. *How you corner it:* stop debugging the server. Open DevTools → Network and read the *preflight* (the OPTIONS request) and the CORS response headers (concepts.md, Rung 9). The failure is almost always a missing allowed origin, a credentialed request against a wildcard origin, or a missing allowed header/method — all visible in the browser, none visible from `curl`.

---

## False trails

These symptoms reliably point people at the wrong cause. Recognizing them saves the most time.

- **`req.body` is undefined → "the body parser is broken."** It almost never is. It's a body parser registered *after* the route, or a content-type mismatch so `express.json()` skipped the body (concepts.md, Rung 5). Check position and content-type before suspecting the parser.
- **A 404 → "the route is missing."** Often the route exists but a more general route or param route registered earlier swallowed the request (concepts.md, Rung 2), or a mount-path prefix is doubled/missing. `DEBUG=express:*` shows which layer actually matched.
- **"Cannot set headers after they are sent" stack trace → "the bug is here."** The trace points at the *second* responder. The cause is the *first* one, elsewhere on the path. Don't fix where it throws.
- **"The whole service is slow" → "we need more instances / the DB is slow."** If the event loop is blocked by synchronous CPU work, more instances just spreads the same per-request stall and the DB is innocent (concepts.md, Rung 10). Rule out event-loop blocking with a flamegraph before scaling out.
- **An intermittent 500 → "it's a race condition."** In a single-request Express handler there's usually no shared mutable state to race on; the "intermittent" pattern is far more often an input-shape dependency (some requests carry a field that triggers an unguarded path). Compare passing vs failing request bytes before theorizing about concurrency.
- **CORS error in the browser → "our CORS middleware is broken."** The middleware may be fine; the specific origin, credential mode, or requested header isn't in its allow-list. Read the actual preflight before editing config.

---

## When to stop debugging

Root-causing is a luxury you spend when the bleeding is stopped. A staff engineer switches from *understand* to *stabilize* when user impact is ongoing and the fix isn't obviously minutes away.

**Rollback-first when a deploy is the boundary.** If it worked before the last deploy and fails after, roll back first and root-cause the diff offline. The evidence you need — the bad build's commit range — is preserved in version control; you lose nothing by reverting production and everything by debugging live under pressure. This is the fastest mitigation Express services have, because a reordered `app.use` or a bumped middleware version is a common and instantly-reversible cause.

**Mitigate-first when there's no clean rollback.** A hung-request or event-loop-blocking bug under live load: shed the offending traffic (disable the route, feature-flag it off, or rate-limit it hard) to restore the rest of the service, *then* investigate. One blocked route degrading every request (concepts.md, Rung 10) is a case where amputating one endpoint saves the whole process.

**Preserve evidence while you stabilize.** Before you restart a wedged process, capture what dies with it — grab a heap snapshot or a CPU profile if the process is still up, and save the request-ids and log excerpts of the failing requests. A restart clears the symptom *and* the evidence; a staff engineer takes the snapshot first so the post-incident root-cause isn't starting from zero. Note the exact time, the deploy version, and the reproducing request bytes — those three facts turn a live scramble into a calm offline investigation.

The judgment line: if you can *name* the fix and it's a one-line revert, do it and move on. If root cause is still fuzzy after the first triage pass and users are hurting, stabilize, preserve, and root-cause from the captured evidence — not from production.

---

## See also

- [tools.md](./tools.md) — the instruments these moves depend on.
- [concepts.md](./concepts.md) — the concepts ladder every failure mode here traces back to.
- [../error-handling-discipline/_index.md](../error-handling-discipline/_index.md) — the broader discipline behind async error forwarding and error taxonomies.
- [../debugging/_index.md](../debugging/_index.md) — general systematic debugging method, one layer up.
- [../nodejs/_index.md](../nodejs/_index.md) — the event loop and runtime failures underneath Express.

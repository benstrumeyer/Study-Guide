# Customer-Facing Integrations: Tools
> The staff engineer's instrument panel for running a public API as a product — the tools that let you see what strangers are doing to your surface, and fix it before they open a ticket.

Everything in the [concepts ladder](./concepts.md) is about the *design* of a platform surface. This doc is about the *instruments* you run it with. The difference between a senior engineer and a staff engineer on a public API is rarely the design — it's that the staff engineer can answer, in ninety seconds, "which app, which key, which scope, which version, which endpoint, and is it us or them?" That answer only exists if you built the panel before you needed it. The recurring theme below: your integrators are invisible, you can never call them back, and so your tooling is the *only* way you ever learn what they're experiencing.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **API gateway / edge** | "Who is calling, are they allowed, and are they over their limit?" | Enforcement — auth, rate limits, quotas, version routing — and the first place per-caller truth exists |
| **Per-credential observability** (structured logs + metrics keyed by app/key/scope/version) | "What is *this one integrator* actually seeing?" | Any "your API is broken" report; any "who's affected" question |
| **The OpenAPI spec as source of truth** | "What did we promise the contract looks like — and did we drift from it?" | Before shipping any change; when docs, SDK, and server disagree |
| **Developer portal / dashboard** | "What does the integrator see and self-serve on their side?" | Reproducing an integrator's view; issuance, key state, usage |
| **Webhook delivery log** | "Did the event actually reach them, and what did they return?" | Every "we never got the webhook" report; outbound debugging |
| **Secret-scanning + revocation path** | "Has a live credential leaked, and can I kill it in seconds?" | Leak response; credential-lifecycle hygiene |
| **Sandbox / test environment** | "Can they (and I) reproduce this without touching real data?" | Repro, integrator onboarding, pre-release verification |
| **Version-usage analytics** | "Who is still on the version I want to remove?" | Any deprecation; any breaking-change blast-radius estimate |
| **Contract / compatibility testing** | "Will this change silently break someone?" | CI, every PR that touches the public surface |

---

## Core tools, deeply

### The API gateway (the edge)

**What it is.** The layer every public request passes through before it reaches your application code: it authenticates the credential, resolves it to an integrator identity, enforces scopes, applies rate limits and quotas, routes by version, and emits the first per-caller telemetry that exists anywhere in your system.

**How a staff engineer actually uses it.** Not as "the thing that returns 401s." The gateway is where you make *identity* a first-class dimension of every request. The tutorial usage is "add auth middleware." The staff usage is: the gateway stamps every request — before it fans out to any service — with a resolved `app_id`, `key_id`, granted scopes, and `api_version`, and propagates those as context so every downstream log line and metric can be sliced by them. When an integrator reports a problem, you don't grep application logs hoping the API key happens to be in there; you already have a per-app view because the edge attributed it at the door. The gateway is also where you enforce the *fairness* promise from [Limits & Quotas](./lessons/L07-limits-and-quotas.md): per-app and per-key buckets so one stranger's for-loop can't starve the rest.

**Power move.** Route the version at the edge and record it as a dimension, not deep in a controller. When you can answer "what fraction of traffic on `/orders` is still asking for the v1 shape, broken down by app" as a dashboard query, deprecation stops being archaeology and becomes a countdown you can actually manage.

**Blind spot.** The gateway sees the request and the response *envelope* — status, latency, credential, size — but not *why* your business logic produced a 422, and nothing at all about what the integrator's own code did with the response. It cannot tell you that they parsed your ISO timestamp wrong or that their retry loop is disabled. It sees the door, never the room.

### Per-credential observability

**What it is.** Structured logs and metrics where the *primary keys you can filter and group by* are `app_id`, `key_id`, `scope`, `api_version`, and `endpoint` — not just host and path. This is the single highest-leverage tool in the whole domain.

**How a staff engineer actually uses it.** The invisible-customer problem (Rung 1: *"a product whose customers you'll never meet and can never call back"*) means your telemetry is your only feedback channel. So you build it to answer integrator-shaped questions, not infra-shaped ones. Infra observability asks "is the box healthy?" Platform observability asks "is *this integrator's* experience healthy?" A staff engineer keeps a saved view: error rate, p95 latency, 429 rate, and 4xx-vs-5xx split, all grouped by app. That split is diagnostic gold — a spike in 5xx is *your* fault; a spike in 4xx is usually *their* code sending malformed requests, and the fix is a better error message and docs, not a rollback.

**Power move.** Give every error a stable, machine-readable error code (a short string like an enum, distinct from the HTTP status), log it, and chart the top codes per app. Integrators paste those codes into support tickets, your docs can deep-link to them, and you can spot "forty apps suddenly hitting `scope_insufficient`" the instant it starts — which is how you catch a botched scope change before the tickets arrive.

**Blind spot.** It shows you *your* side of the wire perfectly and *their* side not at all. A perfectly-delivered 200 that their client then dropped on the floor looks identical to a healthy call. You are always inferring the integrator's experience from the shadow it casts on your logs.

### The OpenAPI spec as the source of truth

**What it is.** A single machine-readable description of the public surface — resources, fields, types, status codes, error shapes — that is *authoritative*, not decorative. Reference docs, SDKs, request validation, and contract tests all generate from or check against it.

**How a staff engineer actually uses it.** The failure this prevents is drift: the docs say one thing, the SDK does another, the server does a third, and each of your invisible customers built against whichever one they happened to read. A staff engineer makes the spec the *upstream* artifact — the server validates against it, the docs render from it, the SDKs generate from it — so the three can't silently disagree. The spec is also the diff surface for change review: you can mechanically compare "spec before" to "spec after" and see every field that moved, which is the raw input to the breaking-vs-non-breaking judgment from [Versioning & the Long Game](./lessons/L10-versioning-and-the-long-game.md).

**Power move.** Diff the spec in CI on every PR and require a human to acknowledge any removal or type-narrowing. A removed field or a loosened-to-tightened validation is a breaking change (dictionary: *breaking change*) whether or not the author noticed — surfacing it automatically turns "oops we broke everyone" into a reviewed decision.

**Blind spot.** The spec describes *shape*, not *behavior*. It cannot express "this field is null until the order ships," "these two params are mutually exclusive," or "results are eventually consistent for a few seconds." Those semantic promises live in prose and in your integrators' assumptions, and they break in ways no schema diff will ever catch.

### The webhook delivery log

**What it is.** A per-integrator record of every outbound event you tried to deliver: the event, the target URL, each attempt, the HTTP status the integrator's endpoint returned, and the redelivery state. It is the observability tool for the *outbound* half of the platform ([Webhooks Out](./lessons/L08-webhooks-out.md)).

**How a staff engineer actually uses it.** Webhooks invert the normal debugging direction — *you* are the client and the integrator's server is the flaky dependency. When they say "we never got the `order.created` event," the delivery log is the arbiter: either you have a record of a 2xx (their problem — they ACKed and lost it) or you have 5xx/timeouts (a delivery problem you can retry) or no attempt at all (a subscription/config problem). A staff engineer treats the delivery log as the evidence that ends the "did you send it / no you didn't" standoff, because your commitment is *at-least-once delivery* (dictionary) and the log is proof of whether you met it.

**Power move.** Expose the delivery log *and a manual redelivery button* to the integrator in the portal. Most "missing webhook" tickets evaporate when the integrator can see the attempt, see their own endpoint returned a 500, and replay it themselves once they've fixed their side — no ticket, no context-switch for you.

**Blind spot.** A 2xx from their endpoint means they *received and acknowledged* the event, not that they *processed* it correctly. They can ACK and then crash. The log proves delivery, never handling — which is exactly why the contract asks them to be idempotent rather than asking you to guarantee their processing.

### Secret scanning and the revocation path

**What it is.** The detection-plus-response pair: external scanning (partner programs that recognize your key format in public repos and notify you) and internal scanning (your own logs, tickets, and error tracker), wired to a revocation action that can kill a specific credential in seconds. Grounded in [Secret Rotation](./lessons/L04-secret-rotation.md).

**How a staff engineer actually uses it.** The premise is *"assume every key leaks."* So the tool isn't the scanner alone — it's the closed loop: detect a leaked key, revoke it fast, notify the owner, and offer a clean re-issue. A staff engineer measures the loop by its slowest link, which is almost never detection and almost always propagation — a revocation that takes twenty minutes to clear a cache is a broken feature dressed as a working one.

**Power move.** Give keys a stable, recognizable prefix and register it with the external scanning partner program *before* you have real keys in the wild. The prefix is what lets a scanner recognize your secret at all; registering early means the day a customer commits their `.env`, you find out in minutes instead of never.

**Blind spot.** Scanning catches keys that surface in places it can see — public code, your own logs. It is blind to the leak that matters most: a key sitting in a private breach, a stolen laptop, or a compromised CI provider. Detection is a safety net with real holes, which is why rotation and least privilege exist alongside it rather than instead of it.

### The sandbox and version-usage analytics (the quieter two)

**Sandbox.** An isolated environment with seed data and test keys where nothing has real-world consequences. Beyond onboarding, its staff use is *reproduction*: it's the neutral ground where you and the integrator can run the same call and compare, without anyone risking production data. If you can't reproduce a report in the sandbox, that itself is a strong signal the fault is environment-specific (their prod data, their network) rather than in your logic.

**Version-usage analytics.** The dashboard that answers "who is still on the thing I want to delete." This is the tool that converts the *"every endpoint is a promise you can't take back"* problem from a fear into a plan: you can't responsibly announce a Sunset date until you can see the exact set of apps still calling the old version and watch that number trend toward zero as you nudge them off.

---

## Choosing under pressure

Which instrument you reach for *first* depends entirely on the shape of the report. The common ones:

- **"Your API is broken / we're getting errors."** Go to **per-credential observability first**, filtered to their `app_id`. Read the 4xx-vs-5xx split before anything else: 5xx means look inward (your logic, a deploy, a dependency); a wall of 4xx means look at *their* requests (malformed input, missing scope, wrong version) and your error messages. This ten-second split tells you which direction to even walk. Only then pull individual request traces.
- **"We never received the webhook."** Go straight to the **webhook delivery log** for their subscription. The record decides it: a logged 2xx ends the conversation on their side; 5xx/timeout is a retry story; no attempt is a subscription/config story. Don't debug your event pipeline until the log tells you an event was actually generated and sent.
- **"A key leaked" (or scanning fired).** **Revocation path first, forensics second.** Kill the exposed credential now, confirm propagation, notify the owner, offer re-issue — *then* use per-credential logs to assess whether it was used maliciously in the window it was live. Stabilize before you investigate; the leaked key is compounding damage every minute it stays valid.
- **"One integrator is degrading everyone."** Go to the **gateway's per-key metering**. Confirm it's a single-caller problem (one app dominating the buckets) versus a systemic one, then lean on the per-app rate limit that *should* already be containing them. If it isn't contained, that's a gap in your fairness enforcement, not a capacity problem — see [Rate Limiting & Quotas](../rate-limiting-and-quotas/_index.md).

The meta-move: **let the report's shape pick the tool, and always read the cheap diagnostic (the error-class split, the delivery record) before the expensive one (individual traces).**

---

## Setup that pays rent

The staff move in this domain is almost entirely front-loaded, because your customers are invisible and one-way: the incident is *never* the time to add attribution, because the incident is precisely when you can't. Instrument these before you have a single external caller:

- **Attribute every request at the edge.** Resolve and stamp `app_id`, `key_id`, granted scopes, and `api_version` at the gateway and propagate them as context into every downstream log and metric. This one decision is what makes the entire panel sliceable by integrator. Retrofitting it after launch means a spelunking expedition through logs that never carried the identity in the first place.
- **Give errors a stable machine-readable taxonomy.** A short error code per failure mode, separate from the HTTP status, logged and charted. Integrators quote it in tickets; you catch class-wide regressions the moment they start.
- **Register your key prefix with external secret scanning before issuing real keys.** The prefix and the partner registration are what turn "a customer leaked a key" from an unbounded exposure into a minutes-long one. There is no way to do this retroactively for keys already in the wild.
- **Build the webhook delivery log — with redelivery — from day one.** Retrofitting delivery history means you have no evidence for the first wave of "we never got it" tickets, which is exactly when you most need it.
- **Make the OpenAPI spec authoritative and diff it in CI.** If the spec is generated *from* hand-written docs instead of being the upstream source, drift is already baked in. Wire the spec diff into review so breaking changes are surfaced mechanically, not spotted by luck.
- **Stand up per-version, per-endpoint usage analytics before your first deprecation, not during it.** "Who still calls v1" must be a query, not a research project — otherwise you'll never feel safe naming a Sunset date, and your old versions will live forever.
- **Support and log idempotency keys.** Both your inbound write endpoints and your outbound at-least-once webhooks depend on integrators being able to safely retry; if you can't see idempotency keys in your logs, you can't debug the duplicate-processing reports that *will* come.

Each of these is cheap to add before launch and enormously expensive to add after, because after launch you're adding it *blind* — on a live surface, for callers you can't coordinate with. Build the panel first; then the incidents become boring.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that drives these instruments
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these tools serve
- [Rate Limiting & Quotas](../rate-limiting-and-quotas/_index.md) — the fairness enforcement behind the gateway
- [Webhooks](../webhooks/_index.md) — the delivery, retry, and signing depth behind the outbound log
- [Contract Testing](../contract-testing/_index.md) — catching breaking changes before they ship

# Rate Limiting & Quotas: Tools

> The staff engineer's instrument panel — what you reach for when a limit is misbehaving, and what you wire up before it does.

A rate limiter is not one tool. It is a counter living somewhere, an enforcement point that consults it, a protocol that reports back to clients, and a set of dashboards that tell you whether any of it is doing what you think. When something goes wrong — a customer swears they're being throttled at half their limit, or a flood is getting through — the hard part is almost never the algorithm from [Lesson 3](./lessons/L03-algorithm-family.md). It's figuring out *which layer* is counting, *what key* it's counting against, and *whether the count is even true* across your fleet. This page is the panel of instruments that answers those questions.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| The counter store (Redis) | "What does the limiter actually think this key's count is, right now?" | A specific key is being rejected wrong, or you suspect the count is stale/inflated across instances |
| Response headers (429 / Retry-After / RateLimit-*) | "What is the server telling the client, and is the client listening?" | Clients report throttling, retry storms, or 'random' 429s — read what the wire actually says |
| Edge / CDN dashboard | "How much traffic died before it reached my origin?" | Volumetric abuse, DDoS-shaped spikes, or origin load that doesn't match front-door traffic |
| API gateway config + metrics | "Which declared policy is enforcing on this route, with what key and threshold?" | A route is limited differently than you expect, or a policy change didn't take effect |
| Load balancer / routing view | "How is traffic for one key spread across my instances?" | Node-local limiters misbehaving; suspected skew starving one instance |
| Metrics: reject rate, allow rate, limiter latency | "Is the limiter firing more/less than baseline, and what is it costing?" | Any incident — this is your first glance, before you touch a single config |
| Distributed tracing | "Where in the request path was this call rejected, and how long did the check take?" | A 429 with no obvious source; latency regressions from the counter round-trip |
| Load / traffic generator | "What does this policy actually do under a real burst?" | Before shipping a limit; reproducing a boundary-burst or race off-hours |
| Shadow / dry-run mode | "What *would* this policy reject if it were live?" | Rolling out or tightening any limit against real traffic without breaking anyone |

## Core tools, deeply

### The counter store (usually Redis)

**What it is.** The one place the count lives once you've outgrown a single process — the shared clipboard from [Lesson 8](./lessons/L08-distributed-rate-limiting.md). Every enforcement point does an atomic `INCR`/`EXPIRE` (or runs a Lua script for token-bucket or sliding-window logic) against it on the hot path.

**How a staff engineer actually uses it.** Not to "check Redis is up." You go straight to the *specific key* in dispute. When a customer says they're throttled at half their limit, you read that key's current value and TTL directly and compare it to what the customer's plan should allow. Three answers fall out immediately: the count is higher than their traffic explains (something else shares this key — a NAT gateway, a misassigned tenant ID, see [Lesson 4](./lessons/L04-choosing-the-key.md)); the count looks right but they're still rejected (the bug is in the *decision*, not the count); or the key doesn't exist at all (they're being limited somewhere else entirely — probably the edge). You also watch the TTL, because a window that never expires is a counter that only ever climbs.

**Power move.** Sample the same key from two different app instances at the same instant. If they disagree, you are not running a shared counter — you're running node-local approximation that someone believes is centralized, and you've just found your quota-inflation bug in one shot.

**Blind spot.** The counter store knows the number; it does not know *why* the number is what it is. It cannot tell you that three tenants are colliding on one key, that a retry storm is self-inflating the count, or that the client is a runaway cron job. It shows you the symptom's value, never the cause upstream of it.

### Response headers — the 429 protocol on the wire

**What it is.** The limiter's own testimony: the `429 Too Many Requests` status, `Retry-After`, and the `RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset` family from [Lesson 6](./lessons/L06-the-429-protocol.md). This is the limiter narrating its decision in a form both you and the client can read.

**How a staff engineer actually uses it.** You capture the *actual* rejected response — from the client's vantage point, not a reconstruction — and read it as a statement of fact. `RateLimit-Remaining: 0` with a `Reset` far in the future means the limiter genuinely thinks this key is spent; the argument moves to *why* the count is that high. But a 429 with **no** RateLimit headers at all is the tell that a *different* layer rejected it — an edge WAF or a load balancer's own connection cap, not your application limiter, which would have annotated its answer. The presence or absence of the headers localizes the enforcement point before you open a single dashboard.

**Power move.** When clients complain of "random" throttling, look at whether they're honoring `Retry-After`. A client that ignores it and hammers on a fixed interval turns one 429 into a self-sustaining retry storm that keeps the count pinned at the limit forever. The header is telling them the answer; the fix is client-side, and the wire proves it.

**Blind spot.** Headers describe the *decision*, not the *policy that produced it*. They tell you this request was rejected and when to come back; they don't tell you which of your layered limits fired, what key it used, or whether that policy is even the one you intended to ship.

### The edge / CDN dashboard

**What it is.** The front-door counter — the cheapest, highest-volume enforcement layer from [Lesson 5](./lessons/L05-where-to-enforce.md), where volumetric junk is supposed to die far from your database.

**How a staff engineer actually uses it.** You use it to answer one subtraction: *front-door traffic minus origin traffic = what the edge absorbed.* When origin load spikes but the edge shows the flood was let through, your edge policy has a gap — a path or method it isn't covering. When the edge shows it's shedding hard but customers report being blocked, your edge limit is too blunt and is catching legitimate bursts. The edge is where you reason about volume and blast radius, never about per-user business rules.

**Power move.** During a volumetric event, tighten at the edge first and watch origin load fall in real time — you buy the origin breathing room in seconds, long before you've root-caused *who* is attacking. Mitigation at the cheapest layer is almost always the fastest lever you have.

**Blind spot.** The edge sees IPs and raw request shapes, not identities. It cannot distinguish your best enterprise customer behind a corporate NAT from an attacker sharing that same egress IP. Everything that requires knowing *who* the caller is has to happen deeper in.

### The API gateway (config + metrics)

**What it is.** The layer where declared policy lives — the route-by-route statement of which limit, which key, and which threshold applies, sitting between the edge and your app.

**How a staff engineer actually uses it.** The gateway is where "the config doesn't match reality" bugs get solved. You read the *effective* policy on the exact route in question — not the policy you remember writing, the one actually loaded — and confirm the key and threshold. A huge share of "why is this limited weirdly" incidents are a policy that never deployed, a route pattern that matches more (or less) than intended, or two overlapping policies where the stricter one silently wins. You treat the gateway config as a claim to be verified against its own metrics, never as ground truth.

**Power move.** Diff the effective policy against version control. The gateway's *running* config and the repo's *intended* config drifting apart — a hotfix someone applied live during a past incident and never backported — is a classic root cause that only surfaces when you compare the two directly instead of trusting either alone.

**Blind spot.** The gateway knows its own policies; it's blind to what the edge already shed above it and what the app enforces below it. A request the gateway never rejected may still be getting limited one layer down, and the gateway will swear everything is fine.

### Metrics, tracing, and the traffic generator

**Metrics** (reject rate, allow rate, limiter check latency, counter-store error rate) are your **first glance in any incident** — the shape of the reject-rate curve against baseline tells you instantly whether you're looking at a step change (a policy just shipped), a ramp (an attack spinning up), or a spike-and-recover (a boundary burst). **Distributed tracing** answers *where* in the path a specific request died and how long the counter round-trip cost, which is how you catch a limiter whose Redis call quietly became your p99 latency. The **traffic generator** is how you make failures happen on purpose: you reproduce a boundary-burst across a window seam, or a check-then-act race, by generating the exact concurrent pattern off-hours instead of waiting for production to do it to you at 2am.

**Shared blind spot of all three:** they show you behavior, not intent. Metrics show the reject rate doubled; they can't tell you whether that's an attack you're successfully stopping or a legitimate launch you're wrongly strangling. That judgment is always yours.

## Choosing under pressure

- **"A specific customer says they're throttled below their limit."** Counter store first — read their key's current value and TTL. The count either explains the rejections (find who's sharing the key) or it doesn't (the decision logic is wrong). Don't touch the gateway until you know whether the *number* is the problem.
- **"A flood is getting through to the origin."** Edge/CDN dashboard first, and tighten there to stop the bleeding. Volume is an edge problem; you shed it at the cheapest layer immediately, then move inward to find the gap that let it past.
- **"Random 429s, no clear source."** Response headers first — the presence or absence of RateLimit-* headers localizes *which layer* rejected before you go dashboard-diving. Then trace one rejected request end to end.
- **"We're about to ship or tighten a limit."** Shadow/dry-run mode first, against real traffic — see what it *would* have rejected over a representative window before it rejects anyone for real. The traffic generator confirms the boundary behavior; shadow mode confirms the blast radius.

## Setup that pays rent

The incident is not the time to add logging. Everything below is cheap to wire up cold and priceless at 2am:

- **Emit the reject reason and the enforcing layer on every 429.** The single highest-leverage thing you can instrument. When a rejection can name *which* policy and *which* key stopped it, "random 429s" stops being a mystery and becomes a lookup. Without it, every throttling incident starts with a blind hunt for the enforcement point.
- **Log the key alongside every limit decision (hashed if sensitive).** You cannot debug a per-key problem without knowing which key was counted. This is what lets you tell tenant collision from a genuine over-limit in seconds instead of hours.
- **Dashboard reject rate broken down by layer and by policy, against baseline.** Aggregate reject rate hides everything. Per-layer, per-policy is what turns "something's throttling" into "the gateway login policy stepped up at 14:03, right when the deploy went out."
- **Alert on the counter store's latency and error rate, not just its uptime.** A shared counter that's *slow* degrades every rate-limited endpoint before it's ever *down*. Watch the round-trip, and decide fail-open vs fail-closed per endpoint **now** ([Lesson 8](./lessons/L08-distributed-rate-limiting.md)) — an outage is a terrible time to discover you never chose.
- **Ship shadow/dry-run mode as a first-class feature of your limiter, not an afterthought.** If the only way to test a policy is to inflict it on real users, you will tune limits by breaking things. A limiter that can log-without-blocking lets you validate every change against production traffic safely.
- **Instrument inter-instance skew if you run node-local approximation.** The whole failure mode of local counting is silent drift between instances. If you can't see the skew, you can't tell a healthy approximation from a 4x quota leak — they look identical from the outside.

## See also

- [./concepts.md](./concepts.md) — the ten-rung route up this page instruments.
- [./debug.md](./debug.md) — the debugging playbook that puts these tools in sequence.
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) — turning limiter metrics into alerts that fire on the right thing.
- [../redis/_index.md](../redis/_index.md) — the counter store in depth: atomic primitives, TTLs, and Lua.
- [../incident-response/_index.md](../incident-response/_index.md) — running the incident these tools are for.

---
title: "Caching & Invalidation — Tools: The Staff Engineer's Instrument Panel"
tags: [caching, invalidation, redis, cdn, tools, observability, study-guide]
---

# Caching & Invalidation: Tools

> The cache is a second source of truth you cannot see with the naked eye — these are the instruments that let you watch it agree, disagree, and lie, so you can prove what it is doing instead of guessing.

The hard truth of caching is that the layer works silently when it works and silently when it fails. A stale entry does not throw. A cross-user leak does not log an error. A stampede looks, from inside one request, like an ordinary slow call. So the entire discipline of operating caches comes down to *making the invisible visible*: turning hit ratios, TTLs, key cardinality, purge propagation, and staleness windows into numbers you can read on a dashboard before an incident, not reconstruct from a customer complaint after one. This page is the instrument panel — what each gauge measures, how a staff engineer actually reads it, and the blind spot every gauge has.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Hit-ratio metrics (`keyspace_hits` / `keyspace_misses`, CDN hit ratio) | "Is the cache actually earning its keep, and did that just change?" | Continuously on a dashboard; first thing you check when latency or origin load moves |
| Response-header inspection (`curl -I`, browser DevTools, `Cache-Control` / `Age` / `X-Cache`) | "What did *this specific response* tell caches to do, and which layer served it?" | Any time freshness is wrong for one URL or one user |
| `redis-cli MONITOR` / `SLOWLOG` | "What commands is the app actually sending, and which are slow?" | Reproducing a bug against a shared Redis in staging; never blindly in prod |
| Redis `INFO` + keyspace analysis (`--bigkeys`, `--hotkeys`, `SCAN`) | "How is memory spent, what's about to be evicted, which keys are hot?" | Eviction storms, memory pressure, sudden miss-ratio drops |
| CDN analytics + purge API/logs | "Where is the hit served, and did my invalidation actually reach every layer?" | Edge staleness, post-deploy freshness checks, purge-didn't-work reports |
| Distributed tracing (spans per tier) | "For this slow request, which cache tier missed and how far did the miss cascade?" | Tail-latency investigations across the multi-tier chain |
| Load/concurrency harness | "What happens to the origin when a hot key expires under N concurrent readers?" | Verifying coalescing before a launch; reproducing a stampede |
| A synchronized clock check (NTP status) | "Are the machines deciding freshness even agreeing on what time it is?" | TTLs expiring early/late, cross-region coherence anomalies |

---

## Core tools, deeply

### Hit-ratio metrics — the vital sign

**What it is.** Every serious cache exposes a running count of hits and misses. Redis reports `keyspace_hits` and `keyspace_misses` under `INFO stats`; CDNs report a hit ratio (and often a breakdown of hit / miss / stale / revalidated) in their analytics. The ratio of hits to total lookups is the single number that says whether the cache is doing its job.

**How a staff engineer uses it.** Not as a vanity metric to celebrate a high number, but as a *derivative*. The absolute hit ratio matters less than its rate of change. A hit ratio that quietly slid from 94% to 71% over a deploy is the fingerprint of a cache-key change that fragmented your entries, a TTL someone shortened, or an eviction policy now churning under memory pressure. You watch the slope, alert on the drop, and correlate it against deploy markers. You also read hit ratio *per key class*, never just globally — a fleet-wide 90% can hide a critical endpoint sitting at 20% because someone folded a per-request timestamp into its key.

**Power move.** Put the origin's request rate on the *same chart* as the cache hit ratio, inverted. When they move together — hit ratio down, origin load up, in the same instant — you have proof the cache stopped absorbing traffic and the exact timestamp it happened. That single overlay collapses hours of speculation into one glance.

**Blind spot.** Hit ratio cannot tell you whether the hits were *correct*. A cache serving stale or leaked data has a beautiful hit ratio — arguably a better one, because it never bothers the origin to check. High hit ratio is consistent with catastrophic staleness. This gauge measures whether the cache answered, never whether it told the truth.

### Response-header inspection — the freshness microscope

**What it is.** For HTTP caching, the response headers *are* the contract: `Cache-Control` (with `max-age`, `s-maxage`, `no-store`, `no-cache`, `private`, `public`), the `Age` header showing how long a shared cache has held the copy, `ETag`/`Last-Modified` for revalidation, `Vary` declaring what fragments the key, and vendor `X-Cache`-style headers naming which layer served the response. `curl -I` on a URL, or the Network panel in browser DevTools, shows you all of it.

**How a staff engineer uses it.** When one URL is stale for one user, you stop theorizing and read the actual headers off the wire. You compare what the origin *sent* against what the caches *did*: an `Age` climbing toward `max-age` tells you the copy is genuinely old; a `Cache-Control: private` missing from a personalized response is a leak waiting to happen; a `Vary: Cookie` you didn't expect explains a shattered hit ratio. The move is to fetch the same URL from multiple vantage points — origin directly, through the CDN, as an authenticated vs anonymous user — and diff the headers.

**Power move.** Request the same resource twice back-to-back through the shared cache and watch the `Age` header. If it resets to near-zero on the second call, you caught a revalidation or a miss; if it climbs monotonically, you're being served one aging copy — and now you know the freshness window with a stopwatch instead of a guess.

**Blind spot.** Headers describe *intent and one hop's behavior*, not the whole chain's state. A correct `Cache-Control` on the origin response tells you nothing about a misconfigured CDN rule that overrides it, or an intermediate proxy caching against instructions. Headers tell you what should happen; they cannot confirm what every layer in the path actually did.

### `redis-cli MONITOR` and `SLOWLOG` — the wiretap and the confession log

**What it is.** `MONITOR` streams every command the Redis server receives in real time. `SLOWLOG` records commands that exceeded a latency threshold. Together they answer "what is the application *actually* asking Redis to do?" — which is frequently not what the code appears to do.

**How a staff engineer uses it.** `MONITOR` is how you catch the caching layer red-handed: the `GET` that never has a matching `SET` (population is broken), the write path that updates the DB but never invalidates the key (the source of your stale reads), the same key fetched forty times in one request (a missing in-process memo). You run it briefly against a staging Redis while reproducing a bug, read the command stream like a transcript, and see the lie in the sequence. `SLOWLOG` is for the other failure: a `KEYS *` or a giant `SMEMBERS` blocking the single-threaded server and stalling every other request.

**Power move.** Reproduce the exact user action once while `MONITOR` runs, then read the command sequence as a story. The bug in cache-aside code is almost always visible as a *missing or misordered command* — a delete that never fires, an update that races a read — and seeing the raw sequence makes the race concrete in a way that reading the source never does.

**Blind spot.** `MONITOR` is a genuine performance tax — it forces the server to fan out every command to your stream — so it lies about the very latency you might be measuring and must never be left running against a busy production instance. It also shows you commands, not *why* the app sent them; it catches the symptom in the wire, not the branch in the code.

### Redis `INFO` and keyspace analysis — the memory X-ray

**What it is.** `INFO` dumps the server's internal state: memory used vs the configured max, eviction counts, connected clients, keyspace sizes per database, and the hit/miss counters. The `redis-cli` helpers `--bigkeys` and `--hotkeys` sample the keyspace to find the entries eating memory or taking the most traffic, and `SCAN` walks keys incrementally without the blocking hazard of `KEYS`.

**How a staff engineer uses it.** When the miss ratio jumps for no code reason, this is where you look: you're almost certainly hitting the memory ceiling and the eviction policy is now throwing out entries faster than they earn their keep. `INFO` shows the eviction counter climbing and memory pinned at the max. `--bigkeys` finds the one accidentally-unbounded collection that's crowding everything else out. The staff instinct is that a *sudden* miss-ratio change is usually an eviction story, not a traffic story.

**Power move.** Track the eviction counter as a rate, not a total, and alert on it crossing zero. Any sustained eviction under an `allkeys` policy means your working set no longer fits — you are now paying origin cost for entries you *just* computed and immediately discarded, the worst of both worlds, and you want to know the hour it started, not discover it in a capacity review.

**Blind spot.** `SCAN` and the sampling helpers give you a *point-in-time, probabilistic* picture. `--hotkeys` samples; it can miss a key that's hot in bursts. And none of it reasons about correctness or TTL *design* — it tells you what's in memory and what's being evicted, never whether those TTLs were the right bet.

### CDN analytics and the purge API — the edge's black box recorder

**What it is.** The CDN's own dashboard reports hit/miss/stale ratios per region and per cache rule, and its purge mechanism (plus purge logs, where available) is how you invalidate content across the edge. The edge is the one tier you cannot SSH into, so its analytics are your only window.

**How a staff engineer uses it.** After a deploy, the question is never "did I purge?" but "did the purge reach *every* layer?" A CDN with an origin-shield tier can leave the shield warm after an edge-only purge, so edges refill from a stale shield and users still see old content while your purge reported success. You read the edge analytics per region to confirm freshness propagated, and you treat a purge as an operation with latency and a failure mode, not an instantaneous fact. For content that must be right, you prefer versioned/content-hashed URLs so there is nothing to purge — the new asset simply has a new name.

**Power move.** Bake a build identifier or version stamp into cacheable responses (a header or a hashed filename) so that after a deploy you can tell, from the response alone, whether you're being served the new build or an old cached one — turning "is the purge done?" from a nervous wait into a single observable check.

**Blind spot.** You are reading the vendor's aggregate, sampled view, usually with reporting lag. It cannot show you one specific user's edge node in real time, and it rarely proves a *negative* — that no stale copy survives anywhere in a global fleet. The edge's honesty ends where its dashboard's granularity does.

### Distributed tracing across tiers — the miss-cascade map

**What it is.** Tracing attaches a span to each hop of a request, so a single slow request becomes a timeline: browser → CDN → app cache → Redis → database. Each cache lookup can be its own span annotated with hit or miss.

**How a staff engineer uses it.** The multi-tier chain's characteristic pain is the tail: p50 is fine, p99 is terrible, and the average hides it. Tracing lets you pull the slow traces specifically and *see the cascade* — which tier missed, how far outward the miss travelled toward the origin, and where the milliseconds actually went. You instrument each tier's lookup as a span with a hit/miss tag before you need it, so that when the tail lights up you're reading a map instead of drawing one.

**Power move.** Tag each cache span with hit/miss and the key class, then filter your slow traces by "app-cache miss." The shared shape of the expensive requests jumps out immediately — usually one endpoint, one key pattern, one tier — and you've localized a fleet-wide latency problem to a single cache in minutes.

**Blind spot.** Tracing is typically *sampled*, so a rare stampede or a once-an-hour cold-fill can slip between sampled traces entirely. And a span tells you a tier missed; it does not tell you *why* the entry wasn't there — evicted, expired, never populated, or purged all look identical from the span alone.

### The load/concurrency harness — the stampede simulator

**What it is.** A test rig that fires many simultaneous requests at a single freshly-expired key against a *counting* origin — an origin that increments a counter each time it's actually called. It's the only tool that makes a stampede reproducible on demand instead of waiting for one in production.

**How a staff engineer uses it.** You use it to *prove* coalescing works before you ship it, not to admire throughput. The test asserts a hard invariant: N concurrent requests to one expired key must result in exactly *one* origin call, not N. Without the counting origin you'd never notice that your "single-flight" collapses correctly on the happy path but re-stampedes the instant the recompute throws. This harness is how single-flight, jittered TTLs, and early recomputation stop being claims and become verified behavior.

**Power move.** Make the counting origin *slow on purpose* and assert on the count, not the latency. Coalescing bugs hide in the window between the first miss and the first populate; a slow origin widens that window until the bug is deterministic instead of a one-in-a-thousand race you can never reproduce.

**Blind spot.** A harness models the stampede you *thought of*. It won't surface the cross-key correlated expiry (a thousand keys populated together all expiring on the same tick) unless you specifically build that scenario, and it runs in a clean environment free of the eviction pressure and network jitter that shape a real production herd.

### Clock/NTP verification — the freshness foundation

**What it is.** Every TTL decision is arithmetic on wall-clock time, so the machines must agree on the time. Checking NTP synchronization status confirms the clocks that decide "is this entry still fresh?" are actually aligned.

**How a staff engineer uses it.** This is the tool you reach for when freshness behaves *impossibly* — entries expiring seconds after they're written, or living well past their TTL, or cross-region coherence producing orderings that make no sense. Before spelunking the cache logic, you rule out the substrate: a node with a skewed clock computes `now + max-age` against a wrong `now`, and every freshness decision it makes is quietly corrupted. It's a five-minute check that saves a day of chasing a bug that was never in your code.

**Power move.** When two regions disagree about which write is newer under a Last-Write-Wins scheme, check the clock skew *first*. LWW is only as trustworthy as the timestamps it compares; a few seconds of drift silently drops the "older" write that was actually newer, and no amount of staring at the merge logic will reveal a fault that lives in the clock.

**Blind spot.** NTP confirms the clocks are close; it cannot make them identical, and it cannot rescue a design that assumed perfectly ordered global time. It tells you the substrate is sane, not that your coherence strategy tolerates the drift that remains.

---

## Choosing under pressure

When the pager goes off, the tool you reach for first is dictated by the *shape* of the symptom, not by preference:

- **"Users report stale data / just-saved changes vanish."** Header inspection first — read `Cache-Control`, `Age`, and which layer served it off the wire for the exact URL and user. This is usually a read-your-writes violation or a missing invalidation, and the headers localize it to a tier before you touch any code. Then check whether the write path fires an invalidation at all (`MONITOR` in staging).

- **"Latency spiked / the origin is on fire."** Hit ratio and origin request rate on one overlaid chart, first move. Either the hit ratio collapsed (a key-fragmentation or eviction story — go to `INFO` and keyspace analysis next) or a hot key expired and stampeded (go to the concurrency harness to confirm coalescing regressed). The overlay tells you which of the two in one glance.

- **"One user is seeing another user's data."** Stop and treat it as a leak, not a caching quirk — header inspection for a `private`/`public` mistake and a `Vary`/cache-key review at the shared tier. This is the one failure where you mitigate first (see the debugging playbook) and investigate second, because every second it continues is another exposure.

- **"Freshness is behaving impossibly — expiring early or never."** Clock/NTP check before anything else, because a skewed clock corrupts every TTL decision downstream and mimics a dozen other bugs. Rule out the substrate, then look at TTL design.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation — by then the evidence you needed has already streamed past. You configure these *before* you need them, so a 2 a.m. investigation is a matter of reading gauges rather than installing them:

- **Hit ratio and origin request rate on a shared dashboard, per key class, with deploy markers.** Global aggregates hide the one endpoint that's broken. Per-class visibility and deploy annotations are what let you say "it started with the 14:03 release" instead of "sometime this week."

- **A per-tier hit/miss span tag in your tracing, wired at every cache lookup.** Adding it during a tail-latency incident means you have no historical traces to compare against. Wire it once and every future investigation starts with a map.

- **Eviction-rate and memory-headroom alerts on Redis.** Sustained eviction is the silent hit-ratio killer. An alert on eviction-rate crossing zero warns you while there's still headroom to act, instead of after the miss storm has already hammered the origin.

- **A version/build stamp baked into cacheable responses.** This is the cheapest possible way to answer "is this the new content or a stale copy?" after every deploy — trivially added in advance, impossible to retrofit onto content already sitting in a global edge cache.

- **A standing load/concurrency harness in CI for your hottest keys.** Coalescing and jittered-TTL protections rot silently; a refactor removes the single-flight guard and nothing fails until the next traffic spike. A harness that asserts "one origin call for N concurrent misses" catches the regression at merge time, not in production.

- **NTP monitoring on every node that computes freshness.** A clock alert is a one-line configuration that turns a class of impossible-seeming, day-consuming bugs into an obvious, self-announcing one.

The pattern across all six: the difference between a staff engineer and a strong mid-level one during a cache incident is rarely raw debugging speed. It is that the staff engineer instrumented the system months earlier, so the incident is a *reading* exercise, not an *archaeology* one.

---

## See also

- [Concepts ladder — the ten rungs these tools serve](./concepts.md)
- [Debugging at staff level — the playbook that puts these instruments to work](./debug.md)
- [Dictionary — every term used here, defined](./dictionary.md)
- [L05: cache stampede & coalescing](./lessons/L05-stampede-coalescing.md)
- [L06: multi-tier caching](./lessons/L06-multi-tier-trace.md)
- Sibling guides: [Redis](../redis/_index.md) · [Backend performance](../backend-performance/_index.md) · [SRE & reliability](../sre-reliability-engineering/_index.md)

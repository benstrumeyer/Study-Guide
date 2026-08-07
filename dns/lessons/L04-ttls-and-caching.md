# TTLs and Caching
> Every DNS answer ships with an expiry date, and a dozen strangers between you and the truth are all allowed to serve leftovers until it passes.

**Tier:** 4/10 - Cache Rules Everything | **Lesson handle:** `dns-ttls-caching`

## Intuition

Think back to the phone book (Rung 1). A real phone book is printed once a year, then copied onto everyone's shelf. When you move house, the phone book doesn't update — everyone keeps calling your old number until their copy is replaced. DNS works the same way, except every single answer carries its own tiny expiration sticker: "this fact is good for 300 seconds" or "this fact is good for 24 hours." That sticker is the **TTL** — time to live.

Why does DNS bother with this? Because the alternative is unbearable. In Rung 2 you walked the full resolution path: stub → recursive → root → TLD → authoritative. That walk costs multiple network round trips. If every one of the billions of lookups per second on the internet did the full walk, the root and TLD servers would melt, and every page load would pay tens to hundreds of milliseconds of DNS tax before a single byte of HTTP moved. Caching is the reason DNS scales at all: almost every answer you receive in real life comes from somebody's cache, not from the authoritative server.

The price of that scale is **eventual consistency**. When you change a record, you are not "pushing an update" to the world — nothing in DNS pushes to caches. You are merely changing the answer the authoritative server will give *the next time someone asks it*. Every cache in the world that already holds the old answer is fully entitled — by the protocol — to keep serving it until the old answer's TTL runs out. That's why the single most common DNS complaint in every ops channel ever is:

> "I changed the record twenty minutes ago and it *still* points at the old server."

That's not a bug. That's DNS working exactly as designed. This lesson is about internalizing that design so deeply that you plan around it instead of being surprised by it — and about the sneaky extra layers (browsers, operating systems, language runtimes, connection pools) that cache DNS answers *on top of* the caches the protocol knows about.

There's also a mirror-image mechanism most people don't know exists: DNS caches remember *failures* too. "That name does not exist" (NXDOMAIN) is itself a cacheable fact, with its own TTL, governed by its own rules (**negative caching**, RFC 2308). Create a brand-new record, test it too early, get NXDOMAIN — and now your own resolver will keep telling you the name doesn't exist for a while even though it does now. If you've ever created a record and then "broken it worse" by testing it, this is what happened to you.

## What's actually happening

### The TTL is part of the record

Every resource record in a zone carries a TTL, set by the zone's operator. In zone-file syntax it's the number after the name (or inherited from a `$TTL` default at the top of the file):

```
www.example.com.    300    IN  A     203.0.113.10
example.com.        3600   IN  MX    10 mail.example.com.
```

The `300` means: any cache that receives this answer may store it and serve it to others for up to 300 seconds without asking again. The TTL travels *with the answer* in the DNS response. Crucially, a well-behaved cache **counts the TTL down**: if a recursive resolver fetched the record 200 seconds ago, and your stub asks now, the resolver hands you the answer with a remaining TTL of 100, not a fresh 300. (This is exactly how `dig` lets you spot a cached answer — run the same query twice and watch the TTL number shrink between runs. A TTL that snaps back to the full value means the cache just refreshed from upstream.)

Two protocol details worth knowing:

- **TTLs apply to the whole RRset.** All records of the same name and type (say, four A records for `www.example.com`) form one RRset and are cached and expired as a unit, with one TTL. You can't give one address in the set a shorter fuse than its siblings.
- **CNAME chains multiply the moving parts.** If `www.example.com` is a CNAME to `lb.hosting-provider.net`, the CNAME record has one TTL and the target's A record has *another*, often set by a different organization. The effective staleness of the final answer is governed by both.

### The layers, from your code outward

Here is the part that separates people who "know DNS has caching" from people who can actually debug it: there is not one cache. There is a *stack* of caches, and each layer obeys (or ignores) the TTL according to its own rules.

```mermaid
graph TD
    A[Application code] --> B[Language runtime / library cache<br/>e.g. JVM, connection pools]
    B --> C[Browser DNS cache<br/>if the app is a browser]
    C --> D[OS stub resolver cache<br/>systemd-resolved, Windows DNS Client, mDNSResponder]
    D --> E[Recursive resolver cache<br/>ISP resolver, corporate resolver, 1.1.1.1 / 8.8.8.8]
    E --> F[Authoritative server<br/>the actual source of truth]

    B -.->|"may ignore TTL entirely"| B
    E -.->|"may clamp TTLs to its own min/max"| E
```
**The takeaway: your request passes through up to five caching layers before reaching the truth, and the layers closest to your code are the least likely to honor the TTL.**

Walk the layers:

**1. Application runtimes and libraries.** The most dangerous layer, because it's invisible and often TTL-oblivious. The classic example: the Java virtual machine historically cached successful DNS lookups *forever* by default when a security manager was enabled, and for a small number of seconds otherwise — configurable via the `networkaddress.cache.ttl` security property. A long-running JVM service that resolved your database hostname at startup could keep using that IP for the life of the process, no matter what you did to the record. Other runtimes have their own quirks; and independent of DNS entirely, **connection pools and keep-alive connections** pin the *already-resolved* IP: an open TCP connection never re-resolves. You can set every TTL to 1 second and a service holding a warm connection pool to the old IP will happily keep using it until the connections die. This is why "we flipped DNS for the failover but half the traffic never moved" is such a common postmortem line.

**2. The browser.** Browsers keep their own short-lived DNS cache (typically on the order of seconds to a minute, deliberately short) plus things that *behave* like DNS caching: open keep-alive connections, and speculative pre-resolution. When a user says "it works in Chrome but not curl" or vice versa, divergence between the browser's cache and the OS cache is a frequent cause.

**3. The OS stub resolver cache.** Windows runs a system DNS Client cache (`ipconfig /displaydns` to inspect, `ipconfig /flushdns` to clear). Modern Linux distributions commonly run `systemd-resolved` (`resolvectl flush-caches`); macOS has `mDNSResponder`. These generally honor TTLs. This is the layer people flush when they say "flush your DNS" — useful, but note it's only one layer of five.

**4. The recursive resolver.** The big one. This is the shared cache serving your whole ISP, office, or everyone using a public resolver. It honors TTLs — mostly. Two caveats that matter operationally: many resolvers **clamp** TTLs, enforcing a maximum (so your 7-day TTL might be treated as, say, 1 day) and sometimes a minimum (so your 5-second TTL might be rounded up), to protect their own cache efficiency. And because large resolver services run many independent cache nodes behind one anycast IP, two consecutive queries from you can hit two different caches with different amounts of TTL remaining — which is why answers sometimes appear to "flap" between old and new during a change.

**5. The authoritative server.** The source of truth. It doesn't cache — it *answers from the zone*. When you edit a record at your DNS host, this is the only place the change lands immediately. Everything above it decays toward the new truth at TTL speed.

> **Common misconception:** "DNS propagation takes 24-48 hours." There is no such thing as propagation in DNS — no process walks the internet distributing your update. What exists is *expiry*: every cache holding the old answer serves it until that answer's TTL runs out, then fetches the new one on the next miss. The worst-case time for the world to converge is (roughly) the old record's TTL, plus resolver clamping, plus TTL-ignoring runtimes. The "48 hours" folklore comes from the one case where it's sort of true — changing NS delegation at a registry, where the *parent's* NS TTLs (often two days at TLDs) and registry publishing schedules dominate. For an ordinary A-record change with a 300-second TTL, world convergence in minutes is normal.

### The life of a cached answer

```mermaid
stateDiagram-v2
    [*] --> Miss: name not in cache
    Miss --> Fresh: fetch from upstream,\nstore with TTL
    Fresh --> Fresh: serve from cache,\nTTL counts down
    Fresh --> Expired: TTL reaches 0
    Expired --> Fresh: next query triggers\nre-fetch of current truth
    Miss --> NegativeCached: upstream says NXDOMAIN /\nNODATA (cached per RFC 2308)
    NegativeCached --> NegativeCached: serve "does not exist"\nuntil negative TTL expires
    NegativeCached --> Fresh: negative TTL expires,\nre-query finds the record
```
**The takeaway: a cache entry is either fresh (served without asking), expired (re-fetched on next demand), or a cached *failure* — and cached failures block you from seeing a record you just created.**

Note what's *not* in that diagram: no "push," no "invalidate from origin." Expiry is purely local and lazy — an entry isn't even re-fetched at expiry, only on the next query after expiry.

### Negative caching: remembering what doesn't exist

When the authoritative server answers "no such name" (**NXDOMAIN**) or "the name exists but has no records of that type" (**NODATA**), resolvers cache that too. They must — otherwise every typo'd hostname and every misconfigured app hammering a nonexistent name would send the full query load straight through to authoritative servers, and (as Rung 9 will show) systems like Kubernetes generate *enormous* volumes of queries for names that don't exist.

How long is a "no" remembered? RFC 2308 defines it: the negative-cache TTL is the **lesser of the SOA record's MINIMUM field and the SOA record's own TTL**, and the authoritative server includes the SOA in the authority section of the negative response so the resolver knows the number. That MINIMUM field (the last number in the SOA) originally meant "default TTL for all records in the zone"; RFC 2308 repurposed it to mean "how long to cache negative answers." Many zones ship with defaults like 3600 (an hour) or more.

The operational trap, concretely: you're about to launch `api.newproduct.example.com`. An engineer tests it *before* the record is created — NXDOMAIN, cached by the office resolver for the full negative TTL. You then create the record. The authoritative server now answers correctly, `dig @<authoritative-server>` proves it — but the office resolver keeps saying NXDOMAIN until its cached "no" expires. From the inside this looks *exactly* like "the record didn't take," and the instinctive response (test it again!) just confirms the cached lie. If your SOA MINIMUM is an hour, that's an hour of self-inflicted confusion.

Rule of thumb that falls out of this: **never query a name you're about to create through a shared resolver.** Query the authoritative server directly (Rung 6 shows the `dig @server` syntax) or just wait until the record exists.

### Choosing TTLs: the actual tradeoff

TTL choice is a dial between two costs:

| | Long TTL (hours-days) | Short TTL (30s-5min) |
|---|---|---|
| Query load on your authoritative servers | Low | High |
| Latency for users | Excellent (mostly cache hits) | Slightly worse (more full lookups) |
| Speed of planned changes | Slow — world converges over hours | Fast — world converges in minutes |
| Speed of *emergency* changes (failover) | Terrible | Good (within the limits of TTL-ignoring layers) |
| Blast radius of publishing a *wrong* record | Huge — the mistake is cached everywhere for hours | Contained — the mistake ages out quickly |
| Resilience if your authoritative DNS goes down | Better — cached answers keep working for a while | Worse — caches drain fast, then everything fails |

That last row deserves emphasis because it's the one people forget: caches are a *buffer against your own DNS provider's outage*. If all your TTLs are 30 seconds and your authoritative provider has a bad hour, the whole world forgets your addresses within 30 seconds of the outage starting. With a 24-hour TTL, most users coast through on cached answers and barely notice. Aggressively short TTLs everywhere trade away this shock absorber — and note the asymmetry hiding in the table: a long TTL makes *your mistakes* long-lived too. Publishing a wrong record with a 24-hour TTL is one of the classic self-inflicted outage shapes (Rung 10), because there is no recall button.

Reasonable defaults in practice: stable records that rarely change (MX, NS, TXT verification records) run long — an hour to a day. Records that participate in failover or frequent deploys run short — 60-300 seconds. Records behind a health-checked traffic-management layer (where the DNS provider itself swaps answers on failure) are typically very short, 30-60 seconds, because fast convergence *is the feature*.

## The workflow (copy this)

**The zero-downtime record migration.** This is the canonical TTL exercise — moving `www.example.com` from old IP `203.0.113.10` to new IP `198.51.100.20` without an interruption window. The whole trick is: *lower the TTL long before you change the value.*

```mermaid
flowchart TD
    A["1. Check current TTL<br/>dig www.example.com A<br/>note the TTL, e.g. 3600"] --> B["2. Lower TTL only, don't change the value<br/>3600 → 300"]
    B --> C["3. WAIT at least one OLD TTL<br/>(3600s) so every cache holding the<br/>old long-TTL answer has expired it"]
    C --> D["4. Prepare the new target<br/>new IP serving traffic, tested directly"]
    D --> E["5. Change the record value<br/>A: 203.0.113.10 → 198.51.100.20"]
    E --> F["6. Watch convergence<br/>dig via several resolvers +<br/>traffic/logs on OLD server draining"]
    F --> G{"Old server traffic<br/>near zero after a few<br/>× new TTL?"}
    G -- "yes" --> H["7. Raise TTL back up<br/>300 → 3600 once stable"]
    G -- "no, traffic persists" --> I["Suspect TTL-ignoring layers:<br/>long-lived connections, runtime caches,<br/>hardcoded IPs — keep old server up<br/>and investigate before decommission"]
    H --> J["8. Decommission old server<br/>only after a long quiet period"]
```
**The takeaway: the wait in step 3 is the step everyone skips — lowering a TTL does nothing for caches that already hold the old, long-TTL answer; you must outwait the *old* TTL before the change becomes fast.**

Narrated:

1. **Measure first.** `dig www.example.com A` and note the TTL in the answer. Query the authoritative server directly (`dig @ns1.example-dns-host.com www.example.com A`) to see the *configured* TTL rather than a counted-down cached remainder.
2. **Lower the TTL without touching the value.** This is a safe, invisible change — same answer, shorter sticker.
3. **Wait out the old TTL.** If the old TTL was 3600, caches populated a second before your TTL change will serve the 3600-second version for up to an hour. Only after that hour is the whole world holding short-TTL copies. (Being generous — waiting a few multiples, or a day for a critical migration — costs nothing and absorbs resolver clamping.)
4. **Stand up the new destination fully** — serving, tested by IP directly, TLS certificates valid for the name.
5. **Flip the value.** Now convergence happens at new-TTL speed: minutes, not hours.
6. **Verify from multiple vantage points** — your own resolver, a couple of public resolvers, and the authoritative server. Expect brief flapping as different resolver cache nodes expire at different moments. The *real* signal is traffic: watch the old server's access logs drain.
7. **Raise the TTL back** once you're confident, to reclaim cache efficiency and outage-buffering.
8. **Keep the old server alive well past "zero DNS reasons for traffic to arrive."** The stragglers still hitting it are your TTL-ignoring layers: un-restarted JVMs, warm connection pools, someone's hardcoded IP. Decommissioning early converts those from "silent tech debt" into "outage."

The same lower-wait-change-raise shape applies to bigger moves (changing NS records to a new DNS provider), with the added wrinkle that the parent zone's NS TTLs — which you don't control and which are often long — dominate the timeline.

## Produce the artifact

Do this now, on any machine with `dig` (macOS/Linux, or `nslookup`/`Resolve-DnsName` equivalents on Windows). You will produce a short **cache-layer observation log** — a text file proving you can see TTL countdown, layer divergence, and negative caching with your own eyes.

1. **Watch a TTL count down.** Pick a real domain you don't control (your own site, or any well-known one). Run `dig example.com A` twice, ~20 seconds apart, against your default resolver. Record both TTL values. If the second is smaller, you caught the recursive resolver counting down a cached entry. If it reset upward, you caught a cache miss/refresh (or landed on a different cache node — note that too, it's a real phenomenon).
2. **Compare cached vs authoritative.** Find the domain's nameservers (`dig example.com NS +short`), then query one directly: `dig @<that-nameserver> example.com A`. Record the TTL. This is the *configured* TTL — full, never counted down, because authoritative servers answer from the zone, not a cache. Write one sentence: how much of the configured TTL had your resolver's copy already burned?
3. **Catch a negative cache in the act.** Query a name that doesn't exist: `dig doesnotexist-$RANDOM.example.com` (any gibberish label). Look at the AUTHORITY section of the NXDOMAIN response — you'll see the zone's **SOA record** attached, exactly as RFC 2308 requires. Record the SOA's last field (MINIMUM) and the SOA's TTL in that response; the smaller of the two is how long your resolver will remember this "no."
4. **Write the log.** Five to ten lines: the three observations, the numbers you saw, and one sentence each on what they demonstrate. If any observation didn't match prediction (TTL reset instead of counting down, for instance), write your best explanation — anomalies here are usually multi-node resolver caches, and recognizing that is the lesson.

You're done when your log demonstrates all three phenomena and you can explain each in one sentence without looking anything up.

## Pitfalls

- **Treating "propagation" as a thing you wait for rather than a thing you schedule.** Convergence time = old TTL, and you control the old TTL — *if you lowered it in advance*. Lowering the TTL at the same moment you change the value achieves nothing; the caches holding the long-TTL answer never saw your new TTL.
- **Testing a not-yet-created name through your normal resolver.** You seed a negative-cache entry that then hides the record after you create it. Test against the authoritative server, or don't test early.
- **Assuming flushing your OS cache fixed it for everyone.** You flushed one layer on one machine. The recursive resolver your whole office shares still holds the old answer, as do every resolver worldwide with an unexpired copy.
- **Forgetting the TTL-oblivious layers.** JVM-style runtime caches, singleton HTTP clients that resolve once, connection pools, and keep-alive connections all outlive TTL expiry. DNS-based failover plans that don't account for "clients that never re-resolve" fail in exactly the emergency they were designed for. The fix lives in the application layer (bounded connection lifetimes, runtime cache TTL settings), not in DNS.
- **Setting every TTL to 60 seconds "to be safe."** You've traded away the cache buffer that keeps your names resolving during an authoritative-DNS outage, multiplied your authoritative query bill, and gained nothing for records that change twice a year.
- **Believing a resolver must honor your TTL exactly.** Clamping is common at both ends. Design migrations to tolerate a resolver that stretches your 60-second TTL to several minutes.
- **Decommissioning the old endpoint as soon as `dig` looks right everywhere.** `dig` shows you DNS truth, not connection truth. Drain by observing traffic, not by observing records.

## Terms used

- **TTL (time to live)** — per-RRset expiry, in seconds, attached to every DNS answer; the maximum time a cache may serve it without re-asking.
- **RRset** — all records sharing a name and type, cached and expired as one unit with one TTL.
- **Stub resolver** — the minimal DNS client in your OS (Rung 2); typically fronted by a small OS-level cache.
- **Recursive resolver** — the shared server that does the full resolution walk and holds the big cache (Rung 2).
- **Authoritative server** — the server that hosts the zone and answers from configured data, not cache; the source of truth (Rung 2, deepened in Rung 5).
- **NXDOMAIN** — response code meaning "this name does not exist."
- **NODATA** — the name exists but has no records of the queried type (technically NOERROR with an empty answer).
- **Negative caching** — caching NXDOMAIN/NODATA answers, per RFC 2308.
- **SOA MINIMUM** — the last numeric field of the SOA record; per RFC 2308, combined with the SOA's own TTL (take the lesser) it sets the negative-cache duration for the zone.
- **TTL clamping** — a resolver enforcing its own minimum and/or maximum on TTLs it caches, overriding the published value.
- **Convergence** — the process of world caches expiring old answers and picking up the new one; what people misname "propagation."

## Going deeper

- **RFC 1034 §5 and RFC 1035** — the original caching model: TTLs, counting down, answering from cache.
- **RFC 2308, "Negative Caching of DNS Queries"** — short and readable; the definitive word on NXDOMAIN caching and the repurposed SOA MINIMUM field.
- **Liu & Albitz, *DNS and BIND*** — the chapters on zone data and TTL selection give the operator's-eye view of TTL strategy.
- **Rung 6 (dig Detective)** builds the tooling to interrogate each cache layer directly — `@server` to bypass caches entirely is the key move this lesson kept gesturing at.
- **Rung 9 (DNS in Kubernetes)** shows negative caching at industrial scale: `ndots:5` search-domain expansion means clusters generate floods of NXDOMAIN answers, and negative caching is what keeps that survivable.
- **Rung 10 (Outage Anatomy)** revisits TTL strategy as an availability decision: TTLs as blast-radius control and as the shock absorber during authoritative outages.
- For the runtime-cache rabbit hole, read your own platform's documentation on DNS caching (for JVM services: the `networkaddress.cache.ttl` security property) and your HTTP client's connection-pool lifetime settings.

## Check yourself

1. You change an A record whose TTL was 3600 seconds. Roughly how long until essentially all resolvers worldwide return the new value, and why can't it happen faster?
2. Name the five caching layers between application code and the authoritative server, and identify which are most likely to ignore TTLs entirely.
3. What determines how long a resolver caches an NXDOMAIN answer, and which RFC defines it?
4. Why does querying a name *before* creating its record make the record appear broken *after* you create it?
5. Your team proposes setting all TTLs to 30 seconds so that any future change is fast. Give two concrete costs of this policy.

<details><summary>Answers</summary>

1. Up to ~3600 seconds (one old TTL) after the change, because caches that fetched the old answer just before your change may legally serve it until their copy's TTL expires — nothing pushes updates to caches; they only expire. (Resolver clamping and TTL-ignoring runtimes can stretch the tail further.)
2. Application runtime/library caches (and connection pools), browser cache, OS stub-resolver cache, recursive resolver cache, then the authoritative server (which doesn't cache — it's the truth). The layers nearest the code — runtime caches and connection pools/keep-alive connections — are the most likely to ignore TTLs, since they may resolve once and hold the result or the connection indefinitely.
3. RFC 2308: the negative-cache TTL is the lesser of the zone's SOA MINIMUM field and the TTL of the SOA record itself, delivered in the authority section of the negative response.
4. The early query returns NXDOMAIN, which the resolver caches for the zone's negative TTL. After you create the record, the authoritative server answers correctly, but your resolver keeps serving the cached "does not exist" until the negative entry expires — so the record looks broken from behind that resolver.
5. Any two of: you lose the cache buffer that keeps names resolving during an authoritative-DNS outage (caches drain within 30 seconds of the outage starting); query load and cost on authoritative servers rises sharply; users pay more full-resolution latency; and resolvers may clamp such short TTLs upward anyway, so you don't even reliably get the fast convergence you paid for.

</details>

## TL;DR

- Every DNS answer carries a TTL; caches may serve it until the TTL expires, and well-behaved caches count it down.
- Nothing pushes DNS updates — "propagation" is really *expiry*: worst-case convergence ≈ the old record's TTL.
- Five layers cache between your code and the truth: runtime/library, browser, OS stub, recursive resolver, then the authoritative server (truth, no cache).
- The layers closest to your code (JVM-style runtime caches, connection pools, keep-alive connections) are the most likely to ignore TTLs entirely — DNS failover plans must account for clients that never re-resolve.
- Resolvers may clamp your TTLs to their own min/max; multi-node resolver caches make answers flap during changes.
- Failures are cached too: NXDOMAIN/NODATA are remembered for min(SOA MINIMUM, SOA TTL) per RFC 2308 — never test a name before creating it, except directly against the authoritative server.
- Migration playbook: lower TTL first → wait out the *old* TTL → change the value → verify by draining traffic, not by `dig` → raise TTL back → decommission late.
- TTL choice is a dial: long = cache efficiency + outage buffering + slow changes and long-lived mistakes; short = fast changes + higher load and no shock absorber.
- Flushing your local cache fixes one layer on one machine; the world's resolvers converge on their own schedule.

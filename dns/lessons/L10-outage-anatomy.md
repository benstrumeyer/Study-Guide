# Outage Anatomy and Architecture
> Why "it's always DNS," the handful of shapes DNS outages actually take, and how to design a zone — and a 3 a.m. debugging doctrine — that survives them.

**Tier:** 10/10 - Outage Epicenter | **Lesson handle:** `outage-anatomy`

## Intuition

"It's always DNS" is an ops meme, but it's not really a complaint about DNS being badly engineered. DNS is one of the most successful distributed systems ever built — a globally replicated, hierarchical, cached database that has scaled roughly nine orders of magnitude since RFC 1034/1035 without a redesign. The meme is really about *position*.

DNS sits at the front of every single request. Before your browser can open a TCP connection, before your service can call an API, before your monitoring agent can phone home, something resolves a name. That means DNS is where *every other failure first becomes visible*. A dead load balancer, a botched BGP announcement, an expired certificate on a management plane — from the outside, all of these often present as "the name doesn't resolve" or "the name resolves but nothing answers." DNS gets blamed the way the messenger gets shot.

But DNS also earns some of the blame honestly, for three structural reasons:

1. **It's global and eventually consistent.** One bad record push propagates to thousands of caches you don't control, each holding the mistake until its TTL runs out. There is no "undo" button that reaches into a stranger's cache.
2. **It's cached at many layers** (browser, OS, recursive resolver, application runtime — Rung 4). So failures are *smeared over time*: some users break immediately, some break an hour later, some never notice. That makes outages confusing to diagnose, because the symptom set is inconsistent by design.
3. **It's a dependency of its own repair tools.** Your VPN, your SSH bastion, your cloud console, your chat tool for coordinating the incident — they all resolve names too. The nastiest DNS outages are the ones where fixing DNS requires services that need DNS.

Rungs 1–9 gave you the mechanism. This rung is about judgment: recognizing the recurring outage shapes, designing so they hurt less, and having a debugging doctrine you can execute half-asleep.

## What's actually happening

### The recurring outage shapes

Study public postmortems for a few years and the same handful of shapes recur. The names and companies change; the anatomy doesn't.

**Shape 1 — The bad record push.** Someone changes a record (or an automation pipeline does) and the change is wrong: a typo'd IP, an A record pointing at a decommissioned load balancer, a CNAME to a target that no longer exists, a wildcard that swallowed names it shouldn't. The push itself is instant at the authoritative servers; the *damage* propagates outward as caches expire their old (correct) answer and pick up the new (broken) one. The cruel part is the asymmetry: the rollback propagates on the same schedule. If the record had a long TTL, the world un-breaks slowly even after you fix it. This is the most common shape and the one most preventable by process: staged rollout, validation before push, and TTLs deliberately lowered *before* planned changes (Rung 4's migration strategy).

**Shape 2 — The expiry.** Something time-based lapsed. Two dominant sub-shapes:
- **Domain registration expiry.** The domain itself lapses at the registrar, the registry pulls the delegation, and the entire zone vanishes from the internet. This has happened to household-name companies. It's an org failure (billing email went to a dead mailbox), not a technical one — which is exactly why monitoring must cover it.
- **DNSSEC signature expiry** (Rung 7). RRSIGs have validity windows. If re-signing automation dies quietly and signatures expire, every *validating* resolver starts returning SERVFAIL while non-validating resolvers still work fine. The result is the most confusing symptom pattern in DNS: the zone is down for some fraction of the internet and perfectly healthy for the rest, and both groups have dig output "proving" they're right. Botched DNSSEC key rollovers and mismatched DS records in the parent produce the same split. This shape is why many teams that enable DNSSEC treat the signing pipeline as production-critical infrastructure with its own alerting.

**Shape 3 — The self-lockout (circular dependency).** The most famous modern example is qualitatively this: a large operator's backbone change withdrew the routes to its own authoritative DNS servers, the names for *everything* — including internal tooling, and reportedly even systems involved in physical building access — stopped resolving, and engineers had to physically reach the machines to recover. You don't need to be a hyperscaler to build this trap. Common small-scale versions:
- The DNS management console is at `dns.example.com`, hosted in the zone that's broken.
- The VPN endpoint you need to reach the DNS servers is a name in the broken zone.
- Your secrets manager (holding the DNS provider API key) is resolved via the broken zone.
- Your team coordinates in a chat tool... whose SSO redirects through a name in the broken zone.

The defense is *out-of-band access*: literal IP addresses written down somewhere that doesn't need DNS, a break-glass credential path, and at least one management path that doesn't traverse your own zone.

**Shape 4 — The resolver overload cascade.** DNS load is normally invisible because caching absorbs almost all of it. Anything that defeats caching converts a trickle into a flood:
- An attack or bug generating queries for *random nonexistent subdomains* punches through caches (every name is unique, nothing is cacheable except the negative answers) and lands every query on the authoritative servers.
- A recursive resolver restart, or mass TTL expiry after an outage, produces a thundering herd of cache misses — the "retry storm" where clients, getting SERVFAIL, retry aggressively and multiply the load that caused the SERVFAIL.
- In Kubernetes (Rung 9), the `ndots:5` multiplier means one misbehaving app can generate five times the query volume you'd naively expect, and conntrack exhaustion turns that into cluster-wide resolution flakiness.

The signature of this shape: intermittent SERVFAIL/timeout, latency spikes, and the system getting *worse* as clients retry. Negative caching (RFC 2308) is your friend here — it's the only thing standing between a random-subdomain flood and your authoritative servers — which is why the SOA minimum/negative-TTL field is a real operational tuning knob, not trivia.

**Shape 5 — The provider outage.** Your records are perfect, your zone is signed, and none of it matters because your sole managed-DNS provider is down — historically, most visibly, under a massive DDoS against the provider itself. The 2016 attack on a major managed-DNS provider took a large slice of well-known websites offline simultaneously, not because any of them did anything wrong, but because they all had the same single point of failure in their NS records. The lesson that industry actually absorbed from it: authoritative DNS can be multi-provider, because the protocol has always supported multiple NS records served by unrelated organizations.

```mermaid
flowchart TD
    A[DNS-shaped outage] --> B{Which shape?}
    B -->|Wrong answer served| C[Shape 1: Bad record push<br/>fix record, then wait out TTLs]
    B -->|Zone vanished entirely| D{For everyone?}
    D -->|Everyone| E[Shape 2a: Registration lapse or<br/>delegation pulled — check registrar/whois]
    D -->|Only some resolvers,<br/>SERVFAIL pattern| F[Shape 2b: DNSSEC expiry or<br/>broken chain — check RRSIG dates, DS match]
    B -->|Can't reach the tools<br/>needed to fix it| G[Shape 3: Self-lockout —<br/>go to out-of-band runbook]
    B -->|Intermittent timeouts,<br/>worsening under retries| H[Shape 4: Overload cascade —<br/>find the query flood source]
    B -->|Records fine but<br/>NS servers unreachable| I[Shape 5: Provider outage —<br/>activate secondary provider]
```
**Every DNS outage you will ever debug collapses into one of five shapes, and each shape has a different first move.**

### Why TTL strategy is a genuine tradeoff, not a setting

Rung 4 covered mechanics; here's the architect's view. TTL is a dial between two failure modes:

- **Long TTLs** (hours+) make you resilient to Shape 5 — if your authoritative servers go dark, the world's caches keep serving your records for hours, and many users never notice. They also reduce authoritative load. The price: Shape 1 mistakes and emergency migrations propagate agonizingly slowly.
- **Short TTLs** (seconds to a few minutes) make changes fast and enable health-checked failover — but they turn your authoritative DNS into a hard runtime dependency. If it blips, caches empty within a minute and *everything* stops resolving. Short TTLs also multiply query volume, which raises cost with managed providers and raises exposure to Shape 4.

There is no universally right answer, which is exactly why it deserves a deliberate policy rather than the provider default. A common, defensible pattern:

| Record | TTL posture | Reasoning |
|---|---|---|
| NS records, apex | Long (hours to a day) | Change ~never; long TTL = survives provider blips |
| MX, TXT (SPF/DKIM/verification) | Long-ish (hours) | Rarely change; mail retries anyway |
| A/AAAA behind health-checked failover | Short (30–60s) | The whole point is fast failover |
| Stable service endpoints | Medium (5–60 min) | Balance change agility vs. cache resilience |
| Anything about to be migrated | Lowered in advance, raised after | Rung 4's migration play |

And remember the caveat that keeps this humble: TTLs are advisory. Some resolvers clamp them up, some clamp down, and some application runtimes cache forever regardless (the classic JVM-pins-an-IP-until-restart problem). Design for "most of the world honors TTLs, some of it doesn't."

### Resilience architecture: the checklist that postmortems keep re-writing

Every one of these exists because some public postmortem ends with it as an action item.

1. **Multi-provider (or provider-run anycast) authoritative DNS.** List NS records from two unrelated providers, kept in sync (via a primary-with-AXFR arrangement, or infrastructure-as-code pushing to both APIs). Resolvers automatically retry across NS records, so losing one provider degrades latency, not availability. If two providers is operationally too heavy, at minimum use a provider whose authoritative fleet is anycast across many sites — that's what makes single-provider survivable at all.
2. **Health-checked failover with eyes open.** DNS-based failover (provider polls your endpoint, swaps the record when it fails) works, but it's bounded below by TTL + cache behavior — it's a "minutes" tool, not a "seconds" tool. For seconds-level failover you want anycast or load balancers *behind* a stable name, not DNS gymnastics.
3. **Staged record rollout.** Treat DNS changes like code deploys: change goes through review; push to a low-traffic name or a subset first where the provider supports weighted answers; verify against the authoritative servers directly with dig (Rung 6); then promote. Never "edit prod zone in the web console at 5 p.m. Friday."
4. **Monitor from outside your own zone.** An external probe that resolves your key names through public resolvers, from multiple networks — because your internal monitoring resolves through your internal path and will cheerfully report green during a split-horizon or DNSSEC-validation outage that only external users see. Also monitor: domain expiry dates, DS/DNSKEY consistency, RRSIG expiry windows, and NS-record reachability of each provider independently.
5. **Out-of-band access.** A printed/offline runbook with the literal IPs of DNS provider APIs or your name servers, registrar login path, break-glass credentials, and a coordination channel that doesn't depend on your own domain. Test it once a quarter; an untested break-glass path is a decorative one.
6. **Deliberate negative-caching posture.** Know your SOA negative TTL. Too high, and a briefly-missing record stays "missing" in caches long after you fix it (a genuinely nasty variant of Shape 1: you *added* the record, but the world cached the NXDOMAIN). Too low, and you lose your shield against nonexistent-name floods.

> **Common misconception:** "We set all our TTLs to 60 seconds, so we can fix any DNS mistake within a minute." Two things are wrong with this. First, short TTLs cut both ways — they make your *entire estate* dependent on your authoritative DNS answering constantly, converting any provider blip into an instant global outage that long TTLs would have papered over. Second, the world doesn't fully obey you: resolvers that clamp TTLs, ISP caches that hold answers longer, and application runtimes that never re-resolve mean the long tail of a bad push outlives your TTL regardless. Short TTLs shrink the blast radius of Shape 1 while enlarging the blast radius of Shape 5. That's a tradeoff to choose per-record, not a safety setting.

### The self-lockout, step by step

Because Shape 3 is the one that turns a 20-minute incident into an all-nighter, it's worth seeing the dependency loop explicitly.

```mermaid
sequenceDiagram
    participant E as Engineer (on call)
    participant C as Corp VPN / SSO
    participant R as Recursive resolver
    participant A as Authoritative DNS (down)
    E->>C: Connect VPN to reach DNS servers
    C->>R: Resolve vpn.example.com
    R->>A: Query (cache expired)
    A--xR: No answer — zone is the outage
    R-->>C: SERVFAIL
    C-->>E: VPN connect fails
    Note over E: Try the DNS provider console instead
    E->>R: Resolve dns-console.example.com
    R--xE: Same failure — it's in the same zone
    Note over E: Try the secrets manager for the API key
    E->>R: Resolve vault.example.com
    R--xE: Same failure
    Note over E,A: Every repair path resolves a name<br/>in the zone that is broken.<br/>Recovery now requires the out-of-band runbook:<br/>literal IPs, break-glass creds, offline docs.
```
**A self-lockout isn't one failure — it's the discovery, mid-incident, that every repair tool was quietly a client of the thing that broke.**

The audit that prevents this takes an afternoon: list every tool you would touch during a DNS incident (VPN, bastion, provider console, registrar, secrets manager, chat, status page, monitoring), and for each one ask "does reaching this require resolving a name in a zone I control?" Every "yes" needs either an out-of-band alternative or a documented literal-IP path. Note the status page especially: hosting `status.example.com` in the same zone as `example.com` means your outage announcement goes down with the outage — which is why status pages conventionally live on a completely separate domain and provider.

## The workflow (copy this)

The 3 a.m. doctrine. The goal is to classify the outage into a shape in under ten minutes, using dig skills from Rung 6. Run these from a machine *outside* the affected environment if you possibly can (your laptop on a phone hotspot beats a host inside the broken network).

**Step 0 — Establish the symptom precisely (2 minutes).**
```
dig +short app.example.com                 # what does MY path say?
dig +short app.example.com @1.1.1.1        # what does a public resolver say?
dig +short app.example.com @8.8.8.8        # a second, unrelated public resolver
```
Three outcomes matter: wrong answer (→ Shape 1 territory), no answer / NXDOMAIN (→ Shape 1 or 2), SERVFAIL or timeout (→ Shape 2b, 4, or 5). If public resolvers are fine and only your path is broken, this is a local/split-horizon problem (Rung 8) — different playbook, much smaller blast radius.

**Step 1 — Ask the source of truth directly.**
```
dig NS example.com +short                  # who is authoritative?
dig app.example.com @ns1.provider.net      # ask each listed NS directly
dig app.example.com @ns2.otherprovider.net
```
- Authoritative servers answer with the *correct* record → the record is fine; you're fighting caches (Shape 1 aftermath) or something downstream of DNS entirely. Check TTLs on the cached wrong answers to estimate how long the pain lasts.
- Authoritative servers answer with the *wrong* record → Shape 1, live. Fix at the source, then wait out TTLs; consider whether the provider supports any cache-purge assistance, but plan as if it doesn't.
- Authoritative servers don't answer at all → Shape 5 (provider down) or Shape 2a (delegation gone). Distinguish next step.

**Step 2 — Check the delegation chain.**
```
dig +trace app.example.com
```
Walk root → TLD → your zone (Rung 2/5). If the TLD servers no longer return your NS records, the delegation itself is gone — registrar/registry problem (Shape 2a): check the registrar account, check domain expiry via whois, and brace for a slower fix because registry changes propagate on registry timelines. If the delegation is intact but the delegated servers are dead, it's Shape 5 — fail over to your second provider if you have one, or escalate to the provider if you don't.

**Step 3 — If the pattern is SERVFAIL-for-some-users-only, suspect DNSSEC.**
```
dig app.example.com @1.1.1.1               # validating resolver — SERVFAIL?
dig app.example.com @1.1.1.1 +cd           # checking disabled — works now?
dig example.com DNSKEY +dnssec @ns1.provider.net
dig example.com DS @<a-TLD-server>         # does the parent's DS match?
```
If `+cd` makes the SERVFAIL go away, DNSSEC validation is the failure: look at RRSIG inception/expiration timestamps (expired signatures = Shape 2b) and whether the DS in the parent matches a live DNSKEY (mismatch = botched rollover). Emergency options, in order of preference: fix the signing pipeline; roll signatures forward; as a last resort some operators pull the DS record to go insecure temporarily — a drastic step with its own propagation delay, taken with eyes open.

**Step 4 — If symptoms are intermittent timeouts under load, hunt the flood.**
Check authoritative/resolver query rates and the *distribution of query names*. A long tail of unique, nonexistent names means a random-subdomain flood or a misconfigured client loop; a spike of identical names right after an outage means thundering-herd cache refill. Mitigations: rate-limit at the edge if your provider supports it, verify negative caching is actually functioning, and in Kubernetes check for the ndots/search-domain multiplier and conntrack drops (Rung 9) before blaming upstream.

**Step 5 — Communicate with TTL math.** When you report status, include the propagation reality: "Fixed at source at 03:41; record TTL is 300s, so most users recover by ~03:46; long-tail caches and pinned runtimes may lag." This single habit prevents the second incident — the one where people think the fix didn't work and start changing more things.

## Produce the artifact

Write a **DNS resilience audit + incident runbook** for a zone you actually control (a personal domain is fine — the exercise is identical at any scale). One markdown file, two halves:

**Half 1 — The audit.** For your zone, record honestly:
1. NS records: how many providers? One provider = note it as your Shape 5 exposure.
2. Every record with its TTL, and a one-line justification per TTL ("failover target: 60s" / "MX, never changes: 4h"). No justification = you're running provider defaults; decide deliberately.
3. SOA negative TTL and whether it's a number you chose.
4. DNSSEC: enabled? If yes — what re-signs the zone, and what alerts if it stops? If no alert exists, that's a finding.
5. Domain expiry date, and which humans receive the renewal emails.
6. The self-lockout audit: list every tool you'd use in a DNS incident and mark which resolve through your own zone.

**Half 2 — The runbook.** The Step 0–5 doctrine above, but *concretized* for your zone: your real NS hostnames **and their literal IPs**, your registrar's login URL, your provider's API endpoint IP, exact dig commands with your real names filled in, and expected-good output pasted in as a baseline. Then test it: turn off Wi-Fi DNS or point your resolver at a black hole, and confirm you can execute Step 1 against your authoritative servers using only what's in the file.

Done = a colleague (or you, at 3 a.m., in six months) could classify and begin fixing an outage of your zone using only this document and a laptop on hotspot.

## Pitfalls

- **Fixing the record and declaring victory immediately.** The world recovers on cache schedules, not yours. Announce fix time *and* expected propagation window, or you'll get "it's still broken" pages that trigger panicked second changes — the classic way one incident becomes two.
- **Debugging from inside the blast radius.** Testing resolution from a host that uses the broken resolver path tells you nothing about what the world sees. First move is always an outside vantage point: public resolvers, external probe, phone hotspot.
- **Trusting your own monitoring during a DNS incident.** If monitoring resolves names through the same infrastructure that's broken, green dashboards are lies of omission. This is why the external, outside-your-zone probe is non-negotiable.
- **Uniform TTLs as policy.** "All records 300s" or "all records 24h" both encode a failure mode. TTL is per-record risk allocation; treat it that way.
- **Enabling DNSSEC without owning the lifecycle.** Signing a zone once is easy; the outage comes eighteen months later when the automation that re-signs it has silently died and nobody alerts on RRSIG expiry windows. If you can't monitor it, you're arguably safer not signing.
- **Emergency changes that fight negative caching.** If a name was NXDOMAIN and you just created it, resolvers that cached the NXDOMAIN keep serving it for the negative TTL. Creating a *new* name (never queried, never negatively cached) can beat resurrecting a recently-missing one during an emergency.
- **Assuming the provider console will be reachable.** Shape 3 thinking: the console, the API, and your credentials to both must survive your zone being down. Literal IPs and break-glass paths, written down, tested.

## Terms used

- **Blast radius** — the scope of what breaks when a given component fails; DNS design is largely blast-radius management.
- **Thundering herd / retry storm** — mass simultaneous cache misses or client retries that multiply load on an already-struggling system.
- **Random-subdomain flood** — attack or bug pattern querying many unique nonexistent names, bypassing positive caches and hammering authoritative servers.
- **Negative caching** — caching of NXDOMAIN/NODATA answers, bounded by the SOA-derived negative TTL (RFC 2308; Rung 4).
- **Self-lockout / circular dependency** — an outage where the repair tools depend on the broken system.
- **Out-of-band access** — a management path that doesn't depend on the infrastructure being repaired (literal IPs, offline runbooks, break-glass credentials).
- **Multi-provider authoritative DNS** — serving one zone's NS set from two or more unrelated DNS operators so a provider outage degrades rather than destroys resolution.
- **Anycast** — announcing the same IP from many locations so queries route to the nearest healthy site; how modern authoritative fleets absorb load and attacks.
- **Health-checked failover** — provider-side polling that swaps DNS answers when an endpoint fails; effective on TTL timescales, not sub-second ones.
- **DS / DNSKEY / RRSIG** — the DNSSEC chain-of-trust records whose expiry or mismatch produces validating-resolver-only outages (Rung 7).
- **Staged rollout** — promoting a DNS change through review and partial exposure before it reaches the whole zone.

## Going deeper

- **RFC 1034 §§ on caching and RFC 2308** (negative caching) — the primary sources for why the "smeared over time" failure behavior exists.
- **Liu & Albitz, *DNS and BIND*** — the operations chapters on SOA tuning, secondaries, and zone maintenance are the canonical treatment of running authoritative DNS without drama.
- **Public postmortems** — read them as a genre. The 2021 outage at a major social-media operator (backbone withdrawal → authoritative DNS unreachable → internal tooling lockout) is the definitive Shape 3 case study; the 2016 DDoS against a major managed-DNS provider is the definitive Shape 5 study and the origin of mainstream multi-provider practice. Search any large operator's engineering blog for "DNS" plus "incident" and map each writeup onto the five shapes — it works disturbingly often.
- **Your own providers' documentation** on secondary DNS / AXFR support and API-driven zone sync — the practical enabler for multi-provider setups.
- **Rungs 4, 6, and 7 of this guide** are the load-bearing prerequisites for this lesson; if any step of the workflow felt shaky, that's the rung to revisit.

## Check yourself

1. Name the five recurring DNS outage shapes and the one-line first move for each.
2. Your zone uses a single managed-DNS provider with 60-second TTLs everywhere. Which outage shape are you *most* exposed to, and why do the short TTLs make it worse rather than better?
3. During an incident, `dig app.example.com @1.1.1.1` returns SERVFAIL but adding `+cd` returns the correct answer. What's broken, and what two timestamps/records do you check next?
4. Why can creating a brand-new hostname sometimes restore service faster than fixing a recently deleted one?
5. What makes a status page hosted at `status.example.com` an architectural mistake, and what principle does the mistake violate?

<details><summary>Answers</summary>

1. **Bad record push** — fix at the authoritative source, then communicate TTL-based recovery timing. **Expiry** (domain registration or DNSSEC signatures) — check whois/registrar for the former, RRSIG validity windows and DS/DNSKEY match for the latter. **Self-lockout** — stop trying in-band paths and go to the out-of-band runbook (literal IPs, break-glass credentials). **Resolver overload cascade** — find the flood source (unique-name distribution vs. thundering herd) and rate-limit/fix the client. **Provider outage** — fail over to the second provider, or escalate if you don't have one.
2. Shape 5, provider outage. Short TTLs mean the world's caches empty within a minute of the provider going dark, so resolution fails globally almost immediately — long TTLs would have let cached answers carry most traffic through a provider blip. Short TTLs shrink Shape 1's blast radius but enlarge Shape 5's.
3. DNSSEC validation is failing: `+cd` disables checking, so the data is reachable but the proof is bad. Check the RRSIG inception/expiration timestamps (expired signatures = re-signing pipeline died) and whether the DS record in the parent zone matches a currently published DNSKEY (mismatch = botched key rollover).
4. Negative caching. A recently deleted (or never-yet-created) name that was queried recently has its NXDOMAIN cached in resolvers for the negative TTL, and fixing the record doesn't purge those caches. A brand-new name has never been queried, so no resolver holds a negative answer for it — it works everywhere immediately.
5. It's a self-lockout (Shape 3) waiting to happen: when `example.com`'s DNS breaks, the page announcing the outage breaks with it. It violates the principle that incident-response infrastructure must be out-of-band — independent of the systems it exists to report on — which is why status pages conventionally live on a separate domain with a separate DNS provider.

</details>

## TL;DR

- "It's always DNS" because DNS fronts every request: it's where all failures *first appear*, plus it fails in its own special cached, eventually-consistent way.
- Five outage shapes cover almost everything: bad record push, expiry (domain or DNSSEC), self-lockout, overload cascade, provider outage.
- Cached failures are smeared over time — fixes propagate on the world's TTL schedule, not yours; always announce fix time *plus* propagation window.
- TTLs allocate risk per record: short = fast fixes but hard dependency on your provider; long = provider-blip immunity but slow rollbacks. Choose per record, never by default.
- Negative caching cuts both ways: it's your shield against nonexistent-name floods and the reason a just-created record can stay "missing."
- DNSSEC's dominant failure is lifecycle rot — expired RRSIGs or DS/DNSKEY mismatch producing SERVFAIL for validating resolvers only; `dig +cd` is the diagnostic tell.
- Audit for self-lockout: any repair tool that resolves through your own zone needs an out-of-band alternative with literal IPs written down and tested.
- Resilience checklist: multi-provider (or anycast) NS, staged record rollout, monitoring from outside your zone (including expiry dates and RRSIG windows), out-of-band runbook.
- 3 a.m. doctrine: compare your path vs. public resolvers → ask authoritative servers directly → `+trace` the delegation → `+cd` test for DNSSEC → hunt floods if intermittent.
- Debug from outside the blast radius; a laptop on a phone hotspot outranks any host inside the broken network.

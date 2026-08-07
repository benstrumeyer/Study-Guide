# DNS: Tools
> The staff engineer's instrument panel for DNS — every tool exists to answer one question about the resolution walk (Rung 2): *is the data wrong, is a cache stale, or is the delegation broken* — and the skill is reaching for the right one before you've burned an hour on the wrong theory.

DNS debugging has an unusual property: there is no single "system" to observe. The truth is smeared across thousands of caches you don't control, several authoritative servers you might, a delegation maintained at a registrar, and your own machine's resolver stack — each of which can lie to you independently. So the toolbox isn't a pile of utilities; it's a set of *vantage points*, and mastery is knowing which vantage point each tool gives you. `dig` (Rung 6) is the centerpiece, but a staff engineer carries five or six instruments and knows the exact question each one answers that the others cannot.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `dig` | "What does *this specific server* actually return, on the wire, right now?" | First, always. It's the stethoscope for every incident. |
| `dig +trace` | "Does the delegation chain from the root actually lead to my zone?" | When the record looks right at the source but resolution still fails, or an authoritative is unreachable. |
| `resolvectl` / `Resolve-DnsName` / `nslookup` | "What does *my machine's* resolver stack do with this name — search domains, per-interface DNS, local cache?" | When dig and the app disagree, or you suspect a VPN/Docker/systemd-resolved surprise. |
| `whois` (+ registrar console) | "Is the *domain* alive, and does the registrar's delegation match what I think?" | When the whole zone vanished for everyone (Shape 2a), or NS records look wrong. |
| `delv` / `dnsviz` | "Is the DNSSEC chain of trust intact, and if not, which link snapped?" | When you see SERVFAIL that clears under `dig +cd` — a validating-resolver-only outage. |
| External / multi-vantage probes (public resolvers, RIPE Atlas, propagation checkers) | "What does the *rest of the world* see, from networks that aren't mine?" | When you can't trust your own vantage point — split-horizon (Rung 8), regional issues, propagation scoping. |
| Authoritative query logs / provider analytics | "What is actually being *asked* of my servers, and how much?" | Overload cascades (Shape 4), random-subdomain floods, and "who is still querying the old name?" |
| `tcpdump` / Wireshark (port 53) | "Is a DNS packet even leaving this box, and what comes back?" | Last resort: EDNS/UDP-fragmentation weirdness, truncation, a resolver that isn't the one you configured. |

## Core tools, deeply

### `dig` — the wire-truth interrogator

**What it is.** `dig` builds and sends its own DNS packets and prints the response with almost no interpretation — you are reading the RFC 1035 message format nearly verbatim. That rawness is the whole point: `nslookup` historically massaged output, `dig` shows you the header flags, the four sections, the rcode, and the remaining TTL exactly as they came off the wire.

**How a staff engineer actually uses it.** Not as a lookup tool — as an *impersonation* tool. The tutorial teaches `dig example.com`; the staff move is `dig @<specific-server> <name> <type>` to pick exactly which party in the resolution walk answers you, then reading three things before anything else: the **status** (NOERROR / NXDOMAIN / SERVFAIL), the **`aa` flag** (did this come from the source or through a cache?), and the **TTL** (is it counting down, which proves you're hitting a cache?). A junior runs `dig` and reads the IP. A staff engineer runs `dig` and reads the *provenance* of the IP. The `aa` flag is the single most valuable bit in DNS debugging — an answer without it passed through at least one cache and cannot be trusted as current truth.

**One power move.** `dig @<authoritative-ns> <name> <type>` and confirm `aa` in the reply. This one command classifies almost every incident: wrong answer with `aa` set means *fix the zone, waiting will never help*; right answer with `aa` set but wrong via your resolver means *stale cache, go wait it out*. It collapses the ambiguous "it hasn't propagated yet" into a decision you can act on in sixty seconds. Never accept "wait for propagation" — yours or a provider support script's — until you've personally seen the correct answer with `aa` set.

**Its blind spot.** `dig` deliberately ignores your operating system's resolver machinery. It does *not* consult the OS stub cache, doesn't honor systemd-resolved's per-interface DNS or search domains, and knows nothing about the browser cache or a long-lived application runtime that resolved once at startup and pinned the answer forever. So `dig` showing the correct new address proves the *DNS* is fixed — it says nothing about why your app still hits the old one. For that half of reality you need `resolvectl` / `Resolve-DnsName` and, often, an app restart.

### `dig +trace` — the delegation walker

**What it is.** A mode where `dig` performs the entire iterative walk itself: it queries a root server, follows the referral to the TLD servers, follows that referral to your zone's nameservers, and prints every handoff. It's the resolution walk from Rung 2 rendered in real records, cache-free.

**How a staff engineer actually uses it.** As the definitive test for *delegation* problems — the failure class that a plain recursive query structurally cannot show you. When you ask your resolver for a name, it hides the walk; a lame or stale referral in the parent is invisible. `+trace` puts every handoff on screen, and the staff-level read is the comparison: the NS set the parent (`.com`) hands out in its referral versus the NS set your zone publishes about itself (`dig @<child-ns> <zone> NS`). Those two are maintained by *different parties in different places* — the registrar versus your DNS host — and drift between them is a slow-motion outage that only surfaces here.

**One power move.** When an authoritative server times out or the NS records look wrong, `dig +trace <name>` from the root tells you whether the `.com` servers even still point at your nameservers. If the parent's referral names servers that no longer host your zone — a decommissioned provider, a lapsed account — resolvers following that referral fail no matter how perfect your real zone is. That's lame delegation, and it's fixed at the *registrar/parent*, not in your zone file — a distinction that saves you from editing records that were never the problem.

**Its blind spot.** `+trace` follows *one* path through each server set. A broken server it happened not to pick can still lurk and bite a fraction of real resolvers. It also uses its own iterative logic, not your production resolver's — so a resolver-specific quirk (aggressive caching, a forwarder in the middle) won't reproduce. Treat a clean `+trace` as "the delegation is fundamentally sound," not "every server is healthy."

### `resolvectl` / `Resolve-DnsName` / `nslookup` — the machine's-eye view

**What it is.** Tools that resolve *through* (or alongside) the operating system's real machinery — honoring per-interface DNS servers, search domains, and the local cache that `dig` bypasses. `resolvectl` on systemd Linux, `Resolve-DnsName` in PowerShell, and the more limited `nslookup` as the universal fallback on a bare box.

**How a staff engineer actually uses it.** To answer the question `dig` refuses to: *what does this machine actually do with this name?* An enormous share of "DNS is broken" reports are really "this host is using a resolver you didn't expect" — a VPN-pushed DNS server, a Docker embedded resolver, a corporate proxy, or systemd's local stub at 127.0.0.53. `resolvectl status` shows which DNS servers each interface is genuinely using; `resolvectl query` runs the resolution the way the OS would, search domains and all. The staff division of labor: **`dig` interrogates DNS itself; `resolvectl` / `Resolve-DnsName` interrogate your machine's *view* of DNS.** When two engineers get different answers, the first move is comparing the `SERVER:` line in each of their digs — but the second is checking the system resolver, because the machine may be routing around what you think you configured.

**One power move.** On a "dig shows the new IP but the app still fails" incident, `resolvectl status` (or checking VPN/Docker context) reveals the actual resolver in play, and `resolvectl flush-caches` clears the local layer `dig` never touched. This is how you close the gap between "DNS is correct" and "the box behaves."

**Its blind spot.** These tools show you *your* machine's reality only. They tell you nothing about what other networks, other resolvers, or the authoritative source hold — so they can confirm a local problem but never rule out a global one. And `nslookup` specifically doesn't expose flags or sections cleanly and has no `+trace`; its "Non-authoritative answer" label is just its confusing phrasing for "no `aa` flag."

### `whois` and the registrar console — the domain's-life-support monitor

**What it is.** `whois` queries registry/registrar records: is the domain registered, when does it expire, and what nameservers does the *registry* believe are authoritative? The registrar console is where the delegation (the parent's NS records) actually lives.

**How a staff engineer actually uses it.** As the first stop when a zone vanished *for everyone*, not just some resolvers. The nastiest version of this — a household-name company going fully dark — is almost never a technical DNS failure; it's a lapsed registration because the renewal email went to a dead mailbox. `whois` tells you the domain's expiry date and whether the registry still delegates to your nameservers. If the delegation was pulled at the registry, no amount of zone-file heroics matters, and the fix runs on *registry timelines*, which are slower than you want at 3 a.m.

**One power move.** Check domain expiry *before* an incident, on a schedule — but during one, `whois` distinguishes Shape 2a (registration/delegation gone, everyone down) from Shape 5 (provider down, records fine but servers unreachable). Those look identical from a browser and have completely different fixes.

**Its blind spot.** `whois` tells you what the *registry* records — it says nothing about whether your authoritative servers are answering correctly, whether the zone data is right, or what caches hold. It's a check on the top of the tree, not the contents of your zone. Registration can be perfectly healthy while every record inside is wrong.

### `delv` and `dnsviz` — the DNSSEC chain inspectors

**What it is.** DNSSEC-aware tools that don't just fetch records but *validate the chain of trust* (Rung 7): root trust anchor → DS in the parent → DNSKEY → RRSIG over each RRset. `delv` performs the same validation a validating resolver does and tells you whether the chain is intact; `dnsviz` visualizes the entire chain and flags exactly which link is broken.

**How a staff engineer actually uses it.** When the incident has the DNSSEC signature — SERVFAIL for *some* users (the ones behind validating resolvers) while everyone else is fine, and `dig +cd` (checking disabled) makes the answer reappear. That split is the most confusing symptom pattern in DNS: two groups of users with dig output each "proving" they're right. `dig +cd` is the fast tell that validation is the culprit; `delv`/`dnsviz` are how you find *which* link snapped — expired RRSIG (the re-signing pipeline died quietly), or a DS record in the parent that no longer matches a live DNSKEY (a botched key rollover).

**One power move.** After `dig +cd` confirms DNSSEC is the failure, use `dnsviz`'s chain view (or `delv`'s validation output) to read the RRSIG inception/expiration windows and the DS-to-DNSKEY match directly, instead of hand-correlating timestamps across three separate `dig` queries. It turns "DNSSEC is broken somewhere" into "the ZSK signature expired at 02:00."

**Its blind spot.** These tools answer *only* the "is the cryptographic chain valid?" question. A zone with DNSSEC perfectly intact can still serve wrong data, sit behind a broken delegation, or be down at the provider. Don't let a green DNSSEC report end the investigation — it rules out one shape, not the other four.

### External / multi-vantage probes — the rest-of-the-world view

**What it is.** Resolution observed from networks that aren't yours: public resolvers (`@8.8.8.8`, `@1.1.1.1`), distributed measurement platforms like RIPE Atlas, and "DNS propagation checker" services that query many resolvers at once. A laptop on a phone hotspot is the humblest and often most important member of this category.

**How a staff engineer actually uses it.** To escape the trap of trusting a single vantage point. Your internal monitoring resolves through your internal path and will cheerfully report green during a split-horizon (Rung 8) or DNSSEC-validation outage that only external users suffer. Comparing your path against two unrelated public resolvers instantly tells you whether a problem is global or local-to-you, and comparing many resolvers scopes *propagation* — since "propagation" is really just millions of independent caches each waiting out their own TTL timer, watching several of them lets you estimate time-to-convergence instead of guessing.

**One power move.** During an incident, debug from *outside the blast radius* first: `dig` from a phone hotspot beats any host inside the broken network, because a host using the broken resolver path tells you nothing about what the world sees. This single habit prevents hours of chasing a local artifact as if it were global.

**Its blind spot.** External probes see the aggregate but rarely the cause — they tell you *that* answers differ across the world, not *why*. And propagation checkers can mislead: a green result from a resolver that happened to never cache the old answer looks like "propagated" when a neighboring cache still holds the stale record. Use them to scope and confirm, then go back to authoritative `dig` for the root cause.

### Authoritative query logs and `tcpdump` — the last-resort observers

**What it is.** Query logging or analytics on your authoritative servers/provider (what names are being asked, and at what rate) and packet capture on port 53 (`tcpdump`/Wireshark) to watch the actual UDP/TCP exchange.

**How a staff engineer actually uses it.** Query-rate and query-*name distribution* are the fingerprint of an overload cascade (Shape 4): a long tail of unique, nonexistent names means a random-subdomain flood punching through your positive caches; a spike of identical names right after an outage means a thundering-herd cache refill. You can't diagnose that flood from `dig` — you need to see what the servers are actually being asked. `tcpdump` on port 53 is the floor beneath every other tool: when a resolver isn't the one you configured, when EDNS/UDP fragmentation causes silent truncation, or when you need to prove a packet is even leaving the box, the capture doesn't lie.

**One power move.** When answers are intermittently timing out and *getting worse under retries*, pull the distribution of query names before touching anything upstream — it distinguishes "we're under a unique-name flood, negative caching is our only shield" from "we're refilling caches after a blip and clients are retry-storming," which have opposite mitigations.

**Its blind spot.** These are heavy, low-level, and local to one server or one host. They tell you nothing about caches elsewhere or the delegation, and packet capture especially can drown you in detail for problems the higher-level tools would have solved in one command. Reach for them only when the vantage-point tools have genuinely run out.

## Choosing under pressure

**"I changed a record and it's still showing the old value."** Reach for `dig @<authoritative-ns> <name> <type>` *first*, and read the `aa` flag. This is the fork in the entire road: authoritative shows the new value → stale cache, wait it out (and scope it with public resolvers); authoritative shows the old value → your change never landed, stop waiting and go find the wrong console/unsaved edit/misdirected automation. Do not run a propagation checker first — it can't tell you which of these two you're in, and they have opposite responses.

**"The whole site is down — nothing resolves."** Split immediately on *for whom*. `dig +short <name> @1.1.1.1` and `@8.8.8.8` from outside your network: if public resolvers also fail, it's global; if only your path fails, it's local/split-horizon (Rung 8) with a far smaller blast radius. If global, `whois` the domain (registration/delegation gone?) and `dig NS` + query each authoritative directly (provider down?). The tool order is dictated by the shape you're triaging toward, not habit.

**"It works for some people and not others."** Suspect two things and test both fast. First, DNSSEC: `dig @1.1.1.1 <name>` returns SERVFAIL but `dig @1.1.1.1 <name> +cd` works → validation failure, escalate to `delv`/`dnsviz`. Second, split answers between authoritatives: query *every* NS in the set — if a secondary disagrees with the primary, it's zone-transfer lag or a forgotten SOA serial bump, and users get coin-flip answers depending on which server their resolver hit.

**"Resolution is flaky and slow, and getting worse."** Skip `dig`-at-the-record and go to the servers' own view: query-rate and name-distribution from authoritative logs, and in Kubernetes (Rung 9) check the `ndots:5` multiplier and conntrack drops before blaming upstream. Flaky-and-worsening-under-load is the overload-cascade fingerprint, and the record itself is usually fine.

## Setup that pays rent

The incident is not the time to add logging. Everything here is configured *before* you need it, because DNS failures are global, cached, and often lock you out of the very tools you'd use to instrument reactively.

- **External, outside-your-zone monitoring.** An automated probe that resolves your key names through public resolvers, from multiple networks — because internal monitoring resolves through the internal path and reports green during exactly the outages (split-horizon, DNSSEC-validation) that only outsiders see. This is the single highest-value pre-instrumentation in DNS.
- **Monitor the things that expire.** Domain registration date (and *which humans* receive the renewal emails), RRSIG validity windows if you sign, and DS/DNSKEY consistency between parent and child. Every one of these is an org/lifecycle failure that presents as a total technical outage, and every one is trivially alertable in advance.
- **A written, tested out-of-band runbook.** The literal IPs of your nameservers and provider API, the registrar login path, break-glass credentials, and expected-good `dig` output pasted in as a baseline — all in a document that doesn't itself depend on your zone resolving. Audit for self-lockout (Shape 3): list every tool you'd touch in a DNS incident and mark which resolve through a zone you control; every "yes" needs an out-of-band alternative. An untested break-glass path is a decorative one.
- **Deliberate, per-record TTL policy — decided in calm.** TTL is per-record risk allocation, not a default: short TTLs shrink the blast radius of a bad push but make your whole estate dependent on your provider answering constantly; long TTLs survive provider blips but make rollbacks slow. Lower TTLs *in advance* of planned migrations, then raise them after. Choosing this during an incident is choosing it too late.
- **A known, deliberate negative-caching posture.** Know your SOA negative TTL and whether you chose it. Too high and a briefly-missing record stays "missing" in caches long after you fix it; too low and you lose your only shield against nonexistent-name floods (Shape 4).
- **Provider query logging/analytics enabled.** So that when the overload cascade comes, the name-distribution data you need to diagnose it already exists instead of being something you scramble to turn on mid-flood.

## See also

- [./concepts.md](./concepts.md) — the ten-rung ladder these tools operate on.
- [./debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments in sequence.
- [L06 — Debugging with dig](./lessons/L06-debugging-with-dig.md) — the deep, worked treatment of `dig` as a debugger.
- [L07 — DNSSEC in Plain English](./lessons/L07-dnssec-plain-english.md) — the chain of trust `delv`/`dnsviz` inspect.
- [L10 — Outage Anatomy and Architecture](./lessons/L10-outage-anatomy.md) — the resilience setup that pays rent.

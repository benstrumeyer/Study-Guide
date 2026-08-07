# Zones and Delegation

> The DNS tree is stitched together from independently-run zones, and the NS-record handoffs between them are where names quietly half-break.

**Tier:** 5/10 - Zones and Handoffs | **Lesson handle:** `dns-zones-delegation`

## Intuition

Nobody runs the internet's phone book. That's the trick that makes DNS scale, and it's the trick this rung is about.

Imagine the phone book as a giant tree of names, root at the top. If one organization had to maintain the whole tree — every hostname of every company on Earth — the system would have collapsed decades ago (this is literally why the pre-DNS `HOSTS.TXT` file died: one flat file, centrally edited, copied everywhere). Instead, DNS carves the tree into **zones**: contiguous chunks of the tree, each administered by exactly one party. The root zone is one chunk. `com` is another. `example.com` is another. Maybe `engineering.example.com` is a fourth, run by a different team.

The stitching between chunks is **delegation**. A parent zone doesn't know the answers for its children — it only knows *who to ask next*. The `com` zone doesn't contain the A record for `www.example.com`; it contains a signpost saying "for anything under `example.com`, go talk to these nameservers." That signpost is a set of NS records, and the act of planting it is the handoff.

This buys DNS two superpowers:

1. **Distributed administration.** You edit your zone; Verisign edits `com`; ICANN's processes govern the root. Nobody coordinates with anybody for day-to-day changes.
2. **Distributed load.** Queries fan out across millions of authoritative servers instead of hammering one database.

And it introduces DNS's most characteristic failure class: the handoff that points at a server that doesn't answer, answers wrong, or answers for a zone it no longer serves. When resolution "sort of works" — some users resolve, some don't, and it changes hour to hour — the smart money is on a broken handoff, not a broken record.

The Rung 2 resolution walk you already know *is* delegation, viewed from the client side. This rung is the same structure viewed from the operator side: who owns each chunk, what the handoff physically consists of, and how the machinery inside one zone (SOA, primaries, secondaries, transfers) keeps multiple servers telling the same story.

## What's actually happening

### Zones vs domains — they are not the same word

A **domain** is a subtree of the namespace. The domain `example.com` is `example.com` itself plus *everything* under it, forever downward: `www.example.com`, `db.internal.example.com`, all of it.

A **zone** is the portion of that subtree that one administrative entity actually holds the data for — the domain *minus* whatever has been delegated away.

If `example.com` delegates `engineering.example.com` to another set of nameservers, then:

- The **domain** `example.com` still includes `engineering.example.com` (namespace-wise, it's under it).
- The **zone** `example.com` does *not* contain `engineering.example.com`'s records. It contains only a cut point: the NS records that hand off.

```mermaid
graph TD
    ROOT["root zone: ."] -->|NS delegation| COM["com zone"]
    ROOT -->|NS delegation| ORG["org zone"]
    COM -->|NS delegation| EX["example.com zone"]
    EX --> WWW["www.example.com<br/>(data lives in example.com zone)"]
    EX --> API["api.example.com<br/>(data lives in example.com zone)"]
    EX -->|NS delegation| ENG["engineering.example.com zone<br/>(separate zone, separate admins)"]
    ENG --> CI["ci.engineering.example.com"]

    style ROOT fill:#eee,stroke:#333,color:#111
    style COM fill:#dde8ff,stroke:#335,color:#111
    style ORG fill:#dde8ff,stroke:#335,color:#111
    style EX fill:#dff5df,stroke:#353,color:#111
    style ENG fill:#ffe9d6,stroke:#853,color:#111
```

**Every arrow labeled "NS delegation" is a zone boundary — the shaded regions are separately-administered zones, and the domain `example.com` spans two of them.**

RFC 1034 calls the delegation points "zone cuts." Above the cut, the parent holds only NS records for the child. Below the cut, the child holds everything — including its *own* copy of those same NS records. Yes, the NS records exist in two places (parent and child), and yes, they can disagree. Hold that thought; it's a pitfall.

> **Common misconception:** "I bought `example.com`, so there's a zone file somewhere with my domain in it and that's the whole story." What you actually acquired is a *delegation*: the `com` zone now contains NS records pointing at nameservers you (or your DNS host) control. Your zone data lives entirely on those nameservers. The registry never sees your A records; it only knows which servers to point at. This is why "the registrar" and "the DNS host" can be — and often are — completely different companies, and why confusing them extends outages.

### The handoff, mechanically: NS records and glue

A delegation is, concretely, a few NS records in the parent zone:

```
; in the com zone (run by the .com registry)
example.com.    172800  IN  NS  ns1.dnshost.net.
example.com.    172800  IN  NS  ns2.dnshost.net.
```

When a recursive resolver asks a `com` server for `www.example.com`, the `com` server doesn't answer the question. It replies with a **referral**: "not mine — here are the nameservers for `example.com`." The resolver then queries one of those. That's the walk from Rung 2; the NS records are the signposts that make it possible.

Notice this response is *non-authoritative* in a specific sense: the parent is authoritative for the *existence of the delegation*, but the child's own NS RRset (served from the child zone, with the `aa` flag set) is the authoritative one. Resolvers generally prefer the child's copy once they've seen it.

**Glue records** solve a chicken-and-egg problem that falls out of this design. Suppose the delegation is:

```
example.com.    IN  NS  ns1.example.com.
example.com.    IN  NS  ns2.example.com.
```

The nameservers for `example.com` are *inside* `example.com`. To resolve `ns1.example.com` you'd need to ask the `example.com` nameservers... whose address you can't get without resolving `ns1.example.com`. Deadlock.

The fix: the parent zone carries the nameservers' A/AAAA records alongside the NS records, served in the ADDITIONAL section of the referral. These address records are **glue** — data that isn't really the parent's to own, included purely to break the loop:

```
; in the com zone — the delegation plus glue
example.com.        IN  NS  ns1.example.com.
example.com.        IN  NS  ns2.example.com.
ns1.example.com.    IN  A   192.0.2.10      ; glue
ns2.example.com.    IN  A   198.51.100.10   ; glue
```

Glue is only *required* when the nameserver names are inside the zone being delegated (in-bailiwick). If your nameservers are `ns1.dnshost.net`, there's no loop — resolvers can resolve `dnshost.net` independently — and no glue is needed.

The operational sting: glue lives at the registry and is updated through your registrar, *separately* from your zone file. If you renumber `ns1.example.com` in your zone but forget to update the glue at the registrar, resolvers keep receiving the old address in referrals. Some will chase the stale glue to a dead server; behavior varies by resolver, so the breakage is partial and maddeningly inconsistent.

### Registrant, registrar, registry, DNS host — four hats

Delegation only makes sense once you can name who holds each end of it. For a typical `example.com`:

| Role | Who (example) | What they actually control |
|---|---|---|
| **Registry** | Verisign (for `.com`) | The `com` zone itself: publishes your NS + glue records, runs the TLD nameservers |
| **Registrar** | Namecheap, GoDaddy, Cloudflare Registrar... | Your commercial interface to the registry: takes your money, submits your NS/glue changes upward, holds the transfer lock |
| **DNS host** | Route 53, Cloudflare DNS, NS1, self-run BIND... | The authoritative servers your NS records point at: serves your actual zone data |
| **Registrant** | You | The legal holder of the delegation; decides all of the above |

One company can wear two or three hats (Cloudflare famously wears registrar + DNS host), which hides the seams — until you migrate one function and not the others. The classic incident shape: someone changes nameservers at the registrar without first loading the zone at the new DNS host, and the domain delegates into a void. Or the registrar account lapses/gets hijacked, and no amount of fixing your zone file helps, because the *parent's* signpost now points elsewhere. Know which hat controls which lever before the outage, not during.

### SOA: the zone's control block, decoded

Every zone starts with exactly one **SOA** (Start of Authority) record at its apex. It looks arcane; it's actually the configuration block for how the zone replicates and how its absence-of-data gets cached.

```
example.com.  3600  IN  SOA  ns1.example.com. hostmaster.example.com. (
                     2026071301 ; serial
                     7200       ; refresh
                     900        ; retry
                     1209600    ; expire
                     300        ; minimum
                     )
```

Field by field:

- **MNAME** (`ns1.example.com.`) — the primary nameserver's name. Also where dynamic DNS updates are sent, when those are in play.
- **RNAME** (`hostmaster.example.com.`) — the responsible party's email, with the `@` replaced by a dot. So this means `hostmaster@example.com`. (A first dot in the local part is escaped; nobody enjoys this encoding.)
- **Serial** — the zone's version number. Secondaries compare serials to decide whether to pull a fresh copy: higher serial means "newer, transfer it." The convention `YYYYMMDDnn` (date + revision) is common and useful for humans, but any number that increases works. Two rules matter: it must go *up* when the zone changes, and if it doesn't, secondaries silently keep serving the old data. Serial arithmetic wraps (RFC 1982), so "went backwards" is recoverable but ugly — avoid it.
- **Refresh** — how often (seconds) a secondary checks the primary's serial. Here: every 2 hours.
- **Retry** — if that check fails, how long before retrying. Here: 15 minutes.
- **Expire** — if the secondary *cannot reach the primary at all* for this long, it must stop answering for the zone entirely, on the theory that data this stale is worse than no data. Here: 14 days. Set this long — a primary being down for a week shouldn't take the zone dark.
- **Minimum** — historically the default TTL for all records; redefined by RFC 2308 as the **negative-caching TTL**: how long resolvers may cache an NXDOMAIN or no-data answer for this zone. (You met this in Rung 4 — this is where that number physically lives.) Here: 5 minutes.

The `NOTIFY` mechanism (RFC 1996) makes refresh mostly a backstop in modern setups: the primary proactively pings secondaries when the zone changes, and they pull immediately instead of waiting out the refresh timer.

### Primaries, secondaries, and AXFR

The NS records for a zone list several servers, and all of them must give identical, authoritative answers. Behind the curtain there's an asymmetry:

- The **primary** (historically "master") holds the editable source of truth — a zone file on disk, a database, an API-driven store.
- **Secondaries** ("slaves" in older docs; the terminology has shifted) hold read-only copies obtained by **zone transfer**.

**AXFR** is the full-zone transfer: the secondary connects over TCP and receives every record in the zone, bracketed by the SOA at start and end. **IXFR** (RFC 1995) is the incremental version — just the diff since the secondary's serial — which matters for large or rapidly-changing zones.

The replication loop:

```mermaid
sequenceDiagram
    participant P as Primary (holds zone file)
    participant S as Secondary

    Note over P: Zone edited, serial 2026071301 → 2026071302
    P->>S: NOTIFY (zone example.com changed)
    S->>P: SOA query (what's your serial?)
    P-->>S: SOA, serial = 2026071302
    Note over S: My copy is 2026071301 — stale
    S->>P: AXFR / IXFR request (TCP)
    P-->>S: full zone (or diff), SOA ... records ... SOA
    Note over S: Now serving serial 2026071302
    Note over S: If primary unreachable past EXPIRE:<br/>stop answering entirely (SERVFAIL)
```

**Secondaries stay current via serial-compare-then-transfer — which is why a forgotten serial bump means your secondaries serve stale answers indefinitely while the primary serves fresh ones.**

That split-brain — primary updated, secondaries not — is a signature failure: some resolvers happen to hit the primary and see the new record, others hit a secondary and see the old one. "It works for me and not for you" with no cache involved at all.

Two more operational notes:

- **Lock down AXFR.** An open zone transfer hands any stranger your complete internal inventory — every hostname in the zone. Production servers restrict transfers to known secondary IPs and/or authenticate them with TSIG (a shared-secret signature on the transfer).
- **Managed DNS blurs the picture.** On Route 53 or Cloudflare you never see a primary or an AXFR; the provider replicates internally and every listed nameserver is equally authoritative from your point of view. The SOA is still there and its *minimum* field still governs negative caching, but serial/refresh/retry become provider-managed details. The model still matters when you run BIND/NSD/Knot yourself, use a hidden-primary setup (your primary is unpublished; only provider secondaries appear in NS records), or debug someone else's infrastructure.

### Lame delegation: the half-broken handoff

A **lame delegation** is a parent NS record pointing at a server that does not give an authoritative answer for the zone — it's down, it's a server that was decommissioned, it answers but without the `aa` flag, or it never had the zone configured at all.

How it happens in real life:

- You migrated DNS hosts and updated three of four NS records at the registrar.
- A secondary hit its SOA *expire* time (primary was unreachable too long) and stopped serving the zone.
- The zone was removed from a server that's still listed in the delegation.
- Typo in a nameserver hostname at the registrar.

Why it's insidious: resolvers pick among the delegated nameservers (roughly favoring the fastest to respond, with retries against the others), so a zone with one lame server out of four mostly works — resolution succeeds most of the time, fails or slows down some of the time, and the pattern shifts with resolver, geography, and luck. It can sit unnoticed for months as a latent halving of your redundancy, then become a full outage the day the remaining good server has a bad afternoon.

The parent/child NS mismatch mentioned earlier is the sibling disease: registrar says `ns1.old-host.com`, your zone's own NS RRset says `ns1.new-host.com`. Resolvers may follow either depending on what they've cached and which copy they trust at the moment. Symptoms: intermittent, resolver-dependent, cache-entangled. The cure is boring: keep the NS set identical in both places, always.

## The workflow (copy this)

The delegation health-check. Run this whenever you take over a domain, finish a DNS migration, or see intermittent resolution weirdness. (Full dig fluency is Rung 6; here you only need `@server`, which aims the question at a specific server, and `+norecurse`, which asks for that server's own knowledge only.)

**1. Ask the parent who it delegates to.**

```
dig @a.gtld-servers.net example.com NS +norecurse
```

(For a `.com` name, any `gtld-servers.net` host is a parent server; for other TLDs, first find them with `dig <tld> NS +short`.) You'll get a referral: the AUTHORITY section lists the NS records the registry has on file, and the ADDITIONAL section shows any glue. **Write this list down — it is the ground truth of your delegation.**

**2. Ask the child the same question.**

```
dig @ns1.dnshost.net example.com NS
```

against each server from step 1. Check: the answer arrives, the `aa` (authoritative answer) flag is set in the header, and the NS RRset **matches the parent's list exactly**.

- No response / refused / missing `aa` → that server is lame. Fix the server or remove it from the delegation.
- NS sets differ between parent and child → update whichever side is wrong until they're identical (usually the registrar side is the stale one after a migration).

**3. Verify every listed server gives the same answers.**

```
dig @ns1.dnshost.net www.example.com A +norecurse
dig @ns2.dnshost.net www.example.com A +norecurse
```

Same records, same values, from all of them. Divergence with no caches involved means replication is broken — go to step 4.

**4. Compare serials across all servers.**

```
dig @ns1.dnshost.net example.com SOA +short
dig @ns2.dnshost.net example.com SOA +short
```

All serials should match (transient skew during a propagation window is fine; persistent skew is not). A secondary stuck on an old serial means NOTIFY/transfer is failing — check reachability from secondary to primary, transfer ACLs/TSIG, and whether someone edited the zone without bumping the serial.

**5. Check the glue, if your nameservers are in-bailiwick.**

Compare the glue addresses in the parent's ADDITIONAL section (step 1) against the real A/AAAA records in your zone. Mismatch → fix the glue via the registrar.

**6. Confirm transfers are locked down.**

```
dig @ns1.dnshost.net example.com AXFR
```

from a machine that is *not* an authorized secondary. You want this to fail (`Transfer failed.`). If your whole zone scrolls past, tighten `allow-transfer` before someone else runs the same command.

## Produce the artifact

Run the six-step health-check above against a real domain — one you own, or any public domain if you don't — and produce a short **delegation audit** in your notes with exactly these sections:

1. **Delegation table:** each nameserver from the parent's referral, with three columns — responds? / `aa` flag? / NS set matches parent? Verdict per server: healthy or lame.
2. **Glue status:** in-bailiwick or not; if in-bailiwick, glue addresses vs zone addresses, match or mismatch.
3. **Serial roll call:** the SOA serial from every listed server, plus the decoded SOA timers in human units (refresh 2h, retry 15m, expire 14d, negative-TTL 5m — whatever yours say) and one sentence on whether *expire* and *minimum* are sane for this zone.
4. **AXFR probe result:** open or refused.
5. **One-line hat map:** who is the registry, the registrar, and the DNS host for this domain, and which control panel you'd log into to change the NS records vs the A records.

If you audit a well-run public domain, expect all green — that's fine; the artifact is the habit of checking, and the hat map alone has saved real engineers real hours at 3 a.m.

## Pitfalls

- **Editing the zone without bumping the serial** (hand-managed zones). The primary serves new data, secondaries never pull it, and you get resolver-dependent split-brain with zero caches involved. Managed providers bump it for you; BIND-by-hand does not.
- **Fixing A records when the problem is the delegation.** If the parent's NS records point at the wrong servers, no edit to your zone file can help — resolvers never arrive at your servers. Always establish *which zone the broken thing lives in* (yours, or the parent's pointer to yours) before touching records.
- **Forgetting glue on a nameserver renumber.** Zone updated, registrar glue stale, referrals still carry the old IP. Partial, resolver-dependent breakage. Glue is registrar-side data; treat "renumber ns1" as a two-system change.
- **Parent and child NS sets drifting apart** after a migration. Keep them byte-identical, and remember the parent's NS TTLs are typically long (two days for `.com`), so delegations changes linger in caches far longer than your record TTLs suggest.
- **Confusing registrar and DNS host mid-incident.** Screaming at the DNS host's support while the actual problem is a lapsed registrar account (or vice versa) is a time-honored way to double an outage. Build the hat map in peacetime.
- **Leaving AXFR open.** Free reconnaissance for attackers: your full host inventory in one query.
- **Setting SOA *expire* short "to be safe."** Backwards: a short expire means a primary outage takes your *secondaries* down too, converting a maintenance problem into a total outage. Long expire is the resilient choice.
- **Delegating a subdomain and forgetting it exists.** `engineering.example.com` delegated years ago to servers now decommissioned — or worse, to a cloud provider's nameservers where the zone was deleted and someone else can re-create it (the "dangling delegation" takeover class). Audit your zone's NS records outbound, not just inbound.

## Terms used

- **Zone** — a contiguous, singly-administered portion of the DNS namespace; a domain minus its delegated-away subtrees.
- **Zone cut** — the boundary in the tree where a parent delegates a child zone; marked by NS records in the parent.
- **Delegation** — the parent's NS records handing authority for a subtree to other nameservers.
- **Referral** — a non-answer response that redirects the asker toward the delegated nameservers.
- **Glue record** — A/AAAA records for in-bailiwick nameservers, carried by the parent to break the resolve-the-resolver loop.
- **In-bailiwick** — a nameserver whose own name falls inside the zone it serves (e.g. `ns1.example.com` serving `example.com`).
- **SOA** — the apex record holding the zone's serial, replication timers (refresh/retry/expire), and negative-caching TTL (minimum).
- **Serial** — the zone's version number; secondaries transfer only when the primary's serial exceeds theirs.
- **Primary / secondary** — the writable source-of-truth server vs read-only replicas fed by zone transfer.
- **AXFR / IXFR** — full vs incremental zone transfer, over TCP.
- **NOTIFY** — the primary's "zone changed, come pull" ping to secondaries (RFC 1996).
- **TSIG** — shared-secret transaction signatures, commonly used to authenticate zone transfers.
- **Lame delegation** — an NS record pointing at a server that doesn't answer authoritatively for the zone.
- **Registry / registrar / registrant** — the TLD zone operator / your commercial interface to it / you.
- **Hidden primary** — a primary kept out of the NS set; only its secondaries are published.

## Going deeper

- **RFC 1034 §4.2** ("Administrative considerations" and zone structure) — the original statement of zones, cuts, and delegation; short and surprisingly readable.
- **RFC 2308** — negative caching; the redefinition of the SOA *minimum* field.
- **RFC 1996** (NOTIFY) and **RFC 1995** (IXFR) — how replication got fast.
- **Liu & Albitz, *DNS and BIND*** — chapters on zone data, subdomain delegation, and parenting; the canonical operator's treatment of everything in this rung.
- Next rungs use this material directly: Rung 6 turns the health-check into full dig fluency (`+trace` walks the delegations for you); Rung 7's DNSSEC chain of trust rides *exactly* these zone cuts — the DS record is a delegation's cryptographic twin, and it lives in the parent just like NS records do.

## Check yourself

1. `example.com` delegates `shop.example.com` to another team. Which zone holds the A record for `www.shop.example.com`, and what does the `example.com` zone hold concerning `shop.example.com`?
2. When is glue *required* for a delegation, and what specific loop does it break?
3. Name the five numeric SOA fields and, for each, the failure you'd expect if it's badly set (serial not bumped; expire too short; minimum very long).
4. Your record change is live on `ns1` but users intermittently get the old value, and you've ruled out resolver caching. Give two delegation/replication-layer explanations and the dig checks that distinguish them.
5. You need to change your domain's nameservers, and separately need to change an A record. For each change: registry, registrar, or DNS host — whose system do you touch?

<details><summary>Answers</summary>

1. The A record lives in the `shop.example.com` zone (data below a zone cut belongs to the child). The `example.com` zone holds only the delegation: NS records for `shop.example.com` (plus glue if those nameservers are in-bailiwick).
2. Glue is required when the delegated zone's nameservers are named *inside* that zone (in-bailiwick, e.g. `ns1.example.com` serving `example.com`). It breaks the circular dependency where resolving the nameserver's address would require asking the very nameservers you're trying to locate — the parent serves the addresses alongside the referral.
3. **Serial** (version; not bumped → secondaries never transfer, serve stale data), **refresh** (how often secondaries check the serial), **retry** (re-check interval after a failed refresh), **expire** (too short → a primary outage makes secondaries stop answering, total zone outage), **minimum** (negative-cache TTL; very long → NXDOMAIN for a newly created record stays cached, the new name looks nonexistent long after you add it).
4. (a) Stale secondary: serial on `ns2..n` lower than `ns1` — check with `dig @each SOA +short`; replication (NOTIFY/transfer) is broken or the serial wasn't bumped. (b) Lame or wrong delegation: the parent's NS set includes a server that isn't serving the zone (or points at an old host) — check with `dig @parent example.com NS +norecurse` vs querying each listed server for the `aa` flag and matching data. (Stale glue after a nameserver renumber is an acceptable third answer.)
5. Nameserver change: you submit it through the **registrar**, which pushes it into the **registry's** TLD zone — the registrar's control panel is what you touch. A record change: the **DNS host's** control panel (or your own primary's zone file) — the registry/registrar never see it.

</details>

## TL;DR

- A **zone** is a domain minus its delegated subtrees — one admin, one SOA; the tree is a patchwork of zones stitched by **NS handoffs** in each parent.
- The parent holds only signposts (NS + glue), never the child's data; buying a domain means buying a delegation in the TLD zone.
- **Glue** = nameserver addresses carried by the parent, needed only for in-bailiwick nameservers; it's registrar-side data and goes stale independently of your zone.
- **SOA fields:** serial = version, refresh/retry = secondary polling, expire = how long secondaries survive without the primary (set it long), minimum = negative-cache TTL.
- **Primary → secondaries** replicate by serial-compare then AXFR/IXFR, triggered by NOTIFY; no serial bump → split-brain with zero caches involved.
- **Lame delegation** = parent points at a server that doesn't answer authoritatively → intermittent, resolver-dependent failures that hide for months.
- Keep parent and child NS sets **identical**; remember parent NS TTLs are long, so delegation changes linger.
- Four hats: **registry** (runs the TLD zone), **registrar** (your interface to it), **DNS host** (serves your zone), **registrant** (you). Map them before the outage.
- Lock AXFR to known secondaries; an open transfer leaks your whole host inventory.
- Debug order: is the record wrong in the zone, is replication stale, or is the **handoff itself** broken? Check the handoff with `dig @parent NS +norecurse` vs `dig @each-child NS`.

# The Resolution Path
> One question leaves your machine; one helper does all the walking — down the tree, one referral at a time, until an authoritative server answers.

**Tier:** 2/10 - The Resolution Walk | **Lesson handle:** `resolution-path`

## Intuition

Rung 1 established the shape: DNS is a hierarchy read right-to-left, root at the top, then TLDs, then domains. This rung answers the question that shape raises: *who actually walks the tree when you type `www.example.com` into a browser?*

The surprising answer is: **not your machine**. Your machine is lazy by design. It contains a tiny piece of code called a **stub resolver** whose entire job is to ask one question of one configured helper and wait. The helper — the **recursive resolver** — does all the work: it starts at the top of the tree and climbs down, asking a chain of servers "who would know about this name?" until it reaches one that actually holds the answer.

Think of it like calling directory assistance in a world with no single phone book. You call your operator (the recursive resolver) and ask for "the bakery on Main Street in Springfield." The operator doesn't know, but she knows who to call: the national office (root) says "Springfield matters go to the state office" (TLD); the state office says "Main Street businesses are handled by the Springfield city clerk" (authoritative server); the city clerk finally says "the bakery's number is 555-0142." You made **one** call. The operator made **three**. That asymmetry — one question out, a chain of referrals behind the scenes — is the whole architecture of DNS resolution, and it's why the system scales: the operator remembers every answer she's ever fetched (caching, rung 4), so most calls never leave her desk at all.

Every tier in that chain is run by a different organization, fails in a different way, and can be interrogated separately when things break (rung 6). Learning the walk cold is what turns "DNS is being weird" into "the failure is at *this* hop."

## What's actually happening

### The cast of characters

Four roles participate in every uncached resolution. Keep them straight and everything else in this guide falls into place.

**1. The stub resolver.** A small library baked into your operating system (and re-implemented inside some language runtimes). When an application calls something like `getaddrinfo("www.example.com")`, the stub resolver checks the local hosts file and any OS-level cache, and if it has no answer, sends a single DNS query to a configured recursive resolver and waits. Critically, the stub sets the **RD (Recursion Desired)** flag in the query header — a bit that says "please do the full walk for me; I will not follow referrals myself." The stub is deliberately dumb. It knows one or two resolver IP addresses and nothing about the DNS tree.

**2. The recursive resolver** (also called a *recursor*, *full resolver*, or informally "the resolver"). This is the workhorse. It accepts the stub's query, and if the answer isn't already in its cache, it performs the **iterative walk**: query the root, follow the referral to the TLD, follow that referral to the authoritative server, get the answer, cache everything, and hand the final answer back to the stub. Recursive resolvers are run by:
- your ISP (the default, assigned via DHCP),
- public operators — Google's `8.8.8.8`, Cloudflare's `1.1.1.1`, Quad9's `9.9.9.9`,
- your company's IT department or your home router (often just forwarding to one of the above),
- or, inside Kubernetes, CoreDNS (rung 9).

**3. The root servers.** The top of the tree. There are thirteen root server *identities* — named `a.root-servers.net` through `m.root-servers.net` — operated by twelve independent organizations (Verisign operates two). Thirteen names does **not** mean thirteen machines: each identity is served by many physical instances around the world using **anycast** routing, where the same IP address is announced from many locations and the network delivers your packet to a nearby one. The root servers know exactly one thing: for each TLD, which nameservers are authoritative for it. Ask a root server about `www.example.com` and it will not tell you the address — it will tell you "here are the servers for `.com`, go ask them." That answer is a **referral**.

**4. The TLD servers.** One tier down. The `.com` zone is operated by Verisign; other TLDs are operated by their respective registries. A TLD server, asked about `www.example.com`, replies with another referral: "here are the nameservers for `example.com`." It doesn't know hosts inside `example.com` — it only knows the delegation (rung 5 dissects how that delegation is wired).

**5. The authoritative servers.** The bottom of the chain and the source of truth. These are the servers that actually hold the zone data for `example.com` — typically run by a DNS hosting provider (Route 53, Cloudflare, NS1, your registrar's default servers) or self-hosted BIND if you're old-school. When an authoritative server answers a query for a name in its zone, it sets the **AA (Authoritative Answer)** flag: "this isn't hearsay; I *own* this data."

### Recursive vs iterative — the distinction that names the whole system

These two words describe the two query styles in the walk, and mixing them up is the classic rung-2 stumble.

- A **recursive query** says: "Give me the final answer. Do whatever walking is required. I'll wait." This is what the stub sends to the recursive resolver (RD flag set). The burden of resolution lands on the *receiver*.
- An **iterative query** says: "Give me the best you've got — either the answer or a pointer to someone closer to it." This is what the recursive resolver sends to root, TLD, and authoritative servers. Those servers never recurse on anyone's behalf; they answer from their own data or refer you downward. The burden stays with the *asker*.

So the full resolution is **one recursive query from the stub, satisfied by a chain of iterative queries from the resolver**. The recursive resolver is the hinge: it *receives* recursive queries and *issues* iterative ones. Root and TLD servers refuse to recurse as a matter of policy — they answer millions of queries per second and doing anyone's walking for them would be both a performance disaster and an amplification-attack vector. When a server is willing to recurse for you, it advertises that by setting the **RA (Recursion Available)** flag in its responses; root and TLD servers answer with RA clear.

### The walk, step by step

Here is the full uncached resolution of `www.example.com`, exactly as it happens:

```mermaid
sequenceDiagram
    participant App as Application
    participant Stub as Stub resolver<br/>(your OS)
    participant Rec as Recursive resolver<br/>(e.g. 1.1.1.1)
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as example.com<br/>authoritative server

    App->>Stub: getaddrinfo("www.example.com")
    Stub->>Rec: A www.example.com? (RD=1, recursive)
    Note over Rec: Cache miss — begin iterative walk
    Rec->>Root: A www.example.com? (iterative)
    Root-->>Rec: Referral: .com is served by<br/>a.gtld-servers.net et al.
    Rec->>TLD: A www.example.com? (iterative)
    TLD-->>Rec: Referral: example.com is served by<br/>ns1.example-dns.net et al.
    Rec->>Auth: A www.example.com? (iterative)
    Auth-->>Rec: ANSWER: www.example.com A 93.184.216.34 (AA=1)
    Note over Rec: Cache answer + both referrals (per TTLs)
    Rec-->>Stub: ANSWER: 93.184.216.34 (RA=1)
    Stub-->>App: 93.184.216.34
    App->>App: Open TCP connection to 93.184.216.34
```

**One recursive question from the stub fans out into three iterative hops; each upper tier answers only "who to ask next," and only the authoritative server answers the actual question.**

A few things worth noticing in that diagram:

- **Every iterative query asks the full question.** The resolver doesn't ask the root "who handles .com?" — it asks the root the *whole* question, `A www.example.com?`, and the root replies with the closest thing it knows, which is the `.com` referral. Same at the TLD. Each server answers with the best it has: an answer if it's authoritative, a referral if it only knows the next hop. (Modern resolvers can optionally trim the question to just the next label for privacy — a technique called **QNAME minimization** — but the referral-chain logic is identical.)
- **The referrals carry addresses, not just names.** When the root says "ask the .com servers," it includes their IP addresses in the ADDITIONAL section of the response, so the resolver doesn't have to launch a second resolution just to find the TLD servers. The mechanism that makes this work at the delegation level — glue records — is rung 5's territory.
- **Everything gets cached.** Not just the final answer — the resolver caches the `.com` referral and the `example.com` NS records too. The next query for `mail.example.com` skips root and TLD entirely and goes straight to the authoritative server. In practice, the root and major TLD referrals are essentially always warm in any busy resolver's cache, so the "full walk" in the diagram is actually rare. This is rung 4's whole story, but you need to know now that the diagram above shows the *cold* path.

### The decision each server makes

Every nameserver receiving a query runs the same short decision procedure, and internalizing it explains every response you'll ever see in `dig`:

```mermaid
flowchart TD
    Q[Query arrives:<br/>A www.example.com?] --> AmI{Am I authoritative<br/>for a zone containing<br/>this name?}
    AmI -- Yes --> Have{Does the record<br/>exist in my zone?}
    Have -- Yes --> Ans[Return ANSWER<br/>with AA flag set]
    Have -- No --> NX[Return NXDOMAIN or<br/>empty NOERROR, AA set]
    AmI -- No --> Del{Do I hold a delegation<br/>for a zone closer<br/>to this name?}
    Del -- Yes --> Ref[Return REFERRAL:<br/>NS records in AUTHORITY section]
    Del -- No --> Rec2{Am I willing to recurse<br/>for this client?}
    Rec2 -- Yes --> Walk[Do the iterative walk,<br/>return final answer, RA set]
    Rec2 -- No --> Refuse[REFUSED or<br/>upward referral]
```

**A nameserver either answers from its own zone, points you at whoever is closer, recurses on your behalf, or refuses — and which branch it takes tells you what kind of server you're talking to.**

### Transport: UDP port 53, with a TCP escape hatch

DNS queries travel over **port 53**, and historically defaulted to **UDP**. The choice was deliberate: a resolution is one small packet out and one small packet back, and paying TCP's three-way-handshake tax on every hop of every lookup would multiply latency across the entire internet. UDP's fire-and-forget model fits perfectly — if a reply doesn't come back, the resolver just retries or asks a different server.

But UDP has a size problem. Classic DNS-over-UDP responses were capped at 512 bytes (RFC 1035). Modern responses — big RRsets, DNSSEC signatures (rung 7) — routinely exceed that. Two mechanisms handle it:

1. **EDNS(0)**: an extension where the client advertises "I can accept UDP responses up to N bytes" (commonly around 1232–4096), lifting the 512-byte ceiling.
2. **Truncation and TCP fallback**: if a response still won't fit, the server sends what it can with the **TC (truncated)** flag set. A client seeing TC=1 is required to retry the same query over **TCP on port 53**.

TCP is also the mandatory transport for zone transfers (AXFR, rung 5). The operational gotcha to tattoo on your brain: **firewalls that allow UDP/53 but block TCP/53 create maddening intermittent failures** — small answers work, large answers (often exactly the DNSSEC-signed or many-record ones) silently fail. If someone tells you "DNS mostly works but some lookups hang," check TCP/53 early.

Newer encrypted transports — DNS over TLS (DoT, port 853) and DNS over HTTPS (DoH, port 443) — wrap the stub-to-recursive leg in encryption. They change the privacy story between you and your resolver, not the walk itself; the resolver still does classic iterative resolution upstream. Rung 7 places them next to DNSSEC.

### Where your machine's resolver configuration lives

The stub has to learn its recursive resolver's address from somewhere. Where, exactly, depends on the OS — and this is a top-three source of "why is my machine resolving weirdly":

- **Linux**: traditionally `/etc/resolv.conf` (`nameserver 1.1.1.1` lines, plus `search` and `options` — the `ndots` option there becomes a whole saga in Kubernetes, rung 9). On modern systemd distributions, `systemd-resolved` runs a local caching stub on the loopback address `127.0.0.53`, and `/etc/resolv.conf` is often just a symlink pointing at it — so the file you're reading may name only the local middleman, not the real upstream. `resolvectl status` shows the truth. `/etc/nsswitch.conf` decides whether the hosts file or DNS is consulted first.
- **macOS**: `scutil --dns` shows the live resolver configuration (per-interface, with search domains). `/etc/resolv.conf` exists but is a display copy that many system services don't actually use.
- **Windows**: per-network-adapter settings, usually populated by DHCP; `Get-DnsClientServerAddress` in PowerShell or `ipconfig /all` shows them, and `Get-DnsClientCache` shows the OS-level cache.
- **Everywhere**: DHCP is the usual source — your router hands your machine both an IP address and a resolver address, and home routers commonly hand out *themselves*, then forward to the ISP. That means a home lookup can traverse stub → router → ISP resolver before the real walk even starts, and each of those layers caches (rung 4's nightmare fuel).

Also in the chain before DNS is even consulted: the **hosts file** (`/etc/hosts`, `C:\Windows\System32\drivers\etc\hosts`), which rung 1 introduced as DNS's ancestor. It still wins over DNS on nearly every system — a stale hosts-file entry from some long-forgotten local testing session is a classic "only my machine is broken" cause.

> **Common misconception:** "My computer contacts the root servers when it looks up a name." It almost never does. Your machine's stub resolver talks to exactly one party: its configured recursive resolver. Only the recursive resolver talks to root, TLD, and authoritative servers — and thanks to caching, even *it* rarely bothers the root, since the `.com` referral it fetched hours ago is still valid. The root servers survive serving the entire planet precisely because nearly every query is absorbed by caches long before reaching them. A close cousin of this misconception: "the root servers know every domain's IP address." They know nothing but TLD delegations — thirteen identities pointing at the next floor down.

### Who runs what — and why it matters for debugging

The walk crosses at least four administrative boundaries, and each is a distinct failure domain:

| Tier | Who runs it | If it's broken, you see... |
|---|---|---|
| Stub + OS config | You / your OS / DHCP | Only *your machine* fails; others resolve fine |
| Recursive resolver | ISP, public operator, corp IT | Everyone *using that resolver* fails; switching to `1.1.1.1` fixes it |
| Root servers | 12 organizations, anycast | Effectively never the problem; massively redundant |
| TLD servers | Registries (e.g. Verisign for .com) | An entire TLD degrades — rare, newsworthy |
| Authoritative servers | Your DNS host (Route 53, Cloudflare, ...) or you | *Your domain* fails for everyone, everywhere |

**The blast radius of a DNS failure tells you which tier failed: one machine → stub/config; one network → recursive; one domain, globally → authoritative.**

This table is the seed of the debugging doctrine that rung 6 turns into `dig` commands and rung 10 turns into architecture. When resolution breaks, your first move is always to localize the failure to a tier — and the pattern of *who else* is broken does most of that work before you type a single command.

## The workflow (copy this)

When you need to reason about (or debug) how a name resolves, walk the path in order. This is the mental checklist; rung 6 arms it with `dig` flags.

1. **Start at the stub: what resolver is this machine actually using?**
   → verify: `resolvectl status` (Linux/systemd), `scutil --dns` (macOS), or `ipconfig /all` (Windows). Don't trust `/etc/resolv.conf` blindly on systemd machines — check whether it points at `127.0.0.53`.
2. **Check what's answering before DNS: hosts file and local caches.**
   → verify: read the hosts file; on Windows check `Get-DnsClientCache`, on macOS/Linux flush the OS cache if in doubt. A hosts-file override explains almost any "only this machine" weirdness.
3. **Ask the configured recursive resolver and note the result.**
   → verify: `dig www.example.com` — does it return an answer, NXDOMAIN, SERVFAIL, or time out?
4. **Ask a *different* recursive resolver and compare.**
   → verify: `dig www.example.com @1.1.1.1` and `@8.8.8.8`. Same answer everywhere → the data itself is what it is. Different answers → suspect caching (rung 4) or split-horizon (rung 8).
5. **Bypass all recursion: replay the walk yourself.**
   → verify: `dig +trace www.example.com` performs the iterative walk from the root in front of your eyes — root referral, TLD referral, authoritative answer. Whichever hop deviates from the diagram above is your broken tier.
6. **Ask the authoritative server directly.**
   → verify: find the domain's NS records, then `dig www.example.com @ns1.example-dns.net`. If the authoritative answer differs from what recursives are serving, you're looking at a cache/TTL story; if the authoritative server itself is wrong or silent, you've found the fire.
7. **If large responses fail while small ones succeed, test TCP.**
   → verify: `dig +tcp www.example.com @<server>`. UDP-works-TCP-fails points at a firewall eating TCP/53.

The through-line: **each step moves one hop further from your machine along the resolution path**, so the first step that changes the result localizes the failure to the hop you just crossed.

## Produce the artifact

Trace one full resolution yourself and write it down — the ten-minute exercise that makes the walk permanent.

1. Pick a real domain you don't visit often (so caches are cold-ish) — e.g. a random university's website.
2. Identify your machine's stub configuration: which recursive resolver(s) is it pointed at, and via what mechanism (DHCP? manual? local forwarding daemon)? Record it.
3. Run `dig +trace <name>` and, from its output, write the walk as four lines:
   - `ROOT: <which root identity answered> → referred to <TLD servers>`
   - `TLD: <which TLD server answered> → referred to <domain's NS>`
   - `AUTH: <which authoritative server answered> → <the A/AAAA record>` (confirm the AA flag by querying it directly with `dig @<that server> <name>` and looking for `aa` in the flags line)
   - `FLAGS: note rd/ra on your recursive query vs. the absence of ra from root/TLD`
4. Annotate each of the four lines with *who operates that tier* for your chosen domain (root operator orgs; the TLD's registry; the domain's DNS host, which the NS names usually reveal — `awsdns` → Route 53, `cloudflare.com` → Cloudflare, etc.).
5. Keep the trace. In rung 5 you'll re-read it to spot the delegation mechanics, and in rung 6 you'll reproduce every hop with individual `dig @server` queries instead of `+trace`.

Done means: you can reproduce the sequence diagram in this lesson from your own trace output, naming the real servers and operators at each hop.

## Pitfalls

- **Saying "recursive" when you mean "iterative" (and vice versa).** The stub issues the recursive query; the resolver issues iterative ones. If you remember one framing: *recursion is a favor the resolver does for the stub; iteration is the legwork the resolver does for itself.*
- **Assuming the walk happens every time.** The cold-path diagram is the exception, not the rule. Warm caches at the resolver mean most lookups are answered in one hop, and root/TLD referrals stay cached for a long time. If you're mentally simulating latency or failure impact, simulate the *cached* path first (rung 4).
- **Trusting `/etc/resolv.conf` at face value.** On systemd-resolved machines it names a loopback stub, not your real upstream. Diagnosing "which resolver am I using" from that file alone regularly sends people down the wrong hole.
- **Forgetting the layers before DNS.** Hosts file, OS cache, browser cache, and language-runtime caches all get a veto before a query ever leaves the machine. "DNS is broken" is sometimes "a JVM cached an address at startup and never asked again."
- **Blocking TCP/53 because "DNS is UDP."** Truncated responses require TCP fallback; DNSSEC and large RRsets make truncation common. Allow both protocols on 53 between resolvers and the outside world.
- **Testing from only one vantage point.** One machine, one recursive resolver, one network — that's a single sample of a distributed, cached system. The comparison between vantage points (my resolver vs `1.1.1.1` vs the authoritative server directly) is where the diagnostic information lives.
- **Believing the resolver's answer is the current truth.** A recursive resolver's answer is, at best, the truth as of when it last asked. Only the authoritative server speaks for now — everything else is a photocopy with an expiry date.

## Terms used

- **Stub resolver** — the minimal DNS client in your OS; sends one recursive query to a configured resolver and waits.
- **Recursive resolver / recursor** — the server that accepts recursive queries and performs the full iterative walk, caching aggressively.
- **Recursive query** — "get me the final answer, do all the work" (RD flag set).
- **Iterative query** — "answer from what you have, or refer me onward"; used between the resolver and root/TLD/authoritative servers.
- **Referral** — a response containing not the answer but the NS records (and addresses) of servers one level closer to it.
- **Root servers** — the thirteen anycast server identities at the top of the tree; know only TLD delegations.
- **TLD servers** — registry-operated servers for a top-level domain; know only delegations to individual domains' nameservers.
- **Authoritative server** — a server that holds the actual zone data and answers with the AA flag.
- **RD / RA / AA / TC flags** — header bits meaning Recursion Desired, Recursion Available, Authoritative Answer, and Truncated, respectively.
- **Anycast** — announcing one IP address from many locations so the network routes each client to a nearby instance.
- **EDNS(0)** — the extension mechanism that (among other things) lets clients accept UDP responses larger than 512 bytes.
- **TCP fallback** — retrying a query over TCP port 53 after receiving a truncated (TC=1) UDP response.
- **QNAME minimization** — a resolver privacy technique of sending each tier only the labels it needs rather than the full query name.
- **DoT / DoH** — encrypted transports (DNS over TLS / HTTPS) for the stub-to-recursive leg.

## Going deeper

- **RFC 1034 §4–5** — the original description of nameservers and resolvers; the recursive/iterative split is defined here in remarkably readable prose.
- **RFC 1035** — message format details: where the RD/RA/AA/TC flags live, the 512-byte UDP limit, port 53.
- **Liu & Albitz, *DNS and BIND*, ch. 2** — "How Does DNS Work?" walks the same resolution path with BIND-flavored detail.
- **RFC 7816** — QNAME minimization, if you want the privacy refinement of the walk.
- **root-servers.org** — live map of root server identities, operators, and anycast instance counts.
- Next rungs: rung 3 catalogs what the authoritative server can actually say (record types); rung 4 explains why the walk you just learned mostly *doesn't happen* (caching); rung 6 weaponizes this lesson into a `dig` debugging ladder.

## Check yourself

1. Your laptop looks up `api.stripe.com`. List every party the *laptop itself* sends a DNS packet to, and every party the *recursive resolver* might send a packet to on a full cache miss.
2. What's the difference between a recursive and an iterative query, and which participant in the walk issues each kind?
3. A root server receives the query `A www.example.com?`. What does it respond with, and what does it *not* know?
4. Lookups for your domain work for small responses but hang for DNSSEC-signed ones. Walk the transport logic: what mechanism is failing, and what firewall rule would you check?
5. `example.com` resolves fine from your phone on LTE but fails on the office network; it also fails for a colleague at home on a different ISP when they use the corporate VPN. Which tier of the resolution path do you suspect first, and why?

<details><summary>Answers</summary>

1. The laptop's stub resolver sends packets to exactly one party: its configured recursive resolver (there may be a local forwarding hop, e.g. systemd-resolved or a home router, but conceptually it's stub → recursive). On a full cache miss the recursive resolver sends iterative queries to: a root server, a `.com` TLD server, and one of `stripe.com`'s authoritative servers.
2. A recursive query asks the receiver to produce the final answer, doing whatever walking is required (RD flag set); the stub resolver issues it. An iterative query asks the receiver only for what it directly knows — an answer or a referral; the recursive resolver issues these to root, TLD, and authoritative servers, which never recurse.
3. It responds with a referral: the NS records (plus addresses) of the `.com` TLD servers, in the AUTHORITY/ADDITIONAL sections. It does not know anything about `example.com` or `www.example.com` — root servers hold only TLD delegations.
4. Large responses exceed the UDP size the path can carry; the server sets TC=1 and the client must retry over TCP port 53. If TCP/53 is blocked by a firewall, those retries silently fail while small UDP answers keep working. Check that TCP/53 (not just UDP/53) is allowed.
5. The recursive-resolver tier. The failure follows *which resolver is used*, not which machine or which domain-globally: office network and corporate VPN both push clients onto the corporate resolver, which is serving a bad/stale answer, while the phone's LTE resolver is fine. (Rung 8's split-horizon is the other candidate to hold in mind — same symptom signature, by design.)

</details>

## TL;DR

- Your machine's **stub resolver** asks one question of one configured **recursive resolver** and does nothing else; the resolver does the entire walk.
- The walk is **iterative**: full question to a **root server** → referral to the **TLD servers** → referral to the **authoritative servers** → actual answer (AA flag).
- Recursive query = "do the work for me" (stub → resolver, RD flag). Iterative query = "answer or refer" (resolver → everyone else).
- Root servers know only TLD delegations; TLD servers know only domain delegations; only authoritative servers hold real records.
- 13 root identities ≠ 13 machines — anycast spreads each identity across many global instances.
- Every hop's response is cached, so the full walk is the rare cold path; warm caches answer most queries in one hop.
- Transport is UDP/53 by default; truncated (TC=1) responses force **TCP/53 fallback** — firewalls must allow both.
- Resolver config lives in `/etc/resolv.conf` / `resolvectl` (Linux), `scutil --dns` (macOS), adapter settings (Windows) — usually fed by DHCP, often via a local caching middleman.
- Blast radius localizes failures: one machine → stub/config; one network → recursive resolver; one domain everywhere → authoritative.
- Only the authoritative server speaks for *now*; every other answer is a cached photocopy.

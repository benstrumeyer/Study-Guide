# Split-Horizon DNS

> The same name resolves to different answers depending on who is asking — by design, and occasionally by disaster.

**Tier:** 8/10 - Two Faces of Truth | **Lesson handle:** `split-horizon`

## Intuition

Everything you've learned so far assumed DNS has one truth. Ask `app.example.com` from Tokyo or Toledo, through any resolver, and — caching lag aside — you eventually get the same answer, because there's one authoritative zone at the bottom of the walk (Rung 2) and every path leads to it.

Split-horizon DNS (also called split-brain, split-view, or just "views") deliberately breaks that assumption. The organization runs *two or more versions of the same zone*, and the DNS server decides which version to answer from based on **where the query came from**. Employees on the corporate network who ask for `wiki.example.com` get `10.4.2.17` — a private address that only routes inside the building or over the VPN. Everyone else on the internet asking the exact same question gets either a public IP, a different host entirely, or NXDOMAIN — "no such name."

The phone book metaphor from Rung 1 extends cleanly: split-horizon is a phone book that checks your caller ID before answering. Family members get your cell number; strangers get the front-desk line; telemarketers get told you don't exist.

This is a legitimate, extremely common enterprise pattern. It is also the single best explanation for one of the most maddening categories of debugging conversation in existence:

> "It resolves fine for me."
> "It literally does not exist for me."
> *Both engineers are right.*

When a name gives different answers to different people and *neither answer is stale cache*, you are almost certainly looking at split-horizon. That's the core skill of this rung: recognizing when the phone book has two faces, and knowing which face you're talking to.

## What's actually happening

### The mechanism: views

The classic implementation is BIND's **views** feature (Liu & Albitz cover it at length in *DNS and BIND*). A view is a named configuration block with two parts:

1. **A match condition** — usually `match-clients`, a list of source IP ranges (an ACL). "Queries from 10.0.0.0/8 and 192.168.0.0/16 fall into the `internal` view; everything else falls into `external`."
2. **A set of zones** — each view loads its *own copy* of the zone data. The `internal` view's `example.com` zone file and the `external` view's `example.com` zone file are two separate files that merely share a name.

When a query arrives, the server evaluates views **in order, first match wins**, then answers entirely from within the matched view. A client in the internal view cannot see external-view records and vice versa. It's not a merge or an overlay — it's two parallel universes selected by source address.

Conceptually (BIND-flavored pseudo-config, trimmed):

```
acl corp { 10.0.0.0/8; 192.168.0.0/16; };

view "internal" {
    match-clients { corp; };
    zone "example.com" { file "db.example.com.internal"; };
};

view "external" {
    match-clients { any; };
    zone "example.com" { file "db.example.com.external"; };
};
```

The same effect is achieved in other ecosystems without the "views" name:

- **Two separate server fleets.** Many shops skip views entirely: public authoritative DNS lives at a managed provider (Route 53, Cloudflare, NS1) serving the external zone, while internal resolvers (Active Directory DNS, Unbound, dnsmasq) serve an internal zone with the same name. The "match condition" is simply *which resolver your machine is configured to use* — internal machines point at internal resolvers.
- **Cloud private zones.** Route 53 Private Hosted Zones, Azure Private DNS, and Google Cloud private zones are split-horizon as a managed product: a private zone for `example.com` attached to your VPC shadows the public zone of the same name for queries originating inside that VPC.
- **Conditional forwarding.** A resolver can be told: "for `corp.example.com`, don't walk the public tree — forward to 10.0.0.53; for everything else, resolve normally." This carves the namespace by *suffix* rather than duplicating a whole zone, and it's how VPN clients and hybrid-cloud resolvers typically get access to internal names.

```mermaid
flowchart TD
    Q[Query: wiki.example.com] --> S{DNS server:<br/>where did this<br/>query come from?}
    S -->|Source IP in corp ranges<br/>or internal resolver| IV[Internal view<br/>zone copy A]
    S -->|Anything else| EV[External view<br/>zone copy B]
    IV --> IA[Answer: 10.4.2.17<br/>private address]
    EV --> EA[Answer: NXDOMAIN<br/>name not published externally]
    IA --> N1[Works only on corp net / VPN]
    EA --> N2[Outsiders can't even confirm it exists]
```

**One question, two zone copies, and the source of the query — not the question itself — picks which copy answers.**

### Why organizations do this

Three motivations cover nearly all real deployments:

**1. Hiding internals.** The external zone publishes only what the world needs: `www`, `mx`, maybe `vpn`. The internal zone additionally carries `jenkins`, `wiki`, `db-primary`, `hr-portal`, and five hundred host records that would otherwise hand an attacker a labeled map of the network. DNS zone contents are reconnaissance gold; split-horizon keeps the interesting half of the map off the public shelf. (Security note for honesty's sake: this is *reduced exposure*, not real protection — never rely on a name being unpublished as an access control. Defense should not depend on the phone book.)

**2. Private addressing.** Internal services often live on RFC 1918 addresses (`10.x`, `172.16-31.x`, `192.168.x`) that are meaningless outside the private network. Publishing `10.4.2.17` in public DNS isn't dangerous so much as useless-and-leaky: external users can't route to it, and you've disclosed your internal numbering plan. So the internal zone carries the private address and the public zone carries either nothing or the public-facing equivalent.

**3. Hairpin avoidance.** Suppose `app.example.com` publicly resolves to your firewall's external IP, which NATs inbound traffic to an internal server. An *internal* client using the public answer sends traffic out to the firewall's outside face just to be looped back in — a "hairpin" or NAT-loopback path that some firewalls handle badly and that wastes the firewall either way. Split-horizon fixes this cleanly: internal clients get the server's internal address and take the direct path; external clients get the NAT address. Same name, each client gets the route that actually makes sense from where they stand.

### The private-TLD trap

A tempting alternative to running two copies of `example.com` is to put internal stuff under a made-up suffix: `.corp`, `.internal`, `.lan`, `.local`. This avoids view management — but it's a minefield:

- **`.local` is taken.** RFC 6762 reserves `.local` for multicast DNS (Bonjour/Avahi). Operating systems treat `.local` names specially — often sending them to mDNS instead of your DNS servers — producing resolution behavior that varies by OS and feels haunted.
- **Made-up TLDs can become real.** ICANN's gTLD expansion turned formerly "safe" fake suffixes into live internet TLDs. When your internal suffix collides with a real one, queries that leak to public resolvers can suddenly get *answers* — someone else's. This "name collision" problem is why ICANN has treated certain high-collision strings (`.corp`, `.home`, `.mail`) as effectively undelegatable, and why the practice is broadly discouraged.
- **Certificates.** Public certificate authorities will not issue certs for non-public names, so everything under a fake TLD needs an internal CA, distributed to every device — a whole parallel trust infrastructure.

The widely recommended pattern instead: use a **subdomain of a domain you actually own** — `corp.example.com` or `internal.example.com` — served only by internal resolvers. You get guaranteed collision-freedom (you own the parent), the *option* of public certificates via DNS-01 challenges, and clean conditional-forwarding boundaries. You'll still likely run it split-horizon (the subdomain simply doesn't exist in the public zone, or exists empty), but the namespace is yours all the way to the root.

### The failure modes — where two truths bite

Split-horizon's power is exactly its danger: the system's behavior now depends on network position, which is invisible in the query and invisible in most error messages.

**VPN clients on the wrong view.** The canonical one. A remote employee connects to the VPN; whether `wiki.example.com` resolves now depends on whether the VPN client (a) rewrote their DNS configuration to use internal resolvers, and (b) routes their DNS traffic through the tunnel. Split-tunnel VPNs — where only corporate-bound traffic uses the tunnel — are especially prone: the laptop keeps using its home-router or public resolver (which serves the external view) while expecting internal answers. Result: VPN shows connected, ping-by-IP works, every internal *name* is NXDOMAIN. The user files a ticket saying "VPN is broken"; the VPN is fine, the *view selection* is wrong. Modern OS features that force DNS over HTTPS to a public provider recreate the same failure without any VPN involved: the browser's queries bypass the internal resolver entirely and land in the external view.

**Leaked internal names.** The reverse direction. Internal hostnames escape anyway — in TLS certificates logged to public Certificate Transparency logs, in email headers, in JavaScript source, in queries that leak to public resolvers and get hoovered into passive-DNS datasets. Anyone assuming split-horizon *conceals* the internal namespace gets a rude audit finding. And the leak can be functional, not just informational: if a record with a private address accidentally lands in the *public* zone copy, external users resolve `10.4.2.17`, can't connect, and you get a trickle of unreproducible "site is down" reports only from outside.

**Drift between the copies.** Two zone files that should agree on shared records (`www`, MX, SPF/DKIM TXT records) will drift, because humans update one and forget the other. The classic: mail team updates the SPF record in the internal zone, external mail keeps failing DMARC for weeks, and every internal check of the record looks correct — because internal checks read the internal copy. Any record that must be identical in both views is a standing invitation to drift unless tooling generates both copies from one source of truth.

**Two engineers, two truths.** The debugging failure mode. An engineer on the office network and an engineer at a coffee shop compare `dig` outputs and get different answers. Without the split-horizon concept, each concludes the other's environment is broken or cached, and they burn an hour on TTLs (Rung 4) when *no cache is stale* — they're querying different zone copies. The tell: the discrepancy is **stable and correlated with network position**. Cache staleness heals with time; view differences never do.

```mermaid
sequenceDiagram
    participant O as Office engineer
    participant IR as Internal resolver<br/>(internal view)
    participant C as Coffee-shop engineer
    participant PR as Public resolver<br/>(external view)
    O->>IR: dig wiki.example.com
    IR-->>O: A 10.4.2.17
    C->>PR: dig wiki.example.com
    PR-->>C: NXDOMAIN
    Note over O,C: "Works for me" / "Doesn't exist" — both correct
    O->>PR: dig wiki.example.com @8.8.8.8
    PR-->>O: NXDOMAIN
    Note over O: Same machine, both answers reproduced:<br/>split-horizon confirmed, not cache
```

**The five-minute proof: reproduce both answers from one machine by choosing the resolver, and you've ruled out stale cache entirely.**

> **Common misconception:** "We got different DNS answers, so somebody's cache must be stale." Stale cache and split-horizon look identical at first glance — same name, different answers — but they behave completely differently over time. Cache staleness converges: wait out the TTL and everyone agrees. Split-horizon differences are *permanent and positional*: the office will get the internal answer forever, the coffee shop the external one forever. If a discrepancy correlates with network location and outlives every plausible TTL, stop blaming caches — you're looking at two zone copies. Confirm in one command: query both an internal resolver and a public one from the same machine (`dig wiki.example.com` vs `dig wiki.example.com @1.1.1.1`) and see whether the split reproduces.

## The workflow (copy this)

Two workflows: one for *diagnosing* suspected split-horizon, one for *operating* it sanely.

### Diagnosing "different people get different answers"

1. **Collect both answers verbatim.** From each affected party: `dig +short <name>` **and** `dig <name>` (full output — the status code and which server answered matter). Note each party's network position: office LAN, VPN full-tunnel, VPN split-tunnel, home, mobile.
2. **Rule out cache with the TTL test.** If answers differ, ask: has the discrepancy persisted longer than the record's TTL (check the TTL column in the answer)? If yes, cache is not the explanation.
3. **Reproduce both views from one machine.** This is the decisive step. On any machine that can reach both resolver populations:
   - `dig <name>` — uses the configured (possibly internal) resolver.
   - `dig <name> @1.1.1.1` (or `@8.8.8.8`) — forces the public path, hence the external view.
   If the two commands disagree *stably*, split-horizon is confirmed. One machine, one moment in time, two truths.
4. **Ask the authoritative servers directly from both positions.** `dig <name> @<internal-ns>` from inside and `dig <name> @<public-ns>` from anywhere (find the public NS with `dig NS example.com @1.1.1.1`). This tells you whether the split lives at the authoritative layer (views / separate fleets) or at the forwarding layer (a conditional forwarder sending the query somewhere unexpected).
5. **Decide which truth is *intended*.** Now it's a policy question, not a technical one: should this name exist externally? Should the internal copy have that address? Check the change history of both zone copies — the most recent edit to *one* copy is usually the bug.
6. **Fix at the source, in both copies if shared.** If the record should be identical in both views, fix both *and* file the follow-up to generate shared records from a single source so this specific drift can't recur.

For the VPN-client variant, insert step 2b: on the failing client, identify which resolver it's *actually* using (`resolvectl status` on Linux, `scutil --dns` on macOS, `Get-DnsClientServerAddress` on Windows) and whether that resolver is internal. Nine times out of ten the client is bound to the wrong resolver, or a DoH-enabled browser is bypassing the internal resolver entirely.

### Operating split-horizon without hating yourself

1. **Name the intent.** Write down which of the three motivations (hiding, private addressing, hairpin) applies to each split zone. Records with no stated reason to differ should be identical.
2. **Prefer a dedicated internal subdomain** (`corp.example.com`) over duplicating the apex zone where you can — it shrinks the overlap surface where drift can occur. Never a made-up TLD.
3. **One source of truth for shared records.** Generate both zone copies from a single repository/IaC definition, with the internal-only and external-only records layered on top. Hand-editing two parallel zone files is how drift is born.
4. **Monitor from both sides.** Your external monitoring must resolve through public resolvers; your internal monitoring through internal ones. A check that only queries one view certifies half the truth.
5. **Audit the diff on a schedule.** Dump both zone copies, diff the records that appear in both, alert on unexpected divergence. Expected divergences (the intentional splits) live in an allowlist.
6. **Test the VPN posture explicitly.** For each supported VPN mode (full-tunnel, split-tunnel) and each OS, verify which view a connected client lands in. This is the failure users hit most and file tickets about; test it before they do.

## Produce the artifact

Build a working split-horizon lab on one machine, then run the diagnostic workflow against your own creation. Use `dnsmasq` (tiny, one config file) or any DNS server you like; the shape matters, not the tool.

**Step 1 — create two truths.** Run two DNS server instances on different loopback addresses, each authoritative for a toy zone `lab.test`:

- "Internal" server on `127.0.0.2:53`: `wiki.lab.test → 10.4.2.17`, `www.lab.test → 10.4.2.20`
- "External" server on `127.0.0.3:53`: no `wiki` record at all (NXDOMAIN), `www.lab.test → 203.0.113.20`

(With dnsmasq: two instances with different `--listen-address` values and different `--host-record` sets. With BIND: a single instance, two views matched on localhost ACLs, two zone files.)

**Step 2 — play both engineers.** Reproduce the classic dispute from one terminal:

```
dig wiki.lab.test @127.0.0.2 +short     # internal engineer: 10.4.2.17
dig wiki.lab.test @127.0.0.3            # external engineer: status NXDOMAIN
dig www.lab.test  @127.0.0.2 +short     # 10.4.2.20
dig www.lab.test  @127.0.0.3 +short     # 203.0.113.20 — same name, different truth
```

**Step 3 — inject drift and catch it.** Change `www` on the internal server only (simulate the "updated one copy" bug). Now write a ten-line shell script that queries every shared name against both servers with `dig +short`, diffs the results, and prints any name whose answers diverge outside your intentional-split allowlist (`wiki` is allowed to differ; `www` is not). Run it; it should flag `www`.

**Step 4 — write the runbook.** Capture, in half a page: the one-machine two-resolver test that distinguishes split-horizon from stale cache, the resolver-identification command for your OS, and where each zone copy's source of truth lives in your lab. This is the artifact — the drift-detector script plus the runbook. Together they're a miniature of exactly what a real organization running split-horizon should own.

**Done when:** you can produce two different stable answers for one name on demand, your script catches an injected divergence, and your runbook's cache-vs-view test takes under a minute to run.

## Pitfalls

- **Blaming cache for a view difference.** The most common misdiagnosis. Cache converges after the TTL; views diverge forever. The one-machine, two-resolver test settles it in seconds — run it before touching any TTLs.
- **Split-tunnel VPNs defaulting to the wrong resolver.** "VPN connected, nothing resolves" is almost always the client using its home/public resolver and landing in the external view. Check the client's *actual* resolver binding first, not the tunnel.
- **Browser DoH silently bypassing the internal view.** A browser resolving via DNS-over-HTTPS to a public provider never consults your internal resolvers — internal names fail *only in that browser* while `dig` on the same machine works. Deeply confusing until you know to look for it.
- **Private addresses in the public zone.** One record accidentally placed in the external copy leaks your addressing plan and generates "can't connect" reports exclusively from outside — the hardest population to debug with.
- **Made-up internal TLDs.** `.local` collides with mDNS by RFC; `.corp`/`.home`/`.internal`-style inventions risk collision with real or future TLDs and lock you out of public certificates. Use a subdomain of a domain you own.
- **Hand-maintaining two copies of shared records.** SPF, DKIM, MX, and `www` that must match across views *will* drift if humans edit both files. Generate from one source; diff on a schedule.
- **Treating split-horizon as a security boundary.** Unpublished is not unreachable. Internal names leak through certificate transparency, mail headers, and query logs; access control belongs in the network and the application, never in the phone book.
- **Forgetting split-horizon exists during incidents.** Any incident where symptoms correlate with "inside vs outside" — or "VPN vs office" — should trigger the view question within the first five minutes, not after an hour of cache archaeology.

## Terms used

- **Split-horizon / split-brain / split-view DNS** — serving different answers for the same zone depending on the source of the query.
- **View** — a named server configuration (BIND terminology) pairing a client-match ACL with its own set of zone copies; first matching view answers.
- **ACL (`match-clients`)** — the list of source addresses/networks that select a view.
- **Conditional forwarding** — resolver rule sending queries for a specific domain suffix to designated servers instead of resolving via the public tree.
- **Private hosted zone** — managed-cloud split-horizon: a private zone copy attached to a VPC that shadows the public zone for queries from inside.
- **RFC 1918 addresses** — the private IPv4 ranges (`10/8`, `172.16/12`, `192.168/16`) that don't route on the public internet.
- **Hairpin (NAT loopback)** — internal traffic exiting to a NAT device's public address only to be forwarded back inside; split-horizon exists partly to avoid it.
- **Name collision** — a private internal suffix matching a real public TLD, causing leaked queries to receive someone else's answers.
- **mDNS / `.local`** — multicast DNS (RFC 6762) for local-network discovery; owns the `.local` suffix, which is why internal zones must not use it.
- **Split-tunnel VPN** — VPN mode where only corporate-destined traffic uses the tunnel; notorious for leaving DNS pointed at the wrong view.
- **DoH (DNS over HTTPS)** — encrypted DNS from client to a (often public) resolver; can bypass internal resolvers and thus the internal view.
- **Zone drift** — the two copies of a split zone disagreeing on records that were meant to be identical.

## Going deeper

- Liu & Albitz, *DNS and BIND* — the chapter on views is the definitive treatment of BIND-style split-horizon configuration and its operational care.
- RFC 6762 (Multicast DNS) — the formal reason `.local` belongs to mDNS and not to your internal zone.
- RFC 1918 (Address Allocation for Private Internets) — the private ranges that motivate address-based splitting.
- ICANN's name-collision work (SAC057 and related advisories) — why `.corp`, `.home`, and `.mail` are treated as too dangerous to delegate, and the general case against invented TLDs.
- Your cloud provider's private-zone docs (Route 53 Private Hosted Zones, Azure Private DNS, GCP private zones) — split-horizon as a managed product, including the resolver-endpoint machinery for hybrid networks.
- Rung 6's dig ladder — every diagnostic in this lesson is the Rung 6 toolkit pointed at the view question; re-run that lesson's workflow with `@server` selection in mind.
- Ahead on the ladder: Rung 9's Kubernetes DNS is split-horizon's cousin — `cluster.local` names exist only for resolvers inside the cluster, which is a view boundary drawn around a cluster instead of a corporation.

## Check yourself

1. Two engineers get stable, different answers for the same name — one NXDOMAIN, one a `10.x` address. What single test, runnable from one machine in under a minute, distinguishes split-horizon from stale cache, and what result confirms split-horizon?
2. Name the three main reasons organizations deliberately run split-horizon DNS.
3. A remote employee on a split-tunnel VPN reports "VPN connected but no internal sites resolve." Walk the likely cause and the first thing you'd check on their machine.
4. Why is `internal.example.com` served only by internal resolvers a better home for private names than a made-up TLD like `.corp` or `.local`? Give at least two distinct reasons.
5. Your SPF record was "fixed" three weeks ago, every internal verification shows the fix, yet external mail servers still see the old value and no cache could live that long. What happened, and what tooling change prevents the recurrence?

<details><summary>Answers</summary>

1. From one machine, query the internal resolver (`dig name`) and a public resolver (`dig name @1.1.1.1`). If the two answers differ *and the difference is stable over time* (outlives the TTL), it's split-horizon — one machine reproducing both truths simultaneously rules out per-client stale cache.
2. Hiding internal hostnames from public view (reduced reconnaissance surface), serving RFC 1918 private addresses that only make sense internally, and hairpin/NAT-loopback avoidance — giving internal clients a direct internal path instead of routing out through the firewall and back.
3. The split-tunnel VPN likely didn't repoint (or route) the client's DNS to internal resolvers, so queries go to the home/public resolver and land in the external view, where internal names don't exist. First check: what resolver the machine is actually using (`scutil --dns`, `resolvectl status`, or `Get-DnsClientServerAddress`) — and whether a DoH-enabled browser is bypassing it.
4. (Any two:) You own the parent domain, so collision with real/future public TLDs is impossible; public CAs can issue certificates for it (it's a real public-namespace name) so you avoid running a parallel internal CA everywhere; `.local` specifically is reserved for mDNS by RFC 6762 and gets OS-special-cased; conditional forwarding boundaries are clean and unambiguous.
5. Zone drift between views: the fix was applied only to the internal zone copy, so every internal check reads the corrected copy while the external copy — the one the world's mail servers actually see — still has the old record. Prevention: generate both zone copies' shared records from a single source of truth, and run a scheduled diff of the two views with an allowlist of intentional differences.

</details>

## TL;DR

- Split-horizon DNS serves **different answers for the same name based on who's asking** — via BIND views, separate internal/external server fleets, cloud private zones, or conditional forwarding.
- It's two (or more) **parallel copies of the zone**; the query's source picks the copy, first match wins, no merging.
- Three legit reasons: **hide internal names, serve private RFC 1918 addresses, avoid NAT hairpins.**
- The debugging tell: answers differ **stably and by network position**. Cache differences heal after the TTL; view differences never do.
- The decisive test: from one machine, `dig name` vs `dig name @1.1.1.1` — reproducing both answers yourself rules out cache in one minute.
- Top user-facing failure: **VPN/DoH clients bound to the wrong resolver**, landing in the external view where internal names don't exist.
- Top operator-facing failure: **drift** — shared records (SPF, MX, www) edited in one copy only; generate both from one source and diff on a schedule.
- Never use made-up TLDs (`.corp`, `.local`) for internal zones — use a **subdomain of a domain you own**.
- Split-horizon reduces exposure but is **not a security boundary**; internal names leak via cert-transparency logs, mail headers, and query logs.
- During any incident where symptoms split inside-vs-outside, ask the view question in the **first five minutes**.

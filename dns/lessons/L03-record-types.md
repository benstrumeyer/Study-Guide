# Record Types

> DNS answers are typed rows, not just IP addresses — learn the nine types you'll actually meet, the rules that bind them, and the CNAME traps that bite everyone once.

**Tier:** 3/10 - The Record Alphabet | **Lesson handle:** `dns-record-types`

## Intuition

In Rung 1 you learned DNS is the internet's phone book, and in Rung 2 you watched a recursive resolver walk the tree to fetch an answer. But we've been sloppy about what an "answer" actually is. So far it's been "the IP address for a name." That's only one column of the phone book.

A real phone book entry for a business doesn't just have a phone number. It might have a street address, a fax number, a note saying "for deliveries, use the back entrance," and a pointer saying "see also: our parent company." DNS works the same way. Each name in the tree can have many **typed** pieces of data attached: "here's my IPv4 address" (A), "here's my IPv6 address" (AAAA), "mail for me goes to that server over there" (MX), "I'm just a nickname for this other name" (CNAME), "here's some free-text metadata" (TXT), "ask these servers about everything under me" (NS), and a handful more.

When your resolver asks a question, it doesn't ask "what is example.com?" It asks "what is the **A record** for example.com?" or "what are the **MX records** for example.com?" Name plus type plus class — that's the question. The type is not an implementation detail; it's half the question. A name can have MX records and no A record, or five TXT records and one CNAME... well, actually no, it can't have that last combination, and *why* it can't is one of the most practically important rules in DNS. We'll get there.

The payoff for this rung: when you look at a zone file, a dig output, or a cloud DNS console, every row will make sense — what it's for, what's legal next to it, and which real-world system (mail, TLS certificates, domain verification, load balancers) depends on it.

## What's actually happening

### The resource record: DNS's atomic unit

Everything DNS stores and serves is a **resource record** (RR), defined in RFC 1035. Conceptually, a record is a 5-tuple:

| Field | Meaning | Example |
|---|---|---|
| NAME | The domain name this record is attached to | `www.example.com.` |
| TYPE | What kind of data this is | `A` |
| CLASS | Address family — in practice always `IN` (Internet) | `IN` |
| TTL | How long caches may keep it (seconds) — Rung 4's whole topic | `300` |
| RDATA | The payload, whose format depends on TYPE | `93.184.216.34` |

The CLASS field is a fossil: other classes existed (CH for Chaosnet, HS for Hesiod), but the modern internet uses `IN` everywhere. You'll see it in every zone file and dig output; you can safely read past it.

In zone file syntax — the master file format from RFC 1035, still what BIND uses and what most DNS tooling can import/export — a record is one line:

```
www.example.com.    300    IN    A    93.184.216.34
```

Read left to right: name, TTL, class, type, RDATA. Zone files have some shorthand conventions worth recognizing:

```
$ORIGIN example.com.
$TTL 3600

@                IN  SOA   ns1.example.com. hostmaster.example.com. (
                            2026071301 ; serial
                            7200       ; refresh
                            900        ; retry
                            1209600    ; expire
                            300 )      ; minimum (negative-caching TTL)
@                IN  NS    ns1.example.com.
@                IN  NS    ns2.example.com.
@                IN  A     93.184.216.34
@                IN  AAAA  2606:2800:220:1:248:1893:25c8:1946
www              IN  CNAME example.com.
@                IN  MX    10 mail.example.com.
@                IN  MX    20 mail2.example.com.
mail             IN  A     93.184.216.40
@                IN  TXT   "v=spf1 mx -all"
@                IN  CAA   0 issue "letsencrypt.org"
_sip._tcp        IN  SRV   10 60 5060 sipserver.example.com.
```

Decoding the shorthand:

- `$ORIGIN example.com.` — names that don't end in a dot get this appended. So `www` means `www.example.com.`, and `mail` means `mail.example.com.`. A name ending in a dot (`ns1.example.com.`) is fully qualified and left alone. Forgetting the trailing dot is a classic zone-file bug: `example.com` without the dot becomes `example.com.example.com.`.
- `@` — shorthand for the origin itself, `example.com.`. This name — the top of the zone — is called the **apex** (or "root of the zone", or informally the "naked domain"). Remember the word apex; a crucial rule lives there.
- `$TTL 3600` — the default TTL for records that don't specify one.
- `;` starts a comment; parentheses let one record span multiple lines (traditionally used for SOA).

### RRsets: records travel in groups

All records with the same NAME, TYPE, and CLASS form an **RRset**, and the RRset — not the individual record — is the unit DNS answers with. The two MX records above are one RRset. When a resolver asks for `MX example.com`, it gets both records together, always. You cannot fetch, cache, or (in DNSSEC, Rung 7) sign half an RRset.

This matters practically in three ways:

1. **Round-robin.** If `app.example.com` has four A records, every query returns all four; clients typically try them in order, and many servers rotate the order per response. That's the oldest, crudest load distribution mechanism on the internet — no health checks, no weighting, just a shuffled list.
2. **One TTL per set.** Records in an RRset are supposed to share a TTL; mixed TTLs in one set are an error that servers normalize (RFC 2181 says to treat differing TTLs in an RRset as an error and use a single value).
3. **DNSSEC signs sets.** Foreshadowing Rung 7: the signature (RRSIG) covers the whole RRset, which is part of why the set is the atomic unit.

### The record alphabet, one type at a time

Now the cast of characters. For each: what the RDATA is, what it's really used for in the wild, and the sharp edges.

#### A — IPv4 address

```
api.example.com.  300  IN  A  203.0.113.10
```

The record everyone means when they say "DNS record." RDATA is a single IPv4 address. Multiple A records on one name = round-robin as above. This is the workhorse: when a browser resolves a hostname, it asks for A (and AAAA) records.

#### AAAA — IPv6 address

```
api.example.com.  300  IN  AAAA  2001:db8::10
```

Identical in role to A, but the RDATA is a 128-bit IPv6 address. The name is a nerd joke that stuck: an IPv6 address is four times as long as an IPv4 address, so the type is four A's. Modern clients ask for both A and AAAA in parallel and race the connections (the "Happy Eyeballs" approach), preferring IPv6 when it works. Operational note: publishing an AAAA record for a host whose IPv6 stack is broken creates a subtle class of "slow for some users, fine for others" bugs — clients try v6 first, time out, then fall back.

#### CNAME — canonical name (the alias)

```
www.example.com.  3600  IN  CNAME  example.com.
shop.example.com. 3600  IN  CNAME  myshop.platform-vendor.net.
```

A CNAME says: "this name is an alias; the **canonical** name is over there — go re-ask your question against that name." When a resolver looking for `A www.example.com` finds a CNAME, it restarts the lookup for the target (`example.com`) and chains the answers together. The chain can be several links long (CDNs love this: `www.example.com` → `www.example.com.cdn-vendor.net` → `edge-pool-42.cdn-vendor.net` → A records), though every link costs a potential extra lookup.

CNAME is the type with **rules**, and they're load-bearing:

**Rule 1 — a CNAME must be alone.** If a name has a CNAME record, it may have *no other record types at that name* (DNSSEC's own metadata excepted). The logic: a CNAME says "everything about this name lives at the target." If `www` had both a CNAME and its own TXT record, a query for `TXT www` would be ambiguous — follow the alias, or answer locally? RFC 1034 forbids the coexistence to kill the ambiguity.

**Rule 2 — no CNAME at the zone apex.** This is Rule 1 wearing a trench coat. The apex (`example.com` itself) *must* have SOA and NS records — every zone requires them (Rung 5 explains why). Since those records must exist at the apex, and a CNAME tolerates no neighbors, a CNAME at the apex is illegal.

Rule 2 collides head-on with modern practice. Everyone wants `example.com` (not just `www.example.com`) to point at a load balancer or CDN whose address changes and which the vendor exposes only as a hostname like `lb-12345.cloud-vendor.com`. You can't CNAME the apex to it. The industry's workarounds:

- **Vendor-proprietary "flattened" alias types** — commonly called ALIAS or ANAME records, or Route 53's "Alias" records. These look like a CNAME in the console, but the DNS provider resolves the target itself, server-side, and serves the resulting A/AAAA records at your apex. Standard DNS on the wire; magic behind the curtain. The tradeoff: it's non-standard, provider-specific behavior, and the provider's resolver — not the client's — picks the addresses (which can interact oddly with geo-routing).
- **Redirecting the apex to www** at the HTTP layer and CNAMEing `www`.
- Newer standardized types (SVCB/HTTPS, RFC 9460) aim to solve apex aliasing properly, but adoption is still uneven — know they exist, don't depend on them yet.

#### TXT — free-text (which the internet turned into a load-bearing junk drawer)

```
example.com.                  IN  TXT  "v=spf1 include:_spf.mailvendor.com -all"
_dmarc.example.com.           IN  TXT  "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"
selector1._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIGfMA0GCSq..."
_acme-challenge.example.com.  IN  TXT  "gfj9Xq...token...Rg85nM"
example.com.                  IN  TXT  "google-site-verification=abc123"
```

RDATA is one or more character strings. TXT was designed as "arbitrary human-readable notes" and has become the internet's overloaded configuration channel, because it's the one record type where you can publish structured data without waiting a decade for a new record type to be standardized. The big tenants:

- **SPF** — which servers may send mail claiming to be from your domain (a dedicated SPF record type existed briefly and was deprecated; SPF lives in TXT now).
- **DKIM** — public keys for verifying mail signatures, published under `<selector>._domainkey.<domain>`.
- **DMARC** — policy tying SPF/DKIM results to an action, at `_dmarc.<domain>`.
- **Domain-ownership verification** — Google, Microsoft, AWS, and everyone else says "prove you own this domain by publishing this token as a TXT record."
- **ACME DNS-01 challenges** — Let's Encrypt and friends issue wildcard certificates by asking you to publish a token at `_acme-challenge.<domain>`.

Notice the pattern in several of those names: an underscore-prefixed label (`_dmarc`, `_domainkey`, `_acme-challenge`). Underscores are illegal in hostnames, so `_`-labels can never collide with a real host — a deliberate convention for attaching metadata to a domain without squatting on usable names.

Practical edge: a single TXT character string maxes out at 255 bytes; longer values (DKIM keys, commonly) are split into multiple quoted strings in one record, which readers concatenate.

#### MX — mail exchanger

```
example.com.  IN  MX  10 mail1.example.com.
example.com.  IN  MX  20 backup-mail.example.com.
```

RDATA is a **preference** number plus a hostname. When a mail server wants to deliver mail to `user@example.com`, it looks up MX for `example.com` and tries targets in order of *lowest preference first* — 10 before 20. Equal preferences are load-shared. This is why you can browse a website hosted at one company while your mail flows to a completely different one: A and MX are independent columns of the same phone book row.

Two rules with real-world teeth:

- **MX targets must be hostnames with A/AAAA records — not IP addresses, and not CNAMEs.** Pointing an MX at a CNAME is explicitly against the RFCs; much software tolerates it, some doesn't, and "some mail bounces mysteriously" is a terrible failure mode to debug.
- **No MX at all** historically meant "fall back to the A record" (deliver to the domain's own address). To explicitly say "this domain never receives mail," the modern convention (RFC 7505) is a "null MX": `MX 0 .`.

#### NS — nameserver (the delegation record)

```
example.com.  IN  NS  ns1.dns-host.com.
example.com.  IN  NS  ns2.dns-host.com.
```

RDATA is the hostname of a server that is authoritative for this zone. You met NS records in Rung 2 — they're the referrals the recursive resolver follows down the tree. What's new at this rung: NS records exist in **two places** — in the *parent* zone (where they define the delegation: ".com says: for example.com, ask these servers") and in the *child* zone itself (where they're the authoritative statement of the same fact). Keeping the two copies in agreement is your job, and disagreement is a classic source of half-broken names. The full mechanics — delegation, glue records, lame delegations — are Rung 5's territory; for now, just recognize NS as "the record type that stitches the tree together."

Like MX, NS targets must be hostnames, never IPs, and pointing them at CNAMEs is forbidden.

#### SOA — start of authority (the zone's cover page)

```
example.com.  IN  SOA  ns1.example.com. hostmaster.example.com. (
                        2026071301  ; serial
                        7200        ; refresh
                        900         ; retry
                        1209600     ; expire
                        300 )       ; minimum
```

Exactly one SOA record sits at the apex of every zone. RDATA: the primary nameserver's name, the responsible party's email address (with the `@` replaced by a dot — `hostmaster.example.com.` means `hostmaster@example.com`), and five timers. At this rung you need to recognize the shape and know two things:

1. The **serial** is a version number for the zone; it must increase on every change (date-based `YYYYMMDDnn` is the common convention). Secondaries use it to detect updates — Rung 5.
2. The **minimum** field was repurposed (RFC 2308) as the **negative-caching TTL**: how long resolvers may cache "that name doesn't exist." That single number is why a typo'd lookup can haunt you for minutes after you create the record — the centerpiece of Rung 4.

The rest of the timers (refresh, retry, expire) govern primary/secondary synchronization and get their full treatment in Rung 5.

#### SRV — service locator

```
_sip._tcp.example.com.    IN  SRV  10 60 5060 sipserver.example.com.
_ldap._tcp.example.com.   IN  SRV  0  100 389 dc1.example.com.
```

SRV (RFC 2782) generalizes MX: "for service X over protocol Y at this domain, connect to host H on **port P**," with priority and weight for failover and load-sharing. The name encodes the service: `_service._proto.domain`. RDATA is priority, weight, port, target — lowest priority wins, weight splits load among equals, and crucially the **port** rides along, which A records can't express.

In the wild: Active Directory clients find domain controllers via SRV; SIP/VoIP and XMPP use it; and — foreshadowing Rung 9 — Kubernetes publishes SRV records for named ports on services. The web famously does *not* use SRV (browsers never adopted it), which is part of why the HTTPS/SVCB record type was invented.

#### CAA — certification authority authorization

```
example.com.  IN  CAA  0 issue "letsencrypt.org"
example.com.  IN  CAA  0 issuewild ";"
example.com.  IN  CAA  0 iodef "mailto:security@example.com"
```

CAA (RFC 8659) is a policy record read not by resolvers but by **certificate authorities**: "only the named CAs may issue TLS certificates for this domain." Since 2017, CAs are required by the CA/Browser Forum baseline requirements to check CAA before issuing. `issue` scopes normal certs, `issuewild` scopes wildcards (`";"` means "nobody"), `iodef` says where to report violations. No CAA records at all means "any CA may issue." It's a cheap, high-value hardening step — and a fun outage vector when a company sets CAA for one CA, then a different team tries to auto-renew through another CA and issuance silently fails.

#### PTR — the reverse pointer (in passing)

Everything above maps names → data. PTR records run the other way: IP → name, living under the special domains `in-addr.arpa` (IPv4) and `ip6.arpa` (IPv6). The address is reversed into a name — `10.113.0.203.in-addr.arpa.` PTR `api.example.com.` — because the DNS hierarchy reads right-to-left while IP addresses read left-to-right. You control PTR records only if you control the IP block (usually your ISP or cloud provider does), which is why "set up reverse DNS" is a support-ticket task, not a zone-file edit. Main real-world consumer: mail servers, which distrust senders whose IP has no or mismatched PTR. File it under "know it exists"; it won't reappear on this ladder.

### How the types relate

```mermaid
graph TD
    Q["Query: name + type"] --> APEX["Zone apex (example.com)"]
    APEX -->|"must have"| SOA["SOA — zone metadata,<br/>serial + negative TTL"]
    APEX -->|"must have"| NS["NS — who is authoritative<br/>(delegation glue of the tree)"]
    APEX -->|"may have"| ADDR["A / AAAA — addresses"]
    APEX -->|"may have"| MX["MX — mail goes here<br/>(pref + hostname)"]
    APEX -->|"may have"| TXT["TXT — SPF, DKIM, DMARC,<br/>verification tokens"]
    APEX -->|"may have"| CAA["CAA — which CAs<br/>may issue certs"]
    APEX -.->|"NEVER"| CN0["CNAME — illegal at apex"]
    SUB["Subdomain (www, shop, ...)"] -->|"either"| CN["CNAME — alias, must be ALONE"]
    SUB -->|"or"| OWN["its own A/AAAA/TXT/MX/SRV..."]
    CN -->|"points to"| TARGET["another name → restart lookup there"]
    MX -->|"target must resolve via"| ADDR2["A/AAAA (never CNAME, never IP literal)"]
```

**The apex must carry SOA and NS and therefore can never be a CNAME; subdomains choose between being an alias (CNAME, alone) or having their own typed records.**

### Worked example: one domain, fully dressed

Here is the complete, realistic record set for a small SaaS product, and what each line buys. This is the "one great worked example" — read it slowly; every real zone you meet is a variation of this.

```
$ORIGIN acmeboard.io.
$TTL 3600

; --- zone plumbing ---
@       IN SOA  ns1.dnshost.net. hostmaster.acmeboard.io. (
                 2026071301 7200 900 1209600 300 )
@       IN NS   ns1.dnshost.net.
@       IN NS   ns2.dnshost.net.

; --- web ---
@       IN A     198.51.100.7        ; apex can't be a CNAME → A record
@       IN AAAA  2001:db8:f00d::7    ;   (or provider ALIAS-flattening)
www     IN CNAME acmeboard.io.       ; www is an alias for the apex
app     IN CNAME lb-9f2c.cloudlb-vendor.com.  ; app tier behind vendor LB
status  IN CNAME acmeboard.statuspage-vendor.io. ; hosted status page

; --- mail (hosted at a mail provider) ---
@       IN MX   1  smtp-in.mailvendor.com.
@       IN TXT  "v=spf1 include:_spf.mailvendor.com -all"
mv1._domainkey IN TXT "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3..."
_dmarc  IN TXT  "v=DMARC1; p=quarantine; rua=mailto:dmarc@acmeboard.io"

; --- security & verification ---
@       IN CAA  0 issue "letsencrypt.org"
@       IN TXT  "google-site-verification=K9dQ3xyz"

; --- internal service discovery for the VoIP pilot ---
_sip._tcp IN SRV 10 100 5061 sip1.acmeboard.io.
sip1    IN A     198.51.100.20
```

Walk the dependencies: the browser hitting `www.acmeboard.io` follows the CNAME to the apex and uses its A/AAAA. Mail *to* `founder@acmeboard.io` follows MX to the mail vendor; mail *from* the domain is validated by receivers against the SPF TXT, the DKIM key, and the DMARC policy. Certificate renewal succeeds only through Let's Encrypt because of the CAA record. `status` deliberately lives at the vendor so it stays up when acmeboard's own infrastructure is down. And notice what would break if someone "helpfully" changed the apex A record into a CNAME to the load balancer: the SOA/NS coexistence violation means a compliant server refuses to load the zone at all — the whole domain, mail included, goes dark. That exact edit, made in a rush during an incident, is a genuine recurring outage shape.

Query resolution with a CNAME chain, concretely:

```mermaid
sequenceDiagram
    participant C as Client (wants A of www.acmeboard.io)
    participant R as Recursive resolver
    participant Auth as Authoritative for acmeboard.io
    C->>R: A? www.acmeboard.io
    R->>Auth: A? www.acmeboard.io
    Auth-->>R: CNAME www → acmeboard.io  +  A acmeboard.io = 198.51.100.7
    Note over Auth,R: same zone → server chains the answer itself
    R-->>C: ANSWER: CNAME + A (both cached, each with its own TTL)
    C->>C: connect to 198.51.100.7
```

**A CNAME doesn't answer the question — it redirects it; when alias and target live in the same zone the server chains them in one response, otherwise the resolver must launch a fresh lookup per link.**

## The workflow (copy this)

When you need to add, audit, or reason about records for a domain, run this checklist:

1. **State the question as name + type.** "Point shop.example.com at the storefront vendor" → "shop needs a CNAME." "Receive mail" → "apex needs MX." Never start typing into a DNS console before you can name the record type you're creating.
2. **Check the apex rule first.** Is the name the zone apex? Then CNAME is off the table — use A/AAAA, your provider's ALIAS/flattening feature, or an HTTP redirect to `www`.
3. **Check the loneliness rule.** Creating a CNAME? Verify the name has no other records (a leftover TXT verification token on the same name is the classic blocker — good providers reject the edit, bad ones let you create an illegal zone).
4. **Targets of MX/NS/SRV must be plain hostnames** that resolve to A/AAAA — no IP literals, no CNAMEs. Verify the target resolves before creating the pointer.
5. **Mind the RRset.** Adding a second A record to a name means you're now load-balancing across both — is that what you want? Records with the same name+type are a set, served together.
6. **Verify with dig, type by type** (full fluency is Rung 6, but start now):
   ```
   dig +short A acmeboard.io
   dig +short AAAA acmeboard.io
   dig +short MX acmeboard.io
   dig +short TXT acmeboard.io
   dig +short CAA acmeboard.io
   dig +short NS acmeboard.io
   dig SOA acmeboard.io          ; read the serial + minimum
   ```
   Note there is no useful "give me everything" query: `ANY` queries are deprecated (RFC 8482) and most servers answer them with a stub — you enumerate the types you care about.
7. **Record why each record exists.** A comment in the zone file or IaC (`; ACME challenge for wildcard cert, safe to delete after 2026-08`) is the difference between a tidy zone and an archaeology dig. Zones accrete verification tokens like barnacles.

## Produce the artifact

Build a complete zone file, by hand, for a fictional product of your choosing (pick a different name than acmeboard). Requirements:

1. SOA (date-based serial, sensible minimum) and two NS records at the apex.
2. Apex A + AAAA; a `www` CNAME to the apex; one more CNAME to an external vendor hostname.
3. Working mail: two MX records with different preferences, an SPF TXT, a DKIM TXT under a `_domainkey` name, and a DMARC TXT at `_dmarc`.
4. A CAA record restricting issuance to one CA.
5. One SRV record for a service of your choice, plus the A record its target needs.
6. Two deliberate mistakes, marked with `; BUG:` comments, chosen from: CNAME at apex, CNAME with a sibling record, MX pointing at a CNAME, missing trailing dot causing name doubling. Then write one sentence per bug explaining the observable symptom it would cause.

If you have BIND tooling available, run `named-checkzone yourdomain.test yourfile.zone` and confirm it flags your deliberate bugs; fix them and confirm it passes. If not, trade zones with the CNAME/apex rules table in front of you and lint by eye. Keep the finished, corrected zone file — Rungs 5 and 6 will reuse it.

## Pitfalls

- **CNAME at the apex.** The number-one record-type mistake. Symptoms range from "provider console refuses" (best case) to "zone fails to load and the whole domain — mail, web, everything — vanishes" (worst case). Use ALIAS/flattening or redirect to www.
- **CNAME with roommates.** Adding a CNAME to a name that already has a TXT token (or vice versa: adding a verification TXT to a name that's a CNAME). Strict servers reject it; lax ones serve unpredictable results depending on which record the query matches first.
- **Missing trailing dot.** In a zone file, `CNAME example.com` (no dot) means `example.com.example.com.` — the origin gets appended. The symptom is an NXDOMAIN or a bizarre doubled name in dig output. Cloud consoles usually hide this by not using zone-file syntax; IaC tools usually don't hide it.
- **MX/NS/SRV pointing at a CNAME or an IP literal.** Violates the standards; works with some software, silently fails with other software — the worst compatibility profile possible.
- **Forgetting AAAA is a promise.** Publishing AAAA for a host with broken IPv6 gives a subset of users multi-second connection delays that you will never reproduce from your own (IPv4-happy) machine.
- **Assuming TXT records are inert.** SPF TXT records directly control whether your mail is delivered or junked. A typo in `v=spf1 ... -all` can hard-fail all your legitimate mail. Treat mail-related TXT edits with production-change seriousness.
- **Expecting `dig ANY` to enumerate a zone.** It's deprecated and lies. Query per type, or read the zone at the source of truth.
- **Editing records without knowing the RRset.** Replacing "the" A record when there are three of them, or adding a fourth thinking you're replacing — know whether your provider's edit is "replace set" or "append to set."

> **Common misconception:** "A CNAME is a redirect, like an HTTP 301 — the client ends up talking to the target name." No. CNAME is invisible at the application layer. The browser still shows `www.example.com`, still sends `Host: www.example.com`, and the TLS certificate must still cover `www.example.com` — even if the CNAME chain terminates at `edge-47.cdn-vendor.net`. Only the *address lookup* was delegated. This is exactly why CDN onboarding requires the CDN to serve a certificate for *your* name (and why they ask you to prove domain control first). If you actually want users to end up on a different name, that's an HTTP redirect, not a DNS record.

> **Common misconception:** "MX records tell mail *clients* where to fetch mail, and lowest priority number means least preferred." Both wrong. MX is only consulted by *sending* servers deciding where to deliver inbound mail; your IMAP client settings have nothing to do with MX. And preference 10 beats preference 20 — the number is a cost, not a score.

## Terms used

- **Resource record (RR)** — the atomic unit of DNS data: name, type, class, TTL, RDATA.
- **RDATA** — the type-specific payload of a record (an address for A, a hostname+preference for MX, etc.).
- **RRset** — all records sharing the same name, type, and class; the unit of answering, caching, and signing.
- **Zone apex** — the top name of a zone (the domain itself, `@` in zone files); must hold SOA and NS, can never be a CNAME.
- **Zone file / master file** — the RFC 1035 text format for zone data; `$ORIGIN`, `$TTL`, `@`, and trailing-dot semantics live here.
- **Canonical name** — the "real" name a CNAME alias points at.
- **Preference (MX)** — lower number = tried first.
- **Priority / weight / port (SRV)** — failover order, load share among equals, and the TCP/UDP port of the service.
- **Serial (SOA)** — the zone's version number; must increase on change.
- **Minimum (SOA)** — repurposed as the negative-caching TTL (RFC 2308).
- **Underscore label** — `_dmarc`, `_sip._tcp`, `_acme-challenge`: metadata names that can't collide with hostnames because `_` is illegal in them.
- **PTR** — reverse-mapping record (IP → name) under `in-addr.arpa`/`ip6.arpa`.
- **ALIAS/ANAME/flattening** — non-standard provider features that fake a CNAME at the apex by resolving it server-side into A/AAAA.

## Going deeper

- RFC 1034 §3.6 (resource records, the CNAME rule) and RFC 1035 §3 & §5 (RDATA formats, master file syntax) — the primary sources; shorter and more readable than their reputation.
- RFC 2181 §5 — the formal definition of RRsets and the TTL-uniformity rule.
- RFC 2782 (SRV), RFC 8659 (CAA), RFC 7505 (null MX), RFC 8482 (deprecating ANY).
- Liu & Albitz, *DNS and BIND*, ch. 4 ("Setting Up BIND") — the classic walkthrough of writing a real zone file, including every trailing-dot mistake you're about to make.
- RFC 9460 (SVCB/HTTPS records) — where apex aliasing and service parameters are headed; read after this ladder, not during.
- Skim your own domains: export the zone for any domain you control and identify every record's tenant. Unrecognized TXT tokens are homework.

## Check yourself

1. What five fields make up a resource record, and which one determines the format of the last one?
2. Why exactly is a CNAME forbidden at the zone apex? (Two rules combine — name both.)
3. Your zone has `shop IN CNAME vendor-shops.example-vendor.net` and a colleague wants to add `shop IN TXT "verification-token-xyz"` for a vendor onboarding flow. What do you tell them, and what are their options?
4. Mail sent *to* your domain is bouncing. Which record type do you check first, and name two rules its target must satisfy.
5. What does an RRset have to do with round-robin load distribution, and why can't you give one of four A records a shorter TTL than its siblings?

<details><summary>Answers</summary>

1. NAME, TYPE, CLASS, TTL, RDATA. The TYPE determines the RDATA format (an IPv4 address for A, preference+hostname for MX, priority/weight/port/target for SRV, etc.).
2. Rule A: every zone apex must carry SOA and NS records. Rule B: a name holding a CNAME may hold no other record types. Since the apex is forced to have SOA+NS, and a CNAME can't coexist with them, a CNAME at the apex is illegal. Workarounds: provider ALIAS/flattening, or redirect the apex to www at the HTTP layer.
3. They can't — a CNAME must be alone at its name; adding the TXT beside it creates an illegal (and unpredictably served) configuration. Options: publish the token at a different name if the vendor allows it, temporarily replace the CNAME with the TXT during verification and swap back, or check whether the vendor supports verification via the CNAME target instead.
4. MX. Its target must be a plain hostname (not an IP literal) that resolves via A/AAAA records, and it must not point at a CNAME. Also sanity-check the preference ordering — lowest number is tried first.
5. All A records with the same name form one RRset, which is always served together — clients receiving the full list (often in rotated order) is what produces round-robin distribution. Records in an RRset are required to share a TTL (RFC 2181 treats divergent TTLs in a set as an error to be normalized), because the set is cached and expires as a unit.

</details>

## TL;DR

- A DNS record is a typed 5-tuple: name, type, class (always IN), TTL, RDATA — and the *type* is half the question every resolver asks.
- Records with the same name+type form an RRset: served, cached, and (later) signed as one unit; multiple A records in a set = round-robin.
- A/AAAA = addresses; CNAME = alias that restarts the lookup at another name; TXT = the junk drawer that now carries SPF, DKIM, DMARC, and every verification token; MX = inbound-mail target (lowest preference wins); NS = delegation stitching; SOA = zone cover page (serial + negative-cache TTL); SRV = service+port locator; CAA = which CAs may issue your certs; PTR = reverse lookup, owned by whoever owns the IP block.
- The two CNAME laws: a CNAME must be **alone** at its name, and therefore can **never sit at the zone apex** (which must hold SOA+NS). ALIAS/flattening is the provider workaround.
- MX/NS/SRV targets must be real hostnames with A/AAAA — never IP literals, never CNAMEs.
- Trailing dots matter in zone files: `example.com` without one becomes `example.com.example.com.`.
- CNAME is not an HTTP redirect — the client keeps the original name for Host headers and TLS.
- `dig ANY` is dead; audit a zone by querying each type you care about, or read the zone at its source.

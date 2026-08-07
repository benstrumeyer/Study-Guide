# DNS — The Route Up

Ten rungs from "what is a domain name" to architect-level judgment about the internet's most outage-prone dependency. Each rung assumes only the rungs below it. Canon: RFC 1034/1035, Liu and Albitz *DNS and BIND*, and real public postmortems (discussed qualitatively).

## Rung 1 — The Phone Book
**Concepts:** why names exist at all, domain names vs IP addresses, the hierarchy read right-to-left (root → TLD → domain → host), FQDNs and the invisible trailing dot, hosts files as the ancestor of DNS.

**Handle:** DNS is the phone book of the internet — you know the name, it finds the number, and like a phone book it is copied everywhere and slightly out of date.

Lesson: [L01 — What DNS Is](./lessons/L01-what-dns-is.md)

## Rung 2 — The Resolution Walk
**Concepts:** stub resolver → recursive resolver → root servers → TLD servers → authoritative servers; recursive vs iterative queries; referrals; who runs each tier; UDP port 53 and the TCP fallback; where your machine's resolver config lives.

**Handle:** Your machine asks one question and one helper does all the walking — the recursive resolver climbs down the tree by asking "who would know?" at each step.

Lesson: [L02 — The Resolution Path](./lessons/L02-resolution-path.md)

## Rung 3 — The Record Alphabet
**Concepts:** resource records and RRsets; A, AAAA, CNAME, TXT, MX, NS, SOA, SRV, CAA (plus PTR in passing); zone file syntax; the CNAME rules (nothing else beside it, never at the apex); what each type is actually used for in the wild.

**Handle:** A record is a typed row in the phone book — same name, different columns for "address", "mail goes here", "ask that server instead", and "free-text notes."

Lesson: [L03 — Record Types](./lessons/L03-record-types.md)

## Rung 4 — Cache Rules Everything
**Concepts:** TTLs and who honors them; the caching layers (browser, OS/stub, recursive resolver, app runtimes that never re-resolve); negative caching and NXDOMAIN (RFC 2308, the SOA minimum field); TTL strategy for migrations; why "I changed it but it still shows the old one" is the default experience.

**Handle:** Every DNS answer comes with an expiry date, and a dozen strangers between you and the truth are all allowed to serve leftovers until it passes.

Lesson: [L04 — TTLs and Caching](./lessons/L04-ttls-and-caching.md)

## Rung 5 — Zones and Handoffs
**Concepts:** zones vs domains; delegation via NS records in the parent; glue records and why they break the chicken-and-egg; SOA fields decoded (serial, refresh, retry, expire, minimum); primaries, secondaries, and zone transfer (AXFR); registrar vs registry vs DNS host; lame delegation.

**Handle:** The DNS tree is a chain of handoffs — each parent only knows who to point at next, and a handoff to a server that doesn't answer is how names half-break.

Lesson: [L05 — Zones and Delegation](./lessons/L05-zones-and-delegation.md)

## Rung 6 — dig Detective
**Concepts:** dig fluently — `+short`, `@server`, `+trace`, `+norecurse`, `+dnssec`; reading the QUESTION/ANSWER/AUTHORITY/ADDITIONAL sections and header flags (aa, rd, ra); status codes NOERROR/NXDOMAIN/SERVFAIL and what each implies; the debugging ladder: is the record wrong, is a cache stale, or is the delegation broken; nslookup/resolvectl as fallbacks.

**Handle:** dig lets you impersonate every party in the resolution walk — ask the authoritative server directly and you bypass every liar in the middle.

Lesson: [L06 — Debugging with dig](./lessons/L06-debugging-with-dig.md)

## Rung 7 — Signed and Sealed
**Concepts:** the cache-poisoning problem DNSSEC exists to solve; what DNSSEC proves (authenticity, integrity) and what it doesn't (confidentiality); the chain of trust in plain English: root trust anchor → DS record in the parent → DNSKEY → RRSIG over each RRset; KSK vs ZSK at handle-level; validating resolvers and SERVFAIL on failure; why expired signatures make zones vanish; where DoH/DoT fit next to DNSSEC.

**Handle:** DNSSEC is a wax seal, not an envelope — anyone can still read the letter, but a validating resolver can tell if it was forged, and a cracked seal means the letter gets thrown away entirely.

Lesson: [L07 — DNSSEC in Plain English](./lessons/L07-dnssec-plain-english.md)

## Rung 8 — Two Faces of Truth
**Concepts:** split-horizon (split-brain) DNS: different answers for the same name by network position; views and conditional forwarding; internal zones and private TLD pitfalls; why organizations do it (hiding internals, hairpin avoidance, private addressing); the failure modes: VPN clients on the wrong view, leaked internal names, two engineers seeing different answers and both being "right."

**Handle:** Split-horizon means the phone book answers differently depending on who's asking — powerful, and the reason "works on my machine" is sometimes literally true.

Lesson: [L08 — Split-Horizon DNS](./lessons/L08-split-horizon.md)

## Rung 9 — Cluster Nameplates
**Concepts:** DNS as the backbone of service discovery; Kubernetes naming: `service.namespace.svc.cluster.local`; CoreDNS and how it answers from cluster state; ClusterIP services vs headless services (one VIP vs all pod IPs); SRV records for named ports; ndots:5 and search domains — why one external lookup becomes five failed queries; conntrack/UDP flakiness and NodeLocal DNSCache at handle-level; the same patterns in Consul and cloud private zones.

**Handle:** Kubernetes turned DNS into its service registry — every pod carries a search-domain guess list, so short names work like magic and external names pay a tax.

Lesson: [L09 — DNS in Kubernetes](./lessons/L09-dns-in-kubernetes.md)

## Rung 10 — Outage Epicenter
**Concepts:** why DNS is the common thread in so many postmortems: it's a global, cached, eventually-consistent system at the front of every request; recurring outage shapes (bad record propagated everywhere, DNSSEC expiry, the self-lockout where fixing DNS requires services that need DNS, resolver overload cascades); deliberate TTL strategy and its tradeoffs; resilience design: multi-provider or anycast authoritative DNS, health-checked failover, staged record rollout, monitoring from outside your own zone, out-of-band access; a debugging doctrine for the 3 a.m. page.

**Handle:** "It's always DNS" isn't a joke about DNS being bad — it's the recognition that DNS sits in front of everything, so it's where every other failure first becomes visible, and where one bad push touches the whole world at once.

Lesson: [L10 — Outage Anatomy and Architecture](./lessons/L10-outage-anatomy.md)

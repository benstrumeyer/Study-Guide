# DNS — Rate Yourself 1-10

Read each level top to bottom. Your level is the highest one where every descriptor is honestly true. Be strict — "I read about it once" does not count.

## Level 1 — The Phone Book
- You can explain what a domain name and an IP address are, and why the internet needs a lookup system between them.
- You know that typing a URL triggers a name lookup before any page loads.
- You could not yet name what actually answers that lookup.

## Level 2 — The Resolution Walk
- You can narrate the full resolution path without looking it up: stub resolver → recursive resolver → root → TLD → authoritative.
- You can explain the difference between a recursive and an iterative query, and which servers do which.
- You know what your OS's stub resolver is and where its config lives (resolv.conf, or the Windows equivalent).

## Level 3 — The Record Alphabet
- You can describe A, AAAA, CNAME, TXT, MX, NS, SOA, SRV, and CAA from memory, including what each is for.
- You know the CNAME rules of thumb: no CNAME at a zone apex, no other records alongside a CNAME.
- You can read a zone file line and say what each field means.

## Level 4 — Cache Rules Everything
- You can list the caching layers a lookup can hit (browser, OS, recursive resolver, sometimes app runtime) and explain who honors the TTL.
- You can explain negative caching: what NXDOMAIN is, and why a "does not exist" answer sticks around (SOA minimum / RFC 2308).
- You can reason about a migration: what TTL to lower, when, and why the old value keeps showing up anyway.

## Level 5 — Zones and Handoffs
- You can explain delegation: how NS records in the parent hand authority to the child, and why glue records exist.
- You can decode every SOA field (serial, refresh, retry, expire, minimum) and say what each one actually controls.
- You can spot a lame delegation and explain why it causes intermittent failures rather than a clean outage.
- You know the difference between a registrar, a registry, and a DNS hosting provider.

## Level 6 — dig Detective
- You can debug a DNS problem with dig without googling flags: `dig +trace`, `dig @server`, `+norecurse`, `+short`, reading the ANSWER/AUTHORITY/ADDITIONAL sections.
- You can distinguish NXDOMAIN vs SERVFAIL vs NOERROR-with-no-answer, and name a likely cause for each.
- You can tell "the record is wrong" from "a cache is stale" from "the delegation is broken" using queries against specific servers.

## Level 7 — Signed and Sealed
- You can explain DNSSEC in plain English to a non-expert: what it proves (authenticity/integrity), what it does not (confidentiality).
- You can walk the chain of trust: root trust anchor → DS in parent → DNSKEY → RRSIG on the record set.
- You know the classic DNSSEC failure mode (expired or broken signatures making a whole zone vanish for validating resolvers) and how to check with `dig +dnssec`.

## Level 8 — Two Faces of Truth
- You can design a split-horizon setup: internal and external views of the same name, and explain why organizations do it.
- You can list the sharp edges: leaked internal names, VPN clients getting the wrong view, debugging confusion when two people see different answers for the same name.
- You know what conditional forwarding is and when to reach for it.

## Level 9 — Cluster Nameplates
- You can explain how service discovery in Kubernetes rides on DNS: CoreDNS, the `service.namespace.svc.cluster.local` scheme, headless services returning pod IPs, SRV records for ports.
- You can explain ndots and search domains, and why they cause the notorious flood of failed lookups for external names.
- You can debug "DNS is slow/flaky in the cluster" methodically rather than by restarting things.

## Level 10 — Outage Epicenter
- You can explain, with reference to real public postmortems, the recurring DNS outage shapes: bad record pushed everywhere at once, DNSSEC expiry, TTLs too long to roll back fast (or too short to survive resolver failure), and the self-lockout where the tools to fix DNS depend on DNS.
- You can set a deliberate TTL strategy for a system and defend the tradeoffs.
- You can design DNS for resilience: multiple providers or anycast, health-checked failover, staged rollout of record changes, and out-of-band access that survives your own zone going dark.
- Colleagues bring you their weird DNS problems, and your first three questions usually find it.

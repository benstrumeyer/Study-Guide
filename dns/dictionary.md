# DNS — Dictionary

Every technical term the ladder leans on, in plain English. Alphabetized.

**A record** — Maps a domain name to an IPv4 address. The most basic "name → number" row in the phone book.

**AAAA record** — Maps a domain name to an IPv6 address. Same job as an A record, four-times-wider addresses ("quad-A").

**anycast** — A routing technique where many servers around the world share one IP address, and the network delivers your packet to the nearest one. How root servers and big DNS providers survive load and stay fast.

**authoritative server** — A nameserver that holds the actual records for a zone and answers for them as the source of truth, rather than repeating cached answers from someone else.

**AXFR (zone transfer)** — The operation where a secondary server copies an entire zone from a primary. How multiple authoritative servers stay in sync.

**CAA record** — Lists which certificate authorities are allowed to issue TLS certificates for a domain. A guardrail against mis-issued certs, checked by CAs before issuance.

**cache poisoning** — Tricking a resolver into caching a forged answer, so everyone downstream gets sent to the attacker's address until the lie expires. The attack DNSSEC was built to stop.

**CNAME record** — An alias: "this name is really that other name, go look there." Two hard rules: a CNAME can't coexist with other records at the same name, and it can't live at the zone apex (the bare domain).

**conditional forwarding** — Resolver configuration that sends queries for specific zones to specific servers (e.g., "anything ending in corp.internal goes to the office DNS"). A common building block of split-horizon setups.

**CoreDNS** — The DNS server that ships as the default inside Kubernetes clusters. It answers queries by reading cluster state (services, pods) instead of static zone files.

**delegation** — A parent zone handing responsibility for a subtree to child nameservers via NS records. The mechanism that makes DNS a distributed system instead of one giant file.

**dig** — The standard command-line tool for asking DNS questions and seeing the raw answers. Flags like `@server`, `+short`, `+trace`, and `+norecurse` let you query any party in the resolution path directly.

**DNSKEY record** — Publishes a zone's public signing keys so validators can check its signatures. One link in the DNSSEC chain of trust.

**DNSSEC** — Extensions that cryptographically sign DNS records so resolvers can verify answers weren't forged or tampered with. It proves authenticity and integrity, not privacy — anyone can still read the traffic.

**DoH / DoT (DNS over HTTPS / TLS)** — Encrypting the transport between your machine and the resolver so eavesdroppers can't read or modify queries in flight. Complements DNSSEC: DoH/DoT is the envelope, DNSSEC is the seal.

**DS record** — A hash of a child zone's key, published in the *parent* zone. It's how trust hops across a delegation boundary in DNSSEC.

**FQDN (fully qualified domain name)** — A complete name all the way to the root, like `www.example.com.` — the trailing dot is the (usually invisible) root. Anything shorter is relative and subject to search-domain guessing.

**glue record** — An IP address for a nameserver stored in the parent zone, needed when the nameserver's own name lives inside the zone it serves. Breaks the chicken-and-egg ("to find ns1.example.com I must first resolve example.com").

**headless service** — A Kubernetes service with no virtual IP: a DNS lookup returns all the individual pod IPs instead of one ClusterIP. Used when clients need to pick or enumerate backends themselves.

**hosts file** — A local text file mapping names to IPs, checked before DNS. The pre-DNS ancestor of the whole system, and still handy for testing overrides.

**iterative query** — A query where the server answers with the best referral it has ("I don't know, but ask them") rather than chasing the answer itself. What recursive resolvers use as they walk down the tree.

**KSK / ZSK (key-signing key / zone-signing key)** — DNSSEC's two-key split: the ZSK signs the zone's records day-to-day, while the KSK signs the keys themselves and is what the parent's DS record vouches for. Lets you rotate the working key without bothering the parent.

**lame delegation** — A delegation pointing at a server that doesn't actually answer authoritatively for the zone. Names half-break: some queries work (via the good servers), some fail, seemingly at random.

**MX record** — Says which mail servers accept email for a domain, with priorities. Why "the website works but email is down" is possible — web and mail are separate rows.

**ndots** — A resolver setting: names with fewer than this many dots get the search domains appended and tried first. Kubernetes sets ndots:5, so a lookup of an external name burns through several doomed cluster-suffix queries before the real one.

**negative caching** — Caching the *absence* of a record: a resolver remembers an NXDOMAIN and keeps saying "doesn't exist" until the negative TTL passes (governed by the SOA minimum field, per RFC 2308). Why querying a name before you create it can bite you.

**NodeLocal DNSCache** — A Kubernetes add-on that runs a small DNS cache on every node so pods query locally instead of crossing the network for each lookup. Sidesteps the conntrack/UDP flakiness that plagues busy clusters.

**NS record** — Names the authoritative nameservers for a zone. Present in both the parent (where it performs the delegation) and the child (where it states the truth).

**NXDOMAIN** — The response code meaning "this name does not exist at all." Distinct from a name that exists but has no records of the requested type.

**PTR record** — The reverse lookup: maps an IP address back to a name. Used by mail servers, logging, and diagnostics; lives in special reverse zones.

**recursive resolver** — The server that does the full resolution walk on your behalf — root, TLD, authoritative — then caches the result. Usually run by your ISP, your company, or a public service like 1.1.1.1 or 8.8.8.8.

**referral** — A non-answer that points you closer to the answer: "I don't host that zone, but these nameservers do." The glue of the iterative walk down the tree.

**registrar** — The company you rent a domain name from (e.g., Namecheap). It submits your nameserver choices to the registry; it doesn't have to be the company hosting your DNS records.

**registry** — The organization operating a TLD's zone (e.g., Verisign for .com). It publishes the delegations registrars submit.

**resolv.conf** — The classic Unix file declaring which resolver a machine uses, plus search domains and options like ndots. In Kubernetes, each pod gets one generated to point at cluster DNS.

**resource record (RR)** — One entry in DNS: a name, a type, a TTL, and a value. Everything DNS serves is made of these.

**root servers** — The 13 named server clusters (a.root-servers.net through m, each anycast into many real machines) at the top of the tree. They don't know your website — they know who runs each TLD.

**RRset** — All records of the same name and type, treated as one unit. Matters because DNSSEC signs whole RRsets, not individual records.

**RRSIG record** — A DNSSEC signature over an RRset, made with the zone's private key. Expired RRSIGs are a classic outage: validating resolvers throw the zone away with SERVFAIL.

**search domains** — Suffixes the resolver appends to short names before trying them as-is (type `db`, it tries `db.corp.example.com` first). Convenient, and a multiplier of wasted queries in Kubernetes.

**SERVFAIL** — The response code meaning "something went wrong trying to resolve this" — the server couldn't get an answer, couldn't reach the authoritative servers, or DNSSEC validation failed. The vaguest and most investigation-worthy status.

**SOA record** — The zone's title page: primary server, admin contact, serial number, and the timers (refresh, retry, expire, minimum) governing zone transfers and negative caching. One per zone, at the apex.

**split-horizon DNS** — Serving different answers for the same name depending on who's asking (inside vs outside the network). Also called split-brain; implemented with views or separate internal servers.

**SRV record** — A record that says where a named service lives: host, port, priority, and weight. Used by protocols like SIP and LDAP, and by Kubernetes for named ports on services.

**stub resolver** — The minimal DNS client built into your OS. It doesn't walk the tree itself; it asks a recursive resolver and trusts the reply.

**TLD (top-level domain)** — The rightmost label: .com, .org, .io, country codes. Each TLD's servers hold the delegations for every domain registered under it.

**trust anchor** — The public key a validator trusts axiomatically — for DNSSEC, the root zone's key, shipped with resolver software. Every validation chain must trace back to it.

**TTL (time to live)** — The number of seconds a cached answer may be reused before it must be re-fetched. Low TTLs mean fast change propagation and more query load; high TTLs mean the opposite — and every cache between you and the truth honors its own copy.

**TXT record** — Free-text records attached to a name. In practice the workhorse for machine-readable claims: SPF, DKIM, domain-ownership verification.

**UDP port 53** — DNS's home: queries normally travel as single UDP packets to port 53, falling back to TCP for large answers (common with DNSSEC) or zone transfers.

**validating resolver** — A recursive resolver that checks DNSSEC signatures before returning answers. If validation fails, it returns SERVFAIL rather than serve a possibly-forged record.

**views** — A nameserver feature (notably in BIND) that selects which version of a zone to serve based on the client's source address. The standard implementation of split-horizon.

**zone** — The portion of the DNS tree one organization administers as a unit, stored in a zone file and served by its authoritative servers. A domain and its zone differ when subtrees are delegated away.

**zone apex** — The root name of a zone itself (`example.com`, not `www.example.com`). Where the SOA and NS records live, and where CNAMEs are forbidden.

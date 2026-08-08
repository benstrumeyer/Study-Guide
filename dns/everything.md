Dns. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/high-level-lesson.md)
5. [What Dns Is](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L01-what-dns-is.md)
6. [Resolution Path](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L02-resolution-path.md)
7. [Record Types](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L03-record-types.md)
8. [Ttls And Caching](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L04-ttls-and-caching.md)
9. [Zones And Delegation](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L05-zones-and-delegation.md)
10. [Debugging With Dig](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L06-debugging-with-dig.md)
11. [Dnssec Plain English](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L07-dnssec-plain-english.md)
12. [Split Horizon](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L08-split-horizon.md)
13. [Dns In Kubernetes](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L09-dns-in-kubernetes.md)
14. [Outage Anatomy](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/lessons/L10-outage-anatomy.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/dns/dictionary.md)


Part 1. Index.

DNS.

From "what's a phone book" to surviving the 3 a.m. outage, a ten rung ladder through how names become addresses.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

DNS, Rate Yourself 1 10.

Read each level top to bottom. Your level is the highest one where every descriptor is honestly true. Be strict, "I read about it once" does not count.

Level 1, The Phone Book.
You can explain what a domain name and an IP address are, and why the internet needs a lookup system between them.
You know that typing a URL triggers a name lookup before any page loads.
You could not yet name what actually answers that lookup.

Level 2, The Resolution Walk.
You can narrate the full resolution path without looking it up: stub resolver becomes recursive resolver becomes root becomes TLD becomes authoritative.
You can explain the difference between a recursive and an iterative query, and which servers do which.
You know what your OS's stub resolver is and where its config lives (resolv.conf, or the Windows equivalent).

Level 3, The Record Alphabet.
You can describe A, AAAA, CNAME, TXT, MX, NS, SOA, SRV, and CAA from memory, including what each is for.
You know the CNAME rules of thumb: no CNAME at a zone apex, no other records alongside a CNAME.
You can read a zone file line and say what each field means.

Level 4, Cache Rules Everything.
You can list the caching layers a lookup can hit (browser, OS, recursive resolver, sometimes app runtime) and explain who honors the TTL.
You can explain negative caching: what NXDOMAIN is, and why a "does not exist" answer sticks around (SOA minimum / RFC 2308).
You can reason about a migration: what TTL to lower, when, and why the old value keeps showing up anyway.

Level 5, Zones and Handoffs.
You can explain delegation: how NS records in the parent hand authority to the child, and why glue records exist.
You can decode every SOA field (serial, refresh, retry, expire, minimum) and say what each one actually controls.
You can spot a lame delegation and explain why it causes intermittent failures rather than a clean outage.
You know the difference between a registrar, a registry, and a DNS hosting provider.

Level 6, dig Detective.
You can debug a DNS problem with dig without googling flags, reading the ANSWER/AUTHORITY/ADDITIONAL sections.
You can distinguish NXDOMAIN vs SERVFAIL vs NOERROR with no answer, and name a likely cause for each.
You can tell "the record is wrong" from "a cache is stale" from "the delegation is broken" using queries against specific servers.

Level 7, Signed and Sealed.
You can explain DNSSEC in plain English to a non expert: what it proves (authenticity/integrity), what it does not (confidentiality).
You can walk the chain of trust: root trust anchor becomes DS in parent becomes DNSKEY becomes RRSIG on the record set.
You know the classic DNSSEC failure mode (expired or broken signatures making a whole zone vanish for validating resolvers) and how to check with.

Level 8, Two Faces of Truth.
You can design a split horizon setup: internal and external views of the same name, and explain why organizations do it.
You can list the sharp edges: leaked internal names, VPN clients getting the wrong view, debugging confusion when two people see different answers for the same name.
You know what conditional forwarding is and when to reach for it.

Level 9, Cluster Nameplates.
You can explain how service discovery in Kubernetes rides on DNS: CoreDNS, the service.namespace.svc.cluster.local scheme, headless services returning pod IPs, SRV records for ports.
You can explain ndots and search domains, and why they cause the notorious flood of failed lookups for external names.
You can debug "DNS is slow/flaky in the cluster" methodically rather than by restarting things.

Level 10, Outage Epicenter.
You can explain, with reference to real public postmortems, the recurring DNS outage shapes: bad record pushed everywhere at once, DNSSEC expiry, TTLs too long to roll back fast (or too short to survive resolver failure), and the self lockout where the tools to fix DNS depend on DNS.
You can set a deliberate TTL strategy for a system and defend the tradeoffs.
You can design DNS for resilience: multiple providers or anycast, health checked failover, staged rollout of record changes, and out of band access that survives your own zone going dark.
Colleagues bring you their weird DNS problems, and your first three questions usually find it.


Part 3. Concepts.

DNS, The Route Up.

Ten rungs from "what is a domain name" to architect level judgment about the internet's most outage prone dependency. Each rung assumes only the rungs below it. Canon: RFC 1034/1035, Liu and Albitz DNS and BIND, and real public postmortems (discussed qualitatively).

Rung 1, The Phone Book.

Concepts: why names exist at all, domain names vs IP addresses, the hierarchy read right to left (root becomes TLD becomes domain becomes host), FQDNs and the invisible trailing dot, hosts files as the ancestor of DNS.

Handle: DNS is the phone book of the internet, you know the name, it finds the number, and like a phone book it is copied everywhere and slightly out of date.

Lesson: L01, What DNS Is

Rung 2, The Resolution Walk.

Concepts: stub resolver becomes recursive resolver becomes root servers becomes TLD servers becomes authoritative servers; recursive vs iterative queries; referrals; who runs each tier; UDP port 53 and the TCP fallback; where your machine's resolver config lives.

Handle: Your machine asks one question and one helper does all the walking, the recursive resolver climbs down the tree by asking "who would know?" at each step.

Lesson: L02, The Resolution Path

Rung 3, The Record Alphabet.

Concepts: resource records and RRsets; A, AAAA, CNAME, TXT, MX, NS, SOA, SRV, CAA (plus PTR in passing); zone file syntax; the CNAME rules (nothing else beside it, never at the apex); what each type is actually used for in the wild.

Handle: A record is a typed row in the phone book, same name, different columns for "address", "mail goes here", "ask that server instead", and "free text notes."

Lesson: L03, Record Types

Rung 4, Cache Rules Everything.

Concepts: TTLs and who honors them; the caching layers (browser, OS/stub, recursive resolver, app runtimes that never re resolve); negative caching and NXDOMAIN (RFC 2308, the SOA minimum field); TTL strategy for migrations; why "I changed it but it still shows the old one" is the default experience.

Handle: Every DNS answer comes with an expiry date, and a dozen strangers between you and the truth are all allowed to serve leftovers until it passes.

Lesson: L04, TTLs and Caching

Rung 5, Zones and Handoffs.

Concepts: zones vs domains; delegation via NS records in the parent; glue records and why they break the chicken and egg; SOA fields decoded (serial, refresh, retry, expire, minimum); primaries, secondaries, and zone transfer (AXFR); registrar vs registry vs DNS host; lame delegation.

Handle: The DNS tree is a chain of handoffs, each parent only knows who to point at next, and a handoff to a server that doesn't answer is how names half break.

Lesson: L05, Zones and Delegation

Rung 6, dig Detective.

Concepts: dig fluently; reading the QUESTION/ANSWER/AUTHORITY/ADDITIONAL sections and header flags (aa, rd, ra); status codes NOERROR/NXDOMAIN/SERVFAIL and what each implies; the debugging ladder: is the record wrong, is a cache stale, or is the delegation broken; nslookup/resolvectl as fallbacks.

Handle: dig lets you impersonate every party in the resolution walk, ask the authoritative server directly and you bypass every liar in the middle.

Lesson: L06, Debugging with dig

Rung 7, Signed and Sealed.

Concepts: the cache poisoning problem DNSSEC exists to solve; what DNSSEC proves (authenticity, integrity) and what it doesn't (confidentiality); the chain of trust in plain English: root trust anchor becomes DS record in the parent becomes DNSKEY becomes RRSIG over each RRset; KSK vs ZSK at handle level; validating resolvers and SERVFAIL on failure; why expired signatures make zones vanish; where DoH/DoT fit next to DNSSEC.

Handle: DNSSEC is a wax seal, not an envelope, anyone can still read the letter, but a validating resolver can tell if it was forged, and a cracked seal means the letter gets thrown away entirely.

Lesson: L07, DNSSEC in Plain English

Rung 8, Two Faces of Truth.

Concepts: split horizon (split brain) DNS: different answers for the same name by network position; views and conditional forwarding; internal zones and private TLD pitfalls; why organizations do it (hiding internals, hairpin avoidance, private addressing); the failure modes: VPN clients on the wrong view, leaked internal names, two engineers seeing different answers and both being "right."

Handle: Split horizon means the phone book answers differently depending on who's asking, powerful, and the reason "works on my machine" is sometimes literally true.

Lesson: L08, Split Horizon DNS

Rung 9, Cluster Nameplates.

Concepts: DNS as the backbone of service discovery; Kubernetes naming: service.namespace.svc.cluster.local; CoreDNS and how it answers from cluster state; ClusterIP services vs headless services (one VIP vs all pod IPs); SRV records for named ports; ndots:5 and search domains, why one external lookup becomes five failed queries; conntrack/UDP flakiness and NodeLocal DNSCache at handle level; the same patterns in Consul and cloud private zones.

Handle: Kubernetes turned DNS into its service registry, every pod carries a search domain guess list, so short names work like magic and external names pay a tax.

Lesson: L09, DNS in Kubernetes

Rung 10, Outage Epicenter.

Concepts: why DNS is the common thread in so many postmortems: it's a global, cached, eventually consistent system at the front of every request; recurring outage shapes (bad record propagated everywhere, DNSSEC expiry, the self lockout where fixing DNS requires services that need DNS, resolver overload cascades); deliberate TTL strategy and its tradeoffs; resilience design: multi provider or anycast authoritative DNS, health checked failover, staged record rollout, monitoring from outside your own zone, out of band access; a debugging doctrine for the 3 a.m. page.

Handle: "It's always DNS" isn't a joke about DNS being bad, it's the recognition that DNS sits in front of everything, so it's where every other failure first becomes visible, and where one bad push touches the whole world at once.

Lesson: L10, Outage Anatomy and Architecture


Part 4. High Level Lesson.

DNS, The High Level Lesson.
One self contained mini course over the whole ladder: the internet's phone book, how names become addresses, and why the phone book is the epicenter of so many outages. Built for voice, every idea is spoken in full prose, no diagram required.

This file compresses all ten rungs of the DNS guide into one continuous lesson. Each Part carries the rung's Handle (the core mental model), the mechanism explained fully in plain language, one worked example, and a few self quiz questions. Canon throughout: RFC 1034 and 1035, Liu and Albitz's DNS and BIND, and the recurring shapes of real public postmortems, discussed qualitatively.

Part 1, The Phone Book.

Handle: DNS is the phone book of the internet, you know the name, it finds the number, and like a phone book it is copied everywhere and slightly out of date.

Computers route traffic by IP addresses, numbers like 93.184.216.34 or, in IPv6, long hexadecimal strings. Humans are terrible at numbers and great at names, and more importantly, names are stable intent while addresses are current implementation. When you type www.example.com, you mean "the example website," not "whatever machine happens to hold that address today." DNS, the Domain Name System, is the global, distributed database that translates the stable name into the current number, so the people running the site can move machines, change providers, and rebalance load without every user on Earth updating anything.

The names themselves have a structure, and the structure reads right to left. Take www.example.com. The rightmost part is actually invisible: a trailing dot representing the root of the entire naming tree, the single starting point above everything. Then comes com, a top level domain or TLD, one of the big branches: com, org, net, country codes like uk and jp, and hundreds of newer ones. Then example, a domain registered under that TLD by some organization. Then www, a host or subdomain inside that organization's territory. A name written out completely, all the way to the root, is called a fully qualified domain name, or FQDN. So the hierarchy runs root, then TLD, then domain, then host, and everything about how DNS works, delegates, and breaks follows that tree shape. Each level of the tree is controlled by a different party, and each party only has to know about the level directly beneath it. That's the trick that lets one naming system span the planet with no central administrator of the whole thing.

Before DNS existed, there was literally a file. In the early days of the ARPANET, every computer kept a text file called the hosts file, a flat list mapping names to addresses, and a central organization mailed out updates. That obviously couldn't scale: the file grew, updates lagged, and name collisions became fights. DNS, specified in 1983 and refined in RFCs 1034 and 1035, replaced the single file with the distributed tree. But here's a fact with real modern consequences: the hosts file never went away. Every operating system you use today still has one, on Mac and Linux, a file buried under System32 on Windows, and it still wins over DNS. A forgotten hosts file entry from some testing session years ago is a classic cause of "the site is broken, but only on my machine."

The phone book metaphor earns its keep in one more way: like a printed phone book, DNS data is copied everywhere and every copy is allowed to be slightly stale. There is no single live database you query. There are authoritative sources, and then thousands of caches holding photocopies with expiry dates. Almost every confusing DNS behavior you will ever meet, "I changed the record but it still shows the old one", is the photocopy problem, and Part 4 is entirely about it.

Worked example. Read the name right to left. The invisible trailing dot is the root. uk is the top level domain, run by the UK registry. co is a second level zone under uk, historically used to group commercial entities. is the domain some company registered. payments is a subdomain that company carved out internally, and api is a host inside it. Five levels, five potentially different administrative decisions, one tree. To resolve it, some chain of servers will be consulted top down along exactly that right to left reading.

Self quiz:
Why do we use names at all instead of just sharing IP addresses, what does the layer of indirection buy?
In blog.shop.example.org, identify the root, the TLD, the registered domain, and the subdomain parts, and state which direction you read the hierarchy.
What was the predecessor of DNS, and why does it still matter on your laptop today?

Part 2, The Resolution Walk.

Handle: Your machine asks one question and one helper does all the walking, the recursive resolver climbs down the tree by asking "who would know?" at each step.

Here's the question Part 1 leaves hanging: when you look up a name, who actually walks that tree? The surprising answer is not your machine. Your machine contains a deliberately dumb piece of code called the stub resolver, baked into the operating system. Its whole job is to send one question to one configured helper and wait for the final answer. The helper is the recursive resolver, run by your ISP, or a public operator like Cloudflare's 1.1.1.1 or Google's 8.8.8.8, or your company's IT, or inside Kubernetes a thing called CoreDNS. The recursive resolver does all the work.

Picture calling directory assistance in a world with no single phone book. You call your operator and ask for the bakery on Main Street in Springfield. The operator doesn't know, but knows who to call: the national office says Springfield matters go to the state office; the state office says Main Street businesses go to the Springfield city clerk; the clerk finally gives the number. You made one call; the operator made three. That's the architecture exactly. The stub sends one recursive query, which means "get me the final answer, do whatever walking is required", signaled by a header bit called RD, Recursion Desired. The resolver then issues a chain of iterative queries, which mean "give me the best you've got: either the answer or a pointer to someone closer." The distinction is the classic stumble, so remember it as: recursion is a favor the resolver does for the stub; iteration is the legwork the resolver does for itself.

The walk touches three tiers. First the root servers, thirteen named identities, a root through m root, operated by twelve independent organizations. Thirteen names does not mean thirteen machines: each identity is served by hundreds of physical instances worldwide using anycast, where one IP address is announced from many locations and the network delivers your packet to a nearby one. The root knows exactly one thing: for each TLD, which nameservers handle it. Ask the root about www.example.com and it answers with a referral: "here are the dot com servers, go ask them." Second, the TLD servers, dot com is run by Verisign; each registry runs its own. Asked the same question, a TLD server refers again: "here are the nameservers for example.com." Third, the authoritative servers, the actual source of truth for the domain, typically hosted by Route 53, Cloudflare, or the registrar's default servers. Only the authoritative server answers the real question, and it marks its answer with the AA flag, Authoritative Answer: "this isn't hearsay, I own this data." One subtlety: at each hop, the resolver asks the full question, and each server volunteers the best it has, a referral if it only knows the next hop, an answer if it's authoritative.

Transport matters too. DNS runs on port 53, UDP by default, one small packet out, one back, no handshake tax. But UDP responses were historically capped at 512 bytes, and modern answers, especially DNSSEC signed ones, are bigger. Two escape hatches exist: EDNS(0), where the client advertises a larger acceptable size, and TCP fallback, if an answer still won't fit, the server sets the TC (truncated) flag and the client must retry over TCP port 53. The operational gotcha to tattoo on your brain: a firewall that allows UDP/53 but blocks TCP/53 creates maddening intermittent failures where small answers work and big ones silently hang.

Finally, the blast radius rule, which is the seed of all DNS debugging: the walk crosses several administrative boundaries, and who else is broken tells you which tier failed. Only your machine broken? Stub config or hosts file. Everyone on your network broken, but switching to 1.1.1.1 fixes it? The recursive resolver. Your domain broken for everyone on Earth? The authoritative tier. The root servers are effectively never the problem, they're massively redundant by design.

Worked example. Cold lookup of www.example.com. Your browser calls the OS; the stub resolver checks the hosts file and local cache, misses, and sends one recursive query to 1.1.1.1. Cloudflare's resolver misses its cache, asks a root server, gets the dot com referral; asks a dot com server, gets the example.com nameserver referral; asks example.com's authoritative server, gets the answer, 93.184.216.34, with the AA flag. It caches all three responses, hands the address to your stub, and your browser opens a connection. One question left your laptop; three left the resolver. Next time someone asks that resolver for mail.example.com, it skips root and TLD entirely, the referrals are still cached.

Self quiz:
Your laptop looks up a name. List every party the laptop itself sends a packet to, versus every party the recursive resolver contacts on a full cache miss.
State the difference between a recursive query and an iterative query, and who issues each.
Lookups mostly work but DNSSEC signed responses hang. Which transport mechanism is failing and what firewall rule do you check?

Part 3, The Record Alphabet.

Handle: A record is a typed row in the phone book, same name, different columns for "address," "mail goes here," "ask that server instead," and "free text notes."

DNS doesn't store one fact per name; it stores typed facts called resource records. Each record has a name, a type, a time to live, and data. All records sharing the same name and type form an RRset, a record set, and DNS always ships the whole set together: if www.example.com has three A records, a query returns all three, and clients typically pick among them, which is DNS's cheapest form of load spreading.

Here is the alphabet you actually need. A maps a name to an IPv4 address; AAAA (quad A) maps to an IPv6 address, same idea, four times wider. CNAME, canonical name, is the alias record: it says "this name is just another name for that name, go resolve that one instead." TXT holds free form text, which the modern world has made load bearing: domain ownership verification, email anti spoofing policies like SPF and DKIM, all live in TXT records. MX, mail exchanger, says "email for this domain goes to these servers," each with a preference number, lower wins. NS, nameserver, names the authoritative servers for a zone; these are the records that wire the delegation tree itself. SOA, start of authority, sits exactly once at the top of every zone and holds administrative metadata, a serial number that acts as the zone's version counter, timing values for replication, and a field that governs negative caching, which Part 4 explains. SRV is the generalized service locator: for a named service and protocol, it gives target host and port, plus priority and weight, the record Kubernetes and many chat and telephony systems lean on. CAA, certification authority authorization, says "only these certificate authorities may issue TLS certificates for this domain", a small record with real security teeth. And in passing, PTR does reverse DNS: address back to name, used by mail servers and logging.

CNAME deserves its own paragraph because it carries the two rules everyone eventually trips on. Rule one: a CNAME must stand alone, if a name has a CNAME, it may have no other record types beside it, because the alias says "everything about this name lives elsewhere," and any other record would contradict that. Rule two, a direct consequence: you cannot put a CNAME at the apex of a zone, at example.com itself, because the apex must hold SOA and NS records, and the CNAME can't coexist with them. This is exactly why you can't naively CNAME your bare domain to a cloud load balancer's hostname, and why DNS providers invented proprietary workarounds with names like ALIAS or ANAME or CNAME flattening: they resolve the target themselves and serve the resulting A records at the apex, faking the alias behavior without breaking the rule.

Zone data lives, conceptually, in a zone file: a text format defined in RFC 1035, name, TTL, class, type, data, one record per line, with the SOA at the top. Even when you manage records through a cloud provider's web console, that console is editing something equivalent to this file, and the format is what dig output echoes back at you.

Worked example. A small company's zone for acme.dev might read like this. The apex holds the SOA, two NS records pointing at the DNS host's servers, an A record for the bare domain pointing at 203.0.113.10, an MX record directing mail to Google's mail servers, a TXT record carrying the SPF policy saying only Google may send mail as acme.dev, and a CAA record permitting only Let's Encrypt to issue certificates. Then www.acme.dev is a CNAME to acme.dev, legal, because www is not the apex. And api.acme.dev is a CNAME to a load balancer hostname at a cloud provider. When the provider moves the load balancer's IPs, nobody at Acme changes anything, the alias chases the truth automatically. That's the alias record earning its rent.

Self quiz:
What is an RRset, and why does having three A records under one name give you crude load balancing for free?
State the two CNAME rules and explain why they forbid a CNAME at the zone apex.
Which record types would you touch to: move a website, change who handles email, prove domain ownership to a SaaS vendor, and restrict certificate issuance?

Part 4, Cache Rules Everything.

Handle: Every DNS answer comes with an expiry date, and a dozen strangers between you and the truth are all allowed to serve leftovers until it passes.

Every resource record carries a TTL, time to live, in seconds, an expiry date stamped on the answer. Anyone who receives the answer may cache it and re serve it until the TTL runs out, without ever asking again. This is the deal that makes DNS scale: the root servers survive serving the whole planet because almost no query ever reaches them; caches absorb nearly everything. The price is that DNS is an eventually consistent system, and "eventually" is governed by the TTL you set, and by every cache in the chain honoring it, which not all do.

Count the caching layers between an application and the truth, because there are more than people think. The browser has its own DNS cache. The operating system's stub layer caches. On many Linux systems a local daemon like systemd resolved caches on the loopback address. Your home router usually caches, because it hands itself out as the DNS server and forwards upstream. The ISP or public recursive resolver caches, that's the big one, shared by thousands of users. And then the layer that burns people most: application runtimes. The classic offender is the JVM, which in older default configurations resolved a name once at startup and cached it forever, the record could change, the TTL could expire a thousand times over, and that Java process would keep connecting to the old address until restarted. Connection pools create the same effect by accident: a pooled connection to an old IP never re resolves because it never reconnects. When someone says "we changed DNS and half the fleet is still hitting the old endpoint," the answer is almost always a runtime or pool that never re asked.

Now the twist people don't expect: DNS also caches absence. When a resolver asks for a name that doesn't exist, the authoritative server answers NXDOMAIN, no such domain, and RFC 2308 says the resolver should cache that negative answer too, for a duration controlled by the zone's SOA record (specifically, capped by the SOA's minimum field, which is why that field is often called the negative caching TTL). This is negative caching, and its bite is famous: you create a brand new record, but you tested it before creating it, and now the "does not exist" answer sits in caches for the negative TTL. The record exists, the authoritative server confirms it, and your resolver keeps saying no. Nothing is broken; a photocopy of the absence hasn't expired yet.

TTL strategy is therefore a real engineering lever, not a default to ignore. Long TTLs, hours to a day, give you cheap, fast, resilient resolution: caches answer most queries, and even an authoritative outage goes partly unnoticed while caches hold. Short TTLs, 60 seconds, say, give you agility: you can move traffic quickly. The professional pattern for any planned migration is: lower the TTL in advance, at least one full old TTL period before the change, so that by cutover time every compliant cache is on the short leash; make the change; verify; then raise the TTL back once the dust settles. Do the lowering after the change instead, and you get the worst of both worlds, the old long TTL governs how long the stale answer lives, because the lowered value only propagates as the old one expires. And a sober caveat: TTLs are honored on good behavior. Some resolvers enforce floors, some clamp very long values, some runtimes ignore them entirely. Treat the TTL as a strong suggestion the ecosystem mostly respects, not a physical law.

Worked example. You're moving app.example.com from an old server to a new one on Friday. The record's TTL is 3600, one hour. On Thursday morning, you lower the TTL to 60. That change itself takes up to an hour to be everywhere, because caches holding the old record hold its old one hour TTL too. By Thursday afternoon, every cache re asks at most every minute. Friday, you flip the A record to the new address; within about a minute, compliant caches worldwide converge. You watch traffic drain from the old server, except one internal Java service that keeps calling the old IP. That's not DNS; that's the JVM's forever cache, and the fix is bouncing the process. The following week, you raise the TTL back to 3600. Total exposure to staleness: about a minute, instead of an hour, because you paid the TTL discipline in advance.

Self quiz:
Name at least five distinct caching layers between a browser and an authoritative server.
What is negative caching, which record's field governs its duration, and what's the classic self inflicted way to get bitten by it?
Walk the correct TTL sequence for a planned migration, and explain why lowering the TTL only after the change doesn't help.

Part 5, Zones and Handoffs.

Handle: The DNS tree is a chain of handoffs, each parent only knows who to point at next, and a handoff to a server that doesn't answer is how names half break.

Time to sharpen a distinction Part 1 blurred: a domain is a location in the name tree, but a zone is a unit of administrative control, a contiguous chunk of the tree that one party manages as one file, on one set of servers. The dot com zone is managed by Verisign; the example.com zone by whoever registered it. The boundary between zones is delegation: the parent zone contains NS records for the child, saying "for everything under this name, ask those servers instead." That's the entire handoff. The parent doesn't hold the child's data, can't answer for it, and doesn't validate it, it just points. The tree of Part 1 is really a chain of these handoffs, and the resolution walk of Part 2 is just following them downhill.

Delegation has one chicken and egg problem worth knowing by name. Suppose example.com's nameservers are called ns1.example.com, names inside the zone being delegated. To ask ns1 anything, you need its address; to get its address, you'd have to ask ns1. The fix is glue records: the parent zone includes the nameservers' IP addresses right alongside the NS records in its referral, breaking the loop. Glue only exists when the nameserver names fall inside the delegated zone; stale glue after a server move is a subtle, classic breakage.

The SOA record from Part 3 now gets its full decoding, because it's really the zone's replication contract. The serial is the zone's version number, secondaries compare it to decide whether to fetch updates, and a serial you forget to bump means your change silently never replicates in classic setups. Refresh is how often a secondary checks the primary for a new serial; retry is how soon it re checks after a failed attempt; expire is the dead man's switch, if a secondary can't reach the primary for this long, often weeks, it stops answering entirely rather than serve ancient data; and minimum, as Part 4 covered, now governs negative caching. Behind this sits the primary, secondary model: one server holds the editable copy, secondaries replicate via zone transfer, AXFR, a full copy over TCP, or its incremental cousin. Managed DNS providers hide this machinery, but it's still there, and its vocabulary still surfaces in every serious DNS conversation.

Three commercial parties get confused constantly, so pin them: the registry operates a TLD and its zone, Verisign for dot com. The registrar is the retailer you rent the name from, Namecheap, GoDaddy, Cloudflare Registrar, with the authority to tell the registry what your NS records (and later, DNSSEC DS records) should be. The DNS host runs your authoritative servers, Route 53, Cloudflare DNS, or the registrar's freebie servers. These can be three different companies, and the single most common "I changed it but nothing happened" confusion is editing records at the registrar's DNS console while the NS records actually point at a different DNS host, you're editing a phone book nobody reads.

The signature failure of this layer is lame delegation: the parent's NS records point at a server that doesn't actually answer authoritatively for the zone, it's been decommissioned, or never configured, or the zone was removed from it. The cruelty is in the symptom: because resolvers pick among the delegated nameservers and retry, a lame delegation often half works, intermittent timeouts, some users fine, others hanging, which is far harder to spot than a clean failure.

Worked example. You register newco.io at a registrar and host DNS at Route 53. Route 53 assigns four nameservers; you enter those four names at the registrar, which pushes them to the dot io registry, which publishes NS records for newco.io in the dot io zone. That's the handoff. A year later you migrate to Cloudflare DNS: you recreate all records at Cloudflare first, verify them by querying Cloudflare's servers directly, then update the NS records at the registrar. For a while, both providers get queries as the old NS referral ages out of caches, which is exactly why you keep the Route 53 zone alive and identical during the transition instead of deleting it the same afternoon. Delete it early and you've manufactured a lame delegation: half the internet's resolvers still hold the old referral and now hit a server that answers "I don't know that zone."

Self quiz:
What's the difference between a domain and a zone, and what pair of things actually implements a delegation?
Why do glue records exist, and in exactly which situation are they required?
Name the registry, registrar, and DNS host roles, and describe the classic mistake that comes from conflating the last two.

Part 6, dig Detective.

Handle: dig lets you impersonate every party in the resolution walk, ask the authoritative server directly and you bypass every liar in the middle.

Everything so far becomes practical the day something breaks, and the instrument is dig, the standard DNS query tool. Its power is that it can play any role from Part 2: ask your default resolver like a normal stub would, ask any specific server with the at sign syntax, or bypass recursion entirely. Since the recursive tiers are all caches, all potentially serving leftovers, the ability to walk past them and interrogate the authoritative source directly is the whole game. The essential flags: for just the answer, to choose who you ask, to replay the full iterative walk from the root in front of your eyes, root referral, TLD referral, authoritative answer, each hop printed, to ask a server only what it directly knows, and to see signatures.

Reading dig output is reading the protocol. A response has up to four sections. QUESTION echoes what you asked. ANSWER holds the records that answer it. AUTHORITY holds NS records, in a referral, that's the pointer onward; in a negative answer, it's the SOA that governs how long the "no" gets cached. ADDITIONAL carries helper records like glue addresses. Above them, the header line: the status code and the flags. The flags you care about: aa means this is an authoritative answer, from the horse's mouth; rd means recursion was requested; ra means the server was willing to recurse. Ask an authoritative server and see no aa flag on the answer? You're not talking to a server that owns the zone, that's lame delegation showing itself.

The three status codes carry distinct meanings, and keeping them separate is half of DNS debugging. NOERROR means the query succeeded, but watch out: NOERROR with an empty answer section means "the name exists, but has no records of the type you asked for," a legitimate and often confusing answer. NXDOMAIN means "this name does not exist at all", a definitive no from the authoritative side, and remember from Part 4 that this no gets cached. SERVFAIL means "the resolver couldn't get a usable answer", the vaguest and most interesting one: it can mean the authoritative servers are unreachable, the delegation is broken, or, a cause that grows more common every year, DNSSEC validation failed, which Part 7 explains. SERVFAIL is never a fact about the name; it's a fact about the resolver's failed attempt.

Now the debugging ladder, which is Part 2's blast radius logic turned into commands. Step one: query your normal resolver, note answer and status. Step two: query one or two public resolvers, 1.1.1.1, 8.8.8.8, and compare. Same wrong answer everywhere suggests the data itself is wrong at the source; different answers by resolver suggests stale cache somewhere, or split horizon, Part 8's topic. Step three: find the zone's NS records and query an authoritative server directly with. What it says, with the aa flag, is the current truth, full stop. If the authoritative answer is right but resolvers serve something older, you have a TTL story: wait it out or flush what you can. If the authoritative answer is wrong, fix the zone. If the authoritative server doesn't answer or answers non authoritatively, you have a delegation or hosting problem, run and watch which hop deviates. Every DNS mystery you will ever face reduces to those three buckets: wrong record at the source, stale cache in the middle, or broken delegation above, and the ladder tells you which within five commands.

Worked example. A user reports your site is down; it's fine for you. You run, NOERROR, correct address. You ask their network's resolver, suppose you can reach it, and get NXDOMAIN. Interesting: not a timeout, a cached no. You query the authoritative server directly: correct answer, aa flag set. Diagnosis: the record is fine at the source; that one resolver cached an NXDOMAIN, perhaps the user tried the name before the record was created, and negative caching from Part 4 is doing exactly its job. Resolution: wait out the negative TTL, or flush that resolver's cache if you control it. Total time: three commands, no guessing.

Self quiz:
What does each of NOERROR with empty answer, NXDOMAIN, and SERVFAIL actually assert, and which one is a statement about the resolver rather than the name?
Why is querying the authoritative server with the at sign the decisive move, and which flag in the reply confirms you're getting the real thing?
Different public resolvers give different answers for the same name. Name the two main hypotheses and the next command you'd run.

Part 7, Signed and Sealed.

Handle: DNSSEC is a wax seal, not an envelope, anyone can still read the letter, but a validating resolver can tell if it was forged, and a cracked seal means the letter gets thrown away entirely.

Classic DNS has an embarrassing weakness: answers are unauthenticated. A response is just a UDP packet that arrives claiming to be the response; the only things binding it to your query are a guessable sixteen bit ID, the source port, and the question matching. An attacker who lands a forged packet before the real answer wins, and the prize is huge, because the resolver caches the lie and serves it to everyone behind it until the forged TTL expires. That's cache poisoning. In 2008 the Kaminsky attack showed it could be industrialized against real resolvers; randomized source ports raised the guessing cost as a stopgap, and DNSSEC is the actual fix.

Hold the handle firmly, because it carries all three truths. DNSSEC provides authenticity and integrity, the seal proves who sent the letter and that nobody altered it. It provides zero confidentiality, signed answers are still plaintext; anyone on the path can read them. And validation is all or nothing, a validating resolver that gets a broken or expired signature does not shrug and serve the data anyway; it returns SERVFAIL, and the domain effectively ceases to exist for everyone behind that resolver, even though the underlying records were fine.

Mechanically, DNSSEC adds four record types. DNSKEY: "here is my zone's public key." RRSIG: "here is a signature over this RRset, made with my private key", one per signed record set, with an inception and, crucially, an expiration time baked in. DS, delegation signer: "here is a fingerprint of my child's key", published in the parent zone, right next to the NS delegation. And NSEC or NSEC3: signed proof that a name does not exist, so even NXDOMAIN can't be forged. Two design details matter. Signatures cover RRsets and are computed ahead of time, offline, which means they travel with the records through every cache, and any validator downstream can re check them; the seal survives any number of hands. And signatures expire by design, to prevent replay of ancient answers, which creates DNSSEC's signature failure mode, coming up.

How does a resolver know which key to trust? The same way resolution knows which server to ask: start at the root, follow parent vouches for child. Every validating resolver ships with one pre installed axiom, the root trust anchor, the fingerprint of the root zone's key, managed by IANA with literal in person key ceremonies. The root signs its zone, including the DS records for each signed TLD; a TLD's DNSKEY is checked against that DS; the TLD signs the DS for your domain; your DNSKEY is checked against that; and your RRSIG over the actual answer is checked against your DNSKEY. Notice the rhyme with Part 5: NS in the parent says who to ask; DS in the parent says whose key to believe. Delegation of authority and delegation of trust travel down the same tree. If a zone is simply unsigned, no DS in its parent, the chain stops gracefully and everything below is treated as ordinary insecure DNS; unsigned is not an error, which is what lets DNSSEC deploy incrementally. Real zones typically split duties across two keys: the KSK, key signing key, signs only the DNSKEY set and is what the parent's DS fingerprints, rotated rarely, since changing it means a registrar dance; and the ZSK, zone signing key, signs everything else and rotates freely because the KSK vouches for it internally. The KSK is the signature on file at the bank; the ZSK is the pen you sign checks with.

Now the failure mode that fills postmortems. Signing must keep running, signatures expire on a schedule, commonly weeks out. If the re signing pipeline silently breaks, nothing happens for weeks; then, at expiry, the zone doesn't degrade, it vanishes, with SERVFAIL, for the entire validating internet at once, while users behind non validating resolvers see nothing wrong. That split, down on some networks, fine on others, is the fingerprint of a DNSSEC failure. The diagnostic reflex: query the failing resolver plainly, then again with the checking disabled flag, which means "ignore the seal, show me the letter." If plain SERVFAILs and returns data, it's DNSSEC, full stop; then read the RRSIG dates with, then compare the parent's DS against the child's DNSKEY. The second classic cause after expiry: migrating DNS providers while a stale DS sits in the parent, the new provider signs with new keys, the old DS vouches for the old ones, every validator calls the zone bogus. And order of operations is everything: sign before publishing the DS; to unsign, remove the DS first and wait out TTLs before you stop signing, the wrong order is indistinguishable from an attack, and gets the attack treatment.

One honest boundary note: DoH and DoT, DNS over HTTPS and TLS, are the envelope: they encrypt the hop from your stub to the recursive resolver, giving privacy on that leg but saying nothing about whether the data is genuine. Seal and envelope are complements, not competitors. And "we have HTTPS anyway" is only half a defense: certificate issuance itself validates domain control via DNS, so an attacker who can forge DNS to a certificate authority can potentially mint a real certificate, signed DNS is what hardens that path.

Worked example. Monday, reports trickle in: your domain is down for Comcast users, fine on Google Fiber. You dig via a validating resolver: SERVFAIL. Same query with: full correct answer. That pair is the verdict, the data exists; validation is rejecting it. You add and read the RRSIG timestamps: expired Saturday. Root cause: the zone's automated re signing job died three weeks ago during a maintenance; monitoring watched "does the authoritative server answer", green the whole time, but never watched signature expiry. Fix: re sign, push, and wait out caches that hold the bogus state. Lesson recorded in the postmortem: alert on RRSIG expiry exactly the way you alert on TLS certificate expiry, same class of self inflicted, slow fuse outage.

Self quiz:
What attack does DNSSEC exist to stop, and why does UDP transport make that attack feasible in classic DNS?
Walk the chain of trust from the root trust anchor down to a validated A record, naming the record type at each link.
A domain SERVFAILs on some resolvers and resolves on others. Give the two command test that confirms DNSSEC, and the two most likely root causes.

Part 8, Two Faces of Truth.

Handle: Split horizon means the phone book answers differently depending on who's asking, powerful, and the reason "works on my machine" is sometimes literally true.

Everything so far assumed one truth per name. Split horizon DNS, also called split brain, deliberately breaks that assumption: the same name resolves to different answers depending on where the query comes from. Ask for git.corp.example.com from inside the office network and you get a private address like 10.1.2.3; ask from the public internet and you get nothing, or a public facing address, or a different machine entirely. Mechanically it's implemented with resolver views, a DNS server that classifies each query by source network and answers from a different zone copy per class, or more simply with conditional forwarding: the resolver your machine uses forwards queries for certain internal domains to an internal DNS server and everything else to the public internet. Corporate networks and VPNs do this constantly; every major cloud does it too, as private hosted zones attached to your virtual network, which answer only for queries originating inside it.

Why do organizations do this? Three honest reasons. First, hiding internals: internal hostnames, service topology, and private addressing are reconnaissance material, and simply not publishing them externally is cheap defense. Second, private addressing itself: an internal service on a 10 dot address is unreachable from the internet anyway, so advertising that address publicly is useless at best and confusing at worst. Third, path optimization, the hairpin problem: if internal clients resolve an internal service to its public address, their traffic may loop out through the firewall and back in, adding latency and load; the internal view hands them the direct internal address instead.

But split horizon is a permanent tax on debuggability, because it institutionalizes the situation Part 6 taught you to treat as a red flag: two resolvers giving different answers, both correct by design. The failure modes are recurring and specific. A VPN client whose DNS settings don't switch when the tunnel comes up keeps using the public view and can't find internal services, "the VPN is connected but nothing works" is very often a DNS view problem, not a connectivity problem. Two engineers debug the same hostname from different network positions, get different answers, and burn an hour discovering they're both right. Internal names leak, into public TLS certificates, into code, into logs shipped to vendors, quietly publishing the map you meant to hide. And the choice of internal namespace has its own trap: teams that invent a fake TLD like dot internal or dot corp risk collision if ICANN ever delegates that string publicly, and they can never get valid public certificates for it; the sturdier pattern is a real subdomain of a domain you actually own, internal dot example dot com, split horizoned so it only answers internally.

The debugging doctrine extends cleanly from Part 6: when answers differ, your first question is no longer just "which cache is stale" but "which view am I in?" Establish your vantage point, on VPN or off, which resolver is configured, corporate network or home, before comparing answers. A query that returns a 10 dot or 192.168 address from one position and NXDOMAIN from another isn't inconsistency; it's the design working. The trap is forgetting the design exists.

Worked example. A developer reports: "the API works from my terminal but fails in the Docker container on the same laptop." The host machine is on the corporate VPN; its resolver is the internal one, serving the internal view, where api.corp.example.com resolves to 10.4.7.20. The Docker container, though, was configured with 8.8.8.8 as its DNS server, a public resolver that has never heard of the internal zone, so inside the container the same name is NXDOMAIN. Same laptop, same name, two network identities, two truths. The fix is making the container use the host's resolver; the lesson is that "works on my machine" was literally, precisely true, the machine's DNS vantage point was the variable.

Self quiz:
Give the three main reasons organizations run split horizon DNS.
Why is inventing a fake internal TLD like dot corp riskier than using a split horizoned subdomain of a domain you own?
A user on VPN can't resolve internal names but external browsing works. What single question do you ask first, and what's the likely mechanism?

Part 9, Cluster Nameplates.

Handle: Kubernetes turned DNS into its service registry, every pod carries a search domain guess list, so short names work like magic and external names pay a tax.

Modern infrastructure made DNS load bearing in a new way: service discovery. In a cluster, services are born and die constantly, pods get fresh IPs on every reschedule, and hardcoding addresses is hopeless, so the platform gives every service a name and keeps DNS answers synchronized with reality. Kubernetes is the canonical example, and its DNS layer is a miniature of everything in this guide, plus two or three new sharp edges.

The naming scheme first. Every Kubernetes Service gets a DNS name of the form service.namespace.svc.cluster.local, service name, then namespace, then the fixed suffix. The answers come from CoreDNS, a small DNS server running inside the cluster that doesn't load zone files at all: it watches the Kubernetes API and synthesizes answers from live cluster state. It is, in Part 2's vocabulary, the authoritative server for cluster.local and the recursive forwarder for everything else, both roles in one box. What an answer contains depends on the service type. A normal ClusterIP service resolves to a single stable virtual IP; traffic to that VIP gets load balanced to pods by the networking layer, so DNS stays simple and stable. A headless service, one deliberately created without a VIP, resolves instead to all the individual pod IPs at once, which is what databases and stateful systems use when clients need to know every member, not just a front door. And SRV records from Part 3 reappear here doing real work: for named ports on headless services, SRV gives you host and port per member.

Now the famous sharp edge: ndots and the search domain tax. To make short names ergonomic, so a pod can say just db instead of the full four label name, Kubernetes writes each pod's resolver config with a search list (the pod's own namespace, then svc.cluster.local, then cluster.local, plus node level domains) and the option ndots:5, which means: if a name contains fewer than five dots, assume it's a short internal name and try the search domains first. The magic: db becomes db.myns.svc.cluster.local on the first try and just works. The tax: an external name like api.stripe.com has only two dots, fewer than five, so the resolver first tries api.stripe.com.myns.svc.cluster.local, then the other search domain combinations, collecting an NXDOMAIN for each, before finally trying the name as is. One external lookup becomes roughly five queries, four of them guaranteed failures, multiplied across every connection in a busy cluster, a real and measurable load and latency problem. The escapes: write external names with a trailing dot to mark them fully qualified and skip the search list, or tune ndots down for workloads that mostly talk to the outside.

Two operational notes complete the picture. Cluster DNS runs over UDP through the node's connection tracking machinery, and under load, conntrack races and UDP drops produce the classic symptom of intermittent multi second DNS delays inside otherwise healthy clusters; the standard mitigation is NodeLocal DNSCache, a small caching resolver on every node that pods hit first, cutting both the flakiness and the load on CoreDNS. Know it at handle level: node local cache, fewer conntrack hops, calmer tail latency. And none of this is Kubernetes specific in spirit, HashiCorp's Consul serves discovery answers over a DNS interface the same way, and every cloud's private zones attached to your network are the same pattern: dynamic infrastructure state, published through the phone book, resolvable only from the right vantage point, which you'll recognize as Part 8's split horizon wearing work clothes.

Worked example. A pod in namespace payments calls. The stub sees ledger, zero dots, below ndots, search list engaged. First attempt: ledger.payments.svc.cluster.local, CoreDNS checks cluster state, finds the Service, answers with its ClusterIP. Done in one try; the short name felt native. Same pod then calls api.stripe.com: two dots, still below five, so the resolver dutifully tries it under each search domain, four NXDOMAINs from CoreDNS, before resolving the real name via the upstream resolver on attempt five. Multiply that by thousands of requests a minute and you understand why the platform team either deployed NodeLocal DNSCache, lowered ndots for that workload, or taught services to say api.stripe.com. with the trailing dot.

Self quiz:
What's the difference between what DNS returns for a ClusterIP service versus a headless service, and when do you want each?
Explain the ndots:5 mechanism: why do short names resolve on the first try while external names generate a burst of failed queries?
What symptom does conntrack/UDP flakiness produce in cluster DNS, and what is the standard mitigation called?

Part 10, Outage Epicenter.

Handle: "It's always DNS" isn't a joke about DNS being bad, it's the recognition that DNS sits in front of everything, so it's where every other failure first becomes visible, and where one bad push touches the whole world at once.

Why does DNS star in so many postmortems? Not because it's fragile, the protocol is forty years old and absurdly robust, but because of where it sits. Three structural facts compound. It's in front of everything: essentially every connection starts with a lookup, so any DNS problem manifests as an everything problem, and plenty of non DNS problems get reported as DNS because the lookup is the first step that visibly fails. It's global with one control plane: an authoritative record is served to the whole planet, so one bad record push has instant worldwide blast radius, very few systems let a single config change touch every user on Earth within a TTL. And it's cached and eventually consistent: mistakes propagate on the TTL schedule and un propagate on the same schedule, so recovery is never instant, you can fix the record in seconds and still be down for an hour of cache drain out, and during that hour your dashboards disagree with your users.

The recurring outage shapes, qualitatively, you'll recognize each from earlier parts. The bad record push: an automation bug or fat fingered change publishes a wrong record; it's cached everywhere within minutes; even after the revert, the mistake lives on in caches for the full TTL. The DNSSEC time bomb, Part 7's slow fuse: re signing silently stops, weeks pass, signatures expire, and the domain vanishes, but only for validating networks, producing the maddening down here fine there split. The self lockout, the most architecturally interesting: the tools you need to fix DNS depend on DNS. A major outage in recent memory had exactly this shape, a routing or DNS layer failure took the company's names offline, and the internal systems engineers needed to push the fix resolved through those same dead names; even badge readers and admin panels were behind the broken layer. Recovery required physical access. The general law: your recovery path must not depend on the thing being recovered. And the resolver overload cascade: when authoritative servers slow down, resolvers time out, retry, and multiply traffic exactly when the system is weakest, while expiring caches convert a partial degradation into a full one, the standard remedy is serve stale behavior, resolvers answering with expired data when the source is unreachable, on the theory that a stale answer usually beats no answer.

Resilience design follows from the shapes. Provider redundancy: your authoritative DNS should not be one provider with one control plane; big properties run two independent DNS providers with synchronized zones, or at minimum a provider running battle tested anycast. Health checked failover records that flip to a standby address automatically, powerful, but test the failback path too. Staged rollout for DNS changes exactly like code: change a low traffic name first, verify from multiple vantage points, then proceed, never push a novel record change to your apex domain as the first experiment. Deliberate TTL strategy from Part 4, chosen per record: short TTLs on records you fail over, longer on stable infrastructure, and the pre lowered TTL ritual for planned changes. Monitoring from outside your own zone: probes that resolve your names from multiple external networks, including validating resolvers, because your own network's view of your own DNS is exactly the vantage point that lies to you; and alert on DNSSEC signature expiry like certificate expiry. And out of band access: a break glass path to your DNS provider, bookmarked IPs, an admin path that doesn't traverse your domains, credentials that don't require your own SSO if your SSO lives on your own DNS.

Finally, the three a.m. doctrine, the whole guide compressed to a page in your head. First, scope by blast radius, Part 2's rule: one machine is local config; one network is that resolver; everywhere is authoritative or delegation. Second, establish the truth with Part 6's ladder: dig the authoritative servers directly; what they say with the aa flag is reality, and everything between is caching. Third, check the DNSSEC split with plain versus checking disabled if SERVFAILs are in play. Fourth, ask what changed, DNS rarely breaks spontaneously; a migration, a certificate rotation, an expired signature, an automation push is nearby. Fifth, remember the recovery clock: after the fix, caches drain on the TTL schedule, so communicate an ETA, don't refresh the dashboard in despair. And through it all, remember which side of the phone book you're on: are you serving the wrong truth, or is someone still reading an old photocopy?

Worked example. A retailer's checkout dies at peak. Symptoms: the main site loads for some users, times out for others; internal dashboards fine. Blast radius says: not one machine, not one network, a partial everywhere pattern. Dig against the authoritative servers: two of the four nameservers time out; the two that answer are correct. Cause: the DNS provider is absorbing a denial of service attack; resolvers that happen to pick the dead servers hang and retry. The team's mitigations map straight to the design list: they had a second DNS provider configured but unactivated, activating it mid incident required registrar changes propagating on the parent zone's TTL, hours of exposure that pre activation would have avoided. Postmortem actions: run both providers hot with synchronized zones, external multi vantage resolution monitoring to catch the partial failure before customers did, and a documented out of band path to the registrar. The outage wasn't caused by DNS being bad; it was caused by treating the phone book as a given rather than a tier you architect.

Self quiz:
Give the three structural reasons DNS shows up in so many postmortems, independent of any specific bug.
Describe the self lockout outage shape and the design law that prevents it.
You've fixed a bad record. Why aren't you done, what governs how long until you're done, and what should you tell the incident channel?

Closing, The Ten Handles in One Breath.

DNS is the phone book: names are stable intent, addresses are current implementation, and copies of the book are everywhere, each slightly stale. Your machine asks one helper, and the helper walks the tree, root to TLD to authoritative, by referrals. The book's rows are typed records: addresses, aliases, mail routes, nameservers, free text, each with rules. Every answer carries an expiry date, absence gets cached too, and TTL discipline is the difference between a one minute migration and an hour of ghosts. The tree is a chain of handoffs, NS records in the parent, glue to break the loop, and a handoff to a dead server half breaks a name. dig impersonates every party in the walk, and asking the authoritative server directly bypasses every liar in the middle. DNSSEC is a wax seal, not an envelope: authenticity without confidentiality, and a cracked seal throws the letter away entirely. Split horizon means the book answers by who's asking, by design. Kubernetes made DNS its service registry, with short name magic paid for by an external lookup tax. And it's always DNS because DNS is in front of everything: one bad push touches the world, recovery drains on the TTL clock, and your fix path must never depend on the thing you're fixing.

If you can speak each of those sentences and then unpack it for two minutes without notes, you own the ladder.


Part 5. What Dns Is.

What DNS Is.
DNS maps human friendly names to machine addresses through a global, hierarchical, massively copied phone book, and understanding the shape of that book explains almost everything DNS does well and badly.

Tier: 1/10 The Phone Book Lesson handle:

Intuition.

You know your best friend's name. You almost certainly don't know their phone number by heart anymore, your phone remembers it for you. You tap the name, the phone looks up the number, the call connects. If your friend switches carriers and gets a new number, they update it once, your contacts sync, and you keep tapping the same name without ever noticing anything changed.

That's DNS. The Domain Name System is the internet's contact list: you type wikipedia.org, and something behind the scenes translates that name into an IP address like, the actual "phone number" your computer dials to open a connection. Names are for humans; addresses are for machines; DNS is the translation layer that lets each side use the format it's good at.

The phone book metaphor from this guide's handle earns its keep on one more detail: like a real phone book, DNS is copied everywhere and slightly out of date. There is no single computer that holds "the DNS." There are millions of servers, each responsible for a small slice, each caching copies of other slices, and none of them guaranteed to be perfectly current. That design choice, distribute everything, tolerate staleness, is why DNS scales to the whole planet, and it's also the seed of nearly every DNS headache you'll ever debug. Hold onto that tension; the rest of this guide is largely about managing it.

This lesson covers the what and the why: why names exist at all, how a domain name is actually structured (spoiler: you've been reading them backwards), what a "fully qualified" name is, and where the whole system came from. The how, the actual lookup machinery, is Rung 2's job.

What's actually happening.

Why names exist at all.

Computers on the internet find each other by IP address. IPv4 addresses look like; IPv6 addresses look like. Every packet your machine sends is addressed to a number like that. Names appear nowhere in the packets that actually move your data, by the time traffic flows, the name has done its job and left the stage.

So why have names? Three reasons, each load bearing:
Humans are bad at numbers. google.com is memorable; is not, and the IPv6 equivalent is hopeless. This was the original motivation and it still matters, but it's actually the least important reason today.
Indirection: the name is stable, the address isn't. A service can move to new servers, change hosting providers, or spread itself across twenty machines on four continents, and the name stays the same. The mapping from name to address is a level of indirection, and like every good level of indirection, it lets the two sides change independently. When a company migrates its website to a new datacenter, it updates a DNS record; billions of bookmarks, links, and configurations keep working untouched. Without this indirection, every address change would require notifying everyone who ever wrote the address down.
One name can mean many addresses, and different addresses for different askers. A busy site doesn't live on one machine. The name might resolve to different addresses depending on where you are in the world, which servers are healthy right now, or how traffic is being balanced. The name is a service identity; the addresses behind it are an implementation detail that can shift second to second. This is the foundation of load balancing, failover, and content delivery networks, all of which are, at bottom, tricks played with the name to address mapping.

That third point is worth internalizing early: a DNS name is not a pointer to a machine; it's a pointer to a set of answers that somebody controls. Whoever controls the answers controls where your traffic goes. That's what makes DNS powerful, what makes it a security critical system, and what makes it the first thing to check when "the site is down."

Before DNS: the hosts file.

DNS wasn't the first solution. In the ARPANET era (the 1970s and early 80s), the entire network's name to address mapping lived in a single text file called HOSTS.TXT, maintained at the Stanford Research Institute's Network Information Center. Every site on the network periodically downloaded a fresh copy. The whole internet's phone book was literally one file that everyone photocopied.

This worked while the network had dozens, then hundreds, of hosts. It collapsed for exactly the reasons you'd predict:
It didn't scale. Every new host meant a bigger file, downloaded by everyone, more often.
One choke point. A single organization had to process every name change for the whole network, by hand.
Name collisions. The file was one flat namespace, there could only be one host called frodo on the entire network, and universities kept fighting over the good names.
Perpetual staleness. Between downloads, everyone's copy drifted out of date. Sound familiar? DNS didn't eliminate staleness; it systematized it (that's Rung 4's story).

Paul Mockapetris designed DNS in 1983, specified in RFCs 882/883 and then refined into RFC 1034 (concepts) and RFC 1035 (implementation) in 1987, the two documents that remain the constitutional core of DNS today. The design solved all three failures with one structural idea: make the namespace a hierarchy, and delegate authority along it. No single file, no single maintainer, no flat namespace. Each organization runs its own slice of the phone book and answers only for its slice.

The hosts file never died, by the way. Your machine still has one, on Linux/macOS, on Windows, and on most systems it's consulted before DNS. It's now a local override mechanism: useful for testing a site against a new server before changing real DNS, and a classic source of "why does this resolve differently on my machine?" mysteries. If a name resolves strangely on exactly one machine, the hosts file is one of the first suspects.

The hierarchy: read it right to left.

Here's the structural insight most people never get told: a domain name is written backwards from how the system thinks about it. The name www.example.com is not "www, then example, then com." It's a path through a tree, read right to left:
Start at the root, the unnamed top of the entire tree.
Descend to com, a top level domain (TLD).
Descend to example, a domain registered under com.
Descend to www, a host (or subdomain) under example.com.

Each dot is a boundary between levels of the tree. Each label (the text between dots) names a child of the level to its right.

The DNS namespace is one global tree rooted at ".", every domain name is just the path from a node back up to the root, written right to left with dots as level separators.

Some vocabulary this tree gives us, all of which recurs constantly in later rungs:
Root: the top of the tree. Its name is the empty string, conventionally written as a lone dot. Everything is under the root.
Top level domain (TLD): the first level down. Generic TLDs like com, org, net; country code TLDs like uk, de, jp; and hundreds of newer ones like dev and io. Each TLD is operated by a registry under policies coordinated by ICANN.
Second level domain: what you actually register, example under com gives you example.com. Registering it means the com registry records you as the party who controls everything below that point in the tree. Note that some countries structure things differently: in the UK, co.uk occupies the second level, so what you register (bbc.co.uk) sits at the third. The tree doesn't care; it's levels all the way down.
Subdomain: any name under a domain. www.example.com, api.example.com, and deep.nested.thing.example.com are all subdomains of example.com. Crucially, once you own example.com, you can create any subdomains you like without asking anyone, that's the delegation of authority working. The registry controls who owns example.com; the owner controls everything beneath it.
Label: one dot separated component. Each label can be up to 63 bytes; a full name can be up to 255 bytes. Labels are case insensitive, WWW.EXAMPLE.COM and www.example.com are the same name.
Domain vs. host: loosely, a "domain" is an interior point of the tree you have authority over, and a "hostname" is a leaf that actually resolves to an address. In practice the terms blur, and the same name can be both (example.com can itself have an address and have children).

The genius of the hierarchy is that it makes names globally unique without global coordination. Two companies can both have a www and a mail and an intranet, because those labels only need to be unique among their siblings, within one parent domain. The registry only has to ensure example is unique within com. Nobody has to check the whole world. This is exactly how filesystem paths work ( doesn't collide with ), and the analogy is precise: the DNS namespace is a filesystem for names, with the path written in reverse.

The hierarchy also determines who answers for what, each level can hand off ("delegate") responsibility for a subtree to someone else's servers. That handoff mechanism is the subject of Rungs 2 and 5; for now, just register the idea that the tree isn't only a naming scheme, it's an authority map.

FQDNs and the invisible trailing dot.

A fully qualified domain name (FQDN) is a name spelled out all the way to the root: www.example.com., note the trailing dot. That final dot is the root itself. Technically, every complete DNS name ends in it; browsers and humans just leave it off, and software fills it in.

Why does this pedantic dot matter? Because a name without a trailing dot is potentially relative, the software resolving it may treat it as incomplete and try appending suffixes from a locally configured search list. If your machine's search domain is corp.example.com and you type wiki, the resolver may try wiki.corp.example.com. before (or instead of) wiki. as a top level name. That's convenient on corporate networks, short names "just work", and it's also a rich vein of confusion:
The same short name can resolve to different things on different networks.
A typo'd external domain can accidentally match something on your internal search domain.
In some environments (Kubernetes is the famous one, see Rung 9), the search list turns every external lookup into several failed internal guesses first.

The trailing dot is the off switch for all of that: www.example.com. says "this name is absolute, do not append anything, resolve exactly this." In zone files (Rung 3) the distinction is sharp and unforgiving, a missing trailing dot in a zone file makes the name relative to the zone, producing classics like www.example.com.example.com. You will make this mistake exactly once, memorably.

A trailing dot makes a name absolute; without it, local search list configuration may quietly rewrite what you asked for, which is why the same short name can mean different things on different networks.

What DNS actually stores (a preview, not the lesson).

The phone book doesn't only hold phone numbers. A real phone book had business addresses, fax numbers, ads. Likewise, DNS names don't map only to IP addresses, a name maps to a set of typed records: "here's my IPv4 address," "here's my IPv6 address," "send my mail over there," "here's an arbitrary text note for verification." Rung 3 catalogs the whole alphabet. For this rung, the takeaway is just: DNS is a general purpose, distributed, hierarchical key value store where the keys are names and the values are typed records. The web browsing use case is only its most famous customer; email routing, service discovery, domain ownership verification, and certificate issuance policy all live in the same book.

The properties that fall out of the design.

Put the pieces together, hierarchical namespace, delegated authority, copies everywhere, and DNS's famous personality traits stop being mysterious:

Every celebrated strength of DNS and every notorious weakness are two sides of the same three design choices, you don't get the planet scale phone book without the staleness and the blast radius.
Common misconception: "DNS is a big database somewhere that my computer queries." There is no central database. The namespace is a tree of authority: the root knows who runs the TLDs, each TLD registry knows who runs the domains under it, and each domain owner runs (or rents) servers that answer for their own slice. When you look up a name, an answer is assembled by walking that chain of authority, or, far more often, served from a nearby cached copy of a previous walk. Nobody holds the whole book; everybody holds fragments and photocopies. This is also why "just restart the DNS" is not a sentence that means anything.

The workflow (copy this).

You can verify everything in this lesson from your own terminal in five minutes. This is the Rung 1 warm up for the dig fluency you'll build in Rung 6, don't worry about the tool's full output yet; we're just touching the tree.

1. See a name become an address.

You'll get back one or more IP addresses. That's the whole core transaction of DNS: name in, addresses out.

2. Prove the name is indirection, not identity.

Large services routinely return different addresses at different times and places. Same name, different numbers, the name is the stable identity; the addresses are whatever the operator wants them to be right now.

3. Read a name right to left, out loud.

Take en.wikipedia.org. and narrate the tree walk: root  becomes org TLD becomes wikipedia registered under org becomes en created by Wikipedia under their own authority, no permission needed. Do this with any URL you see today, docs.github.com, mail.google.com, www.gov.uk. The habit of parsing names as tree paths pays off for the rest of this guide.

4. Use the trailing dot.

Same answer as without the dot, because wikipedia.org contains enough dots that your resolver treated it as absolute anyway. The dot matters for short names on networks with search domains configured; file the mechanism away for Rungs 6 and 9.

5. Find your hosts file, the living fossil.

You'll see at least a mapping for localhost. This file is the direct descendant of HOSTS.TXT, checked before DNS on most systems. Remember it exists: it's both a debugging tool (temporarily point a name anywhere) and a debugging suspect (one machine resolving a name weirdly).

Produce the artifact.

Build a one page name anatomy card for a domain you actually care about (a personal domain, your employer's, or en.wikipedia.org if neither). In a text file, produce:
The name in full FQDN form with the trailing dot, e.g. en.wikipedia.org.
A right to left breakdown table: one row per label, with columns for the label, its level (root / TLD / registered domain / subdomain), and who controls that level (root zone operators; the TLD registry; the domain owner).
The indirection evidence: run on the name three times across the day (or from two networks) and paste the results. Note whether the addresses varied.
Your hosts file contents, with one sentence on when you'd deliberately add an entry to it.
One sentence in your own words answering: "why couldn't this just be a big shared file?"

Ten minutes of work, and it exercises every concept on this rung: hierarchy, authority, FQDN, indirection, and the hosts file ancestry. Keep the file, Rung 5 will have you extend it with the delegation chain for the same name.

Pitfalls.
Reading names left to right. The most significant part of www.example.com is com, not www. Left to right reading is why people think has something to do with PayPal. The controlling authority is always on the right; everything left of the registered domain is whatever the domain owner wants it to be. This single habit is also a phishing defense.
Thinking a name identifies a machine. A name identifies whoever currently controls its records. One name can point at many machines; many names can point at one machine; the mapping can change under you between two lookups. Never build a mental model (or a system) on "this name == that box."
Forgetting the hosts file exists. When one machine resolves a name differently from every other machine, check the hosts file before blaming DNS. Old test entries in hosts files have burned countless hours.
Assuming the "second level" is always the registered domain. bbc.co.uk is registered at the third level because the UK registry structures its namespace with co.uk as an intermediate. The generalization "registered domain = two labels" fails often enough that browsers maintain an explicit list (the Public Suffix List) to know where registrations actually happen.
Treating case or the trailing dot as significant when they aren't, or insignificant when they are. Names are case insensitive everywhere. The trailing dot changes nothing for a typical full name typed into dig, but it changes everything for short names on search domain networks and inside zone files. Know which regime you're in.
Believing there's a "the DNS server" to fix. Because authority is delegated and copies are everywhere, DNS problems are located somewhere specific: a particular authority's records, a particular cache's staleness, a particular handoff. "DNS is broken" is the start of a diagnosis, never the end of one. The whole debugging discipline of Rung 6 rests on asking which copy of the phone book is wrong.

Terms used.
DNS (Domain Name System), the distributed, hierarchical system mapping names to typed records, most famously IP addresses. Specified in RFC 1034/1035.
IP address, the numeric address (IPv4 like, IPv6 like ) that actually routes traffic between machines.
Label, one dot separated component of a name (www, example, com); max 63 bytes, case insensitive.
Root, the unnamed top of the DNS tree, written as; every name descends from it.
TLD (top level domain), a first level name under the root (com, org, uk, dev), operated by a registry.
Registry, the organization operating a TLD and recording who owns names under it.
Registered domain / second level domain, the name you register under a TLD (example.com), granting you authority over everything beneath it.
Subdomain, any name under a domain, created freely by the domain's owner.
FQDN (fully qualified domain name), a complete, absolute name down from the root, properly ending in a trailing dot.
Search list / search domain, locally configured suffixes a resolver may append to short names, making them relative rather than absolute.
Hosts file, the local static name becomes address table, descendant of the pre DNS HOSTS.TXT, usually consulted before DNS.
Indirection, the design principle of referring to a thing through a stable name rather than its current location, letting the location change freely.
Record, a typed entry attached to a name (address, mail routing, text.); the full catalog is Rung 3.
ICANN, the body coordinating global DNS policy, including which TLDs exist and who operates them.

Going deeper.
RFC 1034, sections 2, 3, Mockapetris's own explanation of the design goals and the namespace. Section 2.1 ("the history and reasons behind DNS") is short, readable, and explicitly describes the HOSTS.TXT collapse. The canonical answer to "why is DNS shaped like this?"
RFC 1035, the companion implementation spec: wire format, master file syntax. Skim now; you'll return to it at Rungs 3 and 5.
Liu & Albitz, DNS and BIND, chapters 1, 2, the classic book length treatment of exactly this rung's material: history, namespace, delegation philosophy. The rest of the book maps loosely onto Rungs 2, 8.
The Public Suffix List (publicsuffix.org), the real world patch over "where do registrations actually happen in the tree?" Browsing it is a quick education in how irregular the tree's second level really is.
Your own resolver config, peek at (Linux/macOS) or (Windows) to see your search domains and configured resolvers. You'll understand every field by the end of Rung 2.

Check yourself.
Give two reasons names exist beyond "humans can't remember numbers," and explain why the indirection reason matters more to modern infrastructure than memorability does.
Parse mail.support.bbc.co.uk. right to left: name each label's level in the tree and who controls it.
What specific failure modes killed the HOSTS.TXT approach, and which single structural idea in DNS addressed all of them?
Your colleague types wiki in a browser at the office and reaches an internal site; at home the same name fails. Using this lesson's concepts only, what's the most likely explanation, and what would typing wiki. (with the dot) test?
Why is not a name your bank controls, and which reading habit makes that instantly obvious?

Answers
(a) Indirection: the name stays stable while addresses change, so services can move, scale, and fail over without breaking every stored reference. (b) One to many / context dependent mapping: a single name can resolve to many addresses, or different addresses per asker, enabling load balancing, geo routing, and failover. Indirection matters more today because modern services change addresses constantly (autoscaling, migrations, CDNs), memorability is solved by bookmarks and search, but nothing else solves "the backend moved and nobody noticed."
Right to left: the trailing is the root; uk is a country code TLD run by the UK registry (Nominet); co is an intermediate level the UK registry structures beneath uk; bbc is the registered domain (registered at the third level), controlled by the BBC; support and mail are subdomains the BBC created under its own authority, no external permission required.
Failures: it didn't scale (one growing file downloaded by everyone), it had a central administrative choke point, its flat namespace caused name collisions, and copies were perpetually stale. The structural fix: a hierarchical namespace with delegated authority, each organization uniquely owns and administers its own subtree, so uniqueness is only needed among siblings and no central party processes changes. (Staleness wasn't eliminated, it was tamed and systematized via caching rules, Rung 4.)
The office network configures a search domain (say corp.company.com), so the short relative name wiki is expanded to wiki.corp.company.com, which exists only on/for the corporate network. At home there's no such search domain (and no such internal name), so wiki fails. Typing wiki. forces the name to be treated as absolute, if that fails at the office too, it confirms the search list was doing the work.
Authority in DNS flows from the right. The registered domain in that name is, everything to its left ( as subdomain labels) is text the attacker freely created under their own domain. The habit: always parse names right to left and identify the registered domain before trusting anything to its left.

TL;DR.
DNS maps human stable names to machine usable records (mostly IP addresses), the internet's phone book, copied everywhere and slightly out of date by design.
Names exist for memorability, for indirection (addresses change; names don't), and because one name can front many machines, the name is a service identity, not a machine.
Before DNS: one flat HOSTS.TXT file everyone downloaded. It died of scale, central bottleneck, collisions, and staleness; DNS's fix was a hierarchical namespace with delegated authority (RFC 1034/1035, 1983, 87).
Read every domain name right to left: root  becomes TLD becomes registered domain becomes subdomains. Each dot is a tree level; each level's owner controls everything beneath it.
Global uniqueness without global coordination: labels only need to be unique among siblings, same trick as filesystem paths.
An FQDN ends in a trailing dot (the root). Without it, short names may get local search domains appended, same name, different answers on different networks.
Your hosts file is the pre DNS fossil, still checked before DNS: a handy override and a classic one machine resolves weirdly suspect.
There is no central DNS database, only delegated authorities and countless caches. "DNS is broken" always means some specific copy or handoff is broken.
Every DNS strength (scale, resilience, flexibility) and weakness (staleness, blast radius, attack surface) traces to the same three choices: hierarchy, delegation, caching.


Part 6. Resolution Path.

The Resolution Path.
One question leaves your machine; one helper does all the walking, down the tree, one referral at a time, until an authoritative server answers.

Tier: 2/10 The Resolution Walk Lesson handle:

Intuition.

Rung 1 established the shape: DNS is a hierarchy read right to left, root at the top, then TLDs, then domains. This rung answers the question that shape raises: who actually walks the tree when you type www.example.com into a browser?

The surprising answer is: not your machine. Your machine is lazy by design. It contains a tiny piece of code called a stub resolver whose entire job is to ask one question of one configured helper and wait. The helper, the recursive resolver, does all the work: it starts at the top of the tree and climbs down, asking a chain of servers "who would know about this name?" until it reaches one that actually holds the answer.

Think of it like calling directory assistance in a world with no single phone book. You call your operator (the recursive resolver) and ask for "the bakery on Main Street in Springfield." The operator doesn't know, but she knows who to call: the national office (root) says "Springfield matters go to the state office" (TLD); the state office says "Main Street businesses are handled by the Springfield city clerk" (authoritative server); the city clerk finally says "the bakery's number is 555 0142." You made one call. The operator made three. That asymmetry, one question out, a chain of referrals behind the scenes, is the whole architecture of DNS resolution, and it's why the system scales: the operator remembers every answer she's ever fetched (caching, rung 4), so most calls never leave her desk at all.

Every tier in that chain is run by a different organization, fails in a different way, and can be interrogated separately when things break (rung 6). Learning the walk cold is what turns "DNS is being weird" into "the failure is at this hop."

What's actually happening.

The cast of characters.

Four roles participate in every uncached resolution. Keep them straight and everything else in this guide falls into place.

1. The stub resolver. A small library baked into your operating system (and re implemented inside some language runtimes). When an application calls something like, the stub resolver checks the local hosts file and any OS level cache, and if it has no answer, sends a single DNS query to a configured recursive resolver and waits. Critically, the stub sets the RD (Recursion Desired) flag in the query header, a bit that says "please do the full walk for me; I will not follow referrals myself." The stub is deliberately dumb. It knows one or two resolver IP addresses and nothing about the DNS tree.

2. The recursive resolver (also called a recursor, full resolver, or informally "the resolver"). This is the workhorse. It accepts the stub's query, and if the answer isn't already in its cache, it performs the iterative walk: query the root, follow the referral to the TLD, follow that referral to the authoritative server, get the answer, cache everything, and hand the final answer back to the stub. Recursive resolvers are run by:
your ISP (the default, assigned via DHCP),
public operators, Google's, Cloudflare's, Quad9's,
your company's IT department or your home router (often just forwarding to one of the above),
or, inside Kubernetes, CoreDNS (rung 9).

3. The root servers. The top of the tree. There are thirteen root server identities, named through, operated by twelve independent organizations (Verisign operates two). Thirteen names does not mean thirteen machines: each identity is served by many physical instances around the world using anycast routing, where the same IP address is announced from many locations and the network delivers your packet to a nearby one. The root servers know exactly one thing: for each TLD, which nameservers are authoritative for it. Ask a root server about www.example.com and it will not tell you the address, it will tell you "here are the servers for, go ask them." That answer is a referral.

4. The TLD servers. One tier down. The zone is operated by Verisign; other TLDs are operated by their respective registries. A TLD server, asked about www.example.com, replies with another referral: "here are the nameservers for example.com." It doesn't know hosts inside example.com, it only knows the delegation (rung 5 dissects how that delegation is wired).

5. The authoritative servers. The bottom of the chain and the source of truth. These are the servers that actually hold the zone data for example.com, typically run by a DNS hosting provider (Route 53, Cloudflare, NS1, your registrar's default servers) or self hosted BIND if you're old school. When an authoritative server answers a query for a name in its zone, it sets the AA (Authoritative Answer) flag: "this isn't hearsay; I own this data."

Recursive vs iterative, the distinction that names the whole system.

These two words describe the two query styles in the walk, and mixing them up is the classic rung 2 stumble.
A recursive query says: "Give me the final answer. Do whatever walking is required. I'll wait." This is what the stub sends to the recursive resolver (RD flag set). The burden of resolution lands on the receiver.
An iterative query says: "Give me the best you've got, either the answer or a pointer to someone closer to it." This is what the recursive resolver sends to root, TLD, and authoritative servers. Those servers never recurse on anyone's behalf; they answer from their own data or refer you downward. The burden stays with the asker.

So the full resolution is one recursive query from the stub, satisfied by a chain of iterative queries from the resolver. The recursive resolver is the hinge: it receives recursive queries and issues iterative ones. Root and TLD servers refuse to recurse as a matter of policy, they answer millions of queries per second and doing anyone's walking for them would be both a performance disaster and an amplification attack vector. When a server is willing to recurse for you, it advertises that by setting the RA (Recursion Available) flag in its responses; root and TLD servers answer with RA clear.

The walk, step by step.

Here is the full uncached resolution of www.example.com, exactly as it happens:

One recursive question from the stub fans out into three iterative hops; each upper tier answers only "who to ask next," and only the authoritative server answers the actual question.

A few things worth noticing in that diagram:
Every iterative query asks the full question. The resolver doesn't ask the root "who handles.com?", it asks the root the whole question, and the root replies with the closest thing it knows, which is the referral. Same at the TLD. Each server answers with the best it has: an answer if it's authoritative, a referral if it only knows the next hop. (Modern resolvers can optionally trim the question to just the next label for privacy, a technique called QNAME minimization, but the referral chain logic is identical.)
The referrals carry addresses, not just names. When the root says "ask the.com servers," it includes their IP addresses in the ADDITIONAL section of the response, so the resolver doesn't have to launch a second resolution just to find the TLD servers. The mechanism that makes this work at the delegation level, glue records, is rung 5's territory.
Everything gets cached. Not just the final answer, the resolver caches the referral and the example.com NS records too. The next query for mail.example.com skips root and TLD entirely and goes straight to the authoritative server. In practice, the root and major TLD referrals are essentially always warm in any busy resolver's cache, so the "full walk" in the diagram is actually rare. This is rung 4's whole story, but you need to know now that the diagram above shows the cold path.

The decision each server makes.

Every nameserver receiving a query runs the same short decision procedure, and internalizing it explains every response you'll ever see in dig:

A nameserver either answers from its own zone, points you at whoever is closer, recurses on your behalf, or refuses, and which branch it takes tells you what kind of server you're talking to.

Transport: UDP port 53, with a TCP escape hatch.

DNS queries travel over port 53, and historically defaulted to UDP. The choice was deliberate: a resolution is one small packet out and one small packet back, and paying TCP's three way handshake tax on every hop of every lookup would multiply latency across the entire internet. UDP's fire and forget model fits perfectly, if a reply doesn't come back, the resolver just retries or asks a different server.

But UDP has a size problem. Classic DNS over UDP responses were capped at 512 bytes (RFC 1035). Modern responses, big RRsets, DNSSEC signatures (rung 7), routinely exceed that. Two mechanisms handle it:
EDNS(0): an extension where the client advertises "I can accept UDP responses up to N bytes" (commonly around 1232, 4096), lifting the 512 byte ceiling.
Truncation and TCP fallback: if a response still won't fit, the server sends what it can with the TC (truncated) flag set. A client seeing TC=1 is required to retry the same query over TCP on port 53.

TCP is also the mandatory transport for zone transfers (AXFR, rung 5). The operational gotcha to tattoo on your brain: firewalls that allow UDP/53 but block TCP/53 create maddening intermittent failures, small answers work, large answers (often exactly the DNSSEC signed or many record ones) silently fail. If someone tells you "DNS mostly works but some lookups hang," check TCP/53 early.

Newer encrypted transports, DNS over TLS (DoT, port 853) and DNS over HTTPS (DoH, port 443), wrap the stub to recursive leg in encryption. They change the privacy story between you and your resolver, not the walk itself; the resolver still does classic iterative resolution upstream. Rung 7 places them next to DNSSEC.

Where your machine's resolver configuration lives.

The stub has to learn its recursive resolver's address from somewhere. Where, exactly, depends on the OS, and this is a top three source of "why is my machine resolving weirdly":
Linux: traditionally ( lines, plus search and options, the ndots option there becomes a whole saga in Kubernetes, rung 9). On modern systemd distributions, runs a local caching stub on the loopback address, and is often just a symlink pointing at it, so the file you're reading may name only the local middleman, not the real upstream. shows the truth. decides whether the hosts file or DNS is consulted first.
macOS: shows the live resolver configuration (per interface, with search domains). exists but is a display copy that many system services don't actually use.
Windows: per network adapter settings, usually populated by DHCP; in PowerShell or shows them, and shows the OS level cache.
Everywhere: DHCP is the usual source, your router hands your machine both an IP address and a resolver address, and home routers commonly hand out themselves, then forward to the ISP. That means a home lookup can traverse stub becomes router becomes ISP resolver before the real walk even starts, and each of those layers caches (rung 4's nightmare fuel).

Also in the chain before DNS is even consulted: the hosts file, which rung 1 introduced as DNS's ancestor. It still wins over DNS on nearly every system, a stale hosts file entry from some long forgotten local testing session is a classic "only my machine is broken" cause.
Common misconception: "My computer contacts the root servers when it looks up a name." It almost never does. Your machine's stub resolver talks to exactly one party: its configured recursive resolver. Only the recursive resolver talks to root, TLD, and authoritative servers, and thanks to caching, even it rarely bothers the root, since the referral it fetched hours ago is still valid. The root servers survive serving the entire planet precisely because nearly every query is absorbed by caches long before reaching them. A close cousin of this misconception: "the root servers know every domain's IP address." They know nothing but TLD delegations, thirteen identities pointing at the next floor down.

Who runs what, and why it matters for debugging.

The walk crosses at least four administrative boundaries, and each is a distinct failure domain:

The blast radius of a DNS failure tells you which tier failed: one machine becomes stub/config; one network becomes recursive; one domain, globally becomes authoritative.

This table is the seed of the debugging doctrine that rung 6 turns into dig commands and rung 10 turns into architecture. When resolution breaks, your first move is always to localize the failure to a tier, and the pattern of who else is broken does most of that work before you type a single command.

The workflow (copy this).

When you need to reason about (or debug) how a name resolves, walk the path in order. This is the mental checklist; rung 6 arms it with dig flags.
Start at the stub: what resolver is this machine actually using?
becomes verify: (Linux/systemd), (macOS), or (Windows). Don't trust blindly on systemd machines, check whether it points at.
Check what's answering before DNS: hosts file and local caches.
becomes verify: read the hosts file; on Windows check, on macOS/Linux flush the OS cache if in doubt. A hosts file override explains almost any "only this machine" weirdness.
Ask the configured recursive resolver and note the result.
becomes verify, does it return an answer, NXDOMAIN, SERVFAIL, or time out?
Ask a different recursive resolver and compare.
becomes verify: and. Same answer everywhere becomes the data itself is what it is. Different answers becomes suspect caching (rung 4) or split horizon (rung 8).
Bypass all recursion: replay the walk yourself.
becomes verify: performs the iterative walk from the root in front of your eyes, root referral, TLD referral, authoritative answer. Whichever hop deviates from the diagram above is your broken tier.
Ask the authoritative server directly.
becomes verify: find the domain's NS records, then. If the authoritative answer differs from what recursives are serving, you're looking at a cache/TTL story; if the authoritative server itself is wrong or silent, you've found the fire.
If large responses fail while small ones succeed, test TCP.
becomes verify. UDP works TCP fails points at a firewall eating TCP/53.

The through line: each step moves one hop further from your machine along the resolution path, so the first step that changes the result localizes the failure to the hop you just crossed.

Produce the artifact.

Trace one full resolution yourself and write it down, the ten minute exercise that makes the walk permanent.
Pick a real domain you don't visit often (so caches are cold ish), e.g. a random university's website.
Identify your machine's stub configuration: which recursive resolver(s) is it pointed at, and via what mechanism (DHCP? manual? local forwarding daemon)? Record it.
Run and, from its output, write the walk as four lines:

(confirm the AA flag by querying it directly with and looking for aa in the flags line)
Annotate each of the four lines with who operates that tier for your chosen domain (root operator orgs; the TLD's registry; the domain's DNS host, which the NS names usually reveal, awsdns becomes Route 53, cloudflare.com becomes Cloudflare, etc.).
Keep the trace. In rung 5 you'll re read it to spot the delegation mechanics, and in rung 6 you'll reproduce every hop with individual queries instead of.

Done means: you can reproduce the sequence diagram in this lesson from your own trace output, naming the real servers and operators at each hop.

Pitfalls.
Saying "recursive" when you mean "iterative" (and vice versa). The stub issues the recursive query; the resolver issues iterative ones. If you remember one framing: recursion is a favor the resolver does for the stub; iteration is the legwork the resolver does for itself.
Assuming the walk happens every time. The cold path diagram is the exception, not the rule. Warm caches at the resolver mean most lookups are answered in one hop, and root/TLD referrals stay cached for a long time. If you're mentally simulating latency or failure impact, simulate the cached path first (rung 4).
Trusting at face value. On systemd resolved machines it names a loopback stub, not your real upstream. Diagnosing "which resolver am I using" from that file alone regularly sends people down the wrong hole.
Forgetting the layers before DNS. Hosts file, OS cache, browser cache, and language runtime caches all get a veto before a query ever leaves the machine. "DNS is broken" is sometimes "a JVM cached an address at startup and never asked again."
Blocking TCP/53 because "DNS is UDP." Truncated responses require TCP fallback; DNSSEC and large RRsets make truncation common. Allow both protocols on 53 between resolvers and the outside world.
Testing from only one vantage point. One machine, one recursive resolver, one network, that's a single sample of a distributed, cached system. The comparison between vantage points (my resolver vs vs the authoritative server directly) is where the diagnostic information lives.
Believing the resolver's answer is the current truth. A recursive resolver's answer is, at best, the truth as of when it last asked. Only the authoritative server speaks for now, everything else is a photocopy with an expiry date.

Terms used.
Stub resolver, the minimal DNS client in your OS; sends one recursive query to a configured resolver and waits.
Recursive resolver / recursor, the server that accepts recursive queries and performs the full iterative walk, caching aggressively.
Recursive query, "get me the final answer, do all the work" (RD flag set).
Iterative query, "answer from what you have, or refer me onward"; used between the resolver and root/TLD/authoritative servers.
Referral, a response containing not the answer but the NS records (and addresses) of servers one level closer to it.
Root servers, the thirteen anycast server identities at the top of the tree; know only TLD delegations.
TLD servers, registry operated servers for a top level domain; know only delegations to individual domains' nameservers.
Authoritative server, a server that holds the actual zone data and answers with the AA flag.
RD / RA / AA / TC flags, header bits meaning Recursion Desired, Recursion Available, Authoritative Answer, and Truncated, respectively.
Anycast, announcing one IP address from many locations so the network routes each client to a nearby instance.
EDNS(0), the extension mechanism that (among other things) lets clients accept UDP responses larger than 512 bytes.
TCP fallback, retrying a query over TCP port 53 after receiving a truncated (TC=1) UDP response.
QNAME minimization, a resolver privacy technique of sending each tier only the labels it needs rather than the full query name.
DoT / DoH, encrypted transports (DNS over TLS / HTTPS) for the stub to recursive leg.

Going deeper.
RFC 1034 §4, 5, the original description of nameservers and resolvers; the recursive/iterative split is defined here in remarkably readable prose.
RFC 1035, message format details: where the RD/RA/AA/TC flags live, the 512 byte UDP limit, port 53.
Liu & Albitz, DNS and BIND, ch. 2, "How Does DNS Work?" walks the same resolution path with BIND flavored detail.
RFC 7816, QNAME minimization, if you want the privacy refinement of the walk.
root servers.org, live map of root server identities, operators, and anycast instance counts.
Next rungs: rung 3 catalogs what the authoritative server can actually say (record types); rung 4 explains why the walk you just learned mostly doesn't happen (caching); rung 6 weaponizes this lesson into a dig debugging ladder.

Check yourself.
Your laptop looks up api.stripe.com. List every party the laptop itself sends a DNS packet to, and every party the recursive resolver might send a packet to on a full cache miss.
What's the difference between a recursive and an iterative query, and which participant in the walk issues each kind?
A root server receives the query. What does it respond with, and what does it not know?
Lookups for your domain work for small responses but hang for DNSSEC signed ones. Walk the transport logic: what mechanism is failing, and what firewall rule would you check?
example.com resolves fine from your phone on LTE but fails on the office network; it also fails for a colleague at home on a different ISP when they use the corporate VPN. Which tier of the resolution path do you suspect first, and why?

Answers
The laptop's stub resolver sends packets to exactly one party: its configured recursive resolver (there may be a local forwarding hop, e.g. systemd resolved or a home router, but conceptually it's stub becomes recursive). On a full cache miss the recursive resolver sends iterative queries to: a root server, a TLD server, and one of stripe.com's authoritative servers.
A recursive query asks the receiver to produce the final answer, doing whatever walking is required (RD flag set); the stub resolver issues it. An iterative query asks the receiver only for what it directly knows, an answer or a referral; the recursive resolver issues these to root, TLD, and authoritative servers, which never recurse.
It responds with a referral: the NS records (plus addresses) of the TLD servers, in the AUTHORITY/ADDITIONAL sections. It does not know anything about example.com or www.example.com, root servers hold only TLD delegations.
Large responses exceed the UDP size the path can carry; the server sets TC=1 and the client must retry over TCP port 53. If TCP/53 is blocked by a firewall, those retries silently fail while small UDP answers keep working. Check that TCP/53 (not just UDP/53) is allowed.
The recursive resolver tier. The failure follows which resolver is used, not which machine or which domain globally: office network and corporate VPN both push clients onto the corporate resolver, which is serving a bad/stale answer, while the phone's LTE resolver is fine. (Rung 8's split horizon is the other candidate to hold in mind, same symptom signature, by design.)

TL;DR.
Your machine's stub resolver asks one question of one configured recursive resolver and does nothing else; the resolver does the entire walk.
The walk is iterative: full question to a root server becomes referral to the TLD servers becomes referral to the authoritative servers becomes actual answer (AA flag).
Recursive query = "do the work for me" (stub becomes resolver, RD flag). Iterative query = "answer or refer" (resolver becomes everyone else).
Root servers know only TLD delegations; TLD servers know only domain delegations; only authoritative servers hold real records.
13 root identities ≠ 13 machines, anycast spreads each identity across many global instances.
Every hop's response is cached, so the full walk is the rare cold path; warm caches answer most queries in one hop.
Transport is UDP/53 by default; truncated (TC=1) responses force TCP/53 fallback, firewalls must allow both.
Resolver config lives in / resolvectl (Linux), (macOS), adapter settings (Windows), usually fed by DHCP, often via a local caching middleman.
Blast radius localizes failures: one machine becomes stub/config; one network becomes recursive resolver; one domain everywhere becomes authoritative.
Only the authoritative server speaks for now; every other answer is a cached photocopy.


Part 7. Record Types.

Record Types.
DNS answers are typed rows, not just IP addresses, learn the nine types you'll actually meet, the rules that bind them, and the CNAME traps that bite everyone once.

Tier: 3/10 The Record Alphabet Lesson handle:

Intuition.

In Rung 1 you learned DNS is the internet's phone book, and in Rung 2 you watched a recursive resolver walk the tree to fetch an answer. But we've been sloppy about what an "answer" actually is. So far it's been "the IP address for a name." That's only one column of the phone book.

A real phone book entry for a business doesn't just have a phone number. It might have a street address, a fax number, a note saying "for deliveries, use the back entrance," and a pointer saying "see also: our parent company." DNS works the same way. Each name in the tree can have many typed pieces of data attached: "here's my IPv4 address" (A), "here's my IPv6 address" (AAAA), "mail for me goes to that server over there" (MX), "I'm just a nickname for this other name" (CNAME), "here's some free text metadata" (TXT), "ask these servers about everything under me" (NS), and a handful more.

When your resolver asks a question, it doesn't ask "what is example.com?" It asks "what is the A record for example.com?" or "what are the MX records for example.com?" Name plus type plus class, that's the question. The type is not an implementation detail; it's half the question. A name can have MX records and no A record, or five TXT records and one CNAME. well, actually no, it can't have that last combination, and why it can't is one of the most practically important rules in DNS. We'll get there.

The payoff for this rung: when you look at a zone file, a dig output, or a cloud DNS console, every row will make sense, what it's for, what's legal next to it, and which real world system (mail, TLS certificates, domain verification, load balancers) depends on it.

What's actually happening.

The resource record: DNS's atomic unit.

Everything DNS stores and serves is a resource record (RR), defined in RFC 1035. Conceptually, a record is a 5 tuple:

The CLASS field is a fossil: other classes existed (CH for Chaosnet, HS for Hesiod), but the modern internet uses IN everywhere. You'll see it in every zone file and dig output; you can safely read past it.

In zone file syntax, the master file format from RFC 1035, still what BIND uses and what most DNS tooling can import/export, a record is one line:

Read left to right: name, TTL, class, type, RDATA. Zone files have some shorthand conventions worth recognizing:

Decoding the shorthand, names that don't end in a dot get this appended. So www means www.example.com., and mail means mail.example.com. A name ending in a dot (ns1.example.com.) is fully qualified and left alone. Forgetting the trailing dot is a classic zone file bug: example.com without the dot becomes example.com.example.com., shorthand for the origin itself, example.com. This name, the top of the zone, is called the apex (or "root of the zone", or informally the "naked domain"). Remember the word apex; a crucial rule lives there., the default TTL for records that don't specify one.
starts a comment; parentheses let one record span multiple lines (traditionally used for SOA).

RRsets: records travel in groups.

All records with the same NAME, TYPE, and CLASS form an RRset, and the RRset, not the individual record, is the unit DNS answers with. The two MX records above are one RRset. When a resolver asks for, it gets both records together, always. You cannot fetch, cache, or (in DNSSEC, Rung 7) sign half an RRset.

This matters practically in three ways:
Round robin. If app.example.com has four A records, every query returns all four; clients typically try them in order, and many servers rotate the order per response. That's the oldest, crudest load distribution mechanism on the internet, no health checks, no weighting, just a shuffled list.
One TTL per set. Records in an RRset are supposed to share a TTL; mixed TTLs in one set are an error that servers normalize (RFC 2181 says to treat differing TTLs in an RRset as an error and use a single value).
DNSSEC signs sets. Foreshadowing Rung 7: the signature (RRSIG) covers the whole RRset, which is part of why the set is the atomic unit.

The record alphabet, one type at a time.

Now the cast of characters. For each: what the RDATA is, what it's really used for in the wild, and the sharp edges.

A, IPv4 address.

The record everyone means when they say "DNS record." RDATA is a single IPv4 address. Multiple A records on one name = round robin as above. This is the workhorse: when a browser resolves a hostname, it asks for A (and AAAA) records.

AAAA, IPv6 address.

Identical in role to A, but the RDATA is a 128 bit IPv6 address. The name is a nerd joke that stuck: an IPv6 address is four times as long as an IPv4 address, so the type is four A's. Modern clients ask for both A and AAAA in parallel and race the connections (the "Happy Eyeballs" approach), preferring IPv6 when it works. Operational note: publishing an AAAA record for a host whose IPv6 stack is broken creates a subtle class of "slow for some users, fine for others" bugs, clients try v6 first, time out, then fall back.

CNAME, canonical name (the alias).

A CNAME says: "this name is an alias; the canonical name is over there, go re ask your question against that name." When a resolver looking for finds a CNAME, it restarts the lookup for the target (example.com) and chains the answers together. The chain can be several links long (CDNs love this: www.example.com becomes becomes becomes A records), though every link costs a potential extra lookup.

CNAME is the type with rules, and they're load bearing:

Rule 1, a CNAME must be alone. If a name has a CNAME record, it may have no other record types at that name (DNSSEC's own metadata excepted). The logic: a CNAME says "everything about this name lives at the target." If www had both a CNAME and its own TXT record, a query for would be ambiguous, follow the alias, or answer locally? RFC 1034 forbids the coexistence to kill the ambiguity.

Rule 2, no CNAME at the zone apex. This is Rule 1 wearing a trench coat. The apex (example.com itself) must have SOA and NS records, every zone requires them (Rung 5 explains why). Since those records must exist at the apex, and a CNAME tolerates no neighbors, a CNAME at the apex is illegal.

Rule 2 collides head on with modern practice. Everyone wants example.com (not just www.example.com) to point at a load balancer or CDN whose address changes and which the vendor exposes only as a hostname like. You can't CNAME the apex to it. The industry's workarounds:
Vendor proprietary "flattened" alias types, commonly called ALIAS or ANAME records, or Route 53's "Alias" records. These look like a CNAME in the console, but the DNS provider resolves the target itself, server side, and serves the resulting A/AAAA records at your apex. Standard DNS on the wire; magic behind the curtain. The tradeoff: it's non standard, provider specific behavior, and the provider's resolver, not the client's, picks the addresses (which can interact oddly with geo routing).
Redirecting the apex to www at the HTTP layer and CNAMEing www.
Newer standardized types (SVCB/HTTPS, RFC 9460) aim to solve apex aliasing properly, but adoption is still uneven, know they exist, don't depend on them yet.

TXT, free text (which the internet turned into a load bearing junk drawer).

RDATA is one or more character strings. TXT was designed as "arbitrary human readable notes" and has become the internet's overloaded configuration channel, because it's the one record type where you can publish structured data without waiting a decade for a new record type to be standardized. The big tenants:
SPF, which servers may send mail claiming to be from your domain (a dedicated SPF record type existed briefly and was deprecated; SPF lives in TXT now).
DKIM, public keys for verifying mail signatures, published under.
DMARC, policy tying SPF/DKIM results to an action, at.
Domain ownership verification, Google, Microsoft, AWS, and everyone else says "prove you own this domain by publishing this token as a TXT record."
ACME DNS 01 challenges, Let's Encrypt and friends issue wildcard certificates by asking you to publish a token at.

Notice the pattern in several of those names: an underscore prefixed label ( dmarc, domainkey, ). Underscores are illegal in hostnames, so labels can never collide with a real host, a deliberate convention for attaching metadata to a domain without squatting on usable names.

Practical edge: a single TXT character string maxes out at 255 bytes; longer values (DKIM keys, commonly) are split into multiple quoted strings in one record, which readers concatenate.

MX, mail exchanger.

RDATA is a preference number plus a hostname. When a mail server wants to deliver mail to, it looks up MX for example.com and tries targets in order of lowest preference first, 10 before 20. Equal preferences are load shared. This is why you can browse a website hosted at one company while your mail flows to a completely different one: A and MX are independent columns of the same phone book row.

Two rules with real world teeth:
MX targets must be hostnames with A/AAAA records, not IP addresses, and not CNAMEs. Pointing an MX at a CNAME is explicitly against the RFCs; much software tolerates it, some doesn't, and "some mail bounces mysteriously" is a terrible failure mode to debug.
No MX at all historically meant "fall back to the A record" (deliver to the domain's own address). To explicitly say "this domain never receives mail," the modern convention (RFC 7505) is a "null MX".

NS, nameserver (the delegation record).

RDATA is the hostname of a server that is authoritative for this zone. You met NS records in Rung 2, they're the referrals the recursive resolver follows down the tree. What's new at this rung: NS records exist in two places, in the parent zone (where they define the delegation: ".com says: for example.com, ask these servers") and in the child zone itself (where they're the authoritative statement of the same fact). Keeping the two copies in agreement is your job, and disagreement is a classic source of half broken names. The full mechanics, delegation, glue records, lame delegations, are Rung 5's territory; for now, just recognize NS as "the record type that stitches the tree together."

Like MX, NS targets must be hostnames, never IPs, and pointing them at CNAMEs is forbidden.

SOA, start of authority (the zone's cover page).

Exactly one SOA record sits at the apex of every zone. RDATA: the primary nameserver's name, the responsible party's email address (with the replaced by a dot, hostmaster.example.com. means ), and five timers. At this rung you need to recognize the shape and know two things:
The serial is a version number for the zone; it must increase on every change (date based YYYYMMDDnn is the common convention). Secondaries use it to detect updates, Rung 5.
The minimum field was repurposed (RFC 2308) as the negative caching TTL: how long resolvers may cache "that name doesn't exist." That single number is why a typo'd lookup can haunt you for minutes after you create the record, the centerpiece of Rung 4.

The rest of the timers (refresh, retry, expire) govern primary/secondary synchronization and get their full treatment in Rung 5.

SRV, service locator.

SRV (RFC 2782) generalizes MX: "for service X over protocol Y at this domain, connect to host H on port P," with priority and weight for failover and load sharing. The name encodes the service: service. proto.domain. RDATA is priority, weight, port, target, lowest priority wins, weight splits load among equals, and crucially the port rides along, which A records can't express.

In the wild: Active Directory clients find domain controllers via SRV; SIP/VoIP and XMPP use it; and, foreshadowing Rung 9, Kubernetes publishes SRV records for named ports on services. The web famously does not use SRV (browsers never adopted it), which is part of why the HTTPS/SVCB record type was invented.

CAA, certification authority authorization.

CAA (RFC 8659) is a policy record read not by resolvers but by certificate authorities: "only the named CAs may issue TLS certificates for this domain." Since 2017, CAs are required by the CA/Browser Forum baseline requirements to check CAA before issuing. issue scopes normal certs, issuewild scopes wildcards ( means "nobody"), iodef says where to report violations. No CAA records at all means "any CA may issue." It's a cheap, high value hardening step, and a fun outage vector when a company sets CAA for one CA, then a different team tries to auto renew through another CA and issuance silently fails.

PTR, the reverse pointer (in passing).

Everything above maps names becomes data. PTR records run the other way: IP becomes name, living under the special domains (IPv4) and ip6.arpa (IPv6). The address is reversed into a name, PTR api.example.com., because the DNS hierarchy reads right to left while IP addresses read left to right. You control PTR records only if you control the IP block (usually your ISP or cloud provider does), which is why "set up reverse DNS" is a support ticket task, not a zone file edit. Main real world consumer: mail servers, which distrust senders whose IP has no or mismatched PTR. File it under "know it exists"; it won't reappear on this ladder.

How the types relate.

The apex must carry SOA and NS and therefore can never be a CNAME; subdomains choose between being an alias (CNAME, alone) or having their own typed records.

Worked example: one domain, fully dressed.

Here is the complete, realistic record set for a small SaaS product, and what each line buys. This is the "one great worked example", read it slowly; every real zone you meet is a variation of this.

Walk the dependencies: the browser hitting www.acmeboard.io follows the CNAME to the apex and uses its A/AAAA. Mail to follows MX to the mail vendor; mail from the domain is validated by receivers against the SPF TXT, the DKIM key, and the DMARC policy. Certificate renewal succeeds only through Let's Encrypt because of the CAA record. status deliberately lives at the vendor so it stays up when acmeboard's own infrastructure is down. And notice what would break if someone "helpfully" changed the apex A record into a CNAME to the load balancer: the SOA/NS coexistence violation means a compliant server refuses to load the zone at all, the whole domain, mail included, goes dark. That exact edit, made in a rush during an incident, is a genuine recurring outage shape.

Query resolution with a CNAME chain, concretely:

A CNAME doesn't answer the question, it redirects it; when alias and target live in the same zone the server chains them in one response, otherwise the resolver must launch a fresh lookup per link.

The workflow (copy this).

When you need to add, audit, or reason about records for a domain, run this checklist:
State the question as name + type. "Point shop.example.com at the storefront vendor" becomes "shop needs a CNAME." "Receive mail" becomes "apex needs MX." Never start typing into a DNS console before you can name the record type you're creating.
Check the apex rule first. Is the name the zone apex? Then CNAME is off the table, use A/AAAA, your provider's ALIAS/flattening feature, or an HTTP redirect to www.
Check the loneliness rule. Creating a CNAME? Verify the name has no other records (a leftover TXT verification token on the same name is the classic blocker, good providers reject the edit, bad ones let you create an illegal zone).
Targets of MX/NS/SRV must be plain hostnames that resolve to A/AAAA, no IP literals, no CNAMEs. Verify the target resolves before creating the pointer.
Mind the RRset. Adding a second A record to a name means you're now load balancing across both, is that what you want? Records with the same name+type are a set, served together.
Verify with dig, type by type (full fluency is Rung 6, but start now):

Note there is no useful "give me everything" query: ANY queries are deprecated (RFC 8482) and most servers answer them with a stub, you enumerate the types you care about.
Record why each record exists. A comment in the zone file or IaC  is the difference between a tidy zone and an archaeology dig. Zones accrete verification tokens like barnacles.

Produce the artifact.

Build a complete zone file, by hand, for a fictional product of your choosing (pick a different name than acmeboard). Requirements:
SOA (date based serial, sensible minimum) and two NS records at the apex.
Apex A + AAAA; a www CNAME to the apex; one more CNAME to an external vendor hostname.
Working mail: two MX records with different preferences, an SPF TXT, a DKIM TXT under a domainkey name, and a DMARC TXT at dmarc.
A CAA record restricting issuance to one CA.
One SRV record for a service of your choice, plus the A record its target needs.
Two deliberate mistakes, marked with comments, chosen from: CNAME at apex, CNAME with a sibling record, MX pointing at a CNAME, missing trailing dot causing name doubling. Then write one sentence per bug explaining the observable symptom it would cause.

If you have BIND tooling available, run and confirm it flags your deliberate bugs; fix them and confirm it passes. If not, trade zones with the CNAME/apex rules table in front of you and lint by eye. Keep the finished, corrected zone file, Rungs 5 and 6 will reuse it.

Pitfalls.
CNAME at the apex. The number one record type mistake. Symptoms range from "provider console refuses" (best case) to "zone fails to load and the whole domain, mail, web, everything, vanishes" (worst case). Use ALIAS/flattening or redirect to www.
CNAME with roommates. Adding a CNAME to a name that already has a TXT token (or vice versa: adding a verification TXT to a name that's a CNAME). Strict servers reject it; lax ones serve unpredictable results depending on which record the query matches first.
Missing trailing dot. In a zone file, (no dot) means example.com.example.com., the origin gets appended. The symptom is an NXDOMAIN or a bizarre doubled name in dig output. Cloud consoles usually hide this by not using zone file syntax; IaC tools usually don't hide it.
MX/NS/SRV pointing at a CNAME or an IP literal. Violates the standards; works with some software, silently fails with other software, the worst compatibility profile possible.
Forgetting AAAA is a promise. Publishing AAAA for a host with broken IPv6 gives a subset of users multi second connection delays that you will never reproduce from your own (IPv4 happy) machine.
Assuming TXT records are inert. SPF TXT records directly control whether your mail is delivered or junked. A typo in can hard fail all your legitimate mail. Treat mail related TXT edits with production change seriousness.
Expecting to enumerate a zone. It's deprecated and lies. Query per type, or read the zone at the source of truth.
Editing records without knowing the RRset. Replacing "the" A record when there are three of them, or adding a fourth thinking you're replacing, know whether your provider's edit is "replace set" or "append to set."
Common misconception: "A CNAME is a redirect, like an HTTP 301, the client ends up talking to the target name." No. CNAME is invisible at the application layer. The browser still shows www.example.com, still sends, and the TLS certificate must still cover www.example.com, even if the CNAME chain terminates at. Only the address lookup was delegated. This is exactly why CDN onboarding requires the CDN to serve a certificate for your name (and why they ask you to prove domain control first). If you actually want users to end up on a different name, that's an HTTP redirect, not a DNS record.
Common misconception: "MX records tell mail clients where to fetch mail, and lowest priority number means least preferred." Both wrong. MX is only consulted by sending servers deciding where to deliver inbound mail; your IMAP client settings have nothing to do with MX. And preference 10 beats preference 20, the number is a cost, not a score.

Terms used.
Resource record (RR), the atomic unit of DNS data: name, type, class, TTL, RDATA.
RDATA, the type specific payload of a record (an address for A, a hostname+preference for MX, etc.).
RRset, all records sharing the same name, type, and class; the unit of answering, caching, and signing.
Zone apex, the top name of a zone (the domain itself, in zone files); must hold SOA and NS, can never be a CNAME.
Zone file / master file, the RFC 1035 text format for zone data; $ORIGIN, $TTL, and trailing dot semantics live here.
Canonical name, the "real" name a CNAME alias points at.
Preference (MX), lower number = tried first.
Priority / weight / port (SRV), failover order, load share among equals, and the TCP/UDP port of the service.
Serial (SOA), the zone's version number; must increase on change.
Minimum (SOA), repurposed as the negative caching TTL (RFC 2308).
Underscore label, dmarc, sip. tcp: metadata names that can't collide with hostnames because is illegal in them.
PTR, reverse mapping record (IP becomes name) under /ip6.arpa.
ALIAS/ANAME/flattening, non standard provider features that fake a CNAME at the apex by resolving it server side into A/AAAA.

Going deeper.
RFC 1034 §3.6 (resource records, the CNAME rule) and RFC 1035 §3 & §5 (RDATA formats, master file syntax), the primary sources; shorter and more readable than their reputation.
RFC 2181 §5, the formal definition of RRsets and the TTL uniformity rule.
RFC 2782 (SRV), RFC 8659 (CAA), RFC 7505 (null MX), RFC 8482 (deprecating ANY).
Liu & Albitz, DNS and BIND, ch. 4 ("Setting Up BIND"), the classic walkthrough of writing a real zone file, including every trailing dot mistake you're about to make.
RFC 9460 (SVCB/HTTPS records), where apex aliasing and service parameters are headed; read after this ladder, not during.
Skim your own domains: export the zone for any domain you control and identify every record's tenant. Unrecognized TXT tokens are homework.

Check yourself.
What five fields make up a resource record, and which one determines the format of the last one?
Why exactly is a CNAME forbidden at the zone apex? (Two rules combine, name both.)
Your zone has and a colleague wants to add for a vendor onboarding flow. What do you tell them, and what are their options?
Mail sent to your domain is bouncing. Which record type do you check first, and name two rules its target must satisfy.
What does an RRset have to do with round robin load distribution, and why can't you give one of four A records a shorter TTL than its siblings?

Answers
NAME, TYPE, CLASS, TTL, RDATA. The TYPE determines the RDATA format (an IPv4 address for A, preference+hostname for MX, priority/weight/port/target for SRV, etc.).
Rule A: every zone apex must carry SOA and NS records. Rule B: a name holding a CNAME may hold no other record types. Since the apex is forced to have SOA+NS, and a CNAME can't coexist with them, a CNAME at the apex is illegal. Workarounds: provider ALIAS/flattening, or redirect the apex to www at the HTTP layer.
They can't, a CNAME must be alone at its name; adding the TXT beside it creates an illegal (and unpredictably served) configuration. Options: publish the token at a different name if the vendor allows it, temporarily replace the CNAME with the TXT during verification and swap back, or check whether the vendor supports verification via the CNAME target instead.
MX. Its target must be a plain hostname (not an IP literal) that resolves via A/AAAA records, and it must not point at a CNAME. Also sanity check the preference ordering, lowest number is tried first.
All A records with the same name form one RRset, which is always served together, clients receiving the full list (often in rotated order) is what produces round robin distribution. Records in an RRset are required to share a TTL (RFC 2181 treats divergent TTLs in a set as an error to be normalized), because the set is cached and expires as a unit.

TL;DR.
A DNS record is a typed 5 tuple: name, type, class (always IN), TTL, RDATA, and the type is half the question every resolver asks.
Records with the same name+type form an RRset: served, cached, and (later) signed as one unit; multiple A records in a set = round robin.
A/AAAA = addresses; CNAME = alias that restarts the lookup at another name; TXT = the junk drawer that now carries SPF, DKIM, DMARC, and every verification token; MX = inbound mail target (lowest preference wins); NS = delegation stitching; SOA = zone cover page (serial + negative cache TTL); SRV = service+port locator; CAA = which CAs may issue your certs; PTR = reverse lookup, owned by whoever owns the IP block.
The two CNAME laws: a CNAME must be alone at its name, and therefore can never sit at the zone apex (which must hold SOA+NS). ALIAS/flattening is the provider workaround.
MX/NS/SRV targets must be real hostnames with A/AAAA, never IP literals, never CNAMEs.
Trailing dots matter in zone files: example.com without one becomes example.com.example.com.
CNAME is not an HTTP redirect, the client keeps the original name for Host headers and TLS.
is dead; audit a zone by querying each type you care about, or read the zone at its source.


Part 8. Ttls And Caching.

TTLs and Caching.
Every DNS answer ships with an expiry date, and a dozen strangers between you and the truth are all allowed to serve leftovers until it passes.

Tier: 4/10 Cache Rules Everything Lesson handle:

Intuition.

Think back to the phone book (Rung 1). A real phone book is printed once a year, then copied onto everyone's shelf. When you move house, the phone book doesn't update, everyone keeps calling your old number until their copy is replaced. DNS works the same way, except every single answer carries its own tiny expiration sticker: "this fact is good for 300 seconds" or "this fact is good for 24 hours." That sticker is the TTL, time to live.

Why does DNS bother with this? Because the alternative is unbearable. In Rung 2 you walked the full resolution path: stub becomes recursive becomes root becomes TLD becomes authoritative. That walk costs multiple network round trips. If every one of the billions of lookups per second on the internet did the full walk, the root and TLD servers would melt, and every page load would pay tens to hundreds of milliseconds of DNS tax before a single byte of HTTP moved. Caching is the reason DNS scales at all: almost every answer you receive in real life comes from somebody's cache, not from the authoritative server.

The price of that scale is eventual consistency. When you change a record, you are not "pushing an update" to the world, nothing in DNS pushes to caches. You are merely changing the answer the authoritative server will give the next time someone asks it. Every cache in the world that already holds the old answer is fully entitled, by the protocol, to keep serving it until the old answer's TTL runs out. That's why the single most common DNS complaint in every ops channel ever is:
"I changed the record twenty minutes ago and it still points at the old server."

That's not a bug. That's DNS working exactly as designed. This lesson is about internalizing that design so deeply that you plan around it instead of being surprised by it, and about the sneaky extra layers (browsers, operating systems, language runtimes, connection pools) that cache DNS answers on top of the caches the protocol knows about.

There's also a mirror image mechanism most people don't know exists: DNS caches remember failures too. "That name does not exist" (NXDOMAIN) is itself a cacheable fact, with its own TTL, governed by its own rules (negative caching, RFC 2308). Create a brand new record, test it too early, get NXDOMAIN, and now your own resolver will keep telling you the name doesn't exist for a while even though it does now. If you've ever created a record and then "broken it worse" by testing it, this is what happened to you.

What's actually happening.

The TTL is part of the record.

Every resource record in a zone carries a TTL, set by the zone's operator. In zone file syntax it's the number after the name (or inherited from a $TTL default at the top of the file):

The means: any cache that receives this answer may store it and serve it to others for up to 300 seconds without asking again. The TTL travels with the answer in the DNS response. Crucially, a well behaved cache counts the TTL down: if a recursive resolver fetched the record 200 seconds ago, and your stub asks now, the resolver hands you the answer with a remaining TTL of 100, not a fresh 300. (This is exactly how dig lets you spot a cached answer, run the same query twice and watch the TTL number shrink between runs. A TTL that snaps back to the full value means the cache just refreshed from upstream.)

Two protocol details worth knowing:
TTLs apply to the whole RRset. All records of the same name and type (say, four A records for www.example.com) form one RRset and are cached and expired as a unit, with one TTL. You can't give one address in the set a shorter fuse than its siblings.
CNAME chains multiply the moving parts. If www.example.com is a CNAME to, the CNAME record has one TTL and the target's A record has another, often set by a different organization. The effective staleness of the final answer is governed by both.

The layers, from your code outward.

Here is the part that separates people who "know DNS has caching" from people who can actually debug it: there is not one cache. There is a stack of caches, and each layer obeys (or ignores) the TTL according to its own rules.

The takeaway: your request passes through up to five caching layers before reaching the truth, and the layers closest to your code are the least likely to honor the TTL.

Walk the layers:

1. Application runtimes and libraries. The most dangerous layer, because it's invisible and often TTL oblivious. The classic example: the Java virtual machine historically cached successful DNS lookups forever by default when a security manager was enabled, and for a small number of seconds otherwise, configurable via the networkaddress.cache.ttl security property. A long running JVM service that resolved your database hostname at startup could keep using that IP for the life of the process, no matter what you did to the record. Other runtimes have their own quirks; and independent of DNS entirely, connection pools and keep alive connections pin the already resolved IP: an open TCP connection never re resolves. You can set every TTL to 1 second and a service holding a warm connection pool to the old IP will happily keep using it until the connections die. This is why "we flipped DNS for the failover but half the traffic never moved" is such a common postmortem line.

2. The browser. Browsers keep their own short lived DNS cache (typically on the order of seconds to a minute, deliberately short) plus things that behave like DNS caching: open keep alive connections, and speculative pre resolution. When a user says "it works in Chrome but not curl" or vice versa, divergence between the browser's cache and the OS cache is a frequent cause.

3. The OS stub resolver cache. Windows runs a system DNS Client cache ( to inspect, to clear). Modern Linux distributions commonly run; macOS has mDNSResponder. These generally honor TTLs. This is the layer people flush when they say "flush your DNS", useful, but note it's only one layer of five.

4. The recursive resolver. The big one. This is the shared cache serving your whole ISP, office, or everyone using a public resolver. It honors TTLs, mostly. Two caveats that matter operationally: many resolvers clamp TTLs, enforcing a maximum (so your 7 day TTL might be treated as, say, 1 day) and sometimes a minimum (so your 5 second TTL might be rounded up), to protect their own cache efficiency. And because large resolver services run many independent cache nodes behind one anycast IP, two consecutive queries from you can hit two different caches with different amounts of TTL remaining, which is why answers sometimes appear to "flap" between old and new during a change.

5. The authoritative server. The source of truth. It doesn't cache, it answers from the zone. When you edit a record at your DNS host, this is the only place the change lands immediately. Everything above it decays toward the new truth at TTL speed.
Common misconception: "DNS propagation takes 24 48 hours." There is no such thing as propagation in DNS, no process walks the internet distributing your update. What exists is expiry: every cache holding the old answer serves it until that answer's TTL runs out, then fetches the new one on the next miss. The worst case time for the world to converge is (roughly) the old record's TTL, plus resolver clamping, plus TTL ignoring runtimes. The "48 hours" folklore comes from the one case where it's sort of true, changing NS delegation at a registry, where the parent's NS TTLs (often two days at TLDs) and registry publishing schedules dominate. For an ordinary A record change with a 300 second TTL, world convergence in minutes is normal.

The life of a cached answer.

The takeaway: a cache entry is either fresh (served without asking), expired (re fetched on next demand), or a cached failure, and cached failures block you from seeing a record you just created.

Note what's not in that diagram: no "push," no "invalidate from origin." Expiry is purely local and lazy, an entry isn't even re fetched at expiry, only on the next query after expiry.

Negative caching: remembering what doesn't exist.

When the authoritative server answers "no such name" (NXDOMAIN) or "the name exists but has no records of that type" (NODATA), resolvers cache that too. They must, otherwise every typo'd hostname and every misconfigured app hammering a nonexistent name would send the full query load straight through to authoritative servers, and (as Rung 9 will show) systems like Kubernetes generate enormous volumes of queries for names that don't exist.

How long is a "no" remembered? RFC 2308 defines it: the negative cache TTL is the lesser of the SOA record's MINIMUM field and the SOA record's own TTL, and the authoritative server includes the SOA in the authority section of the negative response so the resolver knows the number. That MINIMUM field (the last number in the SOA) originally meant "default TTL for all records in the zone"; RFC 2308 repurposed it to mean "how long to cache negative answers." Many zones ship with defaults like 3600 (an hour) or more.

The operational trap, concretely: you're about to launch api.newproduct.example.com. An engineer tests it before the record is created, NXDOMAIN, cached by the office resolver for the full negative TTL. You then create the record. The authoritative server now answers correctly, proves it, but the office resolver keeps saying NXDOMAIN until its cached "no" expires. From the inside this looks exactly like "the record didn't take," and the instinctive response (test it again!) just confirms the cached lie. If your SOA MINIMUM is an hour, that's an hour of self inflicted confusion.

Rule of thumb that falls out of this: never query a name you're about to create through a shared resolver. Query the authoritative server directly (Rung 6 shows the syntax) or just wait until the record exists.

Choosing TTLs: the actual tradeoff.

TTL choice is a dial between two costs:

That last row deserves emphasis because it's the one people forget: caches are a buffer against your own DNS provider's outage. If all your TTLs are 30 seconds and your authoritative provider has a bad hour, the whole world forgets your addresses within 30 seconds of the outage starting. With a 24 hour TTL, most users coast through on cached answers and barely notice. Aggressively short TTLs everywhere trade away this shock absorber, and note the asymmetry hiding in the table: a long TTL makes your mistakes long lived too. Publishing a wrong record with a 24 hour TTL is one of the classic self inflicted outage shapes (Rung 10), because there is no recall button.

Reasonable defaults in practice: stable records that rarely change (MX, NS, TXT verification records) run long, an hour to a day. Records that participate in failover or frequent deploys run short, 60 300 seconds. Records behind a health checked traffic management layer (where the DNS provider itself swaps answers on failure) are typically very short, 30 60 seconds, because fast convergence is the feature.

The workflow (copy this).

The zero downtime record migration. This is the canonical TTL exercise, moving www.example.com from old IP to new IP without an interruption window. The whole trick is: lower the TTL long before you change the value.

The takeaway: the wait in step 3 is the step everyone skips, lowering a TTL does nothing for caches that already hold the old, long TTL answer; you must outwait the old TTL before the change becomes fast.

Narrated:
Measure first. and note the TTL in the answer. Query the authoritative server directly  to see the configured TTL rather than a counted down cached remainder.
Lower the TTL without touching the value. This is a safe, invisible change, same answer, shorter sticker.
Wait out the old TTL. If the old TTL was 3600, caches populated a second before your TTL change will serve the 3600 second version for up to an hour. Only after that hour is the whole world holding short TTL copies. (Being generous, waiting a few multiples, or a day for a critical migration, costs nothing and absorbs resolver clamping.)
Stand up the new destination fully, serving, tested by IP directly, TLS certificates valid for the name.
Flip the value. Now convergence happens at new TTL speed: minutes, not hours.
Verify from multiple vantage points, your own resolver, a couple of public resolvers, and the authoritative server. Expect brief flapping as different resolver cache nodes expire at different moments. The real signal is traffic: watch the old server's access logs drain.
Raise the TTL back once you're confident, to reclaim cache efficiency and outage buffering.
Keep the old server alive well past "zero DNS reasons for traffic to arrive." The stragglers still hitting it are your TTL ignoring layers: un restarted JVMs, warm connection pools, someone's hardcoded IP. Decommissioning early converts those from "silent tech debt" into "outage."

The same lower wait change raise shape applies to bigger moves (changing NS records to a new DNS provider), with the added wrinkle that the parent zone's NS TTLs, which you don't control and which are often long, dominate the timeline.

Produce the artifact.

Do this now, on any machine with dig (macOS/Linux, or nslookup/ equivalents on Windows). You will produce a short cache layer observation log, a text file proving you can see TTL countdown, layer divergence, and negative caching with your own eyes.
Watch a TTL count down. Pick a real domain you don't control (your own site, or any well known one). Run twice, 20 seconds apart, against your default resolver. Record both TTL values. If the second is smaller, you caught the recursive resolver counting down a cached entry. If it reset upward, you caught a cache miss/refresh (or landed on a different cache node, note that too, it's a real phenomenon).
Compare cached vs authoritative. Find the domain's nameservers, then query one directly. Record the TTL. This is the configured TTL, full, never counted down, because authoritative servers answer from the zone, not a cache. Write one sentence: how much of the configured TTL had your resolver's copy already burned?
Catch a negative cache in the act. Query a name that doesn't exist: (any gibberish label). Look at the AUTHORITY section of the NXDOMAIN response, you'll see the zone's SOA record attached, exactly as RFC 2308 requires. Record the SOA's last field (MINIMUM) and the SOA's TTL in that response; the smaller of the two is how long your resolver will remember this "no."
Write the log. Five to ten lines: the three observations, the numbers you saw, and one sentence each on what they demonstrate. If any observation didn't match prediction (TTL reset instead of counting down, for instance), write your best explanation, anomalies here are usually multi node resolver caches, and recognizing that is the lesson.

You're done when your log demonstrates all three phenomena and you can explain each in one sentence without looking anything up.

Pitfalls.
Treating "propagation" as a thing you wait for rather than a thing you schedule. Convergence time = old TTL, and you control the old TTL, if you lowered it in advance. Lowering the TTL at the same moment you change the value achieves nothing; the caches holding the long TTL answer never saw your new TTL.
Testing a not yet created name through your normal resolver. You seed a negative cache entry that then hides the record after you create it. Test against the authoritative server, or don't test early.
Assuming flushing your OS cache fixed it for everyone. You flushed one layer on one machine. The recursive resolver your whole office shares still holds the old answer, as do every resolver worldwide with an unexpired copy.
Forgetting the TTL oblivious layers. JVM style runtime caches, singleton HTTP clients that resolve once, connection pools, and keep alive connections all outlive TTL expiry. DNS based failover plans that don't account for "clients that never re resolve" fail in exactly the emergency they were designed for. The fix lives in the application layer (bounded connection lifetimes, runtime cache TTL settings), not in DNS.
Setting every TTL to 60 seconds "to be safe." You've traded away the cache buffer that keeps your names resolving during an authoritative DNS outage, multiplied your authoritative query bill, and gained nothing for records that change twice a year.
Believing a resolver must honor your TTL exactly. Clamping is common at both ends. Design migrations to tolerate a resolver that stretches your 60 second TTL to several minutes.
Decommissioning the old endpoint as soon as dig looks right everywhere. dig shows you DNS truth, not connection truth. Drain by observing traffic, not by observing records.

Terms used.
TTL (time to live), per RRset expiry, in seconds, attached to every DNS answer; the maximum time a cache may serve it without re asking.
RRset, all records sharing a name and type, cached and expired as one unit with one TTL.
Stub resolver, the minimal DNS client in your OS (Rung 2); typically fronted by a small OS level cache.
Recursive resolver, the shared server that does the full resolution walk and holds the big cache (Rung 2).
Authoritative server, the server that hosts the zone and answers from configured data, not cache; the source of truth (Rung 2, deepened in Rung 5).
NXDOMAIN, response code meaning "this name does not exist."
NODATA, the name exists but has no records of the queried type (technically NOERROR with an empty answer).
Negative caching, caching NXDOMAIN/NODATA answers, per RFC 2308.
SOA MINIMUM, the last numeric field of the SOA record; per RFC 2308, combined with the SOA's own TTL (take the lesser) it sets the negative cache duration for the zone.
TTL clamping, a resolver enforcing its own minimum and/or maximum on TTLs it caches, overriding the published value.
Convergence, the process of world caches expiring old answers and picking up the new one; what people misname "propagation."

Going deeper.
RFC 1034 §5 and RFC 1035, the original caching model: TTLs, counting down, answering from cache.
RFC 2308, "Negative Caching of DNS Queries", short and readable; the definitive word on NXDOMAIN caching and the repurposed SOA MINIMUM field.
Liu & Albitz, DNS and BIND, the chapters on zone data and TTL selection give the operator's eye view of TTL strategy.
Rung 6 (dig Detective) builds the tooling to interrogate each cache layer directly, to bypass caches entirely is the key move this lesson kept gesturing at.
Rung 9 (DNS in Kubernetes) shows negative caching at industrial scale: search domain expansion means clusters generate floods of NXDOMAIN answers, and negative caching is what keeps that survivable.
Rung 10 (Outage Anatomy) revisits TTL strategy as an availability decision: TTLs as blast radius control and as the shock absorber during authoritative outages.
For the runtime cache rabbit hole, read your own platform's documentation on DNS caching (for JVM services: the networkaddress.cache.ttl security property) and your HTTP client's connection pool lifetime settings.

Check yourself.
You change an A record whose TTL was 3600 seconds. Roughly how long until essentially all resolvers worldwide return the new value, and why can't it happen faster?
Name the five caching layers between application code and the authoritative server, and identify which are most likely to ignore TTLs entirely.
What determines how long a resolver caches an NXDOMAIN answer, and which RFC defines it?
Why does querying a name before creating its record make the record appear broken after you create it?
Your team proposes setting all TTLs to 30 seconds so that any future change is fast. Give two concrete costs of this policy.

Answers
Up to 3600 seconds (one old TTL) after the change, because caches that fetched the old answer just before your change may legally serve it until their copy's TTL expires, nothing pushes updates to caches; they only expire. (Resolver clamping and TTL ignoring runtimes can stretch the tail further.)
Application runtime/library caches (and connection pools), browser cache, OS stub resolver cache, recursive resolver cache, then the authoritative server (which doesn't cache, it's the truth). The layers nearest the code, runtime caches and connection pools/keep alive connections, are the most likely to ignore TTLs, since they may resolve once and hold the result or the connection indefinitely.
RFC 2308: the negative cache TTL is the lesser of the zone's SOA MINIMUM field and the TTL of the SOA record itself, delivered in the authority section of the negative response.
The early query returns NXDOMAIN, which the resolver caches for the zone's negative TTL. After you create the record, the authoritative server answers correctly, but your resolver keeps serving the cached "does not exist" until the negative entry expires, so the record looks broken from behind that resolver.
Any two of: you lose the cache buffer that keeps names resolving during an authoritative DNS outage (caches drain within 30 seconds of the outage starting); query load and cost on authoritative servers rises sharply; users pay more full resolution latency; and resolvers may clamp such short TTLs upward anyway, so you don't even reliably get the fast convergence you paid for.

TL;DR.
Every DNS answer carries a TTL; caches may serve it until the TTL expires, and well behaved caches count it down.
Nothing pushes DNS updates, "propagation" is really expiry: worst case convergence ≈ the old record's TTL.
Five layers cache between your code and the truth: runtime/library, browser, OS stub, recursive resolver, then the authoritative server (truth, no cache).
The layers closest to your code (JVM style runtime caches, connection pools, keep alive connections) are the most likely to ignore TTLs entirely, DNS failover plans must account for clients that never re resolve.
Resolvers may clamp your TTLs to their own min/max; multi node resolver caches make answers flap during changes.
Failures are cached too: NXDOMAIN/NODATA are remembered for min(SOA MINIMUM, SOA TTL) per RFC 2308, never test a name before creating it, except directly against the authoritative server.
Migration playbook: lower TTL first becomes wait out the old TTL becomes change the value becomes verify by draining traffic, not by dig becomes raise TTL back becomes decommission late.
TTL choice is a dial: long = cache efficiency + outage buffering + slow changes and long lived mistakes; short = fast changes + higher load and no shock absorber.
Flushing your local cache fixes one layer on one machine; the world's resolvers converge on their own schedule.


Part 9. Zones And Delegation.

Zones and Delegation.
The DNS tree is stitched together from independently run zones, and the NS record handoffs between them are where names quietly half break.

Tier: 5/10 Zones and Handoffs Lesson handle:

Intuition.

Nobody runs the internet's phone book. That's the trick that makes DNS scale, and it's the trick this rung is about.

Imagine the phone book as a giant tree of names, root at the top. If one organization had to maintain the whole tree, every hostname of every company on Earth, the system would have collapsed decades ago (this is literally why the pre DNS HOSTS.TXT file died: one flat file, centrally edited, copied everywhere). Instead, DNS carves the tree into zones: contiguous chunks of the tree, each administered by exactly one party. The root zone is one chunk. com is another. example.com is another. Maybe engineering.example.com is a fourth, run by a different team.

The stitching between chunks is delegation. A parent zone doesn't know the answers for its children, it only knows who to ask next. The com zone doesn't contain the A record for www.example.com; it contains a signpost saying "for anything under example.com, go talk to these nameservers." That signpost is a set of NS records, and the act of planting it is the handoff.

This buys DNS two superpowers:
Distributed administration. You edit your zone; Verisign edits com; ICANN's processes govern the root. Nobody coordinates with anybody for day to day changes.
Distributed load. Queries fan out across millions of authoritative servers instead of hammering one database.

And it introduces DNS's most characteristic failure class: the handoff that points at a server that doesn't answer, answers wrong, or answers for a zone it no longer serves. When resolution "sort of works", some users resolve, some don't, and it changes hour to hour, the smart money is on a broken handoff, not a broken record.

The Rung 2 resolution walk you already know is delegation, viewed from the client side. This rung is the same structure viewed from the operator side: who owns each chunk, what the handoff physically consists of, and how the machinery inside one zone (SOA, primaries, secondaries, transfers) keeps multiple servers telling the same story.

What's actually happening.

Zones vs domains, they are not the same word.

A domain is a subtree of the namespace. The domain example.com is example.com itself plus everything under it, forever downward: www.example.com, db.internal.example.com, all of it.

A zone is the portion of that subtree that one administrative entity actually holds the data for, the domain minus whatever has been delegated away.

If example.com delegates engineering.example.com to another set of nameservers, then:
The domain example.com still includes engineering.example.com (namespace wise, it's under it).
The zone example.com does not contain engineering.example.com's records. It contains only a cut point: the NS records that hand off.

Every arrow labeled "NS delegation" is a zone boundary, the shaded regions are separately administered zones, and the domain example.com spans two of them.

RFC 1034 calls the delegation points "zone cuts." Above the cut, the parent holds only NS records for the child. Below the cut, the child holds everything, including its own copy of those same NS records. Yes, the NS records exist in two places (parent and child), and yes, they can disagree. Hold that thought; it's a pitfall.
Common misconception: "I bought example.com, so there's a zone file somewhere with my domain in it and that's the whole story." What you actually acquired is a delegation: the com zone now contains NS records pointing at nameservers you (or your DNS host) control. Your zone data lives entirely on those nameservers. The registry never sees your A records; it only knows which servers to point at. This is why "the registrar" and "the DNS host" can be, and often are, completely different companies, and why confusing them extends outages.

The handoff, mechanically: NS records and glue.

A delegation is, concretely, a few NS records in the parent zone:

When a recursive resolver asks a com server for www.example.com, the com server doesn't answer the question. It replies with a referral: "not mine, here are the nameservers for example.com." The resolver then queries one of those. That's the walk from Rung 2; the NS records are the signposts that make it possible.

Notice this response is non authoritative in a specific sense: the parent is authoritative for the existence of the delegation, but the child's own NS RRset (served from the child zone, with the aa flag set) is the authoritative one. Resolvers generally prefer the child's copy once they've seen it.

Glue records solve a chicken and egg problem that falls out of this design. Suppose the delegation is:

The nameservers for example.com are inside example.com. To resolve ns1.example.com you'd need to ask the example.com nameservers. whose address you can't get without resolving ns1.example.com. Deadlock.

The fix: the parent zone carries the nameservers' A/AAAA records alongside the NS records, served in the ADDITIONAL section of the referral. These address records are glue, data that isn't really the parent's to own, included purely to break the loop:

Glue is only required when the nameserver names are inside the zone being delegated (in bailiwick). If your nameservers are ns1.dnshost.net, there's no loop, resolvers can resolve dnshost.net independently, and no glue is needed.

The operational sting: glue lives at the registry and is updated through your registrar, separately from your zone file. If you renumber ns1.example.com in your zone but forget to update the glue at the registrar, resolvers keep receiving the old address in referrals. Some will chase the stale glue to a dead server; behavior varies by resolver, so the breakage is partial and maddeningly inconsistent.

Registrant, registrar, registry, DNS host, four hats.

Delegation only makes sense once you can name who holds each end of it. For a typical example.com:

One company can wear two or three hats (Cloudflare famously wears registrar + DNS host), which hides the seams, until you migrate one function and not the others. The classic incident shape: someone changes nameservers at the registrar without first loading the zone at the new DNS host, and the domain delegates into a void. Or the registrar account lapses/gets hijacked, and no amount of fixing your zone file helps, because the parent's signpost now points elsewhere. Know which hat controls which lever before the outage, not during.

SOA: the zone's control block, decoded.

Every zone starts with exactly one SOA (Start of Authority) record at its apex. It looks arcane; it's actually the configuration block for how the zone replicates and how its absence of data gets cached.

Field by field:
MNAME (ns1.example.com.), the primary nameserver's name. Also where dynamic DNS updates are sent, when those are in play.
RNAME (hostmaster.example.com.), the responsible party's email, with the replaced by a dot. So this means. (A first dot in the local part is escaped; nobody enjoys this encoding.)
Serial, the zone's version number. Secondaries compare serials to decide whether to pull a fresh copy: higher serial means "newer, transfer it." The convention YYYYMMDDnn (date + revision) is common and useful for humans, but any number that increases works. Two rules matter: it must go up when the zone changes, and if it doesn't, secondaries silently keep serving the old data. Serial arithmetic wraps (RFC 1982), so "went backwards" is recoverable but ugly, avoid it.
Refresh, how often (seconds) a secondary checks the primary's serial. Here: every 2 hours.
Retry, if that check fails, how long before retrying. Here: 15 minutes.
Expire, if the secondary cannot reach the primary at all for this long, it must stop answering for the zone entirely, on the theory that data this stale is worse than no data. Here: 14 days. Set this long, a primary being down for a week shouldn't take the zone dark.
Minimum, historically the default TTL for all records; redefined by RFC 2308 as the negative caching TTL: how long resolvers may cache an NXDOMAIN or no data answer for this zone. (You met this in Rung 4, this is where that number physically lives.) Here: 5 minutes.

The NOTIFY mechanism (RFC 1996) makes refresh mostly a backstop in modern setups: the primary proactively pings secondaries when the zone changes, and they pull immediately instead of waiting out the refresh timer.

Primaries, secondaries, and AXFR.

The NS records for a zone list several servers, and all of them must give identical, authoritative answers. Behind the curtain there's an asymmetry:
The primary (historically "master") holds the editable source of truth, a zone file on disk, a database, an API driven store.
Secondaries ("slaves" in older docs; the terminology has shifted) hold read only copies obtained by zone transfer.

AXFR is the full zone transfer: the secondary connects over TCP and receives every record in the zone, bracketed by the SOA at start and end. IXFR (RFC 1995) is the incremental version, just the diff since the secondary's serial, which matters for large or rapidly changing zones.

The replication loop:

Secondaries stay current via serial compare then transfer, which is why a forgotten serial bump means your secondaries serve stale answers indefinitely while the primary serves fresh ones.

That split brain, primary updated, secondaries not, is a signature failure: some resolvers happen to hit the primary and see the new record, others hit a secondary and see the old one. "It works for me and not for you" with no cache involved at all.

Two more operational notes:
Lock down AXFR. An open zone transfer hands any stranger your complete internal inventory, every hostname in the zone. Production servers restrict transfers to known secondary IPs and/or authenticate them with TSIG (a shared secret signature on the transfer).
Managed DNS blurs the picture. On Route 53 or Cloudflare you never see a primary or an AXFR; the provider replicates internally and every listed nameserver is equally authoritative from your point of view. The SOA is still there and its minimum field still governs negative caching, but serial/refresh/retry become provider managed details. The model still matters when you run BIND/NSD/Knot yourself, use a hidden primary setup (your primary is unpublished; only provider secondaries appear in NS records), or debug someone else's infrastructure.

Lame delegation: the half broken handoff.

A lame delegation is a parent NS record pointing at a server that does not give an authoritative answer for the zone, it's down, it's a server that was decommissioned, it answers but without the aa flag, or it never had the zone configured at all.

How it happens in real life:
You migrated DNS hosts and updated three of four NS records at the registrar.
A secondary hit its SOA expire time (primary was unreachable too long) and stopped serving the zone.
The zone was removed from a server that's still listed in the delegation.
Typo in a nameserver hostname at the registrar.

Why it's insidious: resolvers pick among the delegated nameservers (roughly favoring the fastest to respond, with retries against the others), so a zone with one lame server out of four mostly works, resolution succeeds most of the time, fails or slows down some of the time, and the pattern shifts with resolver, geography, and luck. It can sit unnoticed for months as a latent halving of your redundancy, then become a full outage the day the remaining good server has a bad afternoon.

The parent/child NS mismatch mentioned earlier is the sibling disease: registrar says, your zone's own NS RRset says. Resolvers may follow either depending on what they've cached and which copy they trust at the moment. Symptoms: intermittent, resolver dependent, cache entangled. The cure is boring: keep the NS set identical in both places, always.

The workflow (copy this).

The delegation health check. Run this whenever you take over a domain, finish a DNS migration, or see intermittent resolution weirdness. (Full dig fluency is Rung 6; here you only need, which aims the question at a specific server, and, which asks for that server's own knowledge only.)

1. Ask the parent who it delegates to.

(For a name, any host is a parent server; for other TLDs, first find them with.) You'll get a referral: the AUTHORITY section lists the NS records the registry has on file, and the ADDITIONAL section shows any glue. Write this list down, it is the ground truth of your delegation.

2. Ask the child the same question.

against each server from step 1. Check: the answer arrives, the aa (authoritative answer) flag is set in the header, and the NS RRset matches the parent's list exactly.
No response / refused / missing aa becomes that server is lame. Fix the server or remove it from the delegation.
NS sets differ between parent and child becomes update whichever side is wrong until they're identical (usually the registrar side is the stale one after a migration).

3. Verify every listed server gives the same answers.

Same records, same values, from all of them. Divergence with no caches involved means replication is broken, go to step 4.

4. Compare serials across all servers.

All serials should match (transient skew during a propagation window is fine; persistent skew is not). A secondary stuck on an old serial means NOTIFY/transfer is failing, check reachability from secondary to primary, transfer ACLs/TSIG, and whether someone edited the zone without bumping the serial.

5. Check the glue, if your nameservers are in bailiwick.

Compare the glue addresses in the parent's ADDITIONAL section (step 1) against the real A/AAAA records in your zone. Mismatch becomes fix the glue via the registrar.

6. Confirm transfers are locked down.

from a machine that is not an authorized secondary. You want this to fail. If your whole zone scrolls past, tighten before someone else runs the same command.

Produce the artifact.

Run the six step health check above against a real domain, one you own, or any public domain if you don't, and produce a short delegation audit in your notes with exactly these sections:
Delegation table: each nameserver from the parent's referral, with three columns, responds? / aa flag? / NS set matches parent? Verdict per server: healthy or lame.
Glue status: in bailiwick or not; if in bailiwick, glue addresses vs zone addresses, match or mismatch.
Serial roll call: the SOA serial from every listed server, plus the decoded SOA timers in human units (refresh 2h, retry 15m, expire 14d, negative TTL 5m, whatever yours say) and one sentence on whether expire and minimum are sane for this zone.
AXFR probe result: open or refused.
One line hat map: who is the registry, the registrar, and the DNS host for this domain, and which control panel you'd log into to change the NS records vs the A records.

If you audit a well run public domain, expect all green, that's fine; the artifact is the habit of checking, and the hat map alone has saved real engineers real hours at 3 a.m.

Pitfalls.
Editing the zone without bumping the serial (hand managed zones). The primary serves new data, secondaries never pull it, and you get resolver dependent split brain with zero caches involved. Managed providers bump it for you; BIND by hand does not.
Fixing A records when the problem is the delegation. If the parent's NS records point at the wrong servers, no edit to your zone file can help, resolvers never arrive at your servers. Always establish which zone the broken thing lives in (yours, or the parent's pointer to yours) before touching records.
Forgetting glue on a nameserver renumber. Zone updated, registrar glue stale, referrals still carry the old IP. Partial, resolver dependent breakage. Glue is registrar side data; treat "renumber ns1" as a two system change.
Parent and child NS sets drifting apart after a migration. Keep them byte identical, and remember the parent's NS TTLs are typically long (two days for ), so delegations changes linger in caches far longer than your record TTLs suggest.
Confusing registrar and DNS host mid incident. Screaming at the DNS host's support while the actual problem is a lapsed registrar account (or vice versa) is a time honored way to double an outage. Build the hat map in peacetime.
Leaving AXFR open. Free reconnaissance for attackers: your full host inventory in one query.
Setting SOA expire short "to be safe." Backwards: a short expire means a primary outage takes your secondaries down too, converting a maintenance problem into a total outage. Long expire is the resilient choice.
Delegating a subdomain and forgetting it exists. engineering.example.com delegated years ago to servers now decommissioned, or worse, to a cloud provider's nameservers where the zone was deleted and someone else can re create it (the "dangling delegation" takeover class). Audit your zone's NS records outbound, not just inbound.

Terms used.
Zone, a contiguous, singly administered portion of the DNS namespace; a domain minus its delegated away subtrees.
Zone cut, the boundary in the tree where a parent delegates a child zone; marked by NS records in the parent.
Delegation, the parent's NS records handing authority for a subtree to other nameservers.
Referral, a non answer response that redirects the asker toward the delegated nameservers.
Glue record, A/AAAA records for in bailiwick nameservers, carried by the parent to break the resolve the resolver loop.
In bailiwick, a nameserver whose own name falls inside the zone it serves (e.g. ns1.example.com serving example.com).
SOA, the apex record holding the zone's serial, replication timers (refresh/retry/expire), and negative caching TTL (minimum).
Serial, the zone's version number; secondaries transfer only when the primary's serial exceeds theirs.
Primary / secondary, the writable source of truth server vs read only replicas fed by zone transfer.
AXFR / IXFR, full vs incremental zone transfer, over TCP.
NOTIFY, the primary's "zone changed, come pull" ping to secondaries (RFC 1996).
TSIG, shared secret transaction signatures, commonly used to authenticate zone transfers.
Lame delegation, an NS record pointing at a server that doesn't answer authoritatively for the zone.
Registry / registrar / registrant, the TLD zone operator / your commercial interface to it / you.
Hidden primary, a primary kept out of the NS set; only its secondaries are published.

Going deeper.
RFC 1034 §4.2 ("Administrative considerations" and zone structure), the original statement of zones, cuts, and delegation; short and surprisingly readable.
RFC 2308, negative caching; the redefinition of the SOA minimum field.
RFC 1996 (NOTIFY) and RFC 1995 (IXFR), how replication got fast.
Liu & Albitz, DNS and BIND, chapters on zone data, subdomain delegation, and parenting; the canonical operator's treatment of everything in this rung.
Next rungs use this material directly: Rung 6 turns the health check into full dig fluency ( walks the delegations for you); Rung 7's DNSSEC chain of trust rides exactly these zone cuts, the DS record is a delegation's cryptographic twin, and it lives in the parent just like NS records do.

Check yourself.
example.com delegates shop.example.com to another team. Which zone holds the A record for www.shop.example.com, and what does the example.com zone hold concerning shop.example.com?
When is glue required for a delegation, and what specific loop does it break?
Name the five numeric SOA fields and, for each, the failure you'd expect if it's badly set (serial not bumped; expire too short; minimum very long).
Your record change is live on ns1 but users intermittently get the old value, and you've ruled out resolver caching. Give two delegation/replication layer explanations and the dig checks that distinguish them.
You need to change your domain's nameservers, and separately need to change an A record. For each change: registry, registrar, or DNS host, whose system do you touch?

Answers
The A record lives in the shop.example.com zone (data below a zone cut belongs to the child). The example.com zone holds only the delegation: NS records for shop.example.com (plus glue if those nameservers are in bailiwick).
Glue is required when the delegated zone's nameservers are named inside that zone (in bailiwick, e.g. ns1.example.com serving example.com). It breaks the circular dependency where resolving the nameserver's address would require asking the very nameservers you're trying to locate, the parent serves the addresses alongside the referral.
Serial (version; not bumped becomes secondaries never transfer, serve stale data), refresh (how often secondaries check the serial), retry (re check interval after a failed refresh), expire (too short becomes a primary outage makes secondaries stop answering, total zone outage), minimum (negative cache TTL; very long becomes NXDOMAIN for a newly created record stays cached, the new name looks nonexistent long after you add it).
(a) Stale secondary: serial on ns2.n lower than ns1, check with; replication (NOTIFY/transfer) is broken or the serial wasn't bumped. (b) Lame or wrong delegation: the parent's NS set includes a server that isn't serving the zone (or points at an old host), check with vs querying each listed server for the aa flag and matching data. (Stale glue after a nameserver renumber is an acceptable third answer.)
Nameserver change: you submit it through the registrar, which pushes it into the registry's TLD zone, the registrar's control panel is what you touch. A record change: the DNS host's control panel (or your own primary's zone file), the registry/registrar never see it.

TL;DR.
A zone is a domain minus its delegated subtrees, one admin, one SOA; the tree is a patchwork of zones stitched by NS handoffs in each parent.
The parent holds only signposts (NS + glue), never the child's data; buying a domain means buying a delegation in the TLD zone.
Glue = nameserver addresses carried by the parent, needed only for in bailiwick nameservers; it's registrar side data and goes stale independently of your zone.
SOA fields: serial = version, refresh/retry = secondary polling, expire = how long secondaries survive without the primary (set it long), minimum = negative cache TTL.
Primary becomes secondaries replicate by serial compare then AXFR/IXFR, triggered by NOTIFY; no serial bump becomes split brain with zero caches involved.
Lame delegation = parent points at a server that doesn't answer authoritatively becomes intermittent, resolver dependent failures that hide for months.
Keep parent and child NS sets identical; remember parent NS TTLs are long, so delegation changes linger.
Four hats: registry (runs the TLD zone), registrar (your interface to it), DNS host (serves your zone), registrant (you). Map them before the outage.
Lock AXFR to known secondaries; an open transfer leaks your whole host inventory.
Debug order: is the record wrong in the zone, is replication stale, or is the handoff itself broken? Check the handoff with vs.


Part 10. Debugging With Dig.

Debugging with dig.
dig lets you impersonate every party in the resolution walk, ask any server directly, read the raw answer, and find out whether the record is wrong, a cache is stale, or the delegation is broken.

Tier: 6/10 dig Detective Lesson handle:

Intuition.

Everything below this rung was anatomy: the resolution walk (Rung 2), the record types (Rung 3), the caches with expiry dates (Rung 4), the chain of delegations (Rung 5). This rung is the stethoscope.

Here's the core insight that makes DNS debugging tractable: every party in the resolution walk speaks the same protocol, and dig lets you talk to any of them directly. When you type a hostname into a browser, you're at the mercy of a chain of intermediaries, the browser cache, the OS stub resolver, your recursive resolver, and whatever it has cached. When something looks wrong, you can't tell from the browser which link in the chain is lying to you.

dig cuts through that. With you pick exactly which server answers. With you tell a server "answer only from what YOU know, don't go asking around." With you walk the entire delegation chain yourself, from root to authoritative, and watch every handoff. That's the "impersonate every party" superpower: you can ask the same question the recursive resolver would ask the TLD servers, or the question your laptop would ask the recursive, and compare the answers.

And that comparison is the whole game. DNS bugs come in three species:
The record is actually wrong, the authoritative server is serving bad data. You typo'd the zone file, the Terraform apply didn't happen, you edited the wrong provider's console.
A cache is stale, the authoritative data is right, but somebody in the middle is still serving leftovers within their TTL (or beyond it, for the badly behaved).
The delegation is broken, the chain of NS handoffs from Rung 5 points somewhere that doesn't answer, answers wrongly, or answers inconsistently.

dig's job is to tell you which species you're facing, because the fixes are completely different: fix the zone, wait/flush, or fix the parent's NS records. Guessing wrong wastes hours, you'll sit there "waiting for propagation" when the record was never right in the first place.

What's actually happening.

Anatomy of a dig response.

Run a plain query and you get four sections plus a header. This structure is straight out of RFC 1035, dig is showing you the actual DNS message format with almost no interpretation, which is exactly why it's the tool of record (nslookup historically massaged output; dig shows you the wire truth).

Read it top to bottom like a detective reads a witness statement:

The header line gives you status (the rcode) and the query id. Three statuses cover almost everything you'll see:

You'll occasionally meet REFUSED (the server declines to answer you, typically you asked an authoritative only server to recurse, or you're outside its allowed clients; a classic split horizon tell, coming in Rung 8) and FORMERR (malformed query, usually an EDNS compatibility issue).

The flags tell you who's talking and how:
qr, this is a response (always present in answers).
rd, recursion desired. Your client set this: "please do the full walk for me."
ra, recursion available. The server is a recursive resolver (or willing to act as one).
aa, authoritative answer. The server is asserting "this is MY zone, this is the truth, not a cached copy." This flag is the single most useful bit in DNS debugging: an answer with aa set came from the source; an answer without it came through at least one cache.
ad, authenticated data: the resolver DNSSEC validated this answer (Rung 7's territory).
tc, truncated; the answer didn't fit in UDP and dig will retry over TCP (Rung 2's fallback in action).

QUESTION echoes what you asked. Always glance at it, a shocking number of "DNS is broken" incidents are the debugger querying a typo'd name, and the question section is where you catch yourself.

ANSWER contains the records that directly answer the question, including CNAME chains: if you ask for the A record of a name that's a CNAME, you'll see the CNAME record followed by the A record it resolves to, in order. The second column is the remaining TTL, on a cached answer it counts down toward zero on successive queries, which is itself a diagnostic (a counting down TTL proves you're hitting a cache; a TTL that resets to the same value every query means you're hitting the authoritative, or a cache that just refreshed).

AUTHORITY contains NS records for the zone (or, on negative answers, the SOA record, which is where the negative caching TTL from Rung 4 rides along).

ADDITIONAL contains helper records the server volunteered, classically the A/AAAA addresses of nameservers named in AUTHORITY, glue, from Rung 5.

The footer tells you which server actually answered  and how long it took. When results confuse you, check first, you may not be talking to who you think you're talking to, especially on VPNs and systemd resolved machines where 127.0.0.53 is a local stub.

The five flags that make dig a debugger.

Plain asks your default recursive resolver and accepts whatever cache it has. These options turn it from a lookup tool into an instrument, print only the answer data, one per line. For scripting and quick checks. Never debug with it alone: it hides the status, the flags, and the sections, literally all the evidence., send the query to a specific server instead of your configured resolver. asks Google's public resolver; asks example.com's authoritative server directly. This is how you bypass every intermediary and interrogate whichever party you suspect., clear the rd flag: "answer only from your own cache or authority; do not go resolving on my behalf." Against a recursive resolver, this is a cache X ray, you see exactly what it has stored right now without causing it to fetch anything. Against an authoritative server, it's just polite (authoritatives shouldn't recurse anyway)., dig performs the full iterative walk itself: queries a root server, follows the referral to the TLD servers, follows that referral onward, until it reaches the authoritative answer. Every referral is printed. This shows you the resolution walk from Rung 2 in the flesh, cache free, and it's the definitive test for delegation problems. (Note: follows one path through the server sets; a broken server it happened not to pick can still lurk.), request DNSSEC records (RRSIGs) in the response. Preview for Rung 7; for now, know that pairing it with ("checking disabled") is how you test whether a SERVFAIL is DNSSEC's fault: if succeeds where plain dig SERVFAILs, validation is failing.

Two more that earn their keep: does a reverse (PTR) lookup without you hand building the name, and ANY is largely useless in modern debugging (many servers deliberately return minimal or synthetic answers to ANY queries, query specific types instead).

Who lies to you, and how each liar is caught.

Assemble the caching layers from Rung 4 with the tooling above and you get an interrogation strategy: every intermediary can serve you stale or wrong data, and each one is unmasked by a specific comparison.

Every arrow is a cache you can bypass; when you've bypassed them all and the answer is still wrong, stop blaming caches and fix the zone.

Note the second arrow: dig does not consult the OS stub cache, it builds and sends its own DNS packets. This causes a classic confusion: dig shows the new address, but the browser still hits the old one. That's not DNS misbehaving; it's the browser or OS cache that dig bypassed. ( on Windows, on systemd Linux, and a browser restart handle the local layers.)

One worked example, end to end.

The scenario: you migrated app.example.com from an old server (203.0.113.10) to a new one (203.0.113.99), updated the record in your DNS provider's console an hour ago, and a customer reports they're still hitting the old server. Species 1, 2, or 3?

Step 1, establish what YOUR resolver says.

Old address, no aa flag, TTL 1799 counting down from what was presumably 3600. So your recursive resolver has the old answer cached. But this alone doesn't prove it's just a cache problem, the cache could be faithfully reflecting a record you never actually changed.

Step 2, ask the authoritative servers directly. First find them (ask for NS at the zone), then query one:

aa flag set, new address. The source of truth is correct. Now you've proven this is species 2, a stale cache, the fix is "wait out the TTL" (up to 30 more minutes for your resolver), not another frantic console edit.

Step 3, check the other authoritative too.

Both agree. If ns2 had still shown the old address, that's a different bug entirely: zone transfer lag between primary and secondary (Rung 5's SOA serial/refresh machinery), and users would get old or new answers at random depending on which nameserver their resolver happened to ask. Always check more than one authoritative, split answers between authoritatives are a distinct and nasty failure mode.

Step 4, explain the customer. The customer's resolver (say, their ISP's) has its own independent cache with its own countdown. You can check what major public resolvers see without waiting for reports:

Different resolvers cached the record at different moments, so they expire at different moments. "Propagation" is not DNS pushing updates out, nothing is pushed anywhere. It's just millions of independent caches each waiting out their own timer. Once the last pre change cache entry expires, everyone converges.

The counterfactual, suppose Step 2 had returned the OLD address with aa set. Then no amount of waiting would ever fix it: the zone itself is wrong (species 1). Go find out why your change didn't land, wrong provider console, unsaved change, automation pointing at a different zone, or you edited a record that's shadowed by another (a CNAME at the same name, say). And if Step 2 had timed out or the NS records looked wrong, you'd escalate to to inspect the delegation (species 3):

prints the referral at each tier: root hands you servers, hands you the NS set it has on file for example.com, which is the parent's copy of the delegation, and can disagree with what the zone itself says. If the referral points at nameservers that no longer host your zone (a decommissioned provider, a lapsed account), resolvers following that referral get failures or stale data no matter how correct your real zone is. That's lame delegation from Rung 5, and only (or manually digging the parent with ) exposes it, because a plain recursive query hides the walk.

The debugging ladder.

Formalized, the workflow you just watched is a decision procedure:

One dig against the authoritative server sorts almost every incident into "fix the data," "wait out the cache," or "fix the delegation", three problems with three unrelated fixes.
Common misconception: "The change hasn't propagated yet" is treated as one diagnosis, but people say it in all three situations, and in two of them it's flatly wrong. If the authoritative server (the aa flagged answer) shows old data, there is nothing propagating: your change never took effect, and waiting is pure superstition. If the delegation is broken, waiting makes it worse as caches of the good data expire. "Propagation" is only the right story when the authoritative is correct and caches are counting down, and dig proves which case you're in within one minute. Never accept "wait for propagation" (yours or a provider's support script's) until you've personally seen the right answer with the aa flag set.

The fallbacks: nslookup and resolvectl.

You won't always have dig. On a bare Windows box, nslookup is what's there:

nslookup gives you answers and lets you pick the server, which covers most of the ladder, but it doesn't expose flags or sections cleanly and has no. One quirk worth knowing: it labels any non aa response "Non authoritative answer", that's your cached vs source signal, phrased confusingly.

On modern Linux with systemd resolved, resolves through the actual system machinery (respecting per interface DNS, search domains, and the local cache, things dig deliberately ignores), and shows which DNS servers each interface is really using. When dig and the system disagree, resolvectl is how you see the system's side of the story; clears it. PowerShell's plays the equivalent role on Windows and is considerably richer than nslookup.

The division of labor: dig for interrogating DNS itself, resolvectl/Resolve DnsName for interrogating your machine's view of DNS. Many "DNS bugs" are actually the machine using a resolver you didn't expect, a VPN pushed DNS server, a Docker embedded resolver, a corporate proxy, and no amount of digging at public servers reveals that.

The workflow (copy this).

The five minute interrogation, in order. Stop as soon as a step gives you a diagnosis.
Reproduce with full output., no. Record three things: status, presence/absence of aa, and the TTL on the answer. Confirm the QUESTION section says what you meant to ask.
Check who you're actually asking. Look at the line. If it's 127.0.0.53 or an address you don't recognize, run (or check VPN/Docker context) before trusting anything else.
Identify the authoritative servers. If you're unsure where the zone cut is, climbing up label by label, or just run and read the last referral.
Ask the source directly. and confirm the aa flag in the reply. Repeat against a second NS. This single step classifies the incident:
Wrong answer with aa becomes fix the zone data.
Right answer with aa, but wrong via your resolver becomes stale cache; go to step 6.
No answer / timeout / REFUSED becomes go to step 5.
Two authoritatives disagree becomes zone transfer problem; check the SOA serial on both.
Walk the delegation. Compare the NS set in the parent's referral against the NS set the zone publishes about itself. Mismatch or dead servers in the referral becomes fix at the registrar/parent.
Scope the staleness. Compare, and your own resolver. Cross check the remaining TTL to estimate time to convergence. Flush the layers you control (OS cache, browser); wait out the ones you don't.
For SERVFAIL specifically: retry with, success under fingers DNSSEC validation (Rung 7). Still failing becomes treat as step 5.

Produce the artifact.

Build a DNS incident worksheet you can actually run, pick any real domain you use (your own site, your employer's, example.com as control) and fill in every cell by running the commands. Save it; this becomes your 3 a.m. checklist and feeds directly into Rung 10's debugging doctrine.

Then break something on purpose if you control a zone: change an A record and re run the whole worksheet at T+0, T+5min, and T+TTL, watching the caches converge row by row. Nothing teaches TTL behavior like watching four resolvers disagree in a table you built.

Pitfalls.
Debugging with. It strips the status, flags, and sections, you literally cannot distinguish NXDOMAIN from NODATA from SERVFAIL. Full output while diagnosing; only for scripting.
Trusting a non aa answer as truth. Any answer without the aa flag passed through at least one cache. The whole point of the ladder is to get one aa flagged answer before drawing conclusions.
Confusing NXDOMAIN with NODATA. NXDOMAIN = the name doesn't exist at all. NOERROR with an empty ANSWER = the name exists but not with that record type (you have an A but asked for AAAA, say). Different bugs: a missing name vs a missing record type.
Forgetting dig bypasses the OS and browser caches. "dig shows the new IP but the app still hits the old one" usually isn't DNS at all, it's the browser cache, the OS stub cache, or (very commonly) a long lived application runtime that resolved once at startup and never again (Rung 4's worst offender). Restart the app before blaming the resolver.
Checking only one authoritative server. Primary and secondary can diverge (forgotten SOA serial bump, broken AXFR). Users see coin flip answers; you see "works for me." Query every NS in the set.
Believing the parent and child agree by default. The NS records in the parent (the referral) and the NS records in your zone are maintained in different places by different parties (registrar vs DNS host). shows the parent's version; shows the child's. Drift between them is a slow motion outage.
Reading SERVFAIL as "domain doesn't exist." SERVFAIL means the resolver failed to get an answer, delegation, reachability, or DNSSEC. NXDOMAIN is the only status that asserts nonexistence, and even that can be a stale negative cache entry (Rung 4).
Testing from only your own network. Split horizon setups (Rung 8 ahead) genuinely serve different answers by source; VPNs silently swap your resolver. When two engineers get different answers, first compare the line in both digs.

Terms used.
aa (authoritative answer), response header flag meaning the answering server hosts the zone and is asserting the truth, not relaying a cache.
rd / ra (recursion desired / available), flags marking a request for full resolution and the server's willingness to perform it.
ad / cd, DNSSEC flags: answer was validated / validation was deliberately disabled for this query.
tc (truncated), answer exceeded the UDP size; client should retry over TCP.
NOERROR / NXDOMAIN / SERVFAIL / REFUSED, response codes: success, name does not exist, resolution failed at the server, server declines to answer.
NODATA, informal term for NOERROR with an empty ANSWER section: name exists, requested type doesn't.
QUESTION / ANSWER / AUTHORITY / ADDITIONAL, the four sections of a DNS message: what was asked, the records answering it, the NS or SOA context, and volunteered helper records (glue)., dig mode that performs the iterative walk from the root itself, printing each referral., send the query with rd cleared, so a resolver answers only from cache/authority.
Lame delegation, the parent refers to a nameserver that doesn't actually answer authoritatively for the zone.
Referral, a non answer response containing NS records pointing at servers closer to the zone (Rung 2's "who would know?").
PTR / reverse lookup, mapping an IP back to a name via; builds the query for you.
resolvectl / Resolve DnsName / nslookup, tools that query through (or alongside) the operating system's resolver machinery, complementing dig's raw protocol view.

Going deeper.
RFC 1035 §4.1, the message format; dig's output is this structure, verbatim. Reading it once makes every dig response feel familiar.
RFC 2308, negative caching; explains why an NXDOMAIN you caused can outlive your fix.
Liu & Albitz, DNS and BIND, the troubleshooting chapter, the canonical treatment of nslookup/dig driven diagnosis and lame delegations., skim the query options section once; knowing, and exist pays off at odd moments.
Try on a DNSSEC signed domain with added, a preview of Rung 7's chain of trust rendered in real records.
Explore an online multi vantage checker (e.g., "DNS propagation checker" tools) after doing it manually with /, you'll understand exactly what they automate.

Check yourself.
Your dig response says but the ANSWER section is empty. What does that mean, and how is it different from NXDOMAIN?
A colleague says "I updated the record two hours ago, it just hasn't propagated." What single dig command settles whether waiting will actually help, and what do you look for in the output?
What does the aa flag tell you, and why does its absence matter when interpreting an answer?
You get SERVFAIL from your resolver. Name the three broad causes, and the one flag retry that isolates one of them.
Why can reveal a problem that never will, even with an empty cache?

Answers
NOERROR with an empty answer is NODATA: the name exists, but it has no records of the type you queried (e.g., it has an A but you asked for AAAA, or it's only a CNAME target for other types). NXDOMAIN asserts the name doesn't exist with any type. They're cached differently and imply different fixes, add the missing record type vs create the name., query the zone's own nameserver directly. Look for the aa flag and the record value. If the authoritative shows the NEW value, caches are stale and waiting (up to the old TTL) will help. If it shows the OLD value, the change never landed and no amount of waiting will fix it.
aa means the answering server is authoritative for the zone and is asserting the source truth, not relaying a cache. Without it, the answer traversed at least one cache, so it can be stale, you can't use a non aa answer to conclude anything about the current zone contents.
SERVFAIL causes: (a) the resolver couldn't reach or get sane answers from the authoritative servers, (b) the delegation is broken, or (c) DNSSEC validation failed. Retrying with (checking disabled) isolates DNSSEC: if succeeds where the plain query fails, validation is the culprit.
performs the iterative walk itself and shows the parent's referral at each tier, including the NS set the parent has on file, which is maintained separately (at the registrar) from the zone's own NS records. A recursive query hides the walk entirely, so a stale or lame referral in the parent (delegation pointing at dead/wrong servers) is invisible to it; puts that handoff on screen.

TL;DR.
Every DNS bug is one of three species: wrong data at the authoritative, a stale cache in the middle, or a broken delegation, and each has an unrelated fix.
lets you interrogate any party in the resolution walk directly; the aa flag is your proof you reached the source rather than a cache.
Read full dig output while debugging: status + flags + all four sections. is for scripts, not diagnosis.
NOERROR = exists; NOERROR with no answers = exists but not that type (NODATA); NXDOMAIN = doesn't exist; SERVFAIL = resolution failed, investigate, never "doesn't exist."
The ladder: default resolver becomes identify NS set becomes (classifies the incident) becomes if delegation is suspect becomes compare public resolvers to scope staleness.
"Waiting for propagation" is only valid after you've seen the correct answer with aa set; otherwise you're waiting for nothing.
Query EVERY authoritative server, primary/secondary disagreement (stale serial, broken AXFR) causes coin flip answers.
The parent's referral and the child zone's NS records are maintained in different places and can drift; exposes the parent's version.
dig bypasses OS and browser caches entirely, dig showing the right answer doesn't mean your app sees it; use resolvectl/Resolve DnsName (and app restarts) for the machine's view.
SERVFAIL + succeeds becomes DNSSEC validation failure (Rung 7 explains why).


Part 11. Dnssec Plain English.

DNSSEC in Plain English.
DNSSEC signs DNS answers so a validating resolver can prove they weren't forged, a wax seal on the letter, not an envelope around it.

Tier: 7/10 Signed and Sealed Lesson handle:

Intuition.

Everything you've learned so far has one embarrassing weakness: classic DNS answers are unauthenticated. When your recursive resolver asks "what's the A record for bank.example?" and something answers, the resolver has almost no way to verify who answered. DNS runs mostly over UDP, a connectionless protocol where the "response" is just a packet that arrives claiming to be the response. If an attacker can get a fake packet to your resolver before the real answer arrives, with the right query ID and port, the resolver believes it, caches it (Rung 4: caches serve leftovers), and now every user of that resolver gets sent to the attacker's IP for as long as the forged TTL says. That's cache poisoning, and it's not theoretical, the 2008 Kaminsky attack showed that the classic defenses (random query IDs) could be brute forced quickly enough to poison real resolvers at scale. The stopgap was randomizing source ports too, which raises the guessing cost. The actual fix is DNSSEC.

Here's the mental model, and it's the one thing to burn in:

DNSSEC is a wax seal, not an envelope.
A wax seal proves the letter came from who it claims and wasn't altered in transit. That's authenticity and integrity.
A wax seal does not stop anyone from reading the letter over your shoulder. DNSSEC provides zero confidentiality, signed DNS queries and answers are still plaintext on the wire. (Encryption is a different tool, DoH/DoT, covered at the end.)
And critically: a cracked seal means the letter gets thrown away entirely. A validating resolver that receives an answer with a broken or expired signature doesn't shrug and use it anyway, it returns SERVFAIL and the name effectively ceases to exist for everyone behind that resolver. This is why DNSSEC misconfiguration is its own famous outage category (you'll meet it again in Rung 10).

The engineering question DNSSEC answers is: how do you distribute cryptographic trust across a system with millions of independently operated zones, no central login, and caches everywhere? The answer is elegant: reuse the delegation hierarchy you already learned in Rung 5. The parent doesn't just tell you who to ask next (NS records), it also hands you a fingerprint of the child's key (DS record), so trust flows down the same tree the resolution walk climbs.

What's actually happening.

The threat, concretely.

Recall the resolution walk (Rung 2). Your recursive resolver sends a UDP query to an authoritative server and waits for a packet back. The only things binding a response to a query in classic DNS are:
The 16 bit query ID (65,536 possibilities),
The source port the query left from,
The question section matching.

None of these are secrets in any cryptographic sense, they're guessable, and an off path attacker can race the legitimate server by spraying forged responses. An on path attacker (someone who can see your traffic) doesn't even have to guess. Once one forged answer lands in a busy recursive resolver's cache, the poison is amplified: every downstream client gets the lie until the TTL expires. Poison the resolver of a large ISP and you've redirected a city.

DNSSEC's design goal: make it so a forged answer, even one that arrives first with all the right IDs, is detectable and rejected because it lacks a valid signature.

The new records, in plain English.

DNSSEC adds four record types you need at handle level. (They live in zone files right next to the A and NS records from Rung 3.)

Two details matter enough to call out:

Signatures cover RRsets, not packets. An RRSIG signs a whole RRset (all the A records for www.example.com together, per Rung 3's RRset concept). The signature is computed offline, ahead of time, by the zone operator, authoritative servers don't sign on the fly in the common setup. That's why DNSSEC survives caching: the signature travels with the records into every cache, and any validator downstream can re check it. The seal stays on the letter no matter how many hands pass it along.

Signatures expire. Every RRSIG carries a validity window (commonly on the order of weeks, set by the operator). This is a defense, without expiry, an attacker could replay a captured old signed answer forever (say, an old A record pointing at an IP the attacker has since acquired). But it creates DNSSEC's signature failure mode: signing is a process that must keep running. If the re signing pipeline breaks and nobody notices, the zone keeps serving stale signatures until the day they expire, and then, to every validating resolver on Earth, the entire zone vanishes at once. Not "serves old data", vanishes, with SERVFAIL. Multiple large organizations have had public outages with exactly this shape.

The chain of trust, top to bottom.

How does a resolver know which DNSKEY to believe? The same way the resolution walk knows which server to ask: start at the root and follow parent vouches for child links.
Root trust anchor. Every validating resolver ships with one pre installed fact: the fingerprint of the root zone's key. This is the single axiom of the whole system, published by IANA and baked into resolver software. The root's key material is managed with unusual ceremony, literal in person key ceremonies with multiple trusted community representatives, because everything below depends on it.
Root signs its zone. The root zone's DNSKEY matches the trust anchor. The root's RRSIGs cover the root's contents, including the DS records for each signed TLD (a hash of 's key, 's key, and so on).
DS in the parent becomes DNSKEY in the child. The resolver fetches 's DNSKEY and checks: does this key hash to the DS record the (already trusted) root published? If yes, 's key is now trusted, and everything it signs is checkable, including the DS record for example.com.
Repeat down to the answer. example.com's DNSKEY is validated against the DS in; the RRSIG over www.example.com's A RRset is validated against example.com's DNSKEY. Chain complete: the A record is authenticated data (resolvers mark it with the AD flag, you saw header flags in Rung 6).

One pre installed root fingerprint lets a resolver verify any signed answer on the internet, by walking parent vouches for child links down the same tree delegation already uses.

Notice the structural rhyme with Rung 5: NS records in the parent say who to ask; DS records in the parent say whose key to believe. Delegation of authority and delegation of trust travel together. And just as a missing NS handoff breaks resolution, a missing or wrong DS breaks validation, the chain is only as strong as every link.

An important corollary: if a zone in the chain is unsigned (no DS in the parent), the chain simply stops there, and everything below is treated as insecure but acceptable, the resolver returns answers without the AD flag, exactly like pre DNSSEC behavior. Unsigned isn't an error. This is what lets DNSSEC deploy incrementally: the parent's signed absence of a DS record (via NSEC/NSEC3) proves "this child is legitimately unsigned," which is different from an attacker stripping the signatures off a signed zone, that produces validation failure, not graceful fallback.

KSK vs ZSK, two keys, handle level.

Real zones typically use two key pairs, and you only need the shape of the idea:
KSK (Key Signing Key): the heavyweight key. It signs only the DNSKEY RRset. Its hash is what goes into the parent's DS record. Changing it means coordinating with the parent (updating the DS through your registrar), so it's rotated rarely and kept better protected.
ZSK (Zone Signing Key): the workhorse. It signs everything else in the zone (all the A, MX, TXT RRsets). Because the KSK vouches for it inside the zone, the ZSK can be rotated frequently without touching the parent.

Handle: the KSK is the signature on file at the bank; the ZSK is the pen you actually sign checks with. You register the former rarely and ceremonially; you can swap the latter whenever, because the registered signature vouches for it. Even the root does this, the root KSK rollover in 2018 was the first ever, planned for years, precisely because every validating resolver's trust anchor had to follow it.

What a validating resolver does with a bad seal.

This is the part that shows up in postmortems, so walk it precisely:

Validation is all or nothing: a resolver that can't verify the seal returns SERVFAIL, it never serves the unverified answer, even if that answer was actually fine.

Consequences worth internalizing:
DNSSEC failure looks like total outage, not like an attack alert. Users don't see "signature invalid", they see the site not resolving. Meanwhile, users behind non validating resolvers still reach the site fine. That split, "down for some networks, up for others, depending on whose resolver validates", is the classic fingerprint of a DNSSEC problem, and you can confirm it with the Rung 6 toolkit: and comparing a validating resolver against (checking disabled).
The failure was armed weeks earlier. The bad state (broken re signing, a DS left in the parent after keys changed, a rollover done in the wrong order) is silent until signatures expire or a validating resolver happens to rebuild the chain. Cause and symptom are separated by days or weeks, which is exactly what makes these outages hard to diagnose at 3 a.m.
Going unsigned is also a ceremony. You can't just stop signing a zone, the DS record in the parent tells every validator "this child MUST be signed." Remove the signatures while the DS remains and you've bricked your own domain for the validating internet. Correct order: remove the DS from the parent, wait out the parent's TTLs (Rung 4 discipline), then stop signing.

What DNSSEC does not do.

Keep the scorecard honest, because interviews and design reviews probe exactly this boundary:

DoT (DNS over TLS) and DoH (DNS over HTTPS) wrap the transport between your stub and the recursive resolver in encryption, the envelope. They stop your ISP or coffee shop Wi Fi from reading or tampering with that one hop. But they say nothing about whether the resolver itself received (or serves you) forged data. Conversely, DNSSEC proves the data is genuine no matter how many caches it passed through, but broadcasts it in the clear. Seal and envelope are complements, not competitors, a serious deployment story wants a validating resolver reached over an encrypted transport. One more honest limitation: since most stub resolvers don't validate themselves, the typical end user's trust still terminates at their recursive resolver, DNSSEC hardens everything behind that resolver, and DoH/DoT harden the hop to it.

Also out of scope for DNSSEC: it doesn't stop a domain being hijacked at the registrar (an attacker who controls your registrar account can change your DS and NS "legitimately"), doesn't make DDoS harder (signed responses are bigger, which historically made DNS a juicier amplification vector), and doesn't vet content, a phishing domain can be perfectly signed. The seal proves the letter is from the sender it names; it doesn't prove the sender is nice.

The workflow (copy this).

When you're asked "should we sign this zone?" or you're staring at a suspected DNSSEC breakage, work this sequence.

A. Deciding and deploying (the operator's checklist):
Confirm your providers support it end to end. Your DNS host must sign the zone (most managed providers now automate signing and rotation); your registrar must accept a DS record and publish it to the registry (Rung 5's registrar/registry split is exactly where this handoff lives). If either can't, stop here.
Sign first, publish DS second. Enable signing and verify the zone serves DNSKEY and RRSIGs correctly before any DS exists in the parent. During this window nothing validates you yet, so mistakes are free.
Verify, then commit. Check the signed zone from the outside (a validating resolver, or a public DNSSEC analyzer tool), only then submit the DS to the registrar. Publishing the DS is the point of no return: from that moment, validators require valid signatures.
Automate re signing and monitor signature expiry like a cert expiry. Alert well before the earliest RRSIG expiration, from a vantage point that validates. Treat "RRSIG expires in N days" exactly like "TLS cert expires in N days", same class of self inflicted outage, less famous dashboard.
Never touch keys out of order. Rollovers follow pre publish/double signature dances (add new key, wait TTLs, switch, wait, remove old). If your provider automates this, let it. If you're doing it manually, every step waits out a TTL (Rung 4) before the next.
To unsign: DS out of the parent first, wait, then stop signing. Reverse of deployment. Doing it in the wrong order is a self lockout.

B. Diagnosing a suspected DNSSEC failure (the debugger's ladder, extending Rung 6):
Split the world. Does the name resolve on a non validating path but SERVFAIL on a validating one? vs the same query with (checking disabled, "ignore the seal, show me the letter"). If returns data while the plain query SERVFAILs, it's DNSSEC, full stop.
Look at the dates. and read the RRSIG validity window in the answer. Expired signatures are the most common cause and are visible right there in the timestamps.
Check the chain link. Fetch the DS from the parent  and the DNSKEY from the child, and ask whether they can possibly match, a recent DNS provider migration or key change with a stale DS in the parent is the second classic cause. (Changed DNS hosts recently? That's almost certainly it, the new host signs with new keys, the old DS still vouches for the old ones.)
Use a chain visualizer. Public DNSSEC analyzer tools walk the whole chain from the root and point at the broken link, faster than hand assembling it with dig, and the right screenshot for the incident channel.
Fix at the broken link, then wait out TTLs. Bad signatures becomes re sign and push. Stale DS becomes update it at the registrar. And remember caches hold the bogus state too, recovery isn't instant.

Produce the artifact.

Write a one page "DNSSEC decision and incident card" for a domain you actually control or care about (personal domain, side project, employer's marketing domain). Concretely:
State the trust chain for that domain by hand. For yourdomain.tld: trust anchor becomes root DNSKEY becomes DS for in root becomes DNSKEY becomes DS for yourdomain.tld in becomes your DNSKEY becomes RRSIG over your A RRset. Then verify reality: run and and record whether the zone is actually signed today (a signed zone shows both; an unsigned one shows neither, and note that "unsigned" is a valid, chain terminated state, not an error).
Write the go/no go call. Three sentences: does this domain's registrar + DNS host combo support DNSSEC with automated rotation; what breaks if signatures expire (which validating populations lose you); is the operational cost worth it for this domain. A defensible "no, not for this domain, because we can't monitor expiry" is a passing answer.
Write the 3 a.m. runbook stanza. Five lines max, the B workflow compressed: the vs plain split test, the RRSIG date check, the DS/DNSKEY match check, who owns the registrar login (name a human), and the reminder that recovery waits on TTLs.

If you can hand this card to another engineer and they could both make the deployment call and survive the incident, you've got Rung 7.

Pitfalls.
Thinking DNSSEC encrypts anything. It doesn't. Queries and signed answers are plaintext. Anyone equating DNSSEC with privacy has the wrong tool; that's DoH/DoT's job, and they in turn provide no end to end authenticity.
Changing DNS providers while a DS record sits in the parent. The new provider signs with new keys (or doesn't sign at all); the old DS still vouches for the old keys; every validating resolver now SERVFAILs your domain. Provider migrations on signed zones require rolling the DS as part of the migration plan, or temporarily going unsigned, in the correct order.
Letting signatures expire. The zone data is fine, the servers are up, monitoring that checks "does the authoritative answer" is green, and the domain is dead for validators anyway. Monitor signature expiry explicitly, from a validating vantage point.
Treating SERVFAIL as a server problem. From Rung 6 you know SERVFAIL means "the resolver couldn't get a usable answer." On a validating resolver, "usable" includes "cryptographically valid." Always split with before blaming the authoritative servers.
Unsigning in the wrong order. Stopping signing while the parent still publishes your DS is indistinguishable, to a validator, from an attack, and gets the attack treatment.
Believing the AD flag on a machine whose stub doesn't validate. The AD bit in a response is the resolver's claim that it validated. If the path from your stub to that resolver is spoofable, the bit is spoofable too. Validation protects resolver and behind, not the last mile, unless the stub validates or the last mile is encrypted.
Common misconception: "We have HTTPS, so DNSSEC is redundant, the TLS certificate will catch a forged DNS answer anyway." Partly true and importantly false. Yes, if DNS sends a browser to an attacker's IP, the attacker still shouldn't be able to present a valid certificate for your hostname, TLS is a real backstop for browser traffic. But: certificate issuance itself depends on DNS. Public CAs validate domain control via DNS lookups (and honor CAA records, Rung 3), an attacker who can spoof DNS answers to the CA can potentially obtain a real certificate for your domain, defeating the backstop from above; signed DNS is exactly what hardens that path (CAs increasingly validate with DNSSEC aware resolvers and from multiple network vantage points for this reason). And plenty of traffic that follows DNS isn't certificate verified browser traffic, mail routing via MX, service to service lookups with lax TLS settings, that TXT record based verification flow some vendor made load bearing. HTTPS narrows the blast radius of forged DNS; it does not eliminate the reasons to authenticate DNS itself.

Terms used.
Cache poisoning, tricking a resolver into caching a forged answer, which it then serves to all its clients until the TTL expires.
Kaminsky attack (2008), a technique that made cache poisoning fast and practical against then standard resolvers; the event that pushed DNSSEC deployment from theory toward practice.
DNSKEY, record publishing a zone's public key(s).
RRSIG, a signature over one RRset, with built in inception/expiration times; travels with the records through caches.
DS (Delegation Signer), a hash of the child's key, published in the parent zone; the link that extends trust across a delegation.
NSEC / NSEC3, records providing signed proof of nonexistence, so NXDOMAIN can't be forged either; NSEC3 hashes names to make zone contents harder to enumerate.
Trust anchor, the root key fingerprint pre installed in validating resolvers; the single axiom the whole chain rests on.
KSK / ZSK, Key Signing Key (signs the DNSKEY RRset; hashed into the parent's DS; rotated rarely) vs Zone Signing Key (signs everything else; rotated freely without parent involvement).
Validating resolver, a recursive resolver that checks the chain of trust and returns SERVFAIL for answers that fail validation.
AD flag, "Authenticated Data" header bit: the resolver's assertion that validation succeeded.
CD flag, "Checking Disabled": asks the resolver to skip validation and return the data regardless; the key diagnostic switch.
Bogus, validator jargon for "signed, but the signature doesn't verify" (as opposed to legitimately insecure/unsigned).
DoT / DoH, DNS over TLS / DNS over HTTPS: encrypt the stub to resolver hop (confidentiality); orthogonal to DNSSEC (authenticity).

Going deeper.
RFC 4033/4034/4035, the DNSSEC trilogy: concepts, records, protocol. 4033's introduction is genuinely readable and states the threat model plainly.
RFC 5155, NSEC3: how proof of nonexistence was reworked so zones can't be trivially enumerated by walking NSEC chains.
Liu & Albitz, DNS and BIND, the security chapters ground DNSSEC in actual BIND operation: signing zones, rollover mechanics, troubleshooting validation.
DNSViz (dnsviz.net), the chain visualizer to reach for first in a suspected DNSSEC incident; paste a name, see the broken link.
The 2018 root KSK rollover, ICANN's public materials on the first ever root key rollover are a case study in changing the axiom of a global trust system in place.
Public postmortems of DNSSEC related outages, search for signature expiry and DS mismatch incidents at large operators; the recurring shape (silent arming, delayed detonation, partial visibility) previews Rung 10.
RFC 7858 (DoT) and RFC 8484 (DoH), the envelope side of the story, once the seal is solid.

Check yourself.
What attack does DNSSEC exist to stop, and why does classic DNS over UDP make that attack feasible?
Walk the chain of trust from a resolver's trust anchor to a validated A record for shop.example.com. Name each record type at each step.
A domain resolves fine via one public resolver but returns SERVFAIL via another. What's your first diagnostic command pair, and what result would confirm a DNSSEC problem?
Why do KSK and ZSK exist as separate keys? What can you rotate without talking to the parent zone, and why?
Your team is migrating a signed zone to a new DNS provider. What single record, left stale, will take the domain down for validating resolvers, and where does it live?

Answers
Cache poisoning, forging a response so a resolver caches and redistributes attacker controlled data. UDP is connectionless, so a "response" is just a packet that arrives first with a guessable 16 bit query ID (plus source port) matching; there's no cryptographic binding of answer to answerer. The Kaminsky attack showed the guessing could be done fast enough to matter.
Trust anchor (built into the resolver) matches the root DNSKEY becomes root's RRSIG covers the DS for in the root zone becomes that DS hash matches the DNSKEY becomes 's RRSIG covers the DS for example.com becomes that DS matches the example.com DNSKEY becomes example.com's RRSIG over the A RRset for shop.example.com verifies. Parent DS vouches for child DNSKEY at every hop.
vs. If the plain query SERVFAILs but (checking disabled) returns the records, the data exists and validation is what's failing, a DNSSEC problem. Then check RRSIG dates with and compare parent DS to child DNSKEY.
The KSK signs only the DNSKEY RRset and is what the parent's DS record fingerprints, changing it requires a registrar/parent update, so it's rotated rarely. The ZSK signs all the zone's actual data and is vouched for by the KSK inside the zone, so it can be rotated freely with no parent involvement. Separation lets routine rotation stay cheap while the parent coordinated key stays stable.
The DS record, which lives in the parent zone (published via the registrar). The new provider signs with new keys; a stale DS still fingerprints the old KSK; every validating resolver treats the zone as bogus and SERVFAILs it.

TL;DR.
Classic DNS answers are unauthenticated packets; whoever answers first and guesses the query ID wins, that's cache poisoning, and one poisoned recursive resolver lies to everyone behind it.
DNSSEC is a wax seal, not an envelope: it proves authenticity and integrity of records, provides zero confidentiality, and a broken seal means the answer is discarded entirely (SERVFAIL).
Four records: DNSKEY (my public key), RRSIG (signature over an RRset, with an expiry), DS (hash of my child's key, published in the parent), NSEC/NSEC3 (signed proof of nonexistence).
Trust flows down the same tree as delegation: root trust anchor becomes root DNSKEY becomes DS in parent becomes child DNSKEY becomes RRSIG over the answer. NS says who to ask; DS says whose key to believe.
KSK = registered signature at the bank (parent fingerprinted, rotated rarely); ZSK = everyday pen (rotated freely, vouched for by the KSK).
Signatures expire by design; if re signing stops, the zone silently arms a future total outage, for validators only, which is why DNSSEC failures show as "down on some networks, fine on others."
Diagnostic reflex: plain query SERVFAILs but returns data becomes it's DNSSEC; then check RRSIG dates, then DS vs DNSKEY match.
Order of operations is everything: sign before publishing DS; remove DS (and wait out TTLs) before unsigning; roll keys with overlap.
DoH/DoT are the envelope (encrypt the stub to resolver hop); DNSSEC is the seal (end to end data authenticity). Complements, not competitors.
HTTPS narrows but doesn't remove the need: certificate issuance itself validates domain control over DNS, and plenty of DNS following traffic never checks a certificate.


Part 12. Split Horizon.

Split Horizon DNS.
The same name resolves to different answers depending on who is asking, by design, and occasionally by disaster.

Tier: 8/10 Two Faces of Truth Lesson handle:

Intuition.

Everything you've learned so far assumed DNS has one truth. Ask app.example.com from Tokyo or Toledo, through any resolver, and, caching lag aside, you eventually get the same answer, because there's one authoritative zone at the bottom of the walk (Rung 2) and every path leads to it.

Split horizon DNS (also called split brain, split view, or just "views") deliberately breaks that assumption. The organization runs two or more versions of the same zone, and the DNS server decides which version to answer from based on where the query came from. Employees on the corporate network who ask for wiki.example.com get, a private address that only routes inside the building or over the VPN. Everyone else on the internet asking the exact same question gets either a public IP, a different host entirely, or NXDOMAIN, "no such name."

The phone book metaphor from Rung 1 extends cleanly: split horizon is a phone book that checks your caller ID before answering. Family members get your cell number; strangers get the front desk line; telemarketers get told you don't exist.

This is a legitimate, extremely common enterprise pattern. It is also the single best explanation for one of the most maddening categories of debugging conversation in existence:
"It resolves fine for me."
"It literally does not exist for me."
Both engineers are right.

When a name gives different answers to different people and neither answer is stale cache, you are almost certainly looking at split horizon. That's the core skill of this rung: recognizing when the phone book has two faces, and knowing which face you're talking to.

What's actually happening.

The mechanism: views.

The classic implementation is BIND's views feature (Liu & Albitz cover it at length in DNS and BIND). A view is a named configuration block with two parts:
A match condition, usually, a list of source IP ranges (an ACL). "Queries from 10.0.0.0/8 and 192.168.0.0/16 fall into the internal view; everything else falls into external."
A set of zones, each view loads its own copy of the zone data. The internal view's example.com zone file and the external view's example.com zone file are two separate files that merely share a name.

When a query arrives, the server evaluates views in order, first match wins, then answers entirely from within the matched view. A client in the internal view cannot see external view records and vice versa. It's not a merge or an overlay, it's two parallel universes selected by source address.

Conceptually (BIND flavored pseudo config, trimmed):

The same effect is achieved in other ecosystems without the "views" name:
Two separate server fleets. Many shops skip views entirely: public authoritative DNS lives at a managed provider (Route 53, Cloudflare, NS1) serving the external zone, while internal resolvers (Active Directory DNS, Unbound, dnsmasq) serve an internal zone with the same name. The "match condition" is simply which resolver your machine is configured to use, internal machines point at internal resolvers.
Cloud private zones. Route 53 Private Hosted Zones, Azure Private DNS, and Google Cloud private zones are split horizon as a managed product: a private zone for example.com attached to your VPC shadows the public zone of the same name for queries originating inside that VPC.
Conditional forwarding. A resolver can be told: "for corp.example.com, don't walk the public tree, forward to 10.0.0.53; for everything else, resolve normally." This carves the namespace by suffix rather than duplicating a whole zone, and it's how VPN clients and hybrid cloud resolvers typically get access to internal names.

One question, two zone copies, and the source of the query, not the question itself, picks which copy answers.

Why organizations do this.

Three motivations cover nearly all real deployments:

1. Hiding internals. The external zone publishes only what the world needs: www, mx, maybe vpn. The internal zone additionally carries jenkins, wiki, and five hundred host records that would otherwise hand an attacker a labeled map of the network. DNS zone contents are reconnaissance gold; split horizon keeps the interesting half of the map off the public shelf. (Security note for honesty's sake: this is reduced exposure, not real protection, never rely on a name being unpublished as an access control. Defense should not depend on the phone book.)

2. Private addressing. Internal services often live on RFC 1918 addresses (, ) that are meaningless outside the private network. Publishing in public DNS isn't dangerous so much as useless and leaky: external users can't route to it, and you've disclosed your internal numbering plan. So the internal zone carries the private address and the public zone carries either nothing or the public facing equivalent.

3. Hairpin avoidance. Suppose app.example.com publicly resolves to your firewall's external IP, which NATs inbound traffic to an internal server. An internal client using the public answer sends traffic out to the firewall's outside face just to be looped back in, a "hairpin" or NAT loopback path that some firewalls handle badly and that wastes the firewall either way. Split horizon fixes this cleanly: internal clients get the server's internal address and take the direct path; external clients get the NAT address. Same name, each client gets the route that actually makes sense from where they stand.

The private TLD trap.

A tempting alternative to running two copies of example.com is to put internal stuff under a made up suffix. This avoids view management, but it's a minefield:
is taken. RFC 6762 reserves for multicast DNS (Bonjour/Avahi). Operating systems treat names specially, often sending them to mDNS instead of your DNS servers, producing resolution behavior that varies by OS and feels haunted.
Made up TLDs can become real. ICANN's gTLD expansion turned formerly "safe" fake suffixes into live internet TLDs. When your internal suffix collides with a real one, queries that leak to public resolvers can suddenly get answers, someone else's. This "name collision" problem is why ICANN has treated certain high collision strings (, ) as effectively undelegatable, and why the practice is broadly discouraged.
Certificates. Public certificate authorities will not issue certs for non public names, so everything under a fake TLD needs an internal CA, distributed to every device, a whole parallel trust infrastructure.

The widely recommended pattern instead: use a subdomain of a domain you actually own, corp.example.com or internal.example.com, served only by internal resolvers. You get guaranteed collision freedom (you own the parent), the option of public certificates via DNS 01 challenges, and clean conditional forwarding boundaries. You'll still likely run it split horizon (the subdomain simply doesn't exist in the public zone, or exists empty), but the namespace is yours all the way to the root.

The failure modes, where two truths bite.

Split horizon's power is exactly its danger: the system's behavior now depends on network position, which is invisible in the query and invisible in most error messages.

VPN clients on the wrong view. The canonical one. A remote employee connects to the VPN; whether wiki.example.com resolves now depends on whether the VPN client (a) rewrote their DNS configuration to use internal resolvers, and (b) routes their DNS traffic through the tunnel. Split tunnel VPNs, where only corporate bound traffic uses the tunnel, are especially prone: the laptop keeps using its home router or public resolver (which serves the external view) while expecting internal answers. Result: VPN shows connected, ping by IP works, every internal name is NXDOMAIN. The user files a ticket saying "VPN is broken"; the VPN is fine, the view selection is wrong. Modern OS features that force DNS over HTTPS to a public provider recreate the same failure without any VPN involved: the browser's queries bypass the internal resolver entirely and land in the external view.

Leaked internal names. The reverse direction. Internal hostnames escape anyway, in TLS certificates logged to public Certificate Transparency logs, in email headers, in JavaScript source, in queries that leak to public resolvers and get hoovered into passive DNS datasets. Anyone assuming split horizon conceals the internal namespace gets a rude audit finding. And the leak can be functional, not just informational: if a record with a private address accidentally lands in the public zone copy, external users resolve, can't connect, and you get a trickle of unreproducible "site is down" reports only from outside.

Drift between the copies. Two zone files that should agree on shared records (www, MX, SPF/DKIM TXT records) will drift, because humans update one and forget the other. The classic: mail team updates the SPF record in the internal zone, external mail keeps failing DMARC for weeks, and every internal check of the record looks correct, because internal checks read the internal copy. Any record that must be identical in both views is a standing invitation to drift unless tooling generates both copies from one source of truth.

Two engineers, two truths. The debugging failure mode. An engineer on the office network and an engineer at a coffee shop compare dig outputs and get different answers. Without the split horizon concept, each concludes the other's environment is broken or cached, and they burn an hour on TTLs (Rung 4) when no cache is stale, they're querying different zone copies. The tell: the discrepancy is stable and correlated with network position. Cache staleness heals with time; view differences never do.

The five minute proof: reproduce both answers from one machine by choosing the resolver, and you've ruled out stale cache entirely.
Common misconception: "We got different DNS answers, so somebody's cache must be stale." Stale cache and split horizon look identical at first glance, same name, different answers, but they behave completely differently over time. Cache staleness converges: wait out the TTL and everyone agrees. Split horizon differences are permanent and positional: the office will get the internal answer forever, the coffee shop the external one forever. If a discrepancy correlates with network location and outlives every plausible TTL, stop blaming caches, you're looking at two zone copies. Confirm in one command: query both an internal resolver and a public one from the same machine ( vs ) and see whether the split reproduces.

The workflow (copy this).

Two workflows: one for diagnosing suspected split horizon, one for operating it sanely.

Diagnosing "different people get different answers".
Collect both answers verbatim. From each affected party: and (full output, the status code and which server answered matter). Note each party's network position: office LAN, VPN full tunnel, VPN split tunnel, home, mobile.
Rule out cache with the TTL test. If answers differ, ask: has the discrepancy persisted longer than the record's TTL (check the TTL column in the answer)? If yes, cache is not the explanation.
Reproduce both views from one machine. This is the decisive step. On any machine that can reach both resolver populations, uses the configured (possibly internal) resolver.
(or ), forces the public path, hence the external view.
If the two commands disagree stably, split horizon is confirmed. One machine, one moment in time, two truths.
Ask the authoritative servers directly from both positions. from inside and from anywhere (find the public NS with ). This tells you whether the split lives at the authoritative layer (views / separate fleets) or at the forwarding layer (a conditional forwarder sending the query somewhere unexpected).
Decide which truth is intended. Now it's a policy question, not a technical one: should this name exist externally? Should the internal copy have that address? Check the change history of both zone copies, the most recent edit to one copy is usually the bug.
Fix at the source, in both copies if shared. If the record should be identical in both views, fix both and file the follow up to generate shared records from a single source so this specific drift can't recur.

For the VPN client variant, insert step 2b: on the failing client, identify which resolver it's actually using ( on Linux, on macOS, on Windows) and whether that resolver is internal. Nine times out of ten the client is bound to the wrong resolver, or a DoH enabled browser is bypassing the internal resolver entirely.

Operating split horizon without hating yourself.
Name the intent. Write down which of the three motivations (hiding, private addressing, hairpin) applies to each split zone. Records with no stated reason to differ should be identical.
Prefer a dedicated internal subdomain (corp.example.com) over duplicating the apex zone where you can, it shrinks the overlap surface where drift can occur. Never a made up TLD.
One source of truth for shared records. Generate both zone copies from a single repository/IaC definition, with the internal only and external only records layered on top. Hand editing two parallel zone files is how drift is born.
Monitor from both sides. Your external monitoring must resolve through public resolvers; your internal monitoring through internal ones. A check that only queries one view certifies half the truth.
Audit the diff on a schedule. Dump both zone copies, diff the records that appear in both, alert on unexpected divergence. Expected divergences (the intentional splits) live in an allowlist.
Test the VPN posture explicitly. For each supported VPN mode (full tunnel, split tunnel) and each OS, verify which view a connected client lands in. This is the failure users hit most and file tickets about; test it before they do.

Produce the artifact.

Build a working split horizon lab on one machine, then run the diagnostic workflow against your own creation. Use dnsmasq (tiny, one config file) or any DNS server you like; the shape matters, not the tool.

Step 1, create two truths. Run two DNS server instances on different loopback addresses, each authoritative for a toy zone lab.test:
"Internal" server on,
"External" server on: no wiki record at all (NXDOMAIN),

(With dnsmasq: two instances with different values and different sets. With BIND: a single instance, two views matched on localhost ACLs, two zone files.)

Step 2, play both engineers. Reproduce the classic dispute from one terminal:

Step 3, inject drift and catch it. Change www on the internal server only (simulate the "updated one copy" bug). Now write a ten line shell script that queries every shared name against both servers with, diffs the results, and prints any name whose answers diverge outside your intentional split allowlist (wiki is allowed to differ; www is not). Run it; it should flag www.

Step 4, write the runbook. Capture, in half a page: the one machine two resolver test that distinguishes split horizon from stale cache, the resolver identification command for your OS, and where each zone copy's source of truth lives in your lab. This is the artifact, the drift detector script plus the runbook. Together they're a miniature of exactly what a real organization running split horizon should own.

Done when: you can produce two different stable answers for one name on demand, your script catches an injected divergence, and your runbook's cache vs view test takes under a minute to run.

Pitfalls.
Blaming cache for a view difference. The most common misdiagnosis. Cache converges after the TTL; views diverge forever. The one machine, two resolver test settles it in seconds, run it before touching any TTLs.
Split tunnel VPNs defaulting to the wrong resolver. "VPN connected, nothing resolves" is almost always the client using its home/public resolver and landing in the external view. Check the client's actual resolver binding first, not the tunnel.
Browser DoH silently bypassing the internal view. A browser resolving via DNS over HTTPS to a public provider never consults your internal resolvers, internal names fail only in that browser while dig on the same machine works. Deeply confusing until you know to look for it.
Private addresses in the public zone. One record accidentally placed in the external copy leaks your addressing plan and generates "can't connect" reports exclusively from outside, the hardest population to debug with.
Made up internal TLDs. collides with mDNS by RFC; // style inventions risk collision with real or future TLDs and lock you out of public certificates. Use a subdomain of a domain you own.
Hand maintaining two copies of shared records. SPF, DKIM, MX, and www that must match across views will drift if humans edit both files. Generate from one source; diff on a schedule.
Treating split horizon as a security boundary. Unpublished is not unreachable. Internal names leak through certificate transparency, mail headers, and query logs; access control belongs in the network and the application, never in the phone book.
Forgetting split horizon exists during incidents. Any incident where symptoms correlate with "inside vs outside", or "VPN vs office", should trigger the view question within the first five minutes, not after an hour of cache archaeology.

Terms used.
Split horizon / split brain / split view DNS, serving different answers for the same zone depending on the source of the query.
View, a named server configuration (BIND terminology) pairing a client match ACL with its own set of zone copies; first matching view answers.
ACL, the list of source addresses/networks that select a view.
Conditional forwarding, resolver rule sending queries for a specific domain suffix to designated servers instead of resolving via the public tree.
Private hosted zone, managed cloud split horizon: a private zone copy attached to a VPC that shadows the public zone for queries from inside.
RFC 1918 addresses, the private IPv4 ranges (, ) that don't route on the public internet.
Hairpin (NAT loopback), internal traffic exiting to a NAT device's public address only to be forwarded back inside; split horizon exists partly to avoid it.
Name collision, a private internal suffix matching a real public TLD, causing leaked queries to receive someone else's answers.
mDNS /, multicast DNS (RFC 6762) for local network discovery; owns the suffix, which is why internal zones must not use it.
Split tunnel VPN, VPN mode where only corporate destined traffic uses the tunnel; notorious for leaving DNS pointed at the wrong view.
DoH (DNS over HTTPS), encrypted DNS from client to a (often public) resolver; can bypass internal resolvers and thus the internal view.
Zone drift, the two copies of a split zone disagreeing on records that were meant to be identical.

Going deeper.
Liu & Albitz, DNS and BIND, the chapter on views is the definitive treatment of BIND style split horizon configuration and its operational care.
RFC 6762 (Multicast DNS), the formal reason belongs to mDNS and not to your internal zone.
RFC 1918 (Address Allocation for Private Internets), the private ranges that motivate address based splitting.
ICANN's name collision work (SAC057 and related advisories), why, and are treated as too dangerous to delegate, and the general case against invented TLDs.
Your cloud provider's private zone docs (Route 53 Private Hosted Zones, Azure Private DNS, GCP private zones), split horizon as a managed product, including the resolver endpoint machinery for hybrid networks.
Rung 6's dig ladder, every diagnostic in this lesson is the Rung 6 toolkit pointed at the view question; re run that lesson's workflow with selection in mind.
Ahead on the ladder: Rung 9's Kubernetes DNS is split horizon's cousin, cluster.local names exist only for resolvers inside the cluster, which is a view boundary drawn around a cluster instead of a corporation.

Check yourself.
Two engineers get stable, different answers for the same name, one NXDOMAIN, one a address. What single test, runnable from one machine in under a minute, distinguishes split horizon from stale cache, and what result confirms split horizon?
Name the three main reasons organizations deliberately run split horizon DNS.
A remote employee on a split tunnel VPN reports "VPN connected but no internal sites resolve." Walk the likely cause and the first thing you'd check on their machine.
Why is internal.example.com served only by internal resolvers a better home for private names than a made up TLD like or? Give at least two distinct reasons.
Your SPF record was "fixed" three weeks ago, every internal verification shows the fix, yet external mail servers still see the old value and no cache could live that long. What happened, and what tooling change prevents the recurrence?

Answers
From one machine, query the internal resolver  and a public resolver. If the two answers differ and the difference is stable over time (outlives the TTL), it's split horizon, one machine reproducing both truths simultaneously rules out per client stale cache.
Hiding internal hostnames from public view (reduced reconnaissance surface), serving RFC 1918 private addresses that only make sense internally, and hairpin/NAT loopback avoidance, giving internal clients a direct internal path instead of routing out through the firewall and back.
The split tunnel VPN likely didn't repoint (or route) the client's DNS to internal resolvers, so queries go to the home/public resolver and land in the external view, where internal names don't exist. First check: what resolver the machine is actually using (, or ), and whether a DoH enabled browser is bypassing it.
(Any two:) You own the parent domain, so collision with real/future public TLDs is impossible; public CAs can issue certificates for it (it's a real public namespace name) so you avoid running a parallel internal CA everywhere; specifically is reserved for mDNS by RFC 6762 and gets OS special cased; conditional forwarding boundaries are clean and unambiguous.
Zone drift between views: the fix was applied only to the internal zone copy, so every internal check reads the corrected copy while the external copy, the one the world's mail servers actually see, still has the old record. Prevention: generate both zone copies' shared records from a single source of truth, and run a scheduled diff of the two views with an allowlist of intentional differences.

TL;DR.
Split horizon DNS serves different answers for the same name based on who's asking, via BIND views, separate internal/external server fleets, cloud private zones, or conditional forwarding.
It's two (or more) parallel copies of the zone; the query's source picks the copy, first match wins, no merging.
Three legit reasons: hide internal names, serve private RFC 1918 addresses, avoid NAT hairpins.
The debugging tell: answers differ stably and by network position. Cache differences heal after the TTL; view differences never do.
The decisive test: from one machine, vs, reproducing both answers yourself rules out cache in one minute.
Top user facing failure: VPN/DoH clients bound to the wrong resolver, landing in the external view where internal names don't exist.
Top operator facing failure: drift, shared records (SPF, MX, www) edited in one copy only; generate both from one source and diff on a schedule.
Never use made up TLDs  for internal zones, use a subdomain of a domain you own.
Split horizon reduces exposure but is not a security boundary; internal names leak via cert transparency logs, mail headers, and query logs.
During any incident where symptoms split inside vs outside, ask the view question in the first five minutes.


Part 13. Dns In Kubernetes.

DNS in Kubernetes.
Kubernetes turned DNS into its live service registry, every pod carries a search domain guess list, so short names resolve like magic inside the cluster while external names pay a hidden tax.

Tier: 9/10 Cluster Nameplates Lesson handle:

Intuition.

Everything you've learned so far treats DNS as a slow moving public phone book: records edited by humans, cached for minutes or hours, delegated down a global tree. Kubernetes takes that same protocol and uses it for something almost opposite in character: a service registry that changes every time a pod is created or killed, which in a busy cluster is constantly.

Why would you use a 1980s phone book protocol as a real time registry? Because every programming language, every library, every legacy binary already speaks it. If your app can call, it can discover services in Kubernetes with zero client changes. No SDK, no sidecar required, no registry client library. DNS is the lowest common denominator of "find me a thing by name," so Kubernetes made it the front door to everything in the cluster.

The trade Kubernetes makes to pull this off has two halves:
A cluster internal DNS server (CoreDNS) that doesn't read zone files at all, it answers queries by looking at live cluster state (Services and Endpoints from the Kubernetes API). The "zone" cluster.local isn't a file anyone edits; it's a projection of the API server's current view of the world.
A resolver configuration injected into every pod ( with search domains and ) that makes short names like payments work as if they were fully qualified, at the cost of making external names slower and weirder in ways that generate a disproportionate share of production mysteries.

The handle for this rung: every pod carries a guess list. When a pod asks for a name, the resolver doesn't ask "what is payments?" once, it tries payments.default.svc.cluster.local, then payments.svc.cluster.local, then payments.cluster.local, and so on, until something answers. That guess list is why in cluster naming feels effortless and why "DNS is slow in Kubernetes" is one of the most common complaints in real clusters.

What's actually happening.

The naming scheme: a private subtree of the DNS hierarchy.

Kubernetes carves out a private DNS subtree, by convention rooted at cluster.local. It follows the same right to left hierarchy you know from rung 1, just with cluster concepts as the labels:
payments.billing.svc.cluster.local, the Service named payments in the namespace billing.
Pods in the same namespace can say just payments.
Pods in a different namespace can say payments.billing (or the full name).

This is split horizon DNS (rung 8) in its purest form: cluster.local exists only inside the cluster. Ask any public resolver for it and you get NXDOMAIN. Every cluster in the world can use the same cluster.local suffix because none of them can see each other's, which is convenient right up until you try to make two clusters talk to each other by DNS name, at which point the name collision becomes your problem.

CoreDNS: a DNS server with no zone file.

CoreDNS is the default in cluster DNS server in modern Kubernetes. It runs as a Deployment (typically two or more replicas) in the namespace, fronted by a Service usually named (the name is kept for compatibility with its predecessor). Every pod's points its nameserver line at that Service's ClusterIP.

CoreDNS is built from plugins in a chain, configured by a file called a Corefile. The plugin that matters here is kubernetes: it watches the API server for Services and Endpoints and synthesizes DNS answers from that live state. There is no SOA serial being bumped, no zone transfer, no human editing records. A Service appears in the API becomes its A record exists. The Service is deleted becomes the record is gone. The Corefile also typically includes a forward plugin: anything not under cluster.local gets forwarded to the upstream resolver (usually whatever the node itself uses), and a cache plugin that caches those upstream answers briefly.

So CoreDNS is simultaneously:
Authoritative for cluster.local (answers from cluster state), and
A forwarder/cache for everything else (the rest of the internet).

One consequence worth internalizing: the answers CoreDNS gives for cluster names come with short TTLs (commonly 5 seconds by default via the ttl option of the kubernetes plugin). That's deliberate. In a registry where the truth changes every few seconds, long TTLs, the thing you want in public DNS, would be poison. This is the same TTL machinery from rung 4, tuned to the opposite end of the dial.

ClusterIP services vs headless services: one number vs the whole list.

This is the single most important distinction in Kubernetes DNS, and it's controlled by one field.

A normal (ClusterIP) Service gets a stable virtual IP allocated from the cluster's service CIDR. DNS is boring on purpose:
(the ClusterIP, one address, always the same)

That IP doesn't belong to any pod. It's a virtual IP: traffic sent to it is intercepted on each node (by kube proxy via iptables or IPVS rules, or by an eBPF dataplane in some CNIs) and load balanced across the Service's ready pods. The crucial insight: DNS does the naming, but the load balancing happens at the packet layer, after resolution. The client resolves once, gets one stable answer, and the dataplane spreads its connections. DNS caching is harmless here because the answer never changes while the Service exists, pods can churn all day and the ClusterIP stays put.

A headless Service is one where you explicitly set. No virtual IP is allocated, and DNS behaves completely differently:
(the actual IPs of every ready pod backing the Service)

Now the client sees the whole list and picks. This is what you want when the client needs to know about individual members rather than "any healthy backend": database drivers that must connect to every replica, clustered systems (Kafka, Cassandra, etcd style quorums) where peers address each other individually, or client side load balancing (gRPC's DNS resolver is the classic case).

Headless Services pair with StatefulSets to produce stable per pod names:

That's how can advertise a name that survives the pod being rescheduled to a different node with a different IP, the name is stable, the A record behind it tracks the current pod IP.

The trap with headless Services: now DNS caching matters again. The answers are pod IPs, pods churn, and any client that resolves once and holds the result forever (rung 4's "app runtimes that never re resolve", the JVM's default cache is the classic offender) will keep dialing a dead pod's IP. With a ClusterIP Service that failure mode is impossible; with headless, it's the default failure mode.

Table takeaway: ClusterIP hides the pod list behind one stable IP and lets the network load balance; headless hands the raw pod list to the client and makes caching your problem.

SRV records: named ports as DNS data.

Rung 3 introduced SRV records as "service + protocol + port" rows. Kubernetes actually uses them: for each named port on a Service, CoreDNS synthesizes

e.g., whose SRV answer carries the port number and the target name. In practice most application code ignores SRV and hardcodes ports, but infrastructure that must discover ports, service meshes, some monitoring stacks, clustered databases finding peers, uses these. It's one of the few places in the wild where SRV earns its keep.

The guess list: search domains and ndots:5.

Here is the machinery behind "short names just work", and behind most Kubernetes DNS pain. Kubernetes writes something like this into every pod's (for a pod in namespace billing):

Two mechanisms interact:
search: if a name lookup fails (or the name is "not qualified enough", see next), the resolver retries it with each search domain appended, in order.
ndots:5: a name containing fewer than five dots is treated as relative, the resolver tries the search domain expansions first, and only tries the name as is (absolute) after all of them fail.

For in cluster names this is exactly what you want. A pod in billing looks up payments:
payments.billing.svc.cluster.local becomes hit. Done in one query pair (A + AAAA).

But now look up api.stripe.com, three dots, fewer than five, so it's treated as relative:
api.stripe.com.billing.svc.cluster.local becomes NXDOMAIN
api.stripe.com.svc.cluster.local becomes NXDOMAIN
api.stripe.com.cluster.local becomes NXDOMAIN
api.stripe.com (finally, as is) becomes answer

Four name attempts, and since most stacks query A and AAAA for each attempt, that's on the order of eight queries to resolve one external hostname, six of which are guaranteed failures that CoreDNS must answer (and, per rung 4, negative cache). Multiply by every pod, every connection that re resolves, and CoreDNS ends up spending much of its capacity manufacturing NXDOMAINs. This is not a bug; it's the designed cost of making payments work unqualified. Why 5 and not the traditional default of 1? Because in cluster names that pods legitimately use can themselves contain several dots (payments.billing.svc has two; cross namespace forms go higher), and Kubernetes chose to make all of those resolvable via search list expansion rather than force developers to know the boundary.

Caption: ndots:5 makes cluster internal short names resolve in one attempt while every external lookup burns through the whole search list first, the "external name tax."

The escape hatch is beautiful and obscure: the trailing dot from rung 1. api.stripe.com. (with the dot) is a fully qualified name by definition, the resolver skips the search list entirely and asks once. Few teams actually litter their configs with trailing dots, but it's the cleanest demonstration that the FQDN concept you learned at rung 1 has real operational teeth. The other levers: set a lower ndots per pod via dnsConfig in the pod spec (fine when that pod only talks to external services or always uses full names), or rely on caching layers to absorb the storm.
Common misconception: "Kubernetes DNS load balances across my pods." For a normal ClusterIP Service, it does not, DNS returns one virtual IP every time, and load balancing happens afterward, in the packet forwarding layer (kube proxy/IPVS/eBPF) as connections are made. Corollary misconception in the other direction: with a headless Service, DNS returns all pod IPs and nothing load balances for you, if your client picks the first IP and caches it forever, one pod gets everything and dead pods keep receiving dials. Know which kind of Service you're talking to before you reason about traffic distribution.

Why cluster DNS flakes: UDP, conntrack, and NodeLocal DNSCache.

At handle level, the second famous Kubernetes DNS pathology: intermittent lookup timeouts (classically surfacing as multi second delays, resolution stalls, then the stub retries and succeeds).

The chain of causes, qualitatively: pod DNS queries are UDP packets that traverse the node's connection tracking (conntrack) and NAT machinery on their way to a CoreDNS pod elsewhere in the cluster. UDP is stateless, but conntrack still creates entries for it, and under load, especially when a pod fires several near simultaneous queries over the same source port, which is exactly what A + AAAA in parallel does, races in conntrack insertion can cause a packet to be silently dropped. The stub resolver's only recourse is its timeout (default 5 seconds) and retry. From the app's perspective: "DNS randomly takes 5 seconds sometimes." Kernel fixes and workarounds (like forcing sequential A/AAAA lookups with the resolver option) reduce it, but the structural fix is:

NodeLocal DNSCache: a DNS cache running as a DaemonSet, one instance on every node, that pods talk to via a link local address on their own node. Queries to it don't cross the network and (configured as intended) don't traverse the racy conntrack/NAT path; cache misses are forwarded upstream to CoreDNS over TCP. Three wins at once: no cross node UDP hop to drop, a big cut in query load reaching CoreDNS (all those ndots NXDOMAINs get negative cached per node), and lower latency for hits. Handle: move the cache to the same node as the asker, and the flaky part of the path disappears.

Caption: every pod query either hits a node local cache or crosses the cluster network to CoreDNS, which splits the world in two, cluster names answered from API state, everything else forwarded upstream into the ordinary DNS tree.

The same pattern everywhere else.

Kubernetes didn't invent DNS based service discovery; it industrialized a pattern you'll see across the ecosystem, and recognizing it transfers:
HashiCorp Consul exposes registered services on a DNS interface under a private suffix (the well known form is, with datacenter qualified variants), answered from its live registry, same idea as CoreDNS's kubernetes plugin: DNS answers synthesized from a health checked catalog, not from zone files.
Cloud private zones (AWS Route 53 private hosted zones, GCP Cloud DNS private zones, Azure Private DNS) are split horizon zones attached to your VPC/VNet: names that resolve only from inside your network, often auto populated by the platform for internal resources.

In all three cases the shape is identical: a private DNS subtree, authoritative answers derived from live infrastructure state, short TTLs, visible only from inside the boundary. Once you see that shape, "how does service discovery work here?" becomes a question you can answer in any environment by finding the private suffix and asking who synthesizes it.

The workflow (copy this).

When a name isn't resolving (or is resolving slowly) inside a Kubernetes cluster, walk this ladder in order. It's rung 6's dig doctrine adapted to the cluster.

Step 1, Get a shell with DNS tools inside the cluster. Your laptop is on the wrong side of the split horizon; you must ask from a pod.

(busybox has nslookup; for dig, use an image like.)

Step 2, Read the pod's resolver config first. Almost every cluster DNS mystery is explained by this file.

Note the nameserver (should be the cluster DNS Service IP, or the node local address if NodeLocal DNSCache is in play), the search list, and ndots.

Step 3, Test the layers separately, fully qualified, with the trailing dot so the search list can't confuse your experiment:

The three outcomes triangulate: control 1 fails becomes cluster DNS itself is broken (go to step 5). Your name fails but control 1 works becomes the Service/Endpoints are the problem (step 4). Only external fails becomes the forward path/upstream is the problem.

Step 4, If a cluster name fails or returns nothing, check what CoreDNS is projecting. Remember: CoreDNS answers from Services and Endpoints, so absent records mean absent cluster state, not a "DNS problem."

Empty Endpoints with a healthy looking Service is the classic: selector doesn't match pod labels, or no pods are Ready (readiness probes failing). A headless Service that returns no A records = no ready pods. This is the most common "DNS is broken" report that is not DNS at all.

Step 5, If cluster DNS itself is down or slow, inspect the DNS deployment:

Look for crash loops, upstream forward errors, or throttling. For slowness rather than failure, suspect the ndots amplification (count the dots in the names your app looks up) and the UDP/conntrack path (intermittent multi second stalls that succeed on retry are its signature); check whether NodeLocal DNSCache is deployed.

Step 6, For slow external lookups specifically: confirm the tax by comparing vs (trailing dot) from the test pod. A large gap = search list expansion is eating you; fix with FQDNs/trailing dots in config, a per pod dnsConfig with lower ndots, or node local caching.

Produce the artifact.

Do this on any cluster you can touch (kind or minikube on your own machine is fine, gives you everything below in a minute). Produce a short text file, containing your observed outputs and one line explanations:
Deploy a target: and expose it twice, once as a normal Service  and once headless (create a second Service manifest identical but with, named ).
From a netshoot/busybox test pod, capture and explain, identify nameserver, search list, ndots.
becomes one IP. Confirm it matches ClusterIP and appears in no output (it's virtual).
becomes three IPs. Confirm they match the pod IPs exactly.
Scale to 5 replicas, re run both lookups. Write down which answer changed and which didn't, and why.
Demonstrate the ndots tax: look up example.com (no trailing dot) and example.com. and compare. If your tooling shows the individual queries (netshoot has, run it in a second shell on the same pod during the lookup), count the NXDOMAINs for the undotted version and list the exact expanded names tried, in order.
Break it on purpose: edit the web Service's selector to something that matches nothing, re run the lookup for web, then check. Record what DNS returned for the ClusterIP Service (hint: the A record survives, the ClusterIP still exists, but connections now go nowhere) vs what the headless lookup would show in the same situation, and write two sentences on why "DNS resolves but nothing answers" and "DNS returns nothing" point to different failure layers.

You're done when your file lets you answer, from your own captured evidence: which of the two Service types changes its DNS answer when pods churn, and where exactly the ndots tax shows up on the wire.

Pitfalls.
Assuming DNS load balances a ClusterIP Service. It returns one virtual IP. Distribution happens in the dataplane per connection, so one long lived connection (or gRPC channel) to a ClusterIP pins to one pod regardless of how many replicas you add. If you need per request spread over HTTP/2, you need a headless Service + client side LB or a mesh/proxy, not more DNS.
Client caches + headless Services. Headless answers are pod IPs with short TTLs for a reason. Runtimes that cache resolutions indefinitely (rung 4) will dial dead pods after any churn. Check your language runtime's DNS cache behavior before shipping a headless Service client.
Blaming DNS for missing Endpoints. "nslookup returns nothing for my service" is usually a selector/readiness problem. CoreDNS projects cluster state; empty state, empty answers. Always before touching DNS config.
The ndots tax on chatty external callers. A pod making thousands of connections/sec to without a trailing dot or local cache is manufacturing thousands of guaranteed NXDOMAIN queries/sec against CoreDNS. This is a real overload pattern, and it looks like "CoreDNS is underprovisioned" when it's actually "our resolv.conf is doing what we told it to."
Forgetting you're behind a split horizon. cluster.local names in config files that escape the cluster (CI jobs, laptops, other clusters) resolve nowhere. Conversely, testing DNS from your laptop tells you nothing about what pods see. Debug from inside.
Intermittent 5 second stalls dismissed as "network blips." That specific signature, stall, then success, is the UDP/conntrack drop + stub resolver retry pattern. It has known mitigations (NodeLocal DNSCache chief among them); it is not weather.
Treating CoreDNS as untouchable magic. It's a Deployment with a ConfigMap (the Corefile) in. You can read it, scale it, and add plugins, and a bad Corefile edit takes down name resolution for the whole cluster, which per rung 10 means it takes down approximately everything. Change it like you'd change a load balancer, not like a label.

Terms used.
Service discovery, how software finds the network location of other software by name, without hardcoded addresses.
CoreDNS, the plugin based DNS server used as the default cluster DNS in Kubernetes; answers cluster.local from live API state and forwards the rest.
Corefile, CoreDNS's configuration file (held in a ConfigMap in cluster) defining the plugin chain per zone.
ClusterIP, a stable virtual IP allocated to a normal Service; not bound to any pod, load balanced in the dataplane.
Headless Service, a Service with; DNS returns the ready pods' actual IPs instead of a virtual IP.
Endpoints, the cluster's live list of ready pod IP:port pairs backing a Service; the state CoreDNS projects into answers.
StatefulSet, a workload controller giving pods stable ordinal identities, which pair with headless Services for stable per pod DNS names.
kube proxy, the node component programming the packet rules (iptables/IPVS) that make ClusterIP virtual IPs actually route to pods.
search domains, suffixes the stub resolver appends to a name when retrying an unqualified lookup.
ndots, resolver option: names with fewer dots than this are tried through the search list before being tried as is; Kubernetes sets 5.
conntrack, the kernel's connection tracking table, used by NAT; races in it under load are the root of classic UDP DNS drops in clusters.
NodeLocal DNSCache, a per node DNS cache DaemonSet that pods query locally, bypassing the cross node UDP path and shielding CoreDNS.
SRV record, DNS record carrying target + port for a named service; synthesized by Kubernetes for named Service ports.
Private/split horizon zone, a DNS subtree visible only inside a network boundary (cluster.local, cloud private zones).

Going deeper.
Kubernetes docs: DNS for Services and Pods, the canonical spec of every name form the cluster synthesizes, including the pod and SRV forms glossed here.
CoreDNS docs: the kubernetes, forward, and cache plugin pages, reading a real Corefile after this lesson is a ten minute exercise that demystifies the whole layer.
Kubernetes docs: Using NodeLocal DNSCache in Kubernetes Clusters, the architecture and the exact failure modes it addresses.
The widely circulated engineering postmortems on Kubernetes DNS latency (search "kubernetes 5 second dns timeout conntrack"), worth reading one to see the diagnosis chain done for real.
Consul docs: DNS interface, see the same synthesized from registry pattern outside Kubernetes.
Rung 10 is next: DNS as the outage epicenter, where the cluster patterns from this rung and the public DNS patterns from rungs 4 5 collide in real postmortems.

Check yourself.
A ClusterIP Service and a headless Service both front the same 3 pods. What does an A record lookup return for each, and who performs load balancing in each case?
A pod in namespace shop looks up db.internal.corp.example (3 dots). Under with the standard three entry search list, list the exact queries the stub resolver sends, in order.
Your app reports "cannot resolve payments" from a pod in namespace shop, but shows the Service exists. What do you check next, and why might DNS be innocent?
What specific problem does NodeLocal DNSCache solve, and what is the signature symptom of that problem in application logs?
Why does CoreDNS use very short TTLs for cluster.local answers when rung 4 taught that short TTLs increase load and fragility in public DNS?

Answers
ClusterIP: one stable virtual IP; load balancing happens in the dataplane (kube proxy/IPVS/eBPF) per connection after resolution. Headless: all ready pod IPs; the client itself must choose (client side load balancing), and nothing balances for it.
Three dots is fewer than five, so search expansion comes first, starting with the pod's own namespace entry: (1), (2), (3) db.internal.corp.example.cluster.local, then finally (4) db.internal.corp.example as is. (Each typically as an A and AAAA pair.) A trailing dot on the original name would skip straight to step 4.
Check. If Endpoints is empty, the Service selector doesn't match any pod labels or no pods pass readiness, CoreDNS is faithfully projecting empty cluster state, and DNS is innocent. Also confirm the app is actually in namespace shop (short names resolve via the pod's own namespace first).
It removes the cross node UDP hop through conntrack/NAT where packets get dropped under racy concurrent inserts, by giving every node a local cache pods reach without that path (and forwarding misses over TCP). The signature symptom: intermittent multi second DNS stalls (classically 5 s, the stub resolver timeout) that then succeed on retry.
Because cluster.local answers reflect live registry state that changes with every pod churn, a long TTL would serve dead pod IPs (fatal for headless Services). The load cost is acceptable because the "resolver" (CoreDNS) is local, horizontally scalable, and answering from memory, not walking a global tree. TTL strategy always follows the rate of truth change and the cost of staleness.

TL;DR.
Kubernetes uses DNS as its service registry because everything already speaks DNS: service.namespace.svc.cluster.local, a private split horizon subtree.
CoreDNS has no zone file, it synthesizes answers from live Services/Endpoints state and forwards non cluster names upstream.
ClusterIP Service becomes one stable virtual IP in DNS; load balancing happens later, in the packet layer. DNS caching harmless.
Headless Service  becomes all ready pod IPs in DNS; the client picks; stale caches now dial dead pods. Pairs with StatefulSets for stable per pod names like.
SRV records exist for named ports; mostly consumed by infrastructure, not app code.
Every pod's resolv.conf carries search domains +: short internal names resolve in one attempt, but every external name burns through the whole guess list first (the ndots tax, multiple guaranteed NXDOMAINs per lookup).
Trailing dot = fully qualified = skips the search list. Cheapest fix for the tax.
Intermittent 5 s DNS stalls are the UDP/conntrack drop signature; NodeLocal DNSCache is the structural fix (per node cache, no racy cross node hop).
"DNS returns nothing" for a cluster name usually means empty Endpoints (selector/readiness), not broken DNS, check first.
Same pattern everywhere: Consul's names and cloud private zones are the identical shape, private suffix, answers synthesized from live infrastructure state, short TTLs.


Part 14. Outage Anatomy.

Outage Anatomy and Architecture.
Why "it's always DNS," the handful of shapes DNS outages actually take, and how to design a zone, and a 3 a.m. debugging doctrine, that survives them.

Tier: 10/10 Outage Epicenter Lesson handle:

Intuition.

"It's always DNS" is an ops meme, but it's not really a complaint about DNS being badly engineered. DNS is one of the most successful distributed systems ever built, a globally replicated, hierarchical, cached database that has scaled roughly nine orders of magnitude since RFC 1034/1035 without a redesign. The meme is really about position.

DNS sits at the front of every single request. Before your browser can open a TCP connection, before your service can call an API, before your monitoring agent can phone home, something resolves a name. That means DNS is where every other failure first becomes visible. A dead load balancer, a botched BGP announcement, an expired certificate on a management plane, from the outside, all of these often present as "the name doesn't resolve" or "the name resolves but nothing answers." DNS gets blamed the way the messenger gets shot.

But DNS also earns some of the blame honestly, for three structural reasons:
It's global and eventually consistent. One bad record push propagates to thousands of caches you don't control, each holding the mistake until its TTL runs out. There is no "undo" button that reaches into a stranger's cache.
It's cached at many layers (browser, OS, recursive resolver, application runtime, Rung 4). So failures are smeared over time: some users break immediately, some break an hour later, some never notice. That makes outages confusing to diagnose, because the symptom set is inconsistent by design.
It's a dependency of its own repair tools. Your VPN, your SSH bastion, your cloud console, your chat tool for coordinating the incident, they all resolve names too. The nastiest DNS outages are the ones where fixing DNS requires services that need DNS.

Rungs 1, 9 gave you the mechanism. This rung is about judgment: recognizing the recurring outage shapes, designing so they hurt less, and having a debugging doctrine you can execute half asleep.

What's actually happening.

The recurring outage shapes.

Study public postmortems for a few years and the same handful of shapes recur. The names and companies change; the anatomy doesn't.

Shape 1, The bad record push. Someone changes a record (or an automation pipeline does) and the change is wrong: a typo'd IP, an A record pointing at a decommissioned load balancer, a CNAME to a target that no longer exists, a wildcard that swallowed names it shouldn't. The push itself is instant at the authoritative servers; the damage propagates outward as caches expire their old (correct) answer and pick up the new (broken) one. The cruel part is the asymmetry: the rollback propagates on the same schedule. If the record had a long TTL, the world un breaks slowly even after you fix it. This is the most common shape and the one most preventable by process: staged rollout, validation before push, and TTLs deliberately lowered before planned changes (Rung 4's migration strategy).

Shape 2, The expiry. Something time based lapsed. Two dominant sub shapes:
Domain registration expiry. The domain itself lapses at the registrar, the registry pulls the delegation, and the entire zone vanishes from the internet. This has happened to household name companies. It's an org failure (billing email went to a dead mailbox), not a technical one, which is exactly why monitoring must cover it.
DNSSEC signature expiry (Rung 7). RRSIGs have validity windows. If re signing automation dies quietly and signatures expire, every validating resolver starts returning SERVFAIL while non validating resolvers still work fine. The result is the most confusing symptom pattern in DNS: the zone is down for some fraction of the internet and perfectly healthy for the rest, and both groups have dig output "proving" they're right. Botched DNSSEC key rollovers and mismatched DS records in the parent produce the same split. This shape is why many teams that enable DNSSEC treat the signing pipeline as production critical infrastructure with its own alerting.

Shape 3, The self lockout (circular dependency). The most famous modern example is qualitatively this: a large operator's backbone change withdrew the routes to its own authoritative DNS servers, the names for everything, including internal tooling, and reportedly even systems involved in physical building access, stopped resolving, and engineers had to physically reach the machines to recover. You don't need to be a hyperscaler to build this trap. Common small scale versions:
The DNS management console is at dns.example.com, hosted in the zone that's broken.
The VPN endpoint you need to reach the DNS servers is a name in the broken zone.
Your secrets manager (holding the DNS provider API key) is resolved via the broken zone.
Your team coordinates in a chat tool. whose SSO redirects through a name in the broken zone.

The defense is out of band access: literal IP addresses written down somewhere that doesn't need DNS, a break glass credential path, and at least one management path that doesn't traverse your own zone.

Shape 4, The resolver overload cascade. DNS load is normally invisible because caching absorbs almost all of it. Anything that defeats caching converts a trickle into a flood:
An attack or bug generating queries for random nonexistent subdomains punches through caches (every name is unique, nothing is cacheable except the negative answers) and lands every query on the authoritative servers.
A recursive resolver restart, or mass TTL expiry after an outage, produces a thundering herd of cache misses, the "retry storm" where clients, getting SERVFAIL, retry aggressively and multiply the load that caused the SERVFAIL.
In Kubernetes (Rung 9), the multiplier means one misbehaving app can generate five times the query volume you'd naively expect, and conntrack exhaustion turns that into cluster wide resolution flakiness.

The signature of this shape: intermittent SERVFAIL/timeout, latency spikes, and the system getting worse as clients retry. Negative caching (RFC 2308) is your friend here, it's the only thing standing between a random subdomain flood and your authoritative servers, which is why the SOA minimum/negative TTL field is a real operational tuning knob, not trivia.

Shape 5, The provider outage. Your records are perfect, your zone is signed, and none of it matters because your sole managed DNS provider is down, historically, most visibly, under a massive DDoS against the provider itself. The 2016 attack on a major managed DNS provider took a large slice of well known websites offline simultaneously, not because any of them did anything wrong, but because they all had the same single point of failure in their NS records. The lesson that industry actually absorbed from it: authoritative DNS can be multi provider, because the protocol has always supported multiple NS records served by unrelated organizations.

Every DNS outage you will ever debug collapses into one of five shapes, and each shape has a different first move.

Why TTL strategy is a genuine tradeoff, not a setting.

Rung 4 covered mechanics; here's the architect's view. TTL is a dial between two failure modes:
Long TTLs (hours+) make you resilient to Shape 5, if your authoritative servers go dark, the world's caches keep serving your records for hours, and many users never notice. They also reduce authoritative load. The price: Shape 1 mistakes and emergency migrations propagate agonizingly slowly.
Short TTLs (seconds to a few minutes) make changes fast and enable health checked failover, but they turn your authoritative DNS into a hard runtime dependency. If it blips, caches empty within a minute and everything stops resolving. Short TTLs also multiply query volume, which raises cost with managed providers and raises exposure to Shape 4.

There is no universally right answer, which is exactly why it deserves a deliberate policy rather than the provider default. A common, defensible pattern:

And remember the caveat that keeps this humble: TTLs are advisory. Some resolvers clamp them up, some clamp down, and some application runtimes cache forever regardless (the classic JVM pins an IP until restart problem). Design for "most of the world honors TTLs, some of it doesn't."

Resilience architecture: the checklist that postmortems keep re writing.

Every one of these exists because some public postmortem ends with it as an action item.
Multi provider (or provider run anycast) authoritative DNS. List NS records from two unrelated providers, kept in sync (via a primary with AXFR arrangement, or infrastructure as code pushing to both APIs). Resolvers automatically retry across NS records, so losing one provider degrades latency, not availability. If two providers is operationally too heavy, at minimum use a provider whose authoritative fleet is anycast across many sites, that's what makes single provider survivable at all.
Health checked failover with eyes open. DNS based failover (provider polls your endpoint, swaps the record when it fails) works, but it's bounded below by TTL + cache behavior, it's a "minutes" tool, not a "seconds" tool. For seconds level failover you want anycast or load balancers behind a stable name, not DNS gymnastics.
Staged record rollout. Treat DNS changes like code deploys: change goes through review; push to a low traffic name or a subset first where the provider supports weighted answers; verify against the authoritative servers directly with dig (Rung 6); then promote. Never "edit prod zone in the web console at 5 p.m. Friday."
Monitor from outside your own zone. An external probe that resolves your key names through public resolvers, from multiple networks, because your internal monitoring resolves through your internal path and will cheerfully report green during a split horizon or DNSSEC validation outage that only external users see. Also monitor: domain expiry dates, DS/DNSKEY consistency, RRSIG expiry windows, and NS record reachability of each provider independently.
Out of band access. A printed/offline runbook with the literal IPs of DNS provider APIs or your name servers, registrar login path, break glass credentials, and a coordination channel that doesn't depend on your own domain. Test it once a quarter; an untested break glass path is a decorative one.
Deliberate negative caching posture. Know your SOA negative TTL. Too high, and a briefly missing record stays "missing" in caches long after you fix it (a genuinely nasty variant of Shape 1: you added the record, but the world cached the NXDOMAIN). Too low, and you lose your shield against nonexistent name floods.
Common misconception: "We set all our TTLs to 60 seconds, so we can fix any DNS mistake within a minute." Two things are wrong with this. First, short TTLs cut both ways, they make your entire estate dependent on your authoritative DNS answering constantly, converting any provider blip into an instant global outage that long TTLs would have papered over. Second, the world doesn't fully obey you: resolvers that clamp TTLs, ISP caches that hold answers longer, and application runtimes that never re resolve mean the long tail of a bad push outlives your TTL regardless. Short TTLs shrink the blast radius of Shape 1 while enlarging the blast radius of Shape 5. That's a tradeoff to choose per record, not a safety setting.

The self lockout, step by step.

Because Shape 3 is the one that turns a 20 minute incident into an all nighter, it's worth seeing the dependency loop explicitly.

A self lockout isn't one failure, it's the discovery, mid incident, that every repair tool was quietly a client of the thing that broke.

The audit that prevents this takes an afternoon: list every tool you would touch during a DNS incident (VPN, bastion, provider console, registrar, secrets manager, chat, status page, monitoring), and for each one ask "does reaching this require resolving a name in a zone I control?" Every "yes" needs either an out of band alternative or a documented literal IP path. Note the status page especially: hosting status.example.com in the same zone as example.com means your outage announcement goes down with the outage, which is why status pages conventionally live on a completely separate domain and provider.

The workflow (copy this).

The 3 a.m. doctrine. The goal is to classify the outage into a shape in under ten minutes, using dig skills from Rung 6. Run these from a machine outside the affected environment if you possibly can (your laptop on a phone hotspot beats a host inside the broken network).

Step 0, Establish the symptom precisely (2 minutes).

Three outcomes matter: wrong answer ( becomes Shape 1 territory), no answer / NXDOMAIN ( becomes Shape 1 or 2), SERVFAIL or timeout ( becomes Shape 2b, 4, or 5). If public resolvers are fine and only your path is broken, this is a local/split horizon problem (Rung 8), different playbook, much smaller blast radius.

Step 1, Ask the source of truth directly.
Authoritative servers answer with the correct record becomes the record is fine; you're fighting caches (Shape 1 aftermath) or something downstream of DNS entirely. Check TTLs on the cached wrong answers to estimate how long the pain lasts.
Authoritative servers answer with the wrong record becomes Shape 1, live. Fix at the source, then wait out TTLs; consider whether the provider supports any cache purge assistance, but plan as if it doesn't.
Authoritative servers don't answer at all becomes Shape 5 (provider down) or Shape 2a (delegation gone). Distinguish next step.

Step 2, Check the delegation chain.

Walk root becomes TLD becomes your zone (Rung 2/5). If the TLD servers no longer return your NS records, the delegation itself is gone, registrar/registry problem (Shape 2a): check the registrar account, check domain expiry via whois, and brace for a slower fix because registry changes propagate on registry timelines. If the delegation is intact but the delegated servers are dead, it's Shape 5, fail over to your second provider if you have one, or escalate to the provider if you don't.

Step 3, If the pattern is SERVFAIL for some users only, suspect DNSSEC.

If makes the SERVFAIL go away, DNSSEC validation is the failure: look at RRSIG inception/expiration timestamps (expired signatures = Shape 2b) and whether the DS in the parent matches a live DNSKEY (mismatch = botched rollover). Emergency options, in order of preference: fix the signing pipeline; roll signatures forward; as a last resort some operators pull the DS record to go insecure temporarily, a drastic step with its own propagation delay, taken with eyes open.

Step 4, If symptoms are intermittent timeouts under load, hunt the flood.
Check authoritative/resolver query rates and the distribution of query names. A long tail of unique, nonexistent names means a random subdomain flood or a misconfigured client loop; a spike of identical names right after an outage means thundering herd cache refill. Mitigations: rate limit at the edge if your provider supports it, verify negative caching is actually functioning, and in Kubernetes check for the ndots/search domain multiplier and conntrack drops (Rung 9) before blaming upstream.

Step 5, Communicate with TTL math. When you report status, include the propagation reality: "Fixed at source at 03:41; record TTL is 300s, so most users recover by 03:46; long tail caches and pinned runtimes may lag." This single habit prevents the second incident, the one where people think the fix didn't work and start changing more things.

Produce the artifact.

Write a DNS resilience audit + incident runbook for a zone you actually control (a personal domain is fine, the exercise is identical at any scale). One markdown file, two halves:

Half 1, The audit. For your zone, record honestly:
NS records: how many providers? One provider = note it as your Shape 5 exposure.
Every record with its TTL, and a one line justification per TTL ("failover target: 60s" / "MX, never changes: 4h"). No justification = you're running provider defaults; decide deliberately.
SOA negative TTL and whether it's a number you chose.
DNSSEC: enabled? If yes, what re signs the zone, and what alerts if it stops? If no alert exists, that's a finding.
Domain expiry date, and which humans receive the renewal emails.
The self lockout audit: list every tool you'd use in a DNS incident and mark which resolve through your own zone.

Half 2, The runbook. The Step 0, 5 doctrine above, but concretized for your zone: your real NS hostnames and their literal IPs, your registrar's login URL, your provider's API endpoint IP, exact dig commands with your real names filled in, and expected good output pasted in as a baseline. Then test it: turn off Wi Fi DNS or point your resolver at a black hole, and confirm you can execute Step 1 against your authoritative servers using only what's in the file.

Done = a colleague (or you, at 3 a.m., in six months) could classify and begin fixing an outage of your zone using only this document and a laptop on hotspot.

Pitfalls.
Fixing the record and declaring victory immediately. The world recovers on cache schedules, not yours. Announce fix time and expected propagation window, or you'll get "it's still broken" pages that trigger panicked second changes, the classic way one incident becomes two.
Debugging from inside the blast radius. Testing resolution from a host that uses the broken resolver path tells you nothing about what the world sees. First move is always an outside vantage point: public resolvers, external probe, phone hotspot.
Trusting your own monitoring during a DNS incident. If monitoring resolves names through the same infrastructure that's broken, green dashboards are lies of omission. This is why the external, outside your zone probe is non negotiable.
Uniform TTLs as policy. "All records 300s" or "all records 24h" both encode a failure mode. TTL is per record risk allocation; treat it that way.
Enabling DNSSEC without owning the lifecycle. Signing a zone once is easy; the outage comes eighteen months later when the automation that re signs it has silently died and nobody alerts on RRSIG expiry windows. If you can't monitor it, you're arguably safer not signing.
Emergency changes that fight negative caching. If a name was NXDOMAIN and you just created it, resolvers that cached the NXDOMAIN keep serving it for the negative TTL. Creating a new name (never queried, never negatively cached) can beat resurrecting a recently missing one during an emergency.
Assuming the provider console will be reachable. Shape 3 thinking: the console, the API, and your credentials to both must survive your zone being down. Literal IPs and break glass paths, written down, tested.

Terms used.
Blast radius, the scope of what breaks when a given component fails; DNS design is largely blast radius management.
Thundering herd / retry storm, mass simultaneous cache misses or client retries that multiply load on an already struggling system.
Random subdomain flood, attack or bug pattern querying many unique nonexistent names, bypassing positive caches and hammering authoritative servers.
Negative caching, caching of NXDOMAIN/NODATA answers, bounded by the SOA derived negative TTL (RFC 2308; Rung 4).
Self lockout / circular dependency, an outage where the repair tools depend on the broken system.
Out of band access, a management path that doesn't depend on the infrastructure being repaired (literal IPs, offline runbooks, break glass credentials).
Multi provider authoritative DNS, serving one zone's NS set from two or more unrelated DNS operators so a provider outage degrades rather than destroys resolution.
Anycast, announcing the same IP from many locations so queries route to the nearest healthy site; how modern authoritative fleets absorb load and attacks.
Health checked failover, provider side polling that swaps DNS answers when an endpoint fails; effective on TTL timescales, not sub second ones.
DS / DNSKEY / RRSIG, the DNSSEC chain of trust records whose expiry or mismatch produces validating resolver only outages (Rung 7).
Staged rollout, promoting a DNS change through review and partial exposure before it reaches the whole zone.

Going deeper.
RFC 1034 §§ on caching and RFC 2308 (negative caching), the primary sources for why the "smeared over time" failure behavior exists.
Liu & Albitz, DNS and BIND, the operations chapters on SOA tuning, secondaries, and zone maintenance are the canonical treatment of running authoritative DNS without drama.
Public postmortems, read them as a genre. The 2021 outage at a major social media operator (backbone withdrawal becomes authoritative DNS unreachable becomes internal tooling lockout) is the definitive Shape 3 case study; the 2016 DDoS against a major managed DNS provider is the definitive Shape 5 study and the origin of mainstream multi provider practice. Search any large operator's engineering blog for "DNS" plus "incident" and map each writeup onto the five shapes, it works disturbingly often.
Your own providers' documentation on secondary DNS / AXFR support and API driven zone sync, the practical enabler for multi provider setups.
Rungs 4, 6, and 7 of this guide are the load bearing prerequisites for this lesson; if any step of the workflow felt shaky, that's the rung to revisit.

Check yourself.
Name the five recurring DNS outage shapes and the one line first move for each.
Your zone uses a single managed DNS provider with 60 second TTLs everywhere. Which outage shape are you most exposed to, and why do the short TTLs make it worse rather than better?
During an incident, returns SERVFAIL but adding returns the correct answer. What's broken, and what two timestamps/records do you check next?
Why can creating a brand new hostname sometimes restore service faster than fixing a recently deleted one?
What makes a status page hosted at status.example.com an architectural mistake, and what principle does the mistake violate?

Answers
Bad record push, fix at the authoritative source, then communicate TTL based recovery timing. Expiry (domain registration or DNSSEC signatures), check whois/registrar for the former, RRSIG validity windows and DS/DNSKEY match for the latter. Self lockout, stop trying in band paths and go to the out of band runbook (literal IPs, break glass credentials). Resolver overload cascade, find the flood source (unique name distribution vs. thundering herd) and rate limit/fix the client. Provider outage, fail over to the second provider, or escalate if you don't have one.
Shape 5, provider outage. Short TTLs mean the world's caches empty within a minute of the provider going dark, so resolution fails globally almost immediately, long TTLs would have let cached answers carry most traffic through a provider blip. Short TTLs shrink Shape 1's blast radius but enlarge Shape 5's.
DNSSEC validation is failing: disables checking, so the data is reachable but the proof is bad. Check the RRSIG inception/expiration timestamps (expired signatures = re signing pipeline died) and whether the DS record in the parent zone matches a currently published DNSKEY (mismatch = botched key rollover).
Negative caching. A recently deleted (or never yet created) name that was queried recently has its NXDOMAIN cached in resolvers for the negative TTL, and fixing the record doesn't purge those caches. A brand new name has never been queried, so no resolver holds a negative answer for it, it works everywhere immediately.
It's a self lockout (Shape 3) waiting to happen: when example.com's DNS breaks, the page announcing the outage breaks with it. It violates the principle that incident response infrastructure must be out of band, independent of the systems it exists to report on, which is why status pages conventionally live on a separate domain with a separate DNS provider.

TL;DR.
"It's always DNS" because DNS fronts every request: it's where all failures first appear, plus it fails in its own special cached, eventually consistent way.
Five outage shapes cover almost everything: bad record push, expiry (domain or DNSSEC), self lockout, overload cascade, provider outage.
Cached failures are smeared over time, fixes propagate on the world's TTL schedule, not yours; always announce fix time plus propagation window.
TTLs allocate risk per record: short = fast fixes but hard dependency on your provider; long = provider blip immunity but slow rollbacks. Choose per record, never by default.
Negative caching cuts both ways: it's your shield against nonexistent name floods and the reason a just created record can stay "missing."
DNSSEC's dominant failure is lifecycle rot, expired RRSIGs or DS/DNSKEY mismatch producing SERVFAIL for validating resolvers only; is the diagnostic tell.
Audit for self lockout: any repair tool that resolves through your own zone needs an out of band alternative with literal IPs written down and tested.
Resilience checklist: multi provider (or anycast) NS, staged record rollout, monitoring from outside your zone (including expiry dates and RRSIG windows), out of band runbook.
3 a.m. doctrine: compare your path vs. public resolvers becomes ask authoritative servers directly becomes the delegation becomes test for DNSSEC becomes hunt floods if intermittent.
Debug from outside the blast radius; a laptop on a phone hotspot outranks any host inside the broken network.


Part 15. Debug.

DNS: Debugging at Staff Level.
The 3 a.m. doctrine for the internet's most outage prone dependency: classify the failure into one of a small set of shapes before you touch anything, because DNS is global, cached, and eventually consistent, every mistake you make propagates to caches you don't control and un makes on the same slow schedule.

Debugging DNS is unlike debugging code because there is nothing you can single step. The truth is distributed across thousands of caches, several authoritative servers, a delegation held at a registrar, and your own machine's resolver, and each layer fails independently and on its own clock. Worse, the system is eventually consistent by design, so the symptom set is deliberately inconsistent: some users break instantly, some an hour later, some never. The staff level skill isn't cleverness with dig (that's Rung 6 mechanics); it's discipline of order, knowing what to look at first and why, so you spend your minutes narrowing the search space instead of chasing a symptom that was never the cause. This playbook is that discipline.

How this layer fails.

DNS failures are not a formless cloud. Study enough postmortems and the same handful of shapes recur, the companies change, the anatomy doesn't. Naming the shape is 80% of the fix, because each shape has a different first move and, critically, a different answer to the question "will waiting help?"

The bad record push. Someone (or an automation pipeline) changes a record and it's wrong, a typo'd IP, an A record pointing at a decommissioned load balancer, a CNAME to a target that no longer exists, a wildcard that swallowed names it shouldn't. The push is instant at the authoritative servers, but the damage propagates outward as caches expire their old (correct) answer and pick up the new (broken) one. The cruel asymmetry: your rollback propagates on the same schedule, so a long TTL record un breaks slowly even after you've fixed it. Most common shape, most preventable by process.

The expiry. Something time based lapsed. Two dominant sub shapes with very different blast radii. Domain registration expiry, the domain lapses at the registrar, the registry pulls the delegation, and the entire zone vanishes for everyone. It's an org failure (billing email to a dead mailbox), which is exactly why it blindsides technical teams. DNSSEC signature expiry, RRSIGs have validity windows; if the re signing automation dies quietly, every validating resolver starts returning SERVFAIL while non validating resolvers stay perfectly fine. That produces the single most confusing symptom in DNS: the zone is down for a fraction of the internet and healthy for the rest, and both groups have dig output "proving" they're right.

The self lockout (circular dependency). The outage where fixing DNS requires services that themselves need DNS. The DNS console is at dns.example.com inside the broken zone; the VPN endpoint you need is a name in the broken zone; the secrets manager holding the provider API key resolves through the broken zone; the chat tool for coordinating the incident SSO redirects through it. This is the shape that turns a 20 minute incident into an all nighter, because you discover the dependency loop mid incident, one dead tool at a time.

The overload cascade. DNS load is normally invisible because caching absorbs nearly all of it, so anything that defeats caching converts a trickle into a flood. A bug or attack querying random nonexistent subdomains punches straight through positive caches (every name is unique, nothing is cacheable) and lands every query on the authoritative servers. A resolver restart or mass TTL expiry after an outage produces a thundering herd of cache misses, and clients getting SERVFAIL retry aggressively, multiplying the very load that caused the SERVFAIL. In Kubernetes (Rung 9), the multiplier turns one misbehaving app into five times the query volume, and conntrack exhaustion turns that into cluster wide flakiness. The signature: intermittent SERVFAIL/timeout, latency spikes, and the system getting worse as clients retry.

The provider outage. Your records are perfect, your zone is signed, and none of it matters because your sole managed DNS provider is unreachable, historically, most visibly, under a massive DDoS against the provider itself. Nothing you did was wrong; you simply had a single point of failure in your NS records.

The near invisible ones worth naming because they masquerade as the above: split horizon divergence (Rung 8), where the same name legitimately answers differently by network position, so two engineers are both "right" and neither is debugging the same system; primary/secondary disagreement, where a forgotten SOA serial bump or a broken AXFR leaves authoritative servers serving different data and users get coin flip answers; and the pinned runtime, where a long lived application (the classic JVM pins an IP problem) resolved once at startup and will never re resolve no matter how correct DNS becomes.

The triage sequence.

The first fifteen minutes, in order. The order is not arbitrary, each step is chosen to cut the largest ambiguity first and to avoid the cardinal sin of "fixing" something that was never broken.

First: establish the symptom from outside the blast radius. Before anything else, resolve the name from a vantage point that doesn't use the broken path, a laptop on a phone hotspot beats any host inside the affected network. Run your own path, then two unrelated public resolvers. Why first: a host using the broken resolver tells you nothing about what the world sees, and your own monitoring resolves through the same infrastructure that may be down. You must know whether this is global or local to you before you can pick any other move, those have entirely different playbooks and blast radii. Three outcomes steer everything after: a wrong answer, no answer / NXDOMAIN, or SERVFAIL / timeout.

Second: ask the source of truth directly, and read the aa flag. Find the zone's nameservers  and query each one directly. Why second, and why it's the hinge of the entire investigation: this single comparison classifies the incident and answers "will waiting help?" definitively. Authoritative shows the wrong answer with aa set becomes the zone data is wrong, fix it at the source, and no amount of waiting will ever help. Authoritative shows the right answer with aa set but your resolver disagrees becomes it's a stale cache, and waiting (or flushing what you control) is exactly the fix. Authoritative doesn't answer at all becomes the servers are unreachable or the delegation is gone, and you branch to step three. Doing this before editing anything is what separates a staff engineer from someone frantically re saving a record that was already correct.

Third: if the source is unreachable, walk the delegation. from the root. Why here: a plain recursive query structurally hides the walk, so a broken or stale referral in the parent is invisible until you trace it. If the TLD servers no longer return your NS records, the delegation itself is gone, a registrar/registry problem on registry timelines (check whois, check expiry). If the delegation is intact but the delegated servers are dead, it's a provider outage, fail over to your secondary if you have one.

Only after these three do you branch into the specialist paths: the SERVFAIL for some users DNSSEC check, or the intermittent under load flood hunt. The reason for this strict order is economic, steps one through three are cheap, fast, and each eliminates a huge region of the possibility space, whereas the specialist paths are expensive and only worth entering once triage has pointed at them.

Localizing the fault.

DNS gives you an unusually clean bisection because the resolution walk is a linear chain of caches between you and the truth, and dig lets you tap the chain at any point. The search space is: browser cache becomes OS/stub cache becomes recursive resolver cache becomes authoritative server becomes the zone data itself. Every arrow is a cache you can bypass, and the localization strategy is binary search along that chain.

The one cut that halves everything: with the aa flag. This jumps you straight to the far end of the chain. If the authoritative answer is right, the entire fault is somewhere in the caches between you and it, you've eliminated the zone data and the delegation in one command. If the authoritative answer is wrong, every cache in the middle is faithfully serving a mistake and you've eliminated the entire caching chain, the fault is the data (or, one step further out, the delegation feeding a stale authoritative). One query, half the search space gone, and the aa flag is the proof you actually reached the end rather than a cache impersonating it.

Cutting the caching half. Once you know the authoritative is correct and a cache is lying, localize which cache by walking outward from the source. Compare dig against your resolver, against, against, each holds an independent countdown, and a TTL that resets to its full value proves you hit the authoritative (or a just refreshed cache) while a counting down TTL proves a cache. If dig at every resolver is correct but the app still fails, the remaining cache is below dig's reach: the OS stub cache, the browser, or a pinned application runtime, bisect that half with resolvectl/ and an app restart.

Cutting the delegation half. When the authoritative is unreachable or the NS records look wrong, bisects the tree, root becomes TLD becomes zone. The referral at each tier tells you exactly how far down the delegation is intact and where it breaks. The sharpest cut here is comparing the parent's referral NS set against the child zone's own NS set; a mismatch localizes the fault to the boundary between registrar and DNS host, which no other probe reveals.

Cutting by vantage point. When the fault is "some users, not others," the bisection axis isn't the cache chain, it's the population. Split by resolver (validating vs non validating becomes suspect DNSSEC), by network position (inside vs outside a VPN becomes suspect split horizon), and by which authoritative answered (query every NS in the set becomes a disagreeing secondary localizes it to zone transfer lag). The trick is realizing the search space is people, not machines, and choosing the axis that cleaves the affected group from the healthy one.

The hard bugs.

The DNSSEC validation split. SERVFAIL for the fraction of users behind validating resolvers, perfect health for everyone else, and each group's dig "proves" the other is wrong. This is a heisenbug of population, not timing. How a staff engineer corners it: the tell is returns SERVFAIL but (checking disabled) returns the answer, that pins it to validation in one comparison. Then localize the snapped link: read RRSIG inception/expiration timestamps (expired = the re signing pipeline died quietly, often eighteen months after someone enabled DNSSEC and forgot it) and check whether the DS record in the parent still matches a live DNSKEY (mismatch = a botched key rollover). delv/dnsviz render the whole chain so you're not hand correlating timestamps across three queries.

The stale negative cache resurrection. You created a record to fix an outage, and it's still broken for a chunk of the internet. The trap: the name was NXDOMAIN before, resolvers negatively cached the nonexistence (RFC 2308, bounded by the SOA negative TTL), and creating the record doesn't reach into those caches. How a staff engineer corners it: recognize the fingerprint (you added a name and it's still "missing," rather than changed a name), check the SOA negative TTL to bound how long the pain lasts, and, the counterintuitive move, reach for a brand new name that was never queried when possible during an emergency, because it carries no negative cache anywhere and works instantly everywhere.

The primary/secondary coin flip. Users get the right answer or the wrong one at random, "works for me" is technically true for everyone, and it's maddeningly non reproducible. The cause is authoritative servers serving different data, a forgotten SOA serial bump or a broken AXFR left a secondary stale. How a staff engineer corners it: never check only one authoritative. Query every NS in the set explicitly and compare; a disagreement pins it immediately, and the SOA serial on each server tells you which is behind and whether zone transfer is the culprit.

The pinned runtime. dig shows the correct new address from every resolver, the DNS is provably fixed, and the application still hammers the old IP. The cause lives entirely outside DNS: a long lived runtime (the classic JVM caches forever behavior, or any app that resolved once at startup) never re resolves. How a staff engineer corners it: notice that the DNS layer is clean (aa flagged answers all correct) yet the app misbehaves, stop debugging DNS, and restart the app or fix its resolver caching configuration. The discipline is resisting the pull to keep digging at a layer you've already proven healthy.

The self lockout. Not one bug but a discovery mid incident: every repair tool was quietly a client of the thing that broke. You reach for the VPN, its endpoint is a name in the dead zone. You try the provider console, same zone. You open the secrets manager for the API key, same zone. How a staff engineer corners it: the defense is entirely pre incident (out of band runbook, literal IPs, break glass credentials), but during one, the move is to stop attempting in band paths the instant the pattern appears and switch to the out of band doctrine, recognizing the shape fast is the difference between a 20 minute fix and an all nighter.

False trails.

"It hasn't propagated yet." The single most expensive false trail in DNS, because people say it in three different situations and in two of them it's flatly wrong. There is no propagation push, nothing is sent anywhere; there are only independent caches each waiting out their own TTL. If the authoritative server (the aa flagged answer) shows old data, nothing is propagating: your change never landed, and waiting is pure superstition. If the delegation is broken, waiting makes it worse as caches of the good data expire. "Propagation" is only the right story when the authoritative is correct and caches are counting down. Never accept it, yours or a provider support script's, until you've personally seen the correct answer with aa set.

SERVFAIL read as "the domain doesn't exist." SERVFAIL means the resolver failed to produce an answer, unreachable authoritatives, broken delegation, or DNSSEC validation failure. It is never a statement about the name existing. Only NXDOMAIN asserts nonexistence (and even that can be a stale negative cache entry). Treating SERVFAIL as "gone" sends people to recreate records that already exist.

dig looks right, so DNS is the problem elsewhere, or DNS is fine, so the app must be. dig deliberately bypasses the OS stub cache, the browser, and pinned runtimes. dig showing the new answer proves the DNS is correct and says nothing about why the app still fails, that's usually a local cache or a pinned runtime, not DNS at all. The inverse trap: assuming a clean dig from your box means the world is fine, when split horizon or a VPN swapped resolver means you're simply not seeing what others see.

Debugging from inside the blast radius. Testing resolution from a host that uses the broken resolver path, and trusting your own monitoring during a DNS incident. If the box (or the dashboard) resolves through the same infrastructure that's broken, green is a lie of omission. The false comfort of an internal all clear has ended more than one investigation prematurely.

Blaming upstream for a self inflicted flood. Intermittent timeouts get pinned on "the provider is flaky" when the real cause is a client generating a random subdomain flood or the multiplier in Kubernetes turning one app into five times the query volume. The system getting worse under retries is the tell that the load is the problem, not the provider.

looks clean, so the delegation is fine for everyone. follows one path through each server set; a broken server it didn't happen to pick still bites a fraction of real resolvers. A clean trace means "fundamentally sound," not "every server healthy."

When to stop debugging.

Root cause is a luxury; availability is the job. A staff engineer knows the moment to stop explaining the outage and start stopping it, and the trigger is simple: if you can mitigate faster than you can root cause, mitigate now and investigate after. DNS makes this call sharper than most domains because the fixes are slow (cache TTLs mean recovery runs on the world's clock, not yours), so every extra minute of root causing is a minute added to the tail of the outage.

Concrete stop and stabilize triggers:
You've classified the shape but not the precise cause. If step two proved the record is wrong, fix the record now, you don't need to know whether it was a typo, a bad Terraform apply, or the wrong console. Correct the data, then investigate the how afterward, because the world starts recovering the moment you push.
The mitigation is cheaper than the diagnosis. Failing over to a secondary provider, rolling a DNSSEC signature forward, or (as a drastic last resort, eyes open) pulling the DS record to go temporarily insecure can restore service while you still don't fully understand the failure. If a validating resolver only outage is hurting real users and the signing pipeline will take an hour to fix, stabilize first.
You're in a self lockout. Stop trying in band paths the instant the pattern appears. Switch to the out of band runbook rather than burning the outage window discovering, one dead tool at a time, that everything depends on the broken zone.
The clock is against you. A change with a long TTL means even a correct fix recovers slowly. That's an argument to push the mitigation sooner, not to keep theorizing, the propagation tail is fixed, so the only variable you control is when it starts.

Preserving evidence while you stabilize. Mitigation must not destroy the forensics, and DNS evidence is perishable, caches expire, RRSIG windows roll, query floods subside. Before you change anything, capture the proof: the full dig output (status, flags, all four sections) from your path and from the authoritative, the if delegation was involved, the RRSIG/DS timestamps if DNSSEC was implicated, and a snapshot of authoritative query rates if a flood was in play. Note the exact fix time. Then, the habit that prevents the second incident, communicate with TTL math: "Fixed at source at 03:41; record TTL is 300s, so most users recover by 03:46; long tail caches and pinned runtimes may lag." Announcing the fix and the propagation window stops the panicked "it's still broken" pages that trigger a second round of changes on top of the first. Stabilize, preserve, communicate the timeline, root cause at leisure once the bleeding has stopped.

See also./tools.md, the instrument panel these moves are executed with./concepts.md, the ten rung ladder the failure shapes map onto.
L06, Debugging with dig, the deep mechanics behind every dig move here.
L10, Outage Anatomy and Architecture, the five outage shapes and the resilience design that prevents them./incident response/ index.md, the general incident doctrine this specializes for DNS./tcp tls quic/ index.md, the transport layer DNS sits in front of, and the next suspect when a name resolves but nothing answers./kubernetes/ index.md, CoreDNS, and the cluster scale flavor of the overload cascade.


Part 16. Tools.

DNS: Tools.
The staff engineer's instrument panel for DNS, every tool exists to answer one question about the resolution walk (Rung 2): is the data wrong, is a cache stale, or is the delegation broken, and the skill is reaching for the right one before you've burned an hour on the wrong theory.

DNS debugging has an unusual property: there is no single "system" to observe. The truth is smeared across thousands of caches you don't control, several authoritative servers you might, a delegation maintained at a registrar, and your own machine's resolver stack, each of which can lie to you independently. So the toolbox isn't a pile of utilities; it's a set of vantage points, and mastery is knowing which vantage point each tool gives you. dig (Rung 6) is the centerpiece, but a staff engineer carries five or six instruments and knows the exact question each one answers that the others cannot.

The toolbox at a glance.

Core tools, deeply.

dig, the wire truth interrogator.

What it is. dig builds and sends its own DNS packets and prints the response with almost no interpretation, you are reading the RFC 1035 message format nearly verbatim. That rawness is the whole point: nslookup historically massaged output, dig shows you the header flags, the four sections, the rcode, and the remaining TTL exactly as they came off the wire.

How a staff engineer actually uses it. Not as a lookup tool, as an impersonation tool. The tutorial teaches; the staff move is to pick exactly which party in the resolution walk answers you, then reading three things before anything else: the status (NOERROR / NXDOMAIN / SERVFAIL), the aa flag (did this come from the source or through a cache?), and the TTL (is it counting down, which proves you're hitting a cache?). A junior runs dig and reads the IP. A staff engineer runs dig and reads the provenance of the IP. The aa flag is the single most valuable bit in DNS debugging, an answer without it passed through at least one cache and cannot be trusted as current truth.

One power move. and confirm aa in the reply. This one command classifies almost every incident: wrong answer with aa set means fix the zone, waiting will never help; right answer with aa set but wrong via your resolver means stale cache, go wait it out. It collapses the ambiguous "it hasn't propagated yet" into a decision you can act on in sixty seconds. Never accept "wait for propagation", yours or a provider support script's, until you've personally seen the correct answer with aa set.

Its blind spot. dig deliberately ignores your operating system's resolver machinery. It does not consult the OS stub cache, doesn't honor systemd resolved's per interface DNS or search domains, and knows nothing about the browser cache or a long lived application runtime that resolved once at startup and pinned the answer forever. So dig showing the correct new address proves the DNS is fixed, it says nothing about why your app still hits the old one. For that half of reality you need resolvectl / and, often, an app restart., the delegation walker.

What it is. A mode where dig performs the entire iterative walk itself: it queries a root server, follows the referral to the TLD servers, follows that referral to your zone's nameservers, and prints every handoff. It's the resolution walk from Rung 2 rendered in real records, cache free.

How a staff engineer actually uses it. As the definitive test for delegation problems, the failure class that a plain recursive query structurally cannot show you. When you ask your resolver for a name, it hides the walk; a lame or stale referral in the parent is invisible. puts every handoff on screen, and the staff level read is the comparison: the NS set the parent  hands out in its referral versus the NS set your zone publishes about itself. Those two are maintained by different parties in different places, the registrar versus your DNS host, and drift between them is a slow motion outage that only surfaces here.

One power move. When an authoritative server times out or the NS records look wrong, from the root tells you whether the servers even still point at your nameservers. If the parent's referral names servers that no longer host your zone, a decommissioned provider, a lapsed account, resolvers following that referral fail no matter how perfect your real zone is. That's lame delegation, and it's fixed at the registrar/parent, not in your zone file, a distinction that saves you from editing records that were never the problem.

Its blind spot. follows one path through each server set. A broken server it happened not to pick can still lurk and bite a fraction of real resolvers. It also uses its own iterative logic, not your production resolver's, so a resolver specific quirk (aggressive caching, a forwarder in the middle) won't reproduce. Treat a clean as "the delegation is fundamentally sound," not "every server is healthy."

resolvectl / / nslookup, the machine's eye view.

What it is. Tools that resolve through (or alongside) the operating system's real machinery, honoring per interface DNS servers, search domains, and the local cache that dig bypasses. resolvectl on systemd Linux, in PowerShell, and the more limited nslookup as the universal fallback on a bare box.

How a staff engineer actually uses it. To answer the question dig refuses to: what does this machine actually do with this name? An enormous share of "DNS is broken" reports are really "this host is using a resolver you didn't expect", a VPN pushed DNS server, a Docker embedded resolver, a corporate proxy, or systemd's local stub at 127.0.0.53. shows which DNS servers each interface is genuinely using; runs the resolution the way the OS would, search domains and all. The staff division of labor: dig interrogates DNS itself; resolvectl / interrogate your machine's view of DNS. When two engineers get different answers, the first move is comparing the line in each of their digs, but the second is checking the system resolver, because the machine may be routing around what you think you configured.

One power move. On a "dig shows the new IP but the app still fails" incident, (or checking VPN/Docker context) reveals the actual resolver in play, and clears the local layer dig never touched. This is how you close the gap between "DNS is correct" and "the box behaves."

Its blind spot. These tools show you your machine's reality only. They tell you nothing about what other networks, other resolvers, or the authoritative source hold, so they can confirm a local problem but never rule out a global one. And nslookup specifically doesn't expose flags or sections cleanly and has no; its "Non authoritative answer" label is just its confusing phrasing for "no aa flag."

whois and the registrar console, the domain's life support monitor.

What it is. whois queries registry/registrar records: is the domain registered, when does it expire, and what nameservers does the registry believe are authoritative? The registrar console is where the delegation (the parent's NS records) actually lives.

How a staff engineer actually uses it. As the first stop when a zone vanished for everyone, not just some resolvers. The nastiest version of this, a household name company going fully dark, is almost never a technical DNS failure; it's a lapsed registration because the renewal email went to a dead mailbox. whois tells you the domain's expiry date and whether the registry still delegates to your nameservers. If the delegation was pulled at the registry, no amount of zone file heroics matters, and the fix runs on registry timelines, which are slower than you want at 3 a.m.

One power move. Check domain expiry before an incident, on a schedule, but during one, whois distinguishes Shape 2a (registration/delegation gone, everyone down) from Shape 5 (provider down, records fine but servers unreachable). Those look identical from a browser and have completely different fixes.

Its blind spot. whois tells you what the registry records, it says nothing about whether your authoritative servers are answering correctly, whether the zone data is right, or what caches hold. It's a check on the top of the tree, not the contents of your zone. Registration can be perfectly healthy while every record inside is wrong.

delv and dnsviz, the DNSSEC chain inspectors.

What it is. DNSSEC aware tools that don't just fetch records but validate the chain of trust (Rung 7): root trust anchor becomes DS in the parent becomes DNSKEY becomes RRSIG over each RRset. delv performs the same validation a validating resolver does and tells you whether the chain is intact; dnsviz visualizes the entire chain and flags exactly which link is broken.

How a staff engineer actually uses it. When the incident has the DNSSEC signature, SERVFAIL for some users (the ones behind validating resolvers) while everyone else is fine, and (checking disabled) makes the answer reappear. That split is the most confusing symptom pattern in DNS: two groups of users with dig output each "proving" they're right. is the fast tell that validation is the culprit; delv/dnsviz are how you find which link snapped, expired RRSIG (the re signing pipeline died quietly), or a DS record in the parent that no longer matches a live DNSKEY (a botched key rollover).

One power move. After confirms DNSSEC is the failure, use dnsviz's chain view (or delv's validation output) to read the RRSIG inception/expiration windows and the DS to DNSKEY match directly, instead of hand correlating timestamps across three separate dig queries. It turns "DNSSEC is broken somewhere" into "the ZSK signature expired at 02:00."

Its blind spot. These tools answer only the "is the cryptographic chain valid?" question. A zone with DNSSEC perfectly intact can still serve wrong data, sit behind a broken delegation, or be down at the provider. Don't let a green DNSSEC report end the investigation, it rules out one shape, not the other four.

External / multi vantage probes, the rest of the world view.

What it is. Resolution observed from networks that aren't yours: public resolvers, distributed measurement platforms like RIPE Atlas, and "DNS propagation checker" services that query many resolvers at once. A laptop on a phone hotspot is the humblest and often most important member of this category.

How a staff engineer actually uses it. To escape the trap of trusting a single vantage point. Your internal monitoring resolves through your internal path and will cheerfully report green during a split horizon (Rung 8) or DNSSEC validation outage that only external users suffer. Comparing your path against two unrelated public resolvers instantly tells you whether a problem is global or local to you, and comparing many resolvers scopes propagation, since "propagation" is really just millions of independent caches each waiting out their own TTL timer, watching several of them lets you estimate time to convergence instead of guessing.

One power move. During an incident, debug from outside the blast radius first: dig from a phone hotspot beats any host inside the broken network, because a host using the broken resolver path tells you nothing about what the world sees. This single habit prevents hours of chasing a local artifact as if it were global.

Its blind spot. External probes see the aggregate but rarely the cause, they tell you that answers differ across the world, not why. And propagation checkers can mislead: a green result from a resolver that happened to never cache the old answer looks like "propagated" when a neighboring cache still holds the stale record. Use them to scope and confirm, then go back to authoritative dig for the root cause.

Authoritative query logs and tcpdump, the last resort observers.

What it is. Query logging or analytics on your authoritative servers/provider (what names are being asked, and at what rate) and packet capture on port 53 (tcpdump/Wireshark) to watch the actual UDP/TCP exchange.

How a staff engineer actually uses it. Query rate and query name distribution are the fingerprint of an overload cascade (Shape 4): a long tail of unique, nonexistent names means a random subdomain flood punching through your positive caches; a spike of identical names right after an outage means a thundering herd cache refill. You can't diagnose that flood from dig, you need to see what the servers are actually being asked. tcpdump on port 53 is the floor beneath every other tool: when a resolver isn't the one you configured, when EDNS/UDP fragmentation causes silent truncation, or when you need to prove a packet is even leaving the box, the capture doesn't lie.

One power move. When answers are intermittently timing out and getting worse under retries, pull the distribution of query names before touching anything upstream, it distinguishes "we're under a unique name flood, negative caching is our only shield" from "we're refilling caches after a blip and clients are retry storming," which have opposite mitigations.

Its blind spot. These are heavy, low level, and local to one server or one host. They tell you nothing about caches elsewhere or the delegation, and packet capture especially can drown you in detail for problems the higher level tools would have solved in one command. Reach for them only when the vantage point tools have genuinely run out.

Choosing under pressure.

"I changed a record and it's still showing the old value." Reach for first, and read the aa flag. This is the fork in the entire road: authoritative shows the new value becomes stale cache, wait it out (and scope it with public resolvers); authoritative shows the old value becomes your change never landed, stop waiting and go find the wrong console/unsaved edit/misdirected automation. Do not run a propagation checker first, it can't tell you which of these two you're in, and they have opposite responses.

"The whole site is down, nothing resolves." Split immediately on for whom. and from outside your network: if public resolvers also fail, it's global; if only your path fails, it's local/split horizon (Rung 8) with a far smaller blast radius. If global, whois the domain (registration/delegation gone?) and + query each authoritative directly (provider down?). The tool order is dictated by the shape you're triaging toward, not habit.

"It works for some people and not others." Suspect two things and test both fast. First, DNSSEC: returns SERVFAIL but works becomes validation failure, escalate to delv/dnsviz. Second, split answers between authoritatives: query every NS in the set, if a secondary disagrees with the primary, it's zone transfer lag or a forgotten SOA serial bump, and users get coin flip answers depending on which server their resolver hit.

"Resolution is flaky and slow, and getting worse." Skip dig at the record and go to the servers' own view: query rate and name distribution from authoritative logs, and in Kubernetes (Rung 9) check the multiplier and conntrack drops before blaming upstream. Flaky and worsening under load is the overload cascade fingerprint, and the record itself is usually fine.

Setup that pays rent.

The incident is not the time to add logging. Everything here is configured before you need it, because DNS failures are global, cached, and often lock you out of the very tools you'd use to instrument reactively.
External, outside your zone monitoring. An automated probe that resolves your key names through public resolvers, from multiple networks, because internal monitoring resolves through the internal path and reports green during exactly the outages (split horizon, DNSSEC validation) that only outsiders see. This is the single highest value pre instrumentation in DNS.
Monitor the things that expire. Domain registration date (and which humans receive the renewal emails), RRSIG validity windows if you sign, and DS/DNSKEY consistency between parent and child. Every one of these is an org/lifecycle failure that presents as a total technical outage, and every one is trivially alertable in advance.
A written, tested out of band runbook. The literal IPs of your nameservers and provider API, the registrar login path, break glass credentials, and expected good dig output pasted in as a baseline, all in a document that doesn't itself depend on your zone resolving. Audit for self lockout (Shape 3): list every tool you'd touch in a DNS incident and mark which resolve through a zone you control; every "yes" needs an out of band alternative. An untested break glass path is a decorative one.
Deliberate, per record TTL policy, decided in calm. TTL is per record risk allocation, not a default: short TTLs shrink the blast radius of a bad push but make your whole estate dependent on your provider answering constantly; long TTLs survive provider blips but make rollbacks slow. Lower TTLs in advance of planned migrations, then raise them after. Choosing this during an incident is choosing it too late.
A known, deliberate negative caching posture. Know your SOA negative TTL and whether you chose it. Too high and a briefly missing record stays "missing" in caches long after you fix it; too low and you lose your only shield against nonexistent name floods (Shape 4).
Provider query logging/analytics enabled. So that when the overload cascade comes, the name distribution data you need to diagnose it already exists instead of being something you scramble to turn on mid flood.

See also./concepts.md, the ten rung ladder these tools operate on./debug.md, the staff level debugging playbook that puts these instruments in sequence.
L06, Debugging with dig, the deep, worked treatment of dig as a debugger.
L07, DNSSEC in Plain English, the chain of trust delv/dnsviz inspect.
L10, Outage Anatomy and Architecture, the resilience setup that pays rent.


Part 17. Dictionary.

DNS, Dictionary.

Every technical term the ladder leans on, in plain English. Alphabetized.

A record, Maps a domain name to an IPv4 address. The most basic "name becomes number" row in the phone book.

AAAA record, Maps a domain name to an IPv6 address. Same job as an A record, four times wider addresses ("quad A").

anycast, A routing technique where many servers around the world share one IP address, and the network delivers your packet to the nearest one. How root servers and big DNS providers survive load and stay fast.

authoritative server, A nameserver that holds the actual records for a zone and answers for them as the source of truth, rather than repeating cached answers from someone else.

AXFR (zone transfer), The operation where a secondary server copies an entire zone from a primary. How multiple authoritative servers stay in sync.

CAA record, Lists which certificate authorities are allowed to issue TLS certificates for a domain. A guardrail against mis issued certs, checked by CAs before issuance.

cache poisoning, Tricking a resolver into caching a forged answer, so everyone downstream gets sent to the attacker's address until the lie expires. The attack DNSSEC was built to stop.

CNAME record, An alias: "this name is really that other name, go look there." Two hard rules: a CNAME can't coexist with other records at the same name, and it can't live at the zone apex (the bare domain).

conditional forwarding, Resolver configuration that sends queries for specific zones to specific servers (e.g., "anything ending in corp.internal goes to the office DNS"). A common building block of split horizon setups.

CoreDNS, The DNS server that ships as the default inside Kubernetes clusters. It answers queries by reading cluster state (services, pods) instead of static zone files.

delegation, A parent zone handing responsibility for a subtree to child nameservers via NS records. The mechanism that makes DNS a distributed system instead of one giant file.

dig, The standard command line tool for asking DNS questions and seeing the raw answers. Flags like, and let you query any party in the resolution path directly.

DNSKEY record, Publishes a zone's public signing keys so validators can check its signatures. One link in the DNSSEC chain of trust.

DNSSEC, Extensions that cryptographically sign DNS records so resolvers can verify answers weren't forged or tampered with. It proves authenticity and integrity, not privacy, anyone can still read the traffic.

DoH / DoT (DNS over HTTPS / TLS), Encrypting the transport between your machine and the resolver so eavesdroppers can't read or modify queries in flight. Complements DNSSEC: DoH/DoT is the envelope, DNSSEC is the seal.

DS record, A hash of a child zone's key, published in the parent zone. It's how trust hops across a delegation boundary in DNSSEC.

FQDN (fully qualified domain name), A complete name all the way to the root, like www.example.com., the trailing dot is the (usually invisible) root. Anything shorter is relative and subject to search domain guessing.

glue record, An IP address for a nameserver stored in the parent zone, needed when the nameserver's own name lives inside the zone it serves. Breaks the chicken and egg ("to find ns1.example.com I must first resolve example.com").

headless service, A Kubernetes service with no virtual IP: a DNS lookup returns all the individual pod IPs instead of one ClusterIP. Used when clients need to pick or enumerate backends themselves.

hosts file, A local text file mapping names to IPs, checked before DNS. The pre DNS ancestor of the whole system, and still handy for testing overrides.

iterative query, A query where the server answers with the best referral it has ("I don't know, but ask them") rather than chasing the answer itself. What recursive resolvers use as they walk down the tree.

KSK / ZSK (key signing key / zone signing key), DNSSEC's two key split: the ZSK signs the zone's records day to day, while the KSK signs the keys themselves and is what the parent's DS record vouches for. Lets you rotate the working key without bothering the parent.

lame delegation, A delegation pointing at a server that doesn't actually answer authoritatively for the zone. Names half break: some queries work (via the good servers), some fail, seemingly at random.

MX record, Says which mail servers accept email for a domain, with priorities. Why "the website works but email is down" is possible, web and mail are separate rows.

ndots, A resolver setting: names with fewer than this many dots get the search domains appended and tried first. Kubernetes sets ndots:5, so a lookup of an external name burns through several doomed cluster suffix queries before the real one.

negative caching, Caching the absence of a record: a resolver remembers an NXDOMAIN and keeps saying "doesn't exist" until the negative TTL passes (governed by the SOA minimum field, per RFC 2308). Why querying a name before you create it can bite you.

NodeLocal DNSCache, A Kubernetes add on that runs a small DNS cache on every node so pods query locally instead of crossing the network for each lookup. Sidesteps the conntrack/UDP flakiness that plagues busy clusters.

NS record, Names the authoritative nameservers for a zone. Present in both the parent (where it performs the delegation) and the child (where it states the truth).

NXDOMAIN, The response code meaning "this name does not exist at all." Distinct from a name that exists but has no records of the requested type.

PTR record, The reverse lookup: maps an IP address back to a name. Used by mail servers, logging, and diagnostics; lives in special reverse zones.

recursive resolver, The server that does the full resolution walk on your behalf, root, TLD, authoritative, then caches the result. Usually run by your ISP, your company, or a public service like 1.1.1.1 or 8.8.8.8.

referral, A non answer that points you closer to the answer: "I don't host that zone, but these nameservers do." The glue of the iterative walk down the tree.

registrar, The company you rent a domain name from (e.g., Namecheap). It submits your nameserver choices to the registry; it doesn't have to be the company hosting your DNS records.

registry, The organization operating a TLD's zone (e.g., Verisign for.com). It publishes the delegations registrars submit.

resolv.conf, The classic Unix file declaring which resolver a machine uses, plus search domains and options like ndots. In Kubernetes, each pod gets one generated to point at cluster DNS.

resource record (RR), One entry in DNS: a name, a type, a TTL, and a value. Everything DNS serves is made of these.

root servers, The 13 named server clusters (a.root servers.net through m, each anycast into many real machines) at the top of the tree. They don't know your website, they know who runs each TLD.

RRset, All records of the same name and type, treated as one unit. Matters because DNSSEC signs whole RRsets, not individual records.

RRSIG record, A DNSSEC signature over an RRset, made with the zone's private key. Expired RRSIGs are a classic outage: validating resolvers throw the zone away with SERVFAIL.

search domains, Suffixes the resolver appends to short names before trying them as is (type db, it tries db.corp.example.com first). Convenient, and a multiplier of wasted queries in Kubernetes.

SERVFAIL, The response code meaning "something went wrong trying to resolve this", the server couldn't get an answer, couldn't reach the authoritative servers, or DNSSEC validation failed. The vaguest and most investigation worthy status.

SOA record, The zone's title page: primary server, admin contact, serial number, and the timers (refresh, retry, expire, minimum) governing zone transfers and negative caching. One per zone, at the apex.

split horizon DNS, Serving different answers for the same name depending on who's asking (inside vs outside the network). Also called split brain; implemented with views or separate internal servers.

SRV record, A record that says where a named service lives: host, port, priority, and weight. Used by protocols like SIP and LDAP, and by Kubernetes for named ports on services.

stub resolver, The minimal DNS client built into your OS. It doesn't walk the tree itself; it asks a recursive resolver and trusts the reply.

TLD (top level domain), The rightmost label.com.org.io, country codes. Each TLD's servers hold the delegations for every domain registered under it.

trust anchor, The public key a validator trusts axiomatically, for DNSSEC, the root zone's key, shipped with resolver software. Every validation chain must trace back to it.

TTL (time to live), The number of seconds a cached answer may be reused before it must be re fetched. Low TTLs mean fast change propagation and more query load; high TTLs mean the opposite, and every cache between you and the truth honors its own copy.

TXT record, Free text records attached to a name. In practice the workhorse for machine readable claims: SPF, DKIM, domain ownership verification.

UDP port 53, DNS's home: queries normally travel as single UDP packets to port 53, falling back to TCP for large answers (common with DNSSEC) or zone transfers.

validating resolver, A recursive resolver that checks DNSSEC signatures before returning answers. If validation fails, it returns SERVFAIL rather than serve a possibly forged record.

views, A nameserver feature (notably in BIND) that selects which version of a zone to serve based on the client's source address. The standard implementation of split horizon.

zone, The portion of the DNS tree one organization administers as a unit, stored in a zone file and served by its authoritative servers. A domain and its zone differ when subtrees are delegated away.

zone apex, The root name of a zone itself (example.com, not www.example.com). Where the SOA and NS records live, and where CNAMEs are forbidden.

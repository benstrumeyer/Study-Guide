# DNS — Turning a Name Into an Address

> **The name is not the address**: every hostname you type must be translated into a numeric IP address before a single byte of your request can travel across the network — and that translation is a multi-step conversation with a hierarchy of servers, each caching its answer on a sticky note that expires after a fixed lifetime.

**Tier:** Novice  ·  **Lesson handle:** A `dig` trace of a real name's full resolution path with TTLs read off, plus a short cut-over runbook for changing an A record with minimal downtime.

---

## Intuition

Imagine the world's phone system before smartphones — the era of printed phone directories. You need to call a pizza place called "Sal's on Main Street." You don't have the number memorized. So you call the operator. The operator doesn't have every number in the world either, but she knows which regional directory to consult. She calls the regional operator, who points her to the local directory, which has Sal's number. She reads it to you, and — crucially — she jots it on a sticky note on her desk so that the next five callers who ask for Sal's get an instant answer without the full chain of calls.

That sticky note has a timestamp on it. After two hours it's assumed stale and thrown away. The *next* caller after that will trigger the full chain again.

This is almost exactly how the Domain Name System works. The "directories" are organized in a strict tree: a handful of root directories at the top, then directories for each top-level domain (.com, .org, .net, .io, and so on), then the specific directories for each organization that has registered a domain. When you type `www.example.com` into your browser, a chain of operators — called **resolvers** — walks that tree, collects the answer, writes it on a sticky note with a timer called a **TTL**, and hands it back to you.

The critical insight, the one that trips up most people when they try to change a DNS record: the sticky notes are everywhere, in caches you don't control, and you cannot peel them off remotely. You can only wait for them to expire. This means the *old* TTL — the one in effect *before* you make a change — determines how long your change takes to become visible across the internet. Lowering the TTL after you've already made the change is useless; the sticky notes already on desks say what they say. The only way to shorten the rollout window is to lower the TTL *before* the change, wait for the old high-TTL entries to expire, and only then flip the record.

Keep that image — scattered sticky notes with timers — in your head throughout this lesson. Every paragraph will make more sense with it.

---

## What's actually happening

### The cache chain: four layers before a packet moves

When your browser needs to resolve `api.example.com`, it doesn't go straight to the internet. It first checks a short chain of local caches, and only escalates if each level is cold.

**Browser cache.** Modern browsers maintain their own small DNS cache, separate from the operating system. If you visited `api.example.com` recently and the TTL on the record hasn't expired, the browser answers from memory without asking anyone. This cache is intentionally short-lived and is flushed when the browser closes (behavior varies, but it's never the durable layer). On Chrome you can inspect it at `chrome://net-internals/#dns`.

**OS resolver cache.** If the browser cache misses, the browser asks the operating system's stub resolver. The OS keeps its own cache, consulted before any network call goes out. On macOS this is managed by `mDNSResponder`; on Windows by the DNS Client service; on Linux it depends on whether `systemd-resolved` or `nscd` is running. When developers say "I flushed DNS" and run a command like `sudo dscacheutil -flushcache` on macOS, this is the cache they're clearing — though they may not realize the browser has its own separate one.

**Recursive resolver (your ISP or a public resolver).** If the OS cache misses, a query leaves your machine entirely. It goes to the **recursive resolver** — a full-service DNS server whose job is to do the work of walking the hierarchy on your behalf. Your ISP assigns one automatically via DHCP; many users override this with a public option. This resolver maintains its own cache, shared across all its users. If a million people use the same resolver and one of them just looked up `api.example.com`, everyone else gets the cached answer until the TTL expires. This shared nature is why resolver cache state matters at scale — a popular resolver's cached view can take a long time to flush even after a TTL expires, because the TTL restarts on every cache hit.

**The hierarchy itself.** If the recursive resolver's cache is cold for this name, it must walk the tree. That walk is the next section.

### The hierarchy: root, TLD, authoritative

The DNS namespace is a tree. At the very top sit the **root servers** — a small set of highly distributed server clusters identified by letters A through M. Every recursive resolver ships with the IP addresses of the root servers hard-coded or periodically updated (the "root hints file"). The root servers don't know the IP address of `api.example.com`, but they know where the `.com` TLD servers live.

**Root servers → TLD servers.** The recursive resolver asks a root server: "Who handles `.com`?" The root server responds with an **NS record** (name server record) pointing to the `.com` TLD servers operated by Verisign. This is called a **referral** — the root server is not answering the question, it's delegating it downward.

**TLD servers → authoritative servers.** The resolver now asks a `.com` TLD server: "Who handles `example.com`?" The TLD server responds with another NS record pointing to whatever name servers `example.com` has registered with its registrar (for example, `ns1.examplehosting.com` and `ns2.examplehosting.com`). Again, a referral, not an answer.

**Authoritative servers → the actual record.** The resolver asks one of those authoritative servers: "What is the address of `api.example.com`?" The authoritative server holds the **zone** for `example.com` — the complete set of DNS records for that domain — and it returns the definitive answer: an A record (or AAAA record) with the IP address and a TTL.

The resolver now has its answer. It caches it for the duration of the TTL, returns it to the OS, which caches it, which returns it to the browser, which caches it. The packet can finally move.

```mermaid
sequenceDiagram
    participant Stub as Stub Resolver
    participant Rec as Recursive Resolver
    participant Root as Root Server
    participant TLD as .com TLD Server
    participant Auth as Authoritative Server
    Stub->>Rec: Resolve api.example.com
    Rec->>Root: Who handles .com?
    Root-->>Rec: Referral to .com TLD servers
    Rec->>TLD: Who handles example.com?
    TLD-->>Rec: Referral to example.com authoritative servers
    Rec->>Auth: What is api.example.com?
    Auth-->>Rec: A record, TTL 300
    Rec-->>Stub: 203.0.113.42, TTL 300
```
*Each referral hands the query one level deeper into the tree; only the recursive resolver ever talks to root and TLD servers.*

### Recursive vs iterative resolution

There are two models for how a resolver can do its job, and confusing them leads to muddy mental models.

**Iterative resolution** is what the recursive resolver does when its cache is cold. It performs each referral step itself, getting back a pointer from each server and then making the next query on its own. The client (your OS stub resolver) makes a single request and waits; all the round-trips to root, TLD, and authoritative servers are done by the recursive resolver internally. The stub resolver never speaks directly to root or TLD servers.

**Recursive resolution** refers to the recursive resolver's promise to the stub resolver: "Give me a name, I'll give you a complete answer." From the stub resolver's perspective it's a simple one-query-one-answer exchange. The recursion happens inside the recursive resolver.

In practice: your laptop has a stub resolver (it delegates all work), your ISP or public DNS service has a recursive resolver (it does the walking), and the root/TLD/authoritative servers respond iteratively with referrals or final answers.

### Record types: A, AAAA, CNAME, NS

DNS is a general key-value store keyed on (name, type, class). The type determines what the value means. You need to know four types cold:

**A record.** Maps a hostname to an IPv4 address. `api.example.com. 300 IN A 203.0.113.42` means: the IPv4 address for `api.example.com` is `203.0.113.42`, and this answer is valid for 300 seconds. One name can have multiple A records pointing to different addresses — a crude form of load distribution.

**AAAA record.** The same concept for IPv6 addresses. Pronounced "quad-A." As IPv6 deployment has grown, most production hostnames have both A and AAAA records, and resolvers return both; the client picks based on what the network supports (typically via the Happy Eyeballs algorithm, but that's beyond this rung).

**CNAME record.** An alias. `www.example.com CNAME example.com` means: "to resolve `www.example.com`, go resolve `example.com` instead, then use that answer." CNAMEs are chains — the resolver follows them until it reaches an A or AAAA record. They're commonly used to point subdomains at CDN or platform hostnames without hardcoding an IP address.

One hard constraint: **a CNAME cannot exist at the zone apex** — the bare domain itself (`example.com`). The zone apex must have an SOA record (start of authority) and NS records, and a CNAME at the same name would conflict. This is why DNS providers invented proprietary record types with names like ALIAS or ANAME: they behave like CNAMEs but are resolved server-side by the authoritative server so that the apex can return a real IP. Standard CNAME at the apex will silently break things or be rejected by authoritative servers.

**NS record.** Declares which name servers are authoritative for a zone. `example.com NS ns1.examplehosting.com` appears both in the parent zone (the `.com` TLD servers know it) and in the zone itself. When you change your registrar's delegation to point to a different hosting provider's name servers, you're changing these NS records in the TLD zone. NS-record changes propagate on TLD TTLs, which can be long.

**MX and TXT records exist but are out of scope for this rung.** MX records specify mail servers; TXT records are free-form text used for SPF, DKIM, domain verification tokens, and other out-of-band signaling. You'll encounter them — just know they exist and that TXT in particular is a grab-bag for anything that doesn't fit a typed record.

### TTL: the cache lifetime, not a broadcast signal

TTL stands for Time To Live. It is a number of seconds attached to every DNS record. When a resolver caches a record, it sets a countdown. When the countdown hits zero, the cached entry is discarded. The next query after expiration triggers a fresh lookup.

This is the most important operational concept in DNS, and the most commonly misunderstood.

TTL is not a push notification. There is no mechanism in DNS for an authoritative server to reach out and tell resolvers "hey, I just changed this record, please update your cache." There are no DNS webhooks, no invalidation signals. The authoritative server can only answer queries. It has no directory of who is holding stale entries.

When you change a DNS record, you have changed the answer that the authoritative server will give to *future* queries. Everyone who already has a valid cached entry — browser, OS, recursive resolver at an ISP, recursive resolver at a CDN, another recursive resolver somewhere across the world — will continue using the old value until their TTL countdown reaches zero.

The phrase "waiting for DNS to propagate" is everywhere and it is subtly wrong. DNS records do not propagate outward from the authoritative server; resolvers pull the new value on their next cache miss. What you are really waiting for is for every cache holding the old value to expire. The rollout window is controlled by the TTL that was in effect *at the moment you made the change*, not the TTL you set on the new record.

This is why the operational sequence matters so much.

### The operational rule: lower TTL before the cut-over

Say the A record for `api.example.com` currently has a TTL of 86400 seconds (one day). You plan to change the IP address in 48 hours as part of a migration. Here is the trap:

If you change the record now, resolvers that just refreshed their cache won't re-query for up to 86400 more seconds — a full day. During that day, a significant fraction of your users will reach the old server. If you've already shut the old server down, those users get errors.

Here is the correct sequence:

1. **T-48h:** Change the TTL on the existing A record from 86400 to something short — 300 seconds is common, 60 is aggressive. Do not change the IP address yet. You are only shortening the sticky note's expiry time.
2. **Wait 24–48 hours.** Why? Because some resolver may have just cached the record with the old 86400 TTL right before your change. You must wait at least as long as the old TTL before you can be confident all caches have expired and re-fetched the new short TTL. (If the old TTL was 1 day, wait at least 1 day before you cut over.)
3. **Verify.** Query from multiple resolvers to confirm they're all returning TTL 300 now.
4. **Cut over:** Change the A record to the new IP address.
5. **Monitor.** Watch error rates, health checks, logs. The new IP should be live within 300 seconds for any resolver.
6. **Restore TTL.** Once traffic is stable on the new server and the old server is decommissioned, raise the TTL back to 86400 (or whatever is appropriate). Short TTLs mean more DNS queries, which is fine but not free.

Notice that step 2 is the one people skip. "I already lowered the TTL" they say, and immediately change the IP. But resolvers that cached the record with the old TTL just before step 1 are still holding it for nearly 24 more hours. Skipping the wait period is the most common DNS migration mistake.

### Negative caching: "no such record" is also cached

When a resolver queries an authoritative server for a name that doesn't exist — a nonexistent subdomain, a misspelled hostname — the authoritative server returns an NXDOMAIN (non-existent domain) response or a NODATA response (name exists but no records of the requested type). These negative results are also cached, for a duration specified by the zone's **SOA record** (specifically the MINIMUM field in the SOA, capped by any explicit negative TTL).

This matters for debugging and for cut-overs in the opposite direction — adding a new record where none existed. If a resolver has cached NXDOMAIN for `newfeature.example.com`, it will return that negative answer to all clients for the duration of the negative TTL, even after you've added the record to your authoritative server. You cannot push the positive answer into the resolver; you must wait for the negative cache entry to expire.

In practice, negative TTLs are often shorter than positive TTLs (zone operators set them low precisely because negative answers are less predictable), but they can still be surprisingly long — anywhere from a minute to an hour or more on poorly configured zones.

The operational implication: if you're debugging "why can't my service resolve this hostname I just created?" and the answer seems like it should be there, check for negative caching. Run `dig` from multiple resolvers and see if some return NXDOMAIN while others return the correct answer. If so, you're watching the negative TTL expire across the distributed cache ecosystem.

### Why "DNS propagation" is a misleading frame

The propagation metaphor implies a push: the authoritative server announces its new record to the world, and it slowly spreads like a broadcast. This leads to learned helplessness — "I just have to wait for it to propagate, nothing I can do." It also leads to wrong debugging moves: people check the authoritative server, see the new record there, and assume the update is "propagating" when really they should be asking "what TTL were caches holding when the change was made?"

The pull model is more accurate and more actionable: the authoritative server holds the new record immediately. Every individual cache on the planet will pick it up when its TTL expires and it queries again. Some caches expire in 5 minutes, some in 24 hours. The distribution of cache expiry times across the internet is determined by the old TTL, not by anything the authoritative server broadcasts.

Understanding the pull model lets you:
- Predict exactly when 99% of the internet will have the new value (old TTL + a little time for slow resolvers).
- Debug discrepancies: if you're seeing the new IP from your home but your colleague in another country is still hitting the old server, their ISP's resolver is holding the old entry with remaining TTL.
- Take control of the rollout window by pre-lowering the TTL.

---

## The workflow (copy this)

The following steps let you trace a real name's resolution path and plan a safe cut-over.

### Part A: Trace a name with dig

**Step 1: Install dig (if needed).** On macOS and most Linux distributions, `dig` is already available. On Windows, it ships with BIND for Windows, or you can use the WSL subsystem, or online web-based dig tools if you only need spot checks.

**Step 2: Do a basic lookup.**
```
dig api.example.com
```
This asks your configured recursive resolver for the A record. Look at the ANSWER SECTION. You'll see:
```
api.example.com.  300  IN  A  203.0.113.42
```
The fields, left to right: name, TTL (in seconds, as seen by this resolver — it may be counting down from the original value), class (always IN for internet), type (A), and the value. The TTL shown is the *remaining* TTL in the resolver's cache, not the original value set by the authoritative server.

**Step 3: Look at the AUTHORITY and ADDITIONAL sections.** When the answer isn't in cache and must be fetched, or when you query with certain flags, you'll see the NS records for the zone in the AUTHORITY section and the glue addresses for those name servers in ADDITIONAL.

**Step 4: Trace the full hierarchy with +trace.**
```
dig +trace api.example.com
```
This instructs `dig` to perform iterative resolution itself, bypassing the resolver cache and walking from the root down. You'll see each step printed in sequence: the root server's referral to the `.com` TLD servers, the TLD server's referral to `example.com`'s authoritative servers, and the authoritative server's final A record with the TTL set by the zone operator. This is the authoritative TTL — the original value before any resolver countdown.

**Step 5: Query a specific record type.**
```
dig api.example.com AAAA
dig example.com NS
dig www.example.com CNAME
```
Adding the record type after the name restricts the query. Useful for checking whether the IPv6 record exists, seeing which name servers are delegated for a zone, or confirming an alias is set up correctly.

**Step 6: Query a specific resolver.**
```
dig @8.8.8.8 api.example.com
dig @1.1.1.1 api.example.com
```
The `@` flag directs the query to a specific resolver. During a migration this lets you compare what different resolvers are seeing — your local ISP resolver vs a public one vs a resolver in another region (accessible via online tools). Discrepancies reveal which caches still hold the old value.

**Step 7: Check TTL from the authoritative server directly.**
```
dig @ns1.examplehosting.com api.example.com
```
If you know the authoritative name server (from the NS record lookup), you can query it directly and see the configured TTL without any cache countdown. This is the ground truth.

---

## Produce the artifact

Below is the complete dig-trace template and the cut-over runbook. Fill in your real hostname and record values.

````
## DNS Trace — [hostname]
Date: [YYYY-MM-DD]

### 1. Basic lookup (recursive resolver)
```
$ dig [hostname]
```
Answer section record:
  Name:    [hostname].
  TTL:     [N] seconds remaining in cache
  Type:    A (or AAAA / CNAME)
  Value:   [IP address or target]

### 2. Full trace (iterative, bypasses cache)
```
$ dig +trace [hostname]
```
Root referral → TLD: [which TLD servers were listed]
TLD referral → Authoritative: [which NS records appeared]
Authoritative answer:
  Name:    [hostname].
  TTL:     [N] seconds (authoritative, not counting down)
  Type:    A
  Value:   [IP address]

### 3. Cross-resolver check
```
$ dig @8.8.8.8 [hostname]    TTL: [N]  Value: [IP]
$ dig @1.1.1.1 [hostname]    TTL: [N]  Value: [IP]
$ dig @[local-isp-resolver]  TTL: [N]  Value: [IP]
```
Discrepancies (different IPs or very different TTLs): [yes/no — note them]

### 4. NS records for zone
```
$ dig [zone apex] NS
```
Authoritative name servers: [list them]

### 5. Negative cache check (if debugging missing record)
```
$ dig [hostname]    → NXDOMAIN or NODATA?
```
Negative TTL from SOA: [N] seconds

---

## Cut-Over Runbook — Changing A record for [hostname]
Current IP:  [old IP]
New IP:      [new IP]
Current TTL: [e.g., 86400 seconds]

### T-48h (or T minus [old TTL] at minimum)
[ ] Lower TTL on [hostname] A record from [old TTL] to 300 seconds.
    Do NOT change the IP address yet.
[ ] Confirm change is live on authoritative server:
      dig @[authoritative-ns] [hostname]  → TTL should be 300

### T-24h (wait for old-TTL caches to expire)
[ ] Query from multiple resolvers — all should now show TTL ~300:
      dig @8.8.8.8 [hostname]
      dig @1.1.1.1 [hostname]
[ ] Confirm no resolver is still returning TTL > 300.

### T-0 (cut-over)
[ ] Change A record IP from [old IP] to [new IP] on authoritative server.
[ ] Immediately verify on authoritative:
      dig @[authoritative-ns] [hostname]  → should return [new IP]
[ ] Within 5 minutes, verify on public resolvers:
      dig @8.8.8.8 [hostname]  → [new IP]
      dig @1.1.1.1 [hostname]  → [new IP]
[ ] Monitor health checks / error rate for 30 minutes.
[ ] Keep old server running and routing traffic until TTL window passes.

### T+30min (post-cut-over)
[ ] Confirm traffic on old server has dropped to near zero.
[ ] Check logs on new server — traffic should be arriving.

### T+stable (restore TTL)
[ ] Raise TTL on [hostname] back to [desired long TTL, e.g., 3600 or 86400].
[ ] Confirm authoritative server reflects new long TTL.
[ ] Decommission old server if no longer needed.
````

---

## Pitfalls

**Pitfall 1: Lowering the TTL after the change.**
The tell: you flip the IP address and then realize the TTL is still 86400, so you lower it in the same change batch. This does nothing for anyone who cached the record before your change. Their countdown is ticking from the old high TTL. The window to the new IP could be up to a full day.
Fix: Always lower the TTL in a separate step, at least [old TTL] seconds before you plan to flip the record. Never bundle the TTL change and the value change.

**Pitfall 2: Ignoring browser and OS caches when debugging.**
The tell: you change a record, wait for what feels like forever, check a public dig tool and see the new IP, but your browser still hits the old server. You blame "DNS propagation."
Fix: Flush your OS DNS cache (the command varies by OS), close and reopen the browser, or try the hostname from an incognito window or a different browser. The public dig tool goes through a resolver; your browser has its own separate cache that the resolver result doesn't update retroactively.

**Pitfall 3: Putting a CNAME at the zone apex.**
The tell: you want `example.com` (the bare domain) to alias to your CDN or load balancer hostname rather than hardcode an IP. You add a CNAME record for `example.com` pointing to `cdn.provider.com`. It seems to work in one resolver but breaks SOA/NS lookups and causes intermittent failures.
Fix: Use your DNS provider's ALIAS or ANAME record type (names vary by provider) for the zone apex. These are proprietary extensions that behave like a CNAME but are resolved server-side before the answer is returned, so the apex still presents a real IP. Standard CNAME at the apex is explicitly prohibited by DNS standards.

**Pitfall 4: Forgetting negative caching when a new record doesn't appear.**
The tell: you add a new subdomain (`newfeature.example.com`) to your zone. It returns NXDOMAIN from most resolvers even though you can confirm the record is there on the authoritative server. You wonder if you misconfigured the zone.
Fix: Run `dig +trace newfeature.example.com` to confirm the authoritative server returns the record. If it does, the resolvers returning NXDOMAIN have cached a negative answer from a query that ran before you added the record. Check the SOA's negative TTL (`dig example.com SOA`, look at the MINIMUM field). Wait that many seconds, then recheck. There's no shortcut.

**Pitfall 5: Trusting a single resolver's view as global truth.**
The tell: you're debugging a failed deployment and you run `dig api.example.com` from your laptop and get the new IP, so you conclude "DNS is fine." But users in other regions are still hitting the old server and getting errors.
Fix: Check from multiple resolvers — use `dig @8.8.8.8`, `dig @1.1.1.1`, and at minimum one browser-based dig tool that uses a geographically different vantage point. Different ISP resolvers cache independently. What your local resolver sees right now may differ from what a resolver on another continent sees. During a migration, divergence is expected and normal; what matters is whether it narrows over the TTL window.

**Pitfall 6: Confusing the CNAME chain with the resolved address.**
The tell: you run `dig www.example.com` and see a CNAME record in the ANSWER section. You assume that means DNS isn't resolving correctly because there's no IP. You file a ticket.
Fix: A CNAME in the ANSWER section is correct — it just means the resolver followed the chain and is showing you the steps. Look for the final A or AAAA record at the bottom of the ANSWER section. If `dig` returns only a CNAME and no A record, *that's* the problem: the alias target has no A record (or the chain is broken). Trace the full chain with `dig @[authoritative] [cname-target] A`.

---

## Terms used

- **DNS (Domain Name System):** The hierarchical, distributed system that translates human-readable hostnames like `api.example.com` into machine-usable IP addresses. Operates as a global database organized into a tree of zones.

- **resolver:** Any component that answers DNS queries. The term is broad; context usually narrows it to either a stub resolver or a recursive resolver.

- **stub resolver:** The minimal DNS client built into the operating system. It receives hostname queries from applications, forwards them to the configured recursive resolver, and caches results in the OS cache. It does not walk the DNS hierarchy itself.

- **recursive resolver:** A full-service DNS server that accepts queries from stub resolvers and walks the root/TLD/authoritative hierarchy as needed, caching results to serve future queries. Operated by ISPs, public services, or enterprise networks.

- **authoritative server:** The DNS server that holds the definitive, writable records for a specific zone. When a recursive resolver reaches the end of the hierarchy, it queries an authoritative server for the final answer. Changes to DNS records are made on the authoritative server.

- **root server:** One of a small set of globally distributed DNS server clusters that hold the root zone — the top of the DNS tree. Root servers answer queries with referrals to TLD servers. Their addresses are hard-coded in resolvers via a root hints file.

- **TLD (Top-Level Domain):** The rightmost label in a domain name: `.com`, `.org`, `.net`, `.io`, `.uk`, and so on. TLD servers are operated by the registry for that TLD and hold NS records pointing to authoritative servers for each registered domain.

- **zone:** A contiguous portion of the DNS namespace managed as a unit, typically by one organization. A zone has authoritative name servers (NS records), a start of authority (SOA record), and all the resource records for hostnames in that portion of the tree.

- **A record:** A DNS record type mapping a hostname to an IPv4 address. The most common record type for directing traffic to a server.

- **AAAA record:** A DNS record type mapping a hostname to an IPv6 address. Named "quad-A" because IPv6 addresses are 128 bits, four times the 32-bit IPv4 address.

- **CNAME (Canonical Name record):** A DNS alias. A CNAME record maps one hostname to another hostname, and the resolver follows the chain until it reaches an A or AAAA record. Cannot be placed at a zone apex.

- **NS record (Name Server record):** A DNS record declaring which server(s) are authoritative for a zone. Appears both in the parent zone (as a delegation) and within the zone itself. Changing NS records is how you move a domain to a different DNS hosting provider.

- **MX record:** A DNS record type specifying the mail server(s) responsible for accepting email for a domain. Out of scope for this rung but worth knowing exists.

- **TXT record:** A free-form text DNS record used for SPF email authentication, DKIM keys, domain verification tokens for third-party services, and many other out-of-band purposes. Out of scope for this rung.

- **TTL (Time To Live):** A number of seconds attached to each DNS record. Resolvers and caches use it as a cache lifetime: they may serve the cached record for this many seconds before discarding it and re-fetching. The TTL is set by the zone operator on the authoritative server. The remaining TTL visible in a resolver's response counts down from the original.

- **negative caching:** The practice of caching a negative result — an NXDOMAIN (no such domain) or NODATA (no records of that type) response — for a TTL specified in the zone's SOA record. Prevents repeated queries for names that don't exist, but can delay visibility of newly added records.

- **propagation:** Commonly used (but misleading) term for the delay between changing a DNS record and all resolvers worldwide returning the new value. In reality, records do not propagate outward; resolvers pull the new value when their cached entry expires. The "propagation window" is determined by the old TTL.

- **dig:** A command-line DNS query tool. Sends queries to DNS servers and displays the full response including ANSWER, AUTHORITY, and ADDITIONAL sections with record types, values, and TTLs. The `+trace` flag enables iterative resolution from the root, bypassing resolver caches.

---

## Going deeper

**Read:**
- The `dig` man page (`man dig`) covers every flag. Focus on `+trace`, `+short`, `+norecurse`, and `@server` — those four cover 80% of debugging scenarios.
- RFC 1034 and RFC 1035 are the foundational DNS specifications. They're long but sections 2–4 of RFC 1034 cover the tree model and resolver behavior in plain language that has aged well.
- Your DNS hosting provider's documentation for their ALIAS/ANAME record type (if you need to point a zone apex at a dynamic hostname).

**Practice:**
- Pick three real hostnames — one with a short TTL, one with a long TTL, one that uses a CNAME chain — and run `dig +trace` on each. Read every line of the output and map it to the hierarchy stages from this lesson.
- Find a domain you control, lower its TTL, wait, verify with cross-resolver queries, then raise it again. Do this with no other changes to build muscle memory for the TTL management workflow before a real migration is on the line.
- Use `dig @8.8.8.8` and `dig @1.1.1.1` on the same hostname and compare TTL values. If one is much lower than the other, infer when each resolver last refreshed its cache.

**Bridge to Rung 4 — TCP:**
With an IP address in hand from the DNS resolution, the client now faces a new problem: IP addresses identify machines on the network, but they don't guarantee reliable delivery of data. The internet's packet layer (IP) drops, reorders, and duplicates packets freely. Before your HTTP request can travel to the server at that IP, a reliable byte stream must be constructed on top of the unreliable packet layer. That is the job of TCP — and its foundation, the three-way handshake, begins with the IP address you just resolved. Rung 4 opens the moment the resolver returns `203.0.113.42` and your OS reaches for a socket.

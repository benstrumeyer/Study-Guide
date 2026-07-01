# DNS — Turning Names Into Addresses, and the TTL Trap
> **Names are not addresses**: DNS is a globally distributed lookup table — and its caching layer means "I changed the record" and "everyone sees the new address" are separated by time you have to plan around.

**Tier:** Novice  ·  **Lesson handle:** Use `dig` to trace a name's full resolution path, read the records and their TTL values, and then write a short runbook for changing a record with minimal downtime — explaining the TTL-lowering step and why propagation is really cache expiry, not "spreading."

---

## Intuition

Imagine your city has a giant phone book — but no single copy covers the whole world. Instead, there is a hierarchy of directories. The top directory only knows which regional offices handle which countries. The regional offices only know which local publishers handle which companies. The local publisher finally has the actual number.

When you dial a name like `www.example.com`, your computer does not magically know where that machine lives. It asks a nearby **resolver** — usually one run by your ISP or configured in your OS — to look it up. That resolver walks the directory hierarchy on your behalf:

1. "Root, who handles `.com`?"
2. "`.com` registry, who handles `example.com`?"
3. "Authoritative server for `example.com`, what is the address of `www.example.com`?"

The resolver collects the final answer — say, `93.184.216.34` — and hands it back to your application. Your application then opens a TCP connection to that IP. DNS never actually carries your web traffic; it is purely a lookup service.

Now the caching part. Each answer comes with an expiry time — the **TTL** (time to live), measured in seconds. The resolver remembers the answer for that long before asking again. Your OS has its own cache on top of that. Your browser may have yet another one. This is efficient: if a million users visit `example.com`, the root servers are not asked a million times.

The trap is the flip side. When you update a record in your DNS registrar's control panel, you are updating the authoritative source. But every resolver that cached the old answer will keep serving it until its TTL expires. There is no "push." There is no "propagation" spreading your change across the internet like a wave. There is only cache expiry, happening independently, at different times, for different resolvers around the world. The right mental model: **you did not broadcast a change; you published a new answer and waited for the old leases to expire.**

This is why the first thing a DNS migration runbook says is: *lower your TTL days before you move.*

---

## What's actually happening

### The hierarchy

DNS is a tree rooted at a single point: the **root zone**, whose servers are identified by letters (the "root servers"). Below the root are **top-level domains** (TLDs): `.com`, `.net`, `.io`, `.uk`, and so on. Each TLD has a **registry** that maintains a list of which **authoritative name servers** are responsible for each registered domain. The registrar (where you bought the domain) tells the registry which name servers to use; those servers hold your actual records.

When a resolver needs to resolve `www.example.com.` from scratch, the walk looks like this:

```
Stub resolver (your OS)
    │  "What is www.example.com?"
    ▼
Recursive resolver (e.g., 8.8.8.8 or your ISP's)
    │  checks its cache — miss
    │
    ├─► Root server: "Who handles .com?"
    │       → "ns1.gtld-servers.net" (the .com TLD nameserver)
    │
    ├─► .com TLD server: "Who handles example.com?"
    │       → "ns1.example.com, ns2.example.com" (authoritative NSes)
    │
    └─► ns1.example.com: "What is www.example.com?"
            → "93.184.216.34, TTL 3600"
    │
    ◄── resolver returns answer to stub
    ◄── OS returns answer to application
```

The **stub resolver** is the tiny DNS client baked into your OS. It does almost nothing — it passes queries to the configured recursive resolver and caches very briefly. The **recursive resolver** does the real work of walking the hierarchy.

### The fully-qualified domain name (FQDN)

`www.example.com.` — note the trailing dot — is technically the full address. The dot is the root. DNS parsers strip it for display, but it matters when writing zone files. The labels are read right-to-left: root → `com` → `example` → `www`.

### Record types

A DNS zone is a collection of **resource records** (RRs). Each record has: name, TTL, class (almost always `IN` for Internet), type, and type-specific data.

| Type   | What it stores | Typical use |
|--------|---------------|-------------|
| **A**  | IPv4 address (32-bit) | Map a hostname to an IP |
| **AAAA** | IPv6 address (128-bit) | Same, for IPv6 |
| **CNAME** | Canonical name (alias) | Point one name at another name |
| **MX** | Mail exchanger + priority | Tell senders which server handles email |
| **NS** | Name server hostname | Delegate a zone to authoritative servers |
| **TXT** | Arbitrary text | SPF, DKIM, domain ownership proofs |
| **SOA** | Start of Authority | Zone metadata: primary NS, admin email, serial, TTL defaults |
| **PTR** | Reverse pointer | IP → hostname (reverse DNS) |
| **SRV** | Service + port + priority | Service discovery (used by SIP, XMPP, some internal systems) |

**A record** — the workhorse:
```
www.example.com.  3600  IN  A  93.184.216.34
```
You can have multiple A records for the same name; resolvers return all of them and clients pick one (often the first, sometimes round-robined).

**CNAME** — "go look up this other name instead":
```
blog.example.com.  3600  IN  CNAME  www.example.com.
```
A resolver that hits a CNAME must follow the chain and resolve the target name too. This is why CNAMEs cannot coexist with other records at the same name, and why you cannot CNAME the zone apex (`example.com.` itself) — the apex must host NS and SOA records. Some DNS providers offer a proprietary "ALIAS" or "ANAME" record that behaves like a CNAME at the apex by resolving behind the scenes.

**MX** — mail routing:
```
example.com.  3600  IN  MX  10  mail1.example.com.
example.com.  3600  IN  MX  20  mail2.example.com.
```
Lower priority number = preferred. Sending servers try the lowest number first, fall back to higher numbers.

**TXT** — freeform text, increasingly load-bearing:
```
example.com.  3600  IN  TXT  "v=spf1 include:_spf.google.com ~all"
```
SPF, DKIM public keys, Google Site Verification tokens, and Let's Encrypt DNS-01 challenge responses all live here.

**NS** — delegation:
```
example.com.  172800  IN  NS  ns1.example.com.
example.com.  172800  IN  NS  ns2.example.com.
```
These tell the `.com` TLD where to send queries for `example.com`. They are stored both in your zone *and* at the registry (the "glue" records).

### TTL mechanics

Every record has a TTL in seconds. When a recursive resolver fetches an answer, it stores it and starts counting down. At zero, the entry is expired and must be re-fetched. Common values:

- **300 (5 min)**: typical for records you might need to change quickly
- **3600 (1 hr)**: common default
- **86400 (24 hr)**: stable records like NS or MX that rarely change
- **1–60**: very short, used during active migrations

The TTL is set by *your* authoritative server. You are telling resolvers how long they are allowed to trust your answer. You are not controlling when resolvers actually flush their cache — only giving them permission to keep it that long.

### Negative caching

What happens when a name does not exist? The resolver gets an `NXDOMAIN` (non-existent domain) response. That negative result is also cached, for a duration defined by the SOA record's `MINIMUM` field (the negative TTL). This means if you query a name before its record is created, your resolver may cache the "does not exist" answer for minutes or hours. Subsequent queries from that resolver return the cached NXDOMAIN even after you've added the record. Negative caching is often overlooked and can cause confusing "why won't it resolve?" problems right after a record is first created.

### Split-horizon DNS

Some organizations serve different answers to different clients — internal clients get private IP addresses; external clients get public ones. This is **split-horizon** (or split-brain) DNS. It's useful but dangerous to debug: the answer you see from your laptop may be completely different from the answer the production load balancer sees, making "but it works on my machine" a real phenomenon at the DNS layer.

---

## The workflow (copy this)

### Part A: Read a record and its TTL with `dig`

```bash
# Basic A record lookup
dig www.example.com

# Ask for a specific type
dig example.com MX
dig example.com TXT
dig example.com NS

# Use a specific resolver (bypass your OS cache)
dig @8.8.8.8 www.example.com

# Short output — just the answer
dig +short www.example.com

# Trace the full resolution path from root
dig +trace www.example.com
```

**Reading the output:**

```
; <<>> DiG 9.18 <<>> www.example.com
;; QUESTION SECTION:
;www.example.com.               IN      A

;; ANSWER SECTION:
www.example.com.        3600    IN      A       93.184.216.34

;; Query time: 12 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Fri Jun 13 10:00:00 UTC 2026
;; MSG SIZE rcvd: 59
```

Columns in the ANSWER SECTION: `name  TTL  class  type  rdata`

The `3600` is the **remaining TTL** as seen by the resolver you queried — not necessarily what your authoritative server configured. If that resolver cached the record 30 minutes ago and the original TTL was 3600, you see 1800. You can tell how long ago the resolver fetched the record by comparing the returned TTL against the authoritative TTL.

**To see the authoritative TTL**, query the authoritative server directly:

```bash
# Find the authoritative server
dig +short example.com NS

# Query it directly (bypass recursive resolvers)
dig @ns1.example.com www.example.com
```

### Part B: Trace the full resolution chain

```bash
dig +trace www.example.com
```

This performs the iterative walk itself instead of delegating to a recursive resolver. You see each delegation step: root → TLD → authoritative. This is the single most useful command for understanding *where* DNS breaks down. If the trace stalls or returns SERVFAIL at a particular step, that is your failure layer.

### Part C: Check for negative caching

```bash
# Does a record exist?
dig www.example.com

# Look for "NXDOMAIN" in the status line:
# ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12345
```

Check `SOA MINIMUM` field for the negative TTL:

```bash
dig example.com SOA
# The last number in the SOA record is the minimum (negative) TTL
```

### Part D: Verify propagation from multiple vantage points

Your local resolver may have the old record cached. To see what the world sees:

```bash
# Query multiple public resolvers
dig @8.8.8.8  www.example.com   # Google
dig @1.1.1.1  www.example.com   # Cloudflare
dig @9.9.9.9  www.example.com   # Quad9
```

Or use an online tool like whatsmydns.net to check dozens of global resolvers at once.

---

## Produce the artifact

### The DNS record change runbook

Use this template every time you change a DNS record in production. Fill in the blanks for your specific situation.

```
====================================================
DNS RECORD CHANGE RUNBOOK
====================================================
Record:          www.example.com  A
Change:          93.184.216.34  →  198.51.100.42
Planned date:    [DATE]
Migration window:[TIME range]

----------------------------------------------------
PHASE 1: TTL Lowering (do this 24–48 h before)
----------------------------------------------------
Current TTL:     [e.g., 86400 — check with dig]
Target low TTL:  300 (5 minutes)

Action: Log in to DNS provider → edit the A record →
        set TTL to 300 → save.

Verify: Run `dig @ns1.example.com www.example.com`
        and confirm TTL field reads 300.

Wait:   [current TTL] seconds — e.g., 86400 s = 24 h.
        After this window, every resolver cache has
        expired and will fetch the new short TTL.
        Changing the IP before this window ends means
        some resolvers cache the old IP for up to
        [current TTL] more seconds.

----------------------------------------------------
PHASE 2: Cutover
----------------------------------------------------
Pre-check: Run the new backend and confirm it responds
           correctly on 198.51.100.42 before cutting DNS.

Action: Edit the A record → change IP to 198.51.100.42
        → keep TTL at 300 → save.

Verify (authoritative):
  dig @ns1.example.com www.example.com
  → should show 198.51.100.42

Verify (multiple resolvers):
  dig @8.8.8.8 www.example.com
  dig @1.1.1.1 www.example.com
  → both should flip within ~5 minutes

Monitor: Watch application logs on the NEW backend for
         traffic. Watch OLD backend — traffic should
         drain within ~5–10 minutes (1–2 low-TTL cycles).

Rollback: If the new backend fails, change the IP back
          to 93.184.216.34. Max exposure: 300 s per
          resolver (the low TTL you set in Phase 1).

----------------------------------------------------
PHASE 3: Cleanup
----------------------------------------------------
After 24–48 h of stable traffic on new backend:
  - Raise TTL back to original value (e.g., 3600 or 86400)
  - Decommission old backend
====================================================
```

### Worked example: reading a real `dig` output

```bash
$ dig +trace api.mycompany.com

; <<>> DiG 9.18.1 <<>> +trace api.mycompany.com
;; global options: +cmd
.                       518400  IN  NS  a.root-servers.net.
...
com.                    172800  IN  NS  a.gtld-servers.net.
...
mycompany.com.          172800  IN  NS  ns1.p01.dynect.net.
mycompany.com.          172800  IN  NS  ns2.p01.dynect.net.
...
api.mycompany.com.      300     IN  A   10.0.1.50
api.mycompany.com.      300     IN  A   10.0.1.51
```

Reading this trace:
- Root handed us the `.com` TLD servers.
- `.com` TLD handed us the authoritative servers for `mycompany.com` (Dyn DNS in this case).
- The authoritative server returned two A records (two backends) with TTL 300. This record is ready for a quick change — someone already lowered the TTL.

---

## Pitfalls

### 1. Changing the record before lowering the TTL

**Mistake:** You update the IP immediately and tell your team "DNS is updated." Users on resolvers that cached the old answer will be stuck on the old IP for the full original TTL — potentially 24 hours.

**Fix:** Always lower TTL first, wait the full old TTL duration, then make the change. The runbook above enforces this sequence.

### 2. Confusing "propagation" with cache expiry

**Mistake:** "I'll wait for DNS to propagate." This implies there is an active push mechanism you can observe completing. There is not. DNS changes are not broadcast; they are passively fetched when caches expire.

**Fix:** Reframe it internally and with your team: "I'm waiting for caches to expire." This leads to better planning — you know exactly how long to wait (the old TTL), and you know how to verify (query multiple resolvers and compare TTLs).

### 3. Forgetting your local OS cache

**Mistake:** You query `www.example.com` from your terminal and still get the old IP. You assume DNS hasn't changed yet, when actually your OS has the old answer cached.

**Fix:** Bypass your OS cache by querying a public resolver directly:
```bash
dig @8.8.8.8 www.example.com
```
Or flush your local DNS cache. On macOS: `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`. On Windows: `ipconfig /flushdns`. On Linux: depends on the resolver service (systemd-resolved: `resolvectl flush-caches`).

### 4. CNAME at the zone apex

**Mistake:** You try to create a CNAME for your bare domain (`example.com`) pointing to a load balancer hostname. Most standard DNS refuses this because `example.com` must also carry NS and SOA records, which cannot coexist with a CNAME.

**Fix:** Use an ALIAS/ANAME record if your DNS provider supports it, or put the A/AAAA record directly and update it during migrations. Cloudflare's "CNAME flattening" is one implementation of this workaround.

### 5. Negative caching trapping a new record

**Mistake:** You query `api.example.com` before creating the record — getting NXDOMAIN — then create the record. Queries from your machine still return NXDOMAIN for several more minutes.

**Fix:** Flush your local DNS cache after creating a new record. When debugging "it's not resolving," check whether you queried it before the record existed and got a cached NXDOMAIN. Query a fresh resolver (`dig @1.1.1.1`) to bypass cached negatives.

### 6. Split-horizon confusion

**Mistake:** Your internal DNS returns a private IP for `api.example.com`; external DNS returns the public IP. A colleague on VPN can't reproduce the bug you're seeing — or vice versa. Everyone argues about whether the record is right.

**Fix:** Identify which DNS server each party is querying: `dig api.example.com` and look at the `SERVER:` line in the output. If they differ, you have split-horizon. Explicitly query the internal resolver vs. the external one to compare answers.

### 7. Not accounting for multiple TTL layers

**Mistake:** You lower the authoritative TTL to 60 seconds and expect immediate global propagation. But your company's internal recursive resolver has a minimum TTL floor of 300 seconds, and some ISP resolvers ignore short TTLs or impose their own minimum.

**Fix:** Understand that low TTLs are a best-effort request to resolvers — not a guarantee. Most major public resolvers honor short TTLs, but enterprise resolvers and some ISPs may not. Plan migrations conservatively: wait longer than the TTL suggests before decommissioning old infrastructure.

### 8. MX record pointing directly to an IP

**Mistake:** Someone creates an MX record pointing to `93.184.216.34` (an IP address) instead of a hostname. The MX spec requires the record data to be a hostname that can itself be resolved, not a raw IP.

**Fix:** MX (and NS) records must point to hostnames. Create an A record for `mail.example.com` pointing to the IP, then make your MX record point to `mail.example.com.`

---

## Terms used

**Stub resolver** — The minimal DNS client built into your operating system. It receives DNS queries from applications, passes them to the configured recursive resolver, and caches results briefly. It does no iterative walking of the hierarchy.

**Recursive resolver** — A server that walks the DNS hierarchy on behalf of stub resolvers. It starts at the root, follows delegations, collects the final answer, caches it per the TTL, and returns it. Also called a "full-service resolver."

**Authoritative name server** — The server that holds the actual records for a zone. When queried, it responds with definitive answers (no guessing or forwarding). Your DNS provider's servers are authoritative for your domain.

**Root servers** — The authoritative servers for the DNS root zone (`.`). They know which servers are authoritative for each TLD. There are 13 logical root server addresses (a through m), though each is served by many physical machines via anycast.

**TLD (Top-Level Domain)** — The rightmost label in a domain name (`.com`, `.org`, `.io`). Each TLD has a registry that delegates authority for second-level domains to authoritative name servers.

**Zone** — A contiguous portion of the DNS namespace administered by a single entity. `example.com` and all its subdomains form a zone, unless a subdomain is itself delegated (creating a child zone).

**Resource record (RR)** — A single entry in a DNS zone: name, TTL, class, type, and type-specific data.

**A record** — Maps a hostname to an IPv4 address.

**AAAA record** — Maps a hostname to an IPv6 address.

**CNAME (Canonical Name)** — An alias record that points one name to another name. The resolver follows the chain until it reaches a non-CNAME record.

**MX record** — Specifies the mail server(s) responsible for receiving email for a domain, with priority values.

**NS record** — Identifies the authoritative name servers for a zone.

**TXT record** — Stores arbitrary text strings; heavily used for email authentication (SPF, DKIM) and domain ownership verification.

**SOA (Start of Authority)** — One record per zone that stores administrative metadata: primary name server, admin contact, serial number, refresh/retry/expiry intervals, and the negative caching TTL (MINIMUM).

**TTL (Time to Live)** — The number of seconds a resolver is permitted to cache a DNS answer. Set by the authoritative server; a request to resolvers, not a hard enforcement.

**Negative TTL** — The duration a resolver caches an NXDOMAIN (non-existent domain) response, defined by the SOA MINIMUM field.

**NXDOMAIN** — DNS response code meaning "this name does not exist in the namespace." Can be cached (negative caching).

**Propagation** — Common (misleading) term for the period after a DNS change during which different resolvers return different answers. More precisely: cache expiry lag. There is no active propagation; old answers simply age out.

**Split-horizon DNS** — A configuration where different answers are served to different clients (e.g., internal clients get private IPs; external clients get public IPs).

**FQDN (Fully Qualified Domain Name)** — A domain name written with all labels including the trailing dot representing the root: `www.example.com.`

**Glue records** — A records for name servers that are within the zone they serve, provided by the parent zone to break the chicken-and-egg problem. If `ns1.example.com` is authoritative for `example.com`, the `.com` TLD provides the IP of `ns1.example.com` so resolvers can reach it.

**dig** — A command-line DNS query tool. Standard on Linux and macOS; available for Windows. The most useful tool for directly inspecting DNS records, TTLs, and resolution chains.

---

## Going deeper

You now understand how DNS turns names into addresses and why cache expiry — not propagation — governs how quickly changes take effect. The runbook pattern (lower TTL → wait → cut over → restore TTL) applies to every DNS change you will ever make.

**Study next:**

- **DNSSEC** — Cryptographic signatures over DNS records to prevent spoofing. Adds complexity to the TTL story (signatures have their own expiry) and to key rotation.
- **DNS over HTTPS (DoH) and DNS over TLS (DoT)** — Encrypts DNS queries so your ISP or network cannot see (or manipulate) which names you resolve. Changes how stub resolver behavior is configured.
- **Anycast DNS** — How major DNS providers serve the same IP address from dozens of geographic locations simultaneously, reducing latency and providing DDoS resilience.
- **Zone transfers (AXFR/IXFR)** — How secondary name servers replicate zone data from the primary, relevant if you run your own authoritative infrastructure.

**Bridge to rung 5 — TLS:** When your browser finally connects to the IP address DNS returned, it immediately has to solve a different problem: *how do I know this server is actually example.com and not an impersonator?* That is exactly what TLS handles — establishing an encrypted, authenticated channel between two parties who have never met. DNS gets you to the right IP; TLS verifies you are talking to the right server once you arrive.

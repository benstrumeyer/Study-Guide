# Debugging with dig
> dig lets you impersonate every party in the resolution walk — ask any server directly, read the raw answer, and find out whether the record is wrong, a cache is stale, or the delegation is broken.

**Tier:** 6/10 - dig Detective | **Lesson handle:** `debugging-with-dig`

## Intuition

Everything below this rung was anatomy: the resolution walk (Rung 2), the record types (Rung 3), the caches with expiry dates (Rung 4), the chain of delegations (Rung 5). This rung is the stethoscope.

Here's the core insight that makes DNS debugging tractable: **every party in the resolution walk speaks the same protocol, and dig lets you talk to any of them directly.** When you type a hostname into a browser, you're at the mercy of a chain of intermediaries — the browser cache, the OS stub resolver, your recursive resolver, and whatever it has cached. When something looks wrong, you can't tell from the browser which link in the chain is lying to you.

dig cuts through that. With `@server` you pick exactly which server answers. With `+norecurse` you tell a server "answer only from what YOU know, don't go asking around." With `+trace` you walk the entire delegation chain yourself, from root to authoritative, and watch every handoff. That's the "impersonate every party" superpower: you can ask the same question the recursive resolver would ask the TLD servers, or the question your laptop would ask the recursive, and compare the answers.

And that comparison is the whole game. DNS bugs come in three species:

1. **The record is actually wrong** — the authoritative server is serving bad data. You typo'd the zone file, the Terraform apply didn't happen, you edited the wrong provider's console.
2. **A cache is stale** — the authoritative data is right, but somebody in the middle is still serving leftovers within their TTL (or beyond it, for the badly-behaved).
3. **The delegation is broken** — the chain of NS handoffs from Rung 5 points somewhere that doesn't answer, answers wrongly, or answers inconsistently.

dig's job is to tell you which species you're facing, because the fixes are completely different: fix the zone, wait/flush, or fix the parent's NS records. Guessing wrong wastes hours — you'll sit there "waiting for propagation" when the record was never right in the first place.

## What's actually happening

### Anatomy of a dig response

Run a plain query and you get four sections plus a header. This structure is straight out of RFC 1035 — dig is showing you the actual DNS message format with almost no interpretation, which is exactly why it's the tool of record (nslookup historically massaged output; dig shows you the wire truth).

```
$ dig example.com A

; <<>> DiG 9.x <<>> example.com A
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31337
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;example.com.            IN    A

;; ANSWER SECTION:
example.com.    2732    IN    A    93.184.215.14

;; Query time: 24 msec
;; SERVER: 192.168.1.1#53(192.168.1.1)
;; WHEN: ...
;; MSG SIZE  rcvd: 56
```

Read it top to bottom like a detective reads a witness statement:

**The header line** gives you `status` (the rcode) and the query `id`. Three statuses cover almost everything you'll see:

| Status | Literal meaning | What it implies |
|---|---|---|
| `NOERROR` | Query succeeded | The name exists. Careful: NOERROR with **zero answers** means the name exists but has no records of the type you asked for (this is called NODATA). |
| `NXDOMAIN` | Name does not exist | No records of ANY type at this name. An authoritative server is asserting the name isn't in the zone — and per Rung 4, that denial gets negatively cached. |
| `SERVFAIL` | The server you asked failed to produce an answer | The most ambiguous one. The recursive resolver couldn't complete resolution: unreachable authoritatives, broken delegation, DNSSEC validation failure, or an internal error. SERVFAIL means "go investigate deeper," never "the name doesn't exist." |

You'll occasionally meet `REFUSED` (the server declines to answer you — typically you asked an authoritative-only server to recurse, or you're outside its allowed clients; a classic split-horizon tell, coming in Rung 8) and `FORMERR` (malformed query, usually an EDNS compatibility issue).

**The flags** tell you who's talking and how:

- `qr` — this is a response (always present in answers).
- `rd` — recursion desired. Your client set this: "please do the full walk for me."
- `ra` — recursion available. The server is a recursive resolver (or willing to act as one).
- `aa` — **authoritative answer**. The server is asserting "this is MY zone, this is the truth, not a cached copy." This flag is the single most useful bit in DNS debugging: an answer with `aa` set came from the source; an answer without it came through at least one cache.
- `ad` — authenticated data: the resolver DNSSEC-validated this answer (Rung 7's territory).
- `tc` — truncated; the answer didn't fit in UDP and dig will retry over TCP (Rung 2's fallback in action).

**QUESTION** echoes what you asked. Always glance at it — a shocking number of "DNS is broken" incidents are the debugger querying a typo'd name, and the question section is where you catch yourself.

**ANSWER** contains the records that directly answer the question, including CNAME chains: if you ask for the A record of a name that's a CNAME, you'll see the CNAME record followed by the A record it resolves to, in order. The second column is the **remaining TTL** — on a cached answer it counts down toward zero on successive queries, which is itself a diagnostic (a counting-down TTL proves you're hitting a cache; a TTL that resets to the same value every query means you're hitting the authoritative, or a cache that just refreshed).

**AUTHORITY** contains NS records for the zone (or, on negative answers, the SOA record — which is where the negative-caching TTL from Rung 4 rides along).

**ADDITIONAL** contains helper records the server volunteered, classically the A/AAAA addresses of nameservers named in AUTHORITY — glue, from Rung 5.

**The footer** tells you which server actually answered (`SERVER:`) and how long it took. When results confuse you, check `SERVER:` first — you may not be talking to who you think you're talking to, especially on VPNs and systemd-resolved machines where 127.0.0.53 is a local stub.

### The five flags that make dig a debugger

Plain `dig name` asks your default recursive resolver and accepts whatever cache it has. These options turn it from a lookup tool into an instrument:

- **`+short`** — print only the answer data, one per line. For scripting and quick checks. Never debug with it alone: it hides the status, the flags, and the sections — literally all the evidence.
- **`@server`** — send the query to a specific server instead of your configured resolver. `dig @8.8.8.8 example.com` asks Google's public resolver; `dig @a.iana-servers.net example.com` asks example.com's authoritative server directly. This is how you bypass every intermediary and interrogate whichever party you suspect.
- **`+norecurse`** — clear the `rd` flag: "answer only from your own cache or authority; do not go resolving on my behalf." Against a recursive resolver, this is a cache X-ray — you see exactly what it has stored right now without causing it to fetch anything. Against an authoritative server, it's just polite (authoritatives shouldn't recurse anyway).
- **`+trace`** — dig performs the full iterative walk itself: queries a root server, follows the referral to the TLD servers, follows that referral onward, until it reaches the authoritative answer. Every referral is printed. This shows you the resolution walk from Rung 2 in the flesh, cache-free, and it's the definitive test for delegation problems. (Note: `+trace` follows one path through the server sets; a broken server it happened not to pick can still lurk.)
- **`+dnssec`** — request DNSSEC records (RRSIGs) in the response. Preview for Rung 7; for now, know that pairing it with `+cd` ("checking disabled") is how you test whether a SERVFAIL is DNSSEC's fault: if `dig +cd` succeeds where plain dig SERVFAILs, validation is failing.

Two more that earn their keep: **`-x 1.2.3.4`** does a reverse (PTR) lookup without you hand-building the `in-addr.arpa` name, and **`ANY`** is largely useless in modern debugging (many servers deliberately return minimal or synthetic answers to ANY queries — query specific types instead).

### Who lies to you, and how each liar is caught

Assemble the caching layers from Rung 4 with the tooling above and you get an interrogation strategy: every intermediary can serve you stale or wrong data, and each one is unmasked by a specific comparison.

```mermaid
flowchart TD
    A[Browser cache] -->|"invisible to dig — test by comparing browser behavior vs dig"| B[OS stub cache]
    B -->|"bypassed by ANY dig query — dig never uses the OS cache"| C[Recursive resolver cache]
    C -->|"bypassed by dig @authoritative or +trace"| D[Authoritative server]
    D -->|"nothing left to bypass — if this is wrong, the DATA is wrong"| E[The truth in the zone]
```

**Every arrow is a cache you can bypass; when you've bypassed them all and the answer is still wrong, stop blaming caches and fix the zone.**

Note the second arrow: dig does **not** consult the OS stub cache — it builds and sends its own DNS packets. This causes a classic confusion: dig shows the new address, but the browser still hits the old one. That's not DNS misbehaving; it's the browser or OS cache that dig bypassed. (`ipconfig /flushdns` on Windows, `resolvectl flush-caches` on systemd Linux, and a browser restart handle the local layers.)

### One worked example, end to end

The scenario: you migrated `app.example.com` from an old server (203.0.113.10) to a new one (203.0.113.99), updated the record in your DNS provider's console an hour ago, and a customer reports they're still hitting the old server. Species 1, 2, or 3?

**Step 1 — establish what YOUR resolver says.**

```
$ dig app.example.com A
;; flags: qr rd ra; status: NOERROR
;; ANSWER SECTION:
app.example.com.  1799  IN  A  203.0.113.10
```

Old address, no `aa` flag, TTL 1799 counting down from what was presumably 3600. So your recursive resolver has the old answer cached. But this alone doesn't prove it's *just* a cache problem — the cache could be faithfully reflecting a record you never actually changed.

**Step 2 — ask the authoritative servers directly.** First find them (ask for NS at the zone), then query one:

```
$ dig +short example.com NS
ns1.dns-provider.net.
ns2.dns-provider.net.

$ dig @ns1.dns-provider.net app.example.com A
;; flags: qr aa; status: NOERROR
;; ANSWER SECTION:
app.example.com.  3600  IN  A  203.0.113.99
```

`aa` flag set, new address. The source of truth is correct. **Now** you've proven this is species 2, a stale cache — the fix is "wait out the TTL" (up to ~30 more minutes for your resolver), not another frantic console edit.

**Step 3 — check the other authoritative too.**

```
$ dig @ns2.dns-provider.net app.example.com A
;; flags: qr aa
app.example.com.  3600  IN  A  203.0.113.99
```

Both agree. If ns2 had still shown the old address, that's a different bug entirely: zone transfer lag between primary and secondary (Rung 5's SOA serial/refresh machinery), and users would get old-or-new answers at random depending on which nameserver their resolver happened to ask. Always check more than one authoritative — split answers between authoritatives are a distinct and nasty failure mode.

**Step 4 — explain the customer.** The customer's resolver (say, their ISP's) has its own independent cache with its own countdown. You can check what major public resolvers see without waiting for reports:

```
$ dig @8.8.8.8 +short app.example.com
$ dig @1.1.1.1 +short app.example.com
```

Different resolvers cached the record at different moments, so they expire at different moments. "Propagation" is not DNS pushing updates out — nothing is pushed anywhere. It's just millions of independent caches each waiting out their own timer. Once the last pre-change cache entry expires, everyone converges.

**The counterfactual** — suppose Step 2 had returned the OLD address with `aa` set. Then no amount of waiting would ever fix it: the zone itself is wrong (species 1). Go find out why your change didn't land — wrong provider console, unsaved change, automation pointing at a different zone, or you edited a record that's shadowed by another (a CNAME at the same name, say). And if Step 2 had timed out or the NS records looked wrong, you'd escalate to `+trace` to inspect the delegation (species 3):

```
$ dig +trace app.example.com
```

`+trace` prints the referral at each tier: root hands you `.com` servers, `.com` hands you the NS set it has on file for `example.com` — **which is the parent's copy of the delegation, and can disagree with what the zone itself says**. If the `.com` referral points at nameservers that no longer host your zone (a decommissioned provider, a lapsed account), resolvers following that referral get failures or stale data no matter how correct your real zone is. That's lame delegation from Rung 5, and only `+trace` (or manually digging the parent with `+norecurse`) exposes it, because a plain recursive query hides the walk.

### The debugging ladder

Formalized, the workflow you just watched is a decision procedure:

```mermaid
flowchart TD
    S[Symptom: name resolves wrong, or not at all] --> Q1[dig name via default resolver - read status and answer]
    Q1 -->|SERVFAIL| CD[Retry with +cd. Works now? DNSSEC validation failure. Still fails? Try dig +trace - suspect delegation or unreachable authoritatives]
    Q1 -->|NXDOMAIN or wrong answer| Q2[Find the zone's NS set, then dig @authoritative with the aa flag as your proof]
    Q2 -->|Authoritative answer is WRONG| FIX[Species 1: fix the zone data. Waiting will never help]
    Q2 -->|Authoritative answer is RIGHT| Q3[Species 2: stale cache somewhere. Compare TTL countdowns, check other resolvers, flush local layers, wait out remote ones]
    Q2 -->|Authoritative unreachable or NS looks off| Q4[dig +trace from the root - does the parent's referral match reality?]
    Q4 -->|Referral points at dead or wrong servers| DELEG[Species 3: broken delegation. Fix NS records at the REGISTRAR or parent, not in your zone file]
    Q3 --> ALSO[Check ALL authoritatives agree - disagreement means zone-transfer lag, an SOA serial you forgot to bump, or a stale secondary]
```

**One dig against the authoritative server sorts almost every incident into "fix the data," "wait out the cache," or "fix the delegation" — three problems with three unrelated fixes.**

> **Common misconception:** "The change hasn't propagated yet" is treated as one diagnosis, but people say it in all three situations — and in two of them it's flatly wrong. If the authoritative server (the `aa`-flagged answer) shows old data, there is nothing propagating: your change never took effect, and waiting is pure superstition. If the delegation is broken, waiting makes it *worse* as caches of the good data expire. "Propagation" is only the right story when the authoritative is correct and caches are counting down — and dig proves which case you're in within one minute. Never accept "wait for propagation" (yours or a provider's support script's) until you've personally seen the right answer with the `aa` flag set.

### The fallbacks: nslookup and resolvectl

You won't always have dig. On a bare Windows box, `nslookup` is what's there:

```
nslookup app.example.com            (default resolver)
nslookup app.example.com 8.8.8.8    (specific server — nslookup's @)
nslookup -type=NS example.com       (record type)
```

nslookup gives you answers and lets you pick the server, which covers most of the ladder, but it doesn't expose flags or sections cleanly and has no `+trace`. One quirk worth knowing: it labels any non-`aa` response "Non-authoritative answer" — that's your cached-vs-source signal, phrased confusingly.

On modern Linux with systemd-resolved, `resolvectl query name` resolves through the actual system machinery (respecting per-interface DNS, search domains, and the local cache — things dig deliberately ignores), and `resolvectl status` shows which DNS servers each interface is really using. When dig and the system disagree, resolvectl is how you see the system's side of the story; `resolvectl flush-caches` clears it. PowerShell's `Resolve-DnsName` plays the equivalent role on Windows and is considerably richer than nslookup.

The division of labor: **dig for interrogating DNS itself, resolvectl/Resolve-DnsName for interrogating your machine's view of DNS.** Many "DNS bugs" are actually the machine using a resolver you didn't expect — a VPN-pushed DNS server, a Docker embedded resolver, a corporate proxy — and no amount of digging at public servers reveals that.

## The workflow (copy this)

The five-minute interrogation, in order. Stop as soon as a step gives you a diagnosis.

1. **Reproduce with full output.** `dig <name> <type>` — no `+short`. Record three things: status, presence/absence of `aa`, and the TTL on the answer. Confirm the QUESTION section says what you meant to ask.
2. **Check who you're actually asking.** Look at the `SERVER:` line. If it's 127.0.0.53 or an address you don't recognize, run `resolvectl status` (or check VPN/Docker context) before trusting anything else.
3. **Identify the authoritative servers.** `dig +short <zone> NS`. If you're unsure where the zone cut is, `dig +short <name> SOA` climbing up label by label, or just run `+trace` and read the last referral.
4. **Ask the source directly.** `dig @<ns1> <name> <type>` and confirm the `aa` flag in the reply. Repeat against a second NS. This single step classifies the incident:
   - Wrong answer with `aa` → fix the zone data.
   - Right answer with `aa`, but wrong via your resolver → stale cache; go to step 6.
   - No answer / timeout / REFUSED → go to step 5.
   - Two authoritatives disagree → zone transfer problem; check the SOA serial on both.
5. **Walk the delegation.** `dig +trace <name>`. Compare the NS set in the parent's referral against the NS set the zone publishes about itself (`dig @<child-ns> <zone> NS`). Mismatch or dead servers in the referral → fix at the registrar/parent.
6. **Scope the staleness.** Compare `dig @8.8.8.8`, `dig @1.1.1.1`, and your own resolver. Cross-check the remaining TTL to estimate time-to-convergence. Flush the layers you control (OS cache, browser); wait out the ones you don't.
7. **For SERVFAIL specifically:** retry with `dig +cd <name>` — success under `+cd` fingers DNSSEC validation (Rung 7). Still failing → treat as step 5.

## Produce the artifact

Build a **DNS incident worksheet** you can actually run — pick any real domain you use (your own site, your employer's, `example.com` as control) and fill in every cell by running the commands. Save it; this becomes your 3 a.m. checklist and feeds directly into Rung 10's debugging doctrine.

```markdown
# DNS interrogation: <name>, <date>

| Probe | Command | Status | aa? | Answer | TTL |
|---|---|---|---|---|---|
| My resolver     | dig <name> A                |  |  |  |  |
| My resolver, cache only | dig +norecurse <name> A |  |  |  |  |
| Google          | dig @8.8.8.8 <name> A       |  |  |  |  |
| Cloudflare      | dig @1.1.1.1 <name> A       |  |  |  |  |
| Authoritative 1 | dig @<ns1> <name> A         |  |  |  |  |
| Authoritative 2 | dig @<ns2> <name> A         |  |  |  |  |

Delegation check:
- Parent's referral NS set (from dig +trace): ...
- Zone's own NS set (dig @<ns1> <zone> NS): ...
- Match? ...

Verdict: [ ] data wrong  [ ] cache stale (where: ___)  [ ] delegation broken  [ ] healthy
```

Then break something on purpose if you control a zone: change an A record and re-run the whole worksheet at T+0, T+5min, and T+TTL, watching the caches converge row by row. Nothing teaches TTL behavior like watching four resolvers disagree in a table you built.

## Pitfalls

- **Debugging with `+short`.** It strips the status, flags, and sections — you literally cannot distinguish NXDOMAIN from NODATA from SERVFAIL. Full output while diagnosing; `+short` only for scripting.
- **Trusting a non-`aa` answer as truth.** Any answer without the `aa` flag passed through at least one cache. The whole point of the ladder is to get one `aa`-flagged answer before drawing conclusions.
- **Confusing NXDOMAIN with NODATA.** NXDOMAIN = the name doesn't exist at all. NOERROR with an empty ANSWER = the name exists but not with that record type (you have an A but asked for AAAA, say). Different bugs: a missing name vs a missing record type.
- **Forgetting dig bypasses the OS and browser caches.** "dig shows the new IP but the app still hits the old one" usually isn't DNS at all — it's the browser cache, the OS stub cache, or (very commonly) a long-lived application runtime that resolved once at startup and never again (Rung 4's worst offender). Restart the app before blaming the resolver.
- **Checking only one authoritative server.** Primary and secondary can diverge (forgotten SOA serial bump, broken AXFR). Users see coin-flip answers; you see "works for me." Query every NS in the set.
- **Believing the parent and child agree by default.** The NS records in the parent (the referral) and the NS records in your zone are maintained in different places by different parties (registrar vs DNS host). `+trace` shows the parent's version; `dig @child-ns zone NS` shows the child's. Drift between them is a slow-motion outage.
- **Reading SERVFAIL as "domain doesn't exist."** SERVFAIL means the resolver failed to get an answer — delegation, reachability, or DNSSEC. NXDOMAIN is the only status that asserts nonexistence, and even that can be a stale negative-cache entry (Rung 4).
- **Testing from only your own network.** Split-horizon setups (Rung 8 ahead) genuinely serve different answers by source; VPNs silently swap your resolver. When two engineers get different answers, first compare the `SERVER:` line in both digs.

## Terms used

- **aa (authoritative answer)** — response header flag meaning the answering server hosts the zone and is asserting the truth, not relaying a cache.
- **rd / ra (recursion desired / available)** — flags marking a request for full resolution and the server's willingness to perform it.
- **ad / cd** — DNSSEC flags: answer was validated / validation was deliberately disabled for this query.
- **tc (truncated)** — answer exceeded the UDP size; client should retry over TCP.
- **NOERROR / NXDOMAIN / SERVFAIL / REFUSED** — response codes: success, name does not exist, resolution failed at the server, server declines to answer.
- **NODATA** — informal term for NOERROR with an empty ANSWER section: name exists, requested type doesn't.
- **QUESTION / ANSWER / AUTHORITY / ADDITIONAL** — the four sections of a DNS message: what was asked, the records answering it, the NS or SOA context, and volunteered helper records (glue).
- **`+trace`** — dig mode that performs the iterative walk from the root itself, printing each referral.
- **`+norecurse`** — send the query with rd cleared, so a resolver answers only from cache/authority.
- **Lame delegation** — the parent refers to a nameserver that doesn't actually answer authoritatively for the zone.
- **Referral** — a non-answer response containing NS records pointing at servers closer to the zone (Rung 2's "who would know?").
- **PTR / reverse lookup** — mapping an IP back to a name via `in-addr.arpa`; `dig -x` builds the query for you.
- **resolvectl / Resolve-DnsName / nslookup** — tools that query through (or alongside) the operating system's resolver machinery, complementing dig's raw-protocol view.

## Going deeper

- RFC 1035 §4.1 — the message format; dig's output is this structure, verbatim. Reading it once makes every dig response feel familiar.
- RFC 2308 — negative caching; explains why an NXDOMAIN you caused can outlive your fix.
- Liu & Albitz, *DNS and BIND*, the troubleshooting chapter — the canonical treatment of nslookup/dig-driven diagnosis and lame delegations.
- `man dig` — skim the query options section once; knowing `+cd`, `+tcp`, `+bufsize`, and `+multiline` exist pays off at odd moments.
- Try `dig +trace` on a DNSSEC-signed domain with `+dnssec` added — a preview of Rung 7's chain of trust rendered in real records.
- Explore an online multi-vantage checker (e.g., "DNS propagation checker" tools) after doing it manually with `@8.8.8.8` / `@1.1.1.1` — you'll understand exactly what they automate.

## Check yourself

1. Your dig response says `status: NOERROR` but the ANSWER section is empty. What does that mean, and how is it different from NXDOMAIN?
2. A colleague says "I updated the record two hours ago, it just hasn't propagated." What single dig command settles whether waiting will actually help, and what do you look for in the output?
3. What does the `aa` flag tell you, and why does its absence matter when interpreting an answer?
4. You get SERVFAIL from your resolver. Name the three broad causes, and the one-flag retry that isolates one of them.
5. Why can `dig +trace` reveal a problem that `dig @<your-resolver>` never will, even with an empty cache?

<details><summary>Answers</summary>

1. NOERROR with an empty answer is NODATA: the name exists, but it has no records of the type you queried (e.g., it has an A but you asked for AAAA, or it's only a CNAME target for other types). NXDOMAIN asserts the name doesn't exist with any type. They're cached differently and imply different fixes — add the missing record type vs create the name.
2. `dig @<authoritative-ns> <name> <type>` — query the zone's own nameserver directly. Look for the `aa` flag and the record value. If the authoritative shows the NEW value, caches are stale and waiting (up to the old TTL) will help. If it shows the OLD value, the change never landed and no amount of waiting will fix it.
3. `aa` means the answering server is authoritative for the zone and is asserting the source truth, not relaying a cache. Without it, the answer traversed at least one cache, so it can be stale — you can't use a non-`aa` answer to conclude anything about the current zone contents.
4. SERVFAIL causes: (a) the resolver couldn't reach or get sane answers from the authoritative servers, (b) the delegation is broken, or (c) DNSSEC validation failed. Retrying with `+cd` (checking disabled) isolates DNSSEC: if `+cd` succeeds where the plain query fails, validation is the culprit.
5. `+trace` performs the iterative walk itself and shows the parent's referral at each tier — including the NS set the parent has on file, which is maintained separately (at the registrar) from the zone's own NS records. A recursive query hides the walk entirely, so a stale or lame referral in the parent (delegation pointing at dead/wrong servers) is invisible to it; `+trace` puts that handoff on screen.

</details>

## TL;DR

- Every DNS bug is one of three species: wrong data at the authoritative, a stale cache in the middle, or a broken delegation — and each has an unrelated fix.
- `dig @server` lets you interrogate any party in the resolution walk directly; the `aa` flag is your proof you reached the source rather than a cache.
- Read full dig output while debugging: status + flags + all four sections. `+short` is for scripts, not diagnosis.
- NOERROR = exists; NOERROR with no answers = exists but not that type (NODATA); NXDOMAIN = doesn't exist; SERVFAIL = resolution failed, investigate — never "doesn't exist."
- The ladder: default resolver → identify NS set → `dig @authoritative` (classifies the incident) → `+trace` if delegation is suspect → compare public resolvers to scope staleness.
- "Waiting for propagation" is only valid after you've seen the correct answer with `aa` set; otherwise you're waiting for nothing.
- Query EVERY authoritative server — primary/secondary disagreement (stale serial, broken AXFR) causes coin-flip answers.
- The parent's referral and the child zone's NS records are maintained in different places and can drift; `+trace` exposes the parent's version.
- dig bypasses OS and browser caches entirely — dig showing the right answer doesn't mean your app sees it; use resolvectl/Resolve-DnsName (and app restarts) for the machine's view.
- SERVFAIL + `+cd` succeeds → DNSSEC validation failure (Rung 7 explains why).

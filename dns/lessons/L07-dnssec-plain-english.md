# DNSSEC in Plain English
> DNSSEC signs DNS answers so a validating resolver can prove they weren't forged — a wax seal on the letter, not an envelope around it.

**Tier:** 7/10 - Signed and Sealed | **Lesson handle:** `dnssec-plain-english`

## Intuition

Everything you've learned so far has one embarrassing weakness: classic DNS answers are unauthenticated. When your recursive resolver asks "what's the A record for `bank.example`?" and something answers, the resolver has almost no way to verify *who* answered. DNS runs mostly over UDP — a connectionless protocol where the "response" is just a packet that arrives claiming to be the response. If an attacker can get a fake packet to your resolver *before* the real answer arrives, with the right query ID and port, the resolver believes it, caches it (Rung 4: caches serve leftovers), and now every user of that resolver gets sent to the attacker's IP for as long as the forged TTL says. That's **cache poisoning**, and it's not theoretical — the 2008 Kaminsky attack showed that the classic defenses (random query IDs) could be brute-forced quickly enough to poison real resolvers at scale. The stopgap was randomizing source ports too, which raises the guessing cost. The actual fix is DNSSEC.

Here's the mental model, and it's the one thing to burn in:

**DNSSEC is a wax seal, not an envelope.**

- A wax seal proves the letter came from who it claims and wasn't altered in transit. That's **authenticity and integrity**.
- A wax seal does *not* stop anyone from reading the letter over your shoulder. DNSSEC provides **zero confidentiality** — signed DNS queries and answers are still plaintext on the wire. (Encryption is a different tool — DoH/DoT, covered at the end.)
- And critically: a **cracked seal means the letter gets thrown away entirely**. A validating resolver that receives an answer with a broken or expired signature doesn't shrug and use it anyway — it returns SERVFAIL and the name effectively ceases to exist for everyone behind that resolver. This is why DNSSEC misconfiguration is its own famous outage category (you'll meet it again in Rung 10).

The engineering question DNSSEC answers is: how do you distribute cryptographic trust across a system with millions of independently-operated zones, no central login, and caches everywhere? The answer is elegant: reuse the delegation hierarchy you already learned in Rung 5. The parent doesn't just tell you *who* to ask next (NS records) — it also hands you a fingerprint of the child's key (DS record), so trust flows down the same tree the resolution walk climbs.

## What's actually happening

### The threat, concretely

Recall the resolution walk (Rung 2). Your recursive resolver sends a UDP query to an authoritative server and waits for a packet back. The only things binding a response to a query in classic DNS are:

1. The 16-bit query ID (65,536 possibilities),
2. The source port the query left from,
3. The question section matching.

None of these are secrets in any cryptographic sense — they're guessable, and an off-path attacker can race the legitimate server by spraying forged responses. An *on-path* attacker (someone who can see your traffic) doesn't even have to guess. Once one forged answer lands in a busy recursive resolver's cache, the poison is amplified: every downstream client gets the lie until the TTL expires. Poison the resolver of a large ISP and you've redirected a city.

DNSSEC's design goal: make it so a forged answer, even one that arrives first with all the right IDs, is *detectable and rejected* because it lacks a valid signature.

### The new records, in plain English

DNSSEC adds four record types you need at handle-level. (They live in zone files right next to the A and NS records from Rung 3.)

| Record | Plain-English job |
|---|---|
| **DNSKEY** | "Here is my public key." Published by the zone itself. |
| **RRSIG** | "Here is a signature over this RRset, made with my private key." One per signed RRset, with an inception and **expiration** time baked in. |
| **DS** (Delegation Signer) | "Here is a hash (fingerprint) of my *child's* key." Published in the **parent** zone, alongside the NS delegation. This is the link in the chain. |
| **NSEC / NSEC3** | "Here is signed proof that a name does *not* exist." Authenticated denial — so an attacker can't forge NXDOMAIN either. |

Two details matter enough to call out:

**Signatures cover RRsets, not packets.** An RRSIG signs a whole RRset (all the A records for `www.example.com` together, per Rung 3's RRset concept). The signature is computed offline, ahead of time, by the zone operator — authoritative servers don't sign on the fly in the common setup. That's why DNSSEC survives caching: the signature travels *with* the records into every cache, and any validator downstream can re-check it. The seal stays on the letter no matter how many hands pass it along.

**Signatures expire.** Every RRSIG carries a validity window (commonly on the order of weeks, set by the operator). This is a defense — without expiry, an attacker could replay a captured old signed answer forever (say, an old A record pointing at an IP the attacker has since acquired). But it creates DNSSEC's signature failure mode: signing is a process that must *keep running*. If the re-signing pipeline breaks and nobody notices, the zone keeps serving stale signatures until the day they expire — and then, to every validating resolver on Earth, the entire zone vanishes at once. Not "serves old data" — *vanishes*, with SERVFAIL. Multiple large organizations have had public outages with exactly this shape.

### The chain of trust, top to bottom

How does a resolver know which DNSKEY to believe? The same way the resolution walk knows which server to ask: start at the root and follow parent-vouches-for-child links.

1. **Root trust anchor.** Every validating resolver ships with one pre-installed fact: the fingerprint of the root zone's key. This is the single axiom of the whole system, published by IANA and baked into resolver software. The root's key material is managed with unusual ceremony — literal in-person key ceremonies with multiple trusted community representatives — because everything below depends on it.
2. **Root signs its zone.** The root zone's DNSKEY matches the trust anchor. The root's RRSIGs cover the root's contents — including the **DS records for each signed TLD** (a hash of `.com`'s key, `.org`'s key, and so on).
3. **DS in the parent → DNSKEY in the child.** The resolver fetches `.com`'s DNSKEY and checks: does this key hash to the DS record the (already-trusted) root published? If yes, `.com`'s key is now trusted, and everything *it* signs is checkable — including the DS record for `example.com`.
4. **Repeat down to the answer.** `example.com`'s DNSKEY is validated against the DS in `.com`; the RRSIG over `www.example.com`'s A RRset is validated against `example.com`'s DNSKEY. Chain complete: the A record is **authenticated data** (resolvers mark it with the AD flag — you saw header flags in Rung 6).

```mermaid
graph TD
    TA["Trust anchor<br/>(root key fingerprint,<br/>baked into the resolver)"] -->|matches| RK["Root DNSKEY"]
    RK -->|"RRSIG signs"| RDS["DS for .com<br/>(in the ROOT zone)"]
    RDS -->|"hash matches"| CK[".com DNSKEY"]
    CK -->|"RRSIG signs"| CDS["DS for example.com<br/>(in the .COM zone)"]
    CDS -->|"hash matches"| EK["example.com DNSKEY"]
    EK -->|"RRSIG signs"| A["A RRset for<br/>www.example.com"]
    style TA fill:#f9f,stroke:#333
    style A fill:#9f9,stroke:#333
```
**One pre-installed root fingerprint lets a resolver verify any signed answer on the internet, by walking parent-vouches-for-child links down the same tree delegation already uses.**

Notice the structural rhyme with Rung 5: **NS records in the parent say who to *ask*; DS records in the parent say whose *key* to believe.** Delegation of authority and delegation of trust travel together. And just as a missing NS handoff breaks resolution, a missing or wrong DS breaks validation — the chain is only as strong as every link.

An important corollary: if a zone in the chain is *unsigned* (no DS in the parent), the chain simply stops there, and everything below is treated as **insecure but acceptable** — the resolver returns answers without the AD flag, exactly like pre-DNSSEC behavior. Unsigned isn't an error. This is what lets DNSSEC deploy incrementally: the parent's signed *absence* of a DS record (via NSEC/NSEC3) proves "this child is legitimately unsigned," which is different from an attacker stripping the signatures off a signed zone — that produces validation failure, not graceful fallback.

### KSK vs ZSK — two keys, handle-level

Real zones typically use two key pairs, and you only need the shape of the idea:

- **KSK (Key Signing Key):** the heavyweight key. It signs *only the DNSKEY RRset*. Its hash is what goes into the parent's DS record. Changing it means coordinating with the parent (updating the DS through your registrar), so it's rotated rarely and kept better protected.
- **ZSK (Zone Signing Key):** the workhorse. It signs everything else in the zone (all the A, MX, TXT RRsets). Because the KSK vouches for it inside the zone, the ZSK can be rotated frequently *without touching the parent*.

Handle: **the KSK is the signature on file at the bank; the ZSK is the pen you actually sign checks with.** You register the former rarely and ceremonially; you can swap the latter whenever, because the registered signature vouches for it. Even the root does this — the root KSK rollover in 2018 was the first ever, planned for years, precisely because every validating resolver's trust anchor had to follow it.

### What a validating resolver does with a bad seal

This is the part that shows up in postmortems, so walk it precisely:

```mermaid
sequenceDiagram
    participant S as Stub resolver
    participant R as Validating recursive resolver
    participant Auth as Authoritative servers

    S->>R: A www.example.com?
    R->>Auth: A www.example.com? (DNSSEC OK flag set)
    Auth-->>R: A records + RRSIG
    R->>Auth: DNSKEY / DS fetches as needed to build the chain
    Auth-->>R: keys and DS records
    alt chain validates
        R-->>S: NOERROR, answer, AD flag set
    else RRSIG expired, DS mismatch, or bogus signature
        R-->>S: SERVFAIL (no answer at all)
        Note over R,S: The stale-but-real data is discarded.<br/>To users, the domain is simply down.
    end
```
**Validation is all-or-nothing: a resolver that can't verify the seal returns SERVFAIL — it never serves the unverified answer, even if that answer was actually fine.**

Consequences worth internalizing:

- **DNSSEC failure looks like total outage, not like an attack alert.** Users don't see "signature invalid" — they see the site not resolving. Meanwhile, users behind *non-validating* resolvers still reach the site fine. That split — "down for some networks, up for others, depending on whose resolver validates" — is the classic fingerprint of a DNSSEC problem, and you can confirm it with the Rung 6 toolkit: `dig +dnssec` and comparing a validating resolver against `+cd` (checking disabled).
- **The failure was armed weeks earlier.** The bad state (broken re-signing, a DS left in the parent after keys changed, a rollover done in the wrong order) is silent until signatures expire or a validating resolver happens to rebuild the chain. Cause and symptom are separated by days or weeks, which is exactly what makes these outages hard to diagnose at 3 a.m.
- **Going *un*signed is also a ceremony.** You can't just stop signing a zone — the DS record in the parent tells every validator "this child MUST be signed." Remove the signatures while the DS remains and you've bricked your own domain for the validating internet. Correct order: remove the DS from the parent, wait out the parent's TTLs (Rung 4 discipline), *then* stop signing.

### What DNSSEC does not do

Keep the scorecard honest, because interviews and design reviews probe exactly this boundary:

| Property | DNSSEC | DoT / DoH |
|---|---|---|
| Proves the answer wasn't forged (authenticity) | Yes — end to end, from zone signer to any validator | No — only trusts whatever the resolver says |
| Proves the data wasn't modified (integrity) | Yes, per RRset | Only on the hop it encrypts |
| Hides your queries from observers (confidentiality) | **No** — everything is plaintext | Yes, on the stub-to-resolver hop |
| Protects the stub-to-resolver last mile | Usually not (most stubs don't validate; they trust the resolver's AD bit) | Yes — that hop is exactly what it encrypts |
| Failure mode | SERVFAIL, domain "vanishes" for validators | Connection failure / fallback per client policy |

DoT (DNS over TLS) and DoH (DNS over HTTPS) wrap the *transport* between your stub and the recursive resolver in encryption — the envelope. They stop your ISP or coffee-shop Wi-Fi from reading or tampering with that one hop. But they say nothing about whether the resolver itself received (or serves you) forged data. Conversely, DNSSEC proves the data is genuine no matter how many caches it passed through, but broadcasts it in the clear. **Seal and envelope are complements, not competitors** — a serious deployment story wants a validating resolver reached over an encrypted transport. One more honest limitation: since most stub resolvers don't validate themselves, the typical end user's trust still terminates at their recursive resolver — DNSSEC hardens everything *behind* that resolver, and DoH/DoT harden the hop *to* it.

Also out of scope for DNSSEC: it doesn't stop a domain being hijacked at the registrar (an attacker who controls your registrar account can change your DS and NS "legitimately"), doesn't make DDoS harder (signed responses are *bigger*, which historically made DNS a juicier amplification vector), and doesn't vet content — a phishing domain can be perfectly signed. The seal proves the letter is from the sender it names; it doesn't prove the sender is nice.

## The workflow (copy this)

When you're asked "should we sign this zone?" or you're staring at a suspected DNSSEC breakage, work this sequence.

**A. Deciding and deploying (the operator's checklist):**

1. **Confirm your providers support it end to end.** Your DNS host must sign the zone (most managed providers now automate signing and rotation); your **registrar** must accept a DS record and publish it to the registry (Rung 5's registrar/registry split is exactly where this handoff lives). If either can't, stop here.
2. **Sign first, publish DS second.** Enable signing and verify the zone serves DNSKEY and RRSIGs correctly *before* any DS exists in the parent. During this window nothing validates you yet, so mistakes are free.
3. **Verify, then commit.** Check the signed zone from the outside (a validating resolver, `dig +dnssec`, or a public DNSSEC analyzer tool) — only then submit the DS to the registrar. Publishing the DS is the point of no return: from that moment, validators *require* valid signatures.
4. **Automate re-signing and monitor signature expiry like a cert expiry.** Alert well before the earliest RRSIG expiration, from a vantage point that validates. Treat "RRSIG expires in N days" exactly like "TLS cert expires in N days" — same class of self-inflicted outage, less famous dashboard.
5. **Never touch keys out of order.** Rollovers follow pre-publish/double-signature dances (add new key, wait TTLs, switch, wait, remove old). If your provider automates this, let it. If you're doing it manually, every step waits out a TTL (Rung 4) before the next.
6. **To unsign: DS out of the parent first, wait, then stop signing.** Reverse of deployment. Doing it in the wrong order is a self-lockout.

**B. Diagnosing a suspected DNSSEC failure (the debugger's ladder, extending Rung 6):**

1. **Split the world.** Does the name resolve on a non-validating path but SERVFAIL on a validating one? `dig @<validating-resolver> example.com` vs the same query with `+cd` (checking disabled — "ignore the seal, show me the letter"). If `+cd` returns data while the plain query SERVFAILs, it's DNSSEC, full stop.
2. **Look at the dates.** `dig +dnssec example.com` and read the RRSIG validity window in the answer. Expired signatures are the most common cause and are visible right there in the timestamps.
3. **Check the chain link.** Fetch the DS from the parent (`dig DS example.com`) and the DNSKEY from the child (`dig DNSKEY example.com`), and ask whether they can possibly match — a recent DNS provider migration or key change with a stale DS in the parent is the second classic cause. (Changed DNS hosts recently? That's almost certainly it — the new host signs with new keys, the old DS still vouches for the old ones.)
4. **Use a chain visualizer.** Public DNSSEC analyzer tools walk the whole chain from the root and point at the broken link — faster than hand-assembling it with dig, and the right screenshot for the incident channel.
5. **Fix at the broken link, then wait out TTLs.** Bad signatures → re-sign and push. Stale DS → update it at the registrar. And remember caches hold the *bogus* state too — recovery isn't instant.

## Produce the artifact

Write a one-page **"DNSSEC decision and incident card"** for a domain you actually control or care about (personal domain, side project, employer's marketing domain). Concretely:

1. **State the trust chain for that domain by hand.** For `yourdomain.tld`: trust anchor → root DNSKEY → DS for `.tld` in root → `.tld` DNSKEY → DS for `yourdomain.tld` in `.tld` → your DNSKEY → RRSIG over your A RRset. Then verify reality: run `dig DS yourdomain.tld +short` and `dig DNSKEY yourdomain.tld +short` and record whether the zone is actually signed today (a signed zone shows both; an unsigned one shows neither — and note that "unsigned" is a valid, chain-terminated state, not an error).
2. **Write the go/no-go call.** Three sentences: does this domain's registrar + DNS host combo support DNSSEC with automated rotation; what breaks if signatures expire (which validating populations lose you); is the operational cost worth it for this domain. A defensible "no, not for this domain, because we can't monitor expiry" is a passing answer.
3. **Write the 3 a.m. runbook stanza.** Five lines max, the B-workflow compressed: the `+cd`-vs-plain split test, the RRSIG date check, the DS/DNSKEY match check, who owns the registrar login (name a human), and the reminder that recovery waits on TTLs.

If you can hand this card to another engineer and they could both make the deployment call and survive the incident, you've got Rung 7.

## Pitfalls

- **Thinking DNSSEC encrypts anything.** It doesn't. Queries and signed answers are plaintext. Anyone equating DNSSEC with privacy has the wrong tool; that's DoH/DoT's job, and they in turn provide no end-to-end authenticity.
- **Changing DNS providers while a DS record sits in the parent.** The new provider signs with new keys (or doesn't sign at all); the old DS still vouches for the old keys; every validating resolver now SERVFAILs your domain. Provider migrations on signed zones require rolling the DS as part of the migration plan — or temporarily going unsigned, in the correct order.
- **Letting signatures expire.** The zone data is fine, the servers are up, monitoring that checks "does the authoritative answer" is green — and the domain is dead for validators anyway. Monitor signature expiry explicitly, from a validating vantage point.
- **Treating SERVFAIL as a server problem.** From Rung 6 you know SERVFAIL means "the resolver couldn't get a *usable* answer." On a validating resolver, "usable" includes "cryptographically valid." Always split with `+cd` before blaming the authoritative servers.
- **Unsigning in the wrong order.** Stopping signing while the parent still publishes your DS is indistinguishable, to a validator, from an attack — and gets the attack treatment.
- **Believing the AD flag on a machine whose stub doesn't validate.** The AD bit in a response is the *resolver's* claim that it validated. If the path from your stub to that resolver is spoofable, the bit is spoofable too. Validation protects resolver-and-behind, not the last mile — unless the stub validates or the last mile is encrypted.

> **Common misconception:** "We have HTTPS, so DNSSEC is redundant — the TLS certificate will catch a forged DNS answer anyway." Partly true and importantly false. Yes, if DNS sends a browser to an attacker's IP, the attacker still shouldn't be able to present a valid certificate for your hostname — TLS is a real backstop for browser traffic. But: certificate *issuance* itself depends on DNS. Public CAs validate domain control via DNS lookups (and honor CAA records, Rung 3) — an attacker who can spoof DNS answers *to the CA* can potentially obtain a real certificate for your domain, defeating the backstop from above; signed DNS is exactly what hardens that path (CAs increasingly validate with DNSSEC-aware resolvers and from multiple network vantage points for this reason). And plenty of traffic that follows DNS isn't certificate-verified browser traffic — mail routing via MX, service-to-service lookups with lax TLS settings, that TXT-record-based verification flow some vendor made load-bearing. HTTPS narrows the blast radius of forged DNS; it does not eliminate the reasons to authenticate DNS itself.

## Terms used

- **Cache poisoning** — tricking a resolver into caching a forged answer, which it then serves to all its clients until the TTL expires.
- **Kaminsky attack (2008)** — a technique that made cache poisoning fast and practical against then-standard resolvers; the event that pushed DNSSEC deployment from theory toward practice.
- **DNSKEY** — record publishing a zone's public key(s).
- **RRSIG** — a signature over one RRset, with built-in inception/expiration times; travels with the records through caches.
- **DS (Delegation Signer)** — a hash of the child's key, published in the *parent* zone; the link that extends trust across a delegation.
- **NSEC / NSEC3** — records providing signed proof of nonexistence, so NXDOMAIN can't be forged either; NSEC3 hashes names to make zone contents harder to enumerate.
- **Trust anchor** — the root key fingerprint pre-installed in validating resolvers; the single axiom the whole chain rests on.
- **KSK / ZSK** — Key Signing Key (signs the DNSKEY RRset; hashed into the parent's DS; rotated rarely) vs Zone Signing Key (signs everything else; rotated freely without parent involvement).
- **Validating resolver** — a recursive resolver that checks the chain of trust and returns SERVFAIL for answers that fail validation.
- **AD flag** — "Authenticated Data" header bit: the resolver's assertion that validation succeeded.
- **CD flag (`+cd`)** — "Checking Disabled": asks the resolver to skip validation and return the data regardless; the key diagnostic switch.
- **Bogus** — validator jargon for "signed, but the signature doesn't verify" (as opposed to legitimately *insecure*/unsigned).
- **DoT / DoH** — DNS over TLS / DNS over HTTPS: encrypt the stub-to-resolver hop (confidentiality); orthogonal to DNSSEC (authenticity).

## Going deeper

- **RFC 4033/4034/4035** — the DNSSEC trilogy: concepts, records, protocol. 4033's introduction is genuinely readable and states the threat model plainly.
- **RFC 5155** — NSEC3: how proof-of-nonexistence was reworked so zones can't be trivially enumerated by walking NSEC chains.
- **Liu & Albitz, *DNS and BIND*** — the security chapters ground DNSSEC in actual BIND operation: signing zones, rollover mechanics, troubleshooting validation.
- **DNSViz (dnsviz.net)** — the chain visualizer to reach for first in a suspected DNSSEC incident; paste a name, see the broken link.
- **The 2018 root KSK rollover** — ICANN's public materials on the first-ever root key rollover are a case study in changing the axiom of a global trust system in place.
- **Public postmortems of DNSSEC-related outages** — search for signature-expiry and DS-mismatch incidents at large operators; the recurring shape (silent arming, delayed detonation, partial visibility) previews Rung 10.
- **RFC 7858 (DoT) and RFC 8484 (DoH)** — the envelope side of the story, once the seal is solid.

## Check yourself

1. What attack does DNSSEC exist to stop, and why does classic DNS-over-UDP make that attack feasible?
2. Walk the chain of trust from a resolver's trust anchor to a validated A record for `shop.example.com`. Name each record type at each step.
3. A domain resolves fine via one public resolver but returns SERVFAIL via another. What's your first diagnostic command pair, and what result would confirm a DNSSEC problem?
4. Why do KSK and ZSK exist as separate keys? What can you rotate without talking to the parent zone, and why?
5. Your team is migrating a signed zone to a new DNS provider. What single record, left stale, will take the domain down for validating resolvers — and where does it live?

<details><summary>Answers</summary>

1. Cache poisoning — forging a response so a resolver caches and redistributes attacker-controlled data. UDP is connectionless, so a "response" is just a packet that arrives first with a guessable 16-bit query ID (plus source port) matching; there's no cryptographic binding of answer to answerer. The Kaminsky attack showed the guessing could be done fast enough to matter.
2. Trust anchor (built into the resolver) matches the **root DNSKEY** → root's **RRSIG** covers the **DS for `.com`** in the root zone → that DS hash matches the **`.com` DNSKEY** → `.com`'s RRSIG covers the **DS for `example.com`** → that DS matches the **`example.com` DNSKEY** → `example.com`'s **RRSIG** over the A RRset for `shop.example.com` verifies. Parent DS vouches for child DNSKEY at every hop.
3. `dig @<failing-resolver> name` vs `dig @<failing-resolver> name +cd`. If the plain query SERVFAILs but `+cd` (checking disabled) returns the records, the data exists and validation is what's failing — a DNSSEC problem. Then check RRSIG dates with `+dnssec` and compare parent DS to child DNSKEY.
4. The KSK signs only the DNSKEY RRset and is what the parent's DS record fingerprints — changing it requires a registrar/parent update, so it's rotated rarely. The ZSK signs all the zone's actual data and is vouched for by the KSK *inside* the zone, so it can be rotated freely with no parent involvement. Separation lets routine rotation stay cheap while the parent-coordinated key stays stable.
5. The **DS record**, which lives in the **parent zone** (published via the registrar). The new provider signs with new keys; a stale DS still fingerprints the old KSK; every validating resolver treats the zone as bogus and SERVFAILs it.

</details>

## TL;DR

- Classic DNS answers are unauthenticated packets; whoever answers first and guesses the query ID wins — that's cache poisoning, and one poisoned recursive resolver lies to everyone behind it.
- DNSSEC is a **wax seal, not an envelope**: it proves authenticity and integrity of records, provides zero confidentiality, and a broken seal means the answer is discarded entirely (SERVFAIL).
- Four records: **DNSKEY** (my public key), **RRSIG** (signature over an RRset, with an expiry), **DS** (hash of my child's key, published in the parent), **NSEC/NSEC3** (signed proof of nonexistence).
- Trust flows down the same tree as delegation: root trust anchor → root DNSKEY → DS in parent → child DNSKEY → RRSIG over the answer. NS says who to ask; DS says whose key to believe.
- **KSK** = registered-signature-at-the-bank (parent-fingerprinted, rotated rarely); **ZSK** = everyday pen (rotated freely, vouched for by the KSK).
- Signatures expire by design; if re-signing stops, the zone silently arms a future total outage — for validators only, which is why DNSSEC failures show as "down on some networks, fine on others."
- Diagnostic reflex: plain query SERVFAILs but `+cd` returns data → it's DNSSEC; then check RRSIG dates, then DS-vs-DNSKEY match.
- Order of operations is everything: sign before publishing DS; remove DS (and wait out TTLs) before unsigning; roll keys with overlap.
- DoH/DoT are the envelope (encrypt the stub-to-resolver hop); DNSSEC is the seal (end-to-end data authenticity). Complements, not competitors.
- HTTPS narrows but doesn't remove the need: certificate issuance itself validates domain control over DNS, and plenty of DNS-following traffic never checks a certificate.

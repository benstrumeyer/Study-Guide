# Session Resumption & 0-RTT

> Resumption lets a returning client skip the expensive parts of the TLS handshake; 0-RTT lets it send data before the handshake finishes — at the price of replayability, which only idempotent requests can safely pay.

**Tier:** 8/10 - Skipping the Line | **Lesson handle:** `session-resumption-and-0-rtt`

## Intuition

You went to a club last week. The bouncer checked your ID, scrutinized it, radioed someone, and finally let you in. On your way out, he handed you a stamped coat-check ticket: "Next time, just show me this."

That ticket is TLS session resumption. The first visit was the full handshake — certificate validation, signature verification, the whole chain-of-trust ceremony from L07. The ticket is proof that *the check already happened*. Next visit, you flash it and walk straight in. The bouncer doesn't re-verify your ID; he verifies the ticket, which only he could have issued.

Now the aggressive version: 0-RTT early data. Instead of flashing the ticket and *waiting* to be waved in, you flash it and start shouting your drink order while you're still walking through the door. If the bouncer accepts the ticket, your order is already in — you saved the wait entirely.

But here's the catch that makes this rung's judgment call: **anything you shout while walking in can be recorded and replayed.** Someone standing outside with a tape recorder can capture your shouted order and play it back at the door tomorrow — or at the club's other location across town — and the bar might pour the drink again. If your shout was "one beer," who cares. If your shout was "transfer $500 from my tab to Dave's," you have a problem.

That's the entire lesson in one scene:

- **Resumption** = skip re-verification because a prior verification is cryptographically vouched for. Cheap, safe, almost always worth it.
- **0-RTT** = send application data with zero waiting. Fast, but *replayable* — safe only for requests that can be processed twice (or ten times) without harm.

Why does anyone bother? Because of L05: for short transfers — which is most web traffic — round trips are the cost, not bandwidth. A TLS 1.3 full handshake costs one round trip before the first byte of application data (on top of TCP's one). For a user on a 60 ms RTT mobile connection hitting your API forty times a session, shaving a round trip per connection is real, felt latency. 0-RTT takes the handshake tax to zero. The protocol designers didn't add replay risk for fun; they added it because the latency win is that valuable — and then they wrote an entire appendix (RFC 8446, Appendix E.5) warning you how to not hurt yourself with it.

## What's actually happening

### First: what resumption skips, and what it doesn't

Recall from L06 that a TLS 1.3 full handshake already completes in one round trip. So resumption in TLS 1.3 is *not* primarily about saving round trips on the handshake itself — the 1-RTT cost is the same. What PSK resumption saves:

1. **CPU on both sides.** The full handshake requires the server to send its certificate chain and produce a fresh digital signature (CertificateVerify), and requires the client to validate the whole chain — signature checks, expiry checks, name checks, everything from L07. Resumption replaces all of that with symmetric-key cryptography, which is orders of magnitude cheaper.
2. **Bytes on the wire.** Certificate chains are commonly several kilobytes. On a fresh connection still in slow start (L04), a fat ServerHello flight can even cost an extra round trip just to fit. Resumption flights are tiny.
3. **The doorway to 0-RTT.** You cannot send early data without a PSK. Resumption is the prerequisite; 0-RTT is the payoff that actually removes a round trip.

> **Common misconception:** "TLS 1.3 resumption makes the handshake faster (fewer round trips)." Not by itself — a full TLS 1.3 handshake and a PSK resumption handshake are both 1-RTT. Resumption saves *computation and bytes* (no certificate, no signature validation). The round trip only disappears when you add **0-RTT early data** on top of resumption. In TLS 1.2 resumption genuinely saved a round trip (2-RTT full vs 1-RTT resumed), which is where the stale intuition comes from.

### The mechanics: PSK and NewSessionTicket

TLS 1.3 (RFC 8446) threw out the two older resumption mechanisms — session IDs (server-side cache) and TLS 1.2-style session tickets — and unified everything under a single concept: the **pre-shared key (PSK)**.

The flow:

1. **Full handshake completes.** Both sides now share a `resumption_master_secret`, derived from the handshake's key schedule.
2. **Server sends NewSessionTicket** — a post-handshake message (after Finished, over the encrypted channel). It can send one, several, or none. Each ticket contains:
   - an opaque **ticket** blob (the coat-check ticket itself),
   - a **ticket_lifetime** (capped at seven days, 604,800 seconds, by RFC 8446),
   - a **ticket_nonce** (so each ticket derives a *distinct* PSK from the same resumption secret),
   - **ticket_age_add** (a random value to obfuscate the ticket's age on the wire),
   - optionally the **max_early_data_size** extension — its presence is what says "this ticket may be used for 0-RTT, up to N bytes."
3. **The ticket blob is opaque to the client.** Typically the server encrypts the PSK and its context inside the ticket using a **session ticket encryption key (STEK)** known only to the server (or server fleet). This makes the server stateless: the client stores the state and hands it back. Alternatively a server can keep a database of ticket→PSK and hand out lookup keys — same protocol, different storage tradeoff.
4. **Client reconnects.** Its ClientHello carries the `pre_shared_key` extension (which must be the *last* extension) listing one or more ticket identities, plus a **binder** — an HMAC over the ClientHello computed with a key derived from the PSK. The binder proves the client actually possesses the PSK and binds it to *this* ClientHello, so an attacker can't splice a stolen identity onto their own hello.
5. **Server checks the ticket**, recovers the PSK, verifies the binder, and — if all is well — answers with a ServerHello selecting that PSK. No Certificate, no CertificateVerify. Authentication now rests on "you hold the secret we established last time."

One crucial default: the `psk_key_exchange_modes` extension offers two modes — `psk_ke` (PSK alone) and `psk_dhe_ke` (PSK *plus* a fresh ephemeral Diffie-Hellman exchange). Well-configured stacks use **psk_dhe_ke**: the session keys mix in fresh DH output, so the resumed connection retains **forward secrecy** — compromise of the ticket/PSK later doesn't decrypt the resumed connection's traffic. PSK-only mode gives up that property for a hair less CPU. Prefer the DHE mode.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Connection 1 — full handshake (L06/L07 machinery)
    C->>S: ClientHello + key_share
    S->>C: ServerHello, EncryptedExtensions, Certificate, CertificateVerify, Finished
    C->>S: Finished
    S->>C: NewSessionTicket (ticket, lifetime, nonce, max_early_data_size?)
    Note over C: Client stores ticket + PSK

    Note over C,S: Connection 2 — PSK resumption with 0-RTT
    C->>S: ClientHello + pre_shared_key + early_data ext<br/>+ (early data: HTTP GET, encrypted under PSK-derived key)
    S->>C: ServerHello (PSK selected), EncryptedExtensions (early_data accepted), Finished
    C->>S: EndOfEarlyData, Finished
    Note over C,S: 1-RTT keys now active — full protections resume
```

**The ticket from connection 1 lets connection 2 skip certificates entirely and ship application data in its very first flight.**

### 0-RTT early data: how the round trip disappears

With a PSK in hand and a ticket that permitted early data, the client can derive a **client_early_traffic_secret** from the PSK plus its own ClientHello — *before hearing anything from the server* — and immediately encrypt application data under it. That early data rides in the same first flight as the ClientHello. If the server accepts (it signals acceptance with the `early_data` extension in EncryptedExtensions), the request was effectively processed with **zero additional round trips** beyond the transport's own setup. If the server rejects — maybe the ticket expired, the STEK rotated, or the server just doesn't do 0-RTT — the client falls back cleanly: it retransmits the same data after the handshake completes, under full 1-RTT keys. Rejection costs you the optimization, never correctness.

(QUIC, next rung, fuses this with its transport handshake so a resuming client can put an encrypted HTTP request in the *first UDP datagram it ever sends* — true 0-RTT including transport setup. Same TLS machinery, same caveats.)

### Why 0-RTT is dangerous: the replay problem

Now the heart of the rung. Everything encrypted at 1-RTT and later is protected by keys that mix in **the server's fresh randomness** from ServerHello. That freshness is what makes each connection's traffic unique and unreplayable — an attacker who records a session cannot feed it back, because a new connection has new server randomness and the old ciphertext won't decrypt.

Early data has no such luck. Its keys derive **only from the PSK and the client's own ClientHello** — nothing from the server, because the server hasn't spoken yet. That means the ClientHello + early data flight is a self-contained, valid unit that stands on its own. An attacker on the path can:

1. **Record it and replay it** — to the same server, later.
2. **Replay it to a different server** in the same fleet. This is the nasty one: a global service with datacenters in Virginia and Frankfurt shares STEKs across them (it must, or tickets wouldn't resume cross-datacenter). An attacker records the flight in transit to Virginia and replays it to Frankfurt. Each server, seeing it for the first time, happily accepts.
3. Exploit **legitimate client retransmission**: if the server rejects early data, the client re-sends the request at 1-RTT — so under normal operation the application may *already* see the same request twice. TLS explicitly does not promise your application will see early data at most once.

The TLS layer itself does prevent trivial infinite-replay against *one* server process: the handshake won't complete twice for the same ClientHello if the server keeps state. RFC 8446 Appendix E.5 describes the mitigations available:

- **Single-use tickets**: server keeps a database, deletes a ticket at first use. Strong — but requires shared, consistent state, which is exactly what's hard across a global fleet (and reintroduces the statefulness tickets were built to avoid).
- **ClientHello recording ("strike registers")**: remember recently-seen ClientHellos within a freshness window and reject duplicates. Works per-zone; still leaks replays across zones that don't share the register.
- **Freshness checks**: the client sends an `obfuscated_ticket_age`; the server checks the claimed ticket age against the expected round-trip window and rejects stale flights. Narrows the replay window; doesn't close it.

The honest summary in the RFC's own spirit: **there is no complete, cheap defense against 0-RTT replay in a distributed deployment.** Which is why the safety burden moves up a layer — to your application.

### Idempotency: the safety condition

An operation is **idempotent** if performing it N times has the same effect as performing it once. `GET /article/42` — idempotent. `PUT /user/7/email = x@y.com` — idempotent (setting it twice is the same as once). `POST /transfer?amount=500` — emphatically not.

The deployment rule that falls out:

- **Only allow early data to carry requests that are safe under replay.** In HTTP terms, the practical policy most CDNs and servers adopt: accept 0-RTT only for methods defined as safe (GET, HEAD), and even then be suspicious — plenty of real-world GETs have side effects (`GET /logout`, `GET /api/rotate-key?...`, single-use tokens in query strings). Method is a heuristic, not a proof.
- **RFC 8470 ("Using Early Data in HTTP")** gives the plumbing for doing this properly end-to-end: a proxy or front-end that accepts early data forwards the request with an `Early-Data: 1` header, so the origin knows this request arrived pre-handshake; any hop that considers the request unsafe to process early can respond **425 Too Early**, which instructs the client to retry after the handshake completes. That turns "is this replay-safe?" into a per-request decision made by the code that actually knows the semantics.
- **The application must tolerate at-least-once delivery** for anything permitted in early data. If your handlers are already idempotent (idempotency keys, dedup at the datastore), 0-RTT costs you little. If they're not, no TLS-layer knob makes it safe.

There's a second, quieter cost worth naming: **early data has weaker forward secrecy.** It's encrypted under a key derived from the PSK alone — no ephemeral DH has happened yet. If the ticket key (STEK) is ever compromised and the attacker recorded traffic, all early data sent under tickets protected by that STEK is decryptable. This is why STEK management matters even if you never enable 0-RTT: **rotate STEKs frequently** (hours to a day is common practice), because a long-lived STEK is a skeleton key over every resumed session it minted. Tickets also enable **linkability**: a client presenting the same ticket across connections lets observers (and the server) correlate them — one reason browsers scope tickets per-site and privacy-sensitive clients limit ticket reuse.

```mermaid
flowchart TD
    A[Request wants to ride 0-RTT] --> B{Does the ticket permit early data?}
    B -- no --> Z[Send at 1-RTT after handshake]
    B -- yes --> C{Is the request idempotent / safe under replay?}
    C -- "no (POST, mutations, one-time tokens)" --> Z
    C -- yes --> D{Can origin see Early-Data header and answer 425 if unsure?}
    D -- no --> Z
    D -- yes --> E[Send as early data]
    E --> F{Server accepts?}
    F -- yes --> G[Processed with zero extra RTT]
    F -- "no (STEK rotated, expired, policy)" --> H[Client replays same request at 1-RTT — correctness preserved]
```

**0-RTT is opt-in at every layer: the ticket must allow it, the request must be replay-safe, and the origin must retain veto power via 425.**

### The three handshakes, side by side

| Property | Full 1-RTT handshake | PSK resumption (1-RTT) | PSK + 0-RTT early data |
|---|---|---|---|
| Round trips before app data (TLS layer) | 1 | 1 | **0** |
| Certificate sent / validated | yes | no | no |
| Server CPU cost | signature + full key schedule | symmetric ops (+ DHE if psk_dhe_ke) | same as resumption |
| Forward secrecy | yes (ephemeral DH) | yes with psk_dhe_ke | **not for the early data itself** |
| Replay-safe | yes | yes | **no — application must tolerate replays** |
| Server can stay stateless | yes | yes (self-encrypted tickets) | mostly — anti-replay wants state |
| Right default | first contact | returning clients, always fine | returning clients, **idempotent requests only** |

**Each column trades a little more safety for a little less latency; the last column's discount is paid in replay tolerance.**

## The workflow (copy this)

Two workflows: one to *observe* resumption and 0-RTT with your own eyes, one to *decide policy* for a service you run.

**A. See it on the wire (any TLS 1.3 server, e.g. your own or a public site):**

1. **Full handshake, save the ticket:**
   ```
   openssl s_client -connect example.com:443 -tls1_3 -sess_out /tmp/tls_sess
   ```
   In the output, note `Verification: OK`, the certificate chain (L07 in action), and after the handshake one or more `Post-Handshake New Session Ticket arrived` lines. Check the session block for `Max Early Data:` — nonzero means the server advertises 0-RTT.
2. **Resume with the ticket:**
   ```
   openssl s_client -connect example.com:443 -tls1_3 -sess_in /tmp/tls_sess
   ```
   Look for `Reused, TLSv1.3` in the session summary and note the *absence* of a certificate chain in the flight — that's the skipped work.
3. **Attempt early data** (only against a server showing nonzero Max Early Data):
   ```
   printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' > /tmp/req
   openssl s_client -connect example.com:443 -tls1_3 -sess_in /tmp/tls_sess -early_data /tmp/req
   ```
   The output states whether early data was **accepted** or **rejected**. Rejected is not an error — it's the fallback path working.
4. **Verify the fallback intuition:** re-run step 3 with a stale ticket (wait past the lifetime, or use a ticket from a different host) and watch the stack degrade to a full handshake. Nothing breaks; you just pay the round trip again.

**B. Set 0-RTT policy for a service you operate:**

1. **Inventory the traffic.** What fraction of requests are GET/HEAD with no side effects? That fraction is your maximum possible 0-RTT benefit surface.
2. **Enable resumption everywhere** (it almost certainly already is). Confirm `psk_dhe_ke` mode and **STEK rotation** on a schedule of hours, not months, and that STEKs are distributed — not identical forever — across the fleet.
3. **Decide the 0-RTT gate.** Default posture: terminate 0-RTT at the edge, allow it only for safe methods, and forward `Early-Data: 1` to origins per RFC 8470.
4. **Audit "safe" endpoints for lies.** Grep for GET handlers that mutate: logout, token consumption, counters that matter, anything billing-adjacent. Either fix them to be truly safe or return 425 Too Early when `Early-Data: 1` is present.
5. **Make mutating paths idempotent anyway** (idempotency keys on POSTs). This defends against 0-RTT replay *and* ordinary client retries — the same discipline pays twice.
6. **Verify:** run workflow A against your own endpoint; confirm early data is accepted for a plain GET and that a POST attempted as early data is refused or answered with 425.

## Produce the artifact

Write a one-page **0-RTT policy memo** for a service you know well (real or the study-guide's running example). It must contain:

1. A three-row table — full handshake / resumption / 0-RTT — with columns for latency, CPU, forward secrecy, and replay risk, in your own words.
2. Your service's **early-data allowlist**: which endpoints may ride 0-RTT and *why each is replay-safe*, plus at least one endpoint that looks safe (a GET) but isn't, with the reason.
3. The **failure story**: a concrete narrative of what an attacker does with a recorded early-data flight against your service if the allowlist were wrong (which datacenter they replay to, what state gets duplicated).
4. Your **STEK rotation and ticket lifetime** choices, with one sentence justifying each.

If you can, append the raw `openssl s_client` output from workflow A showing `Reused, TLSv1.3` — evidence you've seen resumption, not just read about it.

## Pitfalls

- **Assuming resumption saves a round trip in TLS 1.3.** It saves CPU and bytes; only 0-RTT saves the round trip. (In TLS 1.2 resumption did save an RTT — old blog posts will mislead you.)
- **Treating "GET" as a proof of replay safety.** Method semantics are a convention, not an enforcement. `GET /logout` and query-string one-time tokens are classic replay casualties.
- **Enabling 0-RTT at a CDN while the origin never sees `Early-Data`.** If the edge accepts early data and forwards it as an ordinary request, the origin can't apply 425 Too Early — you've silently made the edge's policy your only defense.
- **Long-lived or never-rotated STEKs.** A static ticket key converts "forward secrecy" into a marketing term: one key compromise decrypts recorded early data and (in psk_ke mode) resumed sessions across its entire lifetime.
- **Believing single-use tickets solve replay globally.** They solve it per consistent datastore. Cross-datacenter replay is exactly where the shared-state assumption breaks.
- **Forgetting the client's own retransmit.** Even with zero attackers, a rejected early-data flight is legitimately re-sent at 1-RTT — your application can see the request twice through pure normal operation. If that already scares you, your endpoint didn't belong in early data.
- **Confusing ticket lifetime with session security.** A seven-day ticket doesn't mean seven days of one session; it bounds how long the coat-check ticket is honored. Shorter lifetimes shrink both the replay-freshness window and linkability.

## Terms used

- **PSK (pre-shared key)** — a symmetric key both sides already hold; in resumption, derived from the previous connection's `resumption_master_secret`.
- **NewSessionTicket** — post-handshake TLS 1.3 message delivering a ticket (an opaque handle to a PSK) plus lifetime and early-data allowance.
- **STEK (session ticket encryption key)** — server-side key that encrypts ticket contents so the server can stay stateless; must be rotated.
- **Binder** — HMAC in the ClientHello proving the client holds the PSK and binding it to this specific hello.
- **psk_dhe_ke** — resumption mode mixing a fresh ephemeral Diffie-Hellman exchange into the PSK, preserving forward secrecy for the resumed session.
- **0-RTT / early data** — application data encrypted under a PSK-derived key and sent in the client's first flight, before any server response.
- **Replay attack** — re-sending a recorded valid message so the receiver processes it again.
- **Idempotent** — an operation whose effect after N executions equals its effect after one.
- **Strike register** — server-side memory of recently seen ClientHellos used to reject duplicates within a freshness window.
- **425 Too Early / Early-Data header** — RFC 8470's HTTP mechanics letting origins refuse or knowingly accept requests that arrived as early data.
- **Forward secrecy** — property that compromise of long-term or later keys doesn't decrypt previously recorded traffic; weakened for early data.

## Going deeper

- **RFC 8446, §2.3, §4.2.10, §4.6.1, and Appendix E.5** — the primary source: PSK modes, early data, NewSessionTicket, and the anti-replay discussion. Appendix E.5 is short and worth reading verbatim.
- **RFC 8470 — Using Early Data in HTTP** — the `Early-Data` header and 425 Too Early; how the replay decision is pushed to the layer that understands request semantics.
- **Grigorik, *High Performance Browser Networking*, TLS chapter** — the latency framing that motivates all of this (written pre-1.3, so map its resumption math onto the 1.2 model consciously).
- **Your own TLS terminator's docs** (nginx `ssl_early_data`, HAProxy, or your CDN's 0-RTT setting) — see exactly which knobs exist and what their defaults imply about the vendor's risk posture.
- Next rung, **L09**, takes this same PSK/0-RTT machinery and fuses it into QUIC's transport handshake — where "zero round trips" starts meaning zero including the transport itself.

## Check yourself

1. In TLS 1.3, what does PSK resumption actually save compared to a full handshake, and what does it *not* save?
2. Walk through why early data is replayable but 1-RTT data is not. What ingredient is missing from the early-data keys?
3. Your fleet spans two datacenters sharing STEKs. Why does a single-use-ticket database in each datacenter fail to stop replay, and what would it take to fix it?
4. A teammate proposes enabling 0-RTT for all GET requests. Give two concrete examples of GETs that make this unsafe, and name the RFC 8470 mechanisms that let the origin defend itself.
5. Why does psk_dhe_ke mode matter for a resumed session's forward secrecy, and why does even that mode not protect the early data itself?

<details><summary>Answers</summary>

1. It saves server and client CPU (no certificate transmission, no signature generation/verification, no chain validation) and several kilobytes on the wire. It does **not** save a round trip — full and resumed TLS 1.3 handshakes are both 1-RTT. The round trip is only saved by adding 0-RTT early data.
2. 1-RTT keys mix in the server's fresh random contribution from ServerHello, so recorded ciphertext is useless against any new connection. Early-data keys derive only from the PSK and the client's own ClientHello — no server freshness — so the recorded ClientHello + early data flight is a valid, self-contained unit any server holding the PSK will accept as new.
3. Each datacenter's database only knows the tickets *it* has seen. An attacker records the flight headed to datacenter A and replays it to datacenter B, which sees the ticket for the first time and accepts. Fixing it requires a globally consistent used-ticket store (or shared strike register) — synchronous cross-datacenter state, which is expensive and reintroduces the statefulness tickets were designed to remove.
4. Examples: `GET /logout` (replay logs the user out again / churns sessions), a GET consuming a one-time token or signed URL in the query string (replay redeems it twice), GETs that increment meaningful counters or trigger emails. Defenses: the front-end forwards `Early-Data: 1` so the origin knows the request arrived pre-handshake, and the origin responds **425 Too Early** to force the client to retry after the handshake.
5. psk_dhe_ke mixes a fresh ephemeral Diffie-Hellman exchange into the resumed session's key schedule, so later compromise of the ticket/PSK/STEK doesn't decrypt that session's 1-RTT traffic. But early data is sent *before* any DH exchange can occur — its key comes from the PSK alone — so a compromised STEK plus recorded traffic decrypts the early data regardless of mode.

</details>

## TL;DR

- TLS 1.3 resumption = PSK: the server hands out **NewSessionTicket**s; the client returns one with a **binder** proving it holds the key; certificates and signatures are skipped.
- Resumption saves **CPU and bytes, not round trips** — full and resumed 1.3 handshakes are both 1-RTT.
- **0-RTT early data** is what removes the round trip: application data encrypted under a PSK-derived key, sent alongside the ClientHello.
- Early-data keys contain **no server freshness**, so the flight can be **recorded and replayed** — including to other servers in the fleet sharing ticket keys.
- TLS-level mitigations (single-use tickets, strike registers, freshness checks) narrow but **cannot fully close** the replay window in distributed deployments (RFC 8446 App. E.5).
- Safety condition: only **idempotent, replay-tolerant requests** ride 0-RTT; RFC 8470's `Early-Data: 1` header and **425 Too Early** let origins enforce it per request.
- Rejected early data is retransmitted at 1-RTT — the fallback is safe, and it also means the app can legitimately see the same request twice.
- Use **psk_dhe_ke** for forward secrecy on resumed sessions; early data itself never gets forward secrecy.
- **Rotate STEKs** aggressively — a long-lived ticket key is a master key over every session it minted.
- Coat-check rule: flash the ticket freely; never shout anything through the door you can't afford to have shouted twice.

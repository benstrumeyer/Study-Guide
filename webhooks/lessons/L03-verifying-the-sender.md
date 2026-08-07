# Verifying the Sender
> An open URL is a hole; verify an HMAC signature over the raw body with a shared secret, in constant time.

**Tier:** 3/10 - Verifying the Sender | **Lesson handle:** `verifying-the-sender`

## Intuition

Your endpoint from the last lesson accepts a POST, parses JSON, returns 200. It also accepts a POST from literally anyone. There is nothing about the request that ties it to the provider you registered with — no login, no session, no API key in a header that only you and the provider know. It's just a public URL sitting on the internet, and public URLs get found. Scanners crawl for them. Anyone who guesses or leaks your endpoint can POST a fake `payment.succeeded` event and your system will happily mark an order paid, or a fake `user.deleted` event and your system will happily delete the account.

The fix providers converge on is the same one used for message authentication everywhere: HMAC. The provider and you share a secret, known only to the two of you. When the provider sends a webhook, they compute a signature — a keyed hash — over the exact bytes of the request body, using that secret, and attach it as a header. You recompute the same hash over the same bytes with the same secret, and compare. If they match, the request could only have been produced by someone holding the secret. If they don't, you reject it before it touches your business logic.

This is not encryption. The payload is still plaintext — anyone can read it. HMAC gives you two things: authenticity (this came from someone with the secret) and integrity (the bytes weren't altered in transit). That's exactly what you need here, because the threat isn't eavesdropping, it's forgery.

## What's actually happening

HMAC stands for Hash-based Message Authentication Code. The construction is `HMAC(key, message) = H((key XOR opad) || H((key XOR ipad) || message))` — but you will never write that by hand. Every language has a standard-library implementation (Node's `crypto.createHmac`, Python's `hmac` module, Go's `crypto/hmac`). What you need to understand is the contract, not the internals:

- **Key**: the shared secret. Random, high-entropy, generated once per provider-consumer pairing (often per-endpoint on the provider side — more on that in Lesson 7).
- **Message**: the *exact bytes* of the HTTP request body, before any parsing.
- **Output**: a fixed-length digest, typically hex- or base64-encoded, that the provider puts in a header like `X-Signature`, `Stripe-Signature`, or `X-Hub-Signature-256`.

The critical, easy-to-miss detail: you must hash the *raw bytes*, not a re-serialized version of the parsed object. If your framework auto-parses the body into a JSON object before your handler runs, and you then call `JSON.stringify()` on it to verify, you will get a different byte sequence than what the provider hashed — different key ordering, different whitespace, different number formatting. The signature will never match, and you'll either reject everything (safe but broken) or, worse, someone "fixes" it by disabling verification (broken and dangerous). This single footgun is responsible for more "verification is impossible with this provider" support tickets than any actual cryptography.

The safe comparison matters too. Comparing two strings with `==` or `===` in most languages short-circuits: it returns `false` the instant it finds a mismatched byte. That means the *time the comparison takes* leaks how many leading bytes were correct. This is a real, exploitable side channel called a timing attack — an attacker who can send many requests and measure response latency can recover the correct signature byte by byte, without ever guessing the secret directly. It's slow (thousands of requests) but it's real, it's been demonstrated against production systems, and it's a two-line fix, so there's no excuse. The fix is a **constant-time comparison** — a function that always takes the same amount of time regardless of where the mismatch occurs, typically by XOR-ing every byte and accumulating the result rather than returning early. `crypto.timingSafeEqual` in Node, `hmac.compare_digest` in Python, `subtle.ConstantTimeCompare` in Go — every ecosystem ships one. Use it. Never write your own byte comparison for this.

```mermaid
sequenceDiagram
    participant P as Provider
    participant N as Network / Attacker
    participant E as Your Endpoint
    P->>P: raw_body = serialize(event)
    P->>P: sig = HMAC(secret, raw_body)
    P->>E: POST raw_body, header X-Signature=sig
    N--)E: POST forged_body, header X-Signature=guess
    E->>E: recomputed = HMAC(secret, request.raw_body)
    E->>E: constant_time_compare(recomputed, header_sig)
    alt match
        E->>E: process event
        E->>P: 200 OK
    else no match
        E->>N: 401 Unauthorized (body discarded, unparsed)
    end
```
**Takeaway: the signature is checked against the raw bytes before parsing, and comparison never short-circuits — the provider's real request and a forged one are handled by the exact same gate.**

Some providers add more to the signed message than just the body — Stripe, for example, signs `timestamp + "." + raw_body` rather than the raw body alone, which is what enables replay protection (Lesson 4). For this lesson, treat "the message" as whatever the provider's docs say to hash — always the raw body at minimum, sometimes body plus a timestamp or other header value concatenated in a specific order. Get that concatenation format wrong — wrong separator, wrong order, extra whitespace — and every signature fails, for the same "different bytes in, different hash out" reason.

> **Common misconception:** "HMAC verification means the payload is encrypted / private." No. HMAC proves *authenticity and integrity*, not confidentiality. Anyone intercepting the request can still read the full payload in plaintext. If you need confidentiality too, that's TLS's job (which you should already have via HTTPS) — HMAC is solving a different problem: proving the sender knows the secret, not hiding the content.

## The workflow (copy this)

This is the shape every HMAC-verification middleware follows, regardless of language or provider:

1. **Get the raw body as bytes/string, before your framework parses it.** Most web frameworks parse JSON automatically and discard the raw bytes by default — you have to opt into keeping them (e.g., Express's `express.raw()` or a `verify` callback on the JSON parser, Flask's `request.get_data()` called before `request.json` is accessed).
2. **Read the signature header** the provider sends (name varies: `X-Signature`, `X-Webhook-Signature`, `Stripe-Signature`, etc.). If it's missing, reject immediately — 400 or 401, don't try to process.
3. **Recompute the HMAC** over the raw body (or body+timestamp, per the provider's spec) using your stored secret and their specified hash algorithm (SHA-256 is the near-universal default; check the docs, don't assume).
4. **Decode both sides to the same format** (both hex, or both bytes) before comparing — mismatched encoding is a common false-negative source.
5. **Compare using a constant-time function.** Never `==`/`===`/`.equals()` on raw strings.
6. **On mismatch: reject with a 4xx, log the attempt, do not touch business logic.** On match: proceed to parse and process (next lessons).
7. **Store the secret like any other credential** — environment variable or secrets manager, never committed, never logged, rotatable without a code deploy.

```mermaid
flowchart TD
    A[Request arrives] --> B{Signature header present?}
    B -- No --> R[Reject 400/401]
    B -- Yes --> C[Capture raw body bytes]
    C --> D[Recompute HMAC with stored secret]
    D --> E{Constant-time match?}
    E -- No --> R
    E -- Yes --> F[Parse body, hand to processing pipeline]
```
**Takeaway: verification is a gate before parsing, not a check mixed into it — nothing downstream runs until the signature matches.**

## Produce the artifact

Build the artifact: harden your Lesson 2 receiver with signature verification, using a fake-provider setup you control end to end (you'll need this same rig for Lessons 4-6).

1. Generate a secret (any random 32-byte value, hex-encoded is fine) and store it as an environment variable your endpoint reads — do not hardcode it.
2. Write a small "sender" script that builds a sample JSON payload, computes `HMAC-SHA256(secret, raw_body)`, and POSTs it to your endpoint with the signature in a custom header (name it `X-Signature`).
3. In your endpoint, add middleware/logic that: captures the raw body, reads `X-Signature`, recomputes the HMAC, and compares using your language's constant-time compare function. Log which path was taken (matched / rejected-missing-header / rejected-mismatch) but never log the secret or the signature values themselves.
4. Prove it works both ways:
   - Send a correctly-signed request → confirm 200 and that your handler's business logic actually ran (log line, DB row, whatever you're using as evidence).
   - Send the same payload with one byte of the signature flipped → confirm 401/400 and that business logic did *not* run.
   - Send a correctly-signed *outer* request but then mutate one character of the body after computing the signature (simulating a proxy or middleware that re-serializes) → confirm this also fails, which proves you're hashing raw bytes and not something re-parsed.
5. Write down, in a sentence, where your secret is stored and how it would be rotated. You don't need to build rotation — just be able to answer it, since Lesson 7 makes you the one issuing secrets.

## Pitfalls

- **Verifying against the parsed/re-serialized body instead of raw bytes.** This is the single most common bug. Any middleware, proxy, or "helpful" JSON parser that transforms the body before your verification code sees it will silently break every signature. Symptom: verification "works" in a curl test but fails for real provider traffic that has different key ordering or spacing.
- **Non-constant-time comparison.** `if (mySig === theirSig)` is a timing side channel. It's a small, boring fix — use the standard-library constant-time compare — but it's the kind of thing that looks fine in review and only matters against a determined attacker.
- **Trusting the algorithm name from the request instead of pinning it.** If a provider header specifies which hash algorithm was used, don't let attacker-supplied input choose your algorithm (an analog of the classic JWT `alg: none` bug) — hardcode the algorithm your integration expects, per the provider's docs.
- **Logging the secret or the raw signature during debugging and forgetting to remove it.** Signature values themselves aren't as sensitive as the secret, but logging the secret even once (in an env dump, a stack trace, an error message) means you should treat it as compromised and rotate it.
- **One secret shared across all environments.** Using the same webhook secret in staging and production means a leaked staging log can forge production events. Providers typically issue separate secrets per environment/endpoint for exactly this reason.
- **Skipping verification "temporarily" during development and shipping it that way.** The endpoint from Lesson 2 works fine without verification, which makes it tempting to leave the check for "later." Treat an unverified webhook endpoint as equivalent to an unauthenticated admin API — because functionally, that's what it is.
- **Rejecting *after* running side effects.** Some implementations parse the body, start processing, and check the signature somewhere in the middle. Verification has to be the first gate, before any state changes, full stop.

## Terms used

- **HMAC (Hash-based Message Authentication Code)**: a keyed hash function that proves a message was produced by someone holding a shared secret, without revealing the secret itself.
- **Shared secret**: a random value known only to the provider and the specific consumer/endpoint; the key input to the HMAC.
- **Raw body**: the exact, unmodified bytes of the HTTP request payload as sent over the wire, before any JSON parsing or transformation.
- **Signature header**: the HTTP header (name varies by provider) carrying the computed HMAC digest, typically hex- or base64-encoded.
- **Constant-time comparison**: a comparison algorithm that takes the same amount of time regardless of where two inputs first differ, closing the timing side channel that a naive `==` comparison opens.
- **Timing attack**: an attack that infers secret information by measuring how long an operation takes, exploiting comparisons that short-circuit on the first mismatch.
- **Digest / hash output**: the fixed-length result of the HMAC computation, deterministic for a given key and message.

## Going deeper

- Read the "Verify events" section of a real provider's webhook docs you actually plan to integrate with (Stripe, GitHub, Shopify, Twilio all publish clear worked examples with sample code) and compare their exact signed-message construction to the generic version taught here — note whether they sign body-only or body+timestamp+separator.
- Look up your language's constant-time comparison function specifically and read its doc comment; confirm it operates on bytes/buffers, not strings, since string-to-bytes coercion can itself reintroduce timing variance in some runtimes.
- Read about HMAC's construction (the nested-hash structure mentioned in "What's actually happening") if you want the "why it's secure" story — specifically why it resists the length-extension attacks that plain `H(key || message)` is vulnerable to.

## Check yourself

<details><summary>Questions</summary>

1. Why does verifying the raw body bytes matter more than verifying "the same JSON data"?
2. What specifically does HMAC verification prove, and what does it *not* prove, about a webhook request?
3. Why is `signature1 === signature2` a security bug even if it "works" in every test you run?
4. If your endpoint's signature check always fails against a real provider but always passes in your own test script, what's the most likely cause?
5. Where does signature verification belong in your request-handling pipeline relative to parsing and business logic — and why does that ordering matter?

</summary>

<details><summary>Answers</summary>

1. Because JSON serialization isn't canonical — key order, whitespace, and number formatting can differ between the bytes the provider actually hashed and any re-serialized version your code produces, even if the underlying data is "the same." Hashing anything other than the exact raw bytes produces a different digest and a false rejection (or a "fix" that disables verification).
2. It proves authenticity (the sender holds the shared secret) and integrity (the bytes weren't altered in transit). It does *not* prove confidentiality — the payload is still plaintext to anyone who intercepts it — and it doesn't prove the sender's identity beyond "possesses this specific secret."
3. Because standard string/array equality operators short-circuit on the first mismatched byte, making comparison time vary with how many leading bytes are correct. An attacker who can measure response timing across many requests can exploit that variance to recover the correct signature byte by byte, without knowing the secret.
4. Almost certainly the framework is parsing the body into an object before your verification code runs, and you're hashing a re-serialized version instead of the raw bytes — your own test script bypasses this because it sends and hashes the same raw string directly.
5. It belongs first, before parsing and before any business logic executes. Verification is a gate: an unmatched signature should short-circuit the entire request before touching downstream state, otherwise you risk running side effects on an unverified — potentially forged — payload.

</details>
</details>

## TL;DR

- An unauthenticated webhook endpoint is a public write API in disguise — anyone who finds the URL can POST forged events.
- HMAC over the raw request body, using a secret shared only with the provider, proves authenticity and integrity — not confidentiality.
- Always hash the exact raw bytes, before any JSON parsing; re-serialized bodies produce different bytes and break every signature.
- Some providers sign body+timestamp with a specific separator — follow their exact spec, not a generic assumption.
- Always compare signatures with a constant-time function; naive `==`/`===` leaks timing information exploitable as a side channel.
- Reject on missing header or mismatch with a 4xx, before parsing proceeds or any business logic runs.
- Store the secret like any credential: env var or secrets manager, never hardcoded, never logged, rotatable per environment/endpoint.
- Verification is necessary but not sufficient — it doesn't stop replay of a previously-valid, correctly-signed request (that's Lesson 4).

# Rung 4 — JWT: What a Signed Token Actually Is

> **Most developers can read a JWT but can't safely verify one**: knowing how to decode the three parts is less than half the job — the other half is a strict verification checklist that closes the footguns vetted libraries were built to slam shut.

**Tier:** Novice  ·  **Lesson handle:** A decoded real JWT labeled part-by-part and claim-by-claim, plus an ordered verification checklist (expected algorithm → key → signature → exp/nbf → iss → aud) annotated with the attack each step prevents and the library chosen instead of hand-rolled crypto.

---

## Intuition

Picture a government-issued letter sealed in a special envelope. The envelope has a transparent window — you can read every word of the letter without opening it. Nothing inside is hidden. But stamped across the flap is a wax seal embossed with the sender's unique crest. If anyone tampers with the letter after it was sealed — changes a word, swaps the recipient's name, extends the expiry date — the wax seal cracks or the embossing no longer matches, and any trained official can spot the forgery instantly.

A JSON Web Token works exactly like that envelope. The payload — the part that says who you are, what your permissions are, and when the token expires — is readable by anyone who intercepts it, because it is encoded in base64url, not encrypted. There is no secret protecting the contents from being read. The signature is only there to prove that a specific party with a specific key produced those exact bytes, and that nothing has been changed since.

This has an immediate consequence that surprises a lot of developers: **a JWT is not a safe place to store sensitive information**. If you put a user's medical history, their plaintext password, or a private API key into a JWT payload, anyone who ever sees that token in a network log, a browser history entry, a server-access log, or a JavaScript variable can read it without any key at all. The signature proves authorship and integrity, not confidentiality.

The second surprise is how easy it is to verify a JWT *incorrectly*. The token itself contains a header that tells you which algorithm was used to sign it. If you naively trust that header and use whichever algorithm it names — rather than pinning the algorithm you expect from your own configuration — you have handed an attacker the keys to forge tokens. The two most notorious footguns in JWT land, `alg:none` and algorithm confusion, both exploit exactly this trust. Vetted libraries close these holes by design; hand-rolled verification code almost always leaves them open.

By the end of this lesson you will be able to decode any JWT, label every field, explain what the signature does and does not protect, and produce a strict verification checklist that names the attack each step prevents.

---

## What's Actually Happening

### The three-part structure

A JWT looks like this in the wild:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS0yMDI0LTAxIn0
.
eyJzdWIiOiJ1c2VyXzEyMyIsImlzcyI6Imh0dHBzOi8vYXV0aC5leGFtcGxlLmNvbSIsImF1ZCI6Imh0dHBzOi8vYXBpLmV4YW1wbGUuY29tIiwiZXhwIjoxNzE3MjgwMDAwLCJuYmYiOjE3MTcyNzY0MDAsImlhdCI6MTcxNzI3NjQwMCwicm9sZSI6ImVkaXRvciJ9
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Three base64url-encoded segments separated by dots. The dots are the boundary markers. That's it. The whole format is: `<header>.<payload>.<signature>`.

**The header** decodes to a small JSON object that describes the token itself — its type and how it was signed:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2024-01"
}
```

- `alg` names the signing algorithm. Common values are `HS256`, `RS256`, and `ES256`. We will cover what these mean shortly.
- `typ` is almost always `"JWT"`. It identifies the token type.
- `kid` (key ID) is an optional but important hint: it tells the verifier which specific key was used to sign the token, so the verifier can look it up from a set of keys without trying them all. You will see this paired with JWKS endpoints in rung 8.

**The payload** decodes to the claims object — the actual data the token carries:

```json
{
  "sub": "user_123",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "exp": 1717280000,
  "nbf": 1717276400,
  "iat": 1717276400,
  "role": "editor"
}
```

Claims are just key-value pairs. Some are registered — meaning the JWT spec (RFC 7519) defines their names and semantics. Others, like `role` here, are custom claims your application adds for its own purposes. We will go through every registered claim in the list above.

**The signature** is not JSON. It is the raw output of the signing operation, itself base64url-encoded. To produce it, the issuer takes the exact bytes of `<header>.<payload>` (the first two segments, as they appear in the token string), runs a signing algorithm over those bytes using a key, and appends the result as the third segment. To verify, you do the same computation over the same bytes with the appropriate key and check that the result matches. If a single character in the header or payload has been changed, the signature will not match.

This is why the structure is so elegant and so tricky: **the signature covers the header too**. Changing the `exp` claim in the payload breaks the signature. Changing the `alg` claim in the header also breaks the signature — unless the attacker has access to the signing key. We will return to this when we discuss the footguns.

```mermaid
flowchart LR
    H["Header<br/>(base64url)"] --> HP["header.payload<br/>(exact bytes)"]
    P["Payload<br/>(base64url)"] --> HP
    HP --> SIGN["Sign with key"]
    SIGN --> S["Signature<br/>(3rd segment)"]
```
*The signature is computed over the header and payload bytes together, so tampering with either one breaks it.*

### Signed, not encrypted — and why that matters every day

Base64url is an encoding, not encryption. It is a reversible mapping from binary bytes to URL-safe ASCII characters. Any tool or one-liner can decode it in milliseconds, with no key required. The payload of every JWT you have ever issued is readable right now by anyone who has a copy of the token.

The practical rules that follow from this:

1. **Never put a password in a JWT.** Not a hashed one, not a plaintext one.
2. **Never put a private key, API secret, or internal system credential in a JWT.**
3. **Never put anything that would embarrass you or your users if read by a stranger.**

If you need to transmit confidential data inside a token structure, the spec does define JSON Web Encryption (JWE), which actually encrypts the payload. But JWE is a separate, much less common format. When someone says "JWT" in practice, they almost always mean a signed-only token, and the payload is plain.

The things JWTs are fine for: user identity assertions (`sub`, `email`), coarse role or scope claims, token metadata (`exp`, `iss`, `aud`). These are not secrets — they are structured claims that the recipient needs to make authorization decisions.

### Symmetric vs asymmetric signing

There are two fundamentally different ways to sign a JWT, and the choice between them has architectural consequences.

**Symmetric signing (HS256, HS384, HS512)** uses a single shared secret. The issuer uses the secret to produce the HMAC (Hash-based Message Authentication Code), and the verifier uses the same secret to recompute it and compare. If the two match, the token is valid.

The `256`, `384`, and `512` numbers refer to the SHA hash variant used inside the HMAC — SHA-256, SHA-384, SHA-512. HS256 is the most common.

The implication: **every party that needs to verify a symmetric JWT must hold the secret**. If you have a single authorization server and a single API service and they are operated by the same team, this is fine. But if you want multiple independent services — or a third-party service — to verify tokens without giving them the ability to forge new ones, symmetric signing breaks down. Anyone who can verify can also forge, because verifying and signing use the same key.

**Asymmetric signing (RS256, ES256, and variants)** uses a key pair: a private key to sign and a corresponding public key to verify. The signer holds the private key. Anyone can hold a public key copy, verify tokens with it, and confirm they came from the private-key holder — but they cannot forge new tokens because they do not have the private key.

- **RS256** (RSA + SHA-256) uses RSA key pairs. RSA keys tend to be larger and slower to operate on than elliptic-curve keys, but RSA is extremely widely supported across languages and runtimes.
- **ES256** (ECDSA + P-256 curve + SHA-256) uses elliptic-curve key pairs. Shorter keys, faster operations, smaller signatures. ES384 and ES512 use larger curves.

For anything involving an external identity provider (Google, Auth0, Okta, your own IdP) or cross-service token verification, asymmetric signing is the right default. The IdP publishes its public keys at a well-known JWKS endpoint; any service can fetch those keys, verify tokens with them, and be confident that only the IdP's private key could have produced them. The private key never leaves the IdP.

For a tightly controlled single-service setup where both the issuer and verifier are the same codebase, HS256 is simpler and not wrong, as long as the shared secret is strong and kept out of the codebase (environment variable, secrets manager).

### The registered claims, one by one

Every registered claim has a short three-letter name because JWTs were designed to be compact for network transmission.

**`sub` (subject):** Who the token is about. Usually a stable user ID — not an email address, because email addresses change. In a system with multiple entity types, you might see namespaced subjects like `user:abc123` or `machine:service-worker`.

**`iss` (issuer):** Who issued the token. Usually a URL identifying the authorization server: `https://auth.example.com`. The verifier should check that this value matches exactly what it expects. A token issued by a different issuer — even if it has a valid signature — should be rejected.

**`aud` (audience):** Who the token is intended for. Usually a URL or identifier for the service that should accept it: `https://api.example.com`. The verifier should check that its own identifier is listed in `aud`. A token issued for service A should not be accepted by service B, even if both services trust the same issuer and the signature is valid. Skipping this check is a real vulnerability class.

**`exp` (expiration time):** A Unix timestamp (seconds since epoch) after which the token must be rejected. The verifier must check that the current time is strictly before `exp`. Failing to check `exp` means tokens never expire from the verifier's perspective — a stolen token is valid forever.

**`nbf` (not before):** A Unix timestamp before which the token must also be rejected. Less commonly used, but useful for tokens that should activate at a future time, or as a defense against clock-skew issues. The verifier checks that the current time is at or after `nbf`.

**`iat` (issued at):** The Unix timestamp when the token was created. This is informational — the spec does not require verifiers to act on it. But it is useful for logging, auditing, and implementing your own max-age policies independent of `exp`.

Custom claims like `role`, `email`, `permissions`, or `org_id` live alongside these in the same JSON object. There is no structural difference — they are just additional key-value pairs the issuer chose to include.

### Verification as a strict, ordered checklist

This is the most important subsection in this lesson. Verification is not a single operation — it is a sequence of checks, and the order matters.

**Step 1: Pin the expected algorithm.**
Before you examine the token at all, decide from your own configuration which algorithm(s) you will accept. This is not read from the token. It is written into your code or configuration. If your IdP signs with RS256, your verifier accepts only RS256 — period. Anything else is rejected immediately, no further processing.

Why first? Because the algorithm determines which key material you use for verification. If you let the token tell you the algorithm, an attacker can manipulate it.

**Step 2: Select the key.**
Using your pinned algorithm and, if present, the `kid` claim (which you may choose to trust for key lookup purposes — it is not a security boundary, just a hint), find the right key from your key store or from your pre-fetched JWKS. If no key matches, reject.

**Step 3: Verify the signature.**
Run the algorithm over `<header>.<payload>` using the selected key. If the signature does not match, the token has been tampered with or forged — reject immediately.

**Step 4: Check `exp` and `nbf`.**
Compare current time against `exp`. If now >= exp, the token is expired — reject. If `nbf` is present, check now >= nbf. Allow a small clock-skew tolerance (a minute or less) in your library configuration rather than implementing your own.

**Step 5: Check `iss`.**
Compare the `iss` claim against the exact issuer URL you expect. String comparison, no fuzzy matching. Reject if it does not match.

**Step 6: Check `aud`.**
Compare your service's identifier against the `aud` claim (which may be a string or a JSON array of strings). Reject if your identifier is not present.

Only after all six steps pass do you trust the claims in the token and act on them.

```mermaid
flowchart TD
    Start(["Token received"]) --> S1["Step 1: Pin expected algorithm from config"]
    S1 --> S2["Step 2: Select key (via kid)"]
    S2 --> S3["Step 3: Verify signature"]
    S3 -->|"fails"| R["Reject"]
    S3 -->|"passes"| S4["Step 4: Check exp and nbf"]
    S4 -->|"fails"| R
    S4 -->|"passes"| S5["Step 5: Check iss"]
    S5 -->|"fails"| R
    S5 -->|"passes"| S6["Step 6: Check aud"]
    S6 -->|"fails"| R
    S6 -->|"passes"| T["Trust claims, act on token"]
```
*Any failed step rejects immediately, no further processing continues.*

### The footguns: alg:none and algorithm confusion

These two vulnerabilities are famous enough to have been independently rediscovered in multiple production systems and CVEs. Both exist because naive implementations trust the token's header to determine verification behavior.

**`alg:none`**

The JWT spec, in an early and now-regretted decision, defined `"alg": "none"` as a valid value meaning "this token is unsecured — no signature." The intent was for situations where the channel itself provides integrity guarantees. The effect in practice is that any system that naively reads `alg` from the header and acts on it will, when handed a token with `"alg": "none"`, skip signature verification entirely.

An attacker who knows your system accepts `alg:none` tokens can take any token, decode the payload, change the `exp` to a date far in the future, change the `sub` to an admin user, re-encode everything, append an empty signature (or no third segment), and present the result. If your verifier reads `alg:none` from the header and says "no signature needed — trusted," you have just granted the attacker admin access.

Fix: maintain an explicit allowlist of algorithms in your configuration. If the token's `alg` is not in your allowlist, reject before doing anything else. `none` should never appear in a production allowlist.

**Algorithm confusion (RS256 verified as HS256)**

This one is subtler. Suppose a server uses RS256 with an RSA key pair. The public key is, as the name suggests, public — it is published at a JWKS endpoint for anyone to download. The server's verification logic, written naively, reads `alg` from the token header, sees `RS256`, and verifies using the public key asymmetrically.

Now an attacker downloads the public key. They craft a token with `"alg": "HS256"` in the header and the payload they want. They sign it using the RSA public key as if it were an HMAC secret (because HS256 is symmetric — it takes any byte string as the secret). They send this token to the server.

The server reads `alg: HS256` from the header. It knows its public key. It knows the public key is "the key for this token type." A naive implementation might then try to verify the token as HS256 using the public key bytes as the HMAC secret. The attacker computed the HMAC with the same bytes — so verification passes. Arbitrary token forgery.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant J as JWKS endpoint
    participant S as Server

    A->>J: GET public key
    J-->>A: RSA public key
    A->>A: Craft token, alg set to HS256, sign with public key bytes as HMAC secret
    A->>S: Send forged token
    S->>S: Read alg from header, sees HS256
    S->>S: Verify HMAC using public key bytes as secret
    S-->>A: Verification passes, forged access granted
```
*The server let the token's own header pick the verification method instead of pinning it from config.*

The fix is exactly the same as for `alg:none`: pin the algorithm in your configuration, not in the token. Never let the token choose its own verification algorithm. If you expect RS256, only ever run RS256 verification, regardless of what `alg` says.

**Skipping `aud`**

Less dramatic but just as real. If service A and service B both trust the same IdP, and tokens for service A do not have their audience checked by service A, then a token legitimately obtained for service B is also accepted by service A. This opens cross-service token replay: an attacker who compromises service B (or simply registers as a user of service B) can use their legitimate token to call service A's APIs.

**Not checking `exp`**

A stolen token is valid forever if `exp` is never checked. This is rare in mature libraries used correctly, but custom or minimal implementations sometimes skip it. Check it.

### Why this is library territory

The checks above are not complicated to describe, but they are easy to implement badly. The subtle bugs are in the details: handling of the base64url padding edge cases, constant-time comparison to prevent timing attacks during signature verification, correct handling of the `aud` claim when it is an array vs a string, correct Unix-timestamp arithmetic with clock-skew tolerance.

Every major language ecosystem has one or more mature, audited JWT libraries that handle these details correctly when configured properly. The key phrase is "configured properly" — even a good library will exhibit the `alg:none` and algorithm-confusion vulnerabilities if you call it in a mode that reads the algorithm from the token. You must pass your expected algorithm(s) as configuration, not let the token decide.

Use a library. Read its configuration docs. Specifically look for: how to pin algorithms, how to pass expected issuer and audience, whether clock-skew tolerance is configurable. If the library's quick-start example does not show you setting an expected algorithm, iss, and aud — it is incomplete documentation, not an invitation to skip those parameters.

---

## The Workflow (copy this)

This is the step-by-step you follow when adding JWT verification to a service. It is technology-agnostic — fill in your runtime's library names.

**Step 1 — Gather your configuration values before writing any code.**

You need:
- The expected algorithm (e.g., `RS256`). Get this from your identity provider's documentation or your own auth service's code. Write it down.
- The expected issuer URL. Usually the base URL of your auth server.
- The expected audience. Usually the identifier or URL of the service you are writing.
- The key or key source. For asymmetric: your IdP's JWKS endpoint URL (preferred) or the raw public key. For symmetric: the shared secret, pulled from an environment variable or secrets manager — never hardcoded.

**Step 2 — Choose a vetted library.**

Do not write your own verification logic. Find the recommended JWT library for your language/framework. Look at its GitHub stars and issue tracker. Confirm it is actively maintained. Read its README for whether it has had security audits or CVE fixes.

**Step 3 — Configure the library with your values from Step 1.**

This looks different in every library, but you are always looking to set:
- Allowed algorithms (an array/list, not a single string — some libraries allow multiple for key rotation transitions)
- Expected issuer
- Expected audience
- Key material (inline or via a JWKS fetcher)

If the library has a "verify" or "decode" function that takes only the token string with no other configuration, you are probably using it wrong.

**Step 4 — Call verify, not decode.**

Many libraries have both a `decode` function (which just base64-decodes with no verification) and a `verify` function (which does the full checklist). Always use `verify`. `decode` is for debugging and tooling, not for making authorization decisions.

**Step 5 — Handle the result, not the error.**

A successful verification returns the claims object. Use those claims for your authorization decisions. An unsuccessful verification throws an error or returns an error type. Catch it generically — do not distinguish between "expired," "bad signature," and "wrong audience" in responses to callers, because that information can help an attacker understand what part of the forgery attempt failed.

**Step 6 — Log the meaningful claims, never the raw token.**

When logging for audit or debugging, log `sub`, `iss`, `aud`, and `exp` from a successfully verified token. Never log the full token string — it is a credential, and logs are often less protected than your secrets store.

---

## Produce the Artifact

Below is the artifact for this rung: a decoded JWT annotated part by part, and a verification checklist annotated with the attack each step prevents. Copy this into your notes and fill it in for your own system.

```
=== DECODED JWT ANATOMY ===

RAW TOKEN (shortened for readability):
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS0yMDI0LTAxIn0
.eyJzdWIiOiJ1c2VyXzEyMyIsImlzcyI6Imh0dHBzOi8vYXV0aC5leGFtcGxlLmNvbSIsImF1ZCI6Imh0dHBzOi8vYXBpLmV4YW1wbGUuY29tIiwiZXhwIjoxNzE3MjgwMDAwLCJuYmYiOjE3MTcyNzY0MDAsImlhdCI6MTcxNzI3NjQwMCwicm9sZSI6ImVkaXRvciJ9
.<signature bytes, base64url-encoded>

--- PART 1: HEADER ---
{
  "alg": "RS256",   <-- signing algorithm: RSA + SHA-256, ASYMMETRIC
  "typ": "JWT",     <-- token type: always JWT for our purposes
  "kid": "key-2024-01"  <-- key ID: hint to find the right public key in JWKS
}
NOTE: "alg" here is informational only — your verifier must NOT read
      this field to decide how to verify. Pin the algorithm in config.

--- PART 2: PAYLOAD (base64url only — NOT encrypted, anyone can read this) ---
{
  "sub": "user_123",                     <-- subject: who the token is about (stable ID)
  "iss": "https://auth.example.com",     <-- issuer: who signed this token
  "aud": "https://api.example.com",      <-- audience: who should accept this token
  "exp": 1717280000,                     <-- expiration: Unix timestamp, reject if now >= exp
  "nbf": 1717276400,                     <-- not-before: reject if now < nbf
  "iat": 1717276400,                     <-- issued-at: informational, useful for auditing
  "role": "editor"                       <-- custom claim: app-specific, not JWT-standard
}
WARNING: This entire block is readable by anyone with the token string.
         Never put secrets, passwords, or PII you'd regret leaking here.

--- PART 3: SIGNATURE ---
<base64url(sign(RS256, private_key, "<header_bytes>.<payload_bytes>"))>
This proves:
  (a) the header and payload bytes have not changed since signing
  (b) the signer held the private key matching the known public key
This does NOT prove:
  (a) the payload contents are confidential
  (b) the token is valid right now (need to check exp)
  (c) this token was meant for this service (need to check aud)


=== VERIFICATION CHECKLIST ===

Library chosen: _____________________ (e.g., jose, python-jose, golang-jwt)
Config set in:  _____________________ (e.g., environment variable, config file)

[ ] STEP 1 — Pin algorithm in config
    Configured allowed algorithms: [ RS256 ] (fill in your value)
    Attack prevented: alg:none attack, algorithm-confusion attack
    Check: algorithm from token header must be in this list — never the other way around

[ ] STEP 2 — Select key
    Key source: [ JWKS endpoint: https://auth.example.com/.well-known/jwks.json ]
    If kid present in header: use it to look up the key — do not trust it blindly
    Attack prevented: using wrong key, key confusion across environments

[ ] STEP 3 — Verify signature
    Library call: verify(token, key, { algorithms: ["RS256"] })
    Attack prevented: payload tampering, token forgery
    Check: if this fails, reject immediately — no further processing

[ ] STEP 4 — Check exp and nbf
    exp check: current_time < exp (with ≤ 1 minute clock-skew tolerance)
    nbf check: current_time >= nbf (if present)
    Attack prevented: use of stolen/expired tokens, premature token activation
    Check: use library's built-in time checks, not your own arithmetic

[ ] STEP 5 — Check iss
    Expected issuer: https://auth.example.com  (fill in your value)
    Comparison: exact string match
    Attack prevented: accepting tokens from a different issuer (even with valid signature)

[ ] STEP 6 — Check aud
    This service's identifier: https://api.example.com  (fill in your value)
    Comparison: my identifier must appear in the aud claim (string or array)
    Attack prevented: cross-service token replay (token for service B used at service A)

[ ] RESULT: All six checks passed → trust the claims → make authorization decisions
    Log: sub, iss, aud, exp for audit trail
    Do NOT log: the raw token string
```

---

## Pitfalls

**Pitfall 1: Trusting the token's own `alg` header to choose the verification algorithm.**

The tell: your verification code reads `token.header.alg` and passes that value to the library's verify function, or the library is called with no algorithm parameter and defaults to "whatever the token says."

Fix: find where in your code or library configuration the algorithm is specified and confirm it is set from your own config, not from the token. In most libraries this is a required parameter to the verify call or a configuration option on the verifier instance. If you cannot find it, read the docs again — you are missing it.

**Pitfall 2: Storing sensitive data in the payload.**

The tell: the JWT payload contains fields like `password`, `ssn`, `credit_card`, `private_key`, or any user data that would cause harm if read by an unauthorized party. You can confirm this by base64-decoding the middle segment of any token your system issues.

Fix: audit what you put in tokens. The payload should contain only the claims needed for authorization decisions (`sub`, `role`, `scope`, etc.) and token metadata (`exp`, `iss`, `aud`). If you need to transmit confidential data, keep it out of tokens and fetch it server-side from a data store using the `sub` as a key.

**Pitfall 3: Skipping the `aud` check.**

The tell: your service verifies signatures and expiry but does not compare the `aud` claim against its own identifier. Often found in early-stage systems where there is only one service and the developer did not anticipate expansion.

Fix: always configure the expected audience in your verifier, even in single-service setups. It costs nothing and prevents a class of cross-service attacks you will want protection from as soon as you add a second service.

**Pitfall 4: Not checking `exp`.**

The tell: tokens issued years ago are still accepted. Or: the verification call uses a decode function rather than a verify function, because the developer wanted "just the claims."

Fix: use your library's verify function. If you are in a context where you deliberately want to read claims from an expired token (for logging or debugging purposes only — not for authorization decisions), be explicit about it and never use the result to make access-control decisions.

**Pitfall 5: Implementing JWT verification from scratch.**

The tell: your codebase contains custom base64url-decoding routines, HMAC or RSA operations, and hand-written claim comparisons for JWT verification.

Fix: delete it and use a maintained library. The risks of custom crypto code — timing attacks in signature comparison, off-by-one errors in base64 padding, subtle mistakes in the algorithm-pinning logic — are not worth the lines of code saved. This is not a performance-sensitive path; the correctness risk is the entire concern.

**Pitfall 6: Reflecting the full token in logs or error responses.**

The tell: server logs contain lines like `"Invalid token: eyJhbGci..."` or API error responses include the token the caller submitted.

Fix: log the outcome and the relevant claims (sub, iss, aud, exp) when a token is accepted. On rejection, log a reason code and timestamp. Never echo the token string anywhere outside a dedicated secrets or audit system, because logs are routinely accessible to more people and more systems than your secrets store.

---

## Terms Used

**JWT (JSON Web Token):** A compact, URL-safe token format defined in RFC 7519, consisting of three base64url-encoded parts (header, payload, signature) separated by dots.

**Header:** The first part of a JWT; a JSON object describing the token type and signing algorithm (`alg`, `typ`, optionally `kid`).

**Payload:** The second part of a JWT; a JSON object containing claims about the subject and token metadata. Encoded in base64url — readable by anyone, not encrypted.

**Claims:** Key-value pairs in the JWT payload. Some are registered and defined by the spec (`sub`, `iss`, `aud`, `exp`, `nbf`, `iat`); others are custom to the application.

**Signature:** The third part of a JWT; the output of signing `<header>.<payload>` with a key using the named algorithm, base64url-encoded. Proves authorship and integrity of the header and payload.

**Base64url:** A variant of base64 encoding that replaces `+` with `-` and `/` with `_`, and omits padding, making it safe for use in URLs and HTTP headers. It is an encoding, not encryption.

**Signed vs encrypted:** Signed means the contents are readable but tamper-evident — the signature proves who produced the data and that it has not changed. Encrypted means the contents are unreadable without the key. A standard JWT is signed only.

**HS256:** HMAC-SHA256. A symmetric signing algorithm — the same secret is used to both sign and verify. "Symmetric" means anyone who can verify can also forge.

**RS256:** RSA-SHA256. An asymmetric signing algorithm — a private key signs, a corresponding public key verifies. Anyone with the public key can verify but not forge.

**ES256:** ECDSA with the P-256 curve and SHA-256. An asymmetric signing algorithm using elliptic-curve cryptography; produces shorter signatures than RSA for equivalent security.

**Symmetric vs asymmetric signing:** Symmetric uses one shared key for both operations (HS256). Asymmetric uses a key pair: private to sign, public to verify (RS256, ES256). Asymmetric enables cross-service and IdP verification without sharing signing capability.

**exp (expiration time):** A registered claim containing a Unix timestamp. Tokens must be rejected at or after this time.

**nbf (not before):** A registered claim containing a Unix timestamp. Tokens must be rejected before this time.

**iat (issued at):** A registered claim recording when the token was created. Informational; not verified by default but useful for auditing and custom max-age policies.

**iss (issuer):** A registered claim identifying who issued the token. Verifiers must check this matches the expected issuer exactly.

**aud (audience):** A registered claim identifying who the token is intended for (string or array of strings). Verifiers must check that their own identifier is present.

**sub (subject):** A registered claim identifying who the token is about. Typically a stable, unique user or entity ID.

**kid (key ID):** An optional header parameter that hints which key from a key set was used to sign the token. Used to look up the right key from a JWKS endpoint.

**alg:none attack:** An attack where a token's `alg` header is set to `"none"`, causing naive verifiers to skip signature verification entirely, accepting any payload.

**Algorithm confusion:** An attack where an adversary changes a token's `alg` header from an asymmetric algorithm (e.g., RS256) to a symmetric one (e.g., HS256), causing a naive verifier to attempt HMAC verification using the public key as the secret — which the attacker can compute, enabling token forgery.

---

## Going Deeper

**Read:**
- RFC 7519 (the JWT spec) — read the introduction and the claims registry section. You do not need to implement it; you need to understand the contract.
- The security considerations appendix of RFC 7519 and the companion RFC 8725 ("JWT Best Current Practices") — RFC 8725 is short and is exactly the list of pitfalls in codified form.
- Your chosen JWT library's documentation — specifically its configuration options for algorithm pinning, issuer, and audience. Any parameter you do not set explicitly is a decision the library makes for you.

**Practice:**
- Take any JWT you have received (from an OAuth2 flow, a test login, or an online JWT generator) and manually decode the header and payload using base64url decoding in your terminal or browser console. Label every field.
- Write the verification checklist from the artifact section for that specific token: what are the real expected values for alg, iss, aud? Which attack does each step prevent?
- Find the JWT library for your primary language. Write a minimal verification snippet — not decode, verify — that pins the algorithm, sets iss and aud, and logs the sub of a valid token.

**Bridge to Rung 5:**

You now know how to decode and verify a JWT correctly. The next question is whether you should use JWTs at all — and if so, for what. Rung 5 is where the stateful/stateless debate lives. Server-side sessions and JWTs are not just two implementations of the same thing; they have genuinely different failure modes. A session can be revoked instantly; a JWT cannot (without adding infrastructure that partially re-introduces statefulness). Understanding JWT anatomy and verification as deeply as you now do is the prerequisite for that argument — because "just use short expiry" and "just add a denylist" are the two main responses to the revocation problem, and you cannot evaluate them without knowing what a JWT actually is and how it is verified.

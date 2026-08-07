# L06 — Secrets vs Keys — Two Objects, Two Lifecycles

## Intuition

Think about the difference between an ID card and a padlock.

An ID card *proves who you are*. A bouncer checks it against your face, waves you in, and hands it back. If you lose the card, the fix is simple and total: report it lost, the old card stops working the moment it's cancelled, and you get a new one. Nothing that happened *before* the loss is retroactively at risk — the bouncer already checked your face on the nights you got in. The only exposure window is between "card went missing" and "card got cancelled."

A padlock is different. It doesn't prove anything about *you* — it protects the *contents of a box* over time. If someone copies your padlock's key, the fix isn't "cancel the key." The box is still sitting there, still locked with the old mechanism, and everything ever put in that box — last week, last year — is readable by anyone holding the copied key, for as long as they have access to the box. You have to change the lock itself and, worse, you have to physically move everything already inside it into a box with the new lock, or accept that the old contents stay exposed.

That's the whole lesson: a **secret** is an ID card — it proves identity or authorizes an action at the moment it's checked, and compromise is fixed by **revocation** (kill it, issue a new one, done). A **cryptographic key** is a padlock — it protects a body of data continuously over its lifetime, and compromise is fixed by **rotation** (new key, and — the part everyone forgets — re-securing whatever the old key was protecting). Conflating the two means you either revoke something that needed re-encryption (and quietly leave historical data exposed), or you try to "rotate" something that just needed to be killed (and waste an afternoon re-encrypting nothing).

## What's actually happening

**A secret is a credential.** Its entire job is to be *compared* — against a stored hash, a lookup table, an expected signature — at a bounded, instantaneous moment: the login request, the API call, the SSH handshake. Once verification passes, the secret has done its work for that transaction. It doesn't keep "protecting" anything after the check; it just gates the next check. Examples: passwords, API keys, session tokens, database credentials, OAuth client secrets.

Because a secret only proves *access*, compromise has a clean boundary: an attacker can impersonate you *from the moment they get the secret until the moment it's revoked*. Nothing before that window is retroactively exposed (past authenticated actions already happened and are logged, not "leaked"), and nothing after revocation is exposed either, because the check simply starts failing. This is why the correct response to a compromised secret is **revocation** — delete or invalidate the credential record so the next verification attempt fails, issue a replacement, and audit what happened during the exposure window. Revocation is cheap and (mostly) instantaneous because it doesn't require touching any data — it just requires changing what the verifier accepts.

**A cryptographic key is a transformation function's input.** It doesn't get "checked" — it gets *fed into an algorithm* (AES-GCM, RSA, ECDSA, HMAC-SHA256) that mathematically operates on a body of data, often for years, across potentially millions of records. Examples: a data-encryption key (DEK) wrapping a tenant's rows, a key-encryption key (KEK) in a KMS, a TLS certificate's private key, an HMAC signing key.

Because a key protects *data*, not a single access event, compromise is retroactive and unbounded: anyone who captured the key can decrypt every piece of ciphertext that key ever touched — last year's backups, last month's exports, today's writes — for as long as they can get their hands on that ciphertext (a DB snapshot, an S3 bucket, a leaked backup tape). Deleting or "revoking" the key doesn't undo that; the ciphertext is already sitting wherever it's sitting, and it stays exposed until it's either re-encrypted under a new key or destroyed. This is why the correct response to a compromised key is **rotation**: generate a new key, and — the step teams skip — re-encrypt (or plan the re-encryption of) everything the old key protected, because the old key's exposure is not undone just because it's no longer *used* for new writes.

Keys also rotate on a schedule *without* any compromise, purely because cryptographic material has a **crypto-period** — a bounded amount of time or ciphertext volume a given key should be trusted for, driven by algorithm aging, compliance mandates, and the statistical risk of reuse. That routine, non-incident rotation is called **deprecation**: the old key stops being used for new encryption but stays alive in a decrypt-only state until everything it wrote has aged out or been migrated. Secrets don't really have this concept in the same way — a password doesn't get less trustworthy the more times it's *checked*, only the longer it sits unchanged and unaudited.

**Lifecycle divergence, side by side:**

| | Secret | Key |
|---|---|---|
| Job | Prove identity / authorize an action | Transform (encrypt/decrypt/sign/verify) data |
| Used how | Compared once per transaction | Applied continuously across a data corpus |
| Normal end-of-life | Expires or is revoked | Deprecated (decrypt-only), then destroyed |
| Compromise response | **Revoke** — kill it, issue new, done | **Rotate** — new key, plus re-secure everything the old one protected |
| Compromise exposure window | Bounded: leak-time → revoke-time | Unbounded: leak-time → last-time-any-ciphertext-under-it-exists |
| Cost of response | Cheap, near-instant | Expensive, proportional to data volume |
| Governing standard | Auth/session policy | NIST SP 800-57 key-lifecycle states |

The practical consequence: revoking a secret is an API call. Rotating a key is a migration project. Designs "quietly break" when someone applies the cheap fix to the expensive problem — deleting a key like it's a password, or treating a key rotation like it's a five-minute credential swap.

## The workflow

Use this four-question procedure to classify any "protected value" in a system and derive the correct compromise response.

**1. What is this value used for — comparison, or transformation?**
Does the system *compare* it against an expected value to let something through (a secret), or does it *feed* it into a cryptographic algorithm to transform data (a key)? If you can point to the exact line of code where it's `algorithm.encrypt(key, data)` or `hmac.sign(key, payload)`, it's a key. If it's `if (submitted == stored)` or a token lookup, it's a secret.

**2. What does compromise actually expose?**
For a secret: everything an attacker can *do* as you, from now until you revoke it. Bounded, forward-looking.
For a key: everything an attacker can *read or forge* that was ever protected by it — including data written before the compromise was even discovered. Unbounded, retroactive.

**3. What's the correct action?**

- **Secret compromised → Revoke.** Invalidate the credential immediately, issue a replacement, force re-authentication for anything relying on it, and audit access logs for the exposure window. No data touches this operation.
- **Key compromised → Rotate.** Generate a new key, stop using the old one for new writes, and — this is the step that's easy to skip — assess and re-encrypt whatever ciphertext the old key protected (eagerly, or lazily on next access — mechanics covered fully in L07). Treat it as a data-exposure incident, not a credential incident.

**4. Watch for hybrids — one value doing two jobs.**
Some values are named like secrets but behave like keys. A `JWT_SECRET` env var used to HMAC-sign session tokens is, technically, a cryptographic key: it's fed into an algorithm (HMAC) over a body of data (every token ever issued), not compared. Naming convention calls it a "secret," but its lifecycle needs key discipline — key versioning (a `kid` so old and new keys can both verify during a rollover window) rather than a hot in-place swap, which would instantly invalidate every outstanding token. The rule of thumb: **classify by what the value *does*, never by what it's *called*.**

## Produce the artifact

Inventory of "protected values" for a mid-size SaaS app, each classified and given a compromise-response action:

| Value | Where it lives | Secret or Key? | Why | Compromise response |
|---|---|---|---|---|
| Stripe server-side API key | Secret manager env var | **Secret** | Compared by Stripe against their account records to authorize API calls | Revoke: rotate key in Stripe dashboard, invalidate the old one, update the secret store, audit Stripe request logs for the exposure window |
| Per-tenant data-encryption key (DEK) | Encrypted column, wrapped, stored alongside tenant metadata | **Key** | AES-256-GCM operation over that tenant's row data | Rotate: generate a new DEK, re-wrap it under the current KEK, re-encrypt the tenant's records (eager) or flip old DEK to decrypt-only and re-encrypt lazily on next write, retire old DEK only once fully migrated |
| KMS customer-managed master key (KEK) | AWS KMS / cloud HSM | **Key** | Wraps and unwraps every DEK in the system | Rotate: normal case is scheduled auto-rotation (KMS re-wraps DEKs transparently); on suspected compromise, treat as a full incident — assume every DEK it ever wrapped is exposed and emergency re-wrap all of them |
| User session token | Redis / signed cookie | **Secret** | Looked up or compared to authenticate the current session | Revoke: delete the session record or add the token to a denylist, force logout, require re-login |
| JWT signing key (HS256) used to sign session tokens | Secret manager, named `JWT_SECRET` | **Key (hybrid — treat as key)** | HMAC operation over token payloads, not a comparison | Rotate with versioning: add a `kid`, publish the new key, accept signatures from both old and new during the rollover window, then retire the old one; if compromise is suspected, also mass-invalidate outstanding tokens (a secret-style emergency layered on top) |
| TLS private key for the public load balancer | Cert manager / HSM | **Key** | Used in the TLS handshake to encrypt the session and prove server identity | Rotate immediately: reissue the certificate with a fresh keypair, revoke the old cert (CRL/OCSP), deploy the new one — treat as urgent since an attacker can MITM traffic until the old cert is revoked |
| Application DB user password | Secret manager | **Secret** | Compared by the database to authenticate the connection | Revoke: rotate the DB password immediately, update the secret store, kill existing connections/sessions authenticated under the old password |
| OAuth client secret (third-party integration) | Secret manager | **Secret** | Compared by the OAuth provider to authenticate this app as a registered client | Revoke: regenerate the client secret in the provider console, update the stored value, invalidate outstanding tokens issued under the suspect window if the provider supports it |
| Webhook signing secret (e.g., inbound Stripe webhooks) | Secret manager | **Key (hybrid — treat as key)** | HMAC operation used to verify the payload wasn't tampered with, not a lookup | Rotate: generate a new signing secret in the provider dashboard, support verification against both old and new during cutover, retire the old one |
| Nightly backup encryption key | KMS, long retention | **Key** | Encrypts backup archives at rest for months/years of retention | Rotate for future backups; if compromised, re-encrypt existing backups where feasible, or — if re-encrypting the full backup volume is impractical — accept the exposure on that data and accelerate its scheduled destruction by destroying the key itself (crypto-shredding), rather than trying to touch every archive file |

Notice the pattern in the "why" column: every row classified **Secret** has a verb like *compared* or *looked up*; every row classified **Key** has a verb like *encrypts*, *wraps*, or *HMAC operation over*. That verb test is the fastest way to sort a real inventory without getting tangled in what each value happens to be named in an env file.

## Pitfalls

- **Deleting a key like it's a password.** A team suspects a DEK is compromised and immediately deletes/disables it the way they would a leaked API key. Result: every row encrypted under that DEK that hasn't yet been migrated becomes permanently undecryptable — an accidental, premature crypto-shred of live data, self-inflicted by applying "revoke and forget" to something that needed "rotate and re-encrypt."

- **No key versioning on rotation.** A signing key (HMAC or JWT) gets hot-swapped in place with no `kid` and no dual-verification window. Every outstanding token fails validation the instant the swap happens — a mass logout that looks like an outage, caused by treating a key rotation like a one-line secret update.

- **Declaring the incident closed after changing the key value.** A leaked encryption key gets replaced going forward, and the team closes the ticket. But the attacker who captured the old key can still decrypt every piece of ciphertext they've already captured or can still reach — DB snapshots, S3 objects, backup tapes — because the exposure was retroactive and the old ciphertext was never re-encrypted or destroyed. Rotating stops *future* exposure; it does nothing about the past unless someone explicitly re-encrypts or destroys what's already out there.

- **No inventory of what encrypts what.** Nobody has written down which KEK wraps which DEKs, or which service owns which signing key. When a KEK rotation event happens (scheduled or emergency), it turns into an unplanned discovery-and-scramble exercise instead of a runbook execution. The artifact produced above — a classified inventory with a named compromise response per row — is exactly the missing piece; without it, incident response starts with "wait, what does this key even protect?" (see L10 for the org-wide version of this inventory).

- **One value doing two jobs.** A static API key is also reused as an HMAC secret to sign outbound request payloads for audit purposes. Revoking it (correct for the authentication job) is fine going forward, but it also silently invalidates the verifiability of every previously-signed audit log entry — and rotating it (correct for the signing job) requires every downstream consumer to update in lockstep, exactly like a shared key. The fix is to split the value into two independent secrets/keys, each with its own lifecycle, rather than letting one credential carry two unrelated responsibilities.

- **Satisfying compliance rotation mandates on the wrong object.** PCI-DSS and similar frameworks require periodic "key rotation" for anything protecting cardholder data. Teams that never separated their inventory into secrets vs. keys sometimes satisfy the audit by rotating an unrelated API key or password on the mandated cadence, while the actual cryptographic key protecting the cardholder data field has never been rotated at all.

## Terms used

- **Secret** — a credential that proves identity or authorizes an action; verified by comparison at a bounded moment; compromise is fixed by revocation.
- **Cryptographic key** — a value fed into an algorithm to transform data (encrypt/decrypt/sign/verify) over an extended, often data-volume-bound lifetime; compromise is fixed by rotation.
- **Revocation** — invalidating a secret so future verification attempts fail; requires no data migration, only a change to what the verifier accepts.
- **Rotation** — replacing a key with a new one and transitioning the data/messages it protected to the new key, either immediately (eager) or over time (lazy).
- **Deprecation** — a key's non-emergency retirement stage: no longer used for new encryption, kept alive in decrypt-only mode until everything it wrote ages out.
- **Crypto-period** — the bounded time or ciphertext volume a given key is trusted to protect before scheduled rotation, independent of any compromise.
- **DEK (data-encryption key)** — the key that directly encrypts application data (a record, a file, a tenant's rows); usually short-lived and itself encrypted by a KEK.
- **KEK (key-encryption key)** — the key that wraps/unwraps DEKs, typically held in a KMS or HSM; compromising a KEK exposes every DEK it has ever wrapped.
- **Key versioning / `kid`** — tagging signed or wrapped material with which key version produced it, so old and new keys can both verify/decrypt during a rotation window.
- **HMAC** — a keyed hash used to sign/verify data integrity; the "key" input makes it a cryptographic key even when the codebase names the variable `*_SECRET`.
- **Crypto-shredding** — destroying a key to render everything it protected permanently unreadable, used deliberately as a deletion mechanism (and, accidentally, as a pitfall when done prematurely).

## Going deeper

- **[[../data-protection/L04-envelope-encryption-and-kms.md|L04 — Envelope Encryption and KMS for Application Data]]** — the DEK/KEK vocabulary this lesson assumes; read it first if "wraps/unwraps" is unfamiliar.
- **[[../data-protection/L07-key-rotation-and-lifecycle.md|L07 — Key Rotation and Lifecycle Management]]** — the full mechanics of rotation this lesson only names: lazy vs. eager re-encryption, crypto-period math, crypto-agility.
- **[[../data-protection/L08-tokenization-and-minimization.md|L08 — Tokenization and Data Minimization]]** — an alternative strategy that removes a sensitive value from the system entirely, sidestepping both revocation and rotation for that value.
- **[[../data-protection/L10-org-wide-data-protection-program.md|L10 — The Architect: An Org-Wide Data Protection Program]]** — turning the single-system inventory from this lesson into org-wide key governance and incident response.
- **../secrets-management/_index.md** — the operational tooling (Vault, cloud secret managers) for storing, distributing, and revoking secrets day to day.
- **../web-auth/_index.md** — session tokens and JWTs as the secret side of this lesson's hybrid cases.
- **../threat-modeling/_index.md** — for systematically reasoning about "what does compromise expose" (Question 2 in this lesson's workflow) across a whole system, not just one value at a time.

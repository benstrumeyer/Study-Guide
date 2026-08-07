# API Keys
> The simplest credential a platform can issue — and the one most likely to end up in a public GitHub repo by accident.

**Tier:** 3/10 - API Keys | **Lesson handle:** `api-keys`

## Intuition

An API key is a password with no username attached to it, handed to a program instead of a person. That single sentence explains almost every design decision in this lesson.

Because there's no username, the key itself has to carry identity — which is why you prefix and structure it. Because it's handed to a program, it usually lives in a config file, an environment variable, or a CI secret store, all of which leak more often than a human's memory does — which is why you never store it in a form you could hand back to an attacker. Because programs run in different environments — a developer's laptop, a staging server, production — you need a way to say "this key is allowed to touch fake data" versus "this key can charge real cards," which is why live and test keys exist as a first-class distinction, not a naming convention someone made up.

Everything else — hashing, prefixing, revocation — is just the engineering consequence of taking those three facts seriously.

## What's actually happening

An API key is a bearer credential: whoever presents it gets whatever access it grants, no additional proof of identity required. That's the entire trust model, and it's worth sitting with how thin it is. A password usually rides alongside a username and often a second factor. An OAuth token rides inside a signed envelope with an expiry and a specific set of scopes negotiated through a flow. An API key, on the other hand, is typically just a long random string, sent in a header on every request, and if someone else has the string, they *are* your integrator as far as your server is concerned.

That thinness is a feature, not an oversight — it's what makes API keys so useful. There's no handshake, no redirect flow, no token refresh dance. A developer pastes a string into a config file and starts making requests. This lesson sits at tier 3 for a reason: it's the credential you reach for before you've built anything more sophisticated, and for machine-to-machine integrations where there's no "user" to authenticate on behalf of, it often remains the right choice permanently. (Lesson 5 covers what happens when a third-party app needs to act on behalf of *your users* — that's a different problem, solved with OAuth, not API keys.)

Given that thinness, three design moves absorb almost all of the risk: prefixing, hashing, and separating live from test.

### Prefixing: making keys self-identifying

A raw random string like `f3a9c1e8b2d74a6f91c0e5d8a7b3f210` tells you nothing by looking at it. Is it a test key or a live key? Which service issued it? Should a secret-scanning tool flag it if it shows up in a commit?

Compare that to `sk_live_f3a9c1e8b2d7…` or `sk_test_51H8x...`. Now the string is self-describing:

- `sk_` (or whatever prefix you pick) identifies which product or key-type issued it, so a security tool scanning a giant monorepo full of different vendors' secrets can tell at a glance what it found.
- `live` vs `test` tells a human — and more importantly, an automated scanner — the blast radius of exposure. A test key leaking is an annoyance. A live key leaking is an incident.
- The prefix is a fixed, non-secret string. Everything after it is the actual entropy. This means you can publish your prefix scheme in your docs (you should) without weakening the key at all — the prefix costs an attacker nothing to guess, but it costs your incident responders nothing to search for either.

This is also why prefixes matter for your own tooling. GitHub's secret scanning, GitGuardian, and similar services partner with API providers specifically because a distinctive, documented prefix lets them detect a leaked key in a public repo within minutes and notify you automatically. An unprefixed random string is indistinguishable from a UUID or a session token, so nobody can build that detection.

### Hashing: storing what you can verify, not what you can use

Here is the mistake that matters most in this whole lesson: **storing the key itself in your database.**

If your `api_keys` table has a column that contains the actual usable key string, then anyone with read access to that table — a compromised database credential, a leaked backup, a curious contractor, an injection bug — can use every key in it immediately. You've built a single point of failure that turns "read access to one table" into "full API access to every customer."

The fix is the same one you'd apply to passwords: store a one-way hash of the key, not the key. When a request comes in with `sk_live_abc123...`, you hash the presented value and compare it to the stored hash. If they match, the request is authenticated. Nobody — not you, not an attacker who steals your database — can reconstruct the original key from the hash.

This has a real, sometimes-annoying consequence: **you can only show the full key to the customer once, at creation time.** After that, your own dashboard cannot display it back, because you never stored it. This is why every API key dashboard you've ever used shows something like `sk_live_••••••••••••wXyz` for existing keys — a stored last-4-or-so plaintext fragment (kept separately, purely for human recognition) alongside the hash used for actual verification. The full value existed for one moment, in one API response, and the customer was told — usually in bold red text — to copy it now because it won't be shown again.

A secondary consequence: password hashing algorithms like bcrypt or argon2 are deliberately *slow*, because passwords are low-entropy and need protection against brute-forcing. API keys are typically 128+ bits of real randomness — brute-forcing the hash is infeasible regardless of speed — so a fast cryptographic hash (SHA-256) is the normal choice for API keys, not a slow password hash. Using a slow hash here just adds needless latency to every single API request, since you're hashing the presented key on every call to compare it. This is a detail worth getting right early, because retrofitting a hashing scheme onto live traffic later is painful.

### Live vs test: separating consequence from experimentation

A developer integrating with your API needs to write code, run it, watch it fail, fix it, and run it again — often dozens of times — before they trust it near real data. If the only key available touches production, every one of those iterations risks sending a real email, charging a real card, or creating a real record that a human downstream has to notice and clean up.

Live/test key pairs solve this by giving every account two parallel universes: a test key that talks to a sandboxed version of your API (see lesson 9 for what a good sandbox environment looks like) and a live key that talks to the real one. Same endpoints, same request/response shapes, same error codes — the code the developer writes against test keys is the same code that runs against live keys, so there's no separate "test SDK" to learn. The only difference is which side of the wall the requests land on.

This separation is also a safety valve for you as the platform. If a key ever gets logged accidentally, printed in an error message, or pasted into a support ticket, the blast radius depends entirely on whether it's a live or test key — which is exactly why the prefix has to make that distinction unmissable at a glance, not just in your internal database schema.

### Giving programs revocable access

The last piece: a key isn't a one-time password, it's a standing grant. That means you need a lifecycle around it — the ability to see what a key has been doing, and the ability to kill it instantly without touching anything else.

Concretely, this means every key needs, at minimum: a name or label the customer chose (so "the key our billing script uses" isn't a mystery six months later), a creation date, a last-used timestamp, and a revoke action that takes effect immediately — not on the next deploy, not after a cache expires. A customer who suspects a key leaked needs to be able to kill it in the time it takes to click a button, not file a support ticket and wait.

That immediacy is a real engineering commitment. If your API servers check keys against a cache that refreshes every ten minutes, "immediately" actually means "within ten minutes," and that gap is exactly the window an attacker needs. This is a good moment to decide, deliberately, what your revocation latency actually is — and to tell customers that number rather than let them assume "immediately" means zero seconds.

## The workflow (copy this)

The concrete sequence for issuing and verifying a key, and the decisions embedded in each step:

```mermaid
flowchart TD
    A[Customer requests a new key] --> B["Generate high-entropy random value\n(256 bits from a CSPRNG)"]
    B --> C["Prepend prefix: sk_live_ or sk_test_\nbased on which environment"]
    C --> D["Hash the full key\n(SHA-256, not bcrypt)"]
    D --> E["Store: hash + last-4 chars + label\n+ created_at in DB"]
    E --> F["Return full key to customer ONCE\nin the API response"]
    F --> G["Customer stores key in their\nsecret manager / env vars"]
    G --> H[Request arrives with key in header]
    H --> I["Hash the presented key"]
    I --> J{Hash matches\na stored, non-revoked row?}
    J -->|Yes| K["Authenticate as that account\nUpdate last_used_at"]
    J -->|No| L["401 Unauthorized"]
    K --> M{Customer clicks Revoke?}
    M -->|Yes| N["Mark row revoked immediately\nAll future lookups fail"]
```

**The full key exists in plaintext for exactly one response — after that, your system only ever sees hashes, and revocation is a single row update that takes effect on the very next request.**

Step-by-step, in prose:

1. **Generate.** Use your language's cryptographically secure random number generator (never `Math.random()` or anything seeded predictably) to produce at least 256 bits of entropy.
2. **Prefix.** Prepend a fixed, documented string that encodes product and environment — `sk_live_`, `sk_test_`, or similar. Decide this scheme once, early, because changing it later means old keys and new keys look inconsistent forever.
3. **Hash.** Run the *entire* key (prefix included, or not — pick one and be consistent) through SHA-256 before it ever touches disk.
4. **Store metadata, not the key.** The database row holds the hash, a truncated display fragment (last 4 characters, stored in plaintext purely for the customer to recognize which key is which), a customer-assigned label, timestamps, and a revoked flag.
5. **Show once.** The creation API response includes the full key. No subsequent read of that resource — dashboard, API, support tooling — should ever be able to produce it again.
6. **Verify on every request.** Hash the incoming key and look up the hash. This must be fast (SHA-256 is fast) and must check the revoked flag, not just existence.
7. **Revoke on demand.** Flipping the revoked flag (or deleting the row) must be picked up by the very next request, not eventually.

## Produce the artifact

Design the `api_keys` table and the issuance/verification logic for a small platform. You don't need to write full production code — a schema plus pseudocode for the two hot paths (issue, verify) is the artifact.

Required fields to include and justify in one line each:
- `id`
- `account_id` (whose key is this)
- `key_hash`
- `key_last4` (or however much of a fragment you choose to keep, and why)
- `prefix` or `environment` (live/test)
- `label`
- `created_at`
- `last_used_at`
- `revoked_at` (nullable — null means active)

Then write the two functions in pseudocode:
- `issue_key(account_id, environment, label) -> full_key_string` — generate, prefix, hash, store, return the full string once.
- `verify_key(presented_key) -> account_id | None` — hash the input, look up, check `revoked_at IS NULL`, update `last_used_at`, return the account or reject.

Check your own work against the pitfalls below before considering the artifact done.

## Pitfalls

- **Storing the raw key "just for support purposes."** The moment there's a plaintext or reversibly-encrypted key in your database, that table is as sensitive as your customers' actual credentials, and every person with database access can impersonate every customer. There is no support workflow that justifies this — issue a new key instead.
- **Using a slow password hash (bcrypt/argon2) for high-entropy keys.** These algorithms are designed to slow down brute-forcing of low-entropy human passwords. A 256-bit random key doesn't need that protection, and adding artificial latency to every API call for no security benefit is a real cost at scale. Use a fast hash like SHA-256.
- **No prefix, or an undocumented one.** Without a distinctive, published prefix, secret-scanning tools (GitHub's, GitGuardian's, your own) cannot reliably detect your keys when they leak into a public repo. This turns an automatic, fast incident response into a manual, slow one — if it happens at all.
- **Treating "test mode" as a boolean flag on a live key instead of a separate key.** If the same key string can be toggled between live and test behavior by an account-level setting, then a key that leaks is only as safe as that setting, and a bug that flips the setting silently sends test traffic into production or vice versa. The environment should be baked into the key itself.
- **Revocation that isn't actually immediate.** If verification reads from a cache, replica, or CDN edge that lags the write, "revoked" can mean "revoked in 30 seconds" or "revoked in 10 minutes." That gap is a real security property you're implicitly promising, so measure it and be honest about it.
- **No `last_used_at`.** Without it, a customer (or you) cannot tell which of their 40 keys are actually load-bearing versus abandoned, which makes cleanup and incident response both harder — you can't safely revoke what you can't identify as inactive.
- **One key per account instead of many labeled keys.** A single shared key means every integration point — the billing cron job, the mobile app, the internal dashboard — dies together when it's rotated, and a leak from any one of them means revoking all of them. Support multiple named keys per account from day one; retrofitting this is a breaking change for every existing customer.

> **Common misconception:** "Hashing the key means we can't tell customers what their key is if they lose it." That's correct — and it's the *point*, not a bug to work around. The right response to a lost key is issuing a new one and revoking the old, exactly like a lost password. If you find yourself designing a way to recover the original key value, you've accidentally reintroduced plaintext storage through the back door.

## Terms used

- **Bearer credential** — any credential that grants access to whoever presents it, with no additional proof of identity. API keys, and most access tokens, work this way.
- **Prefix** — a fixed, non-secret string prepended to a key that encodes metadata (product, environment) so the key is self-describing at a glance, both to humans and to automated scanners.
- **Hash (one-way)** — a deterministic function that turns input into a fixed-size output from which the original input cannot be recovered. Used to verify a presented key without ever storing the usable value.
- **CSPRNG** — cryptographically secure pseudo-random number generator; the only acceptable source of entropy for generating secrets. Standard library "random" functions are usually not this by default.
- **Live key / test key** — a pair of credentials scoped to production data and a sandboxed environment respectively, letting integrators develop and test without risk to real data.
- **Revocation** — invalidating a specific credential going forward, without affecting any other credential issued to the same account.
- **Last-4 display fragment** — a small, non-sensitive slice of the original key stored in plaintext purely so a human can visually distinguish one key from another in a list, never used for authentication.

## Going deeper

- Read how a platform you already use documents its key format and rotation guidance — most public API docs have a "Keys" or "Authentication" page that states their prefix scheme and revocation semantics explicitly. Comparing two or three is more useful than reading any one in isolation.
- Lesson 4, Secret Rotation, builds directly on this lesson: it assumes keys can be issued and revoked individually (which is why multiple labeled keys per account matters) and adds the harder problem of rotating a key with zero downtime, expiry policies, and leaked-credential scanning as an ongoing process rather than a one-time incident response.
- Lesson 5, The OAuth App Model, is the credential you reach for once "a program acts as itself" (API keys) isn't enough and you need "a third-party app acts on behalf of one of your users" instead — a genuinely different trust model, not just a fancier key.

## Check yourself

<details><summary>Questions</summary>

1. Why is a fast hash (like SHA-256) the right choice for API keys, when a slow hash (like bcrypt) is the right choice for passwords?
2. A customer emails support asking you to "just resend" their API key because they lost it. What should actually happen, and why can't you literally resend it?
3. What real security property does a key prefix like `sk_live_` provide, beyond being cosmetically nice?
4. Why does a platform need *multiple*, individually labeled and revocable keys per account instead of one key per account?
5. Your API checks key validity against a read replica that lags the primary database by up to 15 seconds. What does "revocation" actually mean in your system, and is that a problem?

</summary>

<details><summary>Answers</summary>

1. Passwords are low-entropy (humans pick memorable ones), so slow hashing defends against brute-force guessing. API keys are high-entropy random strings (128+ bits) generated by a CSPRNG — brute-forcing the hash is already infeasible, so a slow hash adds only latency with no meaningful security benefit, and keys are hashed on every single request so that latency compounds.
2. You issue a new key and revoke the old one — you cannot resend it because you only ever stored a one-way hash of it, never the original value. This is a deliberate consequence of correct storage, not a support-tooling gap.
3. It lets automated secret-scanning tools (GitHub's, GitGuardian's, etc.) reliably detect your specific key format when it leaks into a public repo or log, and notify you or the customer fast. It also lets a human glancing at a string immediately know whether it's a live key (high stakes) or test key (low stakes).
4. Because a single shared key ties every integration together: rotating or revoking it breaks everything at once, and a leak from any one integration point compromises all of them. Separate labeled keys let you revoke or rotate one integration without touching the others, and let you (or the customer) see which keys are actually in use via last-used timestamps.
5. It means revocation is not immediate — it takes effect within roughly 15 seconds, not instantly. Whether that's "a problem" depends on whether you've told customers that's the guarantee; the actual failure mode is promising instant revocation while the implementation delivers a 15-second window, since that gap is exactly what an attacker with a leaked key would exploit.

</details>
</details>

## TL;DR

- An API key is a bearer credential: whoever holds the string gets the access, with no separate identity check.
- **Prefix** every key (e.g. `sk_live_`, `sk_test_`) so it's self-describing to humans and detectable by automated secret scanners.
- **Never store the usable key.** Store a fast hash (SHA-256, not bcrypt/argon2 — keys are high-entropy, unlike passwords) plus a small plaintext display fragment for recognition.
- Show the full key exactly once, at creation. If your dashboard can display an existing key in full, something is architecturally wrong.
- Issue separate **live and test keys** so integrators can develop against real request/response shapes without touching real data.
- Support **multiple labeled keys per account**, each independently revocable, so one leaked or retired integration doesn't force rotating everything.
- Track `last_used_at` so customers (and you) can tell which keys are load-bearing versus abandoned.
- Revocation must be effectively immediate — measure your actual propagation latency and be honest about it rather than assuming "instant."
- This lesson is the floor: lesson 4 (Secret Rotation) makes leaks survivable, lesson 5 (OAuth) is what you need once a third party must act on behalf of a specific user rather than as itself.

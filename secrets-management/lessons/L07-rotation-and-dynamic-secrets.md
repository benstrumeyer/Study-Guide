# Rotation and Dynamic, Short-Lived Credentials

> **Credential lifetime is the enemy**: the longer a secret lives, the more damage it does when it leaks — shrink the window, shrink the blast radius.

**Tier:** Advanced  ·  **Lesson handle:** One credential made short-lived — either dynamic on-demand generation with a short lease, or a two-phase rotate-then-retire with an overlap window — demonstrated with a rotation or lease expiry that causes zero failed requests.

---

## Intuition

Think about house keys.

When you move into a new place, you get a key cut. You hand a copy to your partner, one to a trusted neighbor for emergencies, one to the dog walker, one to the contractor who is doing the kitchen remodel. Months pass. The contractor finishes. You never actually get that key back. You are not entirely sure the contractor did not have an extra cut made. The neighbor moved away and left the key in a junk drawer in her new apartment. You have no idea who has a copy anymore, and every one of those copies is valid indefinitely. If any one of them shows up at your door at 3 AM, the lock does not know whether it is you or someone who found a copy on the street.

That is a long-lived static credential. It is not that you did something obviously wrong — you did exactly what you were supposed to do. The problem is structural. Validity is permanent, so the compounding risk of distribution never stops growing.

Now think about a hotel. You check in, and the front desk programs a keycard for your room. It works for exactly the length of your stay. At checkout, it stops working — the hotel does not need to chase you down and physically retrieve the card. If you lose it in the elevator on day two, it still expires at noon on day four. If someone finds the card in the parking lot, they have a narrow window of utility and then nothing. The hotel can also revoke it immediately if you report it missing, without changing the lock for every other guest.

That is a dynamic, short-lived credential. The value is not that the card is harder to copy — it is that the window in which a copy is useful is deliberately tiny.

Rotation is the practice of replacing long-lived credentials before that window grows indefinitely. Dynamic secrets go one step further: they eliminate the "long-lived" concept entirely by generating a fresh credential on every request and setting it to expire on its own without anyone having to remember to rotate it.

But here is the trap people fall into: rotating a credential while something is actively using it is like changing the locks while the dog walker is mid-doorway. They are halfway through, key in the lock, and suddenly the lock does not recognize them. If you do not plan for the overlap — a window where both the old and new credentials are valid simultaneously — you get outages. Every service that fetched the old value and cached it will start failing the moment you retire that value. Rotation without an overlap window is not safer. It just trades the risk of a leaked credential for the certainty of an outage.

This lesson is about attacking credential lifetime systematically: understanding the spectrum from "never rotated" to "expires in five minutes," knowing which approach to apply to which credential type, and executing both rotated-static and dynamic patterns without downtime.

---

## What's actually happening

### Danger = Lifetime × Spread

Security people sometimes talk about blast radius — what is the worst-case damage if this secret leaks? The blast radius of a credential is roughly proportional to two factors: how long it stays valid, and how widely it has been distributed.

A credential that expires in five minutes, used by exactly one process, and never written to a log has an almost negligible blast radius. Even if an attacker captures it, they have a tiny window in which to act, and that window is closing while they are still figuring out what to do with it. A credential that is valid for three years and has been copied into a dozen CI configurations, a few developer laptops, a contractor's local environment, and possibly a Slack message from 2021 has an enormous blast radius. If it leaks, you do not know who has it, you cannot easily find all the places it needs to be replaced, and the attacker can sit on it quietly for a long time before you notice anything.

Rotation attacks the lifetime dimension directly. It does not reduce where the credential has spread (that is what access control and audit logs address) but it caps how long any individual copy stays useful.

Spread also matters. A credential fetched fresh at runtime from a secret manager by each service that needs it has limited spread — it is not sitting in environment files, not baked into images, not pasted in docs. A credential that was handed out manually and never tracked has invisible spread. Rotation of a widely-spread secret is only effective if all the copies get replaced, not just the one in the secret manager. This is why runtime fetching (introduced in Rung 4) is a prerequisite for rotation to actually work.

### Rotated-Static Secrets: Scheduled Value Replacement

A rotated-static secret is still a conventional username/password, API key, or connection string. What makes it rotated-static is that it is replaced on a schedule — say, every 30 days, or every 90 days, or in response to an offboarding event — and the old value is retired after the rotation.

The mechanics look like this. The secret manager holds version N of the credential. At rotation time (triggered by a timer, a policy, or a human), the manager creates version N+1. For a credential the secret manager controls end-to-end (like a database password it manages), it will update the actual backing service at the same time. For a third-party API key, a human or automation has to go generate a new key in the external provider's dashboard, then store it as version N+1.

Consumers that fetch the credential at startup or at request time will naturally get version N+1 the next time they fetch. Consumers that fetched version N at startup and cached it will continue using version N until they restart or re-fetch. This is where the overlap window comes in.

The overlap window is the period between "new credential is live and valid" and "old credential is revoked." During this window, both are valid. If you set the window to, say, 24 hours, any consumer that caches the old value has 24 hours to restart, re-fetch, or have its cache invalidated. After 24 hours, you retire the old value and anything still using it starts failing — which at that point is a signal that you have a consumer that is not behaving properly, not a normal operational outage.

The key insight is that consumers need to be written to re-fetch credentials, not to assume they are permanent. A consumer that reads the database password once at process startup and never checks again will break on rotation, regardless of overlap window length, as soon as it restarts after the old value is retired. A consumer that re-fetches from the secret manager on each connection attempt, or that handles an authentication error by re-fetching and retrying once, is rotation-safe.

### Downtime-Free Rotation: The Two-Phase Rotate-Then-Retire Pattern

The two-phase pattern makes explicit what should never be collapsed into a single step:

**Phase 1 — Create and switch.** Generate the new credential value. Write it to the secret manager. Update all consumers to start using it. Wait for the overlap window to elapse and confirm that no traffic is still using the old value (logs, metrics, and audit trails from the secret manager can show this). Do not revoke the old value yet.

**Phase 2 — Retire.** Once you have confirmed no legitimate consumer is using the old value, revoke or delete it. The old value ceases to function.

The reason these must be separate, time-separated steps is that Phase 1 without Phase 2 is incomplete (you still have a live old credential), but Phase 2 without adequate Phase 1 time causes an outage. The overlap window is the gap between them, and the right overlap window length depends on your consumers' cache lifetimes and restart cadences. A service that caches a database password for up to an hour needs an overlap window of at least one hour, preferably with margin.

```mermaid
sequenceDiagram
    participant SM as Secret Manager
    participant C1 as Consumer A, cached
    participant C2 as Consumer B, re-fetches

    SM->>SM: create version N+1
    Note over SM: Phase 1, create and switch
    C2->>SM: fetch latest, gets version N+1
    Note over C1: still holding version N
    Note over SM,C1: overlap window, both versions valid
    SM->>SM: confirm no traffic on version N
    SM->>SM: retire version N
    Note over SM: Phase 2, retire
    C1->>SM: next fetch fails, re-fetches version N+1
```

*The gap between "new value live" and "old value retired" is what lets a cached consumer catch up without an outage.*

There is a tempting shortcut that reliably causes incidents: changing the password on the backing service (database, LDAP, external API) at the same moment you update the secret manager, then immediately deleting the old version. Every cached consumer breaks at once. This feels like it should be fine because "I updated the secret manager, they just need to re-fetch." But re-fetching only helps consumers that re-fetch on failure. Consumers mid-connection, mid-transaction, or using connection pools with long idle timeouts do not re-fetch until something triggers it. The overlap window is what gives them that breathing room.

### Dynamic Secrets: Mint on Demand, Expire Automatically

Dynamic secrets are a qualitatively different approach. Instead of the secret manager storing a static value that it replaces on a schedule, the secret manager acts as a broker that can mint a brand-new credential on request and then revoke it when its lease expires.

The canonical example is database access. Rather than storing a single database username and password that all your app servers share, the secret manager can issue a call to the database on your behalf: "Create a new user with these permissions, valid for the next twenty minutes." It returns the fresh username and password to your application. Your application uses them for the duration of its work. Twenty minutes later (or whenever the lease expires), the secret manager sends another command to the database: "Drop that user." The credential is gone — not rotated, not retired. It never existed before this request and does not exist after the lease ends.

The blast radius implications are remarkable. If an attacker captures this credential from a memory dump or a network sniff, they have a username and password that works for perhaps fifteen minutes and then stops working permanently, on its own, with no human intervention required. By the time the attacker sets up their attack infrastructure, the credential may already be dead. And because each application instance, each request, or each job run gets its own unique credential, a leaked credential does not expose other instances. There is no shared static password for an attacker to reuse across systems.

The lease is the central concept. A lease is a bounded validity period associated with a credential, granted at issuance, after which the credential is automatically revoked. Leases can sometimes be renewed — the consumer can ask the secret manager to extend the lease if it still needs access — but this requires active participation and creates a deliberate checkpoint. If the consumer crashes, gets deleted, or goes silent, the lease expires and the credential disappears on its own. You do not need an out-of-band cleanup process.

```
$ vault read database/creds/app-readonly
Key                Value
---                -----
lease_id           database/creds/app-readonly/2f6a8b91-...
lease_duration     15m
lease_renewable    true
username           v-token-app-readonly-a1b2c3d4e5
password           A1a-XyZ9pQ2wLm7
```

Revocation is what makes dynamic secrets credible. The secret manager must be able to actually remove or disable the credential it created, not just mark it as expired in its own database. For database users this means having a privileged database account that can drop users. For cloud API tokens it means having the authority to call the provider's token revocation endpoint. The secret manager is only as powerful as the permissions it holds in the backing systems it brokers.

### Blast Radius Collapse

Put it in numbers to make the difference visceral.

A credential that is valid for two years, used by thirty services across four environments, and never audited has a blast radius that could reasonably compromise your entire infrastructure for the full two-year window. A credential that is valid for fifteen minutes, issued uniquely per application instance, and scoped to exactly the permissions needed for one task has a blast radius measured in megabytes of data accessible in a quarter-hour window by one compromised process. These are not the same problem.

Dynamic secrets with short leases do not eliminate the need for good access control, network segmentation, or anomaly detection. A fifteen-minute credential can still do real damage in fifteen minutes if it has write access to a production database with millions of records. But the combination of least-privilege scoping (Rung 6) with short-lived credentials (this rung) is where meaningful blast radius reduction lives. Neither one alone is sufficient.

### The Spectrum

It is useful to think of credential lifetime as a spectrum rather than a binary:

**Never-rotated static** — the credential was created once, possibly years ago, lives in a configuration file, and has never been replaced. This is the house key copied a hundred times. This is where most legacy systems live. The blast radius is unbounded in time.

**Infrequently rotated static** — rotated once a year, or when prompted by an audit. Better than never, but the overlap between rotation events is long enough that a leaked key has months of validity. Many organizations are here because they rotated once and called it done.

**Scheduled rotated-static** — rotated on a policy-enforced schedule (every 30, 60, or 90 days) with automation handling the rotation and an overlap window protecting consumers. The secret manager's built-in rotation features enable this. Meaningful improvement.

**Event-driven rotated-static** — rotated immediately on suspicious events (failed login spike, offboarding, a credential appearing in a scan), in addition to scheduled rotation. The schedule is a floor, not a ceiling.

**Dynamic, per-job short-lived** — a new credential for each CI job, each batch run, each deploy. Validity might be 30–60 minutes. Leases expire automatically. No rotation schedule needed because the credential never lives long enough to need one.

**Dynamic, per-request very-short-lived** — validity measured in minutes or even seconds. Each authenticated operation or short-lived process gets its own credential. This is the hotel keycard at its most extreme.

Most real systems operate at different points on this spectrum for different credential types — not because of inconsistency, but because the appropriate point depends on what the credential controls access to and what the backing service supports.

### Judgment: Which Credentials Can Be Dynamic?

Dynamic secrets require that the secret manager has the authority and the mechanism to mint and revoke credentials in the backing system. This is the limiting factor.

**Credentials that can often be dynamic:**

Relational databases (PostgreSQL, MySQL, and similar) can create and drop users programmatically. A secret manager with a privileged database account can issue fresh credentials per application instance. Many managed database offerings support this model.

Cloud provider temporary credentials work on a similar principle — the cloud IAM system can issue short-lived tokens (think temporary security credentials from a cloud provider's STS-equivalent service) that expire on their own. The issuing mechanism is built into the cloud platform.

Message brokers and some internal services can create scoped users or tokens programmatically if they expose management APIs.

**Credentials that typically stay rotated-static:**

Third-party SaaS API keys are credentials you do not control at the issuance level. Stripe, Twilio, GitHub Apps, Datadog — these providers generate API keys through their own dashboards or APIs. You can store them in a secret manager and rotate them by generating a new key in the provider's UI and storing it as a new version, but the secret manager cannot mint an arbitrary new valid Stripe key on demand. These live in rotated-static territory. The right approach is to automate the rotation as much as possible (some providers have API endpoints for key generation and revocation) and keep the rotation interval short.

Signing keys and encryption keys are a special case. These are often long-lived by design because rotating them requires re-signing or re-encrypting existing data, which can be expensive. They live in a different lifecycle model — versioned keys with gradual migration — rather than fast rotation.

The practical judgment call: if the secret manager can call an API or run a command in the backing system that creates a new credential and removes the old one, dynamic secrets are viable. If the credential lives in a system where you have no programmatic control over issuance, you are in rotated-static land.

---

## The Workflow (copy this)

This workflow covers both paths: dynamic and rotated-static. Walk through the judgment step first, then follow the appropriate branch.

**Step 1 — Inventory the credential.**
Name the credential, what it grants access to, and where it is currently stored. Note whether it is currently rotated and if so, how often. Note every consumer — every service, script, or person that uses it.

**Step 2 — Assess blast radius at current state.**
Ask: if this credential leaked right now, what could an attacker access, for how long, and how would you know? If the answer is "a lot, indefinitely, and probably never," that is your baseline risk.

**Step 3 — Determine: dynamic or rotated-static?**
Can the secret manager mint and revoke this credential programmatically in the backing system? If yes, prefer dynamic. If no, use rotated-static.

**Step 4a — Dynamic path: configure the secret manager as a broker.**
In the secret manager, configure a secrets engine or plugin for the backing service (for example, a database secrets engine). Provide the manager with a privileged account that can create and drop users. Define the role: what permissions do minted credentials get, and what is the default lease duration? Start conservative — a short lease, narrow permissions.

**Step 4b — Rotated-static path: configure rotation policy.**
In the secret manager, configure automatic rotation for this secret. Set the rotation interval (err toward shorter — 30 days is a reasonable starting point for most API keys). Define the overlap window — the time after the new version is live before the old version is revoked. Make sure this is longer than the maximum cache lifetime of any consumer. Ensure consumers are written to re-fetch on authentication failure.

**Step 5 — Update consumers.**
For dynamic: consumers request a fresh credential from the secret manager at the start of each job, connection, or request. They do not cache the credential past its lease. If the backing system returns an authentication error, the consumer should re-request a fresh credential (which the secret manager will mint) rather than retrying with the same one.

For rotated-static: confirm consumers fetch from the secret manager at runtime, not from a baked-in environment variable or config file. If any consumer is reading a static copy, update it to fetch from the secret manager. Ensure the fetch code handles the case where the cached value fails authentication by re-fetching once.

**Step 6 — Test the expiry or rotation path explicitly.**
For dynamic: manually trigger a lease expiry (or set a very short lease in a staging environment) and confirm that the credential stops working after expiry and that the consumer handles this gracefully (re-requests, retries, or fails with a clear error rather than a mysterious timeout).

For rotated-static: in staging, trigger a manual rotation. Watch your metrics and logs. Confirm zero failed requests during the overlap window. Then retire the old version and confirm nothing breaks.

**Step 7 — Monitor and alert.**
Set up monitoring for authentication failures that could indicate a consumer using an expired credential. Alert on rotation failures (the rotation job ran but the backing service was not updated). For dynamic secrets, the secret manager should have a dashboard or API showing active leases — this is your audit trail.

**Step 8 — Document the overlap window and lease duration decisions.**
Capture why you chose these values. This becomes the artifact below.

---

## Produce the Artifact

Copy this template into your team's documentation or secret manager notes for each credential you put on a rotation or dynamic-secrets pattern.

```
# Credential Rotation / Lease Design Note
## Credential
- Name: <e.g., prod-postgres-app-user>
- Backing system: <e.g., PostgreSQL 15, prod cluster>
- Access granted: <e.g., SELECT/INSERT/UPDATE on orders schema>
- Current consumers: <list of services / jobs that use this credential>

## Pattern chosen
[ ] Dynamic (secret manager mints per-request)
[ ] Rotated-static (scheduled replacement with overlap window)

Reason for choice:
<e.g., "Dynamic: secret manager has a privileged DB account and can create/drop users.">
<e.g., "Rotated-static: third-party SaaS key, provider does not support programmatic issuance.">

## Dynamic settings (if applicable)
- Lease duration: <e.g., 15 minutes>
- Lease renewable: <yes / no>
- Max lease / TTL: <e.g., 1 hour>
- Permissions on minted credential: <list — keep to minimum required>
- Revocation mechanism: <e.g., secret manager drops the DB user on expiry>

## Rotated-static settings (if applicable)
- Rotation interval: <e.g., 30 days>
- Rotation trigger: <schedule / event-driven / manual>
- Overlap window (both old + new valid): <e.g., 48 hours>
- Old version retired after: <e.g., 48 hours post-rotation>
- Consumer re-fetch behavior: <e.g., re-fetches on auth failure with one retry>

## Expiry / rotation test
- Test environment: <staging / prod>
- Test performed: <e.g., "manually expired lease in staging, confirmed consumer
  re-requested and continued with zero errors">
- Date tested: <YYYY-MM-DD>
- Pass/fail: <pass>

## Blast radius before / after
- Before: <e.g., "valid 18 months, shared by 6 services, unknown spread">
- After: <e.g., "valid 15 minutes, unique per consumer, auto-revoked">

## Notes
<Anything unusual: migration steps, exceptions, future improvements.>
```

Fill this out once per credential class. If a dozen microservices all use the same dynamic database secrets engine role, one note for that role is sufficient.

---

## Pitfalls

**Pitfall 1: Caching a credential past its lifetime.**
The tell: the application fetches a dynamic credential once at startup and holds it in an in-memory variable or a module-level singleton for the life of the process. When the lease expires, the next operation fails. If the code does not handle that failure by re-requesting, the service is down until it restarts.
Fix: never treat a dynamic credential as permanent. Treat it like a session token — track its expiry time and proactively re-request before it expires, or handle authentication errors by re-requesting once. A helper library that wraps the secret manager fetch and transparently handles refresh is worth building.

**Pitfall 2: Rotating with no overlap window (the mid-doorway outage).**
The tell: you rotate a database password, immediately retire the old version, and within seconds your dashboards light up with connection failures. Services that had a cached connection pool or a cached password are now using a dead credential with no grace period.
Fix: always configure an overlap window that is longer than your worst-case consumer cache lifetime. For most systems, 24–48 hours is safe. For systems that restart frequently or always re-fetch at startup, a shorter window is fine — but measure before you shorten.

**Pitfall 3: Forgetting to revoke the old value after the overlap window.**
The tell: you created a new version of the secret, confirmed all consumers picked it up, but never went back to retire the old version. Both versions are valid indefinitely. You now have two live copies of a credential instead of one.
Fix: automate the retirement step. The secret manager's built-in rotation should handle this automatically when configured correctly. If you are doing manual rotation, use a reminder or a scheduled task to trigger Phase 2 after the overlap window. Treat "forgot to retire" as a rotation failure.

**Pitfall 4: Setting the lease so long it provides no real benefit.**
The tell: you configure a dynamic secrets lease of 30 days because that felt comfortable. You have technically adopted dynamic secrets, but a 30-day-valid credential stolen on day one gives an attacker almost the same window as a rotated-static credential. The hotel keycard now expires in a month instead of at checkout.
Fix: challenge yourself on lease length. What is the actual use case? A CI job that runs for ten minutes needs a lease of maybe twenty minutes, not a day. An application server that runs continuously is different — but even there, a lease of an hour with renewal means the worst case is one hour of exposure per compromised credential, not thirty days. Push leases shorter until you hit a real operational constraint.

**Pitfall 5: Never testing the expiry or rotation path.**
The tell: you set up dynamic secrets or rotation, everything looks fine on setup day, and you declare victory. Six months later, a credential expires under load and you discover that the consumer was silently swallowing auth errors and retrying with the cached dead credential in an infinite loop.
Fix: test the failure path explicitly, in staging, before you declare any credential rotation or dynamic secrets setup production-ready. Trigger an early expiry. Watch what happens. Fix the consumer code before it ever hits production. This is the most commonly skipped step, and it is the one that determines whether your rotation is real or theater.

**Pitfall 6: Assuming all credentials can be dynamic.**
The tell: you read about dynamic secrets, get excited, and try to apply the pattern to a third-party SaaS integration that does not support programmatic key issuance. You spend time building a fragile custom script that tries to call the provider's API to rotate keys but has no reliable revocation mechanism.
Fix: be honest about the judgment call from Step 3. If the backing system does not give the secret manager authoritative control over credential creation and revocation, dynamic secrets are not viable. Use rotated-static with automation as far as the API supports, and accept the limitations. Do not build a pseudo-dynamic system with fragile custom tooling if the backing system was not designed for it.

---

## Terms used

- **Rotation** — the practice of replacing a credential's value on a schedule or in response to an event, retiring the old value after a transition window. Rotation attacks the lifetime dimension of credential risk.

- **Rotated-static secret** — a secret that still takes the form of a conventional static credential (password, API key, token) but is replaced on a defined schedule or policy, with the old value retired after an overlap window. The value changes, but the type is static.

- **Dynamic secret** — a credential minted fresh by a secret manager on each request to a backing service, valid only for a bounded lease period, and automatically revoked at lease expiry. The credential never has a static long-lived form.

- **Lease** — the bounded validity period granted to a dynamic credential at issuance. A lease has a duration; at expiry the credential is automatically revoked. Some leases can be renewed by the consumer before they expire.

- **Lease expiry** — the moment at which a lease reaches the end of its validity period and the associated credential is automatically revoked by the secret manager.

- **Revocation** — the act of invalidating a credential before its natural expiry, or the automatic invalidation at lease end. Revocation requires the secret manager to have the authority to remove or disable the credential in the backing system.

- **Overlap window** — in rotated-static rotation, the period during which both the old and new credential values are simultaneously valid. Consumers that hold cached copies of the old value continue to work during this window and have time to re-fetch the new value before the old one is retired.

- **Two-phase rotation** — the pattern of separating credential rotation into two distinct, time-separated phases: Phase 1 creates the new credential and transitions consumers; Phase 2 retires the old credential after the overlap window has elapsed and all legitimate use of the old value has stopped.

- **Rotate-then-retire** — another name for the two-phase rotation pattern, emphasizing that retirement of the old credential is a deliberate separate action, not a simultaneous swap.

- **Blast radius** — the scope of damage if a credential leaks: what systems can the attacker access, for how long, and with what permissions. Short-lived, narrowly scoped credentials minimize blast radius.

- **Credential** — a piece of information that proves identity or grants access to a system: passwords, API keys, tokens, private keys, connection strings.

- **Secret manager** — a dedicated service that stores, versions, rotates, and controls access to secrets, with audit logging and access policy enforcement. For dynamic secrets, the secret manager also acts as a broker that mints and revokes credentials in backing systems.

- **Lease duration** — the length of time for which a newly minted dynamic credential is valid. Choosing the right duration requires balancing operational convenience (credentials that expire faster require more frequent re-fetching) against security (shorter duration means smaller blast radius on leak).

- **Blast radius** — the potential damage from a credential being compromised: what an attacker can access, for how long, and across how many systems. Rotation and short-lived credentials directly reduce the lifetime component of blast radius.

---

## Going deeper

**Read:**
If you want to understand how a production-grade secret manager implements dynamic database credentials, read the documentation for the database secrets engine in HashiCorp Vault. The mental model — a privileged account that creates scoped users on demand and drops them at lease end — generalizes to any dynamic secrets implementation. Focus on the concept of roles (defining what permissions a minted credential gets) and the lease renewal lifecycle.

For cloud-native temporary credentials, review how each major cloud provider's STS (Security Token Service) equivalent works: the pattern of assuming a role and receiving a short-lived access key, secret, and session token that expires at a defined time is the cloud provider's native implementation of dynamic secrets for its own APIs.

**Practice:**
Take one database credential in your staging environment and convert it from a static shared password to a dynamic-per-connection credential. Measure the lease expiry: write a test that fetches a credential, waits for the lease to expire, then attempts to use the expired credential and confirms it fails, then re-fetches and confirms it succeeds. This end-to-end test is the difference between a rotation setup you trust and one you hope works.

For a rotated-static credential, run a complete two-phase rotation in staging. Time the overlap window. Watch your service's metrics and logs throughout. If anything blips, investigate why before you run the same rotation in production.

**Bridge to Rung 8:**
You now know how to make credentials short-lived. The next problem is getting those credentials safely into the hands of the processes that need them — CI jobs, Docker containers, Kubernetes pods — without baking them into build artifacts, image layers, or environment variable lists that leak under `docker inspect`. Rung 8 is about secrets in the build and deploy pipeline: runtime injection, OIDC federation for CI systems, and the specific failure modes that happen when credentials travel through a build rather than arriving at runtime.

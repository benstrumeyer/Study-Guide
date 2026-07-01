# Configuration & Secrets Per Environment

> One build artifact. Four environments. Completely different behavior — no code changes required.

**Tier:** Core · **Lesson handle:** config-and-secrets

---

## Intuition

Imagine you compiled your app once, dropped the binary on a USB stick, and plugged it into four different machines — local laptop, dev server, staging, prod. Each machine behaves differently: different database, different log level, different payment endpoint. How? The machine tells the app what it needs to know. The app doesn't hard-code any of it.

That's the whole discipline in one sentence. The **12-factor App** calls this principle III: *"Store config in the environment."* The build is immutable. The environment is the variable.

The failure mode is the opposite: config baked into code. `if (process.env.NODE_ENV === 'production')` scattered everywhere. A `config/staging.json` committed to git. A prod API key living in `.env.local`. These patterns couple your code to your infrastructure, make promotion unreliable, and leak secrets.

---

## What's actually happening

### Config vs Secrets vs Feature Flags

These three things look similar (all "change per env") but have different owners, lifecycles, and risk profiles:

| Thing | Examples | Changes how often | Who owns it | Can it leak? |
|---|---|---|---|---|
| **Config** | `LOG_LEVEL`, `DB_POOL_SIZE`, `API_BASE_URL` | With deployments | Engineering | Low risk |
| **Secret** | DB password, API key, signing key | Rotation schedule | SecOps / vault | High risk — treat as toxic |
| **Feature flag** | `ENABLE_NEW_CHECKOUT=true` | Runtime, any time | Product / eng | Low risk |

Secrets are config, but not all config is a secret. Mixing them in the same place is fine mechanically, but secrets need stronger access controls and rotation. See the **secrets-management** guide for the full treatment — this lesson covers the boundary.

Feature flags change behavior at runtime without a deploy. They live in a flag service (LaunchDarkly, Unleash, Flipt), not in env vars. Cross-reference: **release-management** guide.

---

### The same build, different behavior

```
                    ┌─────────────────────────────────────────┐
                    │           One immutable artifact         │
                    │         (Docker image sha256:abc)        │
                    └──────────────┬──────────────────────────┘
                                   │ promoted up the ladder
              ┌────────────────────┼──────────────────┬──────────────────┐
              ▼                    ▼                  ▼                  ▼
        ┌──────────┐        ┌──────────┐       ┌──────────┐      ┌──────────┐
        │  Local   │        │   Dev    │       │ Staging  │      │   Prod   │
        │          │        │          │       │          │      │          │
        │ .env.local│        │ K8s CM + │       │ K8s CM + │      │ K8s CM + │
        │  file    │        │  Secret  │       │  Secret  │      │  Secret  │
        └──────────┘        └──────────┘       └──────────┘      └──────────┘
              │                    │                  │                  │
              └────────────────────┴──────────────────┴──────────────────┘
                   Each environment INJECTS its own config at runtime.
                   The binary never changes.
```

This is what makes promotion safe. You promote the artifact, not the config. Cross-reference lesson **L07 — promotion** for the gate mechanics.

---

### Where config actually lives

Three patterns, roughly in order of maturity:

| Pattern | Mechanism | Good for | Watch out for |
|---|---|---|---|
| **Environment variables** | OS env, `.env` files, CI secrets | Simple apps, 12-factor native | Leaks in process listings; no audit trail |
| **Config service** | AWS SSM Parameter Store, GCP Secret Manager, HashiCorp Vault, Doppler | Teams, rotation, audit logs | App must call an API at startup; adds latency |
| **Mounted files** | Kubernetes ConfigMap + Secret, Docker secrets | Container-native workloads | Sync lag on updates |

Most mature teams combine them: **env vars for non-sensitive config, a secrets manager for secrets**. The app reads `DB_HOST` from an env var and `DB_PASSWORD` from Vault (or from a mounted file that Vault Agent wrote).

---

### The precedence / override model

Apps should follow a layered defaults pattern. Later layers win:

```
1. Hardcoded defaults (in code)       ← safest fallback, never prod values
      ↓ overridden by
2. Config file (config/base.yaml)     ← committed defaults
      ↓ overridden by
3. Per-env config (config/staging.yaml) ← committed, non-sensitive only
      ↓ overridden by
4. Environment variables              ← injected at deploy time
      ↓ overridden by
5. Per-instance / runtime overrides   ← emergency knobs, use sparingly
```

The rule: **never put a secret in layers 1–3**. Those layers are in your repo. Secrets live in layers 4–5 only, injected by your deploy platform.

---

### Secrets across the ladder — the contamination rule

**Never share a production secret down the ladder.** This is the single most violated rule in this space.

```
  Prod DB password ──► NEVER flows to ──► Staging / Dev / Local
  Prod Stripe key  ──► NEVER flows to ──► Staging / Dev / Local
  Prod signing key ──► NEVER flows to ──► Staging / Dev / Local
```

Each environment gets **its own credentials**, scoped to that environment's infrastructure. If staging uses the prod database password, a bug in staging can corrupt prod data. If a developer's laptop has the prod API key, a phishing attack on their machine becomes a prod breach.

Least-privilege breakdown:

| Environment | DB access | Payment keys | Log level |
|---|---|---|---|
| Local | Local DB or Docker Compose DB | Stripe test mode | DEBUG |
| Dev | Shared dev DB (sandboxed) | Stripe test mode | DEBUG |
| Staging | Staging DB (prod-like schema, synthetic data) | Stripe test mode | INFO |
| Prod | Prod DB | Stripe live mode | WARN |

Cross-reference: **secrets-management** guide covers rotation schedules, vault backends, and break-glass procedures.

---

## The workflow (copy this)

**When adding a new config key:**

1. **Name it clearly.** `DATABASE_URL`, not `DB`. `STRIPE_PUBLISHABLE_KEY`, not `KEY2`. Prefix secrets with the service name.
2. **Classify it.** Plain config or secret? Config: can live in a ConfigMap or committed per-env file. Secret: must go in a secrets manager or K8s Secret, never in git.
3. **Add it to the schema** (see artifact below). Document the key, type, per-env example values, and whether it's a secret.
4. **Add a safe default** in code only if the key is optional and the default is safe for local dev. Never default to a prod value.
5. **Inject it per environment.** Local: `.env.local` (gitignored). CI/staging/prod: platform secrets (GitHub Actions secrets, K8s Secrets, AWS SSM).
6. **Validate at startup.** The app should fail fast with a clear error if a required key is missing — not silently misbehave at runtime.

**Startup validation snippet (Node.js):**

```js
const required = ['DATABASE_URL', 'JWT_SECRET', 'STRIPE_SECRET_KEY'];
for (const key of required) {
  if (!process.env[key]) {
    throw new Error(`Missing required env var: ${key}`);
  }
}
```

Fail loud at boot. Silent missing config causes mysterious prod incidents.

---

## Produce the artifact

A **config schema** for your app. This is a living document, owned by the team, updated whenever a key is added or changed. Store it in your repo (e.g., `docs/config-schema.md` or `config/schema.yaml`).

```
# App Config Schema

| Key                    | Type    | Secret? | Local              | Dev                | Staging            | Prod               | Notes                            |
|------------------------|---------|---------|--------------------|--------------------|--------------------|--------------------|----------------------------------|
| NODE_ENV               | string  | No      | development        | development        | staging            | production         | Used by framework internals      |
| LOG_LEVEL              | string  | No      | debug              | debug              | info               | warn               |                                  |
| DATABASE_URL           | string  | YES     | postgres://localhost/myapp_dev | (injected via Vault) | (injected via Vault) | (injected via Vault) | Never commit. Rotate quarterly. |
| DATABASE_POOL_SIZE     | integer | No      | 2                  | 5                  | 10                 | 20                 |                                  |
| REDIS_URL              | string  | No      | redis://localhost:6379 | redis://dev-redis:6379 | redis://staging-redis:6379 | redis://prod-redis:6379 |         |
| JWT_SECRET             | string  | YES     | (local .env.local) | (injected)         | (injected)         | (injected)         | Rotate on breach. 256-bit min.  |
| STRIPE_PUBLISHABLE_KEY | string  | No      | pk_test_...        | pk_test_...        | pk_test_...        | pk_live_...        | Test keys in all non-prod envs  |
| STRIPE_SECRET_KEY      | string  | YES     | sk_test_...        | sk_test_...        | sk_test_...        | sk_live_...        | Live key only in prod vault     |
| API_BASE_URL           | string  | No      | http://localhost:3000 | https://dev.internal | https://staging.example.com | https://api.example.com |     |
| FEATURE_FLAG_SERVICE_URL | string | No    | (disabled/mock)    | https://flags-dev  | https://flags-staging | https://flags-prod |                               |
| SENTRY_DSN             | string  | No      | (empty — disable)  | (empty)            | https://sentry.io/... | https://sentry.io/... | Leave empty locally to avoid noise |
```

**Tips for filling this out:**
- If a "Local" value says `(injected)` — it shouldn't. Local should always have a known safe value or be explicitly optional.
- Every row where Secret=YES should have a note about rotation.
- Review this table whenever you onboard a new engineer. If they can't run the app without a secret they can't get, the schema is broken.

---

## Pitfalls

**`NODE_ENV` is not your config system.**
`if (process.env.NODE_ENV === 'production')` is a code branch, not config injection. It couples your runtime to your environment name, makes staging behave differently from prod by definition, and breaks the "one artifact" principle. Use specific config keys instead.

**Committing `.env` files.**
`.env` is for local dev only. `.env.staging`, `.env.production` — never commit these. Use `.gitignore`. One team commits a prod DB URL once and learns this lesson permanently.

**Sharing the same secret across environments.**
"It's easier to just use the same Stripe test key everywhere." Until someone promotes a staging incident to a shared key that also touches prod. Keep them separate from day one.

**Config drift — the schema gets stale.**
Engineers add keys, forget to document them. Six months later nobody knows what `LEGACY_WEBHOOK_SECRET_2` does. Enforce the schema update as part of your PR checklist.

**Startup validation skipped in tests.**
Tests often mock the app without env vars. Then a required key gets added, validation is bypassed in tests, and the first time it's caught is in prod at 2am. Run startup validation in integration tests too.

**Secrets in logs.**
`console.log('Connecting to DB:', process.env.DATABASE_URL)` — the password is now in your log aggregator, accessible to anyone with log read access. Redact before logging.

**Overly broad secret access.**
The staging app has read access to prod secrets "just in case." Least privilege means each environment's service account can only read secrets for its own environment. Use IAM conditions and secret path namespacing (`/prod/myapp/*` vs `/staging/myapp/*`).

---

## Terms used

| Term | Meaning |
|---|---|
| **12-factor config** | The principle that config (anything that varies between deployments) belongs in environment variables, not in code |
| **Config** | Non-sensitive values that change per environment (URLs, pool sizes, log levels) |
| **Secret** | Sensitive values (passwords, API keys, signing keys) that must never appear in version control or logs |
| **Feature flag** | A runtime boolean/variant that toggles behavior without a deploy; lives in a flag service, not env vars |
| **ConfigMap** | Kubernetes object holding non-sensitive config as key-value pairs, mountable as env vars or files |
| **K8s Secret** | Kubernetes object for sensitive data (base64-encoded, not encrypted at rest by default — use Sealed Secrets or External Secrets Operator for real encryption) |
| **Least privilege** | Each identity (app, service account, engineer) has access only to what it strictly needs |
| **Precedence model** | The defined order in which config layers override each other (defaults → per-env → runtime) |
| **Vault** | HashiCorp Vault (or generic term for a secrets manager): a service that stores, rotates, and audits access to secrets |
| **Rotation** | Replacing a secret with a new value on a schedule or after a suspected breach, without downtime |

---

## Going deeper

- **The Twelve-Factor App — Factor III: Config** — https://12factor.net/config — the primary source; also read Factor V (build/release/run) for why config and build must stay separate.
- **Lesson L03 — Environment Parity** (`parity`) — covers how config drift is one of the main ways dev/prod parity breaks down.
- **Lesson L07 — Promoting Code Across Environments** (`promotion`) — the gate mechanics that consume the config schema: what gets validated before an artifact moves up the ladder.
- **Sibling guide: secrets-management** — rotation schedules, Vault backends, dynamic credentials, break-glass procedures, and audit logging. This lesson draws the boundary; that guide owns everything past it.

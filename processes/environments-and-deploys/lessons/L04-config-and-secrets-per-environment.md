# Config & Secrets Per Environment

> Code is identical across environments; only injected config differs — and prod secrets never live in a repo, ever.

**Tier:** Novice · **Lesson handle:** An inventory table listing every config value and secret your glue stack uses, with a column for where each value lives in local/dev/staging/prod and a red flag on any cell that currently breaks the rule.

---

## Intuition

Think about a power cord. The laptop is identical whether you plug it into a socket in your living room, a hotel in Chicago, or the server room at Interpret's office. The laptop does not change. The outlet changes. The voltage adapter might change. But the device — the thing you tested, the thing you packed — is exactly the same object. Config and secrets are the outlet and adapter. Code is the laptop.

Every integration in Interpret's glue stack — the webhook that fires when a GEG panelist completes a survey, the OAuth handshake that lets your incentives vendor confirm a payment, the Supabase service key that lets your sync job read participant records — is a power cord moment. The code you tested against the sandbox outlet must be the exact same code that gets plugged into the production outlet. What changes is which outlet: which URL, which key, which client ID. Nothing else.

The danger is when those cords get hardwired in. A developer writes `const apiKey = "sk_live_..."` directly into a file, pushes to GitHub, and the Lovable project or Base44 app that reads that file now has a prod secret baked into source code that dozens of tools can see. That is not a theoretical risk. GitHub has automated scanners that find leaked keys within minutes of a push. Threat actors run the same scans. A prod Supabase service key is not a password to one account — it is a skeleton key to your entire panel database: every panelist name, contact, consent record, behavioral profile, and in some configurations biometric video reference. One committed key is a panel-wide exposure event.

The rule is simple to state and requires discipline to maintain: **no secret ever touches a file that gets committed to version control, and no prod key ever lives inside a Lovable, Base44, or similar AI-generated project's plaintext configuration.** Values get injected at the moment of deploy. The code stays clean.

---

## What's actually happening

There are two distinct categories of externalized configuration, and conflating them causes mistakes.

**Non-secret config** is the set of values that vary by environment but carry no credential risk if seen. Examples: the URL of your survey tool's sandbox API (`https://sandbox.api.surveyvendor.com`), the OAuth client ID for your dev tenant (client IDs are not secret — they identify, they do not authenticate), the name of the Supabase project schema to use in staging, the feature flag that says "show the new panelist onboarding flow." These values should still be externalized — not hardcoded — so you can swap environments without touching code. But if one appeared in a log file, you would not have a breach.

**Secrets** are values that grant access: API keys, service-role database keys, OAuth client secrets, webhook signing secrets, private keys. These must be vaulted. Not in a `.env` file in the repo. Not in a Notion doc. Not in a Slack message. In a secrets manager: the hosting platform's built-in secret store (Vercel secrets, Render secret env vars, Railway private variables, Supabase vault, GitHub Actions encrypted secrets), or a dedicated tool like Doppler or AWS Secrets Manager if the estate warrants it.

The mechanism of injection is straightforward: when a deploy starts, the platform reads the secrets from the vault and makes them available to the running process as environment variables. The code reads `process.env.SUPABASE_SERVICE_KEY`. It never sees the literal string `sk_...` anywhere in its own source. From the code's perspective, it asks the environment, "What is the key?" and the environment answers at runtime. The answer is different in staging than in prod, and the code does not need to know or care which one it got.

Here is the full picture of how config and secrets resolve across environments:

```mermaid
flowchart LR
    ART["Immutable artifact\n(same code, every env)"]

    subgraph LOCAL ["Local (dev laptop)"]
        LC["Non-secret config\n.env.local (gitignored)"]
        LS["Secrets\n.env.local (gitignored)\nor personal vault"]
    end

    subgraph DEV ["Dev / Preview"]
        DC["Non-secret config\nproject env vars\n(sandbox URLs, dev tenant IDs)"]
        DS["Secrets\nplatform secret store\n(sandbox keys only)"]
    end

    subgraph STAGING ["Staging"]
        SC["Non-secret config\nproject env vars\n(staging URLs, staging tenant)"]
        SS["Secrets\nplatform secret store\n(staging keys — NOT prod)"]
    end

    subgraph PROD ["Production"]
        PC["Non-secret config\nproject env vars\n(prod URLs, prod tenant IDs)"]
        PS["Secrets\nplatform secret store\nvault-injected at deploy"]
        NEVER["❌ NEVER in repo\n❌ NEVER in plaintext\n❌ NEVER in Lovable/Base44 config UI"]
    end

    ART --> LOCAL
    ART --> DEV
    ART --> STAGING
    ART --> PROD

    PS --- NEVER

    style NEVER fill:#ff4444,color:#fff,stroke:#cc0000
    style PS fill:#ffe0e0,stroke:#cc0000
    style ART fill:#e8f4e8,stroke:#2d7a2d
```

*One artifact, four outlets. Secrets in prod flow only from a vault — never from source. The red cell is the rule.*

The key insight in that diagram: the artifact node does not change. What changes is the right-hand side — which outlet it plugs into, and where each outlet's values come from. Non-secret config can live in the platform's plaintext env var UI (visible to team members with access, acceptable). Secrets must flow from the secret store, accessed by the platform at deploy time, never written out in a log or config file.

For Interpret's specific shape, the values you need to externalize include at minimum: the Supabase URL and anon key (safe to expose to browser), the Supabase service-role key (never expose, vault it), the incentives/payments vendor API key (vault), the survey tool API key (vault), the OAuth client secrets for each SaaS integration (vault), and webhook signing secrets (vault). Non-secret config includes: which Supabase project URL (different per environment), which survey tool workspace ID, which vendor sandbox flag.

---

## The workflow (copy this)

**Step 1 — Inventory.** List every value your glue stack reads from the environment. For each, decide: is this a secret (grants access) or non-secret config (identifies without authenticating)? Build a table.

**Step 2 — Audit the current state.** Search the entire codebase — including generated files from Lovable/Base44 exports — for anything that looks like a key: `grep -r "sk_live" .`, `grep -r "service_role" .`, `grep -r "apiKey" . | grep -v ".env"`. Any hit that is not in a `.gitignored` file is a problem.

**Step 3 — Externalize.** Replace every hardcoded value with `process.env.VARIABLE_NAME` (or your framework's equivalent). Do not merge until every value is read from the environment.

**Step 4 — Set up per-environment injection.** In your hosting platform, create environment-specific variables for non-secret config. Add secrets to the platform's secret store. Name them consistently: `SUPABASE_SERVICE_KEY`, not `DB_KEY` in one project and `SUPA_KEY` in another. Consistency means you catch a missing variable immediately.

**Step 5 — Gitignore local env files.** Your local `.env` or `.env.local` file should be in `.gitignore`. Verify it: `git status` should never show `.env` as a tracked file. Add a `.env.example` with variable names but no values — this is safe to commit and documents what needs to be set.

**Step 6 — Rotate anything that was ever committed.** See the Pitfalls section for the full remediation path.

---

## Produce the artifact

Build a config/secrets inventory table for your glue stack. It should have these columns:

| Variable name | Type (config / secret) | Local | Dev | Staging | Prod | Where it lives | Risk if leaked |
|---|---|---|---|---|---|---|---|
| `SUPABASE_URL` | config | `.env.local` | platform env var | platform env var | platform env var | plaintext OK | Low — identifies project |
| `SUPABASE_ANON_KEY` | config | `.env.local` | platform env var | platform env var | platform env var | plaintext OK | Low — public by design |
| `SUPABASE_SERVICE_KEY` | **secret** | `.env.local` (gitignored) | secret store (sandbox) | secret store (staging) | **secret store (vault)** | **NEVER in repo** | **CRITICAL — full panel access** |
| `INCENTIVES_API_KEY` | **secret** | `.env.local` (gitignored) | secret store (sandbox) | secret store (staging) | **secret store (vault)** | **NEVER in repo** | High — payment actions |
| `SURVEY_TOOL_API_KEY` | **secret** | `.env.local` (gitignored) | secret store (sandbox) | secret store (staging) | **secret store (vault)** | **NEVER in repo** | High — PII read access |
| `WEBHOOK_SIGNING_SECRET` | **secret** | `.env.local` (gitignored) | secret store | secret store | **secret store (vault)** | **NEVER in repo** | High — spoofed events |

Fill this table for your actual project. Every row where "Prod" does not say "secret store (vault)" or "platform env var (gitignored)" is a red flag that must be resolved before this guide's handle is satisfied.

---

## Pitfalls

**"I deleted the commit, it's fine."** It is not fine. Git history is additive. Deleting a file does not remove it from previous commits. Cloning the repo and running `git log -p` will surface the key. GitHub's own secret scanning has already indexed it. Every fork, every clone made before deletion, every CI runner that pulled the repo — all of them saw it. The key is compromised the moment it was pushed. Deletion is cosmetic.

**The remediation path when a key is committed:** (1) Rotate the key immediately — go to the vendor dashboard, invalidate the old key, generate a new one. Do not wait to "clean up the commit first." Rotating takes minutes; a threat actor can act in seconds. (2) Audit access logs for the compromised key — did anything call the API with it that you did not authorize? (3) Remove the key from git history using `git filter-repo` or BFG Repo Cleaner, then force-push. (4) Notify whoever owns the vendor relationship and whoever owns the data those credentials accessed. For a Supabase service key, that means your data protection lead knows a potential panel-wide exposure occurred. (5) Document the incident. (6) Put a secret scanning pre-commit hook in place so the next commit attempt fails if a key pattern is detected.

**Lovable and Base44 project config UIs.** These tools often have a UI where you paste environment variables. That UI may store them in plaintext in their own database, export them in project bundles, or include them in AI context sent to their servers. Read the vendor's documentation on secret handling before pasting a prod key there. If the UI does not explicitly say values are encrypted at rest and never included in AI context, treat it as non-secret config only — non-prod keys for sandbox work. Prod keys go in the deployment platform's secret store, wired in at build/deploy time, not in the AI tool's project settings.

**Same key across environments.** Using the prod Supabase service key in dev "because it's easier to have real data" defeats the entire purpose of environment separation. Now a developer's local mistake can delete real panelist records. Sandbox environments exist for exactly this reason. The discipline of using separate keys per environment is also what makes rotation safe: you can rotate the prod key without breaking dev.

**`.env` checked into git "just once."** There is no such thing as "just once" with git. Developers copy patterns they see. If `.env` is in the repo once, the next person assumes it belongs there. Establish the pattern correctly from the first commit.

**Missing a variable at deploy time.** The deploy succeeds, the app starts, and then at runtime the first call that needs the key gets `undefined`. This is often caught by adding startup validation: at app boot, check that every required environment variable is present and non-empty, and crash immediately with a clear message if not. A crash at startup is much better than a silent failure twenty minutes into production traffic.

---

## Terms used

**Environment variable** — A named value passed to a running process by the operating system or hosting platform, readable in code as `process.env.NAME`. Not stored in source files.

**Secret** — A credential that grants access: an API key, service role key, OAuth client secret, signing secret, or private key. Must be vaulted, never committed.

**Non-secret config** — Configuration values that vary by environment but carry no access credential risk: URLs, tenant IDs, feature flags, client IDs (not secrets). Externalized but not necessarily vaulted.

**Secrets manager / secret store** — A system that stores secrets encrypted, controls access to them, and injects them into the environment at deploy time. Examples: Vercel's encrypted environment variables, Doppler, AWS Secrets Manager, GitHub Actions encrypted secrets.

**Secret rotation** — The act of invalidating a credential and generating a new one. The only correct response to a leaked secret. Not the same as deleting the file that contained it.

**Service-role key** — In Supabase, a key that bypasses row-level security and has full database access. Analogous to a root password. If leaked, an attacker can read or modify every row in every table.

**Injection at deploy time** — The practice of reading secrets from a vault and making them available to the running process only at the moment of deploy, not baking them into the artifact.

**`.env` file** — A local file of `KEY=VALUE` pairs that many frameworks read automatically. Must be gitignored. Often paired with a `.env.example` of placeholder names that is safe to commit.

**`.gitignore`** — A file telling git which files to never track. `.env`, `.env.local`, `.env.production` should always be listed here.

**Secret scanning** — Automated pattern matching against committed code to detect accidentally included credentials. GitHub runs this by default; pre-commit hooks can block the commit before it happens.

---

## Going deeper

The conceptual model here — code is immutable, config is injected — is formalized in the [Twelve-Factor App methodology](https://12factor.net/config), specifically Factor III (Config). It is worth reading the original; it is short and precise.

For the remediation path when a key is committed, the tool to know is `git filter-repo` (the modern replacement for `git filter-branch`). BFG Repo Cleaner is a simpler alternative for straightforward cases. Be aware that rewriting git history requires a force-push and will require every collaborator to re-clone or reset their local copy — coordinate before running it.

For Interpret's scale, a dedicated secrets manager like Doppler or 1Password Secrets Automation provides a single pane of glass across all the SaaS integrations: one place to rotate a key, with automatic propagation to every service that uses it. This is meaningfully better than managing per-project variables scattered across Vercel, Render, Supabase, and Base44 separately. As the integration estate grows, the coordination cost of scattered secrets grows with it.

The PanelOps philosophy — human approval before any participant-facing or destructive action — extends naturally to secret rotation. Rotating a prod key is a destructive action: it will break any service still using the old key. The right pattern is: generate the new key, add it to every dependent service, verify all services are healthy on the new key, then revoke the old one. That is a checklist, not a button — and it is a checklist worth writing down before you need it under pressure.

Finally: the moment you find a committed secret, the instinct is to move fast and quietly. Resist that. The correct move is to rotate first, then communicate. Silence is not protection; it is delayed accountability with compounding risk. The person who owns the vendor relationship needs to know. The person who owns the panel data needs to know. Document it and use it to make the system harder to break next time.

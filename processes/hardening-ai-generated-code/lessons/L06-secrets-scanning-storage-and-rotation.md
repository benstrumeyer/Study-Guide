# Secrets — Scanning, Storage, and Rotation

> AI inlines API keys and connection strings because it has no concept of a secret boundary — and git remembers forever.

**Tier:** Intermediate · **Lesson handle:** Run a secrets scan on an AI-generated integration file and produce a one-page rotation runbook for one credential class (e.g., the payments webhook signing key or the Supabase service-role key).

---

## Intuition

Imagine hiring a temp contractor who is extraordinarily fast and never embarrassed. You ask them to wire up the incentives-payment integration. They come back in twenty minutes with working code. You look over their shoulder and it works — the webhook fires, the participant gets credited. You ship it.

Three weeks later you're doing a routine repo audit and you see, right there in `src/integrations/payments.js`, line 14: `const API_KEY = "sk_live_4xG..."`. The full production payments key. Hardcoded. Committed. Pushed. Sitting in your git history for everyone who has ever had repo access — or ever will — to read.

That is exactly what AI does. It has no concept of a secret boundary. It learned from millions of examples where secrets were inlined in code, config files, and READMEs. It does not distinguish between a placeholder string and a real credential. When you ask it to "make the payments integration work," it makes it work by whatever means are fastest — and the fastest path is always `const key = "the-actual-key"`.

The damage is not just that the key is there today. It is that **git history is permanent**. Deleting the file does not remove the secret. Overwriting line 14 does not remove the secret. A `git log -p` from any point in the future, by anyone with a clone, will show that key exactly as it was on the day it was committed. This is why "remove and rotate" is not a suggestion — it is the only response.

At Interpret, the blast radius is not abstract. One Supabase service-role key reads and writes every row in the panel database: participant PII, consent records, COPPA flags for minors, biometric video metadata. One payments key authorizes real disbursements to real people. One survey-platform API key can clone or delete incentive campaigns. The fragmented SaaS glue estate means there are many of these keys, generated quickly by AI assistants who found them in prompts or pasted examples — and none of them know what the key is actually allowed to do.

---

## What's actually happening

**Why AI hardcodes secrets.** Language models generate the most statistically likely next token. In training data, credential values appear directly in code constantly — in tutorials, in Stack Overflow answers, in open-source config files where someone forgot to gitignore `.env`. The model is not being careless; it is doing exactly what it learned. When you provide a real key in a prompt ("here's my current config, fix the auth"), the model will happily reproduce that key in its output. It has no threat model.

**The three places secrets appear in AI output.** First, inline in source code (`const SECRET = "..."`, `Authorization: Bearer hardcoded-token`). Second, in config files that are committed alongside code (`config.json`, `appsettings.json`, `supabase/config.toml` with real values filled in). Third, in test files — the AI writes a test that "just works" by pasting the real dev key into the test fixture, and now it is in version control under `__tests__/`.

**What git actually stores.** Every commit is a snapshot. When you commit a file containing a secret, that secret is stored in the object database. It lives in `.git/objects/`. When you push, it lives on the remote. When anyone clones, it lives on their machine. Removing the file in a later commit adds a new snapshot that does not contain the file — but the old snapshot still exists, fully readable with `git show <old-commit-hash>:path/to/file`. The only remediation is rewriting history (with `git filter-repo` or BFG) AND rotating the secret, because you cannot verify who saw it before you purged it.

**Secret scanning tools.** `gitleaks` and `truffleHog` are the two dominant open-source scanners. Both work in two modes: scan the working tree (files on disk right now) and scan git history (every commit ever made). The history scan is the important one — the working-tree scan only catches secrets that are still present. `gitleaks` ships pre-built binaries, has a pre-commit hook mode, and has a GitHub Actions integration. `truffleHog` has entropy analysis to catch secrets that don't match known patterns. Both produce findings that include the file path, line number, commit hash, and (in history mode) the exact commit where the secret first appeared.

**Pre-commit hooks.** The right time to catch a secret is before it enters git at all. A pre-commit hook runs `gitleaks detect --staged` against the files about to be committed. If it finds a match, the commit is aborted with a message showing the finding. This catches secrets written by AI assistants in real time, before they touch the object database. The hook does not protect you from committed secrets that already exist — those require the history scan.

**Secret managers.** The correct storage location for a credential is not `.env` — it is a secret manager: AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Doppler, or (for smaller teams) a platform-provided secrets store like Vercel's environment variables or Supabase's vault. The distinction matters: a `.env` file is better than hardcoded source, but it is a plaintext file on disk. A secret manager encrypts at rest, logs every read, enforces IAM-controlled access, and supports rotation without a code deploy. AI-generated glue code almost always defaults to reading from `process.env` — that part is fine — but someone has to get the value into the environment without it ever touching a file that could be committed.

**Never log secrets.** This is the second most common failure mode after hardcoding. AI-generated error handlers frequently log the full request object on failure — `console.error("Webhook failed", req)` — and the request object contains `Authorization` headers and body payloads that may include tokens. Structured logging systems (covered in L07) must have a scrubber that redacts fields matching patterns like `authorization`, `x-api-key`, `token`, `secret`, `password` before writing to the log sink. Cloudwatch, Datadog, Splunk — all of them store logs in searchable indexes that may have different access controls than your source code.

**Blast radius concretely.** Think about the GEG panel. The Supabase service-role key bypasses row-level security — it is the god key. If it is committed and someone extracts it (a disgruntled former employee, a compromised contractor machine, a GitHub repo that was briefly public), they can run `SELECT * FROM participants` and get names, emails, phone numbers, consent timestamps, minor flags, and whatever behavioral profile columns exist. They can also run `DELETE FROM participants` and destroy the panel. The blast radius of one key is the entire research asset that makes Interpret's business possible.

---

## The workflow (copy this)

This is the full response pattern for suspected or confirmed secret exposure. Run it in order.

**Step 1 — Scan before you ship (pre-commit, every time).**
Install `gitleaks` and wire it as a pre-commit hook. For any AI-generated file, run a manual scan before review:
```
gitleaks detect --source . --verbose
```
For history (existing repos):
```
gitleaks detect --source . --log-opts="HEAD" --verbose
```

**Step 2 — Triage the finding.**
For each finding, record: credential class (payments key, Supabase service key, survey API key), first-commit SHA where it appeared, last-commit SHA where it was present, whether the repo is or was ever public, who has clone access.

**Step 3 — Rotate immediately, before purging.**
Do not wait for history rewrite. Rotate the secret first. Go to the issuing system (payments provider dashboard, Supabase project settings, survey platform API settings) and invalidate the old key. Generate a new key. Store the new key in the secret manager — not in `.env`, not in the code. Update the running environment (restart the service with the new secret injected). Confirm the integration still works with the new key.

**Step 4 — Audit access logs.**
After rotation, check the issuing system's access logs for the period the key was exposed. Payments provider: were there disbursements you did not initiate? Supabase: were there reads or writes from unexpected IP addresses or service accounts? Survey platform: were campaigns cloned, modified, or deleted? Document what you find. If you see anomalous access, the incident escalates — this is now a potential data breach, not just a secret hygiene issue.

**Step 5 — Purge from history.**
Use `git filter-repo` (preferred over the deprecated `git filter-branch`) to rewrite history:
```
git filter-repo --path src/integrations/payments.js --invert-paths
```
Or, to scrub a specific string rather than a whole file, use the `--replace-text` flag with a patterns file. After rewriting, force-push all branches. All collaborators must re-clone or re-fetch — their local copies still contain the old history. Notify everyone with a clone.

**Step 6 — Move the secret to the right place.**
In the AI-generated code, the replacement is `process.env.PAYMENTS_WEBHOOK_SECRET` (or whatever your runtime reads from). In the secret manager, create an entry named `PAYMENTS_WEBHOOK_SECRET` with the new key value. In your CI/CD pipeline, inject the secret as an environment variable from the secret manager at deploy time. The file that the AI originally wrote now contains no credential — it contains only a reference to where the credential lives.

**Step 7 — Write the rotation runbook.**
The runbook documents: what the credential is, what it authorizes, how to generate a new one, how to deploy the new one without downtime, how to verify the old one is invalidated, who to notify, and how to check access logs. One page. It lives in your ops wiki, not in the repo. Next time a rotation is needed — quarterly, or after any exposure — the runbook is the playbook.

---

## Produce the artifact

Pick one credential class in an AI-generated integration file you own or are reviewing. Good candidates: a payments webhook signing secret, the Supabase service-role key used in a sync job, a survey platform API key used in a glue script.

1. Run `gitleaks detect --source . --verbose` (and the history variant if the repo has prior commits). Record findings.
2. If you find a real secret: follow the workflow above through Step 6. If you are working in a demo/learning context without a real secret, substitute a clearly fake placeholder and document what the rotation steps would be.
3. Write the one-page rotation runbook. It must include: credential name, what system issued it, what it authorizes (be specific about blast radius), how to rotate (step by step, with links to the relevant dashboard), how to verify the new key works, how to check access logs for anomalous use, and who to notify if anomalous access is found.
4. Confirm the scanning hook is in place so this class of secret will be caught at pre-commit in the future.

---

## Pitfalls

**"I deleted the file so it's fine."** It is not fine. The secret is in history. The only safe assumption after a hardcoded secret hits git is that the secret is compromised, regardless of whether the repo is private. Rotate first, then purge.

**Scanning only the working tree.** `gitleaks detect` without `--log-opts` scans what's on disk now. Secrets that were added and then "removed" in later commits are invisible to a working-tree scan. Always run the history scan on any repo that has more than one commit.

**Rotating without auditing access logs.** Rotation stops future abuse. It does not tell you whether the key was already used. Skipping the access-log audit means you may never know whether a breach occurred. In a COPPA-regulated environment, that distinction matters legally.

**Storing the new secret in `.env` and committing it.** `.env` files are not secrets management. They are convenience wrappers for local development. A `.env` file committed to a repo is the same problem as an inline secret — worse, because people assume `.env` is safe. The `.gitignore` entry for `.env` is a convention, not a guarantee; gitignore only prevents untracked files from being staged, and a previously tracked `.env` will continue to be committed even if you add it to `.gitignore` later.

**Logging the full request on error.** AI-generated error handlers almost universally do this. `console.error("Webhook error", req.body)` looks harmless until you realize `req.body` contains the raw payload, which may include signed tokens or PII. Audit every `catch` block and every error logger for full-object dumps.

**Assuming the secret manager is "set and forget."** Secret managers solve storage. They do not solve rotation. Credentials still need to be rotated on a schedule (most providers recommend 90 days for service keys) and immediately after any potential exposure. The rotation runbook is not a one-time artifact — it is a living document that gets tested.

**Sharing one key across environments.** AI-generated code often reuses whatever key was in the prompt, regardless of environment. Production keys must never appear in staging or development environments. Each environment gets its own credential, issued with the minimum permissions that environment needs.

---

## Terms used

**Secret / credential** — A value that grants access to a system: API keys, tokens, connection strings, webhook signing secrets, OAuth client secrets, database passwords. "Secret" and "credential" are used interchangeably here.

**Blast radius** — The scope of damage if a credential is compromised. A read-only analytics key has a small blast radius. A Supabase service-role key (bypasses RLS, full table access) has a catastrophic blast radius.

**Pre-commit hook** — A script that runs automatically before `git commit` completes. If the script exits non-zero, the commit is aborted. Used to run linters, formatters, and secret scanners before a bad state enters the object database.

**Secret manager** — A dedicated service for storing, versioning, auditing, and rotating credentials. Encrypts at rest, logs every read, enforces access control. Examples: AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Doppler.

**git history rewrite** — Modifying the commit graph to remove or replace content that appeared in earlier commits. Done with `git filter-repo` or BFG Repo Cleaner. Requires force-pushing and re-cloning to propagate to all copies.

**Entropy analysis** — A technique used by secret scanners (notably truffleHog) to identify high-randomness strings that are statistically unlikely to be placeholder text — a strong signal for real credentials even when they don't match a known pattern.

**Service-role key** — In Supabase specifically, the key that bypasses row-level security and grants full database access. Intended for server-side admin operations. Should never appear in client-side code, front-end bundles, or AI-generated glue scripts that run in untrusted contexts.

**Rotation** — Generating a new credential, deploying it to all consumers, and invalidating the old one. Rotation limits the window of exposure: even if an old key was compromised, it stops working after rotation.

**COPPA** — Children's Online Privacy Protection Act. Applies when a platform collects data on users under 13. For the GEG panel, any breach affecting records flagged as minors carries heightened legal exposure.

**gitignore** — A file listing path patterns that git should not track. Prevents untracked files from being staged. Does not retroactively untrack files that were previously committed.

---

## Going deeper

- **gitleaks documentation** (github.com/gitleaks/gitleaks) — pre-commit hook setup, CI integration, custom rules for internal credential patterns.
- **truffleHog** (github.com/trufflesecurity/trufflehog) — entropy-based scanning, useful for catching credentials that don't match known issuer patterns.
- **git filter-repo** (github.com/newren/git-filter-repo) — the modern replacement for `git filter-branch`; faster, safer, more composable.
- **BFG Repo Cleaner** — simpler interface for the common case of removing a specific string or file from history; less flexible than filter-repo but faster to use.
- **OWASP Secrets Management Cheat Sheet** — canonical reference for secret storage, rotation, and audit patterns across cloud environments.
- **Supabase Vault** — Supabase's built-in encrypted secrets store; worth knowing if the panel data lives in Supabase and the team is already in that ecosystem.
- **L05 (Auth, Permissions, and Least Privilege)** — the preceding lesson covers scoping what a credential is allowed to do in the first place; smaller blast radius makes secrets management less catastrophic.
- **L07 (Error Handling, Structured Logging, and Observability)** — the next lesson covers log scrubbing to prevent secrets from leaking through error output.

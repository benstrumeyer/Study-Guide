# Local Dev & Environments

> The wrong-environment mistake is one stray pointer or missing flag away at all times — cheap to guard against, catastrophic when it hits prod data.

### Wrong-environment guards

- **Pointing local/dev at the prod database "just to check something"** — keep a read-only replica or a named dev connection string; never paste a prod DSN into your local `.env`, even temporarily.
- **Prod credentials sitting on a developer laptop** — credentials that touch prod belong in a secrets manager (AWS Secrets Manager, Vault, 1Password Secrets Automation); laptops get stolen and disk images leak.
- **Destructive scripts with no required `--env` / `--target` arg** — gate every destructive script on an explicit flag (`--env=production`); default to `dry-run` mode and print what would happen, requiring a second flag (e.g. `--confirm`) to execute.
- **Testing in prod by accident with no environment confirmation** — print the active environment name and DB host at script startup and require the operator to type the environment name back before any write begins.
- **Seed/fixture scripts that can run against prod** — add a guard at the top: read `DATABASE_URL`, assert it does not contain known prod hostnames, and abort with a clear error if it does.

### .env hygiene

- **Committing a real `.env` file to the repo** — add `.env` (and `.env.local`, `.env.*.local`) to `.gitignore` before the first commit; use `git secrets` or a pre-commit hook to block secrets patterns from being committed.
- **Sharing real secrets in Slack instead of a secrets manager** — treat every Slack message as public; rotate any secret shared in chat immediately and link teammates to the secrets manager entry instead.
- **No `.env.example` so onboarding copies prod values** — maintain a `.env.example` with every variable present but set to a placeholder (e.g. `DB_URL=postgres://localhost/myapp_dev`); this is the contract, not the prod file.

```bash
# .env.example — committed, placeholder values only
DATABASE_URL=postgres://localhost/myapp_dev
STRIPE_SECRET_KEY=sk_test_placeholder
```
*Mirrors every real variable name so onboarding copies the contract, not real values.*

### Environment parity

- **Staging that diverges from prod giving false confidence** — run the same infra-as-code (Terraform, CDK, Helm) for staging and prod; treat a staging drift as a bug, not a convenience.
- **"Works on my machine": your data, network, and scale are not prod** — test against a realistic data volume and network topology (containerized stack, seeded with prod-shape data) before calling something done.
- **Shared dev databases that people silently stomp on** — give each developer an isolated database (per-developer Docker volume, per-branch RDS clone, or Neon branch); never share a writable dev DB across multiple engineers.
- **Leaving feature flags on after testing** — clean up feature flag state as part of the PR; flags are tech debt the moment the test is over; add a comment or ticket if the flag needs to persist.
- **Mock/stub config that masks a real integration failure** — integration tests must have at least one layer that hits real external contracts (contract tests, VCR cassettes against the real API in CI); stubs-only test suites give false green.

## Pre-flight checklist

- [ ] **Env pointer verified** — confirm `DATABASE_URL` / connection string is dev/staging, not prod, before any destructive command.
- [ ] **No prod creds on laptop** — check that secrets come from a secrets manager, not a local file with real prod values.
- [ ] **Destructive script has `--env` guard** — confirm the script requires an explicit env arg and defaults to dry-run.
- [ ] **`.env` not staged** — run `git diff --cached` and confirm no `.env` or secret files are in the commit.
- [ ] **`.env.example` up to date** — any new variable added to `.env` is mirrored as a placeholder in `.env.example`.
- [ ] **Staging parity checked** — confirm staging infra matches prod for the surface area you're deploying to.
- [ ] **Feature flags cleaned up** — no leftover test flags in the branch.
- [ ] **Integration layer tested against real contract** — at least one test path hits the real integration, not just a stub.

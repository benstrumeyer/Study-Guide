# Local Development Environments

> Your laptop is the first environment in the ladder — make it fast, reproducible, and honest enough that bugs surface here instead of in prod.

**Tier:** Core · **Lesson handle:** local-dev

---

## Intuition

Every minute a developer spends waiting — for a container to boot, a seed script to run, a dependency to install — is a minute they are not writing code. The inner loop (edit → run → test → observe) runs dozens of times per hour. Shave 30 seconds off each cycle and you get back a full hour per day.

But speed alone is not the goal. A local env that diverges too far from prod becomes a lie detector that lies. You merge code that "works locally," it hits staging and explodes because the database version differs, an env var is missing, or a service dependency behaves differently. Every divergence is a hidden bug waiting to be born.

The discipline of local dev environments is managing that tradeoff deliberately:

| Question | Prod-like wins | Speed wins |
|---|---|---|
| Database engine | Same version as prod | SQLite in-memory |
| Network between services | Real service mesh | Direct localhost ports |
| Auth provider | Actual OAuth flow | Dev bypass / fake token |
| TLS | Real cert on localhost | Plain HTTP |
| Seed data | Anonymized prod snapshot | Tiny synthetic fixtures |
| CPU/memory limits | Matches prod pod spec | Unconstrained |

You choose consciously, not by accident.

---

## What's actually happening

### The inner loop vs the outer loop

```
INNER LOOP (seconds–minutes)          OUTER LOOP (minutes–hours)
─────────────────────────────         ──────────────────────────
edit code                             open PR
↓                                     ↓
run/hot-reload                        CI builds image
↓                                     ↓
observe output                        runs tests
↓                                     ↓
tweak                                 deploys to staging
                                      ↓
                                      QA sign-off
```

Slow inner loops compound. A 10-second reload instead of a 1-second reload does not feel fatal — but multiplied by 200 iterations a day, that is 30 minutes lost daily per developer. Optimize the inner loop ruthlessly. Accept slightly more friction in the outer loop.

### The "works on my machine" problem and its cure

"Works on my machine" is an environment parity problem (see the **parity** lesson). The root causes are almost always:

1. **Runtime version drift** — Node 18 locally, Node 20 in prod; Postgres 14 locally, 15 in prod.
2. **Global state on the host** — a globally installed library that isn't in the manifest.
3. **OS differences** — macOS case-insensitive filesystem; Linux case-sensitive.
4. **Missing env vars** — the developer exported a variable once and forgot it.

The cure is a **reproducible, isolated, declarative environment** that any engineer can recreate from a clean checkout. Docker Compose (cross-ref: **docker** guide) is the current standard vehicle.

### What a local stack looks like

```
Developer laptop
┌───────────────────────────────────────────────────────────┐
│  docker-compose up                                        │
│                                                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐  │
│  │  app     │  │  worker  │  │ postgres │  │  redis  │  │
│  │ :3000    │  │          │  │  :5432   │  │  :6379  │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘  │
│       │              │              │               │      │
│       └──────────────┴──────────────┴───────────────┘     │
│                    docker network: app-net                 │
│                                                           │
│  ┌──────────────────────────┐                             │
│  │  mock / fake services    │  ← Stripe, S3, email, etc.  │
│  │  (WireMock / LocalStack) │                             │
│  └──────────────────────────┘                             │
└───────────────────────────────────────────────────────────┘
```

Every service runs at a pinned version. The compose file is the single source of truth for "what this app needs to run."

---

## The workflow (copy this)

### 1. Pin every dependency version

```yaml
# docker-compose.yml — always pin; never use :latest
services:
  db:
    image: postgres:16.3-alpine
  cache:
    image: redis:7.2.5-alpine
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev   # separate dev Dockerfile is fine
    volumes:
      - .:/app                     # mount source for hot reload
      - /app/node_modules          # don't overwrite the container's modules
    environment:
      - DATABASE_URL=postgres://app:secret@db:5432/app_dev
      - REDIS_URL=redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
```

### 2. Add health checks

```yaml
  db:
    image: postgres:16.3-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 5
```

Without health checks, `depends_on` is a lie — the app starts before Postgres is ready to accept connections.

### 3. Write a seed script

```bash
#!/usr/bin/env bash
# scripts/seed.sh — idempotent; safe to re-run
set -euo pipefail

echo "Waiting for DB..."
until psql "$DATABASE_URL" -c '\q' 2>/dev/null; do sleep 1; done

echo "Running migrations..."
npm run migrate

echo "Seeding fixtures..."
psql "$DATABASE_URL" < db/fixtures/dev_seed.sql

echo "Done. App is at http://localhost:3000"
```

Idempotent means running it twice does not blow up. Use `INSERT ... ON CONFLICT DO NOTHING` or `TRUNCATE` + re-insert, not bare `INSERT`.

### 4. One command to rule them all

```bash
# README.md — Getting started
git clone git@github.com:org/app.git
cd app
cp .env.example .env.local   # fill in any personal tokens
docker compose up -d
./scripts/seed.sh
# → http://localhost:3000 is live with sample data
```

A new hire should hit a working app in under 60 minutes. If they cannot, the setup is broken, not them.

### 5. .env.example as a contract

```bash
# .env.example — committed to git; no real secrets
DATABASE_URL=postgres://app:secret@localhost:5432/app_dev
REDIS_URL=redis://localhost:6379
STRIPE_SECRET_KEY=sk_test_REPLACE_ME          # get from 1Password > dev vault
SENDGRID_API_KEY=SG.REPLACE_ME
FEATURE_FLAG_NEW_CHECKOUT=true
```

`.env.example` is committed. `.env.local` (real values) is gitignored. Every required variable is documented. Missing variables surface immediately at boot, not at runtime. (Configuration strategy is covered fully in the **config-and-secrets** lesson.)

---

## Produce the artifact

**A one-command local-up: compose file + seed script + README block**

Deliverable checklist:

- [ ] `docker-compose.yml` with all services, pinned versions, health checks
- [ ] `Dockerfile.dev` (separate from prod — dev image can include hot-reload deps, test tools)
- [ ] `.env.example` with every required variable documented
- [ ] `scripts/seed.sh` — idempotent, waits for DB, runs migrations, loads fixtures
- [ ] `db/fixtures/dev_seed.sql` (or equivalent ORM seeders) — enough data to exercise every major feature
- [ ] README "Getting started" block: clone → cp .env → compose up → seed → URL
- [ ] CI job that runs `docker compose up` + `seed.sh` to verify it stays unbroken

The test: give the compose file and README to someone who has never touched the repo. Clock how long until they see working data in the browser.

---

## Pitfalls

### Standing in for services you cannot run locally

Some dependencies cannot run on your laptop — or are painful to run. Common patterns:

| Dependency | Strategy | Tool |
|---|---|---|
| S3 / AWS services | Local fake | LocalStack |
| Stripe / payment API | Test mode + webhook forwarding | Stripe CLI (`stripe listen`) |
| Email sending | Local SMTP catcher | Mailpit, MailHog |
| External REST APIs | Record-and-replay or stub | WireMock, msw (Node) |
| Auth (Okta, Auth0) | Dev bypass or local OIDC | Dex, fake-jwt-server |
| Kafka / SQS | Embedded local broker | Redpanda, ElasticMQ |

Resist the urge to hit real sandbox APIs from local dev. They have rate limits, require network access, and make tests non-deterministic. Fakes and stubs are faster and more reliable.

### When local should deliberately diverge from prod

Not every prod detail belongs in local. These divergences are intentional:

| Feature | Prod | Local (intentional divergence) |
|---|---|---|
| TLS | Required | HTTP on localhost |
| Auth | Real OAuth redirect | Dev bypass header or seeded session |
| CDN | CloudFront | Direct static asset serving |
| Log aggregation | Shipped to Datadog | stdout only |
| Secret rotation | Vault with short TTLs | Static dev values in .env.local |
| Database replicas | Read replica + primary | Single postgres instance |

The rule: diverge only where the divergence cannot hide a bug class you care about. TLS termination does not hide business logic bugs. Swapping the database engine might.

### The "works on my machine" traps that still bite with Docker

- **Volume mounts on macOS** are slow with large node_modules. Use named volumes for dependencies, bind mounts only for source. (The compose snippet above does this.)
- **File watcher limits** — Linux containers on macOS don't pick up inotify events the same way. Some hot-reload tools need polling mode: `CHOKIDAR_USEPOLLING=true`.
- **ARM vs x86** — Apple Silicon engineers running x86 images via emulation. Pin `platform: linux/amd64` explicitly if you need the same arch as prod, or ensure multi-arch images.
- **Port collisions** — two services both wanting `:5432`. Use non-standard local ports (`5433:5432`) and document them.
- **Stale volumes** — migrations fail because an old volume has an outdated schema. `docker compose down -v` nukes volumes and lets seed.sh start clean.

### Dev containers (VS Code / GitHub Codespaces)

Dev containers go one step further than docker-compose — they put the editor inside the container too. The benefit: the development toolchain (Node version, linters, language servers) is also pinned and shared.

```json
// .devcontainer/devcontainer.json
{
  "name": "App Dev",
  "dockerComposeFile": "../docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/app",
  "postStartCommand": "npm install",
  "extensions": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode"]
}
```

This is the current best answer to onboarding. A new hire clicks "Reopen in Container" (or opens a Codespace), gets a fully configured environment with the right Node version, linted correctly, with all services running — without touching their host machine at all.

---

## Terms used

| Term | Meaning |
|---|---|
| Inner loop | The rapid edit → run → observe cycle a developer does locally |
| Dev container | A containerized development environment, editor included |
| Seed script | A script that populates a fresh database with enough data to work with |
| Fixture | A static, deterministic data set used for development or testing |
| Fake / stub | A controlled replacement for an external service (responds predictably, no real side effects) |
| WireMock | A Java-based HTTP service virtualization tool; stubs and records real API responses |
| LocalStack | A local AWS service emulator (S3, SQS, DynamoDB, etc.) |
| Hot reload | The ability to see code changes reflected without restarting the process |
| Idempotent | A script/operation that produces the same result whether run once or many times |
| Named volume | A Docker-managed volume (persists between `up`/`down`); contrast with bind mount |

---

## Going deeper

- **The Twelve-Factor App** — [12factor.net](https://12factor.net): factors III (config), V (build/release/run), and X (dev/prod parity) are the theoretical spine of everything in this lesson.
- **Sibling lesson — parity** (`L03-environment-parity.md`): the full taxonomy of drift types and how to measure them; this lesson is the practical fix, that lesson is the diagnosis.
- **Sibling lesson — config-and-secrets** (`L04-config-and-secrets-per-env.md`): `.env.example` is introduced here but the full contract — secret injection, Vault, CI variable handling — lives there.
- **Sibling guide — docker**: goes deep on multi-stage Dockerfiles, layer caching, and the difference between your `Dockerfile.dev` and your prod image — both of which sit underneath the compose setup described here.

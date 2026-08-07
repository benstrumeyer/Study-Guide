# The Twelve-Factor App
> A 2011 Heroku-authored checklist of twelve practices that push a service toward being portable, stateless, and disposable — the closest thing cloud-native architecture has to a founding document.

**Tier:** 2/10 - Beginner | **Lesson handle:** `twelve-factor-app`

## Intuition

Imagine you're handed two web apps to deploy. App A reads its database password from a file called `config.ini` that lives next to the code, writes session data to disk on whatever server it's running on, and was set up by someone SSHing in and running commands by hand three years ago. App B reads everything it needs from environment variables, keeps zero state on local disk, and can be started fresh from a git checkout plus one build command.

App A is terrifying to touch. You don't know what's in that config file until you read it. You can't run two copies of it, because they'd fight over the same session data. You can't move it to a new server without also copying undocumented tribal knowledge. App B you can run one copy of, ten copies of, or throw away and restart at any moment, and nothing breaks.

The Twelve-Factor App is a checklist for turning App A into App B. It's not a framework, not a piece of software, not a certification — it's twelve specific, independently checkable commitments about how a codebase, its config, and its runtime relate to each other. Each one, on its own, sounds like a minor hygiene rule. Together, they are the mechanical definition of "this service can be treated as disposable, interchangeable cattle" — which is the property that makes autoscaling, self-healing, and zero-downtime deploys possible at all.

## What's actually happening

The Twelve-Factor App methodology was written in 2011 by engineers at Heroku, distilling what they'd learned running thousands of apps as a service (a PaaS — platform-as-a-service). It predates the word "cloud-native" and predates Docker by two years and Kubernetes by four. That ordering matters: twelve-factor isn't a consequence of containers and orchestrators, it's a precondition for them. Containers and orchestrators are a comparatively mechanical way of *enforcing* discipline that twelve-factor first described in prose.

Here are the twelve factors, grouped by what they're actually protecting against:

**Codebase, dependencies, build** — one codebase per app tracked in version control, many deploys from it; dependencies explicitly declared and isolated (no "well it works because some library happened to already be installed on that box"); a strict separation of build, release, and run stages so a release is an immutable, uniquely identified combination of a build plus config.

**Config and backing services** — config that varies between environments (dev/staging/prod) lives in the environment, not in the code; and every backing service — database, cache, message queue, third-party API — is treated as an attached resource, addressed by a URL or credential in that config, swappable without a code change.

**Processes, port binding, concurrency, disposability** — the app runs as one or more stateless, share-nothing processes; it's completely self-contained and exports its service via a port binding rather than relying on a runtime-injected web server; it scales out by adding more process instances, not by making individual processes bigger and stateful; and processes can start fast and shut down gracefully at any moment.

**Dev/prod parity, logs, admin processes** — the gap between development and production environments is kept small; logs are treated as an unbuffered stream of events, not managed or routed by the app itself; and one-off admin tasks (migrations, consoles) run as one-off processes in the same environment, using the same code and config.

This lesson zooms in on the factors that matter most as an entry point — Config, Backing Services, Processes, and Disposability — because they're the ones that unlock everything downstream in this guide.

### Config

The rule is precise: **strict separation of config from code**. Config is anything that varies between deploys — database credentials, hostnames of backing services, per-environment feature flags, credentials for third-party APIs. Code is everything else. The test twelve-factor proposes: could you open-source this codebase right now, at any commit, without exposing any credentials? If not, config has leaked into code.

The prescribed mechanism is environment variables. Not because env vars are technically superior to, say, a YAML config file — but because they're a language- and OS-agnostic, unambiguous store, and because they can't accidentally be checked into version control the way a config file can. One build artifact, promoted unchanged from staging to production, picking up different environment variables at each stage — that's the whole idea. You never rebuild for a different environment, you only reconfigure.

> **Common misconception:** "Config" means all the settings my app reads at startup. Twelve-factor's definition is narrower and more useful: config is specifically what *varies between deploys* of the same app. A constant like a route table or a retry count that's identical in every environment isn't config in this sense — it's fine to leave it in code.

### Backing services

A backing service is anything the app talks to over the network to do its job: a Postgres database, a Redis cache, an SMTP server, a payment API, a queue like SQS or RabbitMQ. Twelve-factor's rule: make **no distinction between local and third-party services** in the code. Both are attached resources, referenced only by a URL/credential pulled from config.

The payoff is swappability without a code deploy. If your database becomes unavailable and you need to point at a replica, that's a config change (a new connection string), not a code change and redeploy. If you outgrow a self-hosted queue and migrate to a managed one, ideally the only diff is the URL in config. This is what makes a database "just another attached resource" instead of a special, hard-coded dependency baked into the app's identity — and it's the seed of the managed-services-first instinct that later rungs in this guide build on directly.

### Processes and statelessness

The app executes as one or more processes, and twelve-factor is blunt about the constraint: those processes must be **stateless and share nothing**. Any data that needs to persist longer than a single request must go to a stateful backing service — a database, an object store, a cache — never to the local filesystem or in-process memory of the app itself.

This is the factor that later rungs of this ladder call "cattle, not pets." It's stated here first because it isn't just a deployment-topology preference — it's a direct code-level consequence of externalizing config and backing services. Once your app can't assume anything about *where* its data lives except "some backing service, addressed by config," it stops needing to assume anything about *which* physical process is serving a given request either.

### Disposability

Processes should be **disposable**: able to be started or stopped at a moment's notice. This means minimizing startup time (so scaling up and recovering from crashes is fast) and shutting down gracefully when the process receives a `SIGTERM` — finishing in-flight requests, releasing held resources, and exiting cleanly, rather than being killed mid-request.

Disposability is the factor most directly tested by an orchestrator. Kubernetes routinely kills and recreates pods — during a rolling deploy, an autoscale-down event, or a node failure — and it does so by sending `SIGTERM`, waiting a grace period, then `SIGKILL`. An app that ignores `SIGTERM` or takes forty seconds to boot is fighting the platform on every single one of those events.

## The workflow (copy this)

Auditing an existing service against the twelve factors, or designing a new one from scratch, follows the same repeatable sequence:

```mermaid
flowchart TD
    A[Start: one service] --> B{Is all config in\nenvironment vars?}
    B -- No --> B1[Move secrets/URLs/flags\nout of code and config files]
    B -- Yes --> C{Are backing services\naddressed only by config?}
    C -- No --> C1[Replace hard-coded hosts\nwith config-driven URLs]
    C -- Yes --> D{Do processes keep\nany local state?}
    D -- Yes --> D1[Move session/cache/upload data\nto a backing service]
    D -- No --> E{Does the process handle\nSIGTERM gracefully\nand start up fast?}
    E -- No --> E1[Add graceful shutdown\nhandler; trim startup work]
    E -- Yes --> F[Service is disposable —\nready for an orchestrator]
    B1 --> B
    C1 --> C
    D1 --> D
    E1 --> E
```
**Each gate is a yes/no question you can answer by reading the code — no tooling required to start the audit.**

Concretely, for a real audit:

1. **Grep for hard-coded connection strings, API keys, or hostnames.** Anything that differs between your dev and prod environments and isn't read from `process.env` (or your language's equivalent) is a violation of the Config factor.
2. **Trace every write to local disk or in-process memory that's expected to survive a request.** File uploads saved to `./uploads/`, session data kept in an in-memory dict, a "cache" that's really just a local variable — all of these break Processes/statelessness and will cause bugs the moment you run more than one instance.
3. **Check what happens on `SIGTERM`.** Does the process have a signal handler at all? Does it stop accepting new connections, drain in-flight ones, then exit — or does it get killed mid-request?
4. **Diff your build artifact across environments.** If "deploying to staging" and "deploying to production" involve different build steps rather than the same artifact with different config, you've violated the build/release/run separation.

## Produce the artifact

A useful deliverable at this rung is a one-page **twelve-factor compliance table** for a service you own or are about to build — something you can literally paste into a design doc or PR description:

| Factor | Status | Evidence / gap |
|---|---|---|
| I. Codebase | ✅ | One repo, deployed to dev/stage/prod from the same history |
| II. Dependencies | ✅ | `package-lock.json` committed, no global installs assumed |
| III. Config | ⚠️ | DB URL is in env var; Stripe key is still in a checked-in `.env.example`-turned-real-file |
| IV. Backing services | ✅ | Postgres and Redis both addressed by config URL |
| V. Build, release, run | ✅ | CI produces one artifact; env-specific config injected at deploy |
| VI. Processes | ❌ | Upload handler writes to local `/tmp`, breaks with 2+ replicas |
| VII. Port binding | ✅ | App self-hosts HTTP server, no external web-server dependency |
| VIII. Concurrency | ✅ | Scales via replica count |
| IX. Disposability | ❌ | No SIGTERM handler; hard kill drops in-flight requests |
| X. Dev/prod parity | ⚠️ | Prod uses managed Postgres, dev uses SQLite — a real gap |
| XI. Logs | ✅ | Logs to stdout, collected by platform |
| XII. Admin processes | ✅ | Migrations run as a one-off job using the same image |

Filling this out for a real service (even a toy one) forces you to go find the actual evidence for each row rather than assume compliance — that's the useful part, not the table itself.

## Pitfalls

- **Treating twelve-factor as a Heroku-specific relic.** It was written by Heroku engineers and uses Heroku's vocabulary (dynos, etc.), but the ideas transferred wholesale into Kubernetes, ECS, and every other modern platform. Dismissing it as outdated PaaS folklore means missing that it's the design layer *underneath* those platforms.
- **Confusing "config in the environment" with "any environment variable is fine."** Twelve-factor doesn't say secrets belong in plaintext env vars forever — later rungs in this guide draw a sharper line between ordinary config (env vars are fine) and secrets (which need a dedicated store with access control, rotation, and audit logs). Treating a database password exactly like a feature-flag boolean is a common and costly misreading.
- **Stopping at "no state in the app" without defining state precisely.** A local in-memory cache that's just a performance optimization and can be safely lost on restart is different from a local file that holds data nothing else has. Teams sometimes over-apply this factor and refuse to cache anything locally, which is not what twelve-factor asks for — it asks that *durable* state not live only in one instance.
- **Skipping graceful shutdown because "it works in testing."** SIGTERM handling only visibly matters during a rolling deploy or a scale-down event under real traffic — exactly the conditions most local testing doesn't reproduce. A service that "has always worked fine" can be silently dropping requests on every deploy.
- **Assuming twelve-factor compliance is binary.** Real systems are partially compliant, as the table above shows. The value is in knowing *which* factor is violated and what breaks because of it, not in a pass/fail badge.

## Terms used

- **Backing service** — any network-accessible service the app consumes to do its work (database, cache, queue, third-party API), treated as an attached, swappable resource.
- **Build/release/run** — the three-stage pipeline twelve-factor mandates: build compiles code + dependencies into an artifact; release combines that artifact with environment-specific config; run executes the release in the target environment.
- **Config** — anything that varies between deploys of the same codebase (credentials, hostnames, flags); kept out of code and out of version control.
- **Disposability** — the property that a process can be started or stopped at a moment's notice, with fast startup and graceful shutdown on SIGTERM.
- **PaaS (platform-as-a-service)** — a hosting model (Heroku is the canonical example) where the platform manages the runtime environment and the app just deploys code; the context twelve-factor was originally written for.
- **Share-nothing process** — a process that holds no durable state locally and depends on nothing another process instance also depends on locally, making instances interchangeable.
- **SIGTERM** — the Unix signal an orchestrator sends to ask a process to shut down cleanly, as opposed to SIGKILL, which terminates it immediately with no chance to clean up.

## Going deeper

- The canonical source is the Twelve-Factor App methodology itself (12factor.net), authored by Heroku engineers, primarily Adam Wiggins — read the original short essays for each factor; they're each only a few paragraphs and are more precise than most secondary summaries, including this one.
- The next rung, "Statelessness and Cattle, Not Pets," expands specifically on Factor VI (Processes) and what "no local state" means in practice for session data, file uploads, and caching.
- The rung after that, "Externalized Config and Secrets," takes Factor III (Config) further and draws the line this lesson only gestures at — between ordinary config and secrets that need dedicated handling.
- "Containers and Orchestration" (rung 5) is where you'll see the mechanical enforcement of build/release/run, port binding, and disposability — a Dockerfile *is* a build/release boundary, and Kubernetes' pod lifecycle *is* a SIGTERM-based disposability contract.

## Check yourself

1. Why does the twelve-factor methodology insist on env vars for config specifically, rather than just saying "keep config editable per environment" and leaving the mechanism open?
2. A team says their app is stateless because "we don't use any global variables." Is that sufficient to satisfy the Processes factor? What else would you need to check?
3. What's the difference between a violation of the Config factor and a violation of the Backing Services factor — give an example of each.
4. Why is disposability (Factor IX) specifically the factor an orchestrator like Kubernetes tests on every single deploy, rather than, say, Codebase or Dependencies?

<details>
<summary>Answers</summary>

1. Env vars are language-agnostic, OS-level, and can't be accidentally committed to version control the way a config file living in the repo can be. The point isn't that env vars are the only *possible* mechanism, but that they're an unambiguous, universally supported one that makes "config lives outside the code" enforceable rather than just a convention people can quietly violate.
2. No — you'd also need to check for local disk writes (session files, uploads, caches persisted to `/tmp`), reliance on sticky sessions or in-memory data that only one instance has, and anything written to a local file that isn't purely disposable/re-derivable. "No global variables" only rules out one class of local state.
3. A Config violation: hard-coding a database hostname or an API key directly in source instead of reading it from the environment. A Backing Services violation: writing code that only works with *your specific local Postgres instance* — e.g., relying on a stored procedure or extension that a swapped-in managed Postgres wouldn't have — such that changing the connection string alone isn't enough to actually swap the resource.
4. Because every rolling deploy, scale-down, and node eviction event forces a live process to stop right now, without warning of exact timing chosen by the app. Codebase and Dependencies are checked once at build time; Disposability is exercised continuously, under real traffic, for as long as the service runs on an orchestrator.

</details>

## TL;DR

The Twelve-Factor App is a 2011 checklist — codebase, dependencies, config, backing services, build/release/run, processes, port binding, concurrency, disposability, dev/prod parity, logs, admin processes — that together define what it means for a service to be portable and disposable, independent of any particular container or orchestration technology. The factors that matter most on entry are Config (externalize anything that varies by environment), Backing Services (treat every dependency as a swappable, config-addressed attached resource), Processes (keep instances stateless and share-nothing), and Disposability (start fast, shut down gracefully on SIGTERM). Compliance isn't binary — audit a real service factor-by-factor, and expect partial credit, not a pass/fail badge.

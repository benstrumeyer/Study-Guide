# Externalized Config and Secrets
> One immutable build, many environments — because config lives outside the code, and secrets live somewhere even config can't reach.

**Tier:** 4/10 - Novice | **Lesson handle:** `externalized-config-and-secrets`

## Intuition

Picture a single compiled artifact — a container image, a jar, a binary — sitting in a registry. It has no idea whether it's about to run in staging or production, in us-east or eu-west, against a test database or the real one. It shouldn't need to know, and it shouldn't have to be rebuilt to find out.

That's the whole idea of this lesson. The build is dumb and portable. The environment it lands in tells it, at the moment it starts, who it's talking to and how. A database URL, a feature flag, a log level, an API key — none of that is baked into the image. It's handed over at runtime, the same way you'd hand a rental car driver a different destination address each trip without repainting the car.

The complication is that "config" is not one bucket. A log level and a database password are both technically config, but only one of them ruins your week if it leaks into a git history or a CI log. So this lesson splits into two related disciplines: getting *all* config out of the codebase (Factor III of twelve-factor), and then treating the dangerous subset of that config — secrets — with a stricter set of rules than the rest.

## What's actually happening

### Config out of the code, into the environment

"Config" here means anything that varies between deploys: database and backing-service credentials, hostnames, per-environment feature toggles, resource handles for third-party services. It explicitly does *not* mean internal application constants that never change between deploys (like the name of a route or the number of retries baked into an algorithm) — those can stay in code. The test the Twelve-Factor App proposes is: could you make this app's source code open source, right now, without leaking anything or coupling it to one environment? If not, whatever's blocking that is config, and it needs to move out.

Where it moves *to* is the important part. Twelve-factor is specific: config lives in environment variables — not in a checked-in config file with per-environment sections (`config/staging.yml`, `config/production.yml`), and not in a language-specific constants file. Two reasons drive this:

1. **Files get committed by accident.** A `config/production.yml` sitting in the repo is one careless `git add .` away from being public. Environment variables are never part of the codebase, so there's structurally nothing to leak from source control.
2. **Env vars are a language- and OS-agnostic mechanism.** Every runtime, every container orchestrator, every CI system knows how to set an environment variable. It's the one interface that doesn't care if your app is Go, Python, or Java.

This is why the container is such a natural fit for this factor (see the [Twelve-Factor App](./L02-twelve-factor-app.md) lesson and the docker guide's treatment of images): a container image is built once, and every environment injects a different set of env vars into the same image at `docker run` or at pod-creation time. Nothing about the image changes. Only what surrounds it changes.

A trap worth naming explicitly: grouping config into named "environments" like `dev`, `staging`, `production` inside the app itself (an internal `if env == 'production'` branching structure) reintroduces exactly the coupling twelve-factor is trying to remove — now the code has to know about every environment that will ever exist, and adding an environment means a code change. The alternative is that each config *value* is independent and orthogonal — a grid of live/deploy combinations, not a fixed enum the app has memorized.

### Why one build must run everywhere

This factor is inseparable from Factor V (build, release, run) and the immutable-infrastructure mindset covered later in the ladder: you build an artifact exactly once, and every environment runs *that same artifact* with different config injected at start time. If you rebuild the artifact per environment — even just to swap a database URL — you've broken the guarantee that what you tested in staging is bit-for-bit what's running in production. The whole point of a deploy pipeline is that promotion between environments is a config change, not a rebuild.

### Secrets are config's dangerous cousin

Environment variables solve "don't hardcode config in source," but they don't fully solve "don't leak this value." A plaintext env var is:

- visible to anything with process-inspection access on the host (`/proc/<pid>/environ` on Linux, for instance)
- often dumped wholesale into crash reports, `docker inspect` output, CI logs, or `env` debug commands
- frequently copy-pasted into `.env` files that *do* end up committed, because the discipline of "never commit this" is one keystroke away from failing
- static — if a database password leaks, someone has to hunt down every place that env var is set and rotate it manually, and there's no audit trail of who read it

This is why mature cloud-native systems draw a second, stricter line inside "config": ordinary config (a log level, a feature flag, a non-sensitive hostname) can live as a plain environment variable. Secrets — credentials, API keys, TLS private keys, signing keys — go into a **dedicated secrets store**: something like a managed secrets manager, a `Secret` object in Kubernetes (which is a real improvement over a raw env var but still base64, not encryption, unless backed by an external provider), or a purpose-built vault system. The distinguishing features of a real secrets store versus "yet another env var":

- **encryption at rest**, not just access control
- **fine-grained access policy** — which service, which identity, is allowed to read which secret
- **audit logging** — who/what fetched a secret and when
- **rotation support** — the store can hand out a new value without every consumer needing a redeploy, and can revoke a compromised value centrally
- **short-lived, dynamically issued credentials** in the more advanced setups (a database password minted per-lease and auto-expired), rather than one static password that lives forever

The practical pattern is: the application still receives most config as environment variables at startup, exactly per twelve-factor. But for secrets specifically, the "value" injected might not be the secret itself — it might be a reference (a path, an ARN, a secret name) that the app or its sidecar resolves against the secrets store at startup, or the orchestrator mounts the resolved secret as a file/env var from the store rather than from a plaintext manifest. Either way, the secret's *source of truth* is the vault, not a YAML file or a Dockerfile `ENV` line, and it is never committed to source control in the clear.

> **Common misconception:** "I put my database password in an environment variable instead of hardcoding it, so I've solved secrets management." Getting a secret out of source code is necessary but not sufficient. A plaintext env var is still a static, unencrypted, unaudited, unrotatable value — it has just moved from one insecure location (the repo) to another (the process environment / orchestrator manifest). Real secrets management adds encryption, access control, audit trail, and rotation on top of "not in the codebase."

### Where this fits in the bigger picture

Externalized config is what makes statelessness (the previous lesson) and horizontal scaling (a later lesson) possible in practice: every replica of a service is running the identical image, and the only thing that could make two replicas behave differently — configuration — is supplied uniformly by the environment, not baked in per-instance. It's also a prerequisite for the immutable-infrastructure pattern later in the ladder: you can only "replace the instance instead of patching it" if the instance never held any config that would be lost by replacing it.

## The workflow (copy this)

A practical sequence for auditing and externalizing config in an existing service:

```mermaid
flowchart TD
    A[Find a hardcoded value:<br/>URL, credential, flag, timeout] --> B{Does it change<br/>between deploys/environments?}
    B -- No, it's a true constant --> C[Leave it in code]
    B -- Yes, it's config --> D{Is it a secret?<br/>credential, key, token}
    D -- No --> E[Move to environment variable,<br/>injected by orchestrator/CI]
    D -- Yes --> F[Move to secrets store,<br/>reference-injected or mounted at runtime]
    E --> G[Remove any per-environment<br/>config file from the repo]
    F --> H[Add access policy + rotation plan]
    G --> I[Verify: same image/build runs in<br/>every environment, only env differs]
    H --> I
```
**One caption: constants stay in code; everything else leaves, and secrets leave through a stricter door.**

Step by step:

1. **Grep the codebase for suspicious literals** — hostnames, `postgres://`, API key patterns, hardcoded ports, anything that looks like `if environment == "prod"`.
2. **Classify each hit**: true constant (stays), ordinary config (env var), or secret (dedicated store).
3. **Delete environment-specific config files** from the repo (`config/production.json`, etc.) — replace with a single template documenting *which* env vars the app expects, with placeholder/example values only.
4. **Wire the orchestrator or CI/CD pipeline to inject config** at deploy time — Kubernetes `ConfigMap`s and env var declarations in a pod spec, a platform's dashboard-set env vars, or CI-injected variables for build/test stages.
5. **Route anything sensitive through the secrets store** instead of a `ConfigMap`/plain env var — reference by name/path, not by value, in anything that gets committed.
6. **Confirm portability**: the same built artifact should be deployable to a second environment by changing only the injected config, with zero code or image changes.

## Produce the artifact

Take one real (or realistic) service you know and produce a short **config inventory**: a table listing every piece of environment-varying data it needs, split into two columns — "Ordinary config (env var)" and "Secret (vault-managed)." For each secret row, note what a leak of that value would let an attacker do. This single artifact usually exposes at least one item people default to underclassifying (a "just an internal API key, not a big deal" that actually grants broad access).

## Pitfalls

- **Treating `.env` files as the finish line.** A `.env` file is a convenience for local development, not a config-delivery mechanism for real environments — and it is exactly the kind of file that gets committed by accident. If `.env` is in the repo, it belongs in `.gitignore`, and production should never source config from a checked-in file at all.
- **Sensitive values in `ConfigMap`s.** Kubernetes `ConfigMap`s are not encrypted and not access-restricted the way `Secret`s are (and even native `Secret`s are only base64-encoded at rest unless a real encryption provider is configured) — a credential in a `ConfigMap` is a credential in plaintext, full stop.
- **Baking config into the image at build time.** If a build step burns a production database URL into the image so it "just works," you've lost the one-build-many-environments property and now need a rebuild per environment — silently reintroducing the exact coupling this factor exists to prevent.
- **Logging the environment wholesale.** Debug logging that dumps `process.env` or an equivalent is a fast way to leak every secret an app holds into a log aggregator that a much wider set of people can read than were ever meant to see the secret.
- **No rotation plan.** Externalizing a secret into a vault and then never rotating it gets you audit logs and access control, but still leaves a static credential that, once compromised, stays valid until someone manually notices and acts.
- **Config drift between environments.** Externalizing config solves "don't hardcode," but if staging and production env vars silently diverge in structure (staging has a var production doesn't), you've lost the guarantee that what you tested is what you're running — the values should differ, not the *shape* of the config.

## Terms used

- **Twelve-Factor App**: a methodology (see prior lesson) of thirteen — historically twelve — principles for building portable, stateless, cloud-native services; Factor III specifically is "Config."
- **Environment variable**: a key-value pair set in a process's runtime environment, readable by the running application, external to its source code.
- **Secrets store / vault**: a dedicated system for storing, encrypting, access-controlling, auditing, and rotating sensitive values (credentials, keys, tokens) — distinct from general-purpose config storage.
- **ConfigMap / Secret (Kubernetes)**: Kubernetes objects for injecting configuration and sensitive values respectively into pods; `Secret`s get somewhat stricter default handling but are not automatically encrypted at rest without additional configuration.
- **Build, release, run**: the twelve-factor discipline of strictly separating the build stage (compile artifact), release stage (combine artifact + config), and run stage (execute in an environment) — config only enters at the release stage, never the build stage.
- **Rotation**: replacing a credential's value on a schedule or on demand (e.g., after suspected compromise) without requiring every consumer to be manually reconfigured.
- **Config drift**: unintended divergence in configuration (or its structure) between environments that are supposed to be otherwise identical.

## Going deeper

- Read the "Config" factor (Factor III) directly from the canonical [Twelve-Factor App](https://12factor.net/config) source — it's short and makes the source-code-openness test explicit.
- Compare how your current platform (Kubernetes, a PaaS, a serverless platform) separates its config-injection mechanism from its secrets mechanism — most cloud-native platforms deliberately offer two different primitives for exactly the reason covered in this lesson.
- Look at how a secrets store issues *dynamic* credentials (short-lived, auto-expiring) for a backing service like a database, versus a *static* credential you rotate by hand — this is the frontier beyond "just don't hardcode it," and it previews the CNCF landscape lesson's map of dedicated secrets-management projects.

## Check yourself

1. Why does twelve-factor insist config live in environment variables rather than in checked-in, per-environment config files?
2. What test can you apply to decide whether a given value is "config" or a true application constant?
3. Name two things a real secrets store gives you that a plaintext environment variable does not.
4. Why does baking a production URL into the image at build time break the cloud-native model, even if the app still technically "works"?
5. What's wrong with putting a database password into a Kubernetes `ConfigMap` instead of a `Secret` (or better, a vault)?

<details>
<summary>Answers</summary>

1. Config files get committed to source control by accident, coupling the app to specific environments and risking leaks; env vars are external to the codebase by construction and work uniformly across every language and platform.
2. Ask whether the value would need to change if you open-sourced the app's code right now, or whether it varies between deploys/environments — if yes, it's config; a value that's identical across every deploy is a constant.
3. Any two of: encryption at rest, fine-grained access policy, audit logging, rotation support, dynamically-issued short-lived credentials.
4. It ties one build to one environment, forcing a rebuild per environment and breaking the guarantee that the exact artifact tested in staging is what runs in production.
5. `ConfigMap`s are not encrypted or access-restricted the way secrets stores are — a password there sits in plaintext, readable by anything with access to the ConfigMap, with no audit trail and no rotation support.

</details>

## TL;DR

Every value that varies between deploys is config, and config leaves the codebase and lives in the environment — one build, injected differently per environment, never rebuilt per environment. Secrets are config's dangerous subset: they need more than "out of the code," they need a dedicated store with encryption, access control, audit logging, and rotation, because a plaintext env var is still a static, leakable liability even once it's out of source control.

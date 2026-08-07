# Local/prod parity & fast feedback
> The inner loop is the loop that runs a hundred times a day — shrink it and reproduce prod inside it, and "works on my machine" stops being a punchline.

**Tier:** 5/10 - Local/prod parity & fast feedback | **Lesson handle:** `local-prod-parity-fast-feedback`

## Intuition

Every engineer runs two loops. The **inner loop** is the one that happens on their own machine, dozens of times a day: change code, see the effect, change code again. The **outer loop** is the one that happens off their machine, usually a handful of times a day: push, wait for CI, wait for deploy, wait for a teammate or a staging environment to tell you whether it actually worked.

The inner loop is where almost all the thinking happens. It's also where most platforms quietly fail engineers, in one of two opposite ways:

- The inner loop is **slow** — a local build takes four minutes, so every edit-check cycle costs four minutes of attention, and engineers start batching changes to amortize the wait, which makes debugging harder, which makes them batch more.
- The inner loop **lies** — it's fast, but it doesn't tell the truth about production. Different database, different config, no auth layer, no rate limiting, no real network topology. So the code "works" locally and then breaks in staging, or worse, in prod, and the engineer has to re-diagnose the same bug in an environment where iteration is ten times slower.

Both failures push work into the outer loop, where a fix-verify cycle costs minutes or hours instead of seconds. This lesson is about collapsing that gap: making the inner loop fast enough that engineers actually stay in it, and faithful enough that staying in it isn't a bet against reality.

Local/prod parity and fast feedback are two sides of one coin. Parity without speed just gives you a slow, accurate simulator nobody wants to run. Speed without parity gives you a fast simulator that's wrong. You need both, and — this is the part platform teams get backwards — you don't get both by maximizing either one. You get both by being deliberate about which parts of prod actually need to be faithfully reproduced locally, and shrinking everything else ruthlessly.

## What's actually happening

**"Works on my machine" is a parity bug, not a people problem.** When a manager hears that phrase, the instinct is to blame the engineer for not testing carefully enough. But the actual root cause is almost always that the local environment and the production environment disagree about something load-bearing — a database version, an environment variable, a feature flag, a piece of middleware, an OS-level dependency — and the engineer had no way to know that from inside their own loop. The fix isn't more diligence. It's removing the disagreement.

**Parity has degrees — you don't need bit-for-bit prod on a laptop.** Nobody is proposing engineers run the exact production Kubernetes cluster on a MacBook. Full replication is neither possible nor desirable — it would be slow, expensive, and impossible to keep in sync with real infra changes. What you actually want is *behavioral* parity on the things that break code: same language/runtime versions, same schema and roughly-representative data shapes, same critical config semantics (auth on, feature flags matching, rate limits present even if loosened), same service boundaries (even if the services are lightweight local stand-ins). Things like exact hardware, real user traffic volume, and full-scale data don't need to match — those are outer-loop and load-testing concerns, not inner-loop concerns.

**The four things that most commonly drift between local and prod:**
- *Dependency versions* — local uses whatever's on the engineer's machine, prod uses a pinned/containerized version, and there's a subtle behavior difference between them.
- *Configuration and secrets* — local runs with debug flags on, auth stubbed out, or feature flags in a different state than prod, so a whole class of prod-only bugs never gets exercised locally.
- *Data shape* — local runs against an empty or hand-seeded database, prod has years of edge-case data (nulls where you didn't expect them, records in weird states), so queries and code paths that assume clean data pass locally and fail in prod.
- *Topology* — locally a service calls a function in the same process; in prod it calls over the network with real latency, timeouts, and partial failure. Code that never has to handle a timeout locally will not handle one gracefully in prod.

**Fast feedback is a latency budget, and every layer of the loop spends from it.** Compile time, test time, container startup time, the time to see a log line — they all stack. The platform's job is treating that stack as a single budget to protect, not a set of independent tools to each optimize in isolation. A common mistake: optimizing test suite speed while ignoring a slow local container startup that dominates the actual wall-clock loop.

**Reproducibility beats realism when they trade off.** A local environment that's slightly less realistic but perfectly reproducible (same seed data every time, deterministic service versions) is usually more valuable than one that's more realistic but flaky or non-deterministic. Flakiness in the inner loop is worse than in CI, because engineers hit it dozens of times a day and it corrodes trust in the loop itself — they start re-running things "just in case," which is its own tax (see Lesson 1).

**Containers and IaC narrowed this gap, but didn't close it, and can widen it if used carelessly.** Docker Compose or devcontainers can bring dependency and topology parity to a laptop that used to be impossible. But container-based local dev can also *reintroduce* the slow-inner-loop problem if every edit requires a full rebuild — trading "wrong but fast" for "right but slow." The platform work here is specifically about live-reload volumes, layer caching, and incremental builds inside the container setup — not just "we containerized it, done."

> **Common misconception:** "Local/prod parity" means making local look exactly like prod. It doesn't — it means making local agree with prod on the things that actually cause bugs, while staying deliberately different (faster, smaller, more debuggable) on everything else. Perfect replication is a non-goal; it's slower to build, slower to run, and constantly out of date with real infra changes.

```mermaid
flowchart TD
    A[Engineer edits code] --> B{Local env matches<br/>prod on load-bearing<br/>dimensions?}
    B -- No --> C[Bug ships past local testing]
    C --> D[Caught in staging/CI<br/>or worse, in prod]
    D --> E[Re-diagnose in a slow,<br/>less-debuggable environment]
    E --> F[Minutes-to-hours feedback cycle]
    B -- Yes --> G{Local loop is fast?<br/>edit to signal in seconds}
    G -- No --> H[Engineers batch changes<br/>to amortize wait]
    H --> I[Harder to isolate cause<br/>when something breaks]
    G -- Yes --> J[Edit, see real signal,<br/>fix, repeat — in seconds]
    J --> K[Bugs caught before<br/>they leave the laptop]
```
**Takeaway: parity without speed and speed without parity both push failure detection into the slow, expensive outer loop — you need to win on both axes at once.**

## The workflow (copy this)

This is how a platform team actually builds and rolls out local/prod parity for a service, in order:

1. **Inventory what actually causes local/prod divergence today.** Don't guess — pull the last few months of "worked locally, broke in staging/prod" incidents or postmortems. Categorize each by which of the four drift sources caused it (dependency version, config/secrets, data shape, topology). This tells you where to spend effort; don't build parity for things that have never actually bitten anyone.

2. **Define the parity contract, explicitly, per dimension.** For each dimension (runtime version, config, data, topology), write down what "matching" means and what's allowed to differ. Example: "runtime version: identical, enforced by the same lockfile/container base image used in prod. Data: schema-identical, seeded with a scrubbed representative sample, not identical rows. Topology: downstream services run as lightweight local containers or record/replay stubs, not live network calls to real prod dependencies." Write this down — it's the thing engineers will eventually distrust or trust the local environment against.

3. **Instrument the loop for latency before you touch parity.** Time the current inner loop end to end: edit → build → start → first meaningful feedback (test result, page load, log line). You need this baseline or you can't tell later whether your parity work made things slower.

4. **Bring config and secrets into agreement first — it's the cheapest fix with the highest bug yield.** Standardize on one mechanism (e.g., a local `.env` sourced from the same schema/validation as prod config, feature flags defaulting to prod-like state unless explicitly overridden). This alone eliminates a large share of "worked locally" bugs for very little engineering cost.

5. **Bring dependency/runtime versions into agreement via the same artifact prod uses.** Prefer devcontainers, Docker Compose, or Nix over "install this version yourself and hope" instructions — a human-followed setup doc drifts the moment someone updates their machine. The goal is that the *thing that defines the version* is shared, not duplicated.

6. **Solve topology with lightweight local stand-ins, not full replicas.** Downstream services get either: a real lightweight containerized instance (if cheap to run), a record/replay proxy against captured prod traffic, or a maintained fake/mock with a contract test keeping it honest. Never leave this as "just point at the real staging service" — that reintroduces network flakiness and a shared-mutable-state problem into everyone's inner loop.

7. **Solve data shape with a scrubbed, representative seed — not empty, not real prod data.** A nightly or on-demand job that samples and anonymizes a representative slice of prod data (respecting privacy/compliance constraints) beats both an empty local DB (misses edge cases) and raw prod data (compliance risk, and it's usually far too large to be fast).

8. **Attack loop latency directly: caching, incremental builds, hot reload.** Layer-cache container builds, use incremental compilers, wire up file-watching hot reload wherever the language/framework supports it. The target is measured in seconds, not minutes, for the common edit-test cycle.

9. **Make drift observable, not just prevented.** Even with all of the above, drift creeps back in. Add a lightweight check (a CI job, a scheduled diff) that flags when the local environment definition (container image, config schema, seed data version) has fallen behind the prod equivalent, so it gets caught in days, not discovered six months later via a mystery bug.

10. **Roll out with a pilot team, measure the loop-time delta, then template it (feeds into Lesson 4).** Once proven, the environment definition becomes part of the standard service scaffold so every *new* service starts with parity and speed already solved, instead of every team re-inventing this.

## Produce the artifact

Write a **Local Dev Parity Contract** for one real (or representative) service. This is a one-to-two-page document plus a runnable environment definition. Include:

1. **Drift inventory** — 3-5 real or plausible "worked locally, broke elsewhere" scenarios for this service, each tagged with its drift source (dependency, config, data, topology).
2. **The parity contract table** — for each of the four dimensions, state what matches prod exactly, what's intentionally simplified, and why.
3. **The loop-latency budget** — current (or estimated) time for edit → feedback, broken down by stage (build, start, test/observe), with a target number for each stage.
4. **The environment definition** — a real `docker-compose.yml`, devcontainer config, or equivalent for the service, wiring up its local stand-ins for downstream dependencies and its seed data source.
5. **The drift-detection mechanism** — how you'll know, going forward, when local silently stops matching prod (a specific CI check or scheduled job, not "we'll remember to check").

Keep it concrete and service-specific rather than a generic policy document — a platform artifact that nobody can point at a real service and follow isn't yet doing its job.

## Pitfalls

- **Chasing 100% parity.** Trying to replicate prod's exact scale, exact hardware, and exact traffic patterns locally is a project that never finishes and produces an environment too heavy to actually use as an inner loop. Parity is for *behavior*, not for *scale*.
- **Optimizing test speed while ignoring container startup time (or vice versa).** Engineers experience the whole loop, not any one stage of it. A blazing-fast test suite behind a three-minute container cold start is still a three-minute loop.
- **Pointing local at live shared staging/prod dependencies "to save effort."** This looks like parity but actually reintroduces the outer loop's problems (network flakiness, shared mutable state, another team's outage becoming your blocker) into what was supposed to be the fast, private loop.
- **Seeding local data from raw prod exports.** Beyond the privacy/compliance exposure, raw prod data is usually far larger than needed, which makes the local environment slow to set up and slow to query — the opposite of the goal. Scrub and sample instead.
- **Treating the environment definition as documentation instead of as code.** A setup doc that says "install postgres 14, run these three commands" drifts the moment anyone's local install changes. A `docker-compose.yml` pinned to the same image tag prod uses can't drift the same way.
- **Building parity once and never re-checking it.** Prod config, schema, and dependency versions change continuously; a local environment definition that isn't actively monitored for drift will quietly stop matching within a quarter, and nobody notices until a bug surfaces.
- **Solving this per-team instead of feeding it into the standard service template.** If every team re-derives its own local/prod parity setup, you get ten different levels of quality and ten different sets of gaps. This work should graduate into the golden-path service template (Lesson 4) so new services inherit it for free.

## Terms used

- **Inner loop** — the fast, local, private edit-run-observe cycle an engineer runs many times per work session.
- **Outer loop** — the slower, shared cycle involving CI, deploy, and staging/prod environments, typically run a handful of times a day.
- **Local/prod parity** — the degree to which a local development environment behaves like production on the dimensions that matter for catching bugs (not necessarily on scale or hardware).
- **Drift** — the gradual, usually silent divergence between what local claims to represent and what prod actually is.
- **Devcontainer** — a containerized development environment definition (used by tools like VS Code's Dev Containers) that pins the exact runtime/tooling an engineer's editor runs against.
- **Record/replay** — a technique for stubbing a downstream dependency by capturing real traffic once and replaying it locally, giving realistic responses without a live network call.
- **Seed data** — a representative, typically scrubbed dataset loaded into a local database so the environment isn't empty and isn't raw production data.
- **Hot reload / live reload** — automatically applying code changes to a running process without a full restart, cutting edit-to-feedback time.
- **Contract test** — a test that verifies a mock or stand-in service still behaves consistently with the real service it's standing in for, so the fake doesn't quietly drift from reality.

## Going deeper

- *Team Topologies* (Skelton & Pais) frames the platform team's job as reducing cognitive load for stream-aligned teams — a slow or untrustworthy inner loop is exactly the kind of extraneous cognitive load the book argues a platform exists to remove.
- The DORA research program's four keys (covered fully in Lesson 9) include **lead time for changes** — the time from code committed to code running in production. A slow or unfaithful inner loop is one of the largest, most fixable contributors to long lead time, because it pushes bug discovery later in the pipeline where every fix costs a full outer-loop round trip.
- Container tooling (Docker Compose, devcontainers) and infrastructure-as-code are the concrete mechanisms most teams reach for to implement the parity contract described here — they turn "install these things yourself" into a single shared, versioned artifact.
- This lesson's environment definition is a direct input to Lesson 4's service template: a new service scaffolded from the golden path should get a working local/prod parity setup on day one, not as a follow-up task.

## Check yourself

1. Why is "chasing 100% local/prod parity" the wrong goal, even though "works on my machine" bugs are a real, costly problem?
2. Name the four common sources of local/prod drift. For each, name a concrete fix mentioned in this lesson.
3. Why is reproducibility often more valuable than realism when the two are in tension?
4. A team containerizes their local dev environment for perfect dependency parity, but every code edit now requires a full container rebuild taking 90 seconds. Did they solve the problem described in this lesson? Why or why not?
5. Why does seeding local databases from raw, unscrubbed prod exports fail on two separate axes?

<details><summary>Answers</summary>

1. Full parity means matching prod on scale, hardware, and traffic too — that's a never-finished project that produces an environment too heavy to use as a fast inner loop. What actually causes "works on my machine" bugs is disagreement on *behavioral* dimensions (dependency versions, config, data shape, topology) — those are what need to match; scale and hardware don't.
2. Dependency/runtime versions (fix: pin to the same container/lockfile artifact prod uses), configuration and secrets (fix: source local config from the same schema, default flags to prod-like state), data shape (fix: scrubbed, representative seed data, not empty or raw), topology (fix: lightweight local stand-ins, containerized deps, or record/replay — not live calls to shared staging).
3. A less realistic but perfectly reproducible environment gives the same result every time, so engineers can trust a failure means their code is wrong. A more realistic but flaky environment produces false signals, and engineers start re-running things "just in case" — which erodes trust in the loop and adds its own friction tax.
4. No — they solved parity but broke speed. The inner loop is now slow again, just for a different reason (rebuild time instead of environment mismatch). Both parity and speed have to hold simultaneously; trading one for the other just moves the failure to the other axis. The fix is layer caching / incremental builds / live-reload volumes inside the container setup, not skipping containers.
5. It's a compliance/privacy risk (real user data now lives on every engineer's laptop), and it's usually far larger than needed, which slows down the exact loop the parity work was supposed to speed up.

</details>

## TL;DR

- The inner loop (local, private, run many times a day) is where most engineering thinking happens; the outer loop (CI, staging, prod) is slower and shared. Bugs caught in the outer loop cost far more than bugs caught in the inner loop.
- "Works on my machine" is a parity bug, not a diligence failure — the local and prod environments disagreed on something load-bearing and the engineer had no way to know.
- Parity should be *behavioral*, not total: match runtime versions, config semantics, representative data shape, and service topology; don't try to match scale, hardware, or real traffic volume.
- The four common drift sources: dependency/runtime versions, config and secrets, data shape, service topology.
- Fast feedback is a shared latency budget — build time, startup time, and test time all stack into one experienced loop; optimizing one stage while ignoring another doesn't fix the loop.
- Reproducibility beats realism when they conflict — a deterministic environment engineers can trust is worth more than a "more realistic" one that's flaky.
- Containers/devcontainers/IaC solve dependency and topology parity but can reintroduce slowness if builds aren't incremental and cached — parity work isn't done just because it's containerized.
- Build the parity contract once per service, then feed it into the standard service template (Lesson 4) so new services inherit it instead of every team re-solving it.
- Detect drift continuously (a CI check or scheduled diff), because prod changes constantly and an unmonitored local environment definition goes stale within months.

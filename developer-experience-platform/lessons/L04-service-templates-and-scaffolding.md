# Service templates & scaffolding
> Standardized templates turn "spin up a new service" from a week of cargo-culting into a five-minute, batteries-included generator run.

**Tier:** 4/10 - Service templates & scaffolding | **Lesson handle:** `service-templates-and-scaffolding`

## Intuition

Picture the last time you started a genuinely new service at a company that had no template for it. You probably opened the most recently-created sibling repo, copied it wholesale, and started deleting the parts that didn't apply. You inherited its CI config (half of which you don't understand), its logging setup (which may already be one version behind the house standard), its Dockerfile (copied from a service with different runtime needs), and at least one commented-out block nobody had the nerve to delete. Three weeks later you discover your new service never wired up the tracing exporter, because the repo you copied from predates when tracing became mandatory.

This is "clone-and-pray" scaffolding, and almost every engineering org does it by default because it's the path of least resistance for the individual engineer in the moment. It works, technically. It also means every service is a slightly different snapshot of "however CI/logging/auth looked on the day it was cloned," and the drift compounds. Five years in, an org can have forty services with forty subtly different health-check implementations, and no one can tell you which ones are correct.

A service template is the fix: a maintained, versioned, opinionated starting point that a new service is generated *from*, not copied *out of* an ancestor. Run the generator, answer a handful of questions (service name, owning team, does it need a database), and you get a repository that already builds, already deploys, already has the health check, the structured logger, the standard CI pipeline, the on-call runbook stub, and the dashboards wired up — before a single line of business logic exists. This lesson is about that generator: what it should produce, how it stays current instead of rotting like clone-and-pray, and where the real difficulty hides (hint: it's not the day-one generation, it's day 400).

## What's actually happening

Lesson 2 established the paved-road mindset: the platform's job is to make the right thing the easy thing. A service template is the paved road's most concrete artifact — literally the pavement a new service drives out onto. And Lesson 3 covered self-service infrastructure requests; scaffolding is the sibling capability that turns a self-service "give me a Postgres instance" click into a self-service "give me an entire production-ready service" click.

Underneath the friendly generator UX, three separable things are happening, and conflating them is where teams get into trouble:

**1. Code generation.** A template engine takes a set of parameters (service name, language, "has a database?", "is this a background worker or an HTTP API?") and stamps out a repository from a parameterized skeleton. This is the visible part — `cookiecutter`, `yeoman`, Backstage's own scaffolder actions, or a homegrown script that does `git clone` + find-and-replace. It is also the least interesting part, because generating files is easy; the value is entirely in *what's in the skeleton*.

**2. Batteries included.** The skeleton encodes every decision the org has already made so individual engineers don't remake it: which logging library and log format, how secrets get injected, what the standard health-check and readiness-probe endpoints look like, how the service authenticates to other internal services, what the default resource limits are, which CI pipeline template it inherits (this is where Lesson 6, CI/CD as a product, plugs in directly), and which dashboards and alerts exist from minute one. A team that generates a new service and gets zero dashboards has, in an incident three months later, a service nobody can see into — because "add monitoring" quietly fell off the backlog forever. Batteries-included means the service is *observable and on-call-ready before it has users*, not after an incident forces the issue.

**3. Registration, not just generation.** The step people forget: a newly scaffolded service needs to be *known* to everything else — registered in the service catalog (Lesson 8's internal developer portal), assigned an owning team, wired into whatever on-call/paging system exists, given a repo in the right place with the right branch protections, and added to the config that says "these are all our production services" (which security scanners, cost dashboards, and compliance audits all depend on). A generator that produces working code but never registers the service has created an orphan — technically deployed, invisible to the systems that assume a complete catalog. This is the single most common gap between a demo-quality scaffolding tool and a production one.

The harder problem — the one that separates a template that's useful on day one from a template that's still useful on day 400 — is drift and updates. A generator is a snapshot at generation time. The moment it's run, the resulting repo starts diverging from the template as the template itself improves (a new logging field gets added house-wide, the CI pipeline gets a new required stage, a CVE forces a base-image bump). Without a mechanism to propagate template updates *into* already-generated repos, you've just relocated clone-and-pray one layer up: instead of forty services with forty ad hoc snapshots of "whatever a senior engineer remembered to include," you have forty services with forty snapshots of "whatever the template looked like on their birthday." Better — because the birthday snapshot is at least internally consistent and complete — but still drifting.

The mainstream answer is treating the template like a dependency the generated repo pulls in, not a one-time stamp. Concretely this looks like: the template lives in its own versioned repo; generated services record which template version they were created from (often in a manifest file); and a scheduled job or CLI command (`cookiecutter` supports this pattern, as do most from-scratch platform tools) can replay the diff between template versions against each generated repo, opening a pull request with the update for a human to review and merge. This turns "keep 40 services current" from a manual, all-at-once migration project into a rolling, mostly-automated PR flow with human review as the safety valve — the same shape as a dependency-bot PR, applied to the scaffold itself rather than to a package.json entry.

```mermaid
flowchart TD
    A[Engineer requests new service] --> B{Which template?}
    B -->|HTTP API| C[Generate from api-template vN]
    B -->|Background worker| D[Generate from worker-template vN]
    B -->|Scheduled job| E[Generate from cron-template vN]
    C --> F[Repo created: CI, logging, health checks, dashboards]
    D --> F
    E --> F
    F --> G[Auto-register in service catalog]
    G --> H[First deploy — already production-ready]
    H --> I{Template updates later?}
    I -->|Yes| J[Update PR opened against generated repo]
    J --> K[Human reviews & merges]
    I -->|No changes upstream| L[Repo stays as-is]
```
**Generation is the easy 20%; registration and staying current as the template evolves is the hard 80%.**

> **Common misconception:** "We built a generator, so scaffolding is solved." Generation solves day one. The actual measure of a scaffolding system's health is how many already-generated services are still within a version or two of the current template a year later — not how fast `create-service` runs on day one. A generator with no update mechanism is a slightly nicer clone-and-pray.

## The workflow (copy this)

This is the sequence for standing up a service-template system, whether you're bootstrapping the first template or maturing an ad hoc one:

1. **Find the copy-paste pattern before you templatize it.** Look at the last 3-5 services actually created. What did engineers copy from each other? What did they forget and have to retrofit later (usually: monitoring, an on-call runbook, correct resource limits)? Templatize the pattern that's already emerging, don't invent an idealized one from a whiteboard.
2. **Pick your template axis: by shape, not by team.** Templates should split along technical shape — "HTTP API," "async worker," "scheduled batch job," "frontend app" — not by team or project. A team-specific template calcifies one team's current opinions into permanent scaffolding and doesn't generalize. Aim for 2-5 templates covering the org's real shapes; more than that and you're maintaining a template sprawl instead of a paved road.
3. **Batteries list, written down and agreed on.** Before writing generator code, write the checklist of what "production-ready" means at this org: logging format, health/readiness endpoints, secrets injection method, CI pipeline stage, resource requests/limits, ownership metadata, dashboard/alert baseline, README with a runbook stub. This list is a cross-team artifact — get it signed off, because it's what "batteries included" is actually promising.
4. **Build the generator on a tool that supports templated variables, not a bespoke find-and-replace script.** `cookiecutter`, Backstage's scaffolder (`scaffolder-backend` with `fetch:template` actions), or `yeoman` all handle parameter substitution, conditional file inclusion (e.g., only add a `Dockerfile.worker` if the answer to "is this a worker" was yes), and post-generation hooks. A bespoke sed script works until someone needs a conditional, then it doesn't.
5. **Make registration a generator step, not a separate manual task.** The last step of the generator should call the catalog's registration API (Lesson 8) automatically — owning team, repo link, on-call rotation, service tier. If registration is a "please also remember to..." bullet in a README, it will be skipped under deadline pressure.
6. **Version the template and stamp the version into every generated repo.** A manifest file (`.template-version` or similar) in the generated repo, recording which template and which version produced it. This is the only way you'll later know which of your forty services are stale.
7. **Build (or adopt) the update-propagation path before you have more than a handful of generated repos.** Even a manual "cookiecutter --replay + diff + open a PR" script beats nothing. Do this early — retrofitting update propagation onto fifty already-drifted repos is a much bigger project than building it when there are three.
8. **Pilot with one real team, then open it up.** Have one team generate their next real service from the template, not a toy example. Fix what's annoying. Only then advertise it org-wide via the golden-path docs (Lesson 7).

## Produce the artifact

Write the **batteries-included checklist** for one service template you'd actually stand up (pick a real or realistic shape: "internal HTTP API," "Kafka consumer worker," whatever fits your context). This is the artifact from step 3 above — the thing a template is actually promising to deliver — made concrete enough that someone could review it and say "yes, that's what production-ready means here" or push back on an item.

Format:

```
Template name: <e.g., "internal-http-api">
Generated for: <shape of service this covers>

Included by default:
- [ ] Language/framework baseline: ...
- [ ] Logging: format, destination, correlation-ID wiring
- [ ] Health check + readiness probe endpoints
- [ ] Secrets injection method
- [ ] CI pipeline: which stages, which gates
- [ ] Default resource requests/limits
- [ ] Ownership metadata (team, on-call rotation)
- [ ] Dashboard + alert baseline
- [ ] README with runbook stub
- [ ] Auto-registration in service catalog

Explicitly NOT included (and why):
- <e.g., "database provisioning — pulled in via self-service infra request, not baked into every template">

Update mechanism:
- How will a template change (e.g., new required log field) reach already-generated repos?
```

Fill in every checkbox with something specific to your actual (or realistic hypothetical) stack — not "standard logging," but "structured JSON to stdout, `service`/`env`/`trace_id` fields required." The point of the exercise is forcing the vague phrase "production-ready" into an artifact concrete enough to be wrong about, reviewed, and enforced.

## Pitfalls

- **Templatizing before you have repeat demand.** If only one service of a given shape exists, you don't have a pattern yet, you have one example. Building a generalized template off a single instance produces speculative abstraction (see the guide-agnostic "no flexibility that wasn't requested" principle) — wait for the second or third real instance.
- **No update path, so the template is a one-time snapshot generator.** Covered above, but worth repeating as the single most common failure: teams build the generator, ship it, and declare victory, and eighteen months later every generated repo has quietly diverged in a different direction.
- **Team-specific templates instead of shape-specific ones.** A template named after a team ("payments-team-template") encodes that team's current preferences as permanent scaffolding, doesn't transfer when other teams need the same shape, and creates a maintenance silo.
- **Skipping registration, leaving orphan services.** A service that deploys fine but was never registered in the catalog is invisible to ownership audits, security scanners, and cost attribution — it exists in production and nowhere else. This usually surfaces during an incident, when nobody can find who owns the thing that's paging.
- **Over-parameterizing the generator.** Twenty prompts at generation time ("choose your log level default," "choose your retry backoff strategy") is friction reintroduced at the front door — the same friction Lesson 1 named as a tax. Most decisions should be defaults baked into the template, not questions; only ask what genuinely varies (service name, owning team, does it need a database).
- **Mistaking "we have a generator" for "we have a platform."** Scaffolding is one capability among the ten in this guide. A generator with no golden-path docs (Lesson 7) explaining when to use which template, and no portal entry (Lesson 8) making it discoverable, will be used by the three engineers who already knew it existed and ignored by everyone else who defaults back to clone-and-pray.
- **Treating the template as read-only for consumers.** A generated repo shouldn't be a locked black box — engineers need to be able to diverge from the template where their service genuinely needs to (that's the "paved road, not cage" principle from Lesson 2). The update mechanism should propose changes as a reviewable PR, not force-push over local modifications.

## Terms used

- **Scaffolding** — Generating a new codebase's initial file structure and configuration from a template, rather than writing it by hand or copying an existing repo.
- **Batteries included** — A generated service arrives with the operational essentials (logging, health checks, CI, monitoring, ownership registration) already working, not left as follow-up tasks.
- **Template drift** — The growing gap between what a template currently produces and what an already-generated repo still contains, as the template evolves after generation.
- **Service catalog** — The system of record listing every service, its owner, its repo, and its metadata; covered fully in Lesson 8, but scaffolding's registration step is what populates it.
- **Clone-and-pray** — The default failure mode this lesson replaces: copying an existing repo and manually stripping/adding parts, with no guarantee of completeness or currency.

## Going deeper

- *Team Topologies* (Skelton & Pais) frames the platform team's output as things stream-aligned teams consume with minimal cognitive load — a service template is a direct instance of that: it pre-pays the cognitive cost of "what does a correct service look like here" so the team building the service doesn't have to reconstruct it from scratch.
- Backstage's own scaffolder (the `software-templates` feature) is a widely-referenced open-source implementation of exactly this pattern — template definitions, parameterized generation, and pluggable post-generation actions including catalog registration — worth reading even if you don't adopt Backstage itself, as a reference for what a mature scaffolder's action set looks like.
- `cookiecutter` (and its "replay" + update-via-diff pattern) is a smaller, framework-agnostic tool that demonstrates the update-propagation idea in isolation, useful for seeing that concept without the weight of a full portal.

## Check yourself

<details>
<summary>Q1. What are the three distinct things happening inside "run the generator," and why does conflating them cause problems?</summary>

<strong>Answers</strong>

1. Code generation (stamping files from parameters), 2) batteries-included defaults (logging, health checks, CI, monitoring already wired), 3) registration into the service catalog and ownership/on-call systems. Conflating them causes problems because a team can build a generator that nails #1 (files appear) while silently failing #2 or #3 — producing services that run but aren't observable, or that run and are observable but are invisible to the catalog and ownership audits.
</details>

<details>
<summary>Q2. Why is "we have a generator" not the same as "scaffolding is solved"? What's the actual long-term health metric?</summary>

<strong>Answers</strong>

A generator only guarantees correctness at the moment of generation; without an update-propagation mechanism, every generated repo starts drifting from the current template the moment it's created, recreating a subtler version of clone-and-pray. The real health metric is how many already-generated services remain within a version or two of the current template over time — not how smooth day-one generation feels.
</details>

<details>
<summary>Q3. Why should templates be organized by service "shape" (HTTP API, worker, scheduled job) rather than by owning team?</summary>

<strong>Answers</strong>

A team-named template bakes in one team's current preferences as if they were org-wide standards, doesn't transfer when a different team needs the same technical shape, and creates a maintenance silo where the template quietly becomes "whatever that team wants" instead of a shared, reviewable standard. Shape-based templates generalize across teams and keep the batteries-included checklist a cross-team artifact.
</details>

<details>
<summary>Q4. An engineer says the new-service generator asks twenty configuration questions before it produces anything. What principle does this violate, and what should most of those twenty things be instead?</summary>

<strong>Answers</strong>

It violates the friction-tax principle (Lesson 1) and the paved-road spirit — a generator that interrogates the engineer at length reintroduces the friction scaffolding exists to remove. Most of those twenty things should be baked-in defaults determined by the template's opinions, not runtime questions; only ask what genuinely varies per instance (service name, owning team, does it need a database).
</details>

<details>
<summary>Q5. A service was generated from the template, deploys successfully, and has working logs and health checks — but three months later nobody can find who owns it during an incident. What step was skipped?</summary>

<strong>Answers</strong>

Registration — the generator produced working code (batteries included) but never called the service catalog's registration step to record owning team, repo link, and on-call rotation. The service is an orphan: functioning in production but invisible to the systems (catalog, on-call paging, ownership audits) that depend on a complete registry.
</details>

## TL;DR

- A service template is a maintained, versioned generator — not a repo you clone and manually strip down. That distinction is the whole lesson.
- Three separable jobs live inside "run the generator": code generation, batteries-included defaults (logging, health checks, CI, monitoring), and automatic registration in the service catalog. Skipping any one of the three produces a service that's incomplete in a way that only surfaces later, usually during an incident.
- Organize templates by technical shape (HTTP API, worker, scheduled job), not by owning team — team-named templates calcify one team's opinions and don't generalize.
- The hard problem isn't generation, it's staying current: without an update-propagation path (versioned template + diff-based PRs into generated repos), templates recreate clone-and-pray one layer up.
- Write the batteries-included checklist down and get it agreed on cross-team — it's the concrete promise "production-ready" is making.
- Don't over-parameterize the generator; most decisions should be defaults, not prompts. Only ask what genuinely varies per service.
- Pilot on one real service before rolling out org-wide, and pair the template with golden-path docs (Lesson 7) and a portal entry (Lesson 8) or it will go unused by everyone who didn't already know about it.

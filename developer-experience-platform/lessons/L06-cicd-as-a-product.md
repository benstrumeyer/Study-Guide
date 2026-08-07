# CI/CD as a Product
> Your pipeline has users. Trust it or fight it — there is no neutral third option.

**Tier:** 6/10 - CI/CD as a product | **Lesson handle:** `cicd-as-a-product`

## Intuition

Every engineering org already has a CI/CD pipeline. Almost none of them treat it as a product. It gets built once, under deadline pressure, by whoever drew the short straw, and then it calcifies. New jobs get bolted on. Nobody owns the flakiness. "Just rerun it" becomes an accepted incantation, said several times a day, by everyone, forever.

That sentence — "just rerun it" — is the whole lesson in miniature. It is the sound of an organization that has stopped believing its own pipeline. Once engineers stop trusting a signal, they stop responding to it correctly: they rerun failing builds without reading why, they merge past red checks because red is usually noise, they build local workarounds that route around the pipeline entirely. The pipeline is still running. It has stopped doing its job.

The fix is a mindset shift, not a tooling shift (though tooling follows). You already treat the *product* you ship to customers as a product: it has an owner, a roadmap, an on-call rotation, SLAs, and a feedback channel. CI/CD deserves the exact same treatment, because its users are just as real — they're your engineers, and they touch it dozens of times a day, far more often than most customers touch your actual product.

## What's actually happening

Two forces are usually pulling a pipeline apart, and understanding them explains most of what you'll see in a mature vs. immature CI/CD setup.

**Force one: accretion without ownership.** Pipelines grow by accumulation. Someone adds a linting step. Someone else adds a security scan. A team bolts on an integration-test job because their last incident needed one. Nobody revisits earlier steps to ask if they still earn their keep. Nobody is explicitly on the hook when the whole thing gets slow or flaky, because "the pipeline" isn't any one team's job — it's everyone's job, which in practice means no one's. Team Topologies names this precisely: a platform capability (which CI/CD is) needs to sit with a team that has explicit ownership and an enabling or platform-team interaction mode with the stream-aligned teams who consume it — not float as ambient infrastructure everyone edits and no one is accountable for.

**Force two: trust decays faster than it builds.** Trust in a signal is asymmetric. It takes months of a pipeline being right to get engineers to treat "green" as truly safe to merge and "red" as truly worth stopping for. It takes one bad week of a flaky test intermittently failing unrelated PRs to teach everyone that red might just mean "run it again." Once that lesson is learned, it doesn't un-learn quickly, even after the flaky test is fixed. This is why flakiness is disproportionately expensive — not because of the individual reruns, but because of what it teaches people to ignore.

Put those two forces together and you get the default failure mode: a slow, flaky, ownerless pipeline that engineers have quietly built workarounds around. Treating CI/CD as a product means attacking both forces at once — assign real ownership, and treat trust (speed + reliability + clear failure signal) as the product's core metric, not a side effect.

What does "as a product" concretely mean here? It means the same four things it means for any internal platform component (this rhymes with rung 3's self-service framing, but the product being served is specifically the build/test/deploy pipeline):

- **It has a product owner**, someone whose job includes CI/CD health, who is reachable when it breaks, and who prioritizes fixing flaky steps the way a PM prioritizes fixing bugs users complain about.
- **It has users with expectations**, not "requirements documents" — engineers who expect a PR to get a real, fast answer, and who will build shadow workarounds the moment that expectation stops being met.
- **It has a feedback loop**, a place engineers report "this step is flaky" or "this stage is slow" and see it actually addressed, not a void.
- **It is measured**, on the metrics that matter to its users: pipeline duration, flake rate, time-to-signal, and (from rung 9's DORA lens) how much of the org's lead time and deploy frequency the pipeline itself is gating.

> **Common misconception:** "CI/CD as a product" means buying a fancier CI vendor or migrating pipelines to a new YAML format. It doesn't. You can run a trusted, fast, well-owned pipeline on the exact same CI tool you have today. The product mindset is about ownership, SLAs, and treating flakiness as a bug backlog — not about the underlying vendor.

## The workflow (copy this)

This is the operating loop for running CI/CD as a product, whether you're a platform team of five or one senior engineer wearing the hat part-time.

1. **Assign an explicit owner.** Not "the platform team owns CI in general" — a named person or rotating on-call who is accountable for pipeline health this week. If nobody's name is on it, nobody fixes it.
2. **Define the SLA out loud.** Pick numbers and publish them: e.g., "PR feedback in under 10 minutes for the fast lane," "flake rate under 1% of runs," "main branch is always deployable." Vague aspirations ("make it fast") don't create accountability; numbers do.
3. **Instrument before you optimize.** You cannot manage what you don't measure. Track pipeline duration (p50/p95), pass/fail/flake rate per job, and queue wait time, per pipeline stage, over time — not just anecdotally.
4. **Triage flakiness like a bug backlog.** A test or step that fails intermittently is not "one more rerun" — it's a defect that erodes trust faster than almost anything else. Quarantine it (mark it non-blocking, file a ticket, give it an owner) rather than letting it silently poison everyone's trust in red builds.
5. **Give engineers a fast inner lane.** Split the pipeline: a fast, high-signal set of checks that gate the PR (lint, unit tests, type-check) and a slower, more thorough set that runs post-merge or nightly (full integration suite, slow E2E). Don't make every engineer wait on the slowest possible check for every commit.
6. **Make failure legible.** A red build should say *what* broke and *why*, in language an engineer can act on without spelunking through raw logs — link straight to the failing test output, the relevant log line, the retry button.
7. **Close the feedback loop publicly.** Wherever engineers already are (Slack channel, ticket board), let them flag pipeline pain, and visibly resolve or explain it. Silence is what kills trust in a platform team.
8. **Review the metrics on a cadence, and act on them.** Weekly or biweekly, look at duration trend, flake rate trend, and open pipeline complaints. Treat a regression the way you'd treat a spike in customer-facing errors.

```mermaid
flowchart TD
    A[Engineer opens PR] --> B{Fast lane checks}
    B -- pass, under SLA --> C[Green, ready to merge]
    B -- fail --> D[Legible failure: what broke, why, link to logs]
    B -- flaky/intermittent --> E[Quarantine + ticket, not silent rerun]
    D --> F[Engineer fixes, re-pushes]
    E --> G[Owner triages flake backlog]
    C --> H[Merge triggers slow lane: full suite, deploy]
    H --> I[Metrics: duration, flake rate, feedback loop]
    I --> J{Regression vs SLA?}
    J -- yes --> K[Owner prioritizes fix, like a customer bug]
    J -- no --> I
```

**Trust is earned in the fast lane and defended in the metrics loop — a flaky step that gets quarantined instead of silently rerun is what keeps red meaning red.**

## Produce the artifact

Write a one-page **CI/CD Product Charter** for your pipeline. This is deliberately short — the point is that it exists and is visible, not that it's exhaustive. Include:

1. **Owner** — name or rotation, and where to reach them.
2. **SLA** — concrete numbers for fast-lane feedback time, acceptable flake rate, and any uptime/availability commitment for the pipeline itself.
3. **Fast lane / slow lane split** — what runs on every PR (and why those specific checks earned that spot) vs. what runs post-merge or on a schedule.
4. **Flake policy** — what happens the moment a step is identified as flaky (quarantine mechanism, who triages, how it gets back into the fast lane once fixed).
5. **Feedback channel** — the exact place engineers report pipeline pain, and the commitment for how fast it gets acknowledged.
6. **Current metrics snapshot** — today's p50/p95 duration and flake rate, so there's a baseline to hold the SLA against.

Publish it wherever your team's other product docs live (same place as your API docs or ADRs, not buried in a wiki nobody reads) and link to it from your CI config or README so a new hire can find it in one hop.

## Pitfalls

- **Owning the tool, not the outcome.** A team can "own" the CI YAML files and still produce a pipeline nobody trusts, if the metric they're managing to is "the pipeline exists" rather than "engineers trust the pipeline." Own the SLA, not just the config.
- **Letting flaky tests go unquarantined.** Every day a known-flaky test stays in the blocking path, you're training engineers to distrust red builds in general, not just that test. The cost compounds far beyond the one test.
- **One monolithic pipeline for every purpose.** If the same 40-minute run gates a typo fix and a database migration, engineers will find ways around it for the typo fix. Different classes of change need different lanes.
- **Optimizing for the average case, not the tail.** A pipeline that's fast on p50 but frequently spikes to 45 minutes on p95 still gets a reputation as "slow" — engineers remember the bad runs, not the median.
- **Mistaking dashboards for a feedback loop.** A metrics dashboard nobody looks at, or looks at without acting, is not a feedback loop — it's decoration. The loop only counts if it changes what gets prioritized.
- **Treating this as a one-time fix.** Pipelines re-accrete cruft the same way codebases do. Product ownership is ongoing, not a project with an end date.
- **Copying rung 5 and rung 4 concerns onto this lesson.** Local/prod parity (rung 5) and service templates (rung 4) are adjacent but distinct — this rung is specifically about how the *pipeline itself* is run, trusted, and improved as an ongoing product, not about environment parity or scaffolding new services.

## Terms used

- **Fast lane / slow lane** — splitting CI checks into a quick, PR-blocking subset and a slower, more thorough subset that runs later (post-merge, nightly), so PR feedback stays fast without dropping thorough coverage.
- **Flake / flaky test** — a test or check that passes and fails intermittently on the same code, with no real signal, that erodes trust in the whole pipeline's red/green status.
- **Quarantine (of a test)** — marking a known-flaky check as non-blocking (still runs, doesn't gate merges) while it's tracked and fixed, so it stops poisoning trust in the rest of the pipeline.
- **p50 / p95** — the median and 95th-percentile values of a metric (here, pipeline duration); p95 exposes the slow tail that a simple average hides.
- **SLA (service-level agreement)** — a concrete, published commitment (e.g., "feedback within 10 minutes") that turns a vague aspiration into something you can be held to and measure against.
- **Lead time** — (DORA metric, previewed here, covered fully in rung 9) the time from code committed to code running in production; pipeline speed and reliability are direct inputs to this number.

## Going deeper

- *Team Topologies* (Skelton & Pais) — the ownership model behind treating a shared capability like CI/CD as belonging to a specific team with a specific interaction mode, rather than ambient shared infrastructure.
- DORA's research program (State of DevOps reports, industry-attributed) — the broader measurement lens that lead time and deployment frequency (rung 9) are downstream of pipeline trust and speed; useful context for *why* this rung matters to the business, not just to engineer comfort.
- Your own CI vendor's documentation on test splitting, caching, and parallelization — the concrete levers for hitting a fast-lane SLA once you've set one; specifics vary enough by vendor that a generic guide will mislead you, so verify against current docs before promising a number to your team.

## Check yourself

<details>
<summary>1. Why does "just rerun it" indicate a deeper problem than the individual failed run?</summary>

Because it signals that red no longer reliably means "something is actually broken" — engineers have learned to distrust the signal itself, and that distrust generalizes to genuinely broken builds too, not just flaky ones.
</details>

<details>
<summary>2. What's the difference between "owning the CI tool" and "owning the CI product," and why does that distinction matter?</summary>

Owning the tool means maintaining the config/YAML/infrastructure. Owning the product means being accountable for an outcome — engineers trusting and being served well by the pipeline, measured against a published SLA. A team can do the former perfectly and still fail the latter if nobody is managing flake rate, speed, or feedback.
</details>

<details>
<summary>3. Why split CI into a fast lane and a slow lane instead of running everything on every PR?</summary>

Because gating every PR on the slowest possible check (e.g., a 40-minute integration suite) trains engineers to route around CI for small changes; splitting keeps PR feedback fast and high-signal while still running thorough coverage where it belongs — post-merge or on a schedule.
</details>

<details>
<summary>4. What should happen the moment a test is identified as flaky, and why not just leave it in the blocking path since it "usually passes"?</summary>

It should be quarantined — made non-blocking and ticketed for a fix — because every day it stays blocking, it teaches engineers that red (from that test, and by association, in general) doesn't necessarily mean something's wrong, which erodes trust in the whole pipeline's signal.
</details>

<details>
<summary>5. Name two concrete metrics you'd track to know if your CI/CD pipeline is healthy as a product, and why p95 matters alongside p50.</summary>

Pipeline duration and flake rate (queue wait time also counts) are the core two. p95 matters because engineers remember and react to their worst experiences with the pipeline, not the median — a pipeline with a great p50 but a bad p95 still earns a reputation as unreliable.
</details>

## TL;DR

- CI/CD has real users — your engineers — and deserves the same product treatment as anything you ship to customers: an owner, an SLA, metrics, and a feedback loop.
- "Just rerun it" is a symptom, not a workaround — it means red has stopped meaning "broken."
- Trust decays fast and rebuilds slowly; one flaky, un-quarantined test can poison confidence in the whole pipeline.
- Split checks into a fast, PR-blocking lane and a slower, thorough post-merge lane — don't gate every commit on the slowest check.
- Quarantine flaky tests immediately; treat them as a prioritized bug backlog, not background noise.
- Instrument before optimizing: track p50/p95 duration, flake rate, and queue wait time over time.
- Make failures legible — link straight to what broke and why, not a wall of raw logs.
- Give engineers a real, visibly-acted-on feedback channel for pipeline pain.
- Assign an explicit owner or rotation; ownerless infrastructure accretes cruft and nobody fixes flakiness.
- This is ongoing operation, not a one-time fix — pipelines re-accrete cruft the same way codebases do.

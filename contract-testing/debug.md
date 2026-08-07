---
title: "Contract Testing — Consumer-Driven Contracts & API Compatibility: Debugging at Staff Level"
tags: [contract-testing, pact, consumer-driven-contracts, api-compatibility, testing, study-guide, debugging]
---

# Contract Testing: Debugging at Staff Level

> When a contract test goes red — or worse, goes green while production breaks — the fault is almost never where the stack trace points. This is the playbook for cornering the failure modes that live in the seam between two codebases, a broker, and whatever's actually deployed.

Debugging contract testing is a peculiar discipline because the thing under test is a *relationship*, not a program. A red pact could mean the provider broke, the consumer over-recorded, the broker is lying about what's deployed, a state handler seeded the wrong data, or CI ran a migration in the wrong order. The stack trace tells you which interaction failed; it rarely tells you which of those five things is true. Staff-level debugging here is mostly about *localizing which side of the seam the fault is on* before you touch any code.

This assumes the vocabulary from [the concepts ladder](./concepts.md) and [the dictionary](./dictionary.md). The instruments referenced live in [tools.md](./tools.md).

## How this layer fails

Contract testing has its own characteristic pathologies, distinct from ordinary test failures. Learn to recognize them on sight:

- **The over-recorded pact.** A consumer test records more than the consumer needs — every field the mock returned, pinned to literal values instead of matching rules. Now the provider breaks on changes the consumer never cared about, and the "break" is a false alarm that trains the team to ignore red. This is the single most common self-inflicted wound.

- **The stale verification.** A pact was verified green against provider commit `abc123`. The consumer then published a *new* pact with a new expectation. Nothing re-verified the provider, because no webhook fired. The broker still shows green from the old pact. You are now flying on a verification that describes a contract that no longer exists.

- **The broker that lies about production.** `can-i-deploy` says yes, the deploy breaks anyway — because a service was deployed by hand outside the pipeline, or a rollback wasn't recorded, so the broker's model of "what's live" diverges from reality. The gate is only as honest as the deploy-recording discipline feeding it.

- **The lying state handler.** A provider-state handler logs a message or sets an in-memory flag but never touches the persistence layer the app actually queries. Verification fails because the seeded data isn't there — or, more insidiously, *passes* because the app's empty-case error path happens to match what the consumer recorded for that state. Green for the wrong reason.

- **The shape-identical semantic break.** Every schema diff is clean, every pact is green, and production is on fire — because a field that used to mean dollars now means cents, or a status code kept its number but changed its meaning. Shape testing is structurally blind to this class; see [L04](./lessons/L04-schemas-are-the-artifact-not-the-contract.md).

- **The deploy-order violation.** Both sides are individually verified, both are individually green, and the integration still breaks — because they were deployed in the wrong order relative to a forward/backward-compatibility constraint. Neither side's tests are wrong; the *sequence* was. This is the [L03](./lessons/L03-compatibility-two-directions-deploy-order.md) failure wearing an incident's clothing.

- **The flaky verification.** Verification passes locally, fails in CI, or passes on rerun — because a state handler leaked data into the next interaction, a clock wasn't frozen, or interactions are order-dependent. The contract isn't wrong; the harness is non-deterministic.

## The triage sequence — the first fifteen minutes

Order matters here because each step cuts the search space for the next. Do not skip ahead to reading code.

**First: read the verifier's diff, not the stack trace.** Pact's failure output names the consumer, the exact interaction, the provider state, and the precise JSON path with expected-vs-actual (`$.lineItems[0].price: expected Number, got Undefined`). That one block localizes the fault to a single field on a single interaction — an enormous cut. The temptation is to dive into provider code immediately; resist it until you've read what actually failed. Ninety percent of the time the diff *is* the answer.

**Second: establish which side moved.** Ask the broker: did the provider change (new provider commit since last green) or did the consumer change (new pact version)? This is the pivotal fork. If the *provider* moved and broke a pact that was green before, you likely have a real provider regression. If the *consumer* moved and recorded a new expectation, the question flips to "is this expectation legitimate, or did the consumer over-record?" The same red result means opposite things depending on which side moved, and the broker's history tells you which.

**Third: confirm the state was actually true.** Before blaming the provider's response, verify the provider-state handler put the app into the precondition the interaction assumed. Log or inspect the data the app read during the failing interaction. A shocking fraction of "provider broke" turns out to be "the state handler didn't seed what it claimed," which is a harness bug masquerading as a contract break. This step is cheap and rules out the lying-state-handler class before you go deeper.

**Fourth, only now: read the provider code path.** With the field, the interaction, the direction-of-change, and the confirmed state in hand, you're finally reading code with a precise question, not a vibe. You know whether you're looking for "why did this field disappear from the response" (provider regression) or "should this field have been here at all" (consumer over-reach).

The ordering is the whole point: the diff cuts to a field, the direction cuts to a side, the state check cuts out the harness, and only the residue needs code reading. Jumping straight to code reading throws all three cuts away.

## Localizing the fault — bisection in a two-body problem

The search space in contract testing is two-dimensional: *which side* (consumer or provider) and *which version*. Cut both.

**Cut the side first, with a mock.** The fastest bisection is: does the recorded pact replay green against a *hand-built mock* that returns exactly what the pact expects? If yes, the pact is internally consistent and the fault is in the real provider's divergence from it — look provider-side. If even a faithful mock can't satisfy the pact, the pact itself is malformed (contradictory matching rules, impossible state) — look consumer-side. This splits the two codebases in one cheap check.

**Cut the version with the broker's matrix.** The broker records the full grid of (consumer version × provider version × verification result). Walk it backward to the last green pair. The delta between the last-green and first-red provider commit is your bisection window on the provider; the delta between pact versions is your window on the consumer. You're doing `git bisect`, but across two repos, with the broker as the oracle for "was this pair ever green."

**Cut the field with matching rules.** When a pact fails on a large response body, temporarily loosen matching on everything except the suspect field (match the rest as "any value"). If it goes green, you've confirmed the single field is the fault and not some second, hidden mismatch further down the body. Then tighten back one field at a time. This is binary search over the *response shape* rather than over versions.

**Cut real-vs-harness with a local verify.** If CI is red but you can't reproduce locally, run the exact same verifier against your local instance with the same consumer version selector. Green locally + red in CI localizes the fault to the *environment*: a missing migration, a stale schema cache, a clock difference, an unseeded CI database — not the contract. That gap between "green on my machine" and "red in CI" is itself the most informative signal you have.

## The hard bugs

These are the nightmares — the ones that eat an afternoon if you fight them head-on and fold in ten minutes once you know their shape.

**The green-but-broken semantic drift.** Schema clean, pact green, prod broken. A staff engineer corners this by refusing to trust shape-level tools for meaning: reproduce the actual production symptom, then trace the *value* through both sides — what did the provider intend the field to mean, what does the consumer interpret it as. The break is a meaning mismatch that no structural tool can see (a `price` that silently switched units, a timestamp that changed timezone assumptions). The fix is never in the test; it's a semantic contract that shape testing was never going to catch, and the lesson is to add an *example-based* interaction that pins the meaning, not just the type. See [L04](./lessons/L04-schemas-are-the-artifact-not-the-contract.md).

**The heisenbug flaky verification.** Passes on rerun, fails at random. The culprit is almost always shared mutable state across interactions or an unfrozen clock. Corner it by forcing *interaction isolation*: a hard `beforeEach` reset to a known-empty state before every single interaction, and a frozen/injected clock for anything time-dependent. If it stabilizes, a leaky state handler was the cause. The staff tell: flakiness that correlates with interaction *order* is state leakage; flakiness that correlates with *time of day* is an unfrozen clock.

**The stale-verification phantom.** The broker shows green, the integration is broken, and everyone's confused because "the tests pass." The bug is that the green result verifies an *old* pact; the consumer's live expectation is newer and was never checked against the current provider. Corner it by comparing the pact version the green result was recorded against with the pact version the consumer is *actually* publishing now. When they differ, the green is a ghost. The permanent fix is broker webhooks that re-verify on every new pact — otherwise this recurs forever.

**The deploy-order race.** Both sides green, integration broken, and it "worked in staging." Two independently-valid versions were deployed in an order that violated a compatibility direction — the provider dropped an old-shape response before the last old consumer was gone, or a consumer started requiring a field before the supplying provider shipped. Corner it by reconstructing the *deploy timeline* from the broker's environment records, not the code. The tell is that rolling either side back individually fixes it — proof the fault is the sequence, not either artifact. The fix lives in `can-i-deploy` gating *both* sides and, structurally, in the expand-contract discipline of [L03](./lessons/L03-compatibility-two-directions-deploy-order.md).

**The invisible async subscriber.** An event schema evolves, the registry passes it as compatible, and something breaks downstream that nobody knew was listening. Corner it by treating "who consumes this topic" as an unknown to be *discovered*, not assumed — trace actual topic consumption from the broker/registry's client records or the message system's consumer-group metadata, because on an event boundary the contract's other party is anonymous by default. This is the structural gap [L09](./lessons/L09-contracts-beyond-request-response.md) exists to name.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"The pact is red, so the provider broke."** Not necessarily — a consumer that over-recorded turns a harmless provider change into a red. Always establish *which side moved* before assigning blame. Red is a claim of disagreement, not a verdict on who's wrong.

- **"The schema diff is clean, so we're safe."** Shape-clean says nothing about meaning or usage. A semantic drift passes every structural check, and a "breaking" diff to a field no live consumer reads is a false alarm. The diff tests structure, never significance.

- **"`can-i-deploy` said yes, so the broker was wrong."** The broker faithfully answered the question it was asked; the fault is almost always that it was *told* something false — an unrecorded manual deploy, a rollback nobody logged. Suspect the deploy-recording discipline before you suspect the gate logic.

- **"It's flaky, so it's a Pact bug."** Framework flakiness is rare; harness non-determinism is common. Leaky state and unfrozen clocks masquerade as tool instability. The tool is almost never the problem.

- **"It passes locally, so CI is misconfigured."** Sometimes — but the local-green/CI-red gap far more often reveals a *real* environmental dependency your local run happened to satisfy (a migration, a seed, a timezone). Treat the gap as a finding about hidden dependencies, not a CI annoyance to wave away.

- **"Verification passed, so it's safe to deploy."** Verification proves *this provider commit* satisfies *this pact version*. It does not account for everything else currently live. That's a `can-i-deploy` question, and conflating the two is how a green verification precedes a broken deploy.

## When to stop debugging

The staff move is knowing when root-causing is the wrong use of the next thirty minutes. Contract-testing failures often gate deploys or, worse, are already causing a production integration break — and in those cases stability comes first, understanding second.

**Rollback-first triggers.** If a bad provider version is already deployed and breaking live consumers, roll the provider back before you diagnose — the broker's environment history tells you the last known-good version, and reverting to it is faster and safer than a forward fix under pressure. Contract testing's whole point is that you *have* a recorded last-good state to return to; use it. Root-cause on the restored-safe system, not the burning one.

**Mitigate-first triggers.** If a red contract gate is *blocking* a deploy you're confident is actually safe (you've confirmed the red is an over-recorded pact or a stale verification), the mitigation is to fix the *pact or the verification*, not to bypass the gate — never disable the check to ship. A staff engineer treats "disable the contract test to unblock" as the one move that's almost always wrong, because it silently removes the protection for every future deploy, not just this one.

**Preserve evidence while you stabilize.** Before rolling back or fixing forward, capture the exact broker state that produced the wrong answer: the verification result IDs, the consumer and provider versions, the environment records, and the failing verifier diff. The broker's history is your black box — pull the relevant records *before* a new deploy overwrites the environment view, because once you record the rollback, the broker's picture of "what was live during the incident" is gone. The rollback fixes production; the captured broker matrix is what lets you actually find the deploy-order or stale-verification root cause afterward, calmly.

**The judgment line.** Keep root-causing while the failure is contained to CI and nobody's paged. The moment it's a live integration break, flip to stabilize-then-diagnose — restore the last broker-verified-good pair, preserve the matrix, and do the forensics on a system that's no longer bleeding. Contract testing is unusually kind here: because "compatible" is a recorded fact, "the last safe state" is a thing you can actually name and return to, which is a luxury most debugging doesn't get.

## See also

- [./tools.md](./tools.md) — the instruments referenced throughout this playbook
- [./concepts.md](./concepts.md) — the concepts ladder these failures are failures *of*
- [./lessons/L03-compatibility-two-directions-deploy-order.md](./lessons/L03-compatibility-two-directions-deploy-order.md) — the deploy-order race in full
- [./lessons/L06-provider-verification.md](./lessons/L06-provider-verification.md) — provider verification and the state-handler bugs
- [./lessons/L08-the-broker-and-can-i-deploy.md](./lessons/L08-the-broker-and-can-i-deploy.md) — the broker, the gate, and how they lie when starved of data
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — the CI-gating context where local-green/CI-red gaps live
- [../microservices/_index.md](../microservices/_index.md) — the deployment-independence that makes deploy-order bugs possible

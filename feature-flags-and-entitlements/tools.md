# Feature Flags & Entitlements: Tools
> The staff engineer's instrument panel for figuring out why a switch is on, off, or lying to you.

The hard part of this domain is almost never "how do I write `if (flag)`." It's answering a different question under pressure: *this specific user is seeing the wrong thing — why?* Between the code and the user sits a whole stack of moving parts — an evaluation context, targeting rules, a rollout bucket, a cached SDK snapshot, a billing sync, an exposure log. Any one of them can be the liar. The tools below are the instruments that let you interrogate each layer instead of guessing.

Keep the [three lookalikes](./lessons/L03-three-lookalikes.md) in mind the whole way through: a flag, an entitlement, and an experiment look identical at the call site but live in different systems, so the *right* tool depends first on *which of the three you're actually holding*. Reaching for the flag dashboard to debug an entitlement is the single most common wasted hour in this domain.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Flag service dashboard** | What is the *configured* state of this flag right now — rules, rollout %, targeting, on/off? | First stop for "is this flag even supposed to be on?" |
| **SDK evaluation-detail / "why" API** | For *this* context, what value did the SDK return and *which rule produced it*? | When the config looks right but a user sees the wrong thing |
| **Evaluation context inspector** (log the context) | What attributes did the app actually pass into the flag call? | When targeting "should" match but doesn't — usually the context is wrong, not the rule |
| **Exposure / assignment log** | Who was bucketed into what, and when were they *exposed*? | Experiments, and any "did this user actually get the treatment?" question |
| **Billing / plan source of truth** | What did this account actually pay for? | Every entitlement question — the flag tool is downstream of this, not authoritative |
| **Entitlement sync / cache view** | Does the app's cached view of the plan match billing right now? | "They upgraded but still can't use the feature" |
| **Audit log** | Who changed this flag, to what, when, and why? | Post-incident, and "it worked yesterday" |
| **Structured flag-evaluation logs/metrics** | Across all traffic, what's the distribution of returned values over time? | Ramp monitoring, and spotting a flag that flipped without a human |
| **Flag inventory / staleness report** | Which flags are permanently 100%/0%, unowned, or past expiry? | Cleanup, and pre-incident hygiene ([Lesson 9](./lessons/L09-flag-debt-and-cleanup.md)) |

## Core tools, deeply

### The flag service dashboard

**What it is.** The control plane — the UI/API where a flag's targeting rules, rollout percentage, on/off state, and segment memberships are configured. This is the *intended* state, the thing you edit.

**How a staff engineer actually uses it.** Not as the answer, but as the *first coordinate*. The tutorial move is "open the dashboard, see the toggle is on, done." The staff move is to read the dashboard as a hypothesis and immediately go verify it against what the SDK returned for a real context, because **the dashboard shows you configuration, not evaluation.** A rule can be perfectly correct in the dashboard and still not fire for a user whose context is missing the attribute the rule keys on. You also read the dashboard defensively: rule *order* matters (most systems evaluate top-down, first match wins), so a broad "everyone" rule sitting above a narrow targeting rule silently shadows it.

**One power move.** Before you touch anything during an incident, screenshot or copy the current rule set. You are about to change it, and the moment you do, you destroy the evidence of what state caused the problem. The audit log helps, but a snapshot of the exact rule ordering at incident time is worth more.

**Blind spot.** It cannot tell you what the *application* passed as the evaluation context, and it cannot tell you what a specific user actually received. It shows the recipe, never the meal. It also usually shows the *current* config, not the config as of the moment the bad request happened — for that you need the audit log.

### The SDK's evaluation-detail / "why did I get this value" capability

**What it is.** Most mature flag SDKs can return not just the flag's value but the *reason* — which rule, target, rollout bucket, or fallback produced it (e.g. "matched targeting rule 2," "in rollout," "fell through to default," "flag not found → code default"). Capability names differ per vendor; the shape is: value **plus** the provenance of that value.

**How a staff engineer actually uses it.** This is the workhorse. When config looks right but behavior is wrong, the evaluation reason collapses the search space instantly. "Reason: default" means the SDK never even reached your rule — likely the flag key is wrong, the SDK isn't initialized, or the context never arrived. "Reason: fell through to fallthrough/off variation" means your targeting rule didn't match — go inspect the context. "Reason: in experiment/rollout" for someone who "shouldn't" be in it means your bucketing identity is off. Each reason points at a *different* layer, which is exactly what you want: it turns a blind hunt into a directed one.

**One power move.** Wire the evaluation reason into your structured logs for high-stakes flags (checkout, auth, entitlement gates), not just into a debugger you run by hand. Then "why did this user see X" is a log query, answerable after the fact, instead of a reproduction you may never get.

**Blind spot.** It explains the decision *given the context it received*. If the app fed it a stale or wrong context, the reason will be a confident, correct-looking explanation of a wrong answer. It also can't see the entitlement/billing layer — a flag can say "on" while the real gate is a plan the user doesn't have.

### The evaluation context inspector (log what you pass in)

**What it is.** Not a product feature so much as a discipline: capturing the exact attributes the application handed to the flag call — user/account ID, plan, region, whatever your [targeting rules](./lessons/L05-targeting-and-segments.md) key on.

**How a staff engineer actually uses it.** They treat "the context is wrong" as the *leading* hypothesis for targeting bugs, because it usually is. A rule that says `plan == "pro"` cannot match if the app passed `plan: null` because the plan hadn't loaded yet, or passed `plan: "Pro"` with a capital P, or bucketed on `userId` in one service and `accountId` in another. The rule is innocent; the input is the crime scene. Logging the resolved context next to the evaluation reason turns most targeting mysteries into a five-second diff.

**One power move.** Log the *identity you bucketed on* explicitly, separately from the user. Cross-service inconsistency in the bucketing key is a top cause of "the same user flickers" and of contaminated rollouts — see the flicker misconception in [Lesson 6](./lessons/L06-rollout-and-kill-switch.md).

**Blind spot.** Tells you what you sent, not whether the *source* of that attribute is correct. If your context says `plan: "free"` because the entitlement cache is stale, the context inspector faithfully reports "free" and you'll blame targeting when the real fault is the billing sync.

### The exposure / assignment log

**What it is.** The record of which units (users/accounts) were assigned to which variant, and — critically for experiments — when they were *exposed* (actually reached the code path that showed them the treatment). Assignment and exposure are different events and both matter.

**How a staff engineer actually uses it.** For anything measured, this log is the ground truth that the [experiment](./lessons/L08-experiments-and-measurement.md) either can or can't trust. They use it to answer "did this user actually get the treatment?" and to catch **sample ratio mismatch** — if a 50/50 split logs 55/45 exposures, the experiment is broken and its results are void, no matter how pretty the metric graph is. They also use it to separate "assigned but never exposed" users (bucketed but never hit the code) from truly treated ones, because analyzing on assignment when exposure is what matters silently dilutes every effect.

**One power move.** Log exposure at the moment of *use*, from the same call that reads the flag — not eagerly at page load "just in case." Eager exposure logging inflates your denominator with people who never saw the feature and quietly kills your ability to detect real effects.

**Blind spot.** It tells you what happened to assignment/exposure, not *why* a metric moved. It's necessary for a valid experiment but says nothing about causation on its own — that's the statistics layer's job.

### The billing / plan system (the entitlement source of truth)

**What it is.** The system that knows what an account actually pays for — the subscription, plan, tier, quota. Per [Lesson 7](./lessons/L07-entitlements-and-packaging.md), this is the authoritative home of entitlement state. The flag tool is a *cache and delivery mechanism* for it, never the source.

**How a staff engineer actually uses it.** When someone reports "I paid for this and can't use it," the staff engineer goes to billing *first* and treats every app-side value as suspect until reconciled against it. The mental model is a one-way truth gradient: billing → sync → app cache → evaluation context. Bugs live in the *lag* between those, so you locate the fault by walking the gradient and finding the first place the answer diverges from billing.

**One power move.** Keep a reconciliation view or job that flags accounts whose app-side entitlement disagrees with billing. This converts a class of individually-mysterious support tickets into a single monitored drift metric you can watch and alert on.

**Blind spot.** Billing knows what was *purchased*, not necessarily what the user *experiences* — provisioning lag, cache TTLs, and failed webhooks all live downstream of a perfectly correct billing record. A right answer in billing plus a wrong experience means the bug is in the sync, not the source.

### The audit log

**What it is.** The immutable record of who changed which flag/segment/rule, from what to what, when. Governance-grade flag systems keep this; homegrown ones often don't, and their absence is itself a finding.

**How a staff engineer actually uses it.** As the first tool against "it worked yesterday." Feature-flag config is *mutable production state that changes without a deploy* — which means your deploy history, your usual first suspect, is blind to it. The audit log is the deploy history for flags. Correlating an incident's start time against flag changes routinely ends an investigation in thirty seconds that would otherwise cost an hour of code spelunking.

**One power move.** Overlay flag-change timestamps onto your incident timeline / dashboards the same way you overlay deploys. A flag flip and a metric cliff lining up is often the entire root cause.

**Blind spot.** It records human/API changes to config. It won't explain behavior that changed with *no* config change — a rollout that advanced on schedule, an entitlement that expired, a context that started arriving differently because an upstream service changed. Absence of an audit entry rules out "someone changed the flag," not "the flag's effective value changed."

### Structured flag-evaluation logs & metrics

**What it is.** Aggregate telemetry: for a given flag, the distribution of returned variations over time and traffic, ideally sliced by segment. The fleet-wide view, versus the single-user view of evaluation-detail.

**How a staff engineer actually uses it.** To *monitor a ramp* and to catch silent flips. During a [progressive rollout](./lessons/L06-rollout-and-kill-switch.md), the eval-metrics tell you whether the observed treatment share matches the configured percentage — a mismatch means bucketing or context trouble before any user complains. They also catch the nightmare where a flag's effective distribution changes with no audit entry (a default kicked in fleet-wide because the flag service became unreachable and everyone fell to fallback).

**One power move.** Alert on the *shape* of the distribution, not just error rates: "flag X should be ~10% treatment; page if it exceeds 25% or drops below 5%." That catches fail-open/fail-closed events and bucketing bugs that error-rate alerts sail right past.

**Blind spot.** Aggregate counts hide the individual causal chain. They tell you *that* the distribution is wrong, never *why* a particular user got a particular value — for that you drop back to evaluation-detail and the context.

## Choosing under pressure

- **"This one user sees the wrong feature."** SDK evaluation-detail → then the logged context → then targeting rules in the dashboard. Let the *reason* route you: `default`/`not found` means the call didn't reach your rule (key, init, context missing); a matched-wrong-rule reason means the context or rule order is off. Don't start in the dashboard — start with what the SDK actually returned for that person.
- **"They paid but can't use it."** Billing source of truth → entitlement sync/cache → context. This is an [entitlement](./lessons/L07-entitlements-and-packaging.md) problem, not a flag problem; walk the truth gradient and find the first divergence. Touching the flag dashboard here is the classic wrong turn.
- **"The rollout is behaving weirdly / users flicker."** Confirm the bucketing identity in the logged context first, then check the eval-metrics distribution against the configured percentage. Flicker is almost always an inconsistent or per-request bucketing key, not a rule.
- **"The experiment results look impossible."** Exposure/assignment log first — check for sample ratio mismatch and assignment-vs-exposure confusion *before* you argue about the metric. A broken split makes every downstream number meaningless, so validate the plumbing before the statistics.
- **"It worked yesterday, nothing deployed."** Audit log first, always. Flag config is undeployed production state; the change you're hunting may have no commit behind it.

## Setup that pays rent

The staff move is that the incident is not the time to add logging. Every instrument below is worth almost nothing if you stand it up *after* the pager fires — because the traffic that would have populated it is already gone. Configure these before you need them:

- **Log the evaluation reason and the resolved context for high-stakes flags** (auth, checkout, entitlement gates). This is the single highest-leverage investment; it converts "reproduce it live" into "query the logs." Sample aggressively for low-stakes flags to control volume, but keep the critical few fully instrumented.
- **Decide and record the fail-safe default per flag** — fail open vs fail closed — *and log when the SDK falls back to it.* An unlogged fallback is an invisible fleet-wide flip. ([Lesson 6](./lessons/L06-rollout-and-kill-switch.md) covers the choice; the *logging* of it is the ops-grade addition.)
- **Wire flag-change events into your incident timeline** so a config flip lines up visually against metric changes, exactly like deploys.
- **Stand up an entitlement-reconciliation check** that alerts on drift between billing and the app's cached view, so provisioning-lag bugs surface as a metric, not a pile of tickets.
- **Instrument exposure logging at point-of-use from day one** for anything you might ever measure. Retrofitting exposure onto a running experiment means the clean data you needed never existed.
- **Keep a live flag inventory** — key, type ([taxonomy](./lessons/L04-flag-taxonomy.md)), owner, expected lifetime, expiry — so staleness is queryable and cleanup ([Lesson 9](./lessons/L09-flag-debt-and-cleanup.md)) is a routine sweep instead of an archaeology dig.
- **Verify the kill switch's real propagation latency** and record it, before an incident, so on-call knows whether "off" means two seconds or five minutes.

## See also

- [Debugging at Staff Level](./debug.md) — how to *use* these instruments when a flag misbehaves in production.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these tools serve.
- [Billing & Subscriptions](../billing-and-subscriptions/_index.md) — the system that owns entitlement truth.
- [Release Management](../release-management/_index.md) — where deploy-vs-release and rollout discipline live.
- [Incident Response](../incident-response/_index.md) — the wider playbook a flag-driven kill switch plugs into.

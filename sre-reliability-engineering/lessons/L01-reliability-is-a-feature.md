# Reliability Is a Feature

> A product that's down has zero of every other feature — reliability is the first feature, and it's defined by the user's experience of failure, not the server's uptime.

**Tier:** Foundation
**Lesson handle:** reliability-is-a-feature

## Intuition

Imagine a restaurant with an incredible menu, a beautiful dining room, and a famous chef. The doors are locked. The phone rings out. Nobody can get in. How good is the food? The question is meaningless. There is no food until someone can eat it.

Software is the same. The slick onboarding, the clever search, the feature you shipped last sprint — none of them exist for a user staring at a spinner or a 500 page. When the product is down, every feature is simultaneously at zero. This is why reliability isn't *a* feature competing for roadmap space alongside the others. It's the feature that gates whether any of the others are real. It's the floor the whole building stands on.

Now here's the part that trips people up. The restaurant analogy makes you think about "open" versus "closed" — binary, total. Real software failure is almost never total. It's the checkout button that works for 99.7% of users but silently fails for everyone on a slow mobile connection. It's the search that returns results in 200ms for most queries and 12 seconds for the ones that matter. The user doesn't experience your uptime dashboard. They experience *their* request, *their* session, *their* moment of needing the thing to work. Reliability is measured at that edge — where your system meets a specific human trying to do a specific thing.

## What's actually happening

There's a quiet shift that separates engineers who *fight fires* from engineers who *run a fire department*, and it's mostly a shift in framing.

**The reactive frame:** Reliability is the absence of incidents. You're reliable when nothing is currently broken. When something breaks, you scramble, you patch, you go back to feature work, and you hope. Reliability here is a *mood* — a held breath between outages. It isn't owned, measured, or budgeted. It's just the background anxiety of operations.

**The engineered frame:** Reliability is a property you design for, measure continuously, set a target for, and spend deliberately. You decide *how* reliable a given service needs to be, you instrument it so you actually know, you alert when you're burning through your allowance, and you treat the gap between "perfect" and "your target" as a resource you get to spend on shipping. Reliability stops being a hope and becomes a number with an owner.

That reframe rests on three distinctions worth keeping crisp, because interviewers listen for whether you conflate them:

- **Availability** — is the system *up and responding*? Usually framed as a ratio: successful responses over total requests, or uptime over a window. "Three nines" (99.9%) is an availability statement. It says nothing about whether the responses were correct or fast.
- **Reliability** — does the system do *what the user needs, when they need it*? This is the umbrella. It folds in availability, but also latency (a response that arrives too late is a failure the user feels), durability (did you lose their data?), and correctness over time. Reliability is the user's lived experience of "can I depend on this."
- **Correctness** — is the answer *right*? A service can be 100% available and 100% wrong: it returns a 200 OK with garbage in the body. Correctness failures are the sneakiest because your uptime dashboard stays green while users quietly lose trust.

A concrete way to hold these apart: a payment API that returns `200 OK` but double-charges the card is *available*, *not correct*, and *catastrophically unreliable*. A search endpoint that's up 99.99% of the time but takes 8 seconds is *available* and *correct* and still *unreliable*, because for the user, slow is broken. When you talk about reliability, you're talking about the whole experience of dependability — and availability is just the most measurable slice of it.

### Why 100% is the wrong target

The instinct is to want perfect reliability. Resist it — and being able to explain *why* is one of the cleanest signals of reliability maturity you can give in an interview.

First, the user can't tell the difference. Their own connection — the coffee-shop wifi, the phone with two bars, the ISP having a bad afternoon — already fails more often than a well-run service does. If the path between your server and the user drops 0.1% of requests on its own, then the difference between your service being 99.9% reliable and 99.999% reliable is *invisible to the person you built it for*. You'd be spending enormous effort to improve a number nobody experiences.

Second, the cost curve is brutal. Each additional "nine" of reliability tends to cost far more than the last — more redundancy, more review gates, more on-call load, more architectural complexity, slower releases. The jump from 99% to 99.9% might be a weekend of work. The jump from 99.9% to 99.99% might be a quarter. The jump to 99.999% might mean rearchitecting and a frozen roadmap.

Third — and this is the punchline — chasing perfect reliability actively *blocks shipping*. Every change is a risk to stability. If your goal is zero failures, the safest thing you can do is *never deploy*. A team that worships 100% slowly grinds to a halt, because the only way to never break things is to never change things. And a product that never changes loses.

So the mature target is never "perfect." It's "reliable *enough* that the user is happy, with everything left over spent on moving fast." That leftover — the deliberate gap between perfect and your target — has a name: an **error budget**. If your target is 99.9%, you've decided that 0.1% of requests are *allowed* to fail, and that allowance is a resource. Under budget? Ship aggressively, take risks, run experiments. Over budget? Slow down, stabilize, pay reliability back. We build that whole machine in the next lesson — see [SLIs, SLOs & Error Budgets](./L02-slis-slos-error-budgets.md) — but the mindset starts here: reliability is a dial you set on purpose, not a maximum you chase.

## The workflow (copy this)

When you're handed a service and asked "is this reliable?", don't answer with a feeling. Walk this:

1. **Name the user and the journey.** Who depends on this, and what are they trying to do? "Reliability" is meaningless in the abstract — it's always relative to a user completing a task. Write down the one or two critical journeys (e.g., "a customer completes checkout," "a user loads their dashboard").

2. **Define what "working" means for that journey.** Not "the server is up." What does the *user* need? Probably: the request succeeds, the answer is correct, and it arrives fast enough to feel responsive. That's your candidate for a Service Level Indicator (an SLI) — a measurement of user-visible health. (Deep dive: [SLIs, SLOs & Error Budgets](./L02-slis-slos-error-budgets.md).)

3. **Ask what you can actually see.** Can you measure that SLI today? If the only thing you have is a host-level "is the box up" check, you can't yet speak to reliability — you can only speak to availability of infrastructure. Name the gap honestly. (Deep dive: [Observability: Metrics, Logs & Traces](./L03-observability-metrics-logs-traces.md).)

4. **Set a target on purpose.** Pick a reliability level that matches the journey's importance and the user's own tolerance. A background batch job and a checkout flow do not deserve the same number of nines. This is a *business* decision wearing engineering clothes — involve whoever owns the product outcome.

5. **Decide what happens when you miss.** Who finds out, how fast, and what do they do? An alert that fires on a real, user-affecting miss is worth a hundred that fire on CPU twitches. (Deep dives: [Alerting That Doesn't Lie](./L04-alerting-that-doesnt-lie.md), [Incident Response & Postmortems](./L05-incident-response-and-postmortems.md).)

6. **Treat the gap as spendable.** Whatever room you have between your target and perfect, decide deliberately how to spend it — on velocity when you're healthy, on hardening when you're not. (Deep dive: [Reliability vs. Velocity](./L10-reliability-vs-velocity.md).)

A note on honesty, because it's your actual situation: you haven't owned full observability end to end. That's fine, and pretending otherwise is the trap. The move when you're light on a pillar is to *say so plainly*, reach for the boring proven tool rather than the clever one, and pull in the person who owns that surface. In the role you're interviewing for, that person is the Director of Systems. "I'd lean on whoever owns infra to confirm what we can measure today, and I'd start with a dead-simple success-rate SLI before reaching for anything fancier" is a *stronger* answer than inventing planet-scale war stories. Fluency plus judgment beats a résumé of outages you didn't really run.

## Produce the artifact

For one real service you know — a product you've built, a side project, anything — write a short **reliability framing note**. Four lines, no tooling required:

```
Service: <name>
Critical user journey: <the one thing a user must be able to do>
"Working" means: <success + correct + fast-enough, in plain words>
What I can measure today / the gap: <honest inventory>
A reasonable target & why: <a level, tied to how much the user depends on it>
```

Example:

```
Service: Checkout API
Critical user journey: A customer places an order and gets confirmation.
"Working" means: the order is accepted, charged once, and confirmed within ~2s.
What I can measure today / the gap: I have request logs and status codes;
  I do NOT yet have per-journey latency or a "charged exactly once" check.
A reasonable target & why: 99.9% successful checkouts — money is on the line,
  but 100% would freeze releases and cost more than the lost 0.1% is worth.
```

That note is the seed of everything downstream. The next nine lessons turn each line of it into a real, measured, budgeted practice. If you can produce this note for a service and defend each line out loud, you can hold a reliability conversation with a Director of Systems without bluffing.

## Pitfalls

- **Confusing "the box is up" with "the user is served."** Green infra dashboards routinely sit on top of a broken user experience. Measure the journey, not the host.
- **Treating reliability as binary.** Real failure is partial — a slice of users, a class of requests, a slow tail. "Are we up?" is the wrong question; "what fraction of user journeys are succeeding, fast and correct?" is the right one.
- **Chasing 100%.** It's invisible to users, exponentially expensive, and it strangles your ability to ship. Pick a target on purpose and spend the rest.
- **Forgetting correctness.** A service can be perfectly available and confidently wrong. "200 OK" is not the same as "did the right thing."
- **Faking depth you don't have.** If you can't currently measure a pillar, naming the gap and reaching for a boring, proven tool (plus the infra owner) reads as senior. Inventing experience reads as junior the moment a follow-up question lands.
- **Letting reliability stay ownerless.** "Everyone is responsible" means no one is. A reliability target needs a number, an owner, and a place it's tracked — otherwise it's a vibe.

## Terms used

Availability, reliability, correctness, SLI, SLO, error budget, nines, critical user journey. Definitions and the rest of the vocabulary live in the [dictionary](../dictionary.md).

## Going deeper

- **Next rung:** [SLIs, SLOs & Error Budgets](./L02-slis-slos-error-budgets.md) — turns the "set a target on purpose" idea into the actual machine: measure user-visible health, set a target, and spend the gap as a budget.
- **Then:** [Observability: Metrics, Logs & Traces](./L03-observability-metrics-logs-traces.md) — you can't manage reliability you can't see; this is how you see it.
- **The tension this whole guide exists to resolve:** [Reliability vs. Velocity](./L10-reliability-vs-velocity.md) — why a healthy reliability practice makes you ship *faster*, not slower.
- **Sibling guides (deep dives, don't duplicate here):** [SLOs & Alerting](../../slos-and-alerting/_index.md), [OpenTelemetry](../../opentelemetry/_index.md), [New Relic](../../new-relic/_index.md), [Incident Response](../../incident-response/_index.md), [Release Management](../../release-management/_index.md), [Environments](../../environments/_index.md), [Kubernetes](../../kubernetes/_index.md), [Terraform](../../terraform/_index.md), [Processes](../../processes/_index.md), [Backend Performance](../../backend-performance/_index.md).

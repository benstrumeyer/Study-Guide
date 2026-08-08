# Eliminating Toil & Automation

> Toil is the manual, repetitive operational work that keeps the lights on but builds nothing — it scales with your system and quietly eats the hours you needed for engineering. Cap it, measure it, and burn it down, because as the only engineer it's the thing that kills you.

**Tier:** Scale
**Lesson handle:** eliminating-toil-and-automation

## Intuition

Picture two engineers, same skill, same week. Engineer A spends Monday hand-restarting a stuck worker, Tuesday copy-pasting a config to three environments, Wednesday running the same data export a customer asks for every month, Thursday SSH-ing into a box to rotate a cert that expired again, Friday doing it all a second time because the system grew and now there are more workers, more environments, more customers. Engineer B did the boring version of each of those *once*, wrote down or scripted the rest, and spent the week building the feature that closed the next deal.

A year later Engineer A is drowning and the product hasn't moved. Engineer B's "ops load" is roughly flat even though the system tripled. The difference wasn't talent. It was that B treated repetitive operational work as a *cost to be eliminated* rather than a *duty to be performed.*

That repetitive operational work has a name in SRE: **toil**. And the reason it deserves a precise name — instead of just "the annoying parts of the job" — is that the moment you can name it, you can measure it, cap it, and attack it like any other engineering problem. This lesson is about doing exactly that. For you, interviewing for a founding/only-engineer role, this isn't a nice-to-have chapter. Toil is the single force most likely to turn you from "the person building the company's product" into "the person manually keeping the company's servers alive." Controlling it is survival.

## What's actually happening

### Toil, defined precisely

People throw "toil" around to mean "work I don't like." That's useless. SRE gives it five specific properties. Work is toil when it is:

- **Manual** — a human has to physically do it (run the command, click the button, copy the file).
- **Repetitive** — you do it again and again, not once. The tenth time feels exactly like the first.
- **Automatable** — a machine *could* do it. There's no irreducible human judgment required; you're just being the machine.
- **Without lasting value** — when you're done, the service is in the same state it was before the work was *needed*. You restored the status quo; you didn't improve anything. The system is no better than if the task had never needed doing.
- **Scaling linearly (or worse) with the system** — as the service grows, this work grows with it. Twice the traffic, twice the restarts. Twice the customers, twice the manual exports.

That last property is the dangerous one. A task that's a minor annoyance at your current size becomes a full-time job at 5x. Toil is debt that compounds with your own success.

### What toil is *not*

Two distinctions keep you from over-applying the label:

**Toil is not valuable engineering.** Designing a schema, writing a feature, building the automation that *kills* toil, improving an architecture — these produce lasting value. The service is permanently better afterward. That work can be tedious, hard, even repetitive in feel, but it leaves a durable improvement behind. Toil leaves nothing behind except a slightly later expiry on the next time you'll do it again.

**Toil is not one-off work.** A genuinely rare task — migrating a database once, responding to a novel incident, setting up a brand-new environment you'll never set up again — is *overhead*, not toil. It's manual and maybe annoying, but it's not *repetitive*, so automating it usually costs more than it saves. The trap runs both directions: people automate the rare thing (waste) and tolerate the frequent thing (slow death). The repetitiveness is what makes toil worth eliminating.

A clean test: **"If this task came back tomorrow, and the day after, and every week for a year — would I have built anything by doing it?"** If the honest answer is "no, I'd just have spent the hours," it's toil.

### The toil cap (the ~50% rule)

Classic Google SRE practice puts a *ceiling* on toil: an SRE should spend **no more than ~50%** of their time on it. The other half is reserved, deliberately and defensively, for engineering — including the engineering that reduces future toil. The exact number matters less than the idea: **toil gets a budget, and the budget has a hard upper bound, because toil left uncapped expands to fill all available time.** Operational load is a gas.

The cap is self-reinforcing when it works. You spend engineering time automating toil, which lowers toil, which frees more engineering time, which lets you automate more. It's a flywheel. The failure mode is the opposite spiral: toil creeps over the cap, eats the engineering time you'd have used to fight it, so it grows further, eats more, and you're now a full-time operator with no path out. The cap exists to catch you *before* that spiral starts.

For you as the only engineer, you don't have a 50%-ops/50%-eng split with a separate dev team picking up product — *you are both halves*. Every hour of toil is an hour stolen directly from building the thing that makes the company exist. So your effective cap is even more aggressive: toil is the tax you pay to stay alive, and your explicit job is to keep that tax as close to zero as you can without breaking things. Automating ops is not a side quest. It is how you **buy back the time to actually build** — which is the entire argument of [Operating as the Only Engineer](../../only-engineer/_index.md).

### Why this is *the* survival issue solo

On a team, toil is annoying. Solo, toil is existential, for a specific structural reason: **there is no one to absorb it for you.** A big org hides toil — it spreads across a rotation, it's someone's job, it's invisible to the people shipping features. Alone, every manual restart, every hand-run migration, every "quick" production fix is *you*, in the moment, not building. And it doesn't queue politely; it interrupts. The worst property of toil isn't the total hours, it's that it arrives unpredictably and fragments the deep-work blocks you need for actual engineering. Death by a thousand interrupts.

The reframe that saves you: **automation is not gold-plating, it's runway.** Every recurring task you eliminate is permanent capacity returned to product work, and unlike hiring, it doesn't cost salary or management overhead. It's the highest-leverage move available to a solo engineer.

## The workflow (copy this)

The discipline is two heuristics and one bridge.

**Heuristic 1 — Automate the second time, not the first.** The first time you do a manual task, just do it, but *take notes as you go* (every command, every click). The first time, you don't yet know if it'll recur or what the real shape of it is — automating now is premature, and premature automation is its own toil (more on that in Pitfalls). The **second** time the same task lands, that's your signal: it's recurring, and you now understand it well enough to automate it correctly. "Do it once, document it, automate on the repeat" keeps you from both extremes — automating things that never come back, and hand-grinding things that come back forever.

**The bridge — runbooks before full automation.** You don't have to jump straight from "manual" to "fully automated." The intermediate step is a **runbook**: a precise, written, step-by-step procedure for the task. A runbook is cheap to write (you already took notes on the first pass), and it buys you most of the benefit immediately — the task becomes fast, repeatable, lower-risk, and *delegable* (to future-you at 3am, or to a contractor, or eventually a teammate). It also de-risks the eventual automation: a script is just a runbook a machine executes, so a battle-tested runbook is the spec for the automation you'll write later. Runbooks are the on-ramp, not a consolation prize. Pair them with the on-call and incident practice in [Incident Response & Postmortems](./L05-incident-response-and-postmortems.md).

**Heuristic 2 — Automate in priority order: frequency × time × risk.** When you have more toil than time (you will), rank by how often it occurs, how long it takes each time, and how risky it is to do by hand. The task you do weekly, that eats 30 minutes, and that can take down production if you fat-finger it — that's your first target. The task you do twice a year that takes five minutes — leave it manual, or just runbook it.

The stuck-import-worker task from the worked example below, once it's earned automation, is a small, boring, observable script — not a platform:

```bash
#!/usr/bin/env bash
# restart-stuck-worker.sh — run every 5 min via cron/systemd timer
if ! curl -sf http://localhost:9000/healthz; then
  systemctl restart import-worker
  curl -s -X POST "$ALERT_WEBHOOK" -d "restarted stuck import-worker at $(date -u)"
fi
```

The full loop:

1. **Run a toil audit** (the artifact below) — make the invisible visible. You can't burn down what you haven't named.
2. **Score each item** by frequency × time-per-occurrence × risk to get a rough annual-hours-and-danger picture.
3. **Pick the top one.** Just one. Not a platform, not a framework — the single highest-leverage recurring task.
4. **Choose the right level of intervention.** Rare → leave it or runbook it. Frequent and well-understood → automate it. Configuration and environment setup → that's **Infrastructure as Code**, the biggest single category of toil elimination there is. Codifying provisioning, config, and environments so they're created by `apply` instead of by hand is the canonical solo-engineer toil killer — see [Terraform](../../terraform/_index.md) for the deep dive.
5. **Build the smallest thing that removes the toil.** A 20-line script that reliably does the boring thing beats a configurable "ops platform" you'll spend a month on. Match the effort to the toil saved.
6. **Verify it's net-negative toil.** Did you actually remove work, or did you create a fragile new thing you now have to babysit? (This is the central pitfall — see below.)
7. **Re-audit periodically.** Toil regrows as the system grows. The audit is a recurring practice, not a one-time cleanup.

## Produce the artifact

Build your **toil audit** — the founding-engineer version. Over a normal week (or from memory if you're between roles, projecting the role you're interviewing for), list every recurring manual operational task. For each, capture:

```
Task: <what you do by hand>
Frequency: <daily / weekly / monthly / per-deploy / per-customer>
Time each: <minutes>
Risk if done wrong: <low / medium / high — can it break prod?>
Scales with: <traffic? customers? environments? nothing?>
Intervention: <leave it / runbook / automate / IaC>
```

Then **pick the single top task to automate first**, and write one sentence justifying the pick with the heuristic.

Example:

```
Task: Restart the stuck import worker and clear its dead-letter queue.
Frequency: ~3x/week
Time each: 15 min (plus the context-switch tax — it interrupts deep work)
Risk if done wrong: high — wrong queue purge loses customer data
Scales with: customers (more imports = more stuck workers)
Intervention: automate (auto-restart + alert), runbook the manual fallback

Task: Provision a new staging environment for a feature branch.
Frequency: ~monthly
Time each: 90 min
Risk if done wrong: medium — drift from prod causes "works on staging" bugs
Scales with: feature velocity
Intervention: IaC (see ../terraform/_index.md)

Task: Rotate the third-party API cert.
Frequency: 2x/year
Time each: 20 min
Risk if done wrong: medium
Scales with: nothing
Intervention: runbook only — too rare to automate

TOP PICK: The stuck import worker.
Why: highest frequency × high risk × scales with the thing we want to grow
(customers), and it interrupts deep work every time. Automating it the
"second time" rule already long since passed — it recurs weekly and I
understand it cold, so it's the textbook automate-now target.
```

If you can produce this audit for a real or projected service and defend the top pick out loud, you've demonstrated the exact judgment a founding role is hiring for: not "I'll work hard," but "I'll make sure the work doesn't multiply."

## Pitfalls

- **Automating the rare or risky thing.** A task you do twice a year doesn't earn a script — the script rots between uses and is itself untested at the moment you need it. And automating a *risky* irreversible action (a destructive purge, a prod migration) can convert a careful manual step into a fast, confident way to destroy everything. Some things should stay manual, gated, and slow on purpose. Automate frequency; respect danger.
- **Building fragile automation that becomes new toil.** This is the big one. A brittle script that breaks on every edge case, needs constant babysitting, has no logging, and fails silently is *worse* than the manual task — you've replaced honest toil with hidden toil plus a false sense of safety. Automation that you have to nurse is just toil wearing a costume. Build it to be boring, observable, and failure-loud, or don't build it. Make it [observable](./L03-observability-metrics-logs-traces.md) and give it [alerting that doesn't lie](./L04-alerting-that-doesnt-lie.md).
- **Premature automation.** Automating the first time you see a task, before you know it'll recur or understand its real shape, wastes the build effort and bakes in your first wrong guess about the task. Wait for the repeat.
- **Polishing the automation past the point of payback.** A 20-line script that saves the toil is done. Turning it into a configurable framework with a plugin system is gold-plating — you've created a new product to maintain that nobody asked for. Match effort to toil saved.
- **Mistaking valuable engineering for toil (and skipping it).** Hard, tedious design work that leaves a durable improvement is *not* toil — don't dodge it under the banner of "eliminating busywork." The test is whether the work leaves the system permanently better.
- **Never auditing, so toil stays invisible.** If you don't periodically count it, toil hides in the cracks of your week and you only notice when you're already underwater. Make the audit recurring.

## Terms used

Toil, toil cap, runbook, Infrastructure as Code (IaC), overhead, premature automation, frequency × time × risk, automate-the-second-time. Definitions and the rest of the vocabulary live in the [dictionary](../dictionary.md).

## Going deeper

- **Previous rung:** [Incident Response & Postmortems](./L05-incident-response-and-postmortems.md) — postmortem action items are a major source of "do this manually forever" toil; this lesson is how you stop them from accumulating.
- **Next rung:** [Capacity Planning & Load](./L07-capacity-planning-and-load.md) — manual capacity firefighting is pure toil; planning is the engineering that replaces it.
- **The tension this resolves:** [Reliability vs. Velocity](./L10-reliability-vs-velocity.md) — eliminating toil is the move that gives you *both*, because the time you buy back is the time you ship with.
- **For the only-engineer reality:** [Operating as the Only Engineer](../../only-engineer/_index.md) — why toil control is survival, not optimization, when there's no one to absorb it for you.
- **Sibling guides (deep dives, don't duplicate here):** [Terraform](../../terraform/_index.md) — Infrastructure as Code, the largest single category of toil elimination; [Release Management](../../release-management/_index.md) — automating the deploy path so shipping isn't manual toil; [Processes](../../processes/_index.md) — the lightweight process that keeps runbooks and automation honest.

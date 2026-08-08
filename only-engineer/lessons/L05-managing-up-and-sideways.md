# Managing Up and Sideways

> Influence is your only real lever — here is how to use it without burning out or selling out.

**Tier:** Applied · **Lesson handle:** managing-up

---

## Intuition

You have no peers who speak your language. Your manager probably last coded in 2008 or never. Your colleagues in ops, sales, and research are brilliant at their jobs and completely unable to verify yours. Nobody is going to give you a pull request review, catch a subtle architectural mistake, or notice when you are quietly drowning.

In this environment, trust is the product. Every interaction with leadership or a peer department is either depositing into or withdrawing from a trust account. When the account is full, people give you autonomy, back your judgment, and give you time to do things right. When it is empty, they micromanage, escalate over your head, or start assuming the problems are your fault.

Managing up and sideways is not politics. It is the practice of keeping that trust account solvent so you can do good engineering.

---

## What's actually happening

**The expectation mismatch is the root problem.** Non-technical leadership often models "engineer" as a fast typist who translates verbal requests into software. You know you are an architect, a risk manager, an on-call responder, a security team, and a strategist. Until you correct that model, you will be held to the wrong standard and asked for the wrong things.

**You are also the information monopoly.** Nobody else can look at the system and tell leadership what is actually true about its health, its risk, or its cost. That is power, but it is also a trap. If you only bring good news, you become complicit in bad surprises. If you only bring bad news, you become a blocker. The job is calibrated honesty.

**Influence without authority is the staff-engineer skill.** Will Larson's framing in *Staff Engineer* is useful here: staff-level work is exercising influence across teams you do not control. As the only engineer, every relationship is cross-functional by definition. You never get to just tell someone what to do. You always have to persuade.

**The three failure modes to avoid:**

| Failure mode | What it looks like | What it costs |
|---|---|---|
| Hero-martyr | You absorb everything, say yes to everything, never surface risk | Burnout, catastrophic surprises, no leverage to push back later |
| Department of No | Every ask gets a technical objection, you're seen as obstructionist | Leadership routes around you, makes decisions without you |
| Invisible engineer | You're heads-down great but no one knows what you're doing | Budget cuts, scope creep, no political cover when things go wrong |

The target is calm, honest, predictable — the person leadership turns to when they need the real answer.

---

## The workflow (copy this)

### Step 1 — Build your stakeholder map (do this in your first 30 days, revisit quarterly)

For each person you regularly interact with, answer four questions:

| Person | Their real goal | How they define "engineering working well" | How I lose their trust |
|---|---|---|---|
| CEO/ED | Company survives and grows | No surprises; things just work | Being unpredictable or unavailable in a crisis |
| COO/Ops lead | Operations run smoothly | Systems are reliable; requests get handled | Slow turnaround, unclear timelines |
| Head of Sales | Revenue closes | Product does what demos promised | Last-minute "can't ship" news |
| Head of Research | Work gets done | Data pipelines work; tools don't break | Outages that kill their deadlines |
| Your direct manager | Looks good to their peers | You're a net positive in every room | Surprises, drama, or needing rescuing |

This map tells you who needs what cadence of communication, and what the stakes are if you go dark.

### Step 2 — Establish a communication rhythm before you need it

Set up standing communication structures when things are calm — not after an incident. Three artifacts to negotiate with your manager in your first 60 days:

1. **Weekly status note** (5–10 lines, async, written). What shipped. What is in progress. What is blocked. One risk you are watching. Delivered every Friday whether or not anything is on fire. This is your paper trail and your "I told you so" protection.

2. **Risk register** (living doc, reviewed monthly with manager). Current known risks, their likelihood, their impact, what you are doing about them. Not alarmist — just accurate. See the artifact below.

3. **"How to read me" agreement** with your manager. A one-page document (see artifact below) that sets expectations explicitly: how you communicate risk, what escalation looks like, what "I need a decision from you" means, and what you are not able to absorb alone.

### Step 3 — Translate risk, not jargon

When you need leadership to act on a technical risk, never lead with the technical description. Lead with the business consequence.

**Bad:** "Our RDS instance is approaching its IOPS limit and we haven't provisioned read replicas."

**Good:** "If our database hits its throughput ceiling — which could happen within 60 days at current growth — the research portal goes down during a grant submission window. The fix costs $X/month and takes a week to implement safely. I want to schedule that work now rather than emergency-patch it later."

The structure that works every time:

```
[What could happen] + [when / under what conditions] + [business impact in their terms]
+ [what you recommend] + [what you need from them to proceed]
```

Never present a risk without also presenting your recommended response. Leadership cannot act on "this might break." They can act on "I recommend we do X, it will cost Y, and I need your sign-off by Z."

### Step 4 — Disagree-and-commit cleanly

You will sometimes lose arguments. Leadership will override your recommendation. The worst response is silent compliance followed by passive-told-you-so behavior.

The right sequence:

1. State your concern clearly, once, in their terms: "My concern is that this timeline increases the chance of a data loss incident, which would cost us X."
2. Make sure they heard it: "I want to confirm you've weighed that risk."
3. If they proceed anyway, commit fully: "Understood. I'll make it work. Here's how I'll mitigate the risk within the constraint."
4. Document the decision and the tradeoff in an ADR (see `deciding-solo` for the format). Your paper trail is not passive aggression — it is how you protect yourself and inform the next person.

What you are not allowed to do: implement something you believe is genuinely harmful without recording your objection somewhere. That is how you become complicit in a disaster.

### Step 5 — Be the calm adult during incidents

During an outage or a crisis, the organization will look to you. Non-technical people are anxious and will fill information vacuums with catastrophizing. Your job is not to fix everything instantly — it is to be the most regulated person in the room.

**Incident communication cadence:**
- First message within 15 minutes of confirming an incident: "I'm aware of the issue with [X]. I'm investigating. Next update in 30 minutes."
- Every 30 minutes after: "Still working. Current theory: [X]. ETA: [best guess or 'unknown, will update in 30']."
- On resolution: "Resolved at [time]. Root cause: [one sentence]. Prevention: [one sentence]. I'll send a fuller summary tomorrow."

Never go silent. A silent engineer during an incident is the thing that destroys trust fastest. Leadership can handle bad news on a cadence. What they cannot handle is not knowing what is happening.

---

## Produce the artifact

**Two deliverables. Write both. Share with your manager in your first 60 days.**

### Artifact 1 — Stakeholder map

A simple table (see Step 1 above) with one row per key stakeholder. Keep it in your private notes or a shared doc with your manager. Revisit when the org changes.

### Artifact 2 — "How I communicate risk and status" agreement

A one-page document you author and review with your manager. Cover these sections:

```
## What I own
I am the entire technical function. I cover: architecture, implementation,
operations, security, and vendor management. I do not have peers who can
review my work or share on-call.

## My communication defaults
- Weekly async status note every Friday.
- I will flag any risk I believe has >10% chance of causing a customer-
  visible incident or a missed commitment, with at least 2 weeks' lead
  time where I have it.
- I will not stay silent about a risk because it is inconvenient to raise.

## What "I need a decision" means
When I bring a decision to you, I have already formed a recommendation.
I need either: your sign-off, a budget approval, or a scope trade I cannot
make unilaterally. I will always tell you which one.

## What I cannot absorb alone
[Be specific: e.g., "A second major project while keeping current systems stable.
A hard deadline on X without deprioritizing Y."]

## Escalation path
If I am unavailable (illness, etc.), the technical contact is [vendor support /
whoever has emergency credentials]. The runbook is at [location].
```

This document is not a complaint — it is a gift. It gives your manager a map for working with you, and it sets expectations before the first crisis instead of during it.

---

## Pitfalls

**Waiting until something breaks to surface a risk.** By then, leadership is in crisis mode and you look like the person who let it happen. Raise risks early, in writing, when they are boring and theoretical. See `operational-safety` for the risk register format.

**Over-translating into softness.** "There might be some performance considerations worth exploring" is not what you mean when you mean "this will go down under load." Be direct. Diplomatic framing does not mean vague framing.

**Absorbing the expectation that you equal a team.** The single biggest long-term threat. If you never push back on scope, leadership's mental model becomes "one engineer can do everything a team can do, just slower." You have to explicitly name the constraint: "I can build X or Y by Q3. Not both. Which one?" See `boundaries` for the full treatment.

**Performing calm you do not feel.** Staying regulated during an incident is real skill, not theater. If you are genuinely overwhelmed, say so to your manager in private — not to a panicking room, but not never. "I am at capacity and need to triage" is information. Hiding it until you crack is not noble.

**Confusing documentation with covering yourself.** ADRs and risk logs are primarily for continuity and learning, secondarily for your own protection. If you write them defensively rather than honestly, people will sense it, and they will stop trusting the documents.

---

## Terms used

| Term | Meaning |
|---|---|
| Disagree-and-commit | Publicly stating your objection, accepting the override, then executing fully — no passive undermining |
| ADR | Architecture Decision Record — a short doc capturing what was decided, why, and what alternatives were rejected. See `deciding-solo`. |
| Risk register | A living list of known risks, their likelihood, impact, and mitigation status |
| Bus factor | The number of people who would have to leave before a system becomes unmaintainable. As the only engineer, yours is 1. |
| RACI | Responsible / Accountable / Consulted / Informed — a matrix for clarifying who owns what decision |
| Influence without authority | Getting people to act on your recommendations without having direct managerial power over them |

---

## Going deeper

- **Will Larson, *Staff Engineer* (2021)** — the canonical text on influence-without-authority at the individual contributor level. The section on "right-sizing your investment" is directly applicable to the only-engineer context.

- **The SRE Book, Chapter 14 ("Managing Incidents")** — Google's incident communication patterns are overkill for a 100-person company but the underlying structure (clear roles, regular updates, blameless postmortems) scales down cleanly.

- **Michael Lopp, *Managing Humans* (2007)** — short essays on the human side of engineering relationships. Especially useful for understanding what your non-technical manager actually needs from you and why.

- **"Shape Up" by Ryan Singer (Basecamp, free online)** — not a managing-up book, but its framing of fixed time / variable scope gives you a vocabulary for saying no to impossible timelines in terms leadership can accept. Pairs well with `prioritization`.

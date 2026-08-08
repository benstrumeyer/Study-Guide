# Translating Between Engineering and the Business

> You are the only person in the building who speaks both languages — that is your superpower and your daily burden.

**Tier:** Foundational · **Lesson handle:** translation

---

## Intuition

Everyone else at the company understands the business. Nobody else understands the engineering. That gap does not bridge itself — it bridges only when you actively carry meaning across it, in both directions, every single day.

When a VP of Operations says "can we just make it do X?", she is not being naive. She is stating a business need in the only language she has. Your job is not to sigh internally and explain why computers are complicated. Your job is to hear the need, map it onto technical reality, and bring back something she can actually use to make a decision: options, costs, and a recommendation.

When you say "I need to refactor the ingestion pipeline before we add new connectors," leadership hears "the engineer wants to do something abstract that delays features." Your job is to translate that into terms they can weigh: risk, cost, timeline impact, what breaks if you don't do it.

This is not a soft skill bolted onto the real job. This is the real job at this company.

---

## What's actually happening

You sit at the junction of two entirely different models of reality:

| Business model | Engineering model |
|---|---|
| Features, outcomes, revenue, risk | Systems, constraints, dependencies, tradeoffs |
| Time is measured in quarters and sprints | Time is measured in complexity and unknowns |
| "Done" means shipped and working for users | "Done" means tested, monitored, maintainable |
| Risk = missing a deadline or losing a customer | Risk = data loss, outage, unrecoverable state |

Neither model is wrong. They are just optimizing for different things. Conflict happens when one side assumes the other side's model is the same as theirs.

The daily translation failures look like this:

- **Underestimate spiral:** You say "two days," they plan around two days, it takes two weeks, trust erodes.
- **Black box syndrome:** You disappear for a sprint and emerge with something. They don't know what happened, can't explain it to their stakeholders, feel out of control.
- **The invisible iceberg:** They ask for a small change. You know it touches the core data model. You say yes. It becomes a month-long effort. Nobody saw it coming.
- **The hard no:** They ask for X. You say "we can't do that." They hear "the engineer is obstructing us" rather than "there is a real constraint here."
- **Jargon dump:** You explain why something is hard using words they don't have. They nod, leave the room confused, and form their own (usually worse) interpretation.

Every one of these is a translation failure, not a technical failure.

---

## The workflow (copy this)

### Step 1 — Hear the need, not the solution

When someone says "can we just add a button that exports everything to Excel," the actual need is probably "our ops team is spending hours manually copying data." The solution they named may not be the right one.

Before you scope anything, ask:
- "What problem does this solve for you?"
- "What does success look like — what can you do that you can't do now?"
- "Who uses this and how often?"

This takes 5 minutes. It saves days of building the wrong thing.

### Step 2 — Translate the ask into technical surface area

Privately, map what they asked to what it actually touches:

- What systems are involved?
- What are the unknowns (things you'd have to figure out, not just implement)?
- What's the blast radius if it goes wrong? (See lesson: `operational-safety`)
- Is this reversible?
- What's the maintenance cost after it ships?

### Step 3 — Generate three options (not one answer)

This is the most important move in your repertoire. Instead of "yes" or "no" or "here's what I'll build," bring back three options with explicit tradeoffs. This does three things:

1. It makes the tradeoffs visible and shared — you are no longer the only one who sees the constraint.
2. It gives leadership agency. People resist decisions made for them; they own decisions they made.
3. It protects you. If they pick Option B over your recommendation, that is their call, on record.

The three-option shape:

| Option | What it does | Effort | Risk | Tradeoff |
|---|---|---|---|---|
| A — Minimal / Quick | Addresses the immediate symptom | Low | Low | Doesn't solve root cause; will come back |
| B — Recommended | Solves the problem properly | Medium | Medium | Right scope; costs more now, saves later |
| C — Comprehensive | Solves this + related problems | High | High | Overkill for current need; defer unless roadmap confirms |

You do not always need exactly three. But you need more than one, and you need to name your recommendation explicitly.

### Step 4 — Speak in outcomes, risk, and cost — not implementation

Before you open your mouth in a meeting, translate everything:

| Engineering term | Business translation |
|---|---|
| "Refactor the auth layer" | "Reduce the chance of a security incident by updating how logins work — 4 days of work" |
| "Add an index to the query" | "The reports page will load in under 2 seconds instead of 12 — half a day of work" |
| "The schema migration is risky" | "If this goes wrong during the update, we could lose an hour of submitted data — here's how we'd prevent that" |
| "We have no test coverage here" | "We'd find out it's broken only when a user reports it" |
| "The vendor API is rate-limited" | "We can sync 500 records per hour — at current volume, that's about 3 hours of lag" |

The pattern: **what it means for the user or the business, followed by the cost or risk in plain numbers.**

### Step 5 — Status updates that actually inform

A non-technical exec does not know what "in progress" means. Give them:

- What you finished (in outcome terms)
- What you are on right now and when it lands
- What is blocked and what you need from them (if anything)
- Any changed risk since last update

**Template:**

> "This week: [shipped X, which means users can now Y]. Next: [building Z, lands Thursday]. Watch out: [discovered that W is more complex than expected — options at the bottom of this note]."

Keep it to 5 sentences or fewer. If they want more, they'll ask.

---

## Produce the artifact

**The Ask → Options/Tradeoffs/Recommendation template** — run this on every significant incoming request.

```
## Request
[One sentence: what they asked for]

## Underlying need
[What problem they're actually trying to solve — from the clarifying conversation]

## Technical surface area
[What this touches, what the unknowns are, what's at risk]

## Options

### Option A — [Name]
- What it does: 
- Effort: 
- Risk: 
- Tradeoff: 

### Option B — [Name] ← Recommended
- What it does: 
- Effort: 
- Risk: 
- Tradeoff: 

### Option C — [Name]
- What it does: 
- Effort: 
- Risk: 
- Tradeoff: 

## Recommendation
[Option X, because Y. The main thing we'd be giving up is Z.]

## Decision needed by
[Date, or "whenever — but before Q3 planning"]
```

Send this as a short Slack message or doc before any meeting where a scoping decision needs to happen. It anchors the conversation on options and tradeoffs rather than "the engineer said no" or "the engineer said yes and now it's taking forever."

This template is also how you make decisions legible over time. Six months from now, when someone asks why you built it this way, you have a record. This is the lightweight equivalent of an Architecture Decision Record (ADR) for business-facing decisions — see `deciding-solo` for when to write a full ADR.

---

## Pitfalls

**Answering before you understand the need.** The fastest way to build the wrong thing is to start scoping the moment you hear the request. The clarifying questions in Step 1 are not optional.

**Giving one option.** One option is not a choice, it is an order — and it makes you the one responsible for everything. Options distribute ownership appropriately.

**Hiding uncertainty with confident estimates.** If you don't know how long something will take, say "I need two days to spike this before I can estimate it." A confident wrong estimate is worse than an honest range.

**Translating too deep.** You don't need to explain the database schema to explain the risk. If you find yourself more than one level of technical detail below the actual concern ("well, the reason the migration is risky is because of how Postgres handles lock escalation..."), stop and come back up.

**Letting vague requests become vague commitments.** "We'll look into it" or "I'll see what I can do" are not scoped. Someone will come back in two weeks expecting a result. If you're not committing, say so explicitly: "I can give you a proper scope by Friday."

**Treating translation as a one-time event.** Needs change, understanding drifts. A brief sync at the end of every major piece of work — "here's what we built, here's what we learned, here's what this means for the next ask" — prevents silent misalignment from compounding.

---

## Terms used

| Term | Meaning |
|---|---|
| **Three-option move** | Presenting a minimal, recommended, and comprehensive option for any significant ask — forces tradeoff visibility and distributes decision ownership |
| **Underlying need** | The actual problem the requester is trying to solve, as distinct from the solution they named |
| **Technical surface area** | The systems, unknowns, and blast radius a request touches before you know how hard it is |
| **Outcome framing** | Describing technical work in terms of what changes for users or the business, rather than what you're doing under the hood |
| **ADR (Architecture Decision Record)** | A short document capturing a significant technical decision, the options considered, and the rationale — see `deciding-solo` |
| **Spike** | A short, timeboxed exploration to reduce a specific unknown before committing to an estimate |

---

## Going deeper

- **"Staff Engineer" — Will Larson.** The chapters on influence and communication cover how senior ICs create alignment without authority. Directly applicable when you are the only technical voice in the room.
- **"Architecture Decision Records" — Michael Nygard (original blog post).** The template for making decisions legible to your future self and to people who join later. The Ask → Options template in this lesson is its lighter-weight cousin.
- **"Accelerate" — Nicole Forsgren, Jez Humble, Gene Kim.** Uses outcome metrics (lead time, deployment frequency, change failure rate) that translate engineering health into terms executives can actually reason about. Useful for making the case for investment in reliability and tooling.
- **"The Effective Engineer" — Edmond Lau.** The leverage framework (high-impact activities vs. effort) maps well onto the prioritization problem you face as the sole engineer — pairs with lesson `prioritization`.

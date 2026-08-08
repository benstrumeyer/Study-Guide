# Setting the Technical Standard (De-facto CTO)

> You stopped being just the coder the day you became the only engineer — this lesson is about owning that reality on purpose.

**Tier:** Architect · **Lesson handle:** technical-standard

---

## Intuition

Every company has a technical standard. At most companies it emerges from argument, accumulated practice, and a few strong opinions. At yours, it emerges from you — whether you intend it or not.

The choices you make today (what you log, how you deploy, whether you write ADRs, which cloud vendor you commit to) are the company's technical culture. Future hires will inherit them as "how we do things here." Your CEO will repeat them in board decks. Your compliance auditor will audit them.

The Architect rung is not about writing better code. It is about accepting that you are the company's entire technical judgment — and operating with enough intentionality that you do not accidentally build a house nobody else can live in.

Three things shift at this rung:

1. **Horizon** — you stop thinking purely in sprints and start holding a 12-24 month technical picture.
2. **Legibility** — you write down the standards so they outlast you (see [documentation-as-survival](L09-documentation-as-survival.md)).
3. **Succession** — you design for the team that does not exist yet, so you can actually hire and hand off when the time comes.

---

## What's actually happening

### You are making bets the company doesn't know it's making

When you choose Postgres over MongoDB, you are betting on relational data models and SQL literacy for every future hire. When you skip IAM roles and use long-lived AWS keys, you are betting that nobody ever leaves the company with those keys in their `.zshrc`. When you store PII in plaintext because "we'll encrypt it later," you are setting the company's GDPR posture.

None of these are neutral implementation details. They are technical bets with business consequences. Your job at the Architect rung is to make them consciously and to make sure leadership understands what they are buying.

### The de-facto CTO role has four lanes

| Lane | What it means in practice |
|---|---|
| **Technical strategy** | Which bets to make, which to defer, what the 18-month arc looks like |
| **Standards & guardrails** | What the team (now and future) is allowed to do without asking you |
| **Compliance & security posture** | What the company's actual risk stance is — not what they assume it is |
| **Organizational design** | When to hire, who to hire first, how to structure the team |

Most solo engineers run the first two lanes reasonably well. They systematically underinvest in the third and fourth until a breach or a headcount conversation forces it.

### Bus factor as a governance problem

You've been the bus factor of 1 since day one (see [operational-safety](L06-operational-safety.md)). At the Architect rung, you start treating that as a governance risk to report, not just a personal anxiety. Leadership needs to understand: "if I'm unavailable for four weeks, the company cannot ship or respond to incidents." That is a board-level risk. Name it, put it in writing, and tie it to the hiring conversation.

---

## The workflow (copy this)

### Step 1 — Audit your actual technical posture (quarterly)

Do this before writing strategy. You cannot set a standard you haven't named.

**Technical posture audit checklist:**

- [ ] What data do we store? Where? Who has access? Is any of it regulated (PII, PHI, FERPA, GDPR)?
- [ ] What are our current SLAs — implicit or explicit? What is our actual uptime?
- [ ] What are our external dependencies? Which would take us down if they failed today?
- [ ] What would a new engineer need to be productive in < 1 week? Does that documentation exist?
- [ ] What's our blast radius if the production database is deleted right now?
- [ ] Where do secrets live? How many people have production access?
- [ ] What compliance obligations do we have? Are we meeting them?

### Step 2 — Write (and maintain) a one-page technical strategy

Not a 40-slide deck. One page. It answers five questions:

1. Where are we now? (2-3 sentence honest state of the system)
2. Where are we going in 12-18 months? (business goal, not tech goal)
3. What are the 3 biggest technical bets we're making?
4. What are we explicitly NOT doing? (scope control — see [prioritization](L03-ruthless-prioritization.md))
5. What does "done well" look like? (the standard you're holding)

Produce this artifact. It is the primary deliverable of this lesson.

### Step 3 — Set standards before you hire

The worst time to set standards is your second engineer's first week. Do it before you post the job.

**Pre-hire standards checklist:**

- [ ] Code review process (even for a team of two — PRs, what gets approved by who)
- [ ] Deployment pipeline (who can deploy, how, what gates exist)
- [ ] On-call rotation design (even if it's just you until the hire ramps)
- [ ] Incident process (see [operational-safety](L06-operational-safety.md))
- [ ] Security defaults (secrets management, access provisioning, offboarding)
- [ ] ADR process — how decisions get recorded (Michael Nygard's template is the standard starting point)
- [ ] What "good enough to ship" means (linting, test coverage expectations, etc.)

### Step 4 — Run the "first hire" thought experiment before every big architectural choice

Ask: if someone joined next month, would this choice box them into something fragile or leave them room to maneuver? Would they be able to understand the reasoning without calling you?

If no: write an ADR. If the decision is bad: revisit it now, not after the hire.

### Step 5 — Know your hiring trigger

Define it before you need it. Waiting until you're drowning means you hire reactively and clone yourself (the most common mistake).

**Triggers to start a hire process:**

| Signal | What it means |
|---|---|
| You are blocking > 2 business-critical projects simultaneously | Capacity constraint |
| Incidents are going unresolved for > 24h because you're in meetings | Coverage constraint |
| A domain (security, data, infra) has grown past your depth | Expertise constraint |
| Leadership is making important tech-adjacent decisions without you because you're unavailable | Influence constraint |

The first hire is almost never a clone. It is usually a force multiplier in your weakest lane — often infra/DevOps if you're strong on product, or a product engineer if you've been heads-down on infrastructure.

### Step 6 — Transition from solo to team without losing the standard

This is where solo engineers most often fail. They either:

a) Never write anything down, so the new hire operates on vibes, or
b) Write everything down and then ignore the new hire's judgment, making them a pair of hands instead of an engineer

The right path: write the standards, share the reasoning, invite challenge. Your job shifts from "holder of all judgment" to "setter of the environment in which judgment happens."

---

## Produce the artifact

Write a **one-page technical strategy and standards doc**. This is what you hand to leadership in a quarterly review and to your first hire on day one. It should be < 800 words. Use the template below.

---

**TEMPLATE: Technical Strategy & Standards — [Company Name] — [Quarter/Year]**

**State of the system (honest)**
_2-3 sentences. What we have, what state it's in, what the biggest fragility is._

**Where we're going (12-18 months)**
_Tied to a business goal, not a tech goal. E.g. "Support 10x user growth without replatforming" or "Achieve SOC 2 Type II by Q4."_

**Technical bets we're making**
_3 bullet points max. Each one names the bet, the upside, and the cost if it's wrong._

**What we are NOT doing**
_2-3 explicit deferrals. These prevent scope creep and set expectations with leadership._

**Our current compliance and security posture**
_One paragraph. What data we hold, what obligations apply, where we are on them. No sugarcoating._

**The standard**
_What does "done well" look like here? This is your code-review bar, your deployment bar, your documentation bar — in plain English._

**Bus-factor note**
_Honest statement of single-point-of-failure risk. What leadership needs to know and what the mitigation plan is._

**Next hire**
_When (trigger), what role, what it unblocks._

---

Once written: share with your CEO or equivalent. Not for approval — for alignment. You are not asking permission to have a technical strategy. You are making sure leadership knows what technical bets they are funding.

---

## Pitfalls

| Pitfall | What it looks like | The fix |
|---|---|---|
| **Strategy by accident** | You make architectural choices reactively; there is no through-line | Block 2 hours per quarter for the strategy audit and doc |
| **Cloning yourself** | You hire another generalist who works exactly like you; bus factor is still 1 | Hire for your weakest lane, not your strongest |
| **Standards as punishment** | You write standards after something goes wrong, framed as "this should never happen again" | Write standards proactively; frame them as enablement, not blame |
| **The silent CTO** | You know the company is making a bad technical bet but say nothing because it's not your job | It is your job — see [managing-up](L05-managing-up-and-sideways.md) and [boundaries](L07-saying-no-and-boundaries.md) |
| **Gatekeeping as legacy** | You delay hiring or knowledge transfer because your value feels tied to being the only one who knows | Your value is judgment, not information asymmetry. Hoard neither. |
| **Compliance theater** | You put GDPR/SOC 2/HIPAA on a slide without actually doing the work | Name the gap honestly. Leadership cannot act on risks they don't know exist. |
| **Infinite horizon thinking** | The 18-month strategy never touches this quarter | Tie every strategy doc to at least one concrete Q-level deliverable |

---

## Terms used

**ADR (Architecture Decision Record)** — A short document that captures a significant technical decision: the context, the options considered, the decision made, and the consequences. The goal is that future readers (including future you) can understand why, not just what.

**Bus factor** — The number of people who need to be hit by a bus before the project is in serious trouble. As the only engineer, yours is 1. The Architect rung is partly about raising it.

**Compliance posture** — The company's actual stance toward regulatory and contractual obligations (GDPR, HIPAA, SOC 2, etc.) — not what they aspire to, but what they are currently doing.

**Technical strategy** — A written statement of the bets, deferrals, and standards that govern technical work over a medium-term horizon. Different from a roadmap (which is execution) and different from architecture diagrams (which describe structure, not direction).

**Force multiplier** — A hire or tool that makes you more effective rather than simply adding capacity. A DevOps engineer who automates your deploys is a force multiplier; a second generalist who does what you already do is a capacity add.

**De-facto CTO** — The title you don't have but the role you're filling: the person responsible for the company's entire technical judgment, strategy, risk posture, and organizational design.

---

## Going deeper

- **"Staff Engineer" by Will Larson** — The canonical text on operating at high scope without positional authority. The "Setting technical direction" chapter maps directly to this rung.
- **Michael Nygard's ADR template** — [adr.github.io](https://adr.github.io) — the 15-minute practice that prevents the most common "why did we do it this way?" conversations. Use it from day one.
- **"An Elegant Puzzle" by Will Larson** — Covers the organizational design side: when to hire, how to structure teams, and how engineering leadership actually works in practice.
- **OWASP Top 10** — [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten) — if you're setting the security posture, this is the minimum baseline to audit against. Not a substitute for a real security review, but a credible starting point for a solo engineer establishing a security stance.

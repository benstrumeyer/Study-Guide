# Stakeholders and Currencies
> Map who actually touches your proposal, figure out what each of them values, and offer trades in *their* currency — because nobody blocks you out of malice; they block you out of incentives.

**Tier:** 3/10 - Stakeholder Mapper | **Lesson handle:** `stakeholders-and-currencies`

## Intuition

You've built credibility (rung 2). You have a proposal you believe in. You bring it to the platform team's lead and get a flat "we don't have bandwidth for this quarter." Your first instinct is a story about the person: *he's territorial*, *she doesn't get it*, *they're just lazy about tech debt*.

That story is almost always wrong, and worse, it's useless. Even if it were true, "he's territorial" gives you no next move except complaining.

Here's the reframe that this whole rung hangs on: **everyone you need something from is running their own optimization problem.** They have a roadmap they're graded on, an oncall rotation that's burning them out, a promo packet due in March, a boss asking about a metric your proposal doesn't move. When they say no to you, they're saying yes to something else — usually something completely reasonable *from where they sit*.

Cohen & Bradford, in *Influence Without Authority*, built their entire model on this move. Influence, in their framing, is **exchange**: you get what you need by offering something the other person values. Not bribery, not manipulation — the same reciprocity that makes any working relationship function, done consciously instead of accidentally. They call the things people value **currencies**, and the central skill of this rung is learning to see that different people trade in different ones. You've been offering everyone the currency *you* value (technical correctness, long-term architecture health) and wondering why some people don't accept payment in it.

Two skills, then, and they compose:

1. **Stakeholder mapping** — figuring out *who* actually matters to your proposal and what role each person plays (decider, blocker, affected, ally).
2. **Currency reading** — figuring out *what each of those people values*, so you can frame your ask as a trade they'd actually want to make.

Do the first without the second and you have a nice diagram of people you can't move. Do the second without the first and you waste weeks charming people who have no say. Do both and proposals start going through — not because you got smoother, but because you stopped asking people to pay costs for benefits that land elsewhere.

## What's actually happening

### The exchange model, properly attributed

Cohen & Bradford's *Influence Without Authority* (first edition 1989, revised since) is the canonical treatment. Their model rests on a handful of moves:

- **Assume all are potential allies.** This is their phrase, and it's the emotional foundation of the model. The moment you cast someone as an enemy, you stop being curious about their world, you start being adversarial in tone, and they can feel it — which *makes* them an adversary. Treating a blocker as a frustrated potential ally keeps you asking "what would make this work for them?" instead of "how do I get around them?"
- **Clarify your goals and priorities.** Know what you actually need versus what you'd merely like. You can trade away the like-to-haves.
- **Diagnose the other person's world.** Their pressures, their boss's expectations, how they're measured, what their week looks like. Incentives, not character.
- **Identify relevant currencies — theirs and yours.** What do they value? What do you have to offer? (You have more than you think; more below.)
- **Deal with the relationship itself.** Exchange happens inside a relationship with a history and a trust level — which is why rung 2 (credibility) precedes this one. A trade offer from someone with no deposit history reads as a scheme.
- **Influence through give and take.** Make the exchange — sometimes explicitly ("if we take your team's schema migration into our sprint, can your team review our RFC this week?"), more often implicitly, as an accumulated pattern of being someone worth cooperating with.

Cohen & Bradford group currencies into five families. These are theirs, and they're worth memorizing because they function as a checklist when you're stuck on "what could this person possibly want from me":

| Currency family (Cohen & Bradford) | What it covers | Engineering-world examples |
|---|---|---|
| **Inspiration-related** | Vision, excellence, moral/ethical rightness | "This makes the platform something we're proud of"; craftsmanship; doing right by users |
| **Task-related** | Resources, help, information, cooperation | Code review bandwidth, a spike done for them, early access to your data, taking a migration task off their plate |
| **Position-related** | Recognition, visibility, reputation, contacts | Credit in the RFC, their name on the launch email, a shout-out to their director, introducing them to a team they want in with |
| **Relationship-related** | Belonging, acceptance, personal support | Being included early instead of surprised, being listened to, backup during a rough oncall week |
| **Personal-related** | Gratitude, ownership, self-concept, comfort | Autonomy over how their part gets done, less hassle, protecting their time, letting them be the expert |

Notice what's *not* on this list as a universal: technical elegance. It's real — it lives in the inspiration family for people wired like you — but it is one currency among many, and plenty of people you need don't trade in it at all. A director trades in risk reduction and predictability. A burned-out team lead trades in roadmap relief and fewer pages at 3 a.m. A mid-level engineer eyeing senior trades in visible scope and learning. Offering any of them "but the architecture will be cleaner" is offering to pay in a currency they can't spend.

### The stakeholder map: four roles

Before you can read currencies, you need the cast list. For any given proposal, sort people into four roles. The same person can hold more than one, and roles shift as the proposal evolves.

- **Decider** — the person (or small group) who can actually say yes. There is *always* one, even in "consensus-driven" orgs; consensus cultures just hide the decider. Ask: "whose sign-off, if I had it, would end the discussion?" Common staff-engineer failure: pitching enthusiastically to people who nod along but can't approve anything.
- **Blocker** — anyone with a practical veto: the team that must do work they didn't plan, the security reviewer, the architect whose standard you're deviating from, the lead whose system you're touching. Blockers are not villains. A blocker is someone for whom your proposal is currently a **net tax** — Cohen & Bradford would say you haven't yet found a currency exchange that makes it net positive for them.
- **Affected** — people whose work changes if this ships but who don't hold a veto: downstream consumers of your API, the docs team, support. Ignoring them is how proposals pass review and then die in rollout, or how you burn credibility (rung 2) with people you'll need next quarter.
- **Ally** — anyone who benefits, agrees, or owes goodwill. Allies do things you can't: vouch for you in rooms you're not in, tell you what the decider really cares about, co-sign the RFC so it isn't one person's crusade.

```mermaid
flowchart TD
    A[Person touched by your proposal] --> B{Can they say yes\nand end the discussion?}
    B -- Yes --> D[DECIDER\nLearn their decision criteria.\nUsually: risk, cost, alignment with their goals]
    B -- No --> C{Can they stop it —\nveto, required work,\nrequired sign-off?}
    C -- Yes --> E[BLOCKER\nProposal is currently a net tax to them.\nFind the currency that flips the trade]
    C -- No --> F{Does their work change\nif this ships?}
    F -- Yes --> G[AFFECTED\nInform early, absorb their friction,\nor they become blockers later]
    F -- No --> H{Do they benefit,\nagree, or owe goodwill?}
    H -- Yes --> I[ALLY\nGive them a way to help:\nco-sign, vouch, intel]
    H -- No --> J[Not a stakeholder.\nStop spending cycles here]
```

**The role someone plays tells you what to do with them; the currency they value tells you how to do it.**

Two subtleties the flowchart can't show:

1. **Roles are per-proposal, not per-person.** The infra lead who blocked your last migration might be your strongest ally on this one, because this one deletes a service her team hates operating. Re-map every time.
2. **Affected people become blockers when surprised.** The docs team can't veto your API change — until they escalate to their manager that they found out from a changelog. Early inclusion is cheap; late apology is expensive. (This foreshadows rung 5, socializing before the forum; here your job is just to *see* these people on the map.)

### Reading incentives instead of judging character

The handle for this rung: *nobody blocks you out of malice; they block you out of incentives.* Treat that as a working assumption, not a proven fact about every human — you'll occasionally meet genuine bad-faith actors, but they're rare enough that assuming incentives first is right far more often than assuming malice first, and the incentive assumption keeps *you* behaving in ways that preserve the relationship either way.

Practically, reading incentives means answering, for each key stakeholder:

- **What are they graded on?** OKRs, uptime, delivery dates, a specific metric. If your proposal doesn't move their number — or moves it the wrong way by consuming their quarter — you now know the shape of the objection before they voice it.
- **What is currently hurting them?** Oncall pain, a flaky system, a looming deadline, a reorg. Pain is opportunity: if your proposal can absorb some of it, you've found a task-related currency.
- **What are they afraid of?** Being blamed for an outage, missing a commitment, looking uninformed in front of their director. Fear is usually the real content of "I have concerns about this approach." Risk reduction — pilots, rollback plans, staged rollouts — is the currency that answers fear.
- **What do they want next?** Promotion, a bigger charter, to stop doing X. Position-related and personal currencies live here.

You get answers by asking and by listening, not by deducing from your desk. "What would make this quarter easier for your team?" is a legitimate, non-manipulative question, and most people are relieved to be asked.

> **Common misconception:** "Thinking about what people want in exchange is manipulative — good ideas should win on merit." Backwards on both counts. First, *every* successful proposal already involves exchange; the people who seem to win "on merit" have usually done this diagnosis instinctively. Making it conscious doesn't make it dishonest — what makes exchange dishonest is misrepresenting what you're offering, hiding costs, or exploiting someone's situation. Cohen & Bradford's model is symmetric and open: you can literally tell the other person "here's what I need, here's what I think you need, here's a trade" and the model still works. Manipulation dies in daylight; exchange survives it. Second, "merit" is not currency-neutral — a technically superior design that torches another team's quarter has real negative value to them, and pretending otherwise is its own kind of dishonesty about costs.

### Reciprocity without scorekeeping

The exchange model can curdle into something gross: a ledger where every favor is logged and invoiced. Don't run it that way, for one principled reason and one practical one.

Principled: people can smell a transactional operator, and it poisons the relationship-related currencies (trust, belonging) that make everything else cheaper.

Practical: the accounting never balances anyway. Favors are paid forward, sideways, and years later. The senior engineer whose migration you unblocked in 2024 mentions your name in a calibration meeting in 2026. You can't invoice that; you can only be the kind of colleague it happens to.

The working posture: **give first, give often, track nothing precisely, but stay roughly aware of relationships that have gone one-directional.** If you've done six favors for a team that has never once reviewed your RFCs on time, that's not a ledger violation — it's diagnostic information that you haven't found a currency they value, or that the relationship needs a direct conversation. Cohen & Bradford treat chronic non-reciprocation as a signal to renegotiate the relationship openly, not to sulk or retaliate.

## The workflow (copy this)

When you have a proposal that needs other people's yes — an RFC you're about to write, a migration you want funded, a standard you want adopted — run this before you pitch anyone:

1. **Write the one-sentence ask.** "I need X from Y by Z." If you can't fill in Y, you don't have a stakeholder problem yet, you have a clarity problem. → *Verify: a colleague reading the sentence knows exactly what a yes looks like.*
2. **List everyone the proposal touches.** Brainstorm wide: approvers, teams doing work, teams absorbing change, oncall owners, adjacent leads, your own manager. → *Verify: for each person/team, you can say in one clause how the proposal touches them. If you can't, they're off the map.*
3. **Assign roles.** Decider / blocker / affected / ally, using the flowchart above. Force yourself to name **one** decider (or a named decision forum). → *Verify: you can answer "whose sign-off ends this?" without hedging.*
4. **Diagnose currencies for the decider and every blocker.** For each: what are they graded on, what hurts, what do they fear, what do they want next? Mark each answer as **known** (they told you / it's public) or **guessed**. → *Verify: at least one *known* entry per key person. All guesses = you need conversations, not a pitch.*
5. **Have the diagnostic conversations.** For each all-guess stakeholder, book 20 minutes with no pitch. Ask about their quarter, their pain, their priorities. You're gathering, not selling. → *Verify: you learned at least one thing that changes how you'd frame the ask.*
6. **Design the trade for each blocker.** What can you offer from the five currency families that makes the proposal net-positive *in their terms*? Cheap-for-you, valuable-for-them is the sweet spot: sequencing the rollout around their launch, doing the spike they'd otherwise own, putting their name on the doc, cutting the part they hate. → *Verify: you can state each blocker's version of "what's in it for us" in words they would recognize as their own concerns.*
7. **Reframe the pitch per audience.** Same proposal, different lead paragraph: risk and cost for the director, oncall relief for the platform lead, learning and scope for the engineer who'd build it. Framing, not spin — every version true, each leading with the currency that audience values. → *Verify: no pitch leads with a benefit the listener doesn't personally receive.*
8. **Activate allies with specific asks.** "Support this" is unusable; "co-sign the RFC," "mention it in your staff meeting," "tell me what the platform director will object to" are usable. → *Verify: each ally has one concrete task.*
9. **Revisit the map when anything shifts.** Reorg, new objection, scope change — roles and currencies move. → *Verify: map has a last-updated date and it isn't stale.*

Steps 1–4 are an hour of thinking. Step 5 is a week of coffees. Engineers routinely skip all of it and spend the *month* the skipping costs on rework, relitigating, and escalations.

## Produce the artifact

Build a **stakeholder-and-currency map** for a real proposal you're carrying right now (or the most recent one that stalled). Private document — its bluntness is its value, so it goes nowhere shared. Format:

```markdown
# Stakeholder map: <proposal name>          (updated: <date>)
Ask: I need <X> from <Y> by <Z>.

| Who | Role | Graded on | Current pain | Fears | Wants next | Currency to offer | Known/Guessed | Next step |
|-----|------|-----------|--------------|-------|-----------|-------------------|---------------|-----------|
| Priya (Dir. Platform) | Decider | Platform reliability OKR | Two Sev1s last month | Another visible outage | Bigger infra charter | Staged rollout + rollback plan; frames as reliability win | Known (staff mtg notes) | 1-pager leading with risk plan |
| Marco (Lead, Payments) | Blocker | Q3 checkout latency | Oncall load, 2 engs down | Migration eating his quarter | Headcount case | We staff the payments-side migration; his team reviews only | Guessed | 20-min diagnostic coffee — no pitch |
| Docs team | Affected | — | — | Surprise API changes | — | Early draft + 2-week notice | Known | Heads-up this week |
| Sam (Staff, Infra) | Ally | — | Hates the legacy service too | — | Wants it deleted | Co-authorship | Known | Ask to co-sign RFC |
```

Requirements for a passing artifact:

- Real names, real proposal — a hypothetical teaches you nothing about your actual org.
- Exactly one decider row (or one named forum).
- Every blocker row has a currency-to-offer entry drawn from a *different* family than "technical correctness."
- Every "Guessed" row has a diagnostic conversation as its next step.
- Then actually book the first diagnostic conversation. The map is scaffolding; the conversation is the work.

### Worked example: the same ask, three currencies

The scenario: you (staff engineer, product org) want to kill a legacy internal auth service and move everyone to the platform team's newer one. Watch the same proposal get three different lead paragraphs.

**Take 1 — to Marco, the blocking team lead (currency: roadmap relief + oncall pain):**

> **You:** Before I pitch you anything — how's the quarter looking for your team?
> **Marco:** Brutal. Two people out, checkout latency OKR, and we're still getting paged for that auth-token refresh bug weekly.
> **You:** That refresh bug is in legacy-auth, right? Here's my actual agenda: I want legacy-auth gone by Q4. If my team takes the entire payments-side migration — we write the code, you only review — the refresh bug dies with the service. Your cost is maybe three review days. Your quarter doesn't move.
> **Marco:** ...Who's absorbing the risk if the migration breaks token issuance?
> **You:** Us. Staged rollout, your service flag-gated last, rollback documented before we touch anything.
> **Marco:** Send me the plan. If it reads like that, I'm in.

Marco was never anti-migration. He was anti-*paying for it*. Task-related currency (labor), personal currency (pages stop), fear answered (risk stays with you).

**Take 2 — to Priya, the deciding director (currency: risk reduction + her metric):**

> **You:** One-pager version: legacy-auth caused two of last quarter's Sev1s. Retiring it removes our top reliability risk. Migration is staged over six weeks, each service behind a flag with tested rollback, payments last. I need your sign-off and about 30% of one engineer from platform for the cutover reviews.
> **Priya:** What happens if the cutover fails mid-quarter?
> **You:** Flag flips back in under a minute; we've rehearsed it on the two lowest-traffic services first. Worst case is a delayed timeline, not an outage.
> **Priya:** Fine. Put it through the RFC process and cc me.

No architecture lecture. Priya's currencies are her reliability OKR and not being surprised. The pitch is *shaped* like her decision criteria.

**Take 3 — to Sam, the ally (currency: shared inspiration + a specific ask):**

> **You:** You've wanted legacy-auth dead for two years. It's happening — Priya's on board, Marco's in if the plan holds. Two asks: co-sign the RFC so this isn't one product engineer's crusade, and tell me what the infra folks will object to before they object.
> **Sam:** Gladly. And they'll object to the token-format change — lead with the compat shim or the thread derails in the first hour.

Same proposal, three true framings, three currencies. That's the whole skill.

## Pitfalls

- **Pitching everyone in your own currency.** The default failure. You value technical soundness, so every pitch leads with it, and it lands only on the two people wired like you. Diagnose first, frame second.
- **Mapping people you like instead of people who matter.** It's comfortable to spend your influence budget on friendly allies and avoid the skeptical blocker. The map exists precisely to force attention onto the uncomfortable rows.
- **No named decider.** If your map has five "sort of deciders," you haven't finished step 3, and your proposal will float through meetings collecting feedback forever. Someone can end this discussion. Find out who.
- **Treating the blocker as the enemy.** The moment you're strategizing *around* someone instead of diagnosing their world, you've left the Cohen & Bradford model and entered politics-as-warfare — and people can tell. Assume potential ally, always, until they've conclusively proven otherwise.
- **Explicit scorekeeping.** "I reviewed three of your PRs, so you owe me an RFC review" is technically exchange and socially poison. Keep reciprocity implicit and generous; renegotiate openly only when a relationship has gone chronically one-way.
- **Confusing framing with spin.** Every framing you offer must be true and must survive all audiences hearing all versions. If Priya reading your Marco pitch would feel misled, it's not framing anymore.
- **Diagnosing from your desk.** Guessed currencies are hypotheses, not intel. The 20-minute no-pitch conversation is irreplaceable, and most engineers skip it because it feels inefficient. It is the single highest-leverage step in the workflow.
- **Mapping once, then never again.** A reorg or a new quarter can turn your decider into a bystander and your ally into a blocker. Stale maps are worse than no map because they feel authoritative.
- **Forgetting the affected.** They can't veto, so they fall off the map — until they escalate the surprise. Cheap early heads-ups prevent expensive late apologies, and they're rung-2 deposits besides.

## Terms used

- **Exchange model** — Cohen & Bradford's core claim in *Influence Without Authority*: influence works through reciprocal trade of things people value, inside a relationship.
- **Currency** — Cohen & Bradford's term for anything a person values that can be part of an exchange; grouped into inspiration-, task-, position-, relationship-, and personal-related families.
- **Stakeholder** — anyone your proposal touches: they decide it, can stop it, are changed by it, or can help it.
- **Decider** — the person or named forum whose yes ends the discussion.
- **Blocker** — a stakeholder with a practical veto, for whom the proposal is currently a net tax.
- **Affected** — stakeholders whose work changes but who hold no veto; become blockers when surprised.
- **Ally** — a stakeholder who benefits or agrees and can vouch, co-sign, or supply intel.
- **Assume all are potential allies** — Cohen & Bradford's foundational stance: treat resistance as un-negotiated exchange, not enmity.
- **Reciprocity** — the give-and-take underlying exchange; healthy when generous and untracked, unhealthy as a ledger.
- **Diagnostic conversation** — a short, no-pitch meeting whose only goal is learning a stakeholder's pressures and priorities.
- **Framing (vs spin)** — leading with the true benefit the listener values; becomes spin when a version wouldn't survive other audiences hearing it.

## Going deeper

- **Cohen & Bradford, *Influence Without Authority*** — the source for everything in this lesson labeled with their name: the exchange model, the currency families, "assume all are potential allies." The book's worked chapters on influencing your boss and cross-functional peers map directly onto staff-engineer life.
- **Will Larson, *Staff Engineer: Leadership Beyond the Management Track*** — the "being right isn't enough" thread from rung 1 continues here; Larson's material on managing your promotion and working with authority figures is applied currency-reading.
- **Cialdini, *Influence*** — the reciprocity principle from the psychology side; useful background, but note Cialdini catalogs compliance levers while Cohen & Bradford build working relationships. Staff engineers need the latter.
- **Fisher & Ury, *Getting to Yes*** — "focus on interests, not positions" is the negotiation-theory sibling of currency diagnosis; a blocker's *position* is "no," their *interest* is "my quarter survives."
- Rung 4 (the design doc) assumes you've done this rung: a doc's option-comparison and risk sections are stakeholder currencies rendered in prose. Rung 5 (socializing 1:1) is this rung's map put into motion. Rung 8 (cross-team alignment) is this rung at organizational scale, where the stakeholders are whole teams with institutional currencies.

## Check yourself

1. Name Cohen & Bradford's five currency families and give an engineering example of each.
2. A team lead keeps deprioritizing the integration work your project needs from her team. Walk through the incentive-reading questions you'd ask (about her, not to her) before your next conversation — and what's the first thing you'd actually do?
3. What distinguishes a blocker from an affected stakeholder, and what's the standard failure mode with affected stakeholders?
4. Your proposal map has three people who "kind of need to approve it." What's wrong, and what question resolves it?
5. When does tailoring your pitch per audience cross from framing into spin? State the test.

<details><summary>Answers</summary>

1. **Inspiration-related** (vision, excellence — "this makes the platform something we're proud of"); **task-related** (resources, help, information — doing the spike for them, lending review bandwidth); **position-related** (recognition, visibility — their name on the RFC, credit to their director); **relationship-related** (belonging, support — early inclusion, backup during a rough oncall); **personal-related** (gratitude, autonomy, comfort — fewer pages, control over how their part gets done).
2. What is she graded on this quarter, and does my ask move that number or consume the capacity that does? What is currently hurting her team (oncall, attrition, a deadline)? What is she afraid of (missing a commitment, an outage on her watch)? What does she want next? First action: book a short diagnostic conversation with no pitch — most or all of your current answers are guesses, and guesses aren't intel.
3. A blocker holds a practical veto (required sign-off, required work, ownership of a touched system); an affected stakeholder's work changes but they can't stop you. The failure mode: because affected people can't veto, they get ignored — then they're surprised late, escalate, and convert into blockers at the most expensive possible moment. Cheap early heads-ups prevent this.
4. You haven't found the real decider — the map has diffuse "sort-of approvers," which is why the proposal floats through meetings collecting feedback without converging. The resolving question: "whose sign-off, if I had it, would end this discussion?" Even consensus cultures have an answer; they just hide it.
5. The test is symmetry and survivability: every audience-specific version must be true, and each version must survive every *other* audience hearing it. Leading with oncall relief for the team lead and risk reduction for the director is framing (both true, both survivable). If any listener would feel misled on reading another listener's version, it's spin.

</details>

## TL;DR

- Influence is **exchange** (Cohen & Bradford): you get yes by offering something the other person values — a *currency* — not by repeating your own reasons louder.
- Five currency families: inspiration, task, position, relationship, personal. Technical elegance is one currency, not the universal one.
- Map every proposal into four roles: **decider** (name exactly one), **blockers** (net-taxed until you design a trade), **affected** (surprise turns them into blockers), **allies** (give them specific asks).
- **Assume all are potential allies** — resistance is un-negotiated exchange, not malice. Read incentives (graded-on, pain, fears, wants-next) instead of judging character.
- Mark every currency read as *known* or *guessed*; convert guesses via 20-minute no-pitch diagnostic conversations — the highest-leverage step most engineers skip.
- Re-frame the same true proposal per audience, leading with the currency each listener values; the spin test is whether every version survives every audience hearing it.
- Reciprocity: give first, track nothing precisely, renegotiate openly if a relationship goes chronically one-way. No ledgers.
- Artifact: a private stakeholder-and-currency table for a live proposal — real names, one decider, a non-technical currency per blocker, and the first diagnostic coffee actually booked.

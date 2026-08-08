# Influence vs Authority
> The org chart shows who can say no; influence is how you get to yes.

**Tier:** 1/10 - See the Game | **Lesson handle:** `influence-vs-authority`

## Intuition

Picture two engineers proposing the exact same thing: split the monolith's billing module into its own service before the next compliance audit.

The first is an engineering manager. She puts it on her team's roadmap, assigns two engineers, and it happens. That's **positional authority** — the org chart grants her the right to direct certain people's time. Notice how narrow it is: she can direct *her* team. The moment the billing split needs the platform team's deploy pipeline changed, her authority runs out and she's negotiating like everyone else.

The second is a staff engineer. Nobody reports to him. He can't put anything on anyone's roadmap. If the billing split happens, it happens because he made a case that the right people found compelling, in the right order, at the right time — and because when he's said "this matters" in the past, he's been right often enough that people lean in instead of tuning out. That's **influence**: the ability to change what people decide to do, without any right to compel them.

Here's the part that surprises engineers stepping into senior and staff roles: the second path isn't the consolation prize. It's the more powerful one. Authority is bounded by the reporting line and evaporates when you change teams. Influence compounds, crosses org boundaries, and — done well — keeps working when you're not in the room. Will Larson makes this point throughout *Staff Engineer*: the staff role is defined almost entirely by work that requires influence, because the interesting problems (architecture, technical direction, cross-team migrations) never fit inside one reporting line.

The uncomfortable corollary: technical correctness is an input to influence, not a substitute for it. Larson has a chapter title that should be tattooed on every senior engineer's forearm: *being right isn't enough*. This lesson is about internalizing why, and learning to see the actual game being played — because you can't win a game you don't know you're in.

## What's actually happening

### Two different power sources

Authority and influence are both ways to change what other people do, but they run on different fuel and fail in different ways.

| | Positional authority | Influence |
|---|---|---|
| **Source** | The org chart; granted by the company | Earned track record, relationships, trust |
| **Who it works on** | Direct and indirect reports | Anyone, including your boss's boss and peer teams |
| **What it can compel** | Task assignment, priorities, approvals | Nothing — it can only persuade |
| **Speed** | Fast ("do this") | Slower up front (cases, conversations) |
| **Durability of the outcome** | Compliance: people do the minimum letter of the order | Commitment: people execute with judgment and care |
| **What happens when it's overused** | Resentment, malicious compliance, attrition | It can't really be overused — but it *can* be spent (see Tier 2) |
| **Portability** | Zero — vanishes on reorg or job change | High — follows you and your reputation |
| **Range** | Ends at the reporting line | Ends where your credibility ends |

**The table's takeaway: authority buys compliance inside a boundary; influence buys commitment across boundaries — and commitment is what technical work actually needs.**

That compliance-vs-commitment row deserves a beat. Software is judgment work. An engineer complying with an order to "migrate to the new service" will do the literal migration and step over every landmine they noticed on the way, because noticing wasn't in the order. An engineer who is *committed* — who was persuaded the migration matters — files the bugs, fixes the docs, and warns the next team. Even managers with real authority rely on influence for anything that matters, because you cannot order someone into caring. This distinction between commitment and compliance is a running theme in Cohen and Bradford's *Influence Without Authority*, and it's why they argue influence is the primary skill even for people who *have* authority.

### Why the staff role runs on influence

Look at what staff-plus engineers are actually asked to do: set technical direction, lead migrations that touch a dozen teams, kill zombie projects, raise engineering quality. Every one of those crosses reporting lines. There is no org chart shape where "the person who owns technical direction" has authority over everyone technical direction touches — that person would be the CTO, and even the CTO of a 500-person org can't decree a migration into existence at the level of detail that makes it succeed.

So the org deliberately creates roles — staff, principal, distinguished — whose whole job is leadership *without* a reporting line. The title gets you into the room (Larson calls the ability to attend the important meetings one of the concrete perks of the title). What you do in the room, the title cannot help you with.

### How decisions actually get made

Here's the model shift that separates people who navigate orgs well from people who get blindsided.

The naive model: decisions are made in the official forum. The architecture review board meets Thursday, everyone reads the doc, the best argument wins, a decision is recorded.

The real model: the official forum is usually where a decision is **ratified**, not where it's **made**. It got made earlier — in a 1:1 where a director voiced a worry, in a hallway conversation where two leads agreed the timing was wrong, in the slow accumulation of opinions people formed while half-reading the doc the night before. By Thursday, most attendees walk in with a position. The meeting mostly measures how the pre-existing positions net out.

This isn't corruption or politics-in-the-bad-sense. It's how groups of busy humans work. Nobody changes a strongly held position live, in public, in front of peers — the social cost of visibly backing down is too high, and there's no time to genuinely process new information. Minds change in low-stakes, private settings where nobody has to defend their ego. (Tier 5 of this guide is entirely about exploiting this legitimately.)

```mermaid
flowchart TD
    A[You have a proposal] --> B{Where do you take it first?}
    B -->|Straight to the big meeting| C[Attendees hear it cold]
    C --> D[Objections arrive live, in public]
    D --> E[Objectors must defend positions publicly]
    E --> F[Positions harden; decision deferred or lost]
    B -->|1:1s with key people first| G[Objections arrive early, in private]
    G --> H[You fix real flaws; objectors feel heard]
    H --> I[Meeting ratifies what most attendees already accept]
    F -.->|What most engineers conclude| J["Politics beat my correct idea"]
    I -.->|What actually happened| K[The decision was made before the meeting - by you]
```

**The diagram's takeaway: the formal forum ratifies decisions that were really made in the private conversations before it — so route your proposal through those conversations first.**

You don't have to like this. You do have to see it. An engineer who believes the naive model brings their best argument to the meeting, watches it lose to a weaker one, and concludes the org is broken. An engineer who sees the real model does their arguing *before* the meeting and watches the forum wave the proposal through.

### The lone correct engineer

The signature failure mode of Tier 0 — the state this whole guide exists to get you out of — is the **lone correct engineer**. You've met this person. You may have been this person. The profile:

- They are, on the technical merits, usually right.
- They believe correctness should be sufficient — that needing to persuade people is a defect in the org, beneath them, or "politics."
- Their proposals arrive as finished verdicts ("we should obviously use X") rather than cases built for a specific audience.
- When ignored, they escalate rhetoric instead of changing strategy: more Slack essays, more urgency, more "I've been saying this for months."
- Their track record becomes self-fulfilling: because their proposals die, they have no shipped wins to point to, so the next proposal is even easier to dismiss.
- Terminal stage: bitter, ignored, and — the cruelest part — *right*. Being right about the outage that their unheeded warning predicted buys them nothing, because "I told you so" is a withdrawal from an account that was already empty.

The lone correct engineer's mistake isn't technical or even social — it's a **model error**. They think the game is "produce correct answers" when the game is "cause the org to act on correct answers." Those are different jobs. The second one includes the first, plus: knowing who has to agree, what those people care about, what it costs them to say yes, and in what order to ask. That surrounding work is not overhead diluting the real engineering. At staff level, it *is* the real engineering, because an unadopted right answer has exactly the same effect on production as no answer.

> **Common misconception:** "Influence is politics, and politics is manipulation — I'd rather stay pure and just be right." This conflates three different things. *Manipulation* is getting people to act against their own interests through deception. *Politics* (pejorative sense) is advancing yourself at the org's expense. *Influence* is helping people with different incentives and incomplete information converge on a good decision — which requires understanding what they care about and making the case in those terms. Cohen and Bradford's entire model is built on the premise that influence done right is mutually beneficial exchange between people who are allies, not marks. Refusing to do it doesn't keep you pure; it just guarantees the decisions get made by people who showed up.

### Influence is earned, not granted

One more foundation stone before the workflow. Authority arrives with the job offer. Influence arrives on no particular schedule, as a side effect of things you did: commitments kept, calls that turned out right, mistakes owned honestly, help given without an invoice attached. You cannot demand it, and a title cannot confer it — every engineer has watched a new senior hire discover that their previous company's credibility didn't transfer, and every engineer has watched some untitled person whose opinion inexplicably moves every technical decision on the floor. That person banked years of deposits.

This has a practical consequence for anyone new in a role: **your influence starts near zero regardless of your title, and asking big before you've earned big fails.** Tier 2 covers the banking mechanics. For now, the point is just that influence is a *stock* you accumulate, not a *feature* you're issued.

## The workflow (copy this)

This is the Tier 1 workflow: not yet how to *run* an influence campaign (that's Tiers 3-9), but how to **see the game correctly** before your next proposal, so you stop playing the lone-correct-engineer strategy by default.

1. **Name the decision and the decider.** Write one sentence: "The decision is ___, and the person/group who can actually make it stick is ___." → verify: you can name a human or a specific forum, not "the org" or "leadership."
2. **Audit your power source.** Ask: do I have authority here (do these people report to me)? Almost always the answer is no. → verify: you've consciously registered "this is an influence problem, not a directive," so you stop drafting the Slack message that reads like an order.
3. **Map where the decision will really be made.** For the formal forum that will ratify it, list who walks in already holding a position, and where those positions will have formed (prior projects, a bad outage, their manager's priorities, a hallway chat). → verify: for each key attendee you can finish "they will walk in believing ___ because ___."
4. **Locate your credibility with each of them.** For each key person: have they seen you deliver? Do they know you at all? → verify: an honest per-person label — *strong*, *neutral*, *unknown*, or *damaged*. "Unknown" means your first conversation with them cannot also be your first ask.
5. **Check the correctness trap.** Ask: "If I am 100% right on the merits and do nothing else, does this proposal succeed?" If the honest answer is no — it's no — then list what *besides* being right the yes requires: whose costs go up, whose roadmap it touches, who got burned by something similar. → verify: a written list of at least the top two non-technical obstacles.
6. **Choose the first conversation, not the first meeting.** Decide which single person you'll talk to 1:1 before anything goes to a group — usually either the decider or the most likely objector. → verify: a scheduled 30 minutes with a human, and *no* group meeting invite, mass Slack post, or "proposal doc" blasted to a channel yet.

This workflow feels slow the first time. It's one hour of thinking that routinely saves the three-month death march of relitigating a proposal that got ambushed in its first meeting.

## Produce the artifact

Do this for a real, live situation — a proposal you currently want to make at work (or the most recent one that stalled).

**Artifact: a one-page "Decision Map"** in your notes, four sections:

1. **The decision** (one sentence) and **the decider** (a name).
2. **The two ledgers.** Two columns: *Authority I have here* (usually a short, humbling column) and *Influence I have here* (people who'd take your call seriously, and why — cite the specific deposit: "fixed their oncall hell in March").
3. **The real decision path.** Where will this actually get decided vs ratified? List the 3-5 people whose walk-in positions determine the outcome, and one line each on what that position likely is and why.
4. **The correctness-trap check.** Complete this sentence honestly: "Even if I'm completely right, this fails unless ___." List every blank you can find.

Then — the step that makes it real — **show the map to one trusted colleague** who knows the terrain and ask two questions: "Whose position did I get wrong?" and "Who did I leave off?" Their corrections are the lesson. Most first drafts of a decision map are fiction about how the author wishes the org worked; the second draft starts describing the org that exists.

Success criteria: a named decider, at least three walk-in positions predicted with reasons, at least two non-technical failure conditions identified, and one correction you accepted from your colleague.

## Pitfalls

**Treating the title as the influence.** New staff engineers often assume the promotion came with persuasive power. It came with *access* — meetings, docs, context. Watch what happens when a newly hired staff engineer says "we should do X" in week two: polite nods, no motion. The title opened the room; only earned credibility moves it.

**Contempt for the game.** The engineer who says "I shouldn't *have* to lobby people, the data speaks for itself" is making a factual error, not a moral stand. Data has never once spoken for itself; a human always speaks for it, and how well they speak determines what happens. Contempt for that reality reads as contempt for colleagues, which costs you the very influence you're refusing to build.

**The stealth order.** Engineers without authority sometimes phrase requests as directives anyway — "Platform team needs to prioritize the queue migration this sprint" dropped in a public channel. You've now made a demand you can't enforce, in public, creating a cheap opportunity for someone to demonstrate that you can't. Even when it works once, it's borrowing against goodwill at a terrible interest rate.

**Confusing being heard with being agreed with.** People will nod along in your 1:1 out of politeness, and you'll walk into the forum counting yeses you don't have. A position isn't real until the person has said it *to someone else* or acted on it. (Tier 5 covers testing for genuine agreement.)

**Mistaking the ratification forum for the battlefield.** Preparing an airtight live presentation for the architecture review, while doing zero prior socializing, is optimizing the wrong stage. If the review meeting is the first time key people hear the idea, you've chosen the venue where minds are most expensive to change.

**Over-rotating into pure politics.** The opposite failure exists: engineers who learn this lesson and conclude relationships are everything, merits are nothing. Influence without substance is a bubble — it pops the first time someone audits your track record. Correctness isn't sufficient, but it's still necessary; it's the collateral behind every credibility deposit you'll make in Tier 2.

## Terms used

- **Positional authority** — the power to direct others' work granted by the org chart; bounded by the reporting line.
- **Influence** — the earned ability to change what people decide, without any power to compel them.
- **Compliance vs commitment** — doing the letter of what was asked vs executing with genuine judgment and care; a central distinction in Cohen & Bradford's *Influence Without Authority*. Authority can buy the first; only influence buys the second.
- **Staff-plus** — engineering roles at and above staff level (staff, principal, distinguished), characterized by leadership without reports; mapped in Will Larson's *Staff Engineer*.
- **"Being right isn't enough"** — Larson's framing (in *Staff Engineer*) of the gap between having the correct answer and getting the org to act on it.
- **Ratification vs decision** — the distinction between the formal forum where a choice is recorded and the earlier informal conversations where positions actually formed.
- **Lone correct engineer** — the failure mode of relying on correctness alone: technically right, organizationally inert, increasingly bitter.
- **Decision map** — this lesson's artifact: a one-pager naming the decider, your authority/influence ledgers, walk-in positions, and non-technical failure conditions.

## Going deeper

- **Will Larson, *Staff Engineer: Leadership Beyond the Management Track*** — especially the chapters on "Being visible," "To lead, you have to follow," and "Being right isn't enough" (titles per the book's *Getting the title where you are* and operating sections). The definitive map of what staff-plus work actually consists of. Also freely browsable at staffeng.com alongside the interview series.
- **Allan R. Cohen & David L. Bradford, *Influence Without Authority*** — the canon this guide's Tier 3 is built on. Read at minimum the exchange-model chapters; the "assume all are potential allies" reframe alone repays the book's price.
- **Camille Fournier, *The Manager's Path*** — the "Staff/Principal" material is short but sharp on how senior IC leadership differs from management authority; useful contrast for this lesson's table.
- **Tanya Reilly, "Being Glue" (talk & essay)** — previewed here, central in Tier 10: the unglamorous coordination work that influence runs on, and why it must be made visible.
- Next rung: **[L02 — Credibility Deposits](./L02-credibility-deposits.md)** — influence is earned, so Tier 2 is the earning mechanics: the account, the say-do ratio, deposits before withdrawals.

## Check yourself

1. Give three concrete differences between positional authority and influence — including one about the durability or quality of the outcome each produces.
2. Why does the formal decision forum (architecture review, planning meeting) rarely change anyone's mind, and what does that imply about where your persuasion effort should go?
3. Describe the "lone correct engineer" failure mode: what model error is it built on, and what is its self-fulfilling dynamic?
4. A colleague says: "Building influence is just office politics — I'd rather let my work speak for itself." Steel-man their concern, then explain what they're getting wrong.
5. In this lesson's workflow, why is step 6 "choose the first conversation" rather than "schedule the kickoff meeting"?

<details><summary>Answers</summary>

1. Any three of: authority comes from the org chart, influence is earned; authority only works down the reporting line, influence works in any direction including on peers and superiors; authority can compel, influence can only persuade; authority produces *compliance* (minimum letter of the request) while influence produces *commitment* (execution with judgment and care) — the durability/quality difference; authority vanishes on reorg or job change, influence is portable and compounds.

2. Because nobody reverses a strongly held position live, in public, in front of peers — the social cost of visibly backing down is high and there's no room to genuinely process new arguments. Positions form earlier, in private, low-stakes settings. Implication: spend your persuasion effort in 1:1 conversations *before* the forum, and treat the forum as ratification of positions you've already shifted.

3. Model error: believing the game is "produce correct answers" when it's "cause the org to act on correct answers." The lone correct engineer ships verdicts instead of cases, escalates rhetoric instead of changing strategy when ignored, and treats persuasion as beneath them. Self-fulfilling dynamic: because their proposals die, they accumulate no visible wins, so their credibility stays low, so the next proposal is even easier to ignore — ending in someone who is bitter, sidelined, and technically right about the disasters nobody let them prevent.

4. Steel-man: some influence-flavored behavior really is bad — self-promotion at the org's expense, manipulation, decisions made on relationships instead of merits; wanting no part of that is honorable. What they're missing: influence, manipulation, and self-serving politics are three different things. Influence as Cohen & Bradford define it is mutually beneficial exchange — understanding what colleagues value and making the case in those terms so a good decision gets made. Work never speaks for itself; a human always speaks for it. Opting out doesn't preserve purity, it just cedes the decisions to whoever shows up — and reads as contempt for colleagues besides.

5. Because the whole point of Tier 1 is that group forums harden positions while private conversations change them. A kickoff meeting exposes the idea cold to everyone simultaneously — maximizing public, expensive objections. One 1:1 with the decider or the likeliest objector harvests the real flaws cheaply, privately, and before any position is publicly staked.

</details>

## TL;DR

- Authority is granted by the org chart, compels only your reports, and buys compliance. Influence is earned, works on anyone, and buys commitment — which is what judgment work actually needs.
- Staff-plus roles are *designed* to lead without a reporting line; the title gets you into the room, and nothing more (Larson, *Staff Engineer*).
- Being right isn't enough: the job is not producing correct answers, it's causing the org to act on them.
- Formal forums ratify decisions; the decisions are really made in the 1:1s and hallways beforehand. Argue there.
- The "lone correct engineer" is the canonical failure mode: right, ignored, bitter — a self-reinforcing spiral of dead proposals and empty credibility.
- Influence is not manipulation or dirty politics; done right it's mutually beneficial exchange (Cohen & Bradford). Opting out just hands decisions to whoever shows up.
- Influence is a stock, earned through deposits over time — it starts near zero regardless of title (banking mechanics: next rung).
- Before your next proposal: name the decider, audit which power source you actually hold, predict walk-in positions, list the non-technical failure conditions, and book one 1:1 — not one meeting.

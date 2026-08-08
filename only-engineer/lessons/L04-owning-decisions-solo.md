# Owning Decisions Without a Team to Check You

> When no one can sanity-check you, you have to build the sanity-check into the process itself.

**Tier:** Core · **Lesson handle:** deciding-solo

---

## Intuition

Every engineering team has a social error-correction mechanism: pull request comments, design reviews, the senior engineer who raises an eyebrow, the hallway conversation that saves you from a bad call. You have none of that. When you ship a decision — architectural, vendor, build-vs-buy, technology stack — it lands in production unchalleneged by anyone who can read code.

That is not permission to move recklessly. It is a mandate to manufacture the review process yourself.

The two failure modes to avoid:

| Failure mode | What it looks like | Cost |
|---|---|---|
| Analysis paralysis | Three weeks of research, no decision, stakeholders losing confidence | Opportunity cost, erosion of trust |
| Cowboy commitment | Ship the clever thing fast, lock yourself into an irreversible bet | Months of rework, possible existential risk |

The target is the narrow band between them: **a documented, time-boxed, reversibility-aware decision made with deliberate external input**.

---

## What's actually happening

### You are both the proposer and the approver

On a team, the person who wants to adopt Kafka doesn't also approve the RFC. That check is gone. Your brain will rationalize its own preferences; the same person who wants the exciting new tool is the person approving it. This is not a character flaw — it is a structural problem that requires a structural solution.

### Your time is the actual constraint

Build-vs-buy debates usually stall on "what's cheaper." That framing is wrong when you are a team of one. The honest question is: **what consumes fewer hours of the scarcest resource in the company — your engineering time?** A $500/month SaaS that you never touch again is almost always cheaper than six weeks of building and six months of maintaining an equivalent internal service, even if the raw dollar math says otherwise.

### Reversibility is your primary risk dial

You cannot perfectly predict which decisions will matter in two years. What you can do is **default to reversible choices**, so that when you are wrong — and you will be — the correction is a migration, not a rewrite. The cost of reversibility is usually low (a small abstraction layer, a feature flag, a vendor with data-export). The insurance value is high.

### Writing the decision down creates accountability to your future self

An Architecture Decision Record (ADR) is not bureaucracy. It is a time-capsule that lets future-Ben (or the first hire you bring on) understand *why* the codebase looks the way it does, without having to reconstruct your reasoning from git blame. It also forces you to articulate the tradeoffs before committing — which reliably surfaces the holes in your thinking.

---

## The workflow (copy this)

### Step 1 — Detect that a real decision is in front of you

Not every choice needs this process. A decision warrants the full workflow if any of the following are true:

- It is hard to reverse (changes the data model, locks in a vendor contract, shifts the deployment architecture)
- It affects reliability or security in a non-trivial way
- It will take more than a sprint of engineering time to implement
- Stakeholders will have opinions about it later

For everything else: pick the boring default and move on (see [leverage — L08](L08-building-leverage.md) for the boring-tech principle).

### Step 2 — Time-box the research

Set a hard deadline before you start. Common calibration:

| Decision scope | Research budget |
|---|---|
| Small (library choice, minor vendor) | 2–4 hours |
| Medium (new service, significant vendor) | 1–2 days |
| Large (platform choice, architectural shift) | 1 week max, then spike |

If you are not converging within that window, you have a prioritization problem, not a research problem (see [prioritization — L03](L03-ruthless-prioritization.md)).

### Step 3 — Do a spike before committing to anything large

A spike is a time-boxed throwaway prototype whose only job is to answer a specific risk question. "Can Postgres full-text search handle our query volume?" is a spike. "Let me build the whole thing and see" is not a spike — it is a commitment disguised as exploration.

Spike rules:
- State the question you are answering upfront, in writing.
- Set a time limit (1–3 days for most spikes).
- Throwaway means throwaway: delete or clearly quarantine the code when done.
- Write down what you learned, not just the result.

### Step 4 — Manufacture the second opinion

Before you commit, get at least one external read. Options in rough order of effort:

1. **Post the decision framing to a relevant community** — relevant subreddits (r/ExperiencedDevs, r/sysadmin), Hacker News "Ask HN," a Slack community for your stack. Describe the constraints, not just the question. You will catch assumptions you did not know you were making.
2. **Find an advisor or contractor for a paid hour** — a senior engineer who works in a similar domain. Rates are usually $150–300/hr. One hour of expert challenge is worth days of solo research.
3. **Use an AI as a rubber-duck with receipts** — paste your draft ADR into a conversation, ask it to steelman the alternatives and find the weakest assumption. Not a replacement for human judgment, but a low-friction way to surface blind spots before you commit. The key word is *receipts*: save the exchange so you have a record of what you considered.
4. **Re-read the ADR aloud to a non-technical stakeholder** — if you cannot explain the tradeoff to your CEO in two minutes, you probably have not understood it well enough to commit.

### Step 5 — Write the ADR, then decide

The ADR is not a post-decision justification. Write the context, the options, and the tradeoffs *before* you declare a decision. The act of filling in the template often changes the decision. See the artifact section below.

### Step 6 — Set a review tripwire

Every significant decision should have a condition that triggers re-evaluation: "if monthly cost exceeds $X," "if query latency exceeds Y ms," "if the team grows beyond Z engineers." Write it in the ADR. Calendar it if needed. This is how you avoid cargo-culting your own past decisions.

---

## Produce the artifact

### Lightweight ADR template

Save this as `docs/decisions/YYYY-MM-DD-short-title.md`.

```markdown
# ADR: <short title>

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Superseded by [link]
**Decider:** Ben (sole engineer)

## Context

What is the situation forcing a decision? What constraints are non-negotiable?
(3–6 sentences. No solution yet.)

## Options considered

| Option | Pros | Cons | Reversibility |
|--------|------|------|---------------|
| A      |      |      | High / Med / Low |
| B      |      |      |               |
| C (do nothing) | | |           |

## Decision

**Chosen option: [X]**

Why this option over the others. What was the deciding factor.

## Consequences

- What gets easier
- What gets harder
- What we are accepting as a known risk

## Review tripwire

Re-evaluate if: [specific condition]. Revisit date: [YYYY-MM-DD or "at N-user milestone"].

## External input received

[Community post link / advisor name / AI exchange summary]
```

---

### Build-vs-buy decision checklist

Run through this before committing either way. If you are honest with it, the answer usually becomes obvious.

**Start with disqualifiers:**

- [ ] Does this touch compliance or data residency in a way that makes a third-party vendor risky? (Buy becomes harder)
- [ ] Is this a genuine core differentiator — the thing customers pay for? (Buy becomes harder)
- [ ] Does a mature, well-supported SaaS option already exist? (Build becomes harder)
- [ ] Is the vendor's pricing model a trap at scale (per-seat, per-event)? (Buy becomes riskier)

**Then estimate honestly:**

| Factor | Build | Buy |
|--------|-------|-----|
| Initial engineering hours | Estimate concretely | Setup + integration hours |
| Ongoing maintenance hours/month | Be honest: who fixes it at 2am? | Vendor handles ops |
| Time-to-first-value | Weeks to months | Days to weeks |
| Lock-in risk | Code you own, but you maintain it | Data portability? Contract exit clauses? |
| Bus-factor exposure | You built it, only you understand it | Vendor docs exist; someone else can learn it |

**The honest question:** If you were hit by a bus tomorrow, could the next engineer maintain the built version using your documentation? If no, that maintenance cost is hidden debt. Weight that heavily (see [operational-safety — L06](L06-operational-safety.md)).

**Default rule:** If a vendor exists that covers 80%+ of your needs and your team is under 10 engineers, buy and accept the 20% gap. Build only when the gap is genuinely load-bearing.

---

## Pitfalls

**Mistaking familiarity for the right answer.** You will reach for tools you already know. That is often fine (boring tech is good). But when the familiar tool is a poor fit, your confidence will mask the mismatch. Explicitly ask: "Am I choosing this because it's right, or because I know it?"

**Writing the ADR after the decision.** Post-hoc ADRs are press releases, not decision records. They document what you did, not what you weighed. The value is in writing it before you commit.

**Treating "no second opinion" as acceptable.** It is not. The external read in Step 4 is non-negotiable for large decisions. "I didn't have time" usually means you didn't budget time — see the research time-box in Step 2.

**Reversibility theater.** Adding an abstraction layer you know you will never actually use is not reversibility — it is complexity debt. Reversibility needs to be real: data can be exported, the contract has an exit clause, the abstraction covers the actual variance you expect.

**Letting the ADR rot.** A superseded ADR that still says "Accepted" is worse than no ADR — it actively misleads the next person. When you change a decision, update the old record's status and link to the new one.

**Confusing a spike with a commitment.** Once you have written real business logic in spike code, it becomes emotionally hard to throw away. Keep spikes visibly separate (a `/spike` branch, a clearly named throwaway directory) so the boundary stays real.

---

## Terms used

| Term | Plain meaning |
|------|---------------|
| ADR (Architecture Decision Record) | A short document capturing the context, options, and reasoning behind a significant technical decision |
| Spike | A time-boxed, throwaway experiment to answer a specific technical risk question before committing to a design |
| Reversibility | The ease with which a decision can be undone or changed later — the primary risk dial for solo decisions |
| Bus-factor | The number of people who would need to be hit by a bus before the system becomes unmaintainable; for you, it is 1 |
| Build-vs-buy | The decision of whether to build something in-house or pay for an existing product/service |
| Review tripwire | A pre-defined condition that triggers re-evaluation of a past decision |

---

## Going deeper

- **"Documenting Architecture Decisions"** — Michael Nygard's original blog post (2011) that defined the ADR format. Short, readable, and still the canonical reference. Search: "Nygard ADR documenting architecture decisions."
- **"Staff Engineer: Leadership Beyond the Management Track"** — Will Larson. Chapter on decision-making under uncertainty translates directly to the solo context, especially the section on writing decisions down to create accountability.
- **"Accelerate"** — Nicole Forsgren, Jez Humble, Gene Kim. The data on deployment frequency, lead time, and change failure rate gives you empirical grounding for preferring reversible, incremental decisions over big-bang bets.
- **"The Art of Doing Twice the Work in Half the Time"** (Scrum) — Jeff Sutherland. Less about process religion, more about the spike-and-iterate rhythm: the idea that a short throwaway experiment is almost always cheaper than a long speculative build.

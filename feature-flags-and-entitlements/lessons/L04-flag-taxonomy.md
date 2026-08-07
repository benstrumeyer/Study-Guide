# The Flag Taxonomy
> Release, ops, permission, and experiment toggles look like the same `if` statement but sit in different places on two axes: how long they live and how often they change.

**Tier:** 4/10 - The Flag Taxonomy | **Lesson handle:** `flag-taxonomy`

## Intuition

You just learned that flags, entitlements, and experiments are lookalikes that get conflated. Now zoom into the middle category — the thing that is actually a "flag" in the flag-service sense — and notice it isn't one thing either. A release flag hiding an unfinished checkout redesign and a kill switch that cuts off a flaky payment provider both live in the same flag dashboard, both evaluate to `true`/`false`, and both get checked with the same `if (flag.isEnabled(...))`. But they are built for opposite situations, owned by different people, and deleted (or not deleted) on completely different schedules.

If you treat all flags as one undifferentiated bucket, you make predictable mistakes: you set an expiry date on a kill switch that needs to live forever, you leave a release flag in code for eight months because nobody assigned it an owner, you build a slow, careful, human-approval workflow for a switch that needs to fire in under a second during an incident. The taxonomy fixes this. Once you can name which of the four types a toggle is, the right lifecycle, the right owner, and the right amount of process fall out almost automatically.

## What's actually happening

Every flag can be placed on two independent axes.

**Axis 1: How long-lived is it?**
Some flags are temporary scaffolding — they exist only to get a feature from "deployed" to "fully released," and once that transition is done, the flag should be deleted along with the old code path. Other flags are permanent infrastructure — they exist to give humans an emergency lever over the system indefinitely, and deleting them would remove a safety mechanism you'll eventually need again.

**Axis 2: How dynamic is it — who flips it, and how often?**
Some flags are flipped rarely, deliberately, usually by an engineer or a rollout process, moving in one direction (0% to 100%) and then staying there. Other flags are flipped constantly and automatically, driven by user identity, subscription tier, or a randomized assignment algorithm, and they don't move toward a single end state — they stay in a steady-state split indefinitely.

Cross these two axes and four practical categories emerge:

| Type | Lifespan | Who flips it / how | Typical owner | Deletion expectation |
|---|---|---|---|---|
| **Release toggle** | Temporary (days–weeks) | Engineer, manually, ramping one direction | The feature's engineer/team | Delete once at 100% and stable |
| **Ops toggle (kill switch / circuit breaker)** | Permanent | On-call/SRE, manually, in response to incidents | Platform/infra team | Never deleted — it's infrastructure |
| **Permission toggle** | Semi-permanent, but this is a smell | Automated, based on plan/role lookup | Product/billing (really shouldn't be a "flag" at all) | Migrate to entitlements system, don't let it accumulate |
| **Experiment toggle** | Temporary (until the test concludes) | Randomized assignment algorithm, automatically | Growth/data/PM | Delete after the experiment ships a decision |

A instinct worth building right now: three of these four types belong in a flag tool. The fourth — permission toggles — is a trap. The moment you write `if (flagService.isEnabled('premium-analytics', user))`, you have built an entitlement and mislabeled it as a flag. It'll get covered properly in the Entitlements & Packaging lesson later in this guide; for now, just recognize it as the odd one out in this taxonomy and hold the question "should this even be here?" in mind whenever you see a flag whose condition is really "what did this customer pay for."

Here's the shape of the taxonomy as a decision structure — the question to ask about any toggle you're about to create:

```mermaid
flowchart TD
    A["New toggle: what is it for?"] --> B{"Will you delete the\ncode path it guards?"}
    B -->|"Yes, once fully rolled out"| C{"Does it ramp 0% → 100%\nand then get removed?"}
    C -->|Yes, one-way ramp| D["Release toggle"]
    C -->|"No — it's a randomized split\nfor measurement"| E["Experiment toggle"]
    B -->|"No, it's permanent"| F{"Is the condition\n'what did they pay for'?"}
    F -->|Yes| G["Permission toggle\n(really an entitlement — flag tool\nis the wrong home, see Lesson 7)"]
    F -->|"No — it's an operational\nsafety lever"| H["Ops toggle / kill switch"]
```
**Takeaway: the first question is never "on or off" — it's "will this code path still exist in three months," and that single question sorts almost every toggle correctly.**

Walk through what each category actually looks like in practice.

**Release toggles.** You're building a new checkout flow. It touches a dozen files and takes three weeks to finish, but you don't want it sitting on a long-lived branch collecting merge conflicts. So you wrap the new code in `if (flags.isEnabled('new-checkout', user))`, merge to main immediately, and keep shipping behind the flag while it's unfinished. Internally the flag is off for everyone except your team. When it's done, you flip it on for a percentage of users, watch metrics, ramp to 100%, and then — this is the part everyone skips — you delete the flag and the old checkout code. The flag's entire reason for existing was to decouple "merged" from "visible." Once everyone sees the new behavior, the flag has no job left to do.

**Ops toggles (kill switches, circuit breakers).** You integrate a third-party fraud-scoring API into checkout. It's usually fast and reliable, but third-party dependencies fail, and when they fail during a checkout flow you cannot afford five minutes of failed deploys to fix it. So you wrap the call: `if (flags.isEnabled('fraud-scoring-live'))`. On a normal day this flag is on and nobody thinks about it. The day the fraud API has an outage, an on-call engineer flips it off in seconds, checkout falls back to a simpler rule, and the incident is contained without a deploy. This flag never graduates to "done." It is not scaffolding for a change — it's a permanent handle bolted onto risky machinery, exactly the same category as an actual emergency shutoff switch on physical equipment. You don't remove the shutoff switch once the machine has run safely for a while; that's exactly when you need it to still be there.

**Permission toggles.** A support engineer needs to grant an enterprise customer access to an advanced export feature. The tempting move is `if (flags.isEnabled('advanced-export', user))` with the flag service's targeting rules set to "users on the Enterprise plan." It works. It also means your billing logic now lives half in the billing system and half in the flag dashboard, that a flag-tool outage can turn into a revenue-affecting incident, and that "why does this customer have this feature" now requires checking two systems instead of one. The taxonomy's job here isn't to tell you how to fix this — that's Lesson 7 — it's to help you recognize the smell the moment you're targeting a flag by plan/tier instead of by rollout percentage or user ID. If the condition for a toggle is "what tier is this account," it's whispering that it wants to be an entitlement.

**Experiment toggles.** You want to know whether a redesigned pricing page increases conversion. You can't just turn it on for everyone — you'd have no comparison group. So you build `if (experiments.getVariant('pricing-page-v2', user) === 'treatment')`, and unlike a release toggle, this assignment is not something an engineer manually ramps. A randomization algorithm assigns each user to control or treatment, consistently, and the split holds steady (commonly 50/50, though the ratio itself is a decision made by whoever designs the test) for the whole test duration — it doesn't creep toward 100%. When the test concludes and a winner is chosen, the toggle's job is done: the losing variant's code gets deleted and the winning variant becomes the only path, at which point it behaves like a release toggle that has finished its ramp. Experiment toggles look identical to release toggles in code but are owned by a different team, need exposure logging the moment a user sees a variant, and require the assignment to stay statistically stable rather than sliding upward — the Experiments & Measurement lesson covers what "properly instrumented" actually requires.

> **Common misconception:** "A flag that's on for 100% of users forever is basically a kill switch, so the categories don't really matter." They matter because the two axes are about *intent*, not current state. A release toggle stuck at 100% for a year is a bug — it's flag debt, covered in Lesson 9 — while an ops toggle sitting at 100% for a year is working exactly as designed. Same runtime state, opposite correctness verdict, because one was supposed to disappear and the other was never supposed to.

## The workflow (copy this)

When you're about to add a new flag — before you write the `if` statement — run this five-question pass:

1. **Ask: will the guarded code path still exist in three months?**
   If no (you'll delete the old path once the new one wins), it's a release toggle or an experiment toggle. If yes, it's an ops toggle or a permission toggle.

2. **If temporary — is this a one-way ramp or a measured split?**
   One-way ramp toward 100% with a defined "done" state -> release toggle. Held split with two (or more) variants measured against each other -> experiment toggle. Route it to whichever team owns that lifecycle (feature team vs. growth/data).

3. **If permanent — is the condition "what would a human do in an incident" or "what did the customer pay for"?**
   Incident lever -> ops toggle, owned by whoever's on-call. Payment/plan condition -> stop, this is an entitlement question; flag it for Lesson 7 rather than building it in the flag tool.

4. **Name the flag after its category, not just its feature**, e.g. `release-new-checkout`, `killswitch-fraud-api`, `experiment-pricing-page-v2`. A naming convention that encodes the type means anyone scanning the flag dashboard six months from now can tell at a glance which flags are supposed to be gone by now and which are supposed to be permanent — this single habit prevents a large fraction of flag debt before it starts.

5. **Set the lifecycle metadata that matches the category** — for release and experiment toggles, an expiry date and an owner; for ops toggles, a runbook link and an on-call rotation owner (no expiry); for anything that smells like a permission toggle, a note-to-self to revisit once you've read Lesson 7.

## Produce the artifact

Take one toggle you have shipped, are currently shipping, or are about to ship — real or hypothetical, from work or a side project. Classify it using the table above and write four to six sentences covering:

- Which of the four categories it is, and which axis-answers got you there (temporary vs. permanent; ramped vs. dynamic).
- Who should own it, and what "done" looks like for this specific flag (a deletion date for release/experiment toggles, or "never — it's a safety lever" for an ops toggle).
- If it's a permission toggle in disguise, name the entitlement question it's actually answering (you don't need to fix it yet — just name it).

This is the muscle you're building: given any toggle in front of you, produce a one-paragraph classification in under a minute. That speed is what prevents the taxonomy from being trivia and turns it into a habit you apply automatically every time you write `if (flag...)`.

## Pitfalls

- **Naming everything just "flag" in code and conversation.** If your team calls release toggles, kill switches, and experiments all "the flag," you'll eventually apply release-toggle cleanup discipline to a kill switch (deleting a safety lever) or apply kill-switch permanence to a release toggle (letting stale code rot for a year). Different words for different categories keep the distinction alive in daily conversation, not just in a wiki page.
- **Building permission logic in the flag tool because it's the path of least resistance.** It's genuinely the fastest way to grant one enterprise customer a feature this afternoon. The cost shows up later — split source of truth, a flag-service outage becoming a billing incident, and support unable to answer "why does this account have this feature" without checking two dashboards. Fast now, expensive later.
- **Treating an experiment's variant split like a release ramp.** If someone "finishes the rollout" of an A/B test by nudging the treatment group to 100% before the test has reached significance, they've destroyed the control group and the experiment can no longer answer its own question. Ramping and splitting look similar operationally (both are percentages in a dashboard) but they answer completely different questions.
- **Assuming ops toggles need the same review process as release toggles.** A kill switch that requires a PR review and a change-approval ticket to flip is a kill switch that will still be "off" the way its author left it, three hours into an incident, because nobody could get it approved fast enough. Ops toggles need to be flippable by an authorized on-call human in seconds — that's the whole point of the category. Different governance for different types is explored more in Lesson 10.
- **Forgetting a category exists and defaulting everything to "release toggle."** Some teams that adopt flags for feature rollout never formally introduce kill switches or experiments as separate concepts, and then reinvent them badly under the release-toggle label — a kill switch with a same-day deletion habit, or a "release" that never seems to reach 100% because it's secretly being used to run an unmeasured experiment. Naming all four categories up front prevents this reinvention.

## Terms used

- **Release toggle** — a temporary flag used to decouple deploying code from releasing it to users; deleted once the feature reaches 100% and stabilizes.
- **Ops toggle / kill switch / circuit breaker** — a permanent flag giving humans (usually on-call) an instant, no-deploy way to disable a risky or failing code path.
- **Permission toggle** — a flag whose condition is really a business/billing rule ("what plan is this account on"); a taxonomy smell pointing at a misplaced entitlement, covered properly in Lesson 7.
- **Experiment toggle** — a flag driving a randomized, held-steady split between two or more variants for the purpose of measurement, not rollout; deleted once the test concludes and a winner is chosen.
- **Axis: lifespan** — whether a flag's guarded code path is meant to still exist later (permanent) or is scaffolding meant to disappear (temporary).
- **Axis: dynamism** — whether a flag is flipped rarely and manually toward a one-way end state, or continuously and automatically based on identity/randomization.
- **Flag debt** — the accumulated cost of toggles (usually release or experiment toggles) that outlived their intended lifespan; the subject of Lesson 9.

## Going deeper

- Read your own flag-service dashboard (LaunchDarkly, Unleash, Flagsmith, a homegrown table — whatever you use at work) and try to sort every currently-active flag into one of the four categories. You will likely find flags that don't fit cleanly — that's not a failure of the taxonomy, that's flag debt or a permission toggle in disguise revealing itself.
- If your team has an incident postmortem archive, search it for "kill switch" or "toggled off" and read a couple. Notice how the toggle used in the incident was almost never a release toggle — it was purpose-built ops infrastructure, often created in advance of ever needing it.
- Compare how your flag tool's UI treats a rollout percentage slider versus a targeting-rule builder versus an experiment's variant-weight config. Most modern flag tools blur all three into the same "targeting rules" screen, which is exactly why the conflation this lesson describes is so easy to fall into — the tool doesn't force the distinction, you have to bring it yourself.

## Check yourself

1. A flag has been sitting at 100% enabled for eighteen months, and the old code path behind it was deleted around the same time it hit 100%. What category was it, and is anything wrong with its current state?
2. Your team wants a way to instantly disable a third-party geocoding call if it starts timing out in production. Which category does this toggle belong to, and what does that imply about who should be able to flip it and how fast?
3. You find a flag named `pro-tier-bulk-export` that checks the user's subscription plan. Which category does it superficially resemble, and which category is it actually a symptom of?
4. Two flags both show "50% enabled" in the dashboard right now. One is a release toggle mid-rollout, the other is an experiment. What's the key behavioral difference between them going forward, even though their current numbers look identical?
5. Why is "will you delete the guarded code path" a better first sorting question than "how often does this flag get flipped"?

<details><summary>Answers</summary>

1. It was a release toggle. Its current state (100%, code path already cleaned up) is exactly correct — this is what "done" looks like for a release toggle. Nothing is wrong; the mistake would have been leaving the flag itself (and any dead-code branch) lying around after cleanup.
2. It's an ops toggle / kill switch. That implies it should be flippable by an on-call engineer within seconds, without a code review or change-approval process, and it should never get an expiry date — it's permanent safety infrastructure.
3. It superficially resembles a permission toggle (that's literally what it is by shape), and it's a symptom of an entitlement question — "what does the Pro tier include" — being answered inside the flag tool instead of the billing/plan system, which is the subject of Lesson 7.
4. The release toggle's 50% is a snapshot mid-ramp — it's headed to 100% and will eventually be deleted along with the old path. The experiment's 50% is a steady-state split that's supposed to hold still for the duration of the test so the two groups stay comparable; nudging it upward before the test concludes would invalidate the measurement.
5. Because flip-frequency alone doesn't distinguish the categories — a permission toggle can be flipped often too — but "will this code path still exist later" cleanly separates the temporary pair (release, experiment) from the permanent pair (ops, permission) on the first question, and each pair is then easy to split further with one follow-up question.

</details>

## TL;DR

- Every flag sits on two axes: **lifespan** (temporary scaffolding vs. permanent infrastructure) and **dynamism** (rare/manual one-way ramp vs. continuous/automatic split).
- **Release toggle** — temporary, one-way ramp to 100%, then deleted with the old code path. Owned by the feature team.
- **Ops toggle (kill switch)** — permanent, flipped manually and rarely, but must be flippable in seconds during an incident. Owned by on-call/infra. Never deleted.
- **Permission toggle** — a flag whose condition is really "what did the customer pay for." A taxonomy smell, not a stable category — it wants to be an entitlement (Lesson 7).
- **Experiment toggle** — temporary, held-steady randomized split for measurement, not a ramp; deleted once the test concludes and a winner is chosen. Owned by growth/data.
- The first sorting question is always "will this code path still exist in three months," not "is this flag currently on or off" — runtime state and lifecycle intent are independent.
- Name flags after their category (`release-`, `killswitch-`, `experiment-`) so the dashboard tells you at a glance what "done" should look like for each one.

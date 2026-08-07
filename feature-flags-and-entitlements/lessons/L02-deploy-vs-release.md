# Deploy vs Release
> Deploying puts code in production dormant; releasing lets users see it, and a flag is the switch between the two.

**Tier:** 2/10 - Deploy vs Release | **Lesson handle:** `deploy-vs-release`

## Intuition

Picture a stage play. "Deploy" is the crew building the set, hanging the lights, and getting the actors into costume — all behind a closed curtain. "Release" is opening the curtain so the audience can see it. You can finish building the set on Tuesday and open the curtain on Friday. Nobody in the audience knows the set has been sitting there, fully built, for three days.

That gap between "the set is built" and "the curtain opens" is where a flag lives. Without a flag, deploy and release are welded together: the moment your code lands in production, users see it, because there's nothing but a full re-deployment standing between "old behavior" and "new behavior." A flag inserts a runtime decision point in the middle, so the code can arrive without the behavior arriving.

This distinction is the single most useful idea in this entire guide, because almost every downstream concept — kill switches, progressive rollout, canary testing, "turn it off without a deploy" — is just people exploiting the deploy/release gap in different ways.

## What's actually happening

"Deploy" and "release" get used interchangeably in casual conversation, and that sloppiness causes real damage — it's the reason people say "just deploy it Friday, it's behind a flag" as if that settles the safety question, when actually the flag is what settled it, not the deploy.

**Deploy** is a purely mechanical, engineering-owned act: your build artifact — compiled binary, container image, bundle of JS — gets copied onto production infrastructure and the process serving traffic is now running your new code. Deploying is safe to define narrowly: it's about *where code lives and which process is executing it*. It says nothing about who can observe its effects.

**Release** is a product act: some set of users can now experience the new behavior. Release is defined by *observable effect*, not by artifact location. A release can be 100% of users, 1% of users, just your internal team, or just accounts on the Enterprise plan.

Before flags existed as a discipline, most teams didn't distinguish these because they didn't need to — deploy and release happened at the same instant. You'd merge to main, CI would build and ship, and thirty seconds later every user's next request would hit the new code path. That's fine for stateless bug fixes. It's terrifying for a redesigned checkout flow, a new pricing engine, or anything where "does this work" is really a question you can only answer by watching real users hit it.

The flag is the mechanism that lets you deploy on Tuesday and decide separately, on Friday, that it's time to release. Between those two moments, the new code sits in production, fully live, fully running — just gated behind a conditional that currently evaluates to false for everyone. This is sometimes called "dark launching" or shipping the code "dark." The code is dormant, not absent.

Why does anyone want that gap? A few concrete reasons:

- **Decoupling risk.** A deploy can fail for boring infrastructure reasons — bad build, missing env var, dependency mismatch — that have nothing to do with whether the *feature* is good. If deploy and release are the same event, every deploy is also a release, and every release is also a deploy-risk event. Separating them means you can validate "did the deploy work" (smoke tests, error rates, is the process even running) completely independently from "should users see this."
- **Timing control that doesn't require code changes.** Marketing wants the new pricing page to go live at 9am Thursday during a livestream announcement. Engineering doesn't want to be deploying code at 9am Thursday — deploys should happen whenever, ideally during low-traffic, low-attention windows. With a flag, you deploy the code Tuesday afternoon, dormant, and at 8:59am Thursday someone flips a flag. No deploy pipeline in the critical path of the announcement.
- **Reversibility.** If deploy = release, "undoing" a bad feature means rolling back a deploy — reverting a build, redeploying old code, waiting for infra to catch up. That can take minutes and it touches the whole artifact, including any unrelated fixes bundled in the same deploy. If a flag governs the release, undoing it is flipping a boolean. Milliseconds, no build pipeline, no risk to anything else in that deploy.
- **Gradual exposure.** You can deploy code that's live for 100% of the codebase's execution paths but only *released* to 1% of users, then 10%, then 100%, all without touching the deployed artifact again. (This is Lesson 6's territory — rollout percentages — but the reason it's possible at all is this deploy/release split.)

A useful reframe: deploying answers "is the code correct and running," which is an engineering question you can verify with tests, smoke checks, and error monitors. Releasing answers "should this behavior exist for this user right now," which is a product/business question that depends on readiness, timing, and risk tolerance — often decided by different people than the ones running the deploy.

> **Common misconception:** "We deployed the new checkout flow" and "we released the new checkout flow" describe the same event. In flagged systems they routinely don't. A team can deploy on Monday, watch dashboards for three days with the flag off, and only flip the flag Thursday once they trust the deploy didn't break anything structural. If you hear "it's deployed" and assume users can see it, you'll misread incident timelines and give bad answers in postmortems ("but we deployed that fix two days ago" — sure, dormant, behind a flag nobody flipped).

The mechanism, concretely: your code has a branch —

```
if (flagService.isEnabled("new-checkout-flow", userContext)) {
  return renderNewCheckout();
} else {
  return renderOldCheckout();
}
```

Both branches are compiled, deployed, and present in the running process the instant you deploy. Which branch executes is decided at request time, by asking the flag service — not at build time, and not at deploy time. That request-time decision *is* the release.

```mermaid
sequenceDiagram
    participant Dev as Engineer
    participant CI as CI/CD Pipeline
    participant Prod as Production Process
    participant Flag as Flag Service
    participant User as End User

    Dev->>CI: Merge new-checkout-flow code
    CI->>Prod: Deploy artifact (code now running)
    Note over Prod: Flag "new-checkout-flow" = off
    User->>Prod: Request checkout page
    Prod->>Flag: isEnabled(new-checkout-flow, user)?
    Flag-->>Prod: false
    Prod-->>User: Old checkout (new code dormant)
    Note over Dev,Flag: Two days pass. No new deploy.
    Dev->>Flag: Flip flag to on
    User->>Prod: Request checkout page
    Prod->>Flag: isEnabled(new-checkout-flow, user)?
    Flag-->>Prod: true
    Prod-->>User: New checkout (release, zero deploys)
```
**The deploy happens once; the release is a separate, later, reversible event triggered by the flag — not by shipping code again.**

This is also why "deploy" is the safer thing to do often and small, while "release" is the thing you sequence carefully. Modern practice (continuous deployment) leans on this split hard: teams deploy dozens of times a day, essentially all of it dark, and releases happen on a much slower, deliberate, product-driven cadence. If you tried to make every deploy also a release, you'd either deploy far less often (batching risk into bigger, scarier releases) or release far more recklessly (shipping unvetted behavior straight to users). The flag lets deploy frequency and release cadence move independently.

## The workflow (copy this)

A minimal, repeatable pattern for shipping a feature through the deploy/release split:

1. **Write the code behind a flag from the start.** Don't build the feature first and bolt a flag on later — the flag *is* the safety mechanism, not an afterthought. Default the flag to off.
2. **Deploy early and often, flag off.** Merge and deploy incomplete or in-progress work behind the flag. Because it's dormant, an incomplete feature deployed to prod harms nobody. This gets you out of long-lived feature branches.
3. **Verify the deploy succeeded, independent of the feature.** Check the process is healthy, error rates are normal, nothing crashed. This validation has nothing to do with whether the feature itself is good — it's purely "did the artifact land correctly."
4. **Enable the flag for yourself or internal users only.** Now you're exercising the real code path in the real production environment, with real data and real infrastructure, before any customer sees it.
5. **Decide release timing separately from deploy timing.** The flip to "on for real users" should be a deliberate, plannable event — not gated on a deploy pipeline finishing. This is where the "release" decision genuinely gets made.
6. **Flip the flag for the intended audience.** This is the release. No new deploy required.
7. **Watch metrics tied to the release, not the deploy.** You already confirmed the deploy was healthy in step 3; now you're watching whether the *feature* is healthy — conversion, latency on the new path, error rate specific to the new branch.
8. **If something's wrong, flip the flag off.** This is a release rollback, and it's instant — no rebuild, no redeploy, no waiting on a pipeline.

## Produce the artifact

Take one feature you (or your team) shipped recently — ideally one that felt risky or that you deployed and released at the same moment. Write a short two-column table:

| Question | Deploy answer | Release answer |
|---|---|---|
| When did it happen? | | |
| Who decided the timing? | | |
| What would "undo" look like? | | |
| Who would notice if it failed? | | |

If your "deploy answer" and "release answer" are identical for every row, that's a signal the feature shipped without a flag — deploy and release were the same event, for better or worse. Note whether that was a deliberate choice (small, low-risk change, fine to couple them) or an accident (should have been flagged, wasn't, got lucky). This artifact is the habit you're building: reflexively asking "was this a deploy, a release, or both at once — and was that the right call?"

## Pitfalls

- **Treating "it's deployed" as "it's done."** Deployed just means the code exists in production and is dormant or partially active. "Done" (from a user's perspective) means released. Conflating them leads to premature victory laps and confused incident timelines.
- **Believing a flag makes a deploy risk-free.** The flag protects the *release* risk (users seeing broken behavior). It does nothing for deploy risk: a bad build, a missing migration, a crashed process. Wrap the flag branch in a try/catch or equivalent — a bug in dead code can still crash a boot sequence or fail a health check even if no user ever reaches the `true` branch.
- **Forgetting the old code path still has to work.** While the flag is off, or partially rolled out, the *old* branch is still live for some or all users. If you're mid-migration and touch shared state (a database schema, a cache key) in a way that only the new branch understands, the old branch can break even though you didn't "release" anything — you deployed a change that silently altered what deployed-but-not-released code depends on.
- **Assuming rollback via flag is always free.** Flipping a flag off is instant at the code level, but if the new path already wrote data in a new shape, or migrated records, "off" doesn't undo those side effects. Deploy/release separation buys you cheap behavioral rollback, not data rollback — plan migrations to be backward-compatible with the old code path for as long as the flag might need to flip back.
- **Using "behind a flag" as an excuse to skip testing before deploy.** Because the risk of a bad deploy feels lower (nobody sees it yet), teams get sloppy about pre-deploy checks. A flagged feature still needs to work when it's eventually released — "no one can see it yet" is not the same as "it doesn't need to be correct yet."

## Terms used

- **Deploy** — copying a build artifact into production and having the running process execute it. An engineering/infrastructure act.
- **Release** — making new behavior observable to some population of users. A product/business act, decided independently of deploy timing.
- **Dark launch** — deploying code that is live in the running process but gated off for all (or nearly all) users; the standard way to exploit the deploy/release gap.
- **Flag branch** — the `if/else` (or equivalent) in code that checks a flag's evaluation and routes to old vs. new behavior.
- **Rollback (deploy-level)** — reverting to a previous build artifact; slower, touches the whole deploy.
- **Rollback (release-level)** — flipping a flag back off; fast, touches only the flagged behavior.
- **Continuous deployment** — the practice of deploying very frequently (often on every merge), which only stays safe at scale because release is decoupled from it via flags.

## Going deeper

- This lesson assumes a flag is a simple on/off boolean for illustration. Real flags are usually evaluated against a targeting context (who's asking, from where, on what plan) rather than a single global switch — that's Lesson 5, "Targeting & Segments."
- The deploy/release split is also what makes progressive rollout possible: instead of flipping a flag from 0% to 100% in one step, you can move it 1% → 5% → 25% → 100%, watching metrics at each step, all without another deploy. That's Lesson 6.
- Not every flag that separates deploy from release is meant to be temporary. This lesson deliberately used a "release flag" as the example because it's the clearest illustration of the deploy/release gap, but Lesson 4 will show that flags serving other purposes (permission flags, ops flags) don't necessarily get deleted once the feature "ships" — some are meant to live indefinitely. Don't over-generalize from this lesson that all flags get cleaned up the same way.
- If you want to see the deploy/release distinction taken to its logical extreme, look into "trunk-based development" and how teams that deploy many times per day talk about release trains, feature flags, and why they explicitly avoid long-lived feature branches — the flag replaces the branch as the mechanism for isolating unfinished work.

## Check yourself

1. A teammate says "we shipped the new pricing page last Tuesday." What two different things could "shipped" mean here, and what question would you ask to disambiguate?
2. Why can a deploy fail (crash, error spike) even if the new feature's flag is off for 100% of users?
3. You flip a release flag off after a bad rollout. Is that guaranteed to fully undo the feature's effects? Why or why not?
4. Give one concrete business reason a team would want to deploy code on a Tuesday but release it on a Thursday.
5. What's the difference in who typically decides deploy timing versus who typically decides release timing?

<details><summary>Answers</summary>

1. "Shipped" could mean *deployed* (the code is in production, possibly still dormant behind a flag) or *released* (users can actually see the new pricing page). Ask: "Is it live for users, or is it behind a flag still?"
2. Deploying dead/dormant code still means the build has to succeed, the process has to boot, dependencies have to resolve, and health checks have to pass. A crash in startup logic, a bad import, or a missing config value can break the deploy regardless of whether the flagged branch ever executes for a user.
3. No. Flipping the flag off stops the behavior going forward, but any data already written, records already migrated, or side effects already triggered by the new path remain. Full rollback requires the new code path to have been designed with backward-compatible data changes.
4. A coordinated launch moment — e.g., a marketing announcement, livestream, or press embargo — where the team wants zero deploy-pipeline risk at the exact release moment. Deploying early and flipping a flag at go-time removes build/deploy uncertainty from the critical timing window.
5. Deploy timing is typically an engineering call, driven by CI/CD pipelines, code readiness, and infra windows. Release timing is typically a product/business call, driven by launch coordination, risk tolerance, and audience readiness — and with a flag, the two can be decided by different people at different times.

</details>

## TL;DR

- **Deploy** = code lands in production and runs; a purely engineering/infrastructure event.
- **Release** = users can observe new behavior; a product/business decision.
- A **flag** is the mechanism that decouples the two — code can be deployed dormant and released later with no new deploy.
- "Dark launch" = deployed, flag off, nobody sees it yet.
- Flipping a flag on = the release event. Flipping it back off = a fast, code-level rollback — but not necessarily a full undo if data already changed.
- Deploy risk (does the build work) and release risk (does the feature work for users) are different risks and should be verified separately.
- Continuous deployment (many deploys per day) is only safe because flags let release cadence move independently of deploy frequency.
- Don't assume "it's deployed" means "users can see it" — that assumption breaks incident timelines and status updates.
- This lesson used a temporary "release flag" as the clean example; not all flags are meant to be deleted once a feature ships (more in Lesson 4).

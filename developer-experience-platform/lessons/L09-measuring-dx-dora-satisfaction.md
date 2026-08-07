# Measuring DX (DORA + satisfaction)
> You can't tell if the paved road is working without a dashboard — DORA's four keys plus developer-satisfaction signals are that dashboard.

**Tier:** 9/10 - Measuring DX (DORA + satisfaction) | **Lesson handle:** `measuring-dx-dora-satisfaction`

## Intuition

You've built the paved road (rung 2), the self-service provisioning (rung 3), the templates (rung 4), local/prod parity (rung 5), a CI/CD pipeline engineers trust (rung 6), docs that make it discoverable (rung 7), and a portal that ties it all together (rung 8). Now someone in a budget meeting asks: "Is any of this working?"

If your answer is a shrug and a story about how much happier everyone *seems*, you've already lost the argument. Platform work competes for headcount and time against feature work with visible revenue attached. The only way to win that argument repeatedly — not just once, with a good demo — is to measure outcomes and show the trend line moving.

There are two categories of signal you need, and they answer different questions:

- **DORA's four keys** answer "is software delivery actually getting faster and safer?" They're behavioral — pulled from your version control, CI/CD, and incident systems, not from what anyone says about how they feel.
- **Developer satisfaction** answers "do the people living inside this system experience it as good?" It's perceptual — surveys, sentiment, friction reports.

Neither one alone tells the truth. Fast delivery with miserable engineers is a burnout machine you're about to lose. High satisfaction with stagnant delivery numbers usually means the platform is comfortable but not actually removing friction that matters — or people are being polite in a survey. You need both, triangulated, or you're flying with one eye closed.

## What's actually happening

**DORA** stands for DevOps Research and Assessment — a research program (now part of Google Cloud) that spent years correlating software delivery practices with organizational performance. Their headline finding, attributed to their research: elite performers on delivery speed *also* have better stability, not a speed-versus-stability tradeoff. That's the whole reason DORA metrics matter for a platform team — they let you argue that the platform makes things faster *and* safer, not one at the expense of the other.

The four keys, as DORA defines them:

1. **Deployment frequency** — how often code successfully ships to production. Elite teams deploy on demand, multiple times a day; low performers deploy monthly or less.
2. **Lead time for changes** — the time from a commit landing to that commit running in production. This is the purest signal of pipeline health: every manual approval gate, flaky test, slow build step, and staging queue shows up here.
3. **Change failure rate** — the percentage of deployments that cause a failure in production (an incident, a rollback, a hotfix). This is your safety-net metric: are you moving fast *and* breaking things, or moving fast safely?
4. **Failed deployment recovery time** (formerly called "time to restore service" / MTTR) — when a deployment does cause a failure, how long until it's fixed. This measures whether your observability, rollback tooling, and incident process actually work under pressure.

Notice what these four numbers are *not*: they are not "lines of code," "story points completed," "tickets closed," or anything that measures individual output. That distinction matters enormously. DORA metrics are measures of the **system** — the pipeline, the process, the platform — not the person. The moment you attach them to individual engineers or teams as a performance scorecard, you've corrupted the signal: people will optimize the number instead of the outcome (ship trivial changes to pump deployment frequency, or stop deploying risky-but-valuable work to protect change failure rate). DORA metrics belong on a platform dashboard, aggregated at the org or team level, used to find bottlenecks — never on an individual's review.

**Developer satisfaction** is the half DORA doesn't measure. DORA can tell you lead time dropped from three days to four hours, but it can't tell you *why engineers still hate deploying* — maybe the four hours are now spent babysitting a pipeline they don't trust, refreshing a dashboard, ready to intervene. That lived experience is invisible to throughput metrics and it's exactly what determines whether people adopt the paved road voluntarily (rung 2) or route around it. Later DORA research broadened its own model for this reason, adding developer experience and well-being as outcomes worth measuring alongside the four keys, not just as a footnote.

Satisfaction signals come from a few sources, roughly in order of effort:

- **Pulse surveys** — a short, recurring survey (weekly or per-release is common in DevEx literature; quarterly is common in practice for lower survey fatigue) asking things like "how much friction did you hit this week getting code to production?" or a simple eNPS-style "would you recommend this workflow to a new hire?" Keep it short enough that people actually finish it every time — a 3-5 question rotating set beats one long annual survey that nobody has patience for by question 20.
- **In-tool feedback** — a thumbs up/down on the portal page or the CI run result. Low friction, low signal-per-response, but high volume and contextual (you know *which* pipeline or *which* template they were rating).
- **Support/ticket volume and content** — how many "help, my build is broken" or "how do I get a database" messages land in the platform team's queue, and what they're about. A rising queue for the same category of question is a docs or tooling gap, not a training gap.
- **Qualitative interviews** — a handful of 20-minute conversations with engineers across tenure and team, run periodically. Expensive per-response but this is where you catch things surveys miss, because open conversation surfaces friction people didn't think to rate.

> **Common misconception:** "We deploy 40 times a day, so our platform must be great." Deployment frequency without change failure rate and recovery time is a vanity metric — it tells you people *can* ship fast, not that shipping is safe or pleasant. A team deploying constantly because CI is so unreliable they have to retry-and-redeploy five times to get one change through will show a misleadingly high frequency number while satisfaction craters. Always read the four keys together, and always cross-check them against the human signal.

## The workflow (copy this)

```mermaid
flowchart TD
    A[Instrument the systems] --> B[Compute the four DORA keys]
    A --> C[Run satisfaction signals]
    B --> D[Baseline: where are we now]
    C --> D
    D --> E{Numbers agree?}
    E -->|Fast delivery + high satisfaction| F[Reinforce: document what's working, protect it]
    E -->|Fast delivery + low satisfaction| G[Investigate hidden toil: babysitting, on-call load, flaky steps]
    E -->|Slow delivery + high satisfaction| H[Investigate complacency: is the bar too low, or is 'slow' actually fine for this context]
    E -->|Slow delivery + low satisfaction| I[Pick the biggest bottleneck, fix one thing]
    F --> J[Re-measure next cycle]
    G --> J
    H --> J
    I --> J
    J --> D
```

**Read: the four DORA keys and satisfaction signals are read together, not separately — where they disagree tells you more than where they agree.**

1. **Instrument before you argue.** Pull deployment events from your CI/CD system, commit timestamps from version control, and incident/rollback records from your incident tool. If any of these live in a tool that doesn't timestamp reliably, fix that first — a metric built on bad data is worse than no metric, because it's confidently wrong.
2. **Compute the four keys at a sane aggregation level.** Per-team or per-service, not per-person. Pick a rolling window (commonly 4-week or per-release) so a single bad day doesn't dominate the trend.
3. **Establish a baseline before you claim improvement.** You cannot say the platform "improved lead time" without a number from before the platform existed or before the change shipped. If you're starting late, backfill from whatever historical data you have, even imperfectly — an approximate baseline beats no baseline.
4. **Run a satisfaction signal on a cadence you'll actually sustain.** A perfect quarterly survey you skip twice is worse than a rough monthly pulse you run reliably. Consistency of cadence matters more than survey sophistication.
5. **Segment before you average.** An org-wide average change failure rate can hide the one team whose deploys are all breaking. Slice by team, by service, by template-vs-non-template usage — the platform's own data usually reveals whether paved-road adopters do better than holdouts, which is your best adoption argument.
6. **Read the four keys and the satisfaction signal together**, using the decision tree above, and pick the single biggest bottleneck rather than trying to fix everything the data surfaces at once.
7. **Close the loop publicly.** Report the trend back to the engineers who filled out the survey or generated the deployment data. Nothing kills survey participation faster than a survey that visibly changes nothing.

## Produce the artifact

Build a one-page **platform scorecard** — not a live dashboard (that's a separate, ongoing engineering task), but a template you'd fill in each measurement cycle to report status. Include:

1. **The four DORA keys**, each with: current value, previous-period value, trend arrow, and the data source it's pulled from (be specific — "CI system deploy events," "incident tool `resolved_at` minus `deployed_at`").
2. **One satisfaction number** — pick a single headline metric (e.g., % positive on the pulse survey, or the in-tool thumbs-up rate) plus one verbatim quote or theme pulled from qualitative feedback that gives the number a human face.
3. **One "biggest bottleneck this cycle"** line, naming the specific thing you're fixing next and which metric you expect it to move.
4. **One adoption cut** — DORA keys or satisfaction split by paved-road adopters vs. everyone else, if your platform has an opt-in population to compare against.

Keep it to content that fits on one screen. If it needs a second page, you're reporting instead of deciding.

## Pitfalls

- **Turning DORA into an individual scorecard.** The instant a manager asks "show me each engineer's lead time," the metric becomes a target people game instead of a signal you can trust. Keep it at team/system level, always.
- **Optimizing one key in isolation.** Chasing deployment frequency alone produces tiny, meaningless commits. Chasing change failure rate alone produces a team afraid to ship. The four keys are a set for a reason — DORA's own finding is that elite performers move *all four* together.
- **Survey fatigue from over-asking.** A long survey run too often gets rushed, low-effort answers, or a shrinking response rate that quietly stops being representative. Shrink the survey before you increase the frequency.
- **No baseline, so no story.** "Lead time is now 2 hours" means nothing without "...down from 2 days before the platform template rollout." Capture baselines before you ship platform changes, not after someone asks for ROI.
- **Confusing correlation with your platform's causation.** Delivery numbers can improve because of the platform, or because of an unrelated org change, a quiet quarter, or fewer complex projects in flight. Segment by adopters vs. non-adopters where you can — it's the closest thing to a controlled comparison you'll get without a formal experiment.
- **Treating satisfaction surveys as the whole DX picture.** Self-report is subject to recency bias (a bad week colors the whole survey) and social desirability bias (people rate the org kindly even when frustrated). Combine it with behavioral data — DORA keys, support ticket volume — rather than trusting either signal alone.
- **Reporting numbers nobody acts on.** A scorecard that never drives a decision becomes theater, and the org stops trusting it. Every measurement cycle should end with a named next action, even if it's small.

## Terms used

- **DORA** — DevOps Research and Assessment, the research program (now part of Google Cloud) whose multi-year study defined the four keys and the correlation between delivery speed and stability.
- **Deployment frequency** — how often an organization successfully releases to production.
- **Lead time for changes** — elapsed time from code commit to that code running in production.
- **Change failure rate** — the share of production deployments that cause a failure requiring remediation (incident, rollback, hotfix).
- **Failed deployment recovery time** — time to restore service after a deployment-caused failure (sometimes still called MTTR, mean time to restore, in older material).
- **eNPS** — employee Net Promoter Score; a "would you recommend X" style single-question sentiment metric, borrowed here for developer-tooling satisfaction.
- **Pulse survey** — a short, frequently-repeated survey (as opposed to a long annual one) designed to catch trends without causing fatigue.
- **Baseline** — the pre-change measurement a later measurement is compared against to claim improvement.
- **Vanity metric** — a number that moves in a direction that looks good but doesn't correspond to a real, useful outcome.

## Going deeper

- DORA's own published research (State of DevOps reports and the *Accelerate* book by Forsgren, Humble, and Kim) is the primary source for the four keys and their correlation findings — read it directly rather than secondhand summaries, since the exact framing has evolved across years of the research program.
- Team Topologies (Skelton and Pais) is the canon for *why* a platform team exists as a distinct team type in the first place — worth revisiting alongside this lesson since the metrics you choose should reflect what a platform-as-a-product team is actually accountable for (rung 10 covers this directly).
- If your org is mature enough to want a broader model than the four keys alone, DORA's later work on developer experience as a fifth pillar is worth tracking down directly rather than reconstructing from memory — the framing has continued to evolve and specifics are easy to get subtly wrong secondhand.

## Check yourself

<details>
<summary>Questions</summary>

1. Name the four DORA keys and, for each, name the raw data source you'd pull it from.
2. Why is it a mistake to report DORA metrics per-individual instead of per-team-or-system?
3. Your dashboard shows deployment frequency up 3x and change failure rate flat. Your satisfaction survey shows a drop in "how much friction did you hit this week." What's your next investigative step, and why don't you trust either signal alone?
4. What's the difference between a vanity metric and a real outcome metric, using an example from this lesson?
5. Why does a satisfaction survey need a baseline just as much as a DORA metric does?

</summary>
</details>

<details>
<summary>Answers</summary>

1. Deployment frequency (CI/CD deploy events), lead time for changes (commit timestamp in VCS to production-deploy timestamp in CI/CD), change failure rate (deployments flagged against incidents/rollbacks/hotfixes in your incident tool), failed deployment recovery time (incident open-to-resolved timestamps tied to a deploy-caused failure).
2. Because individuals will optimize the visible number instead of the real outcome once it's tied to them personally — e.g., shipping trivial commits to inflate deployment frequency, or avoiding valuable-but-risky work to protect change failure rate. The metrics are meant to diagnose the system, not rank people.
3. Investigate hidden toil — high frequency with flat failure rate but dropping satisfaction usually means people are doing more manual babysitting to hit that frequency (retries, workarounds, extra vigilance) that the DORA numbers don't capture. You don't trust either signal alone because DORA measures system behavior and can't see lived effort, while satisfaction is self-reported and subject to bias — together they triangulate what neither shows alone.
4. A vanity metric moves in a direction that looks good without corresponding to a real outcome — e.g., deployment frequency alone, which can rise because CI is so unreliable that engineers must retry-and-redeploy repeatedly. A real outcome metric is one where the improvement actually reflects less friction or more safety, which is why DORA insists on reading all four keys together rather than one in isolation.
5. Without a "before" number, any satisfaction score is unfalsifiable — you can't tell if 70% positive is an improvement or a decline, or whether a platform change actually helped, without knowing what the number was before that change shipped.

</details>

## TL;DR

- Measure the platform on two axes together: DORA's four keys (behavioral, system-level) and developer satisfaction (perceptual, human-level) — neither alone tells the truth.
- The four DORA keys: deployment frequency, lead time for changes, change failure rate, failed deployment recovery time. DORA's research finding: elite performers improve speed *and* stability together, not as a tradeoff.
- Keep DORA metrics at team/system level, never per-individual — attaching them to people corrupts the signal into a game.
- Satisfaction signals: short recurring pulse surveys, in-tool thumbs-up/down, support-ticket volume/content, periodic qualitative interviews. Cadence consistency beats survey sophistication.
- Read the two signal types together using a simple decision tree: fast+happy (reinforce), fast+unhappy (find hidden toil), slow+happy (check for complacency), slow+unhappy (fix the biggest bottleneck).
- Segment metrics by paved-road adopters vs. holdouts where possible — it's your best adoption evidence.
- Always establish a baseline before claiming improvement; report numbers nobody acts on and the scorecard becomes theater.
- Deliverable: a one-page scorecard template — four DORA keys with trend and source, one headline satisfaction number plus a human quote, the biggest bottleneck and what you expect it to move, and an adoption cut.

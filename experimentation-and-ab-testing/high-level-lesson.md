# Experimentation & A/B Testing — The High-Level Lesson

This is a standalone mini-course. You don't need the rest of the study guide open to use it — everything you need to reason out loud about A/B testing, from "what is this test even claiming" up through "when should we refuse to run one," is in this one file. It walks the same ten-rung ladder as the full guide, compressed into one continuous conversation: read a part, then use the self-quiz to test yourself out loud before moving on. If you're doing this as spoken Q&A, treat each part's quiz as a checkpoint — don't skate past a question you can't actually answer in your own words.

The one sentence that holds the whole guide together: **an A/B test buys a causal claim, and everything you build around it is either machinery that makes that claim valid, or a check that it hasn't quietly become invalid.** Every rung below is one piece of that machinery, or one check.

---

## Part 1 — What an Experiment Claims

**Handle:** An experiment is a machine for building a parallel universe you can subtract.

### The mechanism

Suppose customers who click "Learn More" on your pricing page convert at three times the rate of customers who don't. It's tempting to say the button causes conversions. But nobody handed those customers a coin flip — they chose to click, and whatever made them more likely to click (more interest, more budget, more urgency) is probably also what made them more likely to convert. This is a **confounder**: a variable that influences both which group someone ends up in and the outcome, without you having assigned it. It shows up in three familiar shapes: a **before/after** comparison (the metric moved, but so did the season and a marketing push), **clickers vs. non-clickers** (the click is evidence of prior interest, not proof it caused anything), and a **self-selected cohort** (beta opt-ins retain better because curious people opt in, not because the beta works). In every case, the group someone ends up in is not independent of who they already were.

An experiment fixes this with one deliberate device: **randomisation**. You flip a coin, independent of every trait the unit has, to decide which arm it lands in. Because the coin doesn't care how motivated or technical anyone is, the two arms end up statistically identical on every dimension except the one you changed. When the outcome then differs, the treatment is the only explanation left standing — a **causal** claim, which licenses action in a way a correlational one never can.

Every experiment is built from five load-bearing parts: **control** (existing experience), **treatment** (the change), a **unit of randomisation** (user, session, account, device — named explicitly), a **metric** precise enough that two analysts get the same number from the same raw data, and a **hypothesis** with a stated mechanism ("changing X will move Y, because Z"), written down before any data exists. Alongside all five sits the **Overall Evaluation Criterion (OEC)** — the single metric, named in the same breath as the hypothesis, that the ship/kill decision is bound to.

```mermaid
flowchart TD
    subgraph OBS["Observational comparison — no coin flip"]
        direction TB
        U1["Underlying traits<br/>(interest, intent, timing)"] --> G1["Which group<br/>(clicked / didn't)"]
        U1 -.->|"confounding path"| O1["Outcome<br/>(converted / didn't)"]
        G1 --> O1
        O1 --> AMB["Cannot tell — contaminated"]
    end
    subgraph RCT["Randomised comparison — coin flip"]
        direction TB
        U2["Underlying traits"] --> R["Random assignment<br/>(independent of traits)"]
        R --> G2["Control"]
        R --> G3["Treatment"]
        G2 --> O2["Outcome, control"]
        G3 --> O3["Outcome, treatment"]
        O2 --> CLEAN["Confounders wash out —<br/>attributable to treatment"]
        O3 --> CLEAN
    end
```

A hypothesis without a "why" is a guess wearing a lab coat, and an experiment without a written-down losing condition isn't a test — it's a search for permission. "Designed" (all five parts plus the OEC) must be complete before "Running" starts, and "inconclusive" is a legitimate outcome, not a failed test — it means the traffic and time given couldn't distinguish treatment from control, a different claim from "the treatment does nothing" (Part 5's subject). Carry one piece of folklore from here on: **Twyman's law** — any figure that looks interesting or different is usually wrong. A 40% lift is more often a tracking bug than a genuinely enormous effect.

### Worked example

A team notices support tickets about plan-tier confusion. Claim card: **hypothesis** — "adding a comparison table will increase checkout starts, because users can't see plan differences without scrolling three sections." **Unit** — user. **Control** — current pricing page. **Treatment** — same page, comparison table inserted above the fold, nothing else changed. **OEC** — checkout-start rate among pricing-page viewers. **Kill condition, stated in advance** — if checkout-start rate doesn't improve, or bounce rate rises, revert, don't iterate indefinitely.

### Self-quiz

1. A dashboard shows "users who used feature X retained 20% better." Why isn't this evidence X caused better retention?
2. Name the five load-bearing parts of an experiment, and why "users" as a unit needs to be said out loud rather than assumed.
3. Why must the OEC be named before launch rather than chosen from whichever metric looks best afterward?

<details><summary>Answers</summary>

1. "Used feature X" was a self-selected choice, not a coin flip. The kind of user who tries a new feature was plausibly always going to retain better, feature or no feature — you can't separate the feature's effect from the self-selection without random assignment.
2. Control, treatment, unit of randomisation, a precisely-defined metric, and a hypothesis with a stated mechanism. The unit needs saying aloud because real products often have an ambiguous natural unit (logged-out vs. logged-in, one account with several devices) — leaving it implicit turns the ambiguity into a much harder bug later.
3. Choosing a metric after seeing results turns the exercise into a multiple-comparisons lottery where only the winning ticket gets reported — the statistical guarantees behind a p-value assume the metric was fixed before you looked.

</details>

---

## Part 2 — Randomisation & Assignment

**Handle:** The causal claim lives entirely in the coin flip, so the coin flip is code you must audit.

### The mechanism

Randomisation is the machine part of Part 1's parallel universe. Break it, and no downstream statistical sophistication rescues the claim. In software the coin flip is **deterministic hashing**: take a **stable unit ID**, combine it with a **seed** unique to this experiment, hash it, and map the output into a fixed **bucket space** (say, 0–9,999). Carve that space into ranges, and each range is a variation. This runs anywhere — client, edge, mobile — with zero network round trip, because the assignment isn't stored, it's *derived*, identically, every time.

The seed keeps unrelated experiments independent — without it, a user's bucket in experiment A would leak into experiment B. Hash quality is a correctness concern, not a footnote: GrowthBook documents its own v1 hashing scheme as having a **bias flaw** in bucket distribution, later replaced by a **double-hash** v2 scheme with a finer 10,000-bucket space. A biased hash is a biased coin — it throws no error, and surfaces only as a **sample ratio mismatch** (Part 7). Whatever the unit is, **mixing units inside one experiment corrupts the result even when every individual flip was fair** — if web hashes on a session cookie and mobile hashes on a device ID, a user moving between them gets two unrelated coin flips glued together and reported as one number.

```mermaid
flowchart TD
    ID["Stable unit ID"] --> COMBINE["Combine with<br/>experiment seed"]
    SEED["Experiment seed"] --> COMBINE
    COMBINE --> HASH["Hash function<br/>(double-hash preferred)"]
    HASH --> BUCKET["Bucket in 0..9999"]
    BUCKET --> RANGE{"Which range?"}
    RANGE -->|"0-4999"| CTRL["Control"]
    RANGE -->|"5000-9999"| TR["Treatment"]
    CTRL --> RESULT["Same ID + seed -> same variation,<br/>anywhere, anytime. No round trip."]
    TR --> RESULT
```

The hardest wrinkle is the anonymous-to-logged-in seam. A visitor hashed on an anonymous device ID gets treatment; they sign up and get a new user ID; naively re-hashing on the new ID very likely lands a different bucket, because to the hash function the two IDs are unrelated strings. **Sticky bucketing** fixes this: once assigned, a unit's variation is preserved across an identity change rather than recomputed. A **fallbackAttribute** (the old anonymous ID) is checked against prior assignments before a fresh hash is derived — the very first assignment sticks. A **bucketVersion** lets you deliberately invalidate all sticky assignments (say, after fixing a targeting bug), and a **minBucketVersion** invalidates selectively.

### Worked example

An anonymous visitor hashes into treatment; the client records that against the anonymous ID. Days later they sign up as `user_4471` — instead of re-hashing, the system checks the fallback attribute, finds the prior assignment, and honors it: still treatment. A week later, on a new device, logged in, it looks up `user_4471` directly and finds the same recorded assignment. Three identity contexts, one continuous experience.

### Self-quiz

1. Why can a hash function be biased without ever throwing an error, and where does that bias first surface?
2. What goes wrong if half your traffic is randomised by session and the other half by user, even with a fair coin flip on each?
3. Why can't you just re-hash on whatever ID is available at the moment, instead of sticky bucketing?

<details><summary>Answers</summary>

1. A hash function always returns *an* output — nothing crashes even if it isn't uniformly distributed. The bias only becomes visible as an observed split that doesn't match the intended ratio, which is exactly what a sample ratio mismatch check (Part 7) catches.
2. You no longer have one clean split — two experiments are glued together under one name. A user moving between the two paths gets two independent coin flips instead of one continuous assignment, invisible in the topline number.
3. The hash function has no idea two different ID strings belong to the same person — re-hashing on a new ID very likely produces a different bucket, silently flipping the user's experience mid-experiment.

</details>

---

## Part 3 — Exposure & Instrumentation

**Handle:** You can only measure what you logged, and you can only claim about users who were actually exposed.

### The mechanism

Randomisation answers "who got which variation." It says nothing about whether that assignment ever actually reached the user — a page failed to render the new component, a cache served a stale version, a client-side flag check raced against the page render and lost. **Assignment** is the bucket a hash produced. **Exposure** is the confirmed fact that a user's code path actually executed the variation. Analysing the assignment population instead of the exposure population dilutes a real effect: every assigned-but-never-exposed user contributes noise to both arms, shrinking a true difference toward zero.

**Server-side decisioning** evaluates the flag before the page is sent, so nothing flashes — but costs a round trip. **Client-side decisioning** is fast and simple, but introduces the **flicker problem**: the page renders the default first, then swaps to the assigned variation once the check resolves, and a user who acts during that window acted on the wrong version. A common mitigation is **bootstrapping the flag payload** — embedding the assignment in the initial server response so the client never needs a separate round trip to render correctly the first time.

Exposure logging has its own failure modes independent of assignment: **ad-blockers and bots** can silently drop the event that would have recorded exposure; **deduplication** logic can double-count a retried event or wrongly collapse two genuinely separate ones; **ordering and clock skew** can make an exposure event appear to arrive before the assignment event it logically followed; and **identity stitching** — merging pre-login and post-login events — can attach exposure records to the wrong bucket if it doesn't match the sticky-bucketing logic exactly.

```mermaid
sequenceDiagram
    participant U as User
    participant App as App / SDK
    participant Flag as Flag service
    participant Log as Event pipeline
    participant An as Analysis

    U->>App: request
    App->>Flag: fetch ruleset (cached or bootstrapped)
    App->>App: hash(seed + unitId) -> bucket -> variation
    App->>Log: assignment event
    App-->>U: render variation
    App->>Log: exposure event, code path actually reached
    U->>App: converts
    App->>Log: metric event
    Log->>An: joined by unit id
    An->>An: SRM check first, then metrics
    Note over An: if the split is wrong,<br/>stop — do not read the result
```

One dated, concrete fact worth knowing rather than guessing: Adobe's current client-side path is the **Adobe Experience Platform Web SDK** (`alloy.js`), not the older `at.js` — a reminder to confirm which client library is actually in use rather than assuming from an old integration guide.

### Worked example

A team ships a redesigned onboarding checklist behind a client-side flag that resolves 200ms after initial paint. A meaningful fraction of users interact with the old checklist during that window before the swap completes. Analysing "everyone assigned to treatment" shows a nearly flat result. Only after checking exposure logs separately do they discover some "treatment" users were never actually exposed before bouncing. Re-running on the exposure population reveals a real, previously-hidden lift. Fix: bootstrap the assignment into the initial server response so there's no flicker window to lose users in.

### Self-quiz

1. Why does analysing "assigned" instead of "exposed" users shrink a real effect rather than just adding random noise?
2. What is the flicker problem, and what's the standard mitigation?
3. Give one reason an exposure event might never reach analysis even though the user was correctly bucketed and correctly rendered the treatment.

<details><summary>Answers</summary>

1. Every assigned-but-never-exposed user still counts toward that arm's denominator but never had a chance to be affected by the treatment. Mixing exposed and unexposed users dilutes the true difference, biasing the measured effect toward zero.
2. A visible flash from client-side decisioning rendering the default first, before swapping to the assigned variation once the flag check resolves. Standard mitigation: bootstrap the flag payload into the initial server response so the client already knows the correct variation before rendering anything.
3. An ad-blocker or bot-filtering rule could silently drop the exposure event before it's sent or ingested — the user genuinely saw the treatment, but no record survives to be joined against outcome data.

</details>

---

## Part 4 — Metrics, OEC & Guardrails

**Handle:** Decide what "better" means before you can see which answer you'd prefer.

### The mechanism

Real experiments track more than one number, and not every number carries equal authority. The **primary metric / OEC** is what the ship decision is bound to — chosen and frozen before launch, defined precisely (exact event, filter, aggregation, time window). **Secondary metrics** add interpretive context but never override the OEC's verdict. **Guardrails** are metrics that must not degrade beyond an explicit threshold, no matter how well the OEC performs — a guardrail breach is a veto, even against a big OEC win.

```mermaid
flowchart TD
  Start["Experiment result is in"] --> P{"Primary / OEC:<br/>moved favorably,<br/>well powered?"}
  P -->|"no / flat"| NoShip["Do not ship<br/>(regardless of secondaries)"]
  P -->|"yes"| G{"Guardrails: all within<br/>non-degradation threshold?"}
  G -->|"any breached"| Veto["Veto — do not ship,<br/>even if OEC won big"]
  G -->|"all held"| S["Read secondaries<br/>for interpretation"]
  S --> Ship["Ship — matches the<br/>pre-registered decision rule"]
```

Almost every short-run metric is a **proxy** — a stand-in for a goal too slow or noisy to measure directly. "Clicked upgrade" stands in for "found more value." The trap: a treatment can satisfy the proxy without satisfying the real goal. Make an error message more alarming and clicks on "get help" rise — not because engagement improved, but because the redesign produces more confused users. The discipline: for every candidate metric, ask what mechanism would make it rise without the underlying goal actually improving. If one is easy to name, that metric is a risky OEC choice.

A second structural distinction matters: **per-user metrics** have a fixed one-row-per-unit denominator (every bucketed user counts, including zeros). **Ratio metrics** divide one aggregate by another where the denominator itself depends on user behavior — click-through rate (clicks / impressions) is the classic case. A treatment that makes search better could cause users to search *less*, and the ratio could rise even as total successful searches stays flat, because the denominator shrank. Never report a ratio metric alone — always pair it with a raw volume metric tracking its own denominator.

### Worked example

Onboarding-checklist team writes a metrics spec before launch. **Goal:** get more new users to complete week-one value actions. **Stress test rejects** "checklist items marked complete" — a naggier checklist could inflate it without value. **Chosen OEC:** completed first key action within 7 days, binary per-user, denominator every bucketed user. **Guardrails:** p95 onboarding load time (+150ms max), project-creation error rate (+0.5pp max), account deletion within 7 days (must not rise — catches a treatment that pressures users into something they resent). **Decision rule, written before data exists:** ship if the interval's lower bound clears an agreed lift and all guardrails hold; kill if the OEC drops significantly or any guardrail breaks; inconclusive if the interval is wide enough to include meaningful effects either direction.

### Self-quiz

1. Why does a guardrail breach override a winning OEC rather than the two being weighed case by case?
2. Give an example of a proxy metric that could rise while the real goal it represents gets worse.
3. Why is it dangerous to report click-through rate alone, without a companion volume metric?

<details><summary>Answers</summary>

1. Guardrails encode a tradeoff agreed to before anyone had a stake in a specific outcome — deciding it in advance keeps the tradeoff honest instead of re-litigated by someone emotionally invested in "my redesign worked."
2. A more alarming error message can raise "get help" clicks — the engagement proxy — while the real story is more confusing errors needing help, not more genuine engagement.
3. The denominator (impressions) can shrink for reasons unrelated to quality — a change that makes users search less because they succeed faster can make the ratio look better even as total value stays flat.

</details>

---

## Part 5 — Power, MDE & Sample Size

**Handle:** Ask what the smallest effect this test could possibly see, before you launch — not after it comes back flat.

### The mechanism

**Statistical power** is the probability a test correctly detects a real effect of a specified size, given its sample size and the metric's variance — conventionally 80%, meaning a designed-in 20% miss rate. An underpowered test doesn't fail safely: a null result gets read as "no effect" when the honest reading is "we don't know," and a valuable idea gets shelved unfairly. Worse, when an underpowered test *does* cross significance, it's disproportionately likely to be a lucky fluctuation, and even a real effect gets its size overestimated — the **winner's curse**.

The **minimum detectable effect (MDE)** — the faintest true effect your test can reliably catch — is moved by five levers: **baseline rate** (variance peaks near 50%, shrinks near 0% or 100%), **metric variance** (heavy-tailed metrics like revenue-per-user are hard to power), **sample size** (required N scales with the *inverse square* of the effect size — halving your MDE roughly quadruples required N), **duration** (only becomes calendar time once divided by real eligible daily traffic, not total site traffic), and **split ratio** (50/50 is most efficient; any skew costs efficiency for other goals).

```mermaid
flowchart TD
    MDE["Minimum Detectable Effect"]
    B["Baseline near 50%"] -->|"variance up -> MDE worse"| MDE
    V["Metric variance,<br/>heavy tails"] -->|"higher -> MDE worse"| MDE
    N["Sample size (N)"] -->|"more -> MDE better<br/>(N grows as ~1/MDE^2)"| MDE
    D["Duration x real daily traffic"] -->|"more accrued N -> MDE better"| MDE
    S["Skewed split, e.g. 90/10"] -->|"further from 50/50 -> MDE worse"| MDE
```

One lever buys power without buying more traffic: **variance reduction**. The leading technique is **CUPED**, from Deng, Xu, Kohavi & Walker (WSDM 2013): each user's pre-experiment value on the same metric is used as a covariate to statistically strip out variance from persistent, ordinary user differences unrelated to the treatment. The original paper reported roughly 50% variance reduction on Bing metrics — given the inverse-square relationship, that's dramatically less traffic needed for the same power. GrowthBook runs it as an org-wide default on paid tiers; Amplitude Experiment lists it among its built-ins. It only works where genuine pre-period data exists — it does nothing for a brand-new signup flow with no history.

If a required sample size doesn't fit an acceptable window, there are exactly three honest paths: try variance reduction, accept a larger MDE, or refuse to launch. **Refusing to launch a test that cannot finish in the time available is not a failure of nerve — it's the discipline that makes the tests you do run trustworthy.**

### Worked example

Checkout converts at 22%, ~4,000 weekly signups reach the flow. The team states in advance the smallest worthwhile lift is 8% relative. Pulling real baseline/variance and dividing required N by real eligible daily traffic yields ~two weeks — comfortably inside patience and the one-week business-cycle minimum. Verdict: launch. On a separate proposal — a rarely-clicked upsell banner converting at 0.3% weekly — the same arithmetic yields months. CUPED can't close the gap, since the banner is shown mostly to brand-new users with no pre-period history. Verdict: refuse, look for a higher-volume proxy instead.

### Self-quiz

1. Why is a "no significant difference" result from an underpowered test worse than not running the test at all?
2. If you halve the MDE you're trying to detect, roughly what happens to required sample size?
3. Why doesn't CUPED work for a brand-new signup flow?

<details><summary>Answers</summary>

1. It gets read as "no effect" when the honest reading is "we don't know" — the test was never capable of detecting the effect that might genuinely be there, and real traffic and time were spent producing an untrustworthy answer.
2. Required sample size roughly quadruples, because it scales with the inverse square of the effect size — small effects are disproportionately expensive to detect.
3. CUPED strips out variance using each user's pre-experiment value on the same metric. New users have no prior period to draw on, so there's no variance to remove.

</details>

---

## Part 6 — P-values, Intervals & the Two Engines

**Handle:** A p-value answers a question about the data, not about your feature.

### The mechanism

A **p-value** is the probability of observing data at least as extreme as what you saw, calculated under the assumption the null hypothesis (typically "no effect") is true. It is **not** the probability the null is true (a base-rate fallacy — reversing the conditional), **not** the probability the variant is better (that needs a different framework, Bayesian inference), **not** an effect size (a p=0.001 can come from a trivial lift on ten million users), and **not** a business decision on its own.

A **confidence interval** is the practically useful complement — read it as the set of effect sizes the data has not ruled out. A narrow interval means the data was informative, whether or not it crosses zero. A wide interval means the data was uninformative — "we don't have enough signal," not "there's no effect." Crossing this with **practical significance** (is the effect size worth the engineering cost) produces four honest outcomes; only one is a clean ship.

```mermaid
flowchart TD
    Start(["Experiment result in hand"]) --> Q1{"Statistically significant?"}
    Q1 -- "Yes" --> Q2{"Practically meaningful?"}
    Q1 -- "No" --> Q3{"Practically meaningful?"}
    Q2 -- "Yes" --> A["Significant + meaningful<br/>Clean win -> ship"]
    Q2 -- "No" --> B["Significant + trivial<br/>Real but too small -> usually no-ship"]
    Q3 -- "Yes" --> C["Not significant + would-be-meaningful<br/>Interval wide -> inconclusive"]
    Q3 -- "No" --> D["Not significant + trivial<br/>Interval tight near zero -> supported null"]
```

**Frequentist inference** treats the true effect as a fixed unknown constant and asks what the data would look like under repeated sampling if the null were true — native outputs are p-values and confidence intervals. **Bayesian inference** treats the true effect as uncertain, a probability distribution updated via Bayes' rule — its native output, "88% probability B beats control," really can be read as a direct probability statement. Neither is "more correct"; they answer different questions. Confirmed vendor behavior: PostHog lets an organisation set a default method with per-experiment override; LaunchDarkly ships both frequentist and Bayesian options; GrowthBook's frequentist engine runs two-sample t-tests on relative percent change. A dated hazard worth knowing: in January 2026 LaunchDarkly moved its guarded-rollout methodology for mean/percentile metrics to frequentist sequential testing, while pre-change results keep displaying under the original Bayesian method — two rollouts in one account can silently be reporting from different engines.

### Worked example

A test shows p=0.03, 95% CI [+0.2%, +1.8%] on checkout conversion. The correct sentence: "if the true effect were zero, data this extreme would occur about 3% of the time by chance alone." The interval is narrow-ish and clears zero — informative. The team's pre-set practical-significance threshold was +0.5%; since the interval's lower bound (+0.2%) sits below it, this lands in "significant, possibly trivial," not a clean win — the write-up recommends running longer to narrow the interval rather than shipping outright.

### Self-quiz

1. What's wrong with "p=0.03 means there's a 97% chance this is real"?
2. Why can two intervals that both fail to reach significance mean completely different things?
3. Why can't you compare "p=0.04" against "88% probability B is better" as if the smaller number means more confidence?

<details><summary>Answers</summary>

1. A p-value is p(data | null true), not the reverse p(null true | data) — collapsing them is a base-rate fallacy. Whether the null is actually likely depends on information the p-value knows nothing about.
2. A wide interval spanning a loss and a gain means uninformative data — "we don't know yet." A narrow interval tight near zero means informative data supporting "probably no meaningful effect." Both can miss significance but mean opposite things.
3. They answer different mathematical questions from different frameworks — a tail probability about data under a null versus a direct posterior probability about the hypothesis. Not the same scale, not comparable as "more confident."

</details>

---

## Part 7 — Sample Ratio Mismatch & Trust Checks

**Handle:** If the split is wrong, the result is not slightly off — it's uninterpretable. Check it first, every time.

### The mechanism

Before reading any metric, check whether users landed in control and treatment at the intended proportions. A 51,200/48,900 split on an intended 50/50 is noise; a 54,000/46,000 split means something is *sorting* users in a way that correlates with the outcome — every downstream number now describes the sorting bug, not the treatment. This is **sample ratio mismatch (SRM)**, checked via a **chi-squared goodness-of-fit test** against the intended split, flagged at a much stricter threshold than the usual 0.05 — a conservative industry convention around p < 0.0005, because a missed real SRM is far more expensive than an unnecessary re-check.

Fabijan et al.'s KDD 2019 taxonomy gives an ordered search rather than guesswork: **Assignment** (biased hash, misconfigured allocation, overlapping targeting), **Execution** (a variant erroring and falling back to control, a stale cached variant, or a treatment genuinely bad enough users leave before an exposure event fires), **Log Processing** (dedup bugs, schema breaks, skewed bot filtering), and **Analysis** (a bad join, inconsistent date filter, fan-out double-count).

```mermaid
flowchart TD
    A["Intended split, e.g. 50/50"] --> C{"Chi-squared<br/>goodness-of-fit test"}
    B["Observed counts,<br/>e.g. 54,000 / 46,000"] --> C
    C --> D{"p below flagging<br/>threshold, e.g. p &lt; 0.0005?"}
    D -->|"No"| E["PASS -- proceed to metrics"]
    D -->|"Yes"| F["FAIL -- STOP,<br/>result is uninterpretable"]
    F --> S1["Stage 1: Assignment"]
    S1 -->|"not found"| S2["Stage 2: Execution"]
    S2 -->|"not found"| S3["Stage 3: Log Processing"]
    S3 -->|"not found"| S4["Stage 4: Analysis"]
```

Vendors treat SRM as a first-class safety mechanism now. LaunchDarkly warns at **99%+ probability** units aren't arriving at the expected rate, surfacing it **above the Exposures section** for a full experiment, or on the **Monitoring tab** for a guarded rollout — and can **automatically roll back** on SRM detection, no human needed to notice first. Its three commonly named causes: outdated JS SDKs, event dedup bugs in older SDKs, and a treatment genuinely causing users to leave faster than control — the last isn't a plumbing bug, it's a finding about the treatment itself.

An **A/A test** — identical infrastructure, both arms serving the same experience — validates the pipeline before trusting it with a real treatment. A clean A/A result rules out the pipeline as a standing source of bias, narrowing the search dramatically the next time a real experiment fails. Run one when new infrastructure ships, and after any significant change to assignment, SDKs, or logging.

### Worked example

An experiment closes with treatment up 12% — exciting. Before opening the dashboard, the team runs the SRM check by habit: intended 50/50, observed 58,400/41,600, p far below 0.0005. They stop and walk the taxonomy. Assignment is clean. Execution reveals it: the treatment's checkout page errors on older mobile browsers before the exposure event fires, so treatment silently lost its worst-performing segment from the count. They fix the error, rerun SRM on fresh data, confirm it passes, and only then read metrics — a real but far more modest lift.

### Self-quiz

1. Why is an SRM failure "the result is void" rather than "somewhat less reliable"?
2. Why walk the four-stage taxonomy in order rather than jumping to whichever stage seems likely?
3. What does a clean A/A test prove, and what does it not prove?

<details><summary>Answers</summary>

1. You don't know what the bias correlates with or how much it distorted anything — the symmetry that made the arms comparable has broken, so any observed difference could be entirely an artifact of the sorting bug.
2. An earlier-stage bug can produce symptoms that look like a later stage's — checking Assignment first is cheap to rule out and avoids chasing a plausible-sounding hunch at the wrong stage.
3. It proves the pipeline, as currently configured, doesn't introduce SRM when no real treatment effect exists — it narrows the next failure's search space. It does not prove a genuinely bad treatment can't create SRM on its own.

</details>

---

## Part 8 — Peeking, Sequential Testing & Multiple Comparisons

**Handle:** Every extra look and every extra slice is another lottery ticket — and someone always wins a lottery.

### The mechanism

A fixed-horizon test is calibrated to look once, at a predetermined sample size. As data accumulates, the running effect estimate wanders like a random walk, and under the null it will cross a significance boundary and come back some fraction of the time, purely by chance. Looking only at the end ignores that wandering. Looking after every batch and stopping the instant it crosses the line catches every chance excursion — the more often you look, the higher the realized false-positive rate climbs above the nominal 5%. This is **peeking**, formally documented in Johari, Pekelis, Walsh & Kohavi's "Peeking at A/B Tests" (KDD 2017). No individual look is wrong — the corruption is the selection rule layered on top, and it's invisible in the number itself.

There are exactly two legitimate fixes: **commit to a fixed horizon** and don't act on interim looks (watching for operational health is fine; acting on the primary metric's interim reading is not), or **adopt sequential testing** built so the false-positive guarantee holds no matter when you check. The best-documented example is **Optimizely Stats Engine**, built on **mixture Sequential Probability Ratio Tests (mSPRT)** plus **False Discovery Rate (FDR) control**, producing **always-valid p-values** (Johari, Pekelis & Walsh, arXiv:1512.04922). "Sequential" is a category, not one algorithm — never assume a platform's claim is mSPRT-equivalent without reading its specific documented guarantee.

```mermaid
flowchart TD
    Start(["Experiment launches"]) --> Policy{"Monitoring policy?"}
    Policy -->|"Fixed horizon"| FHTemp{"Interim result looks good<br/>-- act now?"}
    FHTemp -->|"Yes, stop early<br/>= PEEKING"| FHBad["False-positive rate<br/>inflates above nominal alpha"]
    FHTemp -->|"No, hold the line"| FHGood["Read once at horizon --<br/>matches nominal alpha"]
    Policy -->|"Always-valid sequential"| SEQGood["Check anytime --<br/>rate stays bounded throughout"]
```

**Multiple comparisons** is related but distinct: instead of one comparison too many times, too many comparisons get run and whichever looks good gets reported. At 5% alpha, 20 independent comparisons with nothing real happening should still produce roughly one "significant" result by chance. **FWER control** bounds the probability of even one false claim across the whole set — right when any single false claim is costly. **FDR control** bounds the expected proportion of false discoveries among flagged comparisons — right when scanning many comparisons and tolerating some known noise. Of metrics/variants/segments, **post-hoc segment slicing** does the most real damage, because it's the axis with the most cells and the most tempting to explore after a disappointing top-line result.

### Worked example

A primary metric comes back flat. The team consults the pre-declared plan: fixed horizon, no early stopping; primary plus three named secondaries and four guardrails, FDR-corrected; two pre-declared segments, both flat. Someone proposes checking "by country" — not pre-declared. They run it, find a promising result for one region, and explicitly label it post-hoc and exploratory, recommending a fresh pre-registered follow-up rather than shipping on the slice alone.

### Self-quiz

1. Why doesn't checking a fixed-horizon test's dashboard daily, by itself, count as peeking?
2. What's the difference between what FWER and FDR each guarantee?
3. A post-hoc segment slice turns up a striking result. How should it be treated?

<details><summary>Answers</summary>

1. Looking is fine — the corrupting act is *acting* on an interim reading outside a monitoring policy built to support that. Watching for guardrail health without acting on the primary metric isn't peeking.
2. FWER bounds the probability of *at least one* false claim across the whole family — conservative, right when any single false claim is unacceptable. FDR bounds the expected *proportion* of false discoveries among flagged comparisons — looser, right when scanning many comparisons.
3. As a hypothesis for a new pre-registered test, not evidence that ends the current one — reporting it with the same weight as a pre-declared comparison reopens multiple comparisons under a different name.

</details>

---

## Part 9 — Flags, Guarded Rollouts, Targeting & the Landscape

**Handle:** Every experiment needs a flag; almost no flag needs to be an experiment.

### The mechanism

Every population split starts with one question: what do you need to know or do? "Who gets this code" is **delivery**, answered by a plain **feature flag** — no randomisation or pre-declared metric required. "Is this safe to keep shipping, and can something stop it automatically" is a **guarded rollout** — a flag whose ramp is coupled to live guardrail monitoring, with rollback on regression. "Did this cause an improvement, and by how much" is the full **experiment**: fixed split, exposure logging, a pre-declared metric, a stopping rule. Most flags shouldn't graduate through all three stages — a backend refactor with no user-visible behavior has nothing to measure.

```mermaid
flowchart TD
    Q["What do you need to<br/>learn or do?"] --> Q1{"Need a causal estimate<br/>of effect size?"}
    Q1 -->|"No"| Q2{"Blast radius needs<br/>a metric tripwire?"}
    Q2 -->|"No"| F["Plain feature flag"]
    Q2 -->|"Yes"| G["Guarded rollout,<br/>auto-rollback on regression/SRM"]
    Q1 -->|"Yes"| Q3{"One-shot question, or<br/>ongoing cumulative check?"}
    Q3 -->|"One-shot"| E["Full experiment"]
    Q3 -->|"Ongoing"| H["Holdout"]
```

A guarded rollout's goal is not a causal estimate — the population isn't fixed, there's no pre-declared metric or stopping rule, and self-selection by ramp timing contaminates any before/after story. Reading its dashboard as an experiment result ("we ramped to 100% and conversion looks up 3%, so the change caused it") is the mistake to avoid. LaunchDarkly's guarded rollouts monitor SRM operationally too, rolling back on either a metric regression or an SRM signal.

**Targeting** asks what's best *for this segment* rather than which arm wins on average — usually downstream of an experiment that showed the effect differs by segment. The failure mode is post-hoc segment slicing masquerading as personalisation (Part 8's problem under a different name); legitimate targeting is planned in advance, with real power per segment. **Holdouts** answer a different question again: not one change's isolated effect but the *cumulative* impact of a whole stream of shipped changes, by withholding a slice (often 1–5%) from every change in that stream and comparing against everyone else. Optimizely shipped **local holdouts** in 2026, scoped to specific flag rules; Amplitude Experiment lists holdouts alongside **mutual-exclusion groups**, which guarantee a user in one experiment is excluded from others in the group — preventing two plausibly-interacting concurrent experiments from contaminating each other.

Use current vendor names: **Google Optimize/Optimize 360** sunset 30 September 2023. **Optimizely Feature Experimentation** succeeded Optimizely Full Stack (sunset 29 July 2024), alongside **Optimizely Web Experimentation**. **Harness Feature Management & Experimentation (FME)** is the product formerly sold as Split.io, post-June-2024 acquisition. **Eppo by Datadog** followed Datadog's 5 May 2025 acquisition. **Statsig** was acquired by OpenAI (announced 2 September 2025); in May 2026 **Amplitude took over the Statsig brand, platform and customer base** while the engineering team stayed at OpenAI. **OpenFeature** is a CNCF project (Incubating since 21 November 2023) worth knowing as a vendor-neutral category marker.

### Worked example

A team plans three toggles for a search feature. `search-ranking-rollout` answers "is this safe" — a guarded rollout, ramping 5% to 100% with latency and null-result-rate guardrails and automatic revert; nobody reads its dashboard causally. `search-result-copy-test` answers "does the new copy improve click-through, by how much" — a real experiment, fixed 50/50 split, exposure logging, pre-declared OEC. Since the rollout and a concurrent, unrelated checkout experiment could plausibly interact, the team puts them in a mutual-exclusion group rather than letting them silently overlap.

### Self-quiz

1. A flag ramps a new algorithm from 5% to 100% over three weeks, watched against latency, with automatic revert. Is this an experiment? What does it actually answer?
2. Why is "just make it an experiment, more data is always good" the wrong default for most flags?
3. What's the difference between what a holdout measures and what a single experiment measures?

<details><summary>Answers</summary>

1. No — a guarded rollout. It answers "is this safe to keep shipping," not "how much better is it, with confidence" — the ramping population and lack of a fixed split mean any metric movement isn't a valid causal estimate.
2. Most flags are doing delivery or a guarded release, not producing a causal estimate — forcing every low-stakes flag through full experiment machinery burns program capacity on changes that don't need that rigor.
3. A single experiment measures one change's isolated effect against a fixed control. A holdout measures the cumulative, compounding effect of an entire stream of changes over an extended period — a genuinely different question.

</details>

---

## Part 10 — Judgment: Deciding, and Being Wrong Well

**Handle:** The mature skill is not running more tests — it's knowing which questions deserve one, and throwing away results you wanted to believe.

### The mechanism

An A/B test is not free — engineering time, calendar time, opportunity cost, and organisational trust are all spent, and every test that gets ignored or explained away teaches the organisation that testing is theatre. Five reasons an experiment is the wrong tool: **thin traffic** (can't reach a powered sample in a defensible window — that's a delay with statistics attached, not an experiment); **effects too small to matter** (being powered to see something doesn't mean it's worth seeing); **one-way doors** (Bezos's reversible-vs-irreversible framing — for an irreversible commitment, the OEC delta is one input among several, not the verdict); **legal or ethical constraints** (the harm is in the act of testing itself, not just shipping); and **decisions that wouldn't change on either outcome** (make the call and move on).

```mermaid
flowchart TD
  Q0["Proposed test"] --> Q1{"Powered sample reachable<br/>in a defensible window?"}
  Q1 -->|"no"| X1["Not an experiment"]
  Q1 -->|"yes"| Q2{"Smallest detectable effect<br/>actually worth shipping?"}
  Q2 -->|"no"| X2["Skip it"]
  Q2 -->|"yes"| Q3{"One-way door?"}
  Q3 -->|"yes"| Q3a["Run if legal/ethical --<br/>OEC delta is one input"]
  Q3 -->|"no"| Q4{"Legal / ethical<br/>constraint on testing?"}
  Q4 -->|"yes"| X3["Do not run it"]
  Q4 -->|"clear"| Q5{"Decision changes on<br/>either outcome?"}
  Q5 -->|"no"| X4["Skip it -- stalling<br/>with statistics"]
  Q5 -->|"yes"| RUN["Run the experiment"]
```

Effects aren't always stable across a test's run: **novelty effects** (a visually different change inflates an early read that decays as it becomes normal), **primacy effects** (a habit-breaking change reads artificially negative early, before users adjust), **carryover effects** (a prior experiment's treatment leaves a lingering side effect that contaminates the next one), and **seasonality/day-of-week effects** (a five-day test over-represents whichever days it caught). Countermeasures: **burn-in periods** (discard early data before novelty/primacy settles), **re-randomisation** between sequential experiments on overlapping populations, and **long-run holdouts** (months, not days, to catch decay or slow accumulation).

The biggest judgment failure is treating the OEC delta as the decision rather than an input. A defensible call weighs **cost** (engineering, maintenance, support), **risk** (does it replicate, did a guardrail move even though the OEC won), and **reversibility** (a flag-gated UI change is cheap to revert; a database migration is not). Recurring organisational failure modes: **HARKing** (writing the hypothesis to match what moved, after the fact), **rerunning until it wins**, **quietly shipping a known loser**, **reading a post-hoc segment as the test**, **treating a p-value as the probability of being right**, and **using experiments as political cover** for a decision already made. The fix is structure, not willpower: **pre-registration** with a timestamp, **mandatory trust checks** with no exceptions, a **fixed early-stopping rule** committed to in writing, and a named **owner for metric definitions**.

### Worked example

A team proposes testing whether a legally mandated accessibility fix "hurts conversion." Running the five checks, the fifth stops them cold: would the decision change on either outcome? No — it ships regardless. They skip the test and ship directly, correctly recognising a test here would spend traffic and trust to produce cover, not information. Separately, a genuinely optional redesign wins clearly on its OEC, but a guardrail (support tickets) ticked up. Rather than shipping on the OEC alone, the team ships with active monitoring and plans a long-run holdout to confirm the win survives past any novelty decay.

### Self-quiz

1. What's wrong with A/B testing a legally mandated fix to see if it "hurts conversion," regardless of the outcome?
2. Why does a short test on a visually striking redesign risk overstating the win?
3. Why isn't "we ran an A/B test" by itself evidence of a rigorous decision?

<details><summary>Answers</summary>

1. The decision wouldn't change either way — it ships regardless, since it's legally required — so the test's real function is producing a defensible document rather than informing a live choice, spending traffic and trust on cover instead of information.
2. A novelty effect inflates the observed lift early, before it decays as users habituate — a short test catches the inflated, not-yet-decayed part of the curve and reads it as steady-state truth.
3. Rigor lives in details a bare claim doesn't convey — whether the hypothesis and OEC were pre-registered, whether SRM and guardrails were checked, whether the stopping rule was actually followed rather than peeked past.

</details>

---

## Closing synthesis

If you remember one thing, make it Part 1's sentence: **an A/B test buys a causal claim, and everything else is either machinery that defends it or a check that it hasn't quietly become invalid.** Parts 1–2 are the claim and the coin flip that makes it possible. Part 3 bridges "who was assigned" to "who was actually reached." Parts 4–5 fix what you're comparing and whether you can even see it. Part 6 is what the readout is licensed to say. Parts 7–8 are the two ways a statistically correct-looking result can still be worthless — a broken split, and looking too often or slicing too finely — placed deliberately after interpretation, so the lesson lands: everything you just learned to read is void if either fails. Part 9 separates delivery from measurement so "we ran an experiment" stops meaning "we flipped a toggle." Part 10 is the only rung needing all nine before it — judgment, which isn't about running more tests, but knowing which questions deserve one, and having the discipline to throw away a result you wanted to believe.

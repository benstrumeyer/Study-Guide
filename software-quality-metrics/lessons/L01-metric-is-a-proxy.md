# L01 — A Metric Is a Proxy, Not the Goal

> **The foundational reflex**: Every metric you will ever collect is a lossy stand-in for something you actually care about — and the gap between the proxy and the real goal is exactly where every measurement disaster grows.

**Tier:** Beginner  ·  **Lesson handle:** A proxy-audit table: three real metrics, each paired with the outcome it stands in for and a concrete way the number could look great while that outcome is bad.

---

## Intuition

Imagine you are trying to photograph someone's height. You can't put centimeters on film directly, so you photograph their shadow on a sunny wall. The shadow is real. It's caused by the person. It scales with them. On a good day — noon, flat pavement, person standing straight — it's a perfectly serviceable proxy for their height. But the shadow is not the person, and the moment the light shifts, the shadow lies. A child standing close to the wall casts a shadow as long as the adult standing far back. The afternoon sun stretches everyone into giants. If you forget you are measuring shadows and start believing you are measuring people, you will eventually be very confused when the "tallest" person in the room turns out to be a ten-year-old standing near a lamp.

Every software metric is a shadow. Test coverage is the shadow of "our test suite would catch a regression." Deployment frequency is the shadow of "we deliver value to users safely and often." Bug count is the shadow of "the product is healthy." Each shadow is real. Each is caused by the thing you actually care about. Each will mislead you the moment the conditions shift or someone figures out how to cast a convenient shadow without the substance behind it.

This lesson is about developing a single reflex: before you ask whether a number is high or low, ask what it is a shadow of, and ask how that shadow could look great while the real thing is bad.

---

## What's actually happening

### Quality has no single meter

When an engineer says "this codebase is high quality," they mean something like: it works correctly, it performs well under realistic load, it is safe to change without introducing new breaks, and the next engineer who touches it can understand it quickly. Those four things — correctness, performance, changeability, and comprehensibility — do not reduce to a single number. They do not even reduce to the same unit. You cannot add up passing tests, millisecond response times, coupling scores, and cognitive complexity into a unified quality figure any more than you can add up altitude, temperature, humidity, and wind speed into a unified weather figure.

This is not a failure of ingenuity. It is the nature of the thing. Quality is a bundle of partially overlapping, partially orthogonal properties, and a codebase can be excellent on three of them while being catastrophic on the fourth. A service might have a beautiful test suite, fast response times, and impeccable naming conventions while harboring a deployment process so fragile that every release is a white-knuckle event. Its "quality," on three metrics, looks wonderful. On the one that actually bites you at 2 a.m., it is a disaster.

Because quality cannot be directly measured, every number you collect is a proxy: a stand-in chosen because it correlates with something in the bundle, is feasible to collect, and is precise enough to track over time. This is not a reason to distrust metrics. It is a reason to understand exactly what each metric is and is not a proxy for.

### What "proxy" really means

A proxy metric is a measurable quantity whose changes tend to track changes in the real outcome you care about. The keyword is "tend." Proxies hold under a range of conditions and break outside that range. When you collect them honestly and read them with that caveat, they are enormously useful. When you forget the caveat, you end up managing shadows.

Consider test coverage: the percentage of lines (or branches, or paths) in your code that are executed by at least one test. The real outcome it stands in for is: "our test suite would catch a meaningful regression." Coverage is a proxy for that outcome because, all else equal, code that has never been executed by any test is code the test suite cannot possibly catch a break in. That relationship is real. It is the reason coverage gates exist.

But coverage is lossy. It counts executions, not assertions. A test can execute a function and assert nothing — never checking the return value, never verifying a side effect. That test contributes to coverage. It contributes nothing to the outcome. You can have a codebase with ninety percent coverage where every test is assertion-free, where the CI passes green on every run, and where the test suite would catch exactly zero regressions. The shadow is perfect. The person is not there.

### The proxy-goal gap: a spectrum, not a binary

The gap between proxy and real goal is not fixed. It varies enormously from metric to metric and from context to context. It helps to think of this as a spectrum from tight proxies to vanity metrics.

At the tight end, a proxy correlates so strongly with the real outcome, under so many conditions, and breaks only in ways that are obvious when they happen, that you can rely on it for most decisions. The number of production incidents in the last thirty days is a fairly tight proxy for "the system is misbehaving and users are suffering." It can be gamed (close incidents faster without fixing them) but the gaming is visible. It can miss slow-burn problems (a consistent five-percent error rate nobody escalates) but that miss is diagnosable.

Further along the spectrum, a proxy correlates with the outcome in typical cases but breaks easily under incentive pressure or environmental change. Lines of code per engineer per week correlates loosely with productivity in the absence of any pressure to game it, but the moment it becomes a target, engineers produce longer code, split functions unnecessarily, and avoid the hard refactors that would shrink the file. The shadow elongates toward the lamp.

At the loose end of the spectrum sit vanity metrics: numbers that feel meaningful because they are large, trending upward, and easy to collect, but whose connection to any real outcome is tenuous or unmeasurable. Total commits, total lines of code in the repository, number of tickets closed — these can move in favorable directions while everything that matters moves in the opposite direction. A team working furiously to reverse a production catastrophe will generate a lot of commits. A team churning through paperwork while the codebase rots will close a lot of tickets.

The category a metric falls into is not fixed by the metric itself. It is determined by the relationship between the metric, the outcome you care about, and the conditions under which you are measuring. This means the same metric can be tight in one context and vanity in another. Mean time to recovery is a tight proxy for "we handle incidents effectively" at a team that tracks incidents honestly and fixes root causes. It becomes much looser at a team where on-call engineers close incidents as "resolved" the moment the alert clears, regardless of whether the underlying condition has been addressed. The metric did not change. The conditions changed.

### Proxies are always lossy — and that is survivable

Lossiness is not a reason to throw metrics out. Every observation of a complex system is lossy. A blood pressure reading loses information about the patient's stress level, hydration, caffeine intake, and the twenty-seven other factors that contribute to cardiovascular health. That does not make blood pressure useless — it makes it one data point in a broader picture. The physician who treats a single blood pressure reading as the whole truth about the patient's health will make mistakes. The physician who refuses to take blood pressure readings because they are imperfect will make worse ones.

The skill being built in this lesson — and across this entire guide — is neither blind trust in metrics nor allergic rejection of them. It is the habit of holding the proxy and the goal in your mind simultaneously: using the proxy because it is trackable and real while never forgetting that it is not the thing itself.

### The two reflex questions

Before you ask "is this number high or low?" ask two questions:

**1. What is this a proxy for?** Name the real outcome in plain language. Not "we want coverage above eighty percent" — but "we want our test suite to catch meaningful regressions before production." Not "we want fast deploys" — but "we want to deliver value to users frequently without risking stability." If you cannot name the real outcome in one sentence, you do not yet understand what you are measuring.

**2. How could this number look great while the real thing is bad?** This is the gap-finding question. It forces you to imagine the conditions under which the shadow would be long and dark while the person is absent. If you can answer this question concretely — "coverage looks great if we have assertion-free tests" — you have identified the proxy-goal gap and can now decide whether to patch the proxy (add assertion coverage checking), pair it with a guardrail (require that tests actually fail when code breaks), or simply be alert to the failure mode.

These two questions take thirty seconds. They save months of confusion when a team discovers that their beautifully green metrics dashboard coexisted with a slowly worsening system.

### Why this matters more as stakes rise

For personal projects and low-stakes experiments, metric sloppiness is cheap. If you measure test coverage loosely, the cost is a bug that slips through — annoying, not catastrophic. As the stakes rise — production systems, large teams, regulated industries, products that users depend on — the cost of confusing proxy with goal rises sharply.

Consider a team that tracks deployment frequency as their north-star quality metric. They ship often, the dashboard is green, leadership is pleased. What they have not noticed is that their "deployments" are largely feature-flag flips on already-deployed code — the actual binary has not changed in three weeks. Deployment frequency is a proxy for "we deliver safely and often." Feature-flag flips can be a real part of that story. But a team that ships a stale binary while flipping flags is not delivering in the sense that matters. The proxy looked great. The goal was silently degraded.

The corrective is not to stop measuring deployment frequency. It is to know — before you rely on the number — what counts as a deployment, what the proxy is standing in for, and what concrete scenario would let the number shine while the real thing suffers.

---

## The workflow (copy this)

This is a four-step workflow you can run on any metric you are about to collect, report, or act on. It takes a few minutes and it will catch proxy-goal confusion before it calcifies into a bad dashboard.

**Step 1: Name the goal.**
Write one sentence describing the real outcome you care about. Not the metric — the thing in the world you would observe if the metric were irrelevant and you could look directly. "The product behaves correctly for users under realistic conditions." "We can deploy at any time without fear." "The next engineer to touch this code can understand it without help."

**Step 2: Name the proxy.**
Write one sentence describing the metric: what it counts, how it is collected, what unit it is in. "Test coverage: the percentage of code lines executed by at least one test run, measured by the CI tool on each pull request."

**Step 3: Name the gap.**
Write one or two sentences describing the concrete scenario in which the proxy looks good and the goal is not met. "Coverage looks high if tests execute code but never assert on its output. A codebase with ninety-percent coverage and zero assertions would pass every coverage gate while catching no regressions."

**Step 4: Decide if the proxy is tight enough to trust.**
Given the gap you named, is this proxy close enough to the goal to make decisions on? Three possible answers: (a) yes, for the decisions we are making at this stakes level; (b) yes, if we add a guardrail metric that patches the most obvious failure mode; (c) no, we need a tighter proxy or a different measurement approach.

Run this workflow before adding a metric to any dashboard, before setting a threshold that gates a build or a release, and before reporting a number to leadership as evidence of quality.

---

## Produce the artifact

The lesson handle is a proxy-audit table. Fill it in for three real metrics from your current project — or use the examples below as a template. The table forces you to hold goal, proxy, and gap in the same view.

```markdown
## Proxy Audit — [Project or Team Name]
Date: ___________

| Metric | What I actually want (goal) | What the metric measures (proxy) | How it could look great while the goal is bad (gap) | Tight enough? |
|--------|----------------------------|----------------------------------|------------------------------------------------------|---------------|
| Test coverage (% lines) | The test suite catches meaningful regressions before production | % of code lines executed by at least one test | Tests execute code but assert nothing; coverage hits 90% with zero real verification | Only if paired with a check that tests actually fail when code breaks |
| Deployment frequency | We deliver value to users safely and often | Count of deployments per unit time, as defined by the CI/CD system | Feature-flag flips count as deploys; the binary hasn't changed in weeks | Only if "deployment" is defined to require a new binary or meaningful config change |
| Open bug count | The product is healthy and users are not suffering | Count of issues labeled "bug" in the tracker that are not closed | Bugs are triaged into "known issue" status that doesn't count; or the team stops filing bugs to keep the number clean | Only if paired with escaped-defect rate and on-call load |
```

Instructions for filling this in for your own project:

1. Pick three metrics you currently report or plan to report.
2. For each, write the goal in your own words — resist copying the metric name back in.
3. For the gap column, make it concrete: name the specific behavior or gaming move that would produce a good number with a bad outcome.
4. For the last column, be honest: "yes," "yes with guardrail," or "no, we need a better proxy."

If you cannot fill in the goal column without looking at the metric, you have discovered that you are collecting a number without knowing what it is for. That is the most valuable finding the table can produce.

---

## Pitfalls

**Pitfall 1: Celebrating the shadow** — "The tell:" The team announces that coverage hit ninety percent, deployment frequency doubled, or bug count hit an all-time low, and everyone moves on without asking whether the underlying outcome improved. The number went up; the conversation stopped there. "Fix:" Before celebrating a metric improvement, run step 3 of the workflow: describe how this good number could coexist with the bad outcome. If you cannot rule that scenario out, dig before you celebrate.

**Pitfall 2: Assuming the easiest-to-collect number is the right one** — "The tell:" The team measures commit count or story-point velocity not because anyone made a principled argument for those proxies but because they were already in the tool and required no extra instrumentation. Easy availability becomes confused with meaningfulness. "Fix:" Separate the question "what can we collect?" from "what should we collect?" Choose the proxy that best approximates the goal, then figure out how to collect it — not the other way around.

**Pitfall 3: Treating any single metric as the truth about quality** — "The tell:" A dashboard has one prominent number, a single score or percentage, that leaders reference as the evidence that quality is "good" or "bad." Decisions are made, people are praised or criticized, on the basis of one figure. "Fix:" Quality is a bundle. One metric captures one dimension of the bundle. Report metrics in clusters — at minimum, pair a throughput indicator with a stability indicator — and always pair a single prominent number with its known blind spots.

**Pitfall 4: Confusing precision with accuracy** — "The tell:" The coverage tool reports "87.4% coverage" to one decimal place, and the team treats that precision as meaning the measurement is accurate. The false specificity is reassuring. "Fix:" Precision is a property of the measuring instrument. Accuracy is a property of the relationship between the measurement and the thing you actually want to know. A broken thermometer that reads "98.6000°F" is precise and useless. Ask not "how many decimal places do we have?" but "how tightly does this number track the outcome we care about?"

**Pitfall 5: Forgetting the goal was never countable** — "The tell:" Over time, the proxy and the goal get conflated. The team stops saying "we want the test suite to catch regressions" and starts saying "we want eighty percent coverage." The metric has replaced the thing it was meant to stand in for. New decisions are made by optimizing the metric, not by asking whether the underlying outcome is actually improving. "Fix:" Periodically — quarterly is usually enough — return to the goal column of the proxy-audit table and re-read it in plain English. Ask: "If coverage disappeared as a concept and we could only look at production outcomes, would we say we are catching more regressions than we were a year ago?"

**Pitfall 6: Skipping the gap question because the metric is well-known** — "The tell:" A team adopts the DORA metrics because they are industry-standard and well-respected, and therefore skips the proxy-audit step. The metrics are good; the team's specific definitions and context are not examined. "Fix:" Industry-standard metrics are proxies too. They were designed by researchers under specific conditions to stand in for specific outcomes. The gap question is just as important for a respected metric as for one you invented yourself — arguably more so, because the familiarity of the name makes the gap easier to forget.

---

## Terms used

- **Proxy metric**: A measurable quantity whose changes tend to track changes in the real outcome you care about, used because the real outcome cannot be directly measured or is too expensive to observe continuously.

- **Goal versus proxy gap**: The set of conditions under which a proxy metric looks favorable while the real outcome it stands in for is not actually being achieved. The gap is always present to some degree; the question is whether it is narrow enough to live with.

- **Lossy measurement**: A measurement that captures part of the truth about a system but necessarily discards other parts. All proxy metrics are lossy; the question is which parts are discarded and whether those parts matter for the decisions being made.

- **Vanity metric**: A metric that moves in ways that feel positive and are easy to report but whose connection to real outcomes is tenuous or unmeasurable. Vanity metrics are not necessarily dishonest; they are often well-intentioned proxies whose gap has grown too wide to be useful.

- **Outcome over metric**: The principle that the real purpose of measurement is to understand and improve outcomes — not to improve the numbers. When the two come apart, outcomes take priority.

- **Single-number temptation**: The tendency to reduce the quality of a complex system to one prominent figure, which is comforting but misleading because quality is a bundle of partially orthogonal properties that cannot collapse to a scalar.

- **Test coverage**: The percentage of lines, branches, or paths in a codebase that are executed by at least one automated test. A proxy for "the test suite would catch regressions," not a direct measure of that outcome.

- **Assertion-free test**: A test that executes code without checking its output or side effects. Contributes to coverage metrics without contributing to defect detection. The canonical example of a proxy-goal gap in testing.

- **Deployment frequency**: The count of deployments per unit time. One of the four DORA metrics; a proxy for "we deliver value to users often and safely."

- **Feature flag flip**: Enabling or disabling functionality via a configuration flag rather than by deploying new code. Can affect whether a "deployment" event is counted, depending on how the team defines deployment.

- **DORA metrics**: A set of four metrics — deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time — developed by the DevOps Research and Assessment program to measure software delivery performance. Introduced more fully in Rung 2.

- **Escaped defect**: A defect that reaches users in production rather than being caught earlier in the development process. A tighter proxy for "users are suffering" than bug-tracker count.

- **On-call load**: The volume and intensity of work required of engineers who are responsible for responding to production incidents. A signal of system health that can be invisible to metrics that only count ticket closures.

- **Precision versus accuracy**: Precision is how many decimal places a measurement has; accuracy is how closely it tracks the real thing. A precise but inaccurate measurement is worse than a rough but accurate one, because it creates false confidence.

- **Guardrail metric**: A secondary metric paired with a primary one to catch the most obvious proxy-goal gaps. If deployment frequency is the primary metric, escaped-defect rate might be the guardrail — ensuring that deploying often does not mean deploying broken things.

- **Measurement scope**: The boundary of what a measurement includes and excludes. Changing scope without changing the label is one of the most common sources of proxy-goal drift.

---

## Going deeper

**Read:** The academic framing for proxy-goal gap is "surrogate endpoint" in medical research — fields that use intermediate biomarkers (blood pressure, cholesterol) as proxies for the outcomes that matter (heart attack, stroke). Reading about surrogate endpoint controversies will sharpen your intuitions about when a proxy is tight enough to trust for high-stakes decisions.

**Practice:** Pull up the metrics dashboard your team looks at most frequently. For each number on it, write the goal column from the proxy-audit table. If any goal takes you more than thirty seconds to articulate — or if you cannot articulate it at all — that is your first finding. Bring the completed table to your next retrospective and ask: which of these are tight proxies, which are loose, and which are vanity?

**Bridge to Rung 2:** The reason the DORA metrics have become a standard is precisely because single proxies are so easy to fool. Deployment frequency alone can be gamed. Bug count alone can be managed down by filing fewer bugs. The DORA four exist as a bundle because the researchers who assembled them noticed that no single proxy for delivery performance was tight enough to trust in isolation — each one's gap could be covered by one of the others. Rung 2 unpacks exactly how the four metrics interlock as throughput-stability pairs, and why the best teams win on both dimensions simultaneously.

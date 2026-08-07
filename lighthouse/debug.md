# Lighthouse — Web Quality Auditing: Debugging at Staff Level

> When the score is wrong, the gate is flaky, or the fix didn't move the field — the staff-level playbook for debugging the *measurement* as rigorously as you'd debug the code.

Most Lighthouse "bugs" are not bugs in the page. They are bugs in how you measured it, or a genuine gap between what the lab saw and what real users lived. The staff skill in this domain is refusing to trust a number until you know *which* number it is — lab or field, single-run or median, this-machine or Google's, this-version or last-version. This doc is the playbook for when quality signals go sideways: the failure taxonomy, the triage order, how to cut the search space, the nightmare bugs, the false trails that fool everyone, and when to stop root-causing and stabilize.

Ground yourself in the vocabulary first in [./concepts.md](./concepts.md); know the instruments in [./tools.md](./tools.md).

---

## How this layer fails

Lighthouse debugging is unusual because the "system under test" is a measurement pipeline sitting on top of a browser sitting on top of your page. Failures cluster into distinct families:

- **Variance failures.** The score changed but the page didn't. Run-to-run noise from server jitter, third-party timing, JavaScript non-determinism, and CPU contention on the host — especially brutal on shared CI runners — makes a single run meaningless. The failure mode is treating one number as signal and chasing a "regression" that is pure noise.

- **Lab-vs-field divergence.** The lab is green and the field is red, or the reverse. This is not a malfunction — it's the two datasets correctly reporting different realities. The failure is *interpreting* it wrong: "fixing" the lab number when the real-user problem lives somewhere the lab structurally cannot see (device diversity, warm caches, real interactions, network variability).

- **Configuration drift.** Two people, two machines, two numbers — different form factor, throttling method, Chrome version, extensions, or cache state. The report is "correct" for its conditions; the conditions just weren't the same. Most "Lighthouse is inconsistent" complaints are actually this.

- **Version-boundary shifts.** A score moved with zero code change because Lighthouse itself changed — a weight was re-tuned, a metric redefined, audits regrouped into Insights, a category removed. The pipeline moved the goalposts under a stationary page.

- **Throttling-model failures.** The default *simulated* throttling (Lantern) is a projection, not a measurement. When a page defeats the model's assumptions — heavy long-tail third-party requests, unusual main-thread patterns — the projected metrics diverge from what real throttling would produce, and you're debugging a model artifact, not the page.

- **Reachability / measurement-integrity failures.** Lighthouse audited something other than what you think — a login wall, a bot-detection page, a geo-redirect, a consent banner blocking render, a cold cache when users have warm ones. The score is real; it's just measuring the wrong page state.

- **Insight misattribution.** The estimated-savings number sent you down the wrong hole. Insight savings are *upper-bound model outputs*, not guarantees — treating them as precise predictions leads to fixes that don't pay off. See [./lessons/L07-reading-insights-and-diagnostics.md](./lessons/L07-reading-insights-and-diagnostics.md).

---

## The triage sequence

The first fifteen minutes have a fixed order, and the order exists to eliminate the *cheap, common* explanations before the *expensive, rare* ones. Do not skip ahead — most of the time you stop at step 2 or 3.

**First: establish which number you're even holding.** Before anything else, name the dataset. Is this **lab or field**? A single run or a **median**? From **your machine, CI, or PSI/Google's hardware**? Which **Lighthouse version**? A staff engineer will not debug a number they can't classify, because half the "regressions" evaporate the moment you realize you compared a local single-run to a Google-hosted PSI run. This costs thirty seconds and resolves the plurality of incidents.

**Second: rule out variance.** Run it again — three to five times, take the median, look at the *spread*. If the "regression" is inside the run-to-run range, there is no regression; there is noise, and you're done. This is step two because variance is the single most common false alarm and it's nearly free to test. Only once the median is stable is a movement real. ([./lessons/L06-throttling-variance-and-reproducibility.md](./lessons/L06-throttling-variance-and-reproducibility.md).)

**Third: rule out configuration and version drift.** If the median genuinely moved, ask what *else* changed besides the code. Different Chrome/Lighthouse version? Different throttling method or form factor? Extensions on? A CI runner change? Diff the *conditions* before you diff the page. A version bump that re-weighted the score is a five-minute lookup that saves a day of hunting for a code cause that doesn't exist.

**Fourth: confirm you measured the right page.** Open the report's final screenshot and the requests list. Did it capture your actual page, or a consent wall / login / error / bot page? Is the cache state what you intended? Only after this do you trust the audit content.

**Fifth: now read the findings — and confirm them in a trace.** With a stable, correctly-configured, right-page median in hand, read the top Insight by estimated savings, then *validate it in the Performance panel trace* before committing engineering time. The savings number is an upper bound; the trace is the truth.

The logic of the order: each step is cheaper and more common than the one after it. You spend your expensive attention (reading traces, planning fixes) only on numbers that survived the cheap filters.

---

## Localizing the fault

The domain's central question is always *where is the real cost*, and there are specific ways to halve the search space:

- **Bisect lab vs field first — it's the biggest cut.** The very first split is "is this a lab problem or a field problem?" PSI answers it in one screen. If the lab is fine and only the field is bad, you've eliminated everything the lab can measure and localized to the field-only causes — device diversity, warm cache, real interaction (INP), network variability. That single split removes half the possibility space instantly.

- **Bisect the metric, not the page.** A performance score is a weighted sum of six metrics. Read *which metric* is red before touching anything — a bad TBT and a bad CLS have entirely disjoint root-cause sets (main-thread JavaScript vs layout instability). Identifying the drag metric via the scoring calculator cuts you from "the page is slow" to "the main thread is blocked," which is a different investigation with different tools.

- **Bisect the resource set.** Once you know the metric, the Insight points at a cluster of resources or elements. For LCP, the `lcp-discovery`/`lcp-phases` Insights split the LCP time into phases (time to first byte, resource load delay, load time, render delay) — that phase breakdown *is* the bisection, telling you whether the problem is the server, the resource discovery, the download, or the render. For CLS, the culprits Insight names the specific shifting elements. Let the Insight partition the page for you.

- **Bisect across routes to find shared vs local causes.** If one route is slow, the cause is likely on that route. If *many* routes regressed together, the cause is almost certainly shared — a common header, a global script, a layout component, a new third-party tag. A multi-route sweep (Unlighthouse / LHCI url arrays) that shows a *cluster* of routes failing identically localizes you straight to shared code.

- **Bisect the throttling model.** When you suspect a Lantern (simulated) artifact, run the same URL under `--throttling-method=devtools` (applied throttling). If simulated and applied disagree sharply, the fault is in how the model projects *this* page, not in a broad page problem — and the delta itself tells you the page has characteristics the simulation mishandles.

- **Bisect time with report archives.** When "it used to be fast," pull the archived JSON reports and binary-search the history for the run where the metric jumped, then align that date with your deploy log. The report before the jump and the report after it, diffed at the per-audit level, name the change.

---

## The hard bugs

**The CI heisenbug — green locally, red in CI, and never the same twice.** Your gate fails intermittently and no one can reproduce it on their laptop. The cause is almost always variance amplified by a shared CI runner: noisy neighbors steal CPU mid-run, inflating TBT and LCP unpredictably. A staff engineer corners it by *raising the sample* (`numberOfRuns` 5+, median), *loosening the gate to reality* (threshold at `median − 2×spread`, derived from measured CI variance, not a round 90), and pointing collection at a **static build** so a slow staging server can't be the variable. If it still flakes, the runner itself is the bug — pin resources or move to a dedicated runner. You do not fix a heisenbug by tightening the gate; you fix it by measuring the noise floor and setting the gate above it.

**The invisible INP regression — field-only, lab-blind.** Interaction latency degrades for real users but every lab run stays green, because Lighthouse never clicks anything and only proxies INP through TBT. TBT and INP can diverge completely: a page with low blocking time during load can still have a catastrophic click handler. A staff engineer corners this by refusing to rely on the lab for interaction — RUM with web-vitals.js measuring real INP, tagged by release, so the regression is visible and attributable in production days before CrUX would show it. The lesson is structural: when the metric requires interaction, no synthetic run will ever catch it.

**The phantom regression from a version bump.** The score drops, everyone hunts the diff, and there is no code cause — Lighthouse itself changed the weights, redefined a metric, or regrouped audits. This is a prod-only-of-the-toolchain bug: it only appears when the version floats. Corner it by pinning the Lighthouse/Chrome version in CI, treating upgrades as deliberate reviewed events with an explicit re-baseline, and *always* checking the version delta in triage step three before spelunking the code.

**The warm-cache mirage.** The lab (cold cache, first visit) shows a slow FCP/LCP that real users — mostly returning visitors with warm caches — never experience, so you burn effort optimizing a first-load path that a small fraction of traffic hits. The inverse also bites: users on cold caches suffer a path your warm local runs never show. Corner it by *deciding and controlling* cache state deliberately for each question, and by weighting the fix against the CrUX/RUM split of new vs returning visitors — optimize the load state your actual traffic experiences.

**The third-party time bomb.** A vendor script you don't own regresses overnight — their CDN got slower, they shipped a heavier bundle — and your scores fall with no change on your side. It's maddening because you can't fix their code. A staff engineer corners it by *isolating* the third party in a trace to prove the cost is theirs, quantifying it, and then applying the levers you *do* own: defer/async loading, facade patterns, or a `warn`-not-`error` assertion carve-out for third-party audits so their volatility doesn't red your builds while you negotiate or replace the vendor.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The score dropped, so we regressed the code."** Not until you've ruled out variance and version drift. The plurality of "regressions" are one-run noise or a Lighthouse upgrade. Chasing the code first is the domain's single most common wasted day.

- **"Estimated savings says 1.2s, so this fix gives us 1.2s."** Insight savings are *upper bounds* under best-case assumptions, not predictions. Teams commit a sprint to a fix promising a big number and land a fraction of it. Treat savings as *ranking signal*, confirm the real cost in a trace, and set expectations at "up to," never "will."

- **"Lab is green, so users are fine."** The lab cannot see device diversity, warm caches, network variability, or real interaction. A green lab score coexisting with failing field CWV is normal, not contradictory. Believing the lab over CrUX is how teams ship a "fast" site users experience as slow. ([./lessons/L05-lab-versus-field-the-crux-divergence.md](./lessons/L05-lab-versus-field-the-crux-divergence.md).)

- **"TBT is fine, so interactivity is fine."** TBT is a *load-phase* proxy for INP, not INP itself. A page can have great TBT and terrible real INP from a heavy handler on a specific interaction. Only field INP tells you the truth about interactivity.

- **"Our field CWV got worse, so our latest deploy broke it."** CrUX is a 28-day rolling p75 window — it lags and smooths. A movement today reflects weeks of traffic, possibly a seasonal device-mix shift or a change from *before* your deploy. Correlating a CrUX move to a single recent release without RUM to pinpoint it is a classic misattribution.

- **"PSI's lab score doesn't match our CI, so one is broken."** They run on different hardware and networks by design. The absolute numbers are *supposed* to differ; only the trend within each surface is comparable. Chasing that gap is chasing nothing.

- **"The homepage scores great, so the site is fast."** One URL is not the site. The homepage is often the most optimized page and the least representative of checkout, search, or product routes where the money and the real cost live.

---

## When to stop debugging

Root-causing is a luxury of a stable system. When quality is actively harming users or blocking the team, a staff engineer stops hunting the cause and stabilizes first — then investigates from safety.

**Mitigate or roll back first when:**

- **A real-user CWV regression is live and worsening** (confirmed in RUM, not just a wobbly lab number). If a bad deploy is degrading field INP or LCP for real traffic, roll it back *now*. The field harm is accruing every minute; the root cause will still be there to study once users are safe. Do not root-cause a live regression on the users' time.

- **A flaky quality gate is blocking every PR.** If LHCI is red from variance and nothing can merge, the *pipeline* is the incident. Drop the gate to `warn`, or widen the threshold to the measured noise floor, so the team unblocks — then fix the variance properly (more runs, static build, dedicated runner) as a separate, non-urgent task. A gate that blocks good code is worse than no gate.

- **A third-party regression you don't control is failing builds.** Carve it to `warn`, unblock, and pursue the vendor fix or replacement on a normal cadence. Don't let code you can't touch hold the pipeline hostage.

- **The cost of continued investigation exceeds the cost of the symptom.** A two-point score wobble on a low-traffic route is not worth a day. Mitigate (accept, widen the gate, note it) and move on.

**Preserve evidence while you stabilize** — the discipline that separates a rollback from a cover-up:

- **Archive the failing report's full JSON before you roll back**, not just the score. The per-audit detail is what lets you diff the bad state against the good one later; the number alone is useless for post-hoc analysis.
- **Snapshot a Performance-panel trace of the bad state** if you can capture one, so the specific resource/task cost survives the rollback.
- **Record the exact conditions** — version, form factor, throttling, run count, cache state, timestamp, commit SHA — so the post-incident repro is deterministic.
- **Note the RUM/CrUX field readings at the moment of mitigation** so you can later confirm the rollback actually helped real users, closing the loop the mature quality program (L10) is built around.

The staff judgment: stabilize on the users' behalf immediately, but never destroy the evidence that lets you prevent the next occurrence. A rollback that discards the failing report is a bug you'll ship again.

---

## See also

- [./tools.md](./tools.md) — the instruments this playbook wields
- [./concepts.md](./concepts.md) — the ten-rung ladder and every underlying idea
- [../web-performance/_index.md](../web-performance/_index.md) — the wider performance discipline
- [../debugging/_index.md](../debugging/_index.md) — general systematic debugging method this specializes
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first, preserve-evidence discipline at org scale

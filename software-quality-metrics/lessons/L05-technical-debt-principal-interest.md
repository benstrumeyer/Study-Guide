# Naming Technical Debt as Principal and Interest

> **Debt is a financing tool, not a sin**: the danger isn't the shortcut you took — it's the interest that shortcut charges on every future change you make nearby.

**Tier:** Intermediate  ·  **Lesson handle:** A debt-pricing entry for three real debts: each named by kind, with its interest estimated in concrete terms (cost per change × change frequency), ranked by interest, plus which you'd consciously NOT pay down.

---

## Intuition

Picture a small business owner who needs a commercial kitchen. She can build it properly — commercial-grade ventilation, code-compliant electrical, the works — or she can open fast using her home kitchen with a temporary variance. The home kitchen is cheaper upfront, and it gets her to market in time for the holiday season. That's the loan she takes.

Now imagine the restaurant takes off. Orders pour in. Every week she pays interest on that loan: the gas burners are undersized so prep takes longer, the ventilation hood keeps tripping the smoke alarm and staff have to stop and reset it, and every time a health inspector comes she scrambles to patch something new. None of that was free. She is paying, just not in a lump sum up front — she's paying a small fee on every single service, every single day.

That is technical debt. The **principal** is the one-time cost to fix it properly — retrofit the commercial kitchen. The **interest** is what she pays on every future operation that brushes up against the shortcut: the extra minutes per service, the alarm resets, the inspector scrambles. If she opens a second location and the first kitchen gets decommissioned, the interest stops. Dead kitchen, no interest. But she still technically owes the principal — it just no longer matters.

This metaphor does three things that the usual "bad code is debt" framing doesn't. First, it separates the one-time fix from the ongoing tax, so you can reason about them independently. Second, it makes clear that the danger is the interest rate times the frequency of touching the debt, not the ugliness of the original shortcut. Third, and most importantly, it makes space for debt to be a legitimate tool: taking on debt to ship by a deadline can be the right call, as long as you have a repayment plan. A loan is not a moral failing. An unpayable loan is a different matter.

When you walk into a codebase review and say "this code is bad," you have said almost nothing actionable. When you say "this auth middleware is deliberate-and-reckless debt; we change it roughly three times a sprint; each touch adds about two hours of careful navigation to avoid breaking session handling; that's six hours of interest per sprint and it's been running for eight months" — that is a defensible, prioritizable claim. This lesson is about producing that second sentence.

---

## What's actually happening

### Principal: the one-time fix cost

Principal is what it would cost, right now, to replace the shortcut with the better design. It is a one-time number. You pay it once and the debt is gone.

Principal is often the number that gets the most airtime in debt conversations — "this will take three weeks to refactor properly" — but it is actually the less important number for most decisions. A three-week refactor that saves ten minutes per change in a file you touch once a year is not a priority. A two-day refactor that saves three hours per change in a file you touch every other day is an emergency.

Estimating principal requires a bit of care. You are not estimating how long the ideal rewrite would take in theory; you are estimating how long the minimal correct fix takes, including the risk work: understanding what the old code actually does (often the expensive part), writing the replacement, migrating callers, and getting confidence through tests. It is usually larger than the initial optimistic guess and smaller than the doomsday "we'd have to rewrite everything" estimate. A rough range is fine — "one to three days" beats "unknown" and beats "a week" when the true answer is closer to two days.

### Interest: the ongoing tax per change

Interest is what the shortcut costs you on each future change that touches it. It is per-touch, not per-month. This is the crucial distinction.

Interest takes several forms:

**Comprehension drag.** The shortcut is harder to understand than the clean design would be. Every developer who opens the file pays a tax in reading time, mental model construction, and "wait, why does it do this?" interruptions. This is often invisible because it doesn't show up in any log — it just bleeds away as slow code review, slow onboarding, slow debugging.

**Navigation cost.** The shortcut has unexpected coupling. To change A you have to understand B, C, and D, and carefully avoid breaking E. In a clean design you'd change A and be done. This shows up as "I thought this would take two hours and it took eight."

**Defect rate.** The shortcut is fragile — the invariants it depends on are implicit, not enforced. Changes near it produce bugs at a higher rate than changes elsewhere. This is the most expensive kind of interest because bugs don't just cost fix time; they cost trust, on-call load, and customer impact.

**Test friction.** The shortcut is hard to test — tightly coupled, reliant on global state, with no seams for dependency injection. Every test you write against it is expensive to write and brittle to maintain. This compounds: low test coverage on a fragile area means you need more manual verification time per change.

Interest compounds when multiple forms are present at once. A file with high comprehension drag, implicit coupling, and low test coverage charges you on all three dimensions every time you touch it.

### The clarifying rule: interest only accrues where you keep working

This is the single most useful filter in debt prioritization, and it is the one most often skipped.

Debt in frozen code — code that nobody has touched in two years and nobody is going to touch — charges no interest. The principal is real, but if you never touch the code, you never pay the interest. That three-week refactor for code nobody uses is not a refactoring project; it is a write-off.

Before you price any debt, check the change frequency of the files involved. You can get this from your version control log: how many times has this file been modified in the last six months, twelve months? If the answer is zero or near-zero, the debt is likely principal with no interest. File it. Move on. Come back if usage picks up.

This rule has a corollary: debt in **hot files** — files that get touched constantly — charges interest constantly. A hot file with even a modest per-change cost can run up more total interest in a month than a badly tangled module nobody looks at.

Change frequency is not the only signal. You also need to ask whether the file is on a trajectory toward more activity or less. A module that is currently quiet but is the target of a major new feature next quarter is about to start charging you a lot. Price it now before the work starts.

### The four kinds of technical debt

Not all debt is the same, and naming the kind is not academic — each calls for a different response.

#### Deliberate-and-prudent

This is the legitimate financing tool. You know the better design. You consciously choose not to implement it right now because shipping matters more than perfection right now, and you have a plan to pay it back. "We're hardcoding the tenant ID to get this pilot out; we'll parameterize it when we onboard customer two" is a deliberate-and-prudent debt with a clear trigger for repayment.

```typescript
// Shortcut: tenant ID hardcoded to ship the pilot by Friday. Repay when
// customer #2 signs — parameterize TENANT_ID and thread it through the
// caller chain below. Tracked as DEBT-114.
const TENANT_ID = "acme-pilot";

function calculateInvoice(order: Order) {
  return applyDiscount(order, TENANT_ID); // every caller assumes one tenant
}
```

The defining features: the decision was conscious, the trade-off was understood, and there is a repayment plan — even an informal one. This kind of debt is not a failure. It is engineering judgment. A team that never takes on deliberate-and-prudent debt is a team that ships late.

The risk: the repayment plan evaporates when the deadline passes. "We'll fix it after launch" is the most frequently broken promise in software. Deliberate-and-prudent debt requires actually writing down the plan and actually revisiting it on a schedule.

#### Deliberate-and-reckless

You knew there was a better way (or suspected there was), and you took the shortcut anyway with no plan to repay. "We'll just put it all in one file for now" with no follow-up is the pattern. So is "we don't have time for tests" as a repeated posture, not a one-time trade-off.

The defining feature: there was no real intent to repay. The shortcut was chosen because it was easy, not because it was the right trade-off. This is the kind of debt that metastasizes — one reckless shortcut invites the next, because the baseline standard is already compromised.

The response to deliberate-and-reckless debt is not moralizing — it is understanding what pressure produced it and fixing the pressure. Teams don't take reckless shortcuts out of laziness; they take them because they were being crushed. The debt is a symptom.

#### Inadvertent

You didn't know the better design existed when you built it. You learned it later — by reading, by shipping a similar feature more cleanly the second time, by hiring someone who'd seen the pattern before, by the code's behavior making the problem obvious. The original design was the best you could do at the time.

This is how learning works, and it is the most common kind of debt in growing teams. It is nobody's fault. A codebase written three years ago reflects what the team knew three years ago. The question is not "why didn't they do it better?" — the question is "now that we know better, is this worth fixing?"

Inadvertent debt often comes in clusters: a whole module that was written before the team understood the domain well, a whole service that was built before the team had discovered the right abstraction. These clusters can be large and daunting, but they are also intellectually satisfying to fix because you are applying genuine new insight to old work.

#### Bit-rot

The code was fine when it was written. The world moved and the code didn't. This includes aged dependencies that have accumulated security advisories, integration points that relied on a third-party API contract that has since shifted, configuration assumptions that made sense on the old infrastructure but not the new, and patterns that the rest of the codebase has standardized away from.

Bit-rot is insidious because nothing obviously broke. The code still runs. But it runs against a context that no longer matches its assumptions, and the mismatch shows up as: upgrade paths that are now unusually painful, security scanner alerts that pile up, and "compatibility shims" that have accreted around an old module to keep it working with modern neighbors.

The response to bit-rot is usually different from the response to other kinds: it often requires external forcing functions (a dependency reaching end-of-life, a platform migration) rather than pure internal prioritization. Building awareness of your bit-rot inventory before those forcing functions arrive is what gives you lead time.

### Why naming the kind matters in practice

If you go to your tech lead and say "this module has technical debt," you will get a nod and nothing will happen. If you say "this is inadvertent debt from when we didn't understand event sourcing — we've since built three cleaner examples, and this module is the last holdout from the old pattern, and it's touched in roughly a third of our payment-flow changes," you have given them something to act on.

The kind of debt determines the conversation:

- **Deliberate-and-prudent**: "Is the repayment plan still live? Is the trigger still upcoming? Should we accelerate given current interest costs?"
- **Deliberate-and-reckless**: "What pressure produced this and is that pressure still active? Does this need a team-level conversation about standards?"
- **Inadvertent**: "Do we now have a better pattern to apply? Is this module's change frequency high enough that the migration pays?"
- **Bit-rot**: "What's the timeline on the external forcing functions? Do we want to get ahead of them or react when they hit?"

Different conversations, different stakeholders, different urgency.

### Pricing interest against change frequency

Here is the arithmetic that turns a vague complaint into a prioritizable claim.

**Step 1: Estimate cost per change.** When a developer touches this file or module, how much extra time does the debt add to their work, compared to what a clean equivalent would cost? Include: reading time to re-orient, navigation cost to avoid breaking coupling, extra test friction, and the defect-rate premium (probability of introducing a bug times the expected cost to fix it). This is inherently approximate. A range is fine. "About an hour" or "somewhere between two and five hours" is enough.

**Step 2: Measure change frequency.** Pull the commit log for the last six to twelve months. How often is this file changed? Express it as "changes per sprint" or "changes per month" — whatever unit your team thinks in. Don't just count file-level changes; include the changes that touch adjacent files because of the coupling the debt creates.

**Step 3: Compute monthly interest.** Multiply cost per change by change frequency. "Two hours per change, touched about eight times per month — sixteen hours per month of interest."

**Step 4: Sanity-check against principal.** If principal is ten days of work and interest is sixteen hours per month, you break even in about four months. That is a straightforward paydown case if the file's activity level isn't going to drop. If principal is ten days and interest is two hours per month, you need about twenty months to break even — much weaker case, and probably not the right priority.

**Step 5: Compare across debts.** Do this math for your candidate debts and rank by monthly interest. The highest-interest debts are the ones most worth discussing. This ranking won't be perfect — estimates are rough, and some debts are hard to compare — but it shifts the conversation from "which code is ugliest" to "which code is costing us the most right now."

This framework also makes explicit when debt should be left alone. If you have three debts and two of them are in frozen code, they do not belong on your backlog regardless of how bad they look. Name them, document them, and revisit if the files come back to life.

---

## The workflow (copy this)

1. **Identify a candidate debt.** You notice something during a code review, a bug investigation, or sprint planning. A piece of code that is consistently harder to work with than the surrounding code. A file that keeps coming up in post-incident notes. A module that gets mentioned in every estimation discussion.

2. **Locate it precisely.** Name the files, modules, or interfaces involved. Be specific — "the authentication system" is too vague; "the session validation logic in `src/auth/session.ts` and its callers in the three middleware files" is a debt location.

3. **Name the kind.** Ask: Was this a conscious trade-off with a plan? (Deliberate-and-prudent.) A conscious shortcut with no plan? (Deliberate-and-reckless.) A design that reflected what we knew at the time, but we've since learned better? (Inadvertent.) Code that was fine but the world moved? (Bit-rot.) More than one kind can apply — name the dominant one.

4. **Estimate the principal.** What would it cost, in developer-days, to fix this properly? Give a range. Include understanding time, implementation time, migration time, testing time. Be honest that this is an estimate.

5. **Estimate cost per change.** When someone touches this code in its current state, how much extra time does the debt add? Think through comprehension drag, navigation cost, defect risk, and test friction. Give a range.

6. **Measure change frequency.** Check the VCS log for the last six to twelve months. How often is this file (or these files) changed? Express as changes per month.

7. **Compute monthly interest.** Cost per change × changes per month. Write it down as a concrete number or range.

8. **Compare to principal.** How many months of interest equals the principal? That is the rough break-even point if you pay it down now.

9. **Make a recommendation.** Given the interest rate, the principal, and the trajectory (is this file going to get touched more or less?), what do you recommend? Pay down now? Accept and monitor? Leave alone (zero-interest debt)? Tag for opportunistic cleanup?

10. **Record the entry.** Write it up in the format below so others can reason about it without re-doing the analysis.

---

## Produce the artifact

For each of three real debts in your codebase, fill in one entry in this template. Then rank the three by monthly interest, and for each one state whether you would consciously not pay it down — and why.

```
## Debt Entry

**Location:** <file(s) or module name; be specific>

**Kind:** <Deliberate-and-prudent | Deliberate-and-reckless | Inadvertent | Bit-rot>

**Description:** <One to three sentences: what is the shortcut, and what would the better design look like?>

**Principal estimate:** <Developer-days to fix properly; give a range>
- Includes: understanding time, implementation, migration, testing

**Cost per change:** <Hours of extra work each time a developer touches this>
- Comprehension drag: <estimate>
- Navigation/coupling cost: <estimate>
- Defect risk premium: <estimate>
- Test friction: <estimate>
- **Total per change:** <range>

**Change frequency:** <Number of changes to these files in last 6–12 months; normalize to per-month>

**Monthly interest:** <cost per change × changes per month>

**Break-even:** <Principal ÷ monthly interest = months to recoup>

**Recommendation:** <Pay down now / Accept and monitor / Leave alone / Opportunistic cleanup>

**Reasoning:** <Why this recommendation given the interest rate, principal, and trajectory?>

**Consciously NOT paying down?** <Yes/No — if yes, why is carrying this debt the right call?>
```

After filling in all three entries, add a one-paragraph summary ranking them by monthly interest and explaining which one you would address first and why.

Example (abbreviated, for illustration only — use real numbers from your own codebase):

```
## Debt Entry

**Location:** src/billing/invoice-generator.ts (and 4 caller files)

**Kind:** Inadvertent

**Description:** The invoice calculation was written before we understood our pricing
model well. It mixes discount logic, tax logic, and currency conversion in a single
700-line function. The better design separates these into three composable transformers
that the rest of the codebase now uses for similar operations.

**Principal estimate:** 3–5 developer-days
- Includes: mapping existing behavior (1 day), implementing transformers + migrating
  callers (2 days), regression test coverage (1–2 days)

**Cost per change:** 2–4 hours
- Comprehension drag: ~1 hour to re-orient on each change
- Navigation/coupling cost: ~1–2 hours to avoid breaking the interleaved logic
- Defect risk premium: ~30 min (billing bugs have high cost)
- Test friction: ~30 min (tests are integration-only, slow to iterate on)
- Total per change: 2–4 hours

**Change frequency:** ~6 changes/month (new discount types, tax rule updates, currency additions)

**Monthly interest:** ~12–24 developer-hours/month (call it ~2–3 developer-days/month)

**Break-even:** ~3–5 days principal ÷ 2–3 days/month interest = ~2 months

**Recommendation:** Pay down in the next quarter

**Reasoning:** Two-month break-even with high and growing change frequency (pricing model
is actively expanding). Interest is already significant and likely to increase.

**Consciously NOT paying down?** No — the break-even is short and the trajectory is upward.
```

---

## Pitfalls

**Pitfall 1: Labeling everything you'd rewrite as "debt"**
The tell: your debt list includes every piece of code you personally dislike, regardless of whether it's causing problems. "I would have used a different pattern" is an aesthetic preference, not debt. The fix: require that every entry on your debt list have a concrete per-change cost estimate. If you can't name a real cost the shortcut is charging, it isn't debt in the financial sense — it's just code you'd have written differently. That's fine to note, but it doesn't belong in the prioritization queue.

**Pitfall 2: Treating deliberate-and-prudent debt as a moral failing**
The tell: code reviews relitigating past decisions that were reasonable at the time, or a team culture where taking any shortcut is seen as unprofessional. The fix: make the distinction explicit. When you see a shortcut that had a real purpose (shipping by a deadline, validating a hypothesis before over-engineering), name it as deliberate-and-prudent. Ask about the repayment plan rather than condemning the decision. The conversation is "is the plan still live?" not "how did this happen?"

**Pitfall 3: Paying down zero-interest debt for aesthetic reasons**
The tell: a refactoring project targeting code that nobody touches. The arguments are always about cleanliness, maintainability in principle, and "it'll be easier when someone needs to change it." The fix: pull the commit log. If the file hasn't been touched in two years, ask out loud: "What evidence do we have that someone will need to change this?" Cleanup for its own sake isn't wrong, but it should not displace paydown of genuine high-interest debt. Schedule it explicitly as a low-priority background task, not as a sprint priority.

**Pitfall 4: Ignoring high interest in hot files because the fix looks big**
The tell: everyone knows this module is painful, but the principal estimate is large enough that no one puts it on the roadmap. Meanwhile the team keeps paying the interest every sprint. The fix: compute the break-even and make it visible. "This will cost four weeks to fix, but we're paying about three weeks per month in compounded interest — we've already paid for this refactor several times over" is a conversation that changes the prioritization. The size of the principal is not an argument for not fixing; it is an argument for sequencing and funding.

**Pitfall 5: Confusing a missing feature with debt**
The tell: "we don't have retry logic on this queue consumer" or "there's no rate limiting on this endpoint" gets filed as technical debt. The fix: ask whether the thing being described is a shortcut taken when building something that was built, or a thing that was never built at all. Missing features are backlog items. Debt is a shortcut taken on something that does exist. The distinction matters because debt paydown replaces something; feature work adds something. They belong in different queues and require different resourcing conversations.

**Pitfall 6: Conflating principal and interest when discussing with stakeholders**
The tell: "this debt will take three weeks to fix" — said with no mention of ongoing cost — lands as "three weeks of engineering work for no visible user benefit." The fix: always present them together. "This shortcut is currently costing us about a day and a half per sprint; the fix is a three-week investment that pays back in roughly five sprints and then runs free." That is a sentence a product manager can reason about. The first framing is a request for engineering indulgence. The second is a return-on-investment argument.

---

## Terms used

- **Technical debt**: The ongoing cost imposed on future changes by a shortcut taken in the past. The metaphor frames it as a loan: principal (one-time fix cost) plus interest (ongoing per-change tax).

- **Principal (debt)**: The one-time cost to properly fix the shortcut — the investment required to eliminate the debt entirely. Paid once; debt gone.

- **Interest (debt)**: The ongoing cost the shortcut charges on every future change that touches it. Accumulates for as long as the shortcut exists and the code is actively changed.

- **Deliberate-and-prudent debt**: Debt taken consciously, with a clear understanding of the trade-off and a plan to repay. A legitimate engineering financing tool.

- **Deliberate-and-reckless debt**: Debt taken with no real intent or plan to repay. Often the result of sustained pressure rather than individual carelessness.

- **Inadvertent debt**: Debt created because the better design wasn't known at build time. Reflects learning, not failure.

- **Bit-rot**: Debt that accrued because the world (dependencies, platform, requirements) moved while the code stood still. The original code was fine; its context is no longer.

- **Change frequency**: How often a given file or module is modified over a defined period, typically measured from VCS history. The multiplier on per-change interest cost.

- **Hot file**: A file changed very frequently. Debt in hot files charges interest constantly; hot files are the highest-priority candidates for debt paydown.

- **Debt interest pricing**: The practice of quantifying debt cost as (cost per change) × (change frequency), producing a monthly or per-sprint interest figure comparable across debts.

- **Code churn**: A proxy for change frequency; the volume of lines added, removed, or modified in a file over a period. High churn combined with high defect density is a strong signal of high-interest debt.

- **Return on investment (paydown)**: The ratio of interest saved to principal spent on debt paydown. A short break-even period (principal ÷ monthly interest) indicates a high-ROI paydown candidate.

- **Proxy metric**: A measurable stand-in for something you actually care about but can't measure directly. Debt metrics (complexity, churn, coupling) are proxies for "how much does this code slow us down."

- **Boy-scout rule (leave it better)**: The practice of making small improvements to code you're touching anyway — a form of incremental, zero-extra-cost debt paydown embedded in normal work.

- **Incremental paydown**: Reducing debt gradually through regular small improvements rather than a single large refactoring project. Typically lower-risk and easier to fund than a big-bang rewrite.

- **Refactoring quarter (anti-pattern)**: A dedicated calendar period set aside to pay down debt, with no feature work. Almost always fails because the business pressure doesn't actually pause, and the team loses momentum and goodwill without delivering visible value. Incremental paydown embedded in feature flow is more durable.

- **Escaped defect**: A bug that made it past development and testing into production. Debt with high defect-rate interest contributes to escaped defects; escaped-defect rate is a downstream signal of interest being paid.

---

## Going deeper

**Read:**
- Ward Cunningham's original 1992 description of the debt metaphor is worth finding in its original form — it is short, precise, and frequently misquoted. His intent was always deliberate-and-prudent debt; the expansion to cover all bad code came later and diluted the metaphor.
- Martin Fowler's writing on technical debt taxonomies is the canonical source for the four-quadrant classification (deliberate/inadvertent × prudent/reckless) used in this lesson.
- Any thorough post-mortem on a large codebase migration will give you vivid examples of bit-rot and inadvertent debt at scale — the migration post-mortems that major engineering blogs have published are particularly instructive, without naming any specific ones here as canonical.

**Practice:**
- Run the debt-pricing workflow on three real debts in a codebase you work in — not hypothetical ones. The first time you do this with real VCS data the numbers are often surprising in both directions.
- Pull the commit frequency histogram for the files on your current debt list. Identify which have been untouched for six or more months. Remove them from the active prioritization queue and see what shifts.
- In your next sprint retro, try naming one pain point by kind of debt rather than just "this code is messy." Notice whether the conversation changes.

**Bridge to Rung 6:**
This lesson gives you a way to price debt and rank it. But once you start tracking debt — logging it in a backlog, measuring it with tools, reporting it to leadership — you have created a metric. And metrics have a way of becoming targets. The moment "reduce debt count" becomes a team goal, someone will start closing debt items by reclassifying code rather than fixing it. The question of which metrics to track, how to report them, and how to pair them with guardrails so that the easiest way to improve the number is the thing you actually want — that is the design problem Rung 6 addresses.

# Choosing a Frontend Framework: React vs Vue vs Angular
## Debug Playbook — When the Choice Went Wrong

> This file is for the moment someone says "I think we picked the wrong framework." Most of the time they are wrong about *why*, and sometimes they are wrong that anything needs to change at all. Your job is triage, not agreement.

---

## Start here: three questions before you touch anything

1. **Is this pain actually about the framework, or is the framework just where the pain is visible?** Most "wrong framework" complaints are architecture problems, team problems, or process problems wearing a framework costume. Section 1 below is a differential diagnosis — work through it before you accept the framework as the cause.
2. **Is this endurable or is it compounding?** Pain that stays flat is a tax you can budget for. Pain that gets worse every sprint — onboarding time climbing, incident rate climbing, senior engineers spending more time on workarounds than features — is a debt that compounds, and compounding debt eventually forces the expensive move whether you plan for it or not. Section 3 gives you the actual triage sequence.
3. **What does "fixed" look like, concretely, and how would you know?** If nobody can state the success criterion, you are not ready to spend engineer-months on a remedy of any size. Write it down before you pick a path.

The rest of this file is organized around those three questions: a failure taxonomy (question 1), a rewrite-reflex checkpoint (the thing that derails question 2), and a triage sequence with strangler patterns (question 3).

---

## 1. The failure taxonomy: four categories, and how to tell them apart

The single most common mistake in this situation is skipping straight to "we need to rewrite in X" without diagnosing which of these four categories the pain actually belongs to. They require different remedies, and three of the four have nothing to do with the framework at all.

### Category A — Genuine framework mismatch

The framework itself is fighting the problem you have. This is real but rarer than people think.

**Symptoms:**
- The thing you need the framework to do is structurally outside what it does well, and you knew this going in but chose anyway under pressure (a deadline, a founder preference, a template someone copied).
- You are fighting the framework's own idioms constantly — writing code that works *against* its rendering model, its reactivity model, or its routing model, not just code that's unfamiliar to the team.
- A platform requirement changed after the pick and the current framework genuinely cannot serve it (you now need React Native-grade mobile code sharing and you're on Angular or Vue; you need Angular's `ng update` migration discipline on a 40-engineer, 8-year-horizon regulated codebase and you're on unmanaged React).

**How to confirm it's really this:** name the specific capability gap in one sentence, and check whether a *senior* engineer fluent in the current framework agrees the gap is real — not "annoying," structurally real. If you can't get a fluent senior to agree, it's probably not Category A.

**What this is not:** "the syntax feels foreign," "our new hire prefers what they used before," "a blog post said the other one is faster." None of these are framework mismatch. See Category C and D.

### Category B — Architecture problem, framework-shaped

The framework is fine. The way it was used is not. This is the single most common category, and it is almost always the one presented as "we picked the wrong framework."

**Symptoms:**
- State is scattered with no clear ownership — global stores, prop-drilled state, and component-local state for the same data in different corners of the app, regardless of which framework you're in.
- No clear layering between data-fetching, business logic, and presentation, so every change touches three layers to be safe.
- The React case specifically: no compiler, no lint discipline, hand-rolled `useMemo`/`useCallback` scattered inconsistently, or an RSC/client boundary that was never designed, just accreted.
- The Angular case specifically: NgModules from a pre-standalone era mixed haphazardly with new standalone code, RxJS and signals both in play with no rule for which owns what.
- The Vue case specifically: Options API and Composition API mixed page-to-page with no migration plan, so every new engineer has to learn both to be productive anywhere.

**How to confirm it's really this:** pick the three files developers complain about most and read them. If the complaint is "this file is 900 lines and does five unrelated things," that is an architecture problem in any framework you put it in. Rewriting the framework underneath a bad architecture reproduces the bad architecture in a new dialect within two quarters — this is the single most common trap in Category B, because a rewrite gets it a fresh, temporarily-clean codebase, and the team correctly feels relief, and incorrectly attributes that relief to the framework rather than to the fact that a full rewrite is also a forced architecture cleanup.

**Remedy:** fix the architecture in place. See rung 8 companion material and the "modernise in place" note in Section 3.

### Category C — Team / staffing problem, framework-shaped

The pain is real, and it has nothing to do with the framework at all. It just happens to surface at the framework layer because that's where engineers spend their day.

**Symptoms:**
- The team that built the app has largely turned over, and the remaining/new team doesn't know the codebase's conventions — this would hurt in *any* framework, because the actual asset that left was tribal knowledge, not framework fluency.
- No one owns cross-cutting consistency (see the [degrees-of-freedom lesson](./lessons/L05-degrees-of-freedom-and-governance.md)) — this reads as "React is chaos" when the real gap is that nobody was ever assigned the platform-standards job an opinionated framework would have done automatically.
- Hiring has been slow or expensive, and it's attributed to the framework choice when the actual driver is comp band, location policy, or a market-wide slowdown in frontend req volume.
- Morale is low for reasons unrelated to code (a reorg, a leadership change, a canceled roadmap item) and a rewrite is being proposed as a shared project to rally around — this is a real human need, but the framework isn't the actual fix for it.

**How to confirm it's really this:** ask "would this exact complaint still exist if we'd built the identical architecture in a different framework?" If yes, it's Category C.

**Remedy:** staffing and process fixes — a written idiom guide, an internal starter template, a named owner for consistency, honest hiring-pipeline diagnosis. None of these require touching the framework.

### Category D — Preference dressed as a technical argument

The most political category, and the one that eats the most calendar time if not named early.

**Symptoms:**
- "The new architect/staff hire prefers X" is the entire argument, restated in increasingly technical language as the conversation goes on.
- A benchmark, a conference talk, or a blog post is cited as the deciding evidence, and by 2026 you already know from [L01](./lessons/L01-convergence-reality.md) that raw render-speed benchmarks stopped differentiating these three frameworks — so a benchmark-based argument in 2026 is close to a tell that this is Category D.
- The proposal keeps changing shape when challenged (first it's about performance, then about hiring, then about DX) without ever landing on one falsifiable claim.

**How to confirm it's really this:** ask the advocate to write the one sentence that would change their mind if it turned out false. If they can't produce one, or the sentence keeps moving, you're looking at Category D.

**Remedy:** this is a people-management conversation, not an architecture decision. Do not let it consume a bakeoff (rung 9 territory) meant for a genuine Category A question.

### Quick differential table

| Symptom you're hearing | Most likely category | First move |
|---|---|---|
| "We need a capability the framework structurally can't give us" | A | Confirm with a fluent senior; if real, go to Section 3 |
| "Every change touches five files and nobody knows why" | B | Read the three worst files; fix architecture in place |
| "Onboarding takes forever" / "we can't hire" | C | Diagnose hiring pool (rung 4) and idiom-guide gap (rung 6) separately from framework |
| "X is just better, look at this post" | D | Ask for the one falsifiable claim; usually the conversation ends there |

---

## 2. Stop the rewrite reflex

A full rewrite is sometimes correct. It is proposed far more often than it is correct, because it is the most emotionally satisfying answer to every category above — clean slate, no legacy code, a chance to do it "right" this time. Before anyone is allowed to say "rewrite" out loud as a plan rather than a feeling, run this checklist.

**The reflex-check questions:**

1. **Have you ruled out Categories B, C, and D above?** A rewrite does not fix a staffing problem, a governance gap, or a personal preference — it just gives those problems a fresh codebase to reproduce themselves in, usually within a year or two, because the underlying cause was never addressed.
2. **Have you priced "modernise in place"?** This is the option a rewrite proposal almost never gets compared against honestly, and it is usually cheaper by a wide margin. For an aging Angular app: migrate to standalone components, adopt the new `@if`/`@for` control-flow syntax, move to signals, go zoneless — `ng update` schematics carry most of this automatically. For an aging React app: adopt React Compiler and the current `eslint-plugin-react-hooks` presets, which strips out most of the hand-rolled memoization noise without touching component boundaries. For an aging Vue 2-era or mixed-API codebase: migrate to Composition API and Pinia (Vuex is effectively retired) rather than to a different framework entirely. None of these are free, but all three are a different order of cost than a rewrite, and all three are real, current, supported paths — not hypothetical ones.
3. **Can you name the trigger, not just the pain?** "It's slow to work in" is pain. "We cannot serve platform requirement Y, full stop, and there is no incremental path to serving it" is a trigger. Rewrites are justified by triggers, not by accumulated pain, because accumulated pain is almost always addressable by architecture fixes at a fraction of the cost.
4. **Have you costed the diverted engineer-months against the roadmap you'd give up?** Every month spent rewriting is a month of features, fixes, and competitive response not shipped. Say the number out loud, in the same meeting, before anyone votes.
5. **Who is proposing this, and what do they gain?** Not an accusation — a sanity check. A rewrite proposed by the person who will personally lead it, right after a reorg, in a category-D conversation, deserves more scrutiny than one proposed reluctantly by someone who has already tried the cheaper paths and can show the receipts.

**If you pass all five and still land on "rewrite is right":** good — that's what Section 3's decision-tree endpoint is for. Most attempts don't get past question 2.

**The tell that you're in the reflex, not a decision:** the plan doesn't have a scoped pilot. A real migration decision can be piloted on one route, one module, or one team before the org commits. "We're just going to rewrite it" with no pilot step is usually the reflex talking.

---

## 3. The triage sequence

Work through this in order. Each step either resolves the issue or hands you to the next step — don't skip ahead because a later step sounds more exciting.

```mermaid
flowchart TD
    A[Pain reported: 'wrong framework'] --> B{Which category?<br/>See Section 1}
    B -->|C: team/staffing| C1[Fix staffing/process.<br/>Framework untouched.]
    B -->|D: preference| D1[Name the falsifiable claim.<br/>Usually resolves here.]
    B -->|B: architecture| E{Architecture fixable<br/>in place?}
    B -->|A: genuine mismatch| F{Confirmed by a<br/>fluent senior?}

    E -->|Yes, most cases| E1[Refactor in place.<br/>No framework change.]
    E -->|No — the bad architecture<br/>is load-bearing everywhere| F

    F -->|No| E1
    F -->|Yes| G{Is pain compounding<br/>or flat?}

    G -->|Flat| H[Endure + budget for it.<br/>Revisit at a named trigger.]
    G -->|Compounding| I{Can the capability gap<br/>be closed by modernising<br/>in place instead?}

    I -->|Yes| J[Modernise in place.<br/>Section 2, item 2.]
    I -->|No| K[Scope incremental migration.<br/>Strangler pattern below.]

    K --> L[Pilot on one route/module/team]
    L --> M{Pilot validates the win?}
    M -->|No| H
    M -->|Yes| N[Roll out incrementally,<br/>never a stop-the-world rewrite]
```

### Endure vs. migrate: how to actually decide

Endure when:
- The pain is flat, not compounding — it costs the same amount of friction today as it did six months ago.
- The team can name a workaround that keeps velocity acceptable.
- No named trigger (a platform requirement, an unsupported-version deadline, an acquisition) is forcing a timeline.

Migrate (incrementally — see the strangler patterns below) when:
- The pain is compounding: onboarding time, incident rate, or time-to-ship for a fixed unit of work is trending up quarter over quarter, not just "annoying."
- Category A is confirmed and modernise-in-place genuinely cannot close the gap (rare, but real — this is where React Native code-sharing or Angular's regulated-industry migration tooling become the deciding factor).
- A named, dated trigger exists: end-of-support on a major version with no upgrade path, a platform requirement the current stack structurally cannot serve, or an acquisition mandating consolidation.

### Incremental strangler patterns, cheapest to most expensive

Never jump straight to the bottom of this list. Each step down is a step up in cost and risk — justify skipping a cheaper option before reaching for a more expensive one.

1. **Modernise in place.** Not a strangler pattern technically, but it belongs first on this list because it resolves the majority of Category A/B situations without a second stack ever existing. See Section 2, item 2, for the concrete per-framework path.
2. **Route-level strangler.** Two apps (old framework, new framework) sit behind one router or reverse proxy, split by URL path. New routes and any route being substantially rewritten go to the new stack; everything else stays. This is the default choice for most real migrations because the blast radius of any single change is one route.
3. **Shared design-token / web-component seam.** When the two stacks need to look and feel identical during the transition (which is most of the time — users should not be able to tell), extract shared visual primitives to framework-agnostic web components or a shared token system consumed by both. This is the piece teams most often skip, and skipping it is why strangler migrations visibly look like two different products for the length of the migration.
4. **Micro-frontends.** Only justified when the org already has the team topology for it — separately deployable teams that genuinely need separately deployable frontends for reasons beyond "we're migrating." Standing up micro-frontend infrastructure *in order to* migrate, when the org will collapse back to one team afterward, is buying permanent complexity to solve a temporary problem.
5. **Full rewrite.** The most expensive and riskiest option, correct only when the trigger is real, modernise-in-place has been ruled out with specifics, and Section 2's reflex-check has actually been passed — not asserted.

### The seam is the whole game

Whichever strangler pattern you pick, the seam between old and new is where almost all the migration risk concentrates: auth state shared across both apps, navigation that has to feel continuous, design consistency, and analytics/observability that has to see the whole user journey as one thing, not two. Underinvesting in the seam is the most common way an otherwise well-reasoned incremental migration turns into a visibly broken transition period that erodes trust in the decision itself and creates pressure to either abandon the migration halfway or rush the second half. Budget the seam as its own line item, not as overhead absorbed into the route work.

---

## Reference: symptom → likely cause quick lookup

| You're hearing... | Check first |
|---|---|
| "Everything takes longer than it should" | Category B (read the worst 3 files) before anything else |
| "We can't hire for this" | Category C — separate hiring-pool reality (rung 4) from framework mismatch |
| "The new hire says the old framework is bad" | Category D — ask for the one falsifiable claim |
| "This benchmark says we're leaving performance on the table" | Category D by default in 2026 — see [L01](./lessons/L01-convergence-reality.md) on why render-speed benchmarks stopped differentiating these three |
| "We literally cannot ship mobile / cannot pass this audit / cannot hit this SLA" | Possibly genuine Category A — confirm with a fluent senior, then Section 3 |
| "Onboarding used to take 2 weeks, now it takes 2 months, and it's getting worse" | Compounding pain — go to the triage sequence, don't just endure |
| "Team wants a rewrite to feel like they're doing something new" | Category C/D — this is a morale problem; a rewrite is not a morale fix, see Section 2 |

---

## TL;DR

- Diagnose before you remedy. Four categories: genuine framework mismatch (rare), architecture problem (most common), team/staffing problem, preference dressed as argument. Each has a different fix, and three of the four don't touch the framework at all.
- The rewrite reflex is the biggest risk in this whole file. Check it against five questions before anyone treats "rewrite" as a plan instead of a feeling — especially: have you priced modernise-in-place, which is real, current, and supported for all three frameworks in 2026, and is usually far cheaper?
- Endure flat pain. Only migrate compounding pain, and only after modernise-in-place has been specifically ruled out.
- When you do migrate, go incremental: modernise in place, then route-level strangler, then a shared design-token/web-component seam, then micro-frontends only if the team topology already justifies them, and full rewrite last — each step justified before you reach for the next.
- The seam between old and new is where migrations actually fail. Budget it explicitly.

## Check yourself

<details>
<summary>Free recall — answer before expanding</summary>

1. Name the four failure categories and, for each, one symptom that would tell you it's *not* actually a framework problem.
2. A team proposes a rewrite right after two senior engineers quit and onboarding time has doubled. Which category is this most likely, and what's your first diagnostic question?
3. What are the five questions in the rewrite-reflex checkpoint, and which one most often kills a rewrite proposal in practice?
4. List the strangler patterns in ascending cost order, and state the one thing most teams underinvest in regardless of which pattern they pick.
5. What's the difference between "endure" and "migrate," in one sentence, and what turns endurable pain into pain you must act on?

</details>

---

**See also:** [./concepts.md](./concepts.md) for the full ladder, [./rubric.md](./rubric.md) to place yourself, [./lessons/L05-degrees-of-freedom-and-governance.md](./lessons/L05-degrees-of-freedom-and-governance.md) for the governance-cost material this file's Category C leans on, [./lessons/L08-migration-and-inherited-codebase.md](./lessons/L08-migration-and-inherited-codebase.md) for the full migration-costing method, and [../frontend-architecture-tradeoffs/_index.md](../frontend-architecture-tradeoffs/_index.md) for the general decision-record method this playbook assumes.

# Lesson 6 — The Branching-Strategy Landscape: Git-Flow, GitHub Flow, Trunk-Based

> **One variable rules them all**: branching models differ on how long a branch lives before it integrates, and that single choice cascades into merge risk, review culture, CI demands, and release ceremony.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page comparison table of Git-Flow, GitHub Flow, and trunk-based development organized by branch lifetime and merge risk, plus a written diagnosis of a real or seeded repo's de-facto model and whether it fits.

---

## Intuition

Picture a professional kitchen during dinner service. The head chef needs food moving from raw ingredients to plated dishes, and there are always several cooks working at once. How the kitchen coordinates that parallel work is a design decision — and there are at least three recognizably different ways to run it.

**Kitchen One** assigns each cook a dedicated prep station. Cook A owns sauce. Cook B owns proteins. Cook C owns garnish. Each station works independently, building up a full prep load before anything gets combined. Once a week — or once a release cycle — all the stations merge their output together at the pass, the head chef reconciles whatever doesn't fit, and food goes out. This kitchen can manage very complex menus with predictable release windows. The cost is that by the time work merges, each station has been operating in isolation long enough that the sauce was sized for a dish that the protein cook slightly changed. Integration is a real event. This is Git-Flow.

**Kitchen Two** has one main pass line and no separate stations. Every cook plates directly off the pass, but each one picks up a ticket, disappears to a small side counter for twenty minutes, and brings back a finished plate for the expediter to inspect before it hits the pass. The side counter sessions are short — one dish, one ticket, one review. Rejected plates come right back. The pass keeps moving because nothing sits on the side counter long enough to go cold. This is GitHub Flow.

**Kitchen Three** is a high-volume counter-service operation. Every cook works the single line, continuously. There are no side counters. Changes happen in real time, in place. The line only works because every cook is highly skilled, communication is constant, and a quality check runs automatically after every single action. If anything goes wrong, the whole line stops until it's fixed. This is trunk-based development.

Notice the variable that changes across all three: **how long food sits before it hits the pass**. That is branch lifetime. Everything else — merge complexity, review ceremony, release predictability, CI requirements — flows from that one number. A week of isolation produces a week's worth of divergence. Twenty minutes of isolation produces almost none. Zero isolation means you need other mechanisms to stay safe.

This is the lesson. The models are not competitors in a beauty contest. They are different points on a single spectrum, each optimized for a different set of real constraints.

---

## What's actually happening

### The unifying lens: branch lifetime drives divergence drives merge risk

Rungs 4 and 5 established the mechanics behind this. When you branch off main (or develop, or trunk), you start accumulating divergence the moment anyone else commits to the integration branch. The longer your branch lives, the more divergence accumulates. The more divergence accumulates, the higher the probability of a conflict — textual or semantic. Semantic conflicts (rung 5) are the dangerous kind: they merge cleanly, they pass text-level checks, and they break the build or produce wrong behavior. The only reliable defense against semantic conflicts is keeping branches short enough that the gap between your change and the base never grows large.

This is not an opinion. It is a consequence of how diff and three-way merge work. Merge tools can detect that two changes touched the same lines (textual conflict). They cannot detect that your refactored function signature and their new call site are now mismatched when they happened to land on different lines (semantic conflict). The shorter the branch lifetime, the smaller the semantic gap, the lower the probability that a silent semantic conflict exists.

Every branching model is a different answer to the question: how do we manage this divergence-over-time problem while still shipping useful software and maintaining code quality?

### Git-Flow

Git-Flow is a branching model first described by Vincent Driessen around 2010 and widely adopted for desktop software, mobile apps, libraries, and any product where versioned releases are the norm. It is worth understanding as a historical artifact and as the right answer for a specific class of problems — not as a universal default, which it became for many teams by cargo-culting.

The model defines a permanent two-branch structure: **main** (sometimes called master) represents what is currently in production, tagged with version numbers. **develop** is the ongoing integration branch — it represents the "next release" under construction. All feature work branches from develop, not from main. When a feature is complete, it merges back into develop. When develop accumulates enough finished features to warrant a release, a **release branch** forks from develop. The release branch is frozen for new features — only bug fixes are merged in — while QA, documentation, and release preparation happen. When the release branch is declared ready, it merges into both main (getting a version tag) and back into develop (picking up any bug fixes made during the release window). **Hotfix branches** fork from main when a production bug needs an immediate fix, are fixed there, and merge back into both main and develop.

```mermaid
flowchart LR
    F1["Feature branch"] -->|merge| D["develop"]
    D -->|fork| R["release branch"]
    R -->|"freeze, QA, bug fixes"| R
    R -->|"merge, tag version"| M["main"]
    R -->|merge back| D
    M -->|fork for urgent fix| H["hotfix branch"]
    H -->|merge| M
    H -->|merge| D
```

*Feature work always lands on develop first; only a release or hotfix branch ever touches main.*

The lifetime profile is long. Feature branches might live days or weeks. Release branches can live days. The develop branch is permanent. Main is permanent.

The merge ceremony is high. Merging long-lived branches back into develop produces real conflicts, especially when multiple feature branches have been touching overlapping areas of the codebase. Code review happens at the PR level but also implicitly during release-branch stabilization.

The fit is versioned software with a predictable release cadence. If you ship a mobile app with a submission review window, a desktop application with an installer, a public API with a changelog, or an embedded firmware that goes through hardware QA — Git-Flow's overhead buys you something real: the ability to freeze a release branch for stabilization while the next version is already under development on develop. Two versions in flight simultaneously is a genuine capability, and Git-Flow's topology supports it structurally.

The misfit is any team deploying continuously to the web. A web application that ships ten times a day has no use for a release branch. It has no submission review window. The stabilization period that release branches exist to protect is simply not a constraint. Running Git-Flow in that context means paying all the ceremony overhead for a benefit you are not collecting.

### GitHub Flow

GitHub Flow emerged as a simplification for continuously-deployed web applications, popularized by GitHub's own engineering blog around 2011. It dispenses with the develop/release/hotfix structure entirely. There are two kinds of things: main and short-lived feature branches.

The model: branch from main, make a focused change, open a pull request against main, get reviewed, merge into main, deploy. Main is always in a deployable state. Every merged commit is potentially a deployment.

```mermaid
flowchart LR
    M["main"] -->|branch| B["Feature branch"]
    B -->|"focused change"| PR["Pull request"]
    PR --> Gate{"CI passing<br/>and approved?"}
    Gate -->|no| B
    Gate -->|yes| M2["main"]
    M2 -->|deploy| Prod["Production"]
```

*Every merge to main is a deployable, and often deployed, unit of work.*

The lifetime profile is short — typically hours to a few days. Review is the gate. CI runs on the branch before merge. If CI fails, the branch does not merge.

The fit is teams deploying often, teams where main is always shippable, and teams where "release" means "deploy the current main." The model is simple enough that it requires minimal tooling and almost no explanation. New engineers understand it immediately.

The misfit is products that need parallel version maintenance. If you need to patch version 2.3 of a library while version 3.0 is in active development, GitHub Flow gives you no structural answer. You can improvise long-lived maintenance branches, but now you are operating something closer to a simplified Git-Flow without the vocabulary for it.

### Trunk-Based Development

Trunk-based development (TBD) is the most demanding model and the one most directly aligned with the practices of continuous integration as originally conceived. The defining characteristic: all developers integrate into a single shared branch — the trunk — at least once a day, often many times a day. Branches, when they exist at all, are extremely short-lived: hours, not days.

In a strict TBD team, a developer starts work in the morning, makes a small, focused change, pushes to trunk by midday, and starts the next change. Nothing sits unintegrated overnight. Some TBD practitioners go further and commit directly to trunk without a branch at all, relying on pair programming and pre-push hooks rather than asynchronous PR review.

The lifetime profile is the shortest of the three: measured in hours. Some practitioners measure it as "a change small enough to describe in one sentence."

The fit is teams with strong CI, high test coverage, a culture of small commits, and either synchronous review (pair programming, mob programming) or very fast asynchronous review. TBD does not work without a trusted CI gate that runs fast. If your test suite takes forty-five minutes and a broken trunk blocks the whole team, you will feel every false negative acutely. TBD also relies heavily on feature flags (rung 8) to let unfinished work live on trunk without being visible to users — the ability to ship code dark is load-bearing infrastructure for this model.

The misfit is teams where CI is slow or flaky, where test coverage is low, where review culture is heavyweight, or where engineers are geographically distributed across many time zones in ways that make synchronous review impractical at the frequency required.

GitLab Flow deserves a mention here as a pragmatic middle ground: it layers environment branches (staging, production) or release branches onto a GitHub-Flow-style main, acknowledging that some teams need a staging environment gate without the full Git-Flow ceremony. It is not a third major model so much as a recognized variant.

### No model is "best" — each is a fit for constraints

This point is worth hammering because teams make real mistakes from treating model choice as a matter of taste or tribal identity. A team that adopts Git-Flow because they heard large companies use it, while shipping a SaaS product continuously, will accumulate long-lived feature branches and suffer regular merge events that no tooling can fully automate away. A team that adopts trunk-based development because it sounds progressive, while their test suite is fragile and their trunk breaks twice a week, will spend more time in "trunk is red, hold your pushes" states than in productive flow.

The actual constraints to evaluate are:

**Release cadence.** How often do you ship? Multiple times per day favors shorter branch lifetimes. Once per quarter favors longer-lived stabilization infrastructure.

**Team size and review culture.** Very small teams (two or three engineers) can often move fast enough to keep branches naturally short. Large teams with many concurrent workstreams need explicit conventions to avoid the "my branch has been open for three weeks" failure mode. Review culture matters too: if your organization treats PR review as a lightweight async signal, short branches and frequent PRs are low cost. If review is heavy, synchronous, and slow, reducing branch lifetime requires changing the review culture first.

**CI maturity.** This is often the real bottleneck. TBD is effectively impossible without a fast, reliable, high-coverage CI pipeline. GitHub Flow works with moderate CI. Git-Flow can survive weak CI because the merge ceremony provides a human quality gate that partially compensates for automated testing gaps.

**Product type and deployment model.** Web apps, versioned libraries, mobile apps, embedded firmware, and internal tooling all have different deployment constraints. Versioned things — anything that ships as an artifact someone else pins to — need some analog of Git-Flow's release branch concept.

**Existing team habits.** A team that has been running Git-Flow for three years will not successfully adopt trunk-based development by renaming a branch. The cultural and tooling changes required are real. Model transitions should be explicit, gradual, and accompanied by investment in CI and test coverage.

### Reading a repo's graph to diagnose the de-facto model

The most practically useful skill in this lesson is not knowing the three model descriptions — it is being able to look at a real repo and determine what model the team is actually operating, as opposed to what they call it. Many teams claim to be "doing TBD" while running branches that live for two weeks. Many teams claim to be "doing GitHub Flow" while operating what is structurally Git-Flow without the vocabulary.

The graph tells the truth.

Open your repository's branch list and sort by last activity date. This immediately surfaces branch lifetime patterns. Branches with last commits from more than a week ago are long-lived by most definitions. If you see dozens of stale branches, the team is not integrating frequently.

Now look at the graph shape. In a tool like `git log --oneline --graph --all`, or in your host's network graph, the visual shape is diagnostic.

A TBD graph is nearly linear. There is one trunk with a continuous stream of commits. Short-lived branches, if they existed, have already merged and their branch labels are gone. The graph looks like a river with very small eddies that quickly rejoin.

A GitHub Flow graph has more branching structure — you can see diverging lines that converge back at PR merge points — but the branch lifetimes are short. The branches are plentiful but each one is compact. The "Y" shapes are narrow. After merge, branches are deleted and the merged commits appear on main.

A Git-Flow graph has a distinctive double-rail appearance when develop and main diverge over long periods. You will see a long develop rail running parallel to main, with feature branches sprouting off develop and merging back in, plus periodic merge commits where develop collapses into main for a release. If hotfixes are present, you will see a branch forking off main and merging back to both main and develop.

```mermaid
flowchart TD
    subgraph TBD["Trunk-based: nearly linear"]
        t1((c)) --> t2((c)) --> t3((c)) --> t4((c))
    end
    subgraph GHF["GitHub Flow: narrow Y shapes"]
        g1((c)) --> g2((c))
        g2 --> g3((c)) --> g5((c))
        g2 --> g4((c)) --> g5
        g5 --> g6((c))
    end
    subgraph GF["Git-Flow: double rail"]
        m1((main)) --> m2((main)) --> m3((main))
        d1((develop)) --> d2((develop)) --> d3((develop))
        d2 -->|"release merges to main"| m3
        m2 -->|"hotfix merges to develop"| d3
    end
```

*Same underlying commits, three very different silhouettes — the shape alone tells you which model is really running.*

If the graph looks like a tangled web — many long-lived branches, messy criss-cross merges, branches diverging for months — the team has no coherent model. This is the "accidental model" and it is the most common finding in practice.

After reading the graph, the question is not "which model are we using?" but "which model should we be using, given our actual constraints?" and then "what is the gap?"

---

## The workflow (copy this)

Use this sequence whenever you need to diagnose a repo's branching model and assess its fit.

**Step 1: Inventory remote branches and their ages.**

```bash
git fetch --prune
git branch -r --sort=-committerdate | head -40
```

The `--prune` ensures you are not seeing branches that were deleted on remote but cached locally. The sort by committer date puts the most recently active branches first. Note: how many are older than one week? Two weeks? A month?

**Step 2: Count branches and spot permanent ones.**

Look for branches named `develop`, `staging`, `release/*`, `hotfix/*`, or named environment branches (`qa`, `uat`, `prod`). Their presence signals which model family the repo belongs to. A repo with a `develop` branch is operating some variant of Git-Flow. A repo with only `main` and a scattered set of feature branches is operating some variant of GitHub Flow or TBD.

**Step 3: Read the graph shape.**

```bash
git log --oneline --graph --all --decorate | head -80
```

Observe: is the graph nearly linear (TBD tendency), Y-shaped with short branches (GitHub Flow tendency), or double-railed with long parallel tracks (Git-Flow tendency)?

**Step 4: Check integration frequency.**

```bash
git log --merges --oneline --after="30 days ago" | wc -l
```

A rough count of merge commits in the past 30 days gives you an integration frequency signal. A TBD team touching trunk dozens of times per day will show very differently from a Git-Flow team merging a feature branch every few days.

**Step 5: Check trunk health (if CI data is accessible).**

If your CI system exposes a badge or API, look at the history of trunk builds. A trunk that goes red for hours at a time is a signal that the team is either not running TBD (despite claiming to) or is running TBD without adequate CI investment.

**Step 6: Match what you see against the three models.**

Write down: what model does the graph and branch list suggest? What model does the team say they are using? Is there a gap?

**Step 7: Assess fit against real constraints.**

Answer five questions: How often do you deploy? How fast is CI? How long do PRs sit open? Do you maintain multiple live versions? How much do semantic conflicts cost when they appear? The answers will tell you whether the current model (actual or aspirational) fits.

---

## Produce the artifact

Produce two things: the comparison table and a short written diagnosis.

### Part A — Model comparison table (one page)

```
┌──────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
│                      │ Git-Flow             │ GitHub Flow          │ Trunk-Based Dev      │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Branch lifetime      │ Days to weeks        │ Hours to a few days  │ Hours (or none)      │
│                      │ (feature branches)   │                      │                      │
│                      │ + permanent develop  │                      │                      │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Integration          │ Low — features       │ Moderate — merge     │ High — daily or      │
│ frequency            │ merge to develop     │ to main on PR        │ multiple times/day   │
│                      │ on completion        │ completion           │                      │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Merge risk           │ High — long          │ Low to moderate      │ Very low — short     │
│                      │ divergence windows   │                      │ divergence windows   │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Release ceremony     │ High — release       │ Low — deploy main    │ Very low — trunk     │
│                      │ branch + QA window   │ after each merge     │ is always shippable  │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Parallel version     │ Yes — release +      │ No (improvised)      │ No (flags required   │
│ support              │ hotfix branches      │                      │ for in-progress work)│
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ CI requirements      │ Moderate — catch     │ Moderate-high —      │ High — fast,         │
│                      │ regressions on       │ branch CI before     │ reliable, high-      │
│                      │ feature branches     │ merge                │ coverage required    │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Review model         │ Async PR review,     │ Async PR review      │ Pair/mob or very     │
│                      │ heavyweight OK       │ lightweight          │ fast async           │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Best fit             │ Versioned products   │ Continuously-        │ Teams with strong    │
│                      │ — mobile apps,       │ deployed web apps,   │ CI, high test        │
│                      │ libraries, firmware, │ small-medium teams,  │ coverage, and small- │
│                      │ desktop software     │ fast review culture  │ batch discipline     │
├──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Key structural       │ main, develop,       │ main + short         │ trunk only (+ flags  │
│ branches             │ release/*, hotfix/*  │ feature branches     │ for dark work)       │
└──────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
```

### Part B — Repo diagnosis writeup (template)

Fill this in for the repo you are examining. Use a real repo if you have access to one; use the linux kernel, React, or any large open-source project as a seeded subject if not.

```markdown
## Repo Diagnosis: [repo name or URL]

### Observed signals
- Branch count (remote, active in last 30 days): ___
- Oldest active branch age: ___
- Permanent branches found: ___  (e.g. develop, staging, release/*)
- Graph shape: linear / Y-shaped narrow / Y-shaped wide / double-rail / tangled
- Estimated integration frequency: ___ merges to main/develop per week
- Merge commit proportion in last 30 commits: ___

### De-facto model diagnosis
The repo appears to be running: [Git-Flow / GitHub Flow / TBD / hybrid / no coherent model]

Evidence:
- [point 1 — cite specific branch names or graph observations]
- [point 2]
- [point 3]

### Stated model vs. actual model
The team describes their process as: [what they say, if known]
Gap: [describe any divergence between stated and observed]

### Fit assessment
Release cadence: ___
CI maturity: ___
Team size: ___
Multiple live versions needed: yes / no
Current model fits? yes / no / partially

### If not a good fit: recommendation
[1-3 sentences on which direction to move and the most important constraint to address first]
```

---

## Pitfalls

**Pitfall 1: Cargo-culting Git-Flow onto a continuously-deployed web app.**
The tell: the team has a `develop` branch and periodic merge events, but they deploy after every merge to `develop` or directly from feature branches. The release branch exists but is always "just main, basically." Engineers complain about merge conflicts being expensive and frequent.
Fix: recognize that Git-Flow's overhead — the develop rail, release branches, the double-merge-back ceremony — exists to protect a stabilization window. If you have no stabilization window (because you deploy continuously), the overhead is pure cost. Move to GitHub Flow: delete `develop`, treat main as the integration branch, and deploy from main. The migration is a one-time conversation, not a long project.

**Pitfall 2: Running "trunk-based" with weak CI and a perpetually-broken trunk.**
The tell: the team calls their main branch "trunk" and discourages long-lived feature branches, but the build is red multiple times per week for hours at a time. Engineers have an informal rule: "check if trunk is green before you push." Velocity suffers whenever trunk is broken because nobody can confidently merge.
Fix: TBD is only as good as its CI gate. Before adopting the model, invest in test coverage and build speed. A broken trunk is not a TBD problem to manage — it is a signal that the prerequisites for TBD are not yet in place. Consider GitHub Flow as an intermediate step: branch-level CI gives you a review gate that protects main even before your test suite is fully trustworthy.

**Pitfall 3: Long-lived release branches that drift from main.**
The tell: a `release/2.4` branch was cut six weeks ago for a QA window that keeps extending. Meanwhile, main has accumulated several weeks of commits. When the release finally ships, merging release back into main produces a large, difficult conflict. The team dreads this merge event.
Fix: release branch lifetime should be measured in days, not weeks. If a release branch is staying open for more than a week, something is wrong with the process — QA is underpowered, the release scope keeps growing, or the stabilization criteria are unclear. Address those root causes rather than tolerating long-lived release branches as normal.

**Pitfall 4: Having no model and pretending it's a model.**
The tell: when asked "what branching strategy do you use?" the team says "we're pretty flexible" or "it depends on the change." Branches have no consistent naming conventions. Some features were done directly on main. Some have open pull requests that are weeks old. The graph looks tangled. Engineers from different parts of the team have different mental models of how work flows.
Fix: name the reality. An explicit conversation that produces even a rough shared model — even something as simple as "short branches, PRs to main, delete after merge" — is vastly better than every engineer operating from their own private mental model. Explicit shared conventions reduce the cognitive load of collaboration more than almost any tooling change.

**Pitfall 5: Equating "we use GitHub" with "we use GitHub Flow."**
The tell: the team hosts on GitHub (or GitLab, or Bitbucket) and opens pull requests, so they assume they are doing GitHub Flow. But they have a `develop` branch, long-lived feature branches, and irregular deployments. The hosting platform and the branching model are orthogonal concepts.
Fix: recognize that "GitHub Flow" is a specific named model (main + short branches + continuous deploy), not a generic term for "using GitHub." You can run Git-Flow, GitHub Flow, TBD, or any other model on any hosting platform. Clarify the distinction explicitly with your team. The model is the policy, not the tool.

**Pitfall 6: Mixing models incoherently across teams.**
The tell: the frontend team is doing something close to TBD with daily integration. The backend team is running Git-Flow with two-week feature branches. They share an API contract, and when the frontend merges against an API that the backend changed in an unreleased feature branch three days ago, things break in confusing ways. Each team blames the other's model.
Fix: shared interfaces and contracts need shared integration points. If two teams share a boundary, their integration models need to be compatible. This usually means the team with higher ceremony needs to increase integration frequency at the boundary, or the two teams need an explicit contract versioning strategy (an API version, a shared interface repository, or something equivalent). The mismatch itself is the signal that a cross-team conversation is overdue.

---

## Terms used

- **Branching model** — A named convention defining which branches exist, how long they live, when they are created, and how they are merged. Examples: Git-Flow, GitHub Flow, trunk-based development.

- **Git-Flow** — A branching model by Vincent Driessen featuring permanent `main` and `develop` branches, with feature branches off develop, release branches for stabilization, and hotfix branches off main. Optimized for versioned software with a defined release cadence.

- **Develop branch** — In Git-Flow, the long-lived integration branch representing the "next release" under construction. Feature branches merge back here; release branches fork from here.

- **Release branch** — In Git-Flow, a branch forked from develop to freeze scope and perform QA before a release. Bug fixes land here and merge back to both main and develop. Should be short-lived (days, not weeks).

- **Hotfix branch** — In Git-Flow, a branch forked directly from main to fix a production bug immediately. Merges back to both main and develop.

- **GitHub Flow** — A simplified branching model with a single long-lived branch (main) and short-lived feature branches that merge to main via pull request. Main is always deployable. Optimized for continuously-deployed web applications.

- **GitLab Flow** — A variant of GitHub Flow that adds environment branches (staging, production) or release branches to handle deployment pipeline stages. A pragmatic middle ground between GitHub Flow and Git-Flow.

- **Trunk** — In trunk-based development, the single shared branch (usually named `main` or `master` or `trunk`) into which all developers integrate. There is one trunk and it is always in a shippable state.

- **Trunk-based development** — A branching model where all developers integrate into trunk at least daily, often multiple times per day. Feature branches, when used, are extremely short-lived (hours). Requires fast, reliable CI and often feature flags for in-progress work.

- **Branch lifetime** — The duration from when a branch is created off its base to when it is merged back in. The single most important variable in branching model choice; longer lifetime means more divergence and higher merge risk.

- **Integration frequency** — How often a branch's work is merged into the shared integration branch. High integration frequency (multiple times per day) is associated with lower merge risk and faster feedback.

- **Release cadence** — How often a product ships to users. A key constraint in choosing a branching model: versioned, infrequent releases suit Git-Flow; continuous deployment suits GitHub Flow or TBD.

- **Continuous integration** — The practice of integrating code into a shared branch frequently and verifying each integration with an automated build and test suite. A prerequisite for trunk-based development; a strong enabler for any model.

- **Short-lived branch** — A branch that exists for hours or a few days before merging. The defining characteristic of GitHub Flow feature branches and TBD branches.

- **Releasable trunk** — A trunk (main branch) that is always in a state ready to ship to production. Maintained through CI gates, code review, and feature flags for in-progress work.

- **Merge policy** — The team convention governing how branches are merged: squash, rebase-and-merge, or merge commit. Interacts with branching model choice — TBD with squash merges produces a clean linear main; Git-Flow with merge commits preserves full branch topology.

---

## Going deeper

**Read:**
- Vincent Driessen's original "A Successful Git Branching Model" post (2010) is widely available and worth reading in its original context. Note particularly his own 2020 footnote, added to the post years later, where he observes that the model was designed for versioned software and that continuous delivery web apps may not need it. That note is the whole lesson in miniature.
- The trunkbaseddevelopment.com site is the canonical reference for TBD practices. It covers branch-by-abstraction, feature flags, and the CI requirements in depth. Read the "5-minute overview" section and the "Short-Lived Feature Branches" section specifically.

**Practice:**
- Pick three open-source projects of different types — a popular library, a web application, and a CLI tool. For each, look at the branch list and network graph on GitHub (or equivalent). Write a one-paragraph diagnosis for each: what model are they running, what's the evidence, does it fit their release pattern?
- If you have access to a work repository, run the workflow steps in "The workflow (copy this)" against it. Fill in the diagnosis template honestly. Share it with a teammate and see if they agree.

**Classify by graph shape:**
- Find a repo with a visible Git-Flow double-rail graph (many library projects show this pattern). Screenshot or sketch the shape. Then find a TBD-leaning repo (React, for instance, has historically integrated frequently). Compare the two graphs side by side. The visual difference is immediately apparent once you know what to look for.

**Bridge to Rung 7:**
This lesson located trunk-based development at the short-lifetime extreme of the branching-model spectrum and noted that it requires fast, reliable CI and feature flags for in-progress work. Rung 7 goes inside TBD and asks: what does "always-releasable trunk" actually require in daily practice? The answer involves small-batch discipline, branch-by-abstraction for large changes that cannot fit in a single short branch, and the specific ways a CI gate has to be designed to be trustworthy enough to be load-bearing. If you found TBD appealing but abstract in this lesson, Rung 7 is where it becomes concrete and operational.

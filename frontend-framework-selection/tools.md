# Choosing a Frontend Framework: Tools

> The instrument panel for making and defending a framework decision — what to run, what to distrust, and what each instrument cannot tell you.

None of these tools choose for you. Every one of them produces a number, a diff, or a report that a confident person can wave around as proof — and every one of them is measuring something narrower than "which framework is right for us." The skill this file teaches is not how to run a bundle analyzer or a benchmark suite; it's knowing exactly what question each instrument answers, and refusing to let it answer the question next to it. A junior engineer runs the benchmark and reports the number. A staff engineer runs the benchmark, reports the number, and then explains in the same breath why the number is not the decision.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Bundle analyzer** | What is actually in the JS I'm shipping, and who put it there? | Sizing the real cost of a framework + its ecosystem choices, not the framework in isolation |
| **Synthetic benchmark suites** (Krausest-style, Lighthouse, WebPageTest) | How does this framework perform on a workload that may or may not resemble mine? | Sanity-checking a specific, named concern — never as the headline argument (see [./concepts.md](./concepts.md) rung 1) |
| **Framework CLIs** (`create-vite`, `@angular/cli`, `nuxi`) | How much does the tool decide for me before I write a line of app code? | Rung 3/5 territory — reading degrees of freedom directly off the scaffold |
| **Migration tooling & codemods** (`ng update`, React codemods, Vue's compat build) | How expensive, mechanically, is the move I'm considering? | Pricing rung 8's migration options with something more concrete than a gut estimate |
| **Hiring-market data sources** (job boards, your own ATS, State of JS/Stack Overflow *by name, not by borrowed number*) | Who can I actually hire, and how deep is that pool where I recruit? | Building rung 4's hiring analysis — and staying inside what the data will actually support |
| **The vertical-slice spike/bakeoff** | Does this framework handle the one thing I'm actually worried about? | The evidence step of rung 9's decision record — the tool that replaces opinion with a built thing |
| **The decision record template** | Why did we choose this, and what would make us reopen it? | The moment a framework decision is made — never retrofitted |

---

## Core tools, deeply

### The bundle analyzer

**What it is.** A tool that takes your production build and shows you what's actually inside it, module by module — `source-map-explorer` and `webpack-bundle-analyzer` for webpack-family builds, `rollup-plugin-visualizer` for Vite (which by 2026 sits under all three ecosystems), and framework-specific variants layered on top (Next.js's built-in bundle analyzer, Nuxt's `nuxi analyze`).

**How it's actually used.** The naive use is "run it once, screenshot the treemap, put it in the doc." The real use is comparative and repeated: run it against the vertical slice from your bakeoff (see below) in *both* finalists, with the same feature set, and look at what's driving the difference — is it the framework runtime itself, or is it that one finalist's ecosystem nudged you toward a heavier date library, a heavier form library, a heavier component kit? Framework runtime weight is a rounding error next to ecosystem-dependency weight by the time a real app ships. The analyzer is also the tool that catches the silent regression: someone adds a moment.js import three sprints after the decision was made and nobody notices until the bundle report does.

**Power move.** Diff two analyzer runs — before and after a dependency change, or finalist A against finalist B on the *same* feature slice — rather than eyeballing a single treemap in isolation. A single snapshot tells you what's big; a diff tells you what changed and why, which is the question you actually have.

**Blind spot.** Bundle size is not load time. It says nothing about code-splitting behavior in the wild, cache hit rates on repeat visits, hydration cost, or how much of that JS actually executes on the critical path versus sitting there for a rarely-used feature. A framework can "win" the bundle analyzer and lose the real page because of image weight, font loading, or a slow API call the analyzer never sees.

### Synthetic benchmark suites

**What it is.** Micro-benchmarks that measure a narrow, repeatable operation — creating and updating N rows in a table is the canonical shape (the long-running Krausest-style JS framework benchmark is the best-known example) — plus page-level tools like Lighthouse and WebPageTest that score a real URL against Core Web Vitals.

**How it's actually used, and why this is the tool the concepts ladder spends a whole rung warning you about.** These suites measure exactly what they say they measure: raw update throughput on a synthetic operation, or a lab-conditions score for one URL on one run. What they do not measure is your app, your data shapes, your network conditions, or your team's actual code. By 2026 the gap these benchmarks used to expose — hand-optimized code beating unoptimized code — has been mostly automated away on all three sides: React Compiler 1.0 auto-memoizes, Angular's stable signals plus default zoneless change detection track fine-grained updates at runtime, and Vue's proxy reactivity was fine-grained from the start. The residual differences you'll see on a micro-benchmark today are close enough, and swamped enough by network waterfalls, hydration cost, and third-party scripts, that citing one as the reason for a framework choice is a tell that the real reasoning happened somewhere else and the benchmark got recruited after the fact.

**Power move.** Use Lighthouse/WebPageTest the way they're actually good for: running them against *your own* bakeoff vertical slice, on the same throttled network profile, for both finalists — not citing someone else's public benchmark of a framework's todo-list demo. A benchmark you ran, on your workload, is evidence. A benchmark you found, on someone else's workload, is a citation.

**Blind spot.** Every synthetic suite optimizes for reproducibility, which means it strips out exactly the things that make real apps slow or fast — real payload sizes, real image weight, real third-party scripts, real user devices on real networks. A framework that tops the chart on rows-per-second tells you nothing about whether your specific product, built by your specific team, will feel fast.

### Framework CLIs, compared

**What it is.** The scaffolding tool each ecosystem ships: `npm create vite@latest` for a bare React or Vue app, `@angular/cli`'s `ng new` for Angular, and the meta-framework starters (`create-next-app`, `nuxi init`) that most real projects actually use instead of the bare scaffold.

**How it's actually used.** This is rung 5's degrees-of-freedom argument made literal — run all three CLIs back to back and read the scaffold, not the marketing. `ng new` hands you a project structure, a router, a testing setup (Vitest, since Karma's retirement), lint config, and a clear place for everything, because Angular is one blessed answer with a CLI that enforces it. `create-vite`'s React template hands you a build tool and almost nothing else — routing, state, forms, and data fetching are decisions you haven't made yet, deferred to the ecosystem rung. Vue's scaffold sits in between: official-but-optional pieces (vue-router, Pinia) are one flag away but not mandatory. Reading the generated file tree of each is a faster, more honest rung-3/5 exercise than reading anyone's opinion piece about it.

**Power move.** Scaffold all three for the *same* target — not a toy — and count the decisions each one made for you versus left open before you wrote a single feature. That count is a real, comparable number, unlike most of what gets argued about in framework threads.

**Blind spot.** The scaffold is day zero. It tells you nothing about how the codebase looks at year three, after two hundred PRs from people who never talked to each other — which is exactly what rung 5's governance argument is about, and a CLI diff cannot answer it alone.

### Migration tooling and codemods

**What it is.** The mechanical tools that move code across framework versions or, less commonly, across frameworks: Angular's `ng update` schematics (a genuine, still-unmatched differentiator — automated migrations across majors, including the standalone-components and control-flow migrations), React's codemod ecosystem (mostly community and per-library, no equivalent single blessed tool), and Vue's Composition API migration path plus the historical Vue 2 → 3 compat build for incremental moves.

**How it's actually used.** These tools answer rung 8's pricing question with something more concrete than a guess: run the codemod or schematic against a real branch of the actual codebase (not a toy repo) and measure what it could not handle automatically — the diff it produced, the files it touched, and the manual cleanup list it left behind. That manual list, not the automated part, is the real cost estimate; codemods are excellent at the mechanical 80% and silent about the judgment-heavy 20%, which is exactly the part that eats the timeline.

**Power move.** Run the migration tool in dry-run or on a branch *before* pricing the migration in the decision record, and count files-touched and manual-follow-up-required separately from files-auto-fixed. "The schematic handled 340 of 360 files" is a sentence that survives a skeptical CTO; "migration should be straightforward" does not.

**Blind spot.** A codemod tells you what's mechanically different between two versions of the same framework's API surface. It says nothing about behavioral regressions that only show up at runtime, nothing about the retraining cost for the humans who now have to work in the migrated code, and — for the rare true cross-framework rewrite — there is no codemod at all, only the strangler-pattern discipline covered in rung 8.

### Hiring-market data sources

**What it is.** Job board search (your own city/band/remote-radius, not a global aggregate), your own ATS history if you have one, and named public surveys — State of JS, the Stack Overflow Developer Survey — cited by name and pulled from the primary source, not from a secondhand summary.

**How it's actually used, and where this tool is genuinely weak.** This is the least reliable instrument on the panel, and the discipline is admitting that out loud rather than laundering a shaky number through a confident-looking chart. The safe, defensible claims are ordinal and relative: React leads by a wide margin in both usage and posting volume; Vue is second by developer usage; Angular is third by usage but concentrates in enterprise, regulated industries, and government, which is a fair characterization even without a hard dataset behind it. The unsafe move — the one this domain gets wrong constantly — is quoting a specific posting count, a specific salary band, or a specific survey percentage pulled from a content-farm blog or a boolean multi-framework job-search query. If you did not pull the number yourself from the primary survey page, don't put it in the deck; say "React leads by a wide margin" instead of inventing a percentage to sound precise.

**Power move.** Query *your own* recruiting funnel — your ATS, your last five reqs for this role, the agency you actually use — before reaching for any public aggregate. The global ranking is stable and useful context; the number that actually predicts how long your next req takes to fill is local, and it's sitting in a system you already have access to.

**Blind spot.** Every public source here measures supply (how many people know the framework) or demand (how many postings mention it), never fit — how many of those people are good, available at your comp band, and willing to work in your industry. A large pool with high churn can be worse for you than a small pool with long tenure, and no market-size number tells you which situation you're in.

### The vertical-slice spike / bakeoff

**What it is.** A time-boxed, scoped prototype — not a todo list — built in each finalist framework, targeting the specific thing you're actually unsure about: real auth, a data grid with real data, a form with server-side validation, one interaction everyone agrees is hard. This is rung 9's evidence step, made concrete.

**How it's actually used.** The failure mode this tool exists to prevent is picking criteria *after* looking at the code, which just ratifies whatever you already believed. The discipline is: write and weight the criteria before anyone opens an editor, build the same slice in both finalists inside a fixed time box, then score against the pre-agreed sheet. The slice has to be non-trivial enough to surface real friction — a todo list tells you nothing three of these frameworks haven't already told you a thousand times — and small enough to actually finish in the time box. A spike that quietly turns into "let's just keep building this" has stopped being a spike and started being an undisclosed head start for whichever finalist got picked first.

**Power move.** Pre-commit to the kill condition before building anything: "if the server-validation round-trip in either finalist takes more than a day to get right, that's a real signal, not noise." Writing the threshold down before you have a result is what stops the spike from becoming a motivated-reasoning exercise once you're three hours into one finalist and mildly annoyed at it.

**Blind spot.** A spike measures the slice you chose, built by the people who built it, in the time box you gave it — it cannot see year-three governance cost, the hiring pool, or how the codebase reads after two hundred PRs from strangers. It answers "can this framework do the hard thing," not "should we build our organization around it." Those are rungs 9 and 5, and they need different tools.

### The decision record template

**What it is.** The same instrument as its cousin one guide over — context, constraints and their weights, options considered (including "keep what we have" and "do nothing"), the choice, the consequences accepted — with one addition this domain specifically demands: a written sentence stating the condition under which the recommendation flips.

**How it's actually used.** Write it the same week the bakeoff finishes, while the reasoning is still fresh, not months later when someone asks "why did we pick this again?" and the honest answer has evaporated into "I think it made sense at the time." The rejected option gets written up with the same respect as the winner — its strongest honest case, not a straw man — because the real audience for this document is a future engineer who thinks the decision looks obviously wrong and is one confident Slack message away from re-litigating it without the context you had.

**Power move.** Put the flip condition in a sentence a skeptic could falsify: not "if things change we'll revisit," but "if our mobile app becomes a first-class product requiring real code-sharing, this decision flips toward React regardless of the rest of this document." A named, checkable trigger is what turns a decision record into an asset instead of an artifact nobody rereads.

**Blind spot.** The record captures the reasoning at decision time; it enforces nothing by itself. It is only as good as the discipline of the team that reads it before reopening the debate — see [../frontend-architecture-tradeoffs/tools.md](../frontend-architecture-tradeoffs/tools.md) for the deeper mechanics of the ADR as an institution, not just a document.

---

## Choosing under pressure

**"Someone just cited a benchmark as the reason to pick X."** Don't argue the number — ask what it was measuring and whether that thing is on your critical path. Nine times out of ten in 2026 it's a synthetic micro-benchmark measuring exactly the update-tracking gap all three frameworks have now automated away (see rung 1). Redirect to a bundle analyzer run on your own bakeoff slice, or a Lighthouse run on your own throttled profile — evidence about your app beats evidence about someone else's.

**"We need to know if the migration is actually feasible before we commit to evaluating it."** Skip the estimate meeting. Branch the real codebase, run the actual codemod or schematic, and count what it touched automatically versus what it left for a human. An afternoon with the real tool beats a week of guessing in a room.

**"Leadership wants to know if we can even hire for this."** Pull your own ATS and job-board data for your actual market first, then layer in the safe ordinal claims (React leads by a wide margin, Angular concentrates in enterprise, salary spread is narrow) — and refuse to cite a specific salary figure or posting count you didn't personally pull from a primary source, even under pressure to sound precise.

**"The debate has gone in circles for two meetings."** That's almost always a sign nobody agreed on weighted criteria before the code got shown, or the code being argued about is remembered opinion, not a built slice. Stop discussing and schedule the bakeoff — a time-boxed vertical slice with pre-written criteria ends more of these than another round of argument does.

---

## Setup that pays rent

- **Wire your bundle analyzer into CI, not into "I'll check before the demo."** A size-diff comment on every PR catches the moment.js import three sprints after the decision, instead of catching it in a retro six months later when everyone's forgotten why the bundle got heavy.
- **Keep a standing decision-record folder with the flip-condition line built into the template.** The ten minutes it costs to fill in a pre-built template is what stops the record from being skipped under deadline pressure — see [../frontend-architecture-tradeoffs/tools.md](../frontend-architecture-tradeoffs/tools.md)'s setup section for the general version of this habit.
- **Pull your own hiring-funnel numbers into a living doc before you need them for a decision, not during the decision.** Time-to-fill by role, by band, by framework tag in your ATS — if that isn't already tracked, your rung-4 hiring analysis has nothing real to stand on when the question actually comes up.
- **Pre-agree what counts as a valid bakeoff slice for your org, once, in writing.** Teams that argue about the bakeoff's scope every time they run one are re-litigating rung 9 from scratch each time; a written "this is what a real slice looks like here" turns the next evaluation into a scheduling problem instead of a design debate.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these tools operationalize, especially rung 1 (why benchmarks stopped deciding) and rung 9 (the bakeoff and the decision record)
- [Rubric](./rubric.md) — self-assess before reaching for the heavier tools here
- [React ladder](../react/_index.md), [Vue ladder](../vue/_index.md), [Angular ladder](../angular/_index.md) — framework-specific tooling depth (each has its own `tools.md`)
- [Frontend architecture tradeoffs — tools](../frontend-architecture-tradeoffs/_index.md) — the general decision-instrument set (criteria sheets, ADRs, spikes) this file specializes for the framework question

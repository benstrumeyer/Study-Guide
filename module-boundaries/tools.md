# Tools

You don't need tools to have judgment about boundaries — L01 through L10 are the actual content of this guide. What tools give you is evidence instead of vibes: an import graph instead of a hunch, a churn report instead of "this file feels big," a duplicate-detector instead of "I think I copied this somewhere." Every tool below answers one specific question. If you can't say which question, you don't need the tool yet — you need to reread the lesson.

Your own codebase is the running example throughout: the six services in `backend/mobile/src/services/`, the 1,678-line `VideoCoachScreen.tsx`, `PlaybackEngine.ts` living outside React, and the four screens `App.tsx` can no longer reach.

## Toolbox at a glance

| Tool | Question it answers | When to reach for it |
|---|---|---|
| madge | "What does this file actually import, transitively?" | Before deleting or splitting anything with a nonobvious dependency footprint |
| dependency-cruiser | "Does this import graph violate a rule I care about?" | Once you know the rule you want enforced, not before |
| eslint-plugin-boundaries | "Is someone reaching across a folder boundary I declared?" | After you've settled on a feature-folder structure (L05) and want it to stick |
| eslint import/no-cycle | "Is there a circular import hiding in this graph?" | Any time module-init `undefined` shows up (L09) |
| TS project references + path aliases | "Can I make the intended structure the only *convenient* one?" | Setup time, not debugging time — see Setup that pays rent |
| knip / ts-prune | "Is anything exported that nothing imports?" | Quarterly sweep, or right after a screen goes unreachable (L09) |
| jscpd | "Did I duplicate this logic, or does it just look similar?" | Before extracting a shared abstraction (L07) — check it's real duplication, not coincidence |
| git log --follow + churn | "Do these files actually change together?" | Deciding whether a proposed split matches real edit history (L03) |
| React DevTools Profiler | "Which state changes cause which re-renders?" | Diagnosing a component boundary, not an import boundary (L08) |
| git grep | "Where does this pattern already exist, and how consistently?" | Cheapest first move for almost every question above |

None of these tools finds a boundary for you. They all report *symptoms* — a cycle, a duplicate, an unreachable export, a co-edit pattern — and you still have to decide what the symptom means. A cycle might mean a wrongly-cut module (L09) or it might mean two files that were never really separable. The tool's job ends at the report.

## The core tools, deeply

### madge (and reading import graphs generally)

madge walks your import statements and draws the graph: what imports what, transitively, and whether any of it cycles back on itself. Point it at an entry file or a whole `src/` tree and it will draw (or at minimum enumerate) the dependency shape.

The reason this matters more than it sounds like it should: you cannot see an import graph by reading files one at a time. `VideoCoachScreen.tsx` at 1,678 lines *looks* like one thing when you scroll it. Its import list — camera hooks, phase-marking hooks, playback utilities, style constants — is the graph, and the graph is the thing L08 asks you to draw by hand (state-to-effect edges) before you cut anything. madge gives you the file-level version of that same exercise for free.

```mermaid
graph LR
  Screen[VideoCoachScreen.tsx] --> Cam[camera lifecycle]
  Screen --> Phase[usePhaseMarking]
  Screen --> Ctx[useContextCollection]
  Screen --> Play[playback controls]
  Cam -.rarely touches.-> Phase
  Phase -.rarely touches.-> Play
```
*The screen imports three clumps that barely reference each other — madge shows you this shape without you having to trace every hook by hand.*

**Power move:** run it against a file you're *about* to split, not one you've already split. Before touching `VideoCoachScreen.tsx`, madge's per-module fan-in/fan-out numbers tell you which of the three concerns (camera, phase marking, playback) has the fewest cross-references — that's your first, safest extraction, exactly the "leaving the screen as composition" order L08 recommends.

**Blind spot:** madge sees `import` statements, not runtime coupling. Two modules can have zero import edges and still be tightly coupled through a shared prop shape, a shared backend contract, or a convention nobody wrote down (the `twrnc` vs. `StyleSheet.create` split across your files is invisible to madge — there's no import edge for "we do styling two different ways," just two independent choices that happen to coexist). A clean graph is necessary, not sufficient.

### dependency-cruiser

Where madge visualizes, dependency-cruiser *enforces*: you write rules ("nothing in `services/` may import from `screens/`", "no cycles between `hooks/` and `components/`") and it fails the build when a rule is violated. It subsumes the cycle-detection part of madge and adds policy.

**Power move:** write the rule *after* you've lived with a structure for a while and noticed which violation actually bit you — not speculatively. If you've decided feature folders are the shape (L05), a single rule like "nothing outside `features/phase-marking/` imports from inside it except through its index" turns a convention into something CI catches, which is exactly the L10 point about making the right thing the easy thing.

**Blind spot:** rules you write before you understand your own architecture ossify a mistake. If you configure a boundary tool before you've done the L08 exercise of finding where the real seams are, you'll enforce the *accidental* structure — the one that emerged from whichever file someone opened first — not the one that matches how the code actually changes.

### eslint-plugin-boundaries

A more granular version of the same idea, scoped to ESLint: define named layers or feature groups and get lint errors (not just build failures) when an import crosses a line you didn't intend. The value over raw dependency-cruiser is that violations show up inline in the editor, at write time, not at CI time.

**Power move:** use it for the one boundary that's actually load-bearing, per L10 — not everything. If the thing you most want to prevent is a `screens/` file importing directly from another screen's internals (skipping the intended hook or service layer), write exactly that rule and stop. A file of twenty boundary rules nobody can recite gets disabled wholesale the first time it blocks a legitimate change.

**Blind spot:** it only stops static imports. Dynamic `require()`, string-built import paths, or a violation smuggled through a re-exporting barrel all slip past it. It's a tripwire, not a wall.

### import/no-cycle (ESLint)

Specifically flags circular imports — module A imports B which imports A, possibly through several hops. This is the exact failure mode L09 names as one of the four erosion symptoms: a circular import usually means a module was cut in the wrong place, and it tends to surface at runtime as a mysteriously `undefined` value at module-init time, which is a miserable thing to debug from the symptom backward.

**Power move:** run it once against your service layer specifically. Your six services are singletons — if two of them ever start importing each other (say, `poseAnalysisService` reaching into `frameExtractionService`'s cache directly instead of going through its public interface), that's the first crack in what's currently a clean set of independent boundaries. Catching the first cycle early is much cheaper than untangling the fifth.

**Blind spot:** it can't tell you *why* the cycle exists, and the fix is not mechanical. Sometimes the right fix is "these two modules should merge" (L09's "merging back is not defeat"), sometimes it's "extract the shared piece both depend on into a third module," and the tool has no opinion on which.

### TypeScript project references and path aliases

Project references let you split a codebase into compilation units with explicit, one-directional dependencies — `mobile` can depend on `shared`, but the compiler refuses to let `shared` import from `mobile`. Path aliases (`@/features/phase-marking` instead of `../../../features/phase-marking`) are a smaller, cheaper version of the same instinct: make the intended structure visible in every import line.

**Power move:** aliases are the single cheapest thing on this list to set up and they do real work for L05's colocation argument — an import of `@/services/poseAnalysis` versus `../../../../services/poseAnalysis` doesn't just look nicer, it makes a file's actual position in the architecture legible at a glance, which is most of what L10 means by "structure is the documentation people can't skip."

**Blind spot:** project references are a heavier commitment than most single-app codebases need. If you're not already split into genuinely independent packages (a shared library consumed by both `backend/web` and `backend/mobile`, say), configuring project references is solving a problem you don't have yet — premature abstraction (L07) applied to your build config instead of your code.

### knip / ts-prune

Both find exports nothing imports anymore — dead code that the compiler is happy to carry forever because nothing about an unused `export` is a type error. knip is broader (also flags unused dependencies, unused files); ts-prune is narrower and does one thing.

**Power move:** run this on the mobile app specifically. You have four screens `App.tsx` can no longer reach, and one — `PerfectPhaseDetailScreen.tsx` — is a single line importing a component that no longer exists. That second one wouldn't even show up as "unused," it'd show up as an actual compile error the moment anything tried to build it, which tells you it's not being built at all. This is L09's "boundaries under change" made concrete: these were real components with real callers once, and the caller went away without anyone removing the callee. A dead-export sweep is how you find that class of rot before it's five files deep instead of four.

**Blind spot:** it flags *unreferenced* exports, not *unreachable-but-still-imported* ones. A screen that's still wired into a navigator nobody actually routes to won't show up — the import edge exists, it's just dead at the routing layer, which is a level of indirection these tools don't trace.

### jscpd

Scans for duplicated code blocks by structural similarity, not just literal string match — it'll catch two functions that differ only in variable names.

**Power move:** run it *before* you extract a shared abstraction, not after, as a factual check on the L07 rule-of-three. Your `frameExtractionService` and `poseAnalysisService` both do cache-aside with on-disk backing — structurally similar. jscpd would likely flag them. The right response, per L07, is still not to extract a base class, because the similarity is a *pattern* (cache-aside) not shared *knowledge* (a business fact that must change in both places at once). jscpd tells you duplication exists; it can't tell you whether it's the load-bearing kind.

**Blind spot:** it has no concept of "these look the same for a reason vs. these look the same by coincidence." Two validation functions that happen to both check `> 0` will flag as duplicate even though they encode unrelated business rules that will diverge the moment one of them changes. Treat every jscpd hit as a question, never as an instruction to merge.

### git log --follow and churn analysis

`git log --follow -p <file>` shows a file's history through renames; bucketing that history by *why* each commit touched the file (a feature, a bugfix, a refactor, an unrelated drive-by) is the mechanical version of L03's "changes together beats looks similar." Churn analysis — counting commit frequency per file, or per pair of files that show up in the same commit repeatedly — makes the "coordinated edit" tell from L03 visible without having to remember it.

**Power move:** before splitting `VideoCoachScreen.tsx`, pull its last twenty commits and bucket them. If camera-lifecycle changes and phase-marking changes never appear in the same commit, that's independent evidence — beyond just reading the code — that they're separable concerns, not just adjacent ones. If you instead find that half the commits touch both because of some shared piece of state, the graph exercise in L08 (state-to-effect edges) is more informative than the commit history and you should do that instead.

**Blind spot:** young code has no signal here — six commits on a two-week-old file is noise, and treating it as a pattern invents a seam that isn't there yet (L03's explicit "wrong when"). Churn also rewards files that get touched for superficial reasons (a lint autofix, a dependency bump) as if they were meaningfully coupled to whatever else that commit happened to touch — read the diffs, don't just count them.

### React DevTools Profiler

Records which components re-render on which state changes and why. This is a component-boundary tool, not an import-boundary tool — it answers a different question than everything else on this list.

**Power move:** if you suspect a god component's `useState`s form more than one cluster (L08's exercise), the Profiler can confirm it experimentally: trigger a phase-marking action and watch what re-renders. If camera-preview UI re-renders on every phase-marking state change even though it has nothing to do with phase marking, that's the prop-drilling / wrong-position-on-the-tree smell from L09 showing up as a performance symptom instead of a code-smell — same underlying problem, different evidence.

**Blind spot:** it shows you re-render *symptoms*, not the state graph itself. A component can be perfectly efficient (memoized into oblivion) and still be tangled in exactly the way L08 describes — the Profiler will show you nothing wrong because nothing is *re-rendering* wrong, even though the file is still three concerns pretending to be one.

### git grep

The tool most likely to already be installed, fastest to run, and easiest to underrate. It answers "does this pattern already exist elsewhere, and is it consistent?" with zero setup.

**Power move:** `git grep -l "utils\|helpers\|common"` across a codebase is the literal handle from L02 — it finds every vaguely-named module in one pass, and each hit is a prompt to write the one-sentence "this module exists to ___" test. `git grep -c "twrnc"` against `git grep -c "StyleSheet.create"` per file, run once, is how you'd have caught the 9-files-vs-23-files styling split (L10) as a number instead of an impression.

**Blind spot:** it's textual, so it can't follow re-exports, can't resolve which `import { format } from './utils'` actually resolves to which physical file if there are several `utils.ts` files in the tree, and it says nothing about whether the pattern it finds is a boundary problem or a legitimate repeated idiom. It's a starting point for every other tool on this list, not a replacement for any of them.

## Choosing under pressure

*"This file is too big and I have 30 minutes."*

You don't have time for the full graph exercise. Do this instead, in order, and stop as soon as one step gives you a clean answer:

1. **`git grep` the file's own name** to see how many other files reference it directly (not through a hook or service — directly). A high number means whatever you extract needs a stable public shape immediately; a low number means you have room to be sloppy and fix it later.
2. **Skim the `useState` list, not the whole file.** You're doing a compressed version of L08's state-to-effect graph. If the states clump into two or three obviously named groups (camera-ish, phase-ish, playback-ish), you already have your split boundaries — you don't need the diagram, you need the fifteen minutes to move the code.
3. **Pick the extraction with the fewest cross-references from step 2** and do *only* that one. Leaving the screen "as composition" (L08) is a multi-step process; doing step one of it under time pressure is still real progress, and it's reversible (L01) if you got the boundary wrong.
4. **Do not run madge, dependency-cruiser, or jscpd for a 30-minute fix.** Configuring any of them takes longer than the fix. They're for the next time this file is a problem, not this time.

The honest failure mode here is spending twenty of your thirty minutes deciding which tool to install. Under real time pressure, `git grep` plus five minutes of reading the `useState` list beats every tool on this list combined.

## Setup that pays rent

Three things worth doing once, cheaply, so future-you doesn't have to make the same judgment call from scratch:

**A cycle check in CI.** `import/no-cycle` as a lint rule, or a dependency-cruiser rule against cycles specifically, running on every PR. This is cheap to add and catches L09's circular-import symptom the day it's introduced instead of the month someone finally traces a mysterious `undefined` back to it. It has almost no false-positive cost — a real codebase with a deliberate cycle is rare enough that this rule essentially never needs an exception.

**A dead-export sweep, scheduled, not manual.** knip or ts-prune run quarterly (or after any feature deprecation) would have caught the four unreachable screens and the broken `PerfectPhaseDetailScreen.tsx` import at the point they went stale, not months later. This is the cheapest possible defense against L09's "boundary that outlived its caller," because it needs no judgment to run — only judgment to interpret the output, which is a much smaller ask.

**Path aliases that match your intended folder shape.** If you decide feature folders are the structure (L05), set the aliases up so that importing across the intended boundary is *visually* different from importing within it — `@/features/phase-marking/...` inside the feature, something that reads as reaching-out when it crosses. This is the L10 "make the right thing the easy thing" principle applied at essentially zero ongoing cost: you configure it once and every import statement afterward either confirms or contradicts the structure you chose, in a way anyone reviewing the diff can see without opening a second file.

What's deliberately not on this rent-paying list: eslint-plugin-boundaries with a large rule set, TS project references for a single-package app, and jscpd as a CI gate. All three have real value in the right context, but as *standing* infrastructure for a codebase your size right now, they cost more in maintenance and false-positive triage than they return. Add them when the pain they'd prevent has actually shown up once — not before.

## See also

- [Concepts](./concepts.md)
- [L01 — The Cost of a Boundary](./lessons/L01-cost-of-a-boundary.md)
- [L03 — One Reason to Change](./lessons/L03-one-reason-to-change.md)
- [L07 — Premature Abstraction](./lessons/L07-premature-abstraction.md)
- [L08 — The God Component](./lessons/L08-god-component.md)
- [L09 — Boundaries Under Change](./lessons/L09-boundaries-under-change.md)
- [Debugging](../debugging/_index.md)
- [Dev Tooling Hygiene](../dev-tooling-hygiene/_index.md)
- [Refactoring](../refactoring/_index.md)
- [Reading Codebases](../reading-codebases/_index.md)

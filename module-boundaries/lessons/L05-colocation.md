# Colocation

> Files that change together should live together — layer folders optimize for a question nobody asks, feature folders optimize for the question every change actually starts with.

**Tier:** Intermediate
**Lesson handle:** List every file you'd need to open to change one feature. If they're scattered across four top-level directories, that's not a filesystem accident — it's the codebase telling you where the seam should have been.

## TL;DR

- Layer folders (`components/`, `hooks/`, `services/`, `screens/`) group files by *what they are*. Feature folders group files by *what they're for*. Almost every real change is scoped to a feature, not a layer — so feature folders answer the question you actually ask.
- Colocation isn't about tidiness. It's a diagnostic: when related files sit next to each other, the imports that reach *outside* the folder are visible at a glance, and they're the ones worth interrogating.
- A barrel file (`index.ts` re-exporting a folder's public surface) only earns its keep once colocation has already happened — it's the folder's promise about what the rest of the app is allowed to depend on.
- This lesson is not "reorganize your repo." It's a way to *read* a codebase's current structure and notice when the layout is lying about how the code actually moves.
- Colocation has a real cost: reorganizing mid-project burns a day, produces a diff that touches every file without changing behavior, and merge-conflicts with every open branch. Sometimes the answer is "leave it, but stop making it worse."
- The layer/feature split isn't binary — some things (a design system, an HTTP client, a logger) are correctly layered forever, because the layer *is* the reusable unit, not an artifact of how the app happened to grow.

## Intuition

Imagine two ways to organize a toolbox. One puts every screwdriver in one drawer, every wrench in another, every drill bit in a third — organized by *what the tool is*. The other keeps "everything for fixing the deck" in one bin: the right screwdriver, the right wrench, the right screws, the sealant. Organized by *what you're doing*.

The screwdriver drawer is genuinely satisfying to look at. It also means that fixing the deck requires four trips across the garage, and putting things away wrong (a wrench in the screwdriver drawer) is easy and invisible until the next project goes looking for it.

Codebases work the same way. `components/`, `hooks/`, `services/`, `screens/` is the screwdriver-drawer instinct: it looks organized because same-shaped things are near each other. But nobody opens a repo and thinks "show me all the hooks." They think "I need to change how phase marking works" — and that question cuts straight across the drawers.

This is not a new idea and it's not exotic — it's the organizing principle behind feature-folder conventions in most modern frontend codebases. What this lesson adds is the diagnostic use: colocation is a *tool for finding out where your boundaries actually are*, not just a filing convention to adopt on faith.

## What's actually happening

### The two questions a folder structure can answer

A layer-first structure (`src/components/`, `src/hooks/`, `src/services/`, `src/screens/`) is optimized to answer: *"show me everything of type X."* That's a real question, but it's a rare one. You ask it when you're auditing all your styling approaches, or migrating every service off a deprecated HTTP client — a horizontal sweep across one axis of the codebase.

A feature-first structure (`src/features/phase-marking/`, `src/features/camera/`) is optimized to answer: *"show me everything about Y."* That's the question every actual task starts with. "Phase marking is double-counting reps" doesn't come with a layer attached — it might live in a hook, a component, a rules function, and a type definition, and you need all four in front of you before you can reason about the bug.

Neither answer is "correct" in the abstract. The point is that one of these two questions is the one you ask fifty times a day and the other is the one you ask twice a year. Structure the filesystem for the common case.

### A concrete before/after

Take phase marking in `VideoCoachScreen.tsx`'s orbit. In a layer-first layout, the files involved are scattered like this:

```
src/
  screens/
    VideoCoachScreen.tsx        (contains phase-marking UI + camera + playback, tangled)
  hooks/
    usePhaseMarking.ts
    useContextCollection.ts
  services/
    poseAnalysisService.ts       (feeds phase detection)
    frameExtractionService.ts    (feeds phase detection)
  types/
    phase.ts
```

To change *how a phase gets marked* — say, add a minimum-hold-duration rule — you open `usePhaseMarking.ts`, then go find where it's called in `VideoCoachScreen.tsx` (which also has camera and playback logic mixed in, so you're scanning past a thousand irrelevant lines), then maybe `poseAnalysisService.ts` if the new rule depends on pose confidence, then `phase.ts` for the type. Four directories, one mental model, held together by nothing but memory of where things are.

```mermaid
flowchart LR
    subgraph "Layer-first: same change, four folders"
    S["screens/VideoCoachScreen.tsx<br/>(1,678 lines, 3 concerns)"] -.->|"imports"| H["hooks/usePhaseMarking.ts"]
    H -.->|"imports"| Sv["services/poseAnalysisService.ts"]
    H -.->|"imports"| T["types/phase.ts"]
    end
```
*Every dotted line here is a folder boundary you cross just to read one feature.*

A feature-first layout for the same slice:

```
src/
  features/
    phase-marking/
      usePhaseMarking.ts
      canMarkPhase.ts          (rules, extracted per L06)
      phase.types.ts
      index.ts                  (barrel: exports the public hook + types only)
  screens/
    VideoCoachScreen.tsx        (imports from features/phase-marking, features/camera, features/playback)
  services/
    poseAnalysisService.ts      (stays a service — see "when this is wrong" below)
```

Now "everything about phase marking, minus its two genuinely-shared dependencies" is one folder. The screen becomes a composition root that imports from three feature folders instead of a monolith that contains all three concerns inline. Note what did *not* move: `poseAnalysisService.ts` stayed in `services/`, because pose analysis isn't owned by phase-marking — it's consumed by it, and probably by other features too. Colocation groups by ownership, not by "everything that gets called."

### Colocation makes coupling legible, in both directions

This is the part that's easy to undersell as "just tidiness." Once a feature's files sit in one folder, two kinds of imports become visually distinct, and both are informative:

**Imports reaching out** — `features/phase-marking/usePhaseMarking.ts` importing from `services/poseAnalysisService.ts` — are a line you can read as a sentence: "phase marking depends on pose analysis." If a feature folder has imports reaching out to six other feature folders, that's not a style problem, it's a coupling problem you can now literally count.

**Imports reaching in** — anything from outside importing something *inside* `features/phase-marking/` that isn't re-exported from its `index.ts` — become a violation you can lint for, because the barrel file is a deliberate declaration of "this is the public surface, everything else is an implementation detail I reserve the right to change." Compare this to a layer-first `hooks/` folder, where every hook is implicitly public because there's no folder-level concept of "internal to this feature."

```typescript
// features/phase-marking/index.ts
// The barrel IS the contract. Anything not exported here is private.
export { usePhaseMarking } from './usePhaseMarking';
export type { PhaseMarkingResult, PhaseType } from './phase.types';
// canMarkPhase is intentionally NOT exported — it's an internal rule,
// only usePhaseMarking should call it. If another feature needs it,
// that need should show up as an import error, not a quiet coupling.
```

```typescript
// screens/VideoCoachScreen.tsx
import { usePhaseMarking } from '../features/phase-marking';
// ^ this is the only sentence this file can say about phase-marking.
// It cannot reach into features/phase-marking/canMarkPhase.ts directly
// (well — TypeScript won't stop it, but the convention plus a lint rule will,
// see L10 on making the right thing the easy thing).
```

Contrast this with the actual six services in `backend/mobile/src/services/`. They already live together as siblings, and they're a good example of the layer being appropriate — more on that in "when this is wrong" — but even there, colocation is doing work: `frameExtractionService.ts` and `poseAnalysisService.ts` sit next to each other, and anyone reading the folder can see they share a cache-aside shape without needing that documented anywhere. The folder itself is teaching the pattern (this is the L10 point — structure is documentation nobody can skip).

### Colocation and the god component

`VideoCoachScreen.tsx` at 1,678 lines is what happens when colocation is applied at the wrong granularity — everything about "the coaching screen" got colocated into one *file* instead of one *folder*. Camera lifecycle, phase marking, and playback are three different features that all happen to render on the same screen, and file-level colocation (one file, three concerns) is a different thing from folder-level colocation (three folders, one composition point). The instinct that produced the mega-file — "this all belongs together because it's all part of coaching a video" — is the same instinct that, applied one level up, produces good feature folders. The lesson isn't "stop colocating," it's "colocate at the level where things actually change together," which is the subject of L08.

## The workflow (copy this)

1. **Pick a feature you'll plausibly touch again** — not a hypothetical one, an actual recent or upcoming change. "Phase marking" works; "everything" doesn't.
2. **List every file you'd need to open** to make that change with confidence — not just the obvious hook, but the type it returns, the rule function it calls, the service it reads from, the component that renders its result.
3. **Note which top-level directories those files currently live in.** If it's one directory, you already have a feature folder in spirit — maybe just formalize it with a barrel. If it's three or four, that's the signal.
4. **Before moving anything, ask which of those files are *owned* by this feature versus merely *consumed* by it.** `poseAnalysisService.ts` is consumed by phase-marking but also (plausibly) by other features — it doesn't move. `usePhaseMarking.ts` and its rule functions exist *for* phase-marking and nothing else — those move.
5. **Move the owned files into one folder, add a barrel `index.ts`** that exports only what other features are meant to import.
6. **Update the imports and run the type checker** — this is the mechanical, low-risk part; TypeScript will find every broken path for you.
7. **Do not do this to the whole codebase at once.** Do it to the one feature you just needed, and let "new code goes in `features/`" be the incremental policy — see the cost section below for why the big-bang version usually isn't worth it.

## When this is wrong

Colocation by feature is wrong exactly when the folder's job is to *be* the reusable unit, not to hold one feature's private guts.

**A design system.** `Button.tsx`, `Card.tsx`, and `theme.ts` living in `components/ui/` is correct layering, not a missed feature boundary — the entire point is that fifteen unrelated features import the same `Button`. If you colocate `Button` into `features/phase-marking/` because that's where it's first used, you've made it look private when it isn't, and the second feature that needs it either duplicates it or reaches across a feature boundary that was never meant to be public.

**An HTTP client or logger.** Same argument: cross-cutting infrastructure is a layer on purpose. `services/httpClient.ts` isn't "the phase-marking feature's HTTP client that happens to also get used elsewhere" — it's infrastructure, and infrastructure earns a stable top-level layer folder precisely because everything depends on it and nothing owns it.

**The six services already are this.** `globalCameraManager`, `voice`, `frameExtractionService`, `poseAnalysisService`, and friends sit together in `services/` as siblings, not folded into whichever feature first used them. That's not a missed opportunity for feature folders — it's the right call, because each service is consumed by multiple screens and none of them is "owned" by one feature's business logic. Don't read this lesson as "everything should be a feature folder"; read it as "figure out whether the thing in front of you is a feature's private implementation or infrastructure everyone leans on, and only colocate the former."

**Mid-project reorganization has a real, non-hypothetical cost.** Moving a working layer-first codebase to feature folders touches every import statement, produces a diff that's enormous and behaviorally inert, and — this is the part that actually bites — conflicts with every branch that's currently open, because every one of them touched a file that just moved. If three people have branches in flight, a reorg is not a free tidiness win, it's a day of your time plus a day of theirs resolving conflicts against work that didn't ask to be touched. In that situation, "new code goes in `features/`, old code stays where it is until it's touched anyway" is not a compromise you settle for reluctantly — it's frequently the correct call, and saying so explicitly is more honest than pretending the reorg is always worth it.

**Young codebases don't need this decision yet.** If the whole app is four screens, a layer folder and a feature folder look nearly identical — the distinction only starts paying rent once there are enough features that "show me everything about X" and "show me everything of type Y" produce visibly different answers.

## Produce the artifact

Do this against a real feature in your own code, not a toy example:

1. Pick one feature — phase marking is the obvious candidate given the codebase this guide is drawn from, but pick whatever you're actually about to change.
2. Write down, file by file, everything you'd touch to add one new rule to it. Be honest about the hook, the screen it's called from, any service it reads, and any type it returns.
3. Circle which of those are *owned* (exist only to serve this feature) versus *shared* (other features also depend on them).
4. If the owned files span more than one top-level directory, create the feature folder, move only the owned files, and write the barrel file with an explicit comment on what's deliberately *not* exported.
5. Run the type checker. If it's clean, you're done — this is a mechanical move, not a redesign. If you find yourself wanting to also rename things or "improve" the hook while you're in there, stop — that's a different lesson's job (L02), not this one's.

## Pitfalls

- **Treating "feature folder" as a synonym for "screen folder."** A screen is a composition point, not a feature — `VideoCoachScreen.tsx` should *import from* several feature folders (camera, phase-marking, playback), not *become* one. Folding a feature folder around a screen just relocates the god-file problem one directory deeper.
- **Colocating consumed-but-not-owned dependencies.** If you move `poseAnalysisService.ts` into `features/phase-marking/` because phase-marking happens to be its biggest caller today, you've created a false ownership signal — the next feature that needs pose analysis either duplicates logic or reaches into another feature's "private" folder, which is exactly the invisible coupling colocation was supposed to prevent.
- **Barrel files that re-export everything.** An `index.ts` that does `export * from './usePhaseMarking'; export * from './canMarkPhase'; export * from './phase.types';` isn't a public surface, it's a tunnel — it defeats the entire point, which is that the barrel says what's allowed to leak out.
- **Doing the reorg as a side effect of an unrelated change.** "While I was in here fixing the bug I also moved four files" produces a diff nobody can review, per the Surgical Changes principle — reorganize as its own committed step, or don't do it at all in that PR.
- **Assuming feature folders eliminate the need to think about the four shapes (L04).** Colocation says *where* files live; it says nothing about *what kind* of file each one should be. A feature folder can still contain a god-component in disguise if you never separate the hook from the screen from the rules.

## Common misconception

> "Feature folders mean nothing should ever be shared."

No — it means shared things should be *deliberately* shared, living in a layer that says so (`services/`, `components/ui/`), while feature-private things live where their feature can find them without anyone else needing to know they exist. The failure mode isn't "too much sharing," it's *undeclared* sharing — a file that looks private (buried in one feature's folder) that a second feature quietly imports anyway.

> "This is just about folder names, so it doesn't matter that much."

The folder is a claim about ownership. Get the claim wrong and either duplication follows (nobody realizes the thing already exists) or hidden coupling follows (someone reaches into a folder that was never meant to be a dependency). The names are cheap; the ownership claim underneath them is not.

## Check yourself

<details>
<summary>You're told "add a cooldown period between phase marks." List the files. Are they in one folder or scattered?</summary>

In the current layer-first layout, that touches `hooks/usePhaseMarking.ts` (the timing logic), `types/phase.ts` (if the cooldown needs a new field on the phase-mark result), and possibly `screens/VideoCoachScreen.tsx` if the cooldown should visually disable the mark button. That's three directories for one feature change — the textbook case for pulling the owned pieces (`usePhaseMarking.ts`, `phase.ts`) into a `features/phase-marking/` folder, while leaving the screen as the composition point that imports from it.
</details>

<details>
<summary>Why doesn't `poseAnalysisService.ts` belong inside `features/phase-marking/` even though phase-marking is its main caller?</summary>

Because "main caller today" isn't the same as "owner." If another feature (say, a form-check overlay) later needs pose confidence scores, it would either have to reach into phase-marking's folder — quietly coupling two features that shouldn't know about each other — or duplicate the service. Colocation groups by ownership, and a service consumed by multiple present-or-future features is owned by nobody in particular, which is exactly what a `services/` layer is for.
</details>

<details>
<summary>Your team's `components/` folder has 40 files. Is that automatically a smell?</summary>

Not automatically. If most of those 40 are genuinely generic (Button, Modal, Card, Input) that fifteen features import, that's a correct layer, not a missed feature boundary. It becomes a smell only when you find clusters inside it that are actually private to one feature — e.g., `PhaseMarkerOverlay.tsx` that only `VideoCoachScreen` ever renders — sitting next to truly generic components as if they were the same kind of thing.
</details>

<details>
<summary>A junior proposes reorganizing the whole app into feature folders this sprint. What do you ask first?</summary>

How many branches are currently open against the layer-first structure, and what does the reorg diff look like — is it reviewable, or is it "12,000 lines changed, 0 lines of behavior"? If there are three live branches, the honest cost is a day of reorg plus a day of conflict resolution per branch, paid by people who didn't choose the timing. The usual answer is: don't do the big-bang move; adopt "new code goes into `features/`" as policy and let old code migrate as it's touched anyway.
</details>

<details>
<summary>What does a barrel file that only re-exports `usePhaseMarking` and its types (not `canMarkPhase`) actually buy you, mechanically?</summary>

It makes `canMarkPhase` a compile-time-invisible import from outside the folder in convention (and a lint-rule-catchable one if you wire up import restrictions — see L10). Anyone outside `features/phase-marking/` who wants marking logic has exactly one door: `usePhaseMarking`. If they need the raw rule function directly, that's a signal worth noticing — either the hook's API is missing something, or the second caller has a legitimate claim that the rule should be promoted to shared, both of which are more useful signals than a silent second import path.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: colocation, barrel file, layer folder, feature folder, public surface, composition root.

## Going deeper

- [L04-four-shapes.md](./L04-four-shapes.md) — colocation tells you *where* a file lives; the four shapes tell you *what kind* of file it should be. Do both.
- [L06-extract-for-a-seam.md](./L06-extract-for-a-seam.md) — once a feature is colocated, pulling its rules out for testability is the natural next cut.
- [L08-god-component.md](./L08-god-component.md) — the failure mode of colocating at the file level instead of the folder level.
- [L09-boundaries-under-change.md](./L09-boundaries-under-change.md) — what it looks like when a feature folder's ownership claim stops matching reality.
- [L10-designing-for-a-team.md](./L10-designing-for-a-team.md) — making "new code goes in `features/`" the path of least resistance via lint rules and templates.
- [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md) — the broader tradeoff space this lesson's folder-structure decision sits inside.
- [../../reading-codebases/_index.md](../../reading-codebases/_index.md) — colocation as a diagnostic when you're orienting in someone else's code, not just organizing your own.

# Naming Is the Test

> If you cannot name the extracted thing precisely, you have found a line range, not a boundary.

**Tier:** Novice
**Lesson handle:** name-before-you-cut

## TL;DR

- A good module name is a prediction of contents. If the name is accurate, the boundary is probably real.
- `usePhaseMarking` tells you what's inside before you open the file. `utils.ts` tells you nothing — that's not an accident, it's a symptom.
- The test is cheap and immediate: try to write "this module exists to ___." If the sentence needs an "and," you haven't found a boundary, you've found a location.
- Vague names don't just look bad — they remove the friction that would otherwise stop the module from becoming a dumping ground. A precise name is load-bearing, not decorative.
- This is not a rule about banning the word "utils." A small, dependency-free `format.ts` full of one-line pure functions is fine. The smell is a dumping ground that *imports things* — that's where responsibilities are laundering through a vague name.
- Naming comes *before* the cut, not after. If you extract first and name second, you'll pressure-fit a name onto whatever you already sliced out, and the name will lie.

## Intuition

Think about how you name a variable versus how you name a file. `x` compiles fine. Nobody reviews `x` and asks what it's for, because its scope is three lines and its use is obvious from context. But you'd never name a *module* `x`, because a module's job is to be understood without reading its contents first — that's the entire point of splitting code into files instead of leaving it as one scroll.

A file name is a contract you're writing with your future self and anyone else who opens the project. `usePhaseMarking.ts` says: "call this when you need to mark a phase." Open it, and if you find phase-marking logic, the contract held. If you also find video-thumbnail caching in there, the name lied, and now you have two ways to find out: you read the file (expensive) or you trust the name (which you just learned not to).

`utils.ts` makes a different promise: "this file will not commit to anything." That's not a smaller promise — it's an anti-promise. It's structurally *impossible* to violate, which is exactly the problem. A module you can't name precisely is a module you can't be wrong about, which means nothing you put in it will ever look out of place. That's not safety. That's the absence of a boundary wearing the shape of one.

## What's actually happening

The naming test isn't a style rule. It's a proxy for a question you can't check directly: *does this code share one reason to exist?* You can't inspect "reason to exist" — it's not a property of the file, it's a property of your understanding of the file. But you *can* check whether you can produce one accurate sentence describing it. That sentence is downstream of the real property, and it's cheap to generate, which is why it works as a test.

Here's the mechanism in both directions.

**When the name is precise, it's doing real work later.** Look at a hook from Ben's own `SnowboardingExplained` codebase:

```ts
// usePhaseMarking.ts — 133 lines
export function usePhaseMarking(videoUri: string, fps: number) {
  const [phases, setPhases] = useState<Phase[]>([]);
  const [activePhase, setActivePhase] = useState<Phase | null>(null);

  const markPhaseStart = useCallback((timestamp: number, label: PhaseLabel) => {
    setActivePhase({ label, startMs: timestamp, endMs: null });
  }, []);

  const markPhaseEnd = useCallback((timestamp: number) => {
    setActivePhase(prev => {
      if (!prev) return null;
      setPhases(existing => [...existing, { ...prev, endMs: timestamp }]);
      return null;
    });
  }, []);

  // ...validation, ordering, persistence
  return { phases, activePhase, markPhaseStart, markPhaseEnd };
}
```

You didn't have to read this to predict most of it. The name told you: state for phases, functions to mark them. When you go looking for "why did the end timestamp get recorded wrong," you know exactly which 133 lines to open, and — this is the part that matters — you know which lines you *don't* need to open. That second fact is the actual value. A precise name doesn't just help you find code, it lets you *not read* everything else.

**When the name is vague, it stops doing that work, silently.** Now imagine a file called `helpers.ts` that started as three date-formatting functions and, eleven months later, contains a retry wrapper, a phase-validation rule, and a network status check. Nobody added the retry wrapper thinking "I am violating this module's purpose" — there was no purpose stated to violate. The name never pushed back. That's the mechanism: a vague name isn't inert, it's actively permissive. It removes the one signal — "does this still make sense in this file?" — that would have made the fourth addition feel wrong.

This is worth being precise about, because it's counterintuitive: **the harm isn't that `utils.ts` is ugly. The harm is that it's frictionless.** Friction is what a good name provides. Every time you go to add something to a well-named file and it doesn't fit, that's the file doing its job — it's forcing a decision (new file? different module? does this actually belong somewhere else?) at the moment the decision is cheap, instead of at the moment eleven other things depend on the answer.

**The test, run properly, is a sentence-completion exercise, not a vibe check.** For any module — file, hook, class, function — try to finish:

> "This module exists to ___."

If you can finish it in one clause, you likely have a boundary. If you need an "and," you have (at least) two modules pretending to be one. Try it on Ben's own service layer:

- `globalCameraManager` — "manages the pool of active camera instances and their presets." One clause. Good.
- `frameExtractionService` — "extracts and caches video frames to disk." Borderline — extraction and caching are two verbs, but they're the *same* responsibility (get me this frame cheaply), so it holds. This is the nuance the naive rule ("no ands allowed") misses; more on that below.
- A hypothetical `videoUtils.ts` — "handles video-related utility functions." That's not a clause, that's a category. It names the *domain*, not the *job*. That's the tell.

The difference between `frameExtractionService`'s "and" and `videoUtils`'s domain-name is worth sitting with, because it's the actual skill here, not the mechanical check. "Extract and cache" is one job described with two verbs because caching *is* the extraction strategy — you can't describe what the service does without both words, but there's still one coherent thing being described. "Video-related utilities" isn't describing a job at all; it's describing a *filing category*, which is a different kind of noun entirely, and it's the shape that should worry you. A good test for which one you have: does the second verb explain *how* the first verb is accomplished (extract, *by* caching), or is it just *another* thing that happens to touch the same nouns (format a duration, *and* validate a phase order)? The first is one job. The second is a shelf.

**This connects directly to the file you already know is too big.** `VideoCoachScreen.tsx` at 1,678 lines resists a one-clause name for the same reason `utils.ts` deserves one. Try to finish the sentence for it honestly: "This component exists to... manage the camera, mark phases, and drive playback." Three verbs, no shared "how." That sentence is itself the diagnosis — not the line count. A future lesson (L08) covers how to find the actual seams inside a god component; the naming test is how you'd have caught the drift months earlier, back when the file was 400 lines and still had a one-clause name that was starting to strain.

**It also connects to the class-with-no-state you've already got.** `videoMetadataService` is six pure functions wrapped in a class with no instance fields. As a class, the honest name would be something like "the place where video metadata functions live" — which is a location, not a job. As six named exports (`parseDuration`, `extractCodec`, ...), each one gets its own precise, individually-testable name, and the module itself just becomes a folder of clauses instead of one blurry one. Wrapping stateless functions in a singleton class is a naming failure at one level up: you named the *container*, not the *contents*, because the container didn't need a name at all.

## The workflow (copy this)

1. **Before extracting anything, write the candidate name down.** Not after you've pulled code out — before. If you can't produce a name you'd be comfortable defending in review, that's information: either the boundary isn't ready, or you haven't found the real edge of it yet.
2. **Complete the sentence: "This module exists to ___."** Say it out loud if that helps you hear the "and." Write it as a one-line comment at the top of the new file — it costs nothing and it's the cheapest regression test you'll ever write, because six months from now you can re-read that sentence and check if the file still matches it.
3. **If there's an "and," ask whether the two halves change for the same reason.** (This is a preview of L03's test, and the two lessons should agree: if commits to both halves cluster together over time, the "and" might be one job described with two verbs, like `frameExtractionService`. If they move independently, split them now, while it's cheap.)
4. **If you land on a domain word instead of a verb, stop.** "Video stuff," "camera helpers," "shared logic" — these describe *where things live*, not *what they do*. That's the pattern to distrust, independent of file length.
5. **Sit on the name for a minute before committing to the split.** Naming pressure is real — you want to unblock yourself and move on. A name you chose under time pressure ("I'll just call it `videoStuff.ts` for now") calcifies fast, because renaming later requires touching every import, and that friction is exactly what keeps bad names alive. Get it right once, at the cheap moment.
6. **Grep your own codebase for the confession words.** `utils`, `helpers`, `common`, `shared`, `misc` — not to ban them, but to audit them one at a time with the sentence test.

## When this is wrong

The naming test has a real failure mode, and it's important to name it precisely so you don't over-apply the lesson.

**Genuinely miscellaneous, dependency-free helpers are fine, and forcing them into named categories is worse than leaving them alone.** A `format.ts` with `formatDuration(ms)`, `formatFileSize(bytes)`, and `formatPercent(n)` doesn't need to justify itself as "one clause" — its actual, honest job is "small pure formatting functions with no shared state and no dependencies on the rest of the app." That's a legitimate module identity, and note that it *is* nameable — the name is just "formatting," which is a real, bounded domain, not an infinite one. The test still passes here; it just passes at a slightly different grain than a hook or a service.

**The distinguishing feature isn't the vagueness of the name — it's whether the module has import edges pulling in outside concerns.** `format.ts` importing nothing but the language's standard library is safe precisely *because* nothing can attach itself to it invisibly; every function in it is independently understandable and independently replaceable. `utils.ts` that imports the camera manager, the network client, and a validation type from three different features is the actual smell — not because "utils" is a banned word, but because the module has become a place where cross-cutting concerns quietly attach themselves without anyone having to justify the attachment. Grep for the word; then look at the imports. The word is a hint, not a verdict.

**Don't over-rotate into premature precision, either.** If you're two hours into exploratory work and you genuinely don't know what a piece of logic will become, forcing a maximally precise name onto it right now can lock in the wrong shape. `scratch.ts` for throwaway spike code is an honest name — it says "this is not load-bearing yet," which is itself information. The failure mode this lesson targets is a vague name on code that has *already* become load-bearing — six other files import it, it's been touched in a dozen commits, and it still can't be described in one sentence. Naming is the test for boundaries that are meant to last, not for scaffolding you expect to throw away.

## Produce the artifact

Pick one real file from `SnowboardingExplained/backend/mobile/src/services/` or anywhere else in your codebase named `utils`, `helpers`, `common`, or `shared` (or anything you privately know is a dumping ground even if the name doesn't confess it). For that file:

1. List every export.
2. For each export, write the one clause it actually does.
3. Group exports whose clauses share a verb or a "how." Those groups are candidate modules.
4. For each group, write the file's new name and its one-sentence purpose as a comment at the top.
5. If a group has only one honest description — "pure formatting, no dependencies" — leave it. You don't owe every file a narrow name; you owe every file an *honest* one.

You don't have to execute the split today (that tradeoff is [L01](./L01-cost-of-a-boundary.md)'s territory). The artifact here is the list of names and sentences — that alone will tell you which parts of the file are one thing wearing a vague label, and which parts are correctly, boringly miscellaneous.

```mermaid
flowchart TD
    A["File: utils.ts"] --> B{"Can you write\none clause per export?"}
    B -->|"yes, and clauses cluster"| C["Candidate module:\ngive it that clause as a name"]
    B -->|"yes, but clauses are unrelated\nand dependency-free"| D["Leave it: honest misc module\n(e.g. format.ts)"]
    B -->|"no — needs 'and',\nimports outside concerns"| E["Dumping ground:\nsplit by clause, not by file"]
```
*Three exits from the same vague file — only one of them is "leave it alone."*

## Pitfalls

- **Naming the container instead of the contents.** `VideoServiceManager` sounds like a name but describes nothing — "manager" and "service" are structural words, not job words. If your name would survive being attached to a completely different set of responsibilities, it isn't doing any work.
- **Choosing a name that's accurate today but generic enough to absorb tomorrow's unrelated addition.** `videoHelpers.ts` is honest about containing video-adjacent code, which is exactly why it will happily accept the fourteenth unrelated video-adjacent function. Precision, not honesty, is what keeps a module full.
- **Treating the sentence test as a one-time gate instead of a standing check.** A module named accurately at creation can still drift; the sentence needs to be re-asked periodically, not just at the moment of extraction. (L09 covers what erosion looks like once it's underway.)
- **Punishing "and" mechanically without asking whether it's one verb explained two ways.** `extractAndCacheFrame` is fine; `validateAndUploadAndNotify` is not. Count concerns, not conjunctions.
- **Renaming for its own sake.** If a file already has a precise name and does exactly what the name says, don't rename it because a fancier name occurred to you. The test is a diagnostic for suspected drift, not a mandate to keep renaming things that are fine.

## Common misconception

> "If I can't think of a good name, I'll just call it something generic for now and rename it later once the shape is clearer."

This sounds reasonable and is almost always false in practice, for a mechanical reason: renaming later requires you to *notice* that the shape has become clear, and the generic name is precisely what prevents that noticing. A file called `videoUtils.ts` gives you no signal when it crosses from "genuinely miscellaneous" into "should be four files." A file called `frameCache.ts` gives you an immediate, uncomfortable signal the moment you add something that isn't about frame caching — because now the name is visibly wrong, and visibly-wrong names get fixed. Precision isn't the reward for having figured out the shape. Precision is *how* you figure out the shape, because it's the thing that generates friction when you're wrong.

## Check yourself

<details><summary>You've extracted a hook called `useCameraAndPhaseState`. Is the name telling you something?</summary>

Yes — the "And" in the identifier is the same signal as the "and" in the sentence test, just already baked into the name instead of hidden behind a vague one. This hook is very likely two hooks (camera lifecycle, phase state) that happen to be used by the same screen. That doesn't mean split immediately — check whether they change together (L03) — but the name has already done its job by making the seam visible instead of hiding it inside `utils.ts`.
</details>

<details><summary>Is `format.ts` with a dozen pure, dependency-free formatting functions a violation of this lesson?</summary>

No. The test isn't "ban miscellaneous," it's "can you be honest about what this is, and does the honesty stay cheap." A dependency-free formatting module is honestly miscellaneous and imports nothing that lets outside concerns attach to it silently. The dumping-ground smell requires both vagueness *and* import edges reaching into unrelated parts of the app.
</details>

<details><summary>Why does `videoMetadataService` as a class fail the naming test even though "video metadata service" sounds specific?</summary>

Because the six functions inside it don't share a "how," only a domain — they're six unrelated facts you can learn about a video, wrapped in one container because they're all "about video metadata." That's a category name, the same failure mode as `videoUtils.ts`, just with a fancier vocabulary. Splitting it into six named exports doesn't lose anything, because there was no shared instance state making them one thing to begin with — see [L01](./L01-cost-of-a-boundary.md) for the actual before/after.
</details>

<details><summary>You inherited a file called `common/index.ts` with 40 exports and can't write one sentence for it. What's the first move — split it today?</summary>

No — the first move is the artifact exercise: list every export, write its one clause, and let the clauses cluster themselves before you touch any code. Splitting on a hunch produces boundaries as arbitrary as the dumping ground you're escaping. The list tells you the real groups; only then do L04 (what shape does each group take) and L06 (is there a seam worth extracting for) tell you what to actually do with them.
</details>

<details><summary>A teammate argues your new `phaseValidation.ts` should be merged into the existing `utils.ts` "to keep things consolidated." What's the actual tradeoff being proposed?</summary>

They're proposing to trade a nameable module for a smaller file count. `phaseValidation.ts` currently answers "this module exists to ___" in one clause; merged into `utils.ts`, it stops being separately nameable and starts being subject to the same drift every other tenant of that file experienced. File count is not a real cost the way an unnameable module is — see [L01](./L01-cost-of-a-boundary.md) on what a boundary actually costs.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: module boundary, seam, cohesion, colocation.

## Going deeper

- [L01 — A Boundary Is Not Free](./L01-cost-of-a-boundary.md): the cost side of the ledger this lesson's benefit side plugs into.
- [L03 — One Reason to Change](./L03-one-reason-to-change.md): the historical version of this same test — instead of asking "can I name it," ask "do its commits share a cause."
- [L04 — The Four Shapes](./L04-four-shapes.md): once a module is nameable, its name usually reveals which of the four shapes it is.
- [L07 — Premature Abstraction](./L07-premature-abstraction.md): what happens when a vague, generically-named shared module acquires a second, unrelated consumer.
- [../../refactoring/_index.md](../../refactoring/_index.md): naming is one of the cheapest refactoring moves that exists — renaming toward precision is often the whole fix.
- [../../code-review/_index.md](../../code-review/_index.md): "what would you call this file" is a fast, low-conflict review question that surfaces boundary problems without arguing about line counts.

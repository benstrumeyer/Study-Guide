# Designing for a Team

> Structure is the only documentation nobody can skip — so the question isn't "is this file organized," it's "what will the next person's fingers do without thinking."

**Tier:** Master
**Lesson handle:** L10-designing-for-a-team

## TL;DR

- A codebase teaches by example whether you want it to or not. Your six consistent services in `SnowboardingExplained/backend/mobile/src/services/` train the seventh author silently; your `twrnc`-in-9-files-vs-`StyleSheet.create`-in-23 split trains new code to go either way, forever.
- You cannot review every decision with the same intensity, and you shouldn't try. Some boundary decisions are load-bearing (public surface, singleton-ness, who else depends on this) and some are cosmetic (which folder, what the file is called). Spend your attention on the first kind.
- Making the right structure easy to follow beats writing a rule about it. A barrel file, a template folder, and a working example someone can copy-paste all outcompete a paragraph in a wiki that nobody reads before their first PR.
- Enforcement should be rare and pointed. One lint rule on the boundary that actually matters (e.g., "don't import from `screens/` into `services/`") does more than ten rules nobody remembers, and a rule nobody can explain gets routed around by copy-pasting the violation elsewhere.
- The review question that scales is "what change would this make hard?" — not "is this how I'd have written it." If you can't name a concrete future change this boundary blocks or unblocks, you don't have a real opinion yet, you have a preference.
- This lesson is about coordination cost. A two-person project — or a codebase you're the sole author of, like most of `SnowboardingExplained` right now — has none to speak of. Applying team-scale process there is its own kind of overcomplication.

## Intuition

Think about walking into someone else's kitchen versus your own. In your kitchen you know where the good knife is because you put it there. In a friend's kitchen you open three drawers before you find a spatula — not because your friend organized badly, but because their organization encodes *their* habits, and you can't read those habits, only the drawers.

Now imagine six people share that kitchen. If five of them put pots in the pot cabinet and the sixth started keeping pots under the sink because that's where they kept them at their old place, nobody would notice for weeks — until someone needs a pot mid-recipe and can't find it, and by then there are pots in both places, and the next new roommate has no idea which is "correct" because both look equally established.

That's what `frameExtractionService` and `poseAnalysisService` are doing right now, structurally — they are two pots correctly in the pot cabinet, and their cache-aside shape plus retry-with-backoff shape *is* the label on the drawer. A new service written next month can either look at those two, notice the shape, and slot in — or it can look at nothing, invent its own shape, and now there are three drawers for the same kind of thing. Nobody enforced the first two service authors' consistency with a rule. It happened because the second author (probably also you, six weeks apart) looked at the first file before writing the second. That's the entire mechanism this lesson is about: what does the next author see, and what does what they see make easy versus hard.

The `twrnc`/`StyleSheet.create` split is the same kitchen with the labels torn off. Nine files reach for one drawer, twenty-three reach for the other, and both are perfectly serviceable spatulas — the problem isn't that either choice is wrong, it's that a codebase with two live conventions and no marked "correct" one is a coin flip for every future file, and coin flips compound. In five more files it'll be 11-and-25, and the split will never resolve on its own, because resolving it costs someone an afternoon and a decision nobody was assigned to make.

## What's actually happening

### Structure is documentation with 100% read rate

Every other kind of documentation is optional to consult. A comment can be skipped. A README can be stale and ignored. A wiki page can be three reorganizations out of date. But nobody can skip *looking at the file they're about to edit next to* — it's the one artifact that's in front of every contributor's eyes at the exact moment they're making a decision your rule would have tried to influence.

This is why the six services matter more than any paragraph you could write about them. Look at what they actually teach, silently, to a seventh author:

```ts
// pattern 1: registry keyed by identity, holding derived/animated state
class GlobalCameraManager {
  private cameras = new Map<string, CameraHandle>();
  register(id: string, handle: CameraHandle) { this.cameras.set(id, handle); }
  get(id: string) { return this.cameras.get(id); }
}
export const globalCameraManager = new GlobalCameraManager();

// pattern 2: pub/sub with an unsubscribe closure
class VoiceService {
  private listeners = new Set<(t: string) => void>();
  subscribe(fn: (t: string) => void) {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn); // unsubscribe closure
  }
}
export const voice = new VoiceService();

// pattern 3: cache-aside with on-disk backing + retry/backoff
class PoseAnalysisService {
  private cache = new Map<string, PoseResult>();
  async analyze(frameUri: string): Promise<PoseResult> {
    if (this.cache.has(frameUri)) return this.cache.get(frameUri)!;
    const result = await this.withBackoff(() => this.callModel(frameUri));
    this.cache.set(frameUri, result);
    await writeToDisk(frameUri, result);
    return result;
  }
  private async withBackoff<T>(fn: () => Promise<T>, attempt = 0): Promise<T> {
    try { return await fn(); }
    catch (e) {
      if (attempt >= 3) throw e;
      await sleep(2 ** attempt * 250);
      return this.withBackoff(fn, attempt + 1);
    }
  }
}

// pattern 4: pure functions, no instance state, wrapped for no reason
class VideoMetadataService {
  getDuration(uri: string) { /* pure */ }
  getDimensions(uri: string) { /* pure */ }
}
export const videoMetadataService = new VideoMetadataService();
```

The first three are genuinely different shapes solving genuinely different problems, and a seventh service author who reads them absorbs, without being told: "singletons here hold real state or coordinate real async work; pick the shape that matches what you're modeling." That's a correct and valuable lesson, taught by example. `videoMetadataService` teaches something too, though — it teaches that wrapping stateless functions in a class is an acceptable style here, and the next stateless-function service will copy that unnecessary ceremony because it's what it saw, not because anyone decided it was right. (This is the L07 premature-abstraction and L01 cost-of-a-boundary point wearing a different hat: the class costs an instantiation, a `this`, and a reader's assumption that state might live there, for zero benefit.) Structure teaches the good and the accidental with equal authority, because it doesn't come labeled.

### The two kinds of decision: cheap and expensive

The reason you can't (and shouldn't) review every structural choice with equal weight is that boundary decisions come in two kinds, and only one kind is expensive to get wrong.

**Cheap, not worth a comment:**
- Which folder a file lives in, when nothing outside the feature imports it directly (an IDE rename/move fixes this in one keystroke, per L05's colocation argument).
- What you call an internal helper that nothing outside its own module calls.
- Whether a component is 40 lines or 90, if it has one clear reason to change (L03).

**Expensive, worth real attention:**
- **Public surface** — what a module exports. Every export is a promise to every future caller. `poseAnalysisService.analyze()` returning a `PoseResult` is a contract; widen it later (add a field, change a shape) and every consumer needs auditing. A file's internal organization can be rewritten in an afternoon; its exports can't be, once three other files depend on them.
- **Singleton-ness** — whether something is a class instantiated once at module scope, holding state that outlives any component. `globalCameraManager` and `voice` are correctly singletons because a camera handle and a subscriber list are supposed to outlive individual screens. But a singleton is also the hardest thing to undo, because "outlives a component" quietly becomes "outlives a test," "outlives a navigation reset," "outlives a logout." Reversing a singleton later (L09) usually means touching every call site, because callers stopped thinking of it as something that could have more than one instance.
- **Shared-module consumer count** — how many other files import this thing. A module with one consumer is basically private, whatever folder it's in; you can gut it and rewrite it and nobody outside itself notices. A module with six consumers is now a piece of shared infrastructure whether you meant it to be or not, and every future change to it has to reason about all six. This is the exact number that turns L07's "wait for the third caller" into a live tripwire: the day a second, unrelated caller shows up is the day the review bar for that file should visibly go up.

None of these three show up in a file's location or its line count. That's the whole point of separating cheap from expensive — a reviewer who spends energy debating folder names has budget left for nothing, while a reviewer who waves through a new `export` on a six-consumer module because "it's a small change" just widened a public contract for free.

### Making the right thing the easy thing

Given that people default to whatever's in front of them, the fix is not a rule that says "please be consistent" — it's removing the decision by making the wanted shape the path of least resistance.

**A barrel with intent, not just re-exports.** A barrel file (`services/index.ts` re-exporting everything from the folder) does more than shorten imports — it's the one file a new contributor is likely to open to see "what services exist," and its export list is a table of contents that costs nothing to maintain if you add to it the moment you add a service. It also gives you a single place to *not* export something — an internal helper the barrel omits is a boundary enforced by omission, no lint rule required.

**A template folder for the shape you want repeated.** If cache-aside-with-retry is a pattern worth repeating (and given `frameExtractionService` and `poseAnalysisService` both landed on it independently, it evidently is useful, even though L07 says correctly not to extract a shared base class from just two instances) — a `services/_template/cacheAsideService.ts.example` that a new author copies and fills in beats writing the pattern from memory. Copying a working example produces consistency as a side effect; describing the pattern in prose produces consistency only in authors who read carefully and remember. A template is the boundary equivalent of a code snippet — cheap to make, and it's consulted at exactly the moment it's useful, unlike a wiki page.

**One lint rule, aimed at the boundary that actually matters.** Not a style rule — ESLint's `import/no-restricted-paths` (or a small custom rule) enforcing the one edge that, if crossed, causes real damage:

```js
// eslint.config.js — excerpt
{
  rules: {
    'import/no-restricted-paths': ['error', {
      zones: [
        // screens compose services; services must never reach back into screens
        { target: './src/services', from: './src/screens' },
      ],
    }],
  },
}
```

This single rule protects the one thing that, if it broke, would produce a circular import and the module-init `undefined` failure mode from L09 — a service importing a screen creates exactly the cycle that surfaces as baffling runtime errors weeks later. It says nothing about `twrnc` vs `StyleSheet.create`, because that split, while messy, has never once caused a bug; it costs a beat of "which one is this file using" and nothing more. Spend the lint budget where the failure mode is expensive. Prose — a one-paragraph note in a README, not a wiki nobody opens — is the right tool for the twrnc/StyleSheet question, because the fix there is "eventually pick one and do a mechanical pass," not "enforce on every PR."

**A template only helps if the reviewer treats deviations as data, not decree.** If someone copies the template and then genuinely needs a different shape, that's information the template was wrong for their case — the response is to either update the template or accept that this one module is legitimately different, not to force it back into the mold. A convention that can't bend for a real exception is exactly the kind that gets routed around (see When this is wrong, below).

### Reviewing well means asking what a boundary would make hard

The load-bearing review question is not "would I have organized this the way you did." It's:

> **What change would this boundary make hard? And what's the alternative you'd accept?**

This does two things at once. First, it forces the reviewer to name a *concrete future change* — not a vague aesthetic complaint. "I don't love that this is a class" is not a review comment; "if we ever need two `poseAnalysisService` instances — say, analyzing two videos concurrently in a comparison view — this singleton makes that a rewrite, not a parameter" is one, because it names the exact change the current shape blocks.

Second — and this is the part people skip — it demands you name the alternative you'd accept, not just the problem. "This should be more flexible" is not actionable. "Export a factory (`createPoseAnalysisService()`) instead of a bare singleton, and keep the current module-level `poseAnalysisService = createPoseAnalysisService()` as the default export for existing callers" is a review comment someone can act on in twenty minutes, and it's honest about the cost: one extra layer of indirection, for a "what if" that may never arrive (which, per L01, is a real cost paid against a probabilistic benefit — so the reviewer should also be willing to hear "not yet" and mean it).

Applied to the `twrnc`/`StyleSheet.create` split, the question surfaces something useful: neither choice makes any single change hard *today*. What it makes hard is onboarding — a new contributor has no signal which one to reach for, and every PR they open is a coin flip the reviewer either has to correct (expensive, every time) or let ride (and the split widens). The fix that question implies isn't "convert everything to one" — that's an expensive, low-value, high-conflict mechanical change exactly like the one L05 warns against for folder reorgs. It's "pick the default for *new* files, write the one sentence that says so, and let 32 existing files be what they are."

```mermaid
flowchart TD
    A["New file needs styling"] --> B{"Convention documented?"}
    B -- "No — 9 twrnc, 23 StyleSheet,\nno stated default" --> C["Author picks whichever\nfile they had open last"]
    C --> D["Split widens by one"]
    B -- "Yes — one sentence:\n'new files use StyleSheet.create'" --> E["Author follows it,\nno decision cost"]
    E --> F["Split stops widening\n(old files untouched)"]
```
*A missing default doesn't cause harm directly — it just guarantees the next coin flip goes to whichever pattern was visible last.*

## The workflow (copy this)

1. **Find the actual teaching examples already in the codebase.** Before writing any rule, look at what's already consistent and ask why. Your six services are consistent because each new one was probably written with the others open in a neighboring tab — that's the mechanism, not a rule anyone stated. Name it, so it survives you forgetting to do it by habit.
2. **Sort recent boundary decisions into cheap and expensive.** For the last handful of new files or modules, ask of each: does this export something more than one other file will import? Is it a singleton holding state? If no to both, it's cheap — leave it alone, don't comment on it in review. If yes to either, it's expensive — that's where your attention goes.
3. **For each expensive boundary, write the alternative you'd accept, not just the objection.** If you wouldn't accept a two-line factory function as a fix, your objection probably isn't really about the code.
4. **Pick one barrel or one template, not ten.** Add a barrel (`index.ts`) to the one folder where "what exists here" is asked most often — for this codebase, that's `services/`, since it's the one folder that's already a working example of "here's the shape, copy it." Don't barrel every folder preemptively; an unused barrel is a maintenance cost with no reader (L01).
5. **Pick exactly one lint rule for the one edge that would cause a real failure if crossed** (circular imports being the reliable candidate, per L09's module-init `undefined` failure mode). Resist the urge to add a second and third rule in the same PR — each additional automated rule is something someone eventually needs to explain, override, or route around.
6. **Write the tie-breaker in one sentence, in the file people already look at** (a README at the top of the relevant folder, not a separate architecture doc). "New files: `StyleSheet.create`. Existing `twrnc` files: leave as-is." Don't schedule the mechanical conversion of the other 32 unless something is actually breaking because of the split — that's a decision to make consciously, not a byproduct of writing the sentence.
7. **Revisit when it stops fitting.** A convention written for one contributor doesn't automatically survive a second one with different habits, or a codebase that's tripled in size. Treat the sentence in step 6 as a living decision, not a monument — updating it later isn't failure, it's the same kind of legitimate reversal L09 describes for any other boundary.

## When this is wrong

**Solo or two-person projects have no coordination cost to optimize away.** `SnowboardingExplained` right now is substantially Ben writing Ben's code. The entire mechanism this lesson describes — a convention silently teaching a *different* author who wasn't in the room when the first decision was made — requires that second author to exist and be uninformed. If you're both authors, and both decisions, there's no drift to prevent, because the same judgment is making every call. Writing a lint rule, a barrel, and a README sentence to enforce consistency on yourself is process cosplay — it's solving a problem you don't have yet, which is exactly the premature-abstraction mistake of L07, just aimed at tooling instead of code. The honest trigger for this lesson is a second regular contributor, not a calendar date.

**Imposed conventions that get routed around are worse than no convention.** If the lint rule is wrong often enough that people start writing `// eslint-disable-next-line` more than they write compliant code, the rule has stopped being a signal and started being a tax people pay to make the tool stop talking. At that point the convention isn't teaching anything — it's training people to disable warnings, which generalizes badly to the next warning that mattered. The fix is to either loosen the rule to match what's actually true, or delete it and go back to prose; a disabled rule everywhere is strictly worse than an honest absence of a rule, because it looks enforced and isn't.

**"What change would this make hard" can be gamed into "what change might theoretically someday happen."** The question is only useful when the future change is concrete and plausible, not any hypothetical you can construct with enough imagination — every module can be made to sound risky if the bar is "could this conceivably need to change." If you can't point to something like "the comparison-view feature already on the roadmap" or "the second video-analysis flow someone is already sketching," you're back to speculative flexibility, and L01's math still applies: the cost of the indirection is certain today, the benefit is still just a story.

## Produce the artifact

Pick the `services/` folder in `SnowboardingExplained/backend/mobile/src/` and do three small, real things to it:

1. **Add a barrel** at `services/index.ts` that re-exports the six services by their public names only (not their internal helper functions), so the file itself becomes the answer to "what services exist and what do they export."
2. **Write one README paragraph** at `services/README.md` naming the pattern each existing service follows (registry, pub/sub, cache-aside+retry, pure-function-module) in one line each — the same sentence you'd say out loud if a new contributor asked "how do I add a service here." This is prose, not enforcement, because the pattern choice is the expensive decision (L04's four-shapes judgment) and a lint rule can't make that call for someone.
3. **Add exactly one import-boundary lint rule** — `services/` must not import from `screens/` — since that's the one edge whose violation produces the L09 circular-import failure mode, not a style preference.

Do not touch the `twrnc`/`StyleSheet.create` split in this pass. Write the one-sentence default for new files, and stop there — converting the other files is a separate, consciously-scheduled decision, not something this exercise should smuggle in.

## Pitfalls

- **Confusing "I reviewed thoroughly" with "I commented on everything."** A review that leaves ten comments about folder names and one about a new singleton has its attention inverted. Volume of comments is not rigor; comments on expensive decisions are.
- **Writing the rule before finding the example.** A lint rule invented from first principles, with no existing passing code to point to as "like this," is a rule nobody can learn from by imitation — they have to read the rule's text, which is exactly the documentation people skip.
- **Over-enforcing because under-enforcing once felt bad.** One drift incident (the styling split) is not evidence you need five new rules; it's evidence you needed one sentence, six months ago, that nobody wrote. Match the fix's size to the actual cost of the drift, not to how annoying it feels in the moment.
- **Treating a template as immutable once it exists.** Templates ossify structure at the moment they're written. If the shape they encode stops fitting new cases, update the template — don't force new code into last year's shape because "that's the template."
- **Skipping this lesson's math and applying it anyway "to be safe."** Building barrels and lint rules for a project with one contributor produces exactly the ceremony L07 warns against, just relocated from code to process.

## Common misconception

> "Consistency means everyone writes it the same way."

No — consistency means the *reasoning* is legible, so a different author reaches the same conclusion you would have, or reaches a different conclusion for a reason they can point to. `globalCameraManager`, `voice`, and `poseAnalysisService` are not written "the same way" — they're a registry, a pub/sub, and a cache-aside-with-retry, three different shapes. They're consistent because each shape is the right one for what it's modeling, and that reasoning is visible in the code itself. Forcing all three into one template would produce sameness without consistency — a registry awkwardly wearing a retry loop it doesn't need.

> "A lint rule is stricter than prose, so more lint rules are always safer."

A lint rule that's wrong is worse than prose that's imprecise, because prose that's wrong gets silently ignored while a wrong lint rule actively teaches people to disable warnings — a habit that outlives the specific rule.

## Check yourself

<details><summary>Your six services are consistent. Was that consistency planned, or something else? What does that imply about how to preserve it going forward?</summary>

Almost certainly not planned in the sense of a written rule existing beforehand — it happened because each new service was probably written with the earlier ones nearby to reference, so the shape propagated by imitation. That implies the way to preserve it isn't a retroactive rule so much as keeping the good examples visible and easy to find (a barrel, a short README naming the patterns) so the next author can imitate them the same way you did, rather than reinvent from scratch.
</details>

<details><summary>Is the folder a file lives in a cheap decision or an expensive one? What actually determines which it is?</summary>

It depends entirely on the file's public surface and consumer count, not on the folder itself. A file only one other module imports is cheap to relocate regardless of which folder it's in — an IDE move-and-update-imports handles it in seconds. A file six modules depend on is expensive to touch structurally (even just moving it forces six import updates and a moment where CI could catch a typo'd path), independent of whether the move itself is "just" a folder change.
</details>

<details><summary>Why is a single, well-aimed lint rule usually better than five rules covering more ground?</summary>

Because every additional automated rule is a thing someone has to understand, justify overriding when it's wrong, or quietly route around with a disable comment — and a rule that gets routinely disabled stops functioning as a signal and starts functioning as noise, which teaches people to ignore warnings generally. One rule aimed at the boundary whose violation produces a real, expensive failure (circular imports, in this codebase) earns its keep; five rules aimed at style preferences mostly earn eye-rolls and `eslint-disable` comments.
</details>

<details><summary>The `twrnc`-vs-`StyleSheet.create` split hasn't caused a single bug. Why does this lesson still say it's worth one sentence of attention?</summary>

Because the cost isn't correctness, it's the guaranteed continued widening of an unresolved default — every new file is a coin flip, and coin flips accumulate linearly forever unless something breaks the tie. The fix is proportional to that cost: a one-sentence default for new files, not a mechanical rewrite of the 32 existing ones, because the existing split has genuinely cost nothing so far and forcing a conversion would cost a real afternoon plus merge conflicts for zero bug-fixing benefit.
</details>

<details><summary>When does asking "what would this make hard" fail as a review technique?</summary>

When the answerer can't (or won't) name something concrete — a specific planned feature, a specific existing caller — and instead reaches for a hypothetical constructed on the spot to justify a preference they already held. The question only does work when it's answered with a real future change; answered with imagination, it becomes a more sophisticated-sounding version of "I don't like it."
</details>

<details><summary>You're the sole author of `SnowboardingExplained` today. Does anything in this lesson apply to you right now?</summary>

The diagnostic parts do — recognizing which decisions are load-bearing (public surface, singleton-ness, consumer count) makes you a better reviewer of your own future self, since six weeks from now you'll be exactly the "different author" this lesson worries about, having forgotten your own reasoning. The enforcement parts — lint rules, barrels, README conventions — are optional overhead until a second regular contributor actually shows up; installing them now is the L07 mistake, just aimed at process instead of code.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: boundary, singleton, public surface, barrel file, coupling, coordination cost.

## Going deeper

- [L09-boundaries-under-change.md](./L09-boundaries-under-change.md) — the failure modes (pass-through props, circular imports, the quiet "never change A without B") that a badly-aimed lint rule or missing convention eventually produces.
- [L07-premature-abstraction.md](./L07-premature-abstraction.md) — why a template or shared base class needs a real second consumer before it's worth building, the same rule this lesson applies to process, not just code.
- [L01-cost-of-a-boundary.md](./L01-cost-of-a-boundary.md) — the underlying cost/benefit math behind "cheap decisions don't need a comment, expensive ones do."
- [../../code-review/_index.md](../../code-review/_index.md) — for the review-technique side of "ask what this makes hard" and how to give feedback that names an accepted alternative.
- [../../engineering-communication/_index.md](../../engineering-communication/_index.md) — for writing the one-sentence conventions that people actually read, instead of documentation that gets skipped.
- [../../staff-level-thinking/_index.md](../../staff-level-thinking/_index.md) — on recognizing coordination cost as the variable that changes what "good structure" even means as a team grows.

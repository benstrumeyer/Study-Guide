Module Boundaries. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/high-level-lesson.md)
5. [Cost Of A Boundary](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L01-cost-of-a-boundary.md)
6. [Naming Is The Test](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L02-naming-is-the-test.md)
7. [One Reason To Change](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L03-one-reason-to-change.md)
8. [Four Shapes](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L04-four-shapes.md)
9. [Colocation](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L05-colocation.md)
10. [Extract For A Seam](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L06-extract-for-a-seam.md)
11. [Premature Abstraction](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L07-premature-abstraction.md)
12. [God Component](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L08-god-component.md)
13. [Boundaries Under Change](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L09-boundaries-under-change.md)
14. [Designing For A Team](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/lessons/L10-designing-for-a-team.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/module-boundaries/dictionary.md)


Part 1. Index.

Module Boundaries.

For engineers who already know the moves, extract a hook, pull out a service, split a component, and now have to decide when those moves are worth making. Every boundary you draw costs an import graph edge, a layer of indirection between you and the logic, a name that has to stay true, and two halves that can now drift apart. That cost is certain and paid immediately; the benefit, easier testing, clearer ownership, less merge conflict, is probable and conditional. "It's cleaner" is not a reason. This guide is judgment, not line count rules: no lesson here says "split at 300 lines." It trains you to read a specific piece of code and argue, concretely, whether the split pays for itself, and it treats reversing a boundary, merging two files back together, as a legitimate, ordinary engineering move, not an admission of failure. The two poles throughout are Ben's own codebase: a service layer that got the shape right, and a 1,678 line screen that didn't, both correct responses to the pressures that produced them.

Start here.
Rubric, how to score a proposed or existing boundary before you commit to it.
Concepts, the core vocabulary (cost, seam, cohesion, drift) defined precisely.
High level lesson, the one page version of the whole argument.
Dictionary, terms used across the ladder, quick lookup.
Tools, commands and techniques (git log bucketing, import graphs, mock counting) used in the lessons.
Debug, what a boundary going wrong actually looks like at runtime, and how to trace it back.

The ladder.

Companion guides.
Frontend Architecture Tradeoffs, the broader tradeoff space this guide's judgment calls live inside.
React, the component and hook model these boundaries are drawn within.
React Native, the platform where Ben's screen and service examples originate.
TypeScript, the type system that makes some boundaries cheap and others expensive.
Code Review, how to raise a boundary concern in review without bikeshedding.
Reading Codebases, finding existing boundaries and judging whether they still make sense.
Testing Strategy, the seams a good boundary creates, and what to test at each layer.
Domain Driven Design, a heavier weight vocabulary for boundaries at a larger scale.
Design Docs & ADRs, writing down a boundary decision so it survives the person who made it.
Monorepos, module boundaries once they cross package lines.


Part 2. Rubric.

Rubric, Module Boundaries.

Ten levels. Each says what you can do unaided, what you cannot do yet, and one behavioural observable sharp enough that you can check it against your own last week of commits rather than against your self image.

The upper half is deliberately not about making better splits. Anyone who reads carefully can improve their own boundaries. The levels that separate senior from staff are about other people's boundaries, reviewing them, reversing them, and building structure that holds when you are not in the room.

A note on placement before you read: your services layer and your screens layer sit at different levels, and that is normal. Place yourself by the weaker one, since that is where the next bug comes from.

Level 1, Splits on feel.

Can do unaided: Recognise that a file has gotten too big. Move code into a new file without breaking imports.

Cannot yet: Say why one split is better than another. Every justification bottoms out in "cleaner" or "too long."

Observable: Reaches for a line count when asked why. If the answer to "why did you split this" is a number, you are here.

Level 2, Names the extracted thing.

Can do unaided: Give an extracted module a name that predicts its contents. Notices when a name won't come and treats that as information rather than a naming problem to push through.

Cannot yet: Resist adding one more thing to a module whose name almost covers it.

Observable: Has abandoned a planned extraction because no honest name existed for it. Has zero new utils.ts files in the last three months.

Level 3, Uses change, not appearance.

Can do unaided: Distinguish "these look alike" from "these change together." Reads a file's git history to find its change axes before deciding where to cut.

Cannot yet: Apply this to new code, where there is no history to read.

Observable: Has left two similar looking functions un merged, on purpose, and can say which different thing each encodes.

Level 4, Picks the right shape.

Can do unaided: Decide hook / component / screen / service before writing code, from lifetime and render dependency rather than from habit. Puts a 60Hz loop outside React without being told, the PlaybackEngine.ts decision, made deliberately.

Cannot yet: Notice mid implementation that the shape chosen at the start became wrong, and change it rather than working around it.

Observable: Can point at a service in their codebase and explain, in one sentence, why it is not a hook, where the sentence is about lifetime or update frequency, not about convenience.

Level 5, Colocates, and knows when not to.

Can do unaided: Organise a feature so its files sit together and its public surface is deliberate. Identify which code is genuinely shared infrastructure and leave it in a layer folder.

Cannot yet: Judge whether a tree wide reorganisation is worth its transitional cost on a project with live branches. Tends to either reorganise everything or nothing.

Observable: Has a mixed tree on purpose, some feature folders, some legacy layer folders, and can articulate the migration rule ("new code goes here") rather than being embarrassed by the inconsistency.

Level 6, Extracts for testability.

Can do unaided: Use "I cannot test this" as a boundary detector. Pull rules out of a component so they take their world as arguments. Reads a long mock list as a map of accidental coupling.

Cannot yet: Stop. Over applies it, shattering cohesive UI into pure functions that pass individually and mean nothing together.

Observable: The last extraction was driven by a test they wanted to write, and the test was written first. Also: has declined to extract something because an integration test already covered it better.

Level 7, Refuses the premature abstraction.

Can do unaided: Leave duplication in place when the two copies encode different knowledge. Recognise the boolean parameter smell early. Delete a shared module that has one consumer.

Cannot yet: Reliably identify the minority of abstractions that must be built before the second caller, wire formats, auth, error taxonomies, and so occasionally under abstracts the expensive to retrofit things.

Observable: Has inlined a shared helper back into its single caller in the last quarter. Subtraction is the tell; almost nobody does it.

Level 8, Dismantles a god component incrementally.

Can do unaided: Map a large component's state clusters and effect groupings, find the real seams, and ship the split in independently reviewable steps, rules, then hooks, then presentation, then composition.

Cannot yet: Consistently tell a tangled 1,600 line file from a legitimately long one, and so sometimes splits a linear process that was better read in order.

Observable: Landed a large file breakup as three or more small PRs, each shippable alone, with no branch open longer than a few days. A single 2,000 line "refactor" diff means you are below this line regardless of how good the result was.

Level 9, Reverses boundaries.

Can do unaided: Read the erosion symptoms, pass through props, five argument hooks, circular imports, always paired edits, as evidence that a split is in the wrong place. Merge two modules back without treating it as an admission of failure. Delete dead boundaries and unreachable code instead of leaving them because removal feels risky.

Cannot yet: Weigh the churn cost against the structural gain on code other people are actively building habits on. Still slightly biased toward correcting things that are merely inelegant.

Observable: Has deleted a boundary they themselves created, and described it in the PR as new information rather than as an apology. Also: their repo has no unreachable screens sitting in it.

Level 10, Makes structure carry the decision.

Can do unaided: Design a module layout that teaches the next person where things go without a conversation. Choose which conventions get lint enforcement and which get a sentence of prose. Review someone else's boundary decision by asking what change it would make hard, and always name the alternative they would accept.

Cannot yet: Nothing at this level is unaided, the constraint is other people. The remaining skill is knowing how much buy in a structural change needs before it will actually hold.

Observable: Someone who did not write the codebase put a new feature in the right folder without asking. That is the whole test, and it is not gameable, either the structure communicated or it did not.

Next: concepts.md for the rung by rung framing, or start at Rung 1.


Part 3. Concepts.

Concepts, Module Boundaries.

Every boundary you draw costs something. An import line, a layer of indirection, a name that must stay accurate, and two halves that will drift apart the moment one of them changes without the other. That cost is real and permanent; the benefit is speculative and conditional. So the question is never "should I split this file", it is "does this particular split pay for its own upkeep, given what I know about how this code changes." A guide that answers with a line count has answered the wrong question. This one answers with the reasoning.

You already do this well in one half of your codebase and badly in the other, and the split is instructive. contains six singletons applying four genuinely distinct patterns, a Map based registry with animated presets (globalCameraManager), pub/sub with an unsubscribe closure (voice), cache aside over disk with exponential backoff retry (frameExtractionService, poseAnalysisService), and a pure function module (videoMetadataService). Nobody arrives at four correct patterns by accident. Your instinct for non React boundaries is sound. Then VideoCoachScreen.tsx is 1,678 lines with camera lifecycle, phase marking, and playback braided together, while usePhaseMarking.ts (133 lines) and useContextCollection.ts (132) prove you extract cleanly the moment you can see the seam. The gap is not skill. It is that React hides its seams better than a service layer does.

Companion guides: refactoring for the mechanics of moving code safely, frontend architecture tradeoffs for the layer above this one, testing strategy because testability is the sharpest boundary detector you have, and data modeling plus api design beyond rest, both of which are boundary problems wearing different hats. Start at Rung 1; the rubric tells you where you actually are.

Rung 1, Beginner A boundary is not free.

Cluster: The permanent costs of a split, import graph edges, indirection when reading, name maintenance, and drift between the two halves. The asymmetry between cost (certain, ongoing) and benefit (probable, conditional). Why "it's cleaner" is not a reason, and what a reason actually looks like.

Handle: Open videoMetadataService.ts. It is a class wrapping six pure functions with no instance state. Count what the class buys you: nothing. It costs you a new or singleton decision, a this. on every call, and a shape that implies state where none exists. Convert it to named exports and notice that nothing downstream cares. That is a boundary you were paying for and not using.

The cost of a boundary is easiest to feel when you read code you did not write yesterday. A single file lets you answer "what happens when the user taps record" by scrolling. Two files make you jump, hold a mental stack, and trust that the name on the other side is still accurate. Multiply by six files and you have bought yourself a treasure hunt. That cost is not eliminated by good naming, good naming only makes it survivable. The benefit side has to be equally concrete: this half is now independently testable, or two callers genuinely need it, or the two halves change on different schedules for different reasons. "Separation of concerns" said abstractly is not a benefit, it is a slogan you can apply to any two lines of code.

Where this rung is wrong: sometimes you should split before you can justify it, because the cost of not splitting compounds nonlinearly. If a file is growing by 200 lines a week and you already can't hold it in your head, the disciplined "wait for a second caller" answer will let it reach 1,678 lines. The honest framing is that early splits are a bet, and bets should be small and reversible, extract one hook, not a folder structure.

Every split trades scrolling for jumping, plus a name you now have to maintain.

Rung 2, Novice Naming is the test.

Cluster: Naming as a design instrument rather than a labelling chore. The rule that if you cannot name the extracted thing precisely, you have not found a boundary, you have found a line range. Why utils.ts, helpers.ts, and are confessions. Naming by what a thing is for, not what it contains.

Handle: Grep your mobile and web trees for utils, helpers, common, shared, and misc. For each file, try to write one sentence: "this module exists to." Any file where the sentence needs an "and" is two modules. Any file where you can't write the sentence at all should be dissolved back into its callers.

usePhaseMarking is a good name because it names a job, and the name predicts the contents: it will hold the marks, expose a way to add and remove them, and know what a phase is. Compare it to a hypothetical useVideoStuff, the name tells you nothing, which means the boundary encodes nothing, which means anything can be added to it without ever feeling wrong. That is the real failure mode of a bad name: it removes the resistance that would otherwise tell you the module is drifting. A precise name is a wall. A vague name is a fog.

The practical technique is to name before you cut. Sit with the file and say out loud what you're about to pull out. If the sentence is "the camera stuff," keep sitting. If it becomes "everything that decides which camera preset is active and animates between them," you have useCameraPreset and you can now see exactly which lines belong to it, and, importantly, which adjacent lines do not, which is the part naming buys you that line counting never will.

Where this rung is wrong: some genuinely miscellaneous code exists, and forcing a grand name onto it is worse than admitting it. A formatDuration/clamp/lerp file is fine as math.ts or format.ts, small, pure, dependency free, and everyone knows what's in it. The confession flavour of utils.ts comes from it being a dumping ground with imports, not from it being small and generic.

Rung 3, Novice One reason to change.

Cluster: The single responsibility idea reduced to something operationally usable. Spotting a file that changes for two unrelated reasons by looking at its actual edit history. "Changes together" as a stronger signal than "looks similar." Coupling and cohesion without the vocabulary lecture.

Handle: Run on VideoCoachScreen.tsx and classify the last twenty commits by why: camera behaviour, phase marking behaviour, playback behaviour, styling. If those four buckets are all non empty, you have four reasons to change in one file, and the buckets are your seams, already discovered for you by history, without you having to guess.

The reason "one reason to change" beats "one thing per file" is that it points at the future rather than the present. Two functions that look similar today might diverge tomorrow because they answer to different stakeholders, a retry policy and a cache policy both look like "resilience" until the product decides retries should surface a toast and caching should not. Conversely, two chunks that look nothing alike belong together if every change to one forces a change to the other. poseAnalysisService's backoff logic and its disk cache look different, but they change together whenever the analysis API's failure semantics change, and splitting them would create two files that can only be edited as a pair. That pairing is the actual thing to avoid.

The tell for a wrong split is the coordinated edit: you change file A, and you always have to open file B. If that happens three times, the boundary between them is fictional and you should merge (see Rung 9). The tell for a missing split is the opposite, you open a file to change one thing and have to scroll past a thousand lines of unrelated concerns, or worse, you fear touching it because you don't know what else lives there.

Where this rung is wrong: history is a weak signal on young code. A file with six commits tells you nothing about its change axes, and applying this rung to a two week old feature produces splits based on noise. On new code you're back to reasoning from intent, which is less reliable, and is exactly why early boundaries should be cheap to reverse.

Rung 4, Intermediate The four shapes in a React codebase.

Cluster: Logic without UI is a hook. UI without logic is a component. Data plus navigation plus composition is a screen. Stateful, long lived, and indifferent to React is a service. Picking the shape first, and the specific pathologies of picking wrong.

Handle: Take the three concerns in VideoCoachScreen.tsx and assign each a shape before writing a line. Camera lifecycle: does it outlive the screen? If a preset should survive navigation, it is a service (you already built globalCameraManager for exactly this). Phase marking: state plus rules, no UI, a hook, and you already have it. Playback: does it need a frame loop? Then it is a service with an event surface, the way PlaybackEngine.ts is in the web app.

PlaybackEngine.ts is the strongest boundary in your codebase and it is worth naming why. It is 1,086 lines, it lives deliberately outside React, it owns its own rAF loop, and it talks to the world through an event union rather than props. That is the "service" shape chosen correctly: the thing is stateful, its lifetime is not a component's lifetime, and its update frequency (60Hz) is hostile to React's rendering model. Had it been a hook, every frame would have been a render. The shape decision is the architecture decision, the file organisation just follows it.

The pathologies are predictable. Logic put in a component becomes untestable without a renderer (Rung 6). A hook that should have been a service dies and resurrects with the component, losing state you needed, you will feel this the first time a preset resets on navigation. A service that should have been a hook becomes a global singleton nobody can reset between tests, and now your tests have ordering dependencies. And a "component" that fetches, navigates, and composes is a screen pretending to be reusable; the giveaway is that it takes zero props and can only be rendered in one place.

Two questions decide the shape; file layout is downstream of the answer.

Where this rung is wrong: the four shapes are a starting grammar, not a taxonomy of everything. Context providers, render prop wrappers, HOCs for navigation, and platform bridge modules all sit awkwardly across the lines, and forcing them into a shape produces worse code than letting them be what they are. Also, small screens legitimately hold their own logic, extracting a 12 line useToggle out of a 90 line screen is ceremony.

Rung 5, Intermediate Colocation.

Cluster: Files that change together live together. Why organising by technical layer (, ) degrades as the codebase grows, why feature shaped folders usually win, and the specific situations where the layer split is genuinely right.

Handle: Pick one feature in the mobile app, phase marking is the cleanest, and list every file you'd have to open to change it. If they span four top level directories, try physically moving them into and see what breaks. If the answer is "only import paths," the feature was already cohesive and the folder structure was lying about it.

The argument against layer folders is not aesthetic, it is about the cost of a change. A layer structure optimises for "show me all the components," which is a question nobody asks. A feature structure optimises for "show me everything about phase marking," which is the question every change starts with. As the codebase grows, layer folders grow linearly in width while the distance between co changing files grows too, you end up with, and, four directories deep in a tree, all edited in the same commit, forever.

Colocation also enforces honesty about coupling. When phase marking files live in one folder, an import that reaches out of that folder is visible, and an import that reaches in from elsewhere is a signal that the folder's public surface needs to be deliberate rather than accidental. That is where an index.ts barrel earns its keep, not as ceremony, but as the one place that says "these three things are the API; everything else here is mine."

The same four files, arranged for browsing versus arranged for changing.

Where this rung is wrong: layer folders are correct when the layer really is the unit of reuse. A design system's is right, because a button genuinely serves every feature and belongs to none. Truly generic infrastructure, an HTTP client, a logger, a date formatter, belongs in a layer folder for the same reason. The failure is applying feature folders to shared code, which produces a directory where every feature imports from three others. And there is a real transitional cost: reorganising a working tree mid project burns a day, breaks everyone's muscle memory, and makes every open branch conflict. Sometimes the right call is "new code goes in features/, old code stays put," even though the mixed tree looks ugly.

Related: monorepos is this same argument one altitude up, where the boundary is a package rather than a folder.

Rung 6, Intermediate Extract for a seam.

Cluster: The most defensible reason to split is that you need a place to test. How untestable logic reveals boundaries nothing else would show you. Why "I can't test this without mounting a screen and a camera" is the strongest extraction signal available.

Handle: Try to write a test for the phase ordering rules currently living inside VideoCoachScreen.tsx. Notice how much you have to stand up to get there, a renderer, navigation context, a camera permission mock. Every mock in that list is naming a dependency the logic does not actually need. Delete the mocks by moving the logic out; the resulting module boundary is the one the test asked for.

Testability is a boundary detector because a test is just another caller, and a second caller is exactly what proves a boundary is real (Rung 7). The difference is that the test caller is available today, deliberately, on demand. When you cannot test something without an enormous fixture, the fixture is a map of the accidental coupling, the logic has been made to depend on things it does not conceptually need, and each of those dependencies is a wall you can knock down.

The extracted version takes its world as arguments, which is what made it testable and also what made it a module. Note the direction of causation: you did not extract it and then discover it was testable. You wanted the test, and the test told you where the line was.

Where this rung is wrong: not everything needs a test, and "extract so I can test it" can be used to justify shattering a cohesive component into a dozen pure functions that are individually verified and collectively meaningless. Integration level tests that drive the real screen often catch more real bugs than the unit tests these extractions enable. Use this rung on logic with rules, ordering, validation, state machines, arithmetic, not on glue.

Related: writing good tests and testing strategy.

Rung 7, Advanced Premature abstraction.

Cluster: The rule of three and why the second caller must actually exist rather than be forecast. How a shared module with one consumer becomes a liability. The DRY misreading, duplication of text versus duplication of knowledge, that causes most bad abstractions.

Handle: Find something in your tree that is shared, generic, and configurable, and count its real callers. If the answer is one, inline it back into that caller and watch how much simpler both files get. This is a subtractive exercise, and it is the one most engineers never practise.

DRY is about knowledge, not characters. Two functions with identical bodies that encode two different business facts are not duplication; they are a coincidence, and merging them creates a module that must serve two masters. You'll know it happened because the merged function grows a boolean parameter, then a second one, then an options object, and each new flag is a place where one caller's needs were bolted onto the other's. The abstraction is now more complex than the duplication it replaced, and it is harder to delete, because two features depend on it.

The reason a single consumer shared module is worse than duplication is that it makes the wrong change easy. Copied code invites you to edit one copy and leave the other, which is sometimes exactly right, because the two copies were diverging anyway. Shared code forces every change through one door, and when the two callers genuinely need different behaviour, the door grows a parameter. Your services avoided this well: frameExtractionService and poseAnalysisService both do cache aside, and you did not extract a CacheAsideService base class. They share a pattern, not a piece of knowledge. That was the right call.

Where this rung is wrong: some abstractions must be built before the second caller, because retrofitting them is prohibitively expensive. Auth, logging, error taxonomies, and anything touching a wire format are worth designing up front, the third caller arrives after the format is frozen, and "we'll generalise later" means "we'll have three incompatible shapes forever." The rule of three is for behaviour you control and can cheaply change, which is most but not all of an app.

Related: refactoring, software engineering fundamentals.

Rung 8, Advanced The god component.

Cluster: How a file reaches 1,678 lines one defensible decision at a time. Finding real seams by looking at state clusters, effect groupings, and prop drilling paths. Splitting incrementally, under green tests, without a big bang rewrite.

Handle: In VideoCoachScreen.tsx, list every useState and every useEffect, and draw lines between the state each effect reads or writes. The graph will not be connected, it will be three clumps with a couple of bridges. The clumps are your modules; the bridges are the interface you have to design. Extract the smallest clump first, ship it, then do the next one.

Nobody writes a 1,678 line file. They write a 300 line screen, then add a camera preset because it needs the camera ref that's already here, then add phase marks because they need the playback position that's already here, then add a save flow because it needs both. Each step is locally correct, reaching for state that already exists is cheaper than plumbing it somewhere new. The file grows precisely because it is convenient, and the growth is invisible until someone reads it cold.

State and effect clustering finds the seams because React's real dependency graph is written in those hooks, not in your mental model. Two useState calls that no single effect or handler touches together are, in fact, independent features sharing a file. Prop drilling is the other tell: a prop that a component takes only to hand to a child is telling you the child needs a different data source, a context, a hook, or the service that owns the value.

Three state clusters, one dotted bridge, the bridge is the only interface you have to design.

Do it incrementally and in this order: extract pure rules first (no React, safest), then hooks (behaviour, testable), then presentational components (visual, most likely to churn), leaving the screen as composition. Each step should be shippable on its own. A big bang rewrite of a 1,678 line screen means a week long branch, an unreviewable diff, and a class of regressions nobody can attribute.

Where this rung is wrong: some large files are fine. A file that is long because it contains one long linear process, a wizard, a big form, a state machine's transition table, has one reason to change and splitting it just distributes the process across files where you can no longer read it in order. Length is a symptom, not the disease. Check for tangled concerns before you check for lines.

Related: refactoring, reading codebases.

Rung 9, Expert Boundaries under change.

Cluster: How a boundary erodes over time. What a leaky one feels like, pass through props, a hook that needs five arguments, circular imports, a module you can't change without opening its caller. When to merge two modules back, and why deleting a boundary is a legitimate, senior move.

Handle: Find any hook or module in your tree that takes four or more arguments. For each argument, ask whether the module uses it or merely forwards it. Every forwarded argument is the boundary telling you it is in the wrong place, it is sitting between two things that need to talk directly.

Boundaries erode because requirements move and the split does not. A hook extracted for one caller acquires a second caller with slightly different needs, so it grows a parameter; then a third, so it grows a callback; then the callers start needing to know the order in which its effects run, which means the encapsulation is already gone even though the file separation remains. That is the worst state: the cost of the boundary is still being paid, and none of the benefit is left.

The felt symptoms are specific and worth memorising. Pass through props mean the boundary is in the wrong position on the tree. A five argument hook means it does not own enough to be a unit. A circular import means the two modules are one module that has been cut in the wrong place, and unlike the others, this one the compiler will tell you about, usually as a mysterious undefined at module init time rather than an honest error. And the quiet one: if you have never been able to change module A without opening module B, they were never two things.

Merging is the fix and it should not feel like defeat. Good engineers reverse boundary decisions routinely, because a boundary is a hypothesis about how code will change, and hypotheses about the future are wrong at a normal, healthy rate. The mistake is treating an existing split as evidence that the split was correct, it is only evidence that someone once thought so. Your four unreachable screens and the one line broken PerfectPhaseDetailScreen.tsx are the extreme version of this: boundaries that outlived not just their justification but their callers, kept because deleting felt riskier than leaving. It is not. Delete them; git remembers.

Where this rung is wrong: churn has a cost too. A boundary that is 80% right and stable is better than a quarterly re litigation that keeps everyone re learning the tree. Reverse a boundary when it is actively producing bugs or blocking a change, not when it is merely inelegant. And on a team, a boundary that other people have built habits around is more expensive to move than the code alone suggests, which is Rung 10's problem.

Related: design docs adrs for recording why a boundary exists, so the next person can tell an intentional one from an accident.

Rung 10, Master Designing for a team.

Cluster: Module structure as a communication mechanism. Making the right thing the easy thing. Folder conventions that survive people who did not write them. Reviewing someone else's boundary decision without bikeshedding.

Handle: Write the shortest possible ARCHITECTURE.md for one of your repos: where a new feature goes, what belongs in a service versus a hook, and one worked example. Then hand a small feature to someone else, a contractor, a future you, an agent, and see whether they put it in the right place. Every place they got wrong is a place the structure failed to communicate, not a place they failed to read your mind.

Structure is the highest leverage documentation you have because it is the only kind people cannot skip. If services live in and every one is a singleton with a clear lifecycle, the seventh service will follow the pattern without anyone being told, your six existing services are already doing that work. The corollary is that inconsistency teaches too: mobile styling split between twrnc in 9 files and StyleSheet.create in 23 tells every newcomer that either is fine, which guarantees the split persists and widens. Pick one, write down why in a line, and convert opportunistically. The value is not the CSS; it is removing a decision from every future file.

Making the right thing easy is the design goal. If dropping a file in the correct folder is more work than dropping it in the wrong one, the wrong one wins under deadline, every time. Barrels that export a feature's public surface, a template folder, a lint rule that forbids importing across feature internals, these are not bureaucracy, they are the difference between a convention that holds and one that is aspirational. But keep the enforcement proportional: a lint rule for the boundary that actually matters, prose for everything else.

Reviewing boundaries well is mostly about knowing which ones are load bearing. Where a file lives is cheap to change later and not worth a comment. What a module's public surface is, whether a service is a singleton, and whether a shared module has one consumer or three are expensive to change later and worth pushing on. The useful review question is not "should this be split" but "what change would this make hard?", it is answerable, it is about the code rather than taste, and it gives the author something to respond to. And when you push back on a boundary, say what you would accept; a review comment that only says "this feels wrong" is a bikeshed with extra steps.

Where this rung is wrong: conventions imposed on a team that did not agree to them decay into a tax people route around, and the routing around is worse than the original inconsistency. Structure changes need buy in proportional to their blast radius. Also, a two person project does not need this rung at all, the coordination cost you are optimising away does not exist yet, and the ceremony is pure overhead.

Related: code review, engineering communication, staff level thinking.


Part 4. High Level Lesson.

Module Boundaries: Where to Cut, and Why You Already Know Half of This.

Orientation.

You asked for this one in your own words: "we need to figure out how to structure the modules too, i don't know anything about that. when to split etc." Before we go anywhere, I want to correct the premise, because it's wrong in a way that matters for how you should read the next ten parts.

I went through SnowboardingExplained, both the mobile app and the web app, before writing this. Here's what I found. Your folder has six singleton classes, and they are not six copies of the same idea. globalCameraManager is a Map based registry driving animated presets. voice is pub/sub with an unsubscribe closure. frameExtractionService and poseAnalysisService both do cache aside with on disk backing, and the pose one adds exponential backoff retry on top. videoMetadataService is a pure function module that happens to be wrapped in a class. That's four genuinely different architectural patterns, chosen correctly for four genuinely different problems, sitting in one folder. Nobody who "doesn't know anything about" module structure produces that. Your instinct for service level boundaries, for the stuff that lives outside components, that owns state or coordinates I/O or manages a lifecycle, is sound. It's not beginner sound. It's the kind of judgment that usually only shows up after someone has been burned by getting it wrong a few times.

Your web app's PlaybackEngine.ts is even more telling: 1,086 lines, deliberately outside React, running its own requestAnimationFrame loop with an event union for state transitions, because a 60Hz update loop and React's render cycle are hostile to each other and you knew that going in. You also have sixteen well named custom hooks in that app. That is not "I don't know how to structure modules." That is someone who structures modules well when the module in question isn't a component.

Here's the actual gap, and it's specific: VideoCoachScreen.tsx is 1,678 lines, and it's long not because it does one thing at great length but because camera lifecycle, phase marking logic, and playback control are three different concerns wound through the same file, each reaching into state the others also touch. Meanwhile, in the same codebase, usePhaseMarking.ts (133 lines) and useContextCollection.ts (132 lines) show you extracting a hook cleanly the moment you could see the seam. So the honest diagnosis isn't "you don't know boundaries." It's "you draw them well for services and hooks, and you don't yet have a reliable method for finding them inside a growing component before the component becomes unmanageable." That's a narrower, more solvable problem than the one you described, and it's the one this guide actually teaches.

There's a second thread worth naming up front. You've flagged API design and data models as areas you're weak in. Those are boundary problems wearing different clothes, an API is a boundary between a client and a server; a data model is a boundary between "what the domain actually is" and "what a row or a type says it is." The same reasoning you'll build here, name the thing precisely, ask what changes together, ask what the real interface is, transfers directly. I'll point at the connection where it's honest, not as a sales pitch but because the mental move really is the same move.

One structural note before we start: this file is not a rulebook. Every heuristic I give you gets its counter case in the same breath, because a rule without its exception is how people end up with 200 four line files that all import each other in a circle. The goal is that by the end, you can look at a screen like VideoCoachScreen.tsx and know not just "this is too big", you already know that, but exactly where the real seams are, which of them are worth cutting today, and which ones you should leave alone until the pain shows up on its own.

We'll go rung by rung, beginner to master, the same order as the lesson ladder. Full lessons live at through if you want to go deeper than a spoken pass allows on any one of them. At the end there's a decision checklist you can actually run in your head while staring at a file.

Part 1, A Boundary Is Not Free.

Start here, because it's the thing that gets skipped: every time you split a file, you are not doing a neutral, obviously good act of tidying. You are making a trade, and one side of that trade is certain while the other is only probable.

The certain side is the cost, and it has four parts. First, you create an edge in the import graph, one more line connecting two files, one more thing that can break when either side changes shape. Second, you add indirection: someone reading the caller now has to also open the extracted file to understand what's happening, instead of just reading top to bottom. Third, the extracted piece needs a name, and that name has to stay honest, the day it stops describing what's actually inside is the day it starts lying to every future reader. Fourth, and this is the one people forget, you now have two files that can drift apart. They started as one coherent idea; nothing enforces that they stay coherent once they're separated.

The benefit, easier testing, clearer ownership, reuse, whatever you're hoping for, is real but conditional. It only pays off if the split actually lines up with how the code changes in the future, and you don't know that for certain at split time. You're placing a bet.

So "it's cleaner" is not a reason to split something. Cleaner is a feeling, and feelings are not free of the four costs above. The reason has to be sharper than that: this thing needs to be testable in isolation, or this thing is reused by a second caller that already exists, or this thing changes for a different reason than its neighbor and the coupled edits are already causing pain.

Here's a small, concrete case from your own code where the trade is basically free. videoMetadataService is a class, but if you look inside, there's no instance state, it's six pure functions (extract duration, extract resolution, that kind of thing) wrapped in a singleton for no reason that earns its keep. Converting that to a set of named exports costs you nothing: no state to manage, no lifecycle, nothing downstream that cares whether it's called through an instance or called directly. You'd watch every call site keep working, because the class wrapper was never doing anything except adding one hop between caller and function.

Contrast that with VideoCoachScreen.tsx. Nobody woke up one day and decided to write a 1,678 line file. It got there through a long sequence of individually reasonable decisions, each one, at the time, cheaper than the alternative of setting up a new file, a new import, a new prop or context to carry state across. That's the shape early splits take when they're not made: not one bad decision, but many good local ones that compound. This is the case where "it's a small file, don't bother" is wrong, a file that's growing by two hundred lines a month is not on a linear trajectory, it's compounding, and disciplined waiting eventually produces exactly what you have now.

The practical move is to treat early splits as small, cheap, reversible bets rather than permanent architecture. Extract a narrow thing, watch whether the seam holds over the next few weeks of real changes, and if it doesn't, merge it back, that's not a failure, that's the bet not paying off, and you'll see in Part 9 that reversing a boundary is a completely normal and often correct move for senior engineers to make.

A split is one certain cost (the edge, the two names to maintain) against one uncertain future benefit.

More detail, with the videoMetadataService walkthrough in full.

Part 2, Naming Is the Test.

Here's a diagnostic that costs nothing and catches almost every bad split before you make it: try to name the thing you're about to extract. If you can produce a precise name, one that tells a reader what's inside without opening the file, you've probably found a real boundary. If the best you can do is utils.ts, helpers.ts, or a folder called, you haven't found a boundary. You've found a line range that happened to be sitting next to other line ranges, and you're calling it a module because it needed a file to live in.

usePhaseMarking is the good case, already sitting in your codebase. The name tells you the job, this hook marks phases, and it predicts the contents: state for the current phase, a function to advance it, probably some validation about what marks are legal when. You could describe what's inside without opening it, and when you do open it, you're not surprised.

utils.ts is the bad case, and it's bad specifically because it removes a signal you need. A precise name creates friction the moment something doesn't belong, if phaseValidation.ts starts accumulating a date formatting helper, that friction is obvious and immediate, because "date formatting" doesn't belong in a name about phase validation. utils.ts has no such friction. Everything belongs in utils.ts, which means nothing does, which means the file will keep absorbing whatever nobody wanted to name properly, forever, until it's the least understood, most imported file in the project.

The move is: name the thing before you cut it, and don't stop at the first name that comes to mind. Keep sitting with it until the sentence describing its purpose has no "and" in it. "Handles phase marking and video export" is two modules pretending to be one, and the tell is right there in the word "and." If you can't remove the "and" no matter how you phrase it, you probably have two things, not one thing with two jobs.

Practically, in a codebase this size, it's worth grepping for utils, helpers, common, and shared and, for each hit, writing one sentence: "this module exists to." If the sentence is easy and specific, fine, leave it. If the sentence is hard to write, or comes out vague, that file is worth a second look, not because vague names are always wrong but because they're usually the first symptom you can see from the outside.

The counter case matters here, because this heuristic has a real exception: genuinely miscellaneous, dependency free helpers are fine to group. A small format.ts with a currency formatter, a date formatter, and a truncate string function is not a smell, none of those three things has any business being colocated with the feature that happens to call them, and there's no more precise name than "formatting helpers" that would actually be true. The smell isn't the grouping, it's the grouping plus imports, the moment a "helpers" file starts pulling in feature specific types or reaching into other modules' internals, it's stopped being a dumping ground for the miscellaneous and started being a dumping ground for things someone didn't want to think about.

Full lesson, with the grep and sentence exercise spelled out.

Part 3, One Reason to Change.

You've heard "single responsibility" phrased as a vague virtue, a module should do one thing. That phrasing is nearly useless in practice because "one thing" is a matter of how you squint. The operational version is sharper: look at how a file actually gets edited over time, and ask why each edit happened, not what it touched.

This reframes the whole question. "Looks similar" is a static judgment about code you're reading right now. "Changes together" is a claim about the future, about what's likely to happen the next time a requirement shifts, and that's the thing you actually care about when you're deciding where to draw a line.

Your own poseAnalysisService is a good example of two things that look different but belong together. Exponential backoff retry logic and on disk cache management don't look alike on the page, one's about timing and failure handling, the other's about storage and invalidation. But they move as a pair, because they're both answers to the same underlying question: "what do we do when getting the pose data is unreliable or slow?" A retry policy and a cache policy for the same flaky, expensive operation are one concern, described from two angles. Splitting them apart because they look unrelated line by line would break a real boundary, not create one.

The reverse case is what tells you a boundary is missing. If you notice that you can never touch file A without also opening file B, not "sometimes," but as a pattern, that's not two well separated modules, that's one concern that got filed under two names. The split is fictional; the coupling is real, it's just been made invisible by the file boundary instead of removed by it. The other tell is the one you already know from VideoCoachScreen.tsx: scrolling past a thousand unrelated lines to find the twenty you need to change. That's not evidence of "one thing done at length," it's evidence of several things sharing a file that have never needed to change together and are only tangled because nobody separated them.

The concrete exercise, if you want to actually run this rather than eyeball it: on a suspect file, and bucket the last twenty or so commits by their real motivation, not "touched the camera code" but "fixed a bug in phase transition timing," "added a new export format," "adjusted playback speed controls." If those buckets cluster into two or three clearly different reasons, you've found your seams, and they're not guesses, they're derived from what actually happened to the file.

The important caveat: this only works with enough history to be signal rather than noise. Six commits on a two week old file is not a pattern, it's a coin flip, and splitting based on that is just as much a guess as splitting on vibes, you're inventing a seam from history that hasn't accumulated enough weight to mean anything yet. Give young code time to show its actual shape before you use its git log as evidence.

Full lesson, with the walkthrough on VideoCoachScreen.tsx.

Part 4, The Four Shapes.

Every piece of frontend logic you write falls into one of four shapes, and the shape decision is not a style preference, it's the architecture decision, made whether you notice it or not. Two questions sort it: does this thing render anything, and does its state need to outlive the component that first asked for it?

Logic with no rendering is a hook. UI with no independent logic is a component. Something that manages data fetching, navigation, and composes several components together is a screen. Something stateful that needs to keep running or keep its state when the component that created it unmounts, a timer, a socket connection, a media engine, is a service.

PlaybackEngine.ts is the cleanest illustration you have of the fourth shape done right. It lives outside React entirely: 1,086 lines running its own requestAnimationFrame loop, communicating through an event union instead of props or context. That's not an accident or an over engineering flourish, a 60Hz update loop fighting React's render cycle is a genuinely bad idea, because React wants to batch and defer, and a playback engine wants to tick on a fixed schedule regardless of what the component tree is doing. Recognizing "this needs to outlive and out tick the component" and answering with a service, not a hook wrapping some useEffect gymnastics, is the correct call, and it's worth noticing that you made it correctly on the web side.

The reason this matters more than it sounds is that getting the shape wrong produces specific, recognizable pathologies, not just vague messiness. Logic that should have been a hook but got embedded directly in a component becomes untestable without mounting the whole component tree. State that should have lived in a service but got put in component state resets the moment the user navigates away and back, which is confusing to debug because the code "looks stateful" but behaves like it forgot everything. A service that should have been scoped to a screen but got written as a true global singleton becomes impossible to reset between test runs or between users in a session. And a "component" that renders nothing and takes zero props that vary is really a service or a hook wearing a component's clothes because that's the shape everyone reaches for by default.

The genuinely hard part of this heuristic is the middle: providers, higher order components, and platform bridges straddle these categories on purpose, and trying to force them into one bucket usually produces something more awkward than just accepting the straddle. A context provider renders (so it looks like a component) but its entire purpose is to hold and propagate state (so it acts like a service). That's not a failure of the four shapes model, it's a case where the model correctly tells you the thing is hybrid by nature, and you shouldn't fight that by artificially splitting the provider from its logic just to make each half fit one shape cleanly.

The other place this heuristic misfires is the opposite direction: a twelve line useToggle sitting inside a ninety line screen doesn't need to become its own hook file just because "logic without rendering is a hook" is technically true. Extraction is a tool for managing complexity, and twelve lines inside ninety isn't complex, pulling it out adds the Part 1 costs (an edge, a name, a file to open) for a benefit that doesn't exist yet. Shape identification tells you what kind of thing you're building; it doesn't obligate you to give every shape its own file the instant it exists.

Two questions, render? outlive?, sort any piece of logic into one of four shapes.

Full lesson, with the pathology list expanded and more straddling examples.

Part 5, Colocation.

Once you know the shape of a thing, the next question is where it physically lives, and the honest answer for most feature work is: next to the other files that change when it changes, not next to files that merely look similar.

Layer folders, a top level, a top level, a top level, organize around a question almost nobody actually asks in day to day work: "show me all the components in this app." What you actually ask, constantly, is "show me everything about phase marking", because that's the unit every real change starts from. You're not touching "components" as a category, you're touching phase marking, and phase marking happens to need a component, a hook, and maybe a piece of a service. Feature folders answer the question you actually have; layer folders answer a question that's mostly academic.

Colocation has a second benefit that's easy to undersell: it makes coupling visible in the direction that matters. When a feature folder's files import from outside the folder, that's an outward reaching import, and it's legible, you can look at the top of the file and see exactly what this feature depends on beyond itself. When something from outside imports into the folder, that's an inward reaching import, and it tells you what the folder's public surface actually is, deliberately, rather than by accident. Layer folders don't give you either signal, because everything in imports from and vice versa as a matter of course, the folder structure itself carries no information about what's actually coupled to what.

A useful exercise on a real feature: list every file you'd need to open to change phase marking end to end, the hook, the component that renders the phase indicator, the validation rules, the type that describes a phase, maybe a piece of the screen that wires it up. If that list spans four different top level directories, that's worth noticing, and the fix worth trying is moving those files into one folder and seeing whether anything actually breaks. Usually nothing does, because the imports were already the real relationships, you're just making the folder structure admit what was already true.

Two honest exceptions keep this from being a blanket rule. First, some things genuinely are the unit of reuse across every feature, a design system's button and input primitives, a shared HTTP client, a logger. Those belong in a layer folder precisely because their whole value is being the same thing everywhere, not being colocated with any one feature; forcing them into a feature folder would be optimizing for a question nobody's asking, in the other direction. Second, mid project reorganizations are expensive in a way that's easy to underestimate from a whiteboard: they burn a day of someone's time, and they collide with every branch that's open at the time, because everyone else's diffs assume the old paths. In practice, "new code goes into, old code stays where it is until it's touched anyway" is often the correct, if slightly ugly, compromise, better than either a big bang migration or leaving the layer structure in place out of inertia.

Full lesson, with the file listing exercise and a before/after folder tree.

Part 6, Extract for a Seam.

Here's the most defensible reason to pull something out of a larger file, and it's more specific than "it would be cleaner": you want to test it, and testing it in place isn't possible or isn't clean, because in place means dragging along a screen, a navigation context, a camera permission, and half a dozen other things that have nothing to do with the actual logic you're trying to verify.

A test is really just a second caller, one that shows up on demand, calls the thing with specific inputs, and checks the output, exactly like any other caller would, except it's available right now instead of waiting for a user to trigger the path in the app. If a piece of logic is genuinely hard to get a second caller in front of, that's informative, and the reason is usually that the logic isn't actually isolated, it's reaching into things it doesn't conceptually need.

There's a diagnostic hiding inside this: look at how long the mock list gets when you try to write the test. A short mock list means the logic's real dependencies are few, and extraction will be clean. A long mock list, mock the camera, mock navigation, mock three different context providers, is a map of accidental coupling. Each entry on that list is a dependency the logic doesn't conceptually need but currently can't run without, because it's tangled with things that happen to be nearby rather than things it actually requires.

The clean version of this move, plausible for a file like VideoCoachScreen.tsx: something like a canMarkPhase function, deciding whether the current phase transition is legal given the current state, is a rule, not glue. Pulled out of the screen into its own module, it takes its inputs as arguments (current phase, requested phase, whatever context the rule actually needs) instead of reaching into component state or a ref. Once it takes its world as arguments, you can call it from a test with five different phase combinations in about ten lines, no camera, no navigation, no screen mount required.

The causal order matters more than it sounds like it should. You didn't decide "this deserves its own file" and then, separately, decide to write a test for it. You wanted the test, you wanted a fast, isolated way to check that phase transitions behave correctly, and wanting the test is what showed you where the line actually was. That's a different, more reliable process than staring at a long file and guessing where it "feels" like it should split. The desire for a seam finds the seam; the seam doesn't announce itself first.

The failure mode of this heuristic is real and worth naming plainly: it's tempting to use "testability" as license to shatter a cohesive piece of UI into a pile of pure functions, each individually testable, each passing its own little test, that together mean nothing and require reading four files to understand what the screen actually does. Ten green tests on ten fragments is not the same as confidence that phase marking works, and sometimes an integration test that exercises the whole flow catches more real bugs than the sum of the unit tests on its pieces, precisely because it's testing the seams between the fragments rather than the fragments themselves. Apply this move to rules, ordering logic, validation, state machines, anything with branches and edge cases worth enumerating, not to glue code whose only job is wiring one thing to another.

Full lesson, with the canMarkPhase extraction worked through in more detail.

Part 7, Premature Abstraction.

The rule of three gets repeated so often it's become background noise, but the part that actually matters is usually left out: the second caller has to actually exist, right now, in real code you can point to. Not "I can imagine needing this elsewhere", an actual second call site, today.

The reason DRY gets misapplied so often is that people apply it to characters instead of knowledge. Two functions that happen to have identical bodies are not necessarily duplicating the same idea, they might be encoding two different business facts that currently look the same by coincidence. If you merge them because the code is identical, you've created a module that serves two masters, and the moment those two facts diverge even slightly, you watch the shared module grow a boolean parameter to handle the difference, then a second boolean for the next divergence, then an options object once two booleans stopped being manageable, and eventually you're reading a function whose signature is longer than either of the two original bodies were.

The other failure mode is subtler and worse: a shared module with exactly one real consumer is worse than the duplication it replaced, not just equal to it. It looks reusable, the name, the location, the exported API all say "generic, shared thing", but it's shaped entirely by one caller's needs. That's dangerous specifically because the wrong change becomes the easy change: someone editing it for the one real consumer has every reason to believe they're editing shared infrastructure, and no signal telling them they're actually one and only one caller away from just editing that caller's own logic. It's also harder to delete than duplicated code, because "shared module" reads as a designed thing that other code might secretly depend on, whereas duplicated code reads, correctly, as something you can freely change in one place without fear.

You've actually gotten this one right already, and it's worth pointing at directly: frameExtractionService and poseAnalysisService share a pattern, cache aside, check disk before recomputing, but you didn't extract a shared base class or a generic CacheAsideService for them to both inherit from. That restraint was correct. The two share a pattern, not a fact. If you'd built the shared base class, the first time frame extraction needed a different cache invalidation strategy than pose analysis, and given that one has retry logic layered on top, that's likely, you'd be threading a special case through a class built to look general, for the sake of two callers who never actually needed to be coupled.

The clean way to check whether an existing shared module has drifted into the one consumer trap: if you suspect it, inline it back into its single real caller and look at both sides. If both simplify, the shared module's abstraction disappears and the caller reads more directly, that's confirmation the abstraction wasn't earning its keep. If inlining makes things messier, the abstraction was real.

None of this means "always wait for three." Some things genuinely deserve design up front because retrofitting them later is prohibitively expensive across a whole codebase: authentication, logging, an error taxonomy, a wire format for an API. Getting those wrong isn't "duplicated code you can clean up later," it's an inconsistency baked into every call site that used the old shape, and unwinding that later touches far more files than designing it well the first time would have. The rule of three is about business logic and feature code, where the cost of waiting is low and the cost of guessing wrong is a boolean creeping into a shared function. It's not a blanket argument against ever thinking ahead.

Full lesson, with the inline and compare exercise spelled out.

Part 8, The God Component.

This is the direct one: VideoCoachScreen.tsx, 1,678 lines. I want to be precise about what the actual problem is, because "it's too long" is true but not useful, length is a symptom, and treating the symptom without finding the disease just produces four shorter files with the same tangle spread across them.

Files like this don't happen through one bad decision. They happen because, at every individual moment along the way, reaching for state that's already sitting in the file is cheaper than the alternative, setting up a new hook, threading a prop, wiring a context. Each of those decisions was locally correct. The camera needs a piece of state; there's already a useState two lines up that's almost right for it; using it is faster than designing a clean interface. Do that consistently for months and you get exactly what you have: not one wrong call, but hundreds of individually reasonable ones that never had a reason to stop compounding.

The way to find the real seams, not guessed seams, actual ones, is to graph every useState in the file against every useEffect that reads or writes it. Do this literally, even just as a scratch list: for each piece of state, which effects touch it. When you look at the resulting graph, it will not be one connected blob. It'll usually be three clumps, each a genuinely separate concern, camera lifecycle state and the effects that manage it, phase marking state and its effects, playback state and its effects, connected by a small number of bridges, places where, say, phase marking needs to know the current playback position, or camera readiness needs to gate whether phase marking is even possible. Those bridges are not incidental, they're the only real interface you need to design. Everything else in each clump can move together into its own hook without needing to negotiate with the other clumps at all.

The other visible tell, alongside the state graph, is prop drilling, if you find yourself passing the same three or four values down through two or three layers of local sub components just so a deeply nested piece of UI can read them, that's the same signal from a different angle: state that's declared in the wrong place relative to where it's actually used.

Once you've found the clumps, the order of extraction matters, and it's not "components first." Pure rules first, things like canMarkPhase, decision logic with no side effects, the kind of thing Part 6 already showed you how to pull out and test. Then hooks, package each clump's state and effects into useCameraLifecycle, usePhaseMarking (which, again, you've already built once), usePlaybackControl. Then presentation, components that just receive the hook's outputs as props and render them, no logic of their own. What's left in the screen file at the end is composition: call the three hooks, wire their outputs into the presentational pieces, handle the couple of bridge cases where one hook's state needs to inform another. Each of those steps is independently shippable, you can extract the rules, ship that, extract one hook, ship that, without needing the whole restructuring done before any of it is safe to merge.

State to effect graphing surfaces three loosely connected clumps and a small number of real bridges between them.

The counter case is important, because not every long file is a god component: some files are long because they encode one genuinely linear process, a multi step wizard, a form with many interdependent fields, a state machine with many named transitions. A thousand line wizard component where every section is a distinct step in one sequential flow isn't tangled, it's just long, and splitting it by step number rather than by concern can produce five files that are each individually meaningless without the other four, which is worse than one long file that at least reads top to bottom in the order the user experiences it. The question isn't "is this file long," it's "does this file contain multiple concerns that don't need each other, or one concern that's inherently sequential and long." VideoCoachScreen.tsx is the first kind, camera, phases, and playback don't inherently need to share a file. A genuine step by step wizard is the second kind, and length there is just honest.

Full lesson, with the extraction order carried through a fuller worked example.

Part 9, Boundaries Under Change.

Every boundary you draw is drawn against the requirements as they exist the day you draw it. Requirements move. The boundary, left alone, doesn't move with them, and that mismatch is how a good split becomes a bad one without anyone doing anything wrong at the moment it happens. This is the part people find hardest to accept: a boundary can be entirely correct when drawn and entirely wrong six months later, through nobody's fault, just through the ordinary drift of what the product needs to do.

The worst version of this isn't "the boundary is a little awkward now." It's the state where you're still paying the full cost from Part 1, the import edge, the indirection, the two names to keep honest, while the benefit that justified paying it has quietly evaporated, because the thing that used to change independently now always changes together with its neighbor, or the reuse that justified the extraction never happened because the second consumer was cut from the roadmap.

There's a specific set of symptoms worth memorizing, because they're diagnosable without archaeology into why the boundary was drawn in the first place. Pass through props, a value that a component receives purely to hand to a child, touching nothing in between, mean the boundary sits at the wrong position in the tree; the component in the middle is carrying something that isn't its concern. A hook that's grown to take five arguments is a hook that started narrow and has had responsibility pushed onto it from outside faster than its own scope grew to match, it owns too little for what it's now being asked to coordinate. Circular imports are the sharpest symptom of all: two modules importing from each other, usually surfacing at runtime as a mysterious undefined at module init time rather than a clean compile error, and they mean a boundary got cut through the middle of something that was never actually two things, it was one thing, cut wrong, and now the two halves each need something from the other to function. And the quiet one, easy to miss because nothing breaks: noticing you never change file A without also opening file B, the same tell from Part 3, now applied retroactively to a boundary that already exists rather than one you're considering.

Merging a split back together is the fix for all of these, and I want to be direct about the reframe: this is not admitting defeat. An existing boundary is not evidence that it's correct, it's evidence that someone, at some point, thought it was correct given what they knew then. That's a much weaker claim than people treat it as. Code you inherit, including code you inherited from your own past self three months ago, carries no special authority just for existing. If the symptoms above are present, the fact that "someone built it this way on purpose" is not a reason to leave it.

Your own codebase has both textbook cases sitting in it right now. Four screens are unreachable from App.tsx, built, presumably for a reason that made sense at the time, then routed around when the plan changed, left in place rather than deleted. And PerfectPhaseDetailScreen.tsx is a single line, a broken import of a component that no longer exists. These are boundaries, a screen, a route, a component reference, that outlived the thing they were built to serve. Nobody needs to reconstruct exactly what happened; the fix is the same either way: delete what nothing calls, and stop paying rent on modules that stopped earning their keep.

The honest limit on "just merge it back whenever the symptoms show up": churn has its own cost, separate from the cost of a wrong boundary, and it's not free to keep re drawing lines. The right trigger for reversing a split is that it's currently producing bugs, the circular import causing real undefined crashes, the five argument hook being a genuine source of misuse, or currently blocking a change you need to make. It is not "this boundary isn't as elegant as it could be." Inelegant but stable is a fine place for code to sit; actively causing problems is the bar for spending the churn.

Full lesson, with the App.tsx reachability audit and the broken import case walked through.

Part 10, Designing for a Team.

The last rung isn't about drawing an individual boundary well, it's about what your accumulated boundaries teach the next person who opens the codebase, including a future version of you who's forgotten the context.

Structure is the one form of documentation nobody can skip past. A comment can go unread; a README can go stale and ignored; but the actual shape of the code, where things live, how they're named, what pattern a new file is expected to follow, is what every contributor has to engage with just to get their change in, whether they read a single word of prose or not. Your six services, applying four consistent patterns for four genuinely different problems, teach a seventh author what's expected without a design doc: singleton for stateful coordination, cache aside for expensive derived data, pub/sub for cross cutting notifications, plain functions when there's no state at all. That consistency is doing real work, silently, every time someone adds a new service and has three good precedents to pattern match against instead of guessing.

The inverse is sitting in the same codebase, and it's worth being plain about what it teaches, not just that it exists: twrnc used in nine files and StyleSheet.create in twenty three isn't chaos exactly, both approaches work fine on their own, but the coexistence teaches every future contributor that either choice is acceptable, which guarantees the split keeps widening indefinitely, because there's no signal anywhere telling the ninth StyleSheet author or the tenth twrnc author that they should have picked the other one. Inconsistency doesn't stay flat; it teaches inconsistency, and inconsistency compounds the same way a growing file does.

The practical target, once you're thinking about a team (even a future team, even future you) rather than just today's change, is making the right structural choice the easy one rather than trying to enforce the right choice after the fact. A barrel file that only re exports the intended public surface makes "import from the barrel" the path of least resistance and "reach into an internal file directly" the path that visibly stands out in a diff. A template folder for a new feature, even just a copy pasteable skeleton with the expected hook, component, and rules module layout already sketched, makes the four shapes decision from Part 4 something a new contributor inherits rather than reinvents. One lint rule targeted at the boundary that's actually load bearing for your app, say, banning cross feature imports that bypass the barrel, does more than ten lint rules spread thin across style preferences nobody's violating anyway. Everything else, which of two acceptable phrasings a docstring uses, whether a file is 80 lines or 140, is better left to prose or just left alone, because enforcing it costs review time and buys very little.

This reframes what "reviewing well" means for structural changes specifically: the skill isn't scrutinizing every choice equally, it's knowing which decisions are actually expensive to reverse later and spending your attention there. File location is cheap, moving a file is a mechanical operation, git tracks it, nobody's blocked by it, and isn't worth a comment thread. A module's public surface, whether something is built as a true singleton versus scoped per instance, and how many real consumers a shared module has are all expensive, because reversing them later means touching every call site rather than running one move command. When you're the one reviewing, or the one writing, the question worth asking explicitly is "what future change would this boundary make hard", and if you can't answer that, it's worth pausing before merging the structural decision as if it were settled. Pair that with always naming the alternative you'd have accepted instead, not as a formality, but because stating the alternative out loud is usually what reveals whether you actually preferred this shape or just reached for the first one that compiled.

The honest limit here is real and worth taking seriously: conventions that get imposed without buy in get routed around, quietly, by people who find the imposed pattern more friction than help for their actual work, and once people are routing around a rule, you have all the cost of the rule and none of the benefit. And on a genuinely small project, you, alone, for a few weeks, there's no coordination cost to optimize away in the first place, so investing in barrels and templates and lint rules is solving a problem that doesn't exist yet. This rung is about structure as communication between people (including future you on a much larger project); it stops paying for itself the moment there's no one left to communicate with.

Full lesson, with the barrel file and template folder setup spelled out concretely.

The Decision Checklist.

This is the part meant to run in your head while you're actually looking at a file, not read once and forgotten. Six questions, roughly in the order you'd actually hit them.

Can I name it precisely, with no "and" in the description? If not, you've found a line range, not a boundary (Part 2). Keep sitting with the name before you cut anything.

Does a second, real caller exist, a second consumer, or a test I actually want to write today? If the honest answer is "not yet, but it might," that's premature abstraction (Part 7) or an untested guess about future need. Wait for the second caller to actually show up.

What shape is this, hook, component, screen, or service? Ask the two questions: does it render, does it need to outlive the component that spawned it. Getting the shape wrong is what produces untestable logic, state that forgets itself on navigation, or components that take no meaningful props (Part 4).

Do the things I'm about to separate actually change for different reasons, checked against real history, not vibes? If they've always changed together, the split you're about to make is fictional, and you're about to create a permanent coordinated edit pattern between two files instead of removing it (Part 3).

What would this boundary make hard later, and is that cost one I'm willing to accept? Every split is certain cost for probable benefit (Part 1). If you can't articulate what future change gets harder, you haven't actually thought the trade through, you've just followed an instinct that it would be cleaner.

Is an existing boundary actively causing a bug or blocking a needed change right now, not merely inelegant? If yes, merging it back is a legitimate, ordinary move, not a failure (Part 9). If it's just inelegant and nothing's broken or blocked, leave it; churn has its own cost.

Run those six against VideoCoachScreen.tsx today, in order, and you'll land somewhere close to what Part 8 already laid out: pull the pure rules out first because you want to test them and can name them precisely; turn the three state and effect clumps into three hooks because that's their real shape; leave the screen itself as composition. That's not a special case, it's this checklist, applied to the one file in your codebase that most needs it.

See also: for the component decomposition mechanics once you've found a seam; for how these same boundary questions play out at the scope of typed data rather than files; for the API shape half of the same underlying skill; for restructuring an existing tangle safely once you've decided where the seam is.


Part 5. Cost Of A Boundary.

A Boundary Is Not Free.
Every split you make is a bet: a certain, ongoing cost against a probable, conditional benefit, so "it's cleaner" is never enough to justify one.

Tier: Beginner
Lesson handle:

TL;DR.
A module boundary is not a design flourish, it's a transaction. You pay four costs the moment you draw the line, whether or not the split turns out to be a good one.
The costs are: an import graph edge that didn't exist before, indirection for every future reader, a name that now has to stay honest, and two files that can drift out of sync.
The benefit, testability, reuse, clarity, is probable, conditional on the split matching how the code actually changes. The cost is certain, paid on every read from now on.
"It's cleaner" describes a feeling, not a benefit. If you can't name which of the real benefits (a second caller, a seam for a test, an independent release boundary) you're buying, you're paying the cost for nothing.
Some splits are free ish: videoMetadataService's six pure functions can become named exports with zero downstream cost, because the class boundary was never buying anything.
Some splits are wrong to make early: a file that's cheap to read today is a bad site for a boundary, even if it will eventually be a good one.
Waiting is not laziness. A component that grows 200 lines a week compounds nonlinearly, and reaching 1,678 lines is what happens when nobody drew a line, but the fix for that is not "split everything on day one," it's "split when the cost of not splitting has visibly overtaken the cost of the boundary."
Keep early splits small and reversible. You are not committing to an architecture, you're placing a bet you can still fold.

Intuition.

Think about splitting a shared apartment into two units. The moment you put up the wall, you've paid for the wall, materials, labor, the square footage it eats. That cost doesn't care whether the split turns out to be a good idea. You pay it whether the two units end up happily independent, or whether six months later you're constantly walking through the hallway between them because the kitchen is on one side and the good wifi is on the other.

A module boundary is the same trade. The wall is the import statement. The hallway is the indirection, every time someone wants to understand the whole picture, they now have to walk from one file to the other and hold both in their head. The lease that has to match reality is the name, poseAnalysisService promises something specific, and the promise has to stay true as the code evolves. And the two units drifting apart is real: nothing stops one side from silently outgrowing the assumptions the other side made about it.

None of this means don't split. Walls are often exactly right, you separate the loud roommate from the person trying to sleep, and the wall pays for itself immediately. The point is that the wall costs something on day one, and the payoff arrives later, if at all. Good engineers who split reflexively are paying for walls before they know whether they need one.

What's actually happening.

There's a mechanical account of what a boundary costs, independent of any specific example. Say what it is precisely, because "it's messier" is a vibe and vibes don't help you decide.

Cost 1: An edge in the import graph.

Every module boundary is an edge from one file to another. That edge is not neutral, it's a constraint. The importing file now can't be understood, tested, or changed without also understanding what it imports. If VideoCoachScreen.tsx imports a new usePlaybackControls hook, that hook is now load bearing: change its return shape and you must also change the screen, in lockstep, forever (or until someone removes the edge).

This is true even for a "clean" extraction. The edge exists whether the split was well judged or not. Compare:

The second version is very likely better, it's testable in isolation, and canMarkPhase is exactly the kind of rule Lesson 6 says is worth extracting. But notice what you now owe: phaseMarking.ts has to exist, has to be found, has to be kept in sync with what "markable" means as the product changes. That's not a defect in the extraction. It's the toll, paid regardless of whether the extraction was worth it.

Cost 2: Indirection when reading.

A single file reads top to bottom. Two files require the reader to hold a mental stack: "I'm in the screen, it calls canMarkPhase, let me go look at what that does, now back to the screen." Every boundary you add is one more frame on that stack for anyone trying to understand a change, forever, for as long as the boundary exists.

This is not hypothetical friction, it's the reason "just add a wrapper" style codebases become miserable to onboard into. A junior engineer opening VideoCoachScreen.tsx and finding it calls usePhaseMarking, which calls canMarkPhase, which reads from a PhaseContext, which is populated by an effect three files away, is now doing archaeology to answer "why can't I mark this phase?" One file with the same logic inline is worse in some ways and strictly better in this one: nothing to go find.

Cost 3: A name that has to stay honest.

The moment you extract something, you have to name it, and that name becomes a promise. usePhaseMarking promises: this hook is about marking phases. If six months from now it also handles undo, redo, and a keyboard shortcut for skipping to the next phase, the name is now lying, and lying names are how codebases stop being navigable by grep. Lesson 2 goes deep on this, the point here is narrower: naming is not a one time cost you pay at extraction and forget. It's an ongoing maintenance obligation. Every PR that touches the extracted module has to ask "does this still fit under the name," and most PRs don't ask, which is how utils.ts happens.

Cost 4: Two halves that will drift.

Two files that used to be one can now change independently, and independence is exactly what makes coupling problems invisible until they aren't. If frameExtractionService and poseAnalysisService (Ben's two cache aside services) had been merged into one file, a change to the cache key format would be an obvious, single file diff. Split, that same change requires someone to remember both files exist and both need the update. Right now, in Ben's code, that discipline is holding, the two services use the same cache aside shape independently without a shared base class (Lesson 7 covers why that's the right call, not a missed opportunity). But "holding today" is not "free forever." Drift is not a bug in module boundaries; it is the built in tax on having two of anything instead of one.

None of these costs are hypothetical, and none of them are optional.

This is the part that's easy to skip past: you pay all four costs even when the split is a good idea. A good boundary doesn't avoid these costs, it just earns them back. The question a boundary decision has to answer is not "does this look cleaner", it's "is the benefit I'm buying bigger than these four specific, certain, ongoing costs." If you can't name the benefit precisely, you have already lost the trade, because you're paying a certain cost against an undefined one.

What "the benefit" actually has to look like.

To make the cost/benefit comparison honest, the benefit side needs equal precision. Vague benefits:
"It's cleaner", cleaner by what measure? If you can't say, this isn't a benefit, it's an aesthetic preference, and aesthetics don't pay rent.
"It might be reused later", Lesson 7 (Premature Abstraction) is entirely about why "might" doesn't count. A hypothetical second caller is not a second caller.
"It separates concerns", true of almost any split you could imagine drawing anywhere. Not a reason to draw this line instead of a different one.

Real, chargeable benefits:
"I can now unit test canMarkPhase without mounting the screen or mocking navigation." Concrete, immediate, checkable.
"This hook has one caller today and a second real caller I'm adding in this same PR." A verified second consumer, not a projected one.
"This file changes on a different cadence and by different people than the rest of the screen." (Lesson 3 gives you the actual technique, reading git history, for verifying this instead of guessing it.)
"This logic needs to run outside React's render cycle." That's PlaybackEngine.ts, 1,086 lines that deliberately live outside React because a 60Hz rAF loop and React's render cadence are hostile to each other. That's not "cleaner," that's a hard technical constraint that only a boundary can satisfy.

Notice the pattern: real benefits are checkable today, on the code as it exists, not projected onto a future you're guessing at.

The workflow (copy this).
Before splitting, write the benefit down as a single sentence, in the form "I am buying." If the sentence is "I am buying a cleaner looking file," stop, that's not on the list above.
Name the edge you're creating. Which file will import which? Say it out loud. If you can't decide the direction of the arrow, you haven't found a boundary, you've found two things that are still one thing.
Check whether the benefit is available today, not hypothetically. A test you can write right now against the extracted piece. A second caller that exists in this same change. A rendering conflict you can point at in the running app.
If yes, make the cut small. Extract exactly the thing the benefit needs, the rule, the pure function, the hook, and nothing adjacent "while you're in there."
If the split turns out to be free (nothing outside the module reaches into its internals, no state, no side effects tying it to its old home), take the cheapest version of the boundary. A class with no instance state doesn't need to be a class, collapse it to exports and stop paying for a fake lifecycle.
If the benefit is speculative, don't cut. Note it and wait. The code sitting un split for another few weeks costs you nothing extra beyond what it already costs; a bad boundary costs you the four taxes above, indefinitely, for a benefit that may never arrive.

When this is wrong.

This lesson's bias, "resist splitting until the benefit is concrete", is exactly backwards for a file that is actively metastasizing. If a component is gaining roughly 200 lines a week because three unrelated features keep landing in it, "wait for a concrete benefit" is how you get to 1,678 lines, because the growth compounds: every new feature has more existing state to reach into, more existing effects to coordinate with, more surface area for the "just add one more useState" move that's always locally cheapest (this is the mechanism Lesson 8, The God Component, covers in full). At that growth rate, disciplined patience is indistinguishable from procrastination, and by the time the pain is undeniable, the untangling job is much larger than it would have been at 400 lines.

The resolution isn't "ignore this lesson when the file is growing." It's: the growth rate itself is the concrete, checkable signal this lesson asks for. "This file has gained 600 lines in three weeks across four unrelated feature branches" is exactly as checkable as "I have a second caller today", it's just a different kind of evidence. The mistake to avoid isn't splitting early; it's splitting on vibes instead of on a specific, nameable thing you can point at, whether that thing is a seam (a test you want to write) or a symptom (a growth curve you can chart from git log).

The corollary that keeps this from tipping into "just split everything eagerly, growth might happen": keep early, uncertain splits small and reversible. Extracting one pure function that you're not yet sure deserves its own file is a two minute revert if you're wrong. Extracting a whole subsystem into a package with its own types and a public API is not, that's the kind of bet Lesson 9 (Boundaries Under Change) covers, where a split that outlives its justification becomes actively expensive to unwind. Early splits should be sized so that being wrong is cheap.

Produce the artifact.

Take videoMetadataService and convert it from a class wrapped singleton to named exports. This is the cleanest case of "the boundary was buying nothing" you'll find in your own code, six pure functions, no instance state, wrapped in a singleton pattern that exists but does no work.

Before:

After:

Callers change from to (or if you want to keep the namespacing at the call site). Do the conversion and actually check what breaks. Nothing should, there's no instance state a caller could have been relying on, no this binding, no lifecycle. That's the tell: when a boundary is real, removing the wrapper around it causes damage. When it isn't, removing the wrapper is a no op refactor, and the fact that it's a no op is the proof the boundary was decorative. You're not paying to remove a boundary here, you're recovering a cost (the class's fake lifecycle, the new at the call site, the "is this stateful?" question every reader has to silently answer and discard) that was being paid for nothing.

Pitfalls.
Justifying a split after making it, instead of before. If you find yourself explaining why a boundary is good after you've already drawn it, you've reasoned backward from a decision you made on feel. The workflow above asks you to write the benefit sentence first for a reason, it's much harder to write a fake justification in advance than to invent a real sounding one in hindsight.
Counting "it feels more organized" as a benefit. Organization is a side effect of correct boundaries, not a reason to draw one. Plenty of badly organized code has zero drift problems, and plenty of "organized" code (see: four unreachable screens sitting dead in the repo) has just relocated the mess instead of resolving it.
Treating the cost as one time. The indirection cost isn't paid once at extraction, it's paid by every future reader, forever, until the boundary is merged back or the code is deleted. A split that saves you five minutes today and costs every future reader thirty seconds is a bad trade the moment the module is read more than ten times, and most modules are read far more than ten times.
Confusing "this class has methods" with "this needs to be a class." A class implies state and lifecycle. If nothing in the module reads or writes this outside of constructor boilerplate, the class is theater, it's incurring the cost of an object identity (something can be new'd, something can hold a stale reference to an instance) without using any of what that identity buys.

Common misconception.
"A smaller file is automatically a healthier file."

Size is a proxy, not the target. A 40 line file that exists purely to satisfy "nothing should be more than 40 lines" pays the full boundary tax, a new edge, new indirection, a name to maintain, a second thing that can drift, while buying nothing back, because nobody asked for a seam there. Meanwhile a genuinely cohesive 400 line file (one linear wizard, one state machine, one component that really does one job end to end) can be far healthier than five 80 line files that only make sense read together. Lesson 8 draws the exact line between "long because tangled" and "long because it's one thing", the short version here is: judge a boundary by what it buys, not by what it shrinks.

Check yourself.

You're about to extract a useVideoPlayback hook from VideoCoachScreen.tsx. What's the one sentence you need to be able to say before you do it?

"I am buying ", filled in with something checkable today: a test you can write against playback logic without mounting the screen, a second screen that also needs playback controls right now, or a concrete reason playback state needs to survive outside this component's lifecycle. If the sentence comes out as "it'll be cleaner," don't extract yet.

Why does converting videoMetadataService from a class to named exports cost almost nothing, while extracting canMarkPhase from the screen is a real trade with real costs?

The class to exports conversion removes a boundary that was never buying anything, no state, no lifecycle, so nothing downstream can be relying on class specific behavior. Extracting canMarkPhase creates a new boundary (an edge, indirection, a name, a second file that can drift) in exchange for a real, checkable benefit: the rule becomes testable without mounting the screen. One is removing dead weight; the other is a genuine, worthwhile purchase, but a purchase all the same.

A teammate says "I split this into three files because it felt cleaner." What's your one follow up question?

"What can you now do that you couldn't before?", asking them to name the specific, checkable benefit (a test, a second caller, a lifecycle constraint) rather than accept "cleaner" as self justifying.

A component is gaining 200 lines a week from three different feature teams landing work in it. Does this lesson say to wait for a concrete benefit before splitting it?

No, the growth rate itself is the concrete signal. Nonlinear growth (each new feature has more existing state and effects to coordinate with) means waiting compounds the eventual cost. The lesson's actual claim is "split on something you can point at," and a chartable growth curve counts just as much as a test you want to write, vibes are still the thing being ruled out, not urgency.

Why does this lesson say early splits should be kept "small and reversible" rather than just "correct"?

Because you often can't know a split is correct until you live with it, and the whole point of this lesson is that the benefit is probable, not certain. A small split (one function, one file) is cheap to undo if the bet doesn't pay off. A large split (a new package, a new public API, a subsystem boundary) is expensive to undo, which means getting it wrong is expensive too, so the size of the bet should track your confidence, not your ambition.

Terms used.

See./dictionary.md for: module boundary, coupling, cohesion, seam, drift.

Going deeper.
L02 naming is the test.md, once you've decided a split is worth its cost, this is how you check whether you actually found a real boundary or just a line range.
L03 one reason to change.md, a concrete technique (reading git history) for checking whether "these two things will drift together" is true, instead of guessing.
L06 extract for a seam.md, the sharpest version of "a real, checkable benefit": a test that needs the extraction to exist.
L07 premature abstraction.md, what happens when you pay the boundary cost for a benefit ("might be reused") that was never real.
L08 god component.md, the long run cost of never paying this tax: how a 1,678 line screen accumulates one locally correct decision at a time.
L09 boundaries under change.md, what to do when a boundary you correctly paid for stops earning its keep.
For the general shape of this cost/benefit tension applied to bigger units of code (services, packages, repos), see././backend architecture tradeoffs/ index.md and././monorepos/ index.md.


Part 6. Naming Is The Test.

Naming Is the Test.
If you cannot name the extracted thing precisely, you have found a line range, not a boundary.

Tier: Novice
Lesson handle: name before you cut

TL;DR.
A good module name is a prediction of contents. If the name is accurate, the boundary is probably real.
usePhaseMarking tells you what's inside before you open the file. utils.ts tells you nothing, that's not an accident, it's a symptom.
The test is cheap and immediate: try to write "this module exists to." If the sentence needs an "and," you haven't found a boundary, you've found a location.
Vague names don't just look bad, they remove the friction that would otherwise stop the module from becoming a dumping ground. A precise name is load bearing, not decorative.
This is not a rule about banning the word "utils." A small, dependency free format.ts full of one line pure functions is fine. The smell is a dumping ground that imports things, that's where responsibilities are laundering through a vague name.
Naming comes before the cut, not after. If you extract first and name second, you'll pressure fit a name onto whatever you already sliced out, and the name will lie.

Intuition.

Think about how you name a variable versus how you name a file. x compiles fine. Nobody reviews x and asks what it's for, because its scope is three lines and its use is obvious from context. But you'd never name a module x, because a module's job is to be understood without reading its contents first, that's the entire point of splitting code into files instead of leaving it as one scroll.

A file name is a contract you're writing with your future self and anyone else who opens the project. usePhaseMarking.ts says: "call this when you need to mark a phase." Open it, and if you find phase marking logic, the contract held. If you also find video thumbnail caching in there, the name lied, and now you have two ways to find out: you read the file (expensive) or you trust the name (which you just learned not to).

utils.ts makes a different promise: "this file will not commit to anything." That's not a smaller promise, it's an anti promise. It's structurally impossible to violate, which is exactly the problem. A module you can't name precisely is a module you can't be wrong about, which means nothing you put in it will ever look out of place. That's not safety. That's the absence of a boundary wearing the shape of one.

What's actually happening.

The naming test isn't a style rule. It's a proxy for a question you can't check directly: does this code share one reason to exist? You can't inspect "reason to exist", it's not a property of the file, it's a property of your understanding of the file. But you can check whether you can produce one accurate sentence describing it. That sentence is downstream of the real property, and it's cheap to generate, which is why it works as a test.

Here's the mechanism in both directions.

When the name is precise, it's doing real work later. Look at a hook from Ben's own SnowboardingExplained codebase:

You didn't have to read this to predict most of it. The name told you: state for phases, functions to mark them. When you go looking for "why did the end timestamp get recorded wrong," you know exactly which 133 lines to open, and, this is the part that matters, you know which lines you don't need to open. That second fact is the actual value. A precise name doesn't just help you find code, it lets you not read everything else.

When the name is vague, it stops doing that work, silently. Now imagine a file called helpers.ts that started as three date formatting functions and, eleven months later, contains a retry wrapper, a phase validation rule, and a network status check. Nobody added the retry wrapper thinking "I am violating this module's purpose", there was no purpose stated to violate. The name never pushed back. That's the mechanism: a vague name isn't inert, it's actively permissive. It removes the one signal, "does this still make sense in this file?", that would have made the fourth addition feel wrong.

This is worth being precise about, because it's counterintuitive: the harm isn't that utils.ts is ugly. The harm is that it's frictionless. Friction is what a good name provides. Every time you go to add something to a well named file and it doesn't fit, that's the file doing its job, it's forcing a decision (new file? different module? does this actually belong somewhere else?) at the moment the decision is cheap, instead of at the moment eleven other things depend on the answer.

The test, run properly, is a sentence completion exercise, not a vibe check. For any module, file, hook, class, function, try to finish:
"This module exists to."

If you can finish it in one clause, you likely have a boundary. If you need an "and," you have (at least) two modules pretending to be one. Try it on Ben's own service layer:
globalCameraManager, "manages the pool of active camera instances and their presets." One clause. Good.
frameExtractionService, "extracts and caches video frames to disk." Borderline, extraction and caching are two verbs, but they're the same responsibility (get me this frame cheaply), so it holds. This is the nuance the naive rule ("no ands allowed") misses; more on that below.
A hypothetical videoUtils.ts, "handles video related utility functions." That's not a clause, that's a category. It names the domain, not the job. That's the tell.

The difference between frameExtractionService's "and" and videoUtils's domain name is worth sitting with, because it's the actual skill here, not the mechanical check. "Extract and cache" is one job described with two verbs because caching is the extraction strategy, you can't describe what the service does without both words, but there's still one coherent thing being described. "Video related utilities" isn't describing a job at all; it's describing a filing category, which is a different kind of noun entirely, and it's the shape that should worry you. A good test for which one you have: does the second verb explain how the first verb is accomplished (extract, by caching), or is it just another thing that happens to touch the same nouns (format a duration, and validate a phase order)? The first is one job. The second is a shelf.

This connects directly to the file you already know is too big. VideoCoachScreen.tsx at 1,678 lines resists a one clause name for the same reason utils.ts deserves one. Try to finish the sentence for it honestly: "This component exists to. manage the camera, mark phases, and drive playback." Three verbs, no shared "how." That sentence is itself the diagnosis, not the line count. A future lesson (L08) covers how to find the actual seams inside a god component; the naming test is how you'd have caught the drift months earlier, back when the file was 400 lines and still had a one clause name that was starting to strain.

It also connects to the class with no state you've already got. videoMetadataService is six pure functions wrapped in a class with no instance fields. As a class, the honest name would be something like "the place where video metadata functions live", which is a location, not a job. As six named exports (parseDuration, extractCodec.), each one gets its own precise, individually testable name, and the module itself just becomes a folder of clauses instead of one blurry one. Wrapping stateless functions in a singleton class is a naming failure at one level up: you named the container, not the contents, because the container didn't need a name at all.

The workflow (copy this).
Before extracting anything, write the candidate name down. Not after you've pulled code out, before. If you can't produce a name you'd be comfortable defending in review, that's information: either the boundary isn't ready, or you haven't found the real edge of it yet.
Complete the sentence: "This module exists to." Say it out loud if that helps you hear the "and." Write it as a one line comment at the top of the new file, it costs nothing and it's the cheapest regression test you'll ever write, because six months from now you can re read that sentence and check if the file still matches it.
If there's an "and," ask whether the two halves change for the same reason. (This is a preview of L03's test, and the two lessons should agree: if commits to both halves cluster together over time, the "and" might be one job described with two verbs, like frameExtractionService. If they move independently, split them now, while it's cheap.)
If you land on a domain word instead of a verb, stop. "Video stuff," "camera helpers," "shared logic", these describe where things live, not what they do. That's the pattern to distrust, independent of file length.
Sit on the name for a minute before committing to the split. Naming pressure is real, you want to unblock yourself and move on. A name you chose under time pressure ("I'll just call it videoStuff.ts for now") calcifies fast, because renaming later requires touching every import, and that friction is exactly what keeps bad names alive. Get it right once, at the cheap moment.
Grep your own codebase for the confession words. utils, helpers, common, shared, misc, not to ban them, but to audit them one at a time with the sentence test.

When this is wrong.

The naming test has a real failure mode, and it's important to name it precisely so you don't over apply the lesson.

Genuinely miscellaneous, dependency free helpers are fine, and forcing them into named categories is worse than leaving them alone. A format.ts with, and doesn't need to justify itself as "one clause", its actual, honest job is "small pure formatting functions with no shared state and no dependencies on the rest of the app." That's a legitimate module identity, and note that it is nameable, the name is just "formatting," which is a real, bounded domain, not an infinite one. The test still passes here; it just passes at a slightly different grain than a hook or a service.

The distinguishing feature isn't the vagueness of the name, it's whether the module has import edges pulling in outside concerns. format.ts importing nothing but the language's standard library is safe precisely because nothing can attach itself to it invisibly; every function in it is independently understandable and independently replaceable. utils.ts that imports the camera manager, the network client, and a validation type from three different features is the actual smell, not because "utils" is a banned word, but because the module has become a place where cross cutting concerns quietly attach themselves without anyone having to justify the attachment. Grep for the word; then look at the imports. The word is a hint, not a verdict.

Don't over rotate into premature precision, either. If you're two hours into exploratory work and you genuinely don't know what a piece of logic will become, forcing a maximally precise name onto it right now can lock in the wrong shape. scratch.ts for throwaway spike code is an honest name, it says "this is not load bearing yet," which is itself information. The failure mode this lesson targets is a vague name on code that has already become load bearing, six other files import it, it's been touched in a dozen commits, and it still can't be described in one sentence. Naming is the test for boundaries that are meant to last, not for scaffolding you expect to throw away.

Produce the artifact.

Pick one real file from or anywhere else in your codebase named utils, helpers, common, or shared (or anything you privately know is a dumping ground even if the name doesn't confess it). For that file:
List every export.
For each export, write the one clause it actually does.
Group exports whose clauses share a verb or a "how." Those groups are candidate modules.
For each group, write the file's new name and its one sentence purpose as a comment at the top.
If a group has only one honest description, "pure formatting, no dependencies", leave it. You don't owe every file a narrow name; you owe every file an honest one.

You don't have to execute the split today (that tradeoff is L01's territory). The artifact here is the list of names and sentences, that alone will tell you which parts of the file are one thing wearing a vague label, and which parts are correctly, boringly miscellaneous.

Three exits from the same vague file, only one of them is "leave it alone."

Pitfalls.
Naming the container instead of the contents. VideoServiceManager sounds like a name but describes nothing, "manager" and "service" are structural words, not job words. If your name would survive being attached to a completely different set of responsibilities, it isn't doing any work.
Choosing a name that's accurate today but generic enough to absorb tomorrow's unrelated addition. videoHelpers.ts is honest about containing video adjacent code, which is exactly why it will happily accept the fourteenth unrelated video adjacent function. Precision, not honesty, is what keeps a module full.
Treating the sentence test as a one time gate instead of a standing check. A module named accurately at creation can still drift; the sentence needs to be re asked periodically, not just at the moment of extraction. (L09 covers what erosion looks like once it's underway.)
Punishing "and" mechanically without asking whether it's one verb explained two ways. extractAndCacheFrame is fine; validateAndUploadAndNotify is not. Count concerns, not conjunctions.
Renaming for its own sake. If a file already has a precise name and does exactly what the name says, don't rename it because a fancier name occurred to you. The test is a diagnostic for suspected drift, not a mandate to keep renaming things that are fine.

Common misconception.
"If I can't think of a good name, I'll just call it something generic for now and rename it later once the shape is clearer."

This sounds reasonable and is almost always false in practice, for a mechanical reason: renaming later requires you to notice that the shape has become clear, and the generic name is precisely what prevents that noticing. A file called videoUtils.ts gives you no signal when it crosses from "genuinely miscellaneous" into "should be four files." A file called frameCache.ts gives you an immediate, uncomfortable signal the moment you add something that isn't about frame caching, because now the name is visibly wrong, and visibly wrong names get fixed. Precision isn't the reward for having figured out the shape. Precision is how you figure out the shape, because it's the thing that generates friction when you're wrong.

Check yourself.

You've extracted a hook called useCameraAndPhaseState. Is the name telling you something?

Yes, the "And" in the identifier is the same signal as the "and" in the sentence test, just already baked into the name instead of hidden behind a vague one. This hook is very likely two hooks (camera lifecycle, phase state) that happen to be used by the same screen. That doesn't mean split immediately, check whether they change together (L03), but the name has already done its job by making the seam visible instead of hiding it inside utils.ts.

Is format.ts with a dozen pure, dependency free formatting functions a violation of this lesson?

No. The test isn't "ban miscellaneous," it's "can you be honest about what this is, and does the honesty stay cheap." A dependency free formatting module is honestly miscellaneous and imports nothing that lets outside concerns attach to it silently. The dumping ground smell requires both vagueness and import edges reaching into unrelated parts of the app.

Why does videoMetadataService as a class fail the naming test even though "video metadata service" sounds specific?

Because the six functions inside it don't share a "how," only a domain, they're six unrelated facts you can learn about a video, wrapped in one container because they're all "about video metadata." That's a category name, the same failure mode as videoUtils.ts, just with a fancier vocabulary. Splitting it into six named exports doesn't lose anything, because there was no shared instance state making them one thing to begin with, see L01 for the actual before/after.

You inherited a file called with 40 exports and can't write one sentence for it. What's the first move, split it today?

No, the first move is the artifact exercise: list every export, write its one clause, and let the clauses cluster themselves before you touch any code. Splitting on a hunch produces boundaries as arbitrary as the dumping ground you're escaping. The list tells you the real groups; only then do L04 (what shape does each group take) and L06 (is there a seam worth extracting for) tell you what to actually do with them.

A teammate argues your new phaseValidation.ts should be merged into the existing utils.ts "to keep things consolidated." What's the actual tradeoff being proposed?

They're proposing to trade a nameable module for a smaller file count. phaseValidation.ts currently answers "this module exists to " in one clause; merged into utils.ts, it stops being separately nameable and starts being subject to the same drift every other tenant of that file experienced. File count is not a real cost the way an unnameable module is, see L01 on what a boundary actually costs.

Terms used.

See./dictionary.md for definitions of: module boundary, seam, cohesion, colocation.

Going deeper.
L01, A Boundary Is Not Free: the cost side of the ledger this lesson's benefit side plugs into.
L03, One Reason to Change: the historical version of this same test, instead of asking "can I name it," ask "do its commits share a cause."
L04, The Four Shapes: once a module is nameable, its name usually reveals which of the four shapes it is.
L07, Premature Abstraction: what happens when a vague, generically named shared module acquires a second, unrelated consumer././refactoring/ index.md: naming is one of the cheapest refactoring moves that exists, renaming toward precision is often the whole fix././code review/ index.md: "what would you call this file" is a fast, low conflict review question that surfaces boundary problems without arguing about line counts.


Part 7. One Reason To Change.

One Reason to Change.
The boundary that matters isn't the one that looks clean today, it's the one your commit history already drew for you.

Tier: Novice
Lesson handle:

TL;DR.
Single responsibility is usually taught as a property of code you're looking at. Used operationally, it's a property of code you're changing, classify commits by why, not by what they touched.
"Changes together" is a better boundary signal than "looks similar," because it's a claim about the future, and the future is what a boundary is for.
Two things that look unrelated in a diff (a cache and a retry policy) can still be the same responsibility if every real change moves both. Two things that look identical in a diff can still be different responsibilities if they change for unrelated reasons.
The tell for a fictional boundary is the coordinated edit: you touch file A, and you always, without exception, also open file B.
The tell for a missing boundary is scroll fatigue with a twist: you don't mind scrolling past code that's doing one job, but you mind scrolling past a thousand lines of three unrelated jobs to find the ten that matter today.
This technique needs history to work. A file with six commits has no pattern yet, applying it there manufactures a boundary that isn't real, it's a coincidence with a straight face.

Intuition.

Imagine two coworkers who sit at different desks but somehow always end up in the same meetings, editing the same document, blocked on the same decision. On paper they have different job titles. In practice, they're one role split across two chairs for reasons nobody remembers. You wouldn't figure that out by reading their job descriptions, you'd figure it out by watching their calendars for a month.

Files are the same. Reading a file tells you what it contains right now. It doesn't tell you what pulls on it. The commit log does, it's a transcript of every time someone had a reason to open this file, and the reason is more informative than the diff. Two functions that look nothing alike but always get edited in the same commit are the two coworkers who are secretly one role. Two functions that look identical but get edited by completely different people for completely different reasons are two roles that happen to be wearing the same clothes.

What's actually happening.

"Single responsibility" is famously hard to apply because "responsibility" is vague at the moment you're staring at a file wondering if it's too big. The Beyoncé formulation that's actually usable is: a module should have one reason to change. That's still abstract until you notice it's an empirical claim, not a design opinion, and empirical claims have evidence. The evidence is.

The bucketing exercise.

Take a file's commit history and, instead of reading diffs for what changed, read commit messages and diff context for why. Then bucket. A real example from your own service layer, poseAnalysisService.ts, makes the contrast concrete. Suppose its last dozen commits break down like this:

Bucketed by why, this is two reasons: caching (1, 2, 5, 7) and retry/backoff (3, 4, 6, 8). By line count or by "does it touch the same file," it's one thing. By reason to change, it's two independent concerns that happen to cohabit, and if you separated them into poseResultCache.ts and withBackoff.ts, each commit above would touch exactly one file instead of one shared one.

Here's the twist, and it's the actual point of this lesson: that does not automatically mean you should split them. Go re read those eight commits once more, this time asking not "what changed" but "did the same underlying design decision drive both halves." Commits 3, 4, 6, 8 are all instances of "how aggressively do we retry a flaky model call", a policy question. Commits 1, 2, 5, 7 are all instances of "how long do we trust a cached result before recomputing", a different policy question. These are two independently tunable knobs. If your bucketing stopped at "eight commits, two topics, therefore two files," you'd be reasoning about topics, which is L02's naming test, not this lesson's test. This lesson's test is stricter: do the two topics move independently? Nobody, across those eight commits, changed the cache eviction logic because they changed the backoff jitter. Every commit was purely one or purely the other. That's the actual signal that they're separable, not that they're topically distinct (they were always topically distinct, since the day the file was created), but that history recorded twelve months of them never once forcing a coordinated edit on each other.

Compare that to what poseAnalysisService.ts actually contains alongside the cache and the backoff: the disk backed cache aside pattern wraps the retrying model call. The reason those two things live in the same file in your real code isn't laziness, it's that the caller doesn't want to know about either. should mean "give me the pose, retrying and caching as needed," and a caller reaching in to configure backoff without touching the cache key strategy would be reaching past the actual interface the module offers. That's a case where two things that look like different responsibilities by topic are one responsibility by contract: "reliably produce a cached pose result." The commit history test doesn't contradict this, it would show the same pattern of independent commits, because backoff tuning and cache tuning genuinely are independent axes of the same knob, both privately serving one public promise.

So the exercise isn't "count commits per file," it's:
Read the last 20 commits touching the file.
Write one clause per commit: the reason, not the diff (, not ).
Group identical or closely related clauses.
For each pair of groups, ask: did any single commit span both groups? A commit that reworks retry logic and changes what gets cached, in one changeset, for one reason, is evidence the groups are coupled at the reason level, not just adjacent in the file.
If groups never co occur in a single commit's reason, they're candidates for separation, but only after you also check whether they're two knobs on one public contract (see above) or genuinely two contracts.

The coordinated edit tell (fictional boundary).

The inverse pattern is just as diagnostic and appears at the file pair level instead of the intra file level. Run on two files you already split apart, say a hook and the type file it imports from, and look for how often a commit touches both. If the answer is "almost always," you have paid the cost of a boundary (an import edge, a name to keep synced, a second file to open) and received none of the benefit (independent evolution), because the two files never actually evolve independently. This is the state L01 warns is possible: a split that is pure overhead. The fix there isn't a redesign, it's often just: merge them back, because the boundary was never load bearing. L09 covers this failure mode from the "boundaries erode" angle; this lesson gives you the diagnostic you'd use to catch it early, while it's still cheap to undo.

The missing boundary tell (scroll fatigue with a reason attached).

Everyone has scrolled a long file and felt friction. The naive read of that friction is "this file is too long, split it." The useful read is narrower: the friction is a symptom only when what you're scrolling past has a different reason to change than what you came for. VideoCoachScreen.tsx is 1,678 lines; if you run this same commit bucketing exercise against it, you won't find "camera setup" and "camera teardown" as separate reasons, those are one reason (camera lifecycle) told in two halves, and that's fine, that's cohesion, not a smell. What you will find, doing the actual exercise, is commits about phase marking logic (when is the user allowed to mark a rep, what state does that require), commits about playback controls (scrubbing, speed, frame stepping), and commits about camera lifecycle (permissions, orientation, teardown on unmount), three groups that essentially never co occur in a single commit, because a bug in playback scrubbing has nothing to do with camera permissions, and a change to phase marking rules has nothing to do with playback speed. That's the pattern this lesson is built to catch: not "long file," but "three reasons to change, sharing one address."

You already know how to act on that finding for two of the three groups, usePhaseMarking.ts and useContextCollection.ts exist in your codebase today, at 133 and 132 lines, because at some point you extracted exactly this kind of independently moving concern into its own hook. The screen itself hasn't caught up on the camera lifecycle and playback groups yet. That's not a contradiction; it's the same judgment applied inconsistently across one file instead of missing entirely. L08 is the lesson for actually doing that extraction on a file this size; this lesson is how you'd justify, with evidence instead of a length threshold, which three pieces to cut along.

Why "changes together" beats "looks similar".

L02 teaches you to name a candidate module before cutting it, and a vague name is a smell. This lesson teaches you a different, complementary smell test: two pieces of code can have great, precise, unrelated sounding names and still belong together, and two pieces of code can have suspiciously matching names and still not belong together. Naming is a snapshot; it tells you what the code is right now, described honestly. Commit history is a projection; it tells you what the code has done over time, which is your best available evidence for what it will keep doing. A boundary decision is inherently a bet about the future, "these two things will need to change independently", and a projection beats a snapshot for predicting a trajectory. That's the entire argument for preferring "changes together" over "looks similar" when the two disagree.

Bucketing commits by reason, not by file, groups that never co occur are the candidate seam.

The workflow (copy this).
Pick the file you suspect has a boundary problem, too big, too tangled, or you're just not sure a split someone already made is earning its cost.
Pull real history, not the file as it exists today: ( survives renames; gives you the diff context, which you need because commit messages alone are often too terse to bucket accurately).
Read the last 15 20 commits. Fewer than that and you're pattern matching on noise (see "When this is wrong" below). For each one, write a single clause capturing why, inferred from the message plus a skim of the diff, not what lines moved.
Group the clauses. You're looking for natural clusters, three to five is typical for a screen sized file. Don't force a predetermined number of groups; if everything really is one reason, that's a valid outcome and it means the file is fine as is.
Check for cross group commits. For each pair of groups, did any single commit's reason span both? If a commit's stated purpose required touching both groups' code, that's evidence of coupling at the reason level, treat that pair as one group, not two, no matter how different they look on the page.
For groups that never cross, sketch the seam, literally write the interface the extracted piece would need: what does it take as input, what does it hand back, does it need anything from React (see L04's two questions: does it render, does it outlive the component). If you can't write that interface in a sentence or two, you haven't found a seam yet, you've found a topic, go back to L02.
Weigh the split against L01's costs before executing it. History gives you strong evidence that two things are independent; it doesn't waive the fact that a split still costs an import edge, a name to maintain, and a decision about what's public. Independent by history is necessary, not sufficient.

When this is wrong.

This technique needs a track record to read, and a young file doesn't have one. A component with six commits, three of them from initial scaffolding, one from a typo fix, two from a design tweak, has no discoverable "reason" pattern, because six data points from the first two weeks of a file's life mostly reflect "someone was still figuring out what this file is," not a stable shape. Bucketing six commits and finding "two groups" is very likely to be an artifact of small numbers, not a real seam, you'll have invented a boundary from noise and then defended it with a chart that looks like evidence.

The failure mode compounds if you let it become a habit: history driven splitting, applied too early or too eagerly, invents seams because any sufficiently small sample of commits looks bucketable if you want it to. The fix isn't "never use history," it's "know the minimum sample size that makes the exercise honest." Fifteen to twenty commits, spread over enough time that the file has stopped being actively designed and started being actively used, is a reasonable floor. Below that, prefer L02's naming test and L04's shape questions, they don't need a history at all, because they reason from the code's current job, not its past.

There's a second, subtler version of this same failure: retrofitting history onto a narrative you already believe. If you've decided VideoCoachScreen.tsx needs to split into three pieces before you look at the log, you will find three groups in the commits, because human pattern matching is very good at finding three groups in anything. Treat the bucketing exercise as falsification, not confirmation, actively look for a cross group commit that would collapse your hypothesized split, the way you looked for the cache/backoff coupling above and didn't find it. If you don't look for the disconfirming commit, the exercise isn't evidence, it's a formality wearing evidence's clothes.

Produce the artifact.

Run the exercise for real, on your own history, right now:

Read it and produce a short table, this is the artifact, three minutes of work, not a proposal to act on yet:

Then answer one question in a sentence: did any commit above require touching two buckets in one changeset? If your answer is "no, not once in twenty commits," you have real evidence, not a hunch, for exactly which three pieces L08 should pull out of that screen, and in what order (pull the bucket with the most commits and the fewest cross references first; it's both the highest value and the lowest risk extraction).

Pitfalls.
Bucketing by file touched instead of by reason. "These two commits both touched VideoCoachScreen.tsx" is not a bucket, it's the starting fact. The bucket is why each commit touched it.
Using commit messages alone when they're bad commit messages. tells you nothing; you have to open the diff. Don't let sparse history data produce false confidence, a vague message is a reason to look harder, not to guess.
Treating "different files touched in one commit" as automatically bad. A commit that touches a screen and its extracted hook together, because the hook's contract changed and the screen had to update its call site, is normal and healthy. The tell is a commit that touches two files because the logic itself is entangled, not because one is a thin, expected consumer of the other's interface.
Confusing "changes at the same time" with "changes for the same reason." Two files both edited in a big refactor commit that touched half the codebase isn't evidence they're coupled, it's evidence someone did a mechanical rename. Read for causal reason, not temporal coincidence.
Stopping at "found two groups" without sketching the interface. Finding two reason groups tells you a split might be justified; it doesn't tell you the split is cheap or clean. Do step 6 before you commit to the extraction.

Common misconception.
"If a file has commits about several different topics, it's doing several different things and must be split."

Not necessarily. poseAnalysisService.ts's cache aside and backoff retry commits look like different topics and are independently tunable, but they serve one public contract (getPoseForFrame), and a caller shouldn't need to know either implementation detail exists. Topic diversity inside a file is not automatically a violation of "one reason to change" if the file's one reason is "provide this one dependable operation," and the internal topics are just the knobs that operation needs. The test isn't "how many topics," it's "do any commits treat these topics as one decision", check for the cross group commit, not just the group count.
"If a file has very few commits touching it, it must be a well designed, stable module."

Also not necessarily, it might just be new, or unused. Four of your screens are unreachable from App.tsx; their commit histories would look extremely quiet, and quiet because dead reads identically to quiet because well designed until you check whether anything actually calls the file. History tells you how a module has been used, not whether it should be. L09 has more on modules that outlived their callers.

Check yourself.

You bucket a file's last 20 commits and get exactly one group. What does that tell you, and what should you NOT conclude from it?

It tells you the file has had one reason to change over its recent history, decent evidence it's cohesive and doesn't need splitting on these grounds. It does not tell you the file is short, well named, or free of other problems (see L02, L04), "one reason to change" is one axis of health, not the whole rubric.

Two functions in the same file have nothing in common by name or type signature, but every one of the last 12 commits that touched either one touched both. What do you do?

Treat them as one responsibility regardless of surface appearance, and don't split them on the basis of "they look unrelated", that's the naming/looks test from L02, and this lesson's evidence (co occurring commits) outranks it here. If you're tempted to split anyway for readability, that's a legitimate but separate argument, and you should make it explicitly rather than dressing it up as a responsibility violation.

A teammate proposes splitting a 4 month old file into three modules based on a commit history bucketing exercise with 8 total commits. What's your pushback?

Eight commits is below the floor where this technique produces signal rather than noise, ask for either more history (wait, or look further back if the file predates a rename) or switch to L02's naming test and L04's shape questions, which don't require a track record.

Why does this lesson prefer "changes together" over "looks similar" as a boundary signal, in one sentence?

Because a boundary is a bet about the future, and change history is a projection of the future while surface similarity is only a snapshot of the present.

You find that frameExtractionService and poseAnalysisService share the same cache aside pattern structurally, but their commit histories never show a single commit touching both files for one stated reason. Does the shared pattern argue for merging them?

No, shared pattern without shared reason to change is exactly the situation L07 (Premature Abstraction) warns about: extracting a common base class here would create a module serving two independently evolving masters. The commit history test and the premature abstraction test agree here, which is itself useful confirmation: two different lenses landing on the same answer.

Terms used.

See./dictionary.md for definitions of: responsibility, seam, coupling, cohesion, coordinated edit.

Going deeper.
L01 cost of a boundary.md, why a split isn't free even when history says it's justified.
L02 naming is the test.md, the complementary present tense test: can you name the seam.
L04 four shapes.md, once you've found a seam, what shape does the extracted piece take.
L07 premature abstraction.md, the mirror image mistake: merging on shared pattern without shared reason.
L08 god component.md, applying this exercise at screen component scale, with a worked graph of VideoCoachScreen.tsx.
L09 boundaries under change.md, what it looks like when a once real boundary stops being one, and how to notice././refactoring/ index.md, general technique for restructuring code once you've decided where the seams are././reading codebases/ index.md, more on using version history as a primary source when studying unfamiliar code.


Part 8. Four Shapes.

The Four Shapes.
A module has one of four shapes, hook, component, screen, or service, and you get the shape from two questions, not from taste.

Tier: Intermediate
Lesson handle:

TL;DR.
Every unit of frontend code answers two questions: does it render, and does it outlive the component that created it. The four combinations are hook, component, screen, and service, there is no fifth shape hiding in your codebase.
The shape decision is not a style choice made after the logic is written, it is the architecture decision. Get it wrong and the symptom shows up later as a bug, not as an aesthetic complaint.
Your folder already proves you can do this: globalCameraManager, voice, frameExtractionService, poseAnalysisService, and videoMetadataService are four different answers to "does this outlive the component," chosen correctly each time.
VideoCoachScreen.tsx at 1,678 lines is the same skill applied nowhere, camera lifecycle (service shaped), phase marking (hook shaped, and you've already extracted it once), and playback UI (component shaped) are all living in one file answering "screen" by default.
PlaybackEngine.ts is the model case for the opposite mistake, the temptation to make everything a hook. A 60Hz playback loop is hostile to React's render cycle, so it lives outside React entirely, with its own event union and its own imperative API.
The two questions don't dissolve every ambiguity. Providers, HOCs, and platform bridges genuinely straddle shapes, and that's fine, the framework has seams too.

Intuition.

Think of the four shapes as four different answers to "where does this thing keep living, and does it have a face."

A hook is a brain with no body, pure computation and state, wired into React's lifecycle, but it renders nothing itself. A component is a body with no long term memory of its own, it renders, it might hold a useState for a dropdown being open, but if you swap out its parent it doesn't care and doesn't survive. A screen is a room, not a person, it doesn't do original thinking, it just puts the furniture (components) in the right place and calls out to the hallway (navigation) and the utility closet (data fetching). A service is the utility company, it exists whether or not anyone's home, it has its own state that nobody's render cycle owns, and if the building burns down and comes back, it's still running.

You already model this instinct correctly for four different utilities in. The lesson isn't "learn a new instinct", it's "notice that the instinct exists and turn it on for components too."

What's actually happening.

The two questions.

Question 1: Does it render?
If a module returns JSX, it's UI shaped, component or screen. If it returns data, functions, or nothing, it's logic shaped, hook or service.

Question 2: Does it outlive the component that created it?
If its state resets when the component unmounts, it lives inside React's tree, hook or component. If its state persists across mounts/unmounts, navigation, or the App's entire component tree getting torn down and rebuilt, it lives outside React's tree, service (or the module outside React pattern PlaybackEngine.ts uses).

Screen is the odd one, it renders, and its state is usually scoped to the component, but its defining trait isn't lifetime, it's composition: it's the thing navigation points at, and its job is assembling other shapes rather than owning novel logic. That's why it gets a fourth box instead of falling cleanly into "component."

Case 1: Hook, logic without UI, scoped to component lifetime.

usePhaseMarking.ts (133 lines) and useContextCollection.ts (132 lines) are textbook hooks. They don't render. Their state, whatever "phase marking is in progress" or "we're collecting context" means internally, resets the moment the owning component unmounts, and that's correct: nobody needs "was I marking a phase" to survive navigating away from the coaching screen.

The test for "should this be a hook" is not "does it use useState", services can wrap state too. It's "should this state die when the component that owns it goes away." If yes, hook.

Case 2: Component, UI without logic.

A component's job is to answer "what does this look like given these props," and nothing else. The pathological failure mode here is subtle because it looks virtuous: a component with zero props. If a "component" takes no props and no children, it isn't rendering a variable thing, it's a fixed fragment of JSX that happens to live in its own file, and it usually means presentation and data fetching got welded together instead of split.

Neither version is "wrong" in isolation, plenty of real components read from a store directly and that's a legitimate pattern. The tell isn't the store read, it's that the first version can't be unit tested with a plain prop, can't be reused with a different phase list, and can't be understood without knowing what usePhaseStore does. Pushing the data fetch up one level and leaving the component pure is usually the more testable shape, and it's testable for the reason L06 explains: pure props are a second caller you get for free.

Case 3: Screen, data + navigation + composition.

A screen's job is to be the thing your router points at. It fetches or receives the data the page needs, it wires up navigation, and it composes components and hooks into a layout. It should not contain novel business logic, if you find a validation rule or a state machine living directly in a screen's body, that's logic that hasn't been given a hook yet.

VideoCoachScreen.tsx is 1,678 lines because it's carrying logic that belongs to two other shapes, disguised as "screen work" because it's all technically composition if you squint:

Only the last block is doing a screen's actual job. The other two are hook and service shaped logic that never got asked "does this outlive the component" and defaulted to "lives in the screen" because that was the file already open. L08 covers how to find and cut these seams in a file this size; this lesson is about recognizing the shape mismatch that produces them in the first place.

Case 4: Service, stateful, outlives React entirely.

Your six services in are four genuinely different mechanisms unified by one property: none of them care whether a component is mounted.
globalCameraManager, a Map based registry with animated presets. The camera hardware doesn't get released just because a screen unmounted; it's a shared resource with its own acquire/release lifecycle.
voice, pub/sub with an unsubscribe closure. Voice events can arrive whether or not anything is currently listening; components subscribe and unsubscribe, but the event source lives independently.
frameExtractionService / poseAnalysisService, cache aside with on disk backing, the latter adding exponential backoff retry. Extracted frames and pose results are worth keeping around after the screen that requested them is gone, that's the entire argument for a cache.
videoMetadataService, this one's instructive because it's a miscalibrated service: six pure functions with no instance state, wrapped in a singleton class for no reason. It answers "no" to "does it outlive a component" as clearly as "no" to "does it render", it's not actually service shaped, it's a module of functions that happens to sit in the services folder. (L01 covers converting it to named exports; the point here is just recognizing that "lives in " and "is service shaped" are not the same claim.)

PlaybackEngine.ts (1,086 lines, ) is the shape taken to its logical extreme: it's not in, it's not a singleton, but it answers the two questions the same way. It renders nothing, it drives a element and emits events, it doesn't return JSX. And its update loop runs on requestAnimationFrame at up to 60Hz, which needs to survive far more than one component's lifetime, it needs to survive React not being in the loop at all for each tick, because asking React to re render 60 times a second to update a scrubber position is asking the wrong tool to do the job.

A thin hook (usePlaybackEngine) subscribes a component to this engine's events and unsubscribes on unmount, the hook is component lifetime scoped, the engine is not, and that split is the whole lesson in one file. If the engine's state lived in a useState inside a component, every tick would trigger a re render of everything downstream of that state, which is the performance failure mode "does it outlive the component" is actually protecting you from, the second order cost of getting this wrong isn't philosophical, it's dropped frames.

Two yes/no questions produce all four shapes, screen is the composition role, not a lifetime answer.

Pathologies of getting the shape wrong.
Untestable logic, business rules living inside a screen or component body can only be tested by rendering the whole tree and simulating interaction, when they wanted to be a hook or a plain function all along.
State that resets on navigation, a value that should be a service (in progress upload, active recording, cross screen selection) gets put in useState on a screen, and it evaporates the moment the user backs out and back in.
Un resettable global singletons, the inverse mistake: something that's really scoped to one flow (a wizard's current step, a form's draft state) gets put in a service, and now it doesn't reset when it should, so the second time through the flow starts polluted by the first.
A "component" that takes zero props, covered above; it's a data fetch and a render fused together, hiding a hook that wants to exist.

The workflow (copy this).
For the module you're about to write (or the tangle you're staring at), ask Question 1: does it return JSX? If no, skip to step 3.
If it renders and it's the thing navigation points at, or its main job is arranging other pieces rather than owning logic, it's a screen. If it renders and its job is "given these inputs, look like this", it's a component.
If it doesn't render, ask Question 2: if the owning component unmounted right now, should this state/behavior still exist? If no, hook. If yes, service (or a standalone class/module outside React, for PlaybackEngine style cases where render cycle timing itself is the problem).
Say the shape out loud before writing the file: "this is a hook because it holds phase marking state that shouldn't survive leaving the screen." If you can't finish that sentence, you don't know the shape yet, don't write the file.
When refactoring an existing tangle (like a screen doing four jobs), tag each chunk of logic with its shape before moving anything. Moving code and deciding its shape in the same step is how you get a hook with a screen's responsibilities.

When this is wrong.

The two questions assume a clean binary, and real frontend code has three categories of module that legitimately straddle them:
Providers render (they wrap children in JSX) but their entire purpose is holding state that outlives any single consuming component, a provider answers "yes" to both render and outlive, which isn't one of the four boxes. Treat a provider as its own fifth pattern: component shaped on the outside, service shaped on the inside, and don't force it into "screen" just because it's not a hook.
HOCs (higher order components) are functions that take a component and return a component, they don't fit "does it render" cleanly because they render conditionally on their argument. Judge the wrapped behavior, not the wrapper: a HOC that injects auth state is doing service consumption work wearing a component's clothing.
Platform bridges (a native module wrapper, a WebSocket manager that also exposes a React context) are services that deliberately expose a thin component or hook face for ergonomics. globalCameraManager half qualifies here, it's unambiguously a service, but if it grew a wrapper for context injection, that wrapper would be the straddling part, not the manager itself.

And there's a case where asking the two questions at all is overhead: a 12 line useToggle sitting in a 90 line screen. Yes, it's hook shaped by the letter of the rule, it holds boolean state that resets with the screen. But extracting it into its own file adds an import, a name to keep accurate, and a context switch to read it, for logic that fits in three lines inline. The shape questions are for deciding what kind of module to write when you're already writing a module, they're not a mandate to extract everything that technically qualifies. L01 is the fuller argument for why the split itself needs to earn its cost before the shape decision even matters.

Produce the artifact.

Open VideoCoachScreen.tsx. Don't move any code yet, just annotate. Scroll through and, next to each logical block (each useState/useEffect pair, each inline function), write a one word margin comment: hook, component, service, or screen. You will likely find:
Camera acquire/release effects tagged service (they answer to globalCameraManager, or should).
Phase marking state and its validation function tagged hook (this one you've already extracted once as usePhaseMarking, check whether the screen still has a duplicate or partial copy of that logic sitting alongside the extracted hook, which is a common half finished migration state).
The actual JSX return and its direct children tagged screen.
Any inline fragment defined as a local function with no props tagged component, and note it as a candidate for promotion to its own file, or for gaining the props it's currently missing.

You don't have to extract anything from this pass. The artifact is the annotated map, it's the input L08 needs to do the actual split in order.

Pitfalls.
Treating "uses useState" as the hook test. Services use state too (a Map of active cameras is state). The test is lifetime, not syntax.
Treating "returns JSX" as disqualifying it from holding logic. Screens are allowed to hold some local state (is this modal open), the disqualifying thing is logic that would still make sense with a different screen wrapped around it, which is a sign it wants to be a hook.
Extracting a hook that takes five unrelated pieces of screen state as arguments. If a "hook" needs videoId, cameraReady, activePhase, userId, and mode to function, it isn't a cleanly hook shaped unit, it's screen logic that got moved without being simplified. L09 names this exact symptom.
Assuming shape is permanent. A hook can outgrow component lifetime and need to become a service (a "current recording" that should survive a screen navigation you didn't anticipate at first). That's not a design failure, it's new information.

Common misconception.
"Hooks are for logic, components are for UI, so if I have both, I should just always use a hook for the logic part and never let a component hold any state."

This overcorrects. A component holding useState for whether its own dropdown is open is not secretly hook logic, it's the component's own presentational state, and pulling it into a hook (useDropdownState) for a single consumer is the premature abstraction L07 warns about. The shape questions exist to catch logic that's misplaced by lifetime, not to ban components from ever calling useState.
"A service is just a class with at the bottom, if I use that pattern, I've made a service."

videoMetadataService disproves this from inside your own codebase: it's the singleton pattern with none of the property (independent lifetime) that pattern exists to provide. The pattern is not the shape. The shape is the answer to the two questions; the pattern is just one way to implement the "service" answer, and it's the wrong implementation when the answer to "does it outlive a component" was actually no all along.

Check yourself.

Your screen has a useState holding a list of items fetched on mount, and a useEffect that refetches when a filter prop changes. Is any of that logic misplaced, or is this correctly screen shaped?

This is correctly screen shaped as long as the fetch and filter logic itself is a single, non reusable concern. If a second screen needs the same fetch and filter behavior, or if the filtering logic grows real rules (not just "call the API with this param"), it's a signal to extract a useFilteredList style hook, not because the current file is wrong, but because a second caller has appeared. See L06.

Why can't PlaybackEngine.ts's core loop just be a useEffect with requestAnimationFrame inside a hook?

It could be, plenty of RAF loops live inside hooks and that's fine at lower frequencies or shorter lifetimes. The reason this one specifically doesn't is that its events need to reach multiple independent consumers (scrubber position, buffered range indicator, a mini map thumbnail) without forcing all of them to re render on every 60Hz tick, and because the engine's play/pause/seek state needs to survive the owning component being torn down and remounted (route change, error boundary reset) without losing playback position. A hook resets with its component; this engine is a resource the component borrows, not one it owns.

You find a component in frameExtractionService's call sites that takes no props and internally calls using a value from a global store. Is this a violation of "component," and if so, what shape is it actually?

It's a shape mismatch, not necessarily a bug. It's doing two jobs, fetching (service consumption, which is data shaped logic) and rendering (component shaped). The fix isn't automatically "add a prop", sometimes the right move is extracting a small hook (useCurrentFrame) that owns the store read and the service call, leaving the component itself taking a frame prop and rendering it. That gives you a hook, a component, and a composition point, instead of one module doing all three jobs at once.

Is usePhaseMarking correctly a hook, or should its validation logic (canMarkPhase) be pulled out further?

usePhaseMarking is correctly a hook, its state resets appropriately with the screen. Whether canMarkPhase should be pulled out of the hook into a standalone pure function is a separate, smaller decision, and it's the subject of L06: pull it out only when you want a second caller (a test, or a second screen) for the rule in isolation, not because "pure functions belong in their own file" as a blanket policy.

A provider component wraps the whole app, holds useState for the current user session, and never unmounts in practice. Hook, component, service, or something else?

Something else, providers are named explicitly in "When this is wrong" as a fifth pattern. It renders (it wraps children), which makes "hook" wrong, but its state genuinely outlives any component below it in the tree, which makes plain "component" incomplete too. Call it what it is: a service wearing a component's interface for React's sake, and judge the state management half by service standards (does it need to be a singleton, does it reset correctly on logout) rather than component standards.

Terms used.

See./dictionary.md for definitions of: hook, component, screen, service, singleton, pub/sub, cache aside, rAF loop, HOC, provider.

Going deeper.
L01, A Boundary Is Not Free, before you commit to any shape, confirm the split itself is worth its ongoing cost.
L06, Extract for a Seam, the test driven case for pulling logic out of a screen into its own hook or pure function.
L07, Premature Abstraction, why a single consumer "service" or "shared hook" is often worse than leaving the logic where it is.
L08, The God Component, the systematic method for splitting a 1,678 line screen once you've tagged its shapes.
L09, Boundaries Under Change, what it looks like when a shape decision that was right on day one stops being right././react/ index.md, for the render cycle mechanics behind why PlaybackEngine.ts needed to live outside React././frontend architecture tradeoffs/ index.md, for how shape decisions compound into a codebase's overall architecture.


Part 9. Colocation.

Colocation.
Files that change together should live together, layer folders optimize for a question nobody asks, feature folders optimize for the question every change actually starts with.

Tier: Intermediate
Lesson handle: List every file you'd need to open to change one feature. If they're scattered across four top level directories, that's not a filesystem accident, it's the codebase telling you where the seam should have been.

TL;DR.
Layer folders (, ) group files by what they are. Feature folders group files by what they're for. Almost every real change is scoped to a feature, not a layer, so feature folders answer the question you actually ask.
Colocation isn't about tidiness. It's a diagnostic: when related files sit next to each other, the imports that reach outside the folder are visible at a glance, and they're the ones worth interrogating.
A barrel file (index.ts re exporting a folder's public surface) only earns its keep once colocation has already happened, it's the folder's promise about what the rest of the app is allowed to depend on.
This lesson is not "reorganize your repo." It's a way to read a codebase's current structure and notice when the layout is lying about how the code actually moves.
Colocation has a real cost: reorganizing mid project burns a day, produces a diff that touches every file without changing behavior, and merge conflicts with every open branch. Sometimes the answer is "leave it, but stop making it worse."
The layer/feature split isn't binary, some things (a design system, an HTTP client, a logger) are correctly layered forever, because the layer is the reusable unit, not an artifact of how the app happened to grow.

Intuition.

Imagine two ways to organize a toolbox. One puts every screwdriver in one drawer, every wrench in another, every drill bit in a third, organized by what the tool is. The other keeps "everything for fixing the deck" in one bin: the right screwdriver, the right wrench, the right screws, the sealant. Organized by what you're doing.

The screwdriver drawer is genuinely satisfying to look at. It also means that fixing the deck requires four trips across the garage, and putting things away wrong (a wrench in the screwdriver drawer) is easy and invisible until the next project goes looking for it.

Codebases work the same way., is the screwdriver drawer instinct: it looks organized because same shaped things are near each other. But nobody opens a repo and thinks "show me all the hooks." They think "I need to change how phase marking works", and that question cuts straight across the drawers.

This is not a new idea and it's not exotic, it's the organizing principle behind feature folder conventions in most modern frontend codebases. What this lesson adds is the diagnostic use: colocation is a tool for finding out where your boundaries actually are, not just a filing convention to adopt on faith.

What's actually happening.

The two questions a folder structure can answer.

A layer first structure (, ) is optimized to answer: "show me everything of type X." That's a real question, but it's a rare one. You ask it when you're auditing all your styling approaches, or migrating every service off a deprecated HTTP client, a horizontal sweep across one axis of the codebase.

A feature first structure  is optimized to answer: "show me everything about Y." That's the question every actual task starts with. "Phase marking is double counting reps" doesn't come with a layer attached, it might live in a hook, a component, a rules function, and a type definition, and you need all four in front of you before you can reason about the bug.

Neither answer is "correct" in the abstract. The point is that one of these two questions is the one you ask fifty times a day and the other is the one you ask twice a year. Structure the filesystem for the common case.

A concrete before/after.

Take phase marking in VideoCoachScreen.tsx's orbit. In a layer first layout, the files involved are scattered like this:

To change how a phase gets marked, say, add a minimum hold duration rule, you open usePhaseMarking.ts, then go find where it's called in VideoCoachScreen.tsx (which also has camera and playback logic mixed in, so you're scanning past a thousand irrelevant lines), then maybe poseAnalysisService.ts if the new rule depends on pose confidence, then phase.ts for the type. Four directories, one mental model, held together by nothing but memory of where things are.

Every dotted line here is a folder boundary you cross just to read one feature.

A feature first layout for the same slice:

Now "everything about phase marking, minus its two genuinely shared dependencies" is one folder. The screen becomes a composition root that imports from three feature folders instead of a monolith that contains all three concerns inline. Note what did not move: poseAnalysisService.ts stayed in, because pose analysis isn't owned by phase marking, it's consumed by it, and probably by other features too. Colocation groups by ownership, not by "everything that gets called."

Colocation makes coupling legible, in both directions.

This is the part that's easy to undersell as "just tidiness." Once a feature's files sit in one folder, two kinds of imports become visually distinct, and both are informative:

Imports reaching out, importing from, are a line you can read as a sentence: "phase marking depends on pose analysis." If a feature folder has imports reaching out to six other feature folders, that's not a style problem, it's a coupling problem you can now literally count.

Imports reaching in, anything from outside importing something inside that isn't re exported from its index.ts, become a violation you can lint for, because the barrel file is a deliberate declaration of "this is the public surface, everything else is an implementation detail I reserve the right to change." Compare this to a layer first folder, where every hook is implicitly public because there's no folder level concept of "internal to this feature."

Contrast this with the actual six services in. They already live together as siblings, and they're a good example of the layer being appropriate, more on that in "when this is wrong", but even there, colocation is doing work: frameExtractionService.ts and poseAnalysisService.ts sit next to each other, and anyone reading the folder can see they share a cache aside shape without needing that documented anywhere. The folder itself is teaching the pattern (this is the L10 point, structure is documentation nobody can skip).

Colocation and the god component.

VideoCoachScreen.tsx at 1,678 lines is what happens when colocation is applied at the wrong granularity, everything about "the coaching screen" got colocated into one file instead of one folder. Camera lifecycle, phase marking, and playback are three different features that all happen to render on the same screen, and file level colocation (one file, three concerns) is a different thing from folder level colocation (three folders, one composition point). The instinct that produced the mega file, "this all belongs together because it's all part of coaching a video", is the same instinct that, applied one level up, produces good feature folders. The lesson isn't "stop colocating," it's "colocate at the level where things actually change together," which is the subject of L08.

The workflow (copy this).
Pick a feature you'll plausibly touch again, not a hypothetical one, an actual recent or upcoming change. "Phase marking" works; "everything" doesn't.
List every file you'd need to open to make that change with confidence, not just the obvious hook, but the type it returns, the rule function it calls, the service it reads from, the component that renders its result.
Note which top level directories those files currently live in. If it's one directory, you already have a feature folder in spirit, maybe just formalize it with a barrel. If it's three or four, that's the signal.
Before moving anything, ask which of those files are owned by this feature versus merely consumed by it. poseAnalysisService.ts is consumed by phase marking but also (plausibly) by other features, it doesn't move. usePhaseMarking.ts and its rule functions exist for phase marking and nothing else, those move.
Move the owned files into one folder, add a barrel index.ts that exports only what other features are meant to import.
Update the imports and run the type checker, this is the mechanical, low risk part; TypeScript will find every broken path for you.
Do not do this to the whole codebase at once. Do it to the one feature you just needed, and let "new code goes in " be the incremental policy, see the cost section below for why the big bang version usually isn't worth it.

When this is wrong.

Colocation by feature is wrong exactly when the folder's job is to be the reusable unit, not to hold one feature's private guts.

A design system. Button.tsx, Card.tsx, and theme.ts living in is correct layering, not a missed feature boundary, the entire point is that fifteen unrelated features import the same Button. If you colocate Button into because that's where it's first used, you've made it look private when it isn't, and the second feature that needs it either duplicates it or reaches across a feature boundary that was never meant to be public.

An HTTP client or logger. Same argument: cross cutting infrastructure is a layer on purpose. isn't "the phase marking feature's HTTP client that happens to also get used elsewhere", it's infrastructure, and infrastructure earns a stable top level layer folder precisely because everything depends on it and nothing owns it.

The six services already are this. globalCameraManager, voice, frameExtractionService, poseAnalysisService, and friends sit together in as siblings, not folded into whichever feature first used them. That's not a missed opportunity for feature folders, it's the right call, because each service is consumed by multiple screens and none of them is "owned" by one feature's business logic. Don't read this lesson as "everything should be a feature folder"; read it as "figure out whether the thing in front of you is a feature's private implementation or infrastructure everyone leans on, and only colocate the former."

Mid project reorganization has a real, non hypothetical cost. Moving a working layer first codebase to feature folders touches every import statement, produces a diff that's enormous and behaviorally inert, and, this is the part that actually bites, conflicts with every branch that's currently open, because every one of them touched a file that just moved. If three people have branches in flight, a reorg is not a free tidiness win, it's a day of your time plus a day of theirs resolving conflicts against work that didn't ask to be touched. In that situation, "new code goes in, old code stays where it is until it's touched anyway" is not a compromise you settle for reluctantly, it's frequently the correct call, and saying so explicitly is more honest than pretending the reorg is always worth it.

Young codebases don't need this decision yet. If the whole app is four screens, a layer folder and a feature folder look nearly identical, the distinction only starts paying rent once there are enough features that "show me everything about X" and "show me everything of type Y" produce visibly different answers.

Produce the artifact.

Do this against a real feature in your own code, not a toy example:
Pick one feature, phase marking is the obvious candidate given the codebase this guide is drawn from, but pick whatever you're actually about to change.
Write down, file by file, everything you'd touch to add one new rule to it. Be honest about the hook, the screen it's called from, any service it reads, and any type it returns.
Circle which of those are owned (exist only to serve this feature) versus shared (other features also depend on them).
If the owned files span more than one top level directory, create the feature folder, move only the owned files, and write the barrel file with an explicit comment on what's deliberately not exported.
Run the type checker. If it's clean, you're done, this is a mechanical move, not a redesign. If you find yourself wanting to also rename things or "improve" the hook while you're in there, stop, that's a different lesson's job (L02), not this one's.

Pitfalls.
Treating "feature folder" as a synonym for "screen folder." A screen is a composition point, not a feature, VideoCoachScreen.tsx should import from several feature folders (camera, phase marking, playback), not become one. Folding a feature folder around a screen just relocates the god file problem one directory deeper.
Colocating consumed but not owned dependencies. If you move poseAnalysisService.ts into because phase marking happens to be its biggest caller today, you've created a false ownership signal, the next feature that needs pose analysis either duplicates logic or reaches into another feature's "private" folder, which is exactly the invisible coupling colocation was supposed to prevent.
Barrel files that re export everything. An index.ts that does isn't a public surface, it's a tunnel, it defeats the entire point, which is that the barrel says what's allowed to leak out.
Doing the reorg as a side effect of an unrelated change. "While I was in here fixing the bug I also moved four files" produces a diff nobody can review, per the Surgical Changes principle, reorganize as its own committed step, or don't do it at all in that PR.
Assuming feature folders eliminate the need to think about the four shapes (L04). Colocation says where files live; it says nothing about what kind of file each one should be. A feature folder can still contain a god component in disguise if you never separate the hook from the screen from the rules.

Common misconception.
"Feature folders mean nothing should ever be shared."

No, it means shared things should be deliberately shared, living in a layer that says so, while feature private things live where their feature can find them without anyone else needing to know they exist. The failure mode isn't "too much sharing," it's undeclared sharing, a file that looks private (buried in one feature's folder) that a second feature quietly imports anyway.
"This is just about folder names, so it doesn't matter that much."

The folder is a claim about ownership. Get the claim wrong and either duplication follows (nobody realizes the thing already exists) or hidden coupling follows (someone reaches into a folder that was never meant to be a dependency). The names are cheap; the ownership claim underneath them is not.

Check yourself.

You're told "add a cooldown period between phase marks." List the files. Are they in one folder or scattered?

In the current layer first layout, that touches (the timing logic), (if the cooldown needs a new field on the phase mark result), and possibly if the cooldown should visually disable the mark button. That's three directories for one feature change, the textbook case for pulling the owned pieces (usePhaseMarking.ts, phase.ts) into a folder, while leaving the screen as the composition point that imports from it.

Why doesn't poseAnalysisService.ts belong inside even though phase marking is its main caller?

Because "main caller today" isn't the same as "owner." If another feature (say, a form check overlay) later needs pose confidence scores, it would either have to reach into phase marking's folder, quietly coupling two features that shouldn't know about each other, or duplicate the service. Colocation groups by ownership, and a service consumed by multiple present or future features is owned by nobody in particular, which is exactly what a layer is for.

Your team's folder has 40 files. Is that automatically a smell?

Not automatically. If most of those 40 are genuinely generic (Button, Modal, Card, Input) that fifteen features import, that's a correct layer, not a missed feature boundary. It becomes a smell only when you find clusters inside it that are actually private to one feature, e.g., PhaseMarkerOverlay.tsx that only VideoCoachScreen ever renders, sitting next to truly generic components as if they were the same kind of thing.

A junior proposes reorganizing the whole app into feature folders this sprint. What do you ask first?

How many branches are currently open against the layer first structure, and what does the reorg diff look like, is it reviewable, or is it "12,000 lines changed, 0 lines of behavior"? If there are three live branches, the honest cost is a day of reorg plus a day of conflict resolution per branch, paid by people who didn't choose the timing. The usual answer is: don't do the big bang move; adopt "new code goes into " as policy and let old code migrate as it's touched anyway.

What does a barrel file that only re exports usePhaseMarking and its types (not canMarkPhase) actually buy you, mechanically?

It makes canMarkPhase a compile time invisible import from outside the folder in convention (and a lint rule catchable one if you wire up import restrictions, see L10). Anyone outside who wants marking logic has exactly one door: usePhaseMarking. If they need the raw rule function directly, that's a signal worth noticing, either the hook's API is missing something, or the second caller has a legitimate claim that the rule should be promoted to shared, both of which are more useful signals than a silent second import path.

Terms used.

See./dictionary.md for: colocation, barrel file, layer folder, feature folder, public surface, composition root.

Going deeper.
L04 four shapes.md, colocation tells you where a file lives; the four shapes tell you what kind of file it should be. Do both.
L06 extract for a seam.md, once a feature is colocated, pulling its rules out for testability is the natural next cut.
L08 god component.md, the failure mode of colocating at the file level instead of the folder level.
L09 boundaries under change.md, what it looks like when a feature folder's ownership claim stops matching reality.
L10 designing for a team.md, making "new code goes in " the path of least resistance via lint rules and templates././frontend architecture tradeoffs/ index.md, the broader tradeoff space this lesson's folder structure decision sits inside././reading codebases/ index.md, colocation as a diagnostic when you're orienting in someone else's code, not just organizing your own.


Part 10. Extract For A Seam.

Extract for a Seam.
The most defensible reason to pull code out of a file is that doing so gives you a second, on demand caller, a test, and the shape of the test tells you where the cut actually goes.

Tier: Intermediate
Lesson handle: module boundaries/L06 extract for a seam

TL;DR.
A test is not "proof you care about quality", it is a second caller, available right now, on demand, that doesn't require the rest of the app to be running.
If you can't write that second caller without dragging in five mocks, the mocks are not a testing problem, they're a boundary problem: each mock names something the logic doesn't conceptually need but is structurally stuck to.
The causal order matters: you don't extract a module and then discover you can test it. You want the test, reach for it, and the resistance you feel is the seam, extract along the line the resistance draws.
This works for rules, ordering logic, validation, state machines, "can this transition happen" questions. It works badly for glue and orchestration, which exist to coordinate side effects, not to compute answers.
The failure mode is real and common: shattering one cohesive piece of UI into a dozen pure functions that each pass a unit test and, assembled, still don't behave correctly, because the bug was never in any one function, it was in how they compose.
Ben's own code has the clean instance of this already done for him, half by accident: usePhaseMarking.ts sits at 133 lines next to a 1,678 line screen precisely because someone (him) needed to reason about phase marking logic without the camera and playback noise around it.

Intuition.

Picture a long hallway of one continuous room, no doors, just paint changes on the wall marking "kitchen," "living room," "office." You can walk from the stove to your desk without opening anything, which feels efficient right up until you want to renovate just the kitchen. Now every contractor has to walk through your living room to get there, and every plumbing test means turning off water to the whole house.

A test is a doorway you install before you need it for renovation, you install it because you want to stand in just the kitchen and turn the faucet on without the rest of the house reacting. The moment you try to install that doorway and find the wall is load bearing, pipes, wiring, and ductwork all crossing the same six feet, you've learned something you didn't know from staring at the paint. That resistance is information. It's telling you where the actual room boundary is, which may not be where the paint changed.

This is different from "adding tests to existing code" as a chore. You're not testing to catch regressions in code you already trust the shape of. You're testing in order to find the shape, the test is a probe, and where it snags is data.

What's actually happening.

A test is a caller, and callers are how you discover coupling.

Every function or component has exactly one caller in a working app: whatever invokes it in the real control flow. That's usually not enough to tell you anything about its boundary, of course VideoCoachScreen gets called by React Navigation with real props; that tells you nothing about which of its internals are separable.

A test is a second caller, with different needs. It wants to invoke the same logic without:
a running camera
a real filesystem
a phase marking session already in progress
twelve other pieces of screen state

To write that second caller, you have to answer a very concrete question: what does this logic actually need to run? Not "what's currently accessible from this scope", what does it need. Those two things drift apart quietly inside a large file, because "currently accessible" is free and "what it needs" requires you to think.

Say VideoCoachScreen.tsx has logic buried in it that decides whether the user is allowed to mark the current phase, something like: not already marking, has a valid rep count, hasn't already marked this phase in this rep, camera is actually recording. As long as this logic lives inline in the screen, it reads all of those off screen scoped state and props, and it's untestable except by driving the whole screen.

Worked example: canMarkPhase.

Here's the shape of what's likely tangled into VideoCoachScreen.tsx today, reconstructed from what a "can the user tap this button" gate for phase marking looks like when it lives inline:

To test "does calibration gate the setup phase correctly," you'd need cameraRef, isMarking, currentRep, markedPhasesForRep, hasCalibrated, and activePhase all live and coherent, plus a rendered screen to call the handler on. That's not a unit test, that's an integration test wearing a unit test's clothes, and it's slow and brittle for a question that's actually pure logic.

Pull the decision out, leaving the plumbing behind:

Notice what happened to the call site:

The screen still owns the state and still does the plumbing, reading refs, calling setters, recording timestamps. What moved out is the decision, and the decision is what needed the test. Nothing here required a hook, a new file layer, or a redesign of the screen. It required one function whose argument list is exactly what the decision needs, no more.

The mock list is a coupling map.

If, trying to write that test, you find yourself needing to mock cameraRef.current, a navigation object, a Redux store, and an async storage call just to check "does calibration gate setup", stop and read that list as data. Each entry is a dependency the logic doesn't conceptually need but the code structurally requires, because it was written inline against whatever was in scope rather than against what the question demands.

This is the diagnostic value of TDD applied backward onto existing code: you don't have to believe in test first development as a religion to use "trying to write the test is hard" as a boundary finding tool. The friction of mocking is proportional to how much irrelevant machinery got tangled into the decision.

Compare this to poseAnalysisService, which already has a natural seam because it was built as a service from the start: its retry with backoff logic can be tested by injecting a network call that fails N times, because the module was designed with "the network call" as a passed in dependency rather than an ambiently reached for global. Nobody had to extract a seam there, it was placed at construction time. canMarkPhase is the same idea applied after the fact: after noticing the file grew a decision buried in ambient state, you give that decision its own argument list.

Causation, not correlation.

The order matters and is easy to get backward. The move is:
You want to test something specific, "does the app correctly refuse a duplicate phase mark."
You try to write that test against the current code.
You hit resistance, you can't isolate the behavior without dragging in unrelated state.
The shape of that resistance, which arguments you kept needing, tells you the argument list of the extracted function.
You extract exactly that, no more.

If you instead extract first ("this looks like it should be its own module") and then write a test to justify it, you'll often extract along the wrong line, usually along a visual seam (a comment block, a blank line, a header) rather than a dependency seam. The visual seam and the dependency seam frequently don't match, and only trying to write the second caller forces them into alignment, because the test doesn't care about your comments, it only cares about the function signature you're forced to give it.

Why "rules" specifically, and not glue.

This lesson's evidence lives in a specific category: ordering logic, validation, state machines, eligibility checks, code whose job is to answer a question given a state, with no side effects. canMarkPhase is exactly this shape. So is a state machine transition function, a validator, or a sort/priority comparator.

Glue code, the code that reads a ref, calls a setter, calls recordPhaseTimestamp, navigates somewhere, is not a good extraction target under this lesson's reasoning, because a test of glue is mostly a test that you called things in the right order, which a type checker and a careful read already cover reasonably well, and which an integration test covers better than a pile of mocks ever will. Don't apply "extract for a seam" to glue; save it for the part of the file that's actually making a decision.

The screen still does the plumbing; the decision gets a name, an argument list, and a second caller.

The workflow (copy this).
Name the question, not the file. Not "let's extract phase marking stuff", "I want to know: does this specific input pass the gate." A vague extraction target produces a vague seam.
Write the test first, against the code as it is, even knowing it won't compile or will need absurd mocks. The absurdity is the data point. Let it fail loudly on "I need X to construct this."
List every mock or setup line the test needed. This list is the candidate argument list for the extracted function, not a wish list, an observed one.
Extract the smallest function whose signature is exactly that list. Resist the urge to fold in one more thing "while you're in there." The signature you were forced into by the test is the honest one; don't decorate it.
Move the call site to assemble the argument object and call the pure function, leaving all the plumbing (refs, setters, side effects) where it was.
Run the original integration path once (tap the button in the running app, or run the existing screen level test if one exists) to confirm the extraction didn't change behavior, the pure function should produce the same answer the inline code did.
If the mock list didn't shrink to something reasonable, stop. That's a sign the logic isn't actually separable yet, there's a second decision tangled with the first one, and you need to find and name that one too before extracting anything (see L08 on finding real seams by graphing state against effects).

When this is wrong.

This reasoning has a specific, well known failure mode: death by a thousand pure functions. It happens when someone takes a genuinely cohesive piece of UI or interaction, a form, a wizard step, a drag gesture, and, in the name of testability, carves it into eight tiny pure functions, each unit tested and green, none of which means anything on its own, and whose composition is where the actual bug always was.

Concretely: if a bug in phase marking turns out to be "the calibration check runs before the camera ref is attached, so the very first frame always fails the gate regardless of what canMarkPhase returns," no amount of unit testing canMarkPhase in isolation will ever catch it, because the function is correct, the sequencing around it is wrong. That's an integration bug, and an integration test (render the screen, simulate camera ready, tap the button, assert the phase got marked) catches it in one shot where twelve unit tests would all stay green while production stayed broken.

The tell that you've over applied this lesson: you have a directory of extracted "rules" modules, each with its own test file, and you still can't answer "does phase marking actually work end to end" without running the app. If the unit tests all pass and you still don't trust the feature, you extracted the wrong thing, or you extracted correctly but stopped testing one level too low. The fix isn't to delete the unit tests, canMarkPhase genuinely benefits from one, because "which combination of five booleans returns true" is exactly the kind of case explosion a unit test handles cheaply. The fix is to also keep (or add) one integration level test that exercises the composition, and to stop looking for more functions to extract once the remaining code is glue.

The other honest limit: don't apply this to code that has no interesting cases. A function with one branch and no edge cases doesn't need a seam; a test for it would just restate the function. Extract for a seam when the decision has combinatorics worth pinning down, multiple booleans, an ordering dependency, a state machine with more than two states, not because "everything should be tested."

Produce the artifact.

If you have access to VideoCoachScreen.tsx:
Find the phase marking gate condition, the if chain (or equivalent) that decides whether a mark is allowed right now. It's likely inline in a handler, possibly spread across more than one if block.
Try to write a test for just the calibration gates setup case, using the code as it stands. Notice exactly what you have to fake to make it run.
Create (or colocate it next to usePhaseMarking.ts if that reads better in your folder structure, see L05) with a signature built from the mock list you just produced, not from guessing.
Move the call site to build the state object and call the new function; leave setMarkedPhasesForRep and recordPhaseTimestamp exactly where they are.
Write 3 5 case tests against canMarkPhase covering the actual boolean combinations that matter (already marking, already marked this phase, uncalibrated setup, camera not recording).
Confirm the button still behaves correctly in the running app for at least the calibration case.

Pitfalls.
Extracting the whole handler, side effects included. If setMarkedPhasesForRep and recordPhaseTimestamp come along for the ride, you've moved glue, not a decision, and now you need a mock for state setters in your "pure function" test, which defeats the purpose.
Widening the argument to "just pass the whole screen state object." This looks like it satisfies "give it what it needs" but actually re introduces every irrelevant field, because now the function's real dependencies are hidden inside a big object instead of named in a signature. The signature should be a deliberate, small interface (PhaseMarkingState), not grabbing everything on hand.
Testing implementation details instead of the question. A test that asserts "the function checks isMarking before currentRep" instead of "the function returns false when already marking" is coupled to order of checks, not to behavior, and will break on refactors that shouldn't matter.
Treating a green test suite as proof the extraction was worth it. The value was in what the attempt to test told you about coupling. If the test passed trivially on the first try with no mocking friction at all, the code probably didn't need extracting in the first place, you may have found a boundary that already existed.
Doing this to a two line conditional. A single guard doesn't have combinatorics worth pinning to a rules module. Save the ceremony for decisions with real branching.

Common misconception.
"I should write tests for VideoCoachScreen to improve coverage, and that will show me what to extract."

Backward. Testing the screen as a whole (rendering it, mocking the camera, simulating taps) is a legitimate and useful integration test, but it won't tell you anything about internal boundaries, a screen level test can pass with canMarkPhase fully tangled into the handler. The seam finding value comes specifically from trying to test the smallest plausible unit and feeling where it snags, not from testing the biggest unit and getting green.
"More extracted functions means more testable code means better code."

A pile of pure functions that each pass in isolation but whose composition has never been exercised is often worse than one longer function you can read top to bottom, because the bug moved from "visible in one place" to "invisible in the gaps between five places." Extraction earns its keep when the extracted piece has decision complexity worth isolating, not as a default posture toward all code.

Check yourself.

You're trying to test a discount calculation function buried in a checkout component, and you need to mock a router, a cart context, and an analytics client to get it to run. What does that tell you?

The router, cart context, and analytics client are not conceptually part of "calculate the discount", they're structurally attached because the calculation was written inline against whatever the component had in scope. That mock list is your candidate argument list in reverse: it tells you the calculation should take something like as arguments, with none of router/context/analytics anywhere near it. Extract a pure and let the component supply those values from its own context.

Why is causation ("you wanted the test, the test showed you the line") emphasized over just "extract cohesive looking code"?

Because "looks cohesive" is a judgment made from the outside, based on proximity and visual grouping (comments, blank lines, similar naming), and it frequently doesn't match where the actual data dependencies run. Trying to write a second caller forces you to be honest about what the code needs versus what's merely nearby, because a compiler or test runner won't accept "this feels related" as an argument, it needs actual values. The resistance you hit is real, structural information; a visual read of "this looks like a chunk" is a guess.

Give an example of logic where extracting for a seam is clearly the wrong move, and say what test would catch the bug that unit tests would miss.

A multi step onboarding wizard where step 3 depends on data collected in step 1 and step 2 being present in a specific shape by the time step 3 renders. Carving each step's render logic into isolated pure functions and unit testing each in isolation will pass every test while missing a bug where step 2 writes its data under the wrong key, so step 3 silently receives undefined. Only a test that drives the wizard through steps 1 becomes 2 becomes 3 and asserts on step 3's rendered output (an integration test) catches that, because the bug lives in the handoff between units, not inside any one unit.

You extract a rules function, write its tests, and they all pass instantly with zero mocking needed. What might that mean?

It can mean two different things, and it's worth checking which: either the logic was already well isolated (the seam already existed, you just gave it a name and a test, a fine outcome), or you extracted too shallow a slice and left the real coupling behind in the caller, meaning you haven't actually reduced anything, you've just added a small pure wrapper around code that's still tangled. Check by looking at how much the call site still has to assemble before it can call your function, if it still has to reach into five pieces of ambient state to build the argument object, the coupling didn't go away, it just moved one function up.

Your API design and data model instincts are a named weak spot. How does "extract for a seam" bear on that?

A rules function's argument list is a small, forced data model, PhaseMarkingState above is a miniature API surface you were pressured into designing correctly because a test demanded a concrete shape instead of "whatever's in scope." Practicing this extraction repeatedly is practicing writing small, deliberate interfaces under pressure, which is the same muscle that's weak at the larger scale of API and data model design, just exercised at a size small enough that a wrong shape costs you a five minute rewrite instead of a migration.

Terms used.
Boundary, the line drawn by an extraction; here, drawn by what a test needs.
Seam, a point where behavior can be substituted or observed independently, per this lesson typically a function's argument list.
Coupling, what a long mock list is measuring, indirectly.
Pure function, a function whose output depends only on its arguments, with no side effects; the shape canMarkPhase was extracted into.
Glue code, orchestration code that sequences side effects; a poor extraction target under this lesson.

Going deeper.
L05, Colocation: once you've extracted canMarkPhase, where the resulting file should physically live.
L08, The God Component: the systematic version of this, graphing all of a screen's state against its effects to find every seam at once, not just the one a single test surfaced.
L07, Premature Abstraction: the opposite failure, extracting to share code with an imagined second consumer instead of extracting because a real test needed the seam././testing strategy/ index.md: where unit vs. integration tradeoffs get their own full treatment, including when integration tests are the better first investment././writing good tests/ index.md: more on reading a hard to write test as a design signal rather than a chore././refactoring/ index.md: the general discipline of changing structure without changing behavior, which step 6 of the workflow above leans on.


Part 11. Premature Abstraction.

Premature Abstraction.
The second caller has to exist. Not "will probably exist", exist, in the working tree, today.

Tier: Advanced
Lesson handle: L07 Premature Abstraction

TL;DR.
The rule of three has a strict form: you don't extract on the second occurrence, you extract when the third one shows up, and even then only if all three want the same thing for the same reason.
DRY is about knowledge, not characters. Two functions with identical bodies are not duplication if they encode two different facts that happen to coincide today.
A shared module with exactly one real consumer is worse than the duplicate it replaced, it's harder to delete, and it's an open invitation for the next feature to bend it with a flag.
The tell that abstraction happened too early: the shared module's signature keeps growing, a boolean, then another boolean, then an options object, then a branch inside the body per caller.
Ben got this right in his own service layer: frameExtractionService and poseAnalysisService share a pattern (cache aside, check disk before recomputing) but not a shared base class or shared function. That restraint is the correct call, not an oversight.
This lesson is the mirror image of L06, Extract for a Seam: that lesson tells you when pulling code out is justified; this one tells you when it's justified but the grouping is wrong, or not justified at all yet.
The exception is real: auth, logging, error taxonomies, and wire formats are the small set of things where the retrofit cost is so brutal that designing the shared shape up front, before three callers exist, is the responsible move.
The fix for a premature abstraction is not "make it more flexible." It's inlining the one consumer helper back into its caller and watching both sides get simpler.

Intuition.

Picture two coworkers who both happen to drive a red Honda Civic to work. Someone notices the coincidence and decides they should carpool, same car, right? Six months later one of them has kids and needs to leave at 3pm, the other works late and needs to leave at 7pm, and now there's a shared calendar, a negotiated schedule, and a Slack channel just to manage the carpool. The cars were never the same car. They looked alike from the parking lot.

That's what happens when you extract a shared module from two functions that merely look alike. The resemblance is real, same shape, same length, maybe even the same variable names, but the two call sites are driving toward different destinations for different reasons. The abstraction doesn't remove work; it adds a coordination layer between two things that had no business being coordinated, and then it grows the equivalent of a shared calendar: a flag to handle caller A's case, another flag for caller B's, and eventually a piece of code that nobody can change without checking who else calls it.

Contrast that with actual carpooling: two people who live on the same block, work at the same office, on the same schedule. That's not a coincidence, it's a shared fact about their lives, and the coordination pays for itself immediately. The whole discipline of "don't abstract early" reduces to one question: is this a shared fact, or a shared shape?

What's actually happening.

DRY is not about counting characters.

"Don't Repeat Yourself" is usually taught as "don't write the same code twice," which is a bad paraphrase of what Andy Hunt and Dave Thomas actually meant: every piece of knowledge must have a single, unambiguous, authoritative representation in the system. The unit of duplication is a fact, not a string of tokens.

Two blocks of code can be byte for byte identical and still not be duplication in the DRY sense, if they represent two independent facts that currently have the same value. And two blocks of code can look nothing alike and still be duplication, if they're two hand maintained encodings of the same rule (e.g., "a phase can't be marked before the previous phase is marked" expressed once as a validation check and once, redundantly, as a UI disabled state calculation).

The practical test: if the business reason for these two blocks changes, do they change together, or independently? If the answer is "independently," they are not duplication, they are a coincidence, and merging them creates a module that has to serve two masters. Every future change has to ask "does this affect the other caller?" and eventually the honest answer becomes "yes, but only when," and now there's a boolean parameter threading a caller specific behavior through a "shared" abstraction.

The rule of three, precisely.

The rule of three is often stated loosely as "wait until you've written something three times before extracting it." That's close, but the precise version matters:
First occurrence: write it inline. Don't even think about extraction.
Second occurrence: notice the similarity, but don't extract yet. Write it inline again, even if it feels repetitive. This is the step people skip, and it's the load bearing one.
Third occurrence: now you have three real data points. Look at what's actually the same across all three and what's different. Extract only the part that's the same for the same reason in all three places.

The reason step 2 matters: with two data points you cannot tell a real pattern from a coincidence, you're fitting a line to two points, and any two points fit a line perfectly. With three, if the third one doesn't fit the shape you guessed from the first two, you've just learned something real about the boundary, for free, before you built anything around the wrong guess.

Critically, "the third occurrence" means the third caller exists in the codebase you are looking at, not "I can imagine a third caller." A hypothetical future caller is not a data point. It's a guess wearing a data point's clothes, and guesses about future requirements are wrong more often than engineers like to admit.

The single consumer shared module, worse than duplication.

Suppose you have one function, formatPhaseTimestamp, used only in PhaseMarkingList.tsx. Someone reads it, thinks "this should probably be a shared util since timestamps come up everywhere," and moves it to. Nothing else calls it. What did that buy?
Nothing was DRY'd, there was one call site before, there's one call site after.
A new import graph edge was created for zero benefit (see L01, A Boundary Is Not Free).
It's now harder to change. Before: change the function, look at the one file that uses it, done. After: change the function in formatters.ts, and even though you know only one thing uses it today, you now have to actually check, because the whole point of putting it in a shared file was to invite other callers, and if a second one showed up while you weren't looking, your "safe" change just became a silent regression somewhere else.
It's harder to delete. A function sitting next to its one caller gets deleted the day the caller does, you can see the whole story in one file. A function in formatters.ts next to eleven other formatters has to be independently proven dead, which nobody does, so it doesn't get deleted. It just sits there, technically "reusable," reused by nobody, forever.

This is the core claim of this lesson: a shared module with one real consumer is strictly worse than the same code living next to its caller. It has all the coordination cost of a shared abstraction and none of the benefit, because there's nothing to coordinate yet.

The growth pattern that gives it away.

Premature abstraction rarely announces itself at extraction time, it announces itself two or three commits later, in the shape of the diff. Watch for this sequence on a "shared" module:

Nobody wrote commit 9 on purpose. Each commit was a locally reasonable response to "I need this shared thing to also do X for my caller." But the accumulated shape is a function that has memorized the needs of two specific call sites through an options object, which is strictly worse than two ten line functions that each say plainly what they do. The options object is the tell. If you find yourself adding a parameter to a "shared" utility to accommodate exactly one of its two callers, that parameter is a seam telling you the abstraction should split back apart.

What Ben got right: pattern sharing without code sharing.

frameExtractionService and poseAnalysisService (in ) are the positive example here, and it's worth being precise about what he did and didn't do.

Both services follow the same shape: check an in memory cache, fall through to a disk check, and only do the expensive work (frame extraction; pose inference) if neither cache has the answer. poseAnalysisService additionally wraps its expensive step in retry with backoff, because inference calls a model that can transiently fail; frameExtractionService doesn't need that, because reading a video frame either works or the file is actually missing, and retrying a missing file is pointless.

The pattern, cache aside, is real. It shows up twice. By the rule of three, that's exactly the point where extraction is tempting and exactly the point where it should still be resisted, because there is no third instance and the two instances differ in a way that matters (the retry logic). If he'd built with a shouldRetry hook, he'd have bought:
A base class neither service could be understood without reading.
A place for the next difference (maybe TTL, maybe invalidation strategy) to become a constructor flag instead of an honest branch in the service that needs it.
Two call sites tied together by an interface neither of them chose, for a total savings of maybe fifteen lines of boilerplate.

What he wrote instead: two files, each expressing its own cache aside logic in its own terms. poseAnalysisService's retry logic lives where the thing that needs retrying lives. Nobody reading frameExtractionService has to know retry logic exists in the codebase at all. That's not missed reuse, that's DRY correctly applied, because the "duplication" here is a repeated pattern, not a repeated fact. The fact ("how do we retry a flaky model call") lives in exactly one place. The pattern ("check cache, then disk, then compute") is allowed to be written twice because writing it twice costs less than the coordination of writing it once.

Two services sharing a pattern without sharing a base class, the coordination point on the left doesn't exist on the right.

The workflow (copy this).
Count real occurrences, not imagined ones. If you're extracting on the second occurrence, stop. Write the second one inline, even though it feels wasteful. You're buying information, not writing throwaway code.
When a third occurrence shows up, write down the fact each occurrence encodes, in one sentence, not the code shape. "This retries a flaky network call" is a fact. "This is a for loop with a try/catch" is a shape.
Compare the three sentences. If all three are the same fact, extract exactly that fact, the smallest function or type that captures it, nothing extra pulled along for convenience.
If even one of the three sentences is different, do not extract a shared module. Extract at most a shared pattern description (a comment, a lesson, a convention) and leave the code in three places. Convention costs nothing to maintain; a bad abstraction costs a working session every time someone has to reason about which caller a change affects.
After extracting, name the module for the fact, not the shape (this is L02, Naming Is the Test applied here specifically). retryModelInference is a fact name. retryWithBackoff is a shape name and is the first sign the module will end up serving unrelated callers, because a shape name doesn't object when an unrelated caller with an unrelated fact shows up wanting the same shape.
Set a tripwire at extraction time: write down, in the module or its adjacent test, what would justify adding a parameter versus what would justify a caller inlining its own copy instead. Future you (or a teammate) making the next change should not have to re derive this from scratch.
When a shared module gets its second config flag for a single caller's benefit, stop and re litigate. That's the commit 9 pattern from above, and it's the reliable early warning sign, more reliable than line count or time elapsed.

When this is wrong.

Some things genuinely deserve design before three callers exist, because the cost of retrofitting later is not "annoying," it's "load bearing systems have to be rewritten under the callers that already depend on the wrong shape." The rule of three assumes retrofitting is cheap. When it isn't, invert the rule.

Authentication and authorization. If you build a login flow assuming one client, then a second client shows up needing token refresh, you don't get to write it twice and see what's common, the two clients need to agree on the same token format and the same revocation semantics, because a user's session is one fact shared across every consumer, not a coincidence. Two independently evolved auth implementations aren't duplication you can politely leave alone; they're two sources of truth about who's logged in, and that's a security bug waiting for a merge.

Logging and observability. If every service logs in its own shape, the third caller doesn't teach you anything about the "right" log format, it teaches you that you now have three formats to reconcile in your aggregator, permanently, because logs from before the fix don't retroactively acquire the new shape. The retrofit cost isn't "edit three files," it's "every dashboard, alert, and on call runbook built against the old shape is now wrong."

Error taxonomies. A shared "what kind of error is this and what should the caller do about it" vocabulary (retryable vs. fatal, user facing vs. internal) is exactly the kind of shared fact that benefits from being decided once, deliberately, before you have three ad hoc catch blocks each inventing their own categorization that a fourth caller now has to reconcile by reading all three.

Wire formats / API contracts. If two clients are going to talk to the same backend, the shape of the request and response is a single fact by definition, there is no "wait for the third client" option, because the first two already have to agree, or you're not building one API, you're building two APIs that happen to share a URL.

The distinguishing feature of all four: in the rule of three case (services, hooks, UI logic), each caller can be independently correct with its own local copy, and merging them is optional. In these four cases, independent local copies are not independently correct, they're independently wrong in ways that only surface when the copies interact (a session token one system considers valid and another doesn't; a log line nobody's alerting rule matches; an error one layer treats as retryable and another treats as fatal). If divergence between "duplicates" is a correctness bug rather than a maintenance inconvenience, design it up front. If divergence is merely inconvenient, wait for the third caller.

Produce the artifact.

Find a shared module in your own code with exactly one real caller, most codebases accrete a few of these under, or. Ben's audit surfaced videoMetadataService, which is six pure functions with no instance state wrapped in a singleton class; that one is really an L01 case (unnecessary class ceremony, not a premature merge), but the exercise below applies whenever you find a module built for reuse that reuse never arrived for.
Search for a shared module in, or similar, and check its actual import count. If it's imported from exactly one file:
Read the one caller and the shared module side by side. Ask: is there a second real caller anywhere in the codebase, or was this built in anticipation of one?
If there's no second caller, inline it: move the function's body into the caller, delete the shared file, remove the now dead import.
Read the caller again after inlining. It should be easier to follow, not harder, you've removed a jump to another file for a function that only ever meant one thing to one reader. If inlining made the caller worse (longer, harder to follow, mixing two levels of abstraction), that's information too: it may mean the extraction was actually justified by L06's testability argument even without a second caller, in which case keep it split but now you know why, on purpose, instead of by default.
Write one sentence in the commit message: "inlined X, only had one caller, no coordination cost to pay for." That sentence is the artifact, it's what makes the next person's version of this same call trust that it was a deliberate check, not an oversight.

Pitfalls.
Treating "I might need this later" as the third occurrence. It isn't. It's zero occurrences with a story attached. Build for the callers you have.
Extracting the shape instead of the fact. Two functions that both happen to be "loop, transform, filter" are not duplication just because the control flow rhymes, check whether they're transforming the same kind of data for the same reason.
Adding a parameter instead of asking whether the abstraction should exist. The first options flag on a two caller shared function is the moment to stop and re derive, not the moment to add a JSDoc comment explaining what the flag does.
Confusing "delete the duplication" with "delete the ability to change one without the other." Sometimes two things looking the same today is a coincidence you want to preserve the freedom to break, and merging removes that freedom silently.
Applying this lesson to the exception list. Don't use "wait for the third caller" as an excuse to skip designing an error taxonomy or auth flow because "we only have two consumers so far", re read the "When this is wrong" section; those are shared fact domains from caller one.
Mistaking restraint for laziness in code review. If a PR author didn't extract a shared function from two similar looking blocks, don't reflexively comment "DRY this up", ask first whether the two blocks encode the same fact. Sometimes the right code review comment is "good, don't merge these."

Common misconception.
"DRY means never write similar looking code twice."

DRY means never let the same fact have two independently maintained representations. Similar looking code with different facts behind it is not a DRY violation, it's two different things that happen to rhyme, and the day they stop rhyming is the day a forced merge would have cost you a debugging session to un tangle.
"If I extract now, I can always inline it back later if it turns out to be wrong."

True, and this lesson is partly a permission slip to do exactly that, inlining is cheap and not a failure (see L09, Boundaries Under Change). But "I can undo it" is not the same as "there's no cost while it stands." Every day a one consumer shared module exists, it's a slightly too easy place for a second, unrelated caller to attach itself, at which point what should have been "obviously wrong, inline it" quietly becomes "well, now two things depend on it," and the window for cheap undo closes.

Check yourself.

You find a shared formatCurrency used by two components. Component A formats prices in dollars for a checkout screen; component B formats a point balance that happens to also render with a $ prefix as a UI joke ("$500 in points"). Should these share a function?

No, these are two different facts (real currency formatting with locale/rounding rules that matter for money, versus a cosmetic prefix on a game score number) that currently produce visually similar output. If the points system later needs to support negative balances, or the currency formatter needs to add proper locale handling, the "shared" function will need to branch by caller. Split them now, before the first divergent requirement forces an options flag.

Your team has one fetch based API client. A second feature needs to call a different backend with a different auth header. Is this the "wait for the third caller" case or the "design it up front" case?

Design it up front, if by "API client" you mean the wire format/auth handling, that's the wire format and auth exception, because the shape of "how do we authenticate a request" is a shared fact your whole app needs to agree on, not a coincidence between two callers. It's rule of three if you mean something narrower, like "a helper that formats query params", that's a shape level convenience with no correctness stake, and can wait for a real third caller before being generalized.

A shared useAsyncState hook is used by two screens. One of them just added a third argument, because the second screen shows its own custom error UI. What should you do?

Treat this as the commit 9 warning sign. Look at what suppressErrorToast is actually doing: the second screen doesn't want the shared hook's opinion about error presentation at all. That's a sign the hook is doing two jobs (managing async state, and deciding how to show errors) for two callers that only agree on the first job. Split: keep a minimal useAsyncState that just tracks status/data/error, and let each screen decide its own error UI from the error value it returns.

Why is a single consumer shared module described as "worse" than duplication, rather than just "no better"?

Because it isn't neutral, it actively costs more than the alternative. It adds an import graph edge and a jump to file tax for zero benefit (no second caller to justify it), it discourages deletion because "shared" utilities don't get audited for aliveness the way inline code does, and it stands as an open invitation for an unrelated second caller to attach to it, at which point an actually wrong merge becomes real. Plain duplication has none of these costs, it's just two files that happen to look similar, freely editable and freely deletable independently.

frameExtractionService and poseAnalysisService share a cache aside pattern. Under what future circumstance would extracting a shared base class become the right call?

When a third service shows up needing the same check memory then disk then compute shape for the same reason, say, a thumbnail generation service, and, critically, when the differences between all three (retry or not, TTL or not) can be expressed as a small, stable set of parameters rather than an ever growing options object. Even then, extract only after confirming the third caller doesn't immediately need a fourth divergent behavior; if it does, you're still one occurrence short of knowing the abstraction's real shape.

Terms used.

See./dictionary.md for: rule of three, cache aside, DRY, coincidental duplication, wire format.

Going deeper.
L06, Extract for a Seam, the mirror case: when pulling code apart is justified even with only one caller, because a test is a second caller.
L08, The God Component, the opposite failure mode: not extracting when you should have, rather than extracting when you shouldn't have.
L09, Boundaries Under Change, what to do once a premature abstraction has already grown callers and inlining is no longer a five minute fix././api design beyond rest/ index.md, wire format as shared fact, worked in full for API contracts specifically././data modeling/ index.md, the same "is this the same fact or a coincidence" question, applied to schemas instead of functions././refactoring/ index.md, the mechanics of inlining a function back into its caller safely.


Part 12. God Component.

The God Component.
A 1,678 line screen isn't a single bad decision, it's hundreds of good ones that never had to talk to each other.

Tier: Advanced
Lesson handle: Graph state against effects to find the real seams; split rules, then hooks, then presentation, in that order, each cut independently shippable.

TL;DR.
No one writes a 1,678 line component on purpose. It arrives one useState at a time, each addition locally correct because the data it needed was already sitting right there in scope.
Line count is a symptom you can see from the file explorer. Tangling is the disease, and you can't see it without doing the work below.
The real seams are found by graphing every useState against the useEffects (and handlers) that read or write it. Connected pieces are one concern; disconnected clusters are different concerns wearing the same file.
Prop drilling, a value threaded through three layers of JSX to reach a leaf that's the only thing that cares, is the same signal from the outside: the file's internal structure already has more shape than its external API admits.
Split order matters: pure rules first (cheapest, safest, most testable), then hooks (behavior with no opinion about pixels), then presentation last (thin, and now honest about what it's coordinating).
Each step should compile, run, and be shippable on its own. If your plan requires steps 1 through 4 to land in the same PR before anything works, you don't have a split, you have a rewrite with extra ceremony.
This lesson is about component boundaries specifically. You already do this well for services, L07 covers where that same instinct overreaches.

Intuition.

Think about how a shared kitchen counter fills up. Nobody decides "let's cover this counter in nine unrelated objects." Someone puts down car keys because the door is right there. Someone else sets down mail because they walked past on the way to the fridge. A grocery bag lands because both hands were full. Each placement was the locally cheapest option at the moment it happened. Six months later the counter is a single flat surface holding a coherent kitchen things pile, a coherent mail things pile, and a coherent car things pile, three unrelated collections, physically adjacent, sorted only by "nearest available flat surface at time of arrival."

VideoCoachScreen.tsx at 1,678 lines is that counter. Camera lifecycle state landed there because the camera ref was already in scope. Phase marking state landed there because the timestamp from the camera was already in scope. Playback state landed there because, same reason. Every individual placement was the path of least resistance. The file is not disorganized; it's organized by proximity, which is exactly the wrong organizing principle once the surface gets big enough that "nearest" stops meaning "related."

The fix isn't to buy a bigger counter (a "cleaner" 1,678 line file with better comments). It's to notice that keys, mail, and groceries were never the same category, and to give each one a drawer that matches what it actually is.

What's actually happening.

Why the file grows this way, mechanically.

React's local useState is the cheapest possible way to remember something. It costs one line, no plumbing, no new file, no decision about ownership. Every time you're adding a feature to an already large component, the marginal cost of reaching for state that's already in the file is close to zero, and the marginal cost of lifting state out, defining a hook's return shape, and wiring props is real and immediate. Locally, reaching into the existing pile always wins. This is true on day one when the file is 80 lines and still true on the day it crosses 1,678, the local incentive never flips, which is exactly why nobody notices the moment it should have.

This is the mirror image of what you already do well. Look at frameExtractionService and poseAnalysisService: cache aside pattern, on disk backing, the latter with exponential backoff retry. Those services never got a chance to accumulate unrelated concerns because a class boundary makes "does this method belong on this class" a question you're forced to ask before you write the line, the file's shape resists sprawl. A React component's shape doesn't resist anything. useState doesn't ask what family the state belongs to. That's not a criticism of hooks; it's just the fact that explains why your service layer stayed clean while your screen layer didn't, without it being about ability at all.

Finding the real seams: the state/effect graph.

Here's the concrete technique. List every useState (and useRef that holds meaningful state, not just a DOM handle) in the file down one axis. List every useEffect, event handler, and callback down the other. Draw an edge wherever a handler reads or writes a piece of state. Do this for real, on paper, in a spreadsheet, or in a scratch markdown table. Don't do it from memory; memory is exactly what convinced you the file was one big continuous thing.

For a screen shaped like VideoCoachScreen.tsx, camera lifecycle, phase marking, playback, the honest graph looks like this:

Three clusters, two bridges, the bridges are the only interface you need to design.

Two things fall out of doing this for real, on your own file, instead of trusting the mermaid diagram above (which is illustrative, not your actual code, draw your own from the real hooks):
The graph is not connected. It's three (or four, or five) dense clumps with a handful of thin edges between them. That's the signal a line count metric can never give you: it tells you where the seams are, not just that the file is "too big."
The bridges are small and specific. In the sketch above, phase marking needs to know "is the camera ready" (a boolean) and "where is playback scrubbed to" (a position), nothing else about either cluster's internals. That's the entire interface you have to design when you split. Not "refactor the whole screen", design two narrow contracts.

This is the same move as L03's commit history classification, applied to structure instead of time. There you ask "which lines change together historically"; here you ask "which state and effects are wired together right now." They usually agree, and when they don't, the graph is the more trustworthy signal because history can be noisy on a young file.

Prop drilling is the same tell from outside the file.

If VideoCoachScreen renders a deeply nested tree and passes currentPhase through two layers of purely structural wrapper components to reach a leaf that's the only consumer, that's not a props problem to fix with useContext. It's the same signal as the disconnected graph, just visible from the render tree instead of the hook list: the data has a natural home closer to where it's consumed, and the intermediate layers are only touching it because they're in the path, not because they need it. Context would silence the symptom (no more visible drilling) without answering the actual question, which is where does this state actually belong. Fix the boundary, and the drilling usually disappears on its own because the state is now declared where it's used.

A real cut, in order.

Say the phase marking cluster is the one you're extracting. Here's what "pure rules, then hooks, then presentation" looks like concretely, matching the technique from L06:

Step 1, pure rules. Anything in the cluster that's "given this data, is this allowed / what's next" with no useState, no timers, no refs, comes out first as plain functions:

This step alone is shippable, nothing in the screen changes behavior, you've just moved logic that used to live inline in a handler into a tested, importable function. You can land this PR by itself.

Step 2, the hook. Now the state and the effects that manage it move into their own hook, calling the pure rules instead of reimplementing them inline. usePhaseMarking.ts (133 lines, already in your codebase) is what this looks like when it's done, a hook that owns currentPhase and phaseMarks, exposes and currentPhase, and internally calls canMarkPhase/nextPhase from step 1:

The screen now calls and gets back three things instead of managing five pieces of state and two effects inline. Also shippable alone, the screen's render output is unchanged, only where the state lives has moved.

Step 3, presentation. Only after the logic has somewhere real to live does it make sense to pull the JSX for phase markers into its own component, now that it's a thin consumer of the hook's return value rather than a place where logic and markup were interleaved. This step is the safest of the three and often the most tempting to do first, resist that; splitting presentation before the state has a home just moves the tangle into more files.

At the end of all three steps, VideoCoachScreen.tsx is holding usePhaseMarking, useCameraLifecycle (already extractable the same way), and a playback hook, and its own body is composition: layout, and wiring the return values of hooks into presentation components. That's the destination, not a shorter file for its own sake, but a file whose job has changed from "own everything" to "arrange three things that each own themselves."

The workflow (copy this).
List every useState/useRef(state bearing) and every useEffect/handler/callback in the god component. Don't skip this by "just knowing" the file, you're testing whether your mental model matches the code.
Draw the edges. For each effect/handler, note every state variable it reads or writes. Do this as a table if a diagram feels like overkill; the content matters, not the format.
Find the clumps and the bridges. You're looking for dense sub graphs connected by a small number of edges. If everything touches everything, the component may genuinely be one linear process, see "When this is wrong" below before proceeding.
Name each clump using the test from L02. If you can't name a clump without "and," it's not one concern yet, keep looking or accept it's two clumps you haven't separated on the graph.
Design the bridges first, before writing any extraction code. The bridge in the example above was two values: a boolean and a position. Write down what each bridge actually needs to carry, this is the entire public interface of the split, and it should be small.
Extract pure rules for the first clump. No React. Write the functions, and if you're following L06, let a test justify the cut. Ship this alone.
Extract the hook, calling the rules from step 6. The hook's state and effects should now be exactly the clump's edges from step 2, nothing more. Ship this alone.
Extract presentation last, now that it's thin. Ship this alone.
Repeat for the next clump. Each clump gets its own three step pass; they don't have to happen in the same week.
Check the screen's remaining body. When you're done, it should read like a table of contents, hook calls and composed JSX, not like logic. If it still has a useEffect doing real work, you have another clump to find.

When this is wrong.

A file can be 1,678 lines and be doing the right thing. The test is the graph, not the length: if you build the state/effect graph and it comes back fully connected, every piece of state touched by nearly every effect, in a chain rather than clumps, you're looking at one linear process, not several concerns sharing a file. A wizard with twelve steps sharing a single answers object that every step reads and writes. A form where every field's validity depends on three other fields. A state machine's transition table, where the whole point is that everything is reachable from everything. In those cases, splitting by arbitrary boundary (say, "steps 1 4 in one file, 5 8 in another") doesn't reduce tangling, it relocates the same fully connected graph into two files that now also need to synchronize with each other, which is strictly worse: you paid L01's permanent costs, an edge, indirection, two names to keep straight, and bought back nothing, because the coupling was never optional in the first place.

The diagnostic move is the same one this lesson teaches: draw the graph before you conclude anything. A long file with a connected graph is long because the problem is long, not because the file needs a haircut. Length is a symptom you can act on wrongly in either direction, treating a naturally connected process like a bag of unrelated concerns is as much a mistake as treating three tangled concerns like one continuous thing. VideoCoachScreen.tsx earns the split because camera ready, phase marked, and scrub position genuinely don't need each other most of the time. A wizard earns staying whole because every step's validity is a function of the same shared object, all the way through.

Produce the artifact.

Take VideoCoachScreen.tsx (or whichever file in your own codebase is currently the god component) and actually build the graph, don't extrapolate from the diagram above, which is illustrative only. Concretely:
Open the file and list every useState call and its name in one column.
List every useEffect, onXxx handler, and useCallback in a second column.
For each item in column two, note which items in column one it touches (read, write, or both).
Render it as a table or a quick mermaid graph like the one above, using your actual names.
Circle the clumps. Count the bridges, write down, in one sentence each, what each bridge actually carries.
Pick the smallest clump. Do step 6 8 of the workflow on it this week: pure rules extracted and tested, hook extracted, presentation extracted. Land three small PRs, not one big one.

You now have a real answer, for your own file, to "where do I split this", grounded in what the code does, not in a line count rule.

Pitfalls.
Splitting by file size instead of by graph. Chopping the file in half at line 850 because that's the midpoint produces two files that both still need each other for everything, which is L09's "boundary that costs without benefit" from day one.
Extracting presentation first. It feels like the safe, obviously correct move (it's "just JSX"), but if the state and logic underneath are still tangled, you've split markup off from a mess and left the mess exactly as tangled, now viewed through an extra layer of props.
Designing the bridge interface after writing the extraction, instead of before. If you don't know in advance that phase marking only needs a boolean and a position from the other two clumps, you'll accidentally pass the whole camera object through, and the "split" component now depends on everything the god component did.
Treating every long file as a god component. Run the graph test before proposing a split, see "When this is wrong."
Stopping after step 1. Extracting pure rules and calling it done is real progress, but if the state and effects are still sitting in the screen, you've only removed the logic that was easiest to remove, not addressed the actual clumping.
Doing all three steps for all three clumps in one PR. Each step for each clump is independently shippable; batching them back together defeats the entire point of ordering the split this way, which is to keep every intermediate state of the codebase working.

Common misconception.
"The problem is the file is too long, I'll break it into three files of roughly equal size and it'll be fixed."

Length is what you can measure without reading the code; tangling is what actually costs you (bugs when touching one concern breaks another, tests that need the whole screen mounted to test one handler, onboarding time for the next person). A three way even split guarantees nothing about whether those costs go away, it only guarantees three shorter files, which might each still be fully coupled to the other two. The graph is the only thing that tells you whether a split will actually reduce coupling or just relabel it.
"If I extract a custom hook, I've fixed the god component."

One hook extracted from a 1,678 line file that still has four other tangled clumps in it is progress on one clump, not a fixed file. Check the remaining body against the workflow's step 10 before declaring victory.

Check yourself.

Your team lead says "just split VideoCoachScreen in half, one file for the top half of the JSX and one for the bottom." What's wrong with this instruction, and what would you propose instead?

Splitting by position in the file (top half / bottom half of JSX) has no relationship to the state/effect graph, the top and bottom halves of the render output can both depend on the same tangled state underneath. It would produce two files that still need to share most of their state via props or context, adding L01's costs without reducing coupling. Propose building the state/effect graph first, finding the actual clumps, and splitting along those instead, even if that split doesn't correspond to a clean visual "top half, bottom half" in the JSX.

You build the graph for a 900 line "OnboardingWizard" component and it comes back as one long chain, every step's effect reads the shared answers object, and steps validate against each other. What should you conclude?

This is the "when this is wrong" case: a fully connected graph on a linear process (a wizard) means the length is a symptom of the problem being long, not of hidden unrelated concerns. Splitting it by step would relocate the same coupling into multiple files without removing it. Leave it as one file, or extract only the parts (if any) that turn out to be genuinely optional cross step concerns, most wizards don't have any.

Why extract pure rules before the hook, rather than going straight from "tangled screen" to "extracted hook"?

Extracting the hook first without first pulling out the pure decision logic means the hook inherits whatever mixing of "deciding" and "remembering" already existed in the screen, you've moved the tangle, not resolved it. Pure rules extracted first are trivially testable with no React involved at all, and writing them forces you to state the actual decision (canMarkPhase) precisely, which is exactly the naming discipline from L02. The hook that follows then has a clean dependency to call instead of reimplementing the decision inline.

What's the concrete difference between prop drilling as a problem and prop drilling as a symptom?

As a problem, the instinct is to add useContext or a global store, which removes the visible drilling but doesn't move the data closer to where it's used or needed, the underlying ownership question is unanswered. As a symptom, prop drilling is telling you that a piece of state's current home (usually the god component) is not where it's consumed, and the fix is to find the natural owner via the same state/effect graph technique, not to build a wider pipe for the same value to travel through.

Why must each extraction step (rules, then hook, then presentation) be independently shippable, rather than landing all three as one PR?

Independent shippability means the codebase is never in a half refactored state for longer than one review cycle, each step is small enough to review and revert on its own, and if step 2 turns out to be wrong (the hook's shape doesn't fit), you haven't also bundled in step 3's changes that now need to be untangled from the mistake. It's the same reversibility principle from L01 applied to the sequence of the split itself, not just to the decision to split.

Terms used.

See the dictionary for: boundary, coupling, cohesion, seam, extraction, hook, colocation.

Going deeper.
L06, Extract for a Seam: the testing rationale behind pulling canMarkPhase style rules out first.
L04, The Four Shapes: the hook/component/screen/service taxonomy this lesson's split produces.
L09, Boundaries Under Change: what happens when a split like this one erodes later, pass through props, circular imports, and when merging back is the right call././refactoring/ index.md: general technique for restructuring working code without changing behavior././react/ index.md: hooks, rendering, and component design in more depth././staff level thinking/ index.md: on judging which structural decisions are load bearing versus cosmetic.


Part 13. Boundaries Under Change.

Boundaries Under Change.
A boundary is a bet about what will change together. When requirements move and the boundary doesn't, you keep paying the cost and stop getting the benefit, and the fix is usually to undo the split, not to defend it.

Tier: Expert
Lesson handle:

TL;DR.
A boundary that was correct on the day you drew it can become wrong without you doing anything, requirements move, the split stays put, and you're stuck paying rent on a decision the world already voted against.
The worst state isn't "no boundary" or "good boundary", it's a stale boundary, where you still pay every cost from L01 (the import edge, the indirection, the name to keep honest) and get none of the benefit that justified it.
Four concrete symptoms to memorize, because they show up long before you consciously notice anything is wrong: pass through props, a hook with five plus arguments, a circular import, and the quiet one, you can't touch module A without also opening module B.
Circular imports aren't a syntax problem, they're a boundary problem wearing a stack trace: two modules that were cut apart are still, in truth, one thing, and JS/TS module init order will eventually hand you undefined for it.
Merging two modules back together is not admitting defeat. An existing split is evidence that someone, at some point, thought it was a good idea, nothing more binding than that.
Ben's four screens unreachable from App.tsx, and the one line PerfectPhaseDetailScreen.tsx importing a component that no longer exists, are boundaries that outlived the thing that used to call them. Nobody deleted the wall after the room behind it was demolished.
This lesson is not "prefer merging." Churn has its own cost. Reverse a boundary because it's producing bugs or blocking a specific change you need to make, not because it merely offends you on aesthetic grounds.

Intuition.

Think about a load bearing wall in a house you're renovating.

The wall was put up for a reason, maybe it held up the floor above, maybe it separated the kitchen from a room that used to be a nursery. Whoever built it had a fact about the house in mind. Ten years later the floor plan above has changed, the nursery is now a home office, and the wall is still there, except now it's not load bearing anymore, it's just in the way. You still pay for it: it eats floor space, it blocks the light, you still have to walk around it every day. But it isn't holding anything up. The fact that justified it is gone, and the wall doesn't know that.

Software boundaries decay the same way, except worse, because nobody can see the wall. A module boundary is invisible until you try to change something and discover you can't move one file without moving three others, or the import graph refuses to resolve because two files each need something from the other. At that point the boundary isn't neutral, it's actively taxing you for a decision that used to be right.

The renovation instinct is the right one here too: you don't defend a wall because a contractor once had a reason to put it there. You ask whether the reason still holds. If it doesn't, you take the wall out, and that's not failure, that's the second half of the same competent renovation.

What's actually happening.

The boundary was a hypothesis, and hypotheses expire.

Every split you make, a hook pulled out of a screen, a service split off from a component, a shared utility factored out of two call sites, is a bet about the future: these two things will change independently, and this shape will make that easier. L01 already told you cost is certain and benefit is conditional. This lesson is about what happens after the condition stops holding.

Requirements don't announce that they've invalidated your bet. A boundary that was right in March can be wrong in September because:
A feature that used to belong entirely in the child now needs something from the parent's context, so data starts flowing sideways.
Two "clearly separate" concerns turn out to need to be updated in lockstep every single time (this is L03's "changes together" test, applied after the fact instead of before).
The thing that used to call your module gets deleted, rewritten, or replaced, and nobody tells the module.

None of these show up as a compiler error. They show up as friction, and the friction has a small, memorizable vocabulary.

The four symptoms.

1. Pass through props. A prop enters a component, is not used by that component, and exists solely to be handed to a grandchild. One layer of pass through is sometimes fine, React's composition model expects some of it. But when you find onPhaseSelect, videoRef, and isRecording all threading through a component that reads none of them, that component is sitting in the wrong position on the tree. The boundary between "owns this state" and "renders with this state" has drifted away from the actual component hierarchy. The fix usually isn't a new abstraction, it's moving the component, or lifting the state to where it's actually consumed, so the prop travels one hop instead of three.

2. The five argument hook. A hook that takes isn't badly named, it's badly scoped. A hook signature is an interface, and an interface with five unrelated positional parameters is telling you the hook doesn't own enough state to be self contained, it's a bag of glue code standing between two things that actually want to talk to each other directly. Compare this to usePhaseMarking.ts in Ben's codebase (133 lines), a hook that owns its own state and exposes a handful of actions, not five raw dependencies threaded in from outside. When a hook's argument list grows every time a caller needs one more thing, the hook is being asked to mediate a relationship it doesn't actually own.

3. Circular imports. This is the sharpest symptom because JavaScript and TypeScript will not stop you at the boundary, they'll let you write the cycle, and then hand you a bug at runtime. Say imports a type from, and frameExtractionService.ts imports a constant from poseAnalysisService.ts:

Depending on which file gets imported first by the module graph, one of these two exported bindings can be undefined at the moment the other module's top level code runs, because ES module (and CommonJS) circular resolution returns a partially initialized module object. You'll see in a stack trace and go looking for a null check, when the actual defect is upstream: these two files were cut from one thing, and the cut line was in the wrong place. The fix is never "add an optional chain here", it's "merge these back, or extract the one shared piece (the threshold constant, or the cache) into a third module that both of you import and neither of you writes to."

4. Never changing A without opening B. This is the quiet one because it produces no error, no lint warning, no stack trace, just a pattern in your own behavior that you have to notice on purpose. If every time you touch VideoCoachScreen.tsx you also open usePhaseMarking.ts, and every time you touch usePhaseMarking.ts you also open VideoCoachScreen.tsx, the boundary between them isn't doing its job. It's the runtime version of L03's git log audit, except you don't need history for it, you can catch it live, in the moment you reach for the second file.

A healthy boundary has traffic in one direction across a narrow interface; an eroded one has traffic both ways, growing.

Why merging back is not defeat.

There's a reflex to treat an existing split as sunk authority, someone designed it, so reversing it feels like criticizing that person's judgment (even when that person is you, six months ago). Resist this. An existing boundary is evidence of exactly one thing: at the time it was drawn, someone believed it would pay for itself. That's not a verdict, it's a hypothesis with a timestamp. Code review, PRs, and design docs get archived as artifacts of intent, they were never meant to be permanent proof that a shape must stay.

Concretely: if usePhaseMarking.ts and useContextCollection.ts, currently two clean hooks, started needing to read each other's state on every call, the correct move is not to invent a shared context provider to route data between them. It's to ask whether they're actually one hook now, and if so, merge them, then re split later if the reasons that justified separating them originally return. Merging is reversible in exactly the way splitting was: you can always split again once there's a second real caller (see L07) or a real seam to test (see L06).

Ben's screens: boundaries that outlived their caller.

Four screens in Ben's app are unreachable from App.tsx, dead code, not deleted. And PerfectPhaseDetailScreen.tsx is a single line, importing a component that doesn't exist:

This isn't a bug in the sense of "wrong logic." It's a boundary that used to have two live ends, a navigator that routed to this screen, and a component this screen rendered, and one end (the navigator route) was removed while the other end (the file) stayed behind. The file is a wall left standing after the room it enclosed was torn out. It costs exactly what L01 said every boundary costs: an import graph edge (to a component that isn't there, so it's actually a broken edge), a name someone has to reason about ("wait, is this screen used?"), and two halves that have now drifted so far apart one of them doesn't compile.

The lesson these four files teach isn't "delete dead code" (that's a hygiene lesson, and it's real, but it's smaller than this one). The lesson is: a boundary's validity is tied to both things it connects, and when either end changes, the boundary needs to be re evaluated, not left to fossilize. Nobody re evaluated these when the router changed. That's the actual failure, not the dead file, the missing check in.

Merging back, concretely.

Say VideoCoachScreen.tsx and a hypothetical useCameraLifecycle.ts have drifted into the "never change one without opening the other" pattern, the hook was extracted early (correctly, per L08's ordering: pure rules, then hooks, then presentation) but camera lifecycle and phase marking state turned out to be more entangled than expected, so every camera lifecycle change now needs a phase marking read, and vice versa.

Before:

After, merge the phase aware parts back into the screen (or into usePhaseMarking, wherever the state actually lives now), and leave useCameraLifecycle owning only what a camera needs to own:

The five argument hook is gone not because you added an abstraction, but because you removed one, you let the camera hook own only camera concerns, and let the screen do the composing that the hook was doing badly.

The workflow (copy this).
Watch for the four symptoms as you work, not on a schedule. Pass through props, a hook signature that's grown a parameter every few weeks, a circular import error, or noticing you opened a second file you didn't plan to touch.
When you see one, ask what changed, not "was this always bad," but "what requirement moved that made this boundary stop fitting." If nothing changed and it was always awkward, that's a different lesson (L02, L08); this lesson is specifically about drift.
Check whether both ends of the boundary still exist and still agree on the contract. For a circular import: which module actually owns the shared thing? Extract it to a third file, or pick a direction and make one side own it. For a dead caller boundary (Ben's four screens): does anything still call this? If not, the boundary isn't wrong, it's orphaned, delete the callee, don't "fix" it.
Merge before you redesign. The cheapest reversal is collapsing the two pieces back into one file and seeing what falls out. Don't reach for a new intermediate abstraction (a context, a mediator, an event bus) to patch a boundary that's fighting you, that adds a fifth thing to maintain on top of the two that already don't fit.
Re split later only when a new, specific reason appears, a second real caller, a seam you need for a test, a concern that's grown enough lines to be its own story. Don't pre emptively re draw the same line "to be safe."
If you decide to leave the boundary as is, say why, even just to yourself in a commit message: "leaving useCameraLifecycle five argument for now, splitting further would require redesigning phase state too, not doing that today." That sentence is what turns "I didn't get to it" into "I made a call."

When this is wrong.

Churn has a cost too, and this lesson can be misused to justify reversing every boundary that merely feels inelegant.
Don't reverse a split just because it's imperfect. A hook with four arguments that's stable, well named, and hasn't grown in three months is not a five argument hook in training, it might just be a hook that legitimately needs four things. The symptom is growth and friction, not argument count in isolation.
Don't merge modules mid feature just because you noticed drift. If you're three days into a deadline and you spot a stale boundary that isn't currently causing a bug, write it down and come back, reversing structure under time pressure produces the same "locally correct, globally wrong" accretion that created L08's god component in the first place, just in the merge direction.
A circular import that TypeScript resolves cleanly and that never manifests as runtime undefined (e.g., two files that only import types, which get erased before runtime) is a lint annoyance, not this lesson's failure mode. Don't spend an afternoon untangling something that was never going to break.
If the "quiet symptom", never changing A without B, is because A and B are legitimately one concern that you split for file length reasons alone, the fix might not be "merge back" so much as "admit they were never two things," which is a slightly different diagnosis (closer to L02: you found a line range, not a boundary) but the remedy converges on the same action.
Reverse what's actually producing bugs or blocking a change you need to make right now, not every boundary you'd draw differently in hindsight. Hindsight is not evidence of decay; recurring friction is.

Produce the artifact.

Pick one file pair in Ben's codebase (or any codebase you're in) where you already suspect drift, a good candidate is anything between VideoCoachScreen.tsx and one of its extracted hooks, or the frameExtractionService.ts / poseAnalysisService.ts pair, given they already share a caching pattern per L07.
Open both files side by side.
For one week (or retroactively, via on both files), note every commit that touched both files in the same change.
For each such commit, write one line: what changed, and which file it "really" belonged to.
If more than half the joint commits say "really belonged to the same file," that's your evidence, draft the merge (even just in a scratch branch) and see how much of the plumbing between them disappears.
If the joint commits are actually unrelated reasons (one is a bug fix, one is a feature), the boundary is probably fine and you've got coincidental co location, not decay, leave it.

Pitfalls.
Treating a circular import fix as "add and move on." The lint rule is reporting a real structural fact. Silencing it doesn't remove the module init order hazard, it just hides the warning that would have told a teammate about it.
Fixing the symptom instead of the boundary. Adding an optional chain  around the circular import undefined makes the crash go away without fixing the reason it can be undefined, the next refactor re triggers it in a new place.
Confusing "this boundary is old" with "this boundary is stale." Age isn't the signal. A ten year old boundary that nobody's had a reason to reconsider because nothing around it changed is fine. Staleness is about the world moving and the split not moving with it, not about elapsed time.
Deleting the dead screen without checking why it went dead. PerfectPhaseDetailScreen.tsx importing a nonexistent component might mean "this feature was cut," in which case delete the screen and its route. It might instead mean "this component was renamed and one caller was missed," in which case the fix is a one line import path, not a deletion. Check before you act, the two failure modes look identical from the stack trace alone.
Re splitting immediately after merging, out of anxiety. If you merge two files and it feels good for a week, don't second guess it back apart preemptively. Wait for the next real reason.

Common misconception.
"If I made a boundary once, un making it is admitting I was wrong."

No, it's admitting the world changed, which it does constantly and without asking permission. The engineers worth learning from reverse decisions in both directions regularly, and treat each reversal as evidence the codebase is being actively maintained, not evidence of a mistake. The actual mistake is the boundary nobody re checks, like a screen still wired into a route table years after the feature was cut.
"A five argument hook just needs better types (an options object)."

An options object hides the count, it doesn't reduce the coupling. has exactly the same five way dependency as the positional version, you've made the call site tidier and the actual problem (the hook doesn't own enough to stand alone) completely invisible to the next person who has to add a sixth thing.

Check yourself.

You find a circular import between two service files. What's your first diagnostic question?

Not "how do I break the cycle", first ask "what's the one thing both files need, and which of them should actually own it?" Usually one file is importing something that conceptually belongs to a third, smaller module (a constant, a type, a cache) that neither original file should own alone. Extract that piece first; the cycle usually resolves itself once the shared thing has its own home.

A teammate says "this hook takes six arguments, let's wrap them in a config object." What's the risk in doing only that?

You reduce the visual noise at the call site without reducing the coupling. The hook still depends on six independent things owned elsewhere; the object just launders that fact past a code reviewer's eye. If the goal is to actually fix the boundary, the object needs to be a smaller number of things the hook could plausibly own itself, not a stapled together description of everything it currently touches.

You notice you've opened VideoCoachScreen.tsx and usePhaseMarking.ts together for the last four PRs. Is that proof the boundary is wrong?

It's strong evidence, not proof, check what each of those four changes actually was. If all four were "add a new phase type, which needed a new case in the screen's render and a new state value in the hook," that's real coupling: the boundary should probably move or merge. If the four changes were coincidentally unrelated (a styling tweak in the screen, a bug fix in the hook, twice each, by chance), it's noise. The tell from L03 applies here too, bucket by why, not by which files.

Why is a dead, unreachable screen file a "boundary" problem rather than just dead code?

Because the file itself might be fine, the defect is that nothing re evaluated the boundary between "router" and "screen" when the router changed. Treating it as pure hygiene (just delete it) fixes the symptom but not the process gap: nobody has a habit of checking, when a route disappears, whether its screen and any hooks/services it uniquely used should go with it. The fix worth internalizing is the check, not just the deletion.

Your linter allows the circular import (types only, erased at compile time). Do you still need to fix it?

Not urgently. A type only cycle can't produce the runtime undefined failure this lesson describes, because there's no value binding involved at module init time, TypeScript strips it before anything runs. It's worth a mental note (it can turn into a value level cycle later if someone adds a runtime export to either file), but it's not the emergency a value level cycle is.

When is reversing a boundary itself a mistake?

When the churn costs more than the drift did, reversing mid deadline, reversing something that isn't currently causing a bug or blocking a change, or reversing purely because it looks inelegant in hindsight rather than because it's measurably fighting you. The bar is "producing bugs or blocking a change," not "I'd draw it differently today."

Terms used.

See./dictionary.md for: boundary, coupling, seam, module init order, circular import, pass through props.

Going deeper.
L01, A Boundary Is Not Free, the cost side of the ledger this lesson is closing out.
L03, One Reason to Change, the "changes together" audit, applied here after the fact instead of at design time.
L07, Premature Abstraction, the sibling failure mode: a boundary that was wrong from the start, not one that decayed.
L08, The God Component, the split in order recipe this lesson's merge back sometimes has to partially undo.
L10, Designing for a Team, what it costs a team, not just you, when stale boundaries aren't re checked././refactoring/ index.md, the general discipline of reversible structural change, of which boundary reversal is one instance././debugging/ index.md, for the circular import as runtime bug case specifically: treating a structural defect as a debugging problem first, then a design problem.


Part 14. Designing For A Team.

Designing for a Team.
Structure is the only documentation nobody can skip, so the question isn't "is this file organized," it's "what will the next person's fingers do without thinking."

Tier: Master
Lesson handle: L10 designing for a team

TL;DR.
A codebase teaches by example whether you want it to or not. Your six consistent services in train the seventh author silently; your twrnc in 9 files vs StyleSheet.create in 23 split trains new code to go either way, forever.
You cannot review every decision with the same intensity, and you shouldn't try. Some boundary decisions are load bearing (public surface, singleton ness, who else depends on this) and some are cosmetic (which folder, what the file is called). Spend your attention on the first kind.
Making the right structure easy to follow beats writing a rule about it. A barrel file, a template folder, and a working example someone can copy paste all outcompete a paragraph in a wiki that nobody reads before their first PR.
Enforcement should be rare and pointed. One lint rule on the boundary that actually matters (e.g., "don't import from into ") does more than ten rules nobody remembers, and a rule nobody can explain gets routed around by copy pasting the violation elsewhere.
The review question that scales is "what change would this make hard?", not "is this how I'd have written it." If you can't name a concrete future change this boundary blocks or unblocks, you don't have a real opinion yet, you have a preference.
This lesson is about coordination cost. A two person project, or a codebase you're the sole author of, like most of SnowboardingExplained right now, has none to speak of. Applying team scale process there is its own kind of overcomplication.

Intuition.

Think about walking into someone else's kitchen versus your own. In your kitchen you know where the good knife is because you put it there. In a friend's kitchen you open three drawers before you find a spatula, not because your friend organized badly, but because their organization encodes their habits, and you can't read those habits, only the drawers.

Now imagine six people share that kitchen. If five of them put pots in the pot cabinet and the sixth started keeping pots under the sink because that's where they kept them at their old place, nobody would notice for weeks, until someone needs a pot mid recipe and can't find it, and by then there are pots in both places, and the next new roommate has no idea which is "correct" because both look equally established.

That's what frameExtractionService and poseAnalysisService are doing right now, structurally, they are two pots correctly in the pot cabinet, and their cache aside shape plus retry with backoff shape is the label on the drawer. A new service written next month can either look at those two, notice the shape, and slot in, or it can look at nothing, invent its own shape, and now there are three drawers for the same kind of thing. Nobody enforced the first two service authors' consistency with a rule. It happened because the second author (probably also you, six weeks apart) looked at the first file before writing the second. That's the entire mechanism this lesson is about: what does the next author see, and what does what they see make easy versus hard.

The twrnc/StyleSheet.create split is the same kitchen with the labels torn off. Nine files reach for one drawer, twenty three reach for the other, and both are perfectly serviceable spatulas, the problem isn't that either choice is wrong, it's that a codebase with two live conventions and no marked "correct" one is a coin flip for every future file, and coin flips compound. In five more files it'll be 11 and 25, and the split will never resolve on its own, because resolving it costs someone an afternoon and a decision nobody was assigned to make.

What's actually happening.

Structure is documentation with 100% read rate.

Every other kind of documentation is optional to consult. A comment can be skipped. A README can be stale and ignored. A wiki page can be three reorganizations out of date. But nobody can skip looking at the file they're about to edit next to, it's the one artifact that's in front of every contributor's eyes at the exact moment they're making a decision your rule would have tried to influence.

This is why the six services matter more than any paragraph you could write about them. Look at what they actually teach, silently, to a seventh author:

The first three are genuinely different shapes solving genuinely different problems, and a seventh service author who reads them absorbs, without being told: "singletons here hold real state or coordinate real async work; pick the shape that matches what you're modeling." That's a correct and valuable lesson, taught by example. videoMetadataService teaches something too, though, it teaches that wrapping stateless functions in a class is an acceptable style here, and the next stateless function service will copy that unnecessary ceremony because it's what it saw, not because anyone decided it was right. (This is the L07 premature abstraction and L01 cost of a boundary point wearing a different hat: the class costs an instantiation, a this, and a reader's assumption that state might live there, for zero benefit.) Structure teaches the good and the accidental with equal authority, because it doesn't come labeled.

The two kinds of decision: cheap and expensive.

The reason you can't (and shouldn't) review every structural choice with equal weight is that boundary decisions come in two kinds, and only one kind is expensive to get wrong.

Cheap, not worth a comment:
Which folder a file lives in, when nothing outside the feature imports it directly (an IDE rename/move fixes this in one keystroke, per L05's colocation argument).
What you call an internal helper that nothing outside its own module calls.
Whether a component is 40 lines or 90, if it has one clear reason to change (L03).

Expensive, worth real attention:
Public surface, what a module exports. Every export is a promise to every future caller. returning a PoseResult is a contract; widen it later (add a field, change a shape) and every consumer needs auditing. A file's internal organization can be rewritten in an afternoon; its exports can't be, once three other files depend on them.
Singleton ness, whether something is a class instantiated once at module scope, holding state that outlives any component. globalCameraManager and voice are correctly singletons because a camera handle and a subscriber list are supposed to outlive individual screens. But a singleton is also the hardest thing to undo, because "outlives a component" quietly becomes "outlives a test," "outlives a navigation reset," "outlives a logout." Reversing a singleton later (L09) usually means touching every call site, because callers stopped thinking of it as something that could have more than one instance.
Shared module consumer count, how many other files import this thing. A module with one consumer is basically private, whatever folder it's in; you can gut it and rewrite it and nobody outside itself notices. A module with six consumers is now a piece of shared infrastructure whether you meant it to be or not, and every future change to it has to reason about all six. This is the exact number that turns L07's "wait for the third caller" into a live tripwire: the day a second, unrelated caller shows up is the day the review bar for that file should visibly go up.

None of these three show up in a file's location or its line count. That's the whole point of separating cheap from expensive, a reviewer who spends energy debating folder names has budget left for nothing, while a reviewer who waves through a new export on a six consumer module because "it's a small change" just widened a public contract for free.

Making the right thing the easy thing.

Given that people default to whatever's in front of them, the fix is not a rule that says "please be consistent", it's removing the decision by making the wanted shape the path of least resistance.

A barrel with intent, not just re exports. A barrel file ( re exporting everything from the folder) does more than shorten imports, it's the one file a new contributor is likely to open to see "what services exist," and its export list is a table of contents that costs nothing to maintain if you add to it the moment you add a service. It also gives you a single place to not export something, an internal helper the barrel omits is a boundary enforced by omission, no lint rule required.

A template folder for the shape you want repeated. If cache aside with retry is a pattern worth repeating (and given frameExtractionService and poseAnalysisService both landed on it independently, it evidently is useful, even though L07 says correctly not to extract a shared base class from just two instances), a that a new author copies and fills in beats writing the pattern from memory. Copying a working example produces consistency as a side effect; describing the pattern in prose produces consistency only in authors who read carefully and remember. A template is the boundary equivalent of a code snippet, cheap to make, and it's consulted at exactly the moment it's useful, unlike a wiki page.

One lint rule, aimed at the boundary that actually matters. Not a style rule, ESLint's (or a small custom rule) enforcing the one edge that, if crossed, causes real damage:

This single rule protects the one thing that, if it broke, would produce a circular import and the module init undefined failure mode from L09, a service importing a screen creates exactly the cycle that surfaces as baffling runtime errors weeks later. It says nothing about twrnc vs StyleSheet.create, because that split, while messy, has never once caused a bug; it costs a beat of "which one is this file using" and nothing more. Spend the lint budget where the failure mode is expensive. Prose, a one paragraph note in a README, not a wiki nobody opens, is the right tool for the twrnc/StyleSheet question, because the fix there is "eventually pick one and do a mechanical pass," not "enforce on every PR."

A template only helps if the reviewer treats deviations as data, not decree. If someone copies the template and then genuinely needs a different shape, that's information the template was wrong for their case, the response is to either update the template or accept that this one module is legitimately different, not to force it back into the mold. A convention that can't bend for a real exception is exactly the kind that gets routed around (see When this is wrong, below).

Reviewing well means asking what a boundary would make hard.

The load bearing review question is not "would I have organized this the way you did." It's:
What change would this boundary make hard? And what's the alternative you'd accept?

This does two things at once. First, it forces the reviewer to name a concrete future change, not a vague aesthetic complaint. "I don't love that this is a class" is not a review comment; "if we ever need two poseAnalysisService instances, say, analyzing two videos concurrently in a comparison view, this singleton makes that a rewrite, not a parameter" is one, because it names the exact change the current shape blocks.

Second, and this is the part people skip, it demands you name the alternative you'd accept, not just the problem. "This should be more flexible" is not actionable. "Export a factory  instead of a bare singleton, and keep the current module level as the default export for existing callers" is a review comment someone can act on in twenty minutes, and it's honest about the cost: one extra layer of indirection, for a "what if" that may never arrive (which, per L01, is a real cost paid against a probabilistic benefit, so the reviewer should also be willing to hear "not yet" and mean it).

Applied to the twrnc/StyleSheet.create split, the question surfaces something useful: neither choice makes any single change hard today. What it makes hard is onboarding, a new contributor has no signal which one to reach for, and every PR they open is a coin flip the reviewer either has to correct (expensive, every time) or let ride (and the split widens). The fix that question implies isn't "convert everything to one", that's an expensive, low value, high conflict mechanical change exactly like the one L05 warns against for folder reorgs. It's "pick the default for new files, write the one sentence that says so, and let 32 existing files be what they are."

A missing default doesn't cause harm directly, it just guarantees the next coin flip goes to whichever pattern was visible last.

The workflow (copy this).
Find the actual teaching examples already in the codebase. Before writing any rule, look at what's already consistent and ask why. Your six services are consistent because each new one was probably written with the others open in a neighboring tab, that's the mechanism, not a rule anyone stated. Name it, so it survives you forgetting to do it by habit.
Sort recent boundary decisions into cheap and expensive. For the last handful of new files or modules, ask of each: does this export something more than one other file will import? Is it a singleton holding state? If no to both, it's cheap, leave it alone, don't comment on it in review. If yes to either, it's expensive, that's where your attention goes.
For each expensive boundary, write the alternative you'd accept, not just the objection. If you wouldn't accept a two line factory function as a fix, your objection probably isn't really about the code.
Pick one barrel or one template, not ten. Add a barrel (index.ts) to the one folder where "what exists here" is asked most often, for this codebase, that's, since it's the one folder that's already a working example of "here's the shape, copy it." Don't barrel every folder preemptively; an unused barrel is a maintenance cost with no reader (L01).
Pick exactly one lint rule for the one edge that would cause a real failure if crossed (circular imports being the reliable candidate, per L09's module init undefined failure mode). Resist the urge to add a second and third rule in the same PR, each additional automated rule is something someone eventually needs to explain, override, or route around.
Write the tie breaker in one sentence, in the file people already look at (a README at the top of the relevant folder, not a separate architecture doc). "New files: StyleSheet.create. Existing twrnc files: leave as is." Don't schedule the mechanical conversion of the other 32 unless something is actually breaking because of the split, that's a decision to make consciously, not a byproduct of writing the sentence.
Revisit when it stops fitting. A convention written for one contributor doesn't automatically survive a second one with different habits, or a codebase that's tripled in size. Treat the sentence in step 6 as a living decision, not a monument, updating it later isn't failure, it's the same kind of legitimate reversal L09 describes for any other boundary.

When this is wrong.

Solo or two person projects have no coordination cost to optimize away. SnowboardingExplained right now is substantially Ben writing Ben's code. The entire mechanism this lesson describes, a convention silently teaching a different author who wasn't in the room when the first decision was made, requires that second author to exist and be uninformed. If you're both authors, and both decisions, there's no drift to prevent, because the same judgment is making every call. Writing a lint rule, a barrel, and a README sentence to enforce consistency on yourself is process cosplay, it's solving a problem you don't have yet, which is exactly the premature abstraction mistake of L07, just aimed at tooling instead of code. The honest trigger for this lesson is a second regular contributor, not a calendar date.

Imposed conventions that get routed around are worse than no convention. If the lint rule is wrong often enough that people start writing more than they write compliant code, the rule has stopped being a signal and started being a tax people pay to make the tool stop talking. At that point the convention isn't teaching anything, it's training people to disable warnings, which generalizes badly to the next warning that mattered. The fix is to either loosen the rule to match what's actually true, or delete it and go back to prose; a disabled rule everywhere is strictly worse than an honest absence of a rule, because it looks enforced and isn't.

"What change would this make hard" can be gamed into "what change might theoretically someday happen." The question is only useful when the future change is concrete and plausible, not any hypothetical you can construct with enough imagination, every module can be made to sound risky if the bar is "could this conceivably need to change." If you can't point to something like "the comparison view feature already on the roadmap" or "the second video analysis flow someone is already sketching," you're back to speculative flexibility, and L01's math still applies: the cost of the indirection is certain today, the benefit is still just a story.

Produce the artifact.

Pick the folder in and do three small, real things to it:
Add a barrel at that re exports the six services by their public names only (not their internal helper functions), so the file itself becomes the answer to "what services exist and what do they export."
Write one README paragraph at naming the pattern each existing service follows (registry, pub/sub, cache aside+retry, pure function module) in one line each, the same sentence you'd say out loud if a new contributor asked "how do I add a service here." This is prose, not enforcement, because the pattern choice is the expensive decision (L04's four shapes judgment) and a lint rule can't make that call for someone.
Add exactly one import boundary lint rule, must not import from, since that's the one edge whose violation produces the L09 circular import failure mode, not a style preference.

Do not touch the twrnc/StyleSheet.create split in this pass. Write the one sentence default for new files, and stop there, converting the other files is a separate, consciously scheduled decision, not something this exercise should smuggle in.

Pitfalls.
Confusing "I reviewed thoroughly" with "I commented on everything." A review that leaves ten comments about folder names and one about a new singleton has its attention inverted. Volume of comments is not rigor; comments on expensive decisions are.
Writing the rule before finding the example. A lint rule invented from first principles, with no existing passing code to point to as "like this," is a rule nobody can learn from by imitation, they have to read the rule's text, which is exactly the documentation people skip.
Over enforcing because under enforcing once felt bad. One drift incident (the styling split) is not evidence you need five new rules; it's evidence you needed one sentence, six months ago, that nobody wrote. Match the fix's size to the actual cost of the drift, not to how annoying it feels in the moment.
Treating a template as immutable once it exists. Templates ossify structure at the moment they're written. If the shape they encode stops fitting new cases, update the template, don't force new code into last year's shape because "that's the template."
Skipping this lesson's math and applying it anyway "to be safe." Building barrels and lint rules for a project with one contributor produces exactly the ceremony L07 warns against, just relocated from code to process.

Common misconception.
"Consistency means everyone writes it the same way."

No, consistency means the reasoning is legible, so a different author reaches the same conclusion you would have, or reaches a different conclusion for a reason they can point to. globalCameraManager, voice, and poseAnalysisService are not written "the same way", they're a registry, a pub/sub, and a cache aside with retry, three different shapes. They're consistent because each shape is the right one for what it's modeling, and that reasoning is visible in the code itself. Forcing all three into one template would produce sameness without consistency, a registry awkwardly wearing a retry loop it doesn't need.
"A lint rule is stricter than prose, so more lint rules are always safer."

A lint rule that's wrong is worse than prose that's imprecise, because prose that's wrong gets silently ignored while a wrong lint rule actively teaches people to disable warnings, a habit that outlives the specific rule.

Check yourself.

Your six services are consistent. Was that consistency planned, or something else? What does that imply about how to preserve it going forward?

Almost certainly not planned in the sense of a written rule existing beforehand, it happened because each new service was probably written with the earlier ones nearby to reference, so the shape propagated by imitation. That implies the way to preserve it isn't a retroactive rule so much as keeping the good examples visible and easy to find (a barrel, a short README naming the patterns) so the next author can imitate them the same way you did, rather than reinvent from scratch.

Is the folder a file lives in a cheap decision or an expensive one? What actually determines which it is?

It depends entirely on the file's public surface and consumer count, not on the folder itself. A file only one other module imports is cheap to relocate regardless of which folder it's in, an IDE move and update imports handles it in seconds. A file six modules depend on is expensive to touch structurally (even just moving it forces six import updates and a moment where CI could catch a typo'd path), independent of whether the move itself is "just" a folder change.

Why is a single, well aimed lint rule usually better than five rules covering more ground?

Because every additional automated rule is a thing someone has to understand, justify overriding when it's wrong, or quietly route around with a disable comment, and a rule that gets routinely disabled stops functioning as a signal and starts functioning as noise, which teaches people to ignore warnings generally. One rule aimed at the boundary whose violation produces a real, expensive failure (circular imports, in this codebase) earns its keep; five rules aimed at style preferences mostly earn eye rolls and comments.

The twrnc vs StyleSheet.create split hasn't caused a single bug. Why does this lesson still say it's worth one sentence of attention?

Because the cost isn't correctness, it's the guaranteed continued widening of an unresolved default, every new file is a coin flip, and coin flips accumulate linearly forever unless something breaks the tie. The fix is proportional to that cost: a one sentence default for new files, not a mechanical rewrite of the 32 existing ones, because the existing split has genuinely cost nothing so far and forcing a conversion would cost a real afternoon plus merge conflicts for zero bug fixing benefit.

When does asking "what would this make hard" fail as a review technique?

When the answerer can't (or won't) name something concrete, a specific planned feature, a specific existing caller, and instead reaches for a hypothetical constructed on the spot to justify a preference they already held. The question only does work when it's answered with a real future change; answered with imagination, it becomes a more sophisticated sounding version of "I don't like it."

You're the sole author of SnowboardingExplained today. Does anything in this lesson apply to you right now?

The diagnostic parts do, recognizing which decisions are load bearing (public surface, singleton ness, consumer count) makes you a better reviewer of your own future self, since six weeks from now you'll be exactly the "different author" this lesson worries about, having forgotten your own reasoning. The enforcement parts, lint rules, barrels, README conventions, are optional overhead until a second regular contributor actually shows up; installing them now is the L07 mistake, just aimed at process instead of code.

Terms used.

See./dictionary.md for definitions of: boundary, singleton, public surface, barrel file, coupling, coordination cost.

Going deeper.
L09 boundaries under change.md, the failure modes (pass through props, circular imports, the quiet "never change A without B") that a badly aimed lint rule or missing convention eventually produces.
L07 premature abstraction.md, why a template or shared base class needs a real second consumer before it's worth building, the same rule this lesson applies to process, not just code.
L01 cost of a boundary.md, the underlying cost/benefit math behind "cheap decisions don't need a comment, expensive ones do."././code review/ index.md, for the review technique side of "ask what this makes hard" and how to give feedback that names an accepted alternative././engineering communication/ index.md, for writing the one sentence conventions that people actually read, instead of documentation that gets skipped././staff level thinking/ index.md, on recognizing coordination cost as the variable that changes what "good structure" even means as a team grows.


Part 15. Debug.

Module Boundaries: Debug.

You asked for this in your own words: "we need to figure out how to structure the modules too, i don't know anything about that. when to split etc." That framing undersells what's actually going on. You already know when to split, frameExtractionService and poseAnalysisService in are a cache aside pattern applied correctly twice, once with exponential backoff added because the network call underneath actually needed it. voice is pub/sub with a real unsubscribe closure. globalCameraManager is a Map based registry with animated presets. Four different patterns, each matched to what it manages. That's not beginner instinct.

The gap is components. VideoCoachScreen.tsx is 1,678 lines, and the problem isn't the count, it's that camera lifecycle, phase marking, and playback are three concerns sharing one file, one set of useState calls, one render tree. You've extracted hooks before, usePhaseMarking.ts (133 lines) and useContextCollection.ts (132) prove you can see a seam when it's in front of you. The screen file is the one place you didn't, or didn't yet.

This doc is the playbook for when structure has already gone wrong, not "here's how to design modules from scratch," but "here's how to read a codebase (yours) and tell which tangles are costing you money and which are just untidy." Pair it with for the vocabulary and the lessons for the reasoning in depth. This file is the fast reference triage pass.

Symptom taxonomy.

Each entry: what it looks like in code (SIGNATURE), and the first move, not the full fix, just where to put your cursor.

Circular imports.

SIGNATURE: Module A imports from B, B imports from A (possibly through one or two hops). Manifests as undefined at module init time, a class or function that should exist is undefined when another module tries to use it during import, because the import graph hasn't finished resolving. Bundlers sometimes silently break the cycle in a way that "works," which is worse, because it works until someone reorders an import and it stops.

First move: Don't try to fix the cycle by moving code around at random. Draw the two node graph (A becomes B, B becomes A) and ask what each import is actually for. Usually one direction is real (A genuinely needs a value from B) and the other is a type import or a single shared constant that both A and B could get from a third, lower level module. Extract that shared thing to its own file. You're not merging A and B, you're admitting a third module already existed and just wasn't given a name.

A prop that exists only to be passed down.

SIGNATURE: receives onPhaseSelect and does nothing with it except hand it to, three components down, unchanged. Grep for a prop name; if every intermediate component's only reference to it is in its own prop destructure and its own JSX spread, it's pass through.

First move: This is not a component problem, it's a position problem, the state or callback lives too high in the tree for where it's actually used. Two fixes, pick based on how many siblings need it: if only the leaf needs it, move the state down to where lives and lift only the derived result back up. If multiple distant siblings need it, that's what context or a shared hook is for, but don't reach for context to avoid thinking about where the state should actually live; context hides the pass through, it doesn't remove it.

A hook needing five arguments.

SIGNATURE. Every call site has to reconstruct the same five things in the same order, and adding a sixth is a breaking change everywhere.

First move: Count how many of those five are read together and how many are written together. If two or three of them are always sourced from the same place (e.g., videoRef and currentTime both come from a usePlaybackState you don't have yet), that's the hook you're missing, extract it, and let the five argument hook take the smaller object instead of five scalars. If they're five genuinely independent knobs, the hook is trying to own too much and the fix is splitting the hook, not the argument list.

A "shared" module with one consumer.

SIGNATURE: exports six functions, five of which are called from exactly one place. This is a false generalization, someone (maybe past you) guessed reuse that never arrived.

First move: Inline the single consumer functions back into their one caller. This isn't giving up, see. A module built for reuse that never got a second consumer is worse than duplication: it makes changing the one real caller's behavior require navigating an indirection that buys nothing, and when a second, superficially similar need shows up later, people reach for the existing "shared" function instead of asking if it fits, and it half fits, and now it has a boolean parameter.

A utils folder nobody can safely change.

SIGNATURE: or has grown to 15+ files with no organizing principle, imported from everywhere, and every edit to it requires re checking every caller because you can't tell from the name what a function assumes about its inputs.

First move: Don't reorganize the whole folder at once. Pick the single most imported file in it, and for every export, write one sentence: "this exists to." If the sentence has an "and" or is generic ("this handles common formatting stuff"), that export is a dumping ground citizen, move it to whichever single feature actually owns the concept it encodes. is the full argument. You're not banning utils folders, genuine, dependency free, miscellaneous helpers (a ) are fine to co locate. The smell is a dumping ground with imports, not the folder's existence.

Two files that must always be edited together.

SIGNATURE: Every PR that touches VideoCoachScreen.tsx's phase marking logic also touches PhaseTimeline.tsx's rendering, and vice versa, even though they're in different directories with no explicit dependency forcing that.

First move: both files and look at whether the coupled commits are encoding one idea (phase marking behavior) that happens to be split across a logic file and a display file for no structural reason, in which case colocate them, or whether they're coupled because the display file is quietly duplicating logic decisions the logic file should own outright (in which case the display file needs to shrink to "given this data, render it," and stop making its own judgment calls).

A component that cannot be tested without mounting half the app.

SIGNATURE: Testing VideoCoachScreen's phase marking rule ("can the user mark a phase right now") requires rendering the camera, the video player, and mocking permissions, navigation, and the file system, for a decision that's actually a pure function of a few booleans and timestamps.

First move: This is the clearest signal in the whole taxonomy that a seam exists but wasn't cut. Find the decision buried in the JSX or the event handler, name it (canMarkPhase), and pull it into a function that takes its inputs as arguments instead of reading them off refs and closures. walks this exact extraction. The long mock list you were about to write is not a testing problem, it's a map of coupling the code shouldn't have.

Dead files nobody deleted.

SIGNATURE: Four screens in SnowboardingExplained are unreachable from App.tsx, no route, no import chain leads to them. PerfectPhaseDetailScreen.tsx is a single line importing a component that doesn't exist; it hasn't run in a long time and nobody noticed because nothing calls it.

First move: Confirm unreachability (grep the export/import graph, don't trust memory), then delete, don't comment out, don't move to an folder, just delete. Git history holds it if it's ever needed. A screen that no route reaches is not "structure," it's debris that costs future you a and a moment of "wait, is this used?" every time it's encountered. See, these are boundaries that outlived their one caller.

Triage: which smell actually costs you.

Not everything above is worth fixing today. Rank by how often you're forced to touch it and what happens when you're wrong about it:
Fix now: circular imports (breaks at runtime, not just ugly), the untestable component if you're about to change the logic it hides, dead files if they're actively confusing a teammate or your future self during a search.
Fix on next touch: pass through props, the five argument hook, "always edited together" pairs, these cost a little every time, but a working feature isn't worth pausing to restructure.
Fix only if you're already there: single consumer shared modules, a messy utils folder, these are static costs (mild confusion) not compounding ones, unless the folder is actively growing.

The taxonomy is a checklist for noticing, not a queue you have to clear. PerfectPhaseDetailScreen.tsx being broken cost nothing for however long it sat there, nobody imported it, nobody ran it. It's worth ten minutes to delete, not worth stopping a feature for.

Finding the real seams.

When a file is long and tangled and you know something should split but not what:

State clusters. List every useState (and useRef that holds meaningful state) in the file. For each, list every useEffect and handler that reads or writes it. Draw it as a graph. It will not be one connected blob, it'll be two or three clumps with a couple of edges crossing between them. Each clump is a candidate module; the crossing edges are the interface you have to design on purpose, not the whole file's worth of ad hoc access.

Effect groupings. Effects that fire together, or that exist to sync one piece of state into another, usually belong to the same clump as the state they touch, this generally falls out of the state cluster graph above, but check it separately when a file has effects with no state dependency at all (those are usually the camera/lifecycle clump, subscribing and unsubscribing from a device, independent of anything else).

Prop drilling paths. Trace any prop from where it's set to where it's finally used. A path through more than one component that doesn't touch the prop is the pass through symptom above, and it usually tells you the true owner is lower in the tree than the current state lives.

Git churn correlation. for the last 20 commits, bucket by why (not what lines changed, why did the commit happen: new camera feature, phase marking bugfix, playback tweak). If the buckets map cleanly onto the state clusters you already found, that's confirmation, not new information, it tells you the split is a real fault line, not an aesthetic guess. If the file is young (fewer than 10 15 real commits), skip this step; that little history is noise and will suggest seams that aren't there yet. Full reasoning in.

Splitting safely.

Extract and delegate. Move the code to its new home, then have the old location import it back and re export it (or call it) under the old name. Nothing downstream breaks in the same commit that does the move. Update call sites in a second, separate commit (or several).

Keep the old export as a re export during migration. If sixteen files import formatClipDuration from, and you're moving it to, leave in the old file until every caller is updated. This turns a big bang breaking change into a set of independent, revertible commits, which matters more than it sounds like it should, because a broken import in a 1,678 line screen file is exactly the kind of thing that's hard to spot in review.

One commit per move. Resist bundling "extract canMarkPhase" with "also rename this variable" or "also fix this unrelated bug." A pure move is trivially diffable and trivially revertible. A move tangled with other changes is neither.

Sequence matters for a god component specifically: pure rules first (no React, no refs, these are the cheapest and safest to pull out), then hooks (stateful, but still not rendering), then presentation (the JSX), leaving the original screen as a composition of the pieces you just made. Each step should be independently shippable, you should be able to stop after step one and still have a working, slightly improved screen.

Merging back.

Sometimes the fix for a boundary problem is deleting the boundary, not adding another one. Signs it's time:
You never touch module A without also opening module B in the same sitting, every time, for months, not a one off.
A hook takes five arguments and every call site supplies the same five things sourced from the same place, the "shared" hook has no actual second shape of caller.
A "shared" module has one consumer and has had one consumer since it was created.

How to do it without losing history: use (or your platform's move with history) to bring the file back adjacent to its one caller before merging the code, so still traces it. Merge the logic in a commit that says what it's doing and why ("merging X back into Y, X had one consumer, was never designed for a second, and the indirection cost more than it returned"). This is not a confession of failure. An existing split is evidence that someone, often you, six months ago, with information you didn't have yet, thought it would earn its keep. It didn't. That's a normal outcome, not a mistake to feel bad about. has the full argument, including the case where merging back is wrong, if the churn is expensive (a shared auth or logging module, say) reverse only what's actually causing bugs or blocking changes, not everything that's merely inelegant.

False alarms.

Long files that are fine. A 900 line file that implements one linear process, a wizard, a big but simple form, a state transition table with many cases, is long because the domain is long, not because it's tangled. PlaybackEngine.ts in your web app is 1,086 lines and lives entirely outside React on purpose, with its own rAF loop and event union, because a 60Hz update loop is hostile to component re renders. That's not a file waiting to be split; that's a boundary drawn correctly around "this needs its own execution model." The tell that distinguishes this from a god component: does the graph in "Finding the real seams" come back as one connected clump, or three? One clump, however large, is usually fine.

Duplication that should stay duplicated. Two functions that look identical today but encode different business facts (a discount eligibility check for two products that happen to both be "20%" right now) will diverge the moment either product's rules change, and a shared abstraction built now will need a parameter to handle the divergence, then another. frameExtractionService and poseAnalysisService share a cache aside pattern, not a business rule, and you correctly didn't extract a shared base class for it. That restraint is worth noticing; it's the harder skill, not the default one. covers when this reasoning flips (auth, wire formats, error taxonomies are worth designing up front, because retrofitting them later is genuinely expensive, unlike inlining a helper).

Styling split two ways is not, on its own, an emergency. twrnc in 9 files and StyleSheet.create in 23 is a real inconsistency worth a lint rule or a one time pass eventually, but it's not costing you bugs today, it's costing whoever's onboarded next a moment of "which one do I use." Worth fixing when you're touching a file anyway or onboarding someone; not worth a dedicated sprint.

The 1,678 line case study.

Walking VideoCoachScreen.tsx with the method above, in order.

Name its concerns. Reading the file's useState declarations and effects sorts into three clumps: camera lifecycle (device access, recording start/stop, permissions), phase marking (which phase is active, when a mark is legal, the running phase list), and playback (scrubbing, current time, play/pause). A few pieces of state, isRecording, currentTime, get read by more than one clump, which is exactly the bridge you'd expect at the border of three real concerns, not evidence they're one concern.

Propose the seams (in the same order you'd extract them):
Pure rule, first, no refs, no React, just a decision. This is the "component that can't be tested without mounting half the app" symptom from the taxonomy, solved by 's method: write the test you want, let it show you the function boundary.
Hooks, second: a hook to own currentTime/scrubbing (mirroring the pattern already proven in usePhaseMarking.ts and useContextCollection.ts, this isn't a new technique for you, it's the existing one applied to the clump that hasn't gotten it yet), and a useCameraLifecycle hook to own device/permission/recording state.
Presentation, third: once the logic and state live in hooks, VideoCoachScreen itself should shrink to composition, rendering a camera view, a timeline, a playback control, each fed by the hook outputs, with the screen doing layout and wiring, not decisions.

Three clumps sharing one file, one render tree, one set of effects, the bridges (isRecording, currentTime) are real, the tangling around them isn't.

Same three concerns, now three call sites and one pure rule the screen composes rather than performs.

Each step ships independently: extracting canMarkPhase alone makes the file shorter and testable without touching playback or camera code. Adding usePlaybackState is a second, separate PR. You don't need a redesign session or a rewrite branch, the "Splitting safely" section above (extract and delegate, one commit per move) applies directly here. The reason this file reached 1,678 lines wasn't one bad decision; it was two years of locally correct ones, reaching for state that's already in the file is always cheaper in the moment than plumbing it somewhere else, per. The fix is the same shape in reverse: small, locally correct extractions, not a single act of architecture.

See also.
Concepts, vocabulary for shapes, coupling, and cohesion used throughout this doc
L01, A Boundary Is Not Free
L02, Naming Is the Test
L03, One Reason to Change
L04, The Four Shapes
L05, Colocation
L06, Extract for a Seam
L07, Premature Abstraction
L08, The God Component
L09, Boundaries Under Change
L10, Designing for a Team
Refactoring, the mechanics of moving code safely once you've picked a seam
Reading Codebases, how to build the state/effect graph in an unfamiliar file
Code Review, spotting these symptoms in someone else's diff before they compound


Part 16. Tools.

Tools.

You don't need tools to have judgment about boundaries, L01 through L10 are the actual content of this guide. What tools give you is evidence instead of vibes: an import graph instead of a hunch, a churn report instead of "this file feels big," a duplicate detector instead of "I think I copied this somewhere." Every tool below answers one specific question. If you can't say which question, you don't need the tool yet, you need to reread the lesson.

Your own codebase is the running example throughout: the six services in, the 1,678 line VideoCoachScreen.tsx, PlaybackEngine.ts living outside React, and the four screens App.tsx can no longer reach.

Toolbox at a glance.

None of these tools finds a boundary for you. They all report symptoms, a cycle, a duplicate, an unreachable export, a co edit pattern, and you still have to decide what the symptom means. A cycle might mean a wrongly cut module (L09) or it might mean two files that were never really separable. The tool's job ends at the report.

The core tools, deeply.

madge (and reading import graphs generally).

madge walks your import statements and draws the graph: what imports what, transitively, and whether any of it cycles back on itself. Point it at an entry file or a whole tree and it will draw (or at minimum enumerate) the dependency shape.

The reason this matters more than it sounds like it should: you cannot see an import graph by reading files one at a time. VideoCoachScreen.tsx at 1,678 lines looks like one thing when you scroll it. Its import list, camera hooks, phase marking hooks, playback utilities, style constants, is the graph, and the graph is the thing L08 asks you to draw by hand (state to effect edges) before you cut anything. madge gives you the file level version of that same exercise for free.

The screen imports three clumps that barely reference each other, madge shows you this shape without you having to trace every hook by hand.

Power move: run it against a file you're about to split, not one you've already split. Before touching VideoCoachScreen.tsx, madge's per module fan in/fan out numbers tell you which of the three concerns (camera, phase marking, playback) has the fewest cross references, that's your first, safest extraction, exactly the "leaving the screen as composition" order L08 recommends.

Blind spot: madge sees import statements, not runtime coupling. Two modules can have zero import edges and still be tightly coupled through a shared prop shape, a shared backend contract, or a convention nobody wrote down (the twrnc vs. StyleSheet.create split across your files is invisible to madge, there's no import edge for "we do styling two different ways," just two independent choices that happen to coexist). A clean graph is necessary, not sufficient.

dependency cruiser.

Where madge visualizes, dependency cruiser enforces: you write rules ("nothing in may import from ", "no cycles between and ") and it fails the build when a rule is violated. It subsumes the cycle detection part of madge and adds policy.

Power move: write the rule after you've lived with a structure for a while and noticed which violation actually bit you, not speculatively. If you've decided feature folders are the shape (L05), a single rule like "nothing outside imports from inside it except through its index" turns a convention into something CI catches, which is exactly the L10 point about making the right thing the easy thing.

Blind spot: rules you write before you understand your own architecture ossify a mistake. If you configure a boundary tool before you've done the L08 exercise of finding where the real seams are, you'll enforce the accidental structure, the one that emerged from whichever file someone opened first, not the one that matches how the code actually changes.

eslint plugin boundaries.

A more granular version of the same idea, scoped to ESLint: define named layers or feature groups and get lint errors (not just build failures) when an import crosses a line you didn't intend. The value over raw dependency cruiser is that violations show up inline in the editor, at write time, not at CI time.

Power move: use it for the one boundary that's actually load bearing, per L10, not everything. If the thing you most want to prevent is a file importing directly from another screen's internals (skipping the intended hook or service layer), write exactly that rule and stop. A file of twenty boundary rules nobody can recite gets disabled wholesale the first time it blocks a legitimate change.

Blind spot: it only stops static imports. Dynamic require, string built import paths, or a violation smuggled through a re exporting barrel all slip past it. It's a tripwire, not a wall.

import/no cycle (ESLint).

Specifically flags circular imports, module A imports B which imports A, possibly through several hops. This is the exact failure mode L09 names as one of the four erosion symptoms: a circular import usually means a module was cut in the wrong place, and it tends to surface at runtime as a mysteriously undefined value at module init time, which is a miserable thing to debug from the symptom backward.

Power move: run it once against your service layer specifically. Your six services are singletons, if two of them ever start importing each other (say, poseAnalysisService reaching into frameExtractionService's cache directly instead of going through its public interface), that's the first crack in what's currently a clean set of independent boundaries. Catching the first cycle early is much cheaper than untangling the fifth.

Blind spot: it can't tell you why the cycle exists, and the fix is not mechanical. Sometimes the right fix is "these two modules should merge" (L09's "merging back is not defeat"), sometimes it's "extract the shared piece both depend on into a third module," and the tool has no opinion on which.

TypeScript project references and path aliases.

Project references let you split a codebase into compilation units with explicit, one directional dependencies, mobile can depend on shared, but the compiler refuses to let shared import from mobile. Path aliases ( instead of ) are a smaller, cheaper version of the same instinct: make the intended structure visible in every import line.

Power move: aliases are the single cheapest thing on this list to set up and they do real work for L05's colocation argument, an import of versus doesn't just look nicer, it makes a file's actual position in the architecture legible at a glance, which is most of what L10 means by "structure is the documentation people can't skip."

Blind spot: project references are a heavier commitment than most single app codebases need. If you're not already split into genuinely independent packages (a shared library consumed by both and, say), configuring project references is solving a problem you don't have yet, premature abstraction (L07) applied to your build config instead of your code.

knip / ts prune.

Both find exports nothing imports anymore, dead code that the compiler is happy to carry forever because nothing about an unused export is a type error. knip is broader (also flags unused dependencies, unused files); ts prune is narrower and does one thing.

Power move: run this on the mobile app specifically. You have four screens App.tsx can no longer reach, and one, PerfectPhaseDetailScreen.tsx, is a single line importing a component that no longer exists. That second one wouldn't even show up as "unused," it'd show up as an actual compile error the moment anything tried to build it, which tells you it's not being built at all. This is L09's "boundaries under change" made concrete: these were real components with real callers once, and the caller went away without anyone removing the callee. A dead export sweep is how you find that class of rot before it's five files deep instead of four.

Blind spot: it flags unreferenced exports, not unreachable but still imported ones. A screen that's still wired into a navigator nobody actually routes to won't show up, the import edge exists, it's just dead at the routing layer, which is a level of indirection these tools don't trace.

jscpd.

Scans for duplicated code blocks by structural similarity, not just literal string match, it'll catch two functions that differ only in variable names.

Power move: run it before you extract a shared abstraction, not after, as a factual check on the L07 rule of three. Your frameExtractionService and poseAnalysisService both do cache aside with on disk backing, structurally similar. jscpd would likely flag them. The right response, per L07, is still not to extract a base class, because the similarity is a pattern (cache aside) not shared knowledge (a business fact that must change in both places at once). jscpd tells you duplication exists; it can't tell you whether it's the load bearing kind.

Blind spot: it has no concept of "these look the same for a reason vs. these look the same by coincidence." Two validation functions that happen to both check will flag as duplicate even though they encode unrelated business rules that will diverge the moment one of them changes. Treat every jscpd hit as a question, never as an instruction to merge.

git log follow and churn analysis.

shows a file's history through renames; bucketing that history by why each commit touched the file (a feature, a bugfix, a refactor, an unrelated drive by) is the mechanical version of L03's "changes together beats looks similar." Churn analysis, counting commit frequency per file, or per pair of files that show up in the same commit repeatedly, makes the "coordinated edit" tell from L03 visible without having to remember it.

Power move: before splitting VideoCoachScreen.tsx, pull its last twenty commits and bucket them. If camera lifecycle changes and phase marking changes never appear in the same commit, that's independent evidence, beyond just reading the code, that they're separable concerns, not just adjacent ones. If you instead find that half the commits touch both because of some shared piece of state, the graph exercise in L08 (state to effect edges) is more informative than the commit history and you should do that instead.

Blind spot: young code has no signal here, six commits on a two week old file is noise, and treating it as a pattern invents a seam that isn't there yet (L03's explicit "wrong when"). Churn also rewards files that get touched for superficial reasons (a lint autofix, a dependency bump) as if they were meaningfully coupled to whatever else that commit happened to touch, read the diffs, don't just count them.

React DevTools Profiler.

Records which components re render on which state changes and why. This is a component boundary tool, not an import boundary tool, it answers a different question than everything else on this list.

Power move: if you suspect a god component's useStates form more than one cluster (L08's exercise), the Profiler can confirm it experimentally: trigger a phase marking action and watch what re renders. If camera preview UI re renders on every phase marking state change even though it has nothing to do with phase marking, that's the prop drilling / wrong position on the tree smell from L09 showing up as a performance symptom instead of a code smell, same underlying problem, different evidence.

Blind spot: it shows you re render symptoms, not the state graph itself. A component can be perfectly efficient (memoized into oblivion) and still be tangled in exactly the way L08 describes, the Profiler will show you nothing wrong because nothing is re rendering wrong, even though the file is still three concerns pretending to be one.

git grep.

The tool most likely to already be installed, fastest to run, and easiest to underrate. It answers "does this pattern already exist elsewhere, and is it consistent?" with zero setup.

Power move: across a codebase is the literal handle from L02, it finds every vaguely named module in one pass, and each hit is a prompt to write the one sentence "this module exists to " test. against per file, run once, is how you'd have caught the 9 files vs 23 files styling split (L10) as a number instead of an impression.

Blind spot: it's textual, so it can't follow re exports, can't resolve which actually resolves to which physical file if there are several utils.ts files in the tree, and it says nothing about whether the pattern it finds is a boundary problem or a legitimate repeated idiom. It's a starting point for every other tool on this list, not a replacement for any of them.

Choosing under pressure.

"This file is too big and I have 30 minutes."

You don't have time for the full graph exercise. Do this instead, in order, and stop as soon as one step gives you a clean answer:
the file's own name to see how many other files reference it directly (not through a hook or service, directly). A high number means whatever you extract needs a stable public shape immediately; a low number means you have room to be sloppy and fix it later.
Skim the useState list, not the whole file. You're doing a compressed version of L08's state to effect graph. If the states clump into two or three obviously named groups (camera ish, phase ish, playback ish), you already have your split boundaries, you don't need the diagram, you need the fifteen minutes to move the code.
Pick the extraction with the fewest cross references from step 2 and do only that one. Leaving the screen "as composition" (L08) is a multi step process; doing step one of it under time pressure is still real progress, and it's reversible (L01) if you got the boundary wrong.
Do not run madge, dependency cruiser, or jscpd for a 30 minute fix. Configuring any of them takes longer than the fix. They're for the next time this file is a problem, not this time.

The honest failure mode here is spending twenty of your thirty minutes deciding which tool to install. Under real time pressure, plus five minutes of reading the useState list beats every tool on this list combined.

Setup that pays rent.

Three things worth doing once, cheaply, so future you doesn't have to make the same judgment call from scratch:

A cycle check in CI. as a lint rule, or a dependency cruiser rule against cycles specifically, running on every PR. This is cheap to add and catches L09's circular import symptom the day it's introduced instead of the month someone finally traces a mysterious undefined back to it. It has almost no false positive cost, a real codebase with a deliberate cycle is rare enough that this rule essentially never needs an exception.

A dead export sweep, scheduled, not manual. knip or ts prune run quarterly (or after any feature deprecation) would have caught the four unreachable screens and the broken PerfectPhaseDetailScreen.tsx import at the point they went stale, not months later. This is the cheapest possible defense against L09's "boundary that outlived its caller," because it needs no judgment to run, only judgment to interpret the output, which is a much smaller ask.

Path aliases that match your intended folder shape. If you decide feature folders are the structure (L05), set the aliases up so that importing across the intended boundary is visually different from importing within it, inside the feature, something that reads as reaching out when it crosses. This is the L10 "make the right thing the easy thing" principle applied at essentially zero ongoing cost: you configure it once and every import statement afterward either confirms or contradicts the structure you chose, in a way anyone reviewing the diff can see without opening a second file.

What's deliberately not on this rent paying list: eslint plugin boundaries with a large rule set, TS project references for a single package app, and jscpd as a CI gate. All three have real value in the right context, but as standing infrastructure for a codebase your size right now, they cost more in maintenance and false positive triage than they return. Add them when the pain they'd prevent has actually shown up once, not before.

See also.
Concepts
L01, The Cost of a Boundary
L03, One Reason to Change
L07, Premature Abstraction
L08, The God Component
L09, Boundaries Under Change
Debugging
Dev Tooling Hygiene
Refactoring
Reading Codebases


Part 17. Dictionary.

Dictionary, Module Boundaries.

Terms grouped by category, alphabetical within group. Each entry: what it is, what it's for, the mistake people make with it. Grounded in your codebase where the evidence supports it, six services in, the 1,678 line VideoCoachScreen.tsx, PlaybackEngine.ts, and the web app's 16 hooks.

See also: rubric concepts tools debug high level lesson

Boundary Concepts.

API Surface.

The subset of a module's exports that callers are meant to use, everything else is an implementation detail that happens to be reachable. A narrow surface is what makes internal refactors safe; a wide one (every helper exported "just in case") means any internal change might be someone's dependency. The mistake is treating "exported" and "public" as the same thing, TypeScript doesn't distinguish them, so you have to via naming and discipline (see Public API Discipline).

Barrel File / Barrel Export.

An index.ts that re exports a module's public surface so callers import from the folder, not its internals. It's for declaring intent, "this is the API, everything else can move", not for convenience. The mistake is barreling everything indiscriminately, which silently promotes internals to public API and makes circular imports easy to create by accident (see Circular Dependency).

Boundary.

A deliberate seam between two pieces of code, a function call, a module import, a component prop, that lets each side change without the other noticing, as long as the interface holds. It exists to localize change, not to look organized. The mistake is treating boundary drawing as free: every boundary is a permanent cost (an import edge, a name to keep honest, two halves that can drift) paid whether or not the benefit ever materializes. See L01.

Contract.

The behavior a boundary promises, independent of how either side is implemented, a function's input/output shape, a service's method signatures, a hook's return type. It's what makes a split safe: as long as the contract holds, both sides can be rewritten freely. The mistake is a leaky contract that mirrors one side's coincidental behavior (e.g., a service's internal caching quirk) instead of the actual thing the caller needs.

Dependency Direction.

Which way an import arrow points between two modules, the callee should not know the caller exists. Stable, low level code (a rules module, a formatting util) should have no imports pointing back up to the UI that uses it. The mistake shows up as an import cycle: A imports B for one thing, B imports A for another, and now neither can be understood or tested alone (see Circular Dependency).

Encapsulation.

Hiding a module's internal state and decisions so callers depend on behavior, not implementation. frameExtractionService and poseAnalysisService both encapsulate their on disk cache aside logic, callers ask for a frame or a pose result and never see the cache. The mistake is exporting internal state alongside the API "for debugging" or "just in case," which erases the encapsulation the module exists to provide.

Interface (vs Implementation).

The shape a boundary exposes versus the code that satisfies it, a hook's return type versus its internal useEffects, a service's public methods versus its retry logic. Separating them is what lets poseAnalysisService's exponential backoff retry change without touching anyone who calls it. The mistake is designing the interface around today's implementation instead of the caller's actual need, which is why you end up with a five argument hook (see Five Argument Hook).

Module.

Any unit with a boundary around it, a file, a folder with a barrel, a class, a hook. "Module" is a stance, not a file system fact: videoMetadataService is a module (a boundary around six functions) whether or not it's wrapped in a class. The mistake is conflating "one file" with "one module", a module can span several files (see Feature Folder), and a single file can hold zero real modules if nothing in it is actually separable.

Public vs Private Surface.

The line between what a module promises to callers and what it can change without warning. TypeScript's export keyword marks "reachable," not "promised", the actual public surface is a judgment call the module's author has to make explicit (naming convention, a barrel, a comment). The mistake is letting the compiler's notion of reachability stand in for a real decision, so every internal helper becomes load bearing the moment someone outside the module imports it.

Seam.

A place in the code where you could insert a different implementation, a mock, a stub, a second real caller, without editing the code around it. It's the mechanism that makes testing possible without rewriting the thing under test. canMarkPhase, once pulled out of VideoCoachScreen.tsx as a pure function, is a seam; the same logic inline in an effect is not. See L06.

Vertical Slice vs Horizontal Layer.

A vertical slice cuts through everything one feature needs (hook, component, service call); a horizontal layer groups by technical kind (, ) across all features. Vertical slices optimize for "what do I touch to change phase marking"; horizontal layers optimize for "show me every component," a question almost nobody asks day to day. The mistake is picking layers by default out of habit from other languages, then wondering why every feature change touches four folders. See L05.

Cohesion & Coupling.

Afferent Coupling.

How many other modules depend on this one (incoming edges). High afferent coupling means a module is load bearing, frameExtractionService likely has more callers than a one off screen helper, and changing its contract has a wide blast radius. The mistake is treating all modules as equally safe to change; the ones with high afferent coupling need a stabler interface, not a friendlier one.

Cohesion.

How well the things inside one module belong together, do they change for the same reason, serve the same purpose. poseAnalysisService's cache and its retry logic look unrelated but are highly cohesive: they always move together because both exist to make one unreliable operation feel reliable. The mistake is judging cohesion by surface similarity ("these are all API calls") instead of by shared reason to change, see One Reason to Change.

Coincidental Cohesion.

Things grouped only because they happened to land in the same file or PR, not because they share a purpose, a utils.ts with a date formatter, a debounce, and a validation regex. It's the weakest form of grouping and the one that decays fastest, because nothing about the name or shape resists adding a tenth unrelated function. The mistake is confusing "it's convenient to have these nearby" with "these belong together."

Efferent Coupling.

How many other modules this one depends on (outgoing edges). High efferent coupling in a component, reaching into five services and three contexts, is often the real signal behind a "long file" complaint; length is downstream of how much the file has to know about. The mistake is fixing efferent coupling by extracting sub components that still all import the same five things, which moves the coupling without reducing it.

Fan in / Fan out.

Fan in counts how many callers use a module (see Afferent Coupling); fan out counts how many things a module calls (see Efferent Coupling). High fan in with low fan out (a small, well used utility) is the healthiest shape; low fan in with high fan out (a screen that's the only caller of five different services) is exactly what VideoCoachScreen.tsx looks like before it's split. The mistake is optimizing fan in without ever checking fan out, which is how single consumer "shared" modules get created (see Single Consumer Module).

Feature Envy.

Code in module A that mostly reads and manipulates module B's data, a classic sign the logic is in the wrong place. If a screen component contains a block of logic that only touches one service's return value and nothing from the screen itself, that logic envies the service and probably belongs closer to it (or in a hook wrapping it). The mistake is "fixing" feature envy by adding a getter instead of asking whether the logic should move.

Functional Cohesion.

The strongest form of cohesion: every part of the module exists to accomplish one specific job, and you can state that job in one sentence with no "and." usePhaseMarking.ts at 133 lines reads as functionally cohesive, it owns phase marking, full stop. The mistake is mistaking a long, precise sentence for a cohesive job description; if the sentence needs three clauses, you've described a screen, not a module (see Naming as Boundary Test).

Shotgun Surgery.

The symptom where one conceptual change requires touching many files because responsibility for that concept is scattered instead of grouped. Splitting styling between twrnc (9 files) and StyleSheet.create (23 files) doesn't by itself cause shotgun surgery, but it does mean a future "change how we do spacing" decision has to reckon with two systems instead of one. The mistake is treating shotgun surgery as an argument for more abstraction, when often the fix is consolidation, not indirection.

Temporal Coupling.

Two pieces of code that must run in a specific order but where nothing in the code enforces it, a service that must be initialized before it's used, a hook that must run before another reads its result. It's invisible until the order breaks, usually during a refactor that reorders effects or hooks. The mistake is documenting the order in a comment instead of making the dependency explicit (a return value, a parameter, an awaited promise).

Tramp Data.

Data (often via props) that passes through a component or function untouched, purely to reach something deeper. A few pass through props are normal; a chain of five is a sign the prop's owner is at the wrong level of the tree, see Pass Through Props. The mistake is fixing it by reaching for global state everywhere, which trades a visible (if annoying) tramp chain for an invisible one.

React Shapes, Component, Hook, Screen, Service.

Component.

A unit whose primary job is rendering UI from props and (optionally) local state, it answers "does this render." A component that takes zero meaningful props and derives everything internally has usually absorbed logic that belongs in a hook. The mistake is judging component quality by length instead of by whether rendering is the only thing it's doing, a 40 line component tangled with fetch logic is worse than a 150 line one that's pure composition.

Container/Presentational Split.

An older convention: containers hold state and data fetching, presentational components only render props. Hooks made the hard file per role split unnecessary, you can now keep one component and extract the stateful part into a hook instead, but the underlying question (is this rendering, or is this state/effects) is still exactly the one the Four Shapes test asks. The mistake is reviving the old two file convention when a hook extraction (see Extract Hook) solves the same problem with less ceremony.

Custom Hook.

A unit whose job is logic that doesn't render, it answers "does this render? no" and "does it outlive the component? no." usePhaseMarking.ts (133 lines) and useContextCollection.ts (132 lines) are the model: each owns one job, named precisely, callable from any component that needs it. The mistake is extracting a hook for logic that's genuinely trivial (a 12 line useToggle inside a 90 line screen), that's ceremony, not a boundary. See L04.

God Component.

A component that has absorbed multiple unrelated concerns, data fetching, business rules, presentation, lifecycle management, because each one, added incrementally, was locally the cheapest place to put a line of code. VideoCoachScreen.tsx at 1,678 lines fits the pattern: camera lifecycle, phase marking, and playback are three different jobs tangled into one file. The mistake is treating the line count as the disease; it's a symptom, and a 1,678 line linear wizard with no tangled state is a different (and often fine) thing. See L08.

Headless Component.

A component (or hook) that manages behavior and state but renders nothing itself, leaving presentation entirely to its caller, common for things like list virtualization or drag logic. It's a way to get a component's lifecycle integration without coupling it to one visual output. The mistake is calling something "headless" when it still smuggles in a few inline styles or a hardcoded layout assumption, that's not headless, just under styled.

Hook Composition.

Building one hook out of several smaller hooks, each owning a narrower slice of the same feature, rather than one hook that does everything. It's how you scale a feature's logic without regrowing a god component in hook form. The mistake is composing hooks that each take three of the same five arguments, that's not composition, it's one job artificially cut into pieces that all need to know about each other (see Five Argument Hook).

Presentational Component.

A component whose output is a deterministic function of its props, with no data fetching and minimal internal state, easy to test, easy to reuse, easy to reason about. The mistake is chasing this purity past the point of value: forcing every leaf into a prop only shape can produce components that pass individually but mean nothing composed together (see L06 on over extraction).

Render Prop.

A pre hooks pattern for sharing stateful logic: a component takes a function as a child/prop and calls it with internal state. Hooks replaced most legitimate uses. The mistake, if you see this pattern in older code or a library, is assuming it needs modernizing on sight, a render prop that works and has one caller is not a boundary problem worth touching (see L07).

Screen.

A unit that composes hooks and components, owns navigation params, and orchestrates, it answers "does it render? yes" and "is its job mostly composition, not logic?" A screen that's grown its own business rules and stateful services inline (rather than delegating to hooks/services) is drifting toward God Component. VideoCoachScreen.tsx is a screen that took on jobs three other shapes should own. See L04.

Service.

A unit that is stateful and outlives the component that first touched it, it answers "does it render? no" and "does it outlive the component? yes." Your six services in are genuine services under this test: globalCameraManager (a Map based registry with animated presets), voice (pub/sub with an unsubscribe closure), frameExtractionService and poseAnalysisService (cache aside with on disk backing, the latter adding exponential backoff), and videoMetadataService (pure functions, no state). The mistake is calling something a service just because it lives in, videoMetadataService earns the folder location but not the "stateful, outliving" test, which is why it's discussed separately (see Wrapper Class With No State).

Service Class vs Module of Functions.

Two ways to package a service: a class instantiated once, or a set of named exports called directly. The class buys you only if there's real instance state to protect (globalCameraManager's Map, voice's subscriber list). videoMetadataService has neither, it's six pure functions wearing a class for no functional reason, and converting it to named exports changes nothing downstream. See L01.

Singleton.

A module level instance shared by every importer, guaranteeing one shared state across the app, appropriate when there really is one of the thing (one camera manager, one voice subscription bus). The mistake is defaulting to singleton for anything stateful without asking whether two independent instances would ever be useful (e.g., two screens each tracking their own playback state), an un resettable global singleton is one of the classic Four Shapes pathologies.

State Owner.

Whichever component, hook, or service holds a piece of useState (or equivalent) as its source of truth. The state owner should be the lowest common ancestor of everything that reads or writes it, no higher, no lower. The mistake in a god component is that everything defaults to the top (see Lift State Up) because reaching for state already in the file is always cheaper in the moment than plumbing it elsewhere, see L08.

Stateful vs Stateless Split.

Separating "what changes over time" from "what's computed from what changes", the stateless part (pure rules, derived values) is what you extract first when breaking down a god component, because it needs no scaffolding to test. The mistake is trying to extract the stateful part first; it drags its useEffects and dependencies with it and rarely simplifies anything on the first pass.

Folder & File Organisation.

Colocation.

Placing files that change together in the same folder, regardless of technical kind, so a feature change touches one place instead of four. It's the organizing principle behind Feature Folder and the answer to "where does this new file go" more often than a technical layer folder is. The mistake is applying it to genuine cross cutting concerns, a design system, an HTTP client, a logger, where the layer itself is the reusable unit. See L05.

Feature Folder.

A folder organized around a product concept  containing whatever mix of components, hooks, and services that concept needs. It answers "show me everything about X" directly, which is the question almost every real change starts with. The mistake is assuming feature folders require a mid project reorg to adopt, declaring "new code goes in " and leaving old layer folders alone is often the right ugly compromise, since a full reorg burns a day and conflicts every open branch.

Flat Structure.

No folder hierarchy beyond the minimum, every file at close to the same level. It works fine for small feature sets and becomes a liability exactly when file count outpaces your ability to remember what's there, which is a size threshold, not a virtue in itself. The mistake is over nesting preemptively to avoid a flat structure that isn't actually causing problems yet.

Layer Folder.

A folder organized by technical kind, used consistently across your services directory and, to a degree, across the mobile app's screens. It optimizes for "show me all components," a question that comes up rarely, at the cost of "show me everything about phase marking," which comes up constantly. The mistake is treating layer folders as simply wrong; they're the right shape for genuinely cross cutting, low churn code (a shared design system folder, a shared HTTP client) where the folder as technical kind actually matches how people search for it. See L05.

Module Boundary File.

A file (often index.ts) whose sole job is declaring a folder's public surface, see Barrel File / Barrel Export. It's the folder level equivalent of choosing what to export versus keep private inside one file. The mistake is treating it as boilerplate to auto generate; a barrel that re exports literally everything has made no decision at all.

Shared/Common Folder.

A folder meant for code used by multiple features, legitimate for a design system, cross cutting types, or an HTTP client, and a smell everywhere else. The difference between a healthy and a dumping ground is consumer count: two or more real callers earns the name; one caller "just in case others need it later" doesn't. See Single Consumer Module.

Utils Dumping Ground.

A utils.ts, helpers.ts, or folder that accumulates unrelated functions because the vague name removes the resistance a precise name would have provided. Every addition is individually reasonable and the aggregate is meaningless, nobody can describe what the folder is for in one sentence. The fix isn't banning the word; a small, dependency free format.ts with three date helpers is fine. The smell is a dumping ground with imports reaching in from everywhere and no shared reason to change. See L02.

Abstraction & Reuse.

Abstraction.

Hiding variation behind a stable interface so callers don't need to know which specific thing they're dealing with. It's valuable when the variation is real and ongoing (multiple pose backends behind one poseAnalysisService call); it's a cost with no offsetting benefit when there's only ever been one implementation. The mistake is building the abstraction before the second case exists, see Premature Abstraction.

DRY (Don't Repeat Yourself).

The principle that one piece of knowledge should have one authoritative representation, it's about facts, not characters on screen. Two functions with identical bodies that encode two different business rules (a discount calculation and a tax calculation that happen to both be today) are not a DRY violation; merging them creates one module serving two masters that will diverge the moment either rule changes. See L07.

Duplication (Accidental vs Real).

Accidental duplication is code that looks the same today but represents different facts that will change independently, safe, even correct, to leave alone. Real duplication is the same fact expressed twice, which will drift and cause a bug when someone updates one copy and not the other. The mistake is reacting to the visual similarity instead of asking whether the two facts are actually one fact, see Rule of Three.

Generalization.

Widening a module's interface (extra parameters, an options object, a broader type) so it can serve a second use case. It's a normal, healthy response to a second real caller, the danger is doing it speculatively for a caller that doesn't exist yet, which grows a boolean, then another, then an options object nobody can read. The mistake is confusing "flexible" with "good"; a general module with one caller is strictly worse than a specific one.

Options Object Creep.

The pattern where a shared function slowly grows a parameter because each new caller needs slightly different behavior and merging felt cheaper than splitting. It's the visible symptom of Premature Abstraction mid collapse. The mistake is treating each new flag as a small, local decision instead of noticing the pattern across the last three flags added.

Premature Abstraction.

Extracting a shared module before a second real caller exists, on the belief that one will show up. It's worse than the duplication it prevents, because a single consumer "shared" module makes the wrong change easy (edit it for caller A, break caller B silently later) and is harder to delete than duplicated code would have been (people are reluctant to delete something with "shared" in the name). You've already avoided this once: frameExtractionService and poseAnalysisService share a cache aside pattern, and no base class was extracted for it. See L07.

Rule of Three.

The heuristic that a shared abstraction is justified once a third real caller needs the same behavior, two callers might be coincidence, three is a pattern. The rule only works if the second and third callers actually exist, not "will probably exist", a shared module built for an imagined future caller is Premature Abstraction with better marketing. The mistake is treating three as a magic number rather than a proxy for "confidently not coincidence."

Shared Module.

A module with two or more real, current consumers whose needs are genuinely the same fact, not superficially similar code. It earns its place in a folder (see Shared/Common Folder) by consumer count, not by good intentions. The mistake is creating one preemptively, see Single Consumer Module.

Single Consumer Module.

A "shared" module with exactly one caller, worse than the duplication it replaced, because it looks reusable (inviting more misuse) while actually just being one caller's logic wearing an extra layer of indirection. The fix is inlining it back into its one caller, which usually simplifies both the module and the caller. See L07.

Wrong Abstraction.

An existing shared module whose interface no longer matches what any of its callers actually need, usually because it was generalized for the wrong axis of variation. It differs from premature abstraction in timing, the abstraction was arguably fine when built, but requirements moved and the interface didn't. The fix is the same either way: stop extending it with more parameters and either redesign or inline it back per caller. See L09.

Refactoring Moves.

Extract Component.

Pulling a chunk of JSX and its immediately local state into its own component. It's the right move once you can name what the extracted piece is (not just what lines it spans), see Naming as Boundary Test. The mistake is extracting for line count reasons alone, producing a component whose only caller is the one you just took it out of and whose name is just the old comment ("TopSection").

Extract Hook.

Pulling stateful, non rendering logic out of a component into a function, the move that produced usePhaseMarking.ts and useContextCollection.ts. It's justified when the logic has its own lifecycle (effects, subscriptions) distinct from the component's rendering concerns. The mistake is extracting a hook for a single useState and its setter with no effects attached, that's not a boundary, it's a detour. See L04.

Extract Module.

Pulling a pure function or small set of related functions into their own file, usually to create a Seam for testing. canMarkPhase moving out of VideoCoachScreen.tsx into its own rules module is the model: the motivation was wanting a test, and the test is what revealed the exact line to cut. The mistake is extracting for tidiness without a concrete reason to change or test the piece independently, see L06.

Inline.

The reverse of extraction: folding a module back into its one caller. It is not a failure, an existing split is evidence that someone, at some point, thought it would pay off, and that's the only claim it ever made. Inlining a single consumer helper typically simplifies both files at once. See L09.

Introduce Parameter Object.

Replacing a long, growing parameter list with one object, useful when the parameters are genuinely one cohesive concept (a PlaybackOptions bag). The mistake is using it to paper over a Five Argument Hook instead of asking why the hook needs five independent things in the first place; sometimes the object hides that the hook owns too little to be self sufficient.

Lift State Up.

Moving a piece of state from a component to its parent so multiple children can share it. It's the standard fix for two siblings needing the same value, and the standard cause of prop drilling when lifted too far (see Pass Through Props). The mistake is defaulting to "lift it to the top" instead of "lift it to the lowest common ancestor," which is how god components accumulate state that belongs three levels down.

Move File.

Relocating a file without changing its content, the cheapest refactor there is, and one worth not overthinking. File location is a low stakes decision (see Code Review Load Bearing Decisions); spending review time debating folder placement instead of public surface or consumer count is a common misallocation of attention.

Pull Up / Push Down.

Moving shared logic up to a common ancestor (pull up) or moving specific logic down into the caller that actually needs it (push down), the two directions available whenever a shared module's interface stops fitting all its callers. Push down is usually the safer default when only one caller has actually diverged; pull up risks re creating the abstraction you're trying to fix. See Wrong Abstraction.

Rename for Precision.

Changing a module's name to match what it actually does, often the cheapest way to discover it's doing too much, if you can't find a precise name, you've found a line range, not a boundary. This move alone, done honestly, surfaces most of the vague name smells in a codebase without touching a single line of logic. See L02.

Split by Responsibility.

The general move behind extracting a god component: separate pure rules, then hooks, then presentation, leaving the original file as thin composition, each step independently shippable rather than one big rewrite. Order matters because pure rules are the cheapest to test and verify first, and hooks are easier to extract once the rules they call are already isolated. See L08.

Strangler Pattern.

Building the new boundary alongside the old one and migrating callers incrementally, rather than rewriting in place, most associated with service/system migrations but the same shape applies to splitting a god component: extract one seam, ship it, extract the next. See backend architecture patterns for the fuller version of this pattern at a system level.

Smells & Symptoms.

Broken Import.

An import statement pointing at something that no longer exists, the sharpest possible signal that a boundary outlived its reason to exist. PerfectPhaseDetailScreen.tsx is a single line importing a component that isn't there; nobody deleted the screen when its dependency vanished. The mistake is treating a broken import as a bug to patch rather than a boundary to evaluate for deletion, see Dead Code.

Circular Dependency.

Module A imports from module B, and B imports from A, usually surfacing at runtime as an undefined value from one side because JS/TS module initialization order isn't what either author assumed. It's caused by cutting a boundary in the wrong place, where the "two" halves actually needed each other's internals. The mistake is fixing it with a lazy import or require inside a function, that silences the symptom without fixing the misplaced cut. See L09.

Dead Code (Unreachable).

Code that still compiles and type checks but is no longer reachable from any live entry point, four screens unreachable from App.tsx fit this exactly. It's not neutral: it still shows up in searches, still gets "maintained" by well meaning refactors, and still costs a reader time figuring out it doesn't matter. The mistake is leaving it because deleting feels riskier than ignoring it, checked into version control, deletion is reversible.

Five Argument Hook.

A hook whose signature has grown to four or five parameters because it doesn't own enough of its own state or dependencies to be self sufficient, every caller has to hand it context it should be able to get itself. It's one of the clearest tells that a boundary was cut in the wrong place: the hook is too thin, and its callers are doing the coordination work it should be doing. See L09.

God Object.

The general term for any single module, class, file, service, that has absorbed too many unrelated responsibilities, of which God Component is the React specific case. The diagnostic is the same regardless of shape: graph what changes together, look for disconnected clumps in one file.

Indirection Without Value.

A layer (a wrapper function, a re export, a thin service class) that exists between a caller and the real logic but adds no behavior of its own, you can always trace through it, but tracing through it costs a reader something for no return. videoMetadataService's class wrapper around six pure functions is a mild example. The mistake is assuming any indirection is "for flexibility later"; if nothing today uses that flexibility, it's a reading tax with no offsetting benefit.

Leaky Abstraction.

A boundary whose implementation details show through the interface anyway, a service method that only makes sense if you know it's backed by a specific cache eviction policy, an API client whose error types mirror one backend's quirks instead of a normalized shape. It's the boundary level version of a promise the module can't actually keep. This is where API design as boundary design and your self identified weak spot in API design and data models meet, the same skill, different label.

Mixed Styling Strategy.

Two competing solutions to the same problem coexisting without a stated reason, twrnc in 9 files and StyleSheet.create in 23 in the mobile app. Neither approach is wrong on its own; the smell is that nothing in the codebase says which one new code should use, so the split can only widen. This is a structural symptom, not a styling opinion, the fix is a stated convention, not necessarily a migration. See Consistency Debt and L10.

Pass Through Props.

A prop threaded through a component that never reads it, purely to reach a descendant several levels down. A couple of these are normal; a chain of four or five is a strong signal that the prop's true owner sits at the wrong position in the tree, the fix is usually Lift State Up done in the other direction (push the owner down) or context, chosen deliberately rather than reflexively. See L09.

Prop Drilling.

The general pattern that produces Pass Through Props at scale, a value needed deep in the tree gets threaded through every intermediate layer. Context and state libraries both "solve" it by hiding the wiring, which trades a visible but annoying problem for an invisible one; the actual fix is asking whether the state is owned at the right level in the first place.

Scroll Fatigue.

The reading cost of a file long enough that understanding any one piece requires holding unrelated context in your head while scrolling past it, the practical, felt version of low cohesion. It's a real signal worth acting on, but it's not the same diagnosis as tangled state: a 1,200 line linear wizard can produce scroll fatigue without a single tangled dependency, and splitting it by screen section wouldn't fix anything real. See L08.

Vague Name.

A module name that describes where code landed, not what it does, utils, helpers, common, shared, misc. The name is diagnostic, not decorative: if you genuinely cannot write "this module exists to " without an "and," you've found a line range instead of a boundary. See L02.

Zombie Module.

A module that's still imported somewhere, so it survives dead code detection, but whose only remaining callers are themselves dead, PerfectPhaseDetailScreen.tsx and whatever it's the only route to are both zombies together. The tell is a broken or clearly stale import that nobody has hit at runtime in a long time. See Dead Code (Unreachable).

Team Conventions.

API Design as Boundary Design.

Every API endpoint, service method, or hook signature is a boundary decision wearing a different name, the same judgment (name it precisely, don't generalize before a second caller, keep the contract stable) applies whether the boundary is a REST route or a hook. If API design and data models are an area you're less confident in, that's largely this same skill practiced on a different surface, see api design beyond rest and data modeling for it applied directly.

Code Review Load Bearing Decisions.

Not every choice in a diff deserves review attention, file location is cheap and reversible; public surface, singleton ness, and shared module consumer count are expensive to reverse later and deserve the scrutiny. A review that spends its comments on where a file lives while waving through a new "shared" module with one caller has its priorities backwards. See L10 and code review.

Consistency Debt.

The accumulated cost of a codebase having two (or more) accepted ways to do the same thing, like twrnc vs StyleSheet.create, where each new file has to pick one, and each pick is individually defensible but the aggregate teaches new contributors that either is fine, which guarantees the split never closes on its own. The fix isn't necessarily migrating everything at once; it's picking one for new code and saying so.

Convention Over Configuration.

Making the right structural choice the default one, so contributors don't have to re derive a boundary decision every time, a template folder for new features, a barrel that's the only way in, a lint rule on the one boundary that actually matters. It's a force multiplier for a team; on a two person project the coordination cost it's solving mostly doesn't exist yet, so imposing it early is often pure overhead. See L10.

Data Model as Boundary.

The shape of your data (what fields exist, what's nullable, what's normalized vs denormalized) is itself a boundary between every consumer of that data, changing it is exactly as expensive as changing a service's public interface, often more so because it's harder to grep for every place that assumes the old shape. See data modeling.

Lint Rule as Boundary Enforcement.

An automated rule (no imports from, no default exports from a barrel, no importing a screen from another screen) that turns a convention into something the compiler or CI catches instead of something a reviewer has to remember to say. It's worth the setup cost for the one or two boundaries that actually matter to your architecture, trying to enforce everything this way just produces a lint config nobody trusts. See L10.

Onboarding by Structure.

The idea that a codebase's folder and module structure teaches new contributors the house style without anyone writing it down, six consistently shaped services teach a seventh author the pattern for free; a codebase with no consistent shape teaches nothing, so every new module reinvents its own conventions. Structure is the one piece of documentation nobody can skip, because you have to touch it to add code. See L10.

Public API Discipline.

The practice of deciding, deliberately, what a module exposes rather than letting export decide by default, the difference between a barrel that's a real interface and one that's just "everything in this folder." It's the team scale version of Public vs Private Surface, and it's what makes it safe for one person to refactor a module's internals without a wide search for who might be depending on them.

Template Folder.

A reference example, a fully built feature folder, a canonical hook, that new features are copied from rather than invented from scratch. It's the cheapest way to make the right shape the path of least resistance, and it only stays useful if it's kept current; a stale template teaches yesterday's convention. See L10.

Two Way Door Decision.

A structural choice that's cheap to reverse (a folder location, a component name) versus a one way door (a wire format, an auth boundary, a published API) that's expensive or impossible to undo cleanly. Knowing which kind of door you're walking through changes how much deliberation it deserves, spending a design doc on a two way door wastes the doc; making a one way door casually is how you end up defending an early mistake for years. See design docs adrs and staff level thinking.

Patterns Named From Your Code.

Cache Aside Pattern.

A caching strategy where the caller checks a cache first, and on a miss, computes the value and writes it to the cache before returning, the shape shared by frameExtractionService and poseAnalysisService, both with on disk backing. It's a pattern, not a class hierarchy; recognizing two modules share it is not, by itself, a reason to extract a common base (see Premature Abstraction) unless a third real consumer of the shared behavior itself shows up.

Event Union.

A discriminated union type covering every event a module can emit, used by callers via exhaustive switch/pattern matching so the compiler catches an unhandled case. PlaybackEngine.ts uses one to communicate playback state changes to whatever's listening, without that listener needing to be a React component. It's the type system half of what makes a service safe to consume from multiple places, see Contract.

Exponential Backoff.

A retry strategy where each failed attempt waits longer than the last before retrying, used by poseAnalysisService around its unreliable operation. It's a behavior that belongs entirely inside the service's boundary, callers ask for a result and get one (eventually) or an error; they don't need to know retries happened at all. Surfacing backoff details to callers would be a Leaky Abstraction.

Map Based Registry.

A pattern where a Map (or similar keyed store) tracks live instances of something, globalCameraManager uses one, keyed presumably by camera identity, holding animated presets per entry. It's the right shape when there can legitimately be more than one of a thing and the module needs to look any of them up by key, as opposed to a plain singleton value holding exactly one.

Observer / Pub Sub Pattern.

A pattern where subscribers register callbacks and get notified when something happens, decoupling the thing that changes from the things that react to it, voice implements this with an unsubscribe closure, meaning each subscriber gets back a specific function to cleanly remove itself later. It's the standard shape for "many things care about one event stream" and its main failure mode is a forgotten unsubscribe, which is exactly what the closure returning design guards against.

rAF Loop / Outside React State.

A pattern where state that needs frame rate updates (60Hz) lives and updates entirely outside React's render cycle, using requestAnimationFrame directly, and only surfaces to components through an explicit, throttled bridge. PlaybackEngine.ts (1,086 lines) is built this way deliberately, routing a 60Hz update through React state would either throttle needlessly or thrash renders. It's the sharpest example in your codebase of "not everything should be a component," and the honest justification is measurable: React's render cycle is the wrong tool for that update rate, not a stylistic preference.

Wrapper Class With No State.

A class with a constructor, methods, and zero instance fields, every method could be a named export and nothing would change for any caller. videoMetadataService is this: six pure functions wrapped in a class. It's the cleanest possible case of L01's claim that a boundary is a bet paid whether or not it wins, this one isn't costing much, but it isn't buying anything either, which is the tell that the class wrapper was reflex, not a decision.

Related Guides.
frontend architecture tradeoffs, the broader tradeoff space this guide's boundary decisions live inside
refactoring, the general mechanics of the moves listed above
domain driven design, bounded contexts, the system level analog of a module boundary
api design beyond rest and data modeling, boundary design applied to APIs and data, your named weak areas
testing strategy and writing good tests, what a seam (see L06) is actually for
code review, where load bearing vs cheap decisions get argued about in practice
staff level thinking, reversibility and two way door reasoning applied more broadly

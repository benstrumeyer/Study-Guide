# Randomisation & Assignment

> Random assignment is the entire source of the causal claim; deterministic hashing, unit of randomisation, hash quality, and sticky bucketing.

**Tier:** Beginner  ·  **Lesson handle:** On paper, trace a user through assignment three times — as an anonymous visitor, immediately after signing in, and a week later on a new device — and show which identity fields keep their bucket and which don't.

---

## Intuition

Imagine you want to know whether a new fertilizer makes tomato plants grow taller. You have a hundred seedlings in a greenhouse. If you let the gardener walk down the rows and decide by eye which plants get the new fertilizer — maybe the ones that already look a little weak, because "they need the help," or maybe the ones nearest the door, because that's convenient — then at harvest time you cannot say the fertilizer caused any height difference you see. The weak plants might have caught up because they had more room to grow. The plants near the door might get more sun. Something about *how the plants were chosen* is now tangled up with the outcome, and you cannot pull those two things apart. The gardener's judgment, however well-intentioned, has smuggled a competing explanation into your data.

Now imagine instead the gardener assigns fertilizer by flipping a coin for every single seedling, and writes the coin flip down before looking at the plant. Weak plants, strong plants, plants near the door, plants near the window — every seedling has the exact same chance of ending up in either group. If the fertilizer group ends up taller on average, there is really only one thing left that could explain it, because the coin flip erased every other systematic difference between the groups before the experiment even started. That erasure — not the fertilizer, not the measurement, not the statistics afterward — is what makes the height difference at harvest time a *causal* claim instead of just an interesting pattern.

This is the entire job of randomisation in an A/B test. Rung 1 established that an experiment is a machine for building a comparable parallel universe you can subtract from reality. Randomisation is the machine part. It is not a nice-to-have statistical ritual bolted onto the front of an experiment — it is the mechanism that makes control and treatment comparable in every way except the one thing you changed. Break the coin flip, and you have broken the entire claim, no matter how sophisticated the analysis is afterward. A perfectly executed statistical test run on a badly randomised split is not a slightly-weaker experiment. It is not an experiment at all. It is an observational comparison wearing an experiment's clothes.

The rest of this lesson is about how software actually flips that coin — reliably, repeatably, and without a phone call back to a central server every time a user loads a page — and about the two ways that coin flip quietly breaks even when everyone believes they're running a real experiment.

---

## What's actually happening

### Why the coin flip is the whole claim

Go back to the tomato plants. Suppose instead of a coin flip, the gardener used a rule: give the new fertilizer to every plant in an even-numbered pot. That sounds neutral — pot numbers have nothing to do with plant biology, right? But if the pots were filled in order and the greenhouse worker filled the stronger seedlings first (because they were easier to handle), even-numbered pots might systematically contain slightly different plants than odd-numbered ones. The rule *looks* arbitrary but is secretly correlated with something that affects the outcome. This is the general danger: any assignment rule that correlates, even faintly and even unintentionally, with anything that affects the outcome you're measuring poisons the comparison.

In software this shows up constantly, and rarely on purpose. Assign treatment based on account creation date, and you've correlated treatment with tenure — long-time users behave differently than brand-new ones regardless of what you changed. Assign based on the last digit of a user ID that was handed out sequentially, and if IDs were sometimes reused after account deletion or handed out in geographic batches, you've correlated treatment with something you didn't intend. Assign by which server happened to handle a request, and if your load balancer routes certain regions to certain servers, you've correlated treatment with geography. None of these are as obvious as "the gardener picked the weak ones," but the mechanism is identical: something non-random is doing the choosing, and that something is now a rival explanation for whatever difference you observe.

The fix is the same as in the greenhouse: assignment has to be a real coin flip — statistically independent of every characteristic of the unit being assigned. Once that's true, the only systematic difference between control and treatment, on average, across enough units, is the treatment itself. That's the whole engine. Everything else in this lesson is about implementing that coin flip correctly in a distributed system that can't afford to actually flip a physical coin for every request.

### The unit of randomisation

Before you can flip any coin, you need to decide *what* you're flipping it for. A **unit of randomisation** is the thing that gets assigned a variation and keeps that variation for the life of the experiment. The obvious candidates are a user, a session, an account, or a device, and the choice is not cosmetic — it determines what kind of contamination is possible and what kind of effect you can even detect.

**User** is the most common choice for product experiments. One person, one variation, for as long as the experiment runs. This works well when the thing you're testing is something a person experiences continuously — a redesigned navigation, a new recommendation algorithm, a pricing page. The person carries a consistent experience across every visit.

**Session** randomises per visit rather than per person. The same person could see control on Monday and treatment on Tuesday. This is sometimes deliberate — you might genuinely want to measure a session-level effect, like whether a different checkout flow converts better *within a single visit*, independent of who the visitor is. But if the thing you're testing has any effect that persists across visits — brand perception, a feature the user has to learn, a preference they form — session-level randomisation will scramble that. The user who saw treatment on Monday and control on Tuesday now has a Tuesday behaviour that is contaminated by their Monday exposure. You are no longer comparing two clean universes; you are comparing a universe against a *mixture* of universes, which shrinks the difference you're trying to measure and makes the experiment less sensitive than it should be, or in the worst case gives you a wrong-signed answer.

**Account** matters when the product is used by multiple people under one paying entity — a workspace, a company, a shared login. If you randomise per user but the feature affects shared, team-visible state (a shared dashboard, a collaborative document, an admin setting that every teammate sees), then users on the same account who landed in different variations are now polluting each other's experience. One teammate's control view might display data shaped by a teammate's treatment-driven action. Account-level randomisation avoids this by keeping every person under one account in the same variation.

**Device** matters when a person is logged in on their phone and their laptop and you can't reliably tie those two together, or when the product doesn't have accounts at all. Device-level randomisation means the same physical browser or app installation keeps its assignment, but the same *person* on a different device might not.

The failure mode to internalise: **mixing units inside one experiment corrupts the result even if each individual assignment was a fair coin flip.** If half your traffic is randomised by user and the other half by session — say, because logged-in and logged-out traffic go through different code paths that were built at different times by different teams — you no longer have one clean split. You have two different experiments glued together and reported as one number, and the contamination between them is invisible in the topline metric. The rule is not "pick the theoretically ideal unit" so much as "pick a unit and use it everywhere, consistently, for the life of the experiment," because a consistent slightly-suboptimal unit produces an interpretable result, while an inconsistent mix produces a number that looks like a result but isn't one.

```mermaid
flowchart LR
  Q["What are you<br/>randomising by?"] --> U["User"]
  Q --> S["Session"]
  Q --> A["Account"]
  Q --> D["Device"]

  U --> UF["Fails when: effect only<br/>shows up within one visit<br/>and you needed session grain"]
  S --> SF["Fails when: effect persists<br/>across visits — same person<br/>bounces between variations,<br/>diluting the signal"]
  A --> AF["Fails when: randomised<br/>per-user but feature is<br/>shared/team-visible —<br/>teammates pollute each<br/>other's experience"]
  D --> DF["Fails when: same person,<br/>different devices, land in<br/>different variations —<br/>no consistent experience<br/>to attribute an effect to"]

  style UF fill:#3a1f1f,stroke:#a33,color:#fff
  style SF fill:#3a1f1f,stroke:#a33,color:#fff
  style AF fill:#3a1f1f,stroke:#a33,color:#fff
  style DF fill:#3a1f1f,stroke:#a33,color:#fff
```

### Deterministic hashing: flipping the coin without a phone call

Here is the practical problem: a user's browser needs to know which variation to render, right now, without waiting for a network round trip to a central "assignment server" every time. And the *next* time that same user shows up — five minutes later, or five days later — they need to get the *same* variation, or you've just recreated the session-mixing problem from above.

You can't solve this by storing "user 4471 -> treatment" in a giant lookup table and querying it on every page load, at least not as your primary mechanism — that's a real-time dependency on every single request, and it doesn't even solve the deeper problem, which is that you'd still need something deterministic to decide what to *write* into that table the first time. The elegant solution used across the industry is **deterministic hashing**: instead of storing a decision, you compute it, the same way, every time, from information you already have.

The idea: take a **stable unit ID** (a user ID, an account ID, a device ID — whatever your chosen unit of randomisation is) and combine it with a **seed** unique to this particular experiment. Run that combination through a hash function. A hash function takes an input and produces a number that looks essentially random but is completely reproducible — the same input always produces the same output. Map that output number into a fixed range, called the **bucket space** — say, 0 through 9,999 — and that number is the user's **bucket** for this experiment. Finally, carve the bucket space into ranges and assign each range to a variation: buckets 0–4999 might mean control, and 5000–9999 might mean treatment, for a 50/50 split.

The payoff is enormous and worth sitting with. This computation can run entirely on the client, in a mobile app, in an edge function, anywhere — with zero network calls and zero shared state. Nobody has to remember anything. The user's assignment is not *stored*, it is *derived*, every single time, from the same two ingredients: their stable ID and the experiment's seed. Ask the question today, ask it again next month, ask it from a different server in a different data center — same ID, same seed, same hash function, same answer. That's what "deterministic" buys you: perfect consistency without a database.

The seed is what keeps different experiments independent of each other. If two unrelated experiments hashed the exact same way with no seed difference, every user would land in the same relative position in the bucket space for both experiments — whatever correlation exists between "being in the top half of experiment A" would leak straight into experiment B, because they'd literally be the same bucket. Mixing in an experiment-specific seed scrambles the mapping differently for every experiment, so a user's bucket in experiment A tells you nothing about their bucket in experiment B. This is also what makes it safe to run many experiments concurrently on overlapping populations — a topic Rung 9 returns to when it discusses mutual exclusion.

```mermaid
flowchart TD
  ID["Stable unit ID<br/>e.g. user_id"] --> COMBINE["Combine with<br/>experiment seed"]
  SEED["Experiment seed<br/>unique per experiment"] --> COMBINE
  COMBINE --> HASH["Hash function<br/>(double-hash for v2)"]
  HASH --> BUCKET["Bucket in 0..9999"]
  BUCKET --> RANGE{"Which range?"}
  RANGE -->|"0-4999"| CTRL["Control"]
  RANGE -->|"5000-7499"| TR1["Treatment A"]
  RANGE -->|"7500-9999"| TR2["Treatment B"]

  CTRL --> RESULT["Same ID + same seed,<br/>computed anywhere,<br/>anytime -> same variation.<br/>No round trip. No shared state."]
  TR1 --> RESULT
  TR2 --> RESULT
```

### Hash quality is a correctness concern, not an implementation detail

It is tempting to treat "which hash function" as a footnote — surely any reasonably random-looking hash is good enough? It isn't, and this is the part of randomisation that is most likely to be silently wrong in a real codebase, because a biased hash doesn't crash anything. It just quietly breaks the "every unit has an equal chance" guarantee that the entire causal claim depends on, and nothing in your dashboards will tell you.

GrowthBook, an open-source feature flagging and experimentation platform, documents exactly this kind of problem in its own history, which makes it a genuinely useful concrete example rather than a hypothetical. GrowthBook's original (v1) hashing approach was documented as:

```
fnv32a(value + seed) % 1000 / 1000
```

This takes the unit value and the seed, concatenates them, runs them through the FNV-1a 32-bit hash, and maps the result into 1,000 buckets. GrowthBook's own documentation flags this approach as having a **bias flaw** — the modulo-and-divide construction does not distribute values into buckets with the uniformity you need for a fair split. To be precise about what is and isn't claimed here: this is documented as a bias flaw in the v1 approach, not as something that has been deprecated or removed. It's a real, named correctness issue in a specific, real hashing scheme.

GrowthBook's documented, recommended replacement (v2) is:

```
n = fnv32a(fnv32a(seed + value) + "")
return (n % 10000) / 10000
```

Notice two changes. First, it's a **double hash** — the input is hashed once, and then that output is hashed again — which is a standard technique for improving the statistical distribution of a hash's output when the raw single-hash output has structure or bias in it. Second, the bucket space is finer: 10,000 buckets instead of 1,000, which gives you more precision when you need to carve out a small slice of traffic (a 1% holdout, for instance, is exactly representable in a 10,000-bucket space but only awkwardly representable in a 1,000-bucket space).

The general lesson, independent of any one vendor's specific scheme: the hash function and the bucketing arithmetic are not implementation trivia you can wave away. They are the literal mechanism that implements "every unit has an equal chance of landing in either group." A biased hash function is a biased coin. It will not throw an error. It will not show up as a crash. It will show up — if it shows up at all — as a **sample ratio mismatch**, a split that doesn't match the intended ratio, which is the subject of Rung 7 and is genuinely one of the most important diagnostic checks in this entire discipline. When you inherit an experimentation system, or build one, the hash implementation deserves the same scrutiny you'd give the statistics — arguably more, because a statistics mistake usually gets caught by someone who knows statistics, while a hashing mistake hides in a function nobody thinks to re-derive by hand.

### hashAttribute: choosing what the ID actually is

The hash needs *something* stable to hash. In practice this is exposed as a configuration choice — commonly called a **hashAttribute** — which names the field on the user (or account, session, device — whatever your unit is) that should be fed into the hash. The default is typically something like an internal `id` field, but it's configurable precisely because "the ID" isn't always the same thing in every context. For an experiment scoped to logged-in behaviour, you might hash on the internal user ID. For an experiment that has to work identically for anonymous visitors, you might hash on a device or anonymous-visitor identifier instead. Whatever you choose, the requirement carries forward from everything above: it has to be stable, and it has to be consistent for the life of the experiment, or you've reintroduced the mixed-unit problem from a different angle — this time via a mid-experiment change in *which field* the hash reads, rather than a change in the unit itself.

### Sticky bucketing: the anonymous-to-logged-in seam

Now the hardest practical wrinkle. A visitor arrives at a site with no account. They get hashed on some anonymous identifier — a cookie-based device ID, say — and assigned to treatment. They browse for a while, then they sign up or log in. From this point forward, the system knows them by a *different*, more durable ID: a real user ID. If you naively re-hash using the new user ID and the same seed, you will very likely get a *different* bucket, because the hash function has no idea these two IDs belong to the same human — to the hash, `anon_9f3ac2` and `user_4471` are just two unrelated strings that happen to produce two unrelated numbers.

That's the session-mixing problem again, wearing a different disguise. The person experienced control before signing in and treatment after (or vice versa), and any effect that depends on a consistent experience — which is most effects worth measuring — gets diluted or distorted by the switch.

**Sticky bucketing** is the fix: once a unit has been assigned a variation, that assignment is deliberately preserved even when the identifying information about that unit changes, rather than being recomputed from scratch. Practically, this is commonly implemented with a **fallbackAttribute** — a secondary identifier (like the anonymous device ID) that the system checks against a record of prior assignments when the primary identifier (the new user ID) hasn't been seen before. If the fallback identifier has a previously recorded assignment, that assignment is reused for the newly-linked primary identifier, rather than deriving a fresh one. The user's very first assignment — made back when they were anonymous — is the one that sticks, even as their identity graduates to something more permanent.

Two more pieces round this out. A **bucketVersion** lets you deliberately invalidate all sticky assignments and force a clean re-randomisation — useful if you discover a bug in your targeting logic partway through an experiment and need everyone freshly and correctly assigned rather than perpetually honoring old, possibly-corrupted assignments. And a **minBucketVersion** lets you say "any assignment recorded before version N should be treated as if it doesn't exist" — a floor, rather than a full reset, useful when only some historical assignments are suspect and you want to selectively force re-bucketing for those while leaving the rest sticky.

```mermaid
sequenceDiagram
    participant V as Visitor (anonymous)
    participant App as App / SDK
    participant Store as Sticky bucket store

    V->>App: first visit, no account
    App->>App: hash(seed + anon_device_id) -> bucket 6120 -> treatment
    App->>Store: record assignment for anon_device_id = treatment
    App-->>V: renders treatment

    V->>App: signs up, gets user_id
    App->>Store: look up fallbackAttribute anon_device_id
    Store-->>App: prior assignment found, treatment
    Note over App: sticky bucketing wins,<br/>re-hash on user_id is skipped
    App-->>V: renders treatment, unchanged

    V->>App: returns a week later, logged in
    App->>Store: look up user_id directly
    Store-->>App: treatment, same as before
    App-->>V: renders treatment, still unchanged
    Note over V,Store: one continuous experience,<br/>despite the identity change
```

Without sticky bucketing, every identity transition in your product — anonymous-to-logged-in, device-to-device linking, an account merge — is a silent opportunity for a user to bounce between variations mid-experiment, and that bouncing shows up not as an error but as a quietly weaker, harder-to-trust result.

---

## The workflow (copy this)

Run through these steps whenever you're setting up assignment for a new experiment, or auditing an existing one.

**1. Name the unit of randomisation explicitly, in writing, before touching code.**
Is this experiment randomised by user, session, account, or device? Write the answer down as part of the experiment's design document, not just in code. If your product has both logged-in and logged-out flows, decide up front how anonymous visitors are handled — do they get their own bucket that later becomes sticky, or are they excluded from the experiment entirely until they authenticate?

**2. Confirm the unit is applied consistently across every code path.**
Check the web client, the mobile app, any server-side rendering path, and any backend job that might also make assignment-dependent decisions. If web and mobile compute assignment independently, do they both hash on the same stable identifier? A common, easy-to-miss bug: the web client hashes on a session cookie while the mobile app hashes on a device ID, and a logged-in user moving between the two gets two independent, uncorrelated coin flips instead of one.

**3. Identify the hash function and bucket space actually in use, and read its documentation for known bias issues.**
Don't assume "it's a hash function, it's fine." If you're using an off-the-shelf experimentation platform, check whether it documents a bias flaw in an older hashing version (as GrowthBook does) and confirm you're on the recommended version. If you're rolling your own, understand exactly what hash function is used and how the output is mapped into buckets — a naive `hash(x) % N` can have its own distribution problems depending on the hash function's output characteristics.

**4. Confirm the seed is experiment-specific.**
Verify that the seed fed into the hash is unique per experiment (not, say, a global constant, and not accidentally reused from a previous experiment that was cloned as a starting template). A shared seed across experiments correlates their assignments in a way that can quietly bias interaction effects.

**5. Decide whether sticky bucketing is needed, and if so, wire up the fallback path.**
If your product has any anonymous-to-authenticated transition, or any scenario where a unit's identifying information can change mid-experiment (device linking, account merges, ID migrations), sticky bucketing is not optional polish — it's required for the experiment to measure a coherent, continuous experience. Confirm the fallback attribute is set correctly and test the transition by hand: assign anonymously, authenticate, and verify the bucket doesn't change.

**6. Write a one-paragraph "assignment contract" for the experiment and keep it with the experiment's other documentation.**
State the unit, the hashAttribute, the seed, the bucket ranges per variation, and the sticky-bucketing behaviour. This becomes the first thing you check when Rung 7's sample ratio mismatch check flags a problem — you need a ground truth to compare the observed split against.

---

## Produce the artifact

Before launching an experiment, fill out this assignment design block. It forces every decision in the workflow above into a concrete, checkable form, and it's the document you'll want in hand if a sample ratio mismatch shows up later and you need to audit what assignment was *supposed* to do.

```
=== ASSIGNMENT DESIGN BLOCK ===

Experiment name: _______________________________________

--- UNIT ---
Unit of randomisation:     [user / session / account / device]
Why this unit:              [what effect would mixing units corrupt?]
Anonymous-visitor handling: [own bucket + sticky / excluded until auth]

--- HASH ---
hashAttribute:               [field name, e.g. user_id, anon_device_id]
Hash function + version:     [name, and confirm no known bias flaw]
Bucket space size:           [e.g. 10,000 buckets]
Seed:                        [experiment-specific value, confirm uniqueness]

--- VARIATION RANGES ---
Control:      buckets ____ to ____
Treatment A:  buckets ____ to ____
Treatment B:  buckets ____ to ____ (if applicable)

--- STICKY BUCKETING ---
Needed?                [yes/no — is there an identity transition mid-experiment?]
fallbackAttribute:      [secondary identifier used for lookup]
bucketVersion:          [current version]
minBucketVersion:       [floor, if selectively invalidating]

--- CONSISTENCY CHECK ---
Code paths verified:    [web / mobile / server-render / backend jobs — checked each]
Same unit everywhere?   [yes/no]
Same seed everywhere?   [yes/no]

--- EXPECTED SPLIT ---
Intended ratio:          [e.g. 50/50, or 90/10 for a holdout]
This is the number Rung 7's SRM check will compare observed counts against.
```

Keep this next to the experiment. It is the ground truth that makes a sample ratio mismatch diagnosable instead of mysterious.

---

## Pitfalls

**Pitfall 1: Mixing units of randomisation across code paths**

The web experience hashes on a session ID; the native mobile app, built by a different team on a different timeline, hashes on a device ID. A user who moves between web and mobile mid-experiment gets two unrelated coin flips instead of one, and your topline number is now a blend of two different experiments wearing one name tag.

The tell: assignment logic lives in more than one place, and nobody can point to a single shared definition of "the unit" that both implementations reference.

Fix: pick one unit, one hashAttribute, and centralize the assignment logic (or at minimum the specification of it) so every platform computes the same thing from the same input.

**Pitfall 2: Re-deriving assignment after an identity change instead of using sticky bucketing**

An anonymous visitor is assigned treatment. They sign up. The system re-hashes using their new user ID and gets control. The user's actual experience flipped mid-session, and nobody notices because each individual hash computation was technically correct — the correctness of a single hash operation is not the same as the correctness of the assignment system as a whole.

The tell: assignment is computed fresh, on demand, every time, using whatever identifier happens to be available at that moment, with no lookup against prior assignments.

Fix: implement sticky bucketing — check for a prior assignment via a fallback attribute before computing a fresh hash, and honor the prior assignment when one exists.

**Pitfall 3: Trusting a hash function's uniformity without checking**

An assignment scheme uses a hash-and-modulo approach that looks reasonable and has never thrown an error, so it's assumed to be fine. In reality the specific combination of hash function and bucketing arithmetic has a subtle distribution bias, and the actual split running in production is 53/47 instead of the intended 50/50 — small enough to not be visually obvious, large enough to distort results, especially on marginal effects.

The tell: nobody can point to documentation or a test confirming the hash's output distribution is uniform across the bucket space; the hashing scheme was written once, long ago, and never revisited.

Fix: prefer a documented, widely-used hashing scheme with known-good distribution properties (a double hash, as in GrowthBook's recommended v2 approach, is a reasonable pattern to look for). At minimum, run a large synthetic batch of IDs through your hash function and confirm the resulting bucket distribution is actually close to uniform before trusting it in production. And treat any unexplained split imbalance as a hashing question first, a statistics question second — Rung 7 covers the formal check.

**Pitfall 4: Reusing a seed across unrelated experiments**

A team clones a previous experiment's configuration as a starting template for a new one and forgets to change the seed. Now the two experiments' bucket assignments are correlated — a user in the top half of the bucket space for experiment A is also in the top half for experiment B, because the underlying hash computation is identical. If the two experiments interact even slightly, this correlation contaminates both.

The tell: two experiments show a suspicious relationship in who gets which variation, or a post-hoc audit finds the same seed value configured in more than one experiment.

Fix: generate a fresh, experiment-specific seed for every experiment, and make seed uniqueness part of the launch checklist rather than something assumed to just happen.

**Pitfall 5: Treating "session" as if it means "user"**

A team randomises by session because it was the easiest identifier to reach at the point in the code where assignment happens, without examining whether the effect being tested is one that needs to persist across visits. The same user bounces between variations across multiple sessions during the experiment window, and any effect that depends on a consistent, learnable experience gets diluted in a way that's invisible in the resulting numbers — it just looks like a smaller, noisier effect than reality.

The tell: the metric of interest is something that plausibly builds up over multiple visits (habit formation, trust, learning a new UI), but assignment resets every session.

Fix: match the unit of randomisation to the nature of the effect being measured, not to whichever identifier happens to be convenient in the code where the assignment call is made.

---

## Terms used

- **Randomisation** — assigning units to control or treatment by a process statistically independent of any characteristic of the unit, so no property of the unit can systematically differ between groups.

- **Unit of randomisation** — the entity that receives one variation assignment for the life of an experiment; commonly a user, session, account, or device.

- **Deterministic hashing** — computing an assignment from a stable ID and an experiment seed via a hash function, such that the same inputs always produce the same output, with no need to store or look up a prior decision.

- **Seed** — a value unique to one experiment, mixed into the hash input so that different experiments produce independent, uncorrelated bucket assignments for the same unit.

- **Bucket space** — the fixed range of numeric outputs (e.g., 0 to 9,999) that a hash's output is mapped into; variations are assigned by carving this range into contiguous sub-ranges.

- **hashAttribute** — the configurable name of the field (e.g., a user ID or anonymous device ID) that is fed into the hash function as the stable unit identifier.

- **Sticky bucketing** — preserving a unit's original assignment across an identity change (such as anonymous-to-logged-in) rather than recomputing a fresh hash from new identifying information.

- **fallbackAttribute** — a secondary identifier checked against prior assignment records when the primary identifier hasn't been seen before, used to implement sticky bucketing across an identity transition.

- **bucketVersion / minBucketVersion** — a version marker on assignments used to deliberately invalidate some or all prior sticky assignments and force re-randomisation, e.g., after fixing a targeting bug.

- **Sample ratio mismatch (SRM)** — an observed split that doesn't match the intended assignment ratio; the primary diagnostic signal that assignment (often the hash or the seed) is broken. Covered in depth in Rung 7.

---

## Going deeper

**Read:**

- If you're using an off-the-shelf experimentation or feature-flagging platform, find and read its documentation on how it computes assignment specifically — the hash function, the bucket space size, and whether it documents any known issues with older hashing versions. GrowthBook's own build-your-own-SDK documentation is a genuinely useful concrete reference here because it explicitly names its v1 bias flaw and its recommended v2 double-hash scheme rather than glossing over the history.
- Any documentation your platform provides on sticky bucketing, fallback attributes, and identity resolution across anonymous-to-authenticated transitions — this is exactly the kind of detail that's easy to configure wrong without realizing it, because the failure is silent.

**Practice:**

Take a feature you're currently building, or one you use regularly as a product, and answer these on paper: What would the unit of randomisation be for an experiment on this feature — user, session, account, or device — and why would the *other* choices corrupt the result? Where in the product does an anonymous-to-authenticated identity transition happen, and would sticky bucketing be needed for this specific feature? If you don't have access to a real hashing implementation to inspect, sketch out on paper what fields would need to feed into the hash (unit ID, seed) and what the bucket ranges would look like for a 50/50 split versus a 90/10 holdout split.

**Bridge to Rung 3:**

Randomisation answers "who got which variation." It says nothing about whether that assignment ever actually reached the user in a way that mattered. A user can be correctly, fairly, deterministically assigned to treatment and then never actually see the treatment experience — because a page failed to load the new component, because a cache served a stale version, because a client-side flag check raced against the page render and lost. Rung 3 draws the line between assignment and *exposure*, and shows why analyzing the wrong population — everyone assigned, rather than everyone who was actually exposed — dilutes a real effect until it looks like no effect at all.

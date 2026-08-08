# Rung 4 — Hallucinations and the Dependency Surface

> **The model doesn't know what it doesn't know — and it will never tell you. It will just write the fabrication with total confidence.**

**Tier:** Novice  ·  **Lesson handle:** Take a generated change that adds or uses at least one dependency or unfamiliar API and produce a dependency-verification pass — for each new package, confirm and record that it is real / maintained / correctly-versioned / license-checked (naming how you verified provenance), flag any hallucinated or deprecated API you found by checking the real docs, and write the one dependency you would reject and the in-house or vetted alternative you'd use instead.

---

## Intuition

Picture a contractor who has built a thousand houses and can describe, in perfect confident detail, exactly where the load-bearing wall goes in house number 1,001 — before ever seeing the blueprint. Most of the time he's right, because houses rhyme. But every so often the client's house has a room that doesn't exist in any house he's built before, and he describes its wiring anyway, in the same confident voice, because confidence was never gated on whether the room was real.

That's what a language model does with your APIs and your dependencies. It has seen an enormous number of codebases that call `fs.readFileSync`, that import `lodash`, that configure a retry policy with a field called `maxRetries`. When you ask it to write code that needs a retry policy, it will produce a plausible-shaped call — sometimes to the API that actually exists, sometimes to the API that *should* exist by the naming logic of every library like it, whether or not this particular library actually has it. The model cannot distinguish, from the inside, between "I recall this" and "this is what a thing like this is usually called." Both feel the same to it. Both come out with identical confidence.

This is why hallucination in code is a different animal from hallucination in prose. A fabricated historical date just sits there, wrong, waiting for a fact-checker. A fabricated API call *runs*. In a dynamically typed language it doesn't even fail at compile time — it fails at 2am in production when that code path finally executes, or it fails silently by returning `undefined` and being coerced into something that looks like success. And a fabricated *package name* doesn't just fail — it opens a door, because the internet has learned to watch for exactly this pattern and pre-stock it with malware. Rung 4 is about developing the reflex that treats every unfamiliar API and every new dependency in generated code as unverified until you've checked it against reality, not against how confident the model sounded.

---

## What's Actually Happening

### The fabricated API is the mild case, and it still bites

The most common hallucination shape is small: an extra argument to a function, a config key that isn't in the real schema, a return field that isn't actually on the response object, a method that exists on a *sibling* class but not this one. The model isn't inventing nonsense — it's pattern-completing from everything it's seen that rhymes with your library. `axios` has `timeout`; this HTTP client probably does too, right? Sometimes yes, sometimes no. The code reads perfectly naturally either way, because "plausible" is exactly what the model is optimized to produce.

### Why this survives review and even survives running

A fabricated API often survives a human read-through because it looks exactly like real code should look — same casing conventions, same argument order, same vibe as everything else in the file. In statically typed languages the compiler catches a lot of this for free (that's one more reason type systems earn their keep with AI-generated code — see the type-system rungs later in this guide). In dynamically typed languages, nothing stops you: the call just returns `undefined`, or throws a `TypeError` three call frames away from where the mistake actually lives, or — worst case — succeeds silently on a code path that never gets meaningfully exercised until the day it matters.

### The hallucinated dependency turns a mistake into an attack surface

The more dangerous shape: the model doesn't misuse a real package, it invents one — a name that sounds exactly like something that should exist (`fast-json-validate`, `react-use-debounce-hook`, whatever your ecosystem's naming conventions would predict). This isn't a hypothetical academic risk. Researchers have shown LLMs hallucinate non-existent package names at meaningful and *repeatable* rates — the same fake name comes up across many prompts and many models, because it's the statistically obvious name for the thing being described.

### Slopsquatting: attackers are already fishing exactly here

Attackers read the same research you do. They have enumerated the package names models commonly hallucinate and pre-registered malicious packages under those exact names on public registries — a technique with its own name now, "slopsquatting," a cousin of old-school typosquatting except the typo is made by the AI instead of a tired human's fingers. The payload is whatever the attacker wants: credential exfiltration, a reverse shell, a supply-chain implant that rides along in your build for months before anyone notices. An engineer who copies the model's `npm install` suggestion straight into a terminal has just asked a stranger's package to run arbitrary code inside their build, with zero verification in between.

```json
// package.json — generated diff
{
  "dependencies": {
    "axios": "^1.6.0",
    "fast-json-validate": "^2.1.0"
  }
}
```

*`fast-json-validate` reads like a real package name by naming convention alone — it is exactly the shape of name a registry lookup would need to confirm or reject before this diff is merged.*

### The absolute rule this rung exists to install

Never install a dependency the model suggested without independently confirming it is the real, intended, actively maintained package first. Not "it showed up in the completion, so it must be fine." Confirm it exists on the registry you think it's on, confirm the name matches what you actually intended (not a near-miss), confirm it has a real maintenance history, a real repository, real download numbers, before it ever touches your lockfile. This is not paranoia calibrated to a rare event — it is calibrated to a documented, actively exploited attack class with your name on the target list the moment you paste code without checking.

### Training-cutoff drift is the quiet cousin of fabrication

Even when the package is real, the model's knowledge has an expiration date it never mentions. It will confidently import an API that's since been deprecated or removed, pin a version with a known CVE because that was the current version as of its training data, or resurrect a library your team deliberately migrated off six months ago because nobody told the model that migration happened. None of this looks like a hallucination — it looks like ordinary, working code, until you check the date.

### License and provenance you now silently own

Models sometimes reproduce chunks of training-corpus code close to verbatim — a distinctive algorithm, a whole utility function, a recognizable code shape lifted near-intact. When that happens, you've just embedded code of unknown license and unknown provenance into a proprietary product, and you are the one who will answer for it, not the model. Staff-level ownership means treating "where did this code actually come from" as a live question for anything that looks too polished or too specific to be a first-principles solution to your particular problem.

### Unnecessary weight is a cost even when nothing's wrong

Separate from fabrication and drift: the model will happily reach for a full dependency to solve a three-line problem your codebase already solves in-house, or that the standard library already covers. Every dependency — real, well-maintained, correctly licensed — is still attack surface, still a transitive-dependency tree you now must trust, still a thing that can break your build when it changes upstream. "It compiles and the tests pass" is not the bar; "did this need to be a dependency at all" is a question worth asking every time, and it's cheap to ask before the import lands, expensive to ask after three more PRs have built on top of it.

### Why "it looked confident" is the worst possible signal

Every failure mode in this rung shares one root cause: model confidence is not correlated with correctness the way it is with a competent human colleague. When a senior engineer sounds certain, that certainty was usually earned by having checked. When a model sounds certain, it's an artifact of the text-generation process — the next plausible token gets produced whether or not the underlying fact is real, and nothing in the model's output changes texture between "I've verified this" and "I'm pattern-matching this." Staff-level engineers who came up reviewing human-written code have decades of calibrated instinct for when a colleague's confident tone is trustworthy. That instinct is actively miscalibrated against model output, and the fix isn't better intuition — it's swapping intuition for an external check every single time, because intuition has nothing real to grab onto here.

---

## The Workflow (copy this)

1. **Diff the dependency manifest first, before reading any logic.** Open `package.json` / `requirements.txt` / `go.mod` / `Cargo.toml` (whatever your ecosystem uses) and isolate exactly which lines changed. Nothing else in this rung matters if you skip this step — it's the whole surface you're auditing.

2. **For every new package, confirm it is real.** Look it up directly on the registry (npm, PyPI, crates.io, whatever's canonical for your ecosystem) — not via a link the model gave you, via your own search. If it doesn't exist, or exists under a slightly different name than what's imported, stop here — you've caught a hallucination before it touches your lockfile.

3. **Confirm it is the *intended* package, not a plausible-sounding neighbor.** A real package with a similar name to what you actually wanted is not a pass — check the description, the README, the actual exports against what the code expects.

4. **Check maintenance signal.** Last publish date, open issue count and response pattern, star/download trend, whether the repo it points to is archived. A package that's real but abandoned three years ago is a different risk profile than one shipping monthly.

5. **Check the version that got pinned.** Is it current, or is it the version that was current as of the model's training cutoff? Does it carry a known CVE? Run it through whatever advisory tooling your ecosystem has (`npm audit`, `pip-audit`, `cargo audit`, GitHub's advisory database).

6. **Check license compatibility explicitly.** Read the actual license field, not an assumption. Confirm it's compatible with your project's license and distribution model before it's woven into shipped code.

7. **For every unfamiliar API call in the diff (not just new dependencies) — verify against the real docs or the real type signatures**, not against how naturally the call reads. If you can't find the method, argument, or field in the actual documentation or the actual `.d.ts` / stub / source, treat it as a hallucination until proven otherwise.

8. **Ask whether the dependency needed to exist at all.** Could this be a dozen lines using something already in the codebase or the standard library? If yes, that's your rejection candidate for the artifact below.

9. **Write the verification down before you approve or merge.** Not from memory, not "I'm pretty sure I checked" — an artifact, because the whole point of this rung is that confidence is exactly the thing that can't be trusted here.

---

## Produce the Artifact

```
## Dependency-Verification Pass — <PR / diff reference>

### New or changed dependencies
| Package | Real? (registry checked) | Intended name? | Maintained? (last publish / issues) | Version: current or stale-pin? | CVE check | License | Verdict |
|---|---|---|---|---|---|---|---|
| example-pkg | yes — npmjs.com/package/example-pkg | yes | yes, published 3wk ago | current | clean | MIT, compatible | ACCEPT |
| fast-json-validate | NOT FOUND on npm | -- | -- | -- | -- | -- | REJECT — hallucinated name |

### Unfamiliar APIs checked against real docs
- <method/field/argument> — verified against <doc link / type def / source> — real / does-not-exist / deprecated

### Rejected dependency + alternative
- Rejected: <package> — reason: <hallucinated / unmaintained / license-incompatible / unnecessary weight for the problem>
- Alternative: <in-house utility / stdlib / already-vetted package already in the tree>

### Sign-off
- [ ] Every new package confirmed to exist under its exact imported name on the real registry
- [ ] Every new package's maintenance status checked, not assumed
- [ ] Every version pin checked against current + advisory databases
- [ ] Every license checked, not assumed compatible
- [ ] Every unfamiliar API call checked against real docs/types, not accepted on read-through alone
- [ ] At least one dependency-necessity judgment recorded, even if the answer is "yes, needed"
```

---

## Pitfalls

**Pitfall 1: Trusting the API because the code compiled**

The tell: TypeScript didn't complain, so you assume the call is real and correctly used. In a loosely typed corner (a `any`-cast object, a dynamic property lookup, a JS file with no types at all) the compiler has nothing to check against — it will happily let a fabricated field through.

Fix: for any call into a library you didn't write, check the actual type definitions or docs regardless of whether the compiler stayed quiet. A clean compile is evidence of syntactic validity, not semantic reality.

---

**Pitfall 2: Copy-pasting the model's `npm install` line straight into a terminal**

The tell: the suggested command is right there, convenient, and looks exactly like every other install command you've run a thousand times. You run it before opening a browser tab.

Fix: registry lookup before install, every time, no exceptions for "it's probably fine." This is the single highest-leverage habit in this entire rung — it's the one that stands directly between a hallucination and a supply-chain compromise landing in your lockfile.

---

**Pitfall 3: Assuming a well-known-sounding package name means a well-known package**

The tell: the name uses conventions you recognize — scoped like a real org (`@company/utils`), or phrased like a real utility (`array-flatten-deep`) — so it "feels" established.

Fix: familiarity of naming pattern is not verification. Slopsquatted packages are deliberately named to feel established. Check download counts and repository history, not vibes.

---

**Pitfall 4: Treating "the version number looks recent" as "the version is current"**

The tell: the pinned version has a plausible-looking semver like `4.2.1`, so you assume it's near the latest release.

Fix: actually diff the pinned version against the registry's current version and check the changelog for anything security-relevant in between. A model's sense of "current" is frozen at its training cutoff, which may be a year or more stale.

---

**Pitfall 5: Skipping license review because the code "isn't going anywhere"**

The tell: the reasoning "it's just an internal tool" or "we're not distributing this" gets used to skip the license check entirely.

Fix: license terms often govern more than distribution — some require attribution even for internal use, some (certain copyleft variants) have implications the moment the code is linked into a build at all. Check the actual license text, don't reason from what feels convenient.

---

**Pitfall 6: Accepting a heavyweight dependency for a problem you already solved**

The tell: a PR imports a new charting library, date library, or validation framework, and somewhere else in the codebase there's already one that does the same job — nobody checked before accepting the suggestion.

Fix: grep the codebase for the capability before accepting a new dependency for it. The question isn't "is this package good," it's "did we need a new package at all."

---

## Terms Used

- **Hallucination (code)**: A model output that is syntactically plausible and stylistically consistent with real code, but does not correspond to anything that actually exists — a fabricated API, argument, config field, or package.

- **Fabricated API**: A method, argument, config option, or return field the model invented because it matches the naming logic of the library, without verifying the library actually has it.

- **Slopsquatting**: The practice of registering malicious packages under names that language models are known to hallucinate, so that developers who blindly install a model's suggestion pull hostile code into their build.

- **Training cutoff**: The date past which a model has no knowledge of the world — new package versions, new deprecations, new CVEs, and migrations your team completed after that date are all invisible to it, and it will not flag its own blind spot.

- **Provenance**: The verifiable origin of a piece of code or a package — who wrote it, where it's hosted, its license, its maintenance history — as distinct from how plausible or well-written it looks.

- **Supply-chain attack surface**: The total set of third-party code that runs as part of your build or application, each additional dependency (and its transitive dependencies) widening the set of code you must implicitly trust.

- **Dependency necessity check**: The deliberate question of whether a new dependency is required at all, versus solvable with existing in-house code or the standard library, asked before acceptance rather than after the import has already spread through the codebase.

- **Stale-pin**: A dependency version that was correct or current as of the model's training data but has since been superseded — potentially missing security patches that shipped after the cutoff.

---

## Going Deeper

**Read:** Find your ecosystem's package registry security advisory (npm's advisory database, PyPI's, RustSec for crates.io) and read three real slopsquatting or typosquatting incident writeups. Notice how close the malicious package's name is to the real, expected one — this is the pattern-match you're training your eye to catch before you type `install`.

**Practice:** Take a recent generated diff — yours or a teammate's — that touched a dependency manifest, and run the full verification pass in the artifact template above, even if you already merged it. Compare how long the pass takes against how long the original review took. That gap is the corner that usually gets cut.

**Practice:** Ask a model to write a small function against a library you know reasonably well, in an area of the API you know it's thin on — an obscure config option, a less-common method. See if it fabricates. Then ask it to name a package for a narrow, oddly specific task ("a package that debounces React state updates with a leading-edge option") and check whether the name it gives you actually exists. Do this once and the abstract risk in this lesson stops being abstract.

**Bridge to Rung 5:** Verifying that a dependency is real and an API actually exists is necessary, but it's not sufficient — a completely real, well-maintained, correctly-versioned dependency can still be used in a way that reproduces an insecure pattern the model absorbed from the *average* of its training data, because average code is not secure code. Rung 5, "The Security Review of Generated Code," picks up exactly where this rung's verification leaves off: once you know the building blocks are real, the next question is whether the way they're assembled is safe.

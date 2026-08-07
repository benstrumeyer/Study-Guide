# first build, first baseline
> Run a first Chromatic build end to end and internalize the comparison unit: a baseline is the last snapshot a human accepted, not the last build and not main.

**Tier:** beginner  |  **Lesson handle:** first-build-and-baseline

## Intuition

Imagine you hire a photographer to take a picture of every exhibit in a museum, every single day, forever. The first day they show up, they take the pictures — but there's nothing to compare them to yet. There's no "yesterday's photo of the dinosaur skeleton" to hold up next to today's. So day one isn't a comparison at all. It's just... the record. The starting point. Every photo from day one becomes the reference photo — the one all future days get compared against, until a human looks at a new photo and says "yes, that's the correct new normal" and swaps it in.

That's exactly what happens the first time you run Chromatic. It's not a test run in the sense of "pass or fail" — there's no pre-existing truth to measure against. Every story in your Storybook gets photographed (snapshotted) for the first time, and every one of those photos immediately becomes the **baseline**: the thing every future snapshot of that story will be compared to, until someone deliberately updates it.

This is the single most common source of first-day confusion with Chromatic. People expect the first build to either pass or fail something. It does neither. It just... establishes the museum's first day of photographs.

## What's actually happening

When you run Chromatic, here is the literal sequence of events, in order:

1. **It builds your Storybook.** Chromatic doesn't render your app — it renders your Storybook, the same static build you'd get from running your Storybook's build script locally.
2. **It uploads that build.** The built Storybook (HTML, JS, assets — everything needed to render every story) gets pushed up to Chromatic's servers.
3. **It publishes the build at a URL.** You get a shareable link to that exact Storybook snapshot-in-time — useful for showing a teammate "here's what the UI looked like on this commit," independent of any diffing.
4. **It renders every story in cloud browsers.** Chromatic spins up real browsers in its own infrastructure (not your machine) and loads each story exactly the way a browser would.
5. **It captures a snapshot per story** (per browser, per viewport, per mode — more on that arithmetic below). A snapshot is a pixel-accurate capture of that rendered story.

None of these five steps involve comparison yet. Comparison is a sixth, separate step: each new snapshot gets diffed against its baseline, if one exists. On your first build, none exist — so step six does nothing, silently, for every story.

```mermaid
flowchart LR
    A[npx chromatic] --> B[Build Storybook]
    B --> C[Upload build]
    C --> D[Publish at URL]
    D --> E[Render every story<br/>in cloud browsers]
    E --> F[Capture snapshots]
    F --> G{Baseline exists<br/>for this story?}
    G -- "no (build #1)" --> H[Snapshot becomes<br/>the baseline. No diff.]
    G -- "yes (build #2+)" --> I[Compare pixel-by-pixel.<br/>Diff surfaces if different.]
```
*Caption: the same five steps run every build — only step six's outcome changes once a baseline exists.*

### Why build one has zero diffs, and why that's correct

If you've used almost any other testing tool, "zero failures" reads as a good sign — something passed. With Chromatic's first build, "zero diffs" doesn't mean anything passed a check. It means there was no prior photograph to compare against, so the concept of a diff doesn't apply yet. Every story you have — 12 stories, 200 stories, doesn't matter — gets accepted as an initial baseline automatically, because there's no meaningful alternative. You haven't reviewed anything. You've just planted the flag.

The real test of whether Chromatic is "working" starts on **build two**, when you make some change (or make no change at all) and run it again. That's when comparison actually happens, and that's covered in the next lesson.

### Defining "baseline" precisely — and the wrong mental models to unlearn

Here is the exact definition, and it's worth sitting with because almost every wrong intuition about Chromatic traces back to getting this wrong:

> **A baseline is the last snapshot for that story that a human accepted.**

That's it. Not "the last build that ran." Not "whatever is on `main` right now." Not "the most recent screenshot, period." A human — through the UI Tests review flow (accept/deny), covered in the next lesson — has to look at a snapshot and approve it before it becomes the new baseline for that story.

Three mental models people bring in from other tools, and why each one is wrong here:

- **"The baseline is the latest build."** Wrong — you can run Chromatic ten times in a row with an unreviewed visual change sitting in every one of those builds, and the baseline never moves. It's frozen at the last *accepted* snapshot, no matter how many newer, unreviewed builds pile up on top of it.
- **"The baseline is whatever's on `main`."** Wrong in general — baselines are tracked and reconciled per branch via Git ancestry, and a feature branch's baseline traces back through its own history, not by magically pointing at `main`'s current tip. (`--auto-accept-changes` is often used *on* `main` specifically because teams treat main as pre-approved — but that's a policy choice layered on top of the mechanism, not the mechanism itself.)
- **"The baseline is the last green build."** Wrong — "green" isn't even a concept Chromatic emits on its own for visual changes the way a test runner emits pass/fail. A build can complete successfully and still be sitting on unreviewed diffs. Completion of a build and acceptance of a snapshot are two different events.

> **Common misconception:** "I ran Chromatic and it succeeded, so my baselines are up to date." Running Chromatic only captures new snapshots and computes diffs. It does not accept anything. Baselines only move when a human (or an explicit auto-accept policy) approves a snapshot.

## The workflow (copy this)

Install the CLI as a dev dependency — it's a build-time tool, not something your app ships with:

```bash
npm install --save-dev chromatic
```

Run it, pointing at your project with a token:

```bash
npx chromatic --project-token <token>
```

**The token never gets typed into a command you commit, and never gets hardcoded into a script checked into source control.** It identifies your Chromatic project and authorizes uploads to it — treat it like any other secret. In practice that means:

- Locally, put it in an environment variable and reference that variable, or use a local `.env` file that's git-ignored.
- In CI, store it as a repository/CI secret (e.g., a GitHub Actions secret) and inject it as an environment variable at run time.

A minimal local invocation reading from the environment:

```bash
CHROMATIC_PROJECT_TOKEN=<token> npx chromatic
```

Chromatic's CLI actually reads `CHROMATIC_PROJECT_TOKEN` from the environment automatically, so in most real setups you don't even pass `--project-token` explicitly on the command line — you just make sure that environment variable is set, and run `npx chromatic`. Either form works; the point is the same: the token lives in the environment, never in a file you `git add`.

### Do the arithmetic before you run it

Every axis you snapshot across multiplies your total snapshot count. Before your first run, work out:

```
total snapshots per build = stories × browsers × viewports × modes
```

- **stories** — every story in your Storybook (every named export in every `*.stories.ts` file, roughly).
- **browsers** — how many browser engines you've configured Chromatic to render in.
- **viewports** — how many viewport sizes you're capturing per story.
- **modes** — how many named configurations (theme × locale × whatever else) you've layered on with the `modes` feature (this is covered in depth in [modes, themes, viewports, locales](./L08-modes-and-combinatorics.md)).

If your project has 80 stories, 1 browser, 1 viewport, and no modes configured yet, your first build captures roughly 80 snapshots. Add a second browser and that's 160. Add three modes on top of that and you're at 480 for the exact same 80 stories. This isn't a scare number — it's the number you should actually compute for your own project before you hit enter, because snapshot volume is what Chromatic bills against, and TurboSnap ([the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md)) exists specifically to keep that multiplication from running away from you on every subsequent build.

### Uploading a pre-built Storybook

If your CI pipeline already builds Storybook as a separate step (common when the build is shared with other jobs, or you want to build once and reuse the artifact), you don't need Chromatic to rebuild it. Point Chromatic at the existing build directory:

```bash
npx chromatic --storybook-build-dir ./storybook-static
```

If your `package.json` build script for Storybook isn't named the conventional `build-storybook`, tell Chromatic which script to run instead:

```bash
npx chromatic --build-script-name storybook:build
```

### Safe levers for a first run

Two flags are worth knowing before your very first invocation, specifically because they let you rehearse without committing to a real upload or a real comparison:

- `--dry-run` — runs through the build/upload logic without actually publishing results the way a normal run would, letting you sanity-check your setup.
- `--zip` — uploads the built Storybook as a compressed archive rather than as loose files, which is a transport-level detail (useful on flaky or slow connections) and doesn't change what gets rendered or compared.

Don't read more into either flag than that — they're about *how* the upload happens, not about *what* gets snapshotted or compared.

## Produce the artifact

A first-run checklist you can literally follow, in order:

```bash
# 1. install
npm install --save-dev chromatic

# 2. set the token as an environment variable (never commit it)
export CHROMATIC_PROJECT_TOKEN=chpt_xxxxxxxxxxxxxxxxxxxx   # bash
# or, in CI, add CHROMATIC_PROJECT_TOKEN as a secret and let the
# pipeline inject it — never paste the raw token into the workflow file

# 3. do a dry run first to sanity-check the setup
npx chromatic --dry-run

# 4. run for real
npx chromatic
```

And a small, real `chromatic.config.json` — config keys are the **camelCase** mirror of the CLI's kebab-case flags, so `--storybook-build-dir` becomes `storybookBuildDir`:

```json
{
  "projectToken": "chpt_xxxxxxxxxxxxxxxxxxxx",
  "storybookBuildDir": "storybook-static",
  "exitZeroOnChanges": true
}
```

Putting the token in this file is shown here only to make the CLI-flag-to-config-key mapping concrete — in a real project you would still keep the token out of a committed config file and rely on the `CHROMATIC_PROJECT_TOKEN` environment variable instead, letting the config file hold only the non-secret settings.

## Pitfalls

- **Expecting build one to "pass" or "fail."** It does neither. Zero diffs on the first build is not a signal of correctness — it's the absence of anything to compare against.
- **Committing the token.** Even in a private repo, a committed token is a credential leak the moment that repo is ever shared, forked, or made public. Always environment variable or CI secret.
- **Assuming the baseline auto-updates to the latest build.** It doesn't. It sits frozen at the last accepted snapshot until a human (or an explicit auto-accept policy) moves it — see [accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md).
- **Not computing snapshot count before scaling up browsers/viewports/modes.** Going from 1 browser to 3, or adding 4 modes, multiplies every single future build's cost — know the number before you configure it, not after the bill surprises you.
- **Rebuilding Storybook twice** — once via your own CI step and again inside `chromatic` — when you didn't need to. If you already have a built Storybook sitting in CI, use `--storybook-build-dir` instead of letting Chromatic build it again from scratch.

## Terms used

- **Snapshot** — a pixel-accurate capture of one rendered story, taken in a specific browser, viewport, and mode.
- **Baseline** — the last snapshot for a given story that a human has accepted; the reference point every new snapshot of that story is compared against.
- **Build** — one full run of Chromatic: build Storybook, upload, publish, render, snapshot (and compare, if baselines exist).
- **Project token** — the credential that authorizes uploads to a specific Chromatic project; treated as a secret.
- **Mode** — a named combination of global settings (theme, locale, viewport, etc.) a story is additionally snapshotted under; see [modes, themes, viewports, locales](./L08-modes-and-combinatorics.md).

## Going deeper

- [accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md) — what happens the moment a second build actually has something to compare against.
- [TurboSnap and the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md) — how the stories × browsers × viewports × modes number gets tamed on every build after the first.
- [CI integration and PR gates](./L05-ci-and-pr-gates.md) — where the project token actually lives once this moves off your laptop and into a pipeline.

## Check yourself

<details>
<summary>Try to answer before expanding.</summary>

1. Why does the first Chromatic build show zero diffs, and what does "zero diffs" actually mean in that context?
2. Write the precise definition of "baseline." Then name one wrong mental model people substitute for it, and explain concretely why it fails.
3. You have 60 stories, 2 browsers, 1 viewport, and no modes configured. How many snapshots does one build capture? If you add 2 modes, what's the new number?
4. Where should a Chromatic project token live, locally and in CI? Where should it never live?
5. What's the difference between `--storybook-build-dir` and letting Chromatic build Storybook itself — when would you reach for the former?
6. What do `--dry-run` and `--zip` each actually change about a run?

</details>

## TL;DR

Running `npx chromatic` builds your Storybook, uploads and publishes it, then renders and snapshots every story in cloud browsers. Build one has nothing to compare against, so every snapshot becomes an initial baseline and there are zero diffs — that's expected, not a pass signal. A baseline is precisely the last snapshot a human accepted for that story, not "the latest build" and not "whatever's on main." Before scaling up, multiply stories × browsers × viewports × modes to know what one build actually costs. Keep the project token in an env var or CI secret, never committed; use `--storybook-build-dir` / `--build-script-name` when your build step differs from the default, and `--dry-run` / `--zip` as safe first-run levers. Config can live in `chromatic.config.json` with camelCase keys mirroring the CLI's kebab-case flags.

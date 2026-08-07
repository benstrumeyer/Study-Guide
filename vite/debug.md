---
title: "Vite — Frontend Build Tool: Debugging at Staff Level"
tags: [vite, frontend, build-tools, debugging, staff]
---

# Vite — Debugging at Staff Level

> How a Vite build layer actually fails, the order you investigate in, and when a staff engineer stops root-causing and just stabilizes the build.

Vite sits at a nasty seam: it's the machine that turns your source into what the browser runs, which means when it misbehaves you can't fully trust *either* your source or the running output — the bug might live in the translation between them. Worse, it's two machines (dev server and production bundler, see [concepts](./concepts.md)) that fail in different ways, and the most demoralizing bugs are the ones that appear in only one of them. This playbook is about navigating that seam with a method instead of by flailing at config keys.

---

## How this layer fails — a taxonomy

These are the characteristic failure families of a Vite codebase specifically, not generic "the app is broken":

- **Dev-only or build-only bugs (the two-machines split).** The largest category. Dev serves raw ESM, unminified, untree-shaken; build minifies via Oxc, tree-shakes, and rewrites URLs. Any bug that lives purely in that gap — code shaken away as dead, an env var replaced at build but not dev, an asset the bundler couldn't statically see — will reproduce in exactly one machine and mock you in the other.
- **Pre-bundle cache staleness.** The `node_modules/.vite` deps cache goes out of sync with reality after a lockfile change, a linked local package, or a version bump. Symptoms: an import resolving to an old copy, a dep that "doesn't exist" that clearly does, or changes to a dependency not taking effect.
- **Module resolution surprises.** An alias, an export condition (`import`/`require`/`browser`), a symlinked/monorepo package, or a dual CJS/ESM package resolves to a different file than you assumed. The code you're editing isn't the code that's running.
- **HMR boundary failures.** An edit forces a full page reload (losing app state) instead of hot-swapping, or a hot update applies but leaves a stale side effect (a duplicated event listener, a zombie timer) because a `dispose` was missing.
- **Plugin pipeline defects.** Wrong plugin *order* (`enforce`), a plugin that should only run in `build` firing in `serve` or vice versa (`apply`), or two plugins fighting over the same `transform`. The output is subtly wrong and no single plugin looks guilty.
- **Env / `define` static-replacement traps.** A variable wasn't `VITE_`-prefixed so it's `undefined` on the client; or a `define` replacement did a blunt text substitution that landed somewhere you didn't intend.
- **Asset-URL breakage under a non-default `base`.** Works at the site root, 404s under a subpath deploy, because an asset was referenced by a runtime string the bundler never rewrote.
- **Chunking / tree-shaking regressions.** A route that was lazy-loaded got pulled into the main bundle, or a "sideEffects" mislabel caused code to be shaken away or *not* shaken away.

---

## The triage sequence — the first 15 minutes

Order matters because each step cuts the largest remaining ambiguity, cheaply, before the expensive steps.

1. **First: which machine? Dev or build.** Before anything else, establish whether the bug reproduces in `npm run dev`, in `vite preview` on a fresh build, or both. This one question halves your world — it tells you whether you're debugging the on-demand transform pipeline or the bundler, and those share almost no failure modes. Never skip it; a huge fraction of wasted Vite time is spent applying dev-server reasoning to a build-only bug.
2. **Second: is it stale? Prove you're running the code you think you are.** Open the failing module in the browser Network tab (dev) or read the emitted chunk (build) and confirm the actual bytes match your source. If dev, this is also the moment to suspect the deps cache: a quick `--force` restart eliminates pre-bundle staleness as a variable. An astonishing number of "impossible" bugs are just a stale cache or a browser serving from memory.
3. **Third: what did the pipeline actually do to this module?** Now that you know the machine and that it's not stale, open vite-plugin-inspect (dev) or the bundle visualizer (build) and look at the *specific* module. Read the transform chain or the chunk membership. This is where the real cause usually becomes visible, because you're finally looking at Vite's decision instead of its downstream effect.

The logic of the order: step 1 picks your entire toolset, step 2 rules out the cheapest and most common false cause, step 3 is the first step that actually costs attention — so you earn your way to it. Reversing this order (diving into inspect before confirming the machine and freshness) is how people spend an hour explaining a bug that a cache flush would have erased.

---

## Localizing the fault — cutting the search space in half

- **Bisect on the two machines.** Reproducing-in-one-machine-only *is* a bisection: it eliminates every failure mode exclusive to the other machine. A build-only bug immediately clears HMR, the dev server, and the deps cache from suspicion and points you at tree-shaking, minification, or asset rewriting.
- **Bisect the plugin list.** When output is wrong and you suspect a plugin, remove or disable plugins in halves and re-run. Because Vite plugins form an ordered pipeline, a binary search over "which half of the plugins, when removed, fixes it" localizes the offending plugin (or the ordering conflict between two) in a handful of restarts. vite-plugin-inspect shortcuts this by showing the ordered chain directly, but disable-in-halves works even without it.
- **Bisect the module graph with a minimal reproduction.** Copy the failing import into the smallest possible file that still triggers the bug. If it survives, you've cut away the entire rest of the app; if it vanishes, the bug is an *interaction*, and you've learned it needs a neighbor — bisect which neighbor by adding imports back in halves.
- **Bisect on version.** For "it broke after an upgrade," the deps/lockfile is your bisection axis: pin the suspect dependency (or Vite itself) back a version and re-test. Vite's dev/build determinism makes this a clean signal — a version pin that fixes it names the regression's home.
- **Bisect config by emptying it.** For config-shaped mysteries, start from an empty `defineConfig({})` and add your config back in halves. Config interactions (an alias plus a `base` plus an SSR external) produce emergent bugs that only a bisection over the config object itself will isolate.

---

## The hard bugs

**1. The dev/prod-only heisenbug.** Everything works in `npm run dev`; production is broken (or the reverse). *How to corner it:* refuse to debug it in the machine where it doesn't reproduce — that's zero-information time. Reproduce locally under `vite preview` on a real build so you have a fast loop in the machine that shows the bug. Then narrow to the mechanism: is code being tree-shaken away (search the built chunk for the missing symbol — if it's absent, dead-code elimination ate it), is an env var unreplaced (a `VITE_`-prefix or `define` issue that only bites the build), or did an asset URL not get rewritten (grep the built output for a raw source path). The fix is almost never "turn off minification" — that just hides which of these three it was.

**2. The stale pre-bundle ghost.** You changed a dependency (or a linked local package) and Vite keeps running the old one; or a dep intermittently fails to resolve. *How to corner it:* treat the deps cache as guilty until proven innocent — restart with `--force` to drop `node_modules/.vite` and re-optimize from scratch. If that fixes it, the bug was cache staleness and you should ask *why* the cache didn't invalidate (a package that changed without a version bump, common with `npm link` / workspace packages — these often want an `optimizeDeps.exclude` or a `server.watch` inclusion). If `--force` *doesn't* fix it, you've cheaply cleared the single most common suspect and can move on to resolution (`DEBUG=vite:resolve`).

**3. The full-reload-instead-of-hot-swap.** An edit that should hot-update blows away the whole page and your app state. *How to corner it:* watch the WS frames in DevTools — Vite prints a `full-reload` message *with a reason*, naming the module that broke the HMR chain. The cause is almost always a missing accept boundary: some module in the importer chain re-exports or mutates in a way no `import.meta.hot.accept` can absorb, so Vite conservatively falls back to a reload (see [L08](./lessons/L08-mastering-hmr-and-the-hot-update-pipeline.md)). Framework files (React Fast Refresh, Vue SFCs) establish their own boundaries; hand-written non-component modules do not unless you add one. Corner it by walking up from the edited file to the first module that lacks a boundary.

**4. The zombie side effect.** HMR *does* hot-swap, but stale state accumulates — duplicate event listeners after each save, timers that never die, a WebSocket reconnecting on every edit. *How to corner it:* this is the mirror of bug 3 — the accept worked but the *cleanup* didn't. The module replaced itself without a `dispose` callback to tear down its side effects, so the old instance's listeners live on. Reproduce by editing repeatedly and watching the listener/timer count climb, then add the `dispose` that unwinds exactly what the module set up. This is a heisenbug in the classic sense: it only manifests across *edits*, so it's invisible to a fresh page load and to your tests.

**5. The resolution phantom.** You're editing a file, saving, and nothing changes — because the running code is a *different file* than the one you have open (a dual-package CJS/ESM hazard, a wrong export condition, a symlink resolving to a cached copy). *How to corner it:* stop trusting your assumption about which file runs and get ground truth — `DEBUG=vite:resolve` on the exact specifier prints the resolution decision. It will show you the real path, and it's frequently not the one you expected. This bug is nasty precisely because every edit you make is to an innocent file, so it *feels* like Vite is ignoring you.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"My change isn't taking effect" → blaming HMR.** Usually it's the *deps cache* (bug 2) or the browser serving from memory cache, not the hot-update pipeline. Confirm freshness in the Network tab before you touch anything HMR-related.
- **"It's slow to start" → blaming Vite's speed claims.** Cold-start slowness is almost always the *pre-bundle/optimize* step chewing through a new or heavy dependency, not the dev server itself. The terminal log names it. The fix is `optimizeDeps` tuning, not abandoning Vite.
- **"Production is broken, so minification broke my code" → disabling minify.** Turning off `minify` sometimes makes the bug vanish, which *feels* like proof — but it usually just changed timing or naming enough to mask a tree-shaking or env-replacement bug. You've hidden the cause, not found it. Chase which of the three build-only mechanisms it actually was.
- **"The import is undefined" → assuming a bad export.** Frequently it's an env var that wasn't `VITE_`-prefixed (so it's `undefined` on the client by design, not by accident) or a `define` replacement that didn't fire. Check the prefix rule before you go spelunking in the dependency's source.
- **"404 on assets in production" → blaming the CDN.** Very often it's a non-default `base` interacting with a runtime string URL the bundler never rewrote. Reproduce under `vite preview` with the production `base` set — if it 404s there too, the CDN is innocent.
- **"HMR is flaky" → assuming a Vite bug.** The overwhelmingly common cause is a missing accept boundary or a missing `dispose` in *your* code (bugs 3 and 4), which the WS frame log will reveal as an intentional `full-reload` with a reason.

---

## When to stop debugging

Root-causing is a luxury you spend when the build is stable enough to afford it. It is the wrong instinct during an active incident.

**Rollback-first triggers.** If a production deploy is broken and you have a known-good previous artifact, redeploy the previous build *now* and root-cause afterward. Vite builds are deterministic and the output is a static artifact — rolling back is fast, safe, and total. There is almost never a good reason to debug-in-place a broken prod build while users are hitting it when a clean prior `dist/` is one deploy away.

**Mitigate-first triggers.** If a build is failing in CI and blocking every merge, the staff move is to unblock the pipeline first: pin the regressed dependency back a version, or temporarily disable the offending plugin behind a flag, so the team keeps shipping while you investigate the real cause on your own branch. A green pipeline for everyone else is worth more than your being right quickly.

**Preserving evidence while you stabilize.** The discipline that separates a clean rollback from a lost investigation:

- **Capture the broken artifact and its inputs before you roll back.** Save the failing `dist/` (or its build log), the exact lockfile, and the Vite/plugin versions. A rollback that discards the evidence turns "we fixed it and learned why" into "it went away and we don't know why," and the second one recurs.
- **Record the reproduction, not just the symptom.** Note which machine reproduced it (dev vs preview), whether `--force` changed anything, and the minimal repro if you found one. That trio is the entire head-start for the post-incident root-cause.
- **Leave the mitigation visibly temporary.** A pinned version or disabled plugin must carry a tracking note, or your "temporary" mitigation becomes permanent tech debt nobody remembers the reason for. The stabilization bought you time; the ticket is what makes you spend it.

The staff judgment in one line: **stabilize on the timescale of the users' pain, root-cause on the timescale of preventing recurrence — and never let the first erase the evidence the second needs.**

---

## See also

- [./tools.md](./tools.md) — the instruments this playbook reaches for, in depth
- [./concepts.md](./concepts.md) — the ten-rung concept ladder these failures map onto
- [../webpack/_index.md](../webpack/_index.md) — the migration source whose mental model most Vite bugs are inherited from
- [../debugging/_index.md](../debugging/_index.md) — the general debugging discipline underneath these domain specifics
- [../web-performance/_index.md](../web-performance/_index.md) — for the chunking and load-time side of build bugs

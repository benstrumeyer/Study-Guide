# Reproducibility and the Shared Baseline

> "Works on my machine" is a joke about an undocumented dependency, not a joke about a lazy engineer.

**Tier:** Advanced
**Lesson handle:** L08-reproducibility-and-the-shared-baseline

## TL;DR

Every project has a real, exact set of things it depends on to run: a Node version, a global CLI someone installed
eighteen months ago, an env var that's been sitting in a shell profile so long you forgot it was load-bearing, a
linter config that only exists in your editor's memory. None of that is written down anywhere a second machine could
read it. That's not a philosophical problem — it's an inventory problem. The fix is cheap and incremental: commit
the lockfile, pin the tool versions, put the config in the repo instead of your head. You don't need Nix on day one.
You need the repo to stop assuming it's being opened by you, on this laptop, in this decade.

## Intuition

Think about what actually has to be true for `git clone` and then "it runs" to hold:

- The right major *and* minor version of the runtime is installed (not just "some Node").
- Every dependency resolves to the same version it resolved to when you last tested it — not "compatible", identical.
- Whatever global tools the scripts assume (a CLI, a compiler, a system library) are present and are the version
  the scripts were written against.
- The env vars the app reads on boot exist, with values that make sense for wherever it's running.
- The formatter/linter agree with what your editor already auto-fixes for you, so CI doesn't relitigate style you
  never see fail locally.
- If you're pairing an agent with the repo — Claude Code, in your case — its own settings (allowed commands,
  hooks, MCP servers) travel with the project instead of living only in your global config.

Every one of those is currently true *only because it's true on your machine, right now*. None of it is asserted
anywhere the next clone, the next contributor, the next CI run, or the next-year version of you can verify. That's
the whole failure mode: not that your setup is wrong, but that it's undocumented, which means it's unverifiable,
which means the day it silently stops being true, nobody notices until something breaks two layers away from the
actual cause.

## What's actually happening

"Works on my machine" bugs are almost always one of five things, and all five are things you can pin:

1. **Runtime version drift.** Node 22 on your machine, Node 18 pinned in the CI image, "latest LTS" for whoever
   clones it next year. A feature you used quietly changes behavior, or a dependency's engines field silently
   refuses to install.
2. **Lockfile absence or staleness.** `package.json` says `^4.2.0`; six months from now `^4.2.0` resolves to
   `4.9.1` with a changed default. Without a committed lockfile (`pnpm-lock.yaml`), "same dependencies" is a
   promise nobody's keeping.
3. **Global tool assumptions.** A script calls a CLI that isn't in `devDependencies` — it's just "installed
   globally", because you installed it globally once, for a different project, and forgot.
4. **Config that lives in the tool, not the repo.** Your editor auto-formats on save with settings that exist only
   in your editor's user preferences. Someone else's editor doesn't format the same way, and now every PR has
   unrelated whitespace diffs, or CI fails a lint rule nobody locally reproduces.
5. **Environment variables in a shell profile.** `.zshrc` or your PowerShell `$PROFILE` sets `API_BASE_URL` or a
   feature flag, and the app has silently depended on it existing since the day you wrote that line. Clone the
   repo somewhere without your profile and the app either crashes opaquely or, worse, runs with a *different*
   default nobody documented existed.

None of these are exotic. They're the ordinary residue of moving fast solo — every one of them was the right call
in the moment (why write a `.nvmrc` for a project only you touch?) and every one of them becomes a debugging session
the day a second context shows up: a second machine, a contributor, a CI runner, or you in eight months having
upgraded your global toolchain for an unrelated project.

```mermaid
flowchart LR
    A["Undeclared dependency<br/>(node version, env var,<br/>global CLI, editor config)"] --> B{"Second context<br/>shows up"}
    B -->|"new machine"| C["Setup fails or<br/>silently misbehaves"]
    B -->|"CI runner"| C
    B -->|"contributor / future you"| C
    C --> D["Debugging session spent<br/>reconstructing what was<br/>never written down"]
```
*The gap between "works for me" and "declared" only costs anything once a second context arrives — but it always arrives.*

## The workflow (copy this)

This is the ordering that costs the least at each step, cheapest first:

1. **Lockfile committed, always.** If you're on pnpm (you are), `pnpm-lock.yaml` is committed from the first
   commit, full stop. `pnpm install --frozen-lockfile` in CI so a drifted lockfile fails loudly instead of quietly
   installing something else.
2. **Pin the runtime version in the repo, not your head.** A `.nvmrc` / `.node-version` file, or the equivalent for
   whatever version manager you land on (below). One line: `22.11.0`. Costs thirty seconds, saves the "why does
   this only fail in CI" session.
3. **Move tool config into the repo.** ESLint/Prettier/`tsconfig` configs live in the repo already for most people
   — the miss is usually the *editor* config (`.vscode/settings.json` with format-on-save rules) and the *agent*
   config. Claude Code project settings (`.claude/settings.json`) — allowlists, hooks, which MCP servers this repo
   expects — belong in the repo for the same reason a linter config does: so the project carries its own rules
   instead of depending on whoever's global config happens to be loaded.
4. **Externalize env vars with a template, not a memory.** Commit a `.env.example` with every var name and a
   placeholder or safe default, never real values (this is the credential-hygiene lesson's territory — see
   [L04](./L04-credential-hygiene-at-the-keyboard.md) — the point here is purely "is the *shape* of the
   configuration documented," not "are the secrets safe").
5. **Write down the bootstrap as commands, not tribal knowledge.** A README section: clone, install, which env vars
   to set and why, how to run it. If you can't paste four commands that take a stranger from clone to running app,
   that's the actual gap — everything upstream of this step exists to make this step short and true.
6. **Pick a reproducibility tool only once the above stops being enough.** This is optional and contextual — see
   the survey below. Most solo projects never need it.

## The cheap substitute

| Risky habit (free now, expensive later) | Cheap substitute (costs about the same, right now) |
|---|---|
| "Latest LTS" assumed, never pinned | Commit `.nvmrc` / `.node-version` — one line, one time |
| `package.json` ranges with no lockfile committed | Commit the lockfile; `--frozen-lockfile` in CI |
| Global CLI installed once, silently required | Add it to `devDependencies` or document it explicitly in the README bootstrap section |
| Editor auto-format settings living only in your user profile | `.vscode/settings.json` (or equivalent) checked into the repo |
| Agent permissions/hooks configured only in `~/.claude/settings.json` | Project-level `.claude/settings.json` for anything the *project* needs, not just you |
| Env vars set once in `.zshrc`/`$PROFILE` and forgotten | `.env.example` naming every var; real values in a local untracked `.env` |
| "I'll remember how to set this up" | A four-command bootstrap section in the README |

None of these cost meaningfully more time than the risky version. That's the actual argument — this isn't
"discipline vs. speed," it's "which of two equally-fast options leaves a trail."

## Produce the artifact

Take one real repo you're actively touching and add the baseline in about ten minutes:

```bash
# 1. Pin the runtime
node --version > .nvmrc
# edit .nvmrc to just the version string, e.g. "22.11.0"

# 2. Confirm the lockfile is committed and CI respects it
git ls-files | grep pnpm-lock.yaml
pnpm install --frozen-lockfile   # should succeed identically to a plain install
```

A minimal `.env.example` (names only, no real values):

```bash
# .env.example
DATABASE_URL=
API_BASE_URL=
FEATURE_FLAG_NEW_CHECKOUT=false
```

A README bootstrap section that's actually enough for solo work:

```markdown
## Setup

1. `nvm use` (or install the Node version in `.nvmrc`)
2. `pnpm install`
3. `cp .env.example .env` and fill in local values
4. `pnpm dev`
```

And a minimal project-level Claude Code settings file so the agent's operating rules travel with the repo instead
of living only in your global config:

```json
// .claude/settings.json
{
  "permissions": {
    "allow": ["Bash(pnpm *)", "Bash(git status)", "Bash(git diff*)"]
  }
}
```

That's the whole artifact. It's not Nix, it's not a devcontainer — it's four small files that turn "ask Ben how
this works" into "read four files."

## What this costs you

Real costs, stated plainly:

- **Pinning the runtime** costs nothing meaningful — one file, checked once, touched again only on a deliberate
  upgrade.
- **The lockfile** costs a slightly larger diff on dependency bumps and occasional merge conflicts in it. Worth it
  the moment more than one person or more than one machine touches the repo — arguably worth it solo too, since
  "past you" counts as a second context.
- **Moving editor/agent config into the repo** costs you having to *think about* what's project-specific versus
  personal preference — that's real effort, not free, and it's the one step in this lesson that's genuinely a
  judgment call rather than a checkbox.
- **The README bootstrap section** costs ten minutes and goes stale if you don't touch it when the setup changes —
  the actual maintenance cost is remembering to update it, not writing it once.
- **Full reproducibility tooling (Nix, devcontainers)** is where the tradeoff can flip negative. For a solo
  prototype, hours spent authoring a flake or a devcontainer spec buy you nothing over the README approach, because
  there's no second machine yet to reproduce onto. This is the "not a bank" case named directly: don't build the
  vault for money that doesn't exist yet.

The honest line: steps 1–5 above are close to free and near-universal — do them by default. Step 6 (a dedicated
reproducibility tool) is genuinely contextual, and for most of your solo work the README is the correct final
answer, not a placeholder for something more serious later.

## Pitfalls

- **Pinning the version and then never updating it.** A `.nvmrc` frozen at a version three majors old is its own
  kind of drift — pin deliberately, and revisit it when you deliberately upgrade, not by accident.
- **`.env.example` that lies.** If it lists five vars but the app actually reads eight, you've documented a false
  baseline that's worse than no baseline, because it looks authoritative.
- **Global agent settings creeping into a repo that other people will use.** If your `~/.claude/settings.json` has
  broad personal allowlists and none of that is scoped to the project, the *project's* `.claude/settings.json`
  should still name what the project specifically needs — not everything you personally trust your agent to do.
- **Confusing "config in the repo" with "reproducible environment."** Committing `.eslintrc` doesn't fix a Node
  version mismatch, and pinning Node doesn't fix a missing system library. These are independent gaps; closing one
  doesn't imply the others are closed.
- **Reaching for Nix/devcontainers as the first move instead of the last one.** The heavy tools solve a real
  problem, but they solve it at a real authoring and maintenance cost — paying that cost before you have a second
  context to reproduce onto is pure overhead.

## Common misconception

> "Reproducibility tooling (Nix, devcontainers) is what makes a project reproducible. If I haven't adopted one of
> those, my project isn't reproducible yet."

Untrue in the way that matters here. A committed lockfile plus a pinned runtime plus a truthful README bootstrap
section gets you the overwhelming majority of practical reproducibility — clone, install, run, correctly — without
touching any of the heavier tools. Nix and devcontainers solve a narrower, deeper problem (byte-for-byte identical
environments down to system libraries, or a fully containerized dev environment for a team standardized on one
editor). Most projects, including most solo ones, never actually have that problem. Treating the heavy tools as the
starting line rather than an available upgrade is how reproducibility work turns into procrastination dressed up as
rigor.

## Check yourself

<details>
<summary>You clone your own repo onto a fresh machine with no dotfiles, no global npm packages, no prior setup. What's the first thing that breaks?</summary>

If you don't know the answer, that's the actual finding — it means something the project depends on is currently
undeclared. Common answers: wrong Node version silently installs different transitive deps, a missing env var
crashes on boot with an unhelpful error, or a script calls a global CLI that isn't documented anywhere.
</details>

<details>
<summary>Is a lockfile a version constraint or a version assertion — and why does the difference matter for a solo project?</summary>

An assertion, not a constraint. `^4.2.0` in `package.json` is a range; the lockfile pins the exact resolved
version everyone actually gets. For a solo project the difference matters the moment you reinstall six months
later on the same machine — without the lockfile, "the same project" quietly becomes a different set of
dependencies.
</details>

<details>
<summary>Name one piece of config currently sitting only in your editor's user preferences (not the repo) that, if it changed or vanished, would change how your code gets formatted or linted.</summary>

Format-on-save rules and editor-level linter integration are the most common answer. If you can't name one, you've
likely already moved this into the repo — good. If you can, that's your next ten-minute fix.
</details>

<details>
<summary>Why is a devcontainer or Nix flake sometimes the *wrong* first move for a new solo project, even though both are strictly more rigorous than a README?</summary>

Because rigor has an authoring and maintenance cost, and that cost only pays off once there's a second context
(teammate, second machine, CI parity requirement) to reproduce onto. Paying it before that context exists is
spending real time solving a problem you don't have yet.
</details>

<details>
<summary>Your `.env.example` lists four variables. The app actually reads seven at boot. What's the actual risk, concretely?</summary>

The next person (including future you) sets up the three undocumented vars either not at all — hitting an opaque
crash — or with a guessed value that happens to run without erroring, silently diverging from the intended
config. The `.env.example` file is now actively misleading rather than merely incomplete.
</details>

## Terms used

Lockfile, pinned runtime version, `.nvmrc`, `.env.example`, project-level agent settings, devcontainer, Nix flake,
mise/asdf — see [../dictionary.md](../dictionary.md) for definitions.

## Going deeper

- [L03-your-machine-is-an-environment.md](./L03-your-machine-is-an-environment.md) — the machine-as-environment
  framing this lesson's config-in-repo habit extends.
- [L04-credential-hygiene-at-the-keyboard.md](./L04-credential-hygiene-at-the-keyboard.md) — `.env.example`'s
  sibling concern: where the *real* values should and shouldn't live.
- [L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — why project-level `.claude/settings.json`
  carries real weight beyond formatting convenience.
- [L09-working-inside-someone-elses-rules.md](./L09-working-inside-someone-elses-rules.md) — the cutover this
  lesson is quietly preparing for: a repo that already declares its own baseline is far cheaper to onboard a team
  onto.
- [../../environments/_index.md](../../environments/_index.md) — the broader environments guide, for infrastructure-level
  environment parity beyond one engineer's local setup.
- [../../docker/_index.md](../../docker/_index.md) — containerization fundamentals underlying devcontainers.

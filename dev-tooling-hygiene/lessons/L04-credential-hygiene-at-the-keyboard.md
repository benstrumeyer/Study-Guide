# Credential Hygiene at the Keyboard

> Credentials don't leak from one dramatic mistake — they leak from a dozen boring places on your machine that never got a policy.

**Tier:** Intermediate
**Lesson handle:** L04-credential-hygiene-at-the-keyboard

## TL;DR

Credentials on a dev machine don't live in one place you can lock down once — they accumulate in shell history, `.env` files, cloud CLI config dirs, editor state, browser session stores, CI logs, and now agent transcripts. You cannot inspect all of those before every commit, and you shouldn't try. Two habits do almost all the work instead: default every project's ambient credentials to something non-production, so the boring accident (a leaked key, a committed `.env`, an agent reading a config file it shouldn't) costs you nothing; and make the one credential that actually matters — production — something you cannot casually possess, so there's nothing sensitive sitting around to leak in the first place. Layer scanning on top as a backstop, not as the plan.

## Intuition

Ask "where are my secrets?" and you'll get a satisfying, wrong answer: "in my `.env` file, which is gitignored." That's true and it's maybe 10% of the surface. The rest is places nobody designed to hold secrets but that accumulate them anyway, because every tool that ever touched a credential leaves a trace somewhere:

- Your shell echoes the command you ran, and if that command had `--api-key sk-live-...` inline, it's now sitting in `.bash_history` or `.zsh_history` in plaintext, forever, unrelated to git.
- A cloud CLI you authenticated once (`aws configure`, `gcloud auth login`) wrote a token to `~/.aws` or `~/.config/gcloud` that outlives the terminal session where you typed it.
- Your editor's workspace state, extensions, and language-server caches sometimes persist environment variables or connection strings you pasted in to test something.
- Your browser's cookie store holds live session tokens for every admin panel, dashboard, and SaaS console you're logged into — and browser profiles get zipped up, synced, and backed up without anyone thinking of them as a credential store.
- CI logs echo environment variables constantly, especially in debug output, and CI log retention is usually "forever, searchable" by default.
- And now, agent transcripts. If you asked Claude Code to debug a connection issue and it read your `.env` or shelled out `env`, the value is in the transcript too — a new artifact type nobody's mental model of "secrets" includes yet.

The reason this matters more than it used to: an agent moving through your filesystem at machine speed is more likely to *stumble into* one of these locations than you are by hand, simply because it reads more files per session than you do. Anthropic's own Claude Code auto mode (2026) explicitly flags reading SSH keys, cloud credential directories, browser profiles, shell history, and session transcripts as a recognized risk category subject to blocking rules — which is useful independent confirmation that this is a live surface, not a hypothetical one.

The fix isn't "audit all these locations before every commit" — that doesn't scale and you'll stop doing it within a week. The fix is making the credentials that live in those locations boring by default, so an accidental leak from any of them is a shrug, not an incident.

## What's actually happening

Two separate problems get conflated under "secrets management," and they need different solutions:

**Problem 1: ambient leakage.** Credentials end up in places you didn't intend, through totally ordinary tool use — a pasted key in a debugging session, a CLI auth token cached on disk, a `.env` that got committed because `.gitignore` didn't exist yet when the repo was young. This is inevitable at some rate. You cannot get it to zero. You can only control what it costs when it happens.

**Problem 2: standing possession of high-value credentials.** A production database password, a live payment-processor key, a prod admin token — sitting in a `.env` file on your laptop, valid indefinitely, usable by anything that can read that file (including, now, an agent you gave broad tool access to). This is the one worth real design effort, because the blast radius if it leaks is not "rotate a staging key," it's "someone has prod."

```mermaid
flowchart LR
    subgraph accum["Where credentials accumulate (ambient leakage)"]
        A[shell history]
        B[".env files"]
        C["cloud CLI config<br/>(~/.aws, ~/.config/gcloud)"]
        D["editor / IDE state"]
        E["browser session store"]
        F["CI logs"]
        G["agent transcripts"]
    end
    accum --> H{What kind of<br/>credential leaked?}
    H -->|non-production| I["boring — rotate, move on"]
    H -->|production| J["incident"]
    style I fill:#2d5,stroke:#080,color:#000
    style J fill:#d55,stroke:#800,color:#fff
```
*The same accident, seven different sources — the outcome depends entirely on which credential was sitting there, not on which location leaked.*

The mistake is trying to solve Problem 1 by being more careful. You will not out-discipline seven independent leak surfaces, three of which (browser cookies, editor caches, CI log retention) aren't even under your direct control at the moment of leak. You solve Problem 1 by making sure whatever's sitting in those locations is low-stakes. You solve Problem 2 separately, by not letting the high-stakes thing sit anywhere long enough to be found.

## The workflow (copy this)

**1. Every project gets a non-production credential set as the default, full stop.** When you scaffold a new project or clone one, the first `.env` you create points at a dev database, a sandbox API key, a staging bucket — never the real thing. This is true even for solo side projects where "staging" feels like theater. The point isn't the environment name, it's that the value in the file is one you'd be mildly annoyed, not alarmed, to see posted publicly.

**2. Production credentials never touch a file on disk as a standing artifact.** If you need prod access, it's requested at the moment you need it — a scoped, time-limited token from your cloud provider's STS/IAM equivalent, a one-time credential from a secrets manager, an SSH cert with a short TTL — and it expires on its own. You never write `PROD_DB_PASSWORD=` into a `.env` and forget it's there for the next six months.

**3. Gitignore the credential-shaped files before the first commit, not after the first leak.** `.env`, `.env.local`, `*.pem`, `credentials.json` — in the ignore file before `git init` finishes, so there is never a commit in history that contains one to scrub later.

**4. Run a secret scanner locally, pre-commit, cheap and fast.** Gitleaks as a pre-commit hook catches the "oops, pasted a key into a config file" case before it ever reaches a remote. This is a backstop for problem 1, not a substitute for making the credential non-production in the first place — a scanner that catches a leaked staging key has saved you a rotation; a scanner that catches a leaked prod key has saved you an incident, and you'd rather not depend on catching it.

**5. Rotate cloud CLI tokens and check what's cached, periodically, not obsessively.** `~/.aws/credentials`, `~/.config/gcloud/`, and similar directories accumulate long-lived tokens from `aws configure` and `gcloud auth login` sessions you forgot you ran. Once every so often — quarterly is plenty for a solo setup — glance at what's in there and clear what you don't recognize.

**6. Treat agent transcripts and MCP config as a credential surface, not a debugging log.** If you asked an agent to inspect environment variables or read a config file while troubleshooting, assume the value is now in a transcript stored somewhere. Don't paste production secrets into a chat to "let Claude see what's wrong" — describe the shape of the problem instead, or use a scoped/rotated value for the debugging session.

## The cheap substitute

| Risky habit | Why it feels reasonable | Cheap substitute |
|---|---|---|
| Prod DB password lives in a local `.env`, used for months | "I need it constantly, typing it each time is annoying" | Pull a scoped, short-lived credential from your provider's temporary-credential mechanism when you actually need prod access; let it expire on its own |
| Pasting a real API key into a chat/agent session to debug a connection issue | Fastest way to show the agent the actual value | Describe the symptom and let the agent inspect config *structure* (is the var set, right length, right prefix) without you ever typing the value into the transcript |
| One `.env` shared across dev/staging/prod, switched by comment/uncomment | Only one file to maintain | `.env.development`, `.env.staging` as separate files from day one; prod values never enter a file with `.env` in the name at all |
| Skipping `.gitignore` setup "for now, it's just a prototype" | Feels like premature process on a throwaway repo | Copy a standard `.gitignore` template (or run `gh repo create` with a gitignore preset) as part of the very first commit — costs one command, not zero, but close to it |
| Leaving old cloud CLI auth sessions cached indefinitely | Never surfaces as a problem until it does | A calendar reminder every quarter to skim `~/.aws`, `~/.config/gcloud`, and revoke what's stale |
| Assuming "it's gitignored so it's fine" and never running a scanner | Feels sufficient | A one-line pre-commit Gitleaks hook — catches the case where gitignore was added *after* a secret already landed in an earlier commit, or where a secret leaks through a different file entirely |

## Produce the artifact

The artifact here is a small, durable setup, not a document. Three pieces, all cheap:

**1. A `.gitignore` credential block**, dropped into any new repo before the first commit:

```gitignore
# credentials — never commit
.env
.env.*
!.env.example
*.pem
*.key
credentials.json
service-account*.json
```

**2. A pre-commit Gitleaks hook.** With Gitleaks installed, wiring it into a repo's pre-commit step is one config file:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

This is the local, fast layer. A scheduled deeper pass (TruffleHog, or GitHub's own secret scanning if the repo is hosted there) is the second layer, and platform push protection — where available — is the backstop that catches what both of the above missed on the way out the door. You don't need all three for a solo repo; Gitleaks pre-commit alone covers the overwhelming majority of the accidental-paste case. Add the deeper/scheduled layer once a repo has other contributors, or once it holds anything you'd genuinely mind seeing public.

**3. A one-line personal checklist for new projects** — the thing you actually check when scaffolding, not a document you write once and never reopen:

```
[ ] .env.example committed, .env gitignored
[ ] Default credentials point at dev/sandbox, not prod
[ ] No prod credential written to any file with .env in the name
[ ] Gitleaks pre-commit hook present
```

That's the whole artifact. It's small on purpose — the goal is that it survives being applied at 11pm on a project you're excited about, not that it's comprehensive.

```mermaid
flowchart TD
    N["New project scaffolded"] --> G[".gitignore credential block<br/>added before first commit"]
    G --> H["Gitleaks pre-commit hook wired"]
    H --> D["Default .env points at<br/>dev/sandbox credentials"]
    D --> P{"Need prod access?"}
    P -->|yes| S["Pull short-lived scoped<br/>credential on demand"]
    P -->|no| Done["Keep working — nothing<br/>sensitive is sitting on disk"]
    S --> Expire["Credential expires on its own —<br/>nothing to forget or clean up"]
```
*The setup cost is three small artifacts at project start; everything downstream of it is free.*

## What this costs you

Honestly: the non-production-default habit costs almost nothing. You were going to make a `.env` file anyway; making it point at sandbox values instead of real ones is the same amount of typing.

The pre-commit scanner costs a few seconds per commit and, occasionally, a false-positive prompt you have to dismiss — mildly annoying, not a real tax.

The genuine cost is in habit 2 — not letting production credentials sit on disk as standing artifacts. If your cloud provider or infrastructure doesn't have a clean short-lived-credential story set up yet, "pull a scoped token on demand" is more setup than "paste the password into `.env` once." For a solo project where you're the only one who'll ever touch prod, and the credential's blast radius is bounded (a staging Stripe key, a personal droplet), this is a legitimate place to eat the risk rather than build the machinery — a prototype is not a bank, and building short-lived-credential infrastructure for a project with one user and no real money moving through it is solving a problem you don't have yet.

Where it stops being optional: the moment a credential's blast radius includes other people's data, real money, or an audience beyond you — a customer database, a production payment key, anything with an SLA. At that point the cost of *not* doing it (one bad afternoon, one leaked transcript, one forgotten `.env` on a machine that gets compromised) is categorically larger than the cost of doing it, and the calculus flips.

## Pitfalls

- **Believing `.gitignore` retroactively fixes a secret already committed.** Ignoring a file going forward doesn't remove it from history. If a secret ever lands in a commit, the fix is rotating the credential, not just adding a gitignore line after the fact — treat "already committed" as "already leaked," because reflogs, forks, and mirrors can outlive your local cleanup.
- **Treating the scanner as the plan.** Gitleaks catches what you paste into tracked files. It does not see your shell history, your browser cookie jar, or your agent's transcript. If the whole strategy is "the scanner will catch it," you've solved the 20% you can automate and ignored the 80% you can't.
- **One `.env` for every environment, toggled by comments.** This is how a prod value ends up copy-pasted into the same file structure that gets casually shared, screenshotted, or read by a tool that has no idea one of the four blocks in the file is different from the other three.
- **Forgetting that cloud CLI auth is a standing credential too.** `aws configure` and `gcloud auth login` don't feel like "storing a secret" because there's no file you consciously wrote — but the token they cache behaves exactly like one, indefinitely, until you rotate or revoke it.
- **Pasting a real key into an agent chat "just to debug it."** The transcript is now a copy of the secret, stored wherever your session history lives, outside of any of your git-based scanning.

## Common misconception

> "My secrets are safe because they're gitignored."

Gitignore protects one narrow thing: that file not getting committed to *this* git history going forward. It does nothing for shell history, cloud CLI caches, browser sessions, CI logs, or agent transcripts — five of the seven places credentials actually accumulate. Gitignore is necessary and worth exactly zero seconds of complacency about the rest.

> "Secret scanning means I don't have to think about where credentials live."

A scanner is a backstop for the moment something almost went wrong. The habit that actually reduces incidents is upstream of that — making sure the thing sitting in your `.env` on any given day is a value you wouldn't mind rotating in public, so the scanner catching (or missing) it is a non-event either way.

## Check yourself

<details>
<summary>You're setting up a new solo side project tonight. What's the one thing you do before writing any code that matters here?</summary>

Add the credential-shaped `.gitignore` block and point the default `.env` at sandbox/dev values before the first real commit — not after you notice you've been committing something sensitive.
</details>

<details>
<summary>Why is "it's gitignored" not sufficient reassurance on its own?</summary>

Gitignore only prevents future commits to that file in that repo. It does nothing for shell history, cloud CLI config caches, browser session stores, CI log output, or agent transcripts — the other places a credential can end up.
</details>

<details>
<summary>You just asked an agent to debug a failing API call by pasting the real production API key into the chat so it could see the value. What went wrong, and what should you have done instead?</summary>

The key is now stored in the session transcript, outside any git-based scanning. You should have described the symptom (wrong length, wrong prefix, 401 vs 403) or let the agent inspect whether the variable is set and shaped correctly without you typing the actual value in — or used a scoped, disposable value for the debugging session instead of the real one.
</details>

<details>
<summary>A prod database password has been sitting in your local `.env` for four months because "I need it constantly." Is this always wrong?</summary>

Not always — for a genuinely solo, low-stakes project it's a legitimate risk to eat rather than build short-lived-credential infrastructure for. It stops being acceptable once the blast radius includes other people's data, real money, or anything with an SLA — at that point the standing-credential cost outweighs the setup cost of pulling a scoped token on demand.
</details>

<details>
<summary>You discover a secret was committed three commits ago, but you added it to `.gitignore` since then. Is the credential still exposed?</summary>

Yes. Treat it as already leaked — rotate the credential. The gitignore entry stops future commits; it does not remove the value from history, and that history can persist in reflogs, forks, clones, or mirrors you don't control.
</details>

<details>
<summary>Where does layering Gitleaks + TruffleHog/SaaS scanning + platform push protection actually pay off, versus being overkill?</summary>

The full three-layer stack earns its keep once a repo has other contributors or holds anything you'd mind seeing public. For a solo repo, a local Gitleaks pre-commit hook alone covers the overwhelming majority of the realistic failure mode (accidental paste); adding the deeper scheduled layer before that point is process for its own sake.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: ambient credential, secret scanning, short-lived credential, blast radius, push protection.

## Going deeper

- [./L03-your-machine-is-an-environment.md](./L03-your-machine-is-an-environment.md) — the broader frame this lesson sits inside: your laptop as an unmonitored environment with real blast radius.
- [./L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — permission modes and allowlisting, for the agent side of "what can read my credentials."
- [./L02-the-yolo-catalogue.md](./L02-the-yolo-catalogue.md) — the wider family of skip-the-check habits this lesson's two habits are drawn from.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — the deeper, org-scale treatment of secret storage and rotation systems.
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the human-and-process path to production this lesson deliberately doesn't cover.
- [../../data-custody/_index.md](../../data-custody/_index.md) — for the adjacent question of who else's data you're responsible for, not just your own credentials.
- [../../occupational-hazards/_index.md](../../occupational-hazards/_index.md) — the rule catalogue this guide's habits feed into.

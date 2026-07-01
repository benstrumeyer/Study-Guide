# Lesson 2 — Environment Variables and the .env File

> **The first real move**: pull every credential out of your source files, hand it to the operating system's key-value envelope, keep local values in a gitignored .env, and ship a blank form called .env.example so nobody on your team is ever blocked.

**Tier:** Beginner  ·  **Lesson handle:** The rung-1 program refactored to read its credential from an env var, supplied via a gitignored .env, with a committed .env.example and a `git status` proving the real values are untracked.

---

## Intuition

Imagine you are staying at a hotel and you need to carry around a significant amount of cash for the week. The naive move is to leave the bills loose in the nightstand drawer — visible to anyone who opens it, photographed by any cleaning crew with a phone, and still there in the drawer even after you check out and new guests arrive. That is a hardcoded secret in source code: available to anyone who reads the file, permanently baked into every copy ever cloned, and still visible in git history long after you think you deleted it.

Now imagine the hotel has a safe in the room, but the safe itself is in your luggage, and your luggage gets checked by airline security, scanned by customs, and eventually lost on a carousel where strangers handle it. That is a secret committed to a private repository: it feels enclosed, but the container travels to places you did not anticipate.

The environment variable is neither of those. It is more like a note pinned inside your room that says "if you need the cash, ask the front desk — they will hand you an envelope." The cash is not in the room. The note does not reveal the amount. The front desk keeps a log of who asked. The secret lives somewhere else entirely and is handed to you at the moment you need it — which in our case is when the program starts up — rather than being baked into the physical room (the source file) forever.

The `.env` file in local development is your personal shortcut so you do not have to walk to the front desk manually every time you start your laptop. You keep your own sticky note of the real value on your own desk, in your own locked drawer (a gitignored file on your machine). The `.env.example` is the blank printed form the hotel gives every new guest so they know which desk to walk to and what information to ask for — all the key names listed, all the values left empty, safe to photocopy and hand to anyone.

This lesson is about making that move: out of the source file, into the process environment, with a local convenience file that never touches version control.

It is explicitly a floor, not a ceiling. By the end of rung 2 you will be better than 90% of code that ships today. But you will also understand, precisely, what problems this approach does not solve — which is what rung 3 is about.

---

## What's actually happening

### The process environment as a key-value map

When the operating system launches a program, it does not just hand the program a list of arguments. It also hands it an environment: a flat key-value map of strings, sometimes called the process environment or env. Every process running on a machine has one. You can see your own shell's environment by running `printenv` (Unix) or `Get-ChildItem Env:` (PowerShell).

The keys are conventionally uppercase strings with underscores: `DATABASE_URL`, `STRIPE_SECRET_KEY`, `JWT_SIGNING_KEY`. The values are strings. That is the entire data model — no nesting, no types, just string keys and string values.

When a parent process spawns a child process, the child inherits a copy of the parent's environment by default. This is how a shell variable set in your terminal reaches a child program: the shell writes the variable into its own env and the child inherits it.

The critical word is copy. The child gets a snapshot. If the child modifies its copy, the parent does not see that change. This inheritance model means that if you set a variable in your shell before running your app, the app gets that value — which is exactly the injection mechanism we will use.

The operating system makes this map accessible to programs through the standard C library function `getenv()`, and every language runtime wraps it in a first-class way. In Python it is `os.environ`. In Node.js it is `process.env`. In Go it is `os.Getenv()`. In Ruby it is `ENV`. In Rust it is `std::env::var()`. In Java it is `System.getenv()`. The call is almost always just "look up this key in the map the OS gave me when I started."

### Reading at runtime

"At runtime" is a precise phrase here. It means the value is resolved when the process executes the lookup, not when the source file was written, not when it was compiled, not when a container image was built. The source file contains only the key name — a string like `"DATABASE_URL"` — and says nothing about the value. The value arrives from outside.

Here is a before-and-after to make this concrete.

Before (the rung-1 pattern, the thing we are fixing):

```python
# config.py — DO NOT DO THIS
DB_URL = "postgresql://admin:s3cr3tpassword@db.prod.example.com/myapp"
STRIPE_KEY = "sk_live_abcdef1234567890"
```

After (the rung-2 pattern):

```python
# config.py
import os

DB_URL = os.environ["DATABASE_URL"]
STRIPE_KEY = os.environ["STRIPE_SECRET_KEY"]
```

The source file now contains no secret at all. It contains only a contract: "I expect a key called DATABASE_URL to exist in my environment. If it does not, I will fail immediately with a clear error."

That last part — failing immediately with a clear error — is better than silently proceeding with a `None` value. Many runtimes let you choose between a hard lookup that raises if the key is missing and a soft lookup that returns a default. Use the hard lookup for secrets. A missing secret at startup is a misconfiguration you want to know about right away, not a `None` that causes a confusing crash at a deeper call site.

```python
# hard lookup — will raise KeyError if missing (preferred)
DB_URL = os.environ["DATABASE_URL"]

# soft lookup — returns None if missing (do NOT use for secrets)
DB_URL = os.environ.get("DATABASE_URL")  # dangerous: silently uses None
```

In Node.js the same pattern:

```javascript
// Hard lookup pattern
const dbUrl = process.env.DATABASE_URL;
if (!dbUrl) {
  throw new Error("DATABASE_URL is required but was not set");
}
```

In Go:

```go
dbURL, ok := os.LookupEnv("DATABASE_URL")
if !ok {
  log.Fatal("DATABASE_URL is required but was not set")
}
```

Validate presence at startup. One clean sweep through all required env vars before your application does anything else. If any are missing, print a helpful message listing exactly which ones are absent and exit. This is friendly to both human developers and automated deployment pipelines.

### The .env file: a local-dev convenience loader

In production, environment variables arrive from somewhere real: your cloud platform's secret injection system, a container orchestrator's secret mount, a CI/CD pipeline's secure variable store, or a startup script that fetches them from a secret manager. You do not need a `.env` file in production. The process environment is already populated correctly before your app starts.

In local development, you do not want to manually export every variable in your terminal before each run, and you do not want to clutter your shell's global environment with credentials that are only meaningful to one project. The `.env` file solves this: it is a flat text file in the root of your project directory that a small library reads at startup and uses to populate the process environment.

The format is simple:

```
DATABASE_URL=postgresql://admin:mypassword@localhost/myapp_dev
STRIPE_SECRET_KEY=sk_test_yourlocaltestkey
API_TIMEOUT_SECONDS=30
```

Key-value pairs, one per line, no spaces around the equals sign (though most loaders are lenient), no quotes required unless the value contains spaces or special characters. Lines beginning with `#` are treated as comments.

The loader — `python-dotenv` in Python, `dotenv` in Node.js, `godotenv` in Go — reads this file at the start of your program (or before tests run) and for each key that is not already set in the real environment, writes the value into the process environment. The "not already set" part is important: the real environment wins over the file. This means that in production, where variables come from a real injector, the file has no effect even if it somehow existed.

```python
# Python: load .env at the top of your entry point
from dotenv import load_dotenv
load_dotenv()  # reads .env if present, populates os.environ
```

```javascript
// Node.js: at the very top of your entry point
require('dotenv').config();
// or with ES modules
import 'dotenv/config';
```

The `.env` file is a local-dev convenience tool. That is its entire job. It is not a secret manager. It is not a production config system. It is a way to avoid typing `export DATABASE_URL=...` in your terminal every time you open a new tab.

### The one line that matters: adding .env to .gitignore

Here is the part where many teams undo all their own work.

You have moved your secrets out of source files. You have put them in a `.env` file. You run `git add .` and commit. The `.env` file is now in your repository. You have put your secrets in version control, via a slightly indirect path. The git history is permanent. Everyone who clones the repo gets your credentials. You are back where you started, worse in some ways because you thought you were safe.

The fix is a single line in your `.gitignore` file at the root of your project:

```
.env
```

That is it. That single line tells git to never track this file, never include it in `git add .`, never show it in `git status` as something to stage. It becomes invisible to git.

Some teams also add variants to be thorough:

```
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
.env.*.local
```

The pattern depends on which naming conventions your framework uses. The important thing is that any file containing real credential values is covered.

After you add the line, verify it worked:

```
git status
```

Your `.env` file should not appear in the output. If it does appear, the gitignore either has a typo or you already staged/committed the file in a previous commit (in which case you need to untrack it: `git rm --cached .env`).

If `.env` was ever committed — even once, even in the distant past, even before you "deleted" it — the secret is still in history. `git log --all -- .env` will show you those commits. The credential must be considered compromised and rotated. Rewriting history with `git filter-branch` or `git filter-repo` is possible but it does not help if the repo was ever cloned or pushed to a remote, because those copies still have the old history.

This is why rung 1 hammered on "git history is permanent." The `.env` pattern only saves you if the `.env` file is gitignored before it ever contains a real value.

### .env.example: the committed blank form

Once `.env` is gitignored, a new problem appears: a developer clones your repo, tries to run the app, and has no idea what environment variables are required. The app crashes with a mysterious `KeyError: 'DATABASE_URL'` and they spend twenty minutes digging through code to figure out what to set.

The solution is `.env.example` (some projects call it `.env.template` or `.env.sample` — the convention is not universal, but `.env.example` is the most common). This file is committed to the repository. It contains all the same keys as your real `.env`, but with placeholder or blank values:

```
# .env.example — copy this to .env and fill in the real values
# Never commit the filled-in .env to version control.

DATABASE_URL=postgresql://localhost/myapp_dev
STRIPE_SECRET_KEY=sk_test_REPLACE_ME
JWT_SIGNING_SECRET=REPLACE_WITH_A_LONG_RANDOM_STRING
API_TIMEOUT_SECONDS=30
EMAIL_FROM_ADDRESS=noreply@example.com
REDIS_URL=redis://localhost:6379
```

Notice what this file contains: key names, reasonable structural placeholders (enough to show the expected format — a Postgres URL looks like `postgresql://host/db`, not just `REPLACE_ME`), and comments explaining anything non-obvious. What it never contains: real passwords, real API keys, real tokens.

The workflow for a new developer is now: clone the repo, copy `.env.example` to `.env`, fill in the blanks, run the app. No spelunking. No tribal knowledge.

Keep `.env.example` in sync with real `.env` changes. When you add a new required env var, add it to `.env.example` in the same pull request. Treat a stale `.env.example` as a documentation bug. Some teams add a startup check that compares the keys present in `.env.example` against the keys available in the environment, and warns if any are missing — this is a simple sanity check worth adding once your key count grows beyond a handful.

### The twelve-factor framing

In 2012, engineers at Heroku described a methodology for building software-as-a-service applications that could be deployed and scaled cleanly. They called it the twelve-factor app methodology. Factor III — one of the twelve — is "Config: Store config in the environment."

Their definition of config is precise: config is everything that is likely to vary between deployment environments (development, staging, production). Specifically, database URLs, credentials for external services, per-deployment values like the canonical hostname. Code that does not change between deployments is not config.

The key test they offer: could you open-source your codebase right now, without compromising any credentials? If yes, your config is properly separated from your code. If no, something is hardcoded that should not be.

Environment variables pass this test. A source file with embedded credentials does not. The `.env` pattern is the most accessible way to implement factor III in local development — you are reaching for env vars from your process environment, and you happen to be populating that environment from a local file for convenience.

The twelve-factor methodology is not a law, and not every factor is right for every project. But factor III is nearly universally accepted as correct. Separating config from code makes codebases safer, more portable, and easier to operate.

### Spectrum: hardcoded to managed

It helps to see env vars not as "the answer" but as one point on a spectrum. Understanding where you are on the spectrum clarifies what you have gained and what you have not.

**Hardcoded literal** — `password = "s3cr3t"` in a source file. Worst possible. Secret is in the diff, in the history, in every clone, in every search result.

**Env var from a .env file** — (this rung). Secret is out of source code. `.env` is gitignored. Better. But the `.env` file lives unencrypted on the developer's disk. It is shared informally ("just Slack me the .env"). There is no rotation. There is no audit log. If a developer's laptop is compromised, all project secrets on that machine are exposed.

**Env var from a real injector** — a platform (Heroku, Railway, Render, Fly.io) lets you configure environment variables through its dashboard or CLI, and injects them into the running process at startup. No `.env` file exists anywhere in the production environment. Slightly better: the values are stored in the platform's config store rather than a file on a dev machine, and there is often some access control around who can view them.

**Fetched at runtime from a secret manager** — the application starts up, authenticates to a secret manager (AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault), and retrieves the credential value at runtime. The env var may still be used as the in-process holder, but the source of truth is the managed store with its encryption, access control, versioning, and audit log. This is rungs 4 and beyond.

Understanding this spectrum is the rung-2 lesson in a sentence: moving to env vars from `.env` is a real improvement — you are solidly better than hardcoded — and it is not a stopping point. The next rungs explain precisely what you still have not solved.

---

## The workflow (copy this)

Use this procedure every time you add a new credential or refactor an existing one.

1. **Identify every literal secret in your codebase.** Search for the obvious patterns: quoted strings that look like passwords, tokens, or keys; connection strings with credentials embedded; any value you would be embarrassed to post publicly. In a small project this is a quick scan. In a larger one, tools like `git grep`, `trufflehog`, or `gitleaks` can help — but at this rung, a careful manual read is sufficient.

2. **For each literal, decide on a clear, descriptive env var name.** Use the convention `SERVICE_THING`: `DATABASE_URL`, `STRIPE_SECRET_KEY`, `SENDGRID_API_KEY`, `REDIS_URL`, `JWT_SIGNING_SECRET`. All caps, underscores, no spaces. The name should be self-explanatory to someone who has never seen your codebase.

3. **Replace each literal with a hard lookup from the process environment.** Write the replacement in your language's idiomatic style. Make it fail loudly at startup if the key is missing. Do not wrap this in a try/except that swallows the error.

4. **Create a `.env` file in the project root.** Write your real local credentials into it. This file is for your machine only.

5. **Add `.env` to your `.gitignore`.** One line: `.env`. Then immediately run `git status` to confirm the file does not appear. If the repo already has a `.gitignore`, open it and look before adding — it may already be there.

6. **Run `git status` one more time and look carefully.** Your `.env` should be absent. If it appears under "Untracked files," your gitignore line may have a typo or trailing space. Fix it. Do not proceed until the file is invisible to git.

7. **Create `.env.example` in the project root.** Copy the key names from your real `.env`. Replace every value with a blank or a clearly fake placeholder that shows the expected format. Add comments for anything non-obvious.

8. **Commit `.gitignore` and `.env.example`.** These two files are safe to commit and should be committed together in the same change as the code refactor that removed the hardcoded literals. Your commit message should describe what you did: "Move credentials to environment variables; add .env.example."

9. **Test the application end-to-end.** With your real `.env` on disk and the loader active, the app should behave identically to how it did with hardcoded values. If it crashes with a missing key error, you missed a literal or your `.env` is incomplete.

10. **If working in a team, communicate the change.** Tell your teammates to copy `.env.example` to `.env` and fill in their own values. If there is a shared dev database with a single password, share that password through a secure channel (a password manager's share feature, a brief Slack DM that both parties delete, not a Jira comment or a PR description).

---

## Produce the artifact

Below is the complete set of files you produce at the end of this rung. Adapt the code to your language; the structure is the same in every language.

**The refactored program (`app.py`, `index.js`, or your equivalent entry point):**

```python
# app.py (Python example)
import os
from dotenv import load_dotenv

# Load .env into process.env at startup (no-op if file is absent or in production
# where a real injector has already populated the environment)
load_dotenv()

# --- Startup validation: fail loudly if anything is missing ---
_REQUIRED = [
    "DATABASE_URL",
    "STRIPE_SECRET_KEY",
    "JWT_SIGNING_SECRET",
]
_missing = [k for k in _REQUIRED if not os.environ.get(k)]
if _missing:
    raise EnvironmentError(
        f"Missing required environment variables: {', '.join(_missing)}\n"
        f"Copy .env.example to .env and fill in the values."
    )

# --- Credentials are now safely read from the environment ---
DATABASE_URL = os.environ["DATABASE_URL"]
STRIPE_SECRET_KEY = os.environ["STRIPE_SECRET_KEY"]
JWT_SIGNING_SECRET = os.environ["JWT_SIGNING_SECRET"]

# Rest of your application below
```

```javascript
// index.js (Node.js example)
require('dotenv').config();

const REQUIRED = [
  'DATABASE_URL',
  'STRIPE_SECRET_KEY',
  'JWT_SIGNING_SECRET',
];

const missing = REQUIRED.filter(k => !process.env[k]);
if (missing.length > 0) {
  console.error(`Missing required environment variables: ${missing.join(', ')}`);
  console.error('Copy .env.example to .env and fill in the values.');
  process.exit(1);
}

const DATABASE_URL = process.env.DATABASE_URL;
const STRIPE_SECRET_KEY = process.env.STRIPE_SECRET_KEY;
const JWT_SIGNING_SECRET = process.env.JWT_SIGNING_SECRET;

// Rest of your application below
```

**`.gitignore` (relevant section):**

```gitignore
# Local environment — contains real credentials, never commit
.env
.env.local
.env.*.local
```

**`.env` (on your machine only, never committed):**

```
# .env — YOUR LOCAL CREDENTIALS — DO NOT COMMIT THIS FILE
DATABASE_URL=postgresql://admin:yourpassword@localhost/myapp_dev
STRIPE_SECRET_KEY=sk_test_your_actual_test_key_here
JWT_SIGNING_SECRET=a-long-random-string-you-generated-locally
```

**`.env.example` (committed to the repository):**

```
# .env.example — copy this file to .env and fill in real values
# This file is committed to version control. Do NOT put real credentials here.

# PostgreSQL connection string
# Format: postgresql://USER:PASSWORD@HOST:PORT/DATABASE
DATABASE_URL=postgresql://localhost/myapp_dev

# Stripe secret key — use a test key (sk_test_...) for local development
# Get yours at https://dashboard.stripe.com/apikeys
STRIPE_SECRET_KEY=sk_test_REPLACE_ME

# JWT signing secret — generate with: python -c "import secrets; print(secrets.token_hex(32))"
# Must be at least 32 characters; longer is better
JWT_SIGNING_SECRET=REPLACE_WITH_A_LONG_RANDOM_STRING
```

**Verification (`git status` output after your changes):**

```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   .gitignore
        new file:   .env.example
        modified:   app.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        (nothing — .env does not appear here)
```

The absence of `.env` in the output is the proof. If it appears anywhere in `git status`, stop and fix the gitignore before proceeding.

---

## Pitfalls

**Pitfall 1: Committing .env anyway via `git add .`**
The tell: you run `git add .` (or `git add -A`) out of habit, then commit, and the `.env` file appears in `git log --stat`. The damage is done the moment it hits a remote.
Fix: Never use blanket `git add .` for a commit that touches config files. Be explicit: `git add app.py .gitignore .env.example`. Make it a muscle-memory habit to review `git diff --staged` before every commit. If `.env` was ever committed, assume the secret is compromised, rotate it immediately, and use `git rm --cached .env` to untrack it going forward (the history entry remains — rotation is the only real remedy).

**Pitfall 2: Putting real values in .env.example**
The tell: a teammate clones the repo and the app just works without any setup — because `.env.example` had your real dev database password in it, they copied it to `.env`, and your production-adjacent credentials are now on their machine.
Fix: Treat `.env.example` as a public document. Every value in it should be either blank, a clearly fake structural placeholder (`REPLACE_ME`, `sk_test_REPLACE_ME`), or a value that is genuinely safe to be public (like a default timeout of 30 seconds). Review `.env.example` diffs with the same scrutiny you would apply to any other public-facing document.

**Pitfall 3: Baking .env into a Docker image**
The tell: your `Dockerfile` contains `COPY .env .` or `COPY . .` (which implicitly copies `.env` if it is present), and then the image is pushed to a registry. Anyone who pulls the image and runs `docker run ... cat .env` or inspects the image layers gets your credentials.
Fix: Add `.env` to your `.dockerignore` file in addition to `.gitignore`. These are separate files — a gitignore does not affect what Docker includes in its build context. Double-check with `docker history <image>` — no layer should reference your `.env`. For container deployments, inject secrets through the container platform's secret mechanism, not by copying files into images.

**Pitfall 4: Logging the entire environment**
The tell: somewhere in your application's startup logging or error reporting, you have a line like `logger.debug("Starting with env: %s", os.environ)` or an uncaught exception handler that serializes the full request context (which includes headers, which sometimes include authorization tokens). This dumps every secret in the process environment into log files, where they sit in plaintext indefinitely.
Fix: Never log `os.environ` or `process.env` in full. If you need to log config for debugging, log a specifically curated set of non-sensitive keys. Audit your error reporters (Sentry, Datadog, Bugsnag) — they often capture local variables on crash, and if your exception is thrown near a line that holds a credential, the credential can end up in the remote report.

**Pitfall 5: Assuming env vars are "secure" now**
The tell: after moving to env vars, the team stops thinking about secrets. The `.env` gets Slacked around in plaintext. It gets pasted into Confluence pages. It gets copied to new projects without rotation. The false sense of security is sometimes worse than the original problem, because at least with hardcoded secrets people knew they were doing something wrong.
Fix: Recognize that env vars from `.env` are a huge improvement over hardcoded literals, and they are not a secret management solution. The value is still a plaintext string on disk and in memory. There is still no rotation. There is still no audit log. There is still no access control beyond filesystem permissions. The next rungs exist precisely to address these gaps. Use `.env` as the floor it is, and commit to building toward rung 4 (a real secret manager) for anything production-critical.

**Pitfall 6: One .env shared across environments**
The tell: the team has one `.env` file checked into a shared wiki or internal docs page titled "dev credentials" — but it contains production database URLs because "we only have one database." Or a developer copies their local `.env` directly to a server.
Fix: Credentials should differ between environments. Your local `.env` should point to a local or sandboxed development database, not production. Production credentials should never exist in a `.env` file anywhere — they should come from a real injector or secret manager. Keep the environments cleanly separated, even if it means maintaining a separate set of credentials for each tier.

---

## Terms used

- **Environment variable**: A named string value that the operating system makes available to a running process. Inherited by child processes. Accessed by key name at runtime. The key is the variable name; the value is a string.

- **Process environment**: The complete collection of environment variables associated with a running process — a flat key-value map the OS hands to the program at launch. Every process has one. Accessed in Python via `os.environ`, in Node.js via `process.env`, in Go via `os.Getenv()`.

- **.env file**: A plain-text file in a project's root directory containing `KEY=value` pairs, one per line. Read by a loader library at startup to populate the process environment. Intended for local development only. Must be gitignored. Not a secret manager.

- **.gitignore**: A file at the root of a git repository listing paths and patterns that git should never track. Files matching patterns in `.gitignore` are excluded from `git add .` and do not appear in `git status`. Adding `.env` here is the mechanism that keeps your credential file out of version control.

- **.env.example**: A file committed to the repository containing all the same key names as `.env` but with placeholder or blank values. Serves as setup documentation for new developers. Never contains real secrets. Sometimes called `.env.template` or `.env.sample`.

- **Twelve-factor app** (twelve-factor methodology): A methodology for building software-as-a-service applications, documented at 12factor.net. Factor III states: store config in the environment, separated from code. Config is defined as anything that varies between deployment environments.

- **Config**: In the twelve-factor sense, everything likely to vary between deployment environments: database URLs, credentials, per-deployment values. Distinct from code, which does not vary between deployments.

- **Secret**: Any value that, if exposed to an unauthorized party, would allow them to impersonate your application or access protected resources. Includes passwords, API keys, tokens, private keys, and connection strings with credentials embedded.

- **Credential**: A specific type of secret used to authenticate — to prove identity. A database password, an API key, a bearer token, or a private key certificate are all credentials.

- **Connection string**: A URL or formatted string that encodes everything needed to connect to a database or service: host, port, database name, username, and password. Because it embeds the password, the entire string is a secret and must be treated accordingly.

- **Blast radius**: The scope of damage if a particular secret is compromised. A secret with broad access (e.g., admin credentials for an entire database) has a larger blast radius than one with narrow access (read-only access to one table). Env vars do not reduce blast radius on their own — that requires access control at the secret manager level.

- **Version-control history**: The complete record of all commits in a git repository, including every file that was ever committed, even if later deleted. A secret committed even once and then deleted is still recoverable from history by anyone with repository access.

---

## Going deeper

### Read

- The twelve-factor app methodology, Factor III (Config): available at 12factor.net — short, free, authoritative. Read the entire Factor III page; it is two paragraphs and will take three minutes.
- Your loader library's documentation: `python-dotenv` (PyPI), `dotenv` (npm), `godotenv` (pkg.go.dev). Each has a short README covering the options you will actually use.
- The git documentation on `.gitignore` patterns — particularly the section on negation patterns (`!`) and directory-specific gitignore files, which become relevant as projects grow.

### Practice

- Take an existing small project (or create one with a hardcoded database password) and walk through the full workflow above. Time yourself. The first time takes twenty minutes. After three repetitions it is a five-minute refactor you do without thinking.
- Intentionally try to break your own work: add `.env` to a test repo's staging area and observe that `git add .env` succeeds even with a gitignore (it does not, if gitignore is correct — the point is to verify). Then observe what happens if you had committed `.env` before adding the gitignore rule: use `git rm --cached .env` to see what that actually does.
- Write the startup validation code from scratch in your language without copying from this lesson. Make it print a useful error message listing exactly which keys are missing. This is the piece developers skip most often, and it saves significant debugging time.

### Bridge to rung 3: what you still have not solved

Rung 2 is a real improvement. The secret is out of your source files and your git history will stay clean going forward. But here is what you have not solved, and what rung 3 will name precisely:

The `.env` file is plaintext on your disk. Anyone who can read your filesystem can read your credentials — a piece of malware, a misconfigured backup, a coworker borrowing your unlocked laptop. There is no access log. You do not know when it was last read.

The process environment is visible to every process running as the same user. On Linux, `/proc/<pid>/environ` exposes a process's environment to other processes with appropriate permissions. Some debugging tools, crash reporters, and system monitors read this file as part of their normal operation.

There is no rotation. Your database password in `.env` is the same one it was three months ago and will be three months from now. If it leaks, there is no mechanism to find out. There is no audit trail of which applications used it or when.

When you add a new developer, you send them the credentials through Slack or email. This is called secret sprawl: the credential now exists in your `.env`, in a Slack message, in their `.env`, possibly in a forwarded email. Each copy is a separate exposure surface.

None of these problems are solved by using env vars. They are solved by using a real secret manager — which is what rung 4 is about.

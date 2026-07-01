# Lesson 1 — What a Secret Is and Why Code Is the Worst Place for It

> **The first principle of secrets management**: a credential written into source code has already escaped — because code travels, gets copied, and its history is permanent.

**Tier:** Beginner  ·  **Lesson handle:** A one-paragraph "travel map" tracing everywhere a hardcoded secret has already gone, plus a before-snapshot of the offending code you will fix on rung 2.

---

## Intuition

Imagine you have a house. The front door has a deadbolt, a chain latch, an alarm system, and a camera. You spent real money on that door. Now imagine you take a spare key, wrap it in a small envelope, and tape it to the outside of the door frame with a note that says "spare — do not use unless authorized."

How secure is that house?

The door is irrelevant. The key is right there. Anyone who walks up the front path — a delivery driver, a solicitor, a neighbor — can see it. They don't have to break anything. They just have to look.

A secret hardcoded into source code is that key taped to the door. It doesn't matter how locked down your repo is, how strong the password itself is, or how small your team is. The moment the value appears as a string literal in a file, it inherits every risk that file will ever face. And files face a lot.

Here is a more specific version of the same idea. Think about your bank card PIN. It is four to six digits. Not because that is the most secure thing imaginable, but because the system assumes you keep it secret — you never write it down, never say it aloud at a cash machine, never let the card and the PIN appear together in the same place. Now imagine that every time you wanted to pay for something, you had to photocopy your card, write the PIN on the back, and hand a copy to the cashier, the store manager, the accountant, and anyone who wanted to audit last month's transactions. The PIN itself hasn't changed. The digits are the same. But you have handed the combination lock and its combination to dozens of people and dozens of filing cabinets. That is what putting a credential in source code does.

The rest of this lesson is about why exactly that is true, and how to see it clearly enough that you never do it accidentally again.

---

## What's actually happening

### What is a secret, exactly?

A secret is any value whose purpose is to prove that a caller has the right to access something. The value works as proof precisely because only authorized parties are supposed to hold it. The moment a third party holds it — intended or not — that proof is compromised.

The main categories you will encounter:

**Passwords** are the most obvious kind. A password is a shared secret between a user (or service) and a system. The system stores a hash or an encrypted form; the caller provides the original; they match, access is granted.

**API keys** are opaque strings issued by a service — a payment processor, a mapping provider, a data vendor — that identify and authorize a particular caller. They are typically long random strings with no inherent structure visible to humans. You pass one in a request header or query parameter and the service looks up what that key is allowed to do.

**Tokens** come in several flavors. A bearer token is a short-to-medium-lived credential you receive after authenticating; whoever holds it can make requests on your behalf, no further proof required (the name "bearer" means exactly that — whoever bears it can use it). A session token ties a web session to an authenticated user. A refresh token is a longer-lived credential used to obtain a new short-lived access token after the current one expires.

**Private keys** are the secret half of an asymmetric keypair. In TLS certificates, SSH access, code signing, and JWT signing, you hold a private key that only you should ever see. The corresponding public key can be shared freely. If your private key leaks, an attacker can impersonate you or decrypt traffic meant for you.

**Connection strings** bundle together a hostname, port, database name, username, and password into a single URL-like string, typically used by applications to connect to databases or message brokers. They are especially dangerous because they often contain both the address of a resource and the full credentials to access it in one compact package.

**Signing keys and webhook keys** are used to produce or verify cryptographic signatures — proving that a message or payload came from a trusted source and was not tampered with. A webhook key you use to verify incoming payloads from a third-party service is a secret; if an attacker learns it, they can forge payloads that look legitimate to your system.

The through-line is the same for all of them: the value functions as proof of identity or authorization. Its security comes entirely from the assumption that only the right parties hold it. A secret's job is to prove access. Once it exists as a string literal in a file, it no longer proves access exclusively — it proves access to whoever can read that file, which turns out to be a much larger group than you expect.

### Why code is the worst place

Code is not a static object sitting on your laptop. Code lives in motion. Think about all the places a single source file might end up over the course of a project:

You write it on your development machine. It lives in a local working directory. Maybe you have backups — Time Machine, an external drive, a cloud sync service like Dropbox or iCloud that you set up years ago and forgot about. Each of those is already a copy.

You push it to a version control host. Your team clones it. Each clone is a full, independent copy of the entire repository — including its full history — sitting on each developer's laptop. If you have five engineers, you have at least six copies (the remote plus five local clones).

Your CI/CD pipeline checks out the repository to run tests and deployments. The code now lives on build servers. Depending on how the CI system is configured, logs from the build might capture environment details or even print out file contents during debugging steps.

The deployment artifact — whether it is a compiled binary, a Docker image, a zip file, or a tarball — may be stored in an artifact registry, an S3 bucket, or a package registry. Deployment artifacts have a way of accumulating. Organizations keep old builds around "just in case." Each one is another copy.

Engineers paste code into Slack or Teams to ask a question. They screenshot it. They paste it into ChatGPT or Copilot to get a code suggestion. They put it in a GitHub Gist or a pastebin to share with a contractor. They email it. Each of these is a copy that may have extremely different access controls than the original repository.

Now consider that your source file contains a credential. Every copy of that file, everywhere it has ever been, contains that credential. The blast radius — the scope of possible exposure — expands with every step the file takes. And files take a lot of steps.

### Version history is permanent

This is the point that surprises most developers the first time they really sit with it: version-control history is not a log you can edit. It is more like a chain of immutable snapshots, and every clone of the repository holds the full chain.

When you commit a file containing a secret and then later commit a change that removes the secret, the secret is still in the repository. It lives in the commit where it was first introduced. Any tool that can traverse git history — and git is full of such commands — can retrieve it trivially. The command `git log -p` will show you every change ever made to a file, including lines that were added and then later removed. `git show <commit-hash>` will retrieve the exact state of the file at any point in time.

This is not a bug in git. It is the entire point. Git's value proposition is that nothing is ever lost. Every change is recorded, attributable, and retrievable. That guarantee works against you when the thing being preserved is a credential.

There are procedures for removing a secret from git history — tools that rewrite history to excise the offending commits. But rewriting history has a critical limitation: every clone that was made before the rewrite still has the old history. You can fix the canonical repository on your hosting service. You cannot fix the copy on every developer's laptop, the CI server's checkout, the backup from three months ago, the fork someone made to file a bug report. The window between "secret committed" and "secret removed from history" is always greater than zero, and you can never know with certainty what happened during that window.

The practical implication is direct: treat any secret that has ever touched a git repository as compromised. Not potentially compromised. Compromised. The correct response is to revoke it and issue a new one — not to do a history rewrite and hope for the best.

### Private is not the same as safe

"But my repository is private." This is the most common response to the concerns above, and it deserves a careful look.

Private repositories have access controls. Those controls are better than nothing. But they are not the same as the secret being safe, for several reasons.

Access controls are managed by people, and people make mistakes. A repository that is private today might be made public by accident — a misconfigured setting, a new team member who doesn't understand the visibility setting, an organization-level policy change. It happens often enough that "accidentally public repository" is a known category of security incident.

The organization that hosts your private repository has access to it. The employees of that host, under certain circumstances, may have access. The host's own infrastructure security determines part of your exposure.

Access tokens and SSH keys that grant repository access can be over-broad. A developer who has read access to the repository for a legitimate reason now has access to every secret in every file. That includes contractors, interns, people whose role changed, and people who left the company. Offboarding removes a person's access going forward; it doesn't retroactively remove the knowledge they gained while they had access.

Forks compound the problem. If your private repository is forked — even privately, within your organization — the fork carries the full history. Now there are multiple repositories holding the same secret, each with its own access control list.

The underlying principle is that "private" is a policy, and policies can fail. A secret in a private repository has a blast radius of "everyone who has ever had repository access plus everyone at the hosting provider." That is meaningfully larger than zero, and it is a long list.

### Exposure is a spectrum, not a binary

It is tempting to think of secrets exposure in binary terms: either the secret is leaked or it isn't. The more accurate picture is a spectrum.

At one end: the secret exists only in your head and is never written down anywhere. Blast radius: essentially zero.

Moving along the spectrum: the secret is in a file on your laptop, not committed anywhere, not backed up. Blast radius: your laptop, anyone who has physical access to it, any process running on it.

Further along: the secret is in a `.env` file that is gitignored. Blast radius grows to include anything that might copy that file — cloud sync services, IDE backups, test suites that copy dotfiles, scripts that archive the project directory.

Further still: the secret is committed to a private repository. Blast radius: everyone with repository access, the git hosting provider, CI systems, deployment artifacts.

At the other end: the secret is committed to a public repository, or to a private one that was accidentally made public, or to a private one that was later archived and made public as a matter of policy. Blast radius: the entire internet, including automated scanners that harvest secrets from public repositories continuously.

The key insight is that any nonzero blast radius above "only the authorized service" is a problem. The question is not just "is this leaked?" but "who could access this, and should they be able to?" Code-based secrets almost always have a larger blast radius than the developer intended.

### The first principle: reference by name, never contain by value

All of this leads to a single principle that will run through this entire guide:

**Code should reference a secret by name. It should never contain the secret by value.**

What this means in practice: your application code knows that it needs, say, a database password. It knows the name of the variable or configuration key where that password will be provided at runtime. What it does not know — what it must not contain as a string literal — is the actual password.

This separation is the foundation of everything that follows in this guide. The application becomes a consumer of secrets rather than a carrier of them. The secrets themselves live somewhere else — an environment variable, a configuration file that is never committed, a dedicated secret manager — and are injected into the application at the moment it needs them.

The technical mechanisms for doing this injection are what rungs 2 through 10 cover. Rung 1's job is to establish the mental model clearly enough that the right instinct kicks in automatically whenever you see a string literal that looks like a password.

---

## The workflow (copy this)

Use this workflow when you inherit a codebase, audit your own code before pushing, or review a pull request from a teammate.

1. **Open the file or diff you want to audit.** You are looking for string literals that should not be there.

2. **Search for the obvious patterns.** Grep for common credential shapes: long alphanumeric strings, strings that contain words like "key", "token", "secret", "password", "pass", "pwd", "auth", "api", "sk-", "Bearer", connection-string prefixes like `postgres://`, `mysql://`, `mongodb+srv://`, `amqp://`, `redis://`.

3. **For each candidate string literal, ask three questions:**
   - What does this string prove access to?
   - Who should be the only parties holding it?
   - Is the set of people who can read this file a superset of that group?

4. **Classify each finding:**
   - Definitely a secret (password, token, key with a recognizable shape)
   - Probably a secret (long opaque string, unclear purpose)
   - Not a secret (a fixed identifier like a public project ID, a URL without credentials)

5. **For each confirmed or probable secret, trace its travel map:**
   - Is it in the current working tree? (Your laptop, any sync services)
   - Is it in any committed commit in git history? (Treat as permanently exposed to all cloners)
   - Is it in any CI configuration, Dockerfile, or deployment script?
   - Is it in any documentation, README, or comment?
   - Has it ever been pasted into a chat tool, ticket, or email?

6. **Write the travel map** as a short paragraph. One sentence per destination. Be specific about which credential and which file.

7. **Capture the before-snapshot.** Copy the offending code exactly as it appears, including the line with the literal. This snapshot will be your "before" when you demonstrate the fix on rung 2.

8. **Mark each secret for extraction.** Do not change the code yet — that is rung 2's job. Just annotate clearly what needs to move and why.

---

## Produce the artifact

Your artifact for this lesson is two things: the travel map paragraph and the before-snapshot. Here is the template:

```
TRAVEL MAP — <credential type> in <file path>

The <credential type> (the value starting with "<first 4–6 chars>...") was introduced
in commit <SHA or "unknown / not yet committed">. It currently exists in:
  - The working tree of this repository on [your machine / every team member's clone]
  - Git history on [GitHub / GitLab / Bitbucket / local only], reachable by any clone
  - [CI system, if applicable] — fetched during every pipeline run
  - [Deployment artifact, if applicable] — baked into build at [path or registry]
  - [Other locations — Slack messages, tickets, documentation, if known]

The blast radius is: [brief description — "all repository contributors and the git host"
or "public internet, as the repo is public" or "my laptop only, not yet committed"].

This value must be extracted before the next commit. It will be replaced by a reference
to [environment variable name or config key] on rung 2.

---

BEFORE SNAPSHOT (do not ship this):

// file: src/database.js  (or wherever)
const db = new Client({
  host: "db.example.internal",
  port: 5432,
  database: "myapp_production",
  user: "app_user",
  password: "correct-horse-battery-staple-9f2a"   // <-- THIS IS THE SECRET
});
```

Fill in the bracketed sections for your actual codebase. The travel map should be a single paragraph in prose if you prefer — the goal is that you can articulate, out loud, exactly how far that credential has already traveled before you do anything about it.

---

## Pitfalls

**Pitfall 1: "It's only a private repo, so it's fine."**
The tell: you skip auditing or defer extraction because repository access seems restricted.
Fix: treat "private" as a delay, not a guarantee. Audit private repositories with the same urgency as public ones. The blast radius is smaller, but it is not zero, and one access misconfiguration changes everything.

**Pitfall 2: "I'll remove it before I push."**
The tell: you commit with a placeholder comment like "TODO: remove hardcoded key" or you work locally with the real value intending to swap it before the final push.
Fix: never commit a secret, even temporarily, even with the intent to remove it. The commit creates a history entry immediately. If your branch is pushed to a remote at any point — for backup, for a draft pull request, for CI — the history is already shared. Use a gitignored file or an environment variable from the very first line of code.

**Pitfall 3: Rotating the file but not the leaked value.**
The tell: you realize a credential is in the code, delete the file or remove the line, and consider the incident closed.
Fix: file rotation is not credential rotation. The correct response is to go to the service that issued the credential — your database provider, your API vendor, your cloud console — and revoke the compromised value and generate a new one. The new value goes into your secrets management system. The old value, wherever it now lives in history or in copies, is permanently useless to an attacker.

**Pitfall 4: Treating .gitignore as a fix after the fact.**
The tell: you add a file to `.gitignore` after it has already been committed, and assume this removes it from the repository.
Fix: `.gitignore` tells git not to track a file going forward. It has no effect on files that are already tracked. If you committed `secrets.json` and then added it to `.gitignore`, the file is still in git's index and in every commit that included it. To stop tracking an already-committed file, you must explicitly remove it from the index with `git rm --cached` — but the historical commits remain. If the file contained secrets, treat those secrets as leaked regardless.

**Pitfall 5: Assuming a deleted commit is gone.**
The tell: you force-push a branch to overwrite a commit containing a secret, or you use an interactive rebase to drop the offending commit, and assume the secret is gone from the world.
Fix: even after a history rewrite on the canonical remote, every clone made before the rewrite still has the original history. A rewrite on your hosting service updates one copy. It is not a broadcast that revokes all other copies. The only safe assumption is that anything ever committed to a remote is permanently available to everyone who had access at any point. Again: revoke and replace the credential.

**Pitfall 6: Confusing low-sensitivity secrets with no-sensitivity secrets.**
The tell: "it's just a staging API key" or "it's just our test database" — so the credential gets left in code because it doesn't feel dangerous.
Fix: staging and test credentials are still credentials. They often grant access to systems that share infrastructure, network adjacency, or even data with production. Credentials that can be used to pivot into a production environment — even indirectly — carry meaningful risk. Build the habit of keeping all credentials out of code. The discipline is binary; if you make exceptions for "low-sensitivity" secrets, you will eventually make the wrong call about what qualifies.

---

## Terms used

- **Secret**: any value whose function is to prove that the holder is authorized to access a resource. Its security comes entirely from being held only by the right parties.

- **Credential**: often used interchangeably with secret; more specifically, a credential is a secret used for authentication — proving identity. A password is a credential. An API key is a credential.

- **API key**: an opaque string issued by a service to identify and authorize a particular caller. Typically passed in a request header or query parameter.

- **Token**: a credential issued after authentication, used for subsequent requests. A bearer token grants access to whoever holds it. A session token ties state to an authenticated session. A refresh token is used to obtain a new short-lived access token.

- **Private key**: the secret half of an asymmetric keypair. Used in SSH, TLS, JWT signing, and code signing. Must never be shared.

- **Connection string**: a URL-like string that bundles the location and credentials of a database or broker into a single value, e.g., `postgres://user:password@host:5432/dbname`.

- **Signing key / webhook key**: a shared secret used to produce or verify a cryptographic signature on a message or payload, confirming it came from a trusted source.

- **Version-control history**: the complete, immutable record of every committed change in a repository, including lines that were later removed. Every clone holds a full copy.

- **Blast radius**: the scope of systems, people, or data that could be affected if a secret is compromised. A secret in a public repository has a blast radius of the entire internet. A secret known only to one process has a blast radius of that process.

- **Commit**: a snapshot of the repository state at a point in time, recorded in version-control history. Once pushed to a remote, it is effectively permanent from the perspective of all clones made before any history rewrite.

---

## Going deeper

You now have the mental model: a secret is a proof-of-access value, code is the worst carrier for it because code travels and its history is permanent, and the first principle is that code references secrets by name and never contains them by value.

The natural next question is: if the secret doesn't go in the code, where does it go?

The answer at the beginner level is the **environment variable** — a value injected into a process's environment at startup, separate from the application's source files. Environment variables have been the standard first step away from hardcoded credentials for decades. They are supported by every language and runtime without any additional dependencies. They are the mechanism behind the Twelve-Factor App methodology's config principle.

Rung 2 walks through exactly this: how to move a secret from a string literal into an environment variable, how to use a `.env` file to manage those variables locally during development, how to gitignore that file so it never travels with the code, and how to commit a `.env.example` file that documents the shape of the configuration without containing any real values.

By the end of rung 2, your before-snapshot will have a concrete after-snapshot to pair with it, and you will have the simplest, most universal secrets management practice in place.

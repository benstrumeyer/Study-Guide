# Validating Dependencies and the Supply Chain

> The AI confidently imports a package that doesn't exist — or one an attacker registered to match the hallucination.

**Tier:** Novice · **Lesson handle:** A written dependency-verification checklist (five steps, runnable before any AI module merges) plus a marked-up `package.json` or `requirements.txt` showing which packages you verified, how, and what they actually do.

---

## Intuition

Imagine you hire a fast, brilliant contractor to stock your pharmacy. She fills the shelves overnight, labels everything correctly, and hands you a tidy manifest. You open in the morning. The problem: she ordered from whichever supplier came up first in her search, without confirming the bottle contains what the label says, and without checking whether the supplier is a legitimate company at all. One of the bottles looks right, feels right, and has a professional label — but it was mailed by someone who registered the brand name six hours after she searched for it.

That is what AI-generated dependency imports look like. The AI has seen millions of npm/PyPI package names during training, but its knowledge has a cutoff, it makes up plausible-sounding names when it doesn't know the real one, and it has no way to check whether a name it invented has since been registered by a hostile actor. The package gets dropped into your `package.json`, your lockfile pulls it from the real registry at install time, and now a stranger's code is running inside your payments integration — the same process that holds every secret in the environment.

This is not a theoretical risk dressed up to sound scary. It is the most mechanical, lowest-skill attack vector in the AI-assisted development era, and it is especially dangerous in the kind of glue-heavy SaaS integration stack that Interpret runs. You have incentives-and-payments webhooks, behavior-profile sync jobs, and survey-response ETL — each one a small Node or Python script, each with its own `package.json`, each written or extended by an AI tool that was trying to be helpful.

---

## What's actually happening

**Hallucinated dependencies** are packages the AI generated from pattern memory. It knows that a Stripe webhook utility often needs something like `stripe-webhook-validator`, and if no package with exactly that name exists (or existed at training time), it will confidently invent one. The install command succeeds if the name has since been registered by anyone — including an attacker.

**Slopsquatting** is the specific attack that exploits this. A threat actor monitors AI coding tools, catalogs the hallucinated package names they generate for common tasks, and pre-registers those names on npm, PyPI, or RubyGems before the developer ever runs `npm install`. The malicious package is trivially small: it imports legitimately while also exfiltrating environment variables, reading files from the working directory, or establishing a reverse shell. It looks like a real package because it installs without error and may even export a stub of the API the AI expected.

**Typosquatting** is the older cousin: `lodahs` for `lodash`, `reqeusts` for `requests`. AI-generated code produces typosquatting opportunities because the AI sometimes misspells package names, and attackers register every plausible misspelling of popular packages.

**Transitive dependencies** multiply the surface. You verify `stripe` directly, but `stripe` depends on twelve packages, each of which has its own dependency tree. A single malicious package nested three levels deep in the dependency graph has the same runtime access as first-party code. It can read `process.env`, open sockets, and write to disk. In a payments integration, `process.env` likely contains your Stripe secret key, your database URL, and your Supabase service-role token.

**Version pinning** is not just about reproducibility — it is a security boundary. An unpinned `"stripe": "^4"` means tomorrow's install could pull `4.1.9` even though you audited `4.1.7`. A lockfile (`package-lock.json`, `yarn.lock`, `poetry.lock`) records the exact resolved version and its integrity hash for every package in the entire tree. If that hash doesn't match, the install fails. This is the only reliable way to prevent a supply-chain substitution after you've verified a version.

**What a hostile package can read:** Every package running in a Node or Python process shares that process's memory and environment. If your payments integration starts a webhook listener using a malicious helper library, that library can access:
- All environment variables (`process.env` in Node, `os.environ` in Python)
- The filesystem paths reachable from the process user
- Any secrets loaded into memory (JWT signing keys, OAuth client secrets, database passwords)
- Outbound network (to exfiltrate what it reads)

The model for thinking about this is the same as thinking about a malicious employee with a laptop inside your network. The package runs with your permissions, on your machine, inside your process.

---

## The workflow (copy this)

Run these five steps for every AI-generated module before it merges. Write them down as a checklist. Paste the checklist into your PR template or your merge-gate definition so it cannot be skipped.

**Step 1 — List every import, including transitive roots.**
Open the AI-generated file(s). Extract every `import`, `require`, or Python `import`/`from` statement. Include even the ones that look obviously correct. Write them in a column. This is your audit surface.

**Step 2 — Verify existence on the real registry.**
For each package name, go to the registry directly: `npmjs.com/<name>` or `pypi.org/project/<name>`. Confirm the package exists, that it has a publish history longer than a few weeks (newly registered packages with no history are a warning sign), and that the first publish date is before the AI generated the code (if the AI's training cutoff is 2024 and the package was created in 2025, you need to read it very carefully). A package with zero versions before last Tuesday and no README is a red flag.

**Step 3 — Read what the package actually does.**
Click through to the source repository linked from the registry page. Skim the `index.js` or `__init__.py`. If the package has fewer than 200 lines of source, read every line. Ask one question: "What could this package read or exfiltrate if it were hostile?" Look for: `process.env`, `os.environ`, `fs.readFile`, `open()`, `fetch`/`axios`/`requests` to external URLs, `exec`/`child_process`/`subprocess`. A utility that formats dates should not be opening network connections. If it does, find out why before you ship.

**Step 4 — Pin the version and commit the lockfile.**
Once you've verified a specific version, pin it exactly (`"stripe": "4.1.7"` not `"^4"`). Run `npm install` or `pip install` with your pinning in place, then commit the resulting lockfile alongside the code. The lockfile is not optional and it is not a generated artifact to `.gitignore` — it is a security document.

**Step 5 — Run an automated audit.**
After install, run `npm audit` or `pip-audit`. These tools cross-reference your installed packages against known CVE databases. They will not catch a brand-new malicious package (there's no CVE yet), but they catch known vulnerabilities in legitimate packages you may have underweighted. Treat any `high` or `critical` finding as a merge blocker, not a TODO.

This entire workflow takes under fifteen minutes for a small AI-generated module. It takes under five if the module uses packages you've already audited before. The cost of skipping it once, for one payments webhook, could be every secret in that process.

---

## Produce the artifact

Produce a written dependency-verification checklist specific to your team's stack (Node/Python, npm/PyPI, whatever registries you actually use). It must have exactly five named steps matching the workflow above, with blank checkboxes your team fills in. Then apply it to the most recently AI-generated module in your codebase (or, for this exercise, a sample `package.json` with five dependencies). For each package: note the registry URL you checked, the first-publish date, what the package does (one sentence), whether you found any `env`/network/filesystem reads in the source, the pinned version you chose, and the result of `npm audit`/`pip-audit`. Hand in the checklist template plus the completed review for that one module.

---

## Pitfalls

**"I recognize this package name, so it must be fine."** Familiarity is not verification. You recognize `lodash`. You would also recognize `lodahs` after a half-second glance at 2am. Do step 2 every time. Muscle memory is exploitable.

**"The lockfile is already there, so someone verified it."** A lockfile records what was installed; it does not record that anyone checked whether the package was legitimate. A lockfile with an integrity hash for a malicious package is a perfectly valid lockfile. The audit step is separate from the lockfile.

**"I'll just update the package later when I have time."** Unpinned or unaudited packages accumulate. Six months later, nobody remembers which packages in the tree were AI-generated and which were human-chosen. The window for catching a supply-chain attack is before first deploy, not after six months of production traffic through a webhook that has been quietly forwarding your database password to a third party.

**"This is a utility function, not a payments module — it doesn't matter."** A utility module that gets imported by your payments webhook runs inside the payments process. Its attack surface is the payments process's attack surface. Compartmentalization only helps you if the modules are actually in separate processes with separate secrets.

**"npm audit says zero vulnerabilities, so we're clean."** `npm audit` checks CVEs for known-bad packages. A brand-new malicious package registered this week has no CVE yet. Automated audit is a floor, not a ceiling. Step 2 and step 3 are not replaceable by tooling.

**Skipping transitive dependencies.** You verified the five packages in your `package.json`. But those five packages collectively pull in eighty more. You need to understand that you cannot manually audit eighty packages per PR — which is exactly why pinning plus lockfile integrity hashes plus automated audit matters. The combination of those three controls catches most transitive-dependency substitution attacks even when you can't read every line of every package.

---

## Terms used

**Hallucinated dependency** — A package name generated by an AI that does not correspond to any real package (or did not at training time), which may have since been registered by anyone.

**Slopsquatting** — The practice of registering package names that AI tools are known to hallucinate, to intercept developer installs of AI-generated dependency lists.

**Typosquatting** — Registering package names that are common misspellings of popular packages (`reqeusts` for `requests`).

**Lockfile** — A file generated by a package manager (`package-lock.json`, `yarn.lock`, `poetry.lock`) that records the exact resolved version and integrity hash of every package in the dependency tree. Committing it to source control is a supply-chain security control.

**Version pinning** — Specifying an exact version number in a dependency declaration (`"4.1.7"`) rather than a range (`"^4"`), so that the same version is installed every time.

**Transitive dependency** — A package your code does not import directly, but which is required by one of the packages you do import. It runs in your process with the same permissions as your direct dependencies.

**CVE (Common Vulnerabilities and Exposures)** — A public database entry describing a known security flaw in a specific version of a package. `npm audit` and `pip-audit` check your installed packages against this database.

**npm audit / pip-audit** — Command-line tools that cross-reference your installed dependency tree against known CVE databases and report vulnerabilities by severity.

**Process environment (`process.env` / `os.environ`)** — The set of environment variables available to a running process. In production deployments, this typically contains database URLs, API keys, OAuth secrets, and service tokens — all readable by any code running in that process, including third-party packages.

**Integrity hash** — A cryptographic hash (SHA-512 in npm's lockfile) of a package's tarball, used to verify that the file downloaded from the registry is identical to the file that was there when the lockfile was written. A mismatch aborts the install.

---

## Going deeper

The npm blog and security advisories at `npmjs.com/advisories` publish post-mortems on real supply-chain attacks. Reading two or three of these is more motivating than any abstract argument. The `event-stream` incident (2018) and the `ua-parser-js` hijack (2021) are canonical examples of legitimate, trusted packages that were compromised after the original author transferred ownership.

For Python, `pip-audit` (maintained by the Python Packaging Authority) and `safety` are the standard tools. For Node, `npm audit`, `yarn audit`, and `socket.dev` (which does behavioral analysis of packages, not just CVE lookups) each add a different layer.

The concept of a **Software Bill of Materials (SBOM)** — a machine-readable inventory of every dependency in a build — is increasingly required by enterprise procurement and government contracts. Tools like `syft` generate SBOMs from a lockfile; tools like `grype` scan them for vulnerabilities. For a research firm handling PII that sells to enterprise clients, being able to produce an SBOM on request is a procurement differentiator.

Finally: the right long-term posture is a **private package mirror or registry proxy** (Verdaccio for npm, Artifactory, AWS CodeArtifact) that your team routes all installs through. The mirror holds only packages a human has explicitly approved. An AI-generated import of a hallucinated package name fails at install time — before it ever reaches production — because the mirror doesn't have it. This is the architectural version of the PanelOps principle: the approval gate is in the path, not bolted on afterward.

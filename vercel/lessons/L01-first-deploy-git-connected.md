# Your First Deploy: Git In, URL Out

> **The foundational loop**: push code to a git branch, Vercel builds it, you get a live URL in seconds — no servers to provision, no SSH, no `scp`.

**Tier:** Beginner  ·  **Lesson handle:** Connect a repo, deploy a static or framework app to production, and explain out loud the path from `git push` to the `*.vercel.app` URL — naming what a "project" and a "deployment" each are.

---

## Intuition

Think about what happens when you send a file to a modern printer. You don't configure the print head, load the ink, or manage the paper feed manually. You click **Print**, and the machine handles everything. The output — a physical page — is then handed to you with a unique tracking number you can reference later.

Vercel is that printer, but for web applications.

You connect your GitHub, GitLab, or Bitbucket repository to Vercel once. After that, every `git push` is equivalent to clicking Print. Vercel reads your code, executes your build (whatever `npm run build` or `next build` or `vite build` produces), and hands you back a live URL — an immutable, uniquely addressable artifact that represents that exact version of your code. No servers. No deployment scripts. No SSH keys to juggle.

That URL — something like `my-app-a1b2c3d4-myteam.vercel.app` — is not a pointer to a server running your code. It is a permanent address for that specific build output, served from Vercel's global network. You can share it with a teammate, a client, or a QA tester immediately. It will not change. It will not disappear when you push the next commit.

This is the core mental model: **Vercel turns a git push into a permanent, live URL.** Everything else on the platform — preview deployments, rollbacks, caching, edge functions — is built on top of this single idea.

---

## What's Actually Happening

Let's trace the exact sequence from `git push` to `*.vercel.app`, naming each component precisely.

### 1. The Project

A **project** on Vercel is the long-lived container for your application. It holds:

- The connection to your git repository (which provider, which repo, which branch is "production")
- Your environment variables
- Your build configuration (build command, output directory, install command)
- Your domain assignments
- The history of every deployment ever made

A project is created once — when you first import a repository — and lives indefinitely. You never recreate it. You just keep pushing code to it.

Think of the project as the file on Vercel's side that says: "whenever code shows up from this repository, here's how to build it and where to send the result."

### 2. Framework Auto-Detection

When you first import a repository, Vercel inspects its contents to detect which framework you're using. It looks for framework-specific markers: a `next.config.js` for Next.js, a `vite.config.ts` for Vite projects, a `svelte.config.js` for SvelteKit, a `nuxt.config.ts` for Nuxt, and so on.

Vercel has first-class, pre-configured support for dozens of frameworks including Next.js, Nuxt, SvelteKit, Astro, Remix, Gatsby, Create React App, Vue.js, Angular, and plain static sites. When it detects a known framework, it automatically sets three things:

- **Build command** — e.g., `next build` for Next.js, `vite build` for Vite
- **Output directory** — where the build artifacts land (`.next` for Next.js, `dist` for Vite, etc.)
- **Install command** — `npm install`, `yarn install`, or `pnpm install`, detected from lockfile presence

You can override any of these in the project settings, but for most frameworks, the defaults just work.

### 3. The Build Step

Once Vercel has your settings, it executes the build inside an isolated, ephemeral build container. The sequence is:

1. **Clone** — Vercel clones the exact commit SHA that triggered the build
2. **Install** — runs the install command to populate `node_modules`
3. **Build** — runs the build command to produce output artifacts
4. **Upload** — the build output (HTML, JS, CSS, images, serverless function code) is uploaded to Vercel's infrastructure

The build output is divided into two categories — static assets and function code — but that distinction is the subject of Lesson 3. For now, understand that the build container is destroyed after the upload. Nothing "stays running." What matters is the output.

### 4. The Deployment

A **deployment** is the immutable result of a successful build. Each deployment has:

- A **unique deployment URL**: `my-app-a1b2c3d4-myteam.vercel.app` — this URL is permanent and never reassigned
- An **immutable build artifact**: the exact files that were produced from that exact commit
- A **status** (Building, Ready, Error, Canceled)
- Metadata: commit SHA, branch name, build logs, timestamps

Deployments are never mutated. If you push another commit, you get a new deployment with a new URL. The old deployment and its URL remain accessible forever (subject to your plan limits — check current docs for exact retention policies). This immutability is what makes rollbacks, previews, and promotion safe, as you will see in later lessons.

### 5. Environments and Domain Assignment

Vercel maintains three environments:

- **Production** — the live, user-facing site. Triggered by pushes/merges to your production branch (typically `main` or `master`). Vercel points your production domain(s) at this deployment automatically.
- **Preview** — triggered by any other branch push or pull request. Gets a unique URL; does not affect production domains.
- **Development** — your local machine, accessed via `vercel dev`.

A **domain** is a human-readable name — your own (`yourapp.com`) or Vercel's default (`yourapp.vercel.app`) — that is assigned to point at a specific deployment. When a production deployment succeeds, Vercel atomically re-points your production domains to the new deployment. Users visiting `yourapp.vercel.app` immediately see the new version.

The domain is just a pointer. The deployment it points at is immutable. This distinction — pointer vs. artifact — is the foundation of rollbacks and promotion, which you will explore in Lesson 8.

### 6. The *.vercel.app Domain

Every project gets a default production domain: `<project-name>.vercel.app`. Every deployment also gets a unique deployment URL in the form `<project-name>-<hash>-<team-slug>.vercel.app`. These are distinct:

- `my-app.vercel.app` — the production domain, always points to the latest production deployment
- `my-app-a1b2c3d4-acmecorp.vercel.app` — a permanent URL for one specific deployment, never changes

You can add a custom domain (e.g., `yourcompany.com`) at any time. Until then, `<project-name>.vercel.app` is your production URL and is fully functional.

---

## The Workflow (Copy This)

This is the git-connected path — the standard way to deploy and the one you should default to.

### Option A: Dashboard (GUI)

**Step 1 — Create an account and install the GitHub app**

Go to [vercel.com](https://vercel.com) and sign up with your GitHub, GitLab, or Bitbucket account. Vercel will prompt you to install the Vercel GitHub App (or equivalent for other providers) on your account or organization. This is what gives Vercel permission to read your repositories and receive webhook events on push.

**Step 2 — Import a repository**

From the Vercel dashboard, click **Add New > Project**. Vercel shows your accessible repositories. Find the one you want and click **Import**.

**Step 3 — Review auto-detected settings**

Vercel shows you what it detected:
- Framework (e.g., "Next.js detected")
- Build command (e.g., `next build`)
- Output directory (e.g., Next.js default)
- Root directory (usually `/` unless you have a monorepo)

If the detection is correct, leave everything as-is. If your project is a plain static site or uses an unusual setup, override the fields manually.

**Step 4 — Click Deploy**

Vercel clones your repository, runs the build, and within 30–90 seconds (typical for small projects; larger projects take longer) shows you a "Congratulations" screen with your deployment URL.

**Step 5 — Verify the deployment**

Click the deployment URL. Your site is live. Copy the URL and open it in an incognito window to confirm it's publicly accessible.

**Step 6 — Push a change and watch the loop**

Make a trivial change to your code — edit the title in `index.html` or change a heading in a React component. Commit and push to your production branch:

```bash
git add .
git commit -m "test: verify deploy loop"
git push origin main
```

Go to the Vercel dashboard and watch your project. Within seconds, a new build starts. When it finishes, refresh your production URL — the change is live. That is the loop.

---

### Option B: Vercel CLI

The CLI gives you the same capability without leaving the terminal.

**Step 1 — Install the CLI**

```bash
npm install -g vercel
```

**Step 2 — Log in**

```bash
vercel login
```

This opens a browser for OAuth. After authenticating, the CLI stores a token locally.

**Step 3 — Deploy from your project directory**

Navigate to your project root and run:

```bash
vercel
```

The CLI will ask:
- Which team (if you're on multiple teams)
- Whether to link to an existing project or create a new one
- The project name
- Whether to customize build settings (usually no — accept the detected defaults)

The first run creates the project on Vercel and creates a `.vercel/` directory in your local project containing a `project.json` that links this local directory to the Vercel project.

**Step 4 — Deploy a preview**

```bash
vercel deploy
```

This creates a preview deployment (not production) and prints the deployment URL.

**Step 5 — Promote to production**

```bash
vercel deploy --prod
```

This creates a production deployment and updates your `<project-name>.vercel.app` domain to point at it.

**Step 6 — Link future git pushes**

Once you've used the CLI to create the project, git-connected deploys work automatically. Future `git push` to your connected repository will trigger builds just as if you had imported via the dashboard. The CLI and the dashboard are two doors into the same system.

---

## Produce the Artifact

Work through this exercise end-to-end. When you finish, you should be able to answer the questions at the bottom without looking anything up.

### The project: a Vite + React app

```bash
# 1. Scaffold a minimal Vite + React project
npm create vite@latest my-vercel-test -- --template react
cd my-vercel-test
npm install

# 2. Confirm it builds locally
npm run build
# You should see: dist/ created with index.html and assets/

# 3. Initialize a git repo and push to GitHub
git init
git add .
git commit -m "initial: vite react scaffold"
# Create a new GitHub repo at github.com, then:
git remote add origin https://github.com/<your-username>/my-vercel-test.git
git branch -M main
git push -u origin main
```

Now import `my-vercel-test` into Vercel via the dashboard (Option A, steps 1–5 above).

After the deploy succeeds:

1. **Visit your deployment URL.** Note that it ends in `.vercel.app` and that there are actually two URLs in the dashboard: the permanent deployment URL (with the hash) and the production domain (without the hash).

2. **Edit `src/App.jsx`** — change the `<h1>` text to something unique, e.g., `<h1>Hello from Rung 1</h1>`. Commit and push.

3. **Watch the Vercel dashboard.** A new deployment appears, transitions from "Building" to "Ready." Click your production domain URL — the new heading is live.

4. **Click into the new deployment in the dashboard.** Note the commit SHA displayed there. It matches the git commit you just pushed. The deployment is pinned to that exact SHA.

5. **Check the old deployment URL** (the previous hash-based URL). It still works. It still shows the old heading. Two live deployments, two different URLs, two different build artifacts.

### Self-check questions

Answer these out loud (or in writing) before moving on:

- What is a Vercel **project**? What does it contain?
- What is a Vercel **deployment**? What makes it immutable?
- What is the difference between `my-app.vercel.app` and `my-app-a1b2c3d4-myteam.vercel.app`?
- How does Vercel know what build command to run for a Vite project?
- What triggers a production deployment vs. a preview deployment?
- If you push a broken commit to `main` and the build fails, what happens to your live site?

---

## Pitfalls

### 1. The build works locally but fails on Vercel

**Symptom:** `npm run build` succeeds on your machine, but Vercel reports a build error.

**Common causes and fixes:**

- **Case-sensitive imports.** macOS and Windows filesystems are case-insensitive by default; Vercel's Linux build containers are not. `import Button from './button'` will fail if the file is named `Button.jsx`. Fix: match case exactly in all imports.
- **Missing `node_modules` dependency.** A package installed locally but not in `package.json` (accidentally installed globally) will not be available in Vercel's isolated build container. Fix: ensure every dependency is listed in `package.json`.
- **Wrong Node.js version.** Vercel uses a default Node.js version. If your code requires a specific version, set it explicitly in `package.json` under the `engines` field or in your project settings under "Node.js Version." Check current Vercel docs for the available versions and current default.
- **Environment variable missing at build time.** If your build reads an env var (e.g., `import.meta.env.VITE_API_URL`), that variable must be set in Vercel project settings under "Environment Variables" for the Build environment. More on this in Lesson 7.

### 2. The site deploys but shows a 404 or blank page

**Symptom:** Build succeeds, URL resolves, but the page is blank or returns 404.

**Common cause:** The output directory setting is wrong. For example, a plain Vite project outputs to `dist/`, but if Vercel is configured to serve from `public/` (another common convention), it will serve an empty or nonexistent directory.

**Fix:** In your project settings, confirm that the Output Directory matches where your framework actually puts the built files. For most frameworks, auto-detection handles this correctly. The problem usually arises when you override the default manually and get it wrong, or when you have a custom build setup.

### 3. Changes don't appear on the production URL

**Symptom:** You pushed to `main`, the build completed, but the old content is still showing.

**Common causes:**

- **You pushed to a non-production branch.** Only pushes to your configured production branch trigger production deployments. Check your project settings under "Git" to confirm which branch is the production branch.
- **Browser cache.** Hard-refresh with `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows/Linux). Vercel's infrastructure updates immediately; stale browser cache is usually the culprit when nothing else is wrong.
- **Build failed silently.** Check the Vercel dashboard — look at the deployment list. If the latest deployment shows a non-Ready status, click it and read the build logs.

### 4. `.vercel/` directory committed to git

**Symptom:** You committed the `.vercel/project.json` file and now teammates get unexpected project linking behavior.

**Fix:** Add `.vercel` to your `.gitignore`:

```gitignore
.vercel
```

The `.vercel/` directory is machine-local state that links your local directory to a specific Vercel project. It does not belong in source control. Each developer should run `vercel link` themselves (or let the git integration handle deploys server-side, which requires no local linking at all).

### 5. Treating the deployment URL as the "real" URL

**Symptom:** You share `my-app-a1b2c3d4.vercel.app` as your production link. Next deployment, you share a different URL. Stakeholders are confused.

**Fix:** Always share the production domain (`my-app.vercel.app` or your custom domain) for production links. Share the deployment URL (with the hash) only when you specifically want to link to one frozen version — for review, QA, or debugging. This distinction — domain vs. deployment URL — is covered in depth in Lesson 8.

### 6. Expecting Vercel to update an existing server

**Symptom:** You think of a Vercel deployment like an FTP upload that overwrites files on a running server. You're confused about why the old URL still works.

**Fix:** Discard the server mental model entirely. Each deployment is a new, independent artifact. Your production domain is a pointer that gets updated. Nothing is "overwritten." This is covered more deeply in Lesson 2 (the immutable deployment model).

---

## Terms Used

**Project**
The long-lived container on Vercel for your application. Holds repository connection, build configuration, environment variables, domain assignments, and the full history of deployments. Created once at import; never recreated.

**Deployment**
The immutable result of a successful build. Identified by a unique hash-based URL. Once created, a deployment's content never changes. All builds, even failed ones, produce a deployment record (with a status of "Error").

**Production deployment**
The deployment designated as the "live" version of your application. Triggered by pushes to your configured production branch. Vercel automatically updates your production domain(s) to point at the latest successful production deployment.

**Preview deployment**
A deployment created from a non-production branch push or pull request. Gets its own unique URL; does not affect production domains. Safe to share for review and testing. Covered in depth in Lesson 2.

**Domain**
A human-readable address mapped to a deployment. The default production domain is `<project-name>.vercel.app`. Custom domains (e.g., `yourcompany.com`) can be added in project settings. A domain is a pointer; the deployment it points at is the immutable artifact.

**Deployment URL**
The unique, permanent URL generated for each deployment, in the form `<project-name>-<hash>-<team-slug>.vercel.app`. Distinct from the production domain. Never changes or gets reassigned.

**Production branch**
The git branch whose pushes trigger production deployments. Typically `main` or `master`. Configured per-project in Vercel's git settings.

**Build command**
The shell command Vercel runs to produce build output from your source code. Auto-detected per framework. Examples: `next build`, `vite build`, `nuxt generate`.

**Output directory**
The local directory the build command writes its output to. Vercel uploads this directory's contents after the build. Auto-detected per framework. Examples: `.next` for Next.js, `dist` for Vite, `out` for static Next.js export.

**Framework auto-detection**
Vercel's process of inspecting a repository's files to identify the framework in use and pre-fill appropriate build settings. Runs once at project import and can be overridden manually.

**Vercel CLI**
The `vercel` command-line tool. An alternative to the dashboard for creating projects, triggering deployments, managing environment variables, and inspecting logs. Installs via `npm install -g vercel`. The CLI and dashboard operate on the same underlying system.

**.vercel/ directory**
A local directory created by `vercel link` or the first `vercel` invocation. Contains `project.json`, which maps your local directory to a Vercel project and team. Should be added to `.gitignore`.

---

## Going Deeper

You now understand the foundational loop: git push → build → immutable deployment → domain pointer. This is enough to deploy and iterate on a real project.

The next natural question is: "If every deployment is a separate artifact and the domain is just a pointer, what exactly does that mean for production safety, rollbacks, and sharing work-in-progress?" That question is what Lesson 2 answers.

**Lesson 2 — Preview Deploys and the Immutable Deployment Model** goes deeper on the immutability idea: why every deployment being frozen is not just an implementation detail but an architectural property that makes the platform safe. You will learn why preview deployments are genuinely isolated from production, why "rollback" on Vercel is instantaneous (it is a pointer reassignment, not a re-deploy), and what it means to "promote" a deployment. The mental model you established in this lesson — deployment as artifact, domain as pointer — is exactly the frame you need for that rung.

**To study before Lesson 2:** Think about what it would mean to share a preview deployment URL with a client. Does it affect production? Can it? Why or why not? Forming your own answer now will make Lesson 2's explanation land harder.

---

*Sources used in this lesson: [Deploying Git Repositories with Vercel](https://vercel.com/docs/git) · [Deploying to Vercel](https://vercel.com/docs/deployments) · [Accessing Deployments through Generated URLs](https://vercel.com/docs/deployments/generated-urls) · [Frameworks on Vercel](https://vercel.com/docs/frameworks) · [Vercel CLI Overview](https://vercel.com/docs/cli) · [Deploying a project from the CLI](https://vercel.com/docs/projects/deploy-from-cli) · [Working with Domains](https://vercel.com/docs/domains/working-with-domains)*

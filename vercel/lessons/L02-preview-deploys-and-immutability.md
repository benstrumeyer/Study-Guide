# Preview Deploys and the Immutable Deployment Model

> **Deployments are artifacts, not servers**: every push produces a frozen, permanent URL — your domain is just a pointer you move between them.

**Tier:** Beginner  ·  **Lesson handle:** Open a PR, get its preview URL, and articulate why two deployments built from the same commit are interchangeable and why nothing about a deployment can mutate after it's built.

---

## Intuition

Think about how a book is published. Once the printing press runs and 10,000 copies roll off the line, those books are done. They do not change. If the author finds a typo, the publisher does not reach into every home and edit page 47 — they print a *new edition*. The old edition still exists, unchanged, sitting on shelves. Libraries might swap their copy for the new one, but the old copy is still perfectly readable, still the same book it was the day it was printed.

Vercel deployments work exactly like book editions.

Every time you push a commit, Vercel runs a build and produces a frozen artifact — the compiled HTML, CSS, JavaScript, and serverless function bundles that represent your app at that exact moment in code history. That artifact gets a permanent URL. It will never change. It cannot be patched, hot-fixed, or updated in place. If you want different behavior, you push a new commit, Vercel builds a new artifact, and you get a new URL.

Your production domain (`your-app.com`) is not "the server." It is a sticky note pointing to whichever artifact you have designated as current. Rollback is not rebuilding — it is moving the sticky note back to an older edition. Preview deployments are simply fresh editions that *nobody has pointed a sticky note at yet*, sitting there fully functional, perfectly readable, shareable by their own permanent URL.

This mental model — **artifacts plus movable pointers** — is the foundation for everything else on the platform. Atomic rollbacks, zero-downtime promotion, safe A/B testing, and the caching model you will study in later lessons all follow directly from it. If the model clicks here, the rest of the curriculum is refinement.

---

## What's Actually Happening

### The three URL types Vercel generates

When you push a commit, Vercel creates up to three distinct URLs, each with a different purpose and lifespan. Understanding the difference between them is essential.

**1. The unique deployment URL (immutable)**

Format: `https://{project-name}-{deployment-id}-{team-slug}.vercel.app`

Example: `https://my-app-abc123xyz-acme.vercel.app`

This URL is generated once, at build time, and is permanently tied to that specific build artifact. It will always serve exactly what was built from that commit. It does not change when you push new code. It does not expire (unless you explicitly delete the deployment). If you share this URL with a QA engineer today and they open it three months from now, they will see the same thing. This is the "book edition" URL.

**2. The branch alias URL (mutable pointer)**

Format: `https://{project-name}-git-{branch-name}-{team-slug}.vercel.app`

Example: `https://my-app-git-feature-login-acme.vercel.app`

This URL exists for the lifetime of the branch and always points to the *most recent* deployment on that branch. Every time you push a new commit to `feature/login`, this URL silently updates to point at the new artifact. It is useful for sharing with a teammate who wants to see "whatever is latest on this branch" — but it is not stable. Yesterday's behavior may be gone.

**3. Your production domain (mutable pointer)**

Example: `https://my-app.com` or `https://my-app.vercel.app`

This points to whichever deployment has been designated production. By default, every merge to your production branch (commonly `main`) triggers a new build and automatically re-points this domain at the resulting artifact. Rollback moves this pointer backward. Nothing about the artifacts themselves changes.

### What "immutable" means precisely

Immutability means the artifact cannot be modified after it is built. The files that came out of the build process — the HTML, the compiled JS bundles, the function code — are frozen. Vercel stores them in a content-addressed way: the contents determine the identity. If you build from the same source twice, the resulting artifact will be byte-for-byte identical and Vercel will recognize it as the same artifact, potentially reusing it rather than storing a duplicate.

This content-addressing is why "two deployments built from the same commit are interchangeable." They are not just *similar* — they are, from Vercel's perspective, the *same artifact*. Swapping a domain between two URLs built from identical source code is a no-op from the user's perspective.

Immutability also rules out a class of operational mistakes that plague mutable deployment models:
- No partial deployments (some servers updated, some not)
- No "I deployed a hotfix to production but staging still has the old code" drift
- No mystery state where a server has been running for 18 months and you are not sure what was manually changed on it

### How a preview deployment is created

When you open a pull request against your repository (GitHub, GitLab, or Bitbucket — Vercel's Git integration supports all three), Vercel receives a webhook, spins up a build, produces the artifact, and posts a comment on the PR with the unique deployment URL and the branch alias URL. This happens automatically with no extra configuration for most Git providers.

The key behaviors:
- Every subsequent push to that PR branch triggers a new build and a new immutable URL; the branch alias updates to point at the newest one.
- Each individual commit's artifact remains accessible at its unique URL forever.
- The PR comment from Vercel updates to reflect the latest deployment, but historical deployment URLs in older comments still work.
- Preview deployments run in an environment where they can access environment variables tagged for the "Preview" environment (distinct from Production — more on this in Lesson 7).

### Deployment protection on previews

By default, preview deployments are accessible to anyone with the URL — which is what makes them useful for sharing with clients, reviewers, or external QA. However, Vercel also offers Deployment Protection, which can require authentication before a preview deployment is accessible. For fork-based pull requests (contributions from outside collaborators), Vercel additionally requires explicit authorization from a repository member before building, to avoid leaking your environment variables to an untrusted build. This is worth knowing about when you start accepting outside contributions.

### Why previews are safe to test in isolation

Because each preview deployment is a frozen artifact with its own URL:
- Testing it cannot affect production. The production pointer has not moved.
- Testing it cannot affect other previews. Each is an independent artifact.
- Breaking changes can be reviewed before they ever touch main.
- If the preview looks wrong, you push a new commit to fix it. The old artifact is still sitting there, unchanged, as evidence of what was wrong.

The isolation is total. A preview URL is not "production with a feature flag toggled." It is a completely separate build that happens to share the same project configuration.

---

## The Workflow (copy this)

This is the canonical flow to internalize. Walk through it once, deliberately, and name each step as you go.

**1. Create a branch and make a change**

```bash
git checkout -b feature/update-hero-text
# edit src/components/Hero.jsx — change the headline
git add src/components/Hero.jsx
git commit -m "feat: update hero headline to v2 copy"
git push -u origin feature/update-hero-text
```

**2. Open a pull request**

Go to GitHub (or GitLab/Bitbucket) and open a PR from `feature/update-hero-text` against `main`. Within a minute or two, Vercel's bot will post a comment on the PR. It will contain:

- A "Visit Preview" button — this is the **branch alias URL**, which always shows the latest commit on this branch.
- Individual deployment links — these are the **unique deployment URLs** for each commit pushed to this branch.

**3. Copy and share the unique deployment URL**

Find the specific commit's URL (format: `project-abc123-team.vercel.app`). Share it with your designer or QA reviewer. Tell them: "This URL is frozen. It will show exactly what you see now, even if I push more commits."

**4. Push a second commit**

```bash
# make another change
git add src/components/Hero.jsx
git commit -m "fix: tweak hero font size"
git push
```

Vercel builds again. A new unique URL is generated. The branch alias now points at this newer artifact. But the URL from step 3 **still works and still shows the old version**. This is immutability in practice.

**5. Verify immutability by comparing URLs**

Open both URLs side-by-side. The first URL shows the original headline. The second shows the font-size fix. Both are live. Neither affected the other. Production (`main`) has not changed at all.

**6. Merge the PR**

```bash
# on GitHub: click "Merge pull request"
```

Vercel builds the merged `main`, produces a new artifact, and automatically moves the production domain pointer to it. Your custom domain (`your-app.com`) now serves the new artifact. The previous production artifact is still accessible at its unique URL if you ever need to reference or rollback to it.

**7. Confirm the production URL updated**

Visit `your-app.com`. You should see the merged changes. If something is wrong, rollback is moving the pointer — not a rebuild. (This is covered in depth in Lesson 8.)

---

## Produce the Artifact

Work through the following exercise and fill in the blanks. Writing these answers by hand forces the mental model to land.

**The scenario:** You have a Vercel project called `acme-site` connected to a GitHub repo. Your team's Vercel slug is `acme-corp`. You push two commits to a branch called `fix/nav-mobile`.

---

**Fill in the URLs:**

After the first commit (`abc111`), Vercel builds. Write the two URLs you expect to see:

```
Unique deployment URL (immutable):
  https://acme-site-____________-acme-corp.vercel.app

Branch alias URL (mutable pointer):
  https://acme-site-git-____________-acme-corp.vercel.app
```

After the second commit (`abc222`), Vercel builds again. Answer:

```
The unique URL for commit abc111:    [ still works / broken / redirected ]
The unique URL for commit abc222:    [ new URL / same as abc111 / doesn't exist ]
The branch alias URL now points to: [ abc111's artifact / abc222's artifact / both ]
The production domain:              [ updated / unchanged / pending ]
```

---

**The reasoning exercise:**

A QA engineer says: "I need a URL I can bookmark for this PR and come back to next week to verify the fix is still there, even after you push more commits."

Which URL type do you give them, and why?

```
URL type: ______________________________
Reason:   ______________________________
```

---

**The immutability proof:**

Your colleague claims: "If we push a hotfix commit to the branch right now, it will update the preview I'm currently testing."

Is this true or false? Explain precisely which URL type they are using, what will happen to it, and what they would need to do to see the hotfix.

```
True / False: ______
Explanation:  ______
```

---

**Expected answers** (cover these until you have filled in the above):

- The unique deployment URL for `abc111` contains `abc111` (or a hash Vercel generates for it) and remains live and unchanged after `abc222` is pushed.
- The branch alias always points to the latest artifact on the branch — after `abc222` it serves `abc222`'s artifact.
- The production domain is unchanged because no merge to `main` has happened.
- For the QA engineer: give the **unique deployment URL**. It is immutable; no future push can change what it serves.
- The colleague is false *if* they bookmarked the unique deployment URL. The unique URL will never change. They would need to visit the updated branch alias URL or the new commit's unique URL to see the hotfix.

---

## Pitfalls

**Pitfall 1: Sharing the branch alias URL when you meant to share a stable reference**

The branch alias (`project-git-branch-team.vercel.app`) updates every time you push. If you share it with a client for sign-off and then push a last-minute change before they look, they will see the newer version, not what you intended them to review. Always share the unique deployment URL when stability matters.

The fix: find the specific commit's URL in the Vercel dashboard (under Deployments, click a specific build) or in the Vercel bot's PR comment (look for the deployment ID in the URL, not the branch name).

---

**Pitfall 2: Treating preview environment variables as the same as production**

Preview deployments use environment variables tagged "Preview" in your project settings, not "Production." If your preview is hitting the wrong database or using a test API key, this is why. This is intentional and correct — but new users are often confused when behavior differs between preview and production in ways that are not in the code. Check your environment variable configuration in Project Settings > Environment Variables.

---

**Pitfall 3: Assuming rollback rebuilds the app**

When you rollback production on Vercel, no build runs. The production domain pointer moves to a previous artifact that is already sitting there. This means rollback is nearly instant (seconds, not minutes). It also means environment variable changes made *after* the old deployment was built are *not* reflected in the rolled-back version — the artifact is frozen with whatever config it was built with. This is a subtle but important distinction (covered fully in Lesson 7 and Lesson 8).

---

**Pitfall 4: Assuming preview deployments from forks are automatic**

If someone forks your repository and opens a PR, Vercel will *not* automatically deploy it. It will wait for authorization from a repository member. This protects your environment variables from being exposed to a malicious build script. Don't be surprised when a contributor's PR shows no preview — you need to authorize it first in the Vercel dashboard.

---

**Pitfall 5: Expecting two builds from the same commit to produce different behavior**

Because artifacts are content-addressed and immutable, two builds from the identical source will produce functionally identical results (given the same environment variables at build time). If someone asks "but what if we rebuild — maybe the bug will go away?" the answer is almost certainly no, unless there is a non-deterministic build step or a dependency that resolved differently. Immutability means repeatability. This is a feature.

---

**Pitfall 6: Confusing "deleting a deployment" with "taking down production"**

You can delete a specific deployment from the Vercel dashboard. This removes that artifact. If you delete a deployment that your production domain is currently pointing at, production goes down. Vercel does warn you before this happens, but the pitfall is deleting old deployments in bulk without checking whether any domain aliases still point at them. Be deliberate when cleaning up old builds.

---

## Terms Used

**Deployment artifact**
The frozen output of a build: HTML files, compiled JavaScript bundles, serverless function packages, and any other static assets. Produced once, never modified.

**Unique deployment URL**
An immutable URL tied to a specific build artifact. Format: `{project}-{id}-{team}.vercel.app`. Will always serve exactly that artifact, regardless of future pushes.

**Branch alias URL**
A mutable URL that always points at the most recent deployment on a given branch. Format: `{project}-git-{branch}-{team}.vercel.app`. Updated automatically on each push.

**Production domain**
Your custom domain (`your-app.com`) or your project's Vercel subdomain (`your-app.vercel.app`). A pointer that can be moved between artifacts via promotion or rollback.

**Immutability**
The property that an artifact, once built, cannot be changed. Its contents are fixed at build time and will not differ between two requests served from the same artifact.

**Preview deployment**
Any deployment that is not assigned to the production domain. Created automatically when you push to a non-production branch or open a PR. Fully functional and accessible via its own URLs.

**Production deployment**
The deployment currently designated as live for your production domain. Automatically updated on merge to the production branch (unless auto-promotion is disabled).

**Deployment promotion**
The act of manually moving the production domain pointer to point at a specific deployment — for example, promoting a preview that has been tested to become the new production.

**Instant rollback**
Moving the production domain pointer back to a previous deployment. No rebuild occurs. Takes seconds because the old artifact is already stored.

**Deployment protection**
An optional feature that restricts who can access a preview deployment URL, requiring authentication or team membership before serving the preview.

**Content-addressing**
The internal storage model where the identity of an artifact is derived from its contents. Two builds from identical source produce the same content-address and can be treated as the same artifact.

**Git integration**
Vercel's connection to your Git provider (GitHub, GitLab, Bitbucket) that automatically triggers builds on push and PR events and posts deployment URLs as comments.

---

## Going Deeper

**In the Vercel docs:**
- [Accessing Deployments through Generated URLs](https://vercel.com/docs/deployments/generated-urls) — the official reference for URL formats and their semantics.
- [Promoting a Deployment](https://vercel.com/docs/deployments/promoting-a-deployment) — how to manually move the production pointer.
- [Instant Rollback](https://vercel.com/docs/instant-rollback) — confirms that rollback is a pointer move, not a rebuild.
- [Deployment Protection](https://vercel.com/docs/deployment-protection) — authentication options for preview URLs.
- [Vercel for GitHub](https://vercel.com/docs/git/vercel-for-github) — the Git integration that drives the PR workflow.

**The conceptual bridge to Lesson 3:**

You now understand that a deployment is a frozen artifact. The next question is: what is *inside* that artifact? A Vercel deployment has two fundamentally different kinds of content — static files that live on the CDN and function bundles that run as compute. These two halves behave completely differently in terms of latency, cost, and caching. Lesson 3 draws that line precisely, teaches you to read a build output as "these bytes became files, these bytes became functions," and introduces the Build Output API as the framework-agnostic contract that governs what ends up in each half.

Once you understand the two halves of a deployment, the caching model (Lesson 5) and the ISR/streaming story (Lesson 6) will read as natural consequences rather than arbitrary platform features.

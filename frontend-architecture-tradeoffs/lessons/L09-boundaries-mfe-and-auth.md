# System Boundaries: Monolith, Micro-Frontends, and Where Auth Lives

> **Conway's Law is not optional**: Your system boundaries will mirror your org chart whether you plan them or not — the only question is whether you do it deliberately.

**Tier:** Expert  ·  **Lesson handle:** Produce a boundary decision record that places auth and chooses a composition model (monolith / MFE / module federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

---

## Intuition

Imagine a restaurant. When it opens, one kitchen feeds every table. The head chef knows every dish, every ticket, every allergy flag. Expediting is a conversation, not a protocol. That is your monolith.

Now imagine the restaurant grows. You add a sushi bar, a raw bar, a dessert station. Each station starts finishing plates independently. Suddenly you need: a shared pickup window (the shell app), a way to signal whose ticket is whose (routing), a shared check system (auth), and a rule about whose mise-en-place contaminates whose (shared dependencies). When it works, it is extraordinary. When the dessert station ships a new ticket format and forgets to tell the sushi bar, the whole service floor grinds to a halt at 7 PM on a Saturday.

Micro-frontends are the restaurant-with-stations. The operational overhead is real and permanent. The independence is real and valuable — but only if the stations are genuinely independent teams serving genuinely different menus. If you split one kitchen staffed by four cooks who sit ten feet apart, you have not gained independence; you have gained a distributed monolith with a coordination tax.

That is the entire lesson, restated as architecture:

- **Split when teams are already split.** The org chart precedes the architecture diagram.
- **Do not split to solve a coordination problem.** You will create three new ones.
- **Auth is a cross-cutting concern.** Every place you could put it has a different threat model. Picking the wrong place is a one-way door with security consequences.

---

## What's actually happening

### Conway's Law as a forcing function

Melvin Conway's 1968 observation — "Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations" — is not a warning. It is a description of physics. You cannot sustainably build a boundary that cuts across a team boundary, because every time those two teams change code that touches the seam, they must coordinate. That coordination will be slow and error-prone, and eventually someone will shortcut it. The seam will rot.

The inverse is equally true: if you build a monolith but staff it with four teams who own four separate product surfaces and deploy on different cadences, the monolith will become a release bottleneck, and teams will find creative ways to work around each other. The architecture is telling you something.

**Team Topologies** (Skelton and Pais, 2019) named this as the "Inverse Conway Maneuver": if you want a certain architecture, first reorganize the teams to match it, then let the architecture follow. This is the correct order of operations. Most frontend architects get it backwards: they draw the architecture, then complain that the teams do not fit.

### Composition models on a spectrum

There is not a binary "monolith vs micro-frontends." There is a spectrum:

**1. Monolithic SPA**
A single deployable artifact built from one repository (or a monorepo with a single build). One deployment pipeline. One version in production at any time. All teams share the same release train unless you add feature flags. Low operational cost, high coordination cost as team count grows.

**2. Route-level code splitting in a single shell**
Still one shell app, but routes are lazy-loaded bundles that could be owned by different teams. The shell owns the router. Bundles are deployed as part of one pipeline. This is often mis-marketed as "micro-frontends" — it is not. It is modular monolith with dynamic imports. Good for two to four teams on a single product.

**3. Build-time composition (monorepo, separate packages)**
Each team publishes a versioned npm package. The shell app imports them at build time. Independent authoring, but the shell must be rebuilt and redeployed to pick up changes. Decouples team velocity from shared code ownership; does not decouple deployment cadence. Good middle ground when teams have different owners but similar release cycles.

**4. Runtime composition — Module Federation**
Webpack Module Federation (Webpack 5+, now also Vite, Rspack) lets a "host" app consume "remote" bundles that are resolved at runtime from a separate URL. Each remote can be deployed independently. The host does not need to be rebuilt when a remote changes. This is true independent deployability at the price of:
- Runtime version negotiation (shared dependency version conflicts become runtime errors)
- Increased initial load complexity (the host must fetch remote manifests before rendering)
- A distributed systems problem in the browser: a remote can be down or at the wrong version

**5. iFrame composition**
The oldest and most isolated composition model. Each micro-frontend runs in a hard sandbox. Cross-MFE communication is postMessage only. Performance is poor (each iframe is a full browsing context). Visual integration is hard. Suitable for strict tenant isolation (embedding third-party widgets, embedding a legacy app in a new shell). Rarely the right answer for a first-party product split.

**6. Edge-side composition / server-driven assembly**
The shell is assembled at the edge or on a BFF from fragments served by independent upstream apps. Astro's Islands, Next.js with edge middleware routing to different upstreams, or a classic ESI (Edge Side Includes) setup. The browser receives composed HTML; it does not know about the split. Solves the runtime-version-mismatch problem at the cost of server infrastructure complexity. Increasingly viable with edge runtimes (Cloudflare Workers, Vercel Edge, Deno Deploy).

### The operational tax of splitting

Independent deployability sounds free. It is not. For every boundary you draw, you incur:

- **A contract to maintain.** The interface between host and remote (props, events, routing conventions, shared dependency versions) is now a public API. Breaking it silently breaks a production app. You need a versioning strategy, a compatibility matrix, and a process for coordinated rollouts.
- **A new failure mode.** A remote that fails to load at runtime degrades the host. You need loading states, error boundaries, and fallback UI where you previously needed none.
- **An observability gap.** Errors in a remote show up in the host's error tracker but the stack trace points to the remote's bundle, which may be minified differently. Distributed tracing across MFE boundaries requires deliberate instrumentation.
- **A shared-dependency problem.** React cannot be loaded twice. Webpack Module Federation's `shared` config lets you declare singletons, but version range mismatches between host and remote produce cryptic runtime errors that are invisible at build time.
- **A deployment choreography problem.** If a new remote API requires a host change, you must deploy them in order. You now have distributed deployment dependencies. At two remotes this is manageable. At twelve remotes this is a full-time job.

**The break-even point is roughly: three or more teams, each shipping on independent cadences, each with a genuinely distinct product surface, each willing to invest in the shared infrastructure.** Below that threshold, a modular monolith with strong module boundaries almost always wins.

### Where auth lives

Authentication and authorization are not one problem. Authentication answers "who are you?" Authorization answers "what are you allowed to do?" They can be placed separately, and placing them well is one of the highest-leverage decisions in a frontend architecture.

The candidate placements and their properties:

**Client-only auth (JWT decoded in the browser, route guards in JS)**
The browser holds the token, checks it, and blocks routes. This is the default for many SPAs. The security model is: "trust the UI to enforce access control."

The problem: JavaScript is attacker-controlled territory. A user can open DevTools and delete your route guard. Worse, if you are protecting API calls by attaching a token in the browser, the browser is one XSS away from token exfiltration. Client-side auth is not auth; it is UX polish on top of server-side auth. It should always be a supplement, never the enforcement layer.

**BFF (Backend for Frontend) with HttpOnly session cookies**
A thin server layer — a Next.js API route, an Express server, an AWS Lambda — acts as the auth boundary. The browser never sees the token. The BFF exchanges the OAuth code for tokens, stores them server-side or in an HttpOnly, Secure, SameSite=Strict cookie, and proxies authenticated requests to upstream APIs. The browser holds a session cookie it cannot read.

This is the most defensible model for first-party apps. XSS cannot exfiltrate what JavaScript cannot read. CSRF is mitigated by SameSite. The BFF owns the token rotation logic and the logout surface.

Cost: you need server infrastructure. You cannot deploy a pure static site; you need a server or a serverless function at the auth surface. Cold start latency matters if the BFF is on a serverless function that auth flows pass through.

**Edge middleware auth**
Vercel Edge Middleware, Cloudflare Workers, or Netlify Edge Functions can intercept requests before they hit your origin, validate a session token or JWT, and redirect or rewrite. This pushes auth enforcement as close to the user as physically possible (edge nodes are geographically distributed) and keeps it off the main application server.

The model works well for: protecting entire route prefixes, redirecting unauthenticated users before they receive any HTML, and rate-limiting by identity. It works poorly for: fine-grained authorization that requires database lookups (edge runtimes have constrained APIs and latency budgets for external calls) and for apps that need complex session management.

**API gateway auth (sidecar / service mesh)**
In a micro-services backend, auth is often enforced at the API gateway (Kong, AWS API Gateway, Nginx with auth_request) or as a sidecar in a service mesh. The frontend sends a token; the gateway validates it before the request ever reaches the upstream service. The frontend does not need to know about this layer — it just sends a Bearer token.

This is correct for the backend. The frontend still needs to hold that token somewhere safe, which brings you back to the cookie-vs-localStorage debate. API gateway auth solves the backend enforcement problem; it does not solve the frontend storage problem.

**The practical answer for most apps:**
- Store tokens in HttpOnly cookies managed by a BFF or an auth proxy (Auth.js / NextAuth, Remix's session utilities, a dedicated auth service like Clerk or Auth0 with its own session layer).
- Validate at the edge for fast redirects and route protection.
- Enforce at the API on every request (never trust the client for authorization).
- Use client-side checks only for UX (hiding buttons, skipping render) — never for security.

### Auth in a micro-frontend architecture

When you split the frontend, auth becomes a composition problem. Which app owns the login page? Who issues the session? How does Remote B know the user is authenticated when they navigate from a route owned by Remote A?

The options:

**Shared auth service, cookie-based session**: One auth service issues an HttpOnly cookie scoped to the root domain (`domain=.example.com`). All remotes on subdomains (`app.example.com`, `dashboard.example.com`) receive the cookie automatically. The session is shared without any cross-remote communication. Each remote validates the session independently via its own BFF or a shared auth API. This is the cleanest model.

**Shell-owned auth, token passed via props/context**: The shell app handles login, stores a token (ideally in memory, not localStorage), and passes it down to remotes via a shared context or a custom event. Each remote trusts the token it receives from the shell. Risk: this requires the shell to load before any remote can make an authenticated request. Shell auth failures block the whole app.

**Per-remote auth**: Each remote has its own login flow and its own session. Users may be asked to log in multiple times as they navigate between remotes. This is almost always wrong for a product that presents as a unified app. It is occasionally correct for genuinely separate products that happen to share a navigation chrome.

**Single-sign-on with identity federation**: An IdP (Okta, Auth0, Azure AD) handles authentication centrally. Each remote validates the token independently against the IdP's JWKS endpoint. No shared session infrastructure; each remote is autonomous. Operationally clean for large orgs with mature identity infrastructure. Overkill for a startup shipping its first MFE split.

---

## The workflow (copy this)

Run this workflow whenever you are evaluating a system boundary decision — whether to split at all, where to split, and where to place auth.

**Step 1: Map the team topology before touching the architecture diagram.**

Draw the actual org chart of the teams who will own and deploy this frontend. For each team, write:
- What product surface do they own?
- What is their deploy cadence?
- Do they share a release train with other teams today, and is that friction?

If you cannot draw this diagram with confidence, stop. You do not have enough information to make this decision.

**Step 2: Identify natural seams.**

A natural seam is a line you could draw through the product such that:
- One team owns everything on the left, another team owns everything on the right.
- The two sides have different deploy cadences.
- The data and state crossing the seam is minimal and well-defined.

If no such line exists, you do not have a micro-frontend problem. You have a monolith that needs better module boundaries.

**Step 3: Price the split.**

For each seam you identified, write down the operational costs you are signing up for:
- Contract versioning strategy (how will host and remote negotiate breaking changes?)
- New failure modes (what happens when the remote fails to load?)
- Shared dependency matrix (what versions of React, design system, and router will both sides pin?)
- Deployment choreography (which deployments must be ordered, and what is the rollback procedure?)
- Observability (how will you correlate errors across the boundary?)

If you cannot write a credible answer to each of these, the split is not ready.

**Step 4: Price the alternative (better module boundaries in the monolith).**

Before committing to the split, honestly estimate the cost of NOT splitting — i.e., investing in cleaner internal module boundaries, stricter ownership conventions, and a monorepo with enforced dependency rules. For most teams up to about 40 engineers on a single product, this is cheaper than MFEs.

**Step 5: Apply the reversibility test.**

Recall rung 4: one-way doors earn the full method. A runtime-composition MFE split is a one-way door. Once teams are building against separate remotes with separate deploy pipelines, recombining them is a multi-quarter project. Apply the full evaluation method. Document the criteria and the weights. Be explicit about what would have to be true for the answer to be "monolith wins."

**Step 6: Site auth.**

For the composition model you chose, answer:
- Where does the session live? (HttpOnly cookie, in-memory token, server-side session store)
- Which app or service issues and rotates the session?
- How does a remote know the user is authenticated before making its first API call?
- What is the logout surface, and does it terminate all sessions across all remotes?
- What is the attack surface for token exfiltration, and how is it mitigated?

**Step 7: Write the boundary decision record.**

Use the template in the next section. The record must include team topology as a first-order input, not a footnote.

---

## Produce the artifact

Fill in this decision record template. Every field is required. "TBD" is not an acceptable answer.

```markdown
# Boundary Decision Record — [Product Name]

**Date:** YYYY-MM-DD  
**Status:** Proposed | Accepted | Superseded  
**Authors:** [names and roles]

---

## Team topology (the primary input)

| Team | Product surface owned | Deploy cadence | Current friction |
|------|-----------------------|----------------|------------------|
| Team A | [e.g., Checkout flow] | [e.g., daily] | [e.g., blocked by Team B on shared nav] |
| Team B | [e.g., Account settings] | [e.g., weekly] | [e.g., none] |
| Team C | [e.g., Marketing pages] | [e.g., 3x/day] | [e.g., blocked by app release train] |

**Natural seams identified:**
- [Seam 1]: Team C (marketing) vs Teams A+B (product app) — different cadences, no shared state, different performance profiles (marketing needs SSG, app needs auth).
- [Seam 2]: [describe or write "None identified — no natural seam between Team A and Team B."]

---

## Decision: Composition model

**Chosen model:** [Monolith SPA | Route-split monolith | Build-time package composition | Module Federation | iFrame | Edge-side composition]

**Rejected alternatives and why:**
- [Model X]: Rejected because [e.g., teams share a release train and the split would add coordination cost with no independence gain].
- [Model Y]: Rejected because [e.g., iFrame performance cost unacceptable for a first-party product, and strict sandbox isolation not required].

**Justification (must reference team topology):**
[e.g., Team C ships marketing pages at 3x/day and is blocked by the app release train. The app teams (A+B) own authenticated product surfaces and share a deploy cadence. Splitting marketing into a separately deployed app (edge-side composition via Next.js rewrites routing `/marketing/*` to a separate Vercel project) resolves Team C's cadence friction with zero runtime coupling to the product app. Teams A+B remain a monolith with route-level code splitting by ownership — not a Module Federation split, because their cadences are aligned and the coordination cost of a runtime split would exceed the benefit.]

---

## Operational cost of the split (explicit)

| Cost category | Monolith baseline | Post-split cost | Owner |
|---------------|------------------|-----------------|-------|
| Deployment pipeline | 1 pipeline | 2 pipelines | Platform team |
| Shared dependency versioning | Single lock file | Independent lock files; design system version pinned in both | Each team |
| Cross-boundary navigation | Internal router | HTTP redirect at /marketing boundary | Platform team |
| Error correlation | Single error tracker project | Two error tracker projects; trace IDs must propagate in link headers | Platform team |
| Auth | Single session cookie | Session cookie scoped to root domain; both apps validate via shared auth API | Auth team |
| Rollback procedure | Revert one deploy | Must coordinate revert if split involved a shared API change | Both teams |

**Verdict on operational cost:** [e.g., The marketing split adds two pipelines and a small observability overhead. The design system pin is manageable because Team C does not use the full component library. Total estimated ongoing cost: 0.5 eng/week of platform overhead. This is justified by Team C's unblocked deploy cadence.]

---

## Auth placement

**Session storage:** HttpOnly, Secure, SameSite=Strict cookie scoped to `.example.com`, issued by a Next.js API route acting as BFF.

**Token issuance:** Auth0 handles OIDC; the BFF exchanges the auth code, stores the access token server-side (Redis-backed session), and issues the session cookie. The browser never receives the access token.

**Auth enforcement layers:**
1. **Edge (Vercel middleware):** Validates session cookie presence on all `/app/*` routes. Redirects unauthenticated requests to `/login` before any HTML is served.
2. **BFF (Next.js API routes):** Validates session on each proxied API call. Refreshes access token when expired.
3. **API gateway (upstream):** Validates Bearer token on every request. Client-side route guards exist for UX only, not enforcement.

**Cross-remote session:** Session cookie is root-domain scoped. The marketing app (`/marketing/*`) is unauthenticated by design. If authenticated widgets are needed on marketing pages in future, the BFF pattern is extended — not a new session system.

**Logout:** POST to BFF `/api/auth/logout`. BFF revokes the session from Redis, clears the cookie, and calls Auth0's `/v2/logout` to invalidate the upstream token. All tabs receive a `storage` event (BroadcastChannel fallback) to clear any in-memory state and redirect to `/login`.

```mermaid
sequenceDiagram
    participant Browser
    participant Edge as Edge Middleware
    participant BFF
    participant IdP as Auth0
    participant API

    Browser->>Edge: GET /app/dashboard
    Edge->>BFF: Validate session cookie
    BFF-->>Edge: No valid session
    Edge-->>Browser: Redirect to login
    Browser->>IdP: Authorize with PKCE
    IdP-->>Browser: Redirect with auth code
    Browser->>BFF: GET callback with code
    BFF->>IdP: Exchange code for tokens
    IdP-->>BFF: Access token, refresh token
    BFF-->>Browser: Set-Cookie session, HttpOnly
    Browser->>API: Request with session cookie
    API-->>Browser: Authorized response
```
*The browser never receives an access token at any point in this exchange — only an opaque, HttpOnly session cookie.*

**Attack surface mitigation:**
- XSS: access token never in JS-readable storage. HttpOnly cookie cannot be exfiltrated by injected script.
- CSRF: SameSite=Strict cookie; BFF requires Origin header check on state-mutating routes.
- Token leakage via URL: PKCE flow only; no implicit grant; auth codes expire in 60 seconds.

---

## Blast radius assessment

**If the auth service (BFF) goes down:** All authenticated routes return 401. Unauthenticated pages (marketing) continue to serve. Mitigation: BFF is serverless (Vercel Functions), distributed, no single-host failure mode.

**If the marketing remote goes down:** Only `/marketing/*` routes are affected. The product app continues to function. Navigation links to marketing surface a fallback page.

**If the design system version diverges between remotes:** Visual regression only; no functional breakage. Governance: design system has a fixed minor version requirement in both package.json files; major bumps require coordinated upgrade tracked in the platform team's backlog.

---

## Triggers for revisiting this decision

- Team A and Team B ownership splits (a third team is formed to own a distinct product surface).
- Deploy cadence of Teams A+B diverges to the point where release train blocking is reported as a recurring friction.
- The marketing app begins requiring authenticated personalization for >30% of its pages (shifts the cost/benefit of the split).
- A security audit identifies a session-handling gap in the BFF pattern.

---

## References

- [Team topology diagram — link]
- [Auth flow sequence diagram — link]
- [Runbook: deploying a breaking design system change — link]
```

---

## Pitfalls

**Pitfall 1: Splitting because it "feels like the right scale" rather than because teams are split.**

The tell: the phrase "we're big enough for micro-frontends now." Size is not the criterion. Team topology is the criterion. A 200-engineer company with one unified product team has no business running Module Federation. A 20-engineer company with three teams owning three distinct products does.

Fix: Before drawing the MFE diagram, write down the team topology. If you cannot map each remote to a team that owns and deploys it independently, you do not have a micro-frontend problem.

**Pitfall 2: Storing auth tokens in localStorage.**

The tell: `localStorage.setItem('token', data.access_token)`. This is the default in hundreds of tutorials because it is the simplest thing that works. It is also XSS-exploitable by any third-party script on your page — including your analytics provider, your chat widget, and any supply-chain-compromised npm package.

Fix: Use HttpOnly cookies managed by a BFF. If you cannot add a server layer, use in-memory storage (a module-scoped variable) with a silent refresh mechanism. Lose the tab-refresh persistence; gain XSS resistance.

**Pitfall 3: Treating the shell app as a shared infrastructure team's responsibility while product teams own remotes.**

The tell: "the platform team owns the shell; product teams own their remotes." The shell becomes a bottleneck. Every time a product team needs a new route registered, a new shared dependency, or a change to navigation, they file a ticket with the platform team. You have replaced a release-train bottleneck with a ticket-queue bottleneck.

Fix: The shell should be as thin as possible — routing, error boundaries, and the auth cookie handshake only. Anything a product team needs to change to ship a feature should live in their remote, not in the shell. If product teams are frequently modifying the shell, the seam is in the wrong place.

**Pitfall 4: Ignoring shared dependency version drift.**

The tell: remote A ships React 18.2, remote B ships React 18.3 six months later. Module Federation's `shared` config should prevent two Reacts from loading — but only if the version ranges overlap. If they do not, you get two React instances, which breaks hooks, context, and refs in ways that are extremely difficult to diagnose.

Fix: Treat shared dependencies (React, React-DOM, your design system, your router) as a platform contract. Version them in a shared config. Require approval for major bumps. Test cross-remote compatibility explicitly before deploying a shared dependency upgrade.

**Pitfall 5: Implementing auth enforcement only on the client.**

The tell: a route guard that does `if (!isLoggedIn) return <Redirect to="/login" />`. This is not auth enforcement. This is a UI redirect that an attacker or a flaky network can bypass.

Fix: Auth enforcement must live on the server — the BFF, the edge middleware, the API gateway. Client-side checks are UX polish only. Every protected API endpoint must validate the session independently, regardless of whether the UI rendered a redirect.

**Pitfall 6: Making the MFE split before the contracts are defined.**

The tell: "we'll figure out the API between the shell and the remotes as we go." Three months later, the shell is passing a 47-property object to remotes, remotes are reading internal shell state directly, and no one can change the shell without breaking at least one remote.

Fix: Define the contract before you split. Write it down as if it were a published API. What props does the shell pass to each remote? What events can remotes emit? What global state (if any) is shared, and who owns it? The contract is the hardest part of a micro-frontend architecture. Do it first.

---

## Terms used

- **Monolithic SPA**: A frontend application deployed as a single artifact from a single build pipeline. All teams share the same release train.
- **Micro-frontend (MFE)**: An architectural style in which independently owned and deployed frontend artifacts are composed at runtime or at the edge into a unified user experience.
- **Module Federation**: A Webpack 5 (and later Vite/Rspack) feature that enables a "host" application to consume JavaScript modules from a "remote" application at runtime, without a shared build step.
- **Shell app (host)**: In a module federation or MFE architecture, the root application that bootstraps the runtime, owns the top-level router, and composes the remotes.
- **Remote**: An independently deployed MFE that is consumed by the shell at runtime.
- **Conway's Law**: The empirical observation that the architecture of a system mirrors the communication structure of the organization that built it.
- **Inverse Conway Maneuver**: Deliberately reorganizing teams to match a desired target architecture, so that Conway's Law works in your favor.
- **Team Topologies**: A framework (Skelton and Pais) for organizing teams to minimize cognitive load and maximize flow; commonly used alongside Conway's Law to reason about system boundaries.
- **BFF (Backend for Frontend)**: A thin server layer purpose-built to serve a specific frontend client, typically responsible for aggregating upstream APIs, handling auth token exchange, and issuing HttpOnly session cookies.
- **HttpOnly cookie**: A cookie flag that prevents JavaScript from reading the cookie, making it immune to XSS-based token exfiltration.
- **SameSite cookie**: A cookie attribute that controls whether the cookie is sent on cross-site requests, mitigating CSRF attacks.
- **PKCE (Proof Key for Code Exchange)**: An OAuth 2.0 extension that prevents authorization code interception attacks; required for public clients (SPAs, mobile apps).
- **Edge middleware**: Code that runs at geographically distributed edge nodes (e.g., Vercel Edge, Cloudflare Workers) before a request reaches the origin, used here for auth validation and redirects.
- **Blast radius**: The scope of failure or rework caused if a given decision turns out to be wrong; a key input to how much rigor a decision deserves (see rung 4).
- **Shared dependency version drift**: The gradual divergence of a library version (e.g., React) across independently deployed remotes, which causes runtime errors when the module federation shared-singleton contract is violated.
- **Route guard**: A client-side check that redirects unauthenticated users. Not a security control; a UX convenience.
- **Session cookie (server-side session)**: An auth pattern where the server stores the actual token and issues only an opaque session identifier to the client as a cookie; the client never sees the token.
- **Modular monolith**: A single-deployment-unit application with strong internal module boundaries, strict ownership conventions, and enforced dependency rules — the correct alternative to MFEs for teams that do not yet have independent deploy cadences.

---

## Going deeper

- **Read:** *Team Topologies* by Matthew Skelton and Manuel Pais. This is the primary source for the org-structure-first approach to system boundaries. Chapters 3 and 5 are directly applicable.
- **Read:** *Building Micro-Frontends* by Luca Mezzalira (O'Reilly). The most complete treatment of the composition models, with production case studies. Read it before committing to a split, not after.
- **Read:** The OWASP Authentication Cheat Sheet and the OWASP Session Management Cheat Sheet. Non-negotiable background for the auth placement decision.
- **Practice:** Take a system you know well and draw its team topology. Then draw its current architecture. Identify every place the two diagrams do not match — those are your highest-risk seams.
- **Practice:** For a side project or a work system you can inspect, audit where auth tokens live. Are they in localStorage? In memory? In an HttpOnly cookie? Trace the complete token lifecycle from issuance to expiry to logout.
- **Bridge to rung 10:** You have now made the five major decision domains — rendering, framework/state/data, styling/design system, and now system boundaries/auth. Rung 10 asks: how do these decisions cohere as a portfolio? Do your framework choice, your rendering strategy, and your boundary model reinforce each other or contradict each other? The capstone dossier requires you to sequence them, defend them against a skeptic, and write the conditions under which each one should be reopened.

# L06: Routing and Navigation Across Remotes

> **Who owns the URL**: the shell owns the top-level route table and decides which remote mounts; each remote owns its sub-routes; cross-remote navigation flows through the shell, never remote-to-remote.

**Tier:** Intermediate  ·  **Lesson handle:** A routing design for a multi-remote app — which routes the shell owns versus each remote, how a cold deep link resolves to the right remote, and the mechanism for cross-remote navigation that avoids remote-to-remote coupling.

---

## Intuition

Picture an international airport. The airport itself — the terminal building, the signage, the gates, the interconcourse trains — is the shell. When you land and need to get somewhere, you don't navigate by walking directly from one airline's private lounge into another's. You go back through the shared concourse. The airport controls which concourse you belong to based on your ticket (the URL). Once you're in Concourse C, the airline that operates there controls how you navigate inside: which gate you wait at, what the lounge layout is, where the bathrooms are. That's the remote owning its sub-routes.

Now imagine what would happen if two airlines each had their own PA systems and both announced "passengers for flight 4007 please proceed to gate C12" and "passengers for flight 4007 please proceed to gate B8" — simultaneously. Confusion, missed flights, people wandering. That's what happens when two router instances both subscribe to browser history and both try to handle the same navigation event. The airport would have a disaster on its hands.

One more detail: suppose you receive a direct boarding pass that says "Concourse C, Gate 14, Seat 22A" — that's a deep link. When you arrive cold at the airport not knowing anything about the layout, the airport (shell) must read your ticket, figure out that Concourse C is United, open Concourse C, and then hand you over to United's staff who know how to get you to gate 14. The airport can't just say "go find gate 14 yourself" because you don't even know where Concourse C is yet.

That's the whole lesson. Everything else is the engineering version of these three scenes.

---

## What's Actually Happening

### Navigation is a contract problem

When a single team owns a single SPA, routing feels trivial: you pick a router library, define your routes, and ship. The router owns `window.history` completely. There is one source of truth.

In a micro-frontend architecture, multiple independently deployed UIs share a single browser tab. Each remote was almost certainly built with its own router — React Router, Vue Router, Angular Router, or a framework equivalent — and each of those routers was designed assuming it is the only router in the document. The moment you load two of them into the same page and both subscribe to `popstate` events, you have a conflict. Navigation is no longer a local implementation detail. It becomes a contract between teams.

That contract has three distinct layers:

1. **Top-level ownership**: who decides which remote is active for a given URL?
2. **Sub-route ownership**: once a remote is mounted, who controls what it renders internally?
3. **Cross-remote navigation**: when code in Remote A needs to cause a navigation to a page owned by Remote B, how does that request travel without creating a direct dependency between the two remotes?

Get these three layers wrong and you end up with the most common routing anti-patterns: double-handling, silent navigation failures, and the accidental distributed monolith where Remote A imports route constants from Remote B.

### The clean division of labor

**The shell owns the top-level route table.** This is non-negotiable. The shell is the host — the outer application that loads and mounts remotes. It is the only party with knowledge of all remotes and their claimed URL prefixes. It is the only code that is always present in the browser across all pages. It reads the current URL, consults its top-level route table, decides which remote to mount, and then gets out of the way.

A minimal top-level route table looks like this conceptually:

```
/            → shell-rendered landing (no remote needed)
/catalog/*   → Remote: product-catalog team
/cart/*      → Remote: checkout team
/account/*   → Remote: identity team
/admin/*     → Remote: ops team
```

Each row is a prefix claim. The shell does not know or care what happens inside `/catalog/kitchen/appliances/blenders/12345`. That is the catalog team's concern.

**Each remote owns its sub-routes once mounted.** After the shell has loaded and mounted the catalog remote at the `/catalog` prefix, the catalog remote runs its own internal router against the full URL path. It sees `/catalog/kitchen/appliances/blenders/12345` and applies its own route matching to the portion that is its concern. Critically, this internal router must not re-subscribe to `popstate` globally — or if it does, it must only act on sub-paths under its own prefix and ignore everything else. Many router libraries have a `basename` or `base` option for exactly this reason: you configure the router with its root path so it only considers relative segments.

The structural rule: the shell's router is the single subscriber to raw history events. Remotes receive their current path through the shell-remote contract (from Rung 5) — either as a prop passed on mount, or by reading `window.location` at mount time, or through an agreed-upon event. Remotes use their internal router only for rendering decisions within their own surface, not for intercepting navigation globally.

### The hazard of two routers fighting over history

Here is the concrete failure mode you are trying to avoid. Suppose the shell uses React Router and it has a `<Routes>` tree that mounts the catalog remote at `/catalog/*`. The catalog remote also uses React Router and sets up its own `<BrowserRouter>`. Now there are two `BrowserRouter` instances in the tree. Both subscribe to `window.history` via the underlying `history` library. When the user clicks a link inside the catalog remote:

1. The catalog remote's router intercepts the click and pushes a new entry to history.
2. The shell's router also receives the `popstate`/location change event and tries to re-evaluate its top-level route table.
3. The shell may determine that the new URL still maps to the catalog remote — fine — but it re-mounts it, blowing away any local state the remote had.

Or, if the catalog remote uses `HashRouter` while the shell uses `BrowserRouter`, you end up with conflicting history strategies and navigation that only half-works.

The fix is structural: the catalog remote should use `MemoryRouter` or a framework equivalent that holds its route state in memory rather than subscribing to `window.history`, and the shell feeds the current path into the remote as part of the mount contract. Alternatively, the remote can use its framework's base-path configuration so that its router only reacts to its own prefix. The point is that `window.history` must have exactly one master — the shell.

### Deep-link resolution: cold starts matter

A deep link is a URL like `/catalog/kitchen/appliances/blenders/12345` that arrives cold — meaning the user opened it directly in a new tab, pasted it into the address bar, or received it via email. The catalog remote is not loaded yet. Nothing is loaded yet except the shell.

The resolution order must be:

1. Shell boots and reads the current URL.
2. Shell consults its top-level route table: `/catalog/*` maps to the catalog remote.
3. Shell dynamically loads the catalog remote (via Module Federation lazy import, or an `<script>` injection, or whatever the composition model prescribes).
4. Once the remote is loaded and mounted, the shell passes the full path `/catalog/kitchen/appliances/blenders/12345` to the remote.
5. The remote's internal router matches `kitchen/appliances/blenders/12345` within its own route tree and renders the correct product page.

Step 4 is where many implementations go wrong. The shell loads the remote and mounts it at the prefix root, forgetting to pass the full path. The remote renders its default `/catalog` view instead of the deep-linked product. The user sees a blank catalog page instead of the blender they wanted. This is a silent failure — no error is thrown, everything "works," but the user's intent was lost.

The fix is equally structural: the mount contract must include the current path, and the remote must consume it on first render rather than defaulting to its own root. This is one of the practical reasons the shell-remote contract from Rung 5 matters so much — without it, you end up with ad-hoc path passing and inconsistent behavior across remotes.

```mermaid
sequenceDiagram
    participant Browser
    participant Shell
    participant Catalog as Catalog Remote
    Browser->>Shell: GET /catalog/kitchen/appliances/blenders/12345
    Shell->>Shell: match top-level route table
    Shell->>Catalog: load remote bundle
    Shell->>Catalog: mount container, full path, basePath
    Catalog->>Catalog: internal router matches sub-route
    Catalog-->>Browser: renders blender product page
```
*A cold deep link only resolves correctly if the shell passes the full path to the remote at mount time, not just the prefix.*

### Cross-remote navigation without coupling

Suppose the checkout remote needs to send the user to `/account/order-history` after a successful purchase. `/account/*` is owned by the identity remote, which is a completely separate team and deployment. How does checkout navigate there?

The wrong answer: the checkout remote imports a route constant from the identity remote package.

```js
// WRONG — this is hard coupling between two remotes
import { ROUTES } from '@company/identity-remote'
navigate(ROUTES.ORDER_HISTORY)
```

This is hard coupling. Now the checkout remote has a build-time dependency on the identity remote. They can no longer be independently deployed without coordinating the route constants. You've recreated the dependency you were trying to eliminate.

The right answers form a spectrum:

**Shell-mediated navigation.** The remote calls a `navigate(path)` function that was provided to it by the shell as part of the mount contract. The remote does not know or care where `/account/order-history` lives — it just calls `navigate('/account/order-history')` and the shell handles it. The shell reads the path, consults its route table, tears down the checkout remote, loads the identity remote, and mounts it at `/account`. The checkout remote only needs to know the URL string, which is a stable, human-readable contract that does not require an import.

**Shared navigation event bus.** The remote emits a named event — say, `mfe:navigate` with a `{ path }` payload — onto a shared event bus or directly on `window`. The shell (or a shell-side listener) receives the event and performs the navigation. This decouples the remote from needing a direct reference to the shell's `navigate` function, which can be useful when remotes are developed and tested in isolation without a full shell environment. The event bus approach requires that the event shape itself be a stable contract — which is another entry in the shell-remote contract document from Rung 5.

Both approaches share the key property: **the remote knows the destination URL (a string), not the destination remote (an import)**. URL strings are stable, semantically meaningful, and require no shared code. Route constants encoded in packages are a hidden coupling that will bite you the first time either team wants to rename a route.

### How the model changes by composition strategy

Not all micro-frontend compositions are single-page applications. The routing story differs substantially depending on where the integration seam sits.

**Client-side Module Federation SPA.** The shell is a JavaScript application running in the browser. Navigation is handled client-side — the page never does a full reload between remotes. The shell's JavaScript router is the single `window.history` master. Remotes are loaded on demand as JavaScript modules. The user experience is seamless: transitions between remotes feel identical to transitions within a single SPA. The routing concerns described above — two routers fighting, deep link resolution, cross-remote navigation through the shell — are all live problems you need to solve.

**Server-side or edge-composed pages.** In a server-composed model, the integration seam is on the server. Each URL is a separate server request. The server (or edge proxy) decides which backend renders each region of the page, assembles the fragments, and sends a complete HTML document. Navigation from one route to another is a full document load — the browser discards the current page, sends a new HTTP request, and the server composes the response fresh. There is no `window.history` contention problem because each page is a new document. Deep links work for free because the server always composes from the URL. Cross-remote navigation is just a hyperlink.

The tradeoff is client-side continuity. In the SPA model, state can persist across navigation — the checkout remote's basket, the user's scroll position in the catalog, the animation state of a notification banner. In the server-composed model, that state is gone with each navigation unless you explicitly persist it to a server-side session or a cookie. Many teams find the server-composed model far simpler to reason about, easier to test, and more resilient to the routing hazards described in this lesson. The cost is the continuity constraint and the added server-side infrastructure.

**Hybrid approaches** exist: a server-composed shell that loads a client-side SPA remote for specific high-interactivity domains. These have the most complex routing concerns because the two models coexist. Be deliberate about where the seam is and document it explicitly.

### Base path ownership and route collisions

Two structural concerns round out the mechanics:

**Base path ownership.** When a remote is mounted at `/catalog`, every link it renders that uses a relative path must resolve correctly. If the remote generates a link to `./blenders/12345` and the browser resolves it relative to `/catalog/kitchen/appliances`, the result is `/catalog/kitchen/appliances/blenders/12345` — correct. But if the remote generates an absolute path `/blenders/12345` without its base prefix, the shell will misroute it. Every remote must be aware of its own base path and generate links accordingly. This is another argument for passing the base path through the mount contract rather than hardcoding it in the remote — a remote that hardcodes `/catalog` cannot be deployed at `/shop/catalog` in a different host without a code change.

**Route collisions.** If two remotes both claim `/products/*`, the shell has an unresolvable conflict at the top-level route table. Which remote wins? In practice this is a governance problem, not a technical one — you prevent it by treating the route table as a document that teams propose additions to, not a file they silently edit. The shell-remote contract from Rung 5 should include a declared routing surface for each remote. When a remote claims a URL prefix, it publishes that claim in the contract, and the platform team or shell-owning team reviews it for conflicts before the remote is listed in the shell's route table. The route table is a registry, and like all registries, it requires gatekeeping.

### Browser history is a single mutable object

One grounding fact worth stating plainly: `window.history` is a single global object. There is no sandboxed or namespaced version per remote. When any code anywhere on the page calls `history.pushState(...)` or `history.replaceState(...)`, it modifies the shared history stack. The `popstate` event fires globally.

This is fundamentally different from, say, network requests, which are fire-and-forget. Navigation is stateful and sequential. The back button depends on the exact order of entries in `window.history`. If Remote A and Remote B both push to history indiscriminately, the user's back-button experience becomes incoherent — pressing back takes them somewhere neither team intended.

The shell-as-single-history-subscriber pattern is the structural answer to this constraint. It does not require any exotic mechanism; it just requires discipline: every navigation intent anywhere in the application must flow through the shell's navigation API before touching `window.history`. Remotes do not push to history directly. They ask the shell to push on their behalf.

---

## The Workflow (copy this)

Work through these five steps when designing routing for a new multi-remote application, or auditing an existing one.

**Step 1: Define the top-level route table, owned by the shell.**

List every URL prefix that maps to a remote. Be explicit. Include the catch-all for unknown routes (usually a 404 shell page — not a remote). The output of this step is a table that the shell team owns and version-controls alongside the shell codebase:

```
Prefix        Remote         Notes
/             (shell)        Landing page, no remote mounted
/catalog/*    product-catalog  Owned by Catalog team
/cart/*       checkout       Owned by Checkout team
/account/*    identity       Owned by Identity team
/admin/*      ops-tools      Owned by Platform team; requires admin role
*             (shell)        404 page
```

**Step 2: Declare each remote's claimed route prefix in its contract.**

The shell-remote contract (from Rung 5) includes a `routingSurface` field that each remote declares. This is the remote team's formal claim on URL space:

```yaml
# catalog remote contract
routingSurface:
  basePath: /catalog
  ownedSubPaths:
    - /catalog/:category
    - /catalog/:category/:subcategory
    - /catalog/:category/:subcategory/:productId
  crossRemoteNavigationTargets:
    - /cart/add  # Catalog team navigates here after add-to-cart
```

The `crossRemoteNavigationTargets` field documents every off-prefix navigation the remote may trigger, so the shell team knows what to expect from it.

**Step 3: Define the deep-link resolution order.**

Document the sequence explicitly for your team:

1. Shell boots.
2. Shell reads `window.location.pathname`.
3. Shell matches against the top-level route table. On no match: render 404.
4. Shell loads the matched remote (lazy-loads the JavaScript bundle or waits for server render).
5. Shell mounts the remote, passing `{ path: window.location.pathname, basePath: '/catalog' }` as part of the mount props.
6. Remote's internal router picks up from `path` and renders the correct sub-view.

Any deviation from this order — especially skipping step 5 — produces silent deep-link failures.

**Step 4: Choose the cross-remote navigation mechanism.**

Pick one of the two patterns and document it in the shell-remote contract:

- **Shell navigate function**: the shell provides `navigate(path: string)` as a mount prop. Remotes call it for all cross-remote navigation.
- **Navigation event**: remotes emit `window.dispatchEvent(new CustomEvent('mfe:navigate', { detail: { path } }))`. The shell listens and acts.

Whichever you choose, write it down. The worst outcome is teams guessing and using both patterns, leading to inconsistent behavior.

**Step 5: Decide client-side vs. full-document-load navigation per composition model.**

If you are using client-side composition (Module Federation SPA), all of the above applies. If you are using server-side or edge composition, document that cross-remote navigation is a standard `<a href>` link (full document load) and that the server handles composition on each request. This simplifies almost all of steps 1–4 but constrains client-side continuity.

---

## Produce the Artifact

The artifact for this rung is a routing design document for your multi-remote application. Use this template:

```markdown
# Routing Design — [App Name]

## Composition model
[ ] Client-side SPA (Module Federation / import maps)
[ ] Server-side composition (SSI / ESI / reverse proxy)
[ ] Edge composition
[ ] Hybrid (describe):

## Top-level route table (shell-owned)

| Prefix     | Remote          | Team            | Notes                        |
|------------|-----------------|-----------------|------------------------------|
| /          | (shell)         | Platform        | Landing; no remote mounted   |
| /[prefix]/* | [remote-name]  | [Team name]     |                              |
| *          | (shell)         | Platform        | 404 fallback                 |

## Remote routing surfaces

### [Remote Name]
- Base path: `/[prefix]`
- Owned sub-paths: (list)
- Cross-remote navigation targets this remote may trigger: (list of paths)
- Internal router strategy: [ ] MemoryRouter  [ ] BrowserRouter with basename  [ ] Other

### [repeat for each remote]

## Deep-link resolution procedure
1. Shell boots and reads current URL
2. Shell matches top-level route table
3. Shell loads remote: [lazy import / server render / other]
4. Shell mounts remote with props: `{ path, basePath }`
5. Remote resolves sub-route internally

## Cross-remote navigation mechanism
[ ] Shell navigate function provided as mount prop (`navigate(path: string)`)
[ ] Shared navigation event (`mfe:navigate` CustomEvent on window)
[ ] Full document load (server-composed model — just use <a href>)

Mechanism detail: [describe how it is provided, the event shape, etc.]

## History ownership
Single history master: [ ] Shell  [ ] Other (describe)
Remotes push to history directly: [ ] Never (correct)  [ ] In these cases: (list exceptions and justification)

## Route collision governance
Process for claiming a new URL prefix: [describe — PR to shell route table, team review, etc.]

## Open questions / risks
- [List any unresolved items]
```

Fill this in for your application and include it alongside the shell-remote contract document. It is a living document — update it each time a remote claims new URL space.

---

## Pitfalls

**Pitfall 1: Two routers both subscribing to window.history**

The tell: the user navigates within a remote and the page re-renders at an unexpected scroll position, or state unexpectedly resets, or a route transition causes the shell to briefly flash its own 404 state before settling on the right remote. In developer tools you see duplicate `popstate` handlers or multiple React Router context providers in the component tree.

Fix: Audit every remote for its router initialization. Any remote using `BrowserRouter` or equivalent must be switched to `MemoryRouter` or must configure a `basename` so that it does not compete with the shell's router for global history events. The shell's router is the only code that should subscribe to `window.history` globally.

---

**Pitfall 2: Deep links resolving to the remote's root instead of the linked page**

The tell: sharing a direct link to a specific product page (`/catalog/kitchen/blenders/12345`) causes the app to load the catalog remote but display the catalog's default homepage instead. No error is thrown. The user is confused. This is a silent failure.

Fix: Audit the shell's remote mount call. Confirm that the full `window.location.pathname` is passed to the remote as part of the mount props. Confirm that the remote's internal router reads from these props on initialization rather than defaulting to `'/'` or its own root. Write an explicit integration test or smoke test for a deep link to each remote — this failure is invisible without one.

---

**Pitfall 3: Remote-to-remote route imports (hard coupling)**

The tell: you find an import statement in one remote's source code that references another remote's package — specifically its route constants or navigation utilities. The two remotes' CI pipelines must now run in a specific order. A route rename in one team's remote requires a coordinated release with the other. The remotes are no longer independently deployable in any meaningful sense.

Fix: Remove the import. Replace it with a navigation call using a plain URL string — either via the shell's `navigate` prop or the shared navigation event. URL strings are the stable, semantically meaningful interface between remotes. Route constant packages are hidden coupling dressed up as convenience.

---

**Pitfall 4: Route prefix collisions between remotes**

The tell: two teams both want to own `/products/*` — one for the product catalog, one for a product reviews service. The shell's route table has a conflict and one team wins arbitrarily based on which entry comes first in the table. The losing team's remote is never reachable via their chosen URL.

Fix: Treat route prefix claims as a governance process, not a local implementation detail. Route prefix registration should be a deliberate proposal (typically a PR to the shell repository or its configuration) that is reviewed by the team owning the shell or by a platform team. Consider reserving a hierarchy of prefixes per team domain during initial architecture. Namespace collisions are cheap to prevent early and expensive to resolve after multiple teams have hardcoded their own URLs.

---

**Pitfall 5: The back button produces incoherent navigation history**

The tell: a user navigates forward through several pages across two remotes. When they press the browser back button, the sequence of pages they traverse does not match the sequence they navigated forward through. Or pressing back from within a remote teleports them to a completely different remote's page that they never visited. Users file bug reports describing the back button as "broken."

Fix: Audit all history push calls. Any `history.pushState` or equivalent call that happens outside the shell's navigation function or event listener is a candidate for this bug. Remotes must route all navigation intent through the shell's API, which then performs the single history push. Be particularly careful with redirects inside remotes (e.g., an authentication redirect that the remote performs directly instead of asking the shell to navigate). Every history entry should be intentional and shell-mediated.

---

**Pitfall 6: Assuming client-side navigation semantics when the composition model is server-composed**

The tell: a team designs cross-remote navigation using a client-side shell navigate function and a MemoryRouter in each remote. But the actual deployed composition is a server-side SSI or reverse-proxy model where every navigation is a full document load. The client-side navigation mechanism works fine in local development (where a lightweight shell is used) but is ignored in production. Navigation appears to work, but page state from remotes is always reset because the browser does a full reload.

Fix: Establish the composition model as the first architectural decision and document it prominently. Client-side and server-side composition require fundamentally different navigation strategies. Don't mix them without an explicit hybrid plan. Test cross-remote navigation against the production composition model, not just against the local development shell.

---

## Terms Used

**Top-level route table**: The shell's authoritative mapping from URL prefix to remote. Only the shell owns and modifies this table.

**Sub-route**: A URL path segment beneath a remote's claimed prefix. Sub-routes are owned and resolved entirely by the remote that claims the parent prefix.

**Deep link**: A URL that points directly to a specific page within a remote, arriving cold — before the remote has been loaded or mounted.

**Browser history**: The global `window.history` object that tracks the stack of visited URLs and responds to forward/back navigation. A single mutable object shared by all code on the page.

**Shell-mediated navigation**: A pattern in which a remote does not call `history.pushState` directly but instead calls a `navigate(path)` function provided by the shell as part of the mount contract. The shell is the single party that writes to browser history.

**Cross-remote navigation**: Any navigation from a page owned by one remote to a URL prefix owned by a different remote. Must flow through the shell, not directly from remote to remote.

**Base path**: The URL prefix at which a remote is mounted. A remote must be aware of its own base path so it generates correct relative links and so its internal router only matches against the sub-route portion of the URL.

**Route collision**: The condition where two remotes claim the same URL prefix, making it impossible for the shell to unambiguously decide which remote to mount.

**Client-side navigation**: Navigation that is handled entirely by JavaScript in the browser without reloading the page document — the DOM is updated, browser history is pushed, but no HTTP request is made for the new page.

**Full document load**: Navigation that causes the browser to make a new HTTP request and replace the entire page document with the server's response. All client-side JavaScript state is lost.

**Shell**: The host application that is always present in the browser. It loads remotes, owns the top-level route table, and is the single master of `window.history`.

**Remote**: An independently deployed micro-frontend that is loaded and mounted by the shell. It owns its own internal sub-routes but does not own `window.history`.

**Routing surface**: The declared set of URL prefixes and sub-paths that a remote claims as its own in the shell-remote contract.

**Shell-remote contract**: The published API between the shell and a remote, defining what the shell provides on mount (including the navigate function and current path) and what the remote accepts.

**Module Federation**: A Webpack/Rspack capability that enables JavaScript modules from one independently deployed build to be loaded by another at runtime, enabling client-side micro-frontend composition.

**MemoryRouter**: A router variant (common in React Router and similar libraries) that stores route state in memory rather than subscribing to `window.history`. Used in remotes to avoid conflicting with the shell's router.

**Integration seam**: The boundary between two independently deployable units where integration occurs — in this context, the boundary between the shell and a remote.

**Independently deployable**: The property of a micro-frontend that can be built, tested, and released to production without coordinating with other remotes — the key property routing design must preserve.

---

## Going Deeper

**Read:**
- The Webpack Module Federation documentation sections on routing cover the practical mechanics of configuring remotes with a shell router.
- "Micro Frontends" by Cam Jackson (martinfowler.com) remains the clearest conceptual treatment of the topic; the routing section directly addresses the shell ownership model.
- The Single-SPA framework documentation contains an explicit treatment of the application lifecycle, including how sub-apps receive and respond to routing events from the root config — useful even if you are not using Single-SPA, because the lifecycle model is the right mental model.

**Practice:**
- Build a minimal two-remote proof of concept: shell + two remotes, each with two internal sub-routes. Deliberately introduce the "two BrowserRouters" bug, observe the behavior, then fix it using MemoryRouter or basename configuration.
- Write a deep-link integration test: start from a cold URL pointing to an internal page of Remote B. Assert that the correct component renders without any additional navigation interaction.
- Implement cross-remote navigation using the shell navigate function pattern, then swap it for the CustomEvent pattern. Notice what changes and what stays the same. The URL string stays the same; only the delivery mechanism changes.

**Bridge to Rung 7 — State and Identity Crossing the Same Boundary:**
Routing is the navigation contract across remotes. State is the data contract. Once you have routing working cleanly — shell owns the URL, remotes own their sub-routes, cross-remote navigation flows through the shell — you will immediately encounter the next question: what do you do with data that needs to be consistent across remotes?

Authentication is the sharpest version of this question. The user's identity and access token need to be available to every remote that makes authenticated API calls. If each remote manages its own auth state independently, you get token duplication — each remote has its own copy of the token, its own refresh logic, and its own session lifetime. When one remote refreshes the token, the others don't know. When the user logs out in one remote, the others remain authenticated. Rung 7 addresses this directly: the shell owns identity, provides the token through the mount contract, and remotes consume it as a read-only input — the same pattern as shell-mediated navigation, applied to identity instead of URL.

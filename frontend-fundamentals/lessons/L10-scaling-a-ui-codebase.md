# Scaling a UI Codebase

> **The core mental move**: every lesson below this one gave you a mental model for one layer of the frontend. This rung is about composing them into an architecture — a set of mutually reinforcing decisions about boundaries, state, data flow, design systems, and performance that holds up when the codebase grows from one engineer to many and from one quarter to several years.

**Tier:** Master  ·  **Lesson handle:** For a non-trivial app, write a one-page frontend architecture sketch: the rendering strategy and why; the state model (local / shared / server-cache / URL) and where each kind lives; the component/design-system boundary; and the team-ownership seams. Call out one place where two choices could conflict and how you reconciled them.

---

## Intuition

A frontend that works for one engineer over two weeks and a frontend that works for ten engineers over two years are not the same thing. The code itself — the DOM, the event loop, the render pipeline — obeys the same rules (Rungs 1–3). Declarative UI, state as truth, reconciliation — all still apply (Rungs 4–5). But the *architecture* — the layer of decisions about where things live, who owns what, and how the pieces connect — starts to matter enormously once more people are touching more of it.

The enemy at scale is **accidental coupling**: state living somewhere that forces unrelated components to re-render; data fetching scattered rather than centralized so the same request fires six times; a component so tangled with its siblings that you can't change one without breaking the other; a visual vocabulary so inconsistent that a new screen needs a hundred bespoke decisions instead of snapping to an existing system. Every one of these has a name from earlier rungs — they are coupling and cohesion problems (Rung 7), state-placement problems (Rung 4), server-state confusion (Rung 6), and performance-budget violations (Rung 8). Scaling is not a new set of ideas; it is the cost of *not applying* the earlier ideas consistently, surfacing gradually as the codebase grows.

The capstone skill is making the earlier models *compose*: choosing a state architecture that complements your component boundaries, a design system that keeps accessibility (Rung 9) a default rather than an afterthought, a module structure that lets teams work without colliding — and being able to sketch and defend those choices to engineers who disagree.

---

## What's Actually Happening

### Component and module boundaries as team contracts

At scale, a component boundary is not just a code organization choice — it is a *team contract*. The surface of a component (its props, its emitted events, its public API) is the interface two people, or two teams, agree across. Well-drawn boundaries let one team change the internals of a component without the other team noticing; poorly drawn ones mean no one can change anything without a coordination tax.

The discipline from Rung 7 scales up directly: one clear job per component, props as a stable contract, composition over configuration. At team scale, add one more dimension — *ownership*. Every component, every module, every feature slice should have a clear owner. Ownerless code becomes everyone's problem and no one's responsibility. Feature-based directory structure (grouping files by feature/domain rather than by type — all the `/components`, `/hooks`, `/utils` for `checkout` live under `features/checkout/`) enforces ownership implicitly: the seams between feature directories are the seams between teams.

### Where state should live — the four-quadrant model

Rung 4 introduced state as the single source of truth, and Rung 6 separated client state from server cache. At scale, the full model has four distinct kinds of state, each with the right home:

1. **Local component state** — a form's draft value, whether a tooltip is open, an animation toggle. It lives in the component that owns it, never leaks out (Rung 4's colocate at the lowest owner — Rung 7). Putting local state in a global store is the most common scale-time mistake: it creates artificial coupling, causes distant re-renders, and pollutes the global namespace with transient UI noise.

2. **Shared client state** — genuinely cross-cutting UI state: the current user's identity, the active theme, whether a sidebar is collapsed across the whole app. This warrants context or a store — but *only* this, and only after the sharing need is real, not anticipated.

3. **Server cache** — remote data that was fetched and is being held locally (Rung 6). This is not application state; it is a *local copy of a remote truth* that can go stale and must be invalidated. The library-level abstractions (React Query, SWR, RTK Query — or equivalent patterns) manage this correctly. Mixing server cache into a general-purpose global store treats remote data like local data and collapses all the loading/error/stale/refetch states into a flat object that can't express them.

4. **URL state** — current route, search filters, pagination cursor, active tab. This is state that should survive a page refresh and be shareable as a link. It belongs in the URL, not in a component or a store. Putting URL state in a store creates a second source of truth that constantly drifts from the address bar.

Architectural discipline is assigning each piece of state to exactly one of these quadrants and not drifting across them.

```mermaid
flowchart TD
    A["New piece of state"] --> B{"Is it a local copy<br/>of remote data?"}
    B -- Yes --> SC["Server cache<br/>(React Query / SWR)"]
    B -- No --> C{"Must it survive refresh<br/>and be shareable as a link?"}
    C -- Yes --> URL["URL state"]
    C -- No --> D{"Used by multiple<br/>unrelated components?"}
    D -- Yes --> Shared["Shared client state<br/>(context or store)"]
    D -- No --> Local["Local component state"]
```
*Each piece of state gets assigned to exactly one quadrant, not scattered across them.*

### Data-flow discipline at scale

Rung 6's lesson was that the async truth living on the server is different from local UI truth. At scale, data-flow discipline extends to how that truth moves through the component tree.

The risk is **gravity toward the global store**: when passing props gets annoying (drilling through four levels), engineers reach for a global store. This is the same reflex that Rung 7 warned against, and at scale it compounds — the store becomes a dumping ground, components start depending on distant state they shouldn't know about, and the data-flow graph becomes invisible. No tool tells you that `<ProductImage>` is reading the global cart state because someone wanted to avoid a prop.

The counter-discipline: colocate data fetching close to where it's used (server-cache queries at the feature level, not hoisted to the root), make data dependencies visible through props or typed context boundaries, and treat the global store as a small, intentional namespace — not a catch-all. A useful audit: if you deleted the global store tomorrow, which components would break that *shouldn't* have needed it? Those are coupling violations to fix.

### The design system as architectural leverage

A design system is not just a visual style guide. At scale it is a **performance, accessibility, and consistency multiplier**. A well-built design system encodes:

- **Accessibility by default** (Rung 9): the `<Button>` in the system already handles focus, keyboard operation, ARIA roles, and contrast. Engineers composing new screens get these for free without thinking about them. Without a system, every new screen re-invents (and often breaks) the platform contract.
- **Performance by default** (Rung 8): tokens, shared styles, and composition patterns that avoid layout-thrashing and heavy DOM trees are baked in rather than left to each author.
- **Consistency as a constraint**: the design system narrows the decision space. New screens are built from an existing vocabulary, so the combinatorial explosion of one-off decisions shrinks. This is the design-system's coupling/cohesion benefit: high cohesion within each primitive; low coupling between the system and the features using it (features receive a component's interface, not its implementation).

The critical architectural decision is where the design-system boundary sits. System components should be framework-agnostic in spirit — independent of any particular feature's data, themeable but not tightly bound to one product's opinion — so they can be reused across features and, eventually, across products. Feature components that *use* the system are free to be opinionated about their domain; system components cannot be.

### Avoiding prop drilling and premature over-abstraction

These are the two failure modes at opposite ends of the same spectrum.

**Prop drilling** — threading a piece of state through five layers of intermediaries that don't use it — couples those intermediaries to data they shouldn't know about, making every refactor cost more (Rung 7). The fix is lifting state to the right owner, using context for genuinely shared values, or restructuring the component tree so the consumer and the producer are closer.

**Premature over-abstraction** — building a generic, configurable, twelve-prop system before you have two concrete use cases — produces the wrong abstraction. Abstractions extracted too early optimized for a set of variations that didn't turn out to be the real ones, and now you're locked into the wrong shape. The rule: duplicate once, extract on the third case, once the right boundary is visible. This is the frontend application of YAGNI, and it is especially important for component primitives in the design system: add to the system what has proven common, not what might someday be needed.

```mermaid
flowchart TD
    Start["State needs to reach a distant component"] --> Q1{"Passing through layers<br/>that don't use it?"}
    Q1 -- Yes --> PD["Prop drilling<br/>(couples intermediaries to data they don't need)"]
    PD --> Fix1["Fix, lift state to the right owner<br/>or use context"]
    Q1 -- No --> Q2{"Building a generic,<br/>configurable component<br/>before two real use cases exist?"}
    Q2 -- Yes --> OA["Premature over-abstraction<br/>(wrong shape, locked in early)"]
    OA --> Fix2["Fix, duplicate once,<br/>extract on the third case"]
```
*Two failure modes at opposite ends of the same spectrum, with different fixes.*

### Feature-based structure

At scale, directory structure is architecture. The type-based structure that feels natural in small projects (`/components`, `/hooks`, `/utils`, `/services`) breaks down when ten engineers are adding files: everything related to `checkout` is scattered across four top-level directories, making it hard to see what the feature owns, hard to delete it cleanly, and impossible to assign to a team.

Feature-based structure (`/features/checkout/`, `/features/product-listing/`, etc.) groups by *what a file does for the user*, not *what type of construct it is*. Each feature owns its components, its hooks, its local state, and its API queries. Cross-feature shared code lives in `/shared/` or the design system. The public API of each feature is intentional — features should not reach into other features' internals. This is the module-system version of Rung 7's component boundaries, scaled to the directory level.

### Performance budgets as a team contract

Rung 8 distinguished actual performance (measurable work: bytes, renders, main-thread blocking) from perceived performance (how fast it feels). At team scale, performance must become a *contract*, not an individual effort.

A performance budget — agreed limits on bundle size, LCP, INP, total blocking time — turns performance from \"we should care about this\" into a build-time gate that stops regressions before they ship. This is the team-scale consequence of Rung 8's measurement discipline: individual engineers making locally-optimal decisions can still accumulate globally-catastrophic bundle bloat or render costs if there is no system-level enforcement. A budget enforced in CI means a large dependency import fails the build; a render-performance regression surfaces in review before it reaches production.

The team contract dimension: performance budgets must be *agreed*, not unilaterally imposed, because they create constraints on product decisions (a feature that requires a large library costs something real). Making that cost visible and negotiated is an engineering leadership skill, not just a technical one.

### Accessibility as a non-negotiable default

Rung 9 established that accessibility is about honoring the platform contract: using the right elements, preserving keyboard operability and focus management, conveying state through semantics. At scale, this is enforced architecturally, not individually.

If accessibility is left to each engineer on each screen, the contract gets broken constantly — not from malice but from pressure and invisibility. The design system is the first enforcement layer: system components that are already accessible mean engineers can't accidentally break the contract when they use them correctly. Automated linting (axe-core in CI, eslint-plugin-jsx-a11y) is the second layer: it catches the most common violations before review. Manual testing with a keyboard and a screen reader is the third: it catches the violations automation misses. At team scale, accessibility is a *system property*, not a per-feature checklist — and it is the capstone of Rung 9's lesson that doing it well makes you a more precise engineer, because it demands that you articulate what a component *is* and what it *does*, not just how it looks.

---

## The Workflow (copy this)

To architect or audit a UI codebase at scale:

**Step 1: Map the state.** For every meaningful piece of state in the app, assign it to one quadrant: local component, shared client, server cache, or URL. Anything assigned to the wrong quadrant is a candidate fix.

**Step 2: Draw the ownership seams.** For each feature domain, name its owner (team or individual). Confirm that the feature's files are co-located and that its public API is intentional — other features should depend on its interface, not its internals.

**Step 3: Audit the design-system boundary.** List what's in the system vs. what's feature-specific. System components should have no feature dependencies. Feature components should reach for system primitives, not re-implement them.

**Step 4: Identify data-flow violations.** Find any global-store reads that could be local state or server cache. Find prop-drilling chains longer than two hops that could be resolved with context or tree restructuring. Name the coupling each creates.

**Step 5: Check the performance budget.** Is there an enforced budget? If not, run a Lighthouse/Web Vitals audit and name the largest regressions against target numbers. Assign owners and CI gates.

**Step 6: Confirm accessibility defaults.** Are system components accessible by construction? Is axe-core or equivalent running in CI? Pick one custom control and verify it satisfies the platform contract (keyboard, ARIA, screen reader) from Rung 9.

---

## Produce the Artifact

The artifact is a **one-page frontend architecture sketch** for a non-trivial app. Worked example: an e-commerce app with product listing, cart, checkout, and user account.

**Rendering strategy:** Product listing and product detail pages are statically generated at build time (high SEO value, stable data, cheapest to serve). The cart, checkout, and account pages are client-rendered (session-specific, not SEO targets, need instant interactivity). A CDN serves the static pages; the client bundles hydrate where needed. The conflict: product detail pages that show real-time inventory need a revalidation strategy (ISR or a client-side stale-while-revalidate fetch) — the static rendering choice creates a freshness tradeoff, and the reconciliation is an explicit 60-second ISR window plus a client-side \"low stock\" badge that fetches on hydration.

**State model:**
- *Local:* form drafts in checkout, tooltip open/closed, quantity spinner in cart — each lives at its component, never leaves.
- *Shared client:* current user identity, cart item count badge (UI projection of the cart) — context, because it's read by the nav, the cart page, and checkout without a common direct ancestor.
- *Server cache:* product catalog data, user order history, current cart (the authoritative server cart) — all managed via a query library (React Query / SWR pattern), with explicit stale times and invalidation triggers (adding an item invalidates the cart query).
- *URL:* search filters, pagination cursor, active category — all in query params so a filtered search is linkable and bookmark-able.

**Component/design-system boundary:** A shared `@acme/ui` package owns `Button`, `Input`, `Dialog`, `Badge`, `Skeleton` — all accessible by construction, all framework-agnostic in their prop API. Feature components (`<ProductCard>`, `<CartLineItem>`, `<CheckoutForm>`) consume the system and compose domain logic on top. The design system has no imports from feature code; feature code imports freely from the system.

**Team-ownership seams:** Three product teams map to three feature directories: `features/catalog/` (search + PDP), `features/cart-checkout/`, `features/account/`. Shared infrastructure lives in `shared/` and `packages/ui/`. Inter-team dependencies go through documented interfaces — `catalog` exports a `<ProductCard>` that `cart` can use, but `cart` cannot import from `catalog`'s internals.

**The conflict and reconciliation:** The cart's shared client state (item count for the badge) and the server-cache cart (the authoritative list of items) are related but distinct. Storing the full cart in context (to avoid a fetch in the nav for the badge) would merge server cache into shared client state — the quadrant violation from the state model. The reconciliation: the nav badge reads from the server-cache query directly (React Query makes this a lightweight subscriber, not a new fetch), so the count is always the server truth, and no context is needed. One decision, made explicitly, preventing a common drift.

```mermaid
sequenceDiagram
    participant Nav as Nav badge
    participant RQ as Server-cache query
    participant Server
    participant Cart as Cart page

    Cart->>RQ: subscribe to cart query
    Nav->>RQ: subscribe to same cart query
    RQ->>Server: fetch cart, once
    Server-->>RQ: cart items
    RQ-->>Cart: cart data
    RQ-->>Nav: cart data, same source
    Note over Nav,Cart: Both read one server-cache subscription, no duplicate context needed
```
*Rejected option: mirror the cart into context for the badge, that would duplicate the server cache as shared client state.*

---

## Pitfalls

### Pitfall 1: Everything in the global store

Reaching for global state by default (to avoid prop drilling) couples distant components, causes unnecessary re-renders, and collapses the four state quadrants into one. Fix: assign each piece of state to its correct quadrant; globalize only genuinely cross-cutting client state.

### Pitfall 2: Server cache treated as application state

Storing fetched data in a general-purpose store loses loading, error, stale, and refetch semantics. The data becomes a flat object that can't express its own freshness. Fix: use a server-state library or pattern (React Query, SWR) for all remote data; keep it out of the general store.

### Pitfall 3: Type-based directory structure at team scale

`/components`, `/hooks`, `/utils` at the root scatters feature code and makes ownership invisible. Fix: feature-based structure with explicit public APIs between features.

### Pitfall 4: Design system as a visual-only concern

A system that doesn't encode accessibility and performance defaults forces every engineer to re-implement (and often break) those concerns on every screen. Fix: accessibility and performance are first-class citizens of system components, not optional audits.

### Pitfall 5: Premature abstraction in the design system

Adding a system component before two real use cases exist usually produces the wrong abstraction. Fix: duplicate once, extract on the third case when the shape is clear (Rung 7's composition-over-configuration discipline applies to the system itself).

### Pitfall 6: Performance budgets as aspirational, not enforced

A documented budget that doesn't fail CI is a suggestion. Regressions accumulate silently. Fix: enforce budgets as build gates; make the cost of a large dependency import visible at PR time.

### Pitfall 7: Accessibility as a late audit

A screen-reader audit done at ship time finds breakage in every custom control. Fix: system components encode the platform contract (Rung 9) by default; automated linting catches common violations in CI; the cost of fixing is near-zero when the right element was used from the start.

---

## Terms Used

- **Feature-based structure** — organizing files by product domain rather than construct type; makes ownership explicit.
- **State quadrants** — the four distinct homes for state: local component, shared client, server cache, URL. Each has a different lifecycle and the right mechanism.
- **Server cache** — a local, potentially-stale copy of remote truth; distinct from client state and managed with explicit loading/error/stale/invalidation semantics (Rung 6).
- **Design system** — a governed library of primitives encoding the application's visual, accessibility, and performance contracts.
- **Performance budget** — agreed, CI-enforced limits on measurable performance metrics (bundle size, LCP, INP, TBT) (Rung 8).
- **Prop drilling** — threading state through intermediate components that don't use it; a coupling smell resolved by restructuring, not by globalizing (Rung 7).
- **Ownership seam** — the boundary between feature directories (and teams); dependencies should cross seams only via intentional, documented interfaces.
- **Platform contract** — the built-in accessibility semantics of native elements; the thing a design system honors by construction (Rung 9).
- **Over-abstraction** — an extracted primitive built before the real use cases are known; usually the wrong shape, and costly to change.

---

## Going Deeper

**What to read next:**

- Dan Abramov and the Redux team, \"You Might Not Need Redux\" — the clearest statement of why reaching for global state prematurely is harmful; still definitive a decade on.
- Tanner Linsley's React Query docs, \"Practical React Query\" series by Dominik Dorfmeister — the canonical treatment of server state as a distinct category with its own semantics.
- Addy Osmani, *Learning Patterns* (patterns.dev) — framework-agnostic coverage of component patterns, state management patterns, and rendering strategies with tradeoff analysis.
- Brad Frost, *Atomic Design* — the conceptual grounding for design-system hierarchy; pairs with the \"component/design-system boundary\" section above.
- WCAG 2.2 and the ARIA Authoring Practices Guide — the authoritative reference for what the platform contract actually requires (Rung 9 at scale).

**Practice:**

Pick a real codebase you work in. Run the six-step workflow: map every piece of state to a quadrant, name the owner of each feature directory, find one global-store read that could be local or server cache, check whether the design system components are accessible by default, and look up the last Lighthouse score. You will find at least one violation in each category in most production codebases. That is normal — the point is to name them and prioritize the fix, not to achieve a perfect architecture before shipping.

**Bridge: this is the top rung**

The ladder ends here, but the learning doesn't. Rungs 1–9 gave you the machinery (DOM, pipeline, event loop), the mental model (state as truth, declarative UI, server state, component design), and the platform contract (performance, accessibility). This rung taught you to compose those models into a defensible architecture. What comes next is *judgment* — the accumulated feel for which tradeoff matters in this codebase, for this team, at this scale. That judgment is built by doing: sketching architectures, making the wrong call, noticing why it hurt, and correcting. The models are your vocabulary; production is the practice.

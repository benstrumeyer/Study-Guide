# L07 — Sharing State and Auth Across Remotes

> **One owner for identity, minimal sharing for everything else**: default to not sharing mutable state; for auth, exactly one party owns identity via shell token, root-domain cookie, or SSO, with an explicit refresh strategy and named failure modes.

**Tier:** Advanced  ·  **Lesson handle:** A state-and-auth architecture document for a multi-remote product — listing which state (if any) is shared and by which mechanism, plus a chosen auth model with its refresh strategy and enumerated failure modes.

---

## Intuition

Picture a house with four roommates. Each person has their own bedroom — their own toothbrush, their own shampoo, their own mess. Nobody wants to share a toothbrush. Nobody should have to negotiate whose turn it is to use the shampoo mid-shower. The stuff that lives in individual rooms stays in individual rooms. That is the right default.

But the front door is different. The house has one lock, one key system, and one person who is responsible for making copies when someone moves in and revoking them when someone moves out. If each roommate installed their own deadbolt on the front door, the door would soon become a security absurdity — four locks, four incompatible key shapes, no clear authority for who can let in a guest. Worse, if one lock gets changed and the others don't, half the house is suddenly locked out.

In a micro-frontend architecture, your remotes are the bedrooms. The state inside each remote — the shopping cart contents, the draft message, the local filter selections — belongs to that remote. Other remotes have no business reaching into it. But auth is the front door. Every remote that serves a logged-in user eventually needs to prove who that user is. And if each remote manages its own proof, you end up with four deadbolts, four diverging session states, and an inevitable night where one remote thinks you're logged in while another has already kicked you out.

The roommate-house framing carries the entire lesson:

- **Toothbrush rule:** Don't share what is genuinely private to one room (one remote). Cross-remote mutable state is a distributed monolith waiting to happen.
- **Front-door rule:** Auth is shared infrastructure. Pick one authority, one mechanism, one refresh owner. Everyone else trusts it.
- **Locksmith rule:** Whoever manages the locks also manages the change process. The auth contract is the most coordination-expensive piece of your whole architecture to change later — so design it to be stable up front.

Keep these three rules in the back of your mind as we work through the mechanics.

---

## What's Actually Happening

### The default: mutable shared state is how distributed monoliths are born

When teams first migrate from a monolith to micro-frontends, the temptation is to preserve the global Redux store (or Zustand store, or Pinia store, or whatever the monolith used) and simply expose it to all the remotes. It feels safe because it is familiar. It is not safe.

A global shared store is a shared mutable data structure. In a monolith, that is fine — the whole codebase is deployed atomically, so a breaking change to the store shape is caught at build time and deployed all at once. In a micro-frontend system, each remote has its own deploy cadence. Remote A ships on Monday and changes the cart item shape in the store. Remote B hasn't been updated yet and still expects the old shape. Now you have a runtime type mismatch, and neither team can deploy independently without coordinating with the other. That is the textbook definition of a distributed monolith: you took on all the operational overhead of independent deployments and kept all the coordination overhead of a shared codebase. You got the worst of both worlds.

The coupling introduced by shared mutable state is called **data-coupling** in its benign form and **change-coupling** in its harmful form. Change-coupling is when a change to one remote forces a simultaneous change in another. A shared store almost always introduces change-coupling, because the store shape is now a de facto published API that all remotes depend on but none owns exclusively.

**The default rule is this:** if state changes, and more than one remote can observe and react to that change, you need to justify very carefully why it has to be shared at all. Most of the time, after examining the need honestly, you will find that the state can live in the remote that actually owns the domain, and other remotes only need a notification or a URL parameter — not the full state object.

### When sharing is genuinely required: climbing the coupling ladder

Sometimes sharing is real. A user profile that every remote needs to display a name. A feature-flag set that gates behavior across multiple remotes. A shopping cart count that a header remote (owned by a platform team) needs to display even though the cart detail is owned by a separate commerce remote. These cases exist. The question is not whether to share, but how — at the lowest coupling level that actually works.

Think of this as a ladder where every rung is more coupled than the one below. Climb only as high as necessary.

**Rung 1 — URL and browser storage as coordination channels.**
The URL is the most decoupled coordination mechanism available. If a filter state or a selected item ID can live in the URL, it lives in the URL. Every remote reads from and writes to the URL through the shell's routing surface. No direct dependency between remotes. Browser storage (sessionStorage, localStorage) is similar — it's a shared key-value space all origins on the same domain can read — but it comes with serious caveats (no reactivity, security risks, and cross-origin pitfalls discussed later). Prefer URL over storage wherever possible.

**Rung 2 — Published event bus (publish/subscribe).**
The shell publishes a named event bus as part of the shell-remote contract. Remotes publish events when interesting things happen (e.g., `cart:item-added`), and other remotes subscribe. The coupling here is to the event schema, not to the sender's internals. A remote that fires a `user:profile-updated` event doesn't know or care who is listening. This is genuinely loose coupling. The failure mode is that events are fire-and-forget: if a subscriber misses an event (because it wasn't mounted yet), it misses the update. For eventually-consistent notifications, a pub/sub event bus is excellent. For state that a late-arriving remote needs to catch up on, it is insufficient on its own.

**Rung 3 — Shell-owned store exposed through the contract.**
The shell owns a store (a signal, a reactive atom, a small Zustand-style slice) and exposes read/write access to it through the mount/unmount contract it passes to each remote as a prop or context. The shell is the single owner of this store. Remotes don't manage it; they consume and react to it. The coupling is now to the store shape — if the shell changes the shape, every remote using that store needs to update. This is meaningful coupling, and it should be reserved for state that is truly global to the product, not just convenient to share.

**Why this ladder matters:** the decision to climb a rung is irreversible in practice. You can always add a second event type to an event bus without breaking consumers. You cannot easily remove a field from a shared store shape once three remotes depend on it. Climb deliberately, and document which rung you chose and why — that documentation becomes the first line of defense when a future engineer wants to "just add one more field."

### The pivot: auth is the one piece of shared state you almost always need

Auth is not optional shared state. In a product where users log in, identity propagates everywhere. The commerce remote needs to know who is adding to the cart. The profile remote needs to know who to display. The notification remote needs to know whose notifications to fetch. Auth is the one legitimate, universal shared dependency.

The rule is strict: **exactly one party owns identity.** Not one party per remote. One party, period. This owner is responsible for obtaining credentials, refreshing them before they expire, and making them available to remotes in a consistent form. Remotes consume identity. They never acquire it independently.

There are three primary patterns for how this ownership is expressed. Each suits a different architectural shape.

### Pattern 1 — Shell-owned token

The shell application handles the entire authentication flow: redirecting to the identity provider, receiving the callback, obtaining the token (usually a JWT or an opaque token), and storing it in memory (not in localStorage — more on why in the Pitfalls section). The shell then passes the token to each remote as part of the shell-remote contract — typically as a prop on mount, or through a reactive getter so remotes can subscribe to token changes.

The shell also owns the refresh loop. When the token is within a configurable window of its expiry, the shell silently refreshes it and re-passes the new token to all mounted remotes. Remotes do not know this happened. They simply observe a new token through the same contract channel.

```json
{
  "sub": "usr_8f2c1a",
  "roles": ["customer"],
  "tenantId": "acme-retail",
  "exp": 1731022800,
  "iat": 1731021900
}
```

```js
// shell exposes a getter, not a stored value, so remotes always read the latest token
export function getAuthToken() {
  return currentToken // reassigned in place by the shell's refresh loop
}
```

This pattern is strongest when:
- The shell is a real, persistent application (not a thin edge-composed wrapper that is built and discarded per request).
- All remotes live inside the same host application lifecycle.
- You have a single identity provider for the whole product.

The weakness is that the shell becomes a coordination point. If the shell's auth state becomes unavailable (shell reload, shell error), all remotes lose their identity context until the shell recovers.

### Pattern 2 — Root-domain cookie

When all your remotes are served under the same parent domain (e.g., `app.example.com`, `shop.example.com`, `profile.example.com`), you can scope the session cookie to `.example.com`. Every subdomain will receive and send that cookie on every request, automatically. No remote needs to manage token passing. The server validates the session server-side, and the client-side remotes don't store or refresh anything.

This is the simplest pattern when it fits. The auth server sets the cookie with `Domain=.example.com`, `Secure`, `HttpOnly`, and `SameSite=Lax` (or `Strict`). Remotes make requests to their own backend APIs; the browser attaches the cookie automatically.

The `HttpOnly` flag is important: it means JavaScript cannot read the cookie at all. This blocks a whole class of XSS-based session theft. It also means your remotes genuinely cannot see the token — they just make authenticated API calls and the backend knows who they are.

The pattern breaks when:
- Remotes live on different registrable domains (e.g., a third-party embed or a separately acquired product).
- You need the client-side remote code to inspect the token claims (e.g., to gate a UI element by role without a round-trip).
- The product has cross-origin composition — iframes or Module Federation remotes served from a different domain.

Cross-origin cookie pitfalls are real: `SameSite=Strict` will block cookies on cross-site navigations, and `SameSite=None` requires `Secure` and opens CSRF surface. Treat cross-origin cookie sharing with caution.

### Pattern 3 — SSO and identity federation

When your micro-frontends are genuinely independently deployed on different domains — possibly built by separate teams with separate infrastructure — a shared cookie isn't an option. The correct answer is to federate identity: all parties trust a common identity issuer.

The broad shape is that when a user accesses any of the participating remotes for the first time without a valid session, they are redirected to a central identity provider. The identity provider authenticates the user, and then issues tokens that each participating system can validate independently, without calling back to the provider on every request (because the token is cryptographically signed and verifiable). This is the qualitative shape of OIDC-style federation.

What makes this suitable for micro-frontends across domains is that the "trust the same issuer" contract is about validation, not about shared runtime state. Remote A and Remote B don't communicate about identity. They each validate the token they hold against the issuer's public keys. The shared dependency is the identity provider, which is a stable, purpose-built system designed to be shared.

The federation approach is most appropriate when:
- Remotes live on genuinely separate domains and can't use shared cookies.
- The organization is large enough that different teams manage their own deployment pipelines independently, including auth.
- You are assembling a product from previously separate products (merger, acquisition, platform expansion) and need a bridge identity layer.

The weakness of federation is operational complexity: you now have an identity provider to operate, key rotation to manage, and token lifetimes to tune. For a single-org product on a shared domain, this is almost certainly overkill.

### The consistency hazard of independent deploys

Here is a quiet irony at the heart of micro-frontend architecture: the entire purpose of the pattern is to reduce coordination between teams. But auth is a coordination point you cannot escape. And auth contracts are expensive to change.

If the shell changes the shape of the token object it passes to remotes (say, adding a required `tenantId` claim), every remote that reads that token needs to be updated before or immediately after the shell deploys. That is a coordination event in a system whose whole job is to avoid coordination events.

The mitigation is to treat the auth contract with the same rigor you treat any other published API in the system. Version it. Build in forward-compatibility from the start (consumers should ignore unknown fields and not break if optional fields are absent). Minimize what is in the token payload on the client side — the token's job is to prove identity to APIs, not to carry application state. The leaner the contract, the fewer coordination events you'll face when it needs to change.

Additionally, token expiry and refresh create a temporal consistency problem. If the shell is refreshing the token and passing it to mounted remotes, there is a window between when the shell has the new token and when each remote has received it. During that window, a remote that makes an API call may be using a stale token. For most token lifetimes (tokens that are valid for tens of minutes), this window is negligible. For very short-lived tokens or high-security contexts, you may need the remotes to use a getter that always calls back to the shell for the current token, rather than storing a reference to the last token they received.

### Named failure modes

A good architecture doc names what can go wrong, not just what is supposed to go right. These are the failure modes specific to cross-remote auth and state:

**Token duplication across remotes.** Each remote independently manages its own token: its own login flow, its own storage, its own refresh timer. The user appears to be logged in everywhere, but each remote has a separately acquired token. Now when the user changes their password or logs out from one remote, the other remotes' tokens are still valid. The user thinks they've logged out; they haven't. The mitigations are clear: one owner, always.

**Inconsistent refresh.** The shell refreshes the token, but one remote is in the middle of a long-running operation and has cached the token reference locally. The shell's refreshed token is now Token B; the remote's cached reference is still Token A. The remote's API call fails with a 401. The remote retries and shows an error. From the user's perspective, the app is broken, and they don't understand why. The mitigation is to pass tokens by getter (a function the remote calls to get the current token) rather than by value (a string the remote stores).

**A remote silently reading another remote's storage.** Remote A stores something in `localStorage.setItem('user-preferences', ...)`. Remote B, running on the same domain, reads `localStorage.getItem('user-preferences')` because it's convenient. This is both an architectural bug and a potential security hole. It's an architectural bug because now Remote B has an undocumented, unversioned dependency on Remote A's private storage layout. Remote A changes the format; Remote B silently reads garbage. It's a security hole because if Remote A stores anything sensitive (even partially) and Remote B (or a compromised Remote B) reads it, data has leaked across a team boundary. The mitigation: prefix storage keys by owning remote, treat cross-remote storage reads as a contract violation, and never put sensitive material in browser storage.

**Cross-origin cookie pitfalls.** Cookies scoped to a root domain work beautifully when all remotes are on subdomains. They break in surprising ways when any remote is cross-origin. `SameSite=Lax` is the modern default and will block cookies on cross-origin subresource requests. `SameSite=None` requires `Secure` and opens CSRF risk. The mitigation is to know your composition topology before committing to cookie-based auth — if any remote is on a different registrable domain, root-domain cookies are not your mechanism.

**Treating the auth contract as casually changeable.** The auth contract — the shape of the token, the mechanism for passing it, the behavior on expiry — is the most coordination-expensive contract in the system. Changing it requires synchronized deploys across all remotes. Teams sometimes treat it as an implementation detail rather than a published API and make breaking changes unannounced. The mitigation is to write the auth contract down explicitly, version it like any other published API, and establish a deprecation window (even an informal one) before making breaking changes.

### Security framing: least privilege across remotes

The micro-frontend boundary is not a security boundary in the way that a server-to-server boundary is. All remotes run in the same browser context (when iframe isolation is not used), which means they share the same origin, the same DOM, and potentially the same JavaScript global scope. A compromised or buggy remote can in principle access anything another remote has put in the shared scope.

This has several practical implications:

- **Tokens in memory, not in storage.** A token stored in `localStorage` or `sessionStorage` is accessible to any JavaScript running on the same origin, including a compromised remote. A token held only in module-scope memory inside the shell is only accessible to code that has a reference to the shell's token provider. This is not perfect isolation, but it raises the bar significantly.
- **Least privilege by role.** The token passed to a remote should carry only the claims that remote needs. A display-only remote that shows the user's name and avatar has no need for a token scoped to write operations. In practice, most systems issue one token with all claims, and this is often fine — but at the architectural level, be conscious that the token's blast radius is the sum of all claims it carries.
- **Blast radius of a compromised remote.** If a remote is compromised (via XSS, supply-chain attack on a dependency, or a malicious deploy), it runs in the same browser context and can potentially access anything another remote has exposed in the shared scope. This is the price of same-origin composition. The mitigations are the standard web security fundamentals (CSP, Subresource Integrity, not leaking sensitive data into the DOM or global scope) rather than MFE-specific techniques. But the MFE architecture should not make the blast radius larger than it already is — hence: don't put tokens in browser storage, don't expose the full token store to all remotes if you can avoid it, and don't put sensitive data in pub/sub events that all remotes can subscribe to.
- **Not trusting a remote to police another remote's data.** The shell mediates access. If Remote A should not be able to read Remote B's private data, the answer is not to rely on Remote A being well-behaved. It is to not expose Remote B's data at all through the shared contract. This is the least-privilege principle applied at the integration seam.

---

## The Workflow (copy this)

Use this six-step process when designing or auditing the state-and-auth architecture for a multi-remote product. It produces the lesson's artifact directly.

**Step 1 — Inventory candidate shared state.**
List every piece of state in your product that more than one remote currently reads or writes, or that a team has proposed sharing. Do this in a table: state name, current owner (if any), what reads it, what writes it, and why it was proposed as shared.

**Step 2 — Default each item to not-shared.**
For every item on the list, ask: can the remote that owns this domain serve it to others via an API call, a URL parameter, or a one-time event notification? If yes, keep it private. Strike it from the shared-state list. Be ruthless. Most items will be struck.

**Step 3 — For the remainder, pick the least-coupled mechanism.**
For each item that genuinely must be shared, assign it to the lowest coupling rung that works:
- Does it only need to survive a navigation event? → URL parameter.
- Does it need to survive a page reload but is not sensitive? → localStorage with prefixed keys and a documented schema.
- Does it need to notify other remotes reactively but the listener doesn't need history? → published event bus, named event type, documented event payload.
- Does it need to be reactive and retrievable by late-arriving remotes? → shell-owned store exposed through the contract.

Document your rung assignment and your reasoning. "We chose the event bus because the profile remote only needs to react to profile-updated events, not replay history" is the right level of detail.

**Step 4 — Choose the auth owner and model.**
Answer three questions:
1. Where are the remotes deployed? Same domain, same registrable domain, or different domains?
2. Is there an existing identity provider, or does one need to be built?
3. Which application has a stable, always-running lifecycle — the shell, a server, or a federated IdP?

Based on the answers, choose one of: shell-owned token, root-domain cookie, or SSO/federation. Document the choice and the reason the other two were ruled out.

**Step 5 — Define refresh and expiry handling.**
For your chosen auth model, specify:
- Who initiates the refresh (the shell, the server, the identity provider's SDK)?
- How are remotes notified of a new token (prop update, getter, cookie refresh is automatic)?
- What happens when refresh fails (network down, session truly expired)? Does the shell redirect to login? Does it show an error state? What do mounted remotes see in the interim?
- What is the token's effective lifetime from the user's perspective? (This is a UX decision as much as a security one.)

**Step 6 — Enumerate failure modes and mitigations.**
For each failure mode in the named-failure-modes list above that applies to your chosen setup, write one sentence describing how your design mitigates it (or, if it doesn't, note the accepted risk). This section of the artifact is what makes it a useful operations document, not just a design document.

---

## Produce the Artifact

Your deliverable from this lesson is a state-and-auth architecture document. Here is a template. Fill every section.

```markdown
# State and Auth Architecture — [Product Name]

## Shared State Inventory

| State | Owner Remote | Consumers | Mechanism | Rung | Rationale |
|---|---|---|---|---|---|
| user profile display name | shell | header, profile, notifications | shell-owned store via contract | 3 | All remotes need to display the name reactively; it changes rarely; shell already owns auth |
| cart item count | commerce | header | event bus — `cart:count-updated` | 2 | Header only needs reactive count; doesn't need cart detail; avoids coupling to commerce internals |
| active filters | search | (none — private) | n/a — private state | n/a | Filters are only read by search remote; no other remote acts on them |
| ... | | | | | |

**Default rule applied:** [List any state that was considered and rejected from sharing, and why.]

## Auth Model

**Chosen pattern:** [Shell-owned token / Root-domain cookie / SSO/Federation]

**Reason this pattern fits:**
[2-3 sentences. Reference the deployment topology and the identity provider situation.]

**Why the other patterns were ruled out:**
- Shell-owned token: [reason, or "chosen"]
- Root-domain cookie: [reason, or "chosen"]
- SSO/federation: [reason, or "chosen"]

## Token / Session Specification

**Token format:** [JWT / opaque / cookie — and whether client-side code inspects claims or treats it as opaque]

**Token lifetime:** [Qualitative — short-lived with refresh / session-scoped / long-lived]

**Passed to remotes via:** [Prop on mount / reactive getter / browser cookie (automatic)]

**Claims exposed to remotes:** [List the fields remotes can read, or "opaque — remotes don't inspect claims"]

## Refresh Strategy

**Refresh owner:** [Shell / server-side / identity provider SDK]

**Refresh trigger:** [Time-based (window before expiry) / server-returned 401 / both]

**Remote notification on refresh:** [Prop update / getter (always fresh) / automatic via cookie]

**Refresh failure behavior:** [Shell redirects to login / shell shows global error banner / remotes show local error state]

## Failure Mode Register

| Failure Mode | Applies? | Mitigation |
|---|---|---|
| Token duplication across remotes | Yes/No | [How your design prevents independent auth flows] |
| Inconsistent refresh (stale token in remote) | Yes/No | [Getter vs value, or N/A for cookie pattern] |
| Remote reading another remote's storage | Yes/No | [Prefixed keys / policy / not applicable] |
| Cross-origin cookie pitfalls | Yes/No | [All remotes same registrable domain / N/A / accepted risk with rationale] |
| Auth contract changed without coordination | Yes/No | [Versioning policy / deprecation window / named owner] |
| Sensitive data in pub/sub events | Yes/No | [Event payloads reviewed / no sensitive data in bus] |

## Auth Contract Version

**Current version:** v1

**Breaking change policy:** [One sentence — e.g., "Breaking changes require a two-sprint deprecation window with the old and new contract supported simultaneously."]

**Owner:** [Team name]
```

---

## Pitfalls

**Pitfall 1: Sharing a global mutable store by default.**
The tell: the onboarding doc for new remotes says "import from `@app/store` to access global state." No further guidance. Every remote uses the store for whatever is convenient.
Fix: remove the default access path. Require any new use of the shared store to go through an explicit architectural decision documented in the state inventory. Make sharing opt-in, not opt-out. The friction is the feature — it forces the conversation about whether the state really needs to be shared.

**Pitfall 2: Each remote managing its own token.**
The tell: the commerce remote has its own `useAuth` hook that calls the identity provider's token endpoint. So does the profile remote. So does the notifications remote. When you search the codebase for "refresh token" there are four separate implementations.
Fix: centralize token acquisition in the shell (or in a shared auth library that is treated as owned by the shell team). Remotes receive a token or a token getter through the mount contract. They never call an auth endpoint themselves. If a remote needs a different scope, the shell handles scope elevation — the remote requests it through a contract method, not by running its own auth flow.

**Pitfall 3: Inconsistent refresh causing spurious 401s.**
The tell: users intermittently see "session expired" errors from one part of the product while other parts still work normally. The bug is not reproducible on demand.
Fix: switch from passing the token as a value (a string the remote stores and reuses) to passing it as a getter (a function the remote calls to get the current token immediately before each API call). The getter always returns the latest token the shell has. The window between shell-has-new-token and remote-has-new-token collapses to the cost of a function call.

**Pitfall 4: A remote reading another remote's storage.**
The tell: a code review comment says "we can just read `localStorage.getItem('commerce-cart')` — commerce already stores it there." The implementation ships. Six months later, the commerce team renames the key for an unrelated reason, and the dependent remote silently starts reading `null`.
Fix: treat cross-remote storage access as a contract violation. If commerce's cart count needs to be visible elsewhere, expose it through an event or a contract prop, not through an undocumented storage key. Establish a naming convention (`<remote-id>:<key>`) and a policy: only the owning remote reads or writes its own keys.

**Pitfall 5: Assuming cookies work across origins.**
The tell: the architecture doc says "we use root-domain cookies" and the team has confirmed they work in the test environment. Then a new remote is added on a separately acquired domain, and it can't authenticate. Alternatively, the mobile web view is served from a different domain and cookie attachment silently fails.
Fix: audit the full deployment topology before committing to cookie-based auth. List every origin that will run a remote. Verify that every origin is a subdomain of the same registrable domain. Document the topology constraint explicitly — future engineers adding a new remote need to know that adding a cross-origin remote requires revisiting the auth model.

**Pitfall 6: Treating the auth contract as casually changeable.**
The tell: a backend engineer adds a new required claim to the token (e.g., `organizationId`) because the API needs it. The shell is updated to include it. Three remotes that were reading the token shape break in production on the next deploy cycle, because they expected a different shape and didn't get a deprecation notice.
Fix: write the auth contract down and version it. Designate an owner team. Any change to the token shape, the refresh mechanism, or the expiry policy goes through the same change-management process as any other published API. In practice, this means a ticket, a communication to consuming teams, and a window where both old and new shapes are supported if the change is breaking. This is inconvenient. It is far less inconvenient than a production incident across three remotes.

---

## Terms Used

- **Shared state:** State that is read or written by more than one remote. The existence of shared state is not inherently wrong, but it must be deliberate and minimized.
- **Shell-owned store:** A reactive store managed exclusively by the shell, exposed to remotes through the mount contract. The shell is the single writer; remotes are readers and can request writes through contract methods.
- **Shell-owned token:** An auth token acquired and stored by the shell, passed to remotes via a contract prop or getter. The shell owns the refresh lifecycle.
- **Token:** A credential (commonly a signed JWT or an opaque string) that a client presents to a server to prove identity or authorization. Its useful lifetime is bounded by an expiry time.
- **Token duplication:** The anti-pattern where multiple remotes each independently acquire and manage their own tokens for the same identity, leading to inconsistent session state.
- **Token refresh:** The process of obtaining a new, valid token before the current one expires. In a shell-owned token model, the shell is the sole initiator of refresh.
- **Root-domain cookie:** A browser cookie scoped to the parent domain (e.g., `.example.com`) so that every subdomain automatically sends and receives it. Effective for same-domain MFE composition; breaks for cross-origin remotes.
- **SSO (Single Sign-On):** An authentication pattern where a user authenticates once with a central identity provider and that authentication is recognized by multiple independent applications or remotes.
- **Identity federation:** The arrangement where multiple independent systems (potentially on different domains) all trust tokens issued by a common identity provider. Each system validates the token independently against the issuer's public keys.
- **Identity issuer:** The authoritative system that issues and signs identity tokens. In federated arrangements, all relying parties validate tokens against this issuer.
- **OIDC:** A qualitative reference to OpenID Connect, the standard protocol layer built on OAuth 2.0 that defines how identity tokens (ID tokens) are issued and validated. Mentioned here as the broad category of federated identity standard rather than as a specific implementation detail.
- **Session:** The period during which a user is considered authenticated. A session may be represented by a cookie, a token, or both. Session management includes determining when a session expires and how it is renewed.
- **Least privilege:** The security principle that each component (or remote) should be granted only the permissions and access it genuinely needs — no more. Applied here to token scopes and cross-remote data access.
- **Blast radius:** The scope of harm if a component is compromised or malfunctions. A compromised remote with access to all tokens has a larger blast radius than one with access only to its own claims.
- **Event bus:** A publish/subscribe mechanism, typically provided by the shell through the contract, that allows remotes to emit and receive named events without direct dependencies on one another.
- **Shell-remote contract:** The published, versioned interface between the shell and a remote — covering mount/unmount lifecycle, props in, events out, and shared facilities including token access.
- **Data-coupling:** A coupling relationship where two components share a data structure. If the structure changes, both components must change.
- **Change-coupling:** A coupling relationship where a change in one component forces a change in another. Shared mutable state typically creates change-coupling.
- **Distributed monolith:** A system that has been deployed as multiple independent services or applications but still requires coordinated deployment of many components for any change, defeating the purpose of the distribution.
- **Prop:** A value passed from the shell to a remote at mount time (or reactively thereafter) as part of the shell-remote contract. The primary mechanism for shell-owned token delivery.
- **Integration seam:** The boundary between two components (here, between shell and remote, or between two remotes) where the interface is explicitly defined and treated as a published contract.

---

## Going Deeper

**Read:**
- Any solid treatment of OAuth 2.0 and OpenID Connect at the conceptual level (not just the code) will deepen your intuition for why "one issuer, all parties trust it" is the right shape for federated identity. Understanding what claims are in an ID token versus an access token helps you reason about which claims belong on the client versus the server.
- Martin Fowler's writing on the strangler fig pattern is relevant here, specifically the sections on how boundaries evolve over time. The auth contract, like any seam, will eventually need to change — understanding how to migrate contracts without coordinating all-at-once deploys is a transferable skill.

**Practice:**
- Take any application you are currently working on that has two or more distinct UI areas (even if they are currently a monolith). Write the state-and-auth artifact template from this lesson for it, as if you were planning to split it into remotes. You will quickly discover which state is genuinely shared, which is merely convenient to share, and which auth model the deployment topology actually supports. The exercise is valuable even if you never split the app.
- If you have a working Module Federation or similar setup, instrument the token-passing path. Add a console trace whenever the shell passes a token to a remote, and whenever a remote makes an authenticated API call. Verify that every API call uses the token the shell most recently issued — not a token the remote acquired independently or cached from a previous mount.

**Bridge to Rung 8:**
Rung 7 settled who owns identity and how state is shared. Rung 8 turns to a different cross-remote shared dependency: the design system. Where auth is a runtime dependency (a token flowing at request time), the design system is a build-time or load-time dependency (shared UI components, tokens, and styles). The coupling failure modes look different — instead of token drift, you get visual drift, where different remotes render the same button component with subtly different styling because they depend on different versions of the design-system package. The governance questions look different too — instead of "who owns the auth contract," it's "who owns the component API, and what is the policy when a remote wants to use a version the platform team has already deprecated?" The principle remains the same: name the owner, publish the contract, and be explicit about the coupling level you are accepting.

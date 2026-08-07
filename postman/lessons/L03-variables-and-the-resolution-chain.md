# Variables and the Resolution Chain

> `{{braces}}` are a lookup, not a copy-paste — and the lookup always narrows from the most local scope to the most global one, first match wins.

**Tier:** Novice  ·  **Lesson handle:** Learn the five-level variable scope chain cold, tell initial value apart from current value, pick the secret type or vault correctly, and prove the resolution order yourself instead of trusting folklore.

---

## Intuition

Think about how a household decides what temperature to set the thermostat to.

There's a sticky note on the thermostat itself that says "72, don't touch" — that's a rule for this one thermostat, right now, overriding everything else. If there's no sticky note, you check whether today's a "guest visiting" day with its own settings sheet. If not, you check the household rule posted on the fridge for this particular house. If the fridge note is missing, you check the neighborhood association's default guidance that applies to every house on the street. And if literally nothing else has been specified anywhere, there's a factory default baked into the thermostat itself.

Nobody merges these five sources together into an average. The system checks them in order, from most specific to most general, and the instant it finds an answer, it stops looking. The sticky note on the thermostat always wins over the neighborhood default, even if the neighborhood default was updated yesterday and the sticky note has been there for a year.

That's exactly how Postman resolves a `{{variableName}}` reference. There isn't one pool of variables — there are five layers, checked in a fixed order, and the first layer that defines the name wins. Nothing about "more recently edited" or "more important-sounding" matters. Only narrowness matters.

The reason this is worth knowing cold, and not just approximately, is that when a request behaves strangely — sends the wrong URL, hits the wrong environment, uses stale data — the very first diagnostic question is "which of the five layers is actually supplying this value, and is a narrower layer silently shadowing the one I think I edited?" Without the mental model, you end up randomly re-editing environments and collections hoping something sticks. With it, you check exactly one thing: is a narrower scope defining this name too?

---

## What's actually happening

### The five scopes, narrowest to widest

When Postman needs to fill in `{{apiKey}}` inside a URL, header, body, or script, it searches through scopes in this fixed order and stops at the first one that has a value for that name:

1. **Local variables** — set inside a script for the current request execution only (for example with `pm.variables.set(...)` used as a true local, or a value passed only within that one script run). Never persisted, never visible outside that single execution.
2. **Data variables** — the current row's values when running via the Collection Runner with a CSV or JSON data file. Available for the duration of that one iteration.
3. **Environment variables** — the variables defined in whichever environment is currently active and selected in the environment dropdown.
4. **Collection variables** — variables stored directly on the collection, independent of which environment is active.
5. **Global variables** — the workspace-wide catch-all, visible to every collection and every environment.

If none of the five layers defines the name, Postman leaves the literal text `{{variableName}}` unresolved in the request — that's your signal something is missing, not a silent failure.

```mermaid
flowchart TD
    Start(["Postman needs to resolve<br/>{{variableName}}"]) --> Q1{"Defined as a<br/>local variable?"}
    Q1 -->|Yes| R1["Use local value<br/>(this execution only)"]
    Q1 -->|No| Q2{"Defined in the current<br/>Runner data row?"}
    Q2 -->|Yes| R2["Use data value<br/>(this iteration only)"]
    Q2 -->|No| Q3{"Defined in the<br/>active environment?"}
    Q3 -->|Yes| R3["Use environment value"]
    Q3 -->|No| Q4{"Defined as a<br/>collection variable?"}
    Q4 -->|Yes| R4["Use collection value"]
    Q4 -->|No| Q5{"Defined as a<br/>global variable?"}
    Q5 -->|Yes| R5["Use global value"]
    Q5 -->|No| R6["Left unresolved:<br/>literal {{variableName}} sent"]

    classDef win fill:#2d5a3d,stroke:#4a9068,color:#fff
    classDef fail fill:#5a2d2d,stroke:#904a4a,color:#fff
    class R1,R2,R3,R4,R5 win
    class R6 fail
```

The order is not arbitrary — it mirrors how specific the scope is to the exact thing you're doing right now. A local variable exists only for this one script execution, so it's the most specific possible answer and it wins. A global variable exists for literally everything in the workspace, so it's the most generic possible answer and it only gets used when nothing more specific spoke up.

### Why this order matters practically

Say you have `{{baseUrl}}` defined at both the collection level (`https://api.example.com`) and the environment level (`https://staging.api.example.com`). Environment is narrower than collection, so the environment's value wins whenever that environment is active. Switch environments, or select "No Environment," and the collection-level value reasserts itself because the narrower layer that was overriding it is no longer in the picture.

This is also why teams sometimes see "phantom" values that seem to ignore an edit. If someone defines `{{apiKey}}` as a data-file column and also as an environment variable, editing the environment variable does nothing during a Runner pass — the data file value is narrower and wins every time. The fix isn't to edit harder, it's to check the narrower scope first.

### Initial value vs. current value: two numbers, one row

Every environment and collection variable actually stores **two separate values**, not one, even though the UI often shows them side by side in the same row:

- **Initial value** — the value that gets saved to your workspace and, if the collection or environment is shared with a team, **synced to every teammate**. This is the "default" or "checked-in" value.
- **Current value** — the value held only in your local Postman client for the duration of your session. It is never synced anywhere. It resets to the initial value when you restart the client (or can be explicitly reset).

Scripts read and write the **current value** by default. When a pre-request script does `pm.environment.set("token", freshToken)`, it's updating the current value in your local session — your teammate's Postman instance is completely unaffected. But if you manually type a value into the "Initial Value" column in the environment editor and save, that value ships to everyone who pulls or syncs that environment.

This is the single most common way real credentials leak into a shared workspace: someone pastes a live API key or password into the **initial value** column "just to test it," saves the environment, and it syncs to the whole team (and, if the workspace is public or later exported, potentially further than that). Typing a secret into the current-value column during a debugging session is comparatively safe — it stays local and disappears on restart. Typing it into the initial-value column and saving is a shared, persisted leak.

The rule to hold onto: **initial value is a file you're committing, current value is a scratch buffer.**

```mermaid
sequenceDiagram
    participant You as You (Postman client)
    participant Store as Environment (saved state)
    participant Sync as Team sync
    participant Mate as Teammate (Postman client)

    You->>Store: Set Initial Value = "https://staging.api.example.com", save
    Store->>Sync: Push initial value on save
    Sync->>Mate: Pull environment, receives initial value
    Note over Mate: Teammate's current value<br/>starts equal to initial value

    You->>You: Pre-request script sets current value,<br/>token = freshly fetched token
    Note over You: Current value updated locally only
    You--xSync: Current value never pushed to sync
    Note over Mate: Teammate's current value<br/>is unaffected, still stale/default

    You->>You: Restart Postman client
    Note over You: Current value resets back<br/>to the saved initial value
```



### The secret variable type: masking, not scoping

Environment and global variables can additionally be marked with the **secret** type (as opposed to the default, plain "default" type). Marking a variable as secret masks both its initial and current values in the UI — they display as dots instead of plaintext, and are hidden from view even to someone with access to the environment, reducing the chance of a value being shoulder-surfed or accidentally screen-shared.

Secret is a **variable type**, not a different scope. A secret variable still lives at the environment or global scope and still participates in the exact same five-layer resolution chain described above — it's just displayed with masking. It is still synced as part of the environment like any other initial value; masking changes what you see, not where the data goes or who it reaches.

### Vault secrets: a genuinely different mechanism

Distinct from the secret variable type, Postman also has a **local vault**, referenced with the syntax `{{vault:secret-name}}`. Vault secrets are not part of the five-layer variable chain at all — they're a separate secret store, addressed with their own `vault:` prefix inside the same double-brace syntax.

The constraint that should shape how you architect anything that needs a secret is this: **`pm.vault` methods, and vault secrets generally, are not supported in scheduled collection runs, monitors, the Postman CLI, or Newman.** They work in the interactive desktop/web app, but the moment you try to run that same collection headlessly — in CI, on a schedule, via a monitor — vault access is unavailable.

Practically: if you're building a collection that needs to run unattended (CI pipeline, nightly monitor, scripted regression suite), do not build its secret handling around `pm.vault` or `{{vault:...}}`. Use a masked environment or global **secret**-type variable instead, injected via whatever mechanism your headless runner supports for setting environment values. Reach for vault only for secrets that are exclusively used in interactive, in-app work.

### Dynamic variables: throwaway data, not configuration

Postman also exposes a family of **dynamic variables** — written with a `$` prefix inside braces, like `{{$guid}}`, `{{$randomEmail}}`, and `{{$timestamp}}`. These don't resolve against any scope you defined. They're computed fresh, on the spot, every single time the request runs, by Postman's own built-in generator.

Use them for values that need to be unique or plausible-looking per request but whose actual content nobody cares about: a unique idempotency key, a fake email address for a signup test, a current-time timestamp for a payload. They are never stored anywhere, never synced, and never appear in the environment or collection variable editors — they exist only at the moment of substitution.

Do not reach for dynamic variables when you need a stable, reproducible value across a test run (use data variables or a script-generated local variable that you can inspect and reuse), and do not expect two references to `{{$guid}}` in the same request to produce the same value — each occurrence generates independently.

### Where does this value belong?

With five scopes plus a secret type plus vault, the practical question is always "which one, for this value." A rough decision path:

```mermaid
flowchart TD
    Q1{"Different per<br/>test row/user?"} -->|Yes| A["Data variable<br/>(CSV/JSON column)"]
    Q1 -->|No| Q2{"Different per<br/>environment<br/>(dev/staging/prod)?"}
    Q2 -->|Yes| Q3{"Sensitive?"}
    Q3 -->|Yes| B["Environment variable,<br/>secret type"]
    Q3 -->|No| C["Environment variable,<br/>default type"]
    Q2 -->|No| Q4{"Shared across every<br/>environment for this API,<br/>rarely changes?"}
    Q4 -->|Yes| D["Collection variable"]
    Q4 -->|No| Q5{"Shared across many<br/>unrelated collections?"}
    Q5 -->|Yes| E["Global variable"]
    Q5 -->|No| Q6{"Only needed inside<br/>this one script run?"}
    Q6 -->|Yes| F["Local variable"]
    Q6 -->|No| Q7{"Must never appear even<br/>masked, and only used<br/>interactively in-app?"}
    Q7 -->|Yes| G["Vault secret<br/>{{vault:name}}"]
    Q7 -->|No| H["Reconsider:<br/>probably a secret-type<br/>environment/global variable"]
```

---

## The workflow (copy this)

The fastest way to internalize the resolution order is to break it on purpose, in a sandbox, and watch what wins.

### Step 1: Create a collection and a request

Create a new collection called `Variable Resolution Test`. Inside it, add one GET request pointed at any endpoint that echoes back what it received — a request to `https://postman-echo.com/get?scope={{scopeName}}` works well, since the response body will show you exactly what value was substituted.

### Step 2: Define the same variable name at every scope

Set the variable name `scopeName` at each of the four persistent scopes, giving each one a distinct, obviously-labeled value:

- **Global**: value `from-global`
- **Collection** (on `Variable Resolution Test`): value `from-collection`
- **Environment** (create one, name it `Test Env`, select it as active): value `from-environment`
- **Data file**: create a one-row CSV with a `scopeName` column, value `from-data`

For each, set both the initial value and current value to the same string for now, so you're not accidentally testing initial-vs-current instead of scope order.

### Step 3: Send the request with only global + collection + environment defined

Before touching the data file, send the request directly (not through the Runner). Look at the echoed `scope` query param in the response.

**Expected result:** it shows `from-environment` — environment beats collection, collection beats global, and since you haven't run this through the Collection Runner, the data-file layer isn't in play at all.

### Step 4: Delete the environment value and resend

Delete (or clear) `scopeName` from the active environment, keep collection and global defined, and resend.

**Expected result:** it now shows `from-collection` — with the environment layer no longer defining the name, resolution falls through to the next-narrowest scope that does.

### Step 5: Delete the collection value and resend

Delete `scopeName` from the collection variables too, leaving only global.

**Expected result:** it now shows `from-global` — the last scope standing.

### Step 6: Run it through the Collection Runner with the data file

Restore the environment and collection values from Steps 2–3 (so all three persistent scopes are defined again), then run the request through the **Collection Runner**, selecting your one-row CSV as the data file.

**Expected result:** the echoed value is `from-data` — the data file, despite being defined last chronologically and looking like the "smallest" source, wins over environment, collection, and global every time, because it's the narrowest scope available during a Runner iteration.

### Step 7: Add a pre-request script local override

Still inside the Runner-triggered request, add a pre-request script line that sets a true local override for the duration of that one execution and resend outside the Runner (or inspect it via `console.log` inside the script, since a true script-local value won't outlive the single execution to be independently re-queried).

**Expected result:** you can observe, inside the script's own execution, that a local assignment is visible immediately and takes priority over anything else — confirming local is the narrowest scope of all, even though it is also the most short-lived and hardest to "see" from outside the script that set it.

You've now empirically walked the entire chain: local, data, environment, collection, global, each one winning only when nothing narrower defines the same name.

---

## Produce the artifact

Produce a short reference table, saved as a note attached to your test collection (or just kept in a text file), documenting what you observed. This becomes something you can point to instead of re-deriving the order from memory next time you're debugging a "why is this using the wrong value" ticket.

```
Variable Resolution Order (narrowest -> widest, first match wins)
--------------------------------------------------------------
1. Local        — set in a script, current execution only, never persisted
2. Data          — current Runner iteration row, from CSV/JSON data file
3. Environment   — active environment's variables
4. Collection    — variables stored on the collection itself
5. Global        — workspace-wide, last resort

Verified empirically: 2026-08-07
  - Env value beat Collection value: YES
  - Collection value beat Global value: YES
  - Data file value beat Env/Collection/Global together: YES
  - Local script assignment visible immediately in same script: YES

Initial value vs current value
  - Initial value: synced to team on save. NEVER put a live secret here.
  - Current value: local-only, resets on restart. Safe for scratch testing.

Secret type: masks initial+current in UI. Same scope chain as any
  environment/global variable. Still syncs as part of initial value.

Vault ({{vault:name}}): separate store, NOT the 5-scope chain.
  Does NOT work in: scheduled runs, monitors, Postman CLI, Newman.
  Use secret-type env/global variables instead for anything headless.

Dynamic ({{$guid}}, {{$randomEmail}}, {{$timestamp}}):
  computed fresh per use, never stored, use only for throwaway data.
```

Keep this artifact around — later lessons on scripting (L04), the Collection Runner (L07), and headless execution (L09) all assume you already have this order memorized rather than re-deriving it under pressure.

---

## Pitfalls

### Pitfall 1: Editing an environment variable and being confused when nothing changes

If a collection variable or a data-file column defines the same name, editing the environment value does nothing observable during that run — a narrower scope is shadowing it. Before assuming a bug in Postman, check whether a narrower scope defines the same variable name.

**The fix:** Search for the variable name across collection variables and, if you're in a Runner session, the data file columns. Whichever narrower scope defines it is the one actually in effect.

### Pitfall 2: Pasting a real credential into the initial value column

This is the leak described above, worth repeating as its own pitfall because it's the single highest-consequence mistake in this lesson. Typing a live API key, password, or token into the **initial value** field and saving the environment pushes that value to every teammate with access to the workspace, and it persists in the environment's saved state going forward.

**The fix:** Use the current value column for anything you're pasting in during a debugging session. For credentials that genuinely need to be shared with a team, use a **secret**-type variable (which at least masks display) or, better, don't check real production credentials into a shared environment at all — use per-person local values or a proper secrets mechanism outside Postman for anything sensitive enough to matter.

### Pitfall 3: Assuming the secret type provides real access control

Marking a variable as secret hides it from casual view in the UI. It does not encrypt it against someone with export access to the environment, and it does not change who can read it programmatically via scripts that have access to that scope. Secret is a display-masking feature, not an authorization boundary.

**The fix:** Treat "secret type" as a screen-sharing safeguard, not a security guarantee. For genuinely sensitive values, think about who has access to the workspace itself — that's the actual boundary.

### Pitfall 4: Designing a collection around `pm.vault` and discovering it can't run in CI

A team builds out authentication using vault secrets because it works cleanly in the desktop app during development. Months later, someone tries to wire the same collection into a scheduled run, a monitor, or a CI pipeline via the Postman CLI or Newman, and every vault reference fails to resolve.

**The fix:** Decide up front whether a collection needs to run headlessly at any point in its life. If yes, keep secrets in masked environment/global variables from day one, not in the vault. Retrofitting this after a collection is built around vault access means re-plumbing every request that references it.

### Pitfall 5: Expecting dynamic variables to be stable within a single run

Someone references `{{$timestamp}}` twice in one request — once in a header, once in the body — expecting both to show the same value, or references `{{$guid}}` in a pre-request script and again in the request body expecting the same GUID in both places.

**The fix:** Each reference to a dynamic variable evaluates independently at substitution time. If you need the same generated value in two places, generate it once in a pre-request script, store it as a local or environment/collection variable, and reference that variable name (not the dynamic variable directly) everywhere you need the same value.

### Pitfall 6: Forgetting that a data file only applies during a Runner (or CLI) execution

Someone defines a `scopeName` column in a CSV, sends the request by clicking "Send" directly in the builder (not through the Runner), and is confused when the data-file value never appears.

**The fix:** Data variables only exist during an actual iterated run — Collection Runner, or the equivalent execution via Newman or the Postman CLI passing that same data file. A single manually-sent request never has a "current row," so that scope is simply absent from the chain for that send, and resolution proceeds straight to environment.

---

## Terms used

**Variable resolution chain** — The fixed search order Postman uses to fill in a `{{name}}` reference: local, then data, then environment, then collection, then global, stopping at the first scope that defines the name.

**Local variable** — A variable set inside a script (for example via `pm.variables.set`) that exists only for the current request's execution and is never persisted or synced.

**Data variable** — A value supplied by the current row of a CSV or JSON data file during a Collection Runner (or equivalent) iteration.

**Environment variable** — A variable defined within a specific environment, active only when that environment is selected.

**Collection variable** — A variable stored directly on a collection, independent of which environment is active.

**Global variable** — A workspace-wide variable, used only when no narrower scope defines the same name.

**Initial value** — The saved value of an environment or collection variable that syncs to teammates as part of the shared workspace. Never put a live credential here.

**Current value** — The locally-held, session-scoped value of an environment or collection variable. Read and written by scripts by default; resets to the initial value on restart; never synced.

**Secret variable type** — A display setting on environment/global variables that masks both the initial and current values in the UI. It is a scope-agnostic masking feature, not a separate scope, and not an access-control mechanism.

**Vault / `{{vault:secret-name}}`** — A separate local secret store, addressed with the `vault:` prefix inside double braces, outside the five-scope variable chain. Not supported by scheduled runs, monitors, the Postman CLI, or Newman.

**Dynamic variable** — A `$`-prefixed built-in like `{{$guid}}`, `{{$randomEmail}}`, or `{{$timestamp}}` that Postman computes fresh at substitution time, never stored or synced. Suited to throwaway/unique test data, not stable configuration.

---

## Going deeper

You now have the piece that everything downstream quietly depends on: a fixed, five-layer scope chain that resolves narrowest-first, a hard distinction between a value that syncs to your team (initial) and one that stays on your machine (current), and a firm line between "masked for display" (secret type) and "in a genuinely separate store with real execution constraints" (vault).

That last distinction — vault's incompatibility with scheduled runs, monitors, the CLI, and Newman — is not a minor footnote. It is a fact that should influence architecture decisions made in L04 (scripts often read and write these scopes), L07 (the Runner is where the data-variable layer becomes real), and especially L09, where the whole premise is running collections outside the interactive app. If you build secret handling on vault now and only discover the headless constraint later, you'll be re-plumbing authentication across every request in the collection.

Before moving to L04, make sure you can answer these without looking back:

1. If a variable named `token` is defined at both the environment and collection level, which one wins, and why?
2. What's the practical difference between pasting a credential into the "Initial Value" column versus the "Current Value" column?
3. Why can't a design that depends on `pm.vault` run inside Newman?
4. When would you reach for `{{$randomEmail}}` instead of a variable you defined yourself?

Carry the resolution order forward as a fact you know cold, not a lookup you perform under pressure — L04's scripts will read and write these same five scopes constantly, and confusing them there compounds fast.

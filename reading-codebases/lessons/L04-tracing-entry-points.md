# Lesson 4 — Tracing One Entry Point Inward

> **One path, one question**: Follow a single execution path inward one hop at a time — descending only into the call that carries your behavior, stepping over everything else, and stopping the moment you reach the layer your change belongs in.

**Tier:** Novice  ·  **Lesson handle:** A linear "first this calls that calls that" narrative of one execution path from an entry point to the target behavior, naming at least one call descended into and at least two stepped over.

---

## Intuition

Picture a river delta seen from a plane. Dozens of channels fan out from the mouth to the sea, then re-join, then split again. If your job is to find where a specific tributary originates in the mountains, you do not survey every channel. You pick the one that is moving in the right direction and follow it upstream. You ignore every branch that veers away. You step over every rivulet that feeds in from the side. You are not trying to draw the whole watershed — you are trying to answer a single question: where does this water come from?

A large codebase is exactly like that delta, except the water flows the other way: execution starts at the sea (the entry point — a route handler, a CLI command, a message consumer) and flows inward toward the mountains (the data-access layer, the domain rule, the calculation). A beginner tries to understand the whole watershed before moving. They open every file they encounter, read every function, follow every error handler, and thirty minutes later they are lost in a tributary that has nothing to do with their question.

The move at rung four is simpler and more disciplined: pick the one river that matters, follow it one hop at a time, and keep both hands on the rope so you can climb back out when you need to.

---

## What's actually happening

### Pick a door

Every program has a finite number of places where execution can start. These are your entry points. In a web service there is a route table — a list of HTTP methods and paths mapped to handler functions. In a CLI tool there is a command registry, where each subcommand routes to a function. In a background worker there is a message consumer: a function invoked whenever a job or event arrives on a queue. In a scheduled service there may be a cron-triggered function. In a library being tested directly the entry point is whatever the test calls first.

Your first move is always to find the right door. You are not looking for the most important door, or the most interesting one, or the one that handles the most traffic. You are looking for the door that is plausibly connected to the behavior you are investigating. If someone reports that the `/checkout` endpoint is charging the wrong amount, your door is the handler registered for `POST /checkout` or equivalent. If the CLI command `deploy --dry-run` is printing the wrong output, your door is the dispatch function for the `deploy` subcommand. You are not auditing the whole building — you are walking through one door.

If you cannot immediately find the right door, this is where rung three (search as navigation) helps: search for the route string, the command name, or a user-visible string from the error message. The search lands you at or near the entry point. Once you have it, stop searching and start tracing.

### Read for shape, not depth

You open the entry point function. It may be five lines or fifty. The first instinct — trained by years of reading text — is to read it top to bottom, understanding each line before moving on. Resist this. At this stage you are not reading the function; you are skimming it for its skeleton.

What you are looking for is the list of calls the function makes. A function is, structurally, a sequence of: setup/guard clauses, one or two calls into lower layers, and return/response construction. You want to identify those calls. You are not interested yet in what they do — you are just cataloguing them.

Skim the function and mentally list every outbound call it makes. In a typical HTTP handler this might look like: parse the request body, call `validateCheckoutRequest`, call `pricingService.calculateTotal`, call `paymentGateway.charge`, call `orderRepository.save`, build a response. You have now seen the shape of the function. You have not read it deeply.

This is the high-altitude hover. You are far above the terrain, seeing the major landmarks without being able to read the street signs.

### Identify the load-bearing call

Of those five or six calls you just catalogued, exactly one is the load-bearing call for your question. The load-bearing call is the one whose internals actually contain — or lead directly to — the behavior you are hunting.

If the bug is that the wrong total is being charged, the load-bearing call is `pricingService.calculateTotal`. The calls to validate the request, charge the payment, and save the order are not load-bearing for this question. They are doing real work, but they are not carrying your specific behavior. Descending into them would be waste.

Identifying the load-bearing call is a judgment, and it is not always obvious on the first pass. Some heuristics:

- **Names are honest more often than not.** A function called `calculateTotal` is more likely to contain pricing logic than one called `validateRequest`. Trust names until they mislead you.
- **The call in the middle is usually it.** Guards, validation, and response construction tend to cluster at the top and bottom. The meaty domain call is usually the one in the interior.
- **Follow the data shape.** If you are investigating how a dollar amount is computed, the load-bearing call is the one that produces or transforms that value. Look for what produces the thing you care about.
- **One question, one path.** If you genuinely cannot decide between two calls, pick one and trace it. If it bottoms out without answering your question, you will know quickly — climb back and try the other.

You will be wrong sometimes. That is fine. The cost of a wrong descent is low if you have not gone more than two or three hops before you realize the landscape does not match.

### Descend one hop

Once you have identified the load-bearing call, descend into it. In an editor with language server support, this is go-to-definition on the function name. The editor takes you to the declaration of the function you just identified as load-bearing — `pricingService.calculateTotal`, say. You are now inside that function.

The critical word is "one." You descend one hop. You do not click through every function you see along the way. You land in the new function, and you repeat the same procedure: skim for shape, list the calls, identify the load-bearing one, descend one hop.

Each hop takes you deeper into the system. Each hop also narrows the problem: the further in you go, the more specific the code becomes, and the smaller the surface area you need to understand.

The calls you did not descend into — `validateCheckoutRequest`, `paymentGateway.charge`, `orderRepository.save` — you set aside. You have stepped over them. They are noted (mentally or in a scratchpad) but not pursued. If you are wrong and the problem is actually in the payment gateway, you will come back. But you are not going there speculatively.

### Controlled altitude

"Altitude" is the metaphor for how deep you are reading at any moment. High altitude means you are skimming function boundaries — seeing which functions call which, but not reading their bodies. Low altitude means you are reading line by line, understanding every variable assignment and conditional branch.

The discipline of rung four is altitude control. You should be spending most of your time at high altitude, dropping to low altitude only for the specific function where your question is likely answered.

Concretely: when you skim a function to find its calls, you are at high altitude. When you go-to-definition into the load-bearing call, you cross a boundary. You land in the new function at high altitude again — skim it, find its calls. When you finally reach the function that actually contains the logic (the one computing line-item prices, say), you drop to low altitude and read it carefully.

The mistake is staying at low altitude throughout. You end up reading the request parsing code line-by-line even though it cannot possibly affect pricing. You read every guard clause, every null-check, every log statement. This is not depth of understanding — it is scope creep.

Another way to frame it: high altitude is O(function count); low altitude is O(line count). In a complex module, those can differ by a factor of fifty. You get to choose which you pay. Pay low altitude only once.

### The back command

As you descend, you leave a trail. Most editors with language server support maintain a navigation stack. When you go-to-definition, you push your current location. The back command (often a keyboard shortcut: Alt+Left on many editors, Ctrl+- in VS Code, a dedicated key in JetBrains IDEs) pops you back to where you jumped from.

This is your rope. Every time you descend into a function, you can climb back out to the exact call site you came from. Without this, developers manually re-navigate to where they were — which takes time and, more importantly, fragments the mental model they were building.

Make the back shortcut automatic. Before you jump, be aware that you are about to push the stack. When you have finished reading the function you jumped into, hit back before moving to the next call in the parent. This keeps your navigation history meaningful and shallow.

If you have lost track of where you are — common when you have descended three or four hops — do not try to reason your way back to the surface. Use your editor's file history, the breadcrumb trail at the top of the editor, or your navigation back-stack repeatedly until you return to the entry point. Then re-orient before descending again.

### Knowing when to stop

This is the most underrated skill in the lesson.

You are descending toward the layer your change or investigation belongs in. The moment you can name that layer, and the moment you have confirmed you are inside a function in that layer, stop. Do not keep descending.

If the bug is in pricing logic, and you have traced from the route handler into `pricingService.calculateTotal` into `LineItemPricer.computeLinePrice`, and you are now looking at a function that reads unit prices from a discount table and applies percentage reductions — you are inside the domain/service layer, and you are looking at the calculation. This is where your change belongs. You do not need to descend into the database query that fetches the discount rates unless the bug turns out to be in that fetch. Stop.

Descending past the target layer has a specific cost: it adds complexity to your mental model without adding resolution to your question. Every additional layer you read increases the chance of false leads — you start wondering whether the ORM is caching incorrectly, whether the connection pool is returning stale data, whether the migration ran. These are plausible but wildly speculative concerns. The discipline is: you stop at the layer of the behavior, and you do not go deeper until you have positive evidence that the answer is deeper.

The test for "am I in the right layer?": can you state, in plain English, what this function is doing in domain terms? "This function computes the total price for a list of line items by applying discount rules" — yes, you are in the domain layer. "This function constructs and fires a parameterized SQL query" — you are in the data-access layer. If you are looking for a pricing bug and you have descended into the data-access layer, you went one hop too deep. Climb back.

```mermaid
flowchart TD
    A["Skim function for its calls<br/>(high altitude)"] --> B{"Which call is<br/>load-bearing?"}
    B --> C["Step over the rest<br/>note and ignore"]
    B --> D["Descend one hop<br/>go-to-definition"]
    D --> E{"Can I state what this<br/>function does in domain terms?"}
    E -->|No, still glue code| A
    E -->|Yes, target layer reached| F["Stop. Read at low altitude."]
```
*The trace loop: skim, pick the one load-bearing call, descend, and stop the moment you can name the layer in domain terms.*

### The spectrum: breadth-first versus single-path

There are two failure modes that bracket the correct approach.

On one end is the breadth-first reader. They open the entry point, see five calls, and open all five. Then in each of those five they see four or five more calls and open all of them. Within two hops they have fifteen open tabs and no thread. They are exploring the graph, not following a path. This is a useful technique for building a map of the whole system (that is rung five), but it is useless for answering a specific question quickly. The breadth-first reader takes three times as long and arrives with a vague impression rather than a clear answer.

On the other end is the accidental deep-reader. They correctly identify the load-bearing call, but they descend past it, into its dependencies, and into those dependencies' dependencies. They are following one path, which is good, but they keep going far past where the answer lives. They arrive at the bottom of the call stack — perhaps inside a framework or library — having read ten functions instead of three.

The correct approach lives between these: one path, stopping at the right depth. Biased toward shallowness until evidence demands depth.

---

## The workflow (copy this)

1. **Choose the entry point.** Identify the route handler, CLI command dispatch, message consumer, or other start-of-execution function for the behavior you are investigating. If you cannot find it, use search (rung three): search for a route string, command name, or user-visible string to land near it.

2. **Skim the entry point for its calls.** Read at high altitude. List every outbound function call the entry point makes. Do not read the bodies of those functions yet — just name them.

3. **Identify the load-bearing call.** Of the calls you listed, which one most plausibly carries the behavior you are investigating? Use name, position (interior calls are usually domain logic), and data shape (which call touches the value you care about). Name it explicitly.

4. **Step over the rest.** Note the calls you are skipping. Write them down if helpful ("skipped: `validateRequest`, `buildResponse`"). They exist, they matter in other contexts, but they are not your path right now.

5. **Descend one hop.** Use go-to-definition on the load-bearing call. You are now inside the next function.

6. **Repeat.** Back at step 2: skim this function for its calls, identify the load-bearing one, step over the rest, descend.

7. **Stop at the right layer.** Ask: can I state what this function does in domain terms? If yes, and if this is the layer where your change or investigation belongs, stop. Read this function at low altitude. Do not descend further unless you find positive evidence that the answer is one hop deeper.

8. **Write the narrative.** From your notes (or from memory if the path was short), write a linear sentence: "The route handler calls X, which calls Y, which calls Z; I stepped over A and B; Z is where the behavior lives."

---

## Produce the artifact

The artifact for this lesson is a linear path narrative. It does not have to be long. It has to be precise. Here is the template:

```
Entry point: <name of entry point function, file, line>

Call 1 (descended):  <function name>  [<file>]
  — what it does at high altitude: <one sentence>

Stepped over: <function name>, <function name>
  — reason skipped: <one phrase>

Call 2 (descended):  <function name>  [<file>]
  — what it does at high altitude: <one sentence>

Stepped over: <function name>
  — reason skipped: <one phrase>

Call 3 (descended):  <function name>  [<file>]
  — TARGET LAYER REACHED
  — what I found: <one to three sentences of what the function actually does>

Path summary (one sentence):
  <Entry point> → <Call 1> → <Call 2> → <Call 3 (target)>;
  stepped over <skipped list> along the way.

Open questions:
  - <anything I need to look up before I can change or fix this>
```

Here is a filled-in example for a hypothetical order-pricing bug:

```
Entry point: POST /checkout handler  [src/routes/checkout.ts, line 42]

Call 1 (descended):  pricingService.calculateTotal  [src/services/PricingService.ts]
  — what it does at high altitude: takes a cart and returns a Money object
    representing the order total after discounts

Stepped over: validateCheckoutRequest, parseRequestBody
  — reason skipped: input validation, not relevant to pricing calculation

Call 2 (descended):  LineItemPricer.computeLinePrice  [src/domain/LineItemPricer.ts]
  — what it does at high altitude: takes a single cart item and a discount rule
    and returns the final price for that item

Stepped over: TaxCalculator.applyTax
  — reason skipped: tax is applied after line-item pricing; not the bug site

Call 3 (descended):  DiscountRule.applyPercentage  [src/domain/DiscountRule.ts]
  — TARGET LAYER REACHED
  — what I found: rounds intermediate values before applying the percentage,
    which causes a penny-level error when multiplying fractional discounts

Path summary (one sentence):
  POST /checkout → pricingService.calculateTotal → LineItemPricer.computeLinePrice
  → DiscountRule.applyPercentage (target);
  stepped over validateCheckoutRequest, parseRequestBody, TaxCalculator.applyTax.

Open questions:
  - Does the rounding happen before or after quantity multiplication?
  - Is there a Money precision policy elsewhere that this violates?
```

Notice what the artifact is not: it is not a full call graph. It is not a map of the module. It is one path, with the descent decisions made explicit, ending at the layer where the answer lives. Anyone reading this narrative can follow the same path in under five minutes.

---

## Pitfalls

**Pitfall 1: Fanning out into every branch**

The tell: you open the entry point, identify four or five calls, and start reading all of them — not just the load-bearing one. Twenty minutes later you have a browser's worth of open files, a vague picture of what each function does, and no specific answer to your question.

Fix: before you go-to-definition on anything, make the explicit choice: this is the load-bearing call; these others I am stepping over. Decide before you move. The act of naming the skipped calls is what prevents you from drifting into them.

**Pitfall 2: Descending past the target layer**

The tell: you have found the domain logic, you understood what it does, but you kept going — into the ORM, into the database driver, into the connection pool. You are now reading code you have no intention of changing, in a layer where the answer almost certainly does not live.

Fix: when you can state what the current function does in domain language, ask yourself explicitly: "Is this the layer where my change belongs?" If yes, stop. If you keep going because you are "just curious," note that curiosity on paper and save it for after you have answered the original question.

**Pitfall 3: Losing place and re-reading instead of navigating back**

The tell: you have descended three hops, and you want to reconsider which call was load-bearing at hop two. Instead of using back, you re-navigate from scratch — searching for the file, scrolling to the function, re-reading the whole thing.

Fix: make the back shortcut automatic. Know where it is before you start tracing. Every descent is a push; every time you have finished with a function, hit back before moving laterally to the next call. If you are lost, use back repeatedly to climb to the entry point, re-read your notes on the path so far, and re-descend with intention.

**Pitfall 4: Following the wrong call because you misidentified the load-bearing one**

The tell: you descend into what you thought was the load-bearing call, follow it three hops, and find nothing relevant to your question. The functions are clearly doing something else.

Fix: when the terrain stops matching your question (the functions are about persistence but you are hunting a display bug; the functions are about authentication but you are hunting a calculation), climb back immediately. Do not try to rationalize a connection. Return to the last junction where you had a choice, pick the next most likely call, and descend there. This is normal — the first guess is wrong some percentage of the time. The cost is low if you climb back quickly.

**Pitfall 5: Conflating the happy path with an error path**

The tell: you trace the entry point, but the entry point has a large early-return block for validation errors, and you accidentally trace the error path — following what happens when the request is invalid — rather than the normal successful execution path.

Fix: happy path first. The happy path is the one where none of the guard clauses trigger. Read the function with a specific, valid request in mind. When you see an `if (error)` or `if (!valid)` block at the top of a function, consciously skip it: "this is the error case, not my path." Trace the `else` branch or the code that falls through after the guard. The error paths are important but they are almost never where you need to start.

**Pitfall 6: Writing a map instead of a narrative**

The tell: your artifact is a diagram or a list of all the functions in the module — not a linear path. You have documented the landscape instead of the journey.

Fix: the artifact is a sentence, not a diagram. "X calls Y calls Z." If you find yourself documenting functions you did not descend into, stop. The artifact records the path you walked, with explicit notes on what you skipped and why. Anything outside that path is rung five material — for now, leave it.

---

## Terms used

- **Entry point** — a place execution begins: a route handler, a CLI command dispatch function, a message/queue consumer, a scheduled job trigger. The door you choose to walk through.

- **Control flow** — the order in which functions call one another as a program executes. Tracing control flow means following the chain of calls, not the chain of data.

- **Load-bearing call** — the one call in a function whose internals actually contain, or lead directly to, the behavior you are investigating. The call you descend into; all others you step over.

- **Step over / step into** — stepping into a call means descending into its body via go-to-definition; stepping over a call means noting it exists but not reading its body. Borrowed from debugger vocabulary.

- **Go-to-definition** — a language server action that jumps from a function's call site to its declaration. The primary tool for descending one hop.

- **Altitude** — how deep you are reading at any moment. High altitude: skimming function boundaries to see the call shape. Low altitude: reading a function body line by line to understand its logic. You should spend most of your time at high altitude.

- **Happy path** — the normal, successful execution path through a function — the path where no errors occur and no guard clauses trigger. Distinct from error paths and edge-case branches.

- **Layer / layering** — the separation of a system into strata: typically transport/handler (the edge that speaks HTTP or CLI), service/domain (business logic), and data-access (storage). Recognizing which layer you are in tells you when to stop descending.

- **Transport / handler layer** — the outermost layer: route handlers, CLI command dispatchers, message consumers. They translate external inputs into internal function calls.

- **Service / domain layer** — the layer where business logic and domain rules live. Usually where the calculation, decision, or transformation you care about lives.

- **Data-access layer** — the layer that reads from and writes to storage (databases, caches, filesystems). Below the domain layer; rarely where a business logic bug originates.

- **Call graph** — a diagram of which functions call which. Tracing one entry point gives you a single path through the call graph, not the whole graph.

- **Narrative** — the artifact of this lesson: a plain-English sentence describing the path walked, the descent decisions made, and the calls stepped over.

---

## Going deeper

**Read:** Once you have traced a single path and written the narrative, the natural next question is: are there other paths? Does `calculateTotal` get called from somewhere other than `POST /checkout`? Does `LineItemPricer` serve multiple services? The single-path narrative does not answer this — and does not try to. Rung five is about externalizing the full call graph: who calls whom, in both directions, across the boundaries between layers.

**Practice:** Take a codebase you are already somewhat familiar with and deliberately trace an entry point you have never read before. Write the path narrative before you look anything up. Then verify it by running the code in a debugger and stepping through the same path. Notice where your guesses about the load-bearing call were right and where they were wrong.

**Bridge to rung 5:** A path in your head does not scale to a feature. When your question is not "where is this one bug?" but "how does this system handle checkout?" — you need more than one path. You need a sketch of the call graph: all the callers of `calculateTotal`, all the services the handler touches, the boundaries between layers. Rung five teaches you how to externalize that graph, read the layer contracts from function signatures, and recognize the boundary crossings where behavior changes most dramatically. The single path you traced here becomes one edge in a larger picture.


# Parsing: DOM, CSSOM, and the Preload Scanner
> HTML streams in as bytes and becomes a DOM tree incrementally; plain scripts freeze that process, the preload scanner races ahead to keep the network busy, and CSS becomes a separate render-blocking tree called the CSSOM.

**Tier:** 2/10 - Parser | **Lesson handle:** `parsing-dom-cssom-preload-scanner`

## Intuition

Imagine a construction crew building a house from blueprints that arrive by fax, one page at a time. The foreman (the HTML parser) reads each page as it arrives and immediately directs workers: "wall here, door there." He doesn't wait for all the pages — the house grows as the fax machine hums.

But some pages contain a note: "STOP. Call the architect before continuing." That's a `<script>` tag. The architect might redraw everything the foreman has built so far — or scribble new instructions onto the very next page. So the foreman has no choice: he puts down the blueprints, makes the call, waits on hold (the download), listens to the whole conversation (the execution), and only then picks the blueprints back up.

Meanwhile, a clever assistant (the preload scanner) does something the foreman can't: she flips ahead through the pages that have already arrived, ignoring everything except the shopping list — "we'll need bricks, glass, a chandelier" — and phones the suppliers *now*, so the materials are already on the truck when the foreman finally reaches those pages.

And the paint scheme? That comes on a separate fax (the stylesheet). The foreman keeps framing walls without it, but nobody is allowed to *see* the house until the paint scheme arrives — because showing guests a house that repaints itself seconds later would be worse than showing them nothing.

That's parsing in one scene: incremental construction, scripts as full stops, a speculative scanner keeping the network saturated, and CSS blocking the *reveal* rather than the *build*.

## What's actually happening

### Bytes to characters to tokens to nodes

The network hands the renderer process a stream of bytes. Four conversions happen, and they happen *incrementally* — the browser does not wait for the full document:

1. **Decoding.** Bytes become characters using the document's encoding (from the HTTP `Content-Type` header, a `<meta charset>` tag, or detection heuristics). This is why `<meta charset="utf-8">` should appear early: everything downstream depends on it.
2. **Tokenization.** The character stream is fed through the HTML tokenizer, a state machine defined exhaustively in the WHATWG HTML Standard. It emits tokens: start tags (`<p>`), end tags (`</p>`), character data, comments, DOCTYPE. The state machine has dozens of states ("tag open state," "attribute value state," and so on), and every input character causes a deterministic transition.
3. **Tree construction.** The tree builder consumes tokens and builds actual DOM nodes, guided by "insertion modes" that know HTML's structural rules — that `<td>` belongs inside `<tr>`, that an open `<p>` is implicitly closed by a new block element, and so on.
4. **DOM.** The output is the Document Object Model: a live tree of `Element`, `Text`, and `Comment` nodes that JavaScript can read and mutate.

Two properties of this pipeline surprise people.

**First, HTML parsing never "fails."** Unlike XML, the HTML spec defines exact error-recovery behavior for every malformed input. Forget a closing tag, nest tags illegally, interleave `<b><i></b></i>` — the tokenizer and tree builder have a specified, deterministic answer for all of it. That's why every browser builds the *same* DOM from the same broken markup. There is no such thing as HTML that won't parse; there is only HTML that parses into a tree you didn't expect.

**Second, parsing is resumable and interleaved.** The parser can stop mid-document (for a script), yield to other main-thread work, and resume. The browser can also run style, layout, and paint on the *partial* DOM built so far — which is why you see the top of a long page before the bottom has even arrived over the network. The parser does not gate rendering on document completion.

### Why a plain `<script>` freezes the parser

When the tree builder encounters a classic `<script>` tag — no `defer`, no `async`, no `type="module"` — it must:

1. Stop building the tree.
2. If the script is external, download it.
3. Execute it to completion.
4. Only then resume parsing where it left off.

This is not the browser being lazy; it's forced by the language's semantics. Two facts make it unavoidable:

- **`document.write()`** can inject markup *at the current parse position*. The next characters the tokenizer sees might come from the script, not the network. The parser literally cannot know what the rest of the document is until the script has run.
- **Synchronous DOM access.** A script can read and mutate the DOM the moment it runs, and the spec guarantees it sees the document exactly as parsed up to that point. Continuing to build the tree underneath a running script would break that guarantee.

So a plain external script in `<head>` costs you: network latency + download time + parse/compile + execute, all serialized on the critical path, with DOM construction frozen the entire time.

There's a second, sneakier blocker layered on top: **script execution waits for CSSOM.** A script might call `getComputedStyle()` or read `element.offsetWidth`, and the answer depends on every stylesheet that appears *before* the script in the document. So the browser will not execute a script until the render-blocking stylesheets preceding it have been downloaded and parsed. Chain the two rules together and you get the classic worst case:

```html
<head>
  <link rel="stylesheet" href="big.css">  <!-- must finish before script runs -->
  <script src="app.js"></script>          <!-- must run before parsing resumes -->
</head>
```

Here, DOM construction below the script is blocked on `app.js`, and `app.js` is blocked on `big.css`. The stylesheet — which does not block parsing by itself — now transitively blocks parsing through the script.

```mermaid
sequenceDiagram
    participant Net as Network
    participant Parser as HTML Parser (main thread)
    participant Scan as Preload Scanner
    participant JS as JS Engine

    Net->>Parser: HTML bytes (streaming)
    Parser->>Parser: tokenize + build DOM incrementally
    Parser->>Net: sees <link rel=stylesheet> — fetch CSS (parsing continues)
    Parser->>Parser: hits plain <script src> — PARSER PAUSED
    Parser->>Scan: hand remaining raw HTML to scanner
    Scan->>Net: speculative fetches: img, script, link found ahead
    Net-->>Parser: script bytes arrive
    Note over Parser,JS: execution also waits for prior CSSOM
    Net-->>Parser: CSS arrives, CSSOM built
    Parser->>JS: execute script
    JS-->>Parser: done — parsing resumes
    Parser->>Parser: DOM continues growing (speculative fetches already in flight)
```

**Caption: a plain script pauses DOM construction — and must itself wait for earlier CSS — but the preload scanner keeps the network busy the whole time.**

### `defer`, `async`, and modules

Because the plain-script behavior is so expensive, HTML gives you attributes that change the contract:

- **`defer`**: the browser downloads the script in parallel while parsing continues, and executes it only after the document is fully parsed, in document order, before `DOMContentLoaded` fires. The parser never stops. This is the default choice for application scripts.
- **`async`**: download in parallel, then execute *as soon as the download finishes* — whenever that is. Execution still happens on the main thread and will pause the parser if parsing isn't done yet, and order across multiple `async` scripts is not guaranteed. Right for independent scripts (analytics) that don't care about the DOM or each other.
- **`type="module"`**: module scripts are deferred by default (parse-parallel download, execute after parsing, in order). Adding `async` to a module makes it execute as soon as it *and its imports* are ready.
- **Inline scripts** (no `src`): nothing to download, but they still execute synchronously and still wait on earlier render-blocking CSS.

```mermaid
flowchart TD
    A["&lt;script&gt; encountered"] --> B{Has src?}
    B -- "no (inline)" --> C[Execute now, synchronously<br/>waits for prior CSSOM]
    B -- yes --> D{Attributes?}
    D -- "none (classic)" --> E[PARSER BLOCKS:<br/>download, then execute, then resume]
    D -- defer --> F[Download in parallel<br/>execute after parse, in order,<br/>before DOMContentLoaded]
    D -- async --> G[Download in parallel<br/>execute the moment it lands<br/>order not guaranteed]
    D -- "type=module" --> H[Deferred by default<br/>+ async = run when deps ready]
```

**Caption: only the classic no-attribute external script blocks the parser during download; defer and modules never stop parsing at all.**

### The preload scanner: speculation while blocked

If the story ended there, every plain script would also serialize the *network*: nothing after the script would even start downloading until the parser resumed and discovered it. On a page with a blocking script at the top and ten images below, you'd pay the script's full latency before the first image request left the machine.

Browsers fixed this with the **preload scanner** (Chrome's docs also call the mechanism *speculative parsing*). It's a second, lightweight scanner that runs over the raw incoming markup **ahead of the primary parser** — especially while the primary parser is blocked on a script. It doesn't build a DOM and doesn't execute anything. It does one job: spot fetchable resources in the markup — `<img src>`, `<script src>`, `<link rel="stylesheet" href>`, `<link rel="preload">`, `<source>`, and friends — and kick off *speculative* network requests for them immediately.

The payoff is enormous in practice: by the time the primary parser reaches those tags, the resources are already downloading or downloaded. The preload scanner is a major reason the classic advice "scripts in head destroy your page load" is less catastrophic than it was in the 2000s — the parser still blocks, but the network no longer sits idle behind it.

The critical corollary — and the source of most modern loading-performance bugs — is what the scanner **cannot** see. The preload scanner reads *markup only*. It is blind to:

- **Resources referenced from CSS**: `background-image: url(hero.jpg)` and `@font-face` fonts are discovered only after the CSSOM is built and (for fonts) after style/layout determines they're actually needed.
- **Anything injected by JavaScript**: dynamically created `<script>` elements, client-side-rendered `<img>` tags, framework-hydrated content. If your LCP image is rendered by React from a JS bundle, its discovery waits for HTML → bundle download → execute → DOM insertion — a serial chain the scanner cannot shortcut.
- **`@import` in CSS**: discovered only after the importing stylesheet downloads and parses, creating a hidden serial waterfall.
- **Content behind wrong declarations**: an `<img loading="lazy">` above the fold, or a hidden `src` swapped in later by a lazy-loading library, opts out of early discovery.

When a critical resource is invisible to the scanner, your tool is `<link rel="preload" as="...">` (or an `HTTP 103 Early Hints` / `Link` header): you put the resource back into markup where the scanner can see it. That's what preload is *for* — manually restoring scanner visibility to late-discovered critical resources — and why sprinkling preloads on resources the scanner already finds is useless or harmful (it just reshuffles bandwidth priority).

> **Common misconception:** "CSS blocks parsing." It doesn't — the parser keeps building the DOM while stylesheets download. CSS blocks two other things: **rendering** (the browser won't paint until render-blocking CSSOM is ready) and **script execution** (scripts wait for prior stylesheets, and *that* transitively blocks parsing when a classic script sits after a `<link>`). Keeping "parser-blocking" (scripts) and "render-blocking" (CSS) as separate vocabulary will save you from misdiagnosing half your waterfall problems.

### CSSOM: the other tree

CSS gets its own parser and its own object model. As stylesheets arrive, each is tokenized and parsed into style rules — selectors plus declaration blocks — and the collection of parsed sheets (UA styles, author styles, inline styles) forms the **CSS Object Model**. It's the structure the style system will walk in the next pipeline stage (Lesson 3) to compute each element's final style, and it's what you touch from JS via `document.styleSheets` and `getComputedStyle`.

The load-bearing fact about CSSOM at this rung: **stylesheets are render-blocking by default.** The browser refuses to paint anything governed by a pending stylesheet, because painting with incomplete style information would show unstyled content that visibly re-styles when the CSS lands — the flash of unstyled content (FOUC). Browsers chose "show nothing yet" over "show something wrong." So your first paint waits on the slowest render-blocking stylesheet in `<head>`, even though the DOM underneath may be fully built.

You can scope this cost. A `<link rel="stylesheet" media="print">` or `media="(min-width: 60em)"` that doesn't match the current environment is still downloaded (at low priority) but is **not** render-blocking. That's the mechanism behind the classic pattern of splitting critical from non-critical CSS, and behind the `media="print" onload="this.media='all'"` async-CSS trick. The `blocking="render"` attribute exists to make the opposite statement explicitly — "do not render until this is ready."

One more CSSOM trap worth naming now because it's invisible in markup: `@import url(other.css)` inside a stylesheet. The importing sheet must download and parse before the browser even learns `other.css` exists — a serialized, scanner-invisible waterfall. Prefer multiple `<link>` tags, which the preload scanner sees in parallel.

```mermaid
flowchart TD
    HTML[HTML bytes] --> TOK[Tokenizer] --> TREE[Tree builder] --> DOM[DOM tree]
    CSS[CSS bytes] --> CTOK[CSS parser] --> CSSOM[CSSOM]
    DOM --> RENDER{First render}
    CSSOM --> RENDER
    SCRIPT["classic &lt;script&gt;"] -. "pauses" .-> TREE
    CSSOM -. "gates execution of" .-> SCRIPT
    RENDER --> NEXT["style recalc → layout → paint (later rungs)"]
```

**Caption: DOM and CSSOM are built by separate parsers and BOTH must be ready before first render; scripts pause DOM construction and are themselves gated on the CSSOM.**

### What this rung hands to the next

At the end of this stage the browser holds two trees: a (possibly partial) DOM and a CSSOM. Neither says anything yet about what any element *looks like* — that's Lesson 3's job (selector matching, computed style, the layout tree). What you should carry forward is the discovery model: everything downstream can only be as fast as the moment each byte was *requested*, and the preload scanner plus your markup decide those moments.

## The workflow (copy this)

A repeatable audit for the parsing/discovery stage of any page:

1. **Open DevTools → Network, disable cache, throttle to a slow profile** (e.g. "Slow 4G"). Throttling stretches the waterfall so ordering problems become visible.
2. **Reload and read the waterfall top-down.** The HTML document is row one. For each subsequent critical resource ask: *when did its request start, and what discovered it?* Hover the Initiator column — "index.html (parser)" vs a JS file vs "preload" tells you who found it.
3. **Find the parser-blocking scripts.** Filter to JS; any classic `<head>` script without `defer`/`async`/`module` is pausing DOM construction. Decide for each: can it be `defer` (almost always yes for app code), `async` (independent third-party), or moved/removed?
4. **Find the render-blocking CSS.** Filter to CSS; every default `<link rel="stylesheet">` gates first paint. Check for `@import` chains (a CSS file initiating another CSS file in the waterfall — a red flag). Check whether any sheet could carry a non-matching `media` attribute.
5. **Hunt late-discovered critical resources.** Look for requests that start suspiciously late with a JS or CSS initiator: hero images from CSS `background-image`, fonts, JS-injected bundles. Each one is invisible to the preload scanner.
6. **Fix discovery, in order of preference:** put the resource in markup (an `<img>` beats a background-image for LCP content) → `<link rel="preload">` in `<head>` → Early Hints/`Link` header. Re-run and confirm the request's start time moved left.
7. **Verify with a Performance-panel trace** that DOM construction (long "Parse HTML" blocks interrupted by "Evaluate Script") got shorter or better-parallelized, not just reshuffled.

## Produce the artifact

Build a **two-version discovery-gap demo** and a waterfall comparison proving you can see the preload scanner's blind spots.

1. Create `slow.html`: in `<head>`, a classic `<script src="app.js">` *after* a `<link rel="stylesheet" href="style.css">`; make `app.js` a file that busy-waits ~300 ms then writes to the console; in `style.css`, set a full-viewport `background-image: url(hero.jpg)` on a `.hero` div (use any large local image); below the script, put a paragraph of visible text.
2. Create `fast.html`: same content, but the script gets `defer`, the hero becomes a real `<img src="hero.jpg">` (or keeps the background-image plus `<link rel="preload" href="hero.jpg" as="image">` — try both variants).
3. Serve them locally (any static server), open DevTools → Network with "Slow 4G" throttling and cache disabled, and load each.
4. Capture both waterfalls. Annotate the screenshots (or a written table): for `hero.jpg` and `app.js` in each version, record **request start time** and **initiator**.
5. Write a five-line explanation of *why* each request moved, in pipeline terms: which rule (parser-blocking script, CSSOM-gated execution, scanner blindness to CSS URLs) produced each gap in `slow.html`, and which mechanism (defer, markup visibility, preload) closed it in `fast.html`.

You've earned the rung when your annotation correctly attributes every timing shift to a named mechanism — not "it got faster" but "the scanner could now see it in markup, so the request started during the script's download instead of after CSSOM construction."

## Pitfalls

- **Treating "blocking" as one thing.** Scripts are parser-blocking; CSS is render-blocking; CSS is also script-execution-blocking. Fixes differ per category — `defer` does nothing for a render-blocking stylesheet, and inlining critical CSS does nothing for a parser-blocking script.
- **Hiding the LCP image from the scanner.** Putting your largest visual in a CSS `background-image`, behind a JS lazy-loader, or inside client-rendered markup delays its discovery by one or more full round-trip chains. If it's the hero, put it in an `<img>` in the server-sent HTML.
- **`loading="lazy"` on above-the-fold images.** Lazy loading exists to *defer* discovery; applying it to the first-viewport image deliberately defeats the scanner on the one image that matters most.
- **Preloading everything.** `rel="preload"` is a scalpel for scanner-invisible critical resources. Blanket-preloading resources the scanner already finds just competes for bandwidth against genuinely critical bytes and can *hurt*.
- **`@import` chains in CSS.** Each level of `@import` is a serialized, scanner-invisible network hop. Use parallel `<link>` tags or bundle.
- **Assuming `async` is strictly better than `defer`.** `async` scripts execute the instant they arrive — possibly mid-parse (pausing the parser then) and in arrival order, not document order. For anything with dependencies or DOM expectations, `defer` is the safe default.
- **Forgetting inline scripts wait for CSS too.** A tiny inline `<script>` after a big stylesheet still can't run until the stylesheet is down and parsed — people burn hours "optimizing" the script when the stylesheet is the gate.
- **Using `document.write` at all in new code.** It's the reason classic scripts must block, it can blow away the document if called after load, and it defeats speculative work.

## Terms used

- **Tokenizer** — spec-defined state machine converting the HTML character stream into tokens (tags, text, comments).
- **Tree builder** — consumes tokens and constructs DOM nodes according to HTML's insertion rules, including error recovery.
- **DOM (Document Object Model)** — the live tree of nodes representing the parsed document, mutable from JavaScript.
- **CSSOM (CSS Object Model)** — the parsed object model of all stylesheets; input (with the DOM) to style computation.
- **Parser-blocking** — pauses DOM construction; the behavior of classic scripts.
- **Render-blocking** — allows parsing but gates first paint; the default behavior of stylesheets.
- **Preload scanner / speculative parsing** — lightweight lookahead scanner that discovers fetchable URLs in raw markup and starts speculative downloads while the primary parser is busy or blocked.
- **`defer` / `async`** — script attributes: parallel download with execution after parsing in order (`defer`) vs execution on arrival in arrival order (`async`).
- **FOUC (flash of unstyled content)** — visible re-style when content paints before its CSS applies; the failure mode render-blocking CSS exists to prevent.
- **`document.write()`** — legacy API that injects markup at the current parse position; the core reason classic scripts must block the parser.
- **`rel="preload"`** — a markup hint that makes a scanner-invisible resource visible for early fetch.

## Going deeper

- **"Inside look at modern web browser," part 3 ("Inner workings of a Renderer Process")** — Mariko Kosaka, Chrome Developers blog. The canonical narrative of parsing inside the renderer process, including why scripts block and how the browser looks ahead.
- **"Don't fight the browser preload scanner"** — Jeremy Wagner, web.dev. The definitive practical treatment of what the scanner sees, what defeats it, and how to measure the damage.
- **WHATWG HTML Standard, § "Parsing HTML documents"** — the actual tokenizer states and tree-construction insertion modes, including full error-recovery rules. Skim it once to internalize that *all* of this is specified, not heuristic.
- **web.dev, "Critical rendering path" learning module (Ilya Grigorik's original CRP material, since updated)** — DOM + CSSOM construction and render-blocking behavior, with the render-tree framing this guide refines in Lessons 3-4.
- **MDN: `<script>` element (`defer`, `async`, module scripts), `document.write()`, and "Populating the page: how browsers work"** — precise reference semantics for every attribute combination discussed here.

## Check yourself

1. A classic `<script src>` sits after a `<link rel="stylesheet">` in `<head>`. Walk through exactly what is blocked on what, and why the stylesheet ends up delaying DOM construction even though CSS "doesn't block parsing."
2. Name three kinds of resources the preload scanner cannot discover, and for each, the mechanism you'd use to restore early fetching.
3. What two language-level capabilities of classic scripts force the parser to stop for them?
4. Why do browsers block rendering on pending stylesheets instead of painting with whatever styles have arrived? What attribute lets a stylesheet opt out of render-blocking, and under what condition?
5. Contrast `defer` and `async` on three axes: parser impact, execution timing, and execution order.

<details><summary>Answers</summary>

1. The parser pauses at the script (classic scripts are parser-blocking). Before the script can execute, the browser must finish downloading and parsing the stylesheet, because the script might read computed styles that depend on it (script execution is CSSOM-gated for preceding sheets). So: parsing waits on the script, the script waits on the CSS — the stylesheet transitively blocks DOM construction through the script.
2. (a) Resources referenced from CSS — `background-image` URLs, `@font-face` fonts — restore with `<link rel="preload">` or, for LCP images, move them into an `<img>` in markup. (b) JS-injected resources — dynamically created scripts, client-rendered images — restore with preload/Early Hints or server-render the markup. (c) `@import`-ed stylesheets — replace with parallel `<link>` tags or bundling. (Also acceptable: lazily-loaded above-fold images — remove `loading="lazy"`.)
3. `document.write()` can insert markup at the current parse position, so the parser can't know the rest of the input until the script runs; and scripts get synchronous DOM access with a guarantee of seeing the document exactly as parsed so far, which continued tree-building would violate.
4. Painting with partial CSS would show unstyled content that visibly re-styles when the CSS lands (FOUC); browsers chose delayed-but-correct over fast-but-wrong. The `media` attribute: a stylesheet whose media query doesn't match the current environment is still fetched (low priority) but is not render-blocking.
5. `defer`: never pauses the parser; executes after parsing completes, before `DOMContentLoaded`; preserves document order. `async`: doesn't pause the parser during download, but executes the moment the download finishes — pausing parsing if it's still in progress; execution order is network-arrival order, not document order.

</details>

## TL;DR

- HTML parses incrementally — bytes → characters → tokens → DOM — and the page can render from a partial DOM; parsing never errors, because recovery is fully specified.
- Classic `<script>` tags are **parser-blocking**: download + execute serially, DOM frozen, because `document.write` and synchronous DOM access make anything else unsound.
- Script execution additionally waits for the CSSOM of preceding stylesheets — so CSS can transitively block parsing through a script.
- `defer` = parallel download, execute after parse, in order (default choice); `async` = execute on arrival, order unguaranteed; modules are deferred by default.
- The **preload scanner** reads raw markup ahead of the blocked parser and speculatively fetches `src`/`href` resources, keeping the network busy.
- The scanner is blind to CSS-referenced URLs, JS-injected resources, and `@import` — those become late-discovery waterfalls; fix with markup visibility or `rel="preload"`.
- CSS is **render-blocking**, not parser-blocking: DOM keeps building, but first paint waits for render-blocking CSSOM to avoid FOUC.
- Non-matching `media` attributes make stylesheets non-render-blocking; `@import` chains are serialized and invisible — avoid.
- Output of this stage: two trees, DOM + CSSOM, handed to style recalc (next rung); discovery timing set here bounds everything downstream.

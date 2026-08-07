# Extending the Platform Without Fighting It

> Supported seams versus off-seam debt, and the upgrade treadmill made concrete through the Optimizely CMS 13 breaking-change set.

**Tier:** Expert
**Lesson handle:** content-management-systems/L09-extending-without-fighting-the-platform

## Intuition

Think about a rented apartment with a landlord who explicitly allows certain modifications. You can hang pictures using the wall anchors the building supplies, because there are marked stud locations and the lease says picture hooks are fine. You can put up shelving on the track system bolted into the wall in the hallway closet, because that track exists precisely so tenants can add shelves without drilling into anything structural. Those are the sanctioned seams — places the building was designed to be extended, with a contractor standing behind the design.

Now imagine a different tenant who runs a wire through a gap behind the baseboard to power a second outlet, because the outlet placement was inconvenient and this worked. It works fine — until the building does a renovation, opens the wall for a code-mandated upgrade, finds a wire nobody documented, and now the "simple" renovation is a rewiring job with an electrician who has to reverse-engineer what that wire was even doing. The tenant didn't do anything malicious. They found a gap, and the building let them reach it, and it worked, right up until the day the building changed underneath them.

A CMS is that building. Every platform ships a deliberate, documented, *supported* set of extension points — the wall anchors and the shelving track — where the vendor has made a promise: build here, and we will carry your code forward across upgrades, or at minimum warn you clearly when we can't. Everything else is reachable but unsupported — internal classes you can subclass because nothing stops you, database tables you can query directly because the connection string is right there, private methods you can invoke via reflection because .NET doesn't actually enforce "private" against a determined caller. That code works. It works today, it may work for years. And then a major version arrives, the vendor renovates a wall they never promised not to touch, and every wire you ran through the gap becomes a debugging session with your name on it.

The skill this rung teaches is not "avoid customizing the platform." Customization is the entire point of buying an extensible system instead of a static site generator. The skill is telling the two kinds of extension apart *before* you write the code, because that judgment is the only thing standing between a routine minor-version bump and a rewrite disguised as an upgrade.

## What's actually happening

### The seam is a promise, not a capability

It is tempting to define "supported extension point" as "anything the API lets me do." That definition is wrong, and it is wrong in a way that costs real money later. A platform's public API surface is much larger than its *supported* surface, because reflection, internal-but-not-private members, undocumented service registrations, and raw database access are all technically reachable. What makes something a seam is not reachability — it's that the vendor documented it as an integration point, versions it deliberately, and treats breaking it as a breaking change they owe you a migration note for.

On a coupled .NET CMS, the recognizable seams tend to cluster around a handful of jobs the platform explicitly wants you to hook into:

- **Service registration at startup** — dependency injection is how the platform expects you to swap or extend its internals. If there's a documented extension method for registering your own implementation of an interface the platform defines, that's a seam. If you're reaching into the built container after the fact to replace a registration nobody told you that you could replace, that's off-seam, no matter how clean the code looks.
- **Content events** — hooks that fire around the content lifecycle (something is about to publish, something was published, something moved, something was deleted). These exist specifically so you can drive side effects — search indexing, cache invalidation, notifications — without forking the publish pipeline itself.
- **Scheduled jobs** — a documented mechanism for recurring background work, so you're not hand-rolling a `Timer` against internal APIs nobody promised would stay stable.
- **Custom property types and editor UI** — the platform expects third parties to add new field kinds and new editing widgets; that's how the ecosystem of plugins exists at all.
- **Custom routing and URL segment handling** — a documented way to teach the platform's router about URL shapes it doesn't know natively.
- **Search integration** — an interface the platform expects you to implement against a search provider of your choice, rather than a hardcoded assumption about which engine is in play.

Every one of those is a seam because the vendor built an interface, documented it, and — implicitly or explicitly — committed to versioning it deliberately rather than letting it drift as a side effect of some unrelated internal refactor.

### Content events: the seam with a trap built into it

Content events deserve their own warning, because they're a supported seam that still punishes the careless. Most content-lifecycle systems distinguish between an event that fires *during* the publish (call it a "publishing" phase — before the transition commits) and one that fires *after* it (a "published" phase — after the transition is final). The first kind typically runs inside the transaction: it can inspect the content, sometimes mutate it, sometimes cancel the whole operation if something is wrong. The second kind runs after the fact: the publish already happened, and the handler is reacting to something that is now true, not gating whether it becomes true.

That distinction is a seam-level design decision by the platform, and it is easy to get backwards. Put slow I/O — an outbound HTTP call to a third-party search index, a synchronous email send, a call to a partner API — inside the *during* handler, and you have just made every editor's publish click block on that I/O. Do it enough times across enough handlers and publishing becomes a coffee-break activity, and editors start avoiding it, which quietly defeats the entire cadence-decoupling promise from rung 1. The fix isn't to avoid the seam — it's to know which phase you're in and put anything slow in the "after" phase, or better, hand it off to the scheduled-job seam so it runs asynchronously.

### Off-seam code: not malicious, just uninsured

Off-seam code rarely looks reckless while you're writing it. It looks like the pragmatic move. A base class exposes a method that happens to be `protected` instead of `private`, so you override it to get behavior the documented extension points don't offer. A content type's underlying storage happens to be queryable directly, so you write a report against the raw tables instead of going through the platform's content API, because it's ten times faster to write and the platform's query API doesn't expose the join you need. A property on an internal class happens to be public because the original author didn't think about it, so you read it via reflection because the supported API doesn't surface that value.

None of that is wrong in the sense of "broken." It's wrong in the sense of "uninsured." The vendor has made you no promise about that surface. It can be renamed, sealed, deleted, or reorganized in *any* release — not just a major one — because from the vendor's side of the fence, nothing you can see was ever a contract. When it changes, there is no migration guide for it, because nobody on the vendor's side thought of it as a feature they shipped. You find out it broke when your CI fails after an upgrade, or worse, when it silently does the wrong thing in production because the shape changed but the type still compiled.

```mermaid
flowchart TD
    A["Something the platform lets you reach"] --> B{"Is it documented as an<br/>extension point, with its own<br/>versioning promise?"}
    B -- Yes --> C["Supported seam"]
    B -- No --> D{"Are you relying on internal<br/>naming, internal structure,<br/>or reflection to reach it?"}
    D -- Yes --> E["Off-seam<br/>(works today, no promise tomorrow)"]
    D -- "No, it's just faster/easier<br/>than the documented way" --> F["Off-seam by convenience<br/>(the riskiest kind — no technical<br/>reason it had to happen)"]
    C --> G["Upgrade cost: read release notes,<br/>follow the migration guide if one exists"]
    E --> H["Upgrade cost: unknown until<br/>it breaks, then archaeology"]
    F --> H
```

The third branch in that diagram is worth sitting with. Off-seam-by-necessity happens when the platform genuinely doesn't expose what you need and you have no other path. Off-seam-by-convenience happens when a seam exists, but the off-seam route was faster to write, so you took it anyway. The second kind is the one worth catching in code review, because it's pure, avoidable, compounding debt — you paid nothing extra to do it right, and you're choosing not to.

### The upgrade treadmill is where the invoice arrives

Here is the part that makes the seam/off-seam distinction more than a taste preference: a major-version upgrade is exactly the moment the platform is allowed to renovate anything it never promised to preserve. A well-worked example, because it is concrete rather than hypothetical, is Optimizely's move to CMS 13 (GA 31 March 2026; latest `EPiServer.CMS.Core` at 13.1.1, released 30 July 2026). None of what follows is exotic or edge-case — it is the documented shape of what a real major upgrade demands, and every item on it is a place where off-seam code gets caught out while seam-based code mostly just needs a recompile and a read of the migration notes.

- **The runtime moved.** CMS 13 requires .NET 10. That's not a nuget bump — it changes the `.csproj` target framework, and it cascades into Docker base images and CI/CD pipeline configuration that nobody thinks of as "CMS code" until it's the thing blocking the deploy. Notably, CMS 12 also fully supports .NET 10, and Optimizely directs CMS 12 customers to target it for new projects too — so the runtime move is not itself an argument for or against upgrading to 13, it's simply mandatory groundwork either way, made urgent by .NET 8 and .NET 9 both reaching end of support on 10 November 2026 while .NET 10 is the LTS release.
- **The package graph was restructured.** Packages that used to be bundled were split apart, and packages that used to be separate were folded together, with `EPiServer.CMS.Core` becoming an umbrella metapackage over the pieces. If your build assumed a particular package brought in a particular assembly transitively, that assumption is exactly the kind of thing that isn't a documented contract — it's an implementation detail of how the packages happened to be organized, and reorganizing it is well within the vendor's rights on a major version.
- **Where you register services moved.** The extension methods you call at startup to plug your own implementations into the container shifted namespace. This is a seam — it's the *documented* way to register services — so the fix is mechanical: update the `using` statement, recompile. Compare that to an off-seam approach that reached into the container's internals directly; that code has no equivalent one-line fix, because there was never a promise about what those internals looked like.
- **The serialization and DI underpinnings changed.** A JSON library swap and a change to which container the platform builds on are the kind of foundational shift that off-seam code notices immediately, because anything that depended on a specific serializer's quirks or a specific container's specific behavior around registration order stops behaving the same way, sometimes without throwing an exception — it just silently serializes differently.
- **Some features were removed outright**, not deprecated-with-warning, not shimmed — gone. If a site built real functionality on top of one of those removed features, that isn't an upgrade task anymore. It's a redesign task, because there is no compatibility seam to lean on; the platform simply stopped offering the capability.
- **A core architectural concept was superseded.** The old way of describing "which site is this request for" was replaced with a different concept entirely, with new interfaces standing in for the old services. Any multi-site logic that assumed the old shape takes a direct hit, and — tellingly — this is presented as a *documented* migration, which is exactly what marks it as a seam that moved rather than a landmine that detonated. You get a map. You still have to walk the path, but you get a map.
- **A dependency the search feature relied on is no longer supported on this major version at all**, and the documented path forward is to reimplement search against a different provider, with a migration SDK offered specifically to ease that transition. That is the platform being honest about a hard boundary rather than leaving you to discover it by trial and error — which is the entire difference this rung is trying to teach you to value.

Notice the pattern across every one of those bullets: the ones that hurt in a *predictable, budgetable* way are the ones the vendor documented as changing. The ones that hurt in an *unpredictable, un-budgetable* way are the ones nobody promised anything about in the first place — which is precisely the off-seam surface. A senior engineer reading a major-version changelog isn't asking "how much changed." They're asking "how much of what changed was something I was relying on that I was never promised."

### Two upgrade paths through the same changelog

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Seam as Seam-based code<br/>(DI registration, content events,<br/>scheduled jobs, custom routing)
    participant OffSeam as Off-seam code<br/>(reflection, internal types,<br/>raw table queries)
    participant Vendor as Vendor major-version release

    Vendor->>Dev: Publish release notes + migration guide
    Dev->>Seam: Read migration guide section for this seam
    Seam-->>Dev: Namespace changed, method renamed,<br/>or behavior documented as different
    Dev->>Seam: Apply documented fix, recompile
    Note over Dev,Seam: Cost is bounded by the changelog

    Dev->>OffSeam: Search for any mention in release notes
    OffSeam-->>Dev: Silence, this was never a contract
    Dev->>OffSeam: Run the site anyway, see what breaks
    OffSeam-->>Dev: Compiles fine or fails at runtime,<br/>with no clue which internal change caused it
    Dev->>OffSeam: Decompile / diff internals manually<br/>to find what moved
    Note over Dev,OffSeam: Cost is unbounded, discovered by archaeology
```

That diagram is the entire argument for this rung in one picture. Seam-based code turns a major upgrade into a checklist you can execute against a document. Off-seam code turns the same upgrade into an investigation with no starting point except "the site is broken somewhere."

### Brand drift is not the same thing as breaking change

One more distinction worth making explicit, because it's easy to conflate: cosmetic renaming and structural breaking change are not the same risk. A platform's public-facing brand can drift — module URL segments, marketing names, documentation site names — independently of its actual code namespaces. Do not assume that because the *brand* changed, the *code* changed underneath it, and do not assume the reverse either. Verify each independently. A global find-and-replace based on a brand rename, applied to actual namespaces that never moved, is its own kind of self-inflicted breakage — one this rung's discipline should also prevent, because it comes from the same root mistake: acting on an assumption about the platform's internals instead of checking what was actually documented as changing.

## The workflow (copy this)

This is the audit you're going to run against a real codebase — your own, or one you have access to — before you can trust any estimate of what a major upgrade will cost.

1. **Grep for the platform's extension surface.** Search the codebase for every place it implements a platform interface, subclasses a platform base class, registers a service against the platform's DI container, subscribes to a content or lifecycle event, defines a scheduled job, defines a custom property type or editor, or hooks custom routing. Build a flat list — file, line, what kind of extension it is.

2. **For each item, find out whether it's documented.** Check the platform's own documentation (not a blog post, not a Stack Overflow answer) for the interface, base class, or event you're extending. If it appears there as an intended extension point, mark it **seam**. If you can't find it documented as something third parties are meant to build against — even if it technically compiles and runs — mark it **off-seam**.

3. **For every off-seam item, write down *why* it exists.** Was there genuinely no supported way to do what you needed (off-seam-by-necessity), or was there a documented seam available and this route was just faster to write (off-seam-by-convenience)? Be honest here — this is the single most useful column in the whole inventory, because it tells you which off-seam items are worth the effort to migrate onto a real seam *before* the next major version forces the question.

4. **Classify content-event handlers specifically by phase.** For every handler you found in step 1 that hooks a "before" versus "after" lifecycle moment, check what it actually does. Flag any "before"-phase handler doing anything that isn't fast and synchronous-safe — an outbound network call, a database write to something other than the content being published, anything that could block or fail unpredictably. Those are correctness risks today, independent of any future upgrade.

5. **Pick a real or hypothetical major-version upgrade for your platform and read its actual migration notes**, end to end, not skimmed. For every seam item in your inventory, find the line in the migration notes that tells you what changed, if anything, and note the mechanical fix. For every off-seam item, search the migration notes for any mention of the internal surface you depend on — you usually won't find one, and that absence is itself the data point: it means nobody on the vendor side is tracking whether that surface moved, so *you* have to test it directly rather than read about it.

6. **Turn the inventory into a cost estimate.** Seam items get a bounded estimate — read the note, apply the documented fix, recompile, retest. Off-seam items get an unbounded estimate — budget time to run the site against the new version and *discover* what broke, because there is no document to consult. The ratio of seam to off-seam items in your inventory is, in a very real sense, a leading indicator of how expensive your next major upgrade will be, months or years before that upgrade is announced.

## Produce the artifact

The deliverable is the inventory itself, and the estimate it produces: **a table of every extension point in a real CMS codebase, classified as seam or off-seam (with off-seam split into necessity versus convenience), followed by a cost estimate for a named major-version upgrade that is derived from that table rather than guessed.**

A strong artifact does three things a weak one won't. First, every row cites *where* the seam/off-seam judgment came from — a specific page or section of platform documentation for seam items, and an honest "could not find this documented as an extension point" for off-seam items, not a gut feeling. Second, the off-seam-by-convenience rows are called out separately from off-seam-by-necessity rows, because those are different problems with different fixes: convenience items can often be migrated onto an existing seam *today*, at low cost, before any upgrade forces the issue; necessity items are the ones worth raising with the platform vendor or its community, because they reveal a genuine gap in the supported surface. Third, the cost estimate is visibly derived from counting rows, not asserted — "fourteen seam items, each a documented rename or namespace move, roughly a day; six off-seam items, unknown, budget a week per item for investigation and rewrite" is a defensible estimate a project manager can plan against. "The upgrade will probably take two sprints" is not.

If you can also point to one off-seam-by-convenience item in your own inventory and say, concretely, "here's the seam I should have used instead, and here's roughly what it would take to move onto it now, before the next major version makes me do it under deadline pressure" — you've internalized the actual point of this rung: the judgment is worth having *before* the upgrade, not during it.

## Pitfalls

**Treating "it compiles against the public API" as proof it's a seam.** Public visibility in .NET (or any language) is a compiler-enforced boundary, not a vendor promise. A class or method can be `public` purely because nobody thought to make it internal, with zero intention that third parties build on it. The only reliable signal is documentation: did the vendor describe this as something you're meant to extend? If the answer is "I don't know, I just found it and it worked," treat it as off-seam until proven otherwise.

**Assuming a minor version is automatically safe and a major version is automatically dangerous.** Vendors do sometimes break undocumented surfaces in minor or even patch releases, precisely because those surfaces were never covered by their versioning promise in the first place — semantic versioning is a promise about the *documented* API, not about literally everything reachable from your code. Off-seam code can break on any release. That's exactly why it's the riskier category, independent of which version number changed.

**Putting slow work in a "before publish" event handler because it was the first hook you found.** Covered above, but worth repeating as a standalone pitfall because it's so easy to fall into: the first event you find in the documentation that fires "when this happens" is not automatically the right one for background work. Check whether it runs inside the operation (blocking, can fail the transaction) or after it (non-blocking, reactive) before you decide what belongs there.

**Doing a global rename based on a marketing or brand change.** When a vendor renames a product, a marketing site, or a URL segment, it is tempting to assume the underlying code namespaces followed along and to do a sweeping find-and-replace across your codebase to "match." Verify independently whether the actual namespaces, package names, and API surface changed, or only the brand-facing name did. Acting on the assumption that they moved together, without checking, is how you introduce a real breaking change into your own codebase that the vendor never asked for.

**Treating "no formal end-of-life has been announced for this version" as "no urgency."** A platform vendor declining to announce a hard EOL date for an older major version does not mean the clock isn't running. The runtime underneath it might have its own, entirely separate, published end-of-support date, and a platform that still runs on an unsupported runtime is a security liability with a date attached, regardless of what the platform vendor itself has or hasn't said about the platform version.

**Skipping the inventory because "we don't have that much custom code."** The inventory step feels like overhead on a codebase you already know well, so it gets skipped, and the first time anyone actually enumerates the seams is mid-upgrade, under deadline pressure, discovering off-seam code by watching things fail. The entire value of the inventory is that it happens *before* the pressure, when you can still make calm decisions about which off-seam items to migrate first.

## Terms used

- **Seam (supported extension point)** — an interface, base class, event, or hook the platform documents as intended for third-party extension, and commits to versioning deliberately rather than letting change as a side effect of unrelated internal work.
- **Off-seam code** — code that depends on platform surface (internal types, reflection, raw storage access, undocumented behavior) that was never documented as an extension point, and therefore carries no vendor promise about staying stable across releases.
- **Off-seam-by-necessity** — off-seam code written because no supported seam existed for the need at the time.
- **Off-seam-by-convenience** — off-seam code written despite a supported seam existing, because the unsupported route was faster or easier to write.
- **Content events** — hooks that fire around the content lifecycle (publishing, published, moved, deleted) so custom code can react to or, in some phases, influence those transitions without modifying the platform's own pipeline.
- **Before-phase handler** — a lifecycle event handler that runs during an operation, before it commits, and can typically inspect, mutate, or cancel it.
- **After-phase handler** — a lifecycle event handler that runs once an operation has already committed, purely reactive, unable to change what already happened.
- **Migration guide** — vendor-published documentation accompanying a version, especially a major version, that enumerates what changed on the documented (seam) surface and how to adapt to it.
- **Runtime lifecycle** — the support timeline of the underlying language runtime or framework a platform runs on, tracked separately from the platform vendor's own version support policy.
- **Upgrade treadmill** — the recurring, ongoing cost of keeping a platform-dependent codebase current with the vendor's release cadence, distinct from the one-time cost of any single upgrade.

## Going deeper

This rung turned "customizing the platform" from a binary (did it work or not) into a graded judgment call (was it ever promised to keep working), and used a real major-version changelog to show what that judgment is worth in practice. The next and final rung is where that judgment feeds into the biggest decision of all — not how to extend a platform, but whether to choose it, and how to defend that choice years later.

- [Choosing, and Living With the Choice](./L10-choosing-and-living-with-the-choice.md) takes the seam/off-seam discipline from this rung and applies it at the scale of the whole platform decision — because the cost of a platform, honestly priced, includes exactly this kind of upgrade treadmill, not just the licence fee.
- [Content Types as Code](./L02-content-types-as-code.md) is where the platform's most heavily used seam — the content type itself — was introduced; the same judgment about what's a promise versus what's an implementation detail applies to how you extend a content type's behavior, not just its shape.
- [Delivery, Caching, and Invalidation](./L08-delivery-caching-and-invalidation.md) is where content events showed up first, driving cache invalidation; this rung is the deeper treatment of what makes those handlers safe to write.
- For the guide's full route and how these ten rungs fit together, see [../_index.md](../_index.md) and [../concepts.md](../concepts.md).

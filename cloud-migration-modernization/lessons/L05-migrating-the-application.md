# Migrating the application — .NET Framework to modern .NET

> The database migration is a weekend. The application migration is where you find out what the last ten years of shortcuts actually cost.

**Tier:** Intermediate
**Lesson handle:** L05-migrating-the-application

## TL;DR

- The target is **.NET 10** — current LTS, released Nov 11 2025, supported through Nov 14 2028. Don't target .NET 8 or .NET 9: both end support Nov 10 2026, and .NET 9 was never LTS in the first place (18-month STS release).
- Tooling just shifted under you: the free **.NET Upgrade Assistant** is being de-emphasized in favor of the **GitHub Copilot app-modernization agent** (bundled with Visual Studio 2026 / VS 2022 17.14.16+) — which is gated behind paid Copilot SKUs. Know this before you scope the engagement's tooling budget.
- Most of the mechanical work — `packages.config` → `PackageReference`, old-style csproj → SDK-style, `web.config` → `IConfiguration` — is genuinely mechanical, and increasingly automatable. Budget your judgment for the parts that aren't.
- Some things don't port. They rewrite. WCF server-side, WebForms, AppDomains, .NET Remoting, and `System.Drawing` off Windows are the five you need to spot on day one, because they change the shape of the whole estimate.
- Hosting target follows from how much of the app you actually modernized: fully cross-platform ASP.NET Core goes to **App Service (Linux)** or **Container Apps**; anything still holding onto IIS modules, COM interop, or Windows auth quirks goes to **App Service Windows Containers**, Windows VMs, or **AKS with Windows node pools**.
- Hard negative worth memorizing: **Azure Container Apps does not support Windows containers**, and Microsoft has made no roadmap commitment that it ever will. If someone hands you a Windows-only app and asks for Container Apps, that's the moment to speak up.
- The rewrite-vs-shim question is really a rewrite-vs-retire question in disguise for some apps. Don't let "modernize" become the automatic answer before you've asked whether the capability is still needed at all.

## Intuition

Think of the application migration like renovating a house built in the 1980s while a family still lives in it. Some of it is trivial — swap the light fixtures, repaint, replace the thermostat. New parts snap into old sockets, nobody notices, life goes on. That's `packages.config` → `PackageReference`, that's the analyzer warnings, that's most of the plumbing under `web.config`.

Then you get to the load-bearing wall. The house has knob-and-tube wiring (WCF server-side) that worked fine in 1985 and is now a fire code violation nobody will insure. You don't "port" knob-and-tube wiring to modern code — you rip it out and run new wire. The house has a room addition that was framed directly onto the foundation without a permit (WebForms' page lifecycle, ties into IIS at a level nothing else can replicate) — there is no incremental fix, you tear that wing down and build a new one in its place, hopefully on the same footprint so the family barely notices the disruption.

And critically: the contractor's toolbox just changed. The free tool you always reached for is being retired to the back of the truck, and the shiny new automated tool that does more of the work for you costs a subscription. That's a real conversation to have with whoever's paying, not a footnote.

## What's actually happening

### The target, and why it's not negotiable

.NET 10 shipped November 11, 2025 as the current LTS, supported through November 14, 2028. That three-year support window is the whole reason LTS releases exist — you migrate onto one, and you get years before you have to think about this again. .NET 8 and .NET 9 both go end-of-support November 10, 2026, which by the time most engagements using this guide are underway is uncomfortably close. .NET 9 in particular was never an LTS release — it's an 18-month Standard Term Support (STS) release meant for teams who want to stay current and don't mind upgrading every year and a half. Never recommend .NET 9 as a migration target. If someone on the client side proposes it because "it's newer," that's your signal to explain LTS vs. STS before the decision gets made for the wrong reason.

### The tooling shift you need to know cold

For years the answer to "how do I upgrade a .NET Framework project" was the free .NET Upgrade Assistant — a CLI tool and VS extension that analyzed a project, rewrote the csproj, and flagged incompatible APIs. That tool is being de-emphasized. In Visual Studio 2026 it's still technically present and re-enablable in options, but it ships **disabled by default**, which is a strong signal about where Microsoft wants you looking instead.

The replacement is the **GitHub Copilot app-modernization agent**, bundled with Visual Studio 2026 and VS 2022 17.14.16+. It does more than the old tool: it analyzes the codebase, produces a step-by-step upgrade plan you can review before anything changes, and then applies and can commit the automated fixes. It's a genuinely more capable tool.

It is also gated behind paid Copilot SKUs (Pro, Pro+, Business, Enterprise) — there is no free tier that gets you this workflow. This has been a real point of community friction: a capability that used to be free-with-Visual-Studio now requires a subscription tier on top. For you as the person scoping the engagement, this is a line item, not a footnote. If the client's dev org doesn't already have Copilot seats provisioned for the team doing the modernization work, that's a procurement conversation that needs to happen before the timeline gets built, not discovered mid-sprint when someone can't run the tool. Where the exact SKU gating lands (whether a given lower tier includes the agent) is something to verify against current Microsoft docs at engagement time rather than assume — this shifts.

Practically: plan to use both. The legacy Upgrade Assistant (re-enabled) or the `dotnet-upgradeassistant` CLI can still get you through purely mechanical steps if budget is tight. The Copilot agent earns its cost on larger or messier codebases where the step-by-step plan and automated-fix-with-review loop save real senior-engineer hours.

### The mechanical layer — genuinely mechanical, mostly

Four things happen in a straightforward .NET Framework 4.x → modern .NET upgrade, and none of them require rewriting business logic:

**`packages.config` → `PackageReference`.** The old format lists NuGet packages in a separate XML file with no version resolution logic of its own; the new format lives inline in the csproj and understands transitive dependency resolution the way the SDK expects. This conversion is mechanical but not risk-free — you will occasionally uncover a package that was pinned to an old version specifically to work around a bug that got fixed three major versions ago, and unpinning it changes behavior. Read the pin's git blame before you delete it.

**Old-style csproj → SDK-style csproj.** The old format enumerated every single file in the project explicitly (`<Compile Include="Foo.cs" />` times three hundred). SDK-style uses implicit globbing — anything under the folder is included unless excluded. This is where you find the orphaned `.cs.bak` file someone left in the folder in 2019 that's about to get silently compiled into the build for the first time in years. Check the glob output against the old explicit list before you trust it.

**`web.config` → `IConfiguration`.** `web.config`'s `<appSettings>` and `<connectionStrings>` sections map conceptually to `appsettings.json` plus the `IConfiguration` abstraction, but the shift is bigger than a file format change — it's a shift from a static, IIS-owned configuration model to a layered, environment-aware one (`appsettings.json` → `appsettings.{Environment}.json` → environment variables → user secrets → Key Vault). This is also your opportunity to get connection strings and secrets out of a config file that's been checked into source control since 2014 and into actual secret management — worth raising even if it's not strictly in scope, because you'll trip over it anyway.

**Analyzers.** The .NET SDK and the upgrade tooling both run analyzers that flag API usage that's obsolete, moved namespaces, or behaves differently on modern .NET. Don't just fix the ones that block compilation — read the ones that compile-but-warn. Those are usually where behavior quietly changed (string comparison culture defaults, `DateTime` handling, JSON serializer differences between `Newtonsoft.Json` and `System.Text.Json`) and where a "successful" migration ships a subtle correctness bug that a compiler can't catch but a test suite might, if you have one.

### The hard stops — these are rewrites, not ports

This is the part of the estimate that actually matters, because these five items don't compress with better tooling. No AI agent and no upgrade assistant makes these mechanical, because there is no equivalent API to map to — the capability itself doesn't exist on modern .NET, by design.

**WCF, server-side.** Windows Communication Foundation's server-side hosting model isn't supported on modern .NET — full stop, there's no `Microsoft.WCF.Core` waiting for you. You have two real paths. **CoreWCF** is a community-maintained, ASP.NET-Core-hosted compatibility layer that lets existing WCF service contracts keep running with minimal code change — treat it explicitly as a bridge, not a destination. It buys you time to migrate callers off SOAP, it is not where you want to still be in three years. The real destination is **gRPC** (for internal service-to-service calls, when you control both ends) or **ASP.NET Core Web API / minimal APIs** (when you need broader interoperability or the caller can't easily consume gRPC). Decide which by asking who calls this service and whether you can coordinate a client-side change with them.

**WebForms.** There is no modern-.NET equivalent, period. WebForms' entire model — the page lifecycle, ViewState, server controls, the way postbacks work — has no runtime on modern .NET. This is a full front-end rewrite to Razor Pages, Blazor, or MVC. Because it's a rewrite, it's the item most likely to make someone propose the strangler fig pattern (see [L07](./L07-strangler-fig-incremental.md)) rather than a big-bang cutover — you can put a routing layer in front and migrate page-by-page while the old WebForms app keeps serving what hasn't moved yet.

**AppDomains.** .NET Framework used AppDomains for isolation — running untrusted or unstable code in a sandbox within the same process, with its own security boundary and its own remoting channel back to the host. Modern .NET's answer is `AssemblyLoadContext`, and it is *not* a drop-in replacement — it covers assembly loading/unloading and version isolation, but not the security sandbox or the remoting model AppDomains provided. If your app used AppDomains for plugin isolation, you get an equivalent for "load and unload assemblies." If it used AppDomains as a security boundary, you don't get that back, and you need a different isolation strategy entirely (a separate process, a separate container).

**.NET Remoting.** No replacement path exists. This is old enough, and dangerous enough as a technology (it does a lot of implicit binary deserialization of arbitrary types, which is a security liability on its own), that the honest answer is: retire it and rebuild the calls it made on gRPC or HTTP APIs. Don't look for a shim. There isn't one, and you don't want one.

**`System.Drawing.Common` off Windows.** This one is sneaky because it doesn't fail at compile time — it fails at runtime, and only on the target platform. `System.Drawing.Common` became Windows-only starting with .NET 6 (it depends on GDI+ via `libgdiplus`, and Microsoft made a deliberate call not to maintain cross-platform support going forward). If your app does anything with `Bitmap`, `Graphics`, or image manipulation and you migrate it to run in a Linux container, it throws `PlatformNotSupportedException` the first time that code path executes — which, if it's an infrequently-hit report-generation feature, might be weeks after go-live. There's an `EnableUnixSupport` app-context switch that re-enables the old behavior on Linux; treat it as a stopgap for a demo, not an answer for production — it's unsupported and fragile. The real fix is replacing the image-handling code with **SkiaSharp** or **ImageSharp** (Six Labors), both of which are genuinely cross-platform. Worth a footnote: a third party (Ice Tea Group) shipped a managed, ImageSharp-backed shim in November 2025 that mimics the `System.Drawing` API surface for teams that can't afford to rewrite the calling code right now — useful as a bridge, but it's not a first-party Microsoft answer, so validate it under your own load before trusting it in a regulated environment.

### The quieter hard stops — worth naming even though they're not in the same league

A few things don't make the "hard stop" list above but will bite you if you don't ask about them explicitly:

- **In-proc session state.** ASP.NET Framework apps default to storing session in the IIS worker process's memory. That's fine until you scale to more than one instance, at which point session affinity becomes a requirement you didn't have before, or you need to move session state to something out-of-process (Redis is the usual answer). Ask about session state early — it changes both the hosting story and the app code.
- **File-system and registry assumptions.** Framework apps that write to a local folder, read a mapped drive, or look something up in the registry will need that reworked for a stateless, containerized, horizontally-scaled world. Grep for `Registry.`, hardcoded drive letters, and `HttpContext.Current.Server.MapPath` before you estimate.
- **Windows Service → BackgroundService.** If part of the estate is a Windows Service doing scheduled or long-running work, the modern-.NET equivalent is a hosted `BackgroundService` (or a proper Azure Function / WebJob, depending on trigger shape). This one's a genuinely clean port in most cases — flag it as a quick win, not a hard stop.

### Where it lands: the hosting arc

The hosting decision isn't really separate from the modernization decision — it's the other side of the same coin. How much of the app you actually modernized determines where it can run.

If you did the full job — cross-platform ASP.NET Core, no lingering IIS-module dependencies, no COM interop, no Windows-auth-specific code — you get to target **App Service (Linux)** or **Azure Container Apps**, both genuinely cheaper and more elastic than a Windows-flavored host. This is the reward for doing the rewrite work on WebForms and WCF instead of shimming around it.

If the app still needs IIS modules, full Framework (because some dependency genuinely can't move to modern .NET yet), COM interop, or Windows-authentication quirks that don't translate cleanly — you're on **App Service Windows Containers**, Windows VMs, or **AKS with Windows node pools**. None of these are a failure state; they're the correct, honest answer for an app that isn't fully modernized yet, and often the right interim step in a phased plan.

The one hard negative to memorize, because it's the mistake people make when they're pattern-matching from "containers = Container Apps" without checking: **Azure Container Apps does not support Windows containers**, and there's no Microsoft roadmap commitment that it ever will — it's Linux/x86-64 images only. If an app still needs a Windows container image, Container Apps is off the table entirely, not "harder" — off the table. Route it to App Service Windows Containers or AKS with Windows node pools instead.

```mermaid
flowchart TD
    A[.NET Framework 4.x app] --> B{Fully cross-platform<br/>after modernization?}
    B -->|Yes: pure ASP.NET Core,<br/>no IIS modules/COM/Windows auth| C[App Service - Linux<br/>or Container Apps]
    B -->|No: still needs IIS modules,<br/>COM interop, Windows auth,<br/>or full Framework| D[App Service Windows Containers,<br/>Windows VMs, or AKS<br/>with Windows node pools]
    D -.->|explicitly NOT an option| E[Azure Container Apps<br/>— no Windows container support]
```
*Caption: the hosting target is a direct consequence of how completely the app was modernized — not an independent infrastructure choice.*

## The workflow (copy this)

1. **Inventory the framework-level dependencies before touching code.** Grep the solution for `System.ServiceModel` (WCF), `System.Web.UI` (WebForms), `AppDomain.CreateDomain`, `System.Runtime.Remoting`, and `System.Drawing`. This ten-minute pass tells you which hard stops you're actually facing, before you've committed to an estimate.
2. **Decide your tooling posture up front.** If the client has Copilot seats provisioned (or budget to get them), plan to run the app-modernization agent for its analysis-and-plan step even on projects you'll finish by hand — the generated plan is a useful second opinion on scope. If not, the re-enabled Upgrade Assistant or the CLI still gets you through the mechanical steps.
3. **Run the mechanical conversion first, on a branch, before you touch any hard-stop code.** `packages.config` → `PackageReference`, old-style csproj → SDK-style, target framework bumped to `net10.0`. Get this compiling (with plenty of red squiggles from missing APIs) before you start rewriting anything — it isolates "things the tool can fix" from "things a person has to think about."
4. **Triage every compiler error and analyzer warning into one of three buckets**: mechanical fix (do it now), needs a real decision (defer to step 5), or "this code shouldn't exist anymore" (flag for the app owner — see [L03](./L03-six-rs-real-decision.md) on Retire).
5. **For each hard stop, make the replacement decision explicitly and write it down** — CoreWCF-as-bridge vs. gRPC rewrite, WebForms strangler-fig vs. big-bang rewrite, SkiaSharp vs. ImageSharp. This is a design decision with tradeoffs, not a lookup table; don't let it get made implicitly by whoever happens to be typing.
6. **Convert `web.config` to layered `IConfiguration` as its own step**, and use the moment to move secrets out of source control if they aren't already out.
7. **Pick the hosting target from the modernization outcome**, not the other way around — don't let "we want Container Apps" drive a rewrite that isn't otherwise justified, and don't accept "we'll just keep it on a Windows VM forever" without asking whether that's actually cheaper than finishing the rewrite.
8. **Get it running in a lower environment on the target hosting platform before declaring the app migration done.** A green build is not evidence it runs under the new host's process model, session model, and file-system assumptions.
9. **Loop back to the database migration lesson ([L04](./L04-migrating-the-database.md)) for connection-string and data-access-layer changes** — Managed Instance vs. Azure SQL Database vs. SQL on VM affects connection resiliency patterns and sometimes ORM configuration.

## Produce the artifact

Build a **modernization scoping sheet** — one row per application (or per major dependency, if you're scoping a single large app), with these columns. This is the document that turns "we need to modernize the apps" into an estimate someone can defend to a sponsor.

| Application | Current TFM | Hard stops found | Replacement decision | Effort tier | Target host | Notes |
|---|---|---|---|---|---|---|
| ClaimsPortal | .NET Framework 4.7.2 | WebForms (front end), none in services layer | Strangler-fig rewrite to Razor Pages, seam by module | Large | App Service Linux | Front end only — API layer already ASP.NET Core |
| PricingEngine | .NET Framework 4.8 | Server-side WCF (2 contracts), `System.Drawing` for chart export | CoreWCF bridge short-term → gRPC; ImageSharp for charts | Medium | App Service Windows Containers (interim), AKS Windows later | WCF callers are 3 internal services — coordinate migration order |
| BatchReconciler | .NET Framework 4.6.1 | None found | Mechanical upgrade only | Small | App Service Linux | Good pilot candidate — low risk, proves the pipeline |
| LegacyReportGen | .NET Framework 4.5 | `System.Drawing`, hardcoded UNC paths, AppDomain plugin loading | Retire candidate — confirm with owner before scoping rewrite | TBD | N/A pending Retire decision | Last invoked 14 months ago per logs — check before investing effort |

Fill "Effort tier" from the hard-stop count and type, not from lines of code — one WCF contract with three external callers is a bigger effort tier than ten thousand lines of mechanical config conversion. The last row is the one people skip: before you scope a rewrite for an old app with a hard stop, check whether it's actually still used. That's a five-minute log check that can delete an entire line item from the estimate — see [L03](./L03-six-rs-real-decision.md) on why Retire is the highest-ROI outcome nobody proposes.

## Pitfalls

- **Treating the mechanical conversion as the whole job.** `packages.config` → `PackageReference` compiling cleanly feels like progress, and it is, but it's the easy 60% of the effort covering maybe 20% of the risk. The hard stops are the reverse ratio. Don't let early green builds set expectations for the whole timeline.
- **Assuming the Upgrade Assistant is still the free path, because that's what every four-year-old blog post says.** If you scope the engagement's tooling around the old free workflow and then discover the team needs paid Copilot seats to run the current recommended tool, that's a budget conversation happening after the plan was already sold. Have it first.
- **Shimming a hard stop instead of deciding to rewrite it.** CoreWCF and the `EnableUnixSupport` switch both exist precisely so people can defer the real decision, and both are explicitly positioned by their own maintainers as bridges, not destinations. The tell: six months post-migration, the "temporary" CoreWCF service is still there, nobody remembers it was supposed to be temporary, and it's now a permanent dependency on a community-maintained compatibility layer for a protocol the rest of the org has moved away from.
- **Discovering `System.Drawing.Common` breaks in production, not in code review.** Because it fails at runtime and only on the non-Windows platform, it slides past a Windows dev machine, a Windows CI agent if you're not testing on the actual target, and a code review that doesn't know to look for it. The tell: an obscure PDF-export or thumbnail-generation feature throws `PlatformNotSupportedException` in production weeks after a successful-looking Linux cutover.
- **Picking Container Apps for an app that still needs Windows, because "containers" sounds modern.** The tell: someone writes "Container Apps" into the target-architecture doc for an app you already know has IIS-module dependencies, before anyone's checked whether Container Apps even supports the container image type you're going to build. Catch this in the design review, not the deploy pipeline.
- **Not checking whether an app with a hard stop is even still used before scoping its rewrite.** A WebForms app with three active users and a WCF service nobody's called in a year both look identical in a dependency scan. The difference between "six-week rewrite" and "confirm with the owner, then retire" is one conversation you have to remember to have.
- **Fixing compiler errors without reading the warnings.** The migration that "just worked" and then produces subtly wrong output three weeks later — a date formatted in the wrong culture, a JSON payload serialized slightly differently because `Newtonsoft.Json` and `System.Text.Json` don't agree on every edge case — almost always traces back to an analyzer warning that got silenced or ignored during the crunch to get the build green.

## Common misconception

> "The .NET Upgrade Assistant is the standard free way to do this — it's what everyone uses."

That was true until recently. It's being de-emphasized in favor of the Copilot app-modernization agent, which is more capable but gated behind paid Copilot SKUs. Scope the tooling cost explicitly rather than assuming the free path is still the current recommended one.

> "If the old code compiles with a shim, the migration is done."

Compiling isn't the bar. CoreWCF, `EnableUnixSupport`, and third-party `System.Drawing` shims all get you to a green build without answering the actual architectural question — whether that dependency belongs in the target architecture at all. A shim is a scheduling decision (do the rewrite later), not a completed migration.

> "WCF and WebForms just need updated NuGet packages to run on modern .NET, like everything else."

They don't have a path at all on modern .NET — not a harder path, no path. This isn't a matter of finding the right package; the runtime support doesn't exist. Confusing "hard to upgrade" with "no equivalent exists" is exactly the mistake that blows up an estimate three weeks in, when what looked like a config change turns out to require a rewrite of the entire service layer.

## Check yourself

<details><summary>Why is .NET 9 disqualified as a migration target even though it's newer than .NET 8?</summary>
.NET 9 was released as a Standard Term Support (STS) release, not LTS — it gets roughly 18 months of support rather than three years, and it goes end-of-support the same day as .NET 8 (Nov 10, 2026) despite being the newer release. .NET 10 is the current LTS (through Nov 14 2028) and the only sane target for new migration work.
</details>

<details><summary>What's the practical difference between CoreWCF and a genuine WCF replacement, and why does it matter which one you pick?</summary>
CoreWCF is a community-maintained compatibility layer that lets existing WCF service contracts keep running on ASP.NET Core with minimal code change — it's explicitly a bridge for buying time, not a long-term architecture. A genuine replacement (gRPC, or ASP.NET Core Web API/minimal APIs) is a real rewrite of the service contract and its callers. Picking CoreWCF without a plan to eventually move off it means the "temporary" bridge quietly becomes permanent infrastructure nobody budgeted to maintain.
</details>

<details><summary>An app needs to keep running as a Windows container after modernization — can you deploy it to Azure Container Apps?</summary>
No. Azure Container Apps does not support Windows containers and has no roadmap commitment to add support — it's Linux/x86-64 images only. Route Windows-container workloads to App Service Windows Containers, Windows VMs, or AKS with Windows node pools instead.
</details>

<details><summary>Why does System.Drawing.Common breaking on Linux tend to surface late, rather than immediately?</summary>
It's Windows-only starting with .NET 6, but the failure is a runtime PlatformNotSupportedException, not a compile-time error — so it passes a build done on a Windows dev machine or a Windows CI agent without any warning. It only surfaces when the actual code path executes on the Linux target, which for an infrequently-used feature (report export, thumbnail generation) can be weeks after a migration that otherwise looked clean.
</details>

<details><summary>What determines whether a migrated app can target App Service (Linux) / Container Apps versus needing a Windows-based host?</summary>
Whether it's fully cross-platform after modernization — no lingering IIS-module dependencies, no COM interop, no Windows-authentication quirks that don't translate. That's a consequence of how completely you did the modernization work (especially on hard stops like WebForms and WCF), not an independent infrastructure choice made separately from the code migration.
</details>

<details><summary>Before scoping a rewrite for an app with a hard stop (say, WebForms or server-side WCF), what should you check first?</summary>
Whether the app or that specific capability is still actually used. Last-login, last-write, or last-invocation data can turn a multi-week rewrite estimate into a Retire decision instead — see L03 on why Retire is routinely the highest-ROI option nobody proposes.
</details>

## Terms used

- .NET Framework / .NET (modern) — see [../dictionary.md](../dictionary.md)
- LTS / STS release cadence — see [../dictionary.md](../dictionary.md)
- WCF (Windows Communication Foundation) — see [../dictionary.md](../dictionary.md)
- WebForms — see [../dictionary.md](../dictionary.md)
- AppDomain / AssemblyLoadContext — see [../dictionary.md](../dictionary.md)
- SDK-style csproj — see [../dictionary.md](../dictionary.md)
- Strangler fig pattern — see [../dictionary.md](../dictionary.md)
- App Service / Container Apps / AKS — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L03-six-rs-real-decision.md](./L03-six-rs-real-decision.md) — before you scope a rewrite, confirm the app should be migrated at all; Retire is a legitimate answer.
- [L04-migrating-the-database.md](./L04-migrating-the-database.md) — the data-access-layer changes that follow from a database target decision feed back into this lesson's connection-handling code.
- [L06-identity-networking-hybrid.md](./L06-identity-networking-hybrid.md) — what happens to Windows Authentication and domain service accounts once the app leaves the domain-joined world.
- [L07-strangler-fig-incremental.md](./L07-strangler-fig-incremental.md) — the pattern for migrating a WebForms front end incrementally instead of as one large rewrite.
- [../../csharp-dotnet/_index.md](../../csharp-dotnet/_index.md) — language and framework fundamentals underneath this migration.
- [../../iis/_index.md](../../iis/_index.md) — the hosting model you're migrating away from (or partially keeping).
- [../../docker/_index.md](../../docker/_index.md) — containerization fundamentals for the Windows-container and Linux-container hosting paths.

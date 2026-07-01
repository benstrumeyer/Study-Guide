# Modules, Handlers, and the Distributed Configuration Model
> **Configuration as text**: IIS settings live in a hierarchy of XML files you can read, diff, and source-control — and knowing where each setting lives is how you reason about inheritance, delegation, and why a locked section blocked your change.

**Tier:** Intermediate  ·  **Lesson handle:** Using only `web.config` (no GUI), register a handler mapping and add/remove a module for one application, then verify the exact config delta with `appcmd`.

---

## Intuition

Picture a large apartment building. The building owner sets rules that apply to every unit: no pets over 30 lbs, no structural modifications. Individual tenants can decorate their own apartments — paint, furniture — but they cannot knock down load-bearing walls, and they cannot give themselves permissions the owner has explicitly locked away.

IIS configuration works exactly like this.

**`applicationHost.config`** is the lease signed by the building owner (the server administrator). It defines every site, every application pool, and the rules that govern what tenants are allowed to change. **`web.config`** files are the tenant's interior decoration: they can customize settings within their own application, but only in the rooms the owner unlocked.

Modules are the plumbing the building supplies — the elevator, the fire suppression system, the mail system. They run for every request passing through a pipeline. Handlers are more like a specific desk clerk: when a request arrives asking for a particular kind of thing (a `.php` file, a `.axd` endpoint, a catch-all route), the handler is the one piece of code IIS calls to produce a response.

When you click around IIS Manager, you are editing this same text. The GUI is a front-end for XML. Learning to write the XML directly means your configuration becomes a file you can store in Git, diff in a code review, and apply reproducibly across environments. That is the intermediate-to-advanced jump this lesson is about.

---

## What's Actually Happening

### The configuration file hierarchy

IIS uses a **configuration system** built on top of the same schema as ASP.NET's earlier config system, but extended significantly. The key files, in order of precedence from most general to most specific:

```
%windir%\System32\inetsrv\config\applicationHost.config   ← server root
  └── (site root)\web.config                              ← site level
        └── (app path)\web.config                         ← application level
              └── (subdirectory)\web.config               ← subdirectory level
```

Each file **inherits** every setting from its parent and may **override** or **extend** those settings — subject to locking. This is called the **distributed configuration model**.

**`applicationHost.config`** is the authoritative file for the entire server. It contains:
- All site definitions (`<sites>`)
- All application pool definitions (`<applicationPools>`)
- Global module and handler registrations (`<system.webServer>/<modules>`, `<system.webServer>/<handlers>`)
- **Feature delegation** rules that say which sections a child `web.config` is allowed to touch

**Per-app `web.config`** files sit inside the application's content folder. They contain:
- Application-specific overrides to `<system.webServer>` sections (if the server allows it)
- ASP.NET / ASP.NET Core configuration
- Any other framework settings

### How a section gets inherited

When IIS evaluates configuration for a request, it **merges** the config hierarchy from root to the matching path, child settings winning over parent settings. The merge is section-by-section, not line-by-line. A section is a named block like `<system.webServer/handlers>` or `<system.webServer/modules>`.

Collections inside sections (like the list of handlers or modules) merge using **collection inheritance rules**. The default behavior for `<handlers>` and `<modules>` is `inheritInChildApplications="true"` — meaning child apps start with the parent's full list and can add to it or remove entries. But whether a child can remove a parent entry depends on whether that entry is locked.

### Locking: the mechanism behind "you can't change that"

Every configuration section has an **overrideModeDefault** set in the schema file (`%windir%\System32\inetsrv\config\schema\IIS_schema.xml`). Common values:

| Mode | Meaning |
|---|---|
| `Allow` | Child `web.config` files may override this section freely |
| `Deny` | Section is locked; child override causes a 500.19 error |

The server administrator can change this per-location using `<location>` blocks in `applicationHost.config`:

```xml
<location path="Default Web Site/myapp" overrideMode="Deny">
  <system.webServer>
    <modules />
  </system.webServer>
</location>
```

This is **feature delegation**: the administrator controls which features tenants (application owners) can configure. In IIS Manager this appears as the "Feature Delegation" node under the server root, but underneath it is just `overrideMode` attributes in `applicationHost.config`.

### Modules vs. Handlers: the precise distinction

These two terms are close enough that they are often confused. The difference is architectural:

**Modules** implement `IHttpModule` (in classic .NET) or the native `IHttpModule` interface. They hook into specific **pipeline events** — `BeginRequest`, `AuthenticateRequest`, `AuthorizeRequest`, `MapRequestHandler`, `ExecuteRequestHandler`, `LogRequest`, and so on. A module runs for **every request** that passes through its registered pipeline, regardless of what URL or file extension was requested. Examples: the `FormsAuthentication` module, the `UrlRewrite` module, the `WindowsAuthentication` module.

**Handlers** are registered for a specific **path/verb combination**. When `MapRequestHandler` fires, IIS scans the handler list in order and picks the first entry whose path glob and verb list match the incoming request. That handler — and only that handler — gets called to produce the response body. Examples: `StaticFileModule` (serves `.htm`, `.css`, `.js`), `AspNetCoreModuleV2` (catches everything for an ASP.NET Core app), `WebDAVModule` (handles `PUT`/`DELETE` on certain paths).

The pipeline processes modules at every event; it processes exactly one handler per request.

### The `<system.webServer>` section

Almost everything IIS-specific in a `web.config` lives under `<system.webServer>`. The sub-sections you will use most:

```xml
<system.webServer>
  <modules>          <!-- add/remove pipeline modules -->
  <handlers>         <!-- add/remove/reorder handler mappings -->
  <defaultDocument>  <!-- index files IIS serves for directory requests -->
  <staticContent>    <!-- MIME type mappings -->
  <security>         <!-- request filtering, IP restrictions, auth methods -->
  <httpErrors>       <!-- custom error pages -->
  <rewrite>          <!-- URL Rewrite module rules (if installed) -->
</system.webServer>
```

### appcmd: the command-line view into config

`appcmd.exe` lives at `%windir%\System32\inetsrv\appcmd.exe`. It reads and writes the same config files the GUI touches, and it prints XML or tabular output you can capture and diff. This makes it the right tool for verifying "did my `web.config` change actually do what I expected?"

Key commands you will use today:

```
appcmd list config <site/app> /section:<sectionName>
appcmd list modules /apppool.name:<poolName>
appcmd list handlers
```

Run these before and after making a config change to produce a clean diff.

---

## The Workflow (Copy This)

This walkthrough has three acts: (1) baseline snapshot with `appcmd`, (2) config changes via `web.config` only — no GUI clicks, (3) post-change snapshot and diff. You need administrator privileges for `appcmd` reads against `applicationHost.config` but the `web.config` edits themselves can be done as the file owner.

**Prerequisites:** A site and application already configured in IIS (from L01–L04). The application has its own `web.config`. You are running an elevated command prompt.

---

### Act 1 — Capture your baseline

**Step 1.** Open an elevated command prompt and navigate to a scratch folder:

```cmd
cd C:\iis-lab
```

**Step 2.** Snapshot the current handler list for your application:

```cmd
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/handlers > before-handlers.xml
```

Replace `"Default Web Site/myapp"` with your actual site and app path. This writes the **merged, effective** handler configuration — everything the application would actually see at runtime, including inherited entries from `applicationHost.config`.

**Step 3.** Snapshot the current module list:

```cmd
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/modules > before-modules.xml
```

**Step 4.** Open both files and read them. You are looking for:
- The list of `<add>` entries under `<handlers>` — note any entries tagged `lockItem="true"` or `lockAttributes="..."`. Those cannot be removed by a child `web.config`.
- The list of `<add>` entries under `<modules>`. Same locking cues.

---

### Act 2 — Make changes via web.config only

Open the `web.config` for your application (`C:\inetpub\wwwroot\myapp\web.config`, or wherever you placed the app content).

**Step 5.** Add a custom handler mapping.

Say you want all requests for paths matching `*.report` to be handled by a custom HTTP handler class `MyApp.ReportHandler` in your ASP.NET application. Add this inside `<system.webServer>`:

```xml
<system.webServer>
  <handlers>
    <add name="ReportHandler"
         path="*.report"
         verb="GET,HEAD"
         type="MyApp.ReportHandler, MyApp"
         resourceType="Unspecified"
         requireAccess="Script" />
  </handlers>
</system.webServer>
```

Attribute notes:
- `name` — must be unique across the merged handler list for this app. If you reuse an existing name, the child entry **replaces** the parent entry with that name.
- `path` — a glob. `*.report` matches any URL ending in `.report`. Use `*` to match everything (the catch-all pattern used by ASP.NET Core).
- `verb` — comma-separated HTTP methods, or `*` for all.
- `type` — the fully-qualified .NET type name and assembly (for managed handlers). For native handlers, use `modules` instead.
- `resourceType` — `File` means IIS checks the file exists on disk first; `Unspecified` means pass the request through regardless.
- `requireAccess` — the minimum IIS access level (`None`, `Read`, `Write`, `Script`, `Execute`).

**Step 6.** Remove a module for this application only.

Suppose you want to disable the `WebDAVModule` for your application (a common security hardening step) without touching the server-wide config. Add a `<remove>` inside `<modules>`:

```xml
<system.webServer>
  <modules>
    <remove name="WebDAVModule" />
  </modules>
  <handlers>
    <add name="ReportHandler"
         path="*.report"
         verb="GET,HEAD"
         type="MyApp.ReportHandler, MyApp"
         resourceType="Unspecified"
         requireAccess="Script" />
  </handlers>
</system.webServer>
```

**Important:** The `<remove>` works only if the module entry in `applicationHost.config` does **not** have `lockItem="true"`. If it does, IIS will return HTTP 500.19 (configuration error) the moment it tries to read your `web.config`.

**Step 7.** Save `web.config`. IIS detects the change automatically (it watches for file modifications) and recycles the application — you do not need to restart the site or the pool manually.

---

### Act 3 — Verify the delta

**Step 8.** Capture post-change snapshots:

```cmd
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/handlers > after-handlers.xml
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/modules > after-modules.xml
```

**Step 9.** Diff the before and after files:

```cmd
fc before-handlers.xml after-handlers.xml
fc before-modules.xml after-modules.xml
```

(Use `diff` if you have Git for Windows or WSL installed — it produces more readable output.)

What you expect to see:
- `after-handlers.xml` contains a new `<add name="ReportHandler" ...>` entry that was not in `before-handlers.xml`.
- `after-modules.xml` is missing the `<add name="WebDAVModule" ...>` entry that was present before.

If `fc` shows no differences, double-check that IIS actually read the updated `web.config`. You can force a config refresh by running `iisreset /noforce` or by touching `applicationHost.config` — but usually the file-change watcher fires within a second or two.

**Step 10.** Confirm the handler is reachable. Make a `GET` request to a `.report` URL in your application:

```cmd
curl -I http://localhost/myapp/test.report
```

You should get an HTTP response from your handler (200, 404 from within your app, or similar) rather than a 404 from IIS itself (which would indicate the handler was not matched) or a 403.14 (directory listing denied, which means IIS found no handler and fell back to the default).

---

## Produce the Artifact

Below is a complete, minimal `web.config` that demonstrates every concept from this lesson. Drop this into a new application folder, take the before/after `appcmd` snapshots, and the diff will be clean and obvious.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>

  <!--
    applicationHost.config owns the server-wide defaults.
    This file is the per-application override layer.
    Every <add> here extends the inherited list.
    Every <remove> here subtracts from the inherited list —
    subject to locking at the server level.
  -->

  <system.webServer>

    <!-- ═══════════════════════════════════════════════════
         MODULES
         Modules hook pipeline events and run for every request.
         We remove WebDAVModule (if not locked) as a hardening step.
         We leave all other inherited modules in place — we do not
         need to re-declare them; they are inherited automatically.
    ════════════════════════════════════════════════════════ -->
    <modules>
      <remove name="WebDAVModule" />
    </modules>

    <!-- ═══════════════════════════════════════════════════
         HANDLERS
         Handlers are matched per-request by path glob + verb.
         IIS evaluates the merged list top-to-bottom and picks
         the FIRST match. Order matters.

         Our custom handler is added to the inherited list.
         Because we do not clear the list first (no <clear />),
         all parent handlers remain active for their own paths.
    ════════════════════════════════════════════════════════ -->
    <handlers>

      <!--
        Custom handler: serves *.report paths via a managed type.
        resourceType="Unspecified" means IIS does NOT pre-check
        whether the file exists on disk — necessary for routes
        that generate output programmatically.
      -->
      <add name="ReportHandler"
           path="*.report"
           verb="GET,HEAD"
           type="MyApp.ReportHandler, MyApp"
           resourceType="Unspecified"
           requireAccess="Script" />

      <!--
        Remove WebDAV's PUT/DELETE handler to close the write surface.
        Only works if the parent entry is not lockItem="true".
      -->
      <remove name="WebDAV" />

    </handlers>

  </system.webServer>

</configuration>
```

### What appcmd should show after applying this

Run (substitute your actual site/app path):

```cmd
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/handlers
```

You will see the **merged** list: every handler inherited from `applicationHost.config`, plus the new `ReportHandler` entry, and the `WebDAV` entry absent. The output is what IIS actually uses — not just what is in the `web.config` file. This is why `appcmd` is more trustworthy than reading the `web.config` alone when debugging routing issues.

---

## Pitfalls

### 1. "HTTP Error 500.19 — The configuration section cannot be used at this path"

**What happened:** You added a `<modules>` or `<handlers>` section to your `web.config`, but the server-level config has `overrideMode="Deny"` for that section (or the schema default is `Deny`).

**The fix:** Either ask the server administrator to change feature delegation for that section (in IIS Manager: Server node → Feature Delegation → select the section → set to Read/Write), or open `applicationHost.config` yourself if you have server admin rights and add:

```xml
<location path="Default Web Site/myapp" overrideMode="Allow">
  <system.webServer>
    <modules />
    <handlers />
  </system.webServer>
</location>
```

Do this deliberately — unlocking `handlers` globally is a significant security concession on shared hosting.

### 2. "My `<remove>` didn't remove anything — the module is still running"

**What happened:** The entry in `applicationHost.config` has `lockItem="true"`, which makes it immune to child `<remove>` elements.

**The fix:** Remove the `lockItem` attribute from the entry in `applicationHost.config` if you have server-admin rights. If you do not, you cannot remove that module from within the application — that is the point of `lockItem`.

You can confirm this is the cause by running:

```cmd
%windir%\System32\inetsrv\appcmd list config /section:system.webServer/modules
```

and looking for `lockItem="true"` next to the module name you are trying to remove.

### 3. Handler not matching — getting IIS 404 instead of your handler

**What happened:** Your handler's `path` glob did not match, or another handler earlier in the merged list consumed the request first.

**The fix:** Run:

```cmd
%windir%\System32\inetsrv\appcmd list config "Default Web Site/myapp" /section:system.webServer/handlers
```

Read the full merged list in order. The first entry whose `path` and `verb` match your test URL wins. Your `ReportHandler` may be below an earlier catch-all. Use `<clear />` followed by re-adding the entries in your preferred order — but be careful, `<clear />` removes all inherited handlers including the static file handler and the 404 handler, so re-add what you need.

A safer approach: use a very specific `path` pattern (like `*.report`) rather than `*`, so your handler only competes for its own extension.

### 4. "My appcmd diff shows no changes but I edited the web.config"

**What happened:** `appcmd list config` with no `/committed:apphost` flag reads the merged effective config. If IIS has not yet picked up your `web.config` change (rare but possible right after a save), wait a moment and re-run. More commonly, you edited the wrong `web.config` — there may be another copy at a different path that the application actually uses.

**The fix:** Run:

```cmd
%windir%\System32\inetsrv\appcmd list app "Default Web Site/myapp"
```

The `physicalPath` attribute tells you exactly which folder IIS considers the application root. Verify your `web.config` is in that folder.

### 5. Using `<clear />` carelessly

`<clear />` inside `<handlers>` or `<modules>` wipes the entire inherited list. This is occasionally necessary (ASP.NET Core apps use it for handlers to prevent double-handling), but if you do it in `<modules>` without re-adding the modules you need, you will strip out authentication, request filtering, and static compression — silently, without any startup error. The site will serve requests but behave unexpectedly.

**The fix:** Only use `<clear />` when you have a specific reason and know exactly which modules/handlers you need to re-add. Check the before-snapshot to see what you are clearing.

### 6. Handler `type` attribute format is wrong

For managed handlers, the `type` attribute must be `Namespace.ClassName, AssemblyName` — the assembly name without the `.dll` extension. Getting this wrong produces a runtime error, not a config error, so IIS loads fine but requests to that handler return 500.

**The fix:** Double-check with the assembly's actual namespace and assembly name. You can inspect the assembly name with:

```cmd
powershell -command "[System.Reflection.Assembly]::LoadFrom('C:\path\to\MyApp.dll').GetName().Name"
```

---

## Terms Used

**`applicationHost.config`**
The root configuration file for an IIS server, stored in `%windir%\System32\inetsrv\config\`. Contains all site, pool, and global module/handler definitions. Requires administrator rights to edit directly.

**`web.config`**
A per-application (or per-directory) configuration file that overrides or extends settings inherited from parent levels. Lives inside the application's content folder.

**Distributed configuration model**
IIS's system in which configuration is split across a hierarchy of files (root config down to per-directory `web.config`), each inheriting from its parent and able to override within the bounds the parent allows.

**Configuration inheritance**
The automatic propagation of settings from a parent config level to all child levels. A child sees all parent settings without re-declaring them.

**`overrideMode`**
An attribute (`Allow` or `Deny`) on a `<location>` block in `applicationHost.config`, or as a section-schema default, that controls whether child `web.config` files may change a given section.

**`lockItem`**
An attribute on an individual `<add>` element within a collection that prevents child configuration from removing or replacing that specific entry.

**Feature delegation**
The IIS Manager surface for setting `overrideMode` per section per location. Determines which configuration sections application owners can control versus which are reserved for server administrators.

**Module**
A component that hooks one or more pipeline events and runs for every request in scope. Registered in `<system.webServer>/<modules>`.

**Handler**
A component registered for a specific path-glob and verb combination. IIS selects exactly one handler per request by scanning the merged handler list in order. Registered in `<system.webServer>/<handlers>`.

**Handler mapping**
A single `<add>` entry in `<handlers>` specifying the `name`, `path`, `verb`, and target `type` or `modules` attribute. The mapping is what IIS evaluates to select a handler.

**`<system.webServer>`**
The XML section in `web.config` (and `applicationHost.config`) that contains IIS-specific configuration: modules, handlers, static content, security, error pages, and more.

**`appcmd`**
The IIS command-line administration tool (`%windir%\System32\inetsrv\appcmd.exe`). Reads and writes the same config the GUI uses, and can report the **merged effective configuration** for any site or application path — making it the authoritative tool for verifying what IIS will actually do.

**`<clear />`**
A special element inside a collection section (`<handlers>`, `<modules>`) that discards all inherited entries before adding new ones. Resets the list to only what the current file explicitly adds.

**`<remove name="..." />`**
An element that removes one specific named entry from the inherited collection, without affecting other entries.

**500.19**
The IIS HTTP status substatus indicating a configuration error: the `web.config` file contains a setting in a section that is locked at a parent level. The error page itself names the offending section.

---

## Going Deeper

### What to study next on this rung

- **Schema files** — Read `%windir%\System32\inetsrv\config\schema\IIS_schema.xml` to see every section's `overrideModeDefault`. This tells you why some sections are unlockable by default and others are not, without needing to test by trial and error.

- **`appcmd` for bulk migration** — `appcmd` can export entire site or server configurations as XML scripts. Explore `appcmd add site /in < site.xml` for config-as-code deployment patterns. Combined with your diff-and-snapshot workflow, this is how you move IIS config through environments reliably.

- **Configuration tracing** — When a 500.19 occurs, the detailed error page in the browser (when viewed locally) includes the exact line number and file path that caused the lock violation. Train yourself to read it rather than guessing.

- **`web.config` transform files (`.xdt`)** — In deployment pipelines, `.xdt` files let you patch `web.config` per-environment (dev vs. staging vs. prod) without maintaining separate full copies. This is the practical complement to the distributed config model: environment-specific overrides as tracked transform files rather than hand-edited configs.

### The bridge to L06

You now understand how IIS decides which handler processes each request. In L06, that knowledge becomes load-bearing: the **ASP.NET Core Module (ANCM)** is itself a handler — specifically, a native IIS module that registers a catch-all handler mapping (`path="*"`, `verb="*"`) for your ASP.NET Core application. Understanding that ANCM is just a handler, registered exactly as you registered `ReportHandler` above, makes the in-process versus out-of-process hosting distinction concrete rather than magical. L06 will show you what the module does with the request once it catches it, and why the two hosting models produce fundamentally different process topologies.

# Sites, Applications, Virtual Directories, and the Containment Tree
> **The hierarchy is the design**: every URL you serve maps to an explicit node in a tree — learn the tree and you control the behavior.

**Tier:** Beginner  ·  **Lesson handle:** Build one site that contains a root app plus a child application at `/app2` (in a different pool) and a virtual directory at `/shared` pointing to a folder outside the site root; demonstrate that each responds correctly and explain why `/app2` and `/shared` behave differently.

---

## Intuition

Picture a shopping mall. The mall itself is a building with an address — that is your **site**. Inside the mall, each store is a separate business: it has its own lease, its own staff, its own back-room stockroom, and its own cash register system. One store can go bankrupt and close without affecting the others. That is an **application**. Now imagine a corridor that leads from the main atrium to a shared parking garage that is technically outside the building footprint — the garage exists independently, but the corridor gives you a path into it. That is a **virtual directory**.

The analogy holds further than you might expect:

- The mall address (street + number) maps to IIS bindings (IP + port + host header). You learned those in lesson 1; lesson 4 goes deeper.
- Each store's lease defines what the store can and cannot do with the shared building infrastructure. An application's pool identity defines what Windows accounts the worker process runs as.
- The parking garage corridor does not give the garage its own lease. A virtual directory does not give its target folder its own application pool.

When you browse to `http://mysite.local/app2/page`, IIS walks the containment tree from left to right, matching URL segments to nodes, and the deepest matching application node is the one that handles the request. Everything after that application's path becomes the path-info passed to the handler. If `/app2` is a child application and `/shared` is only a virtual directory, they look identical in the URL but behave completely differently in terms of isolation, configuration scope, and security context.

That difference is the entire point of this lesson.

---

## What's Actually Happening

### The containment tree

IIS organizes its objects in a strict parent-child hierarchy stored in `applicationHost.config`:

```
Server
└── Sites
    └── Site  (e.g., "MySite", port 8080)
        └── Application  "/"          ← the root application
            └── VirtualDirectory  "/"  ← maps "/" to a physical path
        └── Application  "/app2"      ← child application
            └── VirtualDirectory  "/"  ← maps "/app2/" to its own physical path
        └── VirtualDirectory  "/shared" ← attached to the root application, not a new app
```

Every site must have at least one application — the root application at the path `/`. Every application must have at least one virtual directory — its own root virtual directory at `/`. These are not optional; IIS creates them automatically when you create a site, and you must create them explicitly when you add a child application.

This means the minimum object you are always dealing with is:

```
Site → Application → VirtualDirectory → physical path on disk
```

### Applications

An application is a scope boundary. Concretely, it means:

1. **Its own application pool.** The worker process (w3wp.exe) that runs the root app and the worker process that runs `/app2` can be completely different OS processes running under completely different Windows identities. If `/app2` crashes, the root application keeps serving requests.

2. **Its own configuration root.** `web.config` files are inherited from parent to child in the URL hierarchy, but an application marks a boundary where certain locked settings cannot flow downward (you will explore locking in lesson 5). More immediately: an application's `web.config` at its physical root is authoritative for that application's subtree.

3. **Its own session and in-process state.** Any in-memory state — static variables, MemoryCache, in-process session — is scoped to the worker process. Two applications in two pools cannot share that memory.

4. **Separate recycle lifecycle.** Recycling pool A does not touch pool B. This matters at 2 a.m. when you want to recycle a misbehaving microservice without blowing away sessions in the main site.

### Virtual directories

A virtual directory is just a name-to-path mapping. It has no pool, no process, no configuration boundary. It is literally a pointer that says "when a URL segment matches this name, look for files starting at this physical path."

A virtual directory is always owned by an application — it is a child of an application node, not a sibling. In the tree above, `/shared` is a virtual directory inside the root application `/`. That means:

- Requests to `/shared/file.txt` are handled by the **root application's** worker process and pool.
- The physical path of `/shared` can be anywhere on disk — even a UNC share like `\\fileserver\assets` — but the security identity that reads those files is the root application pool's identity, not some separate identity.
- There is no separate `web.config` scope boundary at `/shared`. Configuration from the root application flows straight through.

### How a request walks the tree

When a request for `GET /app2/reports/q1.html` arrives:

1. IIS matches it to a site by binding (port + host header).
2. IIS walks the application list for that site, looking for the longest matching path prefix. `/app2` matches, so the request is dispatched to the `/app2` application.
3. Within that application, IIS strips the application path (`/app2`) and is left with `/reports/q1.html`. It looks for a virtual directory match inside `/app2` — finding none, it uses the root virtual directory, which maps to the physical root of `/app2` on disk.
4. The handler (static file handler, ASP.NET Core module, etc.) looks for `reports\q1.html` relative to that physical root.

If instead the request is `GET /shared/logo.png`:

1. Same site match.
2. Longest matching application path: `/` (the root application), because `/shared` is not an application path — it is only a virtual directory name.
3. IIS strips `/` from the path, leaving `shared/logo.png`. It then checks virtual directories inside the root application and finds `/shared`. It maps the remainder, `logo.png`, into the physical path that `/shared` points to.
4. The static file handler reads `logo.png` from that physical path using the root application pool's identity.

This walk-and-match behavior is why a virtual directory feels seamless to the browser — the URL looks identical to a nested application path — but is entirely different internally.

### Default documents

Each application (not virtual directory) has a default document list. When a request arrives for a directory (a path ending in `/`), IIS checks for files matching that list in order. The default list typically includes `index.html`, `default.html`, `default.asp`, `index.htm`, and a few others — verify the current defaults in IIS Manager for your version. Each application can override or extend this list in its `web.config` using the `<defaultDocument>` section.

Virtual directories inherit the default document list from the application that owns them; they cannot independently override it unless they are promoted to applications (which changes their nature entirely).

---

## The Workflow (copy this)

This procedure builds the tree described in the lesson handle: one site, a root application, a child application at `/app2` in its own pool, and a virtual directory at `/shared` pointing outside the site root. All steps use IIS Manager; PowerShell equivalents follow each major step.

**Prerequisites:** IIS is installed and you completed lesson 1. You have permission to create directories under `C:\inetpub` or equivalent.

---

### Step 1 — Create the folder structure on disk

Create three separate folders. Deliberately put the shared folder outside the site root to make the point about virtual directories:

```
C:\inetpub\DemoSite\          ← root of the site / root app
C:\inetpub\DemoSite\app2\     ← root of the child application
C:\SharedAssets\              ← outside the site root entirely
```

Drop a simple HTML file in each so you can verify each path responds:

`C:\inetpub\DemoSite\index.html`:
```html
<!DOCTYPE html>
<html><body><h1>Root App — /</h1></body></html>
```

`C:\inetpub\DemoSite\app2\index.html`:
```html
<!DOCTYPE html>
<html><body><h1>Child App — /app2</h1></body></html>
```

`C:\SharedAssets\hello.txt`:
```
Hello from the shared virtual directory.
```

---

### Step 2 — Create a dedicated application pool for the child app

In IIS Manager:

1. Expand the server node in the left pane.
2. Click **Application Pools**.
3. In the Actions pane on the right, click **Add Application Pool**.
4. Name it `DemoApp2Pool`. Leave the .NET CLR version and managed pipeline mode at defaults for now (lesson 3 covers these in depth).
5. Click OK.

PowerShell equivalent:
```powershell
New-WebAppPool -Name "DemoApp2Pool"
```

You now have two pools: `DefaultAppPool` (which you will assign to the root app) and `DemoApp2Pool` (for `/app2`).

---

### Step 3 — Create the site and its root application

In IIS Manager:

1. Right-click **Sites** and choose **Add Website**.
2. Fill in:
   - **Site name:** `DemoSite`
   - **Application pool:** `DefaultAppPool` (the root app gets this pool)
   - **Physical path:** `C:\inetpub\DemoSite`
   - **Binding:** HTTP, port `8080`, leave host name blank (or use `demosite.local` if you have added a hosts file entry)
3. Click OK.

IIS automatically creates the root application `/` and its root virtual directory `/` pointing to `C:\inetpub\DemoSite`. You did not have to do those manually; creating the site implied them.

PowerShell equivalent:
```powershell
New-Website -Name "DemoSite" `
            -PhysicalPath "C:\inetpub\DemoSite" `
            -Port 8080 `
            -ApplicationPool "DefaultAppPool"
```

---

### Step 4 — Add the child application at /app2

In IIS Manager:

1. Expand **Sites** → **DemoSite**.
2. Right-click **DemoSite** and choose **Add Application**.
3. Fill in:
   - **Alias:** `app2`
   - **Application pool:** `DemoApp2Pool`  ← this is the key difference from a virtual directory
   - **Physical path:** `C:\inetpub\DemoSite\app2`
4. Click OK.

You will see `app2` appear under DemoSite in the left pane with a slightly different icon than a virtual directory — it shows as an application (a globe icon, on most IIS versions).

PowerShell equivalent:
```powershell
New-WebApplication -Site "DemoSite" `
                   -Name "app2" `
                   -PhysicalPath "C:\inetpub\DemoSite\app2" `
                   -ApplicationPool "DemoApp2Pool"
```

---

### Step 5 — Add the virtual directory at /shared

In IIS Manager:

1. Right-click **DemoSite** and choose **Add Virtual Directory**.
2. Fill in:
   - **Alias:** `shared`
   - **Physical path:** `C:\SharedAssets`
3. Click OK.

Notice the dialog: there is no application pool selector. That is not an oversight — virtual directories do not have pools.

You will see `shared` appear under DemoSite with a folder icon (different from the app2 globe icon). This visual distinction in IIS Manager is your quick reminder of which is which.

PowerShell equivalent:
```powershell
New-WebVirtualDirectory -Site "DemoSite" `
                        -Application "/" `
                        -Name "shared" `
                        -PhysicalPath "C:\SharedAssets"
```

Note the `-Application "/"` parameter — the virtual directory is attached to the root application, not to the site or to `app2`.

---

### Step 6 — Verify all three paths respond

Open a browser or use `curl`/PowerShell's `Invoke-WebRequest`:

```powershell
# Root app
Invoke-WebRequest http://localhost:8080/ | Select-Object -Expand Content

# Child application
Invoke-WebRequest http://localhost:8080/app2/ | Select-Object -Expand Content

# Virtual directory
Invoke-WebRequest http://localhost:8080/shared/hello.txt | Select-Object -Expand Content
```

Expected results:
- `/` returns "Root App — /"
- `/app2/` returns "Child App — /app2"
- `/shared/hello.txt` returns "Hello from the shared virtual directory."

If `/shared/hello.txt` returns 403 Forbidden, the application pool identity (`IIS AppPool\DefaultAppPool`) does not have read permission on `C:\SharedAssets`. Fix it:

```powershell
icacls "C:\SharedAssets" /grant "IIS AppPool\DefaultAppPool:(OI)(CI)R"
```

---

### Step 7 — Confirm pool separation

Open Task Manager → Details tab (or use PowerShell) while both the root app and `/app2` have been accessed:

```powershell
Get-Process w3wp | Select-Object Id, ProcessName
```

You will see two w3wp.exe processes. To confirm which pool each belongs to:

```powershell
# Requires elevated prompt
& "$env:windir\system32\inetsrv\appcmd.exe" list wp
```

Output will show each worker process's PID alongside its pool name — `DefaultAppPool` and `DemoApp2Pool` listed separately. This is the concrete evidence of process isolation.

---

### Step 8 — Inspect the raw config

Open `C:\Windows\System32\inetsrv\config\applicationHost.config` in a text editor (requires admin). Search for `DemoSite`. You will find something like:

```xml
<site name="DemoSite" id="2">
  <application path="/" applicationPool="DefaultAppPool">
    <virtualDirectory path="/" physicalPath="C:\inetpub\DemoSite" />
    <virtualDirectory path="/shared" physicalPath="C:\SharedAssets" />
  </application>
  <application path="/app2" applicationPool="DemoApp2Pool">
    <virtualDirectory path="/" physicalPath="C:\inetpub\DemoSite\app2" />
  </application>
  <bindings>
    <binding protocol="http" bindingInformation="*:8080:" />
  </bindings>
</site>
```

This XML is the ground truth. IIS Manager is just a GUI over this file. Notice:
- `/shared` is a `<virtualDirectory>` child of the root `<application path="/">`, not a separate `<application>`.
- `/app2` is a sibling `<application>` element with its own `applicationPool` attribute.
- Each `<application>` has exactly one `<virtualDirectory path="/">` as its content root.

Stare at this XML for a moment. The distinction between `<application>` and `<virtualDirectory>` is right there in the element names. When you are debugging a misbehaving deployment at 11 p.m., knowing how to read this file directly — rather than clicking through IIS Manager — will save you.

---

## Produce the Artifact

The deliverable for this lesson is the running IIS configuration you built above, plus this reference card that you should keep for the remainder of the guide.

### IIS Containment Reference Card

```
CONCEPT           XML ELEMENT          HAS OWN POOL?   HAS OWN CONFIG ROOT?   PHYSICAL PATH
─────────────────────────────────────────────────────────────────────────────────────────────
Site              <site>               No              No (uses server config) No
Application       <application>        YES             YES (web.config)        Via VDir "/"
Virtual Directory <virtualDirectory>   No              No (inherits from app)  Direct mapping
```

```
URL: http://mysite.local:8080/app2/reports/q1.html
     ├─ Binding match:   port 8080, host "mysite.local"  → Site "DemoSite"
     ├─ App path match:  /app2                            → Application "/app2", pool DemoApp2Pool
     ├─ VDir match:      / (root vdir of /app2 app)      → C:\inetpub\DemoSite\app2
     └─ File lookup:     reports\q1.html                  → C:\inetpub\DemoSite\app2\reports\q1.html

URL: http://mysite.local:8080/shared/logo.png
     ├─ Binding match:   port 8080, host "mysite.local"  → Site "DemoSite"
     ├─ App path match:  / (root app, longest match wins) → Application "/", pool DefaultAppPool
     ├─ VDir match:      /shared                         → C:\SharedAssets
     └─ File lookup:     logo.png                        → C:\SharedAssets\logo.png
```

### Minimal web.config for the child app (to make the isolation tangible)

Place this at `C:\inetpub\DemoSite\app2\web.config`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>
    <defaultDocument>
      <files>
        <clear />
        <add value="index.html" />
      </files>
    </defaultDocument>
  </system.webServer>
</configuration>
```

This overrides the default document list only for the `/app2` application. The root application's default document list is unaffected. This is configuration isolation in action — the child application's `web.config` is authoritative for its own subtree.

---

## Pitfalls

### Pitfall 1 — Adding a virtual directory when you needed an application

**Symptom:** You add `/myapi` as a virtual directory, drop an ASP.NET Core app there, and requests return 500 or the app silently falls back to the parent site's behavior. Or worse, it seems to work but shares sessions and in-memory state with the root app.

**Why it happens:** A virtual directory has no application pool. The request is handled by the root app's worker process, which may not have the right configuration, bitness, or CLR version for your child app.

**Fix:** Right-click the virtual directory in IIS Manager and choose **Convert to Application**. Assign it its own pool. This changes the `<virtualDirectory>` element to an `<application>` element in `applicationHost.config` and creates a root virtual directory inside it automatically.

---

### Pitfall 2 — Forgetting that the virtual directory path is relative to the application, not the site

**Symptom:** You add a virtual directory named `/shared` to a child application (`/app2`) thinking it will be accessible at `/shared`, but it is actually at `/app2/shared`.

**Why it happens:** Virtual directories are children of applications, not of sites. The full URL path is the application path concatenated with the virtual directory alias. If you want `/shared` to be accessible from the root, the virtual directory must belong to the root application.

**Fix:** In PowerShell, check which application a virtual directory belongs to:

```powershell
Get-WebVirtualDirectory -Site "DemoSite"
```

The output shows both the application path and the virtual directory path. If the virtual directory is under `/app2` but you wanted it under `/`, delete it and re-create it under the root application.

---

### Pitfall 3 — NTFS permissions on virtual directories pointing outside the site root

**Symptom:** Requests to `/shared/file.txt` return 401 Unauthorized or 403 Forbidden even though the file clearly exists on disk.

**Why it happens:** IIS's built-in application pool accounts (`IIS AppPool\YourPoolName`) only have the default permissions granted to them when the pool is created. When the physical path is outside `C:\inetpub`, the pool identity typically has no read rights at all.

**Fix:** Grant the correct pool identity read permission on the external folder:

```powershell
icacls "C:\SharedAssets" /grant "IIS AppPool\DefaultAppPool:(OI)(CI)R" /T
```

The `/T` flag applies recursively. Use `(OI)(CI)R` for read-only access to objects and containers. Never grant more than needed — if the virtual directory is read-only content, the pool identity does not need write or modify rights.

---

### Pitfall 4 — Assuming child application web.config inherits everything from the parent

**Symptom:** You configure a custom HTTP header or a URL rewrite rule at the root application's `web.config` and expect it to apply to `/app2`, but it does not (or vice versa: you expect isolation and find that a parent setting bleeds through).

**Why it happens:** IIS configuration inheritance is real but selective. Some settings are locked at the server level and cannot be overridden by a child application. Others flow freely down the hierarchy. Which is which depends on the `<sectionGroup>` lock attributes in `applicationHost.config` and the schema files in `%windir%\system32\inetsrv\config\schema\`. Lesson 5 covers this in full detail.

**Short rule of thumb for now:** Security-sensitive settings (authentication, request filtering) tend to be lockable and sometimes locked by default. Content-shaping settings (default documents, custom errors, URL rewrite) tend to flow down unless deliberately locked.

---

### Pitfall 5 — The IIS Manager icon doesn't visually distinguish VDirs from Applications at a glance on older versions

**Symptom:** You created what you think is an application but it behaves like a virtual directory, or you cannot figure out which nodes are applications and which are virtual directories.

**Fix:** Do not trust icons alone. Right-click any node under your site and look at the context menu. Applications show "Basic Settings," "Advanced Settings," and "Manage Application" options. Virtual directories show "Basic Settings" and do not show "Manage Application." When in doubt, check `applicationHost.config` directly — the XML never lies.

---

### Pitfall 6 — Nesting applications inside applications without realizing the config implications

**Symptom:** You have a root app at `/`, an application at `/api`, and you add another application at `/api/v2`. The `/api/v2` app's configuration seems to override or conflict with `/api` unexpectedly.

**Why it happens:** Applications can nest. `/api/v2` is a child of the site, not a child of `/api` in the config tree — all applications are siblings under `<site>`, regardless of URL depth. But URL routing still walks longest-prefix-first, so a request to `/api/v2/endpoint` is dispatched to `/api/v2`, not to `/api`. This is usually what you want. The surprise is when you expect `/api`'s `web.config` to govern `/api/v2` requests — it does not, because `/api/v2` is a separate application scope.

**Fix:** Design your application boundaries deliberately. If you want `/api/v2` to inherit configuration from `/api`, consider whether `/api/v2` should really be a separate application or just a folder inside the `/api` application. There is no automatic parent-child relationship between sibling applications just because their URL paths nest.

---

## Terms Used

**Site**
The top-level IIS object that groups one or more applications under a set of bindings (IP address, port, and optionally a host header). A site is not itself a request handler; it routes incoming connections to applications.

**Application**
A URL-path-scoped scope boundary inside a site. Has exactly one assigned application pool. Has its own configuration root (the `web.config` at its physical root). Requests dispatched to an application run in that application's pool's worker process.

**Application pool**
A named configuration that controls one or more w3wp.exe worker processes. Defines the process identity, CLR version, recycling policy, and more. Covered in depth in lesson 3.

**Virtual directory**
A name-to-physical-path mapping that lives inside an application. It has no pool and introduces no configuration boundary. A request matched to a virtual directory runs in the owning application's pool.

**Root application**
The application whose URL path is `/` within a site. Every site must have one. It is created automatically when you create a site.

**Root virtual directory**
The virtual directory whose path within an application is `/`. It defines the physical folder that is the content root for that application. Every application must have one.

**Containment tree**
The hierarchical structure `Server → Sites → Site → Applications → Application → Virtual Directories → Virtual Directory`. This tree determines configuration inheritance, request routing, and security scope.

**Alias**
The URL segment name you assign to an application or virtual directory. `/app2` has the alias `app2`. The alias combined with the parent application path forms the URL-accessible path.

**Default document**
A filename IIS returns when a request targets a directory (bare path ending in `/`). Configured per-application via the `<defaultDocument>` section. Each application maintains its own ordered list.

**applicationHost.config**
The master IIS configuration file at `%windir%\system32\inetsrv\config\applicationHost.config`. Contains the full site, application, and virtual directory tree in XML. IIS Manager writes to this file; you can edit it directly with admin rights.

**w3wp.exe**
The IIS worker process executable. One or more instances run per active application pool. Each instance handles requests for all applications assigned to that pool.

**Convert to Application**
An IIS Manager action that promotes a virtual directory to an application, adding an `applicationPool` assignment and wrapping the virtual directory's path mapping inside a new `<application>` element in the config.

---

## Going Deeper

The natural next question after "what runs where" is "what does each thing run as." Application pools are where the answer lives — the pool identity determines which Windows account makes file system calls, network calls, and registry reads on behalf of your application. A virtual directory pointing to a UNC share, a child application that needs write access to a database, a site that must stay isolated from a neighboring tenant — all of these require deliberate pool identity choices.

Lesson 3 opens the application pool and examines the worker process lifecycle, the built-in identity types (`ApplicationPoolIdentity`, `NetworkService`, custom accounts), and the recycling policy that silently resets your in-memory state on a schedule. After that lesson, you will be able to make an informed decision every time you click "Add Application Pool" — rather than accepting whatever the default happens to be.

Additionally, once you are comfortable with the containment tree, you should read the raw `applicationHost.config` for any real site you manage or inherit. The tree you see in IIS Manager is a view over that XML; the XML is the configuration. Diff it before and after any change to build intuition for what each GUI action actually does. This habit pays dividends in lesson 5, where you will manipulate the configuration directly.

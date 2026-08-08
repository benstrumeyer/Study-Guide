# Dashboards That Answer Real Questions
> **Design before you drag**: every widget earns its place by answering one specific question a human actually asks.

**Tier:** Advanced  ·  **Lesson handle:** Build one dashboard that answers a specific stakeholder question (e.g., "is the checkout flow healthy right now?") using at least one faceted time series, one threshold/billboard widget, and a template variable — then write the one-sentence question each widget answers.

---

## Intuition

Walk into any ops team's war room and you'll find a TV covered in dashboards. Line charts everywhere. Numbers ticking. Colors changing. Nobody is looking at it, because nobody knows what they're supposed to see.

The wall-of-charts problem is a design problem, not a data problem. The data is there. The queries run. But the dashboard was built the way you'd pack a suitcase in a hurry: "I might need this, throw it in." The result is a flat list of metrics with no organizing thought.

Contrast that with a well-designed dashboard and the difference is immediately obvious. There's a headline — one number, green or red — that tells you in a glance whether now is a normal moment or an emergency. Below it, there's a time series that shows how that number has been trending for the last hour. Below that, there's a breakdown by region or service so you know *where* to look if the headline is red. Every widget is there because it answers one question that a specific person (an on-call engineer, a product manager, a VP who comes in during an incident) would actually ask.

Think of the difference between a weather app and a raw meteorology dataset. The raw data has everything: pressure, humidity, dew point, wind at every altitude. The weather app has the one thing you need: "bring an umbrella today." It gets there by knowing the *question* before it picks the visualization.

That is the skill this lesson builds. You will not learn new NRQL. You will learn to start from a question — "is the checkout flow healthy right now?" — and work backward to the minimal set of widgets that answers it without noise.

---

## What's Actually Happening

### Dashboards are named collections of NRQL-backed widgets

Every chart, table, and number on a New Relic dashboard is powered by a NRQL query stored inside a widget definition. When you load a dashboard, the platform fans out all those queries in parallel against NRDB, and the results populate the visualization types you selected. There is no separate "dashboard data store" — it is the same NRDB you query in the Query Builder, the same data that drives alerts. Dashboards are a presentation layer, nothing more.

This matters for design: a dashboard has no hidden information. It can only surface what a NRQL query can express. If you cannot write the query, you cannot build the widget. If the data does not exist in NRDB, no visualization will save you.

A single widget, in the exported dashboard JSON, is just a NRQL string plus layout and threshold metadata:

```json
{
  "title": "Error Rate (last 5 min)",
  "visualization": { "id": "viz.billboard" },
  "layout": { "column": 1, "row": 1, "width": 4, "height": 3 },
  "rawConfiguration": {
    "nrqlQueries": [{
      "accountId": 1234567,
      "query": "SELECT percentage(count(*), WHERE httpResponseCode >= 500) AS 'Error Rate %' FROM Transaction WHERE appName = '{{service}}' SINCE 5 minutes ago"
    }],
    "thresholds": [
      { "alertSeverity": "WARNING", "value": 1 },
      { "alertSeverity": "CRITICAL", "value": 3 }
    ]
  }
}
```

*The chart type, the query, and the color thresholds are the entire widget — nothing else is stored.*

### Pages, widgets, and layout

A single dashboard can contain multiple **pages** — tabs across the top. Pages let you organize multiple audiences or topics within one shareable URL. You might have a "Current Health" page, a "Release Health" page, and a "Database" page all in one dashboard, letting an on-call engineer navigate without leaving context.

Each page contains **widgets** arranged on a grid up to 12 columns wide. You can resize and drag widgets freely. The platform stores column, row, width, and height for each widget, and all of this is captured in the dashboard JSON definition — which means it is reproducible.

### Visualization types and the question they answer

Not every question wants a line chart. New Relic provides a range of visualization types. Understanding which type fits which question is half the battle:

| Visualization | Best question | Avoid when |
|---|---|---|
| **Billboard** | "What is the current value, and is it healthy?" | You need trend; a single number hides direction |
| **Line / Area** | "How has this metric changed over time?" | You are comparing a single point in time |
| **Bar** | "How do different categories compare right now?" | Categories change frequently (use faceted line instead) |
| **Pie** | "What share of the whole does each category hold?" | More than ~6 categories; proportions are close (hard to read) |
| **Table** | "Give me the raw breakdown so I can investigate" | The audience wants a summary; tables demand reading |
| **Heatmap** | "What is the distribution of values across many buckets?" | You want a single aggregate |
| **Histogram** | "How are values distributed?" | You want trend over time |
| **Funnel** | "Where do users drop off across ordered steps?" | Steps are not ordered or not sequential |
| **Bullet** | "How close is this metric to a target?" | There is no meaningful target value |
| **Markdown** | "Add context, headers, or links for humans" | Overused — narrate sparingly |

The choice is not aesthetic. A billboard with threshold coloring answers "is this healthy?" in under a second; a line chart of the same metric requires the viewer to read axes, form a mental baseline, and decide for themselves. Match the visualization to the cognitive task you are asking the viewer to perform.

### Billboard thresholds

A billboard widget can be configured with up to five threshold bands: Good, Warning, Approaching Critical, Critical, and Neutral. You set numeric boundaries, and the billboard background changes color automatically. This turns a number into a status signal. An on-call engineer can look at a red billboard and know immediately that something is wrong — no axis-reading required.

As of 2024, New Relic also added threshold marker lines to line charts and tables, letting you draw a horizontal reference line at a target or SLO boundary. This gives time series charts the same "reference point" quality without losing the trend.

### Template variables: one dashboard, many contexts

Template variables are named placeholders in your NRQL queries. They appear as filter controls at the top of a dashboard. The viewer picks a value and every widget that references the variable reruns its query with that value substituted in.

There are three kinds:

**Text variable** — a free-text input. The viewer types anything. Useful for entity names, customer IDs, or other unbound values. Risky because it requires the viewer to know the valid values.

**List variable** — you define the options as a static comma-separated list at configuration time. Useful for small, stable sets like `production,staging` or `us-east-1,eu-west-1`.

**Query variable** — the option list is populated by a NRQL query you write, using `uniques()` or `keyset()`. The platform runs that query and uses the results as the picker's options. This is the most powerful form: as new values appear in your data (new regions, new service names, new customers), the picker updates automatically.

Variables can be referenced in the `WHERE`, `FACET`, `SELECT`, `FROM`, and `ORDER BY` clauses of widget queries using double-brace syntax: `{{variableName}}`. They cannot be used in `SINCE`, `UNTIL`, `TIMESERIES`, `LIMIT`, `COMPARE WITH`, `AS`, `SLIDE BY`, or `WITH`.

As of September 2024, New Relic added an **Include variable** toggle per widget, so you can exclude specific widgets from being affected by a variable even if they live on the same page. This is useful when you have a "global" filter and some widgets that should always show the full picture for context.

### Dashboard as code

Every New Relic dashboard can be exported as JSON from the UI via the `...` menu → "Copy JSON to clipboard" or "Manage JSON." That JSON can be imported into any account via the Dashboards list page → "Import dashboard." This means dashboards are versionable artifacts.

For infrastructure-as-code teams, the New Relic Terraform provider exposes two resources:

- `newrelic_one_dashboard` — a structured HCL resource with typed widget blocks (`widget_billboard`, `widget_line`, `widget_table`, etc.). Each widget has an `nrql_query` block.
- `newrelic_one_dashboard_json` — takes the raw JSON string directly, which you can generate by exporting from the UI and converting.

The provider ships a CLI utility (`newrelic utils terraform dashboard`) that converts exported dashboard JSON to HCL automatically. Check current docs for exact CLI version requirements.

The NerdGraph API (New Relic's GraphQL API) also exposes full CRUD for dashboards via the `dashboardCreate`, `dashboardUpdate`, and `dashboardDelete` mutations, so you can build or modify dashboards programmatically from any language.

---

## The Workflow (Copy This)

This workflow builds a "Checkout Flow Health" dashboard from scratch. Adapt the question to your own service.

### Step 1 — Define the question before opening the UI

Write this down on paper or in a doc:

```
Primary question:  Is the checkout flow healthy right now?
Audience:          On-call engineer + product manager
Time horizon:      Last 60 minutes with 1-hour compare
Secondary questions:
  - What is the current error rate, and is it above our SLO?
  - How is response time trending across the last hour?
  - Which endpoints are the slowest right now?
  - Is throughput (request rate) normal?
  - Are errors concentrated in one region or across all?
```

Each secondary question becomes one widget. You are done designing the dashboard before you open New Relic.

### Step 2 — Identify your data

Go to **Query Your Data** (the Query Builder) and verify that the data you need exists:

```sql
-- Check transaction data exists for checkout
SELECT count(*) FROM Transaction
WHERE appName = 'checkout-service'
SINCE 1 hour ago
```

If this returns zero, your agent may not be tagging the right `appName`. Fix the data before building widgets.

Note the attribute names you will use: `appName`, `httpResponseCode`, `duration`, `name` (transaction name), `request.uri`, and any custom attributes your team added.

### Step 3 — Create the dashboard

Go to **Dashboards** in the left nav → **+ Create a dashboard**. Give it a clear, specific name: "Checkout Flow Health" rather than "Checkout Dashboard."

Set permissions deliberately:
- **Private** — only you can see it (use during construction)
- **Public (read-only)** — anyone in the account can view, only you can edit
- **Public (read-write)** — anyone can edit (use for shared team dashboards with a clear owner)

Start with Private. Switch to the right permission when the dashboard is ready.

### Step 4 — Add the template variable

Before building any widgets, add your filter variable. This makes all subsequent widget queries use it automatically.

Go to the dashboard → **...** → **Edit** → **+ Add variable**.

Configure a Query variable:

- **Name:** `service` (this is what you reference in queries as `{{service}}`)
- **Display name:** "Service"
- **Variable type:** Query
- **Query:**
  ```sql
  SELECT uniques(appName) FROM Transaction SINCE 1 day ago
  ```
- **Default value:** `checkout-service`
- **Multi-value:** off (for now — single-select keeps queries simpler)

Save the variable. You'll reference it in every widget as `WHERE appName = '{{service}}'`.

### Step 5 — Build the billboard widget (current error rate)

Click **+ Add widget** → **Add a chart**.

Enter this query:

```sql
SELECT percentage(count(*), WHERE httpResponseCode >= 500) AS 'Error Rate %'
FROM Transaction
WHERE appName = '{{service}}'
SINCE 5 minutes ago
```

Select **Billboard** as the chart type.

In the widget settings, add thresholds:
- Good: 0–1%
- Warning: 1–3%
- Critical: above 3%

Title this widget: "Error Rate (last 5 min)."

Write the one-sentence question this widget answers: *Is the current error rate within our acceptable threshold?*

Place this widget in the top-left — it is the headline.

### Step 6 — Build the error rate time series

Add another widget. Query:

```sql
SELECT percentage(count(*), WHERE httpResponseCode >= 500) AS 'Error Rate %'
FROM Transaction
WHERE appName = '{{service}}'
FACET appName
TIMESERIES 5 minutes
SINCE 1 hour ago
COMPARE WITH 1 hour ago
```

Select **Line** chart.

One-sentence question: *Has the error rate been trending up or down over the last hour, and is it above yesterday's baseline?*

The `COMPARE WITH` clause adds a dotted "previous period" line automatically, giving context without adding another widget.

### Step 7 — Build the response time faceted series

Add another widget. Query:

```sql
SELECT average(duration) AS 'Avg Response Time (s)'
FROM Transaction
WHERE appName = '{{service}}'
FACET httpResponseCode
TIMESERIES 5 minutes
SINCE 1 hour ago
```

Select **Line** chart.

One-sentence question: *How is response time trending for each response code category, so I can tell if slowness is correlated with errors?*

Faceting by `httpResponseCode` means you get separate lines for 2xx, 4xx, and 5xx responses. Spikes on the 5xx line that don't appear on 2xx tell you the errors are adding latency on failing requests — not a global degradation.

### Step 8 — Build the slowest endpoints table

Add another widget. Query:

```sql
SELECT average(duration) AS 'Avg (s)',
       percentile(duration, 95) AS 'P95 (s)',
       count(*) AS 'Requests'
FROM Transaction
WHERE appName = '{{service}}'
FACET name
SINCE 30 minutes ago
LIMIT 20
ORDER BY average(duration) DESC
```

Select **Table**.

One-sentence question: *Which specific transaction names are the slowest right now, so I know where to start investigating?*

Tables invite investigation. Place this below the time series — it is the "drill down" layer, not the headline.

### Step 9 — Build the throughput billboard

Add another widget. Query:

```sql
SELECT rate(count(*), 1 minute) AS 'Requests/min'
FROM Transaction
WHERE appName = '{{service}}'
SINCE 5 minutes ago
```

Select **Billboard**.

Add thresholds based on your service's normal baseline (you will need to calibrate these from your own data — do not guess). If you see 500 req/min on a healthy morning, set:
- Warning below 200 req/min (possible traffic drop or upstream issue)
- Warning above 1500 req/min (potential traffic spike)

One-sentence question: *Is the current request rate within the normal range, or is there a traffic anomaly?*

### Step 10 — Build the errors-by-region faceted chart

Add another widget. Query:

```sql
SELECT count(*) AS 'Errors'
FROM Transaction
WHERE appName = '{{service}}'
AND httpResponseCode >= 500
FACET aws.region
TIMESERIES 5 minutes
SINCE 1 hour ago
```

Select **Line** or **Area** chart.

One-sentence question: *Are errors localized to one region or affecting all regions equally?*

This widget answers the "blast radius" question during an incident. If only `us-east-1` is spiking, the problem is likely infrastructure-specific. If all regions are spiking equally, look at the application code or a shared dependency.

Adjust the attribute name from `aws.region` to whatever your team injects (it might be `datacenter`, `region`, or a custom attribute).

### Step 11 — Arrange the layout deliberately

Arrange the page with cognitive flow in mind:

```
[Error Rate Billboard]  [Throughput Billboard]
[Error Rate Time Series — full width]
[Response Time by Code — full width]
[Errors by Region]      [Slowest Endpoints Table]
```

Top row: instant status (read in 1 second).
Middle rows: trend context (read in 10 seconds).
Bottom row: investigation starting points (read when something is wrong).

Viewers scan top to bottom. An on-call engineer should be able to triage severity in the top row and immediately pivot to investigation in the bottom row.

### Step 12 — Add a Markdown context widget

Add one small Markdown widget in the top-right corner:

```markdown
## Checkout Flow Health
**Owner:** Platform Team  
**SLO:** Error rate < 1% on p99 < 500ms  
**Runbook:** [Link to runbook](https://your-wiki/checkout-runbook)  
**Alerts:** [Alert policy](https://one.newrelic.com/alerts)
```

One-sentence question: *Who owns this dashboard, what are we optimizing for, and where do I go next?*

This is the "map legend." Without it, a new team member staring at the dashboard during an incident has no context for what "good" looks like or what to do when it's red.

---

## Produce the Artifact

Here is a skeleton to fill in for your own service. Replace every `PLACEHOLDER` with real values.

### The question sheet (fill this in first)

```
Dashboard name: [SERVICE NAME] Health
Audience: [on-call engineer / product manager / VP]
Primary question: Is [SERVICE] healthy right now?

Widget 1 — Billboard
  Question: Is the current error rate acceptable?
  Query: SELECT percentage(count(*), WHERE httpResponseCode >= 500)
         FROM Transaction WHERE appName = 'PLACEHOLDER'
         SINCE 5 minutes ago
  Thresholds: Good < PLACEHOLDER%, Warning < PLACEHOLDER%, Critical > PLACEHOLDER%

Widget 2 — Line (error rate trend)
  Question: Has the error rate been stable over the last hour?
  Query: [NRQL with TIMESERIES and COMPARE WITH]

Widget 3 — Line (response time by facet)
  Question: Which response code category is adding latency?
  Facet by: [httpResponseCode / service / region / PLACEHOLDER]

Widget 4 — Table (slowest transactions)
  Question: Which specific endpoints are the bottleneck?
  Query: [NRQL with FACET name, ORDER BY duration DESC]

Widget 5 — Billboard (throughput)
  Question: Is traffic volume within normal range?
  Thresholds: [calibrate from your baseline]

Widget 6 — Line (errors by region/segment)
  Question: Is the blast radius local or global?
  Facet by: [aws.region / datacenter / PLACEHOLDER]

Template variable:
  Name: service
  Type: Query
  NRQL: SELECT uniques(appName) FROM Transaction SINCE 1 day ago
  Default: PLACEHOLDER
```

### The dashboard JSON export (save this to version control)

After building the dashboard in the UI, export it:

1. Open the dashboard.
2. Click **...** (top-right) → **Manage JSON**.
3. Copy the full JSON blob.
4. Save it to your repository as `dashboards/checkout-health.json`.
5. Add a comment at the top explaining what question the dashboard answers.

To reimport in another account: Dashboards list → **Import dashboard** → paste JSON.

### The Terraform equivalent (optional, for IaC shops)

```hcl
resource "newrelic_one_dashboard" "checkout_health" {
  name        = "Checkout Flow Health"
  permissions = "public_read_only"

  page {
    name = "Current Health"

    widget_billboard {
      title  = "Error Rate (last 5 min)"
      row    = 1
      column = 1
      width  = 4
      height = 3

      nrql_query {
        account_id = var.account_id
        query      = "SELECT percentage(count(*), WHERE httpResponseCode >= 500) AS 'Error Rate %' FROM Transaction WHERE appName = '{{service}}' SINCE 5 minutes ago"
      }

      critical  = 3
      warning   = 1
    }

    widget_line {
      title  = "Error Rate Trend"
      row    = 2
      column = 1
      width  = 12
      height = 3

      nrql_query {
        account_id = var.account_id
        query      = "SELECT percentage(count(*), WHERE httpResponseCode >= 500) FROM Transaction WHERE appName = '{{service}}' TIMESERIES 5 minutes SINCE 1 hour ago COMPARE WITH 1 hour ago"
      }
    }

    # ... additional widgets
  }
}
```

Check the [Terraform Registry docs for newrelic_one_dashboard](https://registry.terraform.io/providers/newrelic/newrelic/latest/docs/resources/one_dashboard) for the full list of widget block types and their arguments. The CLI tool `newrelic utils terraform dashboard` can convert exported JSON to HCL automatically.

---

## Pitfalls

### Pitfall 1 — Starting with the data instead of the question

The most common mistake: open the query builder, run a query that returns interesting data, add it to the dashboard. Repeat until the dashboard is "full." The result is a collection of metrics with no organizing thought.

**Fix:** Write the question sheet (Step 1) before touching the UI. If you cannot write a one-sentence question for a widget, the widget does not belong in this dashboard. It might belong in an exploration page, or nowhere.

### Pitfall 2 — Using pie charts for more than six categories

Pie charts are readable when slices are large and few. When you have 15 regions, 20 endpoints, or any set where several values are close together, the human eye cannot distinguish the slices.

**Fix:** Use a bar chart for categorical comparison or a table for detailed breakdown. Reserve pie charts for binary or very low-cardinality facets (success vs. failure, mobile vs. desktop).

### Pitfall 3 — Billboards without thresholds

A billboard that is always white tells the viewer nothing. They have to remember the baseline, compare mentally, and decide whether the number is good. That cognitive work is exactly what the billboard should eliminate.

**Fix:** Always set thresholds on billboards. If you do not know the right threshold values, look at your historical data with a percentile query to find the normal distribution, set the warning boundary at something like the 90th percentile of normal traffic, and adjust after a week of observation.

### Pitfall 4 — Template variables that don't propagate to all relevant widgets

A common trap: you add a `{{service}}` variable, but one widget still has the service name hard-coded. The variable filter changes every chart except that one, which silently shows the wrong data.

**Fix:** After adding a variable, go through every widget and check that the variable is referenced in the query. Use the "Include variable" toggle (per-widget) intentionally — either a widget uses the variable or it explicitly does not, never accidentally.

### Pitfall 5 — One dashboard per team member's preference

When everyone on the team has editor access and adds widgets freely, dashboards accumulate noise. The original design intent erodes. Within a month, the checkout dashboard has a random memory chart someone added during an incident and never removed.

**Fix:** Assign one owner to each dashboard. Others can clone it and experiment, but changes to the canonical version require the owner's review. Document the owner in the Markdown widget.

### Pitfall 6 — Forgetting that SINCE/UNTIL cannot use template variables

You might want viewers to control the time window via a variable. It is a reasonable idea, but NRQL does not support template variables in `SINCE` or `UNTIL` clauses. The time picker in the UI is the mechanism for time control — use it instead.

**Fix:** Instruct viewers to use the dashboard-level time picker (top-right of the dashboard) to change the global time window. Widget-level overrides can be set by clicking the `...` on a specific widget.

### Pitfall 7 — Too many facets on a time series

`FACET` on a high-cardinality attribute like `userId` or `traceId` on a time series produces hundreds of lines. The chart becomes illegible and the query becomes expensive.

**Fix:** Facet time series only on low-cardinality attributes: region, HTTP method, response code class, service name, environment. For high-cardinality breakdowns, use a table widget with `FACET` and `LIMIT`.

### Pitfall 8 — Dashboard pages that nobody navigates to

Multiple pages sound good in theory. In practice, if the first page does not clearly invite the viewer to look at page two, the additional pages are invisible.

**Fix:** Either make each page self-contained and link to it directly, or keep the dashboard to one page and use accordion-style layout (summary at the top, detail at the bottom). If you genuinely need multiple audiences, consider separate dashboards with a shared home page that links to each.

---

## Terms Used

**Billboard** — A widget visualization that displays a single aggregate value in large type. Supports threshold coloring (Good / Warning / Approaching Critical / Critical) that changes the widget background color automatically.

**Chart type** — The visualization format applied to a NRQL query result: line, area, bar, billboard, pie, table, heatmap, histogram, funnel, bullet, scatter, or markdown (text-only). The choice should match the cognitive question being answered.

**Dashboard** — A named collection of NRQL-backed widgets arranged in a page grid. Dashboards can have multiple pages, template variables, and permission settings.

**Dashboard JSON** — The complete serialized definition of a dashboard, exportable from the UI and importable into any account. Enables version control and code review of dashboard changes.

**Faceted time series** — A time series chart where the `FACET` clause produces one plotted line per unique value of the faceted attribute. Used to compare how multiple categories behave over time simultaneously.

**Include variable toggle** — A per-widget setting (introduced September 2024) that controls whether a given template variable affects that widget. Allows some widgets on a page to remain "global" while others respond to the variable filter.

**List variable** — A template variable type where the set of valid options is a static, comma-separated list defined at configuration time.

**Markdown widget** — A widget that renders markdown text rather than a chart. Used for headers, context, runbook links, and ownership labels.

**Page** — A tab within a dashboard. Each page has its own independent grid layout of widgets.

**Query variable** — A template variable type where the set of valid options is populated dynamically by a NRQL query, typically using `uniques()` or `keyset()`. Options update automatically as new attribute values appear in NRDB.

**Template variable** — A named placeholder (`{{variableName}}`) in widget NRQL queries, exposed as a filter control at the top of a dashboard. Viewers pick a value and all affected widgets rerun their queries with that value substituted.

**Text variable** — A template variable type where the viewer types any arbitrary string value.

**Threshold** — A numeric boundary set on a billboard widget (or as a marker line on a time series) that triggers a color change or reference indicator. Turns a raw number into a status signal.

**`newrelic_one_dashboard`** — The Terraform provider resource for managing a New Relic dashboard as infrastructure-as-code, using typed HCL widget blocks.

**`newrelic_one_dashboard_json`** — The Terraform provider resource that accepts raw JSON dashboard definitions rather than typed HCL widget blocks.

**NerdGraph** — New Relic's GraphQL API. Exposes `dashboardCreate`, `dashboardUpdate`, and `dashboardDelete` mutations for programmatic dashboard management.

---

## Going Deeper

**Practice variations on the same question:**  
Take the checkout health dashboard you built and clone it. Modify the template variable to allow multi-select (enable the multi-value option and update the WHERE clause to use `IN ({{service}})`). Observe how the behavior changes and why `IN` is required.

**Read:** [Template variables documentation](https://docs.newrelic.com/docs/query-your-data/explore-query-data/dashboards/dashboard-template-variables/) for the full list of clauses that support variables and the `Include variable` toggle behavior.

**Read:** [Chart types documentation](https://docs.newrelic.com/docs/query-your-data/explore-query-data/use-charts/chart-types/) for the complete set of visualizations and the NRQL shape each one expects.

**Explore:** The NerdGraph dashboard API ([create and manage dashboards](https://docs.newrelic.com/docs/apis/nerdgraph/examples/nerdgraph-dashboards/) and [create and configure widgets](https://docs.newrelic.com/docs/apis/nerdgraph/examples/create-widgets-dashboards-api/)) for programmatic dashboard management.

**Consider:** The community [nr-labs-widget-pack](https://github.com/newrelic/nr-labs-widget-pack) from New Relic's labs team, which provides additional custom visualization types beyond the built-in set.

**Bridge to Lesson 8 — Frontend (RUM) and Infrastructure Monitoring:**  
The checkout health dashboard you built answers "is the backend healthy?" But a user might see a slow checkout even when every backend metric is green — because the bottleneck is in the browser, not the server. Lesson 8 extends the same observability discipline forward (to browser sessions and Core Web Vitals via Real User Monitoring) and backward (to the hosts and pods that run the services), giving you a connected story from the user's experience all the way to the machine.

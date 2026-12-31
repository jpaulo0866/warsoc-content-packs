# Search

Search lets you write a short query in plain, structured syntax and choose how the results are displayed — a table, bar, column, donut or tree map chart, a bar timeline, line or area chart, a heatmap, a scatter plot, or a single KPI number.

Open **Investigate → Search** from the main menu. Search has two tabs: **Search** for queries and **Investigation Notebooks** for step-by-step investigations.

## Write a query

A query is a source table, then zero or more steps separated by `|`:

```
vulnerability_findings
| where severity == "critical"
| summarize count() by asset_id
```

- The first line names the table to search. Open **Show query syntax help** on the Search page for the full list of available tables and their fields, and type in its filter box to find one (for example `sap xdr` or `firefighter`).
- `where` filters rows. Combine conditions with `and` / `or`, for example `where finding_status == "open" and cvss_score > 9`.
- `summarize` reduces rows to a count or other aggregate, optionally grouped `by` one or more fields.
- `project` picks which columns to show.
- `sort by` orders results; add `asc` or `desc`.
- `take` limits how many rows come back.

### Comparisons and values

- Operators: `==`, `!=`, `>`, `<`, `>=`, `<=`, `contains`, and `in (a, b, c)`.
- Text: `startswith "mail."`, `endswith ".ru"`, `matches "^[a-z0-9]{20,}"` (a regular expression), and `==~` / `in~ (a, b)` to compare while ignoring upper and lower case. In `matches`, write character classes such as `[0-9]` and `[.]` instead of backslashes.
- Ignoring case: `contains~ "powershell"`, `startswith~`, `endswith~`, and `like~ "mail*.ex?mple.com"` where `*` stands for any text and `?` for one character. In Search these can't contain a backslash, and `contains~` and `like~` can't match a literal `%` or `_`; detection rules have no such limit.
- Addresses: `cidr "10.0.0.0/8"` keeps IPv4 addresses inside a block, `!cidr` those outside it. Values that aren't IPv4 addresses match neither.
- Empty values: `field exists` keeps rows where the field has a value, `field isnull` rows where it is empty.
- Combine conditions with `and`, `or` and `not`, and group them with parentheses: `where action == "REJECT" and not (dst_port in (22, 3389) or src_ip cidr "10.0.0.0/8")`. A condition on an empty value doesn't match, so `not` of it does.
- Text values use double quotes: `"critical"`.
- Relative time uses `ago(...)`: `ago(7d)` for seven days ago, `ago(24h)` for 24 hours ago.
- Grouping by time uses `bin(...)`: `bin(last_seen, 1h)` buckets a time field into one-hour groups.

### Worked examples

Raw matching rows, as a table:

```
vulnerability_findings
| where severity == "critical"
| sort by last_seen
| take 100
```

A breakdown, as a donut chart:

```
vulnerability_findings
| summarize count() by severity
```

Counts over time, by category, as a bar timeline:

```
vulnerability_findings
| summarize count() by bin(last_seen, 1d), severity
```

A single number with a trend line, as a KPI:

```
vulnerability_findings
| where severity == "critical"
| summarize count()
```

### What you can search

Every security data source in WarSOC that records when something happened can be searched:
- network, DNS, proxy, firewall, and load-balancer logs,
- vulnerabilities and application assets,
- cloud alerts, posture, compliance, and costs,
- endpoint alerts, detections, and software risks,
- application and data security findings,
- threat detection events, incidents, and cases,
- identity and privileged access (IAM and PAM) activity,
- every SAP security module: raw events, detections, evidence, and cross-module curated views.

Open **Show query syntax help** on the Search page to browse every available source name and its fields. New data sources appear automatically within about 15 minutes of onboarding without changing existing source names, so your saved searches and alerts keep pointing at the same data.

Some reference lists (for example allow-lists and baselines) only record when an entry became valid. They can look empty in a short time window, so widen the window to see them. Pure reference lists without timestamps cannot be searched directly, because every search runs within a bounded time window.

## Choose a display format

Select the display format with **Display as** before running your query. Each format expects a matching query shape:

| Format | Best for | What the query must do |
|---|---|---|
| Table | Raw records or any summary | Any query |
| Bar | Ranking categories, long labels | End with one grouping field, e.g. `summarize count() by host \| take 10` |
| Column | Comparing a few short categories | End with one grouping field, e.g. `summarize count() by severity` |
| Donut | Share of a total | End with one grouping field |
| Tree map | Many categories at once | End with one grouping field, e.g. `summarize sum(bytes) by url_domain \| take 30` |
| Bar timeline | Totals over time, split by category | Group by a time bucket first, then optionally a category, e.g. `summarize count() by bin(last_seen, 1h), severity` |
| Line | Trends over time | Same as Bar timeline; with only `bin(...)` you get one line |
| Area | A total over time and what it is made of | Same as Bar timeline |
| Heatmap | Spotting hot spots across two dimensions | Group by exactly two keys; the first may be a time bucket, e.g. `summarize count() by bin(log_ts, 1h), record_type` |
| Scatter | Outliers between two numeric fields | No summarize; end with `project <number>, <number>[, <label>]`, e.g. `project bytes_in, bytes_out, host` |
| KPI | One headline number | Reduce to one number — a `summarize` with no grouping, or just a filter |

Hover any bar, point or cell to see its exact value. On line and area charts, select a legend entry to hide or show that series. Scatter plots show up to 2,000 points unless you `take` a different number.

Changing the display format re-checks your query against its requirements before you run it.

## The time window

Search always runs within a selected time window, chosen with the **Time range** picker next to the display format. Your query does not need to filter on time itself: the window is applied automatically. The picker has three tabs:

- **Presets**: the last hour, 24 hours, 7 days, 30 days, 90 days, 6 months, year or 2 years.
- **Relative**: the last N hours or days, for example the last 45 days.
- **Date Range**: a custom window. Pick the From and To days on the calendar (the « and » arrows jump a year at a time) and set the start and end time of day, for example 14:00 to 15:30 on the day of an incident. Times are in your browser's time zone.

A window can cover at most two years. A longer window is refused with a message, both in the picker and if a query reaches WarSOC another way. Long windows read more data, so group by a wider time bucket, e.g. `bin(last_seen, 1d)` rather than `1h`, to keep charts readable. Results are also capped to a maximum number of rows regardless of the query, so a broad search cannot return an unbounded result set.

## Search one project or component

Choose **Scope** next to the time range to search only the rows that belong to one project or component. WarSOC filters on the columns that hold the component's identifiers (host names, IP addresses, cloud accounts and resources, images, repositories and the like) and tells you under the query which columns it used.

- The scope follows your inventory: add a binding to a component and the next search includes it.
- If the table has no column that identifies the project's components, WarSOC says so instead of searching everything.
- IP ranges larger than 256 addresses are not used to filter; WarSOC lists them under the query.
- A saved search remembers its scope. Export to My Dashboards needs the scope removed first.

## Drill down from dashboard widgets

You can also arrive at Search directly from any dashboard widget. Clicking a cell in a data table, a slice in a donut chart, or choosing **Open in Search** from a widget's menu immediately pre-fills Search with the underlying source table, your active dashboard filters, and matching time range. A banner at the top of the Search page identifies the originating dashboard and widget, with a convenient back link.

## Ask Waryn to write a query

If you are not sure how to phrase a query, ask [Waryn](07-WarSOC%20Assistant.md) in plain language, e.g. "show me critical vulnerabilities from the last week, grouped by asset, as a bar chart." Waryn drafts a query and a **Use this query** button fills it into the Search page for you to review — Waryn never runs a search or shows you data directly; you always press **Run** yourself.

## Save a search

Once a query returns what you want, select **Save search** and give it a title. Saved searches appear in the saved-searches list under **My Searches**. Teammates in your account can see and run your saved searches under **Team Searches**, but only you can edit or delete them. Your recent saved searches also appear on [Home](02-Home%20Page.md).

The **Library** section of the same list holds queries your content packs provide. Select one to load it into the editor, or **Copy** to keep it under **My Searches**, where you can change it. Organization administrators can turn one of their own saved searches into a library query with the package icon next to it (**Add to content pack**).

To monitor a saved search on a schedule, select the bell icon next to it to create an alert — see [Alerts](06-Alerts.md). If you prefer building queries visually without typing syntax, see [Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md#query-composer).

## Investigation Notebooks

Select the **Investigation Notebooks** tab on **Investigate → Search** to document multi-step investigations in a structured, repeatable format:

- **Create a notebook** for an incident, threat hunt, or root-cause analysis and add ordered investigation cells. Under **Start from**, pick a notebook template from your content packs to begin with its questions and queries already in place. Organization administrators can turn a notebook into a template with **Add to pack** in the notebook's header; its results and takeaways are not copied.
- **Combine questions, queries, and takeaways.** Each cell records the investigative question you asked, the guarded Search query and time window you ran, the captured result snapshot, and your written takeaway.
- **Draft with Waryn.** Ask [Waryn](07-WarSOC%20Assistant.md) to propose the next investigative hypothesis or query cell while keeping execution and conclusions under your control.
- **Scope a notebook.** Choose **Scope** in the notebook's header to run every query cell only on one project's or component's data.
- **Collaborate and attach to cases.** Teammates in your organization can read shared notebooks to follow every query and conclusion step by step, and you can link a notebook as evidence on a case in [Alert Center → Cases](06-Alerts.md#work-with-cases).

## Only read-only queries are allowed

Search can only read data — it cannot change, delete, or export data beyond what you see on screen. A query that does not follow the allowed syntax, references a table or column that is not permitted, or is missing the required time bound is rejected before it runs, with a message explaining what to fix.

For loading or permission problems, see [Troubleshooting](10-Troubleshooting.md).

# Detection Engineering

Detection Engineering, under **Detect & Respond** in the top menu, is where your organization's detection rules live. A rule watches one of WarSOC's tables and says what to look for. There are two kinds:

- **Threat** rules find adversary activity, such as brute-force sign-ins, scans or data exfiltration. Each hit becomes an alert in the Detections Queue, mapped to MITRE ATT&CK.
- **Posture** rules find weaknesses and policy violations, such as a public bucket or a user without MFA. Each one becomes a finding that stays open until it is fixed or accepted.

Everyone with WarSOC access can see the rules and preview them. Only people with the **Detection Engineer** role write, save and enable them.

## The rule list

Open **Detect & Respond → Detection Engineering** to see every rule with its kind, severity, status, ATT&CK techniques, schedule and origin. Search by title, query, technique or tag, and filter by kind, status or origin. Built-in rules come with WarSOC's content packs; editing one makes your organization's own copy, and **Revert to built-in** brings the original back.

A rule's status is:

- **Draft** or **Testing**: being written; it doesn't run.
- **Enabled**: it runs.
- **Disabled**: it doesn't run.
- **Degraded**: its last runs failed.
- **Invalid**: the table or a column it uses is gone.

## Starter rules

WarSOC ships starter rules for endpoints, networks, identities and cloud posture, from LSASS credential theft and port scans to RDP open to the internet. They start disabled: open one, run its backtest to see what it would have found in your data, and enable it. To change one, edit it: your organization gets its own copy, and **Revert to built-in** brings back WarSOC's version. Enabling or disabling a built-in rule makes your copy too, and your copy keeps running when a content pack update changes the rule. When that happens, the rule list says **Pack update available** and the rule shows what changed; **Update to the pack version** brings the change in (if it changes what the rule finds, the rule stops until you backtest and enable it again). Thresholds such as "2 MB sent to the internet in a day" are starting points; set them to what is normal for you.

## Write a rule

Select **New rule**. A rule starts with `from` and the table it reads, followed by the same pipe stages as Search:

```
from network_security.ns_flows
| where action == "REJECT" and src_ip !cidr "10.0.0.0/8"
```

The panel on the right lists the table's columns. As you type, WarSOC checks the rule and underlines what is wrong with its line and column.

To count over time, give each aggregate a name and a window with `over`, then filter the counts:

```
from network_security.ns_flows
| where action == "REJECT"
| summarize rejects = count(), ports = dcount(dst_port) by src_ip over 5m
| where rejects > 20 and ports > 10
```

To find steps that happen in order for the same user, host or address, use `sequence`:

```
from iam.iam_authentication_events
| sequence by identity_id within 10m [where result == "failure"] then [where result == "success"]
```

A window (`over`) must divide a day evenly: 1m, 5m, 10m, 15m, 30m, 1h, 2h, 6h, 12h or 24h.

Besides the Search operators, rules can use `startswith`, `endswith`, `matches` (a regular expression), `==~`, `in~`, `contains~`, `startswith~`, `endswith~` and `like~` (ignore case; `like~ "c:\users\*\appdata\*"` takes `*` and `?` wildcards and Windows paths as written), `cidr` and `!cidr` (IPv4 address blocks), `exists` and `isnull`.

Fill in the rule's title, kind, severity, the **entity** it is about (a type such as `user`, `host` or `ip`, and the column that holds it), the ATT&CK techniques of a threat rule, how often it runs, and how often one entity may raise an alert.

### Response and context

Below the rule's settings you can also say what to do about its alerts and where to look:

- **Marschall actions** (threat rules): tick the response actions the rule's alerts should recommend. They appear under **Respond** on each alert.
- **Dashboards**: the dashboards that show the rule's data, by ID, or a prefix ending in `*` for a family such as `aws-network-*`.
- **Known false positives** and **References**: one per line. A reference is a web link or a short note such as "Internal Research".

Changing these never stops an enabled rule.

## Where a rule runs

Above the query, WarSOC shows where the rule will run on each kind of pipeline:

- **Near real time**: inside the pipelines that load the table, as the data arrives. Rules that match single records run this way everywhere; rules that count over a window run this way on Databricks.
- **Batch**: on the rule's schedule, over the time since the last run. Posture rules, sequences, rules that count without a window, rules that use `ago()`, and rules set to **Batch only** always run this way.

The **Where it runs** tab of a saved rule lists the Data Studio pipelines that load the rule's table and how each runs it: **Near real time** (in the pipeline), **On schedule** (the pipeline can't run this rule; the reason is shown) or **Added within a minute** (WarSOC is about to update the pipeline). The enable dialog shows the same list.

When you enable, change or disable a rule, WarSOC updates those pipelines about a minute later; several changes in that minute are applied together. Pipelines get a new version with the change, made by "WarSOC detections"; nobody's unsaved pipeline edits are touched, and paused pipelines are updated within 15 minutes of resuming. Once every pipeline that loads the table runs a rule, its scheduled runs stop, after one last run covering the time before the pipelines took over. If a pipeline later can't run it, scheduled runs start again from where they stopped. Alerts from pipelines appear in the Detections Queue like any other.

Rules that count over a window raise their alert after the window ends and some later data arrives, about ten minutes after the window on Databricks.

## Turn a Search alert or a Composer query into a rule

An alert rule you built in Search, or a query you composed in the Query Composer, can become a detection rule. On **Alert Center → Alert Rules**, use the shield button on an alert; in the Query Composer, use **Promote to Detection Rule**. WarSOC opens a new rule with the query rewritten for its table, an entity and an ATT&CK technique it guessed, and a note on every choice it made. Nothing is saved until you review it and select **Save**; then backtest and enable it like any rule. Your alert rule keeps working as before.

## Import rules from a public repository or a file

Select **Import rules** on the Detection Engineering page to bring in rules you keep elsewhere. Add a source: a public Git repository on GitHub, GitLab or Bitbucket (with a branch or tag, and optionally a folder such as `rules/windows/process_creation/`), or a zip or a single rule file you upload. Choose its format: Sigma, Splunk ESCU, Google SecOps (YARA-L), MITRE CAR or Elastic, or let WarSOC detect it.

Select **Sync**. WarSOC downloads the rules and converts each one, then lists what it found:

- **New**: ready to import. Select the ones you want and **Import as drafts**.
- **Changed upstream**: you imported it before and the original changed. **Update** rewrites your copy; an enabled rule goes back to testing if what it finds changed.
- **Not convertible**: open it to see why (for example a field your data doesn't have), next to the original. **Write it by hand** starts a new rule from it. Above the list, **What would unlock the rules that couldn't be converted** ranks the reasons: log types no table holds yet (a Data Studio table and a field map would unlock those rules), fields a table has no column for, and rule features WarSOC can't convert yet, each with how many rules it blocks. For a missing log type, **Find a source** searches the integration catalog for it, next to links to Data Studio Streams and a new pipeline.
- **Already shipped**: a WarSOC content pack already includes it.

Nothing is imported until you choose. Imported rules start as drafts: preview, backtest and enable them like any rule. They keep their author, licence and a link to the original. Platform administrators can copy a rule you wrote or imported into a content pack with **Add to pack** in the rule editor; it ships disabled and without your exceptions.

You may not need to import the well-known collections yourself: WarSOC ships converted rules from SigmaHQ, Splunk ESCU, Google SecOps and MITRE CAR in their own content packs, disabled until you enable them. See [Sigma Community Rules](27-Sigma%20Community%20Rules.md), [Splunk ESCU Rules](28-Splunk%20ESCU%20Rules.md), [Google SecOps Community Rules](29-Google%20SecOps%20Community%20Rules.md) and [MITRE CAR Analytics](30-MITRE%20CAR%20Analytics.md). Elastic's rules are never shipped (their licence doesn't allow it); import them yourself.

## Build a rule with Waryn: Security Intents

When you know what you want to catch but not where it is recorded or how to write it, start a **Security Intent**: Detection Engineering → **Security Intents** → **New intent**, and describe the goal in your own words ("alert when a service account logs on interactively").

You can also start an intent from what you are looking at, and Waryn reads it before asking anything:

- **ATT&CK coverage map**: open a technique, then **Start an intent**.
- **An alert, a case or a threat hunt**: **Detect this next time**.
- **Search**: **Start an intent** next to the query's actions.
- **Import rules**: on a rule that couldn't be converted, **Ask Waryn to write it**.

Waryn then works it out with you:

1. It looks for the tables that record the activity and checks that your organization has data in them, reading real values from the columns it needs.
2. It settles what it can itself and marks it on the **Checklist** with where each item came from: **You** (your answer), **Seed** (what the intent started from), **Data** (what the data shows) or **Assumed** (a default it chose; tell it if it is wrong).
3. It asks what only you can answer, one question at a time, on a card with choices taken from your data. Pick a choice or type your own answer.
4. When the checklist is complete it drafts the rule, checks it and previews it over the last 7 days. The **Draft** panel shows the query, where it would run and each revision; **Changes since revision** shows what changed. Ask for changes in your own words ("only count rejected flows"), and Waryn writes a new revision.
5. **Create draft rule** saves the revision as a draft rule and opens it in the rule editor, where you backtest and enable it as usual. Waryn never creates, changes or enables a rule itself.

If none of your data records the activity, the intent is marked **Needs data**, and **What's missing** lists the events and fields it needs and the integrations or Data Studio sources that could supply them. **Where to fix it** links to the integrations that fill the table the rule needs, to the integration catalog filtered to that table, to Data Studio Streams and to a new pipeline. Use **Reopen** once the data arrives.

Values that identify people or machines reach Waryn masked (as in every Waryn conversation when masking is on); the rule you create holds the real values.

## Ask Waryn about a rule

On a rule's page, ask Waryn "explain this rule" or "why does this rule run on a schedule?": it reads the rule on screen, where it runs, its last backtest and its latest runs. Anywhere in the portal you can ask it to list rules ("which rules cover T1046?"). Waryn never changes, backtests or enables a rule; you do that on the page. The same two read tools are available to AI assistants connected over MCP.

## Preview a rule

On the **Preview** tab, choose a window (the last hour, 24 hours or 7 days) and select **Run preview**. WarSOC runs the rule without saving it and shows how many times it would have fired, a chart of hits over time, and the newest 100 results. For a rule that matches single events, each result is the whole matching event, every column of the table (or the fields the rule projects); for a rule that counts or chains events, each result is the entity, the time span, the count and the rule's own values. Select a row to see all its values.

## Clone a rule

Detection engineers can select **Clone** on any rule, built-in, imported or your own, to start a new draft from it: same query, entity, severity, ATT&CK techniques and response settings, titled "Copy of …". Nothing is saved until you select **Save**; the copy is your own rule, with no versions, runs, exceptions or pack updates of the original. Backtest and enable it like any rule.

## Backtest and enable a rule

A saved rule doesn't run until it is enabled, and only a backtest of the rule as it is now lets you enable it.

1. Save the rule, then open the **Backtest** tab and select **Run backtest**. WarSOC runs the rule over each of the last 30 days and shows how often it fired each day, how many alerts it would have raised after **One alert per entity every** (or, for a posture rule, how many findings), which entities fired most, and the latest alerts.
2. Select **Enable**. WarSOC shows where the rule will run and what the backtest found, and asks you to confirm. The rule's status becomes **Enabled**.
3. **Disable** stops a rule. Enabling it again, unchanged, picks up where it left off.

**Many rules at once.** On the rule list, tick the rules you want (or the box in the header for every rule shown, up to 100), then select **Backtest**, **Enable** or **Disable**. A list under the bar says what happened to each rule: how many alerts or findings a backtest found, or why a rule couldn't be enabled. The usual order is **Backtest**, read the list, untick the rules that would have been too noisy, then **Enable**; **Select the backtested rules** keeps only the rules whose backtest worked.

A rule that counts over a window, or matches a sequence, must look back at least as far as its window or its `within`.

If you change what an enabled rule finds (its query, kind, entity, schedule, look back or alert window), saving it stops the rule until you backtest and enable it again. Changes to its title, description, severity, techniques or tags apply at once.

## Rule versions

Each enable that changes the rule saves a numbered version. The **Versions** tab lists them, shows which one is running, and compares any version with the rule as it is now.

## When an enabled rule runs

An enabled rule first runs within a minute, then on its schedule. Each run looks back as far as the rule says, and after a pause it also covers the time it missed, so nothing slips through. Your administrator can set a minimum time between runs for every alert rule; detection rules follow it too. When that minimum is longer than the rule's schedule, the editor says how often the rule really runs under **Run every**. Rules that run inside your pipelines find hits as events arrive; those hits reach the Detections Queue every few minutes, or less often if your administrator set a longer **Pipeline Hit Ingest Interval**.

Every alert a threat rule raises appears in the **Detections Queue** under **Detection rules**, with its entity, ATT&CK technique and the evidence of each hit. Triage it like any other detection: set its status, take it, add notes, ask Waryn, or open a case. **Detection rule** on the alert opens the rule here. Repeated hits on the same entity within the rule's alert window add to one alert instead of raising new ones.

Alerts you closed (resolved, false positive, suppressed or accepted risk) are deleted 90 days after you closed them, and resolved posture findings 90 days after they were resolved. Open alerts and findings are kept however old they are.

**Analyst feedback.** A threat rule's page shows how analysts closed its alerts in the Detections Queue and how many of them were false positives. When one entity keeps setting a rule off for a good reason (your vulnerability scanner, a deployment agent), open its alert and select **Stop alerting on this entity** under **Respond**: say why and for how long (7 days to a year). The rule keeps running and its backtests still show that entity, but it raises no alert for it until the exception ends. The rule's page lists its exceptions under **Doesn't alert on**, where you can end one early.

The **Runs** tab lists the rule's latest runs: the time window each one read, how many hits it found, how many alerts it raised or updated, and any error. If three runs in a row fail, the rule is marked **Degraded** and whoever enabled it is notified; it keeps trying, and the next good run clears it. If a run finds more than 500 hits, it keeps the first 500, and whoever enabled the rule is told once that the rule is flooding, so it can be narrowed.

## Posture findings

Posture rules don't raise alerts. Each entity a posture rule finds becomes a finding on the Alert Center's **Findings** tab, grouped by rule, with the rule's severity and the controls it checks. Give a posture rule its framework controls (for example `CIS 4.1`) in **Controls**.

A finding stays **Open** while the rule keeps finding it. When a run no longer finds it, it is **Resolved**; if it comes back, it is **Reopened**. A run that failed, was cut short, or found no data in the table at all never resolves anything, so a gap in your data is never mistaken for a fix.

Detection engineers and organization administrators can:

- **Accept** a finding: say why, and for how long (up to 90 days). When the time is up, the finding opens again if the rule still finds it.
- **Resolve** a finding by hand, for example after fixing it before the next run.
- **Reopen** a resolved or accepted finding.

Select an entity to see the evidence the rule found and every change to the finding.

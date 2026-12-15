# Alerts

Alerts run automated queries on a schedule and notify you when their results cross a threshold you define. They allow you to turn any [Search](05-Search.md) query into continuous, unattended security monitoring.

Open **Detect & Respond → Alert Center** from the main menu. The Alert Center has six tabs: **Alert Rules**, **Detections Queue**, **Detection Rules**, **Findings**, **Cases**, and **Notifications**. Alert rules are the quickest way to watch a Search query; for detections with ATT&CK techniques, tests and versions, write a detection rule in [Detection Engineering](26-Detection%20Engineering.md).

An alert rule can watch any source Search can query: every time-stamped security data source in WarSOC, including every SAP security module and the identity (IAM and PAM) sources. See [What you can search](05-Search.md#what-you-can-search).

## Stored Alert Queries vs. Saved Searches

An alert's query is stored directly with the alert rule itself. It is **not** a reference to a saved search:

- When an alert is created, the search query, display format, and time window are saved into the alert.
- Editing or deleting a saved search does not modify or break any existing alerts.
- You can create an alert directly from the Alerts page without needing a saved search first.

## Create an alert

You can create an alert in two convenient ways:

1. **Directly from the Alerts page**:
   - Select **Create alert** in the top-right header or from the empty state.
   - Enter an alert name, specify your Search DSL query, choose what metric to monitor, set the schedule, and define the breach threshold.

2. **From the Search page**:
   - While building or testing a query on the Search page, select the **Create alert** (bell icon) button in the search action toolbar.
   - The dialog automatically pre-fills with your current query, display format, and selected time range.
   - You can also create an alert from any saved search in the Saved Searches popover.

3. **From a template**:
   - Select **From template** on the Alerts page and choose one of the alert templates your content packs provide. The dialog opens with its query, schedule, condition and severity filled in; adjust them and create the alert as your own.
   - Platform administrators can turn one of their alert rules into a template with the package icon on its row (**Add to content pack**).

## Watch one project or component

Choose **Scope** when you create an alert to check only the rows that belong to one project or component. A search you run with a scope keeps it when you create an alert from it. Every check uses the project's components and bindings as they are at that moment, so new components are covered without editing the alert. If the project or component is deleted, the alert stops with an error and you get a notification; create it again with another scope.

## Define the breach condition & criteria

Each alert derives a single numeric value from the query result to evaluate against your threshold:

| Display format | Monitored metric evaluated against threshold |
|---|---|
| **Table** | **Total matching row count** returned by the query |
| **KPI** | **KPI metric value** calculated by the query aggregate |
| **Donut** | **Sum of all slice values** across categories |
| **Bar timeline** | **Total count** across all timeline bars and series |

- **Operator and threshold** — e.g. row count `>` 10 or KPI value `>` 0.
- **Alert on delta** (optional) — triggers an alert if the value shifts by more than the threshold between consecutive runs, even if the primary condition was not met.
- **Time window** — the period the query scans on each run (e.g. Last hour, Last 24 hours, Last 7 days, or Last 30 days).
- **Check interval** — how often the query executes unattended (Every 5 or 15 minutes, hourly, every 6 hours, or every 24 hours).

## Read the Alerts page

Each alert displays its title, stored query preview, schedule, condition, last evaluated value, and check status:

- **OK** — the last evaluation was within acceptable bounds.
- **Breached** — the last run crossed the breach threshold. An in-app notification was dispatched.
- **Error** — the query execution failed (e.g. table alias removed or syntax error). The failure message appears on the card.

Select an alert to expand its full details:
- **Monitored Alert Query** — view the complete query, copy it to the clipboard, or select **Open in Search** to test or refine the query interactively.
- **Criteria parameters** — full breakdown of evaluated target, threshold, time window, and interval.
- **Run history** — timestamps, evaluated numeric values, and breach status for the last 20 evaluation runs.

## Manage alerts

- **Mute / unmute** — toggle the switch on an alert to pause notifications without deleting the rule. A muted alert continues to advance its schedule, but suppresses breach notifications.
- **Edit** — modify the check interval, operator, threshold, delta alert setting, or mute state.
- **Delete** — permanently removes the alert rule and stops scheduled evaluations.

## Self-tuning alerts and historical backtests

Noisy alert rules can be tuned safely before changes go live:

- **Record analyst feedback.** Mark alert evaluations or queue occurrences as **True positive** or **False positive** during triage so WarSOC tracks precision over time.
- **Run a 30-day backtest.** Before saving a modified query, threshold, or suppression filter, run a historical backtest to preview how many times the updated rule would have fired over the past 30 days compared with the current rule.
- **Apply with confidence.** Promote the tuned rule only after verifying that noise drops without hiding genuine detections.

## Work the Detections Queue

**Alert Center → Detections Queue** lists detections from every domain in one place: SAP logon anomalies, RFC lateral movement and sensitive data access, endpoint detections, AWS network findings, data exfiltration signals, identity findings, exposed cloud findings, and exploitable vulnerabilities. The **Alert Rules** tab is where you manage the saved-search alerts described above; the **Detection Rules** tab shows the rules that fill this queue.

- The tiles at the top count new, investigating and contained alerts and the critical and high ones. Select a tile to filter by it, or filter by domain, severity, status or text.
- Each row shows the severity, title, domain, entity, MITRE ATT&CK technique, when it was last seen, status, owner and linked case. Select the rule ID under the title to open its detection rule, or the entity to see everything connected to it.
- If an alert source cannot be read, a banner names it. Its alerts are missing from the queue; it does not mean there are none.

Open an alert to investigate it:

- **Why it fired** explains the detection. Expand **Source evidence** to see the full record from the source. For an alert from one of your [detection rules](26-Detection%20Engineering.md), it also lists every hit with the fields the rule returned, and **Open the rule's data in Search** opens the rule's table for that entity, from the first hit until now. Every ATT&CK technique of the rule is shown beside the severity.
- **Investigate** takes you to the entity's page and behavioural baseline, an attack-path simulation from the affected asset, the MITRE technique's coverage, the module's detection page or the integration behind the alert, the **detection rule** that raised it, and its **source dashboard**.
- **Connections** shows everything else about the entity: other detections, cases and notebooks.
- **Respond** lists the recommended Marschall Actions with their targets filled in, and any responses already run for this alert.
- **Triage** changes the status (New, Open, Investigating, Escalated, Contained, Resolved, Suppressed, False positive, Accepted risk), lets you take ownership, and adds notes. Every change goes into the timeline.
- **Triage with Waryn** asks the assistant for a verdict and next steps. **Create case** opens a case with the alert as evidence. Opening it again takes you to the same case.

As you move between the detection, the entity, the attack path, the Marschall action and the case, the **Investigation** bar at the top keeps the chain, so you can step back at any point.

### Exploitable vulnerabilities

The queue includes open vulnerability findings an attacker can use now. The rule ID says why a finding qualified:

| Rule ID | Meaning | ATT&CK |
|---|---|---|
| `VULN-KEV` | Listed in CISA's Known Exploited Vulnerabilities catalog | T1190 or T1210 |
| `VULN-EXPLOIT-EXPOSED` | Public exploit available on an internet-exposed asset | T1190 |
| `VULN-CRITICAL` | Critical severity | T1210 (T1190 when exposed) |
| `VULN-EXPLOITABLE` | High severity with a public exploit | T1210 |
| `VULN-EXPOSED-HIGH` | High severity on an internet-exposed asset | T1190 |

### Work one project's detections

Choose **Scope** in the queue's filter bar to list only the detections that belong to one project or component; the tiles count that scope only. **Cases** has the same picker. A project's **Security** tab links straight to its scoped queue, cases and Search.

## See the detection rules

**Alert Center → Detection Rules** lists every rule that fills the Detections Queue, grouped by domain. For each rule you see:

- what it detects, the content pack it ships in and how far back it reads,
- how many detections it raised and how many are still open, by severity (select a count to open those detections in the queue),
- the rule IDs it raised, with the matching detection-as-code rule and version where one exists,
- its MITRE ATT&CK techniques, the dashboards that show the same data, its source integration and the Marschall Actions it recommends,
- the detection query itself (**Show the detection query**).

## Follow the connections

Any host, user, IP address, SAP system, CVE, detection or ATT&CK technique can open **Connections**, a side panel with everything WarSOC links to it:

- its open and total detections, the detection rules and ATT&CK techniques that fired,
- the cases that hold one of those detections or mention the value,
- your own notebooks that mention it, and the dashboards that show the data.

From the panel you can open the Detections Queue filtered to the value, the entity page, start a notebook, or ask Waryn. Open Connections from:

- **Dashboard tables:** select a row, then a value in the **Connections** strip above its details (for example a hostname or CVE on the Vulnerability Findings Explorer, or a user or SID on a SAP dashboard),
- the entity in a Detections Queue row, or **Connections** on a detection, a SAP detection detail page or an entity page,
- **Connections** on a MITRE ATT&CK technique,
- the values under a case's linked evidence.

Dashboards whose data feeds a detection rule show **N open detections** in their header; select it to open those detections in the queue.

## Respond with Marschall Actions

**Detect & Respond → Marschall → Actions** holds the controlled response actions. Each action states its purpose, trigger, required evidence, preconditions, ordered steps with their rollback, who must approve, and how success is verified.

1. **Dry run.** Every run starts with a dry run that shows what each step would do. Actions that need it also show the blast radius: how many assets, critical assets and boundary crossings the target can reach, according to the attack-path model. That reach is simulated, not proof of compromise. The dry run also lists the **components and projects** the target and the reachable assets belong to, and warns when one of them is an approved architecture. The owners of the target's components and projects are notified when the action is planned, executed and rolled back; approvals stay as the action defines them.
2. **Request approval.** Actions need no approval, one, or two (dual control). The person who requested the run cannot approve it, and nobody can approve twice.
3. **Execute.** Once approved, execute the run. The linked alert becomes *Contained*.
4. **Roll back** if needed. Steps with a rollback are reversed and the alert returns to *Investigating*.

Every step is written to the run's audit log, to the linked case's timeline and to the alert's history. Runs execute in simulation mode: the steps are not sent to external systems, while approvals, status changes and the audit trail are recorded for your organization.

## Follow a Marschall Plan

**Detect & Respond → Marschall → Plans** lists the attack chains Waryn found by correlating alerts across your domains, each with a step-by-step plan from detection to resolution:

- **AWS workload to SAP production:** an exposed cloud workload, its network exposure, the blast radius toward SAP, and containment.
- **SAP credential spray and RFC pivot:** a password spray, the user's baseline, a trusted RFC hop into production, a user lockdown and RFC destination severing.
- **Sensitive-data exfiltration:** an exfiltration signal, DLP and transfer analytics, data attack paths, and containment.
- **Endpoint lateral movement:** credential dumping, remote services, east-west traffic, the identity's effective access, and isolation.

Each card shows the alert Waryn started from, the plan's status and how many steps have been reviewed:

| Status | Meaning |
|---|---|
| New | Waryn found it; nobody has opened the plan yet. |
| Investigating | Someone has opened at least one step. |
| Resolved | Someone marked it resolved. |
| Reopened | It was reopened after being resolved. |

Select **Start plan** (or **Continue**) to open the next step. A guide bar at the top of the page shows the plan, the step and what to look for, with **Previous** and **Next**, and marks each step you open as reviewed. On the last step, select **Mark resolved**. A resolved plan can be reopened from its page. Each step opens the real alert, entity, attack path, Marschall action, dashboard or case for the newest matching data; if no data currently matches a step, the plan page says so. Select **✕** on the bar to leave the plan.

## Work with Cases

Open **Alert Center → Cases** to track cross-domain incidents from initial triage through resolution:

- **Create or link evidence.** Promote an alert from the Detections Queue with **Create case**, or create a case directly and attach alerts, [Investigation Notebooks](05-Search.md#investigation-notebooks), entities, Search queries, and Marschall containment runs.
- **Manage ownership and SLAs.** Assign an owner, set severity (**Critical**, **High**, **Medium**, **Low**), track response and resolution SLA timers, and transition status through **Open**, **In Progress**, **Contained**, and **Resolved**.
- **Tie cases to projects.** A case created from a detection keeps the detection's links to projects and components; **New case** lets you choose a project or component. Cases about a business-critical project are flagged in the list, and WarSOC adds a timeline entry when it sees which component a case concerns.
- **Review the unified timeline.** Every status transition, analyst note, attached evidence item, and Marschall execution or rollback is recorded chronologically.
- **Generate an AI case summary.** Select **Summarize with Waryn** on a case to draft an executive hand-off covering affected entities, timeline highlights, containment state, and recommended next actions.
- **Create external tickets.** When an external ticketing connection (Jira, ServiceNow, GitLab, or GitHub) is configured, select **Create ticket** on any case, alert, investigation notebook, or Marschall action to dispatch an external ticket and track its status and direct link.

## Review posture findings

Open **Alert Center → Findings** to see what posture rules found: misconfigurations and exposures that stay true until someone fixes them, rather than events. Each finding is grouped by its rule and shows the entity, the severity and the controls the rule checks. A finding is **Open** while the rule keeps finding it and **Resolved** when a run no longer does; detection engineers and organization administrators can accept a finding for up to 90 days, resolve it by hand or reopen it. See [Posture findings](26-Detection%20Engineering.md#posture-findings).

Expand a finding and use **Work on it** to act on it: **Open case** opens a case with the finding's rule, entity, severity and evidence (or opens the finding's case if it already has an open one), the ticket panel opens a ticket in your ticketing system, and **Run** opens Marschall with the entity as the target, either with one of the rule's recommended actions or any action you choose. Cases and tickets opened this way appear in the finding's history. Open critical and high findings on a component also count against its findings gate and its project's Quality Gate.

## Check Notifications

Open **Alert Center → Notifications** (or select the bell icon in the header) to review rule breaches, case assignments, Marschall approval requests, and triage updates, and mark items read as you work through them.

When an alert rule breaches, its notification offers Waryn's pre-investigation:

1. Select **Run AI Triage** if Waryn hasn't triaged the breach yet. For Critical and High breaches it runs by itself.
2. Select **Triage & Evidence** to read **Waryn's verdict**, its conclusions and the evidence behind them: the rows it re-ran, the components they belong to, and the related queries.
3. Mark the breach **True Positive** or **False Positive**. Your feedback is kept with the alert rule and feeds its [self-tuning suggestions](#self-tuning-alerts-and-historical-backtests).
4. Select **Promote to Case** to open a case with the triage attached, or **View Linked Case** when one already exists.

Waryn's verdict is advice: it never closes a breach or changes the rule by itself.

## Where to go next

- [Search](05-Search.md) and [Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md)
- [Detection Engineering](26-Detection%20Engineering.md)
- [Entities and Baselines](13-Entity%20Pages%20and%20Baselines.md) and [Threat Intelligence and MITRE ATT&CK](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md)
- [Home](02-Home%20Page.md) and [Troubleshooting](10-Troubleshooting.md)

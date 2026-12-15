# Assets, Exposure and Cloud Security

Four domains in the main menu's **Domains** folder answer the questions "what do we have?", "where can we be attacked?" and "how is our cloud set up?":

- **Assets**: your asset and application inventory.
- **Exposure Management**: exposures, system vulnerabilities, system posture and attack paths.
- **Cloud Security**: cloud posture, workload security and cloud cost.
- **Compliance & Remediation**: compliance findings, cloud compliance checks and cloud alerts.

The dashboards open on the last 30 days (Cloud Alerts on the last 90). Use the switcher in the page header to move between the dashboards of a domain.

## Assets

| Dashboard | Use it to |
|---|---|
| **Assets** | Count assets, break them down by type and see how the inventory changes, with the asset detail table. |
| **Applications** | Do the same for business applications. |

The asset and application inventory is also what other domains link to: a vulnerability or an exposure on a host names the application it serves.

## Exposure Management

| Dashboard | Use it to |
|---|---|
| **Exposure Management** | See exposure records, their breakdown and trend, and the detail of each exposure. |
| **System Vulnerabilities** | Follow vulnerability posture on your systems: trends by severity and state, new versus resolved, the top offenders and the open and closed vulnerability logs. |
| **System Security Posture** | Review endpoint detections and risk events by severity, the top offenders and the event log. |
| **Attack Paths** | Investigate attack paths: pick a path under **Path Investigation** to see its steps, with the breakdown, trend and detail of all paths. |

System Vulnerabilities reads the same normalized findings as the [Vulnerability Management](34-Vulnerability%20Management.md) domain; go there to prioritize and track remediation.

## Cloud Security

| Dashboard | Use it to |
|---|---|
| **Cloud Posture** | See cloud posture findings, their breakdown, trend and detail. |
| **Workload Security** | Do the same for findings on cloud workloads. |
| **Cloud Cost & Efficiency** | Follow cloud spend and efficiency records. |

For the full multi-cloud posture suites (enterprise overview, compliance frameworks, and dedicated AWS, Azure and GCP dashboards), see [Cloud Security Posture](15-CSPM.md).

## Compliance & Remediation

| Dashboard | Use it to |
|---|---|
| **Compliance & Remediation** | See compliance findings, their breakdown, trend and detail. |
| **Cloud Compliance** | Follow the compliance trend, the overview by status, the **Domain Risk Scorecard** and the findings log of your cloud compliance checks. |
| **Cloud Alerts** | Review total, open and closed cloud alerts, trends by severity and category, the top offenders and the alert log. |

## What to look at first

1. **Attack Paths → Path Investigation**: the paths that lead to your most important systems.
2. **Exposure Management**: the newest exposures and what they affect.
3. **Cloud Alerts**: open alerts by severity.
4. **Cloud Compliance → Domain Risk Scorecard**: which areas carry the most failing checks.

A widget that shows no data may mean that no source sends that data yet, not that there is nothing to find. Check the **Sources** indicator in the dashboard's filter bar for when each source last delivered data. See [WarSOC Dashboards](03-WarSOC%20Dashboards.md#source-health-on-dashboards).

## Where the data comes from

- **Cloud accounts.** Connect your AWS, Azure and Google Cloud accounts under **Integrations** in the **Admin** menu. WarSOC then discovers the account's storage, logs, security services, queues and databases for Data Studio. See [Integrations and Cloud Accounts](08-Cloud%20Accounts.md).
- **Cloud security products.** Cloud Alerts and Cloud Compliance read cloud alerts and compliance checks from your cloud security platform (**Orca Security** in the integration catalog). System Security Posture reads endpoint alerts and risks from Uptycs.
- **Your own data.** When your organization reads dashboards from its own data platform, [Data Studio](22-Data%20Studio.md) pipelines publish these tables.

## Detections and investigation

- **Detections Queue.** Open critical and high cloud posture findings on internet-exposed, exploitable resources appear in **Alert Center → Detections Queue** as **Exposed and exploitable cloud findings**, and exploitable vulnerabilities as **Exploitable vulnerabilities**. See [Work the Detections Queue](06-Alerts.md#work-the-detections-queue).
- **Attack simulation.** **Attack Simulation** models how an attacker could move from an exposed asset and which choke points would stop them. See [Attack Simulation and Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md).
- **Connections.** Select a row in a table and a host or IP address in its **Connections** strip to see its detections, cases, notebooks and dashboards. See [Follow the connections](06-Alerts.md#follow-the-connections).
- **Inventory.** Bind your hosts, addresses and cloud accounts and resources to components in **Inventory**, and WarSOC checks each of them for logging and open findings. See [Projects and Components](24-Projects%20and%20Components.md).
- **Search.** Every widget's **Open in Search** opens its table. For example, open cloud alerts by severity:

```
cloud_alerts
| where status == "open"
| summarize count() by risk_level
```

Other useful sources are `cloud_compliance`, `system_alerts`, `system_risks` and `vulnerability_findings`. **Show query syntax help** on the Search page lists every source and its fields. See [Search](05-Search.md).

## Ask Waryn

- "Explain the Attack Paths dashboard. Which path should I close first?"
- On **Cloud Compliance**: "Which domain on the risk scorecard fails the most checks?"
- "Write a search for open high-severity cloud alerts by asset type."
- "Which dashboards show cloud posture data?"

See [WarSOC Assistant](07-WarSOC%20Assistant.md).

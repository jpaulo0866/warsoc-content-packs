# WarSOC Dashboards

WarSOC provides shared, read-only domain dashboards for detailed investigation.
Home is the canonical entry point for risk, coverage, vulnerability findings,
and pillar status; open a domain dashboard when you need to dig into a
specific area.

## Domain dashboards

The **Domains** folder of the main menu groups the domain dashboards (SAP has its own **SAP** folder, and **Detection & Response** sits under **Detect & Respond**):

- **Assets** — asset and application inventory
- **Cloud Security** — cloud posture, workload security, and cloud cost and efficiency
- **Cloud Security Posture** — cross-cloud enterprise posture and dedicated AWS, Azure, and GCP suites ([Cloud Security Posture](15-CSPM.md))
- **Exposure Management** — exposure, vulnerability, and attack-path findings
- **Application Security** — repository, SAST, SCA, secrets, CI/CD, container, API, and DAST posture ([Application Security](16-Application%20Security.md))
- **Data Security** — sensitive-data discovery, DLP, database activity, access governance, encryption keys, and exfiltration ([Data Security](17-Data%20Security.md))
- **Data & Identity Security** — data security and identity security posture
- **Detection & Response** — threat detection, incidents, and SecOps
- **Compliance & Remediation** — compliance status, cloud governance, and alerts
- **Network Security** — network summary, DNS, proxy, WAF, load-balancer, and AWS network security suites
- **Endpoint Security** — vendor-neutral EDR posture, detections, exposure, MITRE coverage, and response ([Endpoint Security](14-Endpoint%20Security.md))
- **Vulnerability Management** — normalized findings from your connected vulnerability providers, with risk, exposure, remediation, findings, and application vulnerability views
- **IAM** — identity trends, governance, effective access, access activity, privileged access, identity risk, identity attack paths, remediation, compliance, executive summary, and data health
- **SAP** — cross-module SAP views and 18 specialized SAP security modules in the dedicated **SAP** folder ([SAP Security](20-SAP%20Security.md))

Each page provides a time range, domain filters, KPI trends, breakdowns, and
detail tables backed by your organization's security data. The vulnerability
and exposure views retain the evidence-backed relation from an asset to an
affected application, such as an open port on a host serving `payment-gateway`.

## Switch between related dashboards

The dashboard title doubles as a switcher. The line above it shows where you
are (for example `SAP › DAT`).

- Select the title to list every dashboard in the same domain or SAP module.
  Type to filter the list, use the arrow keys to move, and press Enter to open
  a dashboard. SAP modules group their dashboards into **Overview**, **Use
  cases**, and **Operations**.
- Use the **‹** and **›** buttons next to the title to step to the previous or
  next dashboard. The counter (for example `9 / 16`) shows your position.
- Ctrl-click or middle-click an entry to open it in a new browser tab.
- Dashboards your organization hasn't enabled appear dimmed and can't be opened.

## Read KPI changes

Each KPI tile compares the selected period with the one before it.

- **Green** means the metric moved in a good direction, for example coverage up or critical alerts down.
- **Red** means it moved in a bad direction.
- **Grey** means the metric has no good or bad direction (such as total identities), or it did not change.
- **New** means there was nothing in the previous period.
- A value such as **×12** replaces very large percentages.

Widgets further down a dashboard load as you scroll to them.

## Customize your layout

You can tailor the widget arrangement on any shared dashboard to fit your workflow without altering what teammates see:

- Select **Customize layout** in the dashboard header, then drag widgets by their headers to reorder them or drag their resize handles to widen or compact them.
- Select **Done** to save your personal arrangement, or **Reset to default** to restore the standard layout.

## Open a personal board

Use [My Dashboards](04-My%20Dashboards.md) in the main menu when you want to combine widgets from multiple domains or build custom AI-assisted visualizations. Personal boards remain separate from shared domain dashboards and Home.

Use [Home](02-Home%20Page.md) for the current organization-wide scan, then open a domain dashboard for focused investigation.

## Work with a board

Use the board controls to rename a personal board, remove a saved widget, or adjust its layout. Board content is disposable and is not the source of truth for shared security metrics.

## Ask Waryn

Open [Waryn](07-WarSOC%20Assistant.md) from the top bar on any page, including Home. Ask Waryn to help summarize the visible risk context; the current page remains the source of truth for its scope and freshness.

To understand a single chart or table, select the sparkle button in the widget's header. Waryn explains what the widget shows, how to read it, and what its current numbers mean.

## Source health on dashboards

Every dashboard's filter bar includes a **Sources** indicator (e.g. `4 sources · all fresh` or `1 stale`). Selecting the indicator opens a popover showing each underlying data source, when it last delivered data (relative and absolute timestamps), its freshness status, and the number of records in the selected time window. When a source is stale, widgets backed by that source display an explanatory hint.

## Drill down into Search

Every widget serves as an investigation launchpad. You can click on values in a data table, donut slice, or stacked bar, or select **Open in Search** from the widget header menu. This opens Search with the source table, dashboard filters, and current time range pre-filled so you can immediately refine the query or save it as a search.

## What changed since your last visit

When returning to a dashboard, KPI tiles highlight movements since your last visit with a delta badge (such as `+3 since your last visit (2 days ago)`), and a summary banner at the top of the dashboard summarizes which metrics moved.

## AWS Network Security

**Domains → Network Security → AWS** holds 13 dashboards. Use the switcher in the page header to move between them. Every widget reads normalized AWS network telemetry (VPC Flow Logs, Network Firewall, Route 53 Resolver, AWS WAF, network findings, asset inventory, configuration rules, and telemetry health), so figures agree across dashboards. The time range applies to every widget. All dashboards except Security Overview and Attack Paths & Correlation also include AWS account and region filters.

| Dashboard | Use it to |
|---|---|
| Security Overview | See accounts, assets, exposure, critical findings, threat-intelligence matches and coverage in one place, with the threat funnel and the riskiest accounts. |
| Account Security Posture | Rank accounts by findings, exposure and telemetry health, and compare accounts in the account × severity matrix. |
| Inventory & Topology | Browse assets by type, criticality and region, and follow the account → VPC → subnet → asset topology. |
| Internet Exposure | Find internet-exposed assets that are being attacked, and the security group rules that are open to the internet. |
| Configuration Security | Review risky, non-compliant, administrative and database rules, recent changes, and which ingress rules traffic actually uses. |
| Traffic Analytics | Follow accepted and rejected flows, top talkers, the VPC communication pivot, administrative and database traffic, and flows to threat-intelligence IPs. |
| Cross-Account Connectivity | Inspect directional account and VPC relationships, including administrative and database connectivity across accounts. |
| Network Firewall | Compare blocked and allowed events, review allowed high-severity or alert-only threats, and measure rule effectiveness. |
| WAF / Web Security | Follow the web attack funnel, attacks that were not blocked, attacking clients and targeted URIs. |
| DNS Security | Review blocked queries, threat-intelligence domain matches, and DGA or tunneling candidates. |
| Threats & Findings | Work the priority queue of network findings, with aging, MITRE tactics and the account × severity matrix. |
| Telemetry & Coverage | See which accounts and sources are missing telemetry, and which detections a gap affects. |
| Attack Paths & Correlation | See internet-exposed entry points that send traffic to high or critical assets, which of them are under attack, and the choke points. |

How to read them:

- **Matrices** (account × severity, attack type × action and similar) are tables with a **Pivot** button. Press it to count the records by the matrix's rows and columns, and press **Table** to return to the records.
- **Evidence is not proof.** A threat-intelligence match, an NXDOMAIN response or a TXT query is a lead, not proof of compromise. A rule with no observed traffic still needs an owner review before removal.
- **Attack paths are observed, not computed.** A path is an internet-exposed asset with accepted flows to a high or critical asset. Paths that configuration allows but no traffic has used are not shown.
- **Missing telemetry is shown, not hidden.** Telemetry & Coverage lists the gaps. Zero findings for an account without flow logs does not mean the account is safe.
- **Combined KPI rows** on Account Security Posture and Internet Exposure count several sources at once and ignore the account and region filters; the widgets below them follow the filters.
- **ALB access logs** are not part of the sample data, so the ALB backend responses widget on WAF / Web Security is empty.

Use a table's own filter to narrow it further, or the sparkle button in a widget header to ask Waryn about it.

## Where dashboard data comes from

Dashboards read your organization's query store. Until an administrator connects your own data platform and selects **Use for dashboards** (Admin → Data Platforms), that is WarSOC's built-in data. After the switch, dashboards, search and alerts read the tables your Data Studio pipelines publish on your platform, with the same widgets and queries. See the [Admin Guide](09-Admin%20Guide.md) and [Data Studio](22-Data%20Studio.md).

## Understand missing data

Home labels empty, partial, stale, unavailable, and API-failure states explicitly. If a board or dashboard does not load, see [Troubleshooting](10-Troubleshooting.md) or contact your administrator.

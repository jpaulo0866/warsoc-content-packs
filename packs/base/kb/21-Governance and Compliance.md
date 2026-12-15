# Governance and Compliance

WarSOC gives GRC, audit and security leadership teams three views of the organization's standing: the **security score** on Home and the Security Overview, audit evidence in **Govern → Compliance Binder**, and leadership reporting in **Govern → Executive Reports**.

## The security score

Home and the Security Overview show one security score from 0 to 100, with a letter grade, a band and a confidence. Select the score card to open the **Security Score** panel, which explains every point.

### How the score is calculated

The score starts at 100. Each of six drivers takes points away as its risk grows, but never more than its weight:

| Driver | Weight | Measured as | Half its weight is lost at |
|---|---|---|---|
| Open critical findings | 25 | critical findings per asset | 0.5 per asset |
| Remediation SLA breaches | 20 | share of open findings past their SLA | 20% |
| Internet exposure | 15 | share of assets with open critical or high findings that are exposed to the internet | 15% |
| Active threats | 15 | open critical and high incidents | 5 incidents |
| Compliance failures | 15 | share of evaluated controls that fail | 25% |
| Open high findings | 10 | high findings per asset | 1.5 per asset |

The penalty grows quickly at first and then levels off: a driver loses exactly half its weight at the value in the last column, and approaches (but never reaches) its full weight as the risk keeps growing. One very bad area therefore can't push the score to zero on its own.

The remediation SLA counts from when a finding was first seen: **Critical** 15 days, **High** 30 days, **Medium** 90 days, **Low** 180 days.

### Grades and bands

| Grade | Score | Band |
|---|---|---|
| A | 90–100 | Strong |
| B | 75–89 | Good |
| C | 60–74 | Fair |
| D | 40–59 | At risk |
| F | 0–39 | Critical |

### When data is missing

A driver without data is left out, and the remaining drivers' weights are scaled up to fill the 100 points. Missing data therefore never makes the score better or worse; it lowers the **coverage** and the **confidence** instead. Confidence is **high** when at least 85% of the score's weight has data, **medium** from 60%, and **low** below that. When no driver has data, the panel says the score is unavailable rather than showing a number.

### Read the Security Score panel

The panel lists the drivers sorted by how many points each one costs, with its raw value, weight and penalty, and a short explanation. **Investigate evidence** on a driver opens the dashboards behind it, for example vulnerability risk for open critical findings or the compliance view for compliance failures. The panel also shows the bands, the SLA targets and how the score compares with the previous period; when there isn't enough history to compare fairly, it says so.

The drivers and their weights come from the score model your organization has installed, so an administrator's customized content can change them; the panel always shows the values in use.

## Compliance Binder

Open **Govern → Compliance Binder** to review automated control evaluations and export their evidence for an audit.

### Frameworks and controls

Choose a framework: **SOC 2 Type II**, **ISO/IEC 27001:2022** or the **SAP Security Baseline Standard**. The header shows the **Compliance Score** (the share of controls that pass), **Controls Evaluated**, **Compliant Controls**, and under **Remediation Action** the controls flagged for a fix.

Each control shows its ID, name, category and status (pass, fail or needs review), with the evidence collected for it. Each evidence item names its source data, the number of records it sampled, its result (verified compliant, deficient or review required) and a summary.

### Inspect and verify evidence

Select an evidence item to open the **Evidence Artifact Inspector**:

- **Auditor DSL Query** is the Search query that produced the evidence. An auditor can run it in [Search](05-Search.md) to reproduce the result.
- **SHA-256 Hash Fingerprint** identifies the evidence item: it is computed from the evidence ID, the control, the source, the sample count and the query. If any of these change, the fingerprint changes. Select the fingerprint to copy it.

### Export the binder

Select **Export Verified Binder** to download the binder for the selected framework as a JSON file: every control with its status and every evidence item with its query, sample count, result, timestamp and SHA-256 fingerprint. Auditors can recompute each fingerprint from the item's fields to confirm nothing was changed after the export.

Posture findings are binder evidence too: when a posture rule's **Controls** name a control of one of the binder's frameworks (for example *ISO 27001 A.8.20*), its open findings fail that control, accepted ones move it to **Needs review**, and resolved ones are passing evidence. Each such item shows the rule, the entity, when it was first seen, a link to the finding and its SHA-256 fingerprint. A control with no findings keeps its status. You see this evidence if you can read detection rules. See [Posture findings](26-Detection%20Engineering.md#posture-findings).

## Executive Reports

Open **Govern → Executive Reports** for a board-level summary of the organization's security posture. Choose a business unit (or **All Business Units**) and a period: **Last 30 Days**, **Last Quarter (90d)** or **Trailing 12 Months**.

### What an Executive Report covers

- **Headline figures**: the overall posture score on a 0–100 scale with its change since last month, SLA compliance against a 95% target, open critical incidents, and mean time to detect and to remediate.
- **Executive Summary & Operational Narrative**: a short written summary of the period and its key achievements.
- **Risk Waterfall & Financial Exposure (USD)**: for each domain (for example SAP, cloud, identity and endpoint), the exposure, how much of it is mitigated and the residual exposure, marked controlled, needing attention or elevated.
- **Business Unit Posture Comparison**: each business unit's score, change, active incidents and SLA percentage.
- **MITRE ATT&CK Defense Efficacy**: detection coverage and rule count per ATT&CK tactic. For gaps, see the [MITRE ATT&CK coverage map](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md).

The executive report's posture score is the report's own summary figure; the calibrated score explained above is the one on Home and the Security Overview.

Select **Download PDF Report** to download a two-page PDF of the report for distribution.

The executive report (page and PDF) also has a **Detection Engineering** section, which the daily briefing on Home shows too: how many detection rules are enabled out of those installed, how many ATT&CK techniques enabled rules cover, how many alerts WarSOC detection rules raised compared with the previous period (shown as unknown when that period is more than 90 days ago), and posture findings opened, resolved and open now by severity. When Quality Gates are on, a **Quality Gates** section shows the pull requests checked, passed, failed and overridden in the period, how often a failure was overridden, and the projects that failed most.

## Ask Waryn

Waryn can read the same figures, so you can ask in your own words:

- "What is our SOC 2 compliance status?" or "Which ISO 27001 controls fail, and what is the evidence?"
- "Show the evidence for the SAP Security Baseline, including the controls that pass."
- "Summarize this month's executive report: which domains carry the most residual risk and which ATT&CK tactics have the least coverage?"
- On Home or the Security Overview, use the Waryn button to explain the score and its biggest drivers.

Waryn reports the numbers; the written executive narrative and the PDF come from the Executive Reports page.

## Related guides

- [Cloud Security Posture](15-CSPM.md) and [Data Security](17-Data%20Security.md) for domain-level compliance dashboards
- [CMP Production Readiness and Handover](12-CMP%20Production%20Readiness%20and%20Handover.md) for SAP financial and regulatory control governance
- [Projects and Components](24-Projects%20and%20Components.md#security-approvals) for security approvals with SHA-256 evidence snapshots
- [Admin Guide](09-Admin%20Guide.md) for Waryn Activity audit trails, SCIM provisioning, and role governance

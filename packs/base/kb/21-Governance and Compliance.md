# Governance and Compliance

WarSOC gives GRC, audit and security leadership teams two views of the organization's standing: the **security score** on Home and the Security Overview, and the **reports** in **Govern → Reports**. Framework compliance lives on the domain dashboards (for example CSPM's Compliance Framework Overview and Data Security's Compliance dashboards).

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

## Reports

Open **Govern → Reports** for the report library. Each card says what a report covers; select it to open the report. The library has four reports so far: **Board posture** for leadership, **SOC operations** for the people who run the SOC, **Detection coverage** for the people who write its rules and **Projects and delivery** for project owners, security approvers and DevOps managers.

Every figure comes from the WarSOC page that owns it. Select a figure or a row to open that page.

### Board posture

| Section | What it shows |
|---|---|
| **Security score** | The score explained above, how it changed and which drivers cost the most points |
| **Open risk** | Open vulnerability findings with their daily trend, and open posture findings |
| **Accepted risk** | Risks a security approver accepted, who accepted them and which end soon |
| **Security approvals** | How many projects are approved, waiting for a decision, drifted or rejected |
| **Detections** | Detections in the period by severity, and how many alerts were settled |
| **Cases** | Cases opened and resolved in the period, and the ones open or past due now |
| **Quality Gates** | Pull requests checked, passed, failed and overridden in the period |

### SOC operations

What the SOC worked on, for the whole company or for one project or component.

| Section | What it shows |
|---|---|
| **Detections** | Detections in the period by severity and by domain, and how alerts were settled. For a project or component, also its newest detections, each with a link |
| **Cases** | Cases opened and resolved in the period by severity, and the open ones that are past due |
| **Response** | Marschall Actions started, executed and rolled back in the period, and those waiting for an approval, longest first |
| **Tickets** | Tickets opened in your ticketing systems in the period, by system and severity, and those not done yet, oldest first |

**Response** says **Simulation mode** while Marschall Actions are simulated: nothing was changed in your systems. Tickets from a simulated ticketing connection are counted apart from real ones.

### Detection coverage

What your organization can detect, what stands in the way, and how its rules are doing.

| Section | What it shows |
|---|---|
| **ATT&CK coverage** | Techniques a running rule covers, by tactic, the ones that are not covered, and the rules that wait for data |
| **Security Goals** | Goals that are covered, have a rule ready to turn on, have no rule yet or lack data, by domain |
| **Rule health** | Rules that are on, degraded, failing or noisy now, and the alerts they raised in the period |
| **Posture findings** | Findings opened and resolved in the period, the open ones by severity, and the accepted ones |
| **Threat hunts** | Hunts created and run in the period, and those that found something |

**ATT&CK coverage** counts a technique as covered only when a detection rule for it is on and the rule's table had data in the last 7 days. The ATT&CK map counts differently: it adds techniques that content packs list or that an alert rule's name suggests, and it shows a technique with a single detection as *Partial*. So the two figures can differ either way. The report puts every other technique in one of these groups:

| Group | What to do |
|---|---|
| **Rule on, no data** | Connect the integration named under **Rules without data** |
| **Rule on, data not checked** | WarSOC could not read the rule's table; the note names it |
| **Alert rule, matched by name** | Only the words of an alert rule suggest the technique. Write or turn on a detection rule to be sure |
| **Rule ready, not on** | Backtest an installed rule and turn it on |
| **Listed by content only** | A content pack mentions the technique, but no rule looks for it |
| **Nothing covers it** | Start a Security Goal for it |

A **noisy** rule has at least five settled alerts, and half of them or more were false positives. A hunt that **found something** returned rows; whether they are malicious is for you to judge.

### Projects and delivery

Whether projects are fit to ship, for the whole company or for one project. To open it for a project, select **Report** on the project's page.

| Section | For the company | For one project |
|---|---|---|
| **Security approvals** | How many projects are approved, waiting, drifted or rejected, and who last approved each | Its status now, what blocked an open request, and the history: who requested, withdrew, approved, rejected or revoked, with their comments, and when and why it drifted |
| **Accepted risk** | Active acceptances, who accepted them and which end soon | The same, for the project |
| **Quality Gates** | Checks passed, failed and overridden in the period, and the projects that failed most | The project's own results, and each check it failed with the conditions that failed |
| **Quality Gate overrides** | Every override in the period: the repository and commit, what blocked the change, who let it merge and why | Overrides of this project's gate |

- A check can cover several projects. For one project, only its own gate counts: a check another project failed is a pass here.
- An override holds for later checks of the same commit. **Quality Gates** counts each of those checks as overridden, while **Quality Gate overrides** lists the override once, so the first figure can be higher.
- An override counts in the period in which someone made it, even when the check ran earlier.

### Choose a project or component

SOC operations and Projects and delivery cover the whole company until you choose a project next to the period. SOC operations can also cover a single component.

SOC operations then shows only what belongs to it, by the same rules as the project's **Security** tab: records whose values match a component's identifiers, and records someone linked by hand. The links in the report open the Detections Queue and Cases narrowed the same way.

- **Or more** below a detection figure means a source had more than 500 detections in the period. WarSOC matches the newest 500 of each source, so the real figure can be higher. A shorter period helps.
- **Or more** below a settled figure means some settled alerts can't be placed: the source no longer lists the finding, for example because it was fixed. The report says how many.
- A ticket belongs to a project or component through the case, alert, finding or Marschall Action it was opened from. Other tickets, such as those an alert rule opened, have no such connection; the report says how many it left out.
- A component without identifiers matches only what someone linked by hand. Add identifiers on the component's page.

You need access to the Inventory to choose a project or component.

### Period and time

Choose **Last 7 days**, **Last 30 days** or **Last 90 days**. Each section says which time it covers: sections marked **Right now** show the current state whatever the period you choose, and the security score always looks at the last 30 days, as on Home. The time next to a section is when its data was read; WarSOC reads it again after five minutes.

The period, and the project or component if you chose one, are part of the page address, so a link you share opens the same view.

### Missing data

- **No data** means WarSOC could not work out a figure; the text below it says why. It never means zero.
- **Incomplete** means some sources could not be read; the note below the section names them.
- A section that could not be loaded says why and offers **Try again**.
- A report leaves out sections your roles don't open or whose feature is off, and says how many.

### Download the PDF

Select **Download PDF** for the same report as a file, with links back to WarSOC. The first page says who created it and when. The file has the sections you can read, so two people with different roles can get different files.

## Ask Waryn

Select **Explain with Waryn** on a report, or ask in your own words:

- "What stands out in this report, and what needs a decision?"
- "Read the Board posture report for the last 90 days: how many detections were critical?"
- "Who overrode a Quality Gate this month, and why?"
- On Home or the Security Overview, use the Waryn button to explain the score and its biggest drivers.

Waryn reads the same figures as the page. With masking on, it doesn't see people's names.

## Related guides

- [Cloud Security Posture](15-CSPM.md) and [Data Security](17-Data%20Security.md) for domain-level compliance dashboards
- [CMP Production Readiness and Handover](12-CMP%20Production%20Readiness%20and%20Handover.md) for SAP financial and regulatory control governance
- [Projects and Components](24-Projects%20and%20Components.md#security-approvals) for security approvals with SHA-256 evidence snapshots
- [Admin Guide](09-Admin%20Guide.md) for Waryn Activity audit trails, SCIM provisioning, and role governance

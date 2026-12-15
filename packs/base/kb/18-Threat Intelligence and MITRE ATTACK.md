# Threat Intelligence and MITRE ATT&CK

Open **Investigate → Threat Intelligence** from the main menu to monitor indicator feeds, turn unstructured threat advisories into multi-domain hunts, measure MITRE ATT&CK detection coverage, and inspect entity profiles in one workspace.

The workspace has four tabs: **Feeds**, **Threat Hunts**, **MITRE ATT&CK**, and **Entities & Baselines** (covered in [Entity Pages and Baselines](13-Entity%20Pages%20and%20Baselines.md)).

## Monitor Threat Feeds

Select the **Feeds** tab to inspect active threat-intelligence sources, indicator freshness, confidence scores, and recent matches across your environment:

- **Indicator types** include malicious IP addresses, domains, URLs, file hashes, and adversary tags.
- **Feed health** tracks last sync time, active indicator count, and match volume so stale feeds stand out immediately.
- **Direct drilldown** lets you select any matched indicator to open [Search](05-Search.md) or view the affected host, user, or IP in [Entities & Baselines](13-Entity%20Pages%20and%20Baselines.md).

## Launch Threat Hunts from Advisories

Select the **Threat Hunts** tab to convert newly published threat advisories, CERT bulletins, or incident reports into structured multi-domain hunts:

1. **Paste or import an advisory.** Supply unstructured threat text describing adversary infrastructure, techniques, or SAP and cloud abuse patterns.
2. **Extract indicators and techniques.** WarSOC parses candidate IP addresses, domains, hashes, CVEs, and MITRE ATT&CK techniques for your review.
3. **Review drafted multi-domain queries.** WarSOC prepares guarded read-only Search queries spanning DNS, proxy, network flows, WAF, endpoint detections, identity sign-ins, and SAP logs.
4. **Scope the hunt (optional).** Choose **Scope** next to the hunt title to run every query only on one project's or component's data, for example the systems behind a business service named in the advisory.
5. **Run and promote findings.** Execute each hunt query across your chosen time window, save high-value queries to **Investigation Notebooks**, or promote confirmed hits directly into a [Case](06-Alerts.md#work-with-cases) or scheduled [Alert](06-Alerts.md). Platform administrators can keep a hunt as a notebook template in a content pack with **Add to pack**.

## Audit MITRE ATT&CK Coverage

Select the **MITRE ATT&CK** tab to view an interactive matrix across enterprise, cloud, endpoint, and SAP tactics and techniques. Every technique is classified into one of three evidence-backed states:

| Coverage state | Meaning |
|---|---|
| **Covered** | Both active telemetry sources and enabled detection rules or alert rules monitor this technique. |
| **Partial** | Either telemetry arrives without an active detection rule, or a rule is enabled while one or more expected telemetry sources are stale or disconnected. |
| **Blind** | Neither active telemetry nor detection coverage is currently available for this technique. |

Select any technique cell in the matrix to inspect:

- **Active detections and alerts** mapped to that technique across cloud, network, endpoint, data, and SAP modules,
- **Recent queue alerts** that fired under that technique,
- **Detection rules** your organization enabled in [Detection Engineering](26-Detection%20Engineering.md) for that technique or one of its sub-techniques. A rule counts toward coverage only while its table received data in the last 7 days; otherwise it shows **Rule, no data**, because a rule over a table nothing writes can't detect anything; the technique's dialog names the empty table and links to the integrations that fill it, to Data Studio Streams and to a new pipeline. Rules count in the **All Domains** view. Below them, **Installed, not enabled** names the rules from your content packs (including the Sigma, Splunk ESCU, Google SecOps and MITRE CAR packs) that would cover the technique once backtested and enabled; they don't count until then. **All in Detection Engineering** opens the rule list filtered to the technique, where you can select them and backtest them together.
- **Coverage gaps and remediation**, linking directly to [Integrations](08-Cloud%20Accounts.md) when telemetry needs to be onboarded or to [Query Composer](19-Attack%20Simulation%20and%20Query%20Composer.md#query-composer) and **SAP Threat Content Packs** when detection rules can close the gap.

## Related guides

- [Entity Pages and Baselines](13-Entity%20Pages%20and%20Baselines.md) for 30-day behavioral baselines on users, hosts, SAP systems, and IPs
- [Search](05-Search.md) for ad-hoc queries and Investigation Notebooks
- [SAP Security](20-SAP%20Security.md) for SAP-specific MITRE ATT&CK mappings and threat content packs


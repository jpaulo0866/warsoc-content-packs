# Endpoint Security

Endpoint Security provides six vendor-neutral dashboards across CrowdStrike Falcon, Microsoft Defender for Endpoint, SentinelOne, Trend Micro Vision One, and Uptycs. Open **Domains → Endpoint Security** from the main menu to monitor agent health, active detections, risk pressure, CVE exposure, MITRE ATT&CK coverage, and containment outcomes in one normalized view.

## Dashboards in this workspace

Use the dashboard switcher in the page header to move across the six views:

| Dashboard | Use it to |
|---|---|
| **Executive Posture** | Review fleet inventory, sensor health, policy coverage, high-risk endpoints, and uncontained detections. |
| **Detection Operations** | Triage active detections and incidents by severity, tactic, endpoint, and user with process, file, registry, and network evidence. |
| **Risk & Exposure** | Break down composite endpoint risk scores by contributing telemetry, internet exposure, and identity privilege. |
| **Vulnerability Exposure** | Prioritize open endpoint CVEs using CVSS severity, exploit availability, asset criticality, and remediation status. |
| **MITRE ATT&CK Coverage** | Compare observed detections against active sensor telemetry to separate covered techniques from blind spots. |
| **Response & Containment** | Track host isolation, process termination, file quarantine, operator ownership, and remaining uncontained detections. |

## Scope and filter telemetry

Use the shared filter bar to narrow every widget by time window, source vendor, severity, detection status, endpoint, operating system, user, MITRE tactic, or region. All relationships are strictly scoped to your organization. Vendor-native identifiers are preserved for comparison and evidence verification while charts and queues normalize severity and status across tools.

Empty states mean no records match your active filters and time range; missing sensor coverage is surfaced explicitly rather than counted as zero threats.

## Investigation workflow

1. Start in **Executive Posture** to spot high-risk endpoints, degraded sensors, or uncontained critical detections.
2. Open **Detection Operations** to inspect the incident timeline, affected user, MITRE ATT&CK technique, and process, file, registry, or network evidence.
3. Pivot to **Risk & Exposure** and **Vulnerability Exposure** to check whether open CVEs, known exploits, or privilege factors raise the blast radius.
4. Review **MITRE ATT&CK Coverage** and **Response & Containment** to verify host isolation or quarantine outcomes, or escalate into [Marschall](06-Alerts.md#respond-with-marschall-actions) for formal containment approval.

## Drill down into Search and Entity Pages

Select any queue row, chart segment, or **Open in Search** from a widget header to carry the endpoint, severity, or tactic into a guarded [Search](05-Search.md) query, or open the host in [Entities & Baselines](13-Entity%20Pages%20and%20Baselines.md) to correlate endpoint detections with cloud, network, and SAP activity.

## Related guides

- [Integrations](08-Cloud%20Accounts.md) for EDR source status and schema mappings
- [Threat Intelligence and MITRE ATT&CK](18-Threat%20Intelligence%20and%20MITRE%20ATTACK.md) for cross-domain coverage
- [Alerts](06-Alerts.md) for Detections Queue triage and Marschall containment actions

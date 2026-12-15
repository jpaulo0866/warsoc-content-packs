# SAP Security

WarSOC brings SAP application, identity, interface, transport, infrastructure, and business-process security into the same SOC workspace as cloud, network, endpoint, and identity telemetry. Open **SAP** in the main menu to investigate cross-module SAP posture, explore 18 specialized SAP security modules, test detections in the Detection Library, and deploy SAP Threat Content Packs.

## Cross-module SAP views

The top of the **SAP** menu provides unified views that correlate telemetry across every installed SAP module:

| View | Purpose |
|---|---|
| **Overview & SOC** | Monitor landscape-wide risk posture, active critical detections, affected systems and triage figures across all SAP modules. |
| **Correlations** | Chains of detections in different modules that share a user or a SAP system within a rule's time window, with a score, the steps in order and a graph of the users, systems and objects involved. |
| **Attack Paths** | The chains that end in a critical detection, highest risk first. A path shows observed activity in sequence; it is not proof of compromise. |
| **Modules** | Each module's figures, data freshness, recent detections, use cases and dashboards. Open a use case for its daily trend, its detections and the detection rule that implements it. |
| **Identities & Systems** | Every SAP user and SAP system the detections name, with counts by severity, the modules involved and last activity; systems also show their class and criticality when the asset inventory knows them. |
| **Detection Library** | Every use case that has fired, by module, with the detection rule that implements it and its MITRE ATT&CK technique. Install and backtest rules in **Content Packs**. |
| **Reports** | Download detections, use cases or per-module figures for the selected period as CSV (up to 5,000 rows), or open Executive Reports for the board report. |
| **Data Health** | Whether each module's data is arriving: status, newest event, record count and tables with data. A count WarSOC could not read shows as Unknown, never as zero. |

Every page shares the same **period**, **module** and **severity** filters, and links keep them as you move between pages.

### Investigate a SAP detection

Select any detection to open its page: what fired, on which system and for which user, its evidence, and the correlations it belongs to. From there you can open **Connections** to see the user's detections in every domain, **Open a case** with the detection attached, or start a recommended Marschall Action such as locking the SAP user (always as a dry run first). When the module has its own detection workbench, the page links to it.

### Read a correlation

A correlation starts from a detection in the rule's first module and adds the detections of the next modules that share its user (or, for system chains such as configuration weakening before a web attack, its SAP system) within the rule's time window. The score combines the members' risk scores and the number of modules involved; the severity is the rule's, raised to the highest member's. Rules whose modules never share a user or system in your data show no correlations.

## 18 SAP modules across four defense planes

Each installed SAP module provides its own **Overview**, **Use cases**, and **Operations** dashboards (use the dashboard title switcher to step between them) plus dedicated detection detail workbenches:

| Defense plane | Modules |
|---|---|
| **Identity, Access & Authorization** | **UAS** (User Activity Security), **AUT** (Authorization and Access), **GRC** (Governance, Risk and Compliance) |
| **Code, Change & Interfaces** | **ABP** (ABAP Security — see [ABP Operational Runbook](39-ABP%20Operational%20Runbook.md)), **TRN** (Transport Security), **CFG** (Configuration Security), **INT** (Integration Security — see [INT Operational Runbook](11-INT%20Operational%20Runbook.md)), **RFC** (RFC Security), **JOB** (Background Job Security), **SCI** (Supply Chain and Integration) |
| **Data, Platform & Network** | **DAT** (Data Access Threats), **HDB** (HANA Database Security), **WEB** (SAP Web Security), **NET** (SAP Network Security), **CLD** (SAP Cloud Security — see [CLD Operational Runbook](38-CLD%20Operational%20Runbook.md)) |
| **Analytics, Threat & Governance** | **UBA** (User Behavior Analytics — see [UBA Operational Runbook](36-UBA%20Operational%20Runbook.md)), **XDR** (Extended Detection and Response — see [XDR Operational Runbook](37-XDR%20Operational%20Runbook.md)), **CMP** (Compliance and Audit — see [CMP Production Readiness and Handover](12-CMP%20Production%20Readiness%20and%20Handover.md)) |

Only the modules your organization has installed appear in the SAP menu.

Select any detection row in a module queue to open its detection detail workbench showing primary evidence, 30-day entity baselines, correlated module hits, and recommended [Marschall containment actions](06-Alerts.md#respond-with-marschall-actions).

## Detection Library and 30-day backtesting

**SAP → Detection Library** shows which use cases have a detection rule; open **SAP → Content Packs** to manage the rules themselves:

- **Inspect rule logic and mappings** — view each detection's query definition, severity, target SAP module, MITRE ATT&CK mapping, and revision history.
- **Backtest before activation** — run a 30-day historical backtest against retained SAP telemetry to see exact daily hit counts, affected `SID`s, and top triggering accounts before turning a rule on or tightening thresholds.

## SAP Threat Content Packs

Open **SAP → Threat Content Packs** to deploy curated bundles of SAP detections — such as *RFC Lateral Movement*, *Emergency Firefighter Abuse*, *Transport Tampering*, or *Mass Financial Table Extraction* — in one workflow:

1. Select a content pack to review its included detections, required SAP telemetry sources, and MITRE coverage impact.
2. Scope activation by landscape tier (for example **Production (`PRD`)** only, or across `PRD` and `QAS`) and adjust thresholds for your environment.
3. Activate the pack to start feeding matching detections into the SAP SOC view and [Alert Center → Detections Queue](06-Alerts.md#work-the-detections-queue).

## Related guides

- [INT Operational Runbook](11-INT%20Operational%20Runbook.md) and [CMP Production Readiness and Handover](12-CMP%20Production%20Readiness%20and%20Handover.md)
- [Entity Pages and Baselines](13-Entity%20Pages%20and%20Baselines.md) for SAP system (`SID`) and user behavioral baselines
- [Alerts](06-Alerts.md) for SAP Marschall Plans and Marschall containment actions


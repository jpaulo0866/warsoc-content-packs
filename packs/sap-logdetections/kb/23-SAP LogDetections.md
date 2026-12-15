# SAP LogDetections

SAP LogDetections watches your SAP landscape through its logfiles: the security audit log, work process and dispatcher traces, gateway and RFC logs, ICM and Web Dispatcher logs, HANA audit and traces, AS Java and PI/PO traces, transports, SAProuter, profile and gateway ACL snapshots, and the network, proxy, TLS, storage, WAF and file integrity telemetry around each SAP system. Open **Domains → SAP-LogDetections** from the main menu.

## Dashboards in this workspace

The domain opens on **Detection Overview**. Use the dashboard switcher in the page header to move between the views.

| Dashboard | Use it to |
|---|---|
| **Detection Overview** | See which SAP modules and use cases have detections, which logfiles feed them, and how severity and sources trend. |
| **Unified Investigation Workbench** | Triage every detection in one queue, by module, SAP system, host and severity, and open a detection's investigation page. |
| **Landscape Overview** | Check every SAP system (SID) and its components: which are reporting, errors, delayed log sources, and one health card per system. |
| **ABAP Operations** | Review logons, transactions, programs, background jobs, RFC failures and ICM activity on the ABAP stack. |
| **HANA Database Activity** | Follow database connections, login policy and access failures, DML and DDL activity, privileges, alerts, backup and replication. |
| **Java and Integration** | Follow AS Java instances, authentication, errors, deployments and PI/PO interface traffic. |
| **Connectivity and SCC** | See inbound requests, RFC connections, SAProuter flows, TLS and certificates, and Cloud Connector telemetry when it is collected. |
| **Change and Transport** | Track transports, profile and configuration changes, file integrity changes and who made them. |
| **Unified SAP Log Explorer** | Search every logfile event across systems, with the original logfile and line for each event. |

Every dashboard opens on the last 30 days; change the time range in the header.

## Investigate a detection

1. Open **Unified Investigation Workbench** and sort or filter the detection queue by SAP system, module, severity, user or log source.
2. Select a detection ID to open its investigation page: the event, its event context (category, action, outcome, raw logfile, message), the other events of the same detection, and related activity on the same system or log source.
3. The same detections appear in the **Detections Queue** (**Detect & Respond → Alert Center**), where you can assign them, open a case or run a Marschall Action.

## Read the SID health cards

On **Landscape Overview**, the **SID and component health** cards show one card per SAP system: environment, region, criticality, its component endpoints (ABAP, ASCS, HANA, Java and Web Dispatcher hosts), the last time it logged, and the number of components, hosts and operational errors in the selected window.

| Status | Meaning |
|---|---|
| **Critical** | Critical events were logged. |
| **At risk** | High-severity or failed events were logged, but none critical. |
| **No telemetry** | The system is in the inventory but sent no events in the window: check log collection before treating it as quiet. |
| **Healthy** | Events were logged without high-severity or failed events. |

The status is a logging indicator, not an SAP availability check. Use the **SID**, **Component** and **Hostname** fields on the cards and **Apply** to scope the whole dashboard; **Clear** removes those three filters and keeps the others.

Heatmaps of errors or detections run from green (none) through amber to red (the highest count).

## Detection coverage

Each detection belongs to an SAP security module by its prefix (UAS, AUT, RFC, DAT, TRN, ABP, HDB, WEB, JOB, INT, CFG, GRC, NET, XDR, UBA, CMP, SCI). Some use cases can be detected from logfiles alone; others also need extracts or lookups from the SAP system, such as role assignments or change requests. Before you rely on such a use case as a control, confirm that the extra sources are collected.

## Filters

Use the filter bar to narrow the widgets by SAP system, environment, severity, log source, detection, component, host, user, action and the other fields each dashboard offers. A filter narrows every widget whose data has that field.

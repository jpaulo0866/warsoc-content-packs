# XDR Endpoint and Cross-Domain Security Operational Runbook

Use this runbook for XDR-001 through XDR-012 detections. The XDR module (Extended Detection and Response) joins SAP activity with what happens around it: endpoint detections on SAP application servers and administrator workstations, device posture, identity and MFA events, web proxy and phishing telemetry, network connections and SAP vulnerability findings. Each XDR detection links an SAP event to evidence from another domain, so triage always checks both sides.

## Where to work

Open **SAP → XDR - Endpoint & Cross-Domain Security** in the main menu's **Modules** column; it lands on **XDR Endpoint & Cross-Domain Security Overview** (detections by severity and use case, risk by SAP system, **Cross-Domain Evidence Coverage**, **Cross-Domain Correlation Strength** and the **Priority Investigation Queue**). The header switcher lists one dashboard per use case, XDR-001 to XDR-012, each with its investigation queue and evidence.

Every XDR detection also appears in the cross-module SAP views. In **SAP → Overview & SOC**, select a detection to open its page with its evidence and correlations, then open **Connections** for the host or user across every domain, **Open a case**, or start a recommended Marschall Action as a dry run. Endpoint detections for the same host are in [Endpoint Security](14-Endpoint%20Security.md) and in **Alert Center → Detections Queue** under **Endpoint detections**.

## Ownership and escalation

| Role | Responsibility |
|---|---|
| SOC L1 | Validate both sides of the detection (SAP event and the other domain's evidence), severity and assignment |
| SOC L2 | Correlate host, user and network activity, investigate and coordinate containment |
| Incident Response | Lead confirmed compromises of SAP hosts or administrator workstations |
| Endpoint / EDR team | Isolate hosts, kill processes, collect forensic data |
| SAP Basis | Lock SAP users, end sessions, check SAP kernel and OS users, restart services after cleanup |
| Identity team | Reset credentials, enforce MFA, review identity provider sign-ins |
| Network / Proxy team | Block destinations, phishing domains and scanner traffic |
| SAP Vulnerability Management | Patch SAP findings exposed to active sessions (XDR-007) |

## Priority and SLA

Suggested defaults; adapt them to your organization's incident policy.

| Priority | Examples | Acknowledge | Contain | Update |
|---|---|---:|---:|---|
| P1 Critical | Uncontained malware or credential dumping on an SAP host or Basis workstation; SAP executable spawning a scanner on production; MFA bypass via SAP GUI that succeeded | 15 min | 1 hour | 30 min |
| P2 High | SAP data download followed by cloud upload; SAP transaction after an EDR process termination; exploitable SAP finding with an active external session | 30 min | 4 hours | 2 hours |
| P3 Medium | Fiori logon from a high-risk device; unrecognized Basis RDP/SSH from a managed device; allowed phishing visit without further activity | 4 hours | 24 hours | Daily |
| P4 Low | Blocked phishing visit; contained detection kept for record | 1 business day | As agreed | As required |

Escalate at once for production SAP hosts, Basis or security administrators, successful logons after an MFA failure, and any sign of credential theft.

## Common triage

1. Confirm both events: the SAP side (user, system, transaction or logon) and the other domain's evidence (endpoint, device, identity, proxy, network or vulnerability).
2. Check the time between them and whether the user, host and source address really match.
3. Check the response state: was the process blocked, the host quarantined, the visit blocked? **Uncontained** items come first.
4. Check whether the user or host is privileged or production.
5. Open **Connections** on the host and the user to see their other detections and cases, and look for the same user in other SAP modules.
6. Contain (see the procedures below), preserve endpoint and SAP evidence, and record decisions in the case.

## Use-case procedures

### XDR-001 — Malware executed on an SAP application server

Review the process execution tree, the malware's confidence, the response actions taken and the MITRE technique. If not contained, isolate the host through the EDR, end SAP sessions on that application server and fail over if production. Check other SAP hosts for the same hash or process.

### XDR-002 — Suspicious process spawning child processes on an SAP host

Look at the parent-to-child combination (for example an SAP work process starting a shell), signature status and command line. Unsigned children and shells from SAP processes are suspicious; a documented Basis script is a common false positive. Block the process and collect the command line and parent tree.

### XDR-003 — SAP data download followed by cloud upload

Compare what was downloaded (**Downloaded SAP Tables**) with the volume uploaded and the destination. Check whether the device is managed. Contact the user's manager to confirm a business purpose; if none, block the destination, restrict the user and involve Data Privacy.

### XDR-004 — Fiori logon from a high-risk device

Read the device risk reasons (malware, rooted, unprotected) and posture status. End the Fiori session for privileged users and require a compliant device. Recurring cases from one device type point to a device policy gap.

### XDR-005 — Fiori MFA failure followed by an SAP GUI attempt

An MFA failure on Fiori followed by an SAP GUI logon can mean someone is going around MFA. Check the SAP GUI result, the time between attempts and whether the source address differs. A successful GUI logon is P1: lock the user, end the session and reset the password; then close the GUI path for that user.

### XDR-006 — SAP transaction after an EDR process termination

Someone stopped a security process and then used SAP. Identify the terminated process and who stopped it, and the transactions run afterwards. Restore the EDR agent, review the transactions with the business owner and treat high-volume or privileged activity as P2 or higher.

### XDR-007 — Onapsis finding with an active external SAP session

An exploitable SAP vulnerability is open while an external session is active. Check the finding's severity, exploit availability, the session's country and whether it came over VPN or Tor. End suspicious sessions, restrict external access to the system and apply the SAP Security Note.

### XDR-008 — Active SAP user visits a phishing site

Check whether the proxy allowed the visit, the campaign, the domain and the device. For allowed visits, reset the user's password and watch for logons from new places (see XDR-011). Block the domain for everyone.

### XDR-009 — Credential dumping on an SAP administrator workstation

Treat as P1. Isolate the workstation, reset every credential the administrator used on it (SAP, OS, database, cloud) and review their recent SAP and OS logons for misuse. Check whether the process was contained and how it started.

### XDR-010 — Basis administrator RDP/SSH from an unrecognized workstation

Confirm with the administrator whether they used a new device. Check management status, source country, duration and volume. Unmanaged or foreign sources to production are P2; end the session and require a managed jump host.

### XDR-011 — Password reset followed by a foreign-country login

Check who reset the password, how soon after the logon happened, the country and whether VPN or Tor was used. Contact the user through a known channel; if they didn't log on, lock the account, end sessions and review what was done.

### XDR-012 — SAP executable spawns a network scanner

An SAP process starting a scanner suggests the host is being used to explore the network. Isolate the host, review the destinations and ports scanned (**Destination IP Distribution**, **Destination Ports**) and whether connections were allowed, and check the targets for follow-up activity.

## Typical false positives

- Approved Basis scripts and monitoring tools that start child processes on SAP hosts.
- Planned data extracts to approved cloud storage (document them as exceptions).
- Administrators on travel or using a newly issued device.
- Phishing simulation campaigns run by your security awareness team.
- Vulnerability scanners your organization runs from known hosts.

## Correlation and severity escalation

Create a parent case when XDR detections and detections in other modules or domains name the same host or user within a short time, for example XDR-008 followed by XDR-011, or XDR-009 followed by unusual activity in UAS or AUT. **SAP → Correlations** and **Connections** show what is linked. Raise to Critical for any confirmed compromise of an SAP host or administrator credential.

## Closure

Every closed detection records its classification, both sides of the evidence, the response state of the host or session, containment and recovery actions, credentials reset, the owners involved and a tuning recommendation.

## Related guides

- [SAP Security](20-SAP%20Security.md) for cross-module SAP views and correlations
- [Endpoint Security](14-Endpoint%20Security.md) for the endpoint side of XDR detections
- [Alerts](06-Alerts.md) for Detections Queue triage, Marschall Actions and Cases
